# Coordination: Exercises

These problems go with the [Coordination lesson](README.md). Try each one before opening its solution.

## Problems

### Gossip, Failure Detection, Leases and Service Discovery

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math, random
import statistics
from collections import deque
import bisect, hashlib
import heapq

def spread(n, mode, rng, loss=0.0, dead=frozenset(), fanout=1):
    """Synchronous rounds. Node 0 knows the rumour. Returns rounds until every live node knows it."""
    informed = {0}
    live = [i for i in range(n) if i not in dead]
    target = len(live)
    rounds = 0
    while len(informed & set(live)) < target:
        rounds += 1
        new = set()
        for i in live:
            for _ in range(fanout):
                j = rng.randrange(n)
                if j == i or rng.random() < loss:
                    continue
                if mode in ("push", "push-pull") and i in informed and j not in dead:
                    new.add(j)
                if mode in ("pull", "push-pull") and j in informed and j not in dead:
                    new.add(i)
        informed |= new
        if rounds > 200:
            return None
    return rounds

def average_rounds(n, mode, trials=20, **kw):
    total = 0
    for t in range(trials):
        total += spread(n, mode, random.Random(1000 * n + t), **kw)
    return total / trials

for n in (10, 100, 1000, 10000):
    row = [average_rounds(n, m, trials=20 if n < 10000 else 5) for m in ("push", "pull", "push-pull")]
    print(f"{n:>6} {math.log2(n):>7.1f} {row[0]:>6.1f} {row[1]:>6.1f} {row[2]:>10.1f}")
#      N  log2 N   push   pull  push-pull
#     10     3.3    6.4    5.8        3.9
#    100     6.6   12.7    9.8        6.5
#   1000    10.0   18.1   13.9        9.2
#  10000    13.3   23.2   17.6       11.8

for loss in (0.0, 0.2, 0.5, 0.8):
    print(f"  loss={loss:.1f}: {average_rounds(1000, 'push-pull', loss=loss):.1f}")
dead = frozenset(range(1, 101))            # 10% of the nodes crashed (node 0 is alive)
dead = frozenset(range(1, 501))
# push-pull, N=1000, rounds to reach every live node
#   loss=0.0: 9.2
#   loss=0.2: 11.6
#   loss=0.5: 17.3
#   loss=0.8: 40.2
#   10% crashed: 10.2
#   50% crashed: 15.5
#   fanout 3   : 5.1

class GossipKV:
    """Each entry: key -> (timestamp, writer, value). Highest (timestamp, writer) wins."""
    def __init__(self, name):
        self.name, self.clock, self.data = name, 0, {}

    def put(self, key, value):
        self.clock += 1
        self.data[key] = (self.clock, self.name, value)

    def get(self, key):
        entry = self.data.get(key)
        return entry[2] if entry else None

    def merge(self, other_data):
        for key, entry in other_data.items():
            self.clock = max(self.clock, entry[0])          # Lamport rule: never fall behind what we have seen
            if key not in self.data or entry[:2] > self.data[key][:2]:
                self.data[key] = entry

def anti_entropy_round(nodes, rng):
    for node in nodes:
        peer = rng.choice([p for p in nodes if p is not node])
        snapshot_a, snapshot_b = dict(node.data), dict(peer.data)
        node.merge(snapshot_b)                              # push-pull: both sides learn
        peer.merge(snapshot_a)

def converged(nodes):
    return all(n.data == nodes[0].data for n in nodes)

rng = random.Random(7)
nodes = [GossipKV(f"n{i}") for i in range(8)]
nodes[0].put("colour", "red")
nodes[3].put("size", "L")
nodes[6].put("colour", "blue")        # concurrent write to the same key on another node
rounds = 0
while not converged(nodes):
    anti_entropy_round(nodes, rng)
    rounds += 1
# rounds to converge: 3
# ['blue'] ['L']

def vc_compare(a, b):
    keys = set(a) | set(b)
    a_le = all(a.get(k, 0) <= b.get(k, 0) for k in keys)
    b_le = all(b.get(k, 0) <= a.get(k, 0) for k in keys)
    return "equal" if a_le and b_le else "before" if a_le else "after" if b_le else "concurrent"

# the two concurrent writes from above, with the vector clocks a Dynamo-style store would attach
write_red, write_blue = {"n0": 1}, {"n6": 1}
# concurrent

INTERVAL = 1.0

def arrivals(rng, count, slow_after=None):
    """Arrival times of heartbeats from a healthy node, sent every INTERVAL, with jittery network delay."""
    times = []
    for k in range(count):
        base, mean_jitter = 0.05, 0.05
        if slow_after is not None and k >= slow_after:
            base, mean_jitter = 0.3, 0.4                   # the network got slower (congestion, a new route)
        delay = base + rng.expovariate(1 / mean_jitter)
        times.append(k * INTERVAL + delay)
    return sorted(times)

def fixed_false_positives(times, timeout):
    """Count times the detector would have declared a HEALTHY node dead (gap since last arrival > timeout)."""
    return sum(1 for a, b in zip(times, times[1:]) if b - a > timeout)

rng = random.Random(11)
trace = arrivals(rng, 5000)
for timeout in (1.2, 1.5, 2.0, 3.0):
    print(f"{timeout:>11.1f} {fixed_false_positives(trace, timeout):>32}")
# timeout (s)  false alarms in 5000 heartbeats
#         1.2                               50
#         1.5                                0
#         2.0                                0
#         3.0                                0

class PhiAccrual:
    """Suspicion level phi = -log10(P(a healthy node would be this late)), from recent inter-arrival times."""
    def __init__(self, window=100, min_std=0.1):
        self.intervals, self.last, self.min_std = deque(maxlen=window), None, min_std

    def heartbeat(self, t):
        if self.last is not None:
            self.intervals.append(t - self.last)
        self.last = t

    def phi(self, now):
        if len(self.intervals) < 10:
            return 0.0                                       # not enough history yet
        mean = statistics.fmean(self.intervals)
        std = max(statistics.pstdev(self.intervals), self.min_std)
        z = (now - self.last - mean) / std
        p_later = 0.5 * math.erfc(z / math.sqrt(2))          # P(interval > observed) under a normal fit
        return -math.log10(max(p_later, 1e-300))

    def detection_delay(self, threshold):
        """How long after the last heartbeat phi crosses the threshold (searching in 10 ms steps)."""
        t = 0.0
        while self.phi(self.last + t) < threshold:
            t += 0.01
        return t

def phi_false_positives(times, threshold):
    d, alarms = PhiAccrual(), 0
    for a, b in zip(times, times[1:]):
        d.heartbeat(a)
        if d.phi(b) > threshold:                             # phi at the moment the next heartbeat finally arrives
            alarms += 1
    return alarms

rng = random.Random(11)
changing = arrivals(rng, 5000, slow_after=2500)
# fixed 1.5 s timeout: 313 false alarms
# fixed 3.0 s timeout: 0 false alarms
# phi threshold 8    : 3 false alarms

for label, trace in (("fast network", arrivals(random.Random(1), 300)),
                     ("slow network", arrivals(random.Random(1), 300, slow_after=0))):
    d = PhiAccrual()
    for t in trace:
        d.heartbeat(t)
    print(f"{label}: phi 8 fires {d.detection_delay(8):.2f} s after the last heartbeat")
# fast network: phi 8 fires 1.57 s after the last heartbeat
# slow network: phi 8 fires 4.05 s after the last heartbeat

for threshold in (4, 8, 12):
    print(f"phi threshold {threshold:>2}: {phi_false_positives(changing, threshold)} false alarms")
# phi threshold  4: 6 false alarms
# phi threshold  8: 3 false alarms
# phi threshold 12: 1 false alarms

class ProbeNet:
    """Each message is lost independently with probability `loss`. A crashed node never answers."""
    def __init__(self, rng, loss, dead=()):
        self.rng, self.loss, self.dead = rng, loss, set(dead)

    def delivered(self):
        return self.rng.random() >= self.loss

    def ping(self, src, dst):
        """src asks dst 'are you alive?': request and reply must both arrive."""
        return dst not in self.dead and self.delivered() and self.delivered()

    def ping_req(self, src, helper, target):
        """src asks helper to ping target and relay the answer: four messages must all work."""
        if helper in self.dead or not self.delivered():
            return False
        return self.ping(helper, target) and self.delivered()

def single_probe_verdict(net, me, target, members):
    return "alive" if net.ping(me, target) else "dead"            # one lost packet = declared dead

def swim_verdict(net, me, target, members, k=3):
    if net.ping(me, target):
        return "alive"
    helpers = net.rng.sample([m for m in members if m not in (me, target)], k)
    if any(net.ping_req(me, h, target) for h in helpers):
        return "alive"                                             # an independent path reached it
    return "suspect"                                               # not dead yet: gossip 'suspect', give it time to refute

def suspicion_outcome(net, me, target, members, refute_tries=3):
    """A suspect gets a few chances to answer (or have someone else vouch) before it is confirmed dead."""
    for _ in range(refute_tries):
        if net.ping(me, target):
            return "alive"
    return "dead"

members = list(range(20))
for loss in (0.05, 0.10, 0.20):
    row = []
    for name in ("single", "swim", "confirm"):
        net = ProbeNet(random.Random(5), loss)
        wrong = 0
        for _ in range(20000):
            if name == "single":
                wrong += single_probe_verdict(net, 0, 1, members) == "dead"
            else:
                v = swim_verdict(net, 0, 1, members)
                if name == "confirm" and v == "suspect":
                    v = suspicion_outcome(net, 0, 1, members)
                wrong += v in ("suspect", "dead") if name == "swim" else v == "dead"
        row.append(wrong)
    print(f"{loss:>5.2f} {row[0]:>13} {row[1]:>14} {row[2]:>19}")
# healthy target, 20000 probes. Wrong verdicts out of 20000:
#  loss  single probe  SWIM suspects  SWIM confirms dead
#  0.05          1945             10                   0
#  0.10          3757            166                   2
#  0.20          7052           1502                  72

dead_net = ProbeNet(random.Random(5), 0.10, dead={1})
verdicts = []
for _ in range(1000):
    v = swim_verdict(dead_net, 0, 1, members)
    verdicts.append(suspicion_outcome(dead_net, 0, 1, members) if v == "suspect" else v)
# probes of a really crashed node that end in 'dead': 1000 of 1000

def h(text):
    return int(hashlib.md5(text.encode()).hexdigest(), 16) % 2**32

class Ring:
    def __init__(self, members, vnodes=50):
        self.points = sorted((h(f"{m}#{v}"), m) for m in members for v in range(vnodes))
        self.keys = [p for p, _ in self.points]

    def owner(self, key):
        i = bisect.bisect(self.keys, h(key)) % len(self.points)
        return self.points[i][1]

class Member:
    """Holds a gossiped view: name -> (version, state). The higher version wins, so views converge."""
    def __init__(self, name, view):
        self.name, self.view = name, dict(view)

    def ring(self):
        return Ring([n for n, (_, state) in self.view.items() if state == "up"])

    def merge(self, other_view):
        for n, (ver, state) in other_view.items():
            if n not in self.view or ver > self.view[n][0]:
                self.view[n] = (ver, state)

initial = {n: (1, "up") for n in "ABCDE"}
cluster = [Member(n, initial) for n in "ABCDE"]
cluster[0].view["F"] = (1, "up")                # F joins and tells only A
cluster[0].view["B"] = (2, "left")              # B is decommissioned; A knows

keys = [f"user{i}" for i in range(2000)]
rng = random.Random(3)
for rnd in range(7):
    rings = [m.ring() for m in cluster]
    disagree = sum(len({r.owner(k) for r in rings}) > 1 for k in keys)
    print(f"round {rnd}: {disagree / len(keys):.0%} of keys have two different owners depending on who you ask")
    snapshot = [dict(m.view) for m in cluster]
    for i, m in enumerate(cluster):
        j = rng.choice([x for x in range(len(cluster)) if x != i])
        m.merge(snapshot[j])
        cluster[j].merge(snapshot[i])
# round 0: 32% of keys have two different owners depending on who you ask
# round 1: 32% of keys have two different owners depending on who you ask
# round 2: 0% of keys have two different owners depending on who you ask
# round 3: 0% of keys have two different owners depending on who you ask
# round 4: 0% of keys have two different owners depending on who you ask
# round 5: 0% of keys have two different owners depending on who you ask
# round 6: 0% of keys have two different owners depending on who you ask

before = Ring("ABCDE")
after = Ring("ACDEF")
moved = sum(before.owner(k) != after.owner(k) for k in keys)
# B leaves and F joins: 32% of keys change owner

class LeaseService:
    """Grants one lease at a time. Every grant gets a larger token (a fencing token). Time is a logical integer."""
    def __init__(self):
        self.holder, self.expires, self.token = None, 0, 0

    def acquire(self, who, now, ttl):
        if self.holder is None or now >= self.expires:
            self.holder, self.expires, self.token = who, now + ttl, self.token + 1
            return self.token
        return None                                              # someone else still holds a valid lease

class Storage:
    def __init__(self, fencing):
        self.fencing, self.highest, self.value, self.history = fencing, 0, None, []

    def write(self, who, token, value):
        if self.fencing and token < self.highest:
            self.history.append((who, token, "REJECTED"))
            return False
        self.highest = max(self.highest, token)
        self.value = value
        self.history.append((who, token, "applied"))
        return True

def paused_leader(fencing):
    lease, store = LeaseService(), Storage(fencing)
    token_a = lease.acquire("A", now=0, ttl=10)                  # t=0  A becomes leader, lease valid until t=10
    # t=1  A checks "my lease is valid", then freezes (a long GC pause) before writing...
    token_b = lease.acquire("B", now=11, ttl=10)                 # t=11 lease expired: B becomes leader
    store.write("B", token_b, "B's data")                        # t=12 B writes
    store.write("A", token_a, "A's stale data")                  # t=15 A wakes up, still believes it is leader
    return store

for fencing in (False, True):
    s = paused_leader(fencing)
    print(f"fencing={fencing!s:5}  final value: {s.value!r:17} history: {s.history}")
# fencing=False  final value: "A's stale data"  history: [('B', 2, 'applied'), ('A', 1, 'applied')]
# fencing=True   final value: "B's data"        history: [('B', 2, 'applied'), ('A', 1, 'REJECTED')]

def random_run(seed, fencing, clients=3, ttl=10, end=300):
    rng = random.Random(seed)
    lease, store = LeaseService(), Storage(fencing)
    events = [(rng.randint(0, 5), i, "acquire", None) for i in range(clients)]
    heapq.heapify(events)
    stale_overwrites, applied_tokens = 0, []
    while events:
        now, cid, kind, token = heapq.heappop(events)
        if now > end:
            break
        who = f"c{cid}"
        if kind == "acquire":
            token = lease.acquire(who, now, ttl)
            if token is None:
                heapq.heappush(events, (now + rng.randint(1, 4), cid, "acquire", None))
            else:                                                  # got the lease: pause for a random time, then write
                pause = rng.randint(12, 25) if rng.random() < 0.05 else rng.randint(0, 3)   # rare long pause (GC, VM freeze)
                heapq.heappush(events, (now + pause, cid, "write", token))
        else:
            if store.write(who, token, f"{who}@{now}"):
                if applied_tokens and token < max(applied_tokens):
                    stale_overwrites += 1                         # an old leader clobbered a newer leader's data
                applied_tokens.append(token)
            heapq.heappush(events, (now + rng.randint(1, 6), cid, "acquire", None))
    return stale_overwrites

for fencing in (False, True):
    bad_runs = sum(random_run(seed, fencing) > 0 for seed in range(200))
    print(f"fencing={fencing!s:5}: runs with at least one stale overwrite: {bad_runs} of 200")
# fencing=False: runs with at least one stale overwrite: 150 of 200
# fencing=True : runs with at least one stale overwrite: 0 of 200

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

class Client:
    """Client-side discovery: ask the registry, then balance across the answer ourselves."""
    def __init__(self, registry, service):
        self.registry, self.service, self.turn = registry, service, 0

    def pick(self, now):
        addresses = self.registry.healthy(self.service, now)
        if not addresses:
            raise RuntimeError("no healthy instance")
        self.turn += 1
        return addresses[self.turn % len(addresses)]

reg = Registry(ttl=10)
for addr in ("10.0.0.1", "10.0.0.2", "10.0.0.3"):
    reg.register("billing", addr, now=0)
client = Client(reg, "billing")
# ['10.0.0.2', '10.0.0.3', '10.0.0.1', '10.0.0.2']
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

class CachingResolver:
    """What a DNS client does: remember the answer for `ttl` seconds, even if the registry changes."""
    def __init__(self, registry, service, ttl):
        self.registry, self.service, self.ttl = registry, service, ttl
        self.cached, self.fetched_at = None, None

    def resolve(self, now):
        if self.cached is None or now - self.fetched_at >= self.ttl:
            self.cached, self.fetched_at = self.registry.healthy(self.service, now), now
        return self.cached

reg2 = Registry(ttl=10)
for a in ("10.0.0.1", "10.0.0.2"):
    reg2.register("api", a, 0)
for dns_ttl in (5, 60):
    resolver, bad = CachingResolver(reg2, "api", dns_ttl), 0
    for now in range(1, 121):                       # .2 dies at t=20; .1 keeps renewing
        reg2.renew("api", "10.0.0.1", now)
        if now < 20:
            reg2.renew("api", "10.0.0.2", now)
        addresses = resolver.resolve(now)
        choice = addresses[now % len(addresses)]
        bad += choice == "10.0.0.2" and now >= 20
    print(f"DNS TTL {dns_ttl:>2}s: {bad} of 120 requests went to the dead instance")
# DNS TTL  5s: 5 of 120 requests went to the dead instance
# DNS TTL 60s: 20 of 120 requests went to the dead instance
```

</details>

1. **Expected rounds.** Compute `log2 N + ln N` for `N = 100, 1000, 10000` and compare with the simulated push-only rounds. Does the formula look right?
2. **Tune a timeout.** Healthy heartbeat gaps have mean 1.0 s and standard deviation 0.3 s, roughly normal. Choose a timeout giving a false-alarm probability of 0.1% per heartbeat, then 0.001%. What does each cost in detection time?
3. **Add fencing to a buggy lock.** The `BuggyLock` below hands out a lock with a TTL and returns only `True` or `False`. Change it so a paused holder cannot corrupt storage, and demonstrate it with the paused-leader scenario.
4. **Predict SWIM.** For a message loss probability `p` and `k = 3` helpers, derive the chance that a healthy target is *suspected* in one round, and compare with the simulated values for 20,000 probes.
5. **Gossip cost.** For `N = 1000` push-pull, measure rounds and the total messages (`rounds * N * fanout`) for fanout 1, 2, 3 and 5. Which fanout would you choose and why?
6. **Choose a registry TTL.** An instance renews every 3 seconds, and each renewal is lost with probability 10%. For TTLs of 3, 6 and 9 seconds, count how often the instance is wrongly absent over 1,000 checks. How would you pick the TTL?

```python no-run
class BuggyLock:
    def __init__(self):
        self.owner, self.expires = None, 0

    def acquire(self, who, now, ttl):
        if self.owner is None or now >= self.expires:
            self.owner, self.expires = who, now + ttl
            return True
        return False
```

<details>
<summary>Solutions</summary>

1. The formula is about 1 to 2 rounds below the simulation but has the right shape (about +5.6 rounds per tenfold growth):

```python no-run
for n in (100, 1000, 10000):
    print(n, round(math.log2(n) + math.log(n), 1), round(average_rounds(n, "push", trials=10), 1))
# 100 11.2 12.8
# 1000 16.9 18.1
# 10000 22.5 23.7
```

   The asymptotic formula leaves out constant terms, which is why it is a little low at these sizes.

2. Under a normal model the timeout is `mean + z * std`, where `z` is the point leaving the stated probability in the tail:

```python no-run
from statistics import NormalDist
print(round(NormalDist(1.0, 0.3).inv_cdf(0.999), 2))
# 1.93
print(round(NormalDist(1.0, 0.3).inv_cdf(0.99999), 2))
# 2.28
```

   About 1.93 s for 0.1% and 2.28 s for 0.001%: roughly 0.35 s of extra detection time buys a hundredfold reduction in false alarms. Real delays have heavier tails than a normal curve, so measure and add margin.

3. Return a token on each grant, and make storage reject lower tokens:

```python no-run
class FencedLock:
    def __init__(self):
        self.owner, self.expires, self.token = None, 0, 0

    def acquire(self, who, now, ttl):
        if self.owner is None or now >= self.expires:
            self.owner, self.expires, self.token = who, now + ttl, self.token + 1
            return self.token
        return None

lock, store = FencedLock(), Storage(fencing=True)
ta = lock.acquire("A", 0, 10)
tb = lock.acquire("B", 11, 10)
print(ta, tb, lock.acquire("C", 12, 10))
# 1 2 None
print(store.write("B", tb, "b"), store.write("A", ta, "a"), store.value)
# True False b
```

   `C` gets `None` because `B` still holds a valid lease at `t=12`. The stale write from `A` (token 1) is rejected. The real fix lives in the **storage**, not in the lock class.

4. A single probe fails with probability `1 - (1-p)^2` (request and reply must both arrive). A ping-req needs four messages to work, so it succeeds with `(1-p)^4`. All three helpers fail with `(1 - (1-p)^4)^3`. The chance of suspicion is the product:

```python no-run
for loss in (0.05, 0.10, 0.20):
    single = 1 - (1 - loss) ** 2
    indirect_ok = (1 - loss) ** 4
    swim = single * (1 - indirect_ok) ** 3
    print(f"{loss:.2f} {single * 20000:.0f} {swim * 20000:.0f}")
# 0.05 1950 12
# 0.10 3800 155
# 0.20 7200 1482
```

   Predicted against simulated (single probe, SWIM suspects): 1950 vs 1945 and 12 vs 10 at 5% loss; 3800 vs 3757 and 155 vs 166 at 10%; 7200 vs 7052 and 1482 vs 1502 at 20%. They agree closely.

5. Each round sends about `N * fanout` messages:

```python no-run
for fanout in (1, 2, 3, 5):
    r = average_rounds(1000, "push-pull", fanout=fanout)
    print(fanout, round(r, 1), round(r * 1000 * fanout))
# 1 9.2 9250
# 2 6.1 12200
# 3 5.1 15300
# 5 4.0 20000
```

   Rounds fall from 9.2 to 4.0 but total messages more than double (9,250 to 20,000). Fanout 2 or 3 is a common compromise: most of the speed-up for a modest message cost. Fanout 1 is the cheapest, and the right choice if a few seconds of extra convergence do not matter.

6. A missed renewal leaves the instance absent when the next check happens exactly at expiry, so a TTL equal to the interval gives many false evictions:

```python no-run
for ttl in (3, 6, 9):
    rng = random.Random(4)
    reg = Registry(ttl=ttl)
    reg.register("svc", "a", 0)
    spurious = 0
    for now in range(3, 3001, 3):
        if rng.random() >= 0.1:
            reg.renew("svc", "a", now)
        spurious += "a" not in reg.healthy("svc", now)
    print(ttl, spurious)
# 3 105
# 6 11
# 9 1
```

   TTL 3 evicted the healthy instance 105 times in 1,000 checks (about one miss in ten), TTL 6 only 11 (it takes two consecutive losses) and TTL 9 only once (three in a row). A common rule is a TTL of two to three times the renewal interval: the TTL is also your worst-case detection delay, so do not go larger than you need.

</details>

### Paxos and Multi-Paxos

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

NO_BALLOT = (0, 0)          # smaller than every real ballot (round, proposer id)

class Sim:
    """A seeded network and scheduler. It can drop, delay, duplicate and reorder messages."""
    def __init__(self, seed=0, n_acc=5, loss=0.0, dup=0.0, max_delay=3, trace=False):
        self.rng = random.Random(seed)
        self.loss, self.dup, self.max_delay = loss, dup, max_delay
        self.acceptor_ids = [f"A{i}" for i in range(n_acc)]
        self.quorum = n_acc // 2 + 1                      # a majority
        self.now, self.counter = 0, 0
        self.nodes, self.in_flight, self.groups = {}, [], None
        self.accepts = {}                                 # (slot, ballot, value) -> set of acceptor ids
        self.events = {}                                  # time -> scheduled actions (crashes, partitions)
        self.trace = [] if trace else None

    def add(self, node):
        self.nodes[node.id] = node
        return node

    def at(self, t, action):
        self.events.setdefault(t, []).append(action)

    def send(self, src, dst, msg):
        if self.groups is not None and not any(src in g and dst in g for g in self.groups):
            return                                        # the network is partitioned
        for _ in range(2 if self.rng.random() < self.dup else 1):          # maybe duplicate
            if self.rng.random() < self.loss:                              # maybe lose
                continue
            self.counter += 1
            delay = self.rng.randint(1, self.max_delay)                    # random delay => reordering
            self.in_flight.append((self.now + delay, self.counter, src, dst, msg))

    def deliver(self, item):
        _, _, src, dst, msg = item
        node = self.nodes[dst]
        if node.alive:                                    # a crashed node hears nothing
            if self.trace is not None:
                self.trace.append(f"t={self.now:<2} {src} -> {dst}  {describe(msg)}")
            node.handle(self, src, msg)

    def step(self):
        self.now += 1
        for action in self.events.pop(self.now, []):
            action()
        due = sorted(m for m in self.in_flight if m[0] <= self.now)
        self.in_flight = [m for m in self.in_flight if m[0] > self.now]
        for item in due:
            self.deliver(item)
        for node in list(self.nodes.values()):
            if node.alive and hasattr(node, "tick"):
                node.tick(self)

    def run(self, ticks):
        for _ in range(ticks):
            self.step()

    def flush(self, wanted):
        """A scripted adversary: deliver, right now, every in-flight message the test `wanted`."""
        while True:
            hit = [m for m in self.in_flight if wanted(m[2], m[3], m[4])]
            if not hit:
                return
            ids = {id(m) for m in hit}
            self.in_flight = [m for m in self.in_flight if id(m) not in ids]
            for item in sorted(hit):
                self.deliver(item)

    def record_accept(self, slot, ballot, value, acceptor):
        self.accepts.setdefault((slot, ballot, value), set()).add(acceptor)

    def chosen(self):
        """slot -> set of chosen values. A value is chosen once a majority accepted the same ballot."""
        out = {}
        for (slot, ballot, value), who in self.accepts.items():
            if len(who) >= self.quorum:
                out.setdefault(slot, set()).add(value)
        return out

def chosen_view(sim):
    return {slot: sorted(values) for slot, values in sim.chosen().items()}      # sorted: stable printing

def describe(m):
    extra = ""
    if "v" in m: extra = f" value={m['v']!r}"
    if m["type"] == "Promise": extra = f" accepted={m['accepted']}"
    return f"{m['type']:<8} ballot={m['b']}{extra}"

class Acceptor:
    """Remembers a promise and the last accepted proposal; both are written to 'disk' before replying."""
    def __init__(self, i, persist=True, ignore_promise=False):
        self.id, self.persist, self.ignore_promise = f"A{i}", persist, ignore_promise
        self.alive = True
        self.promised, self.accepted = NO_BALLOT, None    # accepted = (ballot, value) or None
        self.disk = (NO_BALLOT, None)

    def save(self):
        if self.persist:
            self.disk = (self.promised, self.accepted)

    def crash(self):
        self.alive = False

    def restart(self):
        self.alive = True
        self.promised, self.accepted = self.disk          # memory is gone; only the disk survives

    def handle(self, sim, src, m):
        b = m["b"]
        if m["type"] == "Prepare":
            if b > self.promised:                         # promise to ignore anything lower from now on
                self.promised = b
                self.save()
                sim.send(self.id, src, {"type": "Promise", "b": b, "accepted": self.accepted})
            else:
                sim.send(self.id, src, {"type": "Nack", "b": b, "promised": self.promised})
        elif m["type"] == "Accept":
            if b >= self.promised or self.ignore_promise:
                self.promised = max(self.promised, b)
                self.accepted = (b, m["v"])
                self.save()
                sim.record_accept(0, b, m["v"], self.id)
                sim.send(self.id, src, {"type": "Accepted", "b": b, "v": m["v"]})
            else:
                sim.send(self.id, src, {"type": "Nack", "b": b, "promised": self.promised})

class Proposer:
    def __init__(self, pid, value, start_at=1, jitter=0, timeout=12, ignore_accepted=False):
        self.id, self.pid, self.value = f"P{pid}", pid, value
        self.jitter, self.timeout, self.ignore_accepted = jitter, timeout, ignore_accepted
        self.alive = True
        self.round, self.max_seen = 0, 0
        self.ballot, self.phase, self.restart_at = None, "idle", start_at
        self.proposal, self.decided, self.rounds_started = None, None, 0

    def start(self, sim):                                 # begin phase 1 with a fresh, higher ballot
        self.round = max(self.round, self.max_seen) + 1
        self.ballot = (self.round, self.pid)              # (round, proposer id): unique and totally ordered
        self.phase, self.promises, self.accepts = 1, {}, set()
        self.deadline, self.restart_at = sim.now + self.timeout, None
        self.rounds_started += 1
        for a in sim.acceptor_ids:
            sim.send(self.id, a, {"type": "Prepare", "b": self.ballot})

    def retry(self, sim):                                 # schedule a new attempt, after a random back-off
        if self.restart_at is None:
            self.phase = "wait"
            self.restart_at = sim.now + (sim.rng.randint(0, self.jitter) if self.jitter else 0)

    def tick(self, sim):
        if self.decided is not None:
            return
        if self.phase in (1, 2) and sim.now >= self.deadline:
            self.retry(sim)
        if self.restart_at is not None and sim.now >= self.restart_at:
            self.start(sim)

    def handle(self, sim, src, m):
        if self.decided is not None or m["b"] != self.ballot:
            return                                        # stale reply from an older attempt
        kind = m["type"]
        if kind == "Promise" and self.phase == 1:
            self.promises[src] = m["accepted"]
            if len(self.promises) >= sim.quorum:
                prior = [a for a in self.promises.values() if a is not None]
                if prior and not self.ignore_accepted:
                    self.proposal = max(prior, key=lambda a: a[0])[1]     # THE RULE: adopt the highest-numbered accepted value
                else:
                    self.proposal = self.value                            # nothing accepted: free to use our own
                self.phase = 2
                for a in sim.acceptor_ids:
                    sim.send(self.id, a, {"type": "Accept", "b": self.ballot, "v": self.proposal})
        elif kind == "Accepted" and self.phase == 2:
            self.accepts.add(src)
            if len(self.accepts) >= sim.quorum:
                self.decided, self.phase = self.proposal, "done"
        elif kind == "Nack":
            self.max_seen = max(self.max_seen, m["promised"][0])           # learn how high the competition is
            self.retry(sim)

sim = Sim(seed=1, n_acc=3, max_delay=1, trace=True)
accs = [sim.add(Acceptor(i)) for i in range(3)]
p1 = sim.add(Proposer(1, "blue"))
sim.run(10)
# t=2  P1 -> A0  Prepare  ballot=(1, 1)
# t=2  P1 -> A1  Prepare  ballot=(1, 1)
# t=2  P1 -> A2  Prepare  ballot=(1, 1)
# t=3  A0 -> P1  Promise  ballot=(1, 1) accepted=None
# t=3  A1 -> P1  Promise  ballot=(1, 1) accepted=None
# t=3  A2 -> P1  Promise  ballot=(1, 1) accepted=None
# t=4  P1 -> A0  Accept   ballot=(1, 1) value='blue'
# t=4  P1 -> A1  Accept   ballot=(1, 1) value='blue'
# t=4  P1 -> A2  Accept   ballot=(1, 1) value='blue'
# t=5  A0 -> P1  Accepted ballot=(1, 1) value='blue'
# t=5  A1 -> P1  Accepted ballot=(1, 1) value='blue'
# t=5  A2 -> P1  Accepted ballot=(1, 1) value='blue'
# P1 decided: blue | chosen: {0: ['blue']}

sim = Sim(seed=2, n_acc=3, max_delay=2, trace=True)
accs = [sim.add(Acceptor(i)) for i in range(3)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
p2 = sim.add(Proposer(2, "red", start_at=30))             # wants "red", but arrives long after "blue" was chosen
sim.run(60)
# P1 decided: blue | P2 decided: blue | chosen: {0: ['blue']}
promises = [line for line in sim.trace if "-> P2" in line and "Promise" in line]
# t=33 A0 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')
# t=34 A1 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')
# t=34 A2 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')

sim = Sim(seed=3, n_acc=5, max_delay=2)
accs = [sim.add(Acceptor(i)) for i in range(5)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
sim.at(1, accs[0].crash); sim.at(1, accs[1].crash)
sim.run(40)
# 2 of 5 acceptors down -> blue

sim = Sim(seed=3, n_acc=5, max_delay=2)
accs = [sim.add(Acceptor(i)) for i in range(5)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
for a in accs[:3]: sim.at(1, a.crash)
sim.run(40)
# 3 of 5 acceptors down -> None

def amnesia_story(persist):
    sim = Sim(seed=5, n_acc=3, max_delay=1)
    accs = [sim.add(Acceptor(i, persist=persist)) for i in range(3)]
    p1 = sim.add(Proposer(1, "blue", start_at=1))
    p2 = sim.add(Proposer(2, "red", start_at=40))
    sim.groups = [{"P1", "A0", "A1"}, {"P2", "A2"}]       # P1 can only reach A0 and A1: they choose blue
    sim.at(20, accs[0].crash)
    sim.at(21, accs[0].restart)                           # A0 reboots
    sim.at(22, lambda: setattr(sim, "groups", [{"P2", "A0", "A2"}, {"P1", "A1"}]))   # now P2 reaches A0 and A2
    sim.run(100)
    return p1.decided, p2.decided, chosen_view(sim)

for persist in (True, False):
    print("persist =", persist, "->", amnesia_story(persist))
# persist = True -> ('blue', 'blue', {0: ['blue']})
# persist = False -> ('blue', 'red', {0: ['blue', 'red']})

sim = Sim(seed=4, n_acc=5, max_delay=2)
accs = [sim.add(Acceptor(i)) for i in range(5)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
p2 = sim.add(Proposer(2, "red", start_at=1))
sim.groups = [{"P1", "A0", "A1", "A2"}, {"P2", "A3", "A4"}]
sim.run(60)
# during partition: P1 decided blue | P2 decided None | P2 attempts: 5
sim.groups = None
sim.run(60)
# after healing:    P1 decided blue | P2 decided blue | chosen: {0: ['blue']}

def duel(rounds):
    sim = Sim(seed=0, n_acc=3)
    for i in range(3): sim.add(Acceptor(i))
    p1 = sim.add(Proposer(1, "blue")); p2 = sim.add(Proposer(2, "red"))
    def only(p, kinds):
        return lambda s, d, m: m["b"] == p.ballot and m["type"] in kinds
    p1.start(sim); sim.flush(only(p1, {"Prepare", "Promise"}))     # P1 finishes phase 1; its Accepts wait in the network
    for _ in range(rounds):
        p2.start(sim); sim.flush(only(p2, {"Prepare", "Promise", "Nack"}))   # P2 steals the promises
        sim.flush(only(p1, {"Accept", "Nack"}))                        # P1's Accepts arrive too late: rejected
        p1.start(sim); sim.flush(only(p1, {"Prepare", "Promise", "Nack"}))   # P1 steals them back
        sim.flush(only(p2, {"Accept", "Nack"}))                        # P2's Accepts arrive too late: rejected
    return p1, p2, sim

p1, p2, sim = duel(5)
# after 5 duels: decided = None None | ballots used: (10, 1) (9, 2) | chosen: {}

def attempts_until_decided(seed, jitter, limit=300):
    sim = Sim(seed, n_acc=3, max_delay=3)
    for i in range(3): sim.add(Acceptor(i))
    ps = [sim.add(Proposer(k, f"v{k}", start_at=1, jitter=jitter, timeout=8)) for k in (1, 2, 3)]
    for _ in range(limit):
        sim.step()
        if any(p.decided is not None for p in ps):
            break
    return sum(p.rounds_started for p in ps)

for jitter in (0, 16):
    runs = [attempts_until_decided(s, jitter) for s in range(300)]
    print(f"back-off up to {jitter:>2} ticks: average attempts {sum(runs) / len(runs):.2f}, worst run {max(runs)}")
# back-off up to  0 ticks: average attempts 8.71, worst run 27
# back-off up to 16 ticks: average attempts 4.58, worst run 18

def random_run(seed, persist=True, ignore_accepted=False, ignore_promise=False):
    """One hostile schedule. Returns (safe, decided): safe means at most one value was ever chosen."""
    r = random.Random(seed * 7919 + 13)                   # scenario generator, separate from the network's
    n_acc = r.choice([3, 5])
    sim = Sim(seed, n_acc=n_acc, loss=r.choice([0.0, 0.2, 0.4, 0.6]), dup=r.choice([0.0, 0.2]), max_delay=r.choice([2, 4, 8]))
    accs = [sim.add(Acceptor(i, persist, ignore_promise)) for i in range(n_acc)]
    props = [sim.add(Proposer(p, f"v{p}", start_at=r.randint(1, 40), jitter=r.choice([0, 6, 20]),
                              timeout=r.randint(6, 16), ignore_accepted=ignore_accepted))
             for p in range(1, r.randint(2, 5) + 1)]
    for _ in range(r.randint(2, 8)):                      # random crash + restart of acceptors
        t, a = r.randint(1, 200), r.choice(accs)
        sim.at(t, a.crash)
        sim.at(t + r.randint(1, 30), a.restart)
    for _ in range(r.randint(0, 3)):                      # random partitions that later heal
        t = r.randint(1, 200)
        ids = list(sim.nodes); r.shuffle(ids); cut = r.randint(1, len(ids) - 1)
        sim.at(t, lambda g=[set(ids[:cut]), set(ids[cut:])]: setattr(sim, "groups", g))
        sim.at(t + r.randint(10, 60), lambda: setattr(sim, "groups", None))
    sim.run(300)
    chosen = sim.chosen().get(0, set())
    decided = {p.decided for p in props if p.decided is not None}
    safe = len(chosen) <= 1 and len(decided) <= 1 and decided <= chosen
    return safe, bool(decided)

RUNS = 3000
results = [random_run(s) for s in range(RUNS)]
print("correct Paxos: unsafe runs:", sum(not safe for safe, _ in results), "of", RUNS,
      "| runs where someone decided:", sum(d for _, d in results))
# correct Paxos: unsafe runs: 0 of 3000 | runs where someone decided: 1384

for label, flags in [("proposer ignores accepted values", {"ignore_accepted": True}),
                     ("acceptor does not persist state", {"persist": False}),
                     ("acceptor ignores its promises", {"ignore_promise": True})]:
    bad = sum(not random_run(s, **flags)[0] for s in range(RUNS))
    print(f"bug: {label:<34} unsafe runs: {bad} of {RUNS}")
# bug: proposer ignores accepted values   unsafe runs: 1754 of 3000
# bug: acceptor does not persist state    unsafe runs: 225 of 3000
# bug: acceptor ignores its promises      unsafe runs: 232 of 3000

NOOP = "no-op"

class LogAcceptor:
    """A Paxos acceptor for a whole log: one promise for the ballot, one accepted proposal per slot."""
    def __init__(self, i):
        self.id, self.alive = f"A{i}", True
        self.promised, self.accepted = NO_BALLOT, {}      # accepted: slot -> (ballot, value); assumed persisted

    def handle(self, sim, src, m):
        b = m["b"]
        if m["type"] == "Prepare":                        # ONE prepare covers every slot
            if b > self.promised:
                self.promised = b
                sim.send(self.id, src, {"type": "Promise", "b": b, "accepted": dict(self.accepted)})
            else:
                sim.send(self.id, src, {"type": "Nack", "b": b})
        elif m["type"] == "Accept":
            if b >= self.promised:
                self.promised = b
                self.accepted[m["slot"]] = (b, m["v"])
                sim.record_accept(m["slot"], b, m["v"], self.id)
                sim.send(self.id, src, {"type": "Accepted", "b": b, "slot": m["slot"]})
            else:
                sim.send(self.id, src, {"type": "Nack", "b": b})

class Leader:
    def __init__(self, lid, adopt_old_values=True):
        self.id, self.lid, self.alive = f"L{lid}", lid, True
        self.adopt_old_values = adopt_old_values          # False is a deliberate bug used in a test below
        self.round, self.ballot, self.state = 0, None, "idle"
        self.next_slot, self.pending, self.acks = 1, {}, {}

    def campaign(self, sim):                              # phase 1, done once for all slots
        self.round += 1
        self.ballot, self.state, self.promises = (self.round, self.lid), "preparing", {}
        for a in sim.acceptor_ids:
            sim.send(self.id, a, {"type": "Prepare", "b": self.ballot})

    def propose(self, sim, slot, value):                  # phase 2 only
        self.pending[slot], self.acks[slot] = value, set()
        for a in sim.acceptor_ids:
            sim.send(self.id, a, {"type": "Accept", "b": self.ballot, "slot": slot, "v": value})

    def submit(self, sim, command):
        if self.state != "leading":
            return False
        self.propose(sim, self.next_slot, command)
        self.next_slot += 1
        return True

    def handle(self, sim, src, m):
        if m["b"] != self.ballot:
            return
        if m["type"] == "Promise" and self.state == "preparing":
            self.promises[src] = m["accepted"]
            if len(self.promises) >= sim.quorum:
                best = {}                                 # slot -> highest-ballot accepted proposal heard
                for accepted in self.promises.values():
                    for slot, (b, v) in accepted.items():
                        if slot not in best or b > best[slot][0]:
                            best[slot] = (b, v)
                if not self.adopt_old_values:
                    best = {}
                top = max(best, default=0)
                for slot in range(1, top + 1):            # re-propose old values; fill gaps with no-ops
                    self.propose(sim, slot, best[slot][1] if slot in best else NOOP)
                self.next_slot, self.state = top + 1, "leading"
        elif m["type"] == "Accepted" and m["slot"] in self.acks:
            self.acks[m["slot"]].add(src)
        elif m["type"] == "Nack":
            self.state = "deposed"                        # someone else has a higher ballot

def log_prefix(sim):
    """The commands every replica may safely apply: slots 1, 2, 3, ... up to the first gap."""
    chosen, out, slot = sim.chosen(), [], 1
    while slot in chosen:
        (value,) = chosen[slot]
        out.append(value)
        slot += 1
    return out

sim = Sim(seed=1, n_acc=5, max_delay=1)
for i in range(5): sim.add(LogAcceptor(i))
L1 = sim.add(Leader(1)); L2 = sim.add(Leader(2))
L1.campaign(sim); sim.run(4)
# L1 state: leading | messages for the one-off prepare phase: 10
before = sim.counter
for cmd in ["set x=1", "set y=2", "set x=3"]:
    L1.submit(sim, cmd)
sim.run(3)
# log: ['set x=1', 'set y=2', 'set x=3'] | messages per command: 10

sim.groups = [{"L1"}, {"L2", "A0", "A1", "A2", "A3", "A4"}]     # slot 4: L1 is isolated, its Accepts never leave
L1.submit(sim, "set z=4")
sim.groups = [{"L1", "A1"}, {"L2", "A0", "A2", "A3", "A4"}]     # slot 5: only acceptor A1 hears L1
L1.submit(sim, "set w=5"); sim.run(3)
L1.alive = False                                                # L1 crashes
# chosen so far: {1: ['set x=1'], 2: ['set y=2'], 3: ['set x=3']}
# A1 accepted slots: [1, 2, 3, 5] | A0 accepted slots: [1, 2, 3]

sim.groups = [{"L2", "A1", "A2", "A3"}, {"L1", "A0", "A4"}]     # L2 can reach a majority that includes A1
L2.campaign(sim); sim.run(4)
L2.submit(sim, "set v=6"); sim.run(3)
# L2 state: leading | L2 next free slot: 7
# log: ['set x=1', 'set y=2', 'set x=3', 'no-op', 'set w=5', 'set v=6']
for slot, (b, v) in sorted(sim.nodes["A2"].accepted.items()):
    print(f"A2 slot {slot}: ballot {b} value {v!r}")
# A2 slot 1: ballot (1, 2) value 'set x=1'
# A2 slot 2: ballot (1, 2) value 'set y=2'
# A2 slot 3: ballot (1, 2) value 'set x=3'
# A2 slot 4: ballot (1, 2) value 'no-op'
# A2 slot 5: ballot (1, 2) value 'set w=5'
# A2 slot 6: ballot (1, 2) value 'set v=6'

def random_log_run(seed, adopt_old_values=True):
    r = random.Random(seed * 104729 + 5)
    sim = Sim(seed, n_acc=5, loss=r.choice([0.0, 0.2, 0.4]), dup=0.1, max_delay=r.choice([2, 5]))
    for i in range(5): sim.add(LogAcceptor(i))
    leaders = [sim.add(Leader(k, adopt_old_values)) for k in (1, 2, 3)]
    for L in leaders:
        for _ in range(r.randint(1, 3)):                  # each leader (re)campaigns at random moments
            sim.at(r.randint(1, 150), lambda L=L: L.alive and L.campaign(sim))
        for j in range(r.randint(2, 6)):                  # and tries to submit commands at random moments
            sim.at(r.randint(5, 200), lambda L=L, j=j: L.alive and L.submit(sim, f"{L.id}-cmd{j}"))
    for _ in range(r.randint(0, 4)):                      # leaders crash for good
        sim.at(r.randint(1, 200), lambda L=r.choice(leaders): setattr(L, "alive", False))
    for _ in range(r.randint(0, 3)):                      # partitions come and go
        t = r.randint(1, 200)
        ids = list(sim.nodes); r.shuffle(ids); cut = r.randint(1, len(ids) - 1)
        sim.at(t, lambda g=[set(ids[:cut]), set(ids[cut:])]: setattr(sim, "groups", g))
        sim.at(t + r.randint(10, 60), lambda: setattr(sim, "groups", None))
    sim.run(300)
    safe = all(len(values) == 1 for values in sim.chosen().values())
    return safe, (len(log_prefix(sim)) if safe else 0)

RUNS = 2000
good = [random_log_run(s) for s in range(RUNS)]
# correct Multi-Paxos: unsafe runs: 0 of 2000 | longest agreed log prefix: 8
bad = sum(not random_log_run(s, adopt_old_values=False)[0] for s in range(RUNS))
# leader ignores old values: unsafe runs: 227 of 2000
```

</details>

1. With 7 acceptors, how many failures can you survive, and how large is a quorum? By how many acceptors, at least, do two quorums overlap?
2. In experiment 2, `P2` wanted `red` but decided `blue`. Which single line of `Proposer.handle` made that happen? Why is ballot `(1, 2)` higher than the earlier `(1, 1)`?
3. Run the "proposer ignores accepted values" bug on seeds `0, 1, 2, ...` and find the first seed that fails. Then describe in three steps how that bug makes two values chosen.
4. Show that a **quorum of 2 out of 5** is unsafe: use the simulator with `sim.quorum = 2` and a partition so that two proposers each reach a different pair of acceptors.
5. Why must an acceptor flush its promise and accepted value to disk **before** replying? Give the interleaving from experiment 3 in your own words.
6. With 7 acceptors, how many messages does a Multi-Paxos leader need for one command once it is established? Predict it, then check it, and compare with the cost of a full single-decree run.

<details>
<summary>Solutions</summary>

1. `7 = 2f + 1` gives `f = 3`. A quorum is a majority: 4. Two quorums of 4 out of 7 overlap in at least `4 + 4 - 7 = 1` acceptor, and that overlap is what carries information from one decision to the next.
2. The line `self.proposal = max(prior, key=lambda a: a[0])[1]`: the promises reported `((1, 1), 'blue')`, so the proposer's own `red` is discarded. Ballots are compared as tuples, first by round and then by proposer id: both have round 1, and proposer id 2 is greater than 1, so `(1, 2) > (1, 1)`.
3. ```python no-run
   first_bad = next(s for s in range(3000) if not random_run(s, ignore_accepted=True)[0])
   print("first failing seed for the 'ignore accepted values' bug:", first_bad)
   # first failing seed for the 'ignore accepted values' bug: 1
   ```
   The story: (a) `P1` runs both phases and a majority accepts `v1`, so `v1` is chosen; (b) `P2` later runs phase 1 with a higher ballot and its promises report `v1`, but the buggy proposer ignores them and proposes `v2`; (c) the acceptors accept `v2` (its ballot is higher than their promises), so a majority has accepted `v2` too, and two values are chosen.
4. ```python no-run
   sim = Sim(seed=0, n_acc=5, max_delay=1)
   sim.quorum = 2                                            # BUG: a "majority" of 2 out of 5
   for i in range(5): sim.add(Acceptor(i))
   p1 = sim.add(Proposer(1, "blue")); p2 = sim.add(Proposer(2, "red"))
   sim.groups = [{"P1", "A0", "A1"}, {"P2", "A2", "A3"}, {"A4"}]
   sim.run(40)
   print("quorum of 2 out of 5:", p1.decided, p2.decided)
   # quorum of 2 out of 5: blue red
   ```
   The two quorums `{A0, A1}` and `{A2, A3}` share no acceptor, so nobody can tell `P2` about `blue`. Quorums must intersect: `2 + 2` is not more than 5.
5. `A0` accepted `blue` and then crashed and restarted with an empty memory. When `P2` asked `A0` for a promise, `A0` reported "nothing accepted", and `P2`'s majority `{A0, A2}` had no memory of `blue`, so `P2` proposed `red` and got it accepted. The shared acceptor that should have said "I accepted `blue`" forgot. Only a durable write that completed before the reply keeps the promise and the accepted value across restarts.
6. A leader sends the `Accept` to 7 acceptors and receives 7 `Accepted` replies: `7 + 7 = 14` messages, one round trip. A full single-decree run costs 4 rounds of 7 messages, 28. Check:
   ```python no-run
   for n in (5, 7):
       sim = Sim(seed=1, n_acc=n, max_delay=1)
       for i in range(n): sim.add(LogAcceptor(i))
       L = sim.add(Leader(1)); L.campaign(sim); sim.run(4)
       before = sim.counter
       L.submit(sim, "cmd"); sim.run(3)
       print(f"{n} acceptors: messages for one command once the leader is established:", sim.counter - before)
   # 5 acceptors: messages for one command once the leader is established: 10
   # 7 acceptors: messages for one command once the leader is established: 14
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Gossip, Failure Detection, Leases and Service Discovery](01-gossip-failure-detection-leases-and-service-discovery.md) · [Paxos and Multi-Paxos](02-paxos-and-multi-paxos.md)
