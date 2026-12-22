# Consensus

Getting machines to agree despite failures: Raft explained and simulated. Consensus is how a group of servers behaves like one reliable server, even when some of them crash and messages go missing.

## Detailed lessons

- [Consensus and Raft](01-consensus-and-raft.md): elections, log replication, commitment, a working simulator and randomised safety tests
- [Raft in depth](02-raft-commit-snapshots-membership-reads.md): the old-term commit rule, snapshots, membership changes, pre-vote and linearisable reads

The rest of this page is the concept overview and quick reference.

## 1. The problem

A committee votes by post. Letters are slow or lost, and members sometimes vanish. The committee must still reach decisions, and never two contradictory ones. That is **consensus**, with three requirements:

| Requirement | Meaning | Kind |
|-------------|---------|------|
| Agreement | no two nodes decide differently | safety: nothing bad happens |
| Validity | the decided value was proposed by someone | safety |
| Termination | a decision is eventually reached | liveness: something good happens |

The **FLP** result says that in a fully asynchronous system (no bound on delays) no deterministic algorithm can guarantee termination if even one process may crash. Practical algorithms therefore never give up safety, and make progress whenever the network behaves well enough. See [foundations](../foundations/README.md) for the failure models.

## 2. Majorities

A decision needs a **majority** (a quorum). Any two majorities of the same group share at least one member, and that member carries the memory of the first decision to the second.

```python
for n in range(3, 8):
    print(f"{n} nodes: majority {n // 2 + 1}, failures tolerated: {(n - 1) // 2}")
# 3 nodes: majority 2, failures tolerated: 1
# 4 nodes: majority 3, failures tolerated: 1
# 5 nodes: majority 3, failures tolerated: 2
# 6 nodes: majority 4, failures tolerated: 2
# 7 nodes: majority 4, failures tolerated: 3
```

An even group costs one more machine and tolerates no more failures. Larger groups survive more but each write waits for more answers.

## 3. From one value to a log

Agreeing on one value is not very useful alone. A service needs an agreed **sequence of commands**. If every server applies the same commands in the same order to a deterministic program, all of them reach the same state. This is **state machine replication**, and it is what Raft provides.

```python
def apply_all(commands):
    state = {}
    for op, key, value in commands:
        state[key] = value if op == "set" else state.get(key, 0) + value
    return state

log = [("set", "x", 1), ("add", "x", 4), ("set", "y", 2)]
print(apply_all(log), apply_all(log) == apply_all(list(log)))
# {'x': 5, 'y': 2} True
print(apply_all([log[1], log[0], log[2]]))
# {'x': 1, 'y': 2}
```

Same order, same state; a different order gives a different answer.

### The life of one write

Five servers, S1 leads in term 2, and a client asks to set `x=5`.

| Step | What happens | Is it final? |
|------|--------------|--------------|
| 1 | S1 appends `(term 2, x=5)` to its log and writes it to disk | no |
| 2 | S1 sends it to S2 to S5 | no |
| 3 | S2 stores it and replies: two copies out of five | no |
| 4 | S3 stores it and replies: three copies, a majority | yes |
| 5 | S1 marks it committed, applies it and answers the client | yes |
| 6 | The next message tells followers the commit index; they apply it | yes |

S4 and S5 may be slow or dead and nobody waits for them. If S1 crashes after step 2 the entry may or may not survive. If it crashes after step 4 the entry is safe: any future leader needs three votes, so at least one voter holds it and will not vote for a candidate that lacks it.

```python
def committed(copies, cluster_size):
    return copies > cluster_size // 2

print([committed(k, 5) for k in range(1, 6)])
# [False, False, True, True, True]
```

(This counts copies of an entry from the current term; older terms need the extra rule in section 6.)

### Choosing timeouts

The leader's heartbeat interval must be much shorter than the election timeout, or healthy leaders get replaced. The election timeout must be much shorter than the typical time between server failures, or the cluster spends its life leaderless. Timeouts are **randomised** so that two followers rarely stand at the same moment and split the vote. A badly chosen timeout hurts availability, never safety.

## 4. Raft in four ideas

| Idea | What it means |
|------|---------------|
| **Term** | a numbered period with at most one leader; stale servers notice a higher number and step down |
| **Election** | a silent follower stands after a random timeout; one vote per server per term; only an up-to-date candidate can win |
| **Replication** | the leader appends and copies entries; a follower accepts only if its previous entry matches |
| **Commit** | an entry of the leader's term stored on a majority is final, along with everything before it |

Think of one secretary taking the minutes: everyone copies them, and if the secretary disappears, the group elects a replacement from those whose copy is current.

## 5. Behaviour under failure

| Event | What the cluster does |
|-------|-----------------------|
| A follower crashes | continues; the follower catches up on return |
| The leader crashes | pauses for an election, then continues |
| Network splits 3 and 2 | the side with 3 continues; the side with 2 cannot commit |
| Majority lost | stops accepting writes until enough return |
| Old leader returns | sees a higher term and becomes a follower |

A client that gets no answer does not know whether its command committed. It must retry in a way that is safe to repeat, for example with a request id the state machine remembers.

## 6. Running a cluster over time

Four topics matter in production, all covered in [lesson 2](02-raft-commit-snapshots-membership-reads.md):

- **Old entries:** a new leader does not count replicas of earlier-term entries; it commits a new no-op instead.
- **Snapshots:** save the state and discard the log before it.
- **Membership:** change one server at a time, or use joint consensus; let new servers catch up as non-voting learners.
- **Reads:** a leader may be out of date without knowing, so confirm leadership (ReadIndex) or rely on a lease and its clock assumption.

## 7. Where it is used, and when not to

etcd (which holds Kubernetes state) and Consul use Raft. ZooKeeper uses a related protocol, Zab. Several distributed databases run Raft or Paxos per shard. Compare with [Paxos](../paxos/README.md) and [Multi-Paxos](../multi-paxos/README.md), and see [leader election and leases](../leader-election-and-leases/README.md) for using such a store to pick a leader for your own service.

Use consensus for the small amount of data that must never disagree (configuration, locks, who is leader). For data that can tolerate lag, ordinary [replication](../replication-sharding/README.md) is cheaper. It does not help against **Byzantine** (lying) nodes, which need different algorithms with larger groups.

## 8. Common mistakes

- Expecting more nodes to make writes faster; they make quorums larger.
- Running four nodes and expecting to survive two failures.
- Putting all members in one rack or zone.
- Replying to a vote or an append before it is safely on disk.
- Assuming a timeout means the write failed.
- Assuming a read from the leader is automatically current.
- Writing your own implementation for production instead of using a tested one.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What are agreement, validity and termination? | Agreement: no two nodes decide differently; validity: the decided value was proposed by some node; termination: a decision is eventually reached. |
| What does the FLP result say, and how do real algorithms respond? | In a fully asynchronous system with even one crash, no deterministic algorithm can always terminate. Real algorithms keep safety always and give up liveness during bad network periods (using timeouts and randomisation to make progress likely). |
| What is a term, and why does a higher term always win? | A term is a numbered epoch with at most one leader; a node seeing a higher term knows its information is stale and steps down. |
| List the steps of a Raft election. | A follower times out, increments its term, becomes a candidate, votes for itself, requests votes; nodes grant one vote per term to an up-to-date candidate; a majority makes it leader, which sends heartbeats. |
| When is a log entry committed? | When the leader has stored it on a majority of nodes (and, directly, for an entry of its own term); it then applies it and followers learn the commit index. |
| How many failures does a group of n survive? | (n - 1) // 2, because a majority must remain. |
| What is a snapshot for? | It replaces the applied part of the log with the resulting state, keeping the last index and term. |
| How is membership changed safely? | One server at a time or by joint consensus, with new servers first catching up as learners. |
| How are reads made linearisable? | Through the log, by ReadIndex (a heartbeat round), or by a lease that assumes bounded clock drift. |

## Sources

- [In Search of an Understandable Consensus Algorithm (Raft, extended)](https://raft.github.io/raft.pdf): the algorithm, commit rule, snapshots and joint consensus
- [Impossibility of Distributed Consensus with One Faulty Process (FLP)](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf): the FLP result
- [raft-dev: bug in single-server membership changes (Ongaro)](https://groups.google.com/g/raft-dev/c/t4xj6dJTP6E): the single-server change bug and its fix
- [etcd API guarantees](https://etcd.io/docs/v3.5/learning/api_guarantees/): linearisable and serialisable reads
- [etcd: learner design](https://etcd.io/docs/v3.5/learning/design-learner/): why new members join as learners
- [etcd FAQ](https://etcd.io/docs/v3.5/faq/): etcd uses Raft; quorum sizes
- [Operating etcd clusters for Kubernetes](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/): Kubernetes state in etcd
- [Consul consensus](https://developer.hashicorp.com/consul/docs/concept/consensus): Consul servers use Raft
- [ZooKeeper internals (3.4.4)](https://zookeeper.apache.org/doc/r3.4.4/zookeeperInternals.html): Zab
- [TiKV: multi-Raft](https://tikv.org/deep-dive/scalability/multi-raft/): TiDB storage, one Raft group per region
- [CockroachDB: replication layer](https://docs.cockroachlabs.com/docs/stable/architecture/replication-layer): one Raft group per range
- [Spanner: Google's Globally-Distributed Database](https://research.google.com/archive/spanner-osdi2012.pdf): Paxos groups in Spanner
- [Fault-Tolerant Replication with Pull-Based Consensus in MongoDB](https://www.usenix.org/conference/nsdi21/presentation/zhou): MongoDB's Raft-derived protocol

Back to the [part overview](../README.md).
