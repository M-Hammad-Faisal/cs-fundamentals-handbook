# Why Is It Slow? Latency Budgets, Throughput Limits and Case Studies

**Prerequisites:** [network debugging and packet capture](01-network-debugging-and-packet-capture.md) (the layer method, flags, captures), [sockets lab](../tcp-ip-osi/02-sockets-tcp-udp-lab.md), [packets, addressing and subnets](../tcp-ip-osi/01-packets-addressing-and-subnets.md). **You will learn:** to predict how long a request **should** take from the round trip time; why a fat link can still be slow (**window, round trip and loss**); how to read **percentiles** instead of averages; how to spot **duplicate ACKs** and **zero windows** in TCP header bytes; and how to find an **MTU black hole** by searching.

## 1. In plain words

[Lesson 1](01-network-debugging-and-packet-capture.md) is about connections that **fail**. This one is about connections that work, slowly. There are only a few reasons: **too many round trips**, **too little in flight at once**, **lost packets**, or **someone taking a long time to think**.

Think of ordering bricks by post. The delivery van's size matters (bandwidth), but if you may only order one box and must wait for it before ordering the next, the **distance** decides your speed.

## 2. Count the round trips

The **round trip time (RTT)** is the time for a message to go there and a reply to come back. Before the first byte of a page arrives, a new HTTPS connection typically needs:

| Step | Round trips |
|------|-------------|
| DNS lookup (if not cached) | 1 (to the resolver, which has its own RTT) |
| TCP handshake | 1 |
| TLS 1.3 handshake | 1 (TLS 1.2: 2) |
| HTTP request and first byte | 1 plus server think time |

```python
def time_to_first_byte(rtt, think, dns=0, tls="1.3", reused=False):
    handshakes = 0 if reused else 1 + {"1.3": 1, "1.2": 2, None: 0}[tls]
    return dns + handshakes * rtt + rtt + think

for name, rtt in (("same city", 5), ("cross ocean", 150)):
    print(name,
          time_to_first_byte(rtt, think=20, dns=30, tls="1.2"),
          time_to_first_byte(rtt, think=20, tls="1.3"),
          time_to_first_byte(rtt, think=20, reused=True))
# same city 70 35 25
# cross ocean 650 470 170
```

All times are in milliseconds. Across an ocean, a cold TLS 1.2 request costs 650 ms although the server only thought for 20 ms. Reusing the connection (**keep-alive**) removes the handshakes; moving the server or a CDN nearer shrinks the RTT itself. Making the server code faster would hardly help.

The same arithmetic exposes **chatty** code: 50 sequential calls over a 150 ms path cost at least 7.5 seconds, whatever each call does.

## 3. Throughput: how much can be in flight

TCP sends at most one **window** of unacknowledged data, then waits. So throughput can never exceed `window / RTT`. To fill a link you need a window at least as large as `bandwidth x RTT`, the **bandwidth-delay product**.

```python
def max_mbit(window_bytes, rtt_ms):
    return window_bytes * 8 / (rtt_ms / 1000) / 1e6

def bdp_bytes(mbit, rtt_ms):
    return int(mbit * 1e6 / 8 * rtt_ms / 1000)

print(round(max_mbit(65535, 150), 2))      # 3.5
print(bdp_bytes(1000, 150))                # 18750000
```

A 64 KiB window over a 150 ms path gives about **3.5 Mbit/s**, even on a gigabit link; filling that link needs nearly 19 MB in flight. TCP's **window scale** option allows large windows, and it is agreed **only in the SYN packets**, so a middlebox that strips it quietly cripples long-distance transfers.

**Loss** is the other limit. TCP's classic congestion control halves its sending rate when a packet is lost. A well known approximation (Mathis and others) for this kind of control is `throughput <= (MSS / RTT) x 1.22 / sqrt(loss)`. **MSS** is the maximum segment size, the data bytes per packet.

```python
import math

def mathis_mbit(loss, rtt_ms, mss=1460):
    return mss * 8 / (rtt_ms / 1000) * math.sqrt(1.5) / math.sqrt(loss) / 1e6

for loss in (0.0001, 0.001, 0.01):
    print(loss, round(mathis_mbit(loss, 20), 1), round(mathis_mbit(loss, 150), 1))
# 0.0001 71.5 9.5
# 0.001 22.6 3.0
# 0.01 7.2 1.0
```

At 1 percent loss and 150 ms the estimate is about 1 Mbit/s. It is a rough model: newer algorithms such as BBR react to loss differently. The lesson holds: **loss hurts far more on long paths**.

## 4. Slow start: why small downloads never reach full speed

A new connection does not know the path's capacity, so it starts with a small **congestion window** (commonly 10 segments) and roughly doubles it each round trip.

```python
def round_trips(total_bytes, mss=1460, initial=10, cap=None):
    segments, window, trips = math.ceil(total_bytes / mss), initial, 0
    while segments > 0:
        segments -= window
        window = window * 2 if cap is None else min(window * 2, cap)
        trips += 1
    return trips

for size in (10_000, 100_000, 1_000_000):
    print(size, round_trips(size))
# 10000 1
# 100000 3
# 1000000 7
```

This simplified model has no loss. A 1 MB response needs 7 round trips: about 1 s at 150 ms but only 35 ms at 5 ms, on the same link speed. It is why the first kilobytes of a web page matter, and why reused, already "warm" connections are faster.

## 5. Averages hide the problem: use percentiles

The **p99** latency is the value that 99 percent of requests are at or below. Here is a service where 2 percent of requests hit a slow path, such as a retransmission after a timeout.

```python
import random

rng = random.Random(42)
samples = []
for _ in range(10_000):
    ms = rng.uniform(20, 40)
    if rng.random() < 0.02:
        ms += 1000                      # waited for a retransmission timer
    samples.append(ms)

def percentile(values, p):
    ordered = sorted(values)
    return ordered[max(0, math.ceil(p / 100 * len(ordered)) - 1)]

print(round(sum(samples) / len(samples)))                        # 49
print([round(percentile(samples, p)) for p in (50, 95, 99)])     # [30, 39, 1030]
```

The average (49) describes no request at all: most take about 30 ms and a few take about a second. p50 and p95 look perfect, p99 shows the fault. And a page that needs many requests meets the slow case often:

```python
for calls in (1, 10, 50):
    print(calls, round(100 * (1 - 0.98 ** calls)))    # chance (percent) that at least one call is slow
# 1 2
# 10 18
# 50 64
```

(This assumes the slow calls are independent.)

## 6. Reading loss and back-pressure from header bytes

Two TCP signals answer most "it stalls" questions:

- **Duplicate ACKs**: the receiver keeps asking for the same byte because later segments arrived but one is missing. After three duplicates the sender retransmits without waiting for its timer (**fast retransmit**).
- **Zero window**: the receiver says "stop, my buffer is full". The **network is fine**; the receiving application is not reading.

The analyser below works on the raw 20 byte TCP headers a capture contains.

```python
import struct

ACK_FLAG = 0x10

def header(seq, ack, window, flags=ACK_FLAG):
    return struct.pack("!HHIIBBHHH", 80, 51000, seq, ack, 5 << 4, flags, window, 0, 0)

def parse(raw):
    _, _, seq, ack, offset, flags, window, _, _ = struct.unpack("!HHIIBBHHH", raw[:20])
    return {"seq": seq, "ack": ack, "flags": flags, "window": window, "payload": len(raw) - (offset >> 4) * 4}

def diagnose(headers_from_receiver):
    findings, last_ack, duplicates = [], None, 0
    for number, raw in enumerate(headers_from_receiver, 1):
        p = parse(raw)
        if p["window"] == 0:
            findings.append((number, "zero window"))
        if p["payload"] == 0 and p["ack"] == last_ack and p["window"] != 0:
            duplicates += 1
            if duplicates == 3:
                findings.append((number, f"3 duplicate ACKs: segment at {p['ack']} missing"))
        else:
            duplicates = 0
        last_ack = p["ack"]
    return findings

lossy = [header(1, ack, 500) for ack in (1000, 2000, 2000, 2000, 2000, 6000)]
slow_reader = [header(1, 1000, 500), header(1, 2000, 100), header(1, 2500, 0), header(1, 2500, 400)]
print(diagnose(lossy))           # [(5, '3 duplicate ACKs: segment at 2000 missing')]
print(diagnose(slow_reader))     # [(3, 'zero window')]
```

In the first trace, once the missing segment arrives, the ACK jumps to 6000: the later data had been held in the buffer. (Real analysers also use sequence numbers, selective ACK blocks and window updates, to avoid false alarms.)

## 7. Finding an MTU black hole

The **MTU** is the largest packet a link carries. Normally a router that cannot forward an oversized packet sends back an ICMP "too big" message. If a firewall drops that message, large packets vanish silently while small ones work. You can find the limit by **binary search** with the "do not fragment" flag set.

```python
def largest_working(probe, low=576, high=1500):
    tried = 0
    while low < high:
        middle = (low + high + 1) // 2
        tried += 1
        if probe(middle):
            low = middle
        else:
            high = middle - 1
    return low, tried

tunnel_mtu = 1420
size, tried = largest_working(lambda packet: packet <= tunnel_mtu)
print(size, tried)                  # 1420 10
print(size - 40)                    # 1380
```

Ten probes instead of nearly a thousand. With `ping`, the size option counts only the payload, so add 28 bytes (20 IPv4 plus 8 ICMP) to get the packet size. The TCP MSS for that path is the MTU minus 40 (IPv4 and TCP headers without options). A real probe can also fail through ordinary loss, so repeat each size a few times.

## 8. The delayed ACK and small writes

Two sensible optimisations can interact badly. **Nagle's algorithm** holds back a small segment while earlier data is unacknowledged. **Delayed ACK** holds back an acknowledgement, hoping to attach it to a reply. If a program writes a request in **two small pieces**, the second waits for an ACK that the other side is deliberately delaying: a pause of up to tens or hundreds of milliseconds, depending on the system.

The fix is to send the whole message in **one write**, or to disable Nagle with `TCP_NODELAY` for latency-sensitive protocols:

```python
import socket

s = socket.socket()
s.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
print(bool(s.getsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY)))    # True
s.close()
```

A clue in a capture is a regular, suspiciously round gap between a small packet and its ACK.

## 9. Three case studies

Each is illustrative. Practise the order: **symptom, measurement, explanation, fix**.

**A. "Downloads from the far region crawl."** RTT 150 ms, plenty of bandwidth, no loss. One connection reaches about 3.5 Mbit/s. That matches `65535 x 8 / 0.150` exactly, which points at a 64 KiB window. The SYNs in a capture show no window scale option after a particular firewall. Fix: stop it stripping the option.

**B. "The report page takes 8 seconds but the server says 40 ms."** The browser's network panel shows 60 small API calls one after another. At 120 ms RTT that is over 7 seconds of pure waiting. Fix: one batched endpoint, or parallel requests.

**C. "Uploads pause, then time out."** The capture at the server shows `win 0` ACKs: the server process stops reading while it writes each chunk to a slow disk. The network is innocent. Fix: the application, for example by moving the slow write off the reading path.

## 10. What changes in real systems

- HTTP/2 and HTTP/3 reuse connections and multiplex requests ([internals](../dns-http/03-http2-and-http3-internals.md)); HTTP/3 also avoids TCP's head-of-line blocking.
- Measure from where your users are; a test from inside the data centre hides RTT.
- Monitor p50, p95 and p99 per endpoint, and count retransmissions and resets.
- Network cards merge and split packets (**offloading**), so a capture on the sending host may show "impossibly" large segments or unfilled checksums.

## 11. Common mistakes

- Buying bandwidth to fix a latency problem.
- Averaging percentiles from several servers: the result is not the percentile of the whole.
- Timing only the second request, when users pay for the cold one.
- Blaming the network for a zero window.
- Probing MTU once and treating one lost packet as the limit.
- Testing on a fast local network and assuming chatty code is fine.

## 12. Two real-world examples

**Example 1: A dashboard that is fast in the office only.** It makes 40 sequential queries. In the office, with a 2 ms round trip, nobody notices; from a home connection at 80 ms the same page needs over 3 seconds. Combining the queries fixes it without touching the database.

**Example 2: A backup that uses a fraction of the link.** A nightly copy between continents runs on one TCP connection and is slow despite spare capacity. Some loss on the long path keeps the congestion window small. Several parallel streams, or a congestion control better suited to the path, use far more of the link.

## 13. Practice

1. What is the time to first byte for RTT 100 ms, think 50 ms, DNS 20 ms and TLS 1.3 on a new connection?
2. What window is needed to reach 100 Mbit/s at 80 ms RTT?
3. Using `round_trips`, how many round trips does a 100 000 byte response need if the window is capped at 10 segments?
4. Using `mathis_mbit`, by what factor does throughput fall when loss rises from 0.01 percent to 1 percent?
5. What does `diagnose` report for ACKs `1000, 1000, 1000`, and why?
6. `ping` succeeds with a payload of 1372 bytes and fails with 1373. What are the path MTU and the TCP MSS?

<details>
<summary>Solutions</summary>

1. ```python
   print(time_to_first_byte(100, 50, dns=20))       # 370
   ```
   DNS 20, two handshakes 200, request and reply 100, think 50.
2. ```python
   print(bdp_bytes(100, 80))                        # 1000000
   ```
   About 1 MB, far above 64 KiB, so window scaling is required.
3. ```python
   print(round_trips(100_000, cap=10))              # 7
   ```
   69 segments at 10 per round trip.
4. Throughput varies as `1 / sqrt(loss)`, so 100 times more loss gives 10 times less.
5. Nothing: that is only **two** duplicates after the first ACK; fast retransmit needs three.
6. The MTU is 1372 + 28 = 1400 bytes and the MSS is 1400 - 40 = 1360.

</details>

## 14. Check yourself

1. Which round trips does a new HTTPS request pay before the first byte?
2. What limits the throughput of a TCP connection even on a fast link?
3. What is the bandwidth-delay product?
4. Why can p95 look healthy while users complain?
5. What do three duplicate ACKs suggest?
6. What does a zero window tell you about where the problem is?
7. Why do large packets sometimes vanish on a VPN while small ones pass?
8. How can two small writes cause a delay?

<details>
<summary>Answers</summary>

1. DNS (if uncached), TCP, TLS and then the request itself.
2. The window divided by the RTT, and loss (which shrinks the congestion window).
3. Bandwidth times RTT: the data that must be in flight to keep the link full.
4. A fault affecting fewer than 5 percent of requests sits above p95, yet a page with many requests meets it often.
5. A segment was lost or badly reordered while later data is still arriving.
6. At the receiving application or host, which is not draining its buffer.
7. The tunnel lowers the MTU, and the ICMP message asking the sender to shrink packets is blocked.
8. Nagle holds the second write until the first is acknowledged, while delayed ACK postpones that acknowledgement.

</details>

[Back to Networking](../README.md)
