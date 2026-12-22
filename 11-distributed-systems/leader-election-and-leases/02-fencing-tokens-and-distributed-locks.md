# Fencing Tokens and Distributed Locks

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md), [consensus and Raft](../consensus/01-consensus-and-raft.md), the [topic overview](README.md). The [previous lesson](01-leases-and-the-paused-leader.md) introduces leases and the paused leader; this lesson is self-contained and repeats the small classes it needs. **You will learn:** how a **fencing token** checked **at the storage service** stops a stale leader from corrupting data (measured over 200 random schedules), why a lock with a TTL is **not safe on its own**, how **conditional writes** do the same job, what the **Redlock controversy** is about, how a **consensus-backed lock** (etcd or ZooKeeper style) provides tokens, and a checklist for a lock you can trust.

## 1. In plain words

A **lock** says "I am the only one allowed to do this until I let go". A **distributed lock** does that across machines. A machine can crash while holding the lock and never let go, so practical locks have a **TTL** (time to live): after that long the lock is freed automatically. That makes a distributed lock the same thing as a **lease**, with the same weakness: a holder that is **frozen** for longer than the TTL wakes up and still believes it owns the lock, while somebody else already does.

**Everyday analogy:** a cloakroom. You hand over your coat and get ticket number 41; the next person gets 42. If the attendant (the storage service) ever sees a coat being collected with ticket 41 after it already served ticket 42, it knows 41 is old and refuses. The ticket does the thinking; the person holding it does not have to be trusted to know that time has passed. That ticket is a **fencing token**: a number that **increases with every grant** of the lock and is checked by the **resource** being protected.

Two kinds of locking need different answers:

| Kind | Purpose | If two holders overlap | A TTL lock alone is |
|---|---|---|---|
| **Efficiency** | Do not run an expensive job twice | Wasted money, nothing breaks | Fine |
| **Correctness** | Never two writers on the same file, account or shard | Corrupt or lost data | **Not safe**: add a fencing token or conditional writes |

## 2. A fencing token checked at the storage service

The lease service below grants one lease at a time and gives each grant a larger token. The storage service can optionally be **fenced**: it remembers the highest token it has seen and rejects any write carrying a lower one. Time is a logical integer, so the run is exactly repeatable.

```python
import heapq, random

class LeaseService:
    """Grants one lease at a time. Every grant gets a larger token (a fencing token). Time is a logical integer."""
    def __init__(self):
        self.holder, self.expires, self.token = None, 0, 0

    def acquire(self, who, now, ttl):
        if self.holder is None or now >= self.expires:
            self.holder, self.expires, self.token = who, now + ttl, self.token + 1
            return self.token
        return None                                              # someone else still holds a valid lease

    def is_valid(self, who, now):
        return self.holder == who and now < self.expires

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

Without fencing the old leader overwrote the new leader's data: **silent corruption**. With fencing, the storage refuses token 1 after seeing token 2. The key point is **where the check happens**: at the resource. The paused process cannot be trusted to check anything, because any "am I still leader?" test it runs can be followed by another pause before its write reaches the storage. Only the storage sees every writer in order.

## 3. 200 random schedules: zero corruptions

One scenario proves little. The harness below runs 200 seeded schedules with three clients that repeatedly acquire the lease, sometimes **pause for a long time** (5% of grants, longer than the TTL), then write. It counts the runs in which a **stale write overwrote newer data**, and how many writes were applied or rejected.

```python
def random_run(seed, fencing, clients=3, ttl=10, end=300, heavy_tail=False):
    rng = random.Random(seed)
    lease, store = LeaseService(), Storage(fencing)
    events = [(rng.randint(0, 5), i, "acquire", None) for i in range(clients)]
    heapq.heapify(events)
    stale_overwrites, rejected, applied_tokens = 0, 0, []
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
                if rng.random() < 0.05:                            # rare long pause (GC, VM freeze)
                    pause = int(rng.expovariate(1 / 40)) if heavy_tail else rng.randint(12, 25)
                else:
                    pause = rng.randint(0, 3)
                heapq.heappush(events, (now + pause, cid, "write", token))
        else:
            if store.write(who, token, f"{who}@{now}"):
                if applied_tokens and token < max(applied_tokens):
                    stale_overwrites += 1                         # an old leader clobbered a newer leader's data
                applied_tokens.append(token)
            else:
                rejected += 1
            heapq.heappush(events, (now + rng.randint(1, 6), cid, "acquire", None))
    return stale_overwrites, rejected

for fencing in (False, True):
    results = [random_run(seed, fencing) for seed in range(200)]
    bad_runs = sum(stale > 0 for stale, _ in results)
    print(f"fencing={fencing!s:5}: runs with a stale overwrite: {bad_runs:>3} of 200 | "
          f"stale overwrites: {sum(s for s, _ in results):>3} | rejected writes: {sum(r for _, r in results):>3}")
# fencing=False: runs with a stale overwrite: 150 of 200 | stale overwrites: 270 | rejected writes:   0
# fencing=True : runs with a stale overwrite:   0 of 200 | stale overwrites:   0 | rejected writes: 270
```

Pauses longer than the lease occur in only 5% of the grants here, yet 150 of 200 runs were corrupted at least once, 270 stale overwrites in total. Fencing brings corruption to **zero**, and the 270 stale writes that previously went through are now exactly the 270 **rejected** ones: the same schedule, but the storage said no. Rejections are not an error to hide: a rejected writer should treat it as "I am no longer the leader" and stand down.

### Why not just lengthen the TTL?

A longer TTL shrinks the window but cannot close it, because some pause can always be longer than whatever you chose. The experiment below keeps the storage unfenced and gives pauses a long tail (`heavy_tail=True`: the same 5% of grants pause for an exponentially distributed time with mean 40 ticks) while the TTL grows.

```python
print(f"{'TTL':>4} {'runs corrupted (of 200)':>24}")
#  TTL  runs corrupted (of 200)
for ttl in (10, 20, 40, 80, 160):
    corrupted = sum(random_run(seed, False, ttl=ttl, heavy_tail=True)[0] > 0 for seed in range(200))
    print(f"{ttl:>4} {corrupted:>24}")
#   10                      125
#   20                       60
#   40                       14
#   80                        2
#  160                        0
```

The number falls steadily, but it falls only because rarer and rarer pauses exceed the TTL. In these runs the largest pauses happen to be shorter than 160 ticks, so the count reaches 0, yet a heavy tail means there is no finite TTL that is *guaranteed* to be long enough. Meanwhile each real crash now leaves the system without a lock holder for up to 160 ticks. Fencing costs one number per write and holds for any pause.

## 4. Why checking before writing does not help

A common instinct is "the leader should verify its lease right before it writes". The simulation below does that, exactly as an application would, and still corrupts the data, because the pause happens **after** the check.

```python
lease, store = LeaseService(), Storage(False)
token_a = lease.acquire("A", now=0, ttl=10)
print("t=9   A checks its lease before writing:", lease.is_valid("A", 9))
# t=9   A checks its lease before writing: True
# (A is frozen between the check and the write)
token_b = lease.acquire("B", now=10, ttl=10)                     # t=10  the lease expired, B is leader
store.write("B", token_b, "B's data")                            # t=12  B writes
print("t=15  A writes anyway, its check was already done")
# t=15  A writes anyway, its check was already done
store.write("A", token_a, "A's data")
print(store.value, store.history)
# A's data [('B', 2, 'applied'), ('A', 1, 'applied')]
```

There is always a gap between the last check and the effect. Shrinking the gap lowers the probability; only a check performed **by the resource at the moment of the write** closes it.

## 5. When storage cannot compare tokens: conditional writes

A fencing token needs a storage service that understands it. Many stores do not, but most offer a **conditional write** (also called compare-and-set or optimistic concurrency): "apply this write only if the record is still at version `v`". It protects the data the same way: a stale writer's version is out of date, so its write is refused.

```python
class VersionedStorage:
    def __init__(self):
        self.value, self.version = None, 0

    def read(self):
        return self.value, self.version

    def write(self, expected_version, value):
        if expected_version != self.version:
            return False                                         # someone else changed it since you read it
        self.value, self.version = value, self.version + 1
        return True

vs = VersionedStorage()
a_value, a_version = vs.read()                                   # A reads version 0 ... then freezes
b_value, b_version = vs.read()                                   # B reads version 0 too
print("B writes:", vs.write(b_version, "B's data"))
# B writes: True
print("A writes:", vs.write(a_version, "A's data"), "| stored:", vs.read())
# A writes: False | stored: ("B's data", 1)
```

Compare the two tools. A fencing token ties a write to the **lock grant** (it asks "was the writer still the leader at its latest grant?") and works across several records; a conditional write ties it to the **record's version** (it asks "did anything change since you read?") and works even with no lock at all. Real systems use both: compare-and-set on a version column in a SQL table, an `If-Match` ETag on an HTTP resource, a conditional put on a key-value store (hedged: exact names differ per product).

## 6. TTL locks and the Redlock controversy

A TTL lock in one Redis instance is simple and popular. Its weakness is availability and the paused holder, and for efficiency-only locks that is usually an acceptable trade. To tolerate the failure of that single instance, the Redis documentation describes **Redlock**: a client tries to take the lock on several independent instances (typically 5), counts it as held if it won a **majority** within a time budget, and treats the remaining validity time as the TTL minus the time spent acquiring (and a small allowance for clock drift).

Redlock has been the subject of a public disagreement, which is best described carefully:

- **The critique** (published by Martin Kleppmann around 2016): Redlock depends on **timing assumptions**: bounded network delay, bounded process pauses and clocks that do not jump. If those assumptions break, two clients can both believe they hold the lock. In addition the lock value is a random string, not an increasing number, so it **provides no fencing token** that a resource could check. His conclusion: for efficiency it is heavier than needed, for correctness it is not safe enough.
- **The reply** (by Redlock's author, Salvatore Sanfilippo): the algorithm explicitly assumes bounded drift and measures elapsed time during acquisition; clients can add their own checks; and the criticised failure scenarios assume conditions the algorithm does not claim to handle.
- **A neutral reading:** both sides largely agree on the facts and differ about **which guarantee a user needs**. If a rare overlap only wastes work, simpler designs often suffice. If an overlap corrupts data, the common advice is a consensus-backed store that issues fencing tokens and a resource that checks them.

The model below shows, in logical time, what one broken timing assumption does. Five independent nodes each hold a lock with a TTL measured by **their own clock**. Client `c1` wins three nodes (a majority). At `t=5` the clock of node `X` jumps forward 10 ticks (an operator sets the time, or a time daemon steps it). Client `c2` then wins `X`, `Y` and `Z`, also a majority. This is an illustration of the assumption, not a claim about any specific Redis release.

```python
class MiniNode:
    """One independent lock server. Its TTL is measured by its own, possibly jumping, clock."""
    def __init__(self, name):
        self.name, self.lock, self.offset = name, None, 0

    def local(self, now):
        return now + self.offset

    def set_if_free(self, owner, now, ttl):
        if self.lock is None or self.local(now) >= self.lock[1]:
            self.lock = (owner, self.local(now) + ttl)
            return True
        return False

def try_lock(chosen, owner, now, ttl, total=5):
    won = [n.name for n in chosen if n.set_if_free(owner, now, ttl)]
    return won, len(won) > total // 2

nodes = {name: MiniNode(name) for name in "VWXYZ"}
print("c1 at t=0:", try_lock([nodes[n] for n in "VWX"], "c1", 0, 10))
# c1 at t=0: (['V', 'W', 'X'], True)
nodes["X"].offset = 10                                           # t=5: node X's clock jumps forward by 10
print("c2 at t=5:", try_lock([nodes[n] for n in "XYZ"], "c2", 5, 10))
# c2 at t=5: (['X', 'Y', 'Z'], True)
```

Two clients hold a "majority" at once, and nothing in the lock values lets a resource tell which one is current. A **fencing token** would have broken the tie: the resource would remember the highest token and refuse the lower one. That is the heart of the disagreement: the assumption about clocks is reasonable in many deployments, but it cannot be checked at the resource.

## 7. Consensus-backed locks: etcd and ZooKeeper style

Instead of timing assumptions across independent servers, use **one replicated store that decides by majority vote and keeps one history** (see [Raft](../consensus/01-consensus-and-raft.md)). etcd and ZooKeeper work this way. Two properties matter:

1. Every change gets an **increasing revision number** that all nodes agree on (etcd's revision, ZooKeeper's `zxid`).
2. A lock is a key that is created only if it does not exist and is **attached to a lease or session**, so it disappears if the holder stops renewing.

The revision at which the lock key was created is then a natural **fencing token**: later grants always have higher revisions. The class below is a one-process stand-in for such a store (the replication is not modelled; the point is the interface).

```python
class ConsensusStore:
    """A stand-in for a replicated, linearizable store: one global revision counter, keys with a lease."""
    def __init__(self):
        self.revision, self.keys = 0, {}                         # key -> (owner, create_revision, expires_at)

    def _expire(self, now):
        for name in sorted(self.keys):
            if self.keys[name][2] <= now:
                del self.keys[name]
                self.revision += 1                               # expiry is a change like any other

    def put(self, name, value):
        self.revision += 1                                       # an unrelated write elsewhere in the store

    def lock(self, name, owner, now, ttl):
        self._expire(now)
        if name in self.keys:
            return None                                          # create-if-absent failed: the lock is held
        self.revision += 1
        self.keys[name] = (owner, self.revision, now + ttl)
        return self.revision                                     # the create revision is the fencing token

store_cs, storage = ConsensusStore(), Storage(fencing=True)
token_a = store_cs.lock("job", "A", now=0, ttl=10)
store_cs.put("config", 1)
store_cs.put("config", 2)
print("B at t=5 :", store_cs.lock("job", "B", now=5, ttl=10))
# B at t=5 : None
token_b = store_cs.lock("job", "B", now=11, ttl=10)
print("tokens   :", token_a, token_b)
# tokens   : 1 5
print("B writes :", storage.write("B", token_b, "B's data"))
# B writes : True
print("A writes :", storage.write("A", token_a, "A's data"), "| stored:", storage.value)
# A writes : False | stored: B's data
```

Notice that tokens do **not** go up by exactly one: other writes, and the lock's own expiry, consume revisions. Only the ordering matters. This does not remove the need for the resource to check the token; it supplies a token you can trust to be ordered. In practice real systems (hedged) add more: waiting clients watch the key and wake when it disappears instead of polling, ZooKeeper-style recipes queue contenders with sequential nodes to avoid a stampede, and the lock store itself is replicated across three or five machines so it is not a single point of failure. The cost is a majority round trip per acquire and the operational burden of running the store.

## 8. A checklist for a lock you can trust

| Question | A good answer |
|---|---|
| What happens if two holders overlap? | Wasted work only (efficiency lock) or damage (correctness lock): decide first |
| Does the lock grant carry an increasing token? | Yes, from a store with a single agreed order (revision, zxid, a counter in a transaction) |
| Who checks the token? | The resource itself, on every write |
| Can the resource not check tokens? | Use conditional writes or make the operation idempotent so a repeat is harmless |
| What is the TTL based on? | Failover target and renewal margin, not "long enough to be safe" |
| What does a holder do when renewal fails or a write is rejected? | Stop acting as leader at once and re-acquire |
| Where do clocks matter? | Only for liveness (TTL expiry). Safety must not depend on them |
| Is the lock store replicated? | Yes, by consensus, so the phone book is not a single point of failure |

## 9. Common mistakes

- Using a TTL lock (Redis `SET NX PX`, a database row with an expiry) to protect data and believing the TTL makes it safe.
- A fencing token that the **resource never checks**. A token nobody compares protects nothing.
- Tokens built from **wall-clock timestamps**: a new leader on a machine whose clock is behind gets a *lower* token than the old leader and is refused (practice question 3).
- "Checking the lease again right before the write" as the safety mechanism.
- Retrying a rejected write with a fresh read-modify-write but the **old token**, defeating the fence.
- Holding the lock across slow, unbounded work (network calls without timeouts), which makes pauses likely.
- Forgetting that the holder must stop when renewal fails: a background renewer that errors silently while the main thread keeps working.
- Releasing a lock you no longer own (a late `unlock` after the lock moved to someone else). Make release check the owner or token.

## 10. Two real-world examples

**Example 1: The report that was written twice** (an illustrative scenario). A batch system let one worker at a time build a daily report, guarded by a lock key with a 60-second TTL. A slow downstream call made one worker take 90 seconds; the lock expired, a second worker started the same report, and both uploaded files to the same name, the slower one last, leaving a report built from mixed data. The team first raised the TTL to 10 minutes, which delayed recovery after genuine crashes. The durable fix attached the lock's token to each upload and made the file store keep only the highest token's file; the late upload was rejected and the slow worker logged "superseded".

**Example 2: The counter that lost increments** (an illustrative scenario). Two instances of a service updated a balance record using read, add, write, with a "leader only" rule enforced by a lease. After a long pause the old leader's write replaced the new leader's recent updates. The service could not change its storage engine, so it moved to **conditional updates** keyed on a version column: each write said "set balance to X where version equals the version I read". A stale writer's update matched no row, so it re-read and retried, and the lease was left as a performance optimisation to avoid contention rather than the correctness mechanism.

(Both are illustrative composites of well-known failure patterns, not accounts of one specific company.)

## 11. Practice

1. **TTL 20.** Run `random_run` for 200 seeds with `ttl=20` and `fencing=False`, then `fencing=True`. How many runs corrupt data in each case? Explain the difference from `ttl=10`.
2. **Per-key fencing.** Write `KeyedStorage` that keeps a highest token per key, so a stale writer to key `x` is rejected but a valid write to key `y` is not affected. Demonstrate with tokens 1 and 2.
3. **Timestamps as tokens.** Use the grant's wall-clock timestamp as the token instead of a counter. Model a new leader, granted 11 ticks after the old one, whose machine clock is 15 ticks behind, and show that the legitimate leader is rejected.
4. **Conditional increment.** Two clients each add 1 to a counter using `VersionedStorage` with an interleaved read, read, write, write. Show that the second write is refused instead of silently overwriting the first, then write an `increment(vs)` helper that retries on failure and show that two increments end at 2.
5. **Owner-checked unlock.** Extend `ConsensusStore` with `unlock(name, owner, token)` that only removes the key if the caller still owns it with that token. Show that `A`, whose lease expired and was re-granted to `B`, cannot release `B`'s lock.
6. **Classify the lock.** For each use, say whether a TTL lock alone is acceptable, and what you would add if not: (a) one worker per day sends a "digest ready" email; (b) one process at a time moves a customer between two database shards; (c) a cache-warm job that is safe to run twice; (d) a cron-like scheduler that writes job assignments to a table.

<details>
<summary>Solutions</summary>

1. Longer TTL, fewer overlaps, but not zero for unfenced, and still zero for fenced:

```python
for fencing in (False, True):
    results = [random_run(seed, fencing, ttl=20) for seed in range(200)]
    print(fencing, sum(stale > 0 for stale, _ in results), sum(r for _, r in results))
# False 28 0
# True 0 31
```

   With `ttl=20` only the longest pauses (21 to 25 ticks) outlast the lease, so 28 runs are corrupted instead of 150, but not zero. With fencing the count is zero for any TTL; the TTL only changes how many writes get rejected (31 here instead of 270).

2. Keep the highest token in a dictionary:

```python
class KeyedStorage:
    def __init__(self):
        self.highest, self.values = {}, {}

    def write(self, key, token, value):
        if token < self.highest.get(key, 0):
            return False
        self.highest[key] = token
        self.values[key] = value
        return True

ks = KeyedStorage()
print(ks.write("x", 2, "new"), ks.write("x", 1, "stale"), ks.write("y", 1, "other"))
# True False True
print(sorted(ks.values.items()))
# [('x', 'new'), ('y', 'other')]
```

   The stale write to `x` is rejected, the unrelated write to `y` is accepted. (Per-key tokens are valid only if tokens still come from one increasing sequence per lock.)

3. The new leader's clock is behind, so its timestamp token is smaller:

```python
store3 = Storage(fencing=True)
token_old = 100                      # old leader granted at time 100 by its machine's clock
skew = 15                            # the new leader's machine runs 15 ticks behind
token_new = 100 + 11 - skew          # granted 11 ticks later (after expiry), but stamped by the slower clock
print(token_old, token_new)
# 100 96
print(store3.write("old", token_old, "old"), store3.write("new", token_new, "new"))
# True False
```

   The new, legitimate leader (token 96) is refused because the old leader's token (100) is higher, although the grant really happened 11 ticks later. Tokens must come from **one place that counts**, never from independent clocks.

4. A plain read, read, write, write loses one update; a retry loop does not:

```python
lost = VersionedStorage()
lost.value = 0
_, v1 = lost.read(); _, v2 = lost.read()
print(lost.write(v1, 1), lost.write(v2, 1), lost.read())   # second write refused: nothing silently lost
# True False (1, 1)

def increment(vs):
    while True:
        value, version = vs.read()
        if vs.write(version, value + 1):
            return

counter = VersionedStorage()
counter.value = 0
increment(counter); increment(counter)
print(counter.read())
# (2, 2)
```

   The second write carried a stale version, so it is refused instead of silently clobbering the first (the stored value stays 1). The retry helper simply reads again and writes again, so two increments end at 2.

5. Remove the key only when the stored owner and create revision match:

```python
class OwnedConsensusStore(ConsensusStore):
    def unlock(self, name, owner, token, now):
        self._expire(now)
        entry = self.keys.get(name)
        if entry and entry[0] == owner and entry[1] == token:
            del self.keys[name]
            self.revision += 1
            return True
        return False

oc = OwnedConsensusStore()
ta = oc.lock("job", "A", 0, 10)
tb = oc.lock("job", "B", 11, 10)
print("A releases late:", oc.unlock("job", "A", ta, 12))
# A releases late: False
print("B releases     :", oc.unlock("job", "B", tb, 13))
# B releases     : True
```

   `A`'s late release fails because the key now belongs to `B` with a different create revision; without the check, `A` would have deleted `B`'s lock.

6. (a) Efficiency: a duplicate email is annoying but harmless, so a TTL lock is fine (an idempotency key makes it even safer). (b) Correctness: a double move loses or duplicates customer data; use a consensus-backed lock with a fencing token or conditional writes on the shard map. (c) Efficiency: safe to run twice, a TTL lock only saves work. (d) Correctness: two schedulers writing assignments can double-dispatch jobs; use a token or version check at the table.

</details>

## 12. Check yourself

1. Why is a distributed lock with a TTL the same thing as a lease, and what hazard does it inherit?
2. What is a fencing token, and why must the check happen at the resource?
3. In the 200-schedule experiment, what changed when fencing was turned on, and what happened to the stale writes?
4. Why does a longer TTL not remove the need for fencing?
5. How does a conditional write (compare-and-set) protect data, and how does it differ from a fencing token?
6. What are the two main positions in the Redlock disagreement, and what do they differ about?
7. Why is a consensus-backed lock a better source of fencing tokens than several independent servers with clocks?
8. List three items from the safe-lock checklist and the failure each prevents.

<details>
<summary>Answers</summary>

1. A TTL frees the lock if the holder dies, which is exactly what a lease's expiry does. The inherited hazard is that the holder can be paused beyond the TTL and then act on a lock it no longer owns.
2. A number that increases with each grant of the lock. The resource remembers the highest it has seen and rejects lower ones. The holder cannot be trusted to check, because it may be frozen or stale; only the resource sees all writers in order.
3. Without fencing, 150 of 200 runs had a stale write overwrite newer data (270 stale overwrites in total). With fencing the count was 0, and those same 270 writes were rejected instead of applied.
4. A longer TTL only makes overlaps rarer, never impossible, because a pause can exceed any chosen TTL. It also makes recovery after a real crash slower.
5. The writer says "apply only if the record is still at version v"; a stale writer's version is out of date so the write is refused. A fencing token is tied to the lock grant and checked per resource; a conditional write is tied to the record's version and needs no lock.
6. The critique says Redlock relies on timing assumptions (bounded delay, pauses, clock behaviour) and offers no fencing token, so it is not safe for correctness. The reply says the assumptions are stated and reasonable and the criticised cases lie outside what the algorithm claims. They differ mostly about which guarantee users need: efficiency or correctness.
7. The store keeps one history with an agreed, increasing revision, so a token from a later grant is always higher. Independent servers with their own clocks can disagree about expiry and give no ordering between holders.
8. For example: "Who checks the token? The resource" (stops a stale leader writing); "TTL based on failover target, not on safety" (avoids huge outages from oversized TTLs); "holder stops when renewal fails" (avoids acting after losing the lease); "lock store replicated" (avoids a single point of failure).

</details>

[Back to Distributed Systems](../README.md)
