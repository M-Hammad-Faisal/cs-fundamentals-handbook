# Leader Election, Leases and Fencing: Exercises

These problems go with the [Leader Election, Leases and Fencing lesson](README.md). Try each one before opening its solution.

## Problems

### Leases and the Paused Leader

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random, math

def leaders_naive(reachable_from):
    """Each node leads if it is the lowest-named node it can reach."""
    return sorted(n for n, seen in reachable_from.items() if min(seen) == n)

def leaders_quorum(reachable_from, total):
    """Same rule, but a node may lead only if it can reach a MAJORITY of all nodes."""
    return sorted(n for n, seen in reachable_from.items() if min(seen) == n and len(seen) > total // 2)

connected = {n: {"A", "B", "C"} for n in "ABC"}
a_cut_off = {"A": {"A"}, "B": {"B", "C"}, "C": {"B", "C"}}
c_cut_off = {"A": {"A", "B"}, "B": {"A", "B"}, "C": {"C"}}
for label, view in (("connected", connected), ("A cut off", a_cut_off), ("C cut off", c_cut_off)):
    print(f"{label:10} naive: {leaders_naive(view)}  quorum: {leaders_quorum(view, 3)}")
# connected  naive: ['A']  quorum: ['A']
# A cut off  naive: ['A', 'B']  quorum: ['B']
# C cut off  naive: ['A', 'C']  quorum: ['A']

class LeaseService:
    """Grants one lease at a time. Every NEW grant gets a larger token. Time is a logical integer."""
    def __init__(self):
        self.holder, self.expires, self.token = None, 0, 0

    def acquire(self, who, now, ttl):
        if self.holder is None or now >= self.expires:
            self.holder, self.expires, self.token = who, now + ttl, self.token + 1
            return self.token
        return None                                              # someone else still holds a valid lease

    def renew(self, who, now, ttl):
        if self.holder == who and now < self.expires:            # too late once the lease has expired
            self.expires = now + ttl
            return self.token
        return None

lease = LeaseService()
# 1
# None
# 1
# None
# None
# 2

def failover_gap(seed, ttl, renew_every, retry_max=3):
    """Ticks between n0 crashing and a standby holding the lease."""
    rng = random.Random(seed)
    lease = LeaseService()
    lease.acquire("n0", 0, ttl)
    crash_at = 100 + rng.randint(0, ttl)                         # crash at a random point in the renewal cycle
    next_try = {c: rng.randint(1, retry_max) for c in ("n1", "n2")}
    now = 0
    while True:
        now += 1
        if now < crash_at and now % renew_every == 0:
            lease.renew("n0", now, ttl)
        for c in ("n1", "n2"):
            if now >= next_try[c]:
                if lease.acquire(c, now, ttl):
                    return now - crash_at
                next_try[c] = now + rng.randint(1, retry_max)

#  TTL renew every  mean gap  worst gap
for ttl, renew in ((6, 2), (12, 4), (30, 10)):
    gaps = [failover_gap(s, ttl, renew) for s in range(300)]
    print(f"{ttl:>4} {renew:>11} {sum(gaps) / len(gaps):>9.1f} {max(gaps):>10}")
#    6           2       4.7          7
#   12           4       9.7         13
#   30          10      24.9         30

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

def lease_losses(ttl, interval, loss, cycles, seed):
    """Count cycles where every renewal attempt before expiry was lost, so the leader lost its lease while healthy."""
    rng = random.Random(seed)
    lost = 0
    for _ in range(cycles):
        t, ok = interval, False
        while t < ttl:                                           # attempts that arrive before the lease runs out
            if rng.random() >= loss:
                ok = True
                break
            t += interval
        lost += not ok
    return lost

interval, loss, cycles = 3, 0.10, 100000
#  TTL  attempts  predicted  simulated
for ttl in (3, 4, 7, 10, 13):
    attempts = math.ceil(ttl / interval) - 1
    print(f"{ttl:>4} {attempts:>9} {cycles * loss ** attempts:>10.0f} {lease_losses(ttl, interval, loss, cycles, 1):>10}")
#    3         0     100000     100000
#    4         1      10000       9974
#    7         2       1000       1015
#   10         3        100        103
#   13         4         10         14

class DriftingClock:
    """A local clock whose rate differs from real time: rate 0.99 means 1 percent slow."""
    def __init__(self, rate):
        self.rate = rate

    def real_time_when_local_reaches(self, local_deadline):
        return local_deadline / self.rate

ttl = 10
# holder is slow by  real time it stops  overlap with next leader
for drift in (0.0001, 0.001, 0.01, 0.05):
    stops = DriftingClock(1 - drift).real_time_when_local_reaches(ttl)
    print(f"{drift:>17.4f} {stops:>19.4f} {stops - ttl:>22.4f} s")
#            0.0001             10.0010                 0.0010 s
#            0.0010             10.0100                 0.0100 s
#            0.0100             10.1010                 0.1010 s
#            0.0500             10.5263                 0.5263 s

margin = 0.5
for drift in (0.001, 0.01, 0.05):
    cautious_deadline = ttl * (1 - drift) - margin               # shave the possible drift, plus a fixed margin
    stops = DriftingClock(1 - drift).real_time_when_local_reaches(cautious_deadline)
    print(f"drift {drift}: a cautious holder stops at real time {stops:.3f}, which is {ttl - stops:.3f} s early")
# drift 0.001: a cautious holder stops at real time 9.499, which is 0.501 s early
# drift 0.01: a cautious holder stops at real time 9.495, which is 0.505 s early
# drift 0.05: a cautious holder stops at real time 9.474, which is 0.526 s early
```

</details>

1. **Five nodes.** Nodes `A` to `E` use the lowest-reachable-name rule. A partition splits them into `{A, B}` and `{C, D, E}`. Using `leaders_naive` and `leaders_quorum`, list the leaders each rule produces. Is the answer different if the split is `{A, B, C}` and `{D, E}`?
2. **Choose a TTL.** Renewals are attempted every 3 ticks, each lost with probability 10%. You want fewer than 1 spurious lease loss per 1,000 cycles, and a worst-case failover gap of at most 15 ticks. Pick a TTL from `4, 7, 10, 13` and check it with the simulator.
3. **Drift margin.** A lease has `ttl = 30` and the holder's clock may run up to 2% slow. How long can the holder and a new leader overlap if the holder does nothing special? How many seconds must the holder shave off its local deadline so it stops by the expiry time?
4. **Graceful release.** Add a `release(who, now)` method to `LeaseService` that lets a holder give the lease up early. Show that after a release at `t=20` a standby acquires immediately, while without it the standby must wait until the lease has expired.
5. **Renewing too late.** A leader's renewal is delayed by a long pause and arrives at `t=12` for a lease that expired at `t=10`. Show what `renew` returns, and say what the leader must do next.
6. **How long a pause is dangerous?** With `ttl = 10`, `A` acquires at `t=0`, then pauses for `p` ticks and writes. `B` acquires as soon as the lease expires (at `t=10`) and writes at `t=12`. Find the shortest pause `p` for which `A`'s write lands after `B`'s and corrupts unfenced storage, and show that a fenced storage rejects it.

<details>
<summary>Solutions</summary>

1. Compute both rules for each split:

```python no-run
split_ab = {n: ({"A", "B"} if n in "AB" else {"C", "D", "E"}) for n in "ABCDE"}
split_abc = {n: ({"A", "B", "C"} if n in "ABC" else {"D", "E"}) for n in "ABCDE"}
for label, view in (("{A,B} | {C,D,E}", split_ab), ("{A,B,C} | {D,E}", split_abc)):
    print(label, "naive:", leaders_naive(view), "quorum:", leaders_quorum(view, 5))
# {A,B} | {C,D,E} naive: ['A', 'C'] quorum: ['C']
# {A,B,C} | {D,E} naive: ['A', 'D'] quorum: ['A']
```

   The naive rule makes two leaders in both splits. The quorum rule needs at least 3 of 5 nodes, so only the larger side can lead: `C` in the first split and `A` in the second. In the first split, the group holding the lowest name (`A`) is the *minority*, so it correctly gives up leadership.

2. Fewer than 1 loss per 1,000 cycles means fewer than 100 per 100,000, and the gap must stay within 15:

```python no-run
for ttl in (7, 10, 13):
    attempts = math.ceil(ttl / 3) - 1
    gaps = [failover_gap(s, ttl, 3) for s in range(300)]
    print(ttl, attempts, lease_losses(ttl, 3, 0.10, 100000, 1), max(gaps))
# 7 2 1015 8
# 10 3 103 11
# 13 4 14 14
```

   TTL 7 (two attempts) loses about 1 cycle in 100 and fails the requirement. TTL 10 sits right on the boundary (about 100 in 100,000), so it is too risky. TTL 13 (four attempts) loses about 10 to 15 per 100,000 and its worst gap is 14, inside the budget of 15. If the budget were 12, no TTL in the list would work and the right move would be to renew more often (a shorter interval) rather than lengthen the TTL.

3. Overlap is `ttl * d / (1 - d)`, and the holder must shave `ttl * d`:

```python no-run
d, ttl30 = 0.02, 30
print(round(ttl30 * d / (1 - d), 3), ttl30 * d)
# 0.612 0.6
```

   The overlap is about 0.612 s. If the holder stops at local time `ttl * (1 - d) = 29.4`, its slow clock reaches that at real time `29.4 / 0.98 = 30` exactly, so it stops no later than the expiry; add a margin on top for network delay.

4. Release clears the holder so the next `acquire` succeeds at once:

```python no-run
class ReleasingLease(LeaseService):
    def release(self, who, now):
        if self.holder == who and now < self.expires:
            self.expires = now

for graceful in (False, True):
    svc = ReleasingLease()
    svc.acquire("A", 0, 30)
    if graceful:
        svc.release("A", 20)
    print("graceful" if graceful else "crash", "-> standby acquires at t=20:", svc.acquire("B", 20, 30))
# crash -> standby acquires at t=20: None
# graceful -> standby acquires at t=20: 2
```

   After a crash (no release) the standby gets `None` and must wait until `t=30`. The token still increases when `B` acquires, so fencing keeps working.

5. The lease expired at `t=10`, so the late renewal is refused:

```python no-run
svc = LeaseService()
svc.acquire("A", 0, 10)
print(svc.renew("A", 12, 10))
# None
```

   `None` means "you no longer hold the lease". The leader must **stop acting as leader immediately** and go back to being a standby (re-acquire if it wants, which gives it a new token). Carrying on with the old token is exactly the paused-leader hazard.

6. Loop over pauses and compare write times:

```python no-run
for pause in range(0, 20):
    unfenced, fenced = Storage(False), Storage(True)
    svc = LeaseService()
    ta = svc.acquire("A", 0, 10)
    tb = svc.acquire("B", 10, 10)
    events = sorted([(12, "B", tb), (pause, "A", ta)])
    for when, who, token in events:
        unfenced.write(who, token, who)
        fenced.write(who, token, who)
    if unfenced.value == "A" and fenced.value == "B":
        print("first corrupting pause:", pause, "| fenced history:", fenced.history)
        break
# first corrupting pause: 13 | fenced history: [('B', 2, 'applied'), ('A', 1, 'REJECTED')]
```

   `A`'s write lands after `B`'s only when it happens at `t=12` or later (ties sort by name, so `A` goes first at exactly 12; the first pause that makes it second is 13). The fenced storage applies `B` (token 2) and then rejects `A` (token 1).

</details>

### Fencing Tokens and Distributed Locks

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

#  TTL  runs corrupted (of 200)
for ttl in (10, 20, 40, 80, 160):
    corrupted = sum(random_run(seed, False, ttl=ttl, heavy_tail=True)[0] > 0 for seed in range(200))
    print(f"{ttl:>4} {corrupted:>24}")
#   10                      125
#   20                       60
#   40                       14
#   80                        2
#  160                        0

lease, store = LeaseService(), Storage(False)
token_a = lease.acquire("A", now=0, ttl=10)
# t=9   A checks its lease before writing: True
# (A is frozen between the check and the write)
token_b = lease.acquire("B", now=10, ttl=10)                     # t=10  the lease expired, B is leader
store.write("B", token_b, "B's data")                            # t=12  B writes
# t=15  A writes anyway, its check was already done
store.write("A", token_a, "A's data")
# A's data [('B', 2, 'applied'), ('A', 1, 'applied')]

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
# B writes: True
# A writes: False | stored: ("B's data", 1)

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
# c1 at t=0: (['V', 'W', 'X'], True)
nodes["X"].offset = 10                                           # t=5: node X's clock jumps forward by 10
# c2 at t=5: (['X', 'Y', 'Z'], True)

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
# B at t=5 : None
token_b = store_cs.lock("job", "B", now=11, ttl=10)
# tokens   : 1 5
# B writes : True
# A writes : False | stored: B's data
```

</details>

1. **TTL 20.** Run `random_run` for 200 seeds with `ttl=20` and `fencing=False`, then `fencing=True`. How many runs corrupt data in each case? Explain the difference from `ttl=10`.
2. **Per-key fencing.** Write `KeyedStorage` that keeps a highest token per key, so a stale writer to key `x` is rejected but a valid write to key `y` is not affected. Demonstrate with tokens 1 and 2.
3. **Timestamps as tokens.** Use the grant's wall-clock timestamp as the token instead of a counter. Model a new leader, granted 11 ticks after the old one, whose machine clock is 15 ticks behind, and show that the legitimate leader is rejected.
4. **Conditional increment.** Two clients each add 1 to a counter using `VersionedStorage` with an interleaved read, read, write, write. Show that the second write is refused instead of silently overwriting the first, then write an `increment(vs)` helper that retries on failure and show that two increments end at 2.
5. **Owner-checked unlock.** Extend `ConsensusStore` with `unlock(name, owner, token)` that only removes the key if the caller still owns it with that token. Show that `A`, whose lease expired and was re-granted to `B`, cannot release `B`'s lock.
6. **Classify the lock.** For each use, say whether a TTL lock alone is acceptable, and what you would add if not: (a) one worker per day sends a "digest ready" email; (b) one process at a time moves a customer between two database shards; (c) a cache-warm job that is safe to run twice; (d) a cron-like scheduler that writes job assignments to a table.

<details>
<summary>Solutions</summary>

1. Longer TTL, fewer overlaps, but not zero for unfenced, and still zero for fenced:

```python no-run
for fencing in (False, True):
    results = [random_run(seed, fencing, ttl=20) for seed in range(200)]
    print(fencing, sum(stale > 0 for stale, _ in results), sum(r for _, r in results))
# False 28 0
# True 0 31
```

   With `ttl=20` only the longest pauses (21 to 25 ticks) outlast the lease, so 28 runs are corrupted instead of 150, but not zero. With fencing the count is zero for any TTL; the TTL only changes how many writes get rejected (31 here instead of 270).

2. Keep the highest token in a dictionary:

```python no-run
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

```python no-run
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

```python no-run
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

```python no-run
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

### Classic Election Algorithms

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random, math

def bully(ids, alive, starter):
    """Run a bully election. Returns (leader, messages). Each node starts at most one election of its own."""
    messages, started, pending = 0, set(), [starter]
    while pending:
        i = pending.pop(0)
        if i in started:
            continue
        started.add(i)
        higher = [j for j in ids if j > i]
        messages += len(higher)                                   # ELECTION to every higher id, dead or alive
        answering = [j for j in higher if j in alive]
        messages += len(answering)                                # an OK from each live higher node
        pending.extend(answering)                                 # they take over the election
    leader = max(alive)
    messages += len(alive) - 1                                    # COORDINATOR to every other live node
    return leader, messages

ids = list(range(1, 9))
everyone = set(ids)
# leader 8 died, node 1 notices: (7, 55)
# leader 8 died, node 7 notices: (7, 7)
# nodes 7 and 8 died, node 6 notices: (6, 7)

#   n  messages (worst start)  n^2 - 1
for n in (4, 8, 16, 32):
    members = list(range(1, n + 1))
    leader, messages = bully(members, set(members), 1)
    print(f"{n:>3} {messages:>23} {n * n - 1:>8}")
#   4                      15       15
#   8                      63       63
#  16                     255      255
#  32                    1023     1023

def chang_roberts(ring):
    """ring = list of unique ids in clockwise order. Every node starts an election. Returns (leader, messages)."""
    n, messages = len(ring), 0
    for start in range(n):
        carried, pos = ring[start], start
        while True:
            pos = (pos + 1) % n
            messages += 1                                         # one hop
            if ring[pos] > carried:
                break                                             # a bigger node swallows it
            if ring[pos] == carried:
                break                                             # went all the way round: this id wins
    return max(ring), messages + n                                # plus the announcement lap

ascending = list(range(1, 9))                                     # each id is stopped by its next neighbour
descending = list(range(8, 0, -1))                                # each id travels far before meeting a bigger one
# ascending ring : (8, 23)
# descending ring: (8, 44)

def harmonic(n):
    return sum(1 / k for k in range(1, n + 1))

#   n  best 3n-1  worst  random (mean of 200)  n(H_n+1)
for n in (8, 16, 32, 64):
    rng = random.Random(n)
    totals = []
    for _ in range(200):
        ring = list(range(n))
        rng.shuffle(ring)
        totals.append(chang_roberts(ring)[1])
    print(f"{n:>3} {chang_roberts(list(range(n)))[1]:>10} {chang_roberts(list(range(n, 0, -1)))[1]:>6} "
          f"{sum(totals) / 200:>21.1f} {n * (harmonic(n) + 1):>9.1f}")
#   8         23     44                  29.7      29.7
#  16         47    152                  69.8      70.1
#  32         95    560                 161.8     161.9
#  64        191   2144                 370.7     367.6

def elect_per_group(groups, total, require_quorum):
    """Each group of mutually reachable nodes runs its own bully election (highest id wins)."""
    leaders = []
    for group in groups:
        if require_quorum and len(group) <= total // 2:
            continue                                              # a minority side refuses to elect anyone
        leaders.append(max(group))
    return sorted(leaders)

side_a, side_b = {1, 2}, {3, 4, 5}
# no partition       : [5]
# partition, bully   : [2, 5]
# partition, quorum  : [5]

def leader_changes(sticky, up_probability, ticks=1000, seed=3):
    rng = random.Random(seed)
    leader, changes = 5, 0
    for _ in range(ticks):
        alive = {1, 2, 3, 4} | ({5} if rng.random() < up_probability else set())
        if sticky:
            if leader not in alive:
                leader, changes = max(alive), changes + 1         # only elect when the leader is gone
        else:
            winner = max(alive)                                    # bully: the highest alive id always leads
            if winner != leader:
                leader, changes = winner, changes + 1
    return changes

# node 5 is up  bully changes  sticky changes
for p in (0.95, 0.8, 0.5):
    print(f"{p:>12.2f} {leader_changes(False, p):>14} {leader_changes(True, p):>15}")
#         0.95             94               1
#         0.80            310               1
#         0.50            498               1
```

</details>

1. **Count the messages.** With ids 1 to 6 and node 6 dead, how many messages does the bully algorithm use if node 2 starts? If node 5 starts? Check with `bully`.
2. **Verify the formula.** Check by code that the worst-case bully cost equals `n^2 - 1` for `n = 2` to `12`.
3. **Trace a ring.** For the ring `[3, 1, 4, 2, 5]` list the number of hops each starting node's id travels, and the total from `chang_roberts`.
4. **Majority of what?** In a 7-node cluster a partition leaves groups of 3 and 4. Which side may elect a leader under a majority rule? What happens with groups of 3, 3 and 1?
5. **Sticky with a twist.** Modify `leader_changes` so the sticky rule also switches back when the recovered node 5 has been up for 10 consecutive ticks (a "stability period"). Compare the changes with `p = 0.8`.
6. **Fence the bully.** Before the partition of section 4, leader 2 held token 1. Afterwards only side B can reach the token source, so the new leader 5 gets token 2. Leader 5 writes first, then the cut-off leader 2 writes with its old token. Show that only leader 5's write is accepted.

<details>
<summary>Solutions</summary>

1. Compute directly:

```python no-run
ids6 = list(range(1, 7))
print(bully(ids6, set(ids6) - {6}, 2))
# (5, 20)
print(bully(ids6, set(ids6) - {6}, 5))
# (5, 5)
```

   From node 2 the election cascades through 3, 4 and 5 and costs 20 messages; from node 5 only node 6 (dead) is above it, so the cost is one `ELECTION` plus four announcements, 5 messages.

2. Loop and compare:

```python no-run
for n in range(2, 13):
    members = list(range(1, n + 1))
    assert bully(members, set(members), 1)[1] == n * n - 1
print("formula holds for n = 2 to 12")
# formula holds for n = 2 to 12
```

3. Each id travels until it meets a larger one:

```python no-run
ring5 = [3, 1, 4, 2, 5]
for start in range(5):
    carried, pos, hops = ring5[start], start, 0
    while True:
        pos = (pos + 1) % 5
        hops += 1
        if ring5[pos] >= carried:
            break
    print(f"id {ring5[start]} travels {hops} hop(s)")
# id 3 travels 2 hop(s)
# id 1 travels 1 hop(s)
# id 4 travels 2 hop(s)
# id 2 travels 1 hop(s)
# id 5 travels 5 hop(s)
print(chang_roberts(ring5))
# (5, 16)
```

   The ids travel 2 + 1 + 2 + 1 + 5 = 11 hops in total, and the announcement lap of 5 brings it to 16. Only the largest id (5) goes all the way round.

4. With 7 nodes a majority is 4, so the group of 4 may elect and the group of 3 may not. With groups 3, 3 and 1 **nobody** has a majority, so no leader is elected until the partition heals: the system chooses safety over availability.

5. Track consecutive up-time of node 5 and only let it preempt after 10 ticks:

```python no-run
def leader_changes_stable(up_probability, stability=10, ticks=1000, seed=3):
    rng = random.Random(seed)
    leader, changes, up_run = 5, 0, 0
    for _ in range(ticks):
        five_up = rng.random() < up_probability
        up_run = up_run + 1 if five_up else 0
        alive = {1, 2, 3, 4} | ({5} if five_up else set())
        if leader not in alive:
            leader, changes = max(alive), changes + 1
        elif leader != 5 and five_up and up_run >= stability:
            leader, changes = 5, changes + 1
    return changes

print(leader_changes(False, 0.8), leader_changes(True, 0.8), leader_changes_stable(0.8))
# 310 1 53
```

   With a stability period a recovered node preempts only after it has proved itself for 10 ticks. At `p = 0.8` an uninterrupted run of 10 is rare, so the changes stay far below the bully's.

6. A lease service reachable only from side B gives a token to B's leader; A's leader cannot obtain one and falls back to a stale or zero token:

```python no-run
class TokenSource:
    def __init__(self):
        self.token = 0

    def next(self):
        self.token += 1
        return self.token

class FencedStore:
    def __init__(self):
        self.highest, self.value = 0, None

    def write(self, who, token, value):
        if token < self.highest:
            return False
        self.highest, self.value = token, value
        return True

source, fenced = TokenSource(), FencedStore()
old_token = source.next()                       # leader 2 held the role before the partition (token 1)
new_token = source.next()                       # after the split only side B can reach the source: leader 5 gets token 2
print("leader 5 writes:", fenced.write("5", new_token, "from side B"))
# leader 5 writes: True
print("leader 2 writes:", fenced.write("2", old_token, "from side A"), "| stored:", fenced.value)
# leader 2 writes: False | stored: from side B
```

   Leader 2 only has the older token, so the storage refuses its write even though it still believes it is the leader.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Leases and the Paused Leader](01-leases-and-the-paused-leader.md) · [Fencing Tokens and Distributed Locks](02-fencing-tokens-and-distributed-locks.md) · [Classic Election Algorithms](03-bully-and-ring-election.md)
