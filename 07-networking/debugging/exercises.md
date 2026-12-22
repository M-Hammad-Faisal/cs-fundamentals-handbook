# Network Debugging: Exercises

These problems go with the [Network Debugging lesson](README.md). Try each one before opening its solution.

The code parts use only the standard library and run on one machine.

## Problems

1. **Probe a port.** Write `probe(host, port, timeout=1.0)` returning `"open"`, `"refused"` or `"timeout"`. Test it against a port you open yourself and against a closed local port. What does each result tell you about *where* the problem is?
2. **Internet checksum.** Implement the 16-bit one's-complement checksum used by IPv4, TCP and UDP, and check it on the IPv4 header `45 00 00 73 00 00 40 00 40 11 [checksum] c0 a8 00 01 c0 a8 00 c7`, where the real checksum is `0xb861`.
3. **MSS and MTU.** Write `mss(mtu, ip_header=20, tcp_header=20)`. What is the largest TCP payload on a 1500-byte Ethernet link, and on a 1492-byte PPPoE link? Why can a too-large MTU make big downloads hang while small requests work?
4. **Timing breakdown.** A capture shows: DNS query sent at 0.000 s, DNS answer at 0.030, SYN at 0.031, SYN-ACK at 0.081, GET request sent at 0.082, first response byte at 0.382, last byte at 0.482. Compute DNS, connect, server wait (time to first byte) and download times. Where is the problem?
5. **Find retransmissions.** Given a list of `(time, seq, payload_length)` data segments from one sender, write `find_retransmissions(segments)` returning those whose sequence number was already sent.
6. **Write capture filters.** Write a tcpdump (BPF) capture filter for each: (a) HTTPS traffic to or from host 10.0.0.5, (b) only TCP SYN packets, (c) DNS traffic, (d) everything except SSH, and a Wireshark display filter for (e) TCP retransmissions, (f) HTTP responses with status 500.
7. **Climb the layers.** A user says "the website is down". List the checks you would run, in order from the bottom of the stack to the top, with one command for each.
8. **Interpret the symptom.** For each symptom name the most likely cause: (a) connection refused instantly, (b) connection times out after 30 s, (c) the page loads for small requests but large downloads stall, (d) a name works on your laptop but not on a server, (e) a connection resets after exactly 60 s idle.

<details>
<summary>Solutions</summary>

**1.**
```python
import socket

def probe(host, port, timeout=1.0):
    try:
        with socket.create_connection((host, port), timeout=timeout):
            return "open"
    except ConnectionRefusedError:
        return "refused"                      # the host answered with a reset: nothing is listening there
    except (TimeoutError, socket.timeout):
        return "timeout"                      # no answer at all: packets are being dropped (firewall, wrong route)

server = socket.socket()
server.bind(("127.0.0.1", 0))
server.listen()
open_port = server.getsockname()[1]
closed = socket.socket(); closed.bind(("127.0.0.1", 0)); closed_port = closed.getsockname()[1]; closed.close()   # a port that nobody listens on

print(probe("127.0.0.1", open_port), probe("127.0.0.1", closed_port))
server.close()
# open refused
```
**Refused** means the packet reached the machine and the operating system said nobody is listening: the network path is fine, the service is not (stopped, wrong port). **Timeout** means no answer: something is silently dropping packets (a firewall, a wrong route, a dead host). They point at completely different layers.

**2.**
```python
def internet_checksum(data: bytes) -> int:
    if len(data) % 2:
        data += b"\x00"
    total = sum((data[i] << 8) | data[i + 1] for i in range(0, len(data), 2))
    while total >> 16:
        total = (total & 0xFFFF) + (total >> 16)       # fold the carries back in
    return ~total & 0xFFFF

header = bytes.fromhex("4500 0073 0000 4000 4011 0000 c0a8 0001 c0a8 00c7".replace(" ", ""))
checksum = internet_checksum(header)
filled = header[:10] + checksum.to_bytes(2, "big") + header[12:]
print(hex(checksum), internet_checksum(filled))
# 0xb861 0
```
Computing the checksum over a header that already contains a correct checksum gives 0: that is how receivers verify it.

**3.**
```python
def mss(mtu, ip_header=20, tcp_header=20):
    return mtu - ip_header - tcp_header

print(mss(1500), mss(1492))
# 1460 1452
```
If a sender uses 1500-byte packets on a path with a smaller MTU and the "fragmentation needed" ICMP messages are blocked by a firewall, large segments vanish silently (**a path MTU black hole**) while small requests, which fit, work fine.

**4.**
```python
events = {"dns_sent": 0.000, "dns_answer": 0.030, "syn": 0.031, "syn_ack": 0.081, "request": 0.082, "first_byte": 0.382, "last_byte": 0.482}
breakdown = {
    "dns": events["dns_answer"] - events["dns_sent"],
    "connect": events["syn_ack"] - events["syn"],
    "server wait (ttfb)": events["first_byte"] - events["request"],
    "download": events["last_byte"] - events["first_byte"],
}
print({k: round(v * 1000) for k, v in breakdown.items()})
# {'dns': 30, 'connect': 50, 'server wait (ttfb)': 300, 'download': 100}
```
DNS (30 ms) and connect (50 ms, one round trip) are normal; the **300 ms wait for the first byte** is the server thinking (slow application or database), so look at the server, not the network.

**5.**
```python
def find_retransmissions(segments):
    seen, repeats = set(), []
    for time, seq, length in segments:
        if length > 0 and seq in seen:
            repeats.append((time, seq, length))
        seen.add(seq)
    return repeats

capture = [(0.00, 1000, 100), (0.01, 1100, 100), (0.02, 1200, 100), (0.30, 1100, 100), (0.31, 1300, 100)]
print(find_retransmissions(capture))
# [(0.3, 1100, 100)]
```
The segment starting at sequence 1100 was sent again 290 ms later, probably after a timeout: a sign of packet loss on the path.

**6.** (a) `tcp port 443 and host 10.0.0.5` (b) `tcp[tcpflags] & (tcp-syn) != 0 and tcp[tcpflags] & (tcp-ack) = 0` (SYN without ACK: the first packet of a connection) (c) `udp port 53 or tcp port 53` (d) `not port 22` (e) Wireshark: `tcp.analysis.retransmission` (f) Wireshark: `http.response.code == 500`. Capture filters (BPF) are applied while capturing and use a different, simpler syntax than display filters (Wireshark), which are applied afterwards to what was captured.

**7.** (1) Link: `ifconfig` or `ip link` (is the interface up, do I have a cable or Wi-Fi?). (2) IP: `ip addr` / `ping 127.0.0.1` then `ping <gateway>` (do I have an address and reach the router?). (3) DNS: `dig example.com` or `nslookup` (does the name resolve to the right address?). (4) Route: `traceroute example.com` (where do packets stop?). (5) TCP port: `nc -vz example.com 443` (is something accepting connections?). (6) TLS: `openssl s_client -connect example.com:443` (does the handshake and certificate check succeed?). (7) Application: `curl -v https://example.com/` (what status and headers come back?). Stop at the first layer that fails: that is where the problem is.

**8.** (a) Nothing listening on that port (service down or wrong port), or a firewall actively rejecting. (b) Packets silently dropped: firewall, security group, wrong route or a dead host. (c) A path MTU problem (ICMP blocked), or a middlebox mangling large packets. (d) Different DNS resolvers or a stale cache or a missing `/etc/hosts` entry on one of the machines. (e) An idle timeout in a middlebox (load balancer, NAT or firewall) closing the connection: use keep-alives shorter than the timeout.

</details>

### Why Is It Slow

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math
import random
import struct
import socket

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

def max_mbit(window_bytes, rtt_ms):
    return window_bytes * 8 / (rtt_ms / 1000) / 1e6

def bdp_bytes(mbit, rtt_ms):
    return int(mbit * 1e6 / 8 * rtt_ms / 1000)

def mathis_mbit(loss, rtt_ms, mss=1460):
    return mss * 8 / (rtt_ms / 1000) * math.sqrt(1.5) / math.sqrt(loss) / 1e6

for loss in (0.0001, 0.001, 0.01):
    print(loss, round(mathis_mbit(loss, 20), 1), round(mathis_mbit(loss, 150), 1))
# 0.0001 71.5 9.5
# 0.001 22.6 3.0
# 0.01 7.2 1.0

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

for calls in (1, 10, 50):
    print(calls, round(100 * (1 - 0.98 ** calls)))    # chance (percent) that at least one call is slow
# 1 2
# 10 18
# 50 64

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

s = socket.socket()
s.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
s.close()
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Network Debugging and Packet Capture](01-network-debugging-and-packet-capture.md) · [Why Is It Slow](02-performance-diagnosis-and-case-studies.md)
