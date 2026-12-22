# Routing: One-Page Summary

## Key facts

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

Related: [packets and subnets](../tcp-ip-osi/01-packets-addressing-and-subnets.md), [graph algorithms](../../03-algorithms/graph-algorithms/01-all-pairs-and-heuristic-shortest-paths.md).

## Pitfalls

- The longest matching prefix wins, not the lowest metric.
- Routing loops and asymmetric paths: TTL stops loops from living forever.
- Assuming BGP is secure by default: hijacks and leaks need filtering and RPKI.
- Count to infinity in distance-vector protocols (split horizon and poison reverse reduce it).
- Mixing up learning routes (the protocol) with forwarding packets (the data plane).
- Assuming the order of routes in a table matters: **the longest prefix wins**, not the first entry.
- Comparing metrics from different protocols (RIP hops against OSPF cost).
- Spreading packets of one flow over several paths and then debugging "random" retransmissions.

## Self-check

- **What is the difference between an IGP and BGP?** An IGP (OSPF, IS-IS, RIP) runs inside one organization to find cheapest paths; BGP runs between autonomous systems and selects routes by business policy.
- **How does distance-vector routing work, and why does it count to infinity?** Routers send their distance tables to neighbors and adopt `neighbor's distance + link cost` when it is better (distributed Bellman-Ford). After a failure, neighbors keep advertising routes that depended on the broken link, raising costs by one each exchange (count to infinity).
- **How does link-state routing work, and what does each router compute?** Each router floods an LSA of its own links; all routers end with the same topology database and each runs Dijkstra to compute its own shortest-path tree.
- **What is an AS path used for?** It lists the ASes a route passed through: loop prevention (reject paths containing your own ASN), path-length comparison and policy filtering.
- **State the Gao-Rexford preference and export rules.** Prefer customer routes over peer routes over provider routes; export customer routes to everyone, but export peer and provider routes only to customers (no free transit).
- **How can a more specific prefix hijack traffic, and what stops it?** Routers forward by longest prefix match, so a more specific announcement wins even if bogus; defenses are prefix filters, max-prefix limits, RPKI route origin validation and monitoring.
- **What is the difference between a RIB and a FIB?** The RIB holds every route learned from all sources; the FIB holds only the chosen next hops, laid out for fast forwarding.
- **Why does a trie lookup not get slower as the table grows?** It follows at most one node per address bit (32 for IPv4), however many prefixes exist.
- **In what order does a router compare two routes to the same prefix?** Administrative distance, then metric; full ties are used together (ECMP). Prefix length is used separately, when looking up a destination.
- **Why does ECMP hash the flow instead of alternating packets?** So all packets of one connection follow one path and arrive in order.
- **What does resilient or rendezvous hashing improve?** Only the flows on a removed path move, instead of most flows.
- **What state does a NAT keep, and what happens when it expires?** A mapping between the private address and port and the public port (per remote); after the idle timeout it is deleted and later inbound packets are dropped.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Routing Protocols](01-routing-protocols.md) · [Inside the Router](02-forwarding-nat-and-policy.md)
