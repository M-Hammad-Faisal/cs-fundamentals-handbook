# Inside the Router: Longest Prefix Match, Route Choice, ECMP and NAT

**Prerequisites:** [packets, addressing and subnets](../tcp-ip-osi/01-packets-addressing-and-subnets.md) (CIDR prefixes, longest prefix match), [tries](../../02-data-structures/tries/01-tries.md) (prefix trees), [routing protocols](01-routing-protocols.md) (how routes are learned, BGP export rules). **You will learn:** how a router finds the longest matching prefix quickly with a **binary trie**; how it picks **one** route when several protocols offer the same prefix; how **ECMP** shares traffic without reordering it; how **NAT** lets many private hosts share one public address; and how BGP operators steer traffic with **local preference, prepending and communities**.

## 1. In plain words

Lesson 1 was about **learning** routes (the conversation between routers). This lesson is about **using** them, one packet at a time. Think of a sorting office:

- The **routing table** (often called the RIB, routing information base) is the big ledger of everything anyone has told the office.
- The **forwarding table** (FIB, forwarding information base) is the short list on the sorter's desk: for each address range, exactly which door to use.
- A parcel is sorted by the **most specific** label that fits: "Flat 3, 10 High Street" beats "High Street" beats "England".

## 2. Longest prefix match with a binary trie

The simple method checks every prefix and keeps the longest match. That is fine for ten routes and hopeless for around a million. A **binary trie** follows the destination address **bit by bit**: each node has a child for `0` and a child for `1`, and a node may hold a next hop. Walking down, remember the **last next hop seen**; when you cannot go further, that is the longest match. The work is at most 32 steps for IPv4, **whatever the table size**.

```python
import ipaddress

class Node:
    __slots__ = ("children", "hop")
    def __init__(self):
        self.children = [None, None]
        self.hop = None

def bits(address, length):
    value = int(address)
    return [(value >> (31 - i)) & 1 for i in range(length)]

class Trie:
    def __init__(self):
        self.root, self.nodes = Node(), 1

    def insert(self, prefix, hop):
        net = ipaddress.ip_network(prefix)
        node = self.root
        for bit in bits(net.network_address, net.prefixlen):
            if node.children[bit] is None:
                node.children[bit] = Node()
                self.nodes += 1
            node = node.children[bit]
        node.hop = hop

    def lookup(self, address):
        node, best, steps = self.root, self.root.hop, 0
        for bit in bits(ipaddress.ip_address(address), 32):
            node = node.children[bit]
            if node is None:
                break
            steps += 1
            if node.hop is not None:
                best = node.hop
        return best, steps

ROUTES = [("0.0.0.0/0", "isp"), ("10.0.0.0/8", "corp"), ("10.20.0.0/16", "dc-a"),
          ("10.20.5.0/24", "rack-5"), ("10.20.5.128/25", "rack-5b")]
fib = Trie()
for prefix, hop in ROUTES:
    fib.insert(prefix, hop)

for address in ("10.20.5.200", "10.20.5.77", "10.20.9.1", "10.99.0.1", "8.8.8.8"):
    print(address, fib.lookup(address))
# 10.20.5.200 ('rack-5b', 25)
# 10.20.5.77 ('rack-5', 24)
# 10.20.9.1 ('dc-a', 20)
# 10.99.0.1 ('corp', 9)
# 8.8.8.8 ('isp', 6)
print(fib.nodes)                                   # 26
```

The second value is how many bits were followed. `10.20.9.1` follows 20 bits (part of the way down the `10.20.5` branch), finds nothing more specific than `/16`, and falls back to the last hop it saw.

### Check it against the obvious method

A clever structure should always be tested against a simple one.

```python
import random

def linear_lookup(routes, address):
    ip = ipaddress.ip_address(address)
    matches = [(ipaddress.ip_network(p).prefixlen, hop) for p, hop in routes if ip in ipaddress.ip_network(p)]
    return max(matches)[1] if matches else None

rng = random.Random(7)
table = {"0.0.0.0/0": "default"}
while len(table) < 300:
    length = rng.randint(8, 28)
    base = (10 << 24) | rng.getrandbits(24)
    net = ipaddress.ip_network((base >> (32 - length) << (32 - length), length))
    table[str(net)] = f"hop{rng.randint(1, 4)}"
big = Trie()
for prefix, hop in table.items():
    big.insert(prefix, hop)
probes = [str(ipaddress.ip_address((10 << 24) | rng.getrandbits(24))) for _ in range(500)]
routes = list(table.items())
print(all(big.lookup(a)[0] == linear_lookup(routes, a) for a in probes))   # True
print(max(big.lookup(a)[1] for a in probes) <= 28)                          # True
```

Real routers go further: **path compression** (a radix or Patricia trie skips chains with one child), **multibit tries** (consume 8 bits per step), and on high speed hardware a **TCAM** (ternary content-addressable memory) that compares all entries at once. The idea stays the same: longest prefix wins.

## 3. Which route gets into the table?

Longest prefix match chooses between **different** prefixes. When two sources offer the **same** prefix, the router first picks one, in this order:

1. lowest **administrative distance** (how much the source is trusted: connected, static, eBGP, OSPF, RIP, iBGP);
2. then lowest **metric** within that source (OSPF cost, RIP hops);
3. if still equal, keep **all** of them for equal-cost multipath.

The distances below are Cisco's usual defaults; other vendors use different numbers for the same idea.

```python
DISTANCE = {"connected": 0, "static": 1, "ebgp": 20, "ospf": 110, "rip": 120, "ibgp": 200}

offers = [
    ("192.0.2.0/24", "rip",    2, "via R1"),
    ("192.0.2.0/24", "ospf",  20, "via R2"),
    ("192.0.2.0/24", "ospf",  20, "via R3"),
    ("192.0.2.0/24", "ospf",  30, "via R4"),
    ("198.51.100.0/24", "rip", 5, "via R1"),
    ("198.51.100.0/24", "static", 0, "via R9"),
]

def build_fib(offers):
    best = {}
    for prefix, source, metric, hop in offers:
        rank = (DISTANCE[source], metric)
        if prefix not in best or rank < best[prefix][0]:
            best[prefix] = (rank, [hop])
        elif rank == best[prefix][0]:
            best[prefix][1].append(hop)
    return {prefix: hops for prefix, (_, hops) in sorted(best.items())}

print(build_fib(offers))
# {'192.0.2.0/24': ['via R2', 'via R3'], '198.51.100.0/24': ['via R9']}
print(build_fib([o for o in offers if o[1] != "static"])["198.51.100.0/24"])   # ['via R1']
```

RIP's two hops lose to OSPF's cost 20: the numbers from different protocols are **not comparable**, which is why distance is checked first. The second print shows a **backup**: when the preferred route disappears, the next best takes over. A **floating static route** uses this on purpose (a static route given a high distance so that it only appears when the dynamic route is gone).

## 4. Equal-cost multipath (ECMP)

With two equally good next hops, a router could alternate packets between them. That would **reorder** packets of one TCP connection (which TCP may mistake for loss). Instead it **hashes the flow identifier** (source and destination address, protocol, source and destination port: the 5-tuple), so all packets of one flow take the same path.

```python
import hashlib

def flow_hash(flow):
    return int.from_bytes(hashlib.sha256(repr(flow).encode()).digest()[:4], "big")

def pick(flow, hops):
    return hops[flow_hash(flow) % len(hops)]

flows = [("10.0.0.%d" % (i % 20), "203.0.113.9", "tcp", 40000 + i, 443) for i in range(2000)]
hops = ["A", "B", "C", "D"]
load = {h: 0 for h in hops}
for flow in flows:
    load[pick(flow, hops)] += 1
print(load)                                                          # {'A': 466, 'B': 495, 'C': 504, 'D': 535}
print(len({pick(flows[0], hops) for _ in range(100)}))               # 1
moved = sum(pick(f, hops) != pick(f, hops[:3]) for f in flows)
print(moved)                                                         # 1521
```

Two lessons. First, the split is even **by number of flows**, not by bytes: one huge "elephant" flow still sits on one link. Second, removing one of four paths moved about three quarters of the flows, although only about a quarter were on the removed path, because `hash % n` changes for almost everyone. **Resilient hashing** (the idea behind [consistent hashing](../../02-data-structures/hash-tables/03-dict-set-internals-and-bloom-filters.md)) moves only the flows that lost their path:

```python
def rendezvous(flow, hops):
    return max(hops, key=lambda h: hashlib.sha256(f"{h}|{flow}".encode()).digest())

on_removed = sum(rendezvous(f, hops) == "D" for f in flows)
moved = sum(rendezvous(f, hops) != rendezvous(f, hops[:3]) for f in flows)
print(on_removed, moved, on_removed == moved)                        # 501 501 True
```

## 5. NAT: many private hosts behind one public address

Private ranges (`10/8`, `172.16/12`, `192.168/16`) are not routed on the public internet. A **NAT** (network address translation) router rewrites the **source address and port** of outgoing packets to its own public address and a free port, and remembers the mapping so replies can be rewritten back. Using ports this way is called NAPT or PAT, and it is what home routers do.

```python
class Nat:
    def __init__(self, public_ip, first_port=40000, idle_timeout=60):
        self.public_ip, self.next_port, self.idle = public_ip, first_port, idle_timeout
        self.out = {}          # (private_ip, private_port, remote) -> public_port
        self.back = {}         # (public_port, remote) -> (private_ip, private_port)
        self.seen = {}         # public_port -> time last used
        self.forwards = {}     # public_port -> (private_ip, private_port)

    def outbound(self, now, src, sport, remote):
        self.expire(now)
        key = (src, sport, remote)
        if key not in self.out:
            self.out[key] = self.next_port
            self.back[(self.next_port, remote)] = (src, sport)
            self.next_port += 1
        port = self.out[key]
        self.seen[port] = now
        return (self.public_ip, port)

    def inbound(self, now, remote, public_port):
        self.expire(now)
        if (public_port, remote) in self.back:
            self.seen[public_port] = now
            return self.back[(public_port, remote)]
        return self.forwards.get(public_port)          # None means: drop

    def expire(self, now):
        for key, port in list(self.out.items()):
            if now - self.seen[port] > self.idle:
                del self.out[key], self.back[(port, key[2])], self.seen[port]

nat = Nat("203.0.113.5")
server = ("198.51.100.7", 443)
print(nat.outbound(0, "192.168.1.10", 51000, server))    # ('203.0.113.5', 40000)
print(nat.outbound(1, "192.168.1.11", 51000, server))    # ('203.0.113.5', 40001)
print(nat.inbound(2, server, 40000))                     # ('192.168.1.10', 51000)
print(nat.inbound(3, ("192.0.2.66", 443), 40000))        # None
print(nat.inbound(100, server, 40000))                   # None
print(nat.outbound(101, "192.168.1.10", 51000, server))  # ('203.0.113.5', 40002)
```

Read the results:

- Two hosts used the **same private port**; the NAT gave them different public ports.
- A stranger sending to port 40000 is dropped: there is no mapping for that remote. This side effect is why NAT feels like a firewall (it is **not** a substitute for one).
- After 60 idle seconds the mapping **expired**, so a late reply was dropped. This is the classic "my idle connection died" bug; TCP keepalives or application heartbeats keep the entry alive.
- Real NATs differ in how strict they are about the remote address, which is why peer-to-peer software needs tricks such as **STUN** and relay servers. The strict rule above is one common behaviour, not the only one.

**Port forwarding** is a mapping you create by hand so outsiders can reach a server inside:

```python
nat.forwards[8080] = ("192.168.1.20", 80)
print(nat.inbound(102, ("192.0.2.66", 50000), 8080))     # ('192.168.1.20', 80)
print(nat.inbound(102, ("192.0.2.66", 50000), 22))       # None
```

A real NAT also rewrites the IP and transport checksums, because they cover the addresses and ports. **CGNAT** (carrier-grade NAT) is the same trick run by an ISP, so your home router's "public" address may itself be private. IPv6 has enough addresses that NAT is normally unnecessary; a firewall still is necessary.

## 6. BGP policy knobs

[Lesson 1](01-routing-protocols.md) showed the business rules (customer over peer over provider). Operators have three more everyday tools:

| Tool | Set by | Steers | Effect |
|------|--------|--------|--------|
| **Local preference** | the receiving AS | **outbound** traffic | higher wins, checked before path length |
| **AS path prepending** | the announcing AS | **inbound** traffic | repeat your own AS number to look further away |
| **Community** | tag attached to a route | whatever the neighbour agreed | "do not export to X", "lower preference", "blackhole" |

```python
def best_route(routes, local_pref):
    def key(r):
        return (-local_pref.get(r["from"], 100), len(r["path"]), r["from"])
    return min(routes, key=key)

# AS 65000 hears the same prefix (originated by AS 64500) from two providers
via_one = {"from": "ISP1", "path": [64601, 64500]}
via_two = {"from": "ISP2", "path": [64602, 64603, 64500]}

print(best_route([via_one, via_two], {})["from"])                     # ISP1
print(best_route([via_one, via_two], {"ISP2": 200})["from"])          # ISP2
prepended = {"from": "ISP1", "path": [64601, 64500, 64500, 64500]}
print(best_route([prepended, via_two], {})["from"])                   # ISP2
print(best_route([prepended, via_two], {"ISP1": 200})["from"])        # ISP1
```

The last line is the important one: **prepending is only a hint**. A network that sets a higher local preference ignores your longer path. To shift inbound traffic more firmly, you can announce a **more specific** prefix to one provider (longest prefix match overrides all BGP preferences), at the cost of adding entries to everybody's table.

Communities are strings of agreed meaning. A provider publishes a list; you tag your route, and it acts:

```python
def export(route, neighbour):
    if f"no-export-to:{neighbour}" in route["communities"]:
        return None
    return {**route, "path": [64700] + route["path"]}

route = {"path": [65000], "communities": {"no-export-to:PeerB"}}
print(export(route, "PeerA")["path"])       # [64700, 65000]
print(export(route, "PeerB"))               # None
```

(The `no-export-to:` names here are invented for the example; real communities are numbers whose meaning each operator documents.)

## 7. What changes in real systems

- **Control plane and data plane are separate.** A CPU runs the protocols and builds the RIB; dedicated chips forward packets using the FIB. A busy control plane can lag while forwarding continues.
- **FIB space is limited.** Routers merge adjacent prefixes with the same next hop (aggregation) and can run out of hardware slots as the internet table grows.
- **Hash polarisation:** if every layer of a data centre uses the same hash on the same fields, one layer's choice decides the next and links stay empty. Switches mix a per-device seed into the hash.
- **NAT state is a resource:** ports and table entries run out on busy gateways, and new connections then fail while old ones work.
- **Cloud networks** hide routers behind "route tables" and "NAT gateways", but the rules above (longest prefix match, default route, stateful translation) still explain their behaviour.

## 8. Common mistakes

- Assuming the order of routes in a table matters: **the longest prefix wins**, not the first entry.
- Comparing metrics from different protocols (RIP hops against OSPF cost).
- Spreading packets of one flow over several paths and then debugging "random" retransmissions.
- Expecting ECMP to balance **bytes**: it balances flows.
- Treating NAT as a security policy.
- Forgetting that NAT mappings expire, so idle long-lived connections die silently.
- Relying on AS path prepending to control inbound traffic when the neighbour uses local preference.

## 9. Two real-world examples

**Example 1: A VPN that captures only some traffic.** A laptop has a default route via Wi-Fi and, after connecting a VPN, a route for `10.0.0.0/8` via the tunnel. Traffic to internal addresses goes through the tunnel and everything else goes direct, purely by longest prefix match ("split tunnelling"). If the home network also uses a `10.x` subnet, its more specific route wins and some internal services become unreachable.

**Example 2: A chat app that drops after a few quiet minutes.** Users behind a mobile carrier stop receiving messages although the app still shows "connected". The carrier NAT expired the idle mapping, so the server's packets are dropped. The fix is an application heartbeat shorter than the timeout, plus reconnect with backoff (see [APIs and real time](../apis-realtime/01-rest-apis-and-websockets-lab.md)).

## 10. Practice

1. Using `ROUTES`, what are the next hops for `10.20.5.127` and `10.20.5.128`? Explain the difference.
2. Add a route `10.20.5.200/32` with hop `test-host`. Which lookups change, and how many steps does that lookup take?
3. Write `aggregate(prefixes)` that merges prefixes sharing a next hop, using `ipaddress.collapse_addresses`, and apply it to four adjacent `/26` blocks.
4. Offers for one prefix are: iBGP, OSPF cost 10, eBGP. Which wins? What if the eBGP session drops?
5. A NAT has one public address and one remote server address and port. Using ports 1024 to 65535, how many simultaneous connections to that server can it map, and why can it map more if the remotes differ?
6. You want most inbound traffic on provider A. Name two ways to encourage it, and say which is stronger and what it costs.

<details>
<summary>Solutions</summary>

1. ```python
   print(fib.lookup("10.20.5.127")[0], fib.lookup("10.20.5.128")[0])   # rack-5 rack-5b
   ```
   `10.20.5.128/25` covers `.128` to `.255`; `.127` falls back to the `/24`.
2. ```python
   fib.insert("10.20.5.200/32", "test-host")
   print(fib.lookup("10.20.5.200"))        # ('test-host', 32)
   print(fib.lookup("10.20.5.201")[0])     # rack-5b
   ```
   Only that one address changes; it needs all 32 steps.
3. ```python
   def aggregate(prefixes):
       return [str(n) for n in ipaddress.collapse_addresses(ipaddress.ip_network(p) for p in prefixes)]

   print(aggregate(["10.1.0.0/26", "10.1.0.64/26", "10.1.0.128/26", "10.1.0.192/26"]))   # ['10.1.0.0/24']
   ```
4. eBGP (distance 20) beats OSPF (110) and iBGP (200). If the eBGP session drops, OSPF cost 10 takes over.
5. 64,512 ports (65535 minus 1024 plus 1). A mapping is identified by public port **and** remote, so a NAT may reuse a public port for a different remote address or port. Many do; the simple class above hands out a fresh port each time.
6. Prepend your AS on the announcement to provider B (a hint that others can override), or announce more specific prefixes only via A (stronger, because longest prefix match beats preference, but it enlarges the global table and A's failure needs the covering prefix to still be announced through B).

</details>

## 11. Check yourself

1. What is the difference between a RIB and a FIB?
2. Why does a trie lookup not get slower as the table grows?
3. In what order does a router compare two routes to the same prefix?
4. Why does ECMP hash the flow instead of alternating packets?
5. What does resilient or rendezvous hashing improve?
6. What state does a NAT keep, and what happens when it expires?
7. Why does local preference override AS path prepending?

<details>
<summary>Answers</summary>

1. The RIB holds every route learned from all sources; the FIB holds only the chosen next hops, laid out for fast forwarding.
2. It follows at most one node per address bit (32 for IPv4), however many prefixes exist.
3. Administrative distance, then metric; full ties are used together (ECMP). Prefix length is used separately, when looking up a destination.
4. So all packets of one connection follow one path and arrive in order.
5. Only the flows on a removed path move, instead of most flows.
6. A mapping between the private address and port and the public port (per remote); after the idle timeout it is deleted and later inbound packets are dropped.
7. Local preference is compared before AS path length in the BGP decision process, so a longer path never matters if preference differs.

</details>

[Back to Networking](../README.md)
