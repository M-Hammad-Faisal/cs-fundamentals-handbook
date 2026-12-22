# Replication and Sharding: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is the difference between replication and sharding? | Replication copies the same data to several machines (availability, read scale); sharding splits the data across machines (storage and write scale). |
| What is replication lag, and name one anomaly it causes and a fix. | Followers apply the leader's log after a delay, so reads can be stale. Read-your-writes violations are fixed by reading recent writes from the leader or an up-to-date follower. |
| State the quorum condition and why overlap guarantees a fresh read. | `R + W > N`: any read set and any write set share at least one replica, so the read sees the newest acknowledged version among its responses. |
| Why is `hash(key) % N` a bad scheme when servers are added? | Changing `N` remaps almost every key (about `N/(N+1)` of them), causing mass data movement or a cache flush. |
| What do virtual nodes do in consistent hashing? | They give each server many positions on the ring, which evens out the load and lets a new server take small slices from many neighbours. |
| Where do write conflicts come from? | Multi-leader and leaderless designs, where two nodes accept writes for one key without talking first. |
| What is the risk of last-write-wins? | It silently drops writes, and with skewed clocks the older write can win. |
| What is a CRDT? | A data type whose merge is commutative, associative and idempotent, so replicas converge in any delivery order. |
| How are hot keys handled? | Cache or add replicas for reads; split the key into sub-keys for writes. |

## Pitfalls

- Reading from a follower and expecting your own write to be there.
- `R + W > N` without a plan for failed nodes or clock-based conflict resolution.
- A shard key with a hot value (a celebrity user, today's date).
- Modulo hashing (`hash(key) % N`), which remaps almost every key when `N` changes.
- Calling LWW "conflict resolution" without noticing that it silently discards data.
- Using wall-clock timestamps to order writes from different machines.
- Assuming a write that returned an error did not happen.

## Self-check

- **What is the difference between replication and sharding?** Replication copies the same data to several machines (availability, read scale); sharding splits the data across machines (storage and write scale).
- **What is replication lag, and name one anomaly it causes and a fix.** Followers apply the leader's log after a delay, so reads can be stale. Read-your-writes violations are fixed by reading recent writes from the leader or an up-to-date follower.
- **State the quorum condition and why overlap guarantees a fresh read.** `R + W > N`: any read set and any write set share at least one replica, so the read sees the newest acknowledged version among its responses.
- **Why is `hash(key) % N` a bad scheme when servers are added?** Changing `N` remaps almost every key (about `N/(N+1)` of them), causing mass data movement or a cache flush.
- **What do virtual nodes do in consistent hashing?** They give each server many positions on the ring, which evens out the load and lets a new server take small slices from many neighbours.
- **Compare range and hash sharding.** Range sharding supports range scans but can create hot spots; hash sharding spreads load evenly but makes range queries scatter to all shards.
- **Name the three read anomalies caused by lag.** Read-your-writes violations, non-monotonic reads and broken consistent prefix.
- **What does a client need to remember to get read-your-writes?** The log position (or version) of its latest write, and it must only read from replicas at least that new.
- **Why does single-leader replication avoid write conflicts?** One node orders all writes for a key, so every replica applies them in the same order.
- **How can last-write-wins discard the newer of two writes?** The older write can carry the larger timestamp when clocks are skewed.
- **Why can a failed quorum write still be read later?** It reached some replicas and was never rolled back; later reads or repair can spread it.
- **Which three properties must a CRDT merge have?** Commutative, associative and idempotent.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Replication, Quorums and Sharding](01-replication-and-sharding.md) · [When Copies Disagree](02-lag-conflicts-and-crdts.md)
