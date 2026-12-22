# Network Debugging

Finding out why a connection is slow, refused or flaky: a layer-by-layer method, packet captures, and the everyday tools.

## Detailed lessons

- [Network debugging and packet capture](01-network-debugging-and-packet-capture.md): the climb-the-layers method, building and reading a pcap file from scratch, tcpdump and Wireshark filters, reading TCP conversations (retransmissions, resets), timing breakdowns and troubleshooting playbooks
- [Why is it slow?](02-performance-diagnosis-and-case-studies.md): latency budgets, window and loss limits, percentiles, duplicate ACKs and zero windows, MTU black holes and case studies

The rest of this page is the concept overview and quick reference.

## 1. The idea in plain words

"The network is broken" is not a diagnosis. Between your code and the other machine sit a name lookup, a route, firewalls, a TCP connection, encryption and an application. Debugging means **cutting that chain in half**, again and again, until one piece is left.

A plumber does the same: is water reaching the house, the kitchen, the tap? Nobody replaces the whole pipework first.

## 2. Climb the layers

| Question | Tool | If it fails |
|----------|------|-------------|
| Do I have an address and a gateway? | `ip addr`, `ifconfig` | local setup |
| Does the name resolve? | `dig name` | DNS |
| Is the host reachable, and by what path? | `ping`, `traceroute` | routing (some hosts ignore `ping`) |
| Does the port accept connections? | `nc -vz host port` | service or firewall |
| Does TLS succeed? | `openssl s_client -connect host:443 -servername host` | certificate or protocol |
| Is the answer right? | `curl -v URL` | the application |

Stop at the first failure and fix that before looking higher.

## 3. How it fails tells you where

| What you see | What happened on the wire |
|--------------|---------------------------|
| Refused, at once | your SYN got a reset back |
| Timed out, slowly | your SYN got no reply |
| Name not known | no connection was even attempted |
| Reset during a conversation | one side, or a box in between, aborted |

Python raises a different exception for each, so programs can report them properly:

```python
def explain(error):
    if isinstance(error, ConnectionRefusedError):
        return "nothing listening"
    if isinstance(error, TimeoutError):
        return "no reply: firewall, routing or wrong address"
    if isinstance(error, ConnectionResetError):
        return "aborted mid-conversation"
    return "look further"

for error in (ConnectionRefusedError(), TimeoutError(), ConnectionResetError(), OSError()):
    print(explain(error))
# nothing listening
# no reply: firewall, routing or wrong address
# aborted mid-conversation
# look further
```

## 4. Packet captures: the ground truth

Logs say what a program **believes**. A capture records what was **sent**. Every packet is a run of bytes with known positions, so it can be decoded:

```python
import struct

raw = struct.pack("!HHIIBBHHH", 51000, 443, 1000, 0, 5 << 4, 0x02, 65535, 0, 0)
src, dst, seq, ack, offset, flags, window = struct.unpack("!HHIIBBH", raw[:16])
names = [name for bit, name in ((0x02, "SYN"), (0x10, "ACK"), (0x01, "FIN"), (0x04, "RST")) if flags & bit]
print(src, dst, seq, names, len(raw))     # 51000 443 1000 ['SYN'] 20
```

In practice you let `tcpdump` or Wireshark do this. Capture only where you are authorised to, and treat capture files as secrets: they can hold passwords and tokens. Capturing at **both ends** shows what was sent but never arrived.

## 5. Slow is a different problem from broken

A slow request has to be split into phases before it can be fixed.

```python
phases = {"dns": 30, "tcp connect": 80, "tls": 80, "waiting for first byte": 450, "download": 40}
total = sum(phases.values())
worst = max(phases, key=phases.get)
print(total, worst, f"{phases[worst] / total:.0%}")    # 680 waiting for first byte 66%
```

| Large phase | Usual suspects |
|-------------|----------------|
| DNS | slow resolver, nothing cached |
| connect or TLS | distance, no connection reuse |
| first byte | slow server or database |
| download | big response, small window, loss |

`curl -w` and the browser's network panel report these phases.

## 6. The handful of TCP signals

| Signal | Meaning |
|--------|---------|
| SYN repeated | the request to connect is going unanswered |
| same data sent again | it was (or seemed) lost |
| duplicate ACKs | a gap in what arrived |
| window 0 | the receiver cannot keep up |
| RST | abort |

## 7. Intermittent faults

The hardest bugs happen sometimes. Collect **which** requests fail: one client, one server behind a balancer, one size, one time of day, or after a period of idleness. Change **one thing at a time**, and write down what you tried.

## 8. Common mistakes

- Starting at the application when a `dig` or `nc -vz` would find the cause in seconds.
- Treating a timeout and a refusal as the same thing.
- Capturing on the wrong interface and concluding that no traffic exists.
- Trusting the average latency; look at high percentiles.
- Blocking all ICMP, which breaks path MTU discovery.
- Restarting things until the symptom goes, and never learning the cause.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Connection refused (instant)? | nothing listening: the host replied with an RST |
| Connection timed out? | packets silently dropped: firewall, wrong IP, routing |
| Big requests hang, small ones work? | MTU or Path MTU Discovery problem |
| Random resets mid-connection? | idle timeout in a middlebox or mismatched keep-alive |
| Order of checks? | address, name, route, port, TLS, application |
| Slow request: first step? | break it into DNS, connect, TLS, first byte, download |
| Fat link but slow transfer? | window too small for the round trip, or packet loss |
| `win 0` in a capture? | the receiving application is not reading fast enough |
| Fine on average, users complain? | look at p99, not the mean |

Related: [TCP and UDP sockets lab](../tcp-ip-osi/02-sockets-tcp-udp-lab.md), [DNS in depth](../dns-http/02-dns-in-depth.md), [routing](../routing/README.md), [TLS and security](../tls-security/01-cryptography-and-tls-lab.md).

Back to the [part overview](../README.md).
