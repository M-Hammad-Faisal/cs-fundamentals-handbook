# Gossip Protocols and Membership: Exercises

These problems go with the [Gossip Protocols and Membership lesson](README.md). Try each one before opening its solution.

## Problems

### Epidemic Gossip

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

for n in (10, 100, 1000, 10000):
    row = [average_rounds(n, m, trials=20 if n < 10000 else 5) for m in ("push", "pull", "push-pull")]
    print(f"{n:>6} {math.log2(n):>7.1f} {row[0]:>6.1f} {row[1]:>6.1f} {row[2]:>10.1f}")
#      N  log2 N   push   pull  push-pull
#     10     3.3    6.4    5.8        3.9
#    100     6.6   12.7    9.8        6.5
#   1000    10.0   18.1   13.9        9.2
#  10000    13.3   23.2   17.6       11.8

def informed_curve(n, mode, seed):
    """Number of informed nodes after each round, until all n know."""
    rng = random.Random(seed)
    informed = {0}
    counts = [1]
    while len(informed) < n:
        new = set()
        for i in range(n):
            j = rng.randrange(n)
            if j == i:
                continue
            if mode in ("push", "push-pull") and i in informed:
                new.add(j)
            if mode in ("pull", "push-pull") and j in informed:
                new.add(i)
        informed |= new
        counts.append(len(informed))
    return counts

def mean_percent(n, mode, trials, rounds):
    totals = [0] * (rounds + 1)
    for t in range(trials):
        c = informed_curve(n, mode, 77 + t)
        for r in range(rounds + 1):
            totals[r] += c[r] if r < len(c) else n
    return [round(x / trials / n * 100, 1) for x in totals]

curves = {m: mean_percent(1000, m, 10, 14) for m in ("push", "pull", "push-pull")}
for r in range(0, 15, 2):
    print(f"{r:>5} {curves['push'][r]:>7.1f} {curves['pull'][r]:>7.1f} {curves['push-pull'][r]:>12.1f}")
# round  push %  pull %  push-pull %
#     0     0.1     0.1          0.1
#     2     0.4     0.3          0.8
#     4     1.6     1.2          7.0
#     6     6.2     4.3         45.3
#     8    21.6    16.4         97.4
#    10    56.8    47.8        100.0
#    12    88.4    84.2        100.0
#    14    98.2    99.0        100.0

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

def rumour_mongering(n, k, seed):
    """SIR rumour spreading with 'lose interest with probability 1/k when the peer already knew'.
    Returns (residue, messages per node, rounds)."""
    rng = random.Random(seed)
    state = ["S"] * n
    state[0] = "I"
    hot = [0]
    messages = rounds = 0
    while hot:
        rounds += 1
        still_hot = []
        for i in sorted(hot):
            j = rng.randrange(n)
            if j == i:
                still_hot.append(i)
                continue
            messages += 1
            if state[j] == "S":
                state[j] = "I"
                still_hot.extend((i, j))
            elif rng.random() < 1 / k:
                state[i] = "R"
            else:
                still_hot.append(i)
        hot = sorted(set(x for x in still_hot if state[x] == "I"))
    return state.count("S") / n, messages / n, rounds

def residue_theory(k):
    """Fixed point of s = exp(-(k+1)(1-s)): the expected fraction that never hears the rumour."""
    s = 0.5
    for _ in range(200):
        s = math.exp(-(k + 1) * (1 - s))
    return s

for k in (1, 2, 3, 4, 5):
    runs = [rumour_mongering(1000, k, 100 + t) for t in range(20)]
    res = sum(r[0] for r in runs) / 20
    msgs = sum(r[1] for r in runs) / 20
    rnd = sum(r[2] for r in runs) / 20
    print(f"{k:>2} {res:>14.4f} {residue_theory(k):>17.4f} {msgs:>10.2f} {rnd:>7.1f}")
#  k  residue (sim)  residue (theory)  msgs/node  rounds
#  1         0.2044            0.2032       1.59    18.2
#  2         0.0588            0.0595       2.83    26.1
#  3         0.0192            0.0198       3.90    31.8
#  4         0.0061            0.0070       4.97    39.4
#  5         0.0024            0.0025       5.96    44.4

for fanout in (1, 2, 3, 5):
    r = average_rounds(1000, "push-pull", fanout=fanout)
    print(f"{fanout:>6} {r:>7.1f} {round(r * 1000 * fanout):>15}")
# fanout  rounds  total messages
#      1     9.2            9250
#      2     6.1           12200
#      3     5.1           15300
#      5     4.0           20000

def spread_many(n, rumours, rng):
    know = [set() for _ in range(n)]
    for r in range(rumours):
        know[r].add(r)                          # rumour r starts at node r
    rounds = 0
    while any(len(k) < rumours for k in know):
        rounds += 1
        snapshot = [set(k) for k in know]
        for i in range(n):
            j = rng.randrange(n)
            if j == i:
                continue
            know[i] |= snapshot[j]
            know[j] |= snapshot[i]
    return rounds

for rumours in (1, 5, 20):
    avg = sum(spread_many(1000, rumours, random.Random(900 + t)) for t in range(10)) / 10
    print(f"{rumours:>2} rumours: {avg:.1f} rounds until every node knows all of them")
#  1 rumours: 9.3 rounds until every node knows all of them
#  5 rumours: 9.7 rounds until every node knows all of them
# 20 rumours: 10.0 rounds until every node knows all of them
```

</details>

1. **Expected rounds.** Compute `log2 N + ln N` for `N = 100, 1000, 10000` and compare with the simulated push-only rounds. Does the formula look right?
2. **Doubling model.** Write the expected-value recurrence for push gossip (`I` grows by the expected number of newly hit nodes each round) for `N = 1000` and print the expected informed count for rounds 0 to 12. Compare with the simulated push curve.
3. **Tune the fanout.** For `N = 1000` push-pull, measure rounds and total messages for fanout 1, 2, 3 and 5. Which would you choose and why?
4. **Choose a stop rule.** Using the rumour-mongering model, find the smallest `k` for which the theoretical residue drops below 1%, and say what it costs in messages per node.
5. **Extrapolate.** Push-pull needs about 2.6 more rounds per tenfold growth. Predict the rounds for `N = 100,000` from the 10,000-node result, then measure with 3 trials.
6. **Convert to seconds.** A cluster of 10,000 nodes gossips once per second with push-pull. How long until a rumour reaches everyone? How long if 20% of messages are lost (use the 1,000-node loss figures as a guide)?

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

2. An uninformed node escapes all `I` pushes with probability `(1 - 1/(N-1))^I`, so it is hit with the complement:

```python no-run
def expected_push(n, rounds):
    informed = 1.0
    out = [informed]
    for _ in range(rounds):
        p_hit = 1 - (1 - 1 / (n - 1)) ** informed
        informed = informed + (n - informed) * p_hit
        out.append(informed)
    return out

print([round(x) for x in expected_push(1000, 12)])
# [1, 2, 4, 8, 16, 31, 61, 117, 215, 367, 562, 751, 882]
print(informed_curve(1000, "push", 5)[:13])           # one simulated run for comparison
# [1, 2, 4, 8, 16, 32, 64, 120, 218, 371, 576, 770, 903]
```

   The model tracks the simulated run closely. It starts as pure doubling and bends over as the uninformed pool shrinks.

3. The table in section 5 answers it: rounds fall from 9.2 to 4.0 while messages rise from 9,250 to 20,000. Fanout 2 or 3 gives most of the speed for a modest cost; fanout 1 is the cheapest if a few extra seconds are fine.

4. Search `k` upward:

```python no-run
k = 1
while residue_theory(k) >= 0.01:
    k += 1
print(k, round(residue_theory(k), 4))
# 4 0.007
```

   `k = 4` gives a theoretical residue of 0.7% (the simulation read 0.61%), at about 5 messages per node (4.97 in the table). `k = 3` still misses about 2%.

5. Adding about 2.6 rounds to the 10,000-node result of 11.8 predicts about 14.4; the measurement is close:

```python no-run
print(round(average_rounds(100000, "push-pull", trials=3), 1))
# 14.3
```

   Ten times more nodes again cost only about 2.5 extra rounds.

6. About 12 seconds: 11.8 rounds at one second each. With 20% loss the 1,000-node figures show a factor of about `11.6 / 9.2 = 1.26`, so roughly 15 seconds for 10,000 nodes. Treat that as an estimate; the loss factor was measured at another size.

</details>

### Anti-Entropy, Merkle Trees and Gossiped Membership

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import bisect, hashlib, random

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

def rounds_to_converge(n, seed):
    rng = random.Random(seed)
    nodes = [GossipKV(f"n{i}") for i in range(n)]
    for i in range(5):
        nodes[i % n].put(f"k{i}", i)                         # five different writes on five different nodes
    rounds = 0
    while not converged(nodes):
        anti_entropy_round(nodes, rng)
        rounds += 1
    return rounds

for n in (8, 32, 128, 512):
    print(f"{n:>6} {sum(rounds_to_converge(n, s) for s in range(10)) / 10:>21.1f}")
#  nodes  avg rounds (10 runs)
#      8                   2.6
#     32                   4.1
#    128                   5.1
#    512                   6.0

def vc_compare(a, b):
    keys = set(a) | set(b)
    a_le = all(a.get(k, 0) <= b.get(k, 0) for k in keys)
    b_le = all(b.get(k, 0) <= a.get(k, 0) for k in keys)
    return "equal" if a_le and b_le else "before" if a_le else "after" if b_le else "concurrent"

# the two concurrent writes from above, with the vector clocks a Dynamo-style store would attach
write_red, write_blue = {"n0": 1}, {"n6": 1}

class SiblingKV:
    """key -> list of (vector_clock, value). Keeps concurrent values, drops causally older ones."""
    def __init__(self, name):
        self.name, self.data = name, {}

    def put(self, key, value, context=None):
        vc = dict(context or {})                              # context = what the client read before writing
        vc[self.name] = vc.get(self.name, 0) + 1
        self.data[key] = [(vc, value)]                        # this write supersedes everything the client saw

    def merge_key(self, key, incoming):
        pool = list(self.data.get(key, []))
        for entry in incoming:
            if entry not in pool:
                pool.append(entry)
        keep = [(vc, val) for vc, val in pool
                if not any(vc_compare(vc, other) == "before" for other, _ in pool)]
        self.data[key] = sorted(keep, key=lambda e: e[1])

    def merge(self, other):
        for key, entries in other.data.items():
            self.merge_key(key, entries)

    def values(self, key):
        return sorted(v for _, v in self.data.get(key, []))

    def context(self, key):                                   # the join of all sibling clocks
        ctx = {}
        for vc, _ in self.data.get(key, []):
            for writer, count in vc.items():
                ctx[writer] = max(ctx.get(writer, 0), count)
        return ctx

n0, n6 = SiblingKV("n0"), SiblingKV("n6")
n0.put("colour", "red")
n6.put("colour", "blue")
n0.merge(n6)
n6.merge(n0)

n0.put("colour", "purple", context=n0.context("colour"))       # a client read both siblings, then wrote a merge
n6.merge(n0)

def merge_carts(x, y):
    return sorted(set(x) | set(y))

def sha(text):
    return hashlib.sha256(text.encode()).hexdigest()[:12]

class MerkleTree:
    def __init__(self, data, leaves=16):                       # leaves must be a power of two
        self.buckets = [{} for _ in range(leaves)]
        for key in sorted(data):
            self.buckets[int(sha("bucket:" + key), 16) % leaves][key] = data[key]
        level = [sha("|".join(f"{k}={b[k]}" for k in sorted(b))) for b in self.buckets]
        self.levels = [level]                                  # levels[0] = leaf hashes, levels[-1] = [root]
        while len(level) > 1:
            level = [sha(level[i] + level[i + 1]) for i in range(0, len(level), 2)]
            self.levels.append(level)

    @property
    def root(self):
        return self.levels[-1][0]

def differing_keys(t1, t2):
    """Walk both trees from the root. Returns (differing keys, hash comparisons made, buckets inspected)."""
    compared, bad_buckets = 0, []
    def walk(level, index):
        nonlocal compared
        compared += 1
        if t1.levels[level][index] == t2.levels[level][index]:
            return                                             # whole subtree identical: skip it
        if level == 0:
            bad_buckets.append(index)
            return
        walk(level - 1, 2 * index)
        walk(level - 1, 2 * index + 1)
    walk(len(t1.levels) - 1, 0)
    keys = []
    for b in bad_buckets:
        for key in set(t1.buckets[b]) | set(t2.buckets[b]):
            if t1.buckets[b].get(key) != t2.buckets[b].get(key):
                keys.append(key)
    return sorted(keys), compared, len(bad_buckets)

def make_pair(nkeys, changed=(), missing=()):
    base = {f"user{i}": f"v{i}" for i in range(nkeys)}
    other = dict(base)
    for i in changed:
        other[f"user{i}"] = "stale"                            # a replica that missed an update
    for i in missing:
        del other[f"user{i}"]                                  # a replica that missed an insert
    return base, other

for nkeys, leaves, changed, missing in ((1000, 64, [], []),
                                        (1000, 64, [5], []),
                                        (1000, 64, [5, 77], [300]),
                                        (10000, 1024, [5, 77], [300]),
                                        (100000, 4096, [5, 77], [300])):
    a, b = make_pair(nkeys, changed, missing)
    keys, compared, buckets = differing_keys(MerkleTree(a, leaves), MerkleTree(b, leaves))
    print(f"{nkeys:>6} keys, {leaves:>4} leaves: {compared:>3} hash comparisons, {buckets} buckets -> {keys}")
#   1000 keys,   64 leaves:   1 hash comparisons, 0 buckets -> []
#   1000 keys,   64 leaves:  13 hash comparisons, 1 buckets -> ['user5']
#   1000 keys,   64 leaves:  27 hash comparisons, 3 buckets -> ['user300', 'user5', 'user77']
#  10000 keys,  1024 leaves:  45 hash comparisons, 3 buckets -> ['user300', 'user5', 'user77']
# 100000 keys,  4096 leaves:  67 hash comparisons, 3 buckets -> ['user300', 'user5', 'user77']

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

def join_rounds(n, seed):
    """Rounds until every one of n members knows about a newly joined node that told only member 0."""
    rng = random.Random(seed)
    names = [f"n{i}" for i in range(n)]
    members = [Member(x, {y: (1, "up") for y in names}) for x in names]
    members[0].view["new"] = (1, "up")
    rounds = 0
    while any("new" not in m.view for m in members):
        snapshot = [dict(m.view) for m in members]
        for i, m in enumerate(members):
            j = rng.choice([x for x in range(n) if x != i])
            m.merge(snapshot[j])
            members[j].merge(snapshot[i])
        rounds += 1
    return rounds

for n in (5, 50, 500):
    print(f"{n:>4} members: a join reaches everyone in {sum(join_rounds(n, s) for s in range(10)) / 10:.1f} rounds (average of 10)")
#    5 members: a join reaches everyone in 2.3 rounds (average of 10)
#   50 members: a join reaches everyone in 6.0 rounds (average of 10)
#  500 members: a join reaches everyone in 8.3 rounds (average of 10)

gone = Member("A", {"A": (1, "up"), "B": (2, "left")})              # A knows B left (tombstone, version 2)
stale = Member("C", {"B": (1, "up"), "C": (1, "up")})                # C has not heard yet
gone.merge(stale.view)
# [('A', (1, 'up')), ('B', (2, 'left')), ('C', (1, 'up'))]

purged = Member("A", {"A": (1, "up")})                               # A threw the tombstone away too early
purged.merge(stale.view)
# [('A', (1, 'up')), ('B', (1, 'up')), ('C', (1, 'up'))]

gone.merge({"B": (3, "up")})                                         # B really returns: it announces a higher version

initial = {n: (1, "up") for n in "ABCDE"}
cluster = [Member(n, initial) for n in "ABCDE"]
cluster[0].view["F"] = (1, "up")                # F joins and tells only A
cluster[0].view["B"] = (2, "left")              # B is decommissioned; A knows

keys = [f"user{i}" for i in range(2000)]
rng = random.Random(3)
for rnd in range(5):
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

before, after = Ring("ABCDE"), Ring("ACDEF")
moved = sum(before.owner(k) != after.owner(k) for k in keys)

keys5 = [f"user{i}" for i in range(2000)]
ring5, ring4 = Ring("ABCDE"), Ring("ACDE")
moved_ring = sum(ring5.owner(k) != ring4.owner(k) for k in keys5) / len(keys5)
share_b = sum(ring5.owner(k) == "B" for k in keys5) / len(keys5)
moved_mod = sum("ABCDE"[h(k) % 5] != "ACDE"[h(k) % 4] for k in keys5) / len(keys5)
# ring: 18.3% of keys move (B owned 18.3%); hash % N: 80.5% move
```

</details>

1. **Classify.** For the vector clocks `{a: 2, b: 1}` and `{a: 1, b: 2}`, say whether the first is before, after or concurrent with the second, and what a store should do.
2. **Merkle cost.** With 10,000 keys, 1,024 leaves and exactly one stale key, how many hash comparisons does the walk make? Predict, then run it. What happens if both sides are identical?
3. **A join moves keys.** A sixth node `G` joins the five-node ring. What fraction of the 2,000 keys change owner, and what would you expect from theory?
4. **Extrapolate.** Anti-entropy took 6.0 rounds at 512 nodes and about +1 round per fourfold growth. Predict 2,048 nodes, then measure with 3 trials.
5. **Ring versus modulo.** Remove node `B` from a five-node cluster. What fraction of keys move under the ring and under `hash % N`? Why is the ring's figure equal to B's share?
6. **Sibling resolution.** Two carts `["book"]` and `["pen"]` are concurrent siblings. Write the merge function you would use, and say one case where a union is the wrong rule.

<details>
<summary>Solutions</summary>

1. Neither dominates: `a` is larger in the first, `b` is larger in the second, so they are **concurrent**. A store should keep both values as siblings (or apply a merge rule), not choose one.

```python no-run
print(vc_compare({"a": 2, "b": 1}, {"a": 1, "b": 2}))
# concurrent
```

2. Root plus two children at each of the 10 levels above 1,024 leaves is `1 + 2 * 10 = 21`:

```python no-run
one_a, one_b = make_pair(10000, changed=[5])
print(differing_keys(MerkleTree(one_a, 1024), MerkleTree(one_b, 1024)))
# (['user5'], 21, 1)
same_a, same_b = make_pair(10000)
print(differing_keys(MerkleTree(same_a, 1024), MerkleTree(same_b, 1024)))
# ([], 1, 0)
```

   Identical data costs a single comparison of the two roots.

3. With even shares roughly `1/6` of the keys (16.7%) should move to the newcomer, and nothing else should move:

```python no-run
ring6 = Ring("ABCDEG")
joined = sum(ring5.owner(k) != ring6.owner(k) for k in keys5) / len(keys5)
to_g = sum(ring6.owner(k) == "G" for k in keys5) / len(keys5)
print(f"{joined:.1%} of keys move; G now owns {to_g:.1%}")
# 19.5% of keys move; G now owns 19.5%
```

   Every key that moves goes to `G`, which is why the two numbers match. The 19.5% is above 16.7% because 50 virtual nodes per server still give uneven shares; more virtual nodes pull it towards `1/6`.

4. About 6.0 + 1 = 7 rounds; the measurement:

```python no-run
print(round(sum(rounds_to_converge(2048, s) for s in range(3)) / 3, 1))
# 7.7
```

   A little above the rough guess: the growth per fourfold step is not perfectly constant, but it is still a handful of rounds for a cluster four times larger.

5. Under the ring only the keys B owned move, and they move to the next owners; with `hash % N` almost everything is reassigned:

```python no-run
print(f"{moved_ring:.1%} {moved_mod:.1%}")
# 18.3% 80.5%
```

   The ring's 18.3% equals B's share (also 18.3%) because no other key's nearest point changes when B's points disappear.

6. A union:

```python no-run
print(merge_carts(["book"], ["pen"]))
# ['book', 'pen']
```

   The union is the wrong rule when one side **removed** an item: if one replica deleted `book` and the other added `pen`, a plain union resurrects `book`. Handling removals needs tombstones or a set type designed for them (an observed-remove set).

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Epidemic Gossip](01-epidemic-gossip.md) · [Anti-Entropy, Merkle Trees and Gossiped Membership](02-anti-entropy-and-membership.md)
