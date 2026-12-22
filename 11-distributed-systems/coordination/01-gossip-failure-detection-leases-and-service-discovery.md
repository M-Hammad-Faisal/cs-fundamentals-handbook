# Gossip, Failure Detection, Leases and Service Discovery

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md), [consensus and Raft](../consensus/01-consensus-and-raft.md), [replication and sharding](../replication-sharding/01-replication-and-sharding.md). **You will learn:** how a large cluster can know **who is alive** and **who is in charge** without one machine that everything depends on: **gossip** (information spreading like a rumour, measured), **failure detectors** (fixed timeouts, **phi accrual**, **SWIM**), **membership** changes and the hash ring, **leases** and the **fencing tokens** that make them safe, **distributed locks**, and **service discovery**. Every idea is simulated and run below.

## 1. In plain words

Picture a village of 1,000 people with no town crier and no phone exchange. News still reaches everyone within a day: each person tells a few neighbours, who tell a few more. That is **gossip**. Nobody is in charge, so nobody is a single point of failure, and the news spreads even if some people are away.

Three questions come up in every cluster:

1. **Who is alive?** You cannot see a remote machine, only messages from it. Silence might mean "dead", "slow" or "the network between us is broken". A **failure detector** turns silence into a guess, and every guess can be wrong.
2. **Who is in charge?** Many jobs must be done by exactly one machine at a time (run the schedule, own a shard, write the file). A **lease** is a "you are in charge until 3 pm" note that expires by itself, so a dead boss cannot block everyone forever. The hazard: a boss who fell asleep and woke after 3 pm still thinks the note is valid.
3. **Where is everyone?** Clients need the current addresses of healthy servers. **Service discovery** is the phone book, and phone books go out of date.

Two broad tools solve these. **Gossip** is cheap, scales to thousands of nodes and gives you *eventual* agreement. **Consensus** ([Raft](../consensus/01-consensus-and-raft.md)) gives *immediate, exact* agreement on a small amount of data at a higher cost. Good systems use both: gossip for the big, fuzzy facts, consensus for the few facts that must never be wrong.

## 2. Gossip: how a rumour spreads

In each **round**, every node contacts one random peer and exchanges information. Three styles:

- **Push:** an informed node tells its peer. Fast at the start, slow at the end (the last few uninformed nodes are rarely picked).
- **Pull:** a node asks its peer "anything new?". Slow at the start, fast at the end (when most peers know, a random pick almost always finds news).
- **Push-pull:** both at once. It combines the strengths of the two.

The simulation below starts one rumour at node 0 and counts rounds until every live node knows it, averaged over seeded trials.

```python
import math, random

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

print(f"{'N':>6} {'log2 N':>7} {'push':>6} {'pull':>6} {'push-pull':>10}")
for n in (10, 100, 1000, 10000):
    row = [average_rounds(n, m, trials=20 if n < 10000 else 5) for m in ("push", "pull", "push-pull")]
    print(f"{n:>6} {math.log2(n):>7.1f} {row[0]:>6.1f} {row[1]:>6.1f} {row[2]:>10.1f}")
#      N  log2 N   push   pull  push-pull
#     10     3.3    6.4    5.8        3.9
#    100     6.6   12.7    9.8        6.5
#   1000    10.0   18.1   13.9        9.2
#  10000    13.3   23.2   17.6       11.8
```

Read the table the way an engineer would: the cluster grew **1,000 times** (10 to 10,000 nodes) but the rounds only roughly tripled for push-pull (3.9 to 11.8). Each tenfold growth adds about the same number of rounds (push: +5.4, then +5.1; push-pull: +2.7, then +2.6). That constant step per multiplication is the signature of **logarithmic growth**. A known result for push-only gossip is about `log2 N + ln N` rounds (practice question 1 checks it); push-pull needs roughly half as many here.

Why does it work? Early on the number of informed nodes **doubles** each round (each tells one new node). Late in the process the number of **uninformed** nodes shrinks fast under pull. Either phase takes about `log N` rounds, and there is no coordinator to fail.

### Message loss, crashed nodes and fanout

```python
print("push-pull, N=1000, rounds to reach every live node")
for loss in (0.0, 0.2, 0.5, 0.8):
    print(f"  loss={loss:.1f}: {average_rounds(1000, 'push-pull', loss=loss):.1f}")
dead = frozenset(range(1, 101))            # 10% of the nodes crashed (node 0 is alive)
print(f"  10% crashed: {average_rounds(1000, 'push-pull', dead=dead):.1f}")
dead = frozenset(range(1, 501))
print(f"  50% crashed: {average_rounds(1000, 'push-pull', dead=dead):.1f}")
print(f"  fanout 3   : {average_rounds(1000, 'push-pull', fanout=3):.1f}")
# push-pull, N=1000, rounds to reach every live node
#   loss=0.0: 9.2
#   loss=0.2: 11.6
#   loss=0.5: 17.3
#   loss=0.8: 40.2
#   10% crashed: 10.2
#   50% crashed: 15.5
#   fanout 3   : 5.1
```

Gossip degrades gracefully. Losing 20% of messages costs about two extra rounds (9.2 to 11.6); even 80% loss only slows it to about 40 rounds, because redundancy is built in: every node keeps trying. A crashed node simply wastes the attempts that pick it; with 10% of the cluster dead the live nodes still all learn the news in 10.2 rounds. Raising the **fanout** (peers contacted per round) shortens the time (5.1 rounds at fanout 3) but costs proportionally more messages. Practice question 5 measures that trade-off.

### Anti-entropy: repairing state, not just spreading a rumour

A rumour spreads once. Real systems must also **repair** differences: a node that was offline, or missed a message. **Anti-entropy** means two nodes periodically **compare their data and fix the differences**. Production systems compare compact summaries (Merkle trees, as in Dynamo-style stores) instead of shipping everything; the toy below merges whole maps.

A small gossip key-value store needs a rule to pick a winner when two copies of a key differ. We use **last-writer-wins** with a **logical timestamp** (a [Lamport clock](../foundations/01-failures-time-and-clocks.md)): the entry with the higher `(timestamp, writer name)` wins, and the writer name breaks ties so every node picks the same winner.

```python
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
print("rounds to converge:", rounds)
# rounds to converge: 3
print(sorted({n.get("colour") for n in nodes}), sorted({n.get("size") for n in nodes}))
# ['blue'] ['L']
```

All 8 nodes agree after 3 rounds: that is **eventual consistency**. But look at `colour`: `n0` wrote `red` and `n6` wrote `blue` at the same logical time without knowing about each other. Last-writer-wins kept `blue` (the tie-break on the name `n6`) and **`red` vanished with no error**. With real wall-clock timestamps the loser is whoever's clock was behind, which is no better. LWW is simple and always converges, but it **loses concurrent writes**.

A **vector clock** ([see foundations](../foundations/01-failures-time-and-clocks.md)) can detect that the two writes were concurrent:

```python
def vc_compare(a, b):
    keys = set(a) | set(b)
    a_le = all(a.get(k, 0) <= b.get(k, 0) for k in keys)
    b_le = all(b.get(k, 0) <= a.get(k, 0) for k in keys)
    return "equal" if a_le and b_le else "before" if a_le else "after" if b_le else "concurrent"

# the two concurrent writes from above, with the vector clocks a Dynamo-style store would attach
write_red, write_blue = {"n0": 1}, {"n6": 1}
print(vc_compare(write_red, write_blue))
# concurrent
```

A store that sees `concurrent` can keep **both** values as siblings and let the application (or a CRDT merge rule) combine them. The price is metadata that grows with the number of writers and a harder API. Use LWW only when losing a concurrent write is acceptable (a "last seen" timestamp, a cache entry).

## 3. Failure detection: turning silence into a verdict

In the [failure models](../foundations/01-failures-time-and-clocks.md) lesson you saw that a timeout cannot tell a crash from slowness. A failure detector is therefore always a **trade-off** between two errors:

- **False positive:** a healthy node is declared dead (it gets evicted, its data is re-replicated, a leader election starts: expensive and sometimes harmful).
- **Slow detection:** a dead node stays in service, and requests keep going to it.

You cannot minimise both; you choose a point on the curve.

### Fixed heartbeat timeouts

Each node sends a heartbeat every second. The monitor declares it dead if nothing arrived for `timeout` seconds. The simulation below uses a calm network (mean delay about 0.1 s with random jitter) and, later, a network that gets busier.

```python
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
print(f"{'timeout (s)':>11} {'false alarms in 5000 heartbeats':>32}")
for timeout in (1.2, 1.5, 2.0, 3.0):
    print(f"{timeout:>11.1f} {fixed_false_positives(trace, timeout):>32}")
# timeout (s)  false alarms in 5000 heartbeats
#         1.2                               50
#         1.5                                0
#         2.0                                0
#         3.0                                0
```

On this calm network a 1.5 s timeout is already safe, and a node that really crashes is noticed about 1.5 s after its last heartbeat arrives. A 1.2 s timeout raises 50 false alarms in 5,000 heartbeats. A 3.0 s timeout is safe but needs 3.0 s to notice a crash. Now the network changes halfway through:

```python
import statistics
from collections import deque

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
print("fixed 1.5 s timeout:", fixed_false_positives(changing, 1.5), "false alarms")
print("fixed 3.0 s timeout:", fixed_false_positives(changing, 3.0), "false alarms")
print("phi threshold 8    :", phi_false_positives(changing, 8), "false alarms")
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
```

Here is the dilemma, in numbers. The timeout that was right for the calm network (1.5 s) produces **313 false alarms** once the network is busy. The timeout that is safe everywhere (3.0 s) never raises one, but it **always** takes 3.0 s to notice a crash, even when the network is calm.

The **phi accrual failure detector** (Hayashibara et al.; used by Cassandra and Akka, among others) replaces the yes/no timeout with a **suspicion level**. It records the recent gaps between heartbeats, fits a distribution and asks: "how unlikely is it that a *healthy* node would be this late?" Phi is `-log10` of that probability, so `phi = 8` means "about a one in 10^8 chance a healthy node is this late". The application picks a **threshold** rather than a number of seconds, and the detector converts it into seconds using what it has observed:

- On the calm network phi 8 fires **1.57 s** after the last heartbeat; on the slow network it waits **4.05 s**. It adapts without anyone retuning it.
- On the changing trace it raised only 3 false alarms (all three right at the moment the network changed, before its window of 100 samples caught up; the output above shows how the threshold trades alarms against sensitivity: 6, 3 and 1 alarms at thresholds 4, 8 and 12).
- The normal-distribution fit is a simplification. Real delays have heavier tails, which is why production detectors tune the threshold and keep a minimum standard deviation (`min_std` above).

### SWIM: do not trust a single point of view

Even a perfect timeout has a flaw: the monitor's own link to the target may be the broken part. The **SWIM** protocol (Das, Gupta, Motivala, 2002; implementations include Consul's Serf and memberlist libraries) improves on single-observer detection:

1. Each round, node `A` picks a random member `T` and sends a **ping**.
2. If no ack arrives, `A` asks `k` other members to **ping-req**: "please ping `T` for me and tell me what happened". These are **independent network paths**.
3. If any helper gets an ack, `T` is alive. If all fail, `A` does not declare `T` dead; it marks it **suspect** and gossips that fact.
4. A suspect has a grace period in which it can **refute** the suspicion (real SWIM uses an incarnation number so the node can say "I am alive, ignore older rumours"). Only if no refutation arrives is it **confirmed dead** and removed.

The simulation compares a **single-probe detector** (one ping, one lost packet means "dead") with SWIM's ping, ping-req and suspect-then-confirm. A healthy target is probed 20,000 times while each message is lost independently with the stated probability.

```python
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
print("healthy target, 20000 probes. Wrong verdicts out of 20000:")
print(f"{'loss':>5} {'single probe':>13} {'SWIM suspects':>14} {'SWIM confirms dead':>19}")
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
print("probes of a really crashed node that end in 'dead':", verdicts.count("dead"), "of 1000")
# probes of a really crashed node that end in 'dead': 1000 of 1000
```

With 10% message loss the single-probe detector wrongly condemns a healthy node in 3,757 of 20,000 probes (about 19%: exactly the chance that at least one of two messages is lost). SWIM's indirect probes cut that to 166 *suspicions*, and the suspicion stage brings the wrong *confirmed* verdicts down to 2. A node that really is dead is still caught every time (1000 of 1000). The cost is a little extra latency (the suspect stage takes a few more rounds) and a few extra messages. A bonus of SWIM: probing one random member per round keeps per-node load constant however large the cluster is, and the verdicts spread by gossip.

## 4. Membership and the hash ring

The detectors above feed a **membership list**: which nodes are in the cluster and in what state. Gossip it like any other data: every entry carries a **version**, and the higher version wins, so all nodes converge on the same view. The membership list decides where data lives. In the [replication and sharding lesson](../replication-sharding/01-replication-and-sharding.md) a **consistent-hash ring** assigned keys to servers; here the ring is built from each node's own membership view. While views differ, two nodes can disagree about who owns a key. The code below lets one node learn about a join (`F`) and a departure (`B`) and measures how long the disagreement lasts.

```python
import bisect, hashlib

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
print(f"B leaves and F joins: {moved / len(keys):.0%} of keys change owner")
# B leaves and F joins: 32% of keys change owner
```

Two lessons. First, **gossip makes views converge but not instantly**: for two rounds about a third of the keys had two candidate owners, so a request might reach a node that believes it is not responsible. Systems handle this by forwarding requests, by retrying, and by making operations safe to repeat ([idempotent](../transactions/01-idempotency-retries-and-sagas.md)). Second, consistent hashing keeps the disruption small: one departure plus one arrival moves about a third of the keys here, not nearly all of them as `hash % N` would.

## 5. Leases: electing a leader with a clock

A **lock** says "I am the owner until I release it". If the owner crashes it never releases, and everyone waits forever. A **lease** is a lock with an **expiry time**: "you are the owner until time T unless you renew". It is the standard way to elect a leader without running a vote every time (etcd, ZooKeeper sessions and Kubernetes leader election all work this way).

**Everyday analogy:** a library book on loan until the 20th. If you vanish, the library lends it again on the 21st. The danger: you were ill, you come back on the 25th, and without checking the date you start reading aloud to the new borrower.

That is the **paused leader hazard**. Between "I checked my lease is still valid" and "I write to storage" the process can freeze for a long time (a garbage-collection pause, a stalled virtual machine, a slow network write, a laptop lid shut). When it wakes, its lease is long over and a new leader has been elected, yet its code still thinks "I am the leader".

The simulation uses a **logical integer clock** (times are just numbers, so the result is exactly repeatable). The lease service hands out a **token** that increases with every grant. Storage can optionally be **fenced**: it remembers the highest token it has seen and **rejects writes carrying a lower one**.

```python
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
```

Without fencing, the old leader overwrote the new leader's data: **silent corruption**. With a fencing token, the storage service itself refuses token 1 after seeing token 2. The key point: **the check must happen at the resource**, because the paused process cannot be trusted to check anything (any "am I still leader?" test it runs can be followed by another pause before the write).

One scenario proves little. The next harness runs 200 seeded schedules with three clients that repeatedly acquire the lease, sometimes pause for a long time, then write, and counts the runs in which a **stale write overwrote newer data**:

```python
import heapq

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
```

Pauses longer than the lease occur in only 5% of the grants here, yet 150 of 200 runs were corrupted at least once. Fencing brings it to zero. Setting a **longer TTL** shrinks the window but never closes it: a pause can always be longer than whatever you chose.

### Distributed locks and the TTL trap

A "distributed lock with a TTL" is just a lease under another name, so it has **exactly the same hazard**: the holder's lock can expire while it is still working. Two cases:

- **Efficiency locks** (do not run this expensive job twice): an occasional double run wastes money but does no harm. A TTL lock is fine.
- **Correctness locks** (never two writers to the same file or account): a TTL lock **alone is not safe**. You need fencing tokens checked by the resource, or an operation that is safe to repeat.

You may meet the **Redlock** algorithm, which Redis's documentation proposes for locks across several independent Redis instances. It is controversial: Martin Kleppmann published a critique arguing that it relies on timing assumptions (bounded network delay, process pauses and clock behaviour) and has no fencing token, so it is unsuitable where correctness matters; Redlock's author replied defending the algorithm's assumptions for the uses it targets. A neutral reading: the disagreement is mostly about **which guarantee you need**. For efficiency-only locking the simpler designs are often enough; for correctness the common advice is to use a consensus-backed store that issues fencing tokens and to check them at the resource.

## 6. Service discovery: finding healthy servers

Servers come and go (deploys, crashes, autoscaling), so clients cannot hard-code addresses. A **service registry** holds "service name to list of healthy addresses". Two styles:

- **Client-side discovery:** the client asks the registry, gets the whole list and picks one itself (round-robin, least loaded). Fewer hops; every client needs the logic. Examples: Eureka with Ribbon-style clients, gRPC client-side load balancing.
- **Server-side discovery:** the client talks to a **load balancer or proxy** at one stable address, which consults the registry. Simpler clients; one more hop and one more component to keep healthy (cloud load balancers, Kubernetes Services).

Instances **register with a TTL** and **renew** (heartbeat) before it runs out; the registry forgets anyone who stops renewing. It is the same lease idea, applied to addresses. A **health check** (the registry calls the instance, or a custom check) can additionally veto an instance that is registered but unhealthy.

```python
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
print([client.pick(now=1) for _ in range(4)])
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
print("with a health check vetoing .2 at t=16:", reg.healthy("billing", 16, check=lambda a: a != "10.0.0.2"))
# with a health check vetoing .2 at t=16: ['10.0.0.1']
```

The crashed `10.0.0.3` stayed in the answer until its TTL ran out (at `t=9` it is still listed, at `t=11` it is gone). **The TTL is your detection delay**: clients may be sent to a dead instance for up to one TTL. Short TTLs detect faster but make the registry busier and risk evicting an instance that merely missed a heartbeat (practice question 6 measures this).

### DNS-based discovery and its caching pitfalls

The oldest registry is **DNS**: a name maps to one or many addresses with a **TTL**, which tells every resolver how long it may cache the answer. It needs no new infrastructure and every language already speaks it. The pitfalls:

- **Caches you do not control:** resolvers, operating systems and applications cache answers, and some ignore or stretch the TTL (a classic example is a language runtime that resolves a host once and keeps the address for the life of the process).
- **A TTL is a promise of staleness:** after a change, clients may keep using the old address for up to the TTL (or longer where TTLs are not respected).
- **Connections outlive lookups:** a long-lived connection never looks the name up again, so a replacement is not noticed until it breaks.
- **No health information:** plain DNS does not know which instance is unhealthy unless something removes the record.

```python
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

The registry itself keeps listing the dead instance until its own TTL ends at `t=29`; the resolver's cache then adds its own delay on top. With a 5 s DNS TTL 5 of 120 requests hit the dead instance; with a 60 s TTL, 20 do (the cached list from `t=1` is not refreshed until `t=61`). Rule of thumb: the **total staleness is the sum of every cache and TTL in the path**.

## 7. Real systems, and when you need consensus

**Where these ideas show up** (names indicate typical, not exclusive, use):

- **Gossip and anti-entropy:** Cassandra and Dynamo-style stores gossip membership and repair replicas with Merkle-tree comparisons; Consul's agents use SWIM-based gossip (Serf, memberlist) among themselves.
- **Phi accrual:** used by Cassandra and Akka cluster to decide when a peer is down.
- **Leases and fencing:** etcd leases, ZooKeeper ephemeral nodes tied to a session, and Kubernetes leader election built on lease objects stored in etcd. ZooKeeper's transaction ids and etcd's revision numbers are natural fencing tokens.
- **Service discovery:** Kubernetes Services and DNS, Consul, cloud load balancers, Eureka.

**Gossip or consensus?** Use this to decide:

| Question | Gossip | Consensus (etcd, ZooKeeper, Consul servers) |
|---|---|---|
| Agreement | Eventual: all nodes converge soon | Exact: one history everyone agrees on |
| Scale | Thousands of nodes | Small group (3 to 7 voters) |
| During a partition | Both sides keep working, may diverge | Minority side stops (safety over availability) |
| Cost | Cheap, constant per-node load | Majority round trip per write |
| Suits | Membership, failure rumours, load statistics, caches | Leader election, locks, configuration, who owns what |

If **being wrong briefly is harmless** (a node shows as alive for two extra seconds), gossip is enough. If **two nodes believing different things causes damage** (two leaders, two owners of one shard), take the decision through a consensus store, hold a lease there, and **fence** every write with the token. A frequent architecture: gossip finds out that a node looks dead; a consensus-backed coordinator then decides what to do about it.

## 8. Common mistakes

- Treating "timed out" as "dead" and acting irreversibly (deleting data, starting a second leader) on one missed heartbeat.
- A fixed timeout copied between environments: what is fine in one data centre floods false alarms on a congested network.
- A leader that checks "am I still leader?" once and then writes. Any pause after the check invalidates it. Fence at the resource.
- Using a TTL lock for correctness without fencing tokens; "just make the TTL longer" is not a fix.
- Using wall-clock time to compare lease expiry across machines. Clocks drift and jump; measure durations with a monotonic clock and assume bounded drift only if the system guarantees it.
- Last-writer-wins on data where concurrent writes matter (it silently throws one away).
- Assuming DNS changes take effect immediately everywhere, or caching a resolved address forever.
- Leaving the gossip fanout or round interval at defaults without checking convergence time against the size of your cluster.
- Using gossip for facts that must be exact (who holds the lock) or a consensus store for bulk, high-rate data.
- A single registry instance with no persistence: the phone book becomes the single point of failure it was meant to remove.

## 9. Two real-world examples

**Example 1: The leader that would not stay deposed.** A team ran a nightly job scheduler where one instance held a lock with a 30-second TTL, renewed every 10 seconds by a background thread. During a heavy garbage-collection pause the renewal thread was frozen with everything else. The lock expired, a second instance became leader and started the day's jobs, and the first woke up mid-run and also kept dispatching. Jobs ran twice and a report was written by both. The fix was not a longer TTL: each lock grant now returned an increasing token, the job store rejected writes with an older token, and the old instance noticed its rejection and stood down.

**Example 2: The cluster that evicted itself.** A large cluster used a short fixed heartbeat timeout tuned in a quiet test environment. During a busy period a network switch became congested and delays jumped. Healthy nodes were declared dead, which triggered data re-replication, which added load, which delayed more heartbeats, which caused more evictions: a feedback loop. Moving to an adaptive detector, adding indirect probes so one bad link could not condemn a node, and requiring a suspicion period before eviction stopped the cascade.

(Both are illustrative composites of well-known failure patterns, not accounts of one specific company.)

## 10. Practice

1. **Expected rounds.** Compute `log2 N + ln N` for `N = 100, 1000, 10000` and compare with the simulated push-only rounds. Does the formula look right?
2. **Tune a timeout.** Healthy heartbeat gaps have mean 1.0 s and standard deviation 0.3 s, roughly normal. Choose a timeout giving a false-alarm probability of 0.1% per heartbeat, then 0.001%. What does each cost in detection time?
3. **Add fencing to a buggy lock.** The `BuggyLock` below hands out a lock with a TTL and returns only `True` or `False`. Change it so a paused holder cannot corrupt storage, and demonstrate it with the paused-leader scenario.
4. **Predict SWIM.** For a message loss probability `p` and `k = 3` helpers, derive the chance that a healthy target is *suspected* in one round, and compare with the simulated values for 20,000 probes.
5. **Gossip cost.** For `N = 1000` push-pull, measure rounds and the total messages (`rounds * N * fanout`) for fanout 1, 2, 3 and 5. Which fanout would you choose and why?
6. **Choose a registry TTL.** An instance renews every 3 seconds, and each renewal is lost with probability 10%. For TTLs of 3, 6 and 9 seconds, count how often the instance is wrongly absent over 1,000 checks. How would you pick the TTL?

```python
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

```python
for n in (100, 1000, 10000):
    print(n, round(math.log2(n) + math.log(n), 1), round(average_rounds(n, "push", trials=10), 1))
# 100 11.2 12.8
# 1000 16.9 18.1
# 10000 22.5 23.7
```

   The asymptotic formula leaves out constant terms, which is why it is a little low at these sizes.

2. Under a normal model the timeout is `mean + z * std`, where `z` is the point leaving the stated probability in the tail:

```python
from statistics import NormalDist
print(round(NormalDist(1.0, 0.3).inv_cdf(0.999), 2))
# 1.93
print(round(NormalDist(1.0, 0.3).inv_cdf(0.99999), 2))
# 2.28
```

   About 1.93 s for 0.1% and 2.28 s for 0.001%: roughly 0.35 s of extra detection time buys a hundredfold reduction in false alarms. Real delays have heavier tails than a normal curve, so measure and add margin.

3. Return a token on each grant, and make storage reject lower tokens:

```python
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

```python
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

```python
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

```python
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

## 11. Check yourself

1. Why can no failure detector be both perfectly accurate and fast in an asynchronous network?
2. Describe push, pull and push-pull gossip. Which one is best at the start and which at the end?
3. Why do gossip rounds grow roughly with `log N`, and what does that mean when the cluster grows 100-fold?
4. What does last-writer-wins lose, and what could detect it?
5. How does phi accrual differ from a fixed timeout, and what does a threshold of 8 mean?
6. What are the steps of SWIM's probing, and why is the suspect state useful?
7. Explain the paused-leader hazard and how a fencing token fixes it. Why can the fix not live in the lock holder?
8. Name two pitfalls of DNS-based discovery. When do you need a consensus store instead of gossip?

<details>
<summary>Answers</summary>

1. A slow node and a dead node look the same from outside: both are silent. A short timeout detects crashes quickly but wrongly condemns slow nodes; a long timeout avoids that but detects slowly. You choose a trade-off.
2. Push: an informed node sends news to a random peer (best early, when many nodes are uninformed). Pull: a node asks a random peer for news (best late, when most peers are informed). Push-pull does both and is the fastest overall.
3. In the early phase the informed set roughly doubles per round and in the late phase the uninformed set shrinks quickly, so each phase takes about `log N` rounds. A 100-fold bigger cluster adds only a few rounds (in the table, N from 100 to 10,000 took push-pull from 6.5 to 11.8 rounds).
4. When two writes are concurrent it keeps one (by timestamp or tie-break) and silently discards the other. A vector clock can detect that the writes were concurrent, so both can be kept and merged.
5. A fixed timeout is one number in seconds. Phi accrual measures how unlikely the current silence is given the recent heartbeat gaps and compares it with a threshold; phi 8 corresponds to about a one in 10^8 chance that a healthy node would be this late. Because it learns from the observed gaps, the equivalent wait in seconds adapts to the network.
6. Ping the target; if no ack, ask `k` others to ping it (ping-req, independent paths); if still none, mark it suspect and gossip that; confirm dead only if it does not refute within a grace period. This avoids declaring a healthy node dead because of one lost packet or one bad link.
7. A leader may pause after checking its lease, wake after the lease expired and a new leader took over, and still write. Each lease grant carries an increasing token and the storage rejects writes with a token lower than one it has seen. The holder cannot be trusted to check, because a pause can occur after any check; only the resource sees all writers in order.
8. Caches and TTLs you do not control keep stale addresses for a while (and some clients cache forever); long-lived connections never re-resolve; plain DNS carries no health information. Use consensus (etcd, ZooKeeper, Consul servers) when two nodes holding different beliefs causes damage: leader election, locks, ownership, configuration.

</details>

[Back to Distributed Systems](../README.md)
