# Replication and Sharding

Copies for availability, partitions for scale, quorums and consistent hashing. These two ideas sit underneath almost every large data store.

## Detailed lessons

- [Replication, quorums and sharding](01-replication-and-sharding.md): leader and followers, `R + W > N` by brute force, range and hash sharding, consistent hashing
- [When copies disagree: lag, conflicts and CRDTs](02-lag-conflicts-and-crdts.md): session guarantees, last-write-wins pitfalls, partial writes, counters and sets that merge

The rest of this page is the concept overview and quick reference.

## 1. Two different problems, two different tools

Think of a popular library.

- Buy **more copies** of the same book: more people can read it at once, and a spilled coffee does not destroy the only one. That is **replication**.
- Split the collection across **several buildings** (A to H here, I to P there): no building has to hold everything. That is **sharding**, also called **partitioning**.

| | Replication | Sharding |
|--|-------------|----------|
| Each machine holds | The same data | A different slice |
| Helps with | Surviving failures, read traffic, being near users | Data size, write traffic |
| Main difficulty | Keeping copies in step | Choosing the key, moving data, cross-shard work |

Large systems do both: the data is split into shards and each shard has several replicas.

## 2. Who accepts writes?

| Design | Writes go to | Conflicts? | Typical use |
|--------|-------------|------------|-------------|
| Single leader | One node, which sends its log to followers | No | Most relational databases |
| Multi-leader | One leader per region or device | Yes | Multi-region and offline apps |
| Leaderless | Several replicas at once | Yes | Dynamo-style stores |

## 3. Synchronous or asynchronous

The leader can wait for followers before saying "saved", or not.

| Mode | Write latency | If the leader dies | If a follower dies |
|------|---------------|--------------------|--------------------|
| Synchronous (all followers) | Slowest | No acknowledged write lost | Writes stall |
| Semi-synchronous (one follower) | Middle | Kept on at least one follower | Another follower takes over the role |
| Asynchronous | Fastest | Recent writes can be lost | No effect on writes |

The delay before a follower has a write is **replication lag**. It causes three surprises: you do not see your own write, you see new data and then old data, or you see an answer before its question. A client that remembers the position of what it has written and read can refuse stale replicas.

## 4. Quorums

With `N` replicas, wait for `W` acknowledgements on writes and ask `R` replicas on reads. If `R + W > N`, the two groups must share a replica.

```python
def describe(n, w, r):
    return f"overlap={r + w > n}, writes survive {n - w} down, reads survive {n - r} down"

for n, w, r in [(3, 2, 2), (3, 3, 1), (3, 1, 1), (5, 3, 3)]:
    print((n, w, r), describe(n, w, r))
# (3, 2, 2) overlap=True, writes survive 1 down, reads survive 1 down
# (3, 3, 1) overlap=True, writes survive 0 down, reads survive 2 down
# (3, 1, 1) overlap=False, writes survive 2 down, reads survive 2 down
# (5, 3, 3) overlap=True, writes survive 2 down, reads survive 2 down
```

Overlap is not the same as strong consistency: a write that failed half-way stays on some replicas, and concurrent writes still need a rule.

## 5. Resolving conflicts

- **Avoid them:** send every write for a record to one home leader.
- **Last-write-wins:** keep the largest timestamp. Simple, but clock differences can make the older write win, and data is lost silently.
- **Keep both** (siblings, detected with [version vectors](../gossip-and-membership/02-anti-entropy-and-membership.md)) and let the application merge.
- **CRDTs:** data types such as counters and sets whose merge gives the same result in any order.

## 6. How to split the data

| Strategy | Rule | Good at | Weak at |
|----------|------|---------|---------|
| Range | Keys A to F on shard 1, and so on | Range scans | Hot spots on increasing keys |
| Hash | `hash(key)` picks the shard | Even spread | Range queries hit every shard |
| Directory | A lookup table says where each range lives | Flexible moves | The table must be highly available |

The **shard key** is the most important choice. A good one has many distinct values, spreads load evenly and appears in your common queries.

Never use `hash(key) % number_of_servers`: changing the server count moves most keys. **Consistent hashing** puts servers and keys on a ring so only neighbouring keys move.

## 7. Rebalancing

A common, simple method is to create many more **logical partitions** than servers, and move whole partitions when a server joins. A key's partition never changes; only the partition's address does.

```python
import hashlib
from collections import Counter

def h(s):
    return int(hashlib.md5(s.encode()).hexdigest(), 16)

PARTITIONS = 120
owner = {p: "ABC"[p % 3] for p in range(PARTITIONS)}
before = dict(owner)

take = PARTITIONS // 4                                    # the new server D should own a quarter
for _ in range(take):
    load = Counter(owner.values())
    donor = max("ABC", key=lambda s: load[s])             # take one from the most loaded server
    owner[next(p for p in owner if owner[p] == donor)] = "D"

keys = [f"user:{i}" for i in range(10_000)]
moved = sum(before[h(k) % PARTITIONS] != owner[h(k) % PARTITIONS] for k in keys)
print(sorted(Counter(owner.values()).items()), f"{moved / len(keys):.0%} of keys moved")
# [('A', 30), ('B', 30), ('C', 30), ('D', 30)] 25% of keys moved
```

Move data gradually and with a rate limit: copy the partition, keep applying new writes to the copy, then switch the address. Fully automatic rebalancing triggered by a slow node can make an overload worse.

## 8. Hot keys

Hashing spreads **keys** evenly, not **requests**. One very popular key still lands on one shard. For write-heavy counters, split the key into several sub-keys and add them up when reading.

```python
def shard_of(key):
    return h(key) % 4

writes = 10_000
plain = Counter(shard_of("likes:post42") for _ in range(writes))
split = Counter(shard_of(f"likes:post42#{i % 16}") for i in range(writes))
print("plain:", sorted(plain.items()))
print("split:", sorted(split.items()))
# plain: [(1, 10000)]
# split: [(0, 1875), (1, 1250), (2, 3125), (3, 3750)]
```

The busiest shard now takes 3,750 writes instead of 10,000. The split is uneven because 16 sub-keys across 4 shards is a small sample. The price: a read must fetch all 16 and sum them, so split only the few keys that are hot. For read-heavy hot keys, caching and extra replicas work better.

## 9. Common mistakes

- Sharding before a bigger machine and read replicas have been tried.
- Reading a follower immediately after writing and expecting the new value.
- Treating replication as a backup: a bad `DELETE` is copied too.
- Choosing a shard key with few values (country) or one that only increases (time) with range sharding.
- Trusting timestamps from different machines to order writes.
- Using Python's `hash()` for placement: string hashes differ between processes.

## 10. Where it appears

PostgreSQL and MySQL offer leader-based replication. Cassandra combines a hash ring with tunable quorums. Kafka splits topics into partitions, each with a leader and followers. Distributed SQL databases split tables into ranges and replicate each range with consensus. Exact behaviour depends on version and configuration, so check the documentation of the system you run.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf): leaderless quorums and consistent hashing
- [Apache Cassandra: Dynamo architecture](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html): hash ring, per-column last-write-wins
- [PostgreSQL: warm standby and streaming replication](https://www.postgresql.org/docs/current/warm-standby.html): leader-based replication in PostgreSQL
- [MySQL 8.4: replication](https://dev.mysql.com/doc/refman/8.4/en/replication.html): source and replica replication
- [Apache Kafka design](https://kafka.apache.org/43/design/design/): partitions with a leader and followers
- [Elasticsearch: clusters, nodes and shards](https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards): a fixed number of primary shards spread over nodes
- [Envoy: load balancers](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers): ring hash load balancing
- [CockroachDB: replication layer](https://docs.cockroachlabs.com/docs/stable/architecture/replication-layer): ranges replicated with consensus
- [Riak data types](https://docs.riak.com/riak/kv/latest/learn/concepts/crdts/index.html): CRDT data types in Riak
- [Redis Software: Active-Active databases](https://redis.io/docs/latest/operate/rs/databases/active-active/): CRDT replication in the commercial product

Back to the [part overview](../README.md).
