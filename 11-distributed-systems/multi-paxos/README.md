# Multi-Paxos and Paxos Variants

**Multi-Paxos** turns the one-shot Paxos agreement into a **replicated log**: a numbered sequence of decisions that every replica applies in order, so a group of machines behaves like one reliable machine. This topic covers how a stable leader makes that cheap, how it survives failures, and how it compares with Raft and with the other members of the Paxos family.

## Detailed lessons

- [Multi-Paxos log replication](01-multi-paxos-log-replication.md): slots, the stable leader that skips prepare, gaps and no-ops, message-cost comparison, leader failover and re-proposal, pipelining and a key-value state machine
- [Paxos versus Raft, membership, snapshots and variants](02-paxos-vs-raft-and-variants.md): a Paxos/Raft comparison with executable demonstrations, the log safety random test, reconfiguration, snapshots, Viewstamped Replication, Fast Paxos, EPaxos and Flexible Paxos, and how to read a real implementation

The rest of this page is the concept overview and quick reference.

## 1. Why one decision is not enough

A database or a lock service does not decide one value. It decides a **sequence of commands**: `set x=1`, then `set y=2`, then `incr x`. If every replica applies the **same commands in the same order** starting from the same state, every replica ends in the same state. This is **state machine replication**. The shared, ordered list of commands is the **log**, and the job of consensus is to make all replicas agree on what is in each position (slot) of it.

The prerequisite is [single-decree Paxos](../paxos/README.md): agreeing on one value despite crashes and lost messages. Multi-Paxos runs one such agreement per slot, and then removes the waste.

## 2. Slots and the shared promise

Each slot is its own Paxos instance with its own accepted value. But phase 1 (prepare/promise) does not depend on the value, so **one promise can cover every slot**. An acceptor therefore holds:

| State | Meaning |
|-------|---------|
| `promised` | One ballot for all slots: the highest it has promised |
| `accepted[slot]` | For each slot, the last `(ballot, value)` it accepted |

A `Promise` reply carries the acceptor's whole `accepted` map. A slot is **chosen** when a majority of acceptors accepted the same ballot for it.

| Word | Where it is true |
|------|------------------|
| **Accepted** | One acceptor stored it. Not yet a decision |
| **Chosen** | A majority of acceptors accepted the same ballot for that slot. A decision, permanent |
| **Applied** | A replica has run the command in its state machine, in slot order |

## 3. The stable leader skips phase 1

A **leader** runs phase 1 once. After that each new command costs only phase 2: `Accept` to all, `Accepted` from a majority. That is **one round trip** instead of two, and **`2N` messages instead of `4N`** for `N` acceptors.

```python
def messages(n, commands, one_prepare):
    per_command = 2 * n if one_prepare else 4 * n
    return (2 * n if one_prepare else 0) + per_command * commands

for n in (3, 5):
    for commands in (1, 10, 100):
        print(f"{n} acceptors, {commands:>3} commands: full Paxos each time {messages(n, commands, False):>4}, Multi-Paxos {messages(n, commands, True):>4}")
# 3 acceptors,   1 commands: full Paxos each time   12, Multi-Paxos   12
# 3 acceptors,  10 commands: full Paxos each time  120, Multi-Paxos   66
# 3 acceptors, 100 commands: full Paxos each time 1200, Multi-Paxos  606
# 5 acceptors,   1 commands: full Paxos each time   20, Multi-Paxos   20
# 5 acceptors,  10 commands: full Paxos each time  200, Multi-Paxos  110
# 5 acceptors, 100 commands: full Paxos each time 2000, Multi-Paxos 1010
```

For one command there is no saving (the leader still had to prepare). The more commands the one-off prepare is spread over, the closer the cost gets to half. The leader also **batches** many commands into one message and **pipelines** later slots without waiting for earlier ones, so real systems do better still.

The leader is an **optimisation**. Safety never depends on there being exactly one: a stale leader's `Accept`s carry an old ballot and are refused.

## 4. Taking over: re-propose and fill gaps

When a leader fails, a new one runs phase 1 with a higher ballot. Each promise lists what that acceptor accepted. For each slot the new leader takes the value with the **highest ballot** (the single-decree rule applied per slot) and re-proposes it. A slot where no promise reports anything gets a **no-op**, so the log has no hole.

```python
class Acceptor:
    def __init__(self):
        self.promised, self.accepted = 0, {}            # one promise for ALL slots; slot -> (ballot, value)
    def prepare(self, ballot):
        if ballot > self.promised:
            self.promised = ballot
            return dict(self.accepted)                  # the promise lists everything accepted so far
        return None
    def accept(self, ballot, slot, value):
        if ballot >= self.promised:
            self.promised = ballot
            self.accepted[slot] = (ballot, value)
            return True
        return False

def take_over(acceptors, ballot, reach):
    """New leader: ONE prepare for all slots. Returns the slot -> value plan it must re-propose."""
    promises = [acceptors[i].prepare(ballot) for i in reach]
    if sum(p is not None for p in promises) <= len(acceptors) // 2:
        return None
    best = {}
    for promise in promises:
        for slot, (b, v) in (promise or {}).items():
            if slot not in best or b > best[slot][0]:
                best[slot] = (b, v)                     # highest ballot wins, per slot
    top = max(best, default=0)
    return {slot: best[slot][1] if slot in best else "no-op" for slot in range(1, top + 1)}

def old_leader_work():
    nodes = [Acceptor() for _ in range(3)]
    for slot, value in ((1, "a"), (2, "b")):            # slots 1 and 2 reach everyone
        for node in nodes:
            node.accept(1, slot, value)
    nodes[1].accept(1, 4, "d")                          # slot 4 reaches only A1; slot 3 reaches nobody
    return nodes
```

The old leader got slots 1 and 2 to everyone, slot 4 to `A1` only, and slot 3 to nobody before it died. What the new leader does depends on **which majority it reaches**:

```python
print(take_over(old_leader_work(), 2, [0, 1]))
# {1: 'a', 2: 'b', 3: 'no-op', 4: 'd'}
print(take_over(old_leader_work(), 2, [0, 2]))
# {1: 'a', 2: 'b'}
print(take_over(old_leader_work(), 2, [0]))
# None
```

- Majority `{A0, A1}` includes `A1`, which holds slot 4: the leader **must** re-propose `d` (it might have been chosen), and slot 3 is a gap filled with a **no-op**.
- Majority `{A0, A2}` never saw slot 4. Then slot 4 was **not chosen** (a chosen value would be on a majority, and any two majorities overlap), so dropping it is safe.
- One acceptor is not a majority: no takeover at all.

Both outcomes are correct. The only forbidden move is to ignore what the promises report.

## 5. State machine replication

Each replica applies chosen slots **in order** and stops at the first slot it does not know yet:

```python
def apply_log(chosen):
    state, slot = {}, 1
    while slot in chosen:                               # stop at the first gap
        op, key, *rest = chosen[slot].split()
        if op == "set": state[key] = int(rest[0])
        elif op == "incr": state[key] = state.get(key, 0) + 1
        slot += 1
    return slot - 1, state

log = {1: "set x 5", 2: "incr x", 3: "no-op k", 4: "set y 1"}
print(apply_log(log))
# (4, {'x': 6, 'y': 1})
del log[3]                                              # a replica that has not heard about slot 3
print(apply_log(log))
# (2, {'x': 6})
```

A replica missing slot 3 must wait: applying slot 4 first could give a different state than other replicas. This is why a new leader fills gaps with no-ops: it lets every replica move past the hole. Two further obligations fall on the state machine, not on consensus: it must be **deterministic** (no clock or random calls inside a command), and it must **de-duplicate** client retries, because consensus orders commands but does not know that two slots carry the same request.

## 6. Multi-Paxos and Raft

The two are close relatives with the same guarantees: both tolerate `f` failures with `2f + 1` nodes, and both commit through a majority.

| | Multi-Paxos | Raft |
|---|-------------|------|
| Leader | Optional optimisation; anyone may lead and phase 1 fetches what is missing | Strong leader; only an up-to-date node can win an election |
| Log | Slots can be filled out of order; no-ops patch holes | No holes; each append checks the previous entry |
| Numbering | Ballot | Term |
| Spec | Core is rigorous; membership, snapshots, catch-up left to the implementer | Whole system specified, including membership and snapshots |

Raft's contribution was making many decisions explicit, not changing the core idea. See [Consensus and Raft](../consensus/README.md) for the Raft side.

## 7. Changing the cluster, keeping the log short

- **Membership change.** The set of acceptors (and so the definition of "majority") must itself be agreed on. Two configurations whose majorities do not overlap must never be active at once. Fixes: **joint consensus** (needs a majority of both old and new during the transition), changing **one node at a time**, or storing the configuration as an entry in the log with a defined activation slot.
- **Snapshots and compaction.** The log cannot grow forever. A snapshot is the state machine's state as of an applied slot; older entries can then be discarded, and a new or far-behind replica receives the snapshot followed by the log after it.

Both are worked in code in the [second lesson](02-paxos-vs-raft-and-variants.md).

## 8. The Paxos family

| Name | One-line idea (details vary; read the papers) |
|------|-----------------------------------------------|
| **Viewstamped Replication** | Late-1980s primary/backup replicated log with numbered views, very close to Multi-Paxos and Raft |
| **Fast Paxos** | A client sends straight to acceptors to save a message delay when there is no conflict; larger quorums and a recovery path on collision |
| **EPaxos** | No fixed leader; commands that do not conflict commit without a global order, tracked by dependencies |
| **Flexible Paxos** | Only the phase 1 and phase 2 quorums must intersect, so commit quorums can be small |
| **Cheap Paxos, Mencius, Generalized Paxos** | Further variants (fewer active replicas, rotating leaders, commuting commands) |

## 9. Where it shows up

Check each system's documentation, since protocols evolve. Coordination and lock services (Chubby is described as Paxos-based; etcd and Consul use Raft; ZooKeeper has its own related protocol, Zab), replicated databases (Spanner's paper describes Paxos groups per shard; many systems run a consensus group per shard or range), and Cassandra's lightweight transactions (a Paxos-based protocol per partition).

## 10. Common mistakes

- **Starting a new leader's log from scratch** instead of re-proposing what the promises report: two commands in one slot.
- **Leaving gaps unfilled**, so replicas stall for ever.
- **Applying slots out of order** or past a gap.
- Confusing **accepted** (one acceptor), **chosen** (a majority) and **applied** (run by a replica).
- **Skipping de-duplication**: one client retry becomes two effects.
- Changing membership **several nodes at once** with plain majorities.
- Truncating the log **past the last snapshot**, or compacting entries a replica still needs without being able to send a snapshot.
- Serving **reads from a stale leader**.
- Writing a consensus library **without randomised, fault-injecting tests** that are known to catch bugs.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is Multi-Paxos? | Many single-decree Paxos instances (one per log slot) sharing one prepare phase, giving a replicated log |
| What is a slot? | One position in the log; each is decided separately and applied in order |
| Why is a stable leader cheaper? | It runs phase 1 once for all slots, so each command needs only phase 2: one round trip, `2N` messages instead of `4N` |
| What does a new leader do on takeover? | One prepare for all slots, re-propose the highest-ballot value per slot, fill gaps with no-ops, continue at the next free slot |
| What is a no-op for? | It fills a hole where nothing was reported, so replicas can move past it; safe because nothing could have been chosen there |
| Chosen versus applied? | Chosen: a majority accepted it. Applied: a replica ran it, in slot order, stopping at gaps |
| How does Raft differ? | Strong leader, no log holes, an election restriction and a specified membership change; Multi-Paxos lets anyone lead and fetches in phase 1 |
| How are members added or removed safely? | Make sure consecutive configurations' majorities overlap: joint consensus, one node at a time, or a configuration entry with a defined activation slot |
| What do snapshots do? | Capture state at an applied slot so older log entries can be discarded and new replicas can start from the snapshot |
| What is Flexible Paxos? | Only the phase 1 and phase 2 quorums must intersect, so a small commit quorum is possible with a larger election quorum |

## Sources

- [Paxos Made Simple (Lamport)](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf): the single-decree protocol and state machine replication
- [Paxos Made Live (Chandra, Griesemer, Redstone)](https://research.google.com/archive/paxos_made_live.pdf): the engineering gap
- [In Search of an Understandable Consensus Algorithm (Raft, extended)](https://raft.github.io/raft.pdf): the Raft side of the comparison
- [Viewstamped Replication Revisited (Liskov and Cowling)](https://www.cs.princeton.edu/courses/archive/fall19/cos418/papers/vr-revisited.pdf): Viewstamped Replication
- [Fast Paxos (Lamport)](https://www.microsoft.com/en-us/research/publication/fast-paxos): fewer message delays without conflicts
- [Making Democracy Work: Fixing and Simplifying Egalitarian Paxos](https://arxiv.org/abs/2511.02743): EPaxos is leaderless; it also reports bugs in the original description
- [Flexible Paxos (Howard, Malkhi, Spiegelman)](https://arxiv.org/pdf/1608.06696): only quorums of different phases must intersect
- [TLA+ specification of Raft](https://github.com/ongardie/raft.tla): a published consensus specification
- [The Chubby Lock Service (Burrows)](https://research.google.com/archive/chubby-osdi06.pdf): Chubby uses Paxos
- [Spanner: Google's Globally-Distributed Database](https://research.google.com/archive/spanner-osdi2012.pdf): Paxos groups per shard
- [Apache Cassandra: guarantees](https://cassandra.apache.org/doc/latest/cassandra/architecture/guarantees.html): lightweight transactions use Paxos

Back to the [part overview](../README.md).
