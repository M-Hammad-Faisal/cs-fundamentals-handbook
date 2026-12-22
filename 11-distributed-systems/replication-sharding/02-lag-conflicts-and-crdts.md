# When Copies Disagree: Lag Anomalies, Write Conflicts and CRDTs

**Prerequisites:** [Replication, quorums and sharding](01-replication-and-sharding.md), [failures, time and clocks](../foundations/01-failures-time-and-clocks.md). **You will learn:** the three reading anomalies that replication lag causes and how **session guarantees** remove them; how **multi-leader** and **leaderless** writes conflict; why **last-write-wins** can throw away the newer write; why `R + W > N` is not the end of the story; and how **CRDT** counters and sets merge without losing updates, tested with random delivery orders.

Vector clocks and keeping "siblings" are built step by step in [anti-entropy and membership](../gossip-and-membership/02-anti-entropy-and-membership.md). This lesson starts where that one stops: what the **merge rule** should be.

## 1. In plain words

Think of a shared shopping list on two phones that are sometimes offline. While both are online, they agree. While one is offline, two things can go wrong:

- **You look at an old copy.** Nothing is lost, you are just behind. This is **lag**.
- **Both copies are edited.** When they meet again, somebody has to decide what the list is. This is a **conflict**.

Lag is fixed by being careful about **which copy you read**. Conflicts are fixed by choosing a **merge rule**.

## 2. Three anomalies caused by lag

A leader appends writes to a log. Each follower has applied only a prefix of it, and different followers have different prefixes.

```python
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
print("read-your-writes :", view(1)["name"])
# read-your-writes : Ada

# 2. monotonic reads: first read hits a fresh follower, the refresh hits a stale one
print("monotonic reads  :", [view(2)["name"], view(1)["name"]])
# monotonic reads  : ['Ada Lovelace', 'Ada']
```

The third anomaly appears with **sharding**: related writes go to different shards, each with its own lag, so a reader can see an **answer before the question**. This breaks **consistent prefix reads** (you should see writes in an order that could really have happened).

```python
shard_q, shard_a = [], []                                 # two shards, replicated independently
shard_q.append("Q: How far ahead can you see?")           # written first
shard_a.append("A: About ten seconds.")                   # written second, after reading the question

follower_q_applied, follower_a_applied = 0, 1             # shard Q's follower is slower than shard A's
print(shard_q[:follower_q_applied] + shard_a[:follower_a_applied])
# ['A: About ten seconds.']
```

### Session guarantees

A **session guarantee** is a promise made to one client, much cheaper than making every replica current. The client remembers a number, a **token**: the highest log position it has written or read. It only accepts an answer from a replica that has applied at least that much.

```python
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
print(me.read("city", "f1"))
# ('London', 'leader')
print(stranger.read("city", "f1"), stranger.read("city", "f3"))
# (None, 'f1') ('London', 'leader')
```

`me` sees its own write. `stranger` may see old data from `f1` (that is allowed, it never wrote), but having seen position 2 it is never sent back to `f3`, which would be going back in time. The token is often stored in a cookie or returned in a response header.

| Guarantee | Promise | Usual implementation |
|-----------|---------|----------------------|
| Read your writes | I see what I wrote | Token from my last write, or read from the leader for a while |
| Monotonic reads | I never go back in time | Token from my last read, or stick to one replica |
| Consistent prefix | Effects never appear before causes | Keep causally related writes on one shard, or carry causal tokens |
| Monotonic writes | My writes apply in the order I made them | One leader per key, or sequence numbers |

## 3. Conflicts: two writers, two copies

With **one leader** per key, the leader orders all writes, so there are no conflicts. Conflicts appear when two nodes can accept writes for the same key without talking first:

- **Multi-leader:** one leader per region or per device (offline-capable apps).
- **Leaderless:** clients write to several replicas directly, and two clients' writes can arrive in different orders.

### Last-write-wins and its clock problem

**Last-write-wins (LWW)** attaches a timestamp to each write and keeps the largest. All replicas converge. The catch is that "largest timestamp" is not "latest".

```python
def lww_merge(a, b):                                      # a value is (timestamp, node, data)
    return max(a, b)                                      # the node name breaks timestamp ties

clock_skew = {"eu": 0.0, "us": +5.0}                      # the US machine's clock runs 5 seconds fast

def stamp(node, true_time, data):
    return (true_time + clock_skew[node], node, data)

first = stamp("us", 100.0, "address: 1 Old Street")       # really happens first
second = stamp("eu", 103.0, "address: 9 New Road")        # really happens 3 seconds later

print(lww_merge(first, second))
# (105.0, 'us', 'address: 1 Old Street')
```

The **older** address won, and nothing reported an error. This is not even a concurrent conflict: the user made the second change after the first. Any skew larger than the gap between two writes can do this. LWW is reasonable when values are never updated after creation (each write has a fresh key), or when losing a write does not matter (a cache, a "last seen" time).

### Three honest alternatives

| Approach | What happens | Cost |
|----------|--------------|------|
| Avoid conflicts | Route all writes for one record to one "home" leader | Extra latency for far users, and care during failover |
| Keep siblings | Return every concurrent value and let the application merge | Every reader must handle several values |
| CRDT | Choose a data type whose merge is always correct by construction | Only some data types fit, and extra metadata |

## 4. Quorums do not remove conflicts

`R + W > N` guarantees that a read set and a write set share a replica. It does not say that a write happens at all replicas, or not at all. Here `N = 3`, `W = 2`, `R = 2`, and a write reaches only one replica before the client's connection fails.

```python
replicas = {"r1": (1, "old"), "r2": (1, "old"), "r3": (1, "old")}       # (version, value)

replicas["r1"] = (2, "new")                               # reached only r1, so the client is told "failed"

def quorum_read(names, repair=False):
    newest = max(replicas[n] for n in names)
    if repair:                                            # read repair: push the newest version to stale replicas
        for n in names:
            replicas[n] = newest
    return newest[1]

print(quorum_read(["r2", "r3"]), quorum_read(["r1", "r2"]), quorum_read(["r2", "r3"]))
# old new old
print(quorum_read(["r1", "r2"], repair=True), quorum_read(["r2", "r3"]))
# new new
```

Two lessons. A **failed** write is not rolled back, so it may appear later. And without repair a later read can return an **older** value than an earlier read did. **Read repair** and background **anti-entropy** spread the newest version; they make replicas converge, but they do not turn a quorum system into a linearisable one. If you need "one current value", use consensus ([Raft](../consensus/01-consensus-and-raft.md)).

A related variant is the **sloppy quorum** with **hinted handoff**: if a home replica is unreachable, another node accepts the write and passes it on later. Writes stay available, but the read and write sets may no longer overlap.

## 5. Why counters are harder than they look

Two replicas count likes. Both start at 10. One receives 3 likes, the other 2. The right answer is 15.

```python
a, b = 10 + 3, 10 + 2
print("max:", max(a, b), "| sum:", a + b)
# max: 13 | sum: 25
```

Neither is right: `max` drops likes, `sum` counts the first 10 twice. The fix is to remember **who counted what**.

A **CRDT** (conflict-free replicated data type) has a `merge` with three properties:

- **Commutative:** `merge(a, b) == merge(b, a)`, so order does not matter.
- **Associative:** grouping does not matter.
- **Idempotent:** `merge(a, a) == a`, so a duplicated message is harmless.

With these, replicas that have received the same updates hold the same state, however the network delayed, reordered or repeated the messages.

### G-Counter and PN-Counter

A **G-Counter** (grow-only) keeps one slot per replica. Each replica increases only its own slot; merging takes the maximum of each slot. A **PN-Counter** is two of them, one for increments and one for decrements.

```python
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
print(merged.value(), merged.slots, merged.merge(y).value())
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
print(stock_a.merge(stock_b).value())
# -1
```

The last line matters. A CRDT guarantees **convergence**, not your **business rules**. "Stock never below zero" needs coordination: a single leader, a transaction, or stock divided between replicas in advance.

## 6. Sets: the trouble with removing

A set that only grows merges by union, which is easy. Removal is the hard part: if replica A removed an item and replica B still has it, union brings it back.

- **2P-Set:** keep an "added" set and a "removed" set. An item is present if added and not removed. Removal is permanent.
- **OR-Set** (observed-remove): give every `add` a unique **tag**. `remove` deletes only the tags this replica **has seen**. An add that happened concurrently has a tag the remover never saw, so it survives: **add wins**.

```python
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
print(p.items())
# []

phone, laptop = ORSet(), ORSet()
phone.add("milk", "phone-1")
laptop = laptop.merge(phone)                              # the laptop now sees milk
laptop.remove("milk")                                     # removes tag phone-1 ...
phone.add("milk", "phone-2")                              # ... while the phone adds milk again
print(phone.merge(laptop).items(), laptop.merge(phone).items())
# ['milk'] ['milk']
```

The removed tags (**tombstones**) are what stop a removed item from returning. They take space, and can only be discarded safely once every replica has seen the removal.

## 7. Testing convergence with a hostile network

Claims about merge rules are easy to test: apply random operations, exchange states in random order with repeats, then sync everyone and compare. The same test run on a **naive** set (merge is union, remove just deletes) shows removed items coming back.

```python
import random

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
print("OR-Set runs that converged:", converged)
# OR-Set runs that converged: 1000

def resurrected(seed):
    reps = trial(seed, NaiveSet)
    a, b = reps[0], NaiveSet(reps[0].data)
    a.data = a.data - {"a"}                               # remove "a" on one replica...
    return "a" in a.merge(b).data                         # ...then meet a replica that still has it

print("naive set: 'a' can come back:", any(resurrected(s) for s in range(20)))
# naive set: 'a' can come back: True
```

A thousand random histories are evidence, not a proof. The proof is that each part of an OR-Set's state only grows under union, and union is commutative, associative and idempotent.

## 8. What changes in real systems

- Riak shipped CRDT data types; Redis offers CRDT-based active-active replication in its commercial product. Libraries such as Automerge and Yjs apply CRDT ideas to collaborative editing.
- Production OR-Sets compact their metadata (version vectors instead of keeping every tag).
- Instead of sending whole states, real systems often send **deltas** or **operations**. Operation-based CRDTs need the delivery layer to avoid duplicates and respect causal order.
- Cassandra resolves conflicts per column with last-write-wins timestamps, so clock synchronisation matters there. Its counters are a separate, special type.

## 9. Common mistakes

- Calling LWW "conflict resolution" without noticing that it silently discards data.
- Using wall-clock timestamps to order writes from different machines.
- Assuming a write that returned an error did not happen.
- Merging counters with `max` or `+` on totals.
- Deleting tombstones too early, so deleted data returns from a replica that was offline.
- Expecting a CRDT to enforce uniqueness, balances or stock limits.
- Testing replication only on one machine, where lag is nearly zero.

## 10. Two real-world examples

**Example 1: The comment that vanished** (an illustrative scenario). A user posts a comment, the page reloads from a lagging follower, and the comment is missing, so they post it again. The fix is read-your-writes: the response to the post returns a log position and the next read demands at least that position.

**Example 2: The note on two devices** (an illustrative scenario). A note app edits offline on a phone and a laptop and syncs with last-write-wins on the whole note. A laptop with a fast clock makes its old version win over newer phone edits. Merging at a finer grain (per paragraph, or a text CRDT) keeps both people's changes.

## 11. Practice

1. In section 2, write `read_from_any(token)` that returns the name of the first follower (in name order) that has applied at least `token` entries, or `"leader"`.
2. Extend `lww_merge` thinking: give two writes with equal timestamps from `eu` and `us`. Which wins, and why is that arbitrary but still necessary?
3. Show with a `GCounter` that merging the same state five times does not change the value.
4. An OR-Set replica removes an item it has never seen. What happens after merging with a replica that added it?
5. A flag can be switched on and off on two replicas. Design an "enable wins" flag using `ORSet`.
6. Two replicas each hold 5 tickets to sell out of 10. Why does this respect "never oversell" without coordination, and what does it cost?

<details>
<summary>Solutions</summary>

1. ```python
   def read_from_any(token):
       for name in sorted(followers):
           if followers[name] >= token:
               return name
       return "leader"
   print(read_from_any(2), read_from_any(3))
   # f1 leader
   ```
2. ```python
   print(lww_merge((7.0, "eu", "x"), (7.0, "us", "y")))
   # (7.0, 'us', 'y')
   ```
   `"us"` sorts after `"eu"`. The choice means nothing, but every replica must make the **same** choice or they never converge.
3. ```python
   c = merged
   for _ in range(5):
       c = c.merge(merged)
   print(c.value())
   # 15
   ```
4. ```python
   seen, unseen = ORSet(), ORSet()
   seen.add("eggs", "s-1")
   unseen.remove("eggs")
   print(seen.merge(unseen).items())
   # ['eggs']
   ```
   It had no tags to remove, so the remove did nothing. You can only remove what you have observed.
5. ```python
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

## 12. Check yourself

1. Name the three read anomalies caused by lag.
2. What does a client need to remember to get read-your-writes?
3. Why does single-leader replication avoid write conflicts?
4. How can last-write-wins discard the newer of two writes?
5. Why can a failed quorum write still be read later?
6. Which three properties must a CRDT merge have?
7. What does "add wins" mean in an OR-Set?
8. Name a rule that a CRDT cannot enforce alone.

<details>
<summary>Answers</summary>

1. Read-your-writes violations, non-monotonic reads and broken consistent prefix.
2. The log position (or version) of its latest write, and it must only read from replicas at least that new.
3. One node orders all writes for a key, so every replica applies them in the same order.
4. The older write can carry the larger timestamp when clocks are skewed.
5. It reached some replicas and was never rolled back; later reads or repair can spread it.
6. Commutative, associative and idempotent.
7. An add concurrent with a remove survives, because the remover never saw the new tag.
8. Any global limit, such as non-negative stock, a unique username or a spending cap.

</details>

[Back to Distributed Systems](../README.md)
