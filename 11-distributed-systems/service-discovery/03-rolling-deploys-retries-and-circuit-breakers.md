# Rolling Deploys, Retries and Circuit Breakers

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md), the [topic overview](README.md). The two earlier lessons ([registries](01-registries-health-checks-and-ttls.md) and [DNS caching](02-dns-discovery-and-caching-pitfalls.md)) explain the pieces; this lesson is self-contained and repeats the small classes it needs. **You will learn:** how a **rolling deploy** goes wrong when discovery is stale (a worked scenario, measured), the **correct shutdown order** and how long to wait, how **client retries** hide failures but multiply load, how a **circuit breaker** stops clients wasting attempts on a dead instance, and how a **Kubernetes-style Service** with **readiness** solves the same problems (described with hedging).

## 1. In plain words

A **rolling deploy** replaces the old version of a service with a new one **one instance at a time**, so the service never goes fully down. It is the stress test for service discovery, because during a deploy the address list changes constantly while clients keep calling.

**Everyday analogy:** a bakery changing its shop counter staff during opening hours. A new person is hired and trained at the back (not ready yet); only then does the sign at the door change to point at them; the departing person finishes serving the queue before going home; and customers who read an old sign may still walk to the wrong counter for a while. Four things can go wrong, and each has a counterpart in software:

1. **The new staff member is announced before they are ready** (an instance registers before it can serve).
2. **The old one leaves without telling anyone** (an instance stops without deregistering).
3. **The old one leaves immediately after telling the manager**, but customers hold old signs (an instance deregisters and stops at once; caches still point at it).
4. **A customer at a closed counter gives up** (a client that does not retry loses the request).

## 2. The scenario

Four instances `i1` to `i4` of the old version serve one request per tick. The deploy replaces them one at a time, 45 ticks apart. Each new instance `n1` to `n4` takes **5 ticks to boot** before it can serve. Clients resolve the list through a **cache with a 30 tick TTL** (like a DNS cache), and the registry's own TTL is 10 ticks with renewals every 3 ticks. We count the requests that fail, and the **wasted attempts** (a request sent to an address that was not serving).

Three deploy styles are compared:

- **naive:** kill the old instance immediately (no deregistration); the new instance registers as soon as its process starts, before it is ready.
- **eager:** the old instance deregisters and drains for `drain` ticks before stopping, but the new instance still registers before it is ready.
- **graceful:** the new instance registers only when ready, then the old one deregisters, **drains** for `drain` ticks (long enough for caches to expire) and stops.

```python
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

print(f"{'plan':9} {'drain':>5} {'retries':>7} {'cache':>5} {'failed':>7} {'wasted attempts':>16}")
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
```

Reading the table (229 requests in each run):

- **naive** fails 17 requests: the dead old instance stays listed (registry TTL plus the client's cache) and the new instance is listed before it is ready.
- **naive with one retry** fails none, but it still **wasted 17 attempts**: every failure was hidden by an extra round trip. Retries are a bandwidth-and-latency bill, not a fix.
- **eager with a 30 tick cache** fails none, but only by luck: the client cache happens not to refresh while the new instance is booting. With a **2 tick cache** the same deploy fails 4 requests, because clients now see the **booting instance** in the list and send it traffic it cannot serve. The drain fixed the old instance, not the new one.
- **graceful with no drain** fails 12: deregistering at once does nothing for clients whose cache still contains the old address, and the old instance has already stopped.
- **graceful with a 30 tick drain** fails **none** and wastes none, with a 30 tick cache and with a 2 tick one: the new instance joins only when ready, and the old one keeps serving until every cache that could hold it has expired.

### How long must the drain be?

The drain has to outlast the clients' caches. The sweep below uses the graceful plan and varies the drain and the cache TTL.

```python
print(f"{'dns ttl':>7} " + " ".join(f"drain {d:>3}" for d in (0, 10, 20, 30, 60)))
# dns ttl drain   0 drain  10 drain  20 drain  30 drain  60
for dns_ttl in (5, 30, 60):
    row = [rolling_deploy("graceful", d, dns_ttl=dns_ttl)[0] for d in (0, 10, 20, 30, 60)]
    print(f"{dns_ttl:>7} " + " ".join(f"{f:>9}" for f in row))
#       5         0         0         0         0         0
#      30        12         5         0         0         0
#      60        26        18        10         6         0
```

Failures fall as the drain grows and reach zero once the drain covers the clients' cache TTL. A client cache of 5 needs only a short drain; a cache of 60 needs more than 30. This is the same lesson as the staleness sums of the previous lesson, applied to shutdown: **wait for the sum of the caches in the path before you stop the old instance**.

## 3. Retries: they hide failures, and they multiply load

A **retry** sends the request again, ideally to a different instance. In the scenario it turned 17 failures into 0 visible errors. But retries have two costs.

- **Latency:** each failed attempt adds a timeout or a refused connection before the next attempt.
- **Load:** when the whole service is struggling, every client retrying makes it worse (a **retry storm**). If a request is attempted up to `k` times and each attempt fails with probability `f`, the expected number of attempts per request is `1 + f + f^2 + ... + f^(k-1)`.

```python
import random

def expected_attempts(f, k):
    return sum(f ** i for i in range(k))

print(f"{'failure rate':>12} {'1 try':>6} {'3 tries':>8} {'5 tries':>8}")
# failure rate  1 try  3 tries  5 tries
for f in (0.0, 0.1, 0.5, 0.9, 1.0):
    print(f"{f:>12.1f} {expected_attempts(f, 1):>6.2f} {expected_attempts(f, 3):>8.2f} {expected_attempts(f, 5):>8.2f}")
#          0.0   1.00     1.00     1.00
#          0.1   1.00     1.11     1.11
#          0.5   1.00     1.75     1.94
#          0.9   1.00     2.71     4.10
#          1.0   1.00     3.00     5.00
```

When 10% of attempts fail, retrying costs only 11% more traffic. When the service is **down** (failure rate 1.0) three tries mean **three times the load** on a system that is already failing, five tries five times. Defences: **limit retries** to one or two, use **exponential backoff with jitter** (wait longer between tries, randomised so clients do not synchronise), and keep a **retry budget** (retries may add at most, say, 10% to the request rate). Retries are also only safe for operations that are **idempotent**, or protected by an idempotency key, because a request that timed out may have succeeded.

## 4. The circuit breaker: stop sending to what is failing

If an instance is dead (or slow) and still listed, every request that lands on it wastes an attempt. A **circuit breaker** remembers recent failures per address and **stops sending** to an address for a while.

- **Closed:** normal; requests flow.
- **Open:** after `threshold` consecutive failures, skip this address for a `cooldown`.
- **Half-open:** when the cooldown ends, let one request through. Success closes the breaker; failure re-opens it.

The scenario: three instances, one (`10.0.0.3`) dead from `t=20` to `t=80` but still listed in the (stale) list. 100 requests, one per tick. We compare no retry, one retry on another address, and a retry plus breaker.

```python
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

print(f"{'policy':8} {'failed requests':>16} {'wasted attempts':>16}")
# policy    failed requests  wasted attempts
for policy in ("none", "retry", "breaker"):
    failed, wasted = run_policy(policy)
    print(f"{policy:8} {failed:>16} {wasted:>16}")
# none                   20               20
# retry                   0               20
# breaker                 0                7
```

Without protection every request that lands on the dead instance fails: 20 of 100. A retry saves every request but wastes 20 attempts. The breaker also saves every request and wastes only **7**: three failures to open it, then a single test request every cooldown (10 ticks). It keeps working after recovery too: once `10.0.0.3` is back at `t=80`, the next half-open test succeeds and traffic returns (practice question 5 measures when). The settings are a trade: a **low threshold** reacts fast but opens on a blip; a **long cooldown** wastes few attempts but is slow to come back.

Note that a breaker is a **client-side health check from real traffic**. It is local to each client and needs no central coordination, which makes it a good partner for a registry that is always a little out of date.

## 5. A Kubernetes-style Service and endpoints

Kubernetes (described here at a high level, details vary by version and setup) wraps the pieces above. A **Service** has a stable name and virtual address and a **selector** (a set of labels). The platform watches the **pods** (instances) and builds the **endpoints** list: the pods whose labels match the selector **and that are ready**. A **readiness probe** decides "ready"; a pod that is starting, failing its probe or terminating is not in the list. The routing component on each node (kube-proxy or an equivalent) sends Service traffic only to listed endpoints.

```python
class Pod:
    def __init__(self, name, labels, ready=False):
        self.name, self.labels, self.ready = name, labels, ready

def endpoints(pods, selector):
    """Ready pods whose labels match every key in the selector."""
    return sorted(p.name for p in pods if p.ready and all(p.labels.get(k) == v for k, v in selector.items()))

pods = [Pod(f"web-{i}", {"app": "web", "ver": "v1"}, ready=True) for i in (1, 2, 3)]
selector = {"app": "web"}
print("start               :", endpoints(pods, selector))
# start               : ['web-1', 'web-2', 'web-3']
pods.append(Pod("web-4", {"app": "web", "ver": "v2"}))
print("v2 pod booting      :", endpoints(pods, selector))
# v2 pod booting      : ['web-1', 'web-2', 'web-3']
pods[-1].ready = True
print("v2 pod ready        :", endpoints(pods, selector))
# v2 pod ready        : ['web-1', 'web-2', 'web-3', 'web-4']
pods[0].ready = False
print("web-1 draining      :", endpoints(pods, selector))
# web-1 draining      : ['web-2', 'web-3', 'web-4']
print("canary selector v2  :", endpoints(pods, {"app": "web", "ver": "v2"}))
# canary selector v2  : ['web-4']
```

Two things to notice. The booting pod is **not** listed until it is ready, which fixes the "announced before ready" problem by construction. A pod that is shutting down is removed from the list, and in practice (hedged) removal and the pod's own termination signal happen at about the same time, so applications commonly wait a few seconds before exiting so that routers have time to stop sending them traffic: the drain step in another guise. Selectors give you canaries and blue/green releases for free: a Service that selects `ver: v2` sees only the new pods.

## 6. What changes in real systems

- **Platforms automate the order:** deploy tools mark instances unready, wait for readiness, respect minimum-available limits and drain before stopping. You still have to write applications that stop accepting new work and finish old work on request.
- **Draining has a cost:** a stuck request can hold up a deploy forever, so shutdowns have a deadline after which the instance is killed.
- **Retries and timeouts live together:** a retry without a timeout waits forever; a timeout without a retry fails on one slow instance. Many clients add a budget so retries cannot dominate traffic.
- **Breakers are often combined with outlier detection:** a proxy or mesh ejects an instance that returns several errors in a row for a period (hedged: terms and settings differ per product).
- **Load balancers have the same readiness idea:** cloud load balancers use health checks with thresholds before sending traffic to a new target.

## 7. Common mistakes

- Registering an instance before it can serve (no readiness gate).
- Stopping the old instance the moment it deregisters, ignoring caches that still point at it.
- Retrying everything, including non-idempotent operations, with no limit, backoff or jitter.
- Retries on every layer at once (client, gateway, service): three layers with three tries each is 27 attempts for one request.
- A circuit breaker shared in a way that one noisy client opens it for everybody, or with a cooldown so long that a recovered instance stays unused.
- Treating deploy errors as "normal" instead of measuring failed requests during rollouts.
- Setting a drain longer than the platform's kill deadline, so the drain never completes.

## 8. Two real-world examples

**Example 1: The deploy that caused a spike every time** (an illustrative scenario). A service deployed every few hours and each rollout produced a short burst of errors. Investigation showed three causes, one per step of the sequence: new instances were listed before their caches were warm and their ports open; old instances exited as soon as they received the stop signal, while load balancer targets and client caches still held them; and clients did not retry. The team added a readiness gate, a pre-stop wait roughly equal to the longest cache TTL, and one retry with a small random delay. Rollouts stopped producing visible errors.

**Example 2: The retry storm** (an illustrative scenario). A downstream dependency became slow. Each of three layers of the calling service retried failed calls three times, so one user request could turn into 27 calls, and the slow dependency was buried under traffic it could not serve, so it stayed down longer. Capping retries to the outermost layer, adding a retry budget and a circuit breaker that stopped calls to a failing dependency let it recover in minutes.

(Both are illustrative composites of well-known failure patterns, not accounts of one specific company.)

## 9. Practice

1. **Smallest drain.** With `dns_ttl=30` and `registry_ttl=10`, find the smallest drain (0 to 40) at which the graceful plan has zero failed requests.
2. **Cache sizes.** For the graceful plan with drain 20, count failed requests for client cache TTLs of 5, 30, 60 and 120. Explain which cache you would shorten first.
3. **Retry load.** Simulate 100,000 requests with a per-attempt failure probability of 0.5 and up to 3 tries. Compare the average attempts per request with `expected_attempts(0.5, 3)`, and the fraction of requests that still fail with `0.5 ** 3`.
4. **Retry budget.** Implement a budget that allows a retry only while retries so far are at most 10% of the requests sent. With the service completely down (every attempt fails), compare the attempts per request for plain 3-try retries and the budgeted version.
5. **Cooldown.** In the breaker scenario the dead instance recovers at `t=80`. For cooldowns of 3, 10 and 30, report the wasted attempts and the first tick at or after 80 at which `10.0.0.3` receives a successful request.
6. **Rolling update of a Service.** Using `Pod` and `endpoints`, perform a rolling update of three `v1` pods to `v2`: add one `v2` pod, mark it ready, then drop one `v1` pod, three times. Print the endpoints after each step and the smallest number of endpoints at any moment.

<details>
<summary>Solutions</summary>

1. Sweep the drain:

```python
for drain in range(0, 41):
    if rolling_deploy("graceful", drain, dns_ttl=30)[0] == 0:
        print("smallest drain with no failures:", drain)
        break
# smallest drain with no failures: 19
```

   Zero failures first appear at 19, a little earlier than the cache TTL of 30, because in this particular schedule the cache refreshes happen to line up. A client that refreshed just before the deregistration holds the old list for up to 30 more ticks, so the safe drain is the **full cache TTL** (30), not the smallest value that passed one test.

2. Run the sweep:

```python
for dns_ttl in (5, 30, 60, 120):
    print(dns_ttl, rolling_deploy("graceful", 20, dns_ttl=dns_ttl)[0])
# 5 0
# 30 0
# 60 10
# 120 38
```

   The 5 and 30 tick caches are covered by a 20 tick drain, but 60 and 120 are not: some clients still hold the old address when it stops. Shorten the **longest cache in the path** first (or lengthen the drain), because the sum is dominated by the biggest TTL.

3. Simulate the attempts:

```python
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

```python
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

```python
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

```python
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

## 10. Check yourself

1. Name four things that can go wrong in a rolling deploy when discovery is stale.
2. What is the correct order for replacing an instance, and why must the drain outlast the caches?
3. Why did retries turn 17 failed requests into none but still count as a cost?
4. If each attempt fails with probability `f`, what is the expected number of attempts for up to 3 tries, and what does it mean when the service is down?
5. What are good defences against a retry storm?
6. Describe the three states of a circuit breaker.
7. Why did the circuit breaker waste fewer attempts than plain retries, and what is the trade-off of the cooldown?
8. How does a readiness probe in a Service/endpoints model prevent the "announced before ready" problem?

<details>
<summary>Answers</summary>

1. A new instance is listed before it is ready; an old instance stops without deregistering; it deregisters and stops at once while client caches still point at it; clients do not retry, so each of these costs requests.
2. Start the new instance and wait for readiness, register it, deregister the old one, keep serving through a drain that lasts at least the total staleness of the caches clients might hold, then stop it. Otherwise clients with a cached list keep sending requests to an instance that has already exited.
3. A retry moves the failed request to another instance, so the caller sees success. But every failed attempt used a round trip and some latency, and when many requests fail the retries add load: in the scenario 17 attempts were wasted.
4. `1 + f + f^2`. When the service is down (`f = 1`) it is 3 attempts per request, triple the load on a failing service.
5. Limit the number of tries, use exponential backoff with jitter, cap retries with a budget relative to normal traffic, retry at only one layer and only for idempotent operations, and add a circuit breaker.
6. Closed: requests flow and failures are counted. Open: after a threshold of consecutive failures, the address is skipped for a cooldown. Half-open: after the cooldown one request is allowed through; success closes the breaker, failure opens it again.
7. After three failures it stops sending to the dead address and only tests it once per cooldown, instead of trying it on a third of the requests. A short cooldown reacts quickly to recovery but wastes more attempts; a long one wastes fewer but delays reuse of a recovered instance.
8. The endpoints list contains only pods whose readiness probe passes, so a booting pod receives no traffic until it is ready, and a pod that stops being ready is removed.

</details>

[Back to Distributed Systems](../README.md)
