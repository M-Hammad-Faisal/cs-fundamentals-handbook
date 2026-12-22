# DNS Discovery and Caching Pitfalls

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md), [consensus and Raft](../consensus/01-consensus-and-raft.md) (helpful), the [topic overview](README.md). The [previous lesson](01-registries-health-checks-and-ttls.md) builds a registry with TTLs; this lesson is self-contained and repeats the small classes it needs. **You will learn:** how **DNS-based discovery** works and what it cannot do, how **SRV records** add ports, priorities and weights, why **TTL caching** keeps clients on **stale instances** (measured), why **several caches add up**, why a client that **resolves once** never notices a change, and **when the registry itself needs consensus** (etcd, ZooKeeper, Consul servers) rather than gossip.

## 1. In plain words

The oldest and most widespread service registry is the **Domain Name System (DNS)**. A name like `billing.internal` maps to one or more addresses, and each answer carries a **TTL**: "you may remember this answer for this many seconds". Every operating system, language and tool already speaks DNS, so it needs no new software on the client. That convenience is also its trap: DNS was designed for names that change **rarely**, and discovery wants names that change **constantly**.

**Everyday analogy:** a printed company phone directory, reissued every month. It is cheap, everyone can read it and it works while nobody moves. After a reorganisation, people keep ringing the old extensions until the next edition, and some copies stay on desks for years. A TTL is the printing schedule; a cache you do not control is the copy on someone's desk.

Four properties set DNS apart from a purpose-built registry:

- **It only maps names to addresses.** There is no notion of "this instance is healthy". Something else must add and remove records.
- **Answers are cached by parties you do not control** (the resolver, the operating system, the language runtime, the application), each with its own idea of the TTL.
- **Updates are not pushed.** Clients find out on their next lookup, which is as late as the TTL allows.
- **Long-lived connections never look up again.** A new address is noticed only when the old connection breaks.

## 2. DNS-based discovery in a few lines

A tiny model of an authoritative server: a name has a TTL and a list of addresses. Many servers rotate the order of the list on each query, which is called **round-robin DNS**, so clients that take the first address spread across instances.

```python
import random
from collections import Counter

class Zone:
    """A toy authoritative DNS server: name -> (ttl, addresses). Rotates the answer order on every query."""
    def __init__(self):
        self.records, self.queries = {}, 0

    def set(self, name, addresses, ttl):
        self.records[name] = (ttl, list(addresses))

    def lookup(self, name):
        self.queries += 1
        ttl, addresses = self.records[name]
        k = self.queries % len(addresses)
        return ttl, addresses[k:] + addresses[:k]

zone = Zone()
zone.set("billing.internal", ["10.0.0.1", "10.0.0.2", "10.0.0.3"], ttl=30)
for _ in range(4):
    print(zone.lookup("billing.internal"))
# (30, ['10.0.0.2', '10.0.0.3', '10.0.0.1'])
# (30, ['10.0.0.3', '10.0.0.1', '10.0.0.2'])
# (30, ['10.0.0.1', '10.0.0.2', '10.0.0.3'])
# (30, ['10.0.0.2', '10.0.0.3', '10.0.0.1'])
first_choice = Counter(zone.lookup("billing.internal")[1][0] for _ in range(300))
print(sorted(first_choice.items()))
# [('10.0.0.1', 100), ('10.0.0.2', 100), ('10.0.0.3', 100)]
```

The order rotates, and over 300 lookups each address is the first answer 100 times, so clients that use the first address are spread evenly. Round-robin DNS is a crude load balancer: it spreads **clients** (one lookup each), not **requests**, and it knows nothing about load or health. It does not remove a dead instance; someone has to change the records.

## 3. SRV records: ports, priorities and weights

An **SRV record** (a standard DNS record type for "services") returns more than an address: a **target host**, a **port**, a **priority** and a **weight**. Clients use the **lowest priority** group that has an available target, and inside that group choose **at random in proportion to the weights**. Lower priority numbers are tried first; higher ones act as backups.

```python
records = [  # (priority, weight, port, target)
    (10, 60, 8080, "a.example"), (10, 30, 8080, "b.example"), (10, 10, 9090, "c.example"),
    (20, 1, 8080, "backup.example"),
]

def srv_pick(records, rng, down=frozenset()):
    usable = [r for r in records if r[3] not in down]
    lowest = min(r[0] for r in usable)
    group = [r for r in usable if r[0] == lowest]
    return rng.choices(group, weights=[r[1] for r in group])[0]

rng = random.Random(8)
print("all up         :", sorted(Counter(srv_pick(records, rng)[3] for _ in range(10000)).items()))
# all up         : [('a.example', 6067), ('b.example', 2947), ('c.example', 986)]
print("primaries down:", sorted(Counter(srv_pick(records, rng, down={"a.example", "b.example", "c.example"})[3] for _ in range(10)).items()))
# primaries down: [('backup.example', 10)]
```

With everything up, about 60%, 30% and 10% of the picks go to `a`, `b` and `c`, matching the weights, and `backup` is never used. When the whole priority-10 group is down the client falls back to priority 20. SRV also lets different instances listen on **different ports**, which plain address records cannot express. Support varies: many HTTP clients ignore SRV, so it is used mainly by systems and libraries built to read it (for example MongoDB drivers, through `mongodb+srv://` connection strings; check your own stack).

## 4. TTL caching and stale instances

A resolver remembers an answer for `ttl` seconds **even if the registry changes during that time**. The simulation below connects a resolver to a registry. Instance `.2` crashes at `t=20`; instance `.1` keeps renewing. We count requests (one per tick, round-robin over the cached list) that go to the dead instance.

```python
class Registry:
    """Service registry: instances register with a TTL and must renew."""
    def __init__(self, ttl=10):
        self.ttl, self.entries = ttl, {}            # (service, address) -> expires_at

    def register(self, service, address, now):
        self.entries[(service, address)] = now + self.ttl

    renew = register

    def healthy(self, service, now):
        return sorted(a for (s, a), exp in self.entries.items() if s == service and exp > now)

class CachingResolver:
    """What a DNS client does: remember the answer for `ttl` seconds, even if the source changes."""
    def __init__(self, source, ttl):
        self.source, self.ttl = source, ttl
        self.cached, self.fetched_at = None, None

    def resolve(self, now):
        if self.cached is None or now - self.fetched_at >= self.ttl:
            self.cached, self.fetched_at = self.source(now), now
        return self.cached

reg = Registry(ttl=10)
for a in ("10.0.0.1", "10.0.0.2"):
    reg.register("api", a, 0)
for dns_ttl in (5, 60):
    resolver, bad = CachingResolver(lambda now: reg.healthy("api", now), dns_ttl), 0
    for now in range(1, 121):                       # .2 dies at t=20; .1 keeps renewing
        reg.renew("api", "10.0.0.1", now)
        if now < 20:
            reg.renew("api", "10.0.0.2", now)
        addresses = resolver.resolve(now)
        choice = addresses[now % len(addresses)]
        bad += choice == "10.0.0.2" and now >= 20
    print(f"DNS TTL {dns_ttl:>2}s: {bad} of 120 requests went to the dead instance")
# DNS TTL  5s: 5 of 120 requests went to the dead instance
# DNS TTL 60s: 20 of 120 requests went to the dead instance
```

The registry itself keeps listing the dead instance until its own TTL ends at `t=29`; the resolver's cache then adds its own delay on top. With a 5 s DNS TTL 5 of 120 requests hit the dead instance; with a 60 s TTL, 20 do (the cached list from `t=1` is not refreshed until `t=61`). The TTL is a **promise of staleness**: it buys fewer lookups and costs a longer time to notice change.

### Several caches add up

A real request passes through several caches: the registry's own TTL, a caching resolver (or the operating system), and often a cache inside the application or HTTP library. The staleness is roughly the **sum**. The experiment below crashes the instance at many different moments (so cache phases vary) and records how long after the crash it is still in the application's list.

```python
def stale_window(registry_ttl, resolver_ttl, app_ttl, die_at):
    """Ticks after the crash during which the application still holds the dead address."""
    registry = Registry(registry_ttl)
    for a in ("10.0.0.1", "10.0.0.2"):
        registry.register("api", a, 0)
    resolver = CachingResolver(lambda now: registry.healthy("api", now), resolver_ttl)
    app = CachingResolver(resolver.resolve, app_ttl)
    last = die_at - 1
    for now in range(1, die_at + 2 * (registry_ttl + resolver_ttl + app_ttl)):
        registry.renew("api", "10.0.0.1", now)
        if now < die_at:
            registry.renew("api", "10.0.0.2", now)
        if "10.0.0.2" in app.resolve(now) and now >= die_at:
            last = now
    return last - die_at + 1

print(f"{'registry':>8} {'resolver':>8} {'app':>5} {'sum of TTLs':>12} {'worst seen':>11} {'average':>8}")
# registry resolver   app  sum of TTLs  worst seen  average
for r, d, a in ((10, 5, 1), (10, 30, 1), (10, 30, 25), (10, 60, 45)):
    windows = [stale_window(r, d, a, die) for die in range(50, 50 + 3 * (d + a))]
    print(f"{r:>8} {d:>8} {a:>5} {r + d + a:>12} {max(windows):>11} {sum(windows) / len(windows):>8.1f}")
#       10        5     1           16          13     10.8
#       10       30     1           41          38     23.1
#       10       30    25           65          58     34.5
#       10       60    45          115          98     52.0
```

The worst case is close to the sum of the TTLs (it cannot always be reached exactly because the caches refresh on their own schedules), and a typical crash sits around half of that. So the rule of thumb: **total staleness is the sum of every cache and TTL in the path**. If you want clients to move away from an instance within 15 seconds, DNS with a 30 second TTL cannot do it, however fast the registry is.

### Resolving once, and connections that outlive lookups

Some runtimes resolve a host name **once** and keep the address for the life of the process, and any long-lived connection (a database pool, an HTTP/2 or gRPC channel) never looks the name up again until it breaks. Model that as a cache that never expires:

```python
reg = Registry(ttl=10)
for a in ("10.0.0.1", "10.0.0.2"):
    reg.register("api", a, 0)
for label, ttl in (("TTL 5 s", 5), ("resolve once", 10 ** 9)):
    resolver, bad, after = CachingResolver(lambda now: reg.healthy("api", now), ttl), 0, 0
    for now in range(1, 101):
        reg.renew("api", "10.0.0.1", now)
        if now < 20:
            reg.renew("api", "10.0.0.2", now)
        addresses = resolver.resolve(now)
        if now >= 20:
            after += 1
            bad += addresses[now % len(addresses)] == "10.0.0.2"
    print(f"{label:>12}: {bad} of {after} requests after the crash went to the dead instance")
#      TTL 5 s: 5 of 81 requests after the crash went to the dead instance
# resolve once: 40 of 81 requests after the crash went to the dead instance
```

With a 5 s TTL the trouble ends a few ticks after the registry drops the instance. With resolve-once, **half of all requests fail for as long as the process lives**, because the client never learns the address is gone. Fixes: honour the TTL in the runtime, close and re-resolve connections periodically (a maximum connection age), or let a proxy do the lookups.

## 5. When the registry itself needs consensus

Everything so far assumed the registry has the right answer. What if the registry **is itself spread over several machines** and the network between them breaks? Two designs:

| | Gossip or eventually consistent registry | Consensus-backed registry (etcd, ZooKeeper, Consul servers) |
|---|---|---|
| Agreement | Eventual: replicas converge soon | Exact: one agreed history |
| Writes during a partition | Both sides accept them and may diverge | The minority side refuses; the majority continues |
| Reads during a partition | Always answer (maybe stale) | Linearizable reads need a majority; stale reads possible if allowed |
| Scale | Thousands of nodes cheaply | A small voting group (3 to 7) |
| Good for | Who is alive, load statistics, cached hints | Leader election, locks, configuration, ownership |

A concrete failure: three registry replicas `r1`, `r2`, `r3`. A partition isolates `r1` from the other two. During it, `r1`'s side removes the crashed `.3`, while the other side adds a newly deployed `.4`. Both are legitimate updates to the same key. We merge the replicas afterwards with last-writer-wins (higher timestamp wins), the usual rule for an eventually consistent store.

```python
class Replica:
    def __init__(self, name):
        self.name, self.data = name, {}          # key -> (timestamp, value)

def put_gossip(replica, key, value, ts):
    replica.data[key] = (ts, value)               # accepted locally, no questions asked

def put_consensus(replicas, reachable, key, value, ts):
    if len(reachable) <= len(replicas) // 2:
        return False                              # cannot reach a majority: refuse
    for r in reachable:
        r.data[key] = (ts, value)
    return True

def merge_lww(a, b):
    for key in sorted(set(a.data) | set(b.data)):
        best = max(x.data[key] for x in (a, b) if key in x.data)
        a.data[key] = b.data[key] = best

def views(replicas):
    return [r.data["billing"][1] for r in replicas]

def scenario(style):
    rs = [Replica(f"r{i}") for i in (1, 2, 3)]
    for r in rs:
        r.data["billing"] = (0, (".1", ".2", ".3"))
    minority, majority = [rs[0]], [rs[1], rs[2]]
    removal, addition = (".1", ".2"), (".1", ".2", ".3", ".4")
    if style == "gossip":
        put_gossip(minority[0], "billing", removal, 5)                      # .3 crashed: the minority side removes it
        put_gossip(majority[0], "billing", addition, 6)                     # a deploy on the other side adds .4
        put_gossip(majority[1], "billing", addition, 6)
    else:
        print("removal accepted by the minority side:", put_consensus(rs, minority, "billing", removal, 5))
        print("addition accepted by the majority side:", put_consensus(rs, majority, "billing", addition, 6))
    print("during the partition:", views(rs))
    merge_lww(rs[0], rs[1])
    merge_lww(rs[0], rs[2])
    print("after healing       :", views(rs))
    return rs

print("--- eventually consistent registry")
# --- eventually consistent registry
scenario("gossip")
# during the partition: [('.1', '.2'), ('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4')]
# after healing       : [('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4')]
print("--- consensus-backed registry")
# --- consensus-backed registry
rs = scenario("consensus")
# removal accepted by the minority side: False
# addition accepted by the majority side: True
# during the partition: [('.1', '.2', '.3'), ('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4')]
# after healing       : [('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4')]
print("client retries the removal after healing:", put_consensus(rs, rs, "billing", (".1", ".2", ".4"), 7), views(rs))
# client retries the removal after healing: True [('.1', '.2', '.4'), ('.1', '.2', '.4'), ('.1', '.2', '.4')]
```

In the eventually consistent registry both sides accepted their update and nothing complained, yet after merging the **removal of `.3` was silently lost** (the later write won) and the dead instance is listed again. In the consensus-backed registry the minority side **refused** the write, so the client knew its removal had not happened and could retry after healing, ending with the correct list. The price was availability: during the partition `r1` still showed the old list and could not accept writes.

So the guideline for discovery: **use gossip or an eventually consistent registry for large, fuzzy, self-healing facts** (who looks alive, the current load) and **use a consensus store for the few facts that must never be wrong** (who is the leader, who owns this shard, the authoritative service configuration). Many stacks use both: a consensus store holds the authoritative list; gossip or watches spread it quickly; clients cache it and tolerate staleness with retries.

## 6. What changes in real systems

- **Kubernetes and cloud load balancers:** clients use one stable name and the platform keeps the set of instances behind it current, so clients rarely cache per-instance addresses (next lesson). A Kubernetes Service (unless headless) also has a stable virtual IP; a cloud load balancer's own addresses may change, so respect its DNS TTL.
- **Short TTLs have costs:** more queries on resolvers, and some resolvers or clients raise or ignore very small TTLs, so a 5 second TTL may behave like 30.
- **Negative answers are cached too:** a lookup that returned "no such name" can be remembered for a while, so a service that registers a moment after the first lookup can stay invisible (practice question 3).
- **Connection reuse:** maximum connection age, periodic re-resolution and pool health checks are how long-lived clients learn about change.
- **Service meshes and sidecars** move discovery out of the application into a proxy that watches the registry and updates quickly, avoiding application DNS caches (hedged: the details differ per product).

## 7. Common mistakes

- Assuming a DNS change takes effect everywhere at once. It takes effect for each client as its own caches expire.
- Adding up only the registry TTL and forgetting the resolver, the OS, the runtime and the application caches.
- Using resolve-once clients or never recycling connections.
- Setting a very short TTL to "fix" staleness without checking that clients honour it.
- Using plain DNS for health: nothing removes a dead instance's record unless you do.
- Many clients with identical TTLs refreshing at the same moment, which produces load spikes on the DNS server (practice question 5).
- Putting leader election or locks in an eventually consistent registry, where a partition silently loses a write.
- Making the registry a single machine with no copies.

## 8. Two real-world examples

**Example 1: The database failover that nobody noticed** (an illustrative scenario). A team moved a database to a new host and changed the DNS record's address. The record had a 60 second TTL, so they expected a one-minute blip. The application's connection pool kept its existing connections to the old host, which was still running as a read-only replica, so writes failed until the pool was restarted; one service also cached the resolved address in memory for the process lifetime. The fix combined a maximum connection age, a pool that re-resolves on failure and an operational rule: after a DNS change, wait for the sum of the TTLs before shutting the old host down.

**Example 2: A registry that disagreed with itself** (an illustrative scenario). A service kept its instance list in an eventually consistent store replicated across two sites. When the link between sites failed, an operator in each site made changes to the same list. After the link returned, one operator's removal of a broken instance vanished and traffic returned to it. The team moved the list into a three-node consensus store spread across three sites, so a single link failure left a majority on one side and a clear "write refused" on the other.

(Both are illustrative composites of well-known failure patterns, not accounts of one specific company.)

## 9. Practice

1. **Staleness budget.** Registry TTL 15, resolver cache 20, application cache 10. What is the longest the application can still hold a crashed instance's address? Check with `stale_window` over many crash times.
2. **SRV failover.** In the SRV example, `a.example` goes down. What share of picks should `b` and `c` get now? Measure it over 10,000 picks.
3. **Negative caching.** A service registers at `t=10`, but a client resolved the name at `t=5`, got an empty answer and cached it for 30 ticks. Show when the client first sees the service, using `CachingResolver`.
4. **Choose a TTL for load.** 10,000 clients each look the name up once per TTL. The DNS server handles 500 queries per second. Compute queries per second for TTLs of 5, 10, 20 and 60 seconds and pick the shortest safe one.
5. **Synchronised refresh.** 100 clients cache for 30 ticks. Compare the peak lookups in one tick when all started together at `t=0` with the peak when each starts at a random offset (0 to 29).
6. **Retry after refusal.** In the consensus scenario, after healing, show that the client's retried removal gives the list `(".1", ".2", ".4")`, and explain why the same retry is not needed (or possible) in the gossip scenario.

<details>
<summary>Solutions</summary>

1. The bound is the sum, 45 ticks:

```python
windows = [stale_window(15, 20, 10, die) for die in range(50, 50 + 3 * 30)]
print(15 + 20 + 10, max(windows), round(sum(windows) / len(windows), 1))
# 45 33 23.8
```

   The worst case observed is 33 (the caches do not line up perfectly, so the sum is an upper bound) and the average crash is noticed after about 24 ticks. Plan for the sum.

2. The remaining weights are 30 and 10, so 75% and 25%:

```python
rng2 = random.Random(2)
picks = Counter(srv_pick(records, rng2, down={"a.example"})[3] for _ in range(10000))
print(sorted(picks.items()), round(picks["b.example"] / 10000, 3))
# [('b.example', 7534), ('c.example', 2466)] 0.753
```

   About 3 in 4 picks go to `b` and 1 in 4 to `c`, which is the ratio of the weights.

3. The empty answer is cached until its TTL runs out:

```python
reg3 = Registry(ttl=100)
resolver3 = CachingResolver(lambda now: reg3.healthy("svc", now), 30)
first_seen = None
for now in range(5, 60):
    if now == 10:
        reg3.register("svc", "10.0.0.9", now)               # the service registers at t=10
    if resolver3.resolve(now) and first_seen is None:
        first_seen = now
print("client first sees the service at t =", first_seen)
# client first sees the service at t = 35
```

   The client cached the empty answer at `t=5` and does not look again until `t=35`, so it is blind to the service for 25 ticks after it registered. Caches of "not found" answers are real; start services before depending clients, or use short negative TTLs.

4. Queries per second is `clients / TTL`:

```python
for ttl in (5, 10, 20, 60):
    print(ttl, round(10000 / ttl))
# 5 2000
# 10 1000
# 20 500
# 60 167
```

   TTL 5 and 10 produce 2,000 and 1,000 queries per second, above the 500 the server handles. TTL 20 gives exactly 500 (no headroom) and TTL 60 about 167, so choose 30 or more in practice. The trade-off is staleness: every extra second of TTL is another second of possible stale answers.

5. Count lookups per tick:

```python
def peak_lookups(offsets, ttl=30, ticks=120):
    per_tick = Counter()
    for offset in offsets:
        for t in range(offset, ticks, ttl):
            per_tick[t] += 1
    return max(per_tick.values())

rng5 = random.Random(5)
print(peak_lookups([0] * 100), peak_lookups([rng5.randrange(30) for _ in range(100)]))
# 100 8
```

   When everybody starts together all 100 clients refresh in the same tick (peak 100); with random offsets the load spreads out and the peak drops to 8. This is why clients and caches add **jitter** to refresh times.

6. Under consensus the removal was refused, so the client knows to retry once the partition heals:

```python
rs6 = [Replica(f"r{i}") for i in (1, 2, 3)]
for r in rs6:
    r.data["billing"] = (0, (".1", ".2", ".3"))
print(put_consensus(rs6, [rs6[0]], "billing", (".1", ".2"), 5))                     # minority: refused
# False
put_consensus(rs6, rs6[1:], "billing", (".1", ".2", ".3", ".4"), 6)                  # majority: accepted
print(put_consensus(rs6, rs6, "billing", (".1", ".2", ".4"), 7), views(rs6))        # after healing
# True [('.1', '.2', '.4'), ('.1', '.2', '.4'), ('.1', '.2', '.4')]
```

   In the gossip scenario the removal was **accepted** locally and the client was told success, so it has no reason to retry, yet the merge later discards it. A refusal is information; a silent loss is not.

</details>

## 10. Check yourself

1. What does DNS-based discovery give you, and what does it not give you?
2. What does an SRV record add to an address record, and how does a client use priority and weight?
3. Why does a TTL guarantee staleness, and how does the experiment with TTLs of 5 and 60 show it?
4. Why does total staleness equal the sum of the caches in the path?
5. What is wrong with a client that resolves a name once, and what are two fixes?
6. What is negative caching and how can it hide a new service?
7. In a partition, what does an eventually consistent registry do differently from a consensus-backed one, and what can go wrong with the first?
8. When would you choose gossip and when consensus for part of a discovery system?

<details>
<summary>Answers</summary>

1. A name-to-address mapping that every client already understands, with TTL-controlled caching and optional round-robin rotation. It gives no health information, no push updates and no control over other parties' caches.
2. A target, a port, a priority and a weight. The client uses the group with the lowest priority number that has usable targets, then picks within it at random in proportion to weight; higher priorities are backups.
3. A cached answer is not refreshed until its TTL expires, so a change can go unseen for up to the TTL. With a 5 s TTL 5 of 120 requests hit the dead instance, with 60 s 20 of 120.
4. A client can hold an address from the application cache, which refreshed from the resolver cache, which refreshed from the registry. Each layer can keep the old answer for its own TTL after the layer below changed, so the delays add; the worst case is close to the sum.
5. It never learns of changes, so a dead address keeps receiving a share of requests for the life of the process (half of them in the experiment). Fixes: honour the TTL in the runtime or periodically re-resolve, and set a maximum connection age (or put a proxy in front).
6. Resolvers also cache "no such name" for a while. A client that looked up the name just before the service registered can keep seeing nothing until the negative TTL ends.
7. The eventually consistent registry accepts writes on both sides and merges later, which can silently drop one of two concurrent updates (last-writer-wins) such as a removal. The consensus-backed registry refuses writes on the minority side, so nothing is lost silently, at the cost of availability for the minority.
8. Gossip for large, fuzzy, self-healing facts (who seems alive, load). Consensus for the few facts that must be exact: leader, ownership, authoritative configuration.

</details>

[Back to Distributed Systems](../README.md)
