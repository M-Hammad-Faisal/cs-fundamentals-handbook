# Leases and the Paused Leader: Leader Election with an Expiry

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md), [consensus and Raft](../consensus/01-consensus-and-raft.md) (helpful), the [topic overview](README.md). **You will learn:** why a system needs exactly one leader and what **split-brain** is, how a **lease** elects a leader without a vote every time, how long a failover really takes, how to pick the **TTL and renewal interval**, what lease safety assumes about **clock drift**, and the **paused-leader hazard** that silently corrupts data. Every idea is simulated with a logical clock so the results repeat exactly.

## 1. In plain words

Many jobs must be done by **exactly one machine at a time**: run the nightly schedule, own a shard, write the master copy of a file, send the invoice emails. If two machines do the job at once you get duplicate invoices or two versions of the truth. The machine in charge is the **leader**.

Naming a leader is easy. The hard part is that machines crash, networks split, and nobody can tell a dead leader from a slow one. Two broad failure modes:

- **No leader:** the old leader died and nobody took over. The system is unavailable until someone does.
- **Two leaders:** two machines each believe they are in charge. This is **split-brain**, and it is usually worse than having no leader because both keep writing.

A **lease** is the standard cure for the first mode that tries to avoid the second. It is a note that says "you are the leader until time T, unless you renew it". If the leader dies it stops renewing, the note runs out by itself and someone else may take over. **Everyday analogy:** a library book on loan until the 20th. If the borrower vanishes the library lends it again on the 21st; nobody has to find out whether the borrower is dead or just busy.

The catch is the sleeping borrower. Someone who was ill, comes back on the 25th and, without checking the date, reads aloud to the new borrower. In a computer that is a garbage-collection pause or a frozen virtual machine, and it is the main subject of this lesson.

## 2. Split-brain: two leaders at once

Suppose three nodes `A`, `B`, `C` use the simple rule "the leader is the lowest-named node I can reach". While the network is whole, everyone agrees on `A`. Now a partition cuts `A` off from the others. Below, `reachable_from` says which nodes each node can currently talk to (including itself).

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
```

With the naive rule a partition produces **two leaders**: each side elects its own. Every node followed the rule correctly and the system is still wrong, because each side cannot know that the other side exists. The quorum rule fixes it with simple arithmetic: two groups cannot both hold more than half of the nodes, so **at most one side can have a leader**. The price is availability: if `A` is cut off, `A` stops leading even though it is perfectly healthy. This is the same trade as in [Raft](../consensus/01-consensus-and-raft.md): the minority side stops so the majority side can be trusted.

A lease alone does not need the quorum idea, but the **lease service** itself must be a single source of truth. That is why real systems keep leases in a small replicated store (etcd, ZooKeeper) that itself uses a majority: the leader is whoever the quorum-backed store says holds the lease.

## 3. A lease service, and how long a failover takes

The model below is deliberately small. Time is a **logical integer** so there is no real clock to wobble. `acquire` succeeds only if nobody holds a valid lease; `renew` extends your own lease if it has not already expired. Every new grant increases a **token**; renewals keep the same token. (The token matters from section 4 on.)

```python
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
print(lease.acquire("A", now=0, ttl=10))     # A becomes leader, valid until t=10
# 1
print(lease.acquire("B", now=5, ttl=10))     # B asks too early
# None
print(lease.renew("A", now=8, ttl=10))       # A renews: same token, now valid until t=18
# 1
print(lease.acquire("B", now=17, ttl=10))    # still A's
# None
print(lease.renew("A", now=18, ttl=10))      # A is late by one tick: the lease is gone
# None
print(lease.acquire("B", now=18, ttl=10))    # B takes over with a higher token
# 2
```

Now a **failover experiment**. Node `n0` is the leader and renews regularly. At some time after `t=100` it crashes. Two standby nodes keep trying to acquire the lease every 1 to 3 ticks. How long is there no leader? The answer must be at most the **TTL** plus the retry delay, because the dead leader's last lease has to run out first.

```python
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

print(f"{'TTL':>4} {'renew every':>11} {'mean gap':>9} {'worst gap':>10}")
#  TTL renew every  mean gap  worst gap
for ttl, renew in ((6, 2), (12, 4), (30, 10)):
    gaps = [failover_gap(s, ttl, renew) for s in range(300)]
    print(f"{ttl:>4} {renew:>11} {sum(gaps) / len(gaps):>9.1f} {max(gaps):>10}")
#    6           2       4.7          7
#   12           4       9.7         13
#   30          10      24.9         30
```

Read the table: the leaderless gap is **proportional to the TTL**. A 30-tick TTL leaves the cluster without a leader for about 25 ticks on average and as long as 30 in the worst case. The TTL is therefore both your **failover time** and your **safety window**, which is why picking it is a real design decision (section 5).

A leader that shuts down **gracefully** does not have to make everyone wait: it can **release** the lease so a standby takes over at once. Release helps planned restarts only; after a crash nobody releases anything, so the TTL still sets the worst case. (Practice question 4 adds `release`.)

## 4. The paused-leader hazard

A lease says "you were the leader as of the last time I looked". It does not stop a leader from acting later. Between "I checked my lease is valid" and "I write to storage" the process can **freeze for a long time**: a stop-the-world garbage-collection pause, a stalled virtual machine, a swapped-out process, a slow network write, a laptop lid shut. When it wakes, its lease has long expired and another leader is already working, but the code still thinks "I am the leader".

The scenario below is the whole hazard in six lines. The storage server can optionally be **fenced**: it remembers the highest token it has seen and rejects writes carrying a lower one. Fencing is the subject of the [next lesson](02-fencing-tokens-and-distributed-locks.md); here it shows what the fix looks like.

```python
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

Without fencing, the old leader's late write **overwrote the new leader's data**, silently, with no error anywhere. Nothing in the lease did anything wrong: it expired on schedule and was handed on correctly. The failure is that **the lease protects the right to be the leader, not the moment of the write**. Making the check more frequent does not fix it, because a pause can always land after the last check.

## 5. Choosing the TTL and the renewal interval

Two numbers: the **TTL** (how long a lease lasts) and the **renewal interval** (how often the leader extends it). The rule of thumb is to renew several times per TTL so that a few lost or delayed renewals are survivable.

If every renewal message is lost independently with probability `p` and the leader gets `J` attempts before the lease would expire, the leader wrongly loses the lease with probability about `p^J`. The experiment renews every 3 ticks with 10% loss over 100,000 renewal cycles. The TTLs are chosen as `J * 3 + 1` so there are exactly `J` attempts that arrive before expiry.

```python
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
print(f"{'TTL':>4} {'attempts':>9} {'predicted':>10} {'simulated':>10}")
#  TTL  attempts  predicted  simulated
for ttl in (3, 4, 7, 10, 13):
    attempts = math.ceil(ttl / interval) - 1
    print(f"{ttl:>4} {attempts:>9} {cycles * loss ** attempts:>10.0f} {lease_losses(ttl, interval, loss, cycles, 1):>10}")
#    3         0     100000     100000
#    4         1      10000       9974
#    7         2       1000       1015
#   10         3        100        103
#   13         4         10         14
```

With `TTL = interval` the leader has **no chance** to renew in time: every cycle loses the lease. One attempt loses 1 cycle in 10 (the loss rate itself). Each extra attempt divides the spurious failovers by 10: 1,000 then 100 then 10 per 100,000 cycles. A table to turn this into a decision, for a renewal interval `r`:

| TTL as a multiple of `r` | Renewals that can fail in a row | Typical use | Cost |
|---|---|---|---|
| about 1x | none | never | constant spurious failovers |
| about 2x | 0 or 1 | quiet, low-loss network | fast failover, little tolerance |
| about 3x | 1 or 2 | a starting point (rule of thumb) | balanced |
| 5x or more | 3 or more | lossy or busy networks, long GC pauses | slow failover: gap is up to the TTL |

A **spurious failover** is not free. The healthy leader steps down or is deposed, a new leader warms its caches, in-flight work is repeated. Equally, a longer TTL is not free: after a real crash nobody is in charge for up to a whole TTL. So choose from the requirements: the longest tolerable leaderless gap sets an **upper bound**, the network's loss and the longest realistic process pause set a **lower bound**. If they do not leave room, the design needs a faster detector or a leader that tolerates the gap, not an impossible TTL.

## 6. Clock-drift assumptions of leases

A lease is a **time-based** promise, so it depends on clocks. The holder and the lease service each measure the duration by their own clock. If the holder's clock runs slower than the service's, the holder believes the lease lasts longer than it does. For a duration `ttl` and a holder clock that runs slow by a fraction `d`, the holder stops at real time `ttl / (1 - d)`, which is later than the service's expiry by `ttl * d / (1 - d)`. That overlap is a window in which **both the old and the new leader think they hold the lease**.

```python
class DriftingClock:
    """A local clock whose rate differs from real time: rate 0.99 means 1 percent slow."""
    def __init__(self, rate):
        self.rate = rate

    def real_time_when_local_reaches(self, local_deadline):
        return local_deadline / self.rate

ttl = 10
print(f"{'holder is slow by':>17} {'real time it stops':>19} {'overlap with next leader':>25}")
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

Drift this small is rarely the real danger (a typical server clock is off by parts per million, not percent), but the table shows the principle: **a lease only works if the holder stops acting a little before the lease can expire for anyone else**. Real implementations (hedged: details differ per system) make the holder treat its lease as shorter than the TTL, count time from **before it sent the request** rather than when the reply arrived, and measure durations with a **monotonic clock** (one that never jumps backwards when an administrator or NTP adjusts the time of day). Comparing wall-clock timestamps from two machines is a common mistake.

These precautions handle **drift**. They do not handle a **pause** or a **clock jump**, because a frozen process cannot run its "stop early" code. That is exactly why the fencing token exists: it removes the dependence on the holder's clock altogether.

## 7. What changes in real systems

- **Where leases live:** etcd has leases with a TTL that keys can be attached to; ZooKeeper has sessions and ephemeral nodes that disappear when the session times out; Kubernetes controllers use Lease objects stored in etcd for leader election. In each case the lease table itself is replicated by consensus, so the lease service is not a single point of failure.
- **Renewal runs on a separate thread or timer** in many clients, which is itself a hazard: a process whose main thread is stuck can keep renewing while doing no work, or a whole-process pause stops both.
- **Graceful stepdown:** well-behaved leaders release on shutdown and stop work as soon as a renewal fails.
- **The token is the revision:** etcd's revision numbers and ZooKeeper's transaction ids increase with every change, so they can serve as fencing tokens (next lesson).

## 8. Common mistakes

- Treating the lease as proof that the holder may write *now*. It only says the holder was the leader when the lease was granted or last renewed.
- A TTL equal to (or barely above) the renewal interval, so ordinary jitter causes constant failovers.
- A very long TTL "to be safe": it makes every real crash cost a long outage and still does not stop a pause that is longer.
- Renewing from a background thread that keeps running when the real worker is stuck.
- Measuring lease time with wall-clock timestamps compared across machines.
- Electing a leader with a naive "lowest reachable node" rule and no quorum (split-brain on every partition).
- Letting the old leader keep serving reads after it lost the lease, with no way for clients to notice it is stale.

## 9. Two real-world examples

**Example 1: The scheduler that ran every job twice** (an illustrative scenario). A team ran a job scheduler on three machines with one leader chosen by a lease with a 30-second TTL, renewed every 10 seconds. During a long garbage-collection pause on the leader, renewals stopped; the lease expired and a second machine took over and started the day's jobs. The first machine woke up in the middle of dispatching and carried on, so jobs ran twice. Lengthening the TTL only made the outages after real crashes longer. The fix was to pass the lease's token to the job store, which rejected dispatches carrying an older token, so the old leader's late work simply failed.

**Example 2: A quiet network that was not** (an illustrative scenario). A service picked a 6-second TTL with a renewal every 5 seconds because it never saw a lost renewal in testing. In production a few percent of renewals were delayed under load, and the leader flapped several times a day, each time restarting an expensive warm-up. Moving to renewals every 2 seconds with the same TTL (three attempts per lease) made spurious failovers rare while keeping the worst-case failover at 6 seconds.

(Both are illustrative composites of well-known failure patterns, not accounts of one specific company.)

## 10. Practice

1. **Five nodes.** Nodes `A` to `E` use the lowest-reachable-name rule. A partition splits them into `{A, B}` and `{C, D, E}`. Using `leaders_naive` and `leaders_quorum`, list the leaders each rule produces. Is the answer different if the split is `{A, B, C}` and `{D, E}`?
2. **Choose a TTL.** Renewals are attempted every 3 ticks, each lost with probability 10%. You want fewer than 1 spurious lease loss per 1,000 cycles, and a worst-case failover gap of at most 15 ticks. Pick a TTL from `4, 7, 10, 13` and check it with the simulator.
3. **Drift margin.** A lease has `ttl = 30` and the holder's clock may run up to 2% slow. How long can the holder and a new leader overlap if the holder does nothing special? How many seconds must the holder shave off its local deadline so it stops by the expiry time?
4. **Graceful release.** Add a `release(who, now)` method to `LeaseService` that lets a holder give the lease up early. Show that after a release at `t=20` a standby acquires immediately, while without it the standby must wait until the lease has expired.
5. **Renewing too late.** A leader's renewal is delayed by a long pause and arrives at `t=12` for a lease that expired at `t=10`. Show what `renew` returns, and say what the leader must do next.
6. **How long a pause is dangerous?** With `ttl = 10`, `A` acquires at `t=0`, then pauses for `p` ticks and writes. `B` acquires as soon as the lease expires (at `t=10`) and writes at `t=12`. Find the shortest pause `p` for which `A`'s write lands after `B`'s and corrupts unfenced storage, and show that a fenced storage rejects it.

<details>
<summary>Solutions</summary>

1. Compute both rules for each split:

```python
split_ab = {n: ({"A", "B"} if n in "AB" else {"C", "D", "E"}) for n in "ABCDE"}
split_abc = {n: ({"A", "B", "C"} if n in "ABC" else {"D", "E"}) for n in "ABCDE"}
for label, view in (("{A,B} | {C,D,E}", split_ab), ("{A,B,C} | {D,E}", split_abc)):
    print(label, "naive:", leaders_naive(view), "quorum:", leaders_quorum(view, 5))
# {A,B} | {C,D,E} naive: ['A', 'C'] quorum: ['C']
# {A,B,C} | {D,E} naive: ['A', 'D'] quorum: ['A']
```

   The naive rule makes two leaders in both splits. The quorum rule needs at least 3 of 5 nodes, so only the larger side can lead: `C` in the first split and `A` in the second. In the first split, the group holding the lowest name (`A`) is the *minority*, so it correctly gives up leadership.

2. Fewer than 1 loss per 1,000 cycles means fewer than 100 per 100,000, and the gap must stay within 15:

```python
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

```python
d, ttl30 = 0.02, 30
print(round(ttl30 * d / (1 - d), 3), ttl30 * d)
# 0.612 0.6
```

   The overlap is about 0.612 s. If the holder stops at local time `ttl * (1 - d) = 29.4`, its slow clock reaches that at real time `29.4 / 0.98 = 30` exactly, so it stops no later than the expiry; add a margin on top for network delay.

4. Release clears the holder so the next `acquire` succeeds at once:

```python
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

```python
svc = LeaseService()
svc.acquire("A", 0, 10)
print(svc.renew("A", 12, 10))
# None
```

   `None` means "you no longer hold the lease". The leader must **stop acting as leader immediately** and go back to being a standby (re-acquire if it wants, which gives it a new token). Carrying on with the old token is exactly the paused-leader hazard.

6. Loop over pauses and compare write times:

```python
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

## 11. Check yourself

1. What is split-brain, and why is it usually worse than having no leader for a short time?
2. Why does a majority (quorum) rule guarantee at most one leader? What does it cost?
3. How does a lease let a cluster replace a dead leader without knowing whether the leader is really dead?
4. What sets the worst-case failover time of a lease-based election?
5. Why should the TTL be several renewal intervals, and what goes wrong when it is only one?
6. If the holder's clock is slower than the service's, what happens and how does a careful holder compensate?
7. Explain the paused-leader hazard. Why can a more frequent "am I still leader?" check not fix it?
8. Why must durations be measured with a monotonic clock, and why is comparing wall-clock times from two machines unsafe?

<details>
<summary>Answers</summary>

1. Two nodes both believe they are in charge and both act (write, dispatch jobs), so their work conflicts. A short period without a leader only delays work; split-brain can corrupt data in ways that are hard to undo.
2. Two disjoint groups cannot both contain more than half of the nodes, so at most one side can reach a quorum. The cost is availability: the minority side, even if healthy, cannot lead until the partition heals.
3. The leader must keep renewing. If it stops (crash, partition), the lease runs out by itself and a standby may acquire it. Nobody needs to prove the leader is dead; the clock does the work.
4. About the TTL: after the last successful renewal the old lease still has to run out, plus the standby's retry delay. A graceful release can shorten it, a crash cannot.
5. A lease should survive a few lost or late renewals. With a TTL of one interval, any jitter makes the lease expire before the renewal arrives, so the leader flaps. The chance of a spurious loss falls roughly by a factor of the loss rate for every extra attempt that fits inside the TTL.
6. The holder thinks the lease lasts longer than it does and keeps acting after the new leader has started, so the two overlap by about `ttl * d / (1 - d)`. A careful holder shortens its own deadline by the possible drift plus a margin, and counts from before it sent the request.
7. A leader checks its lease, then freezes (GC, VM stall) for longer than the TTL; a new leader takes over; the old one wakes and writes with its stale belief. More checks do not help because a pause can occur after any check and before the write; the protection must sit at the resource (a fencing token).
8. A monotonic clock only moves forward at a steady rate, whereas the time of day can be stepped by NTP or an administrator, making a duration negative or huge. Two machines' wall clocks disagree by an unknown, changing amount, so a timestamp from one is not a reliable deadline on the other.

</details>

[Back to Distributed Systems](../README.md)
