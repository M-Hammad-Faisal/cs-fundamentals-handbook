# Registries, Health Checks and TTLs

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md), [replication and sharding](../replication-sharding/01-replication-and-sharding.md) (helpful), the [topic overview](README.md). **You will learn:** why clients cannot hard-code server addresses, the difference between **client-side** and **server-side** discovery, how a **service registry** works with **TTL registrations**, how **heartbeats** compare with **active health checks** (including the "zombie" instance a heartbeat cannot catch), how to **deregister** and **drain** an instance safely, and how to **balance load** across what the registry returns (round robin, random, least connections, power of two choices). Everything is simulated with a logical clock, so the numbers repeat exactly.

## 1. In plain words

A client wants to call "the billing service". Behind that name there may be one machine or fifty, and the list changes all day: deploys replace machines, crashes remove them, autoscaling adds more. If the client had a fixed address in its configuration it would break on the first deploy. The fix is a **phone book**: a **service registry** that maps a **service name** to the **current list of healthy addresses**. This is **service discovery**.

Three questions run through the whole topic:

1. **How does the list get in?** Instances **register** themselves (or a platform registers them).
2. **How does the list stay true?** Instances must **keep proving they are alive**, and dead ones must be **removed**.
3. **How does a client use the list?** It picks one address, ideally spreading the load.

**Everyday analogy:** a restaurant's list of waiters on shift. A waiter signs in when they arrive and has to tick the sheet every half hour; if the tick does not come, the manager crosses them off (maybe they went home without telling anyone). Customers ask the manager "who is free?" rather than memorising names. The weaknesses are the same too: a waiter may be ticked as present while asleep in the kitchen, or crossed off while only washing their hands.

## 2. Client-side versus server-side discovery

There are two places where "look up the list and pick one" can happen.

| | Client-side discovery | Server-side discovery |
|---|---|---|
| Who asks the registry | Every client (or its library) | A load balancer or proxy |
| Who picks the instance | The client | The load balancer |
| Hops per request | One (client to instance) | Two (client to balancer to instance) |
| Client complexity | High: needs registry access and balancing logic in every language | Low: one stable address |
| Retry on a dead instance | The client must do it | The balancer can do it |
| Extra moving part | None (but the registry must be reachable) | The balancer itself must be highly available |
| Typical examples (hedged) | gRPC client-side balancing, Eureka-style client libraries | Cloud load balancers, Kubernetes Services via kube-proxy, API gateways |

The two styles behave differently when the registry still lists an instance that has just died. Below, `10.0.0.3` has crashed but its registration has not expired yet. The client-side client picks round-robin from the list and has no safety net; the server-side balancer notices the connection refusal and tries the next address.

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

print("client-side, 30 requests, failed:", client_side(reg, 1, 30))
# client-side, 30 requests, failed: 10
print("server-side, 30 requests, (failed, extra attempts):", server_side(reg, 1, 30))
# server-side, 30 requests, (failed, extra attempts): (0, 10)
```

One third of the client-side requests land on the dead instance and fail. The balancer hides the failure from the caller, but it paid for it: each hidden failure is an **extra attempt**, so latency rises and the dead instance still wastes capacity until it leaves the registry. Real clients can retry too, which is why the next lessons spend time on **retries** and **circuit breaking**; the point here is that *where* the logic lives changes who has to implement it.

## 3. A registry with TTL registrations

The registry in section 2 already contains the central idea. An instance **registers with a TTL** and must **renew** (send a heartbeat) before it runs out; the registry forgets anyone who stops renewing. It is the same idea as a [lease](../leader-election-and-leases/README.md) applied to addresses instead of leadership.

```python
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
print("with a health check vetoing .2 at t=16:", reg.healthy("billing", 16, check=lambda a: a != "10.0.0.2"))
# with a health check vetoing .2 at t=16: ['10.0.0.1']
```

The crashed `10.0.0.3` stayed in the answer until its TTL ran out (at `t=9` it is still listed, at `t=11` it is gone). **The TTL is your detection delay**: clients may be sent to a dead instance for up to one TTL. Short TTLs detect faster but make the registry busier and risk evicting an instance that merely missed a heartbeat. The renewal interval should be a fraction of the TTL (two to three renewals per TTL is typical), exactly as in the lease lesson.

The `check` argument is a **health check** applied at lookup time: the registry (or the client) can additionally veto an instance that is registered but unhealthy.

## 4. Heartbeats versus active health checks

There are two ways to learn whether an instance is alive.

- **Heartbeat (push):** the instance tells the registry "still here" every few seconds. Cheap for the registry, scales with the number of instances, but it proves only that the **heartbeat code** is running.
- **Active probe (pull):** the registry (or a separate checker) calls the instance, for example an HTTP `GET /health`, and expects a good answer. It tests the **real service path**, but each probe is a **round trip**: both the request and the reply must arrive, and the checker must reach every instance.

Both use a **strike count** (evict only after several misses in a row) so one lost message does not remove a healthy instance. Because a probe needs two messages and a heartbeat one, probes are more easily fooled by loss. The simulation below counts false evictions of a perfectly healthy instance over 100,000 intervals with three strikes, and compares it with the prediction `(chance of one miss)^3`.

```python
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

print(f"{'message loss':>12} {'heartbeat':>10} {'predicted':>10} {'probe':>7} {'predicted':>10}")
# message loss  heartbeat  predicted   probe  predicted
for loss in (0.02, 0.05, 0.10):
    miss_probe = 1 - (1 - loss) ** 2
    print(f"{loss:>12.2f} {false_evictions('heartbeat', loss):>10} {100000 * loss ** 3:>10.0f} "
          f"{false_evictions('probe', loss):>7} {100000 * miss_probe ** 3:>10.0f}")
#         0.02          0          1       5          6
#         0.05         10         13      78         93
#         0.10         83        100     594        686
```

At 10% loss a three-strike heartbeat wrongly evicts a healthy instance roughly 83 times in 100,000 intervals; a three-strike probe does so roughly 594 times. (The predictions are a little higher because the simulation resets the streak after an eviction.) Probes are therefore often made **more tolerant**: more strikes, or a probe sent over a reliable local path.

What the probe buys is **truthfulness**. Consider a **zombie**: a process whose heartbeat thread is still running but whose application is deadlocked. A heartbeat says "alive" forever; a probe of the real health endpoint says "unhealthy" and gets it removed.

```python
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
print("listed by heartbeat:", by_heartbeat.healthy("svc", 31))
# listed by heartbeat: ['a', 'b']
print("listed by probe    :", by_probe.healthy("svc", 31))
# listed by probe    : ['a']
```

Many platforms combine the two: a fast heartbeat for liveness and a separate **readiness** check for "may receive traffic now" (Kubernetes distinguishes liveness from readiness probes in this spirit).

## 5. Deregistration and draining

An instance that is **stopped on purpose** should leave the registry **before** it stops serving. Otherwise clients keep sending it work until its TTL expires.

1. **Deregister** (or mark itself unready) so no *new* requests arrive.
2. **Drain:** let in-flight requests finish.
3. **Stop.**

A **crash** does none of this, so it must be absorbed by the TTL. The simulation takes instance `10.0.0.1` down from `t=20` to `t=40`. It sends 6 requests per tick round-robin over whatever the registry returns, with a TTL of 10 and renewals every 3 ticks. In the *crash* case the instance simply vanishes; in the *drain* case it deregisters at `t=19`.

```python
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
```

The crash case loses requests for as long as the dead instance is still listed (its last renewal at `t=18` kept it alive in the registry until `t=28`). The drain case loses none, because the instance left first. Note the rule behind it: **the time to wait before stopping is the total staleness of every list a client might hold**; with caches in the path, that is longer than the registry TTL (see the [next lesson](02-dns-discovery-and-caching-pitfalls.md)).

## 6. Load balancing across instances

The registry returns several healthy addresses; something must choose. The choice matters most when instances are **not equally capable**. The simulation below has four instances: three that take 3 ticks per request and one slow one that takes 6. Requests arrive randomly (90% chance per tick), each instance serves one request at a time in order, and we measure the **latency** (waiting plus service).

```python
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

print(f"{'policy':18} {'mean':>8} {'p95':>6} {'max':>6}")
# policy                 mean    p95    max
for policy in ("round robin", "random", "least connections", "power of two"):
    mean, p95, worst = simulate(policy)
    print(f"{policy:18} {mean:>8.1f} {p95:>6d} {worst:>6d}")
# round robin            90.2    573    704
# random                 93.9    589    639
# least connections       3.0      3      3
# power of two            4.5     10     17
```

Round robin and random give the slow instance one quarter of the traffic, more than it can serve (it handles one request per 6 ticks, about 0.17 per tick, but is offered about 0.22), so its queue grows without bound and the **mean latency is 20 to 30 times worse** than with load-aware choices. **Least connections** looks at how many requests each instance is currently handling and quietly stops feeding the slow one. **Power of two choices** gets nearly the same result with far less information: pick **two** random instances and send the request to the less busy of them. It needs no global view, which is why it scales to large fleets and many independent clients.

| Policy | Needs to know | Strength | Weakness |
|---|---|---|---|
| Round robin | nothing | Simple, even when instances are equal | Ignores speed and load |
| Random | nothing | No shared state between clients | Uneven by chance, ignores load |
| Least connections | each instance's active count | Adapts to slow instances | Needs a shared count; many clients each see only their own requests |
| Power of two choices | active count of two samples | Near-optimal with little information | Needs load data for the sampled pair |

## 7. What changes in real systems

- **Registries are replicated.** A single registry is a single point of failure for the whole fleet. Real ones (Consul servers, etcd, ZooKeeper, Eureka peers) run several copies, and clients **cache** the last answer so a registry outage does not stop traffic immediately.
- **Self-preservation:** if the registry suddenly stops hearing from most instances at once, the problem is probably the network or the registry, not a mass crash. Some registries then refuse to evict (practice question 6).
- **Health checks have depth.** A deep check (can the process reach its database?) catches more than a shallow one but can **remove every instance at once** when a shared dependency fails (practice question 4).
- **Registration can be automatic.** Container platforms register and deregister instances for you from their own view of readiness, and registries often carry tags (zone, version, weight) for nearby routing or canary releases.

## 8. Common mistakes

- Stopping an instance before deregistering it, so clients keep sending it traffic until the TTL ends.
- A TTL equal to the heartbeat interval, or a heartbeat thread independent of the application (it cannot see a deadlock).
- Deep health checks that fail every instance when a shared dependency is down, turning a partial outage into a total one.
- Round robin over unequal instances, or over instances that are warming up.
- Letting clients cache the instance list and forgetting that the cache adds to the staleness.
- Treating the registry as perfectly fresh: it is an eventually correct hint, so clients still need timeouts and retries.

## 9. Two real-world examples

**Example 1: The restart that dropped a few percent of requests** (an illustrative scenario). A team deployed by stopping each old instance and starting a new one. The instances never deregistered, so for the 10-second TTL after each stop the registry still advertised a dead address and roughly one request in the fleet size went to it. Error graphs showed small, regular spikes at every deploy. The fix was a shutdown hook that deregistered, waited for in-flight requests, and only then exited, plus a short drain delay.

**Example 2: The deadlocked instance that looked healthy** (an illustrative scenario). One instance of a service deadlocked its request thread pool, but a separate monitoring thread kept sending heartbeats, so it stayed in the registry and received a share of the traffic for hours, each request timing out. Switching the liveness signal to a health endpoint that exercised a real request path got it removed within a few seconds, and a restart policy replaced it.

(Both are illustrative composites of well-known failure patterns, not accounts of one specific company.)

## 10. Practice

1. **Remember failures.** Extend the server-side balancer so that when an address refuses a connection it is skipped for the next 5 ticks (a passive health check). Count extra attempts for 30 requests spread over 30 ticks, compared with the plain balancer.
2. **Choose a TTL.** An instance renews every 5 ticks and each renewal is lost with probability 20%. For TTLs of 5, 10, 15 and 20, count how often a healthy instance is wrongly absent over 2,000 checks (one check per renewal). Which TTL would you pick and why?
3. **Offered load.** In the load-balancing simulation requests arrive with probability 0.9 per tick and the four instances take 3, 3, 3 and 6 ticks per request. Compute the load each instance is *offered* under round robin and its capacity in requests per tick. Which instances are overloaded?
4. **Shallow versus deep.** Three instances each depend on one database. A health check `deep(a)` returns `db_up`; `shallow(a)` returns `True` while the process runs. What does the registry return for each check when `db_up` is `False`? Suggest a defence.
5. **Staleness budget.** A client library caches the instance list for 20 ticks. The registry TTL is 10 and instances renew every 3 ticks. After an instance crashes, what is the longest time the client can still send it requests? What would you change to get under 15?
6. **Self-preservation.** Write `healthy_guarded` for the registry: if more than half of the entries would expire at the same moment, keep serving them instead. Show the plain and guarded results after a network failure stops all heartbeats.

<details>
<summary>Solutions</summary>

1. Track an unavailable-until time per address:

```python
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

```python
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

```python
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

```python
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

```python
registry_ttl, client_cache = 10, 20
print("worst case:", registry_ttl + client_cache, "ticks")
# worst case: 30 ticks
print("with a 5-tick client cache:", registry_ttl + 5, "ticks")
# with a 5-tick client cache: 15 ticks
```

   Worst case 30 ticks. To get under 15, shorten the client cache (5 ticks gives 15, 4 gives 14) or shorten the TTL, or add retries so a stale entry costs one failed attempt instead of a failed request. The total is the **sum** of the delays, which is the rule of thumb for the next lesson as well.

6. Guard against a mass expiry:

```python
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

## 11. Check yourself

1. What problem does a service registry solve, and what are the three questions every discovery design must answer?
2. Compare client-side and server-side discovery: who picks the instance and what does each cost?
3. How does a TTL registration work, and why is the TTL your detection delay?
4. What does a heartbeat prove and not prove? Why can an active probe catch a zombie?
5. Why does a probe produce more false evictions than a heartbeat for the same message loss?
6. What are the three steps for stopping an instance safely?
7. Why do round robin and random do badly with one slow instance, and what do least connections and power of two choices do differently?
8. Name two reasons a registry should not evict everything the moment its checks fail.

<details>
<summary>Answers</summary>

1. Instances come and go, so the registry maps a name to the current healthy addresses. Questions: how addresses get in (registration), how the list stays true (renewal, checks, removal) and how a client uses it (selection, balancing).
2. Client-side: each client asks the registry and picks; one hop, no extra component, but every client carries the logic. Server-side: a balancer at a stable address does it; simpler clients and it can retry, but one extra hop and a component to keep available.
3. The instance registers with an expiry and must renew before it passes; the registry drops those that do not. A crashed instance stays listed until its last registration expires, so the TTL bounds how long clients can be sent to a dead address.
4. It proves the heartbeat code is running, not that the application can serve. A probe of the real health endpoint exercises the request path, so a deadlocked application fails it even though its heartbeat thread is fine.
5. A probe needs two messages (request and reply) to succeed and a heartbeat only one, so the chance of a miss is `1 - (1 - p)^2` against `p`; with the same strike count the probe is evicted wrongly more often.
6. Deregister (or mark unready) so no new requests arrive, drain in-flight requests (and wait for any caches of the list to expire), then stop.
7. They send the slow instance a share it cannot serve, so its queue grows. Least connections sends work to the instance with the fewest active requests, and power of two choices compares two random instances and takes the less busy one; both react to actual load.
8. A mass failure of health checks usually means the checker, the network or a shared dependency is at fault rather than every instance crashing; evicting all of them turns a partial problem into a total outage. A guard or a "panic" mode that routes to all instances anyway avoids this.

</details>

[Back to Distributed Systems](../README.md)
