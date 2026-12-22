# Replication and Sharding: Exercises

These problems go with the [Replication and Sharding lesson](README.md). Try each one before opening its solution.

## Problems

### Replication, Quorums and Sharding

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import itertools
import hashlib
from collections import Counter
import bisect, hashlib, statistics

class Leader:
    def __init__(self):
        self.log, self.data = [], {}
    def write(self, key, value):
        self.log.append((key, value))             # the replication log: an ordered list of changes
        self.data[key] = value

class Follower:
    def __init__(self, leader, name):
        self.leader, self.name, self.applied, self.data = leader, name, 0, {}
    def catch_up(self, max_entries=None):
        entries = self.leader.log[self.applied:]
        if max_entries is not None:
            entries = entries[:max_entries]
        for key, value in entries:                # replay the leader's changes in order
            self.data[key] = value
        self.applied += len(entries)
    @property
    def lag(self):
        return len(self.leader.log) - self.applied

leader = Leader()
f1, f2 = Follower(leader, "f1"), Follower(leader, "f2")
leader.write("name", "Ada")
f1.catch_up(); f2.catch_up()
leader.write("name", "Ada Lovelace")
leader.write("city", "London")
f1.catch_up(1)                                    # f1 has applied one more entry, f2 none

# leader: Ada Lovelace
# f1    : Ada Lovelace | lag 1
# f2    : Ada | lag 2

def always_overlaps(n: int, w: int, r: int) -> bool:
    nodes = range(n)
    for write_set in itertools.combinations(nodes, w):
        for read_set in itertools.combinations(nodes, r):
            if not set(write_set) & set(read_set):
                return False                      # found a read that could miss the latest write
    return True

for n, w, r in [(3, 1, 1), (3, 2, 2), (3, 3, 1), (3, 1, 3), (5, 3, 3), (5, 2, 3), (5, 2, 2)]:
    print(f"N={n} W={w} R={r}  R+W>N: {r + w > n!s:<5}  reads always see latest write: {always_overlaps(n, w, r)}")
# N=3 W=1 R=1  R+W>N: False  reads always see latest write: False
# N=3 W=2 R=2  R+W>N: True   reads always see latest write: True
# N=3 W=3 R=1  R+W>N: True   reads always see latest write: True
# N=3 W=1 R=3  R+W>N: True   reads always see latest write: True
# N=5 W=3 R=3  R+W>N: True   reads always see latest write: True
# N=5 W=2 R=3  R+W>N: False  reads always see latest write: False
# N=5 W=2 R=2  R+W>N: False  reads always see latest write: False

def h(s: str) -> int:                              # stable hash (Python's built-in hash() changes between runs)
    return int(hashlib.md5(s.encode()).hexdigest(), 16)

range_bounds = [250, 500, 750]                     # shard 0: ids 1-250, shard 1: 251-500, shard 2: 501-750, shard 3: the rest
def range_shard(i):
    for shard, bound in enumerate(range_bounds):
        if i <= bound:
            return shard
    return 3

new_ids = range(1001, 1101)                        # the next 100 inserts have increasing ids
# range: [(3, 100)]
# hash : [(0, 25), (1, 22), (2, 22), (3, 31)]

def h(s: str) -> int:
    return int(hashlib.md5(s.encode()).hexdigest(), 16)

class Ring:
    def __init__(self, nodes=(), vnodes=100):
        self.vnodes, self.points, self.owner = vnodes, [], {}
        for node in nodes:
            self.add(node)

    def add(self, node):
        for i in range(self.vnodes):               # one server = many points on the ring
            p = h(f"{node}#{i}")
            bisect.insort(self.points, p)
            self.owner[p] = node

    def remove(self, node):
        for i in range(self.vnodes):
            p = h(f"{node}#{i}")
            self.points.remove(p)
            del self.owner[p]

    def lookup(self, key):
        i = bisect.bisect(self.points, h(key)) % len(self.points)    # first point clockwise (wrap around)
        return self.owner[self.points[i]]

keys = [f"user:{i}" for i in range(10_000)]

for vnodes in (1, 100):
    ring = Ring(["A", "B", "C", "D"], vnodes)
    counts = Counter(ring.lookup(k) for k in keys)
    spread = statistics.pstdev(counts.values()) / (len(keys) / 4)    # relative standard deviation: 0 = perfectly even
    print(f"vnodes={vnodes:<3} {sorted(counts.items())}  imbalance={spread:.2f}")
# vnodes=1   [('A', 309), ('B', 124), ('C', 4077), ('D', 5490)]  imbalance=0.94
# vnodes=100 [('A', 2577), ('B', 2466), ('C', 2509), ('D', 2448)]  imbalance=0.02

ring = Ring(["A", "B", "C", "D"], 100)
before = {k: ring.lookup(k) for k in keys}
ring.add("E")                                                        # add a fifth server
moved = sum(before[k] != ring.lookup(k) for k in keys) / len(keys)
mod_moved = sum(h(k) % 4 != h(k) % 5 for k in keys) / len(keys)      # the naive scheme, 4 -> 5 servers
# adding a server moves 19% of keys with consistent hashing, 80% with hash % N
```

</details>

1. In the leader/follower demo, make `f2` catch up fully and print `f2.data`. What invariant makes this safe even if `catch_up` is called repeatedly?
2. For `N=7`, which `(W, R)` pairs with `W + R = 8` are valid quorums, and which gives the fastest reads?
3. Add `remove("B")` to the ring and measure how many keys move; confirm they all move to the remaining nodes and that no key moves between untouched nodes.
4. Why does a range-sharded table keyed by timestamp create a hot spot, and how would you fix it without losing time-range queries?
5. Design a `read_your_writes` helper: a client records the log position of its last write and only reads from a follower whose `applied` is at least that.
6. A dataset is 20 TB and receives 50,000 writes/s. One machine handles 5 TB and 10,000 writes/s. How many shards at minimum, and why add replicas as well?

<details>
<summary>Solutions</summary>

1. ```python no-run
   f2.catch_up()
   print(f2.data, f2.lag)
   # {'name': 'Ada Lovelace', 'city': 'London'} 0
   ```
   Each follower remembers how many log entries it has applied (`applied`), so replays never repeat or skip entries; calling `catch_up` again does nothing once lag is 0.
2. ```python no-run
   n = 7
   print([(8 - r, r) for r in range(1, 8)])
   # [(7, 1), (6, 2), (5, 3), (4, 4), (3, 5), (2, 6), (1, 7)]
   ```
   All satisfy `W + R > 7`. `W=7, R=1` gives the fastest reads (but any down replica stops writes).
3. ```python no-run
   ring = Ring(["A", "B", "C", "D"], 100)
   before = {k: ring.lookup(k) for k in keys}
   ring.remove("B")
   after = {k: ring.lookup(k) for k in keys}
   moved = [k for k in keys if before[k] != after[k]]
   print(all(before[k] == "B" for k in moved), all(after[k] != "B" for k in moved), round(len(moved) / len(keys), 2))
   # True True 0.25
   ```
   Only keys that were on `B` move, and they spread to the remaining servers.
4. New rows always have the newest timestamp, so every write goes to the last range. Fix: prefix the key with a hash bucket (`bucket = hash(id) % 16` then `(bucket, timestamp)`) so writes spread over 16 ranges, and query each bucket for a time range (scatter-gather).
5. ```python no-run
   def read_your_writes(leader, followers, last_write_position):
       for f in followers:
           if f.applied >= last_write_position:
               return f
       return leader
   print(read_your_writes(leader, [f1], 3).__class__.__name__, read_your_writes(leader, [f1], 2).__class__.__name__)
   # Leader Follower
   ```
6. Storage needs `20 / 5 = 4` shards and writes need `50,000 / 10,000 = 5` shards, so at least 5 (the larger of the two), plus headroom. Replicas are for **availability and failure recovery**, not capacity: without them, losing one machine loses a fifth of the data and its writes.

</details>

### When Copies Disagree

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

log = []                                                  # the leader's ordered log of (key, value)

def write(key, value):
    log.append((key, value))
    return len(log)                                       # the log position of this write

def view(position):                                       # what a follower that applied `position` entries sees
    data = {}
    for key, value in log[:position]:
        data[key] = value
    return data

write("name", "Ada")
pos = write("name", "Ada Lovelace")

# 1. read-your-writes: I just wrote, then read from a follower that has applied 1 entry
# read-your-writes : Ada

# 2. monotonic reads: first read hits a fresh follower, the refresh hits a stale one
# monotonic reads  : ['Ada Lovelace', 'Ada']

shard_q, shard_a = [], []                                 # two shards, replicated independently
shard_q.append("Q: How far ahead can you see?")           # written first
shard_a.append("A: About ten seconds.")                   # written second, after reading the question

follower_q_applied, follower_a_applied = 0, 1             # shard Q's follower is slower than shard A's
# ['A: About ten seconds.']

followers = {"f1": 2, "f2": 1, "f3": 0}                   # how far each follower has applied

class Session:
    def __init__(self):
        self.token = 0                                    # I must never see anything older than this

    def write(self, key, value):
        self.token = write(key, value)

    def read(self, key, follower):
        applied = followers[follower]
        source = follower
        if applied < self.token:                          # too stale for this client: ask the leader
            source, applied = "leader", len(log)
        self.token = max(self.token, applied)             # remember how new the data I saw was
        return view(applied).get(key), source

me, stranger = Session(), Session()
me.write("city", "London")                                # log position 3
# ('London', 'leader')
# (None, 'f1') ('London', 'leader')

def lww_merge(a, b):                                      # a value is (timestamp, node, data)
    return max(a, b)                                      # the node name breaks timestamp ties

clock_skew = {"eu": 0.0, "us": +5.0}                      # the US machine's clock runs 5 seconds fast

def stamp(node, true_time, data):
    return (true_time + clock_skew[node], node, data)

first = stamp("us", 100.0, "address: 1 Old Street")       # really happens first
second = stamp("eu", 103.0, "address: 9 New Road")        # really happens 3 seconds later

# (105.0, 'us', 'address: 1 Old Street')

replicas = {"r1": (1, "old"), "r2": (1, "old"), "r3": (1, "old")}       # (version, value)

replicas["r1"] = (2, "new")                               # reached only r1, so the client is told "failed"

def quorum_read(names, repair=False):
    newest = max(replicas[n] for n in names)
    if repair:                                            # read repair: push the newest version to stale replicas
        for n in names:
            replicas[n] = newest
    return newest[1]

# old new old
# new new

a, b = 10 + 3, 10 + 2
# max: 13 | sum: 25

class GCounter:
    def __init__(self):
        self.slots = {}                                   # replica name -> how many it counted

    def add(self, replica, n=1):
        self.slots[replica] = self.slots.get(replica, 0) + n

    def merge(self, other):
        out = GCounter()
        for r in sorted(set(self.slots) | set(other.slots)):
            out.slots[r] = max(self.slots.get(r, 0), other.slots.get(r, 0))
        return out

    def value(self):
        return sum(self.slots.values())

start = GCounter()
start.add("a", 10)
x, y = start.merge(start), start.merge(start)             # two replicas that have seen the first 10
x.add("a", 3)
y.add("b", 2)
merged = x.merge(y)
# 15 {'a': 13, 'b': 2} 15

class PNCounter:
    def __init__(self, plus=None, minus=None):
        self.plus, self.minus = plus or GCounter(), minus or GCounter()

    def add(self, replica, n):
        (self.plus if n >= 0 else self.minus).add(replica, abs(n))

    def merge(self, other):
        return PNCounter(self.plus.merge(other.plus), self.minus.merge(other.minus))

    def value(self):
        return self.plus.value() - self.minus.value()

stock_a, stock_b = PNCounter(), PNCounter()
stock_a.add("a", 1)
stock_b = stock_b.merge(stock_a)                          # both replicas now see 1 item in stock
stock_a.add("a", -1)                                      # two buyers, one on each side of a partition
stock_b.add("b", -1)
# -1

class TwoPhaseSet:
    def __init__(self, added=frozenset(), removed=frozenset()):
        self.added, self.removed = added, removed

    def add(self, item):
        self.added |= {item}

    def remove(self, item):
        self.removed |= {item}

    def merge(self, other):
        return TwoPhaseSet(self.added | other.added, self.removed | other.removed)

    def items(self):
        return sorted(self.added - self.removed)

class ORSet:
    def __init__(self, adds=frozenset(), removed=frozenset()):
        self.adds, self.removed = adds, removed           # adds: {(item, tag)}, removed: {tag}

    def add(self, item, tag):
        self.adds |= {(item, tag)}

    def remove(self, item):
        self.removed |= {tag for i, tag in self.adds if i == item}

    def merge(self, other):
        return ORSet(self.adds | other.adds, self.removed | other.removed)

    def items(self):
        return sorted({i for i, tag in self.adds if tag not in self.removed})

p = TwoPhaseSet()
p.add("milk"); p.remove("milk"); p.add("milk")
# []

phone, laptop = ORSet(), ORSet()
phone.add("milk", "phone-1")
laptop = laptop.merge(phone)                              # the laptop now sees milk
laptop.remove("milk")                                     # removes tag phone-1 ...
phone.add("milk", "phone-2")                              # ... while the phone adds milk again
# ['milk'] ['milk']

class NaiveSet:
    def __init__(self, data=frozenset()):
        self.data = data

    def merge(self, other):
        return NaiveSet(self.data | other.data)

def trial(seed, kind):
    rng = random.Random(seed)
    reps = [kind() for _ in range(3)]
    for step in range(40):
        i, j = rng.randrange(3), rng.randrange(3)
        item = rng.choice("abc")
        action = rng.choice(["add", "remove", "merge", "merge"])
        if action == "merge":
            reps[i] = reps[i].merge(reps[j])              # any pair, any order, possibly repeated
        elif kind is ORSet:
            reps[i].add(item, f"{i}-{step}") if action == "add" else reps[i].remove(item)
        else:
            reps[i].data = reps[i].data | {item} if action == "add" else reps[i].data - {item}
    for _ in range(2):                                    # finally, everyone syncs with everyone
        for i in range(3):
            for j in range(3):
                reps[i] = reps[i].merge(reps[j])
    return reps

converged = sum(len({tuple(r.items()) for r in trial(s, ORSet)}) == 1 for s in range(1000))
# OR-Set runs that converged: 1000

def resurrected(seed):
    reps = trial(seed, NaiveSet)
    a, b = reps[0], NaiveSet(reps[0].data)
    a.data = a.data - {"a"}                               # remove "a" on one replica...
    return "a" in a.merge(b).data                         # ...then meet a replica that still has it

# naive set: 'a' can come back: True
```

</details>

1. In section 2, write `read_from_any(token)` that returns the name of the first follower (in name order) that has applied at least `token` entries, or `"leader"`.
2. Extend `lww_merge` thinking: give two writes with equal timestamps from `eu` and `us`. Which wins, and why is that arbitrary but still necessary?
3. Show with a `GCounter` that merging the same state five times does not change the value.
4. An OR-Set replica removes an item it has never seen. What happens after merging with a replica that added it?
5. A flag can be switched on and off on two replicas. Design an "enable wins" flag using `ORSet`.
6. Two replicas each hold 5 tickets to sell out of 10. Why does this respect "never oversell" without coordination, and what does it cost?

<details>
<summary>Solutions</summary>

1. ```python no-run
   def read_from_any(token):
       for name in sorted(followers):
           if followers[name] >= token:
               return name
       return "leader"
   print(read_from_any(2), read_from_any(3))
   # f1 leader
   ```
2. ```python no-run
   print(lww_merge((7.0, "eu", "x"), (7.0, "us", "y")))
   # (7.0, 'us', 'y')
   ```
   `"us"` sorts after `"eu"`. The choice means nothing, but every replica must make the **same** choice or they never converge.
3. ```python no-run
   c = merged
   for _ in range(5):
       c = c.merge(merged)
   print(c.value())
   # 15
   ```
4. ```python no-run
   seen, unseen = ORSet(), ORSet()
   seen.add("eggs", "s-1")
   unseen.remove("eggs")
   print(seen.merge(unseen).items())
   # ['eggs']
   ```
   It had no tags to remove, so the remove did nothing. You can only remove what you have observed.
5. ```python no-run
   left, right = ORSet(), ORSet()
   left.add("on", "l-1")
   right = right.merge(left)
   right.remove("on")          # disable
   left.add("on", "l-2")       # concurrent enable
   print(bool(left.merge(right).items()))
   # True
   ```
6. Each replica only sells from its own share, so the total sold cannot exceed 10. The cost: one replica can say "sold out" while the other still has tickets, until shares are moved by a coordinated step.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Replication, Quorums and Sharding](01-replication-and-sharding.md) · [When Copies Disagree](02-lag-conflicts-and-crdts.md)
