# Service Discovery: Exercises

These problems go with the [Service Discovery lesson](README.md). Try each one before opening its solution.

## Problems

### Registries, Health Checks and TTLs

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

class Registry:
    """Service registry: instances register with a TTL and must renew; a health check can also veto them."""
    def __init__(self, ttl=10):
        self.ttl, self.entries = ttl, {}            # (service, address) -> expires_at

    def register(self, service, address, now):
        self.entries[(service, address)] = now + self.ttl

    renew = register                                # a heartbeat is simply a re-registration

    def deregister(self, service, address):
        self.entries.pop((service, address), None)

    def healthy(self, service, now, check=lambda address: True):
        return sorted(a for (s, a), exp in self.entries.items()
                      if s == service and exp > now and check(a))

actually_running = {"10.0.0.1": True, "10.0.0.2": True, "10.0.0.3": False}    # .3 has crashed
reg = Registry(ttl=10)
for address in actually_running:
    reg.register("billing", address, now=0)           # all three registered a moment ago

def client_side(registry, now, requests):
    """The client picks from the list and has no safety net."""
    failures = 0
    for i in range(requests):
        addresses = registry.healthy("billing", now)
        failures += not actually_running[addresses[i % len(addresses)]]
    return failures

def server_side(registry, now, requests):
    """A balancer behind one stable address: on a refused connection it tries the next instance."""
    failures = extra_attempts = 0
    for i in range(requests):
        addresses = registry.healthy("billing", now)
        for k in range(len(addresses)):
            if actually_running[addresses[(i + k) % len(addresses)]]:
                break
            extra_attempts += 1
        else:
            failures += 1
    return failures, extra_attempts

# client-side, 30 requests, failed: 10
# server-side, 30 requests, (failed, extra attempts): (0, 10)

reg = Registry(ttl=10)
for addr in ("10.0.0.1", "10.0.0.2", "10.0.0.3"):
    reg.register("billing", addr, now=0)
for now in range(2, 17):                            # .1 and .2 renew every 5 s; .3 crashed at t=0
    if now % 5 == 0:
        reg.renew("billing", "10.0.0.1", now)
        reg.renew("billing", "10.0.0.2", now)
    if now in (9, 11, 16):
        print(f"t={now:>2}", reg.healthy("billing", now))
# t= 9 ['10.0.0.1', '10.0.0.2', '10.0.0.3']
# t=11 ['10.0.0.1', '10.0.0.2']
# t=16 ['10.0.0.1', '10.0.0.2']
# with a health check vetoing .2 at t=16: ['10.0.0.1']

def false_evictions(mode, loss, strikes=3, intervals=100000, seed=1):
    """Evictions of a HEALTHY instance. A heartbeat needs one message to arrive; a probe needs the request AND the reply."""
    rng = random.Random(seed)
    arrives = (1 - loss) if mode == "heartbeat" else (1 - loss) ** 2
    streak = evictions = 0
    for _ in range(intervals):
        if rng.random() < arrives:
            streak = 0
        else:
            streak += 1
            if streak == strikes:
                evictions, streak = evictions + 1, 0
    return evictions

# message loss  heartbeat  predicted   probe  predicted
for loss in (0.02, 0.05, 0.10):
    miss_probe = 1 - (1 - loss) ** 2
    print(f"{loss:>12.2f} {false_evictions('heartbeat', loss):>10} {100000 * loss ** 3:>10.0f} "
          f"{false_evictions('probe', loss):>7} {100000 * miss_probe ** 3:>10.0f}")
#         0.02          0          1       5          6
#         0.05         10         13      78         93
#         0.10         83        100     594        686

class Instance:
    def __init__(self, name):
        self.name, self.heartbeat_thread_alive, self.app_responds = name, True, True

    def heartbeat(self):
        return self.heartbeat_thread_alive           # says nothing about the application itself

    def health_endpoint(self):
        return self.app_responds                     # exercises the real request path

instances = [Instance("a"), Instance("b")]
instances[1].app_responds = False                    # b deadlocked, but its heartbeat thread carries on
by_heartbeat, by_probe = Registry(ttl=9), Registry(ttl=9)
strikes = {i.name: 0 for i in instances}
for now in range(0, 31, 3):
    for i in instances:
        if i.heartbeat():
            by_heartbeat.renew("svc", i.name, now)
        strikes[i.name] = 0 if i.health_endpoint() else strikes[i.name] + 1
        if strikes[i.name] < 3:                      # three failed probes in a row evict
            by_probe.register("svc", i.name, now)
# listed by heartbeat: ['a', 'b']
# listed by probe    : ['a']

def stop_one_instance(strategy, ttl=10, requests_per_tick=6):
    """Instance .1 is down for t in [20, 40). Returns (failed requests, total requests)."""
    registry = Registry(ttl)
    addresses = ["10.0.0.1", "10.0.0.2", "10.0.0.3"]
    for a in addresses:
        registry.register("svc", a, 0)
    running = lambda a, t: not (a == "10.0.0.1" and 20 <= t < 40)
    failed = total = turn = 0
    for t in range(1, 60):
        if strategy == "drain" and t == 19:
            registry.deregister("svc", "10.0.0.1")             # leave the registry before stopping
        for a in addresses:
            gone = strategy == "drain" and a == "10.0.0.1" and 19 <= t < 40
            if running(a, t) and not gone and t % 3 == 0:
                registry.renew("svc", a, t)
        if t == 40:
            registry.register("svc", "10.0.0.1", t)            # the restarted instance registers again
        for _ in range(requests_per_tick):
            listed = registry.healthy("svc", t)
            pick = listed[turn % len(listed)]
            turn, total, failed = turn + 1, total + 1, failed + (not running(pick, t))
    return failed, total

for strategy in ("crash", "drain"):
    print(strategy, stop_one_instance(strategy))
# crash (16, 354)
# drain (0, 354)

def simulate(policy, ticks=2000, seed=5, service=(3, 3, 3, 6), arrival=0.9):
    rng = random.Random(seed)
    finish = [[] for _ in service]                    # finish times of every request sent to each instance
    free_at = [0] * len(service)
    latencies, turn = [], 0
    for t in range(ticks):
        if rng.random() >= arrival:
            continue
        outstanding = [sum(f > t for f in fl) for fl in finish]          # requests still queued or running
        if policy == "round robin":
            i, turn = turn % len(service), turn + 1
        elif policy == "random":
            i = rng.randrange(len(service))
        elif policy == "least connections":
            i = min(range(len(service)), key=lambda k: (outstanding[k], k))
        else:                                         # power of two choices: sample two, take the less busy
            a, b = rng.sample(range(len(service)), 2)
            i = a if outstanding[a] <= outstanding[b] else b
        start = max(t, free_at[i])
        free_at[i] = start + service[i]
        finish[i].append(free_at[i])
        latencies.append(free_at[i] - t)
    latencies.sort()
    return sum(latencies) / len(latencies), latencies[int(0.95 * len(latencies))], max(latencies)

# policy                 mean    p95    max
for policy in ("round robin", "random", "least connections", "power of two"):
    mean, p95, worst = simulate(policy)
    print(f"{policy:18} {mean:>8.1f} {p95:>6d} {worst:>6d}")
# round robin            90.2    573    704
# random                 93.9    589    639
# least connections       3.0      3      3
# power of two            4.5     10     17
```

</details>

1. **Remember failures.** Extend the server-side balancer so that when an address refuses a connection it is skipped for the next 5 ticks (a passive health check). Count extra attempts for 30 requests spread over 30 ticks, compared with the plain balancer.
2. **Choose a TTL.** An instance renews every 5 ticks and each renewal is lost with probability 20%. For TTLs of 5, 10, 15 and 20, count how often a healthy instance is wrongly absent over 2,000 checks (one check per renewal). Which TTL would you pick and why?
3. **Offered load.** In the load-balancing simulation requests arrive with probability 0.9 per tick and the four instances take 3, 3, 3 and 6 ticks per request. Compute the load each instance is *offered* under round robin and its capacity in requests per tick. Which instances are overloaded?
4. **Shallow versus deep.** Three instances each depend on one database. A health check `deep(a)` returns `db_up`; `shallow(a)` returns `True` while the process runs. What does the registry return for each check when `db_up` is `False`? Suggest a defence.
5. **Staleness budget.** A client library caches the instance list for 20 ticks. The registry TTL is 10 and instances renew every 3 ticks. After an instance crashes, what is the longest time the client can still send it requests? What would you change to get under 15?
6. **Self-preservation.** Write `healthy_guarded` for the registry: if more than half of the entries would expire at the same moment, keep serving them instead. Show the plain and guarded results after a network failure stops all heartbeats.

<details>
<summary>Solutions</summary>

1. Track an unavailable-until time per address:

```python no-run
def server_side_remembering(registry, requests, penalty=5):
    skipped_until, extra, failures = {}, 0, 0
    for i in range(requests):
        now = i                                              # one request per tick
        addresses = registry.healthy("billing", now)
        for k in range(len(addresses)):
            a = addresses[(i + k) % len(addresses)]
            if skipped_until.get(a, 0) > now:
                continue                                     # recently refused: do not even try
            if actually_running[a]:
                break
            skipped_until[a] = now + penalty
            extra += 1
        else:
            failures += 1
    return failures, extra

reg1 = Registry(ttl=100)
for a in actually_running:
    reg1.register("billing", a, 0)
print(server_side_remembering(reg1, 30), server_side(reg1, 1, 30))
# (0, 5) (0, 10)
```

   The remembering balancer wastes 5 attempts instead of 10 (about one per 6-tick penalty window instead of one per three requests), and neither fails any request.

2. A renewal at `t` extends the entry to `t + ttl`; the next attempt is 5 ticks later, so with TTL `5 * J + 1` there are `J` chances. A TTL equal to the interval leaves no chance at all. Simulate the lease length as one more tick than a multiple of the interval:

```python no-run
def spurious_absences(ttl, interval=5, loss=0.2, checks=2000, seed=4):
    rng = random.Random(seed)
    registry = Registry(ttl)
    registry.register("svc", "a", 0)
    absent = 0
    for k in range(1, checks + 1):
        now = k * interval
        absent += "a" not in registry.healthy("svc", now)      # check just before the renewal arrives
        if rng.random() >= loss:
            registry.renew("svc", "a", now)
    return absent

for ttl in (5, 10, 15, 20):
    print(ttl, spurious_absences(ttl))
# 5 2000
# 10 399
# 15 79
# 20 16
```

   TTL 5 is absent at almost every check. TTL 10 is absent whenever the previous renewal was lost (about one check in five), TTL 15 after two lost in a row (about 1 in 25) and TTL 20 after three (about 1 in 125). A TTL of 15 to 20 (three to four renewal intervals) is a sensible choice here; remember that the TTL is also the worst-case time to notice a real crash.

3. Offered load per instance is `arrival / 4`; capacity is `1 / service time`:

```python no-run
offered = 0.9 / 4
for service_time in (3, 3, 3, 6):
    capacity = 1 / service_time
    print(f"service {service_time}: offered {offered:.3f}, capacity {capacity:.3f}, overloaded: {offered > capacity}")
# service 3: offered 0.225, capacity 0.333, overloaded: False
# service 3: offered 0.225, capacity 0.333, overloaded: False
# service 3: offered 0.225, capacity 0.333, overloaded: False
# service 6: offered 0.225, capacity 0.167, overloaded: True
```

   The three fast instances run at 0.225 / 0.333, about two thirds busy, so they are fine. The slow instance is offered 0.225 against a capacity of 0.167: it is overloaded, its queue grows every tick, and that is why round robin and random show a mean latency near 90. A load-aware policy shifts work to the fast instances, which have spare capacity.

4. With `db_up = False` the deep check removes everyone:

```python no-run
db_up = False
reg4 = Registry(ttl=10)
for a in ("10.0.0.1", "10.0.0.2", "10.0.0.3"):
    reg4.register("svc", a, 0)
deep = lambda a: db_up
shallow = lambda a: True
print("deep   :", reg4.healthy("svc", 1, check=deep))
# deep   : []
print("shallow:", reg4.healthy("svc", 1, check=shallow))
# shallow: ['10.0.0.1', '10.0.0.2', '10.0.0.3']
```

   The deep check leaves the list **empty**: the dependency outage becomes a total outage and the registry has hidden which instances are actually fine. Defences: keep registry health checks shallow and let the application degrade (serve cached data, return a clear error); or add a **panic threshold** ("if no instance is healthy, route to all of them anyway").

5. Every cache and TTL in the path adds to the worst case. The crashed instance stays listed for up to the TTL (10 ticks) after its last renewal, and a client that fetched the list just before the registry dropped it keeps that copy for another 20 ticks:

```python no-run
registry_ttl, client_cache = 10, 20
print("worst case:", registry_ttl + client_cache, "ticks")
# worst case: 30 ticks
print("with a 5-tick client cache:", registry_ttl + 5, "ticks")
# with a 5-tick client cache: 15 ticks
```

   Worst case 30 ticks. To get under 15, shorten the client cache (5 ticks gives 15, 4 gives 14) or shorten the TTL, or add retries so a stale entry costs one failed attempt instead of a failed request. The total is the **sum** of the delays, which is the rule of thumb for the next lesson as well.

6. Guard against a mass expiry:

```python no-run
def healthy_guarded(registry, service, now):
    entries = [(a, exp) for (s, a), exp in registry.entries.items() if s == service]
    live = sorted(a for a, exp in entries if exp > now)
    if entries and len(live) * 2 < len(entries):              # more than half would vanish at once
        return sorted(a for a, _ in entries)                  # assume a network problem, keep the entries
    return live

reg6 = Registry(ttl=10)
for a in ("10.0.0.1", "10.0.0.2", "10.0.0.3", "10.0.0.4"):
    reg6.register("svc", a, 0)
# the network between the instances and the registry fails: nobody renews after t=0
print("plain  :", reg6.healthy("svc", 20))
# plain  : []
print("guarded:", healthy_guarded(reg6, "svc", 20))
# guarded: ['10.0.0.1', '10.0.0.2', '10.0.0.3', '10.0.0.4']
```

   The plain registry returns nothing; the guarded one keeps the last known list, which is right if the problem is the registry's own connectivity and wrong if everything really crashed (clients still need timeouts and retries). The trade-off is a question of which error is cheaper.

</details>

### DNS Discovery and Caching Pitfalls

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# [('10.0.0.1', 100), ('10.0.0.2', 100), ('10.0.0.3', 100)]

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
# all up         : [('a.example', 6067), ('b.example', 2947), ('c.example', 986)]
# primaries down: [('backup.example', 10)]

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

# registry resolver   app  sum of TTLs  worst seen  average
for r, d, a in ((10, 5, 1), (10, 30, 1), (10, 30, 25), (10, 60, 45)):
    windows = [stale_window(r, d, a, die) for die in range(50, 50 + 3 * (d + a))]
    print(f"{r:>8} {d:>8} {a:>5} {r + d + a:>12} {max(windows):>11} {sum(windows) / len(windows):>8.1f}")
#       10        5     1           16          13     10.8
#       10       30     1           41          38     23.1
#       10       30    25           65          58     34.5
#       10       60    45          115          98     52.0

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

# --- eventually consistent registry
scenario("gossip")
# during the partition: [('.1', '.2'), ('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4')]
# after healing       : [('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4')]
# --- consensus-backed registry
rs = scenario("consensus")
# removal accepted by the minority side: False
# addition accepted by the majority side: True
# during the partition: [('.1', '.2', '.3'), ('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4')]
# after healing       : [('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4'), ('.1', '.2', '.3', '.4')]
# client retries the removal after healing: True [('.1', '.2', '.4'), ('.1', '.2', '.4'), ('.1', '.2', '.4')]
```

</details>

1. **Staleness budget.** Registry TTL 15, resolver cache 20, application cache 10. What is the longest the application can still hold a crashed instance's address? Check with `stale_window` over many crash times.
2. **SRV failover.** In the SRV example, `a.example` goes down. What share of picks should `b` and `c` get now? Measure it over 10,000 picks.
3. **Negative caching.** A service registers at `t=10`, but a client resolved the name at `t=5`, got an empty answer and cached it for 30 ticks. Show when the client first sees the service, using `CachingResolver`.
4. **Choose a TTL for load.** 10,000 clients each look the name up once per TTL. The DNS server handles 500 queries per second. Compute queries per second for TTLs of 5, 10, 20 and 60 seconds and pick the shortest safe one.
5. **Synchronised refresh.** 100 clients cache for 30 ticks. Compare the peak lookups in one tick when all started together at `t=0` with the peak when each starts at a random offset (0 to 29).
6. **Retry after refusal.** In the consensus scenario, after healing, show that the client's retried removal gives the list `(".1", ".2", ".4")`, and explain why the same retry is not needed (or possible) in the gossip scenario.

<details>
<summary>Solutions</summary>

1. The bound is the sum, 45 ticks:

```python no-run
windows = [stale_window(15, 20, 10, die) for die in range(50, 50 + 3 * 30)]
print(15 + 20 + 10, max(windows), round(sum(windows) / len(windows), 1))
# 45 33 23.8
```

   The worst case observed is 33 (the caches do not line up perfectly, so the sum is an upper bound) and the average crash is noticed after about 24 ticks. Plan for the sum.

2. The remaining weights are 30 and 10, so 75% and 25%:

```python no-run
rng2 = random.Random(2)
picks = Counter(srv_pick(records, rng2, down={"a.example"})[3] for _ in range(10000))
print(sorted(picks.items()), round(picks["b.example"] / 10000, 3))
# [('b.example', 7534), ('c.example', 2466)] 0.753
```

   About 3 in 4 picks go to `b` and 1 in 4 to `c`, which is the ratio of the weights.

3. The empty answer is cached until its TTL runs out:

```python no-run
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

```python no-run
for ttl in (5, 10, 20, 60):
    print(ttl, round(10000 / ttl))
# 5 2000
# 10 1000
# 20 500
# 60 167
```

   TTL 5 and 10 produce 2,000 and 1,000 queries per second, above the 500 the server handles. TTL 20 gives exactly 500 (no headroom) and TTL 60 about 167, so choose 30 or more in practice. The trade-off is staleness: every extra second of TTL is another second of possible stale answers.

5. Count lookups per tick:

```python no-run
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

```python no-run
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

### Rolling Deploys, Retries and Circuit Breakers

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

class Registry:
    """Service registry: instances register with a TTL and must renew."""
    def __init__(self, ttl=10):
        self.ttl, self.entries = ttl, {}            # (service, address) -> expires_at

    def register(self, service, address, now):
        self.entries[(service, address)] = now + self.ttl

    renew = register

    def deregister(self, service, address):
        self.entries.pop((service, address), None)

    def healthy(self, service, now):
        return sorted(a for (s, a), exp in self.entries.items() if s == service and exp > now)

class CachingResolver:
    """What a DNS client does: remember the answer for `ttl` ticks, even if the source changes."""
    def __init__(self, source, ttl):
        self.source, self.ttl = source, ttl
        self.cached, self.fetched_at = None, None

    def resolve(self, now):
        if self.cached is None or now - self.fetched_at >= self.ttl:
            self.cached, self.fetched_at = self.source(now), now
        return self.cached

class Instance:
    """start: process starts; ready: can serve; stop: process ends; register/deregister: when it (de)registers."""
    def __init__(self, name, start, ready, stop, register, deregister=None):
        self.name, self.start, self.ready, self.stop = name, start, ready, stop
        self.register, self.deregister = register, deregister

    def serving(self, t):
        return self.ready <= t < self.stop

    def wants_listing(self, t):
        return (self.start <= t < self.stop and self.register <= t
                and (self.deregister is None or t < self.deregister))

def make_fleet(plan, drain, step=45, boot=5):
    fleet = [Instance(f"i{k}", 0, 0, 10 ** 9, 0) for k in range(1, 5)]
    for k in range(4):
        s = 20 + step * k                                        # the moment step k of the deploy begins
        if plan == "naive":
            fleet[k].stop = s                                    # old instance killed, never deregisters
            fleet.append(Instance(f"n{k + 1}", s, s + boot, 10 ** 9, register=s))      # registers before it is ready
        else:
            fleet[k].deregister, fleet[k].stop = s + boot, s + boot + drain
            register = s if plan == "eager" else s + boot                              # graceful waits for readiness
            fleet.append(Instance(f"n{k + 1}", s, s + boot, 10 ** 9, register=register))
    return fleet

def rolling_deploy(plan, drain=0, dns_ttl=30, registry_ttl=10, retries=0, end=230):
    """One request per tick. Returns (failed requests, wasted attempts)."""
    fleet = make_fleet(plan, drain)
    by_name = {i.name: i for i in fleet}
    registry = Registry(registry_ttl)
    resolver = CachingResolver(lambda now: registry.healthy("svc", now), dns_ttl)
    failed = wasted = turn = 0
    for t in range(end):
        for i in fleet:
            if i.wants_listing(t) and (t % 3 == 0 or t == i.register):
                registry.renew("svc", i.name, t)                  # heartbeat, and the first registration
            if i.deregister == t:
                registry.deregister("svc", i.name)
        addresses = resolver.resolve(t)
        ok = False
        for k in range(1 + retries):                              # first attempt plus `retries` more on other addresses
            if not addresses:
                break
            pick = addresses[(turn + k) % len(addresses)]
            if by_name[pick].serving(t):
                ok = True
                break
            wasted += 1
        turn += 1
        failed += not ok
    return failed, wasted

# plan      drain retries cache  failed  wasted attempts
for plan, drain, retries, cache in (("naive", 0, 0, 30), ("naive", 0, 1, 30), ("eager", 30, 0, 30), ("eager", 30, 0, 2),
                                    ("graceful", 0, 0, 30), ("graceful", 30, 0, 30), ("graceful", 30, 0, 2)):
    failed, wasted = rolling_deploy(plan, drain, dns_ttl=cache, retries=retries)
    print(f"{plan:9} {drain:>5} {retries:>7} {cache:>5} {failed:>7} {wasted:>16}")
# naive         0       0    30      17               17
# naive         0       1    30       0               17
# eager        30       0    30       0                0
# eager        30       0     2       4                4
# graceful      0       0    30      12               12
# graceful     30       0    30       0                0
# graceful     30       0     2       0                0

# dns ttl drain   0 drain  10 drain  20 drain  30 drain  60
for dns_ttl in (5, 30, 60):
    row = [rolling_deploy("graceful", d, dns_ttl=dns_ttl)[0] for d in (0, 10, 20, 30, 60)]
    print(f"{dns_ttl:>7} " + " ".join(f"{f:>9}" for f in row))
#       5         0         0         0         0         0
#      30        12         5         0         0         0
#      60        26        18        10         6         0

def expected_attempts(f, k):
    return sum(f ** i for i in range(k))

# failure rate  1 try  3 tries  5 tries
for f in (0.0, 0.1, 0.5, 0.9, 1.0):
    print(f"{f:>12.1f} {expected_attempts(f, 1):>6.2f} {expected_attempts(f, 3):>8.2f} {expected_attempts(f, 5):>8.2f}")
#          0.0   1.00     1.00     1.00
#          0.1   1.00     1.11     1.11
#          0.5   1.00     1.75     1.94
#          0.9   1.00     2.71     4.10
#          1.0   1.00     3.00     5.00

class CircuitBreaker:
    """Per-address breaker: opens after `threshold` consecutive failures, lets one request test after `cooldown`."""
    def __init__(self, threshold=3, cooldown=10):
        self.threshold, self.cooldown = threshold, cooldown
        self.failures, self.opened_at = 0, None

    def allows(self, now):
        if self.opened_at is None:
            return True
        return now - self.opened_at >= self.cooldown            # half-open: let one request test the water

    def record(self, ok, now):
        if ok:
            self.failures, self.opened_at = 0, None
        else:
            self.failures += 1
            if self.failures >= self.threshold or self.opened_at is not None:
                self.opened_at = now

def run_policy(policy, ticks=100, dead_from=20, dead_until=80):
    addresses = ["10.0.0.1", "10.0.0.2", "10.0.0.3"]
    breakers = {a: CircuitBreaker() for a in addresses}
    failed = wasted = 0
    for t in range(ticks):
        up = lambda a: not (a == "10.0.0.3" and dead_from <= t < dead_until)
        order = [addresses[(t + k) % 3] for k in range(3)]
        if policy == "breaker":
            order = [a for a in order if breakers[a].allows(t)] or order     # skip open breakers if possible
        attempts = 1 if policy == "none" else 2
        ok = False
        for a in order[:attempts]:
            result = up(a)
            if policy == "breaker":
                breakers[a].record(result, t)
            if result:
                ok = True
                break
            wasted += 1
        failed += not ok
    return failed, wasted

# policy    failed requests  wasted attempts
for policy in ("none", "retry", "breaker"):
    failed, wasted = run_policy(policy)
    print(f"{policy:8} {failed:>16} {wasted:>16}")
# none                   20               20
# retry                   0               20
# breaker                 0                7

class Pod:
    def __init__(self, name, labels, ready=False):
        self.name, self.labels, self.ready = name, labels, ready

def endpoints(pods, selector):
    """Ready pods whose labels match every key in the selector."""
    return sorted(p.name for p in pods if p.ready and all(p.labels.get(k) == v for k, v in selector.items()))

pods = [Pod(f"web-{i}", {"app": "web", "ver": "v1"}, ready=True) for i in (1, 2, 3)]
selector = {"app": "web"}
# start               : ['web-1', 'web-2', 'web-3']
pods.append(Pod("web-4", {"app": "web", "ver": "v2"}))
# v2 pod booting      : ['web-1', 'web-2', 'web-3']
pods[-1].ready = True
# v2 pod ready        : ['web-1', 'web-2', 'web-3', 'web-4']
pods[0].ready = False
# web-1 draining      : ['web-2', 'web-3', 'web-4']
# canary selector v2  : ['web-4']
```

</details>

1. **Smallest drain.** With `dns_ttl=30` and `registry_ttl=10`, find the smallest drain (0 to 40) at which the graceful plan has zero failed requests.
2. **Cache sizes.** For the graceful plan with drain 20, count failed requests for client cache TTLs of 5, 30, 60 and 120. Explain which cache you would shorten first.
3. **Retry load.** Simulate 100,000 requests with a per-attempt failure probability of 0.5 and up to 3 tries. Compare the average attempts per request with `expected_attempts(0.5, 3)`, and the fraction of requests that still fail with `0.5 ** 3`.
4. **Retry budget.** Implement a budget that allows a retry only while retries so far are at most 10% of the requests sent. With the service completely down (every attempt fails), compare the attempts per request for plain 3-try retries and the budgeted version.
5. **Cooldown.** In the breaker scenario the dead instance recovers at `t=80`. For cooldowns of 3, 10 and 30, report the wasted attempts and the first tick at or after 80 at which `10.0.0.3` receives a successful request.
6. **Rolling update of a Service.** Using `Pod` and `endpoints`, perform a rolling update of three `v1` pods to `v2`: add one `v2` pod, mark it ready, then drop one `v1` pod, three times. Print the endpoints after each step and the smallest number of endpoints at any moment.

<details>
<summary>Solutions</summary>

1. Sweep the drain:

```python no-run
for drain in range(0, 41):
    if rolling_deploy("graceful", drain, dns_ttl=30)[0] == 0:
        print("smallest drain with no failures:", drain)
        break
# smallest drain with no failures: 19
```

   Zero failures first appear at 19, a little earlier than the cache TTL of 30, because in this particular schedule the cache refreshes happen to line up. A client that refreshed just before the deregistration holds the old list for up to 30 more ticks, so the safe drain is the **full cache TTL** (30), not the smallest value that passed one test.

2. Run the sweep:

```python no-run
for dns_ttl in (5, 30, 60, 120):
    print(dns_ttl, rolling_deploy("graceful", 20, dns_ttl=dns_ttl)[0])
# 5 0
# 30 0
# 60 10
# 120 38
```

   The 5 and 30 tick caches are covered by a 20 tick drain, but 60 and 120 are not: some clients still hold the old address when it stops. Shorten the **longest cache in the path** first (or lengthen the drain), because the sum is dominated by the biggest TTL.

3. Simulate the attempts:

```python no-run
rng3 = random.Random(3)
attempts_total = failures = 0
for _ in range(100000):
    for k in range(3):
        attempts_total += 1
        if rng3.random() >= 0.5:
            break
    else:
        failures += 1
print(round(attempts_total / 100000, 3), expected_attempts(0.5, 3), round(failures / 100000, 3), 0.5 ** 3)
# 1.747 1.75 0.126 0.125
```

   The simulated average is about 1.75 attempts per request, matching `1 + 0.5 + 0.25`, and about 12.5% of requests still fail after three tries.

4. Count retries against requests sent:

```python no-run
def attempts_per_request(budget, requests=10000, tries=3):
    sent = retries = 0
    for _ in range(requests):
        sent += 1
        for _ in range(tries - 1):                                 # every attempt fails: the service is down
            if budget is None or retries <= 0.10 * sent:
                retries += 1
            else:
                break
    return (sent + retries) / sent

print(attempts_per_request(None), round(attempts_per_request(0.10), 2))
# 3.0 1.1
```

   Plain 3-try retries triple the load (3.0 attempts per request); the budgeted client stays near 1.1, so a failing service is not buried.

5. A longer cooldown wastes fewer attempts but takes longer to resume. A small variation of `run_policy` records the first successful use of `10.0.0.3` after `t=80`:

```python no-run
def breaker_run(cooldown, ticks=140, dead_from=20, dead_until=80):
    addresses = ["10.0.0.1", "10.0.0.2", "10.0.0.3"]
    breakers = {a: CircuitBreaker(3, cooldown) for a in addresses}
    wasted, first_back = 0, None
    for t in range(ticks):
        up = lambda a: not (a == "10.0.0.3" and dead_from <= t < dead_until)
        order = [addresses[(t + k) % 3] for k in range(3)]
        order = [a for a in order if breakers[a].allows(t)] or order
        for a in order[:2]:
            result = up(a)
            breakers[a].record(result, t)
            if result:
                if a == "10.0.0.3" and t >= dead_until and first_back is None:
                    first_back = t
                break
            wasted += 1
    return wasted, first_back

for cooldown in (3, 10, 30):
    print(cooldown, breaker_run(cooldown))
# 3 (20, 80)
# 10 (7, 86)
# 30 (4, 86)
```

   Cooldown 3 wastes the most attempts (20) but returns to the recovered instance at once (`t=80`). Cooldowns 10 and 30 waste 7 and 4 attempts, and in this schedule both resume at `t=86`; the worst case for a cooldown of `c` is `c` ticks after recovery, so 30 can leave a healthy instance idle for half a minute. Pick the cooldown from how costly a wasted attempt is compared with an idle instance.

6. Perform the three steps:

```python no-run
fleet = [Pod(f"web-{i}", {"app": "web", "ver": "v1"}, ready=True) for i in (1, 2, 3)]
smallest = len(endpoints(fleet, {"app": "web"}))
for step in range(3):
    new = Pod(f"web-v2-{step + 1}", {"app": "web", "ver": "v2"})
    fleet.append(new)
    new.ready = True
    after_add = endpoints(fleet, {"app": "web"})
    old = [p for p in fleet if p.labels["ver"] == "v1"][0]
    fleet.remove(old)
    after_drop = endpoints(fleet, {"app": "web"})
    smallest = min(smallest, len(after_add), len(after_drop))
    print(step + 1, after_add, after_drop)
# 1 ['web-1', 'web-2', 'web-3', 'web-v2-1'] ['web-2', 'web-3', 'web-v2-1']
# 2 ['web-2', 'web-3', 'web-v2-1', 'web-v2-2'] ['web-3', 'web-v2-1', 'web-v2-2']
# 3 ['web-3', 'web-v2-1', 'web-v2-2', 'web-v2-3'] ['web-v2-1', 'web-v2-2', 'web-v2-3']
print("smallest endpoint count:", smallest)
# smallest endpoint count: 3
```

   Because each new pod is made ready **before** an old one is removed, the list never drops below three endpoints. Reversing the order (remove first, add later) would dip to two for a while.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Registries, Health Checks and TTLs](01-registries-health-checks-and-ttls.md) · [DNS Discovery and Caching Pitfalls](02-dns-discovery-and-caching-pitfalls.md) · [Rolling Deploys, Retries and Circuit Breakers](03-rolling-deploys-retries-and-circuit-breakers.md)
