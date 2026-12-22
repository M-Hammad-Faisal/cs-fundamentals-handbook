# Virtual Networks: CIDR, Subnets, Route Tables And NAT

**Prerequisites:** [packets, addressing and subnets](../../07-networking/tcp-ip-osi/01-packets-addressing-and-subnets.md) and [forwarding, NAT and policy](../../07-networking/routing/02-forwarding-nat-and-policy.md). **You will learn:** how to plan a private address range, cut it into subnets across zones, decide where packets go with route tables, and give private machines outbound access with NAT. You will simulate each with the standard library.

## 1. In plain words

A **virtual network** (often called a VPC or VNet) is your own private network drawn in software on the provider's hardware. You pick its address range, divide it into **subnets**, and write rules about where traffic may go.

Analogy: an office building. The network is the building, each subnet is a floor, the route table is the signpost by the lifts, and NAT is the mail room that posts letters with the building's address instead of your desk number.

A **public subnet** is one whose route table has a path to the internet through an internet gateway. A **private subnet** has no such path. The name is about routing, not about a setting on the machine.

## 2. CIDR in practice

`10.0.0.0/16` means the first 16 bits are fixed and the rest are free, so there are 2^16 addresses. Python's `ipaddress` does the arithmetic.

```python
import ipaddress

vpc = ipaddress.ip_network("10.0.0.0/16")
print(vpc.num_addresses, vpc.netmask, vpc[0], vpc[-1])
# 65536 255.255.0.0 10.0.0.0 10.0.255.255
print(ipaddress.ip_address("10.0.200.7") in vpc, ipaddress.ip_address("10.1.0.1") in vpc)
# True False
```

Private address ranges set aside for internal networks are `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16` (RFC 1918).

### Planning subnets

Cut the range into equal pieces, one per zone and tier, and leave space for growth. (One subnet per zone is the AWS model; Azure and Google Cloud subnets can span zones.)

```python
blocks = list(vpc.subnets(new_prefix=20))
print(len(blocks))
# 16
plan = {}
names = [f"{tier}-{zone}" for tier in ("public", "private", "data") for zone in "abc"]
for name, block in zip(names, blocks):
    plan[name] = block
for name, block in plan.items():
    print(f"{name:<10} {str(block):<15} {block.num_addresses}")
# public-a   10.0.0.0/20     4096
# public-b   10.0.16.0/20    4096
# public-c   10.0.32.0/20    4096
# private-a  10.0.48.0/20    4096
# private-b  10.0.64.0/20    4096
# private-c  10.0.80.0/20    4096
# data-a     10.0.96.0/20    4096
# data-b     10.0.112.0/20   4096
# data-c     10.0.128.0/20   4096
```

Nine subnets use 9 of the 16 blocks, leaving 7 free.

### Usable addresses

Providers reserve a few addresses in every subnet for their own use (often around five, but check yours). So a tiny subnet is mostly overhead:

```python
def usable(prefix, reserved=5):
    return max(0, 2 ** (32 - prefix) - reserved)

for prefix in (28, 24, 20):
    print(f"/{prefix}", usable(prefix))
# /28 11
# /24 251
# /20 4091
```

### Overlap

Two networks with overlapping ranges cannot be joined cleanly, because an address would mean two different places. Choose distinct ranges from the start.

```python
office = ipaddress.ip_network("10.0.8.0/22")
lab = ipaddress.ip_network("10.20.0.0/16")
print(vpc.overlaps(office), vpc.overlaps(lab))
# True False
```

## 3. Route tables

Each subnet uses a **route table**: a list of `destination -> target` entries. For each packet the **most specific** matching entry (longest prefix) wins. The local entry for the network's own range lets subnets reach each other.

```python
def next_hop(table, address):
    ip = ipaddress.ip_address(address)
    matches = [(ipaddress.ip_network(cidr), target) for cidr, target in table
               if ip in ipaddress.ip_network(cidr)]
    if not matches:
        return "drop (no route)"
    return max(matches, key=lambda m: m[0].prefixlen)[1]

public_table = [("10.0.0.0/16", "local"), ("0.0.0.0/0", "internet-gateway")]
private_table = [("10.0.0.0/16", "local"), ("10.20.0.0/16", "peering"), ("0.0.0.0/0", "nat-gateway")]
data_table = [("10.0.0.0/16", "local")]

for address in ("10.0.33.9", "10.20.4.4", "93.184.216.34"):
    print(f"{address:<14}", "public:", next_hop(public_table, address),
          "| private:", next_hop(private_table, address),
          "| data:", next_hop(data_table, address))
# 10.0.33.9      public: local | private: local | data: local
# 10.20.4.4      public: internet-gateway | private: peering | data: drop (no route)
# 93.184.216.34  public: internet-gateway | private: nat-gateway | data: drop (no route)
```

The data subnet has no default route, so it cannot reach the internet at all.

## 4. Internet gateway and public addresses

To be reachable from the internet a machine needs **all** of these:

1. a public address (or a load balancer in front),
2. a subnet whose route table sends `0.0.0.0/0` to an internet gateway,
3. filtering rules that allow the traffic (next lesson).

```python
def reachable_from_internet(machine, table, allowed_ports, port):
    reasons = []
    if not machine.get("public_ip"):
        reasons.append("no public address")
    if ("0.0.0.0/0", "internet-gateway") not in table:
        reasons.append("no route to an internet gateway")
    if port not in allowed_ports:
        reasons.append(f"port {port} blocked")
    return reasons or ["reachable"]

print(reachable_from_internet({"public_ip": "203.0.113.10"}, public_table, {443}, 443))
# ['reachable']
print(reachable_from_internet({}, private_table, {443}, 443))
# ['no public address', 'no route to an internet gateway']
```

This list is a useful debugging order when "I cannot connect".

## 5. NAT: outbound only

Private machines often need to download updates or call an API. A **NAT gateway** sits in a public subnet and rewrites the source address of outgoing packets to its own public address, remembering each connection so replies can be sent back.

```python
class Nat:
    def __init__(self, public_ip, first_port=1024, ports=64512):
        self.public_ip = public_ip
        self.next_port = first_port
        self.limit = first_port + ports
        self.out, self.back = {}, {}

    def outbound(self, src_ip, src_port, dst_ip, dst_port):
        key = (src_ip, src_port, dst_ip, dst_port)
        if key not in self.out:
            if self.next_port >= self.limit:
                raise RuntimeError("out of ports")
            self.out[key] = self.next_port
            self.back[(self.next_port, dst_ip, dst_port)] = (src_ip, src_port)
            self.next_port += 1
        return self.public_ip, self.out[key]

    def inbound(self, src_ip, src_port, public_port):
        return self.back.get((public_port, src_ip, src_port), "dropped: nobody asked for this")

nat = Nat("203.0.113.5")
print(nat.outbound("10.0.16.4", 50000, "93.184.216.34", 443))
# ('203.0.113.5', 1024)
print(nat.outbound("10.0.32.8", 50000, "93.184.216.34", 443))
# ('203.0.113.5', 1025)
print(nat.inbound("93.184.216.34", 443, 1025))
# ('10.0.32.8', 50000)
print(nat.inbound("198.51.100.9", 443, 1025))
# dropped: nobody asked for this
```

Two machines used the same source port and NAT kept them apart. An unsolicited packet is dropped, which is why NAT permits outbound connections without permitting inbound ones. NAT is a side effect of address sharing, **not** a replacement for firewall rules.

### Port exhaustion

One public address has a limited number of ports, so very many simultaneous connections to the same destination can run out.

```python
small = Nat("203.0.113.5", ports=3)
for i in range(4):
    try:
        print(small.outbound("10.0.16.4", 40000 + i, "93.184.216.34", 443)[1])
    except RuntimeError as error:
        print(error)
# 1024
# 1025
# 1026
# out of ports
```

Cures: reuse connections, add public addresses, or avoid NAT for that destination with a private endpoint.

This simplified class hands out a new port for every connection; real gateways can reuse a port for different destinations.

## 6. Connecting networks

| Method | What it does | Note |
|--------|--------------|------|
| **Peering** | joins two virtual networks | usually not transitive: A-B and B-C does not give A-C |
| **Hub (transit) gateway** | many networks attach to one router | central place for routes |
| **VPN** | encrypted tunnel over the internet | quick to set up |
| **Dedicated link** | private circuit to the provider | steadier, takes longer to arrange |

```python
peers = {("app", "shared"), ("shared", "data")}

def can_talk(a, b):
    return (a, b) in peers or (b, a) in peers

print(can_talk("app", "shared"), can_talk("app", "data"))
# True False
```

## 7. What changes in real systems

- With zonal NAT gateways, one per zone avoids losing outbound access when another zone fails, and avoids cross-zone traffic charges. AWS also offers a regional NAT gateway that spans zones.
- IPv6 addresses are plentiful, so NAT is less necessary there; outbound-only gateways serve the same purpose.
- Address plans are agreed across a whole organisation before anyone creates a network.
- Flow logs record accepted and rejected connections and are the first place to look.

## 8. Common mistakes

- A range so small that autoscaling runs out of addresses.
- Using the same `10.0.0.0/16` everywhere and then needing to peer them.
- Calling a subnet private while its table has a route to an internet gateway.
- Putting the NAT gateway in a private subnet, where it has no way out.
- Forgetting return routes: traffic needs a path **both** ways.
- Assuming peering is transitive.

## 9. Two real-world examples

**Example 1: A three-tier web application.** A load balancer sits in public subnets, application servers in private ones, and the database in data subnets with only a local route. An attacker on the internet has no path to the database.

**Example 2: A failed rollout.** New machines could not download their packages. Their subnet used a route table without a default route to the NAT gateway; adding the route fixed it. The machines themselves were fine.

## 10. Practice

1. How many `/24` subnets fit in a `/16`, and how many addresses in each?
2. Is `172.20.5.1` inside `172.16.0.0/12`?
3. With `private_table`, where does a packet to `10.20.1.1` go, and why not to `nat-gateway`?
4. Split `10.0.0.0/24` into four equal subnets and list them.
5. A NAT gateway receives a packet for port 1024 from an address it never contacted. What happens?
6. Networks `10.0.0.0/16` and `10.0.128.0/17` need peering. What is the problem?

<details>
<summary>Solutions</summary>

1. 256 subnets of 256 addresses:
   ```python
   print(len(list(ipaddress.ip_network("10.0.0.0/16").subnets(new_prefix=24))), 2 ** 8)
   # 256 256
   ```
2. Yes:
   ```python
   print(ipaddress.ip_address("172.20.5.1") in ipaddress.ip_network("172.16.0.0/12"))
   # True
   ```
3. To `peering`, because `/16` is more specific than `/0`.
   ```python
   print(next_hop(private_table, "10.20.1.1"))
   # peering
   ```
4. Use `new_prefix=26`:
   ```python
   print([str(n) for n in ipaddress.ip_network("10.0.0.0/24").subnets(new_prefix=26)])
   # ['10.0.0.0/26', '10.0.0.64/26', '10.0.0.128/26', '10.0.0.192/26']
   ```
5. It is dropped: there is no matching entry.
6. The second range is inside the first, so they overlap and cannot be routed unambiguously.

</details>

## 11. Check yourself

1. What makes a subnet public?
2. How does a router choose between two matching routes?
3. Why leave unused blocks in an address plan?
4. What does a NAT gateway remember, and why?
5. Why can NAT run out of ports?
6. Is peering transitive?
7. Which three things must be true for a machine to be reachable from the internet?
8. With zonal NAT gateways, why use one per zone?

<details>
<summary>Answers</summary>

1. Its route table sends internet traffic to an internet gateway.
2. The longest (most specific) prefix wins.
3. For new tiers or zones; resizing later is hard.
4. The mapping from public port to private address and port, so replies reach the right machine.
5. Each connection to a destination uses a port, and there are about 65 thousand per address (providers can set lower limits: an AWS NAT gateway documents 55,000 simultaneous connections per unique destination for each address).
6. Usually not.
7. A public address (or balancer), a route to an internet gateway, and filtering that allows the traffic.
8. To survive a zone failure and avoid cross-zone traffic.

</details>

[Back to Cloud And DevOps](../README.md)
