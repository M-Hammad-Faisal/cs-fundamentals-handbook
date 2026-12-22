# Leader Election, Leases and Fencing: One-Page Summary

## Key facts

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

## Pitfalls

- Treating a lease as safe without fencing tokens: a paused leader wakes up and writes anyway.
- Believing a longer TTL gives a guarantee; it only makes the problem rarer.
- Checking the lease and then writing, with a pause in between.
- Assuming clocks on different machines agree.
- Letting two partitions each elect a leader (split brain) without a quorum rule.

## Self-check

- **What is split-brain, and why is it usually worse than having no leader for a short time?** Two nodes both believe they are in charge and both act (write, dispatch jobs), so their work conflicts. A short period without a leader only delays work; split-brain can corrupt data in ways that are hard to undo.
- **Why does a majority (quorum) rule guarantee at most one leader? What does it cost?** Two disjoint groups cannot both contain more than half of the nodes, so at most one side can reach a quorum. The cost is availability: the minority side, even if healthy, cannot lead until the partition heals.
- **How does a lease let a cluster replace a dead leader without knowing whether the leader is really dead?** The leader must keep renewing. If it stops (crash, partition), the lease runs out by itself and a standby may acquire it. Nobody needs to prove the leader is dead; the clock does the work.
- **What sets the worst-case failover time of a lease-based election?** About the TTL: after the last successful renewal the old lease still has to run out, plus the standby's retry delay. A graceful release can shorten it, a crash cannot.
- **Why should the TTL be several renewal intervals, and what goes wrong when it is only one?** A lease should survive a few lost or late renewals. With a TTL of one interval, any jitter makes the lease expire before the renewal arrives, so the leader flaps. The chance of a spurious loss falls roughly by a factor of the loss rate for every extra attempt that fits inside the TTL.
- **If the holder's clock is slower than the service's, what happens and how does a careful holder compensate?** The holder thinks the lease lasts longer than it does and keeps acting after the new leader has started, so the two overlap by about `ttl * d / (1 - d)`. A careful holder shortens its own deadline by the possible drift plus a margin, and counts from before it sent the request.
- **Why is a distributed lock with a TTL the same thing as a lease, and what hazard does it inherit?** A TTL frees the lock if the holder dies, which is exactly what a lease's expiry does. The inherited hazard is that the holder can be paused beyond the TTL and then act on a lock it no longer owns.
- **What is a fencing token, and why must the check happen at the resource?** A number that increases with each grant of the lock. The resource remembers the highest it has seen and rejects lower ones. The holder cannot be trusted to check, because it may be frozen or stale; only the resource sees all writers in order.
- **In the 200-schedule experiment, what changed when fencing was turned on, and what happened to the stale writes?** Without fencing, 150 of 200 runs had a stale write overwrite newer data (270 stale overwrites in total). With fencing the count was 0, and those same 270 writes were rejected instead of applied.
- **Why does a longer TTL not remove the need for fencing?** A longer TTL only makes overlaps rarer, never impossible, because a pause can exceed any chosen TTL. It also makes recovery after a real crash slower.
- **How does a conditional write (compare-and-set) protect data, and how does it differ from a fencing token?** The writer says "apply only if the record is still at version v"; a stale writer's version is out of date so the write is refused. A fencing token is tied to the lock grant and checked per resource; a conditional write is tied to the record's version and needs no lock.
- **What are the two main positions in the Redlock disagreement, and what do they differ about?** The critique says Redlock relies on timing assumptions (bounded delay, pauses, clock behaviour) and offers no fencing token, so it is not safe for correctness. The reply says the assumptions are stated and reasonable and the criticised cases lie outside what the algorithm claims. They differ mostly about which guarantee users need: efficiency or correctness.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Leases and the Paused Leader](01-leases-and-the-paused-leader.md) · [Fencing Tokens and Distributed Locks](02-fencing-tokens-and-distributed-locks.md) · [Classic Election Algorithms](03-bully-and-ring-election.md)
