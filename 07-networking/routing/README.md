# Routing

How routers learn where networks are, how they choose a next hop for each packet, and how the internet's thousands of independent networks stay connected.

## Detailed lessons

- [Routing protocols: distance vector, link state and BGP](01-routing-protocols.md): RIP-style distance vector and count-to-infinity, OSPF-style link state with LSA flooding, BGP path-vector with customer/peer/provider policy, prefix hijacks and RPKI, all as verified simulations
- [Forwarding, route choice, ECMP and NAT](02-forwarding-nat-and-policy.md): longest prefix match with a binary trie, picking between routes, flow hashing, NAT and BGP policy knobs

The rest of this page is the concept overview and quick reference.

## 1. The idea in plain words

The internet is a huge postal system with no central map. Each **router** is a sorting office that only needs to answer one question: "given this destination, which neighbour do I hand it to next?" No router has to know the whole journey. If every one of them makes a sensible local choice, the parcel arrives.

Two jobs are involved, and it helps to keep them apart:

| Job | Question | Speed | Where |
|-----|----------|-------|-------|
| **Routing** (control plane) | what paths exist, and which are best? | changes now and then | protocols running on the router |
| **Forwarding** (data plane) | where does **this** packet go now? | per packet, very fast | the forwarding table |

## 2. The forwarding decision: longest prefix match

A route says "addresses in this block go to that neighbour". Blocks can overlap, and the **most specific** one wins.

```python
import ipaddress

table = [("0.0.0.0/0", "internet"), ("10.0.0.0/8", "company"), ("10.1.2.0/24", "printer room")]

def next_hop(destination):
    ip = ipaddress.ip_address(destination)
    matches = [(ipaddress.ip_network(p), hop) for p, hop in table if ip in ipaddress.ip_network(p)]
    return max(matches, key=lambda m: m[0].prefixlen)[1]

print(next_hop("10.1.2.9"))     # printer room
print(next_hop("10.7.7.7"))     # company
print(next_hop("8.8.8.8"))      # internet
```

`0.0.0.0/0` is the **default route**: it matches everything, so it is used only when nothing more specific does. [Lesson 2](02-forwarding-nat-and-policy.md) makes this lookup fast with a trie.

## 3. Where the routes come from

- **Connected:** the router's own interfaces.
- **Static:** typed in by a person. Simple, but it does not work out a new path by itself when something fails.
- **Dynamic:** learned from other routers by a protocol, and recalculated when links change.

An **autonomous system (AS)** is a network run under one routing policy. Protocols used inside an AS are **IGPs** (interior gateway protocols: RIP, OSPF, IS-IS); between ASes the protocol is **BGP**.

## 4. Three families of protocol

| Family | What a router says | Analogy | Example |
|--------|--------------------|---------|---------|
| **Distance vector** | "I can reach X at cost c" (to neighbours) | directions passed on by word of mouth | RIP |
| **Link state** | "these are my own links" (to everyone) | everyone gets the same map and plans for themselves | OSPF, IS-IS |
| **Path vector** | "I can reach X through this list of networks" | a travel itinerary you can accept or refuse | BGP |

Distance vector in three lines: take your neighbour's cost, add the cost of the link to that neighbour, and keep the result if it is cheaper.

```python
my_cost = {"X": 9}
neighbour_says = {"X": 3, "Y": 4}
link_cost = 2
for destination, cost in neighbour_says.items():
    my_cost[destination] = min(my_cost.get(destination, 16), link_cost + cost)
print(my_cost)    # {'X': 5, 'Y': 6}
```

It is simple, but bad news spreads slowly: two routers can keep believing each other's stale route, raising the cost step by step (**count to infinity**). Link state avoids rumours by sharing facts, after which every router runs Dijkstra itself ([graph algorithms](../../02-data-structures/graphs/02-graph-algorithms.md)).

## 5. BGP and business policy

Between organisations the best path is not necessarily the shortest one. It is the one that **makes business sense**.

| Route learned from | Preference | Tell it to |
|--------------------|------------|------------|
| customer (pays you) | highest | everyone |
| peer (free swap) | middle | your customers only |
| provider (you pay) | lowest | your customers only |

The **AS path** carried with each route stops loops (a router rejects a route containing its own AS number) and breaks ties (shorter is preferred, after policy).

```python
my_asn = 65000
for path in ([64601, 64500], [64602, 65000, 64500]):
    print(path, "reject (loop)" if my_asn in path else "accept")
# [64601, 64500] accept
# [64602, 65000, 64500] reject (loop)
```

## 6. Trust and failure

BGP largely believes what neighbours announce. A wrong or malicious announcement, especially of a **more specific** prefix, can pull traffic away from its owner. Defences are **prefix filters**, **max-prefix limits**, **RPKI** origin validation (a signed statement of which AS may originate a prefix) and monitoring. None of them is complete on its own.

## 7. Sharing paths and addresses

- **ECMP** (equal-cost multipath): several equally good next hops; a hash of the flow keeps each connection on one of them.
- **Anycast:** the same prefix announced from many places; routing takes each client to one that is near in network terms (used by DNS and CDNs).
- **NAT** (network address translation): a router rewrites private addresses and ports to its public address, and remembers the mapping for replies. Mappings expire when idle.

## 8. Where you meet routing

| Situation | What to look at |
|-----------|-----------------|
| Home network | one default route, plus NAT |
| VPN | extra routes that are more specific than the default |
| Cloud network | route tables, internet and NAT gateways, peering |
| Data centre | link state or BGP, with heavy use of ECMP |
| "The site is down for some people" | BGP announcements, seen through a public looking glass |

Commands worth knowing: `ip route` (Linux), `netstat -rn` (macOS), `traceroute` or `mtr`.

## 9. Common mistakes

- Thinking routers choose the **fastest** path. They follow costs and policy, neither of which is measured delay by default.
- Forgetting that the longest prefix wins over everything else in a lookup.
- Assuming the return path is the same as the outgoing path: internet routing is often **asymmetric**.
- Believing that a route in the table guarantees traffic gets through (firewalls and filters still apply).
- Treating NAT as a firewall.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Distance vector: example, what a router knows, weakness | RIP; distances via neighbours; count to infinity and slow convergence |
| Link state: example, what a router knows, weakness | OSPF, IS-IS; the whole topology (runs Dijkstra); more CPU and memory (use areas) |
| Path vector: example, what a router knows, weakness | BGP; full AS paths per prefix; trust problems (hijacks and leaks without filters or RPKI) |
| How is a next hop chosen for a packet? | longest prefix match, with `0.0.0.0/0` as the fallback |
| Two sources offer the same prefix? | lowest administrative distance, then lowest metric; full ties can use ECMP |
| BGP preference and export rule? | customer over peer over provider; only customer (and own) routes go to everyone |
| What stops BGP loops? | a router rejects a path that contains its own AS number |
| Why does ECMP hash flows? | to keep each connection's packets in order |
| What does NAT do? | maps a private address and port to a public port and back, until the mapping expires |

Related: [packets and subnets](../tcp-ip-osi/01-packets-addressing-and-subnets.md), [shortest paths](../../03-algorithms/graph-algorithms/01-all-pairs-and-heuristic-shortest-paths.md), [tries](../../02-data-structures/tries/01-tries.md).

Back to the [part overview](../README.md).
