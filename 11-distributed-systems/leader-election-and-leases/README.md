# Leader Election, Leases and Fencing

Many jobs in a distributed system must be done by exactly one machine at a time. This topic covers how a cluster picks that machine (**leader election**), how it hands the job on when the machine dies (**leases**) and how it stops a machine that has lost the job from doing damage (**fencing tokens**).

## Detailed lessons

- [Leases and the paused leader](01-leases-and-the-paused-leader.md): split-brain, a lease service, failover time, TTL and renewal margins, clock drift, and the paused-leader hazard
- [Fencing tokens and distributed locks](02-fencing-tokens-and-distributed-locks.md): tokens checked at the storage, 200 random schedules, conditional writes, the Redlock controversy, consensus-backed locks and a safe-lock checklist
- [Bully and ring election](03-bully-and-ring-election.md): the classic election algorithms, their message costs, and why they fail under partitions and flapping

The rest of this page is the concept overview and quick reference.

## 1. Why a single leader at all

Some work cannot be shared: writing the master copy of a record, dispatching a scheduled job, assigning shards to workers. If two machines do it at the same time the results conflict (duplicate invoices, two versions of a file, a shard owned twice). The simplest protection is to **let exactly one machine do it**, the **leader**, and have the others wait as **standbys**.

That moves the problem rather than removing it. Now the cluster must answer three questions:

1. **Who is the leader now?** (election)
2. **What happens when the leader dies or is cut off?** (failover)
3. **How do we stop a leader that was replaced from carrying on regardless?** (fencing)

**Everyday analogy:** a shop with one till operator at a time. A shift ends on the hour (the lease). The next operator takes over only when the previous one hands over the key or the hour is up. And the till itself refuses to open for a key from the old shift (the fencing token).

## 2. Election, lease and lock: three names, one family

| Term | Meaning | Ends when |
|---|---|---|
| **Election** | A process that picks one node from a group | A leader is chosen |
| **Lease** | A time-limited right to be the leader or hold a resource, renewed by the holder | The holder stops renewing, or releases |
| **Lock with a TTL** | A lease protecting a resource | The same as a lease |
| **Fencing token** | An increasing number issued with every lease grant, checked by the resource | Never: it only grows |

A system rarely runs a full election every time. It runs one election to hand out a **lease**, and the leader stays leader for as long as it **renews**. The lease is the cheap, repeated part; the election (or consensus store) is the expensive, rare part.

## 3. Split-brain and the majority rule

**Split-brain** means two nodes both believe they are the leader. It happens when a node concludes "the leader is dead" while the leader is only unreachable. The standard defence is a **quorum**: a leader must be backed by a **majority** of a fixed membership. Two majorities of the same group always overlap in at least one node, and that node can only back one leader.

```python
from itertools import combinations

def majorities(n):
    return [set(c) for c in combinations(range(n), n // 2 + 1)]

print(f"{'nodes':>5} {'majority':>9} {'majority groups':>16} {'every two overlap':>18}")
# nodes  majority  majority groups  every two overlap
for n in (3, 5, 7):
    groups = majorities(n)
    print(f"{n:>5} {n // 2 + 1:>9} {len(groups):>16} {str(all(a & b for a in groups for b in groups)):>18}")
#     3         2                3               True
#     5         3               10               True
#     7         4               35               True
```

This is why consensus systems use 3, 5 or 7 voters and why a cluster of 4 tolerates no more failures than a cluster of 3 (a majority of 4 is still 3). The cost is that a **minority side stops**: during a partition the healthy but outnumbered nodes cannot lead.

## 4. The life of a lease

A lease goes through four steps:

1. **Acquire:** the node asks the lease service; it succeeds only if no one holds a valid lease. The service records the holder, an expiry time and a new **token**.
2. **Renew:** while healthy the leader extends the lease several times per TTL. A renewal that arrives after expiry is refused.
3. **Expire:** if renewals stop (crash, partition, pause), the lease runs out by itself. Nobody has to prove the leader is dead.
4. **Release:** a leader shutting down cleanly can give the lease up early so a standby takes over at once.

The cost of this design is time. After a crash the cluster has **no leader for up to one TTL** (plus the standbys' retry delay). Choose the TTL and the renewal interval together: renew several times per TTL so a few lost renewals do not lose the lease.

```python
print(f"{'loss rate':>9} " + " ".join(f"{str(j) + ' attempt(s)':>12}" for j in (1, 2, 3, 4)))
# loss rate 1 attempt(s) 2 attempt(s) 3 attempt(s) 4 attempt(s)
for loss in (0.01, 0.1, 0.3):
    print(f"{loss:>9.2f} " + " ".join(f"{loss ** j:>12.6f}" for j in (1, 2, 3, 4)))
#      0.01     0.010000     0.000100     0.000001     0.000000
#      0.10     0.100000     0.010000     0.001000     0.000100
#      0.30     0.300000     0.090000     0.027000     0.008100
```

Each row shows the chance that **every** renewal attempt that fits inside one TTL is lost, so a healthy leader loses its lease for no reason. It shrinks by a factor of the loss rate for every extra attempt. A TTL of about three renewal intervals is a common starting point; a lossy or pause-prone environment needs more.

## 5. What can go wrong with a lease

| Hazard | What happens | What protects you |
|---|---|---|
| **Leader crashes** | Nobody leads for up to one TTL | A TTL chosen from the failover target; graceful release for planned stops |
| **Partition** | The old leader is alive but cut off; a standby takes over | The lease service sits behind a majority; the old leader stops when renewal fails |
| **Pause** (GC, frozen VM, slow disk) | The leader sleeps past its lease, wakes and acts on stale authority | **Fencing token checked at the resource** |
| **Clock drift or jump** | The holder and the service disagree about when the lease ends | A cautious holder deadline and a monotonic clock; fencing for what remains |
| **Lost renewals** | A healthy leader loses its lease | Several renewal attempts per TTL |
| **Slow detection** | A dead leader is not replaced for a long time | A shorter TTL, balanced against false failovers |

Drift is easy to quantify. If the holder's clock runs slower by a fraction `d`, it keeps acting for `ttl * d / (1 - d)` seconds after the lease really ended:

```python
d = 0.001
print(f"holder clock slow by {d:.1%}")
# holder clock slow by 0.1%
for ttl in (5, 15, 30, 60):
    print(f"  ttl {ttl:>2} s -> acts {ttl * d / (1 - d):.4f} s after expiry")
#   ttl  5 s -> acts 0.0050 s after expiry
#   ttl 15 s -> acts 0.0150 s after expiry
#   ttl 30 s -> acts 0.0300 s after expiry
#   ttl 60 s -> acts 0.0601 s after expiry
```

Real drift is usually much smaller than a pause; the pause is the dangerous one, because the holder cannot run any "stop early" logic while it is frozen.

## 6. Fencing in ten lines

A **fencing token** is a number that grows with every grant of the lease. The resource remembers the highest token it has accepted and refuses lower ones. A leader that was paused and replaced still carries its **old** token, so its late writes bounce:

```python
class Fence:
    """What a protected resource keeps: the highest token it has accepted so far."""
    def __init__(self):
        self.highest = 0

    def accept(self, token):
        if token < self.highest:
            return False
        self.highest = token
        return True

fence = Fence()
for who, token in (("B", 2), ("A", 1), ("B", 2), ("C", 3)):
    print(who, token, "accepted" if fence.accept(token) else "rejected")
# B 2 accepted
# A 1 rejected
# B 2 accepted
# C 3 accepted
```

Leader `A` (token 1) is rejected after `B` (token 2) has written, and the same leader may write repeatedly under its own token. Note that the check happens **at the resource**: the paused process cannot be trusted to check because it can be frozen right after any check. Where the resource cannot compare tokens, a **conditional write** ("apply only if the record is still at version `v`") gives the same protection. The [second lesson](02-fencing-tokens-and-distributed-locks.md) shows 200 random schedules with 150 corrupted without fencing and none with it.

## 7. Locks: efficiency versus correctness

A distributed lock with a TTL is a lease under another name and has the same hazards.

| | Efficiency lock | Correctness lock |
|---|---|---|
| Purpose | Avoid duplicate work (a job, a cache fill) | Prevent conflicting writes (a record, a shard, a file) |
| If two holders overlap | Wasted effort | Corrupted or lost data |
| TTL lock alone | Fine | Not safe |
| Add | Nothing, or an idempotency key | Fencing token at the resource, or conditional writes, from a lock store with one agreed order |

The **Redlock** algorithm (a lock across several independent Redis servers) is a well-known point of disagreement: one camp argues it relies on timing assumptions and offers no fencing token; its author argued that the assumptions are explicit and acceptable for the cases it targets. A fair summary is that the argument is about which guarantee you need. For correctness the common advice is a consensus-backed store (etcd, ZooKeeper) that issues an ordered revision you can use as the token.

## 8. Election algorithms in one table

| Algorithm | Rule | Weakness |
|---|---|---|
| **Bully** | The highest alive id wins | About `n^2` messages; two leaders under a partition; a rebooting high id keeps taking over |
| **Ring (Chang-Roberts)** | Pass ids round a ring; the largest wins | One dead node breaks the ring; cost depends on id layout |
| **Lease in a consensus store** | Whoever the store's agreed history says holds the lease | Needs the store; leaderless gap up to one TTL |
| **Raft election** | A candidate needs votes from a majority in a numbered term | Needs a majority; the term is a built-in fencing token |

The first two are textbook algorithms and are worth knowing for their ideas. Production systems almost always use the last two, because they rely on a **majority** rather than on assuming silence means death.

## 9. Where it appears in real systems

Names show typical, not exclusive, use:

- **etcd:** leases with a TTL that keys attach to; revision numbers usable as fencing tokens; widely used as the lock and election store behind other systems.
- **ZooKeeper:** sessions and ephemeral nodes that vanish when the session ends; sequential nodes for lock queues; transaction ids (`zxid`) as ordered numbers.
- **Kubernetes:** controllers elect a leader by renewing a Lease object stored in etcd; only the holder of the lease acts.
- **Database failover:** Patroni, for example, keeps a leader key for PostgreSQL in a distributed configuration store and can use a watchdog that resets a stuck old primary so it cannot keep accepting writes (a form of fencing).
- **Chubby-style lock services:** the original idea of a small, highly available lock service that big systems use for election and configuration (as described in Google's published design, summarised loosely here).
- **Distributed file systems and schedulers:** a single coordinator or name server is elected and replaced with the same lease pattern.

## 10. Common mistakes

- Treating a lease as proof that the holder may write **right now**. It only says the holder was the leader when last checked.
- Using a TTL lock for correctness with no fencing token or conditional write, then lengthening the TTL when it fails.
- A fencing token that the resource never checks, or tokens built from wall-clock time on different machines.
- A TTL equal to the renewal interval, so ordinary jitter causes constant failovers.
- Electing with "highest id wins" and no majority rule, which gives two leaders on every partition.
- Renewing from a thread that keeps going when the real work is stuck, and a leader that carries on after a failed renewal.
- Using a single, unreplicated server as the lease service: the lock store becomes the single point of failure it was meant to remove.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|---|---|
| What is split-brain? | Two nodes both believe they are the leader and both act. |
| How does a quorum prevent it? | Any two majorities overlap, so at most one side of a partition can have a leader. |
| What is a lease? | A time-limited right to lead that the holder must renew; it expires by itself if the holder stops. |
| What sets the failover time? | About one TTL: the dead leader's last lease must run out, plus the standby's retry delay. |
| How should TTL relate to the renewal interval? | Several renewals per TTL (about three is common), so a few lost renewals do not lose the lease. |
| What is the paused-leader hazard? | A leader checks its lease, freezes past the TTL, wakes and writes while a newer leader is active. |
| What is a fencing token? | A number that grows with every lease grant; the resource rejects writes with a lower token than it has seen. |
| Where must the token be checked? | At the resource, never only by the holder. |
| Is a TTL lock safe for correctness? | Not alone: add fencing tokens or conditional writes from a store with one agreed order. |
| Why do real systems avoid bully and ring elections? | They assume perfect failure detection and no partitions; leases and quorums do not. |

## Sources

- [Distributed Locks with Redis](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/): Redlock
- [How to do distributed locking (Kleppmann)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html): the critique and fencing tokens
- [Is Redlock safe? (antirez)](https://antirez.com/news/101): the reply
- [etcd API guarantees](https://etcd.io/docs/v3.5/learning/api_guarantees/): leases and revisions
- [ZooKeeper data model](https://zookeeper.apache.org/doc/current/developer/programmers-guide/data-model/): ephemeral and sequential nodes, zxid
- [Kubernetes: Leases](https://kubernetes.io/docs/concepts/architecture/leases/): leader election with Lease objects
- [The Chubby Lock Service (Burrows)](https://research.google.com/archive/chubby-osdi06.pdf): a lock service used to elect primaries
- [Patroni: watchdog support](https://patroni.github.io/latest/watchdog.html): database failover and fencing
- [MongoDB: replica set elections](https://www.mongodb.com/docs/manual/core/replica-set-elections/): majority-vote elections
- [In Search of an Understandable Consensus Algorithm (Raft, extended)](https://raft.github.io/raft.pdf): randomised election timeouts and majority votes

Back to the [part overview](../README.md).
