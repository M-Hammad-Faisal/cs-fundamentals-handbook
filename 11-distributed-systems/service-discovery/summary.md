# Service Discovery: One-Page Summary

## Key facts

| Question | Answer |
|---|---|
| What does service discovery do? | Maps a service name to the current healthy instances so clients need no fixed addresses. |
| Client-side or server-side discovery? | Client-side: the client picks (one hop, logic in every client). Server-side: a balancer picks (simple clients, one more hop). |
| What is a TTL registration? | The instance registers with an expiry and renews it; if it stops, the registry drops it. The TTL is the longest a client can be sent to a dead instance; use about 3 renewal intervals. |
| Why is a heartbeat not enough? | It only proves the heartbeat code runs; a zombie application still looks alive. Probe the real path. |
| What is the safe shutdown order? | Deregister, drain for the sum of the caches clients may hold, then stop. |
| How do caches combine? | Staleness is roughly the sum of every TTL and cache in the path (registry, resolver, client library). |
| What does a resolve-once client do wrong? | It never learns of changes, so a removed address keeps receiving traffic for the life of the process. |
| Why do retries need limits? | Each retry multiplies load on a failing service; use few tries, backoff with jitter and a retry budget. |
| What does a circuit breaker add? | It stops sending to an address after repeated failures and tests it again after a cooldown. |
| When use consensus for the registry? | When two views causing damage matters (leader, ownership, authoritative configuration); use gossip for fuzzy, large facts. |

## Pitfalls

- Resolving a name once at start-up and never again.
- DNS caches stacked on top of each other so staleness adds up.
- Health checks that only test the process, not the dependency it needs.
- Retrying every failure without a limit, which multiplies load during an outage.
- Killing an instance without draining it first.

## Self-check

- **What problem does a service registry solve, and what are the three questions every discovery design must answer?** Instances come and go, so the registry maps a name to the current healthy addresses. Questions: how addresses get in (registration), how the list stays true (renewal, checks, removal) and how a client uses it (selection, balancing).
- **Compare client-side and server-side discovery: who picks the instance and what does each cost?** Client-side: each client asks the registry and picks; one hop, no extra component, but every client carries the logic. Server-side: a balancer at a stable address does it; simpler clients and it can retry, but one extra hop and a component to keep available.
- **How does a TTL registration work, and why is the TTL your detection delay?** The instance registers with an expiry and must renew before it passes; the registry drops those that do not. A crashed instance stays listed until its last registration expires, so the TTL bounds how long clients can be sent to a dead address.
- **What does a heartbeat prove and not prove? Why can an active probe catch a zombie?** It proves the heartbeat code is running, not that the application can serve. A probe of the real health endpoint exercises the request path, so a deadlocked application fails it even though its heartbeat thread is fine.
- **Why does a probe produce more false evictions than a heartbeat for the same message loss?** A probe needs two messages (request and reply) to succeed and a heartbeat only one, so the chance of a miss is `1 - (1 - p)^2` against `p`; with the same strike count the probe is evicted wrongly more often.
- **What are the three steps for stopping an instance safely?** Deregister (or mark unready) so no new requests arrive, drain in-flight requests (and wait for any caches of the list to expire), then stop.
- **What does DNS-based discovery give you, and what does it not give you?** A name-to-address mapping that every client already understands, with TTL-controlled caching and optional round-robin rotation. It gives no health information, no push updates and no control over other parties' caches.
- **What does an SRV record add to an address record, and how does a client use priority and weight?** A target, a port, a priority and a weight. The client uses the group with the lowest priority number that has usable targets, then picks within it at random in proportion to weight; higher priorities are backups.
- **Why does a TTL guarantee staleness, and how does the experiment with TTLs of 5 and 60 show it?** A cached answer is not refreshed until its TTL expires, so a change can go unseen for up to the TTL. With a 5 s TTL 5 of 120 requests hit the dead instance, with 60 s 20 of 120.
- **Why does total staleness equal the sum of the caches in the path?** A client can hold an address from the application cache, which refreshed from the resolver cache, which refreshed from the registry. Each layer can keep the old answer for its own TTL after the layer below changed, so the delays add; the worst case is close to the sum.
- **What is wrong with a client that resolves a name once, and what are two fixes?** It never learns of changes, so a dead address keeps receiving a share of requests for the life of the process (half of them in the experiment). Fixes: honour the TTL in the runtime or periodically re-resolve, and set a maximum connection age (or put a proxy in front).
- **What is negative caching and how can it hide a new service?** Resolvers also cache "no such name" for a while. A client that looked up the name just before the service registered can keep seeing nothing until the negative TTL ends.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Registries, Health Checks and TTLs](01-registries-health-checks-and-ttls.md) · [DNS Discovery and Caching Pitfalls](02-dns-discovery-and-caching-pitfalls.md) · [Rolling Deploys, Retries and Circuit Breakers](03-rolling-deploys-retries-and-circuit-breakers.md)
