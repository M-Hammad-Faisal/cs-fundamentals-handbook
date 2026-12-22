# Anti-Entropy, Merkle Trees and Gossiped Membership

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md) (Lamport and vector clocks), [replication and sharding](../replication-sharding/01-replication-and-sharding.md) (consistent hashing), the [concept page](README.md). The [epidemic gossip lesson](01-epidemic-gossip.md) is helpful but not required: this page is self-contained. **You will learn:** how nodes **repair** differences in their data by exchanging state (**anti-entropy**), what **last-writer-wins** keeps and what it silently loses, how a **vector clock** detects the lost concurrent write and how a store can keep **siblings**, how **Merkle trees** find the few differing keys among millions with a handful of hash comparisons, how a **membership list** converges by gossip (versions, tombstones, rejoin) and what it does to a **consistent-hash ring** while views disagree.

## 1. In plain words

Rumours (the previous lesson) spread news once. Real clusters need more: a node that was offline for an hour, a message that got lost, a replica that missed a write. These leave nodes with **different data**, and no rumour is going to fix that, because nobody is telling the story any more.

**Anti-entropy** is the repair loop. Entropy here means disorder, the differences between replicas. Every so often a node picks a peer, the two **compare what they have**, and each takes whatever the other has that is newer. Run that long enough and every pair of nodes agrees: **eventual consistency**.

Analogy: two colleagues who each keep a copy of the team phone list. At every coffee break they compare lists and each copies the entries the other has newer. Nobody organises it, and after enough coffees every copy is the same. Two questions remain:

1. **When two copies of an entry differ, which one wins?** (Section 3: timestamps, vector clocks, siblings.)
2. **How do you compare millions of entries without sending them all?** (Section 4: Merkle trees.)

The second half of the lesson applies the same machinery to a special kind of data, **who is in the cluster**, and shows what disagreement about it does to a consistent-hash ring.

## 2. Anti-entropy with a gossip key-value store

The toy store below keeps, for every key, a triple `(timestamp, writer, value)`. The merge rule is **last-writer-wins (LWW)** with a **logical timestamp** (a [Lamport clock](../foundations/01-failures-time-and-clocks.md)): the entry with the higher `(timestamp, writer name)` wins, and the writer name breaks ties so that every node picks the same winner.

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
print("rounds to converge:", rounds)   # rounds to converge: 3
print(sorted({n.get("colour") for n in nodes}), sorted({n.get("size") for n in nodes}))   # ['blue'] ['L']
```

All 8 nodes agree after 3 rounds. How does the repair time grow with the cluster? Same idea as rumours: logarithmically.

```python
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

print(f"{'nodes':>6} {'avg rounds (10 runs)':>21}")
for n in (8, 32, 128, 512):
    print(f"{n:>6} {sum(rounds_to_converge(n, s) for s in range(10)) / 10:>21.1f}")
#  nodes  avg rounds (10 runs)
#      8                   2.6
#     32                   4.1
#    128                   5.1
#    512                   6.0
```

A 64-fold larger cluster (8 to 512) needs only 3.4 more rounds. Each node exchanges with one peer per round, so the per-node cost does not grow with the cluster, only the size of what is compared does (section 4).

### Three ways to exchange state

| Style | What happens | Trade-off |
|---|---|---|
| **Push** | A sends everything it has to B | Simple; B learns, A does not |
| **Pull** | A asks B for what A is missing | A learns; needs a way to say what A has |
| **Push-pull** | Both send and both learn | Fastest convergence, most traffic per exchange |

The toy code used push-pull on full state. Real systems exchange **digests** (a version number or a hash per key or range) first, then only the differing entries.

## 3. What last-writer-wins loses

Look again at `colour`. `n0` wrote `red` and `n6` wrote `blue` at the same logical time, without knowing about each other. LWW kept `blue` (the tie-break on the writer name `n6`) and **`red` vanished with no error**. With real wall-clock timestamps the loser is whoever's clock was behind, which is no better, and a clock that jumps ahead can make one node's writes win over everyone else's for hours.

LWW is simple, cheap and always converges, but it **loses concurrent writes**. Use it only where losing one is acceptable: a "last seen" timestamp, a cache entry, a sensor reading that the next reading replaces.

### Detecting the lost write with vector clocks

A **vector clock** ([foundations lesson](../foundations/01-failures-time-and-clocks.md)) keeps one counter per writer. Comparing two of them tells you if one write **happened before** the other or if they are **concurrent**.

```python
def vc_compare(a, b):
    keys = set(a) | set(b)
    a_le = all(a.get(k, 0) <= b.get(k, 0) for k in keys)
    b_le = all(b.get(k, 0) <= a.get(k, 0) for k in keys)
    return "equal" if a_le and b_le else "before" if a_le else "after" if b_le else "concurrent"

# the two concurrent writes from above, with the vector clocks a Dynamo-style store would attach
write_red, write_blue = {"n0": 1}, {"n6": 1}
print(vc_compare(write_red, write_blue))                       # concurrent
print(vc_compare({"n0": 1}, {"n0": 2}))                        # before
print(vc_compare({"n0": 2, "n1": 1}, {"n0": 1}))               # after
print(vc_compare({"n0": 1}, {"n0": 1}))                        # equal
```

The first call is the interesting one: neither vector is at least as large as the other everywhere, so neither write knew about the other. A store that sees `concurrent` should not pick a winner.

### Keeping siblings

The next store keeps **every value that is not dominated by another**. Values that are causally older than another are dropped; concurrent ones stay as **siblings** until a client resolves them.

```python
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
print(n0.values("colour"), n6.values("colour"))                # ['blue', 'red'] ['blue', 'red']

n0.put("colour", "purple", context=n0.context("colour"))       # a client read both siblings, then wrote a merge
n6.merge(n0)
print(n6.values("colour"), sorted(n6.data["colour"][0][0].items()))   # ['purple'] [('n0', 2), ('n6', 1)]
```

Both nodes now hold **both** values: nothing was lost. When a client read the siblings and wrote `purple` back with the combined context, the new clock `{n0: 2, n6: 1}` dominated both old ones, so the siblings were replaced. Who decides what `purple` is? The **application** (for a shopping cart: take the union of the two carts; for a counter: add the increments) or a **CRDT** merge rule that is designed so any merge order gives the same answer.

```python
def merge_carts(x, y):
    return sorted(set(x) | set(y))

print(merge_carts(["book"], ["pen"]))                          # ['book', 'pen']
```

The price of siblings: metadata that grows with the number of distinct writers (real stores prune or cap it, accepting some risk), and an API where a read can return several values.

### Choosing a conflict rule, in one paragraph

**Last-writer-wins** keeps one value and loses concurrent writes (fine for caches, "last seen", sensor readings). **Highest version with an id tie-break** is the same idea for data with a single writer, such as a membership entry. **Siblings plus vector clocks** lose nothing but need resolution (carts, profiles edited from two devices). **CRDT merges** (union, max, counter) resolve by construction when the data fits such a shape.

## 4. Merkle trees: comparing without shipping

The section 2 toy merged whole maps. With millions of keys that is far too much to send every round, especially when 99.99% of the keys already agree. A **Merkle tree** (a hash tree) lets two nodes find the differing keys with a handful of hash comparisons.

How it works:

1. Split the key space into a fixed number of **buckets** (here by hashing the key).
2. The **leaf hash** of a bucket is the hash of its sorted `key=value` pairs.
3. Each parent hash is the hash of its two children, up to a single **root hash**.
4. To compare, two nodes exchange roots. Equal root means identical data: stop. Otherwise compare the two children, and **descend only into the subtrees whose hashes differ**. At the leaves, exchange just the keys in the differing buckets.

```python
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
```

Read the rows:

- **Identical data:** one comparison (the roots) and done. In a healthy cluster this is almost every exchange.
- **One differing key** among 1,000: 13 comparisons. That is the root plus two children at each of the 6 levels of a 64-leaf tree: `1 + 2 * 6`.
- **Three differing keys** among 100,000: 67 comparisons, not 100,000. Cost grows with `(number of differences) * log(leaves)`, not with the amount of data.

A subtlety: the bucket count is fixed up front so both sides build trees of the same shape. If one side inserts a key, only the one bucket (and its path to the root) changes. Real systems also **rebuild or refresh** the trees periodically because maintaining them on every write is not free, and they pick the leaf count so a differing bucket is small enough to ship cheaply. Dynamo-style stores and several of their descendants use this idea for replica repair (Cassandra's repair command is the commonly cited example; check its documentation for the current details).

## 5. Membership: gossiping the list of members

Everything above applies to a very important special case: the **membership list**, "which nodes are in the cluster, and in what state". Each node keeps a **view**, a map `name -> (version, state)`. Merging two views is the same trick as the KV store: **for each node name keep the entry with the higher version.**

```python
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
```

### Leaving, tombstones and rejoining

When a node leaves, you cannot just **delete** its entry from the view: a slower peer still holding `(1, "up")` would hand it back and the departed node would be **resurrected**. Instead the entry is kept with a higher version and a state of `left` (a **tombstone**), and removed only after a long time when every node has certainly seen it.

```python
gone = Member("A", {"A": (1, "up"), "B": (2, "left")})              # A knows B left (tombstone, version 2)
stale = Member("C", {"B": (1, "up"), "C": (1, "up")})                # C has not heard yet
gone.merge(stale.view)
print(sorted(gone.view.items()))
# [('A', (1, 'up')), ('B', (2, 'left')), ('C', (1, 'up'))]

purged = Member("A", {"A": (1, "up")})                               # A threw the tombstone away too early
purged.merge(stale.view)
print(sorted(purged.view.items()))
# [('A', (1, 'up')), ('B', (1, 'up')), ('C', (1, 'up'))]

gone.merge({"B": (3, "up")})                                         # B really returns: it announces a higher version
print(gone.view["B"])                                                # (3, 'up')
```

With the tombstone kept, C's stale `(1, "up")` loses. Without it, B comes back from the dead. A node that really returns must announce itself with a **higher version** than its own tombstone. In real protocols this per-node counter is often called an **incarnation number** (the [SWIM lesson](../failure-detection/02-swim-and-indirect-probing.md) uses it to let a falsely accused node say "I am alive").

## 6. The ring built from each node's view

In the [replication and sharding lesson](../replication-sharding/01-replication-and-sharding.md) a **consistent-hash ring** assigned keys to servers. Here each node builds the ring from **its own view**. While views differ, two nodes can disagree about who owns a key. The code lets one node (A) learn about a join (`F`) and a departure (`B`) first, then gossips, and measures how many keys have two different owners depending on who you ask.

```python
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
print(f"B leaves and F joins: {moved / len(keys):.0%} of keys change owner")   # B leaves and F joins: 32% of keys change owner
```

Two lessons:

1. **Gossip makes views converge but not instantly.** For two rounds about a third of the keys had two candidate owners, so a request might reach a node that believes it is not responsible. Systems handle that by forwarding the request, by retrying, and by making operations safe to repeat ([idempotent](../transactions/01-idempotency-retries-and-sagas.md)).
2. **Consistent hashing keeps the disruption small.** One departure plus one arrival moved about a third of the keys, not nearly all of them as `hash % N` would.

To see how much consistent hashing saves, compare a single departure under both schemes:

```python
keys5 = [f"user{i}" for i in range(2000)]
ring5, ring4 = Ring("ABCDE"), Ring("ACDE")
moved_ring = sum(ring5.owner(k) != ring4.owner(k) for k in keys5) / len(keys5)
share_b = sum(ring5.owner(k) == "B" for k in keys5) / len(keys5)
moved_mod = sum("ABCDE"[h(k) % 5] != "ACDE"[h(k) % 4] for k in keys5) / len(keys5)
print(f"ring: {moved_ring:.1%} of keys move (B owned {share_b:.1%}); hash % N: {moved_mod:.1%} move")
# ring: 18.3% of keys move (B owned 18.3%); hash % N: 80.5% move
```

On the ring only the keys the departing node owned move (exactly its share, 18.3%); with `hash % N` about four in five keys change owner.

## 7. Where this appears in real systems

Hedged, from public documentation as generally understood (check the version you run): **Cassandra** gossips membership and repairs replica differences with Merkle-tree-based anti-entropy; **Consul and Serf** use a SWIM-derived gossip library for membership with a separate consensus layer for exact data; **Dynamo-style stores** combine Merkle-tree repair with vector-clock-like versioning, resolving conflicts by siblings or last-write-wins depending on the product and configuration.

## 8. What changes in real systems

| Toy | Real system |
|---|---|
| Compare and ship whole maps | Exchange digests; Merkle trees or per-range hashes narrow the difference |
| One Lamport counter per node | Hybrid or wall-clock timestamps with bounded skew, or vector-clock style metadata |
| Tombstone kept forever | Tombstones garbage-collected after a safe interval; a node offline longer than that must be reset rather than merged |
| Random peer from the full list | Peer selection biased by datacentre, plus occasional contact with seed nodes so partitions can heal |
| Full state in every message | Delta or recent-first digests with a size cap per message |

## 9. Common mistakes

- Using last-writer-wins on data where concurrent writes matter, such as a profile edited from two devices. It silently throws one away.
- Trusting wall-clock timestamps from different machines as if they were ordered: a clock that is ahead makes its writes win.
- Deleting a membership or data entry outright instead of writing a tombstone: stale peers resurrect it.
- Purging tombstones faster than the longest time a node can be offline, so a returning node reintroduces deleted data.
- Hashing differently on the two sides of a Merkle comparison (different bucket count, different serialisation): every comparison then reports a difference.
- Treating "views converge eventually" as "views are equal now": routing and ownership decisions during the window need forwarding, retries and idempotency.
- Using gossip for data that needs an exact, immediate answer (who holds the lock). Use consensus for that.

## 10. Two real-world examples

**Example 1: A replica that was offline for a day** (an illustrative scenario). A storage node is down for maintenance. When it returns it has missed thousands of writes. Rumours are long gone, so the cluster relies on repair: the node and a peer compare Merkle trees per key range. Most ranges match at the root and are skipped; the few that differ are streamed. The cost is proportional to what changed, not to the size of the data. Operators who skip regular repair meet the opposite problem later: deleted data coming back because a replica missed the tombstone before it was purged.

**Example 2: A rolling upgrade changes membership constantly** (an illustrative scenario). During a rolling restart each node leaves and rejoins within minutes. Each rejoin bumps the node's version and gossips; views converge in a few rounds, and in between some requests reach a node that thinks it is not the owner. The cluster survives because requests are forwarded, clients retry, and the operations are idempotent. Restarting too many nodes at once, faster than gossip converges, is what turns this into an incident.

(Both are illustrative composites of well-known patterns, not accounts of one specific company.)

## 11. Practice

1. **Classify.** For the vector clocks `{a: 2, b: 1}` and `{a: 1, b: 2}`, say whether the first is before, after or concurrent with the second, and what a store should do.
2. **Merkle cost.** With 10,000 keys, 1,024 leaves and exactly one stale key, how many hash comparisons does the walk make? Predict, then run it. What happens if both sides are identical?
3. **A join moves keys.** A sixth node `G` joins the five-node ring. What fraction of the 2,000 keys change owner, and what would you expect from theory?
4. **Extrapolate.** Anti-entropy took 6.0 rounds at 512 nodes and about +1 round per fourfold growth. Predict 2,048 nodes, then measure with 3 trials.
5. **Ring versus modulo.** Remove node `B` from a five-node cluster. What fraction of keys move under the ring and under `hash % N`? Why is the ring's figure equal to B's share?
6. **Sibling resolution.** Two carts `["book"]` and `["pen"]` are concurrent siblings. Write the merge function you would use, and say one case where a union is the wrong rule.

<details>
<summary>Solutions</summary>

1. Neither dominates: `a` is larger in the first, `b` is larger in the second, so they are **concurrent**. A store should keep both values as siblings (or apply a merge rule), not choose one.

```python
print(vc_compare({"a": 2, "b": 1}, {"a": 1, "b": 2}))
# concurrent
```

2. Root plus two children at each of the 10 levels above 1,024 leaves is `1 + 2 * 10 = 21`:

```python
one_a, one_b = make_pair(10000, changed=[5])
print(differing_keys(MerkleTree(one_a, 1024), MerkleTree(one_b, 1024)))
# (['user5'], 21, 1)
same_a, same_b = make_pair(10000)
print(differing_keys(MerkleTree(same_a, 1024), MerkleTree(same_b, 1024)))
# ([], 1, 0)
```

   Identical data costs a single comparison of the two roots.

3. With even shares roughly `1/6` of the keys (16.7%) should move to the newcomer, and nothing else should move:

```python
ring6 = Ring("ABCDEG")
joined = sum(ring5.owner(k) != ring6.owner(k) for k in keys5) / len(keys5)
to_g = sum(ring6.owner(k) == "G" for k in keys5) / len(keys5)
print(f"{joined:.1%} of keys move; G now owns {to_g:.1%}")
# 19.5% of keys move; G now owns 19.5%
```

   Every key that moves goes to `G`, which is why the two numbers match. The 19.5% is above 16.7% because 50 virtual nodes per server still give uneven shares; more virtual nodes pull it towards `1/6`.

4. About 6.0 + 1 = 7 rounds; the measurement:

```python
print(round(sum(rounds_to_converge(2048, s) for s in range(3)) / 3, 1))
# 7.7
```

   A little above the rough guess: the growth per fourfold step is not perfectly constant, but it is still a handful of rounds for a cluster four times larger.

5. Under the ring only the keys B owned move, and they move to the next owners; with `hash % N` almost everything is reassigned:

```python
print(f"{moved_ring:.1%} {moved_mod:.1%}")
# 18.3% 80.5%
```

   The ring's 18.3% equals B's share (also 18.3%) because no other key's nearest point changes when B's points disappear.

6. A union:

```python
print(merge_carts(["book"], ["pen"]))
# ['book', 'pen']
```

   The union is the wrong rule when one side **removed** an item: if one replica deleted `book` and the other added `pen`, a plain union resurrects `book`. Handling removals needs tombstones or a set type designed for them (an observed-remove set).

</details>

## 12. Check yourself

1. What is anti-entropy, and why are rumours alone not enough?
2. What does last-writer-wins lose, and how can a vector clock detect it?
3. What does a store do with concurrent values when it keeps siblings, and who resolves them?
4. How does a Merkle tree find the differing keys, and why does the cost depend on the number of differences rather than the data size?
5. Why must a departing node's entry stay as a tombstone for a while, and how does a node that returns beat it?
6. While membership views differ, what can go wrong with key ownership, and how do real systems cope?
7. Why does a consistent-hash ring move far fewer keys than `hash % N` when a node leaves?
8. Name two facts that are fine to spread by gossip and one that is not.

<details>
<summary>Answers</summary>

1. Anti-entropy is a periodic exchange in which two nodes compare their data and fix the differences. Rumours spread a message once; a node that was down or missed a message needs the repair loop to catch up.
2. When two writes are concurrent it keeps one (by timestamp or tie-break) and silently discards the other. A vector clock shows the two writes were concurrent (neither dominates), so both can be kept.
3. It keeps all values that are not causally dominated, as siblings. The application (or a CRDT merge rule) combines them, and writes the result back with a clock that dominates the siblings.
4. Both nodes hash buckets of keys into a tree and compare the roots; if they differ, they compare children and descend only into subtrees whose hashes differ. Identical subtrees are skipped entirely, so the work is about differences times tree depth.
5. A stale peer holding an older `up` entry would otherwise hand it back and resurrect the member. A returning node announces itself with a version higher than its tombstone (an incarnation number).
6. Two nodes can believe different nodes own a key, so a request may arrive at a non-owner. Systems forward or redirect, retry, and make operations idempotent.
7. On the ring only the keys the departed node owned are reassigned to the next points; `hash % N` changes the divisor for every key, so most keys change owner.
8. Fine: membership changes, load statistics, failure suspicions (with a later confirmation step). Not fine: who currently holds a lock or leads a shard, because an exact immediate answer is needed (use consensus).

</details>

[Back to Distributed Systems](../README.md)
