# Paxos: Single-Decree Consensus

**Paxos** is the protocol that lets a group of unreliable machines agree on exactly one value, and never change their minds, even when messages are lost and machines crash. It is the cleanest statement of *why* consensus is safe, and the core that systems like replicated databases and lock services are built on.

## Detailed lessons

- [Paxos step by step](01-the-protocol-step-by-step.md): the two phases, the safety rule and its proof, a hand-traced example, ballot design, a simulator and how to read a Paxos trace
- [Paxos under faults: safety testing and liveness](02-faults-safety-testing-and-liveness.md): loss, duplication, reordering, crashes, partitions, the persistence disaster, dueling proposers, and a randomised safety test that catches planted bugs

The rest of this page is the concept overview and quick reference.

## 1. The problem

Several machines must record **one decision** that, once made, never changes: "node 4 is the leader of epoch 9", "the new schema version is 17", "username `ada` belongs to user 31". Machines crash and restart. Messages are lost, delayed, duplicated and reordered. Two machines may try to decide at the same moment with different answers.

A correct protocol must give three guarantees:

| Guarantee | Plain meaning |
|-----------|---------------|
| **Agreement** (safety) | No two different values are ever chosen |
| **Validity** | The chosen value was proposed by someone; nothing is invented |
| **Termination** (liveness) | If enough machines are up and the network is calm long enough, some value is chosen |

The **FLP result** (Fischer, Lynch and Paterson) proves no algorithm can guarantee termination in a fully asynchronous system where even one machine may crash. So every practical protocol picks: **safety always, liveness when conditions allow**. Paxos does exactly that.

**Analogy: a committee with numbered motions.** A committee must write one decision into its minutes. Every motion has a unique ticket number that only goes up. Before pushing motion `n`, a member asks the voters: "promise to ignore anything lower than `n`, and tell me the latest motion you already supported." If a majority promise, the member must carry forward the highest-numbered motion any of them reported (their own idea only if nobody reported one), then asks the voters to support it. A majority of supporters writes it into the minutes. Two majorities always share a voter, and that voter is how a newcomer learns about an earlier decision.

## 2. Roles and phases

| Role | Job | Picture |
|------|-----|---------|
| **Proposer** | Suggests a value and drives the two phases | A member bringing a motion |
| **Acceptor** | Makes promises, accepts proposals, remembers both durably | A voter with a notebook |
| **Learner** | Finds out what was chosen | The secretary reading the minutes |

| Phase | Proposer sends | Acceptor does | Proposer continues when |
|-------|----------------|---------------|-------------------------|
| **1 (prepare)** | `Prepare(b)` | If `b` is higher than any ballot promised, record `promised = b` and reply `Promise(b, last accepted)` | A **majority** promised |
| **2 (accept)** | `Accept(b, v)` where `v` is the value of the **highest-ballot** accepted proposal among the promises, or its own value if none | If `b` is at least the promise, record `accepted = (b, v)` and reply `Accepted` | A **majority** accepted: `v` is **chosen** |

The ballot `b` is a pair `(round, proposer id)`: unique, totally ordered, and always possible to raise.

## 3. The one rule, in code

Here is the whole protocol with the network removed: acceptors are objects, and each call says which acceptors a message reaches. The ballots are plain integers.

```python
class Acceptor:
    def __init__(self):
        self.promised, self.accepted = 0, None          # highest ballot promised, last (ballot, value) accepted
    def prepare(self, b):
        if b > self.promised:
            self.promised = b
            return ("promise", self.accepted)
        return ("nack", self.promised)
    def accept(self, b, v):
        if b >= self.promised:
            self.promised, self.accepted = b, (b, v)
            return "accepted"
        return "nack"

def propose(acceptors, ballot, value, reach1, reach2):
    """One attempt. reach1/reach2: which acceptors the Prepare / Accept messages reach."""
    replies = [acceptors[i].prepare(ballot) for i in reach1]
    promises = [r[1] for r in replies if r[0] == "promise"]
    if len(promises) <= len(acceptors) // 2:
        return None, "no majority of promises"
    prior = [p for p in promises if p is not None]
    if prior:
        value = max(prior)[1]                           # THE RULE: adopt the highest-ballot accepted value
    oks = sum(acceptors[i].accept(ballot, value) == "accepted" for i in reach2)
    return value, f"{oks} of {len(acceptors)} accepted"

def state(acceptors):
    return [(a.promised, a.accepted) for a in acceptors]
```

**Case 1: a decided value sticks.** `P1` decides `blue`. Later `P2` wants `red` and runs the protocol:

```python
nodes = [Acceptor() for _ in range(3)]
print(propose(nodes, 1, "blue", [0, 1, 2], [0, 1, 2]))
# ('blue', '3 of 3 accepted')
print(propose(nodes, 2, "red", [0, 1, 2], [0, 1, 2]))
# ('blue', '3 of 3 accepted')
print(state(nodes))
# [(2, (2, 'blue')), (2, (2, 'blue')), (2, (2, 'blue'))]
```

`P2` asked for `red`, but its promises reported `blue`, so it proposed `blue`.

**Case 2: a minority acceptance is only a rumour.** `blue`'s `Accept` reaches just `A0`, which is one of three: not a majority, so `blue` is not chosen. A later proposer whose majority never saw it is free to choose `red`:

```python
nodes = [Acceptor() for _ in range(3)]
print(propose(nodes, 1, "blue", [0, 1, 2], [0]))
# ('blue', '1 of 3 accepted')
print(propose(nodes, 2, "red", [1, 2], [1, 2]))
# ('red', '2 of 3 accepted')
print(state(nodes))
# [(1, (1, 'blue')), (2, (2, 'red')), (2, (2, 'red'))]
```

**Case 3: the shared acceptor.** Same start, but the second proposer's majority is `{A0, A1}`, which includes the acceptor that saw `blue`:

```python
nodes = [Acceptor() for _ in range(3)]
print(propose(nodes, 1, "blue", [0, 1, 2], [0]))
# ('blue', '1 of 3 accepted')
print(propose(nodes, 2, "red", [0, 1], [0, 1]))
# ('blue', '2 of 3 accepted')
print(state(nodes))
# [(2, (2, 'blue')), (2, (2, 'blue')), (1, None)]
```

Whichever majority the second proposer reaches, **either** it contains an acceptor that accepted the earlier value (and is told about it), **or** that value was never chosen. That is the safety argument in one sentence.

## 4. Quorums must intersect

Safety needs any two quorums (the sets of acceptors that must answer) to share at least one acceptor. Majorities do. Smaller quorums do not:

```python
from itertools import combinations

def min_overlap(n, q):
    return min(len(set(a) & set(b)) for a in combinations(range(n), q) for b in combinations(range(n), q))

for n, q in [(3, 2), (5, 3), (7, 4), (5, 2), (6, 3), (6, 4)]:
    print(f"{n} acceptors, quorum {q}: smallest overlap {min_overlap(n, q)}")
# 3 acceptors, quorum 2: smallest overlap 1
# 5 acceptors, quorum 3: smallest overlap 1
# 7 acceptors, quorum 4: smallest overlap 1
# 5 acceptors, quorum 2: smallest overlap 0
# 6 acceptors, quorum 3: smallest overlap 0
# 6 acceptors, quorum 4: smallest overlap 2
```

An overlap of 0 means two proposers can each reach "a quorum" that shares nobody, and then neither learns about the other's value: two values chosen. With `N = 2f + 1` acceptors the majority is `f + 1`, so the protocol survives `f` failures:

| Acceptors `N` | Majority | Failures tolerated `f` |
|---------------|----------|------------------------|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

An even number buys nothing (4 tolerates the same one failure as 3, and needs one more machine) and an exact half-and-half partition then leaves nobody with a majority. Use odd cluster sizes.

## 5. Ballots in practice

- A ballot is `(round, proposer id)`, compared round first. It must be **unique** (two proposers never share one), **totally ordered**, and always **raisable** beyond anything seen.
- A rejected proposer learns the ballot it lost to and starts its next attempt above it.
- A proposer that restarts must never reuse a ballot it may have used before.
- The ballot also acts as the proposer's authority: acceptors obey only the highest one they have promised.

## 6. Safety versus liveness

| | Safety | Liveness |
|---|--------|----------|
| Promise | Never two chosen values | A value is eventually chosen |
| Needs | Quorum intersection and **durable** acceptor state | A majority up, and calm enough network for long enough |
| Threatened by | Bugs, lost disk state, bad quorums | Loss, partitions, **dueling proposers** |
| Remedy | Correct rules, persistence, testing | A single leader, random back-off, sensible timeouts |

**Dueling proposers** are the classic liveness problem: proposer A's phase 1 invalidates B's phase 2, then B's new phase 1 invalidates A's, forever. Nothing unsafe happens, but nothing is chosen. Real systems elect one **leader** to propose (and use random back-off if two both try), so competition is rare. Because safety does not depend on the leader being unique, the leader election may use imperfect timeouts.

## 7. Failures and what Paxos does

| Failure | Effect |
|---------|--------|
| Message lost | Proposer times out, retries with a higher ballot |
| Message duplicated | Acceptor handlers must be idempotent; a proposer counts **distinct** acceptors |
| Message delayed or reordered | Old `Accept`s are refused because the acceptor's promise is higher |
| Up to `f` acceptors crash | Nothing visible: a majority still answers |
| More than `f` crash | Stalls (never guesses) until enough return |
| Acceptor restarts | Safe **only** if promise and accepted value were flushed to disk before the reply |
| Proposer crashes | Another proposer takes over with a higher ballot |
| Partition | Only a side with a majority of acceptors can decide |

## 8. Where Paxos shows up

Paxos itself and close relatives appear inside many systems. Check each system's documentation, since protocols evolve:

- **Lock and coordination services.** Google's Chubby paper describes a Paxos-based design. ZooKeeper uses a related protocol called Zab; etcd and Consul use Raft.
- **Replicated databases.** Spanner's paper describes Paxos groups replicating each shard; many distributed databases run a consensus group (Paxos or Raft) per shard or range.
- **Conditional writes in a leaderless store.** Cassandra's lightweight transactions (`INSERT ... IF NOT EXISTS`) use a Paxos-based protocol per partition so concurrent conditional writes agree on one winner. It costs several round trips, which is why it is used sparingly.
- **Control planes.** Cluster managers decide "who is leader of this epoch" or "which configuration is current" with a single-decree style decision.

A real database needs a **sequence** of decisions, not one. That extension is the next topic: [Multi-Paxos and Paxos Variants](../multi-paxos/README.md). For the more commonly taught alternative with the same guarantees see [Consensus and Raft](../consensus/README.md).

## 9. Common mistakes

- Deciding after a **majority of promises** instead of a majority of **accepts** for the same ballot.
- A proposer **ignoring** a promise that carries a value, or adopting a value that is **not the highest-ballot** one.
- **Non-unique ballots**, or ballots ordered by proposer id before round.
- Choosing quorums that **do not intersect** (for example 2 of 5), or running an **even** number of acceptors expecting extra tolerance.
- **Not persisting** the promise and accepted value (or not waiting for the flush) before replying.
- Counting **duplicate** replies as separate acceptances.
- Expecting Paxos to **guarantee progress**: it guarantees safety, and progress only under calm conditions.
- Believing the **leader** is what makes Paxos safe: safety comes from the acceptors' rules.
- Never testing with **randomised, hostile schedules** (and never checking that the test can fail).

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does single-decree Paxos achieve? | A group agrees on exactly one value that never changes, despite crashes and lossy networks |
| What are the three roles? | Proposer (drives), acceptor (promises and accepts, durable memory), learner (finds out the result) |
| What does phase 1 do? | `Prepare(b)` asks acceptors to promise nothing below `b` and to report their last accepted proposal |
| What does phase 2 do? | `Accept(b, v)` asks acceptors to accept `v`; a majority accepting the same ballot means `v` is chosen |
| Which value goes into phase 2? | The value of the highest-ballot accepted proposal among the promises, else the proposer's own |
| Why is it safe? | Any two majorities share an acceptor; that acceptor reveals an earlier chosen value, and the highest-ballot rule carries it forward |
| How many failures can it survive? | `f` of `2f + 1` acceptors (3 survive 1, 5 survive 2); an even count adds nothing |
| What must acceptors persist? | `promised` and `accepted`, flushed to disk before replying; losing them can choose two values |
| What breaks liveness? | Dueling proposers, heavy loss, too many failures; fix with a leader, random back-off and sound timeouts (FLP says it cannot be guaranteed) |
| What is a ballot? | A unique, totally ordered proposal number, usually `(round, proposer id)` |

## Sources

- [Paxos Made Simple (Lamport)](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf): roles, the two phases and the distinguished proposer
- [Impossibility of Distributed Consensus with One Faulty Process (FLP)](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf): the FLP result
- [The Chubby Lock Service (Burrows)](https://research.google.com/archive/chubby-osdi06.pdf): Chubby uses Paxos
- [Spanner: Google's Globally-Distributed Database](https://research.google.com/archive/spanner-osdi2012.pdf): Paxos groups per shard
- [Consul consensus](https://developer.hashicorp.com/consul/docs/concept/consensus): Consul uses Raft
- [etcd FAQ](https://etcd.io/docs/v3.5/faq/): etcd uses Raft
- [ZooKeeper internals (3.4.4)](https://zookeeper.apache.org/doc/r3.4.4/zookeeperInternals.html): Zab
- [Apache Cassandra: CQL data manipulation](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/dml.html): conditional writes use Paxos

Back to the [part overview](../README.md).
