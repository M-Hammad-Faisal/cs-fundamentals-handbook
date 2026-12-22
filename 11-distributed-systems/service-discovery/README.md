# Service Discovery

Machines in a cluster come and go all day, so clients cannot keep a fixed list of server addresses. **Service discovery** is how a client finds the current, healthy instances of a service: a registry that holds the list, rules for keeping it true, and clients that use it sensibly even when it is a little out of date.

## Detailed lessons

- [Registries, health checks and TTLs](01-registries-health-checks-and-ttls.md): client-side and server-side discovery, TTL registrations, heartbeats versus probes, deregistration and draining, load balancing
- [DNS discovery and caching pitfalls](02-dns-discovery-and-caching-pitfalls.md): DNS and SRV records, stale instances from TTL caching, caches that add up, resolve-once clients, gossip versus consensus for the registry
- [Rolling deploys, retries and circuit breakers](03-rolling-deploys-retries-and-circuit-breakers.md): a worked deploy failure, the right shutdown order, retry storms, circuit breakers and Kubernetes-style endpoints

The rest of this page is the concept overview and quick reference.

## 1. The problem

Say the `orders` service needs to call `billing`. Today `billing` runs on three machines. Tomorrow a deploy replaces them, next week autoscaling adds two more, and at 3 am one crashes. If `orders` has `10.0.0.1` in its configuration it breaks on the first change.

Discovery answers three questions:

1. **How does an instance announce itself?** (registration)
2. **How does the list stay true?** (renewal, health checks, removal)
3. **How does a client use the list?** (lookup, selection, retries)

**Everyday analogy:** a restaurant's list of staff on shift. Staff sign in, tick the sheet regularly, are crossed off if they stop ticking, and customers ask the manager who is free. Good discovery is about the sheet being *roughly right and recoverable when wrong*, not perfectly right.

## 2. The pieces

| Piece | Role | Examples |
|---|---|---|
| **Service name** | Stable handle clients use | `billing.internal`, a Kubernetes Service name |
| **Instance** | One running copy, with an address and port | A VM, a container, a pod |
| **Registry** | Maps name to current healthy instances | Consul, etcd, ZooKeeper, Eureka, DNS, Kubernetes endpoints |
| **Health signal** | Tells the registry which instances may receive traffic | Heartbeats, probes, readiness checks |
| **Client or balancer** | Looks up the list and picks an instance | A client library, a proxy, a cloud load balancer |

Two ways to split the work:

- **Client-side discovery:** the client asks the registry and picks an instance itself. One network hop, but every client needs the logic.
- **Server-side discovery:** the client calls a stable load balancer address; the balancer consults the registry and forwards. Simple clients, one more hop and one more component that must stay up.

## 3. Keeping the list true: TTLs

The most common design is a **TTL registration**: an instance registers with an expiry and must **renew** it before it runs out; the registry forgets anyone who stops. This is a lease on an address.

```python
class Registry:
    def __init__(self, ttl):
        self.ttl, self.entries = ttl, {}

    def renew(self, address, now):
        self.entries[address] = now + self.ttl

    def healthy(self, now):
        return sorted(a for a, expires in self.entries.items() if expires > now)

reg = Registry(ttl=6)
for t in range(0, 13, 3):                       # .1 renews every 3 ticks; .2 crashes after t=3
    reg.renew("10.0.0.1", t)
    if t <= 3:
        reg.renew("10.0.0.2", t)
for now in (4, 8, 9, 10):
    print(f"t={now:>2}", reg.healthy(now))
# t= 4 ['10.0.0.1', '10.0.0.2']
# t= 8 ['10.0.0.1', '10.0.0.2']
# t= 9 ['10.0.0.1']
# t=10 ['10.0.0.1']
```

The crashed `.2` stays in the list until its last registration runs out (`t=9`). The **TTL is the detection delay**: the longest a client can be sent to a dead address. The renewal interval should be a fraction of the TTL so a few lost renewals do not evict a healthy instance:

```python
import math

print(f"{'ttl':>4} {'renew every':>11} {'lost renewals tolerated':>24} {'worst-case detection':>21}")
#  ttl renew every  lost renewals tolerated  worst-case detection
for ttl, interval in ((3, 3), (6, 3), (9, 3), (15, 5)):
    tolerated = math.ceil(ttl / interval) - 2
    print(f"{ttl:>4} {interval:>11} {max(tolerated, 0):>24} {ttl:>19} s")
#    3           3                        0                   3 s
#    6           3                        0                   6 s
#    9           3                        1                   9 s
#   15           5                        1                  15 s
```

About three renewal intervals per TTL is the usual starting point: a TTL equal to the interval tolerates nothing, two intervals still tolerate no lost renewal, three tolerate one and four tolerate two. Longer TTLs tolerate more but delay detection.

## 4. Health: alive is not the same as ready

| Signal | Question it answers | Weakness |
|---|---|---|
| **Heartbeat** (instance to registry) | "Is the instance's heartbeat code running?" | A zombie (heartbeat thread alive, application deadlocked) still looks fine |
| **Active probe** (checker to instance) | "Does the real request path answer?" | Needs a round trip, so it is more affected by message loss; the checker must reach every instance |
| **Readiness check** | "May this instance receive traffic **now**?" | Needs care: a deep check on a shared dependency can remove every instance at once |
| **Client-side outlier detection or circuit breaker** | "Did real requests to this address just fail?" | Local to each client; reacts only after some requests have failed |

Good designs combine them: a cheap liveness signal, a readiness gate before listing a new instance, and client-side breakers as a safety net for whatever the registry has not noticed yet.

## 5. Staleness: every cache adds up

A client's view of the list is the output of a chain: registry TTL, then a resolver or proxy cache, then the client library's own cache. After a change, each layer may keep serving the old answer for its own TTL, so the **worst-case staleness is about the sum**:

```python
layers = {"registry TTL": 10, "DNS resolver cache": 30, "client library cache": 20}
total = sum(layers.values())
for name, seconds in layers.items():
    print(f"{name:22} {seconds:>3} s ({seconds / total:.0%} of the delay)")
# registry TTL            10 s (17% of the delay)
# DNS resolver cache      30 s (50% of the delay)
# client library cache    20 s (33% of the delay)
print(f"{'worst-case staleness':22} {total:>3} s")
# worst-case staleness    60 s
```

Three consequences:

- Making the registry faster does nothing if a 30 second DNS cache sits in front of it.
- **Before stopping an old instance, wait for the sum**: deregister, drain, then stop.
- A client that **resolves once** has an infinite cache, and a connection that is never recycled has an infinite cache for that one address.

## 6. What goes wrong (a field guide)

| Symptom | Likely cause | Remedy |
|---|---|---|
| A burst of errors on every deploy | Old instance stopped before caches expired, or new one listed before ready | Readiness gate, deregister then drain for the sum of caches, then stop |
| Some clients keep calling a removed instance for hours | Resolve-once or never-recycled connections | Honour TTLs, maximum connection age, re-resolve on failure |
| A healthy instance flaps in and out | TTL too close to the renewal interval, or probe loss | TTL of about 3 renewal intervals, several strikes before eviction |
| An instance receives traffic but times out | Zombie: heartbeat alive, application stuck | Probe the real path, readiness checks, restart policy |
| Everything vanished from the registry at once | Network or registry problem, or a deep check on a shared dependency | Self-preservation, shallow checks, a "panic" mode that routes to all |
| A removal that did not stick | Eventually consistent registry merged two concurrent updates | Keep authoritative data in a consensus store; make writers see refusals |
| Latency doubles during an outage | Retries layered on every tier | Few retries, backoff with jitter, a retry budget, a circuit breaker |

## 7. Load balancing across the list

Picking from the list well matters most when instances are unequal.

| Policy | Idea | Strength | Weakness |
|---|---|---|---|
| Round robin | Take turns | Simple, even for equal instances | Ignores speed and load |
| Random | Pick any | No shared state | Uneven by chance, ignores load |
| Weighted | Share in proportion to capacity | Handles known sizes | Weights go stale |
| Least connections | Fewest active requests | Adapts to slow instances | Needs counts; each client sees only its own |
| Power of two choices | Sample two, take the less busy | Near-optimal with little information | Needs load of the pair |

In one measured run with three fast instances and one slow one, round robin and random had a mean latency around 90 ticks while least connections and power of two choices stayed near 3 to 5.

## 8. DNS, SRV and platform registries

- **DNS** is the universal registry: a name maps to addresses with a TTL. It needs nothing on the client but carries no health information and is cached by parties you do not control.
- **SRV records** add a port, a priority and a weight, so a client can choose among backups and weight the primaries. Support in clients is uneven.
- **Kubernetes-style** discovery gives a Service a stable name and address; the platform maintains the endpoints from pods that match a selector **and pass readiness**. Clients seldom see individual instance addresses.
- **Consul, Eureka, etcd, ZooKeeper** are purpose-built registries with registration APIs, health checks and watches that push changes to clients.
- **Service meshes and sidecars** move lookup, balancing, retries and breakers into a proxy next to each instance (details vary by product).

## 9. The registry itself: gossip or consensus?

The registry is also a distributed system and can be partitioned.

| | Eventually consistent (gossip) | Consensus-backed (etcd, ZooKeeper, Consul servers) |
|---|---|---|
| During a partition | Both sides accept writes and may silently lose one on merge | The minority side refuses writes |
| Scale | Thousands of nodes | A voting group of 3 to 7 |
| Best for | Who looks alive, load statistics, caches | Leader, ownership, authoritative configuration |

Common practice: keep the authoritative list in a consensus store, spread it by watches or gossip, and let clients cache it with sensible TTLs, retries and breakers. A single unreplicated registry is a single point of failure for the whole fleet.

## 10. Choosing the numbers

| Setting | Rule of thumb | Why |
|---|---|---|
| Registration TTL | About 3 times the renewal interval | Survives a lost renewal; also the detection delay |
| Strikes before eviction | 3 | One lost message must not evict a healthy instance |
| Client cache TTL | As short as the lookup load allows | It is added to the staleness |
| Drain before stop | At least the sum of the caches a client may hold | Otherwise stale clients hit a stopped instance |
| Retries | One or two, with backoff and jitter | More multiplies load on a failing service |
| Breaker | Open after 3 to 5 consecutive failures, cooldown of seconds | Saves attempts without leaving a recovered instance idle for long |

## 11. Common mistakes

- Stopping an instance before deregistering it and draining.
- Registering before the instance is ready to serve.
- Forgetting that DNS, the OS, the runtime and the library each have their own cache.
- Clients that resolve once or never recycle connections.
- A TTL equal to the heartbeat interval.
- Health checks that depend on a shared dependency, so one outage removes every instance.
- Retrying at every layer without a budget.
- Treating the registry as a perfectly fresh oracle instead of a hint that clients must verify with timeouts, retries and breakers.
- Running the registry as a single copy.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [RFC 2782: DNS SRV records](https://www.rfc-editor.org/rfc/rfc2782.html): priority, weight and port
- [Java networking properties](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/net/doc-files/net-properties.html): name lookup caching in the JVM
- [gRPC: custom name resolution](https://grpc.io/docs/guides/custom-name-resolution/): DNS looked up when the connection starts
- [MongoDB connection strings](https://www.mongodb.com/docs/manual/reference/connection-string/): SRV connection string format
- [Kubernetes: Services](https://kubernetes.io/docs/concepts/services-networking/service/): stable Service addresses, EndpointSlices and headless Services
- [Kubernetes: virtual IPs and service proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/): why a virtual IP rather than DNS caching
- [Kubernetes: probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/): liveness and readiness
- [Kubernetes: Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/): termination signals and preStop hooks
- [How Elastic Load Balancing works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html): a load balancer name whose addresses change
- [Envoy: outlier detection](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier): outlier detection
- [AWS Builders' Library: timeouts, retries and backoff with jitter](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter): retries multiplying across layers, and jitter
- [Consul consensus](https://developer.hashicorp.com/consul/docs/concept/consensus): consensus-backed registry servers

Back to the [part overview](../README.md).
