# Gossip Protocols and Membership

**Gossip** is how a large cluster shares small facts, such as "who is in the cluster" and "who looks dead", without any machine in charge: every node regularly tells a few random peers what it knows, and the facts spread like a rumour. This topic covers the gossip styles, why they scale, how nodes repair differences, and how a gossiped membership list drives where data lives.

## Detailed lessons

- [Epidemic gossip](01-epidemic-gossip.md): push, pull and push-pull simulation, rounds against cluster size, message loss, crashes, fanout, rumour-mongering stop rule and its cost
- [Anti-entropy and membership](02-anti-entropy-and-membership.md): last-writer-wins and its lost write, vector clocks and siblings, Merkle-tree repair, gossiped membership views, tombstones and the consistent-hash ring

The rest of this page is the concept overview and quick reference.

## 1. The problem: knowing things without a boss

A cluster of 2,000 servers needs shared knowledge: which servers exist, which are healthy, what version of the configuration is current, how loaded each one is. The obvious design is a central **registry** that everyone asks. It works until the registry is slow, overloaded or down; then the whole cluster is blind.

The alternative is for the knowledge to live **in the nodes themselves** and to travel between them. Picture office gossip: nobody is in charge, everyone talks to a few colleagues each day, and important news reaches the whole company within days even if some people are on holiday. In computing, this is a **gossip protocol** (or **epidemic protocol**, because the maths matches an infection spreading through a population).

What you give up is **instant, exact agreement**. What you gain is a design with no single point of failure, constant work per node and fast spread.

## 2. The core loop

Every node repeats the same tiny loop on a timer (the **gossip interval**, often a second or less; tuned per system):

1. Pick one (or a few) peers **at random**.
2. Exchange information with them.
3. **Merge** what you received into what you know.

That is all. The next block simulates it for the push-pull style: every round each node swaps with one random peer, and anyone who meets an informed node becomes informed.

```python
import math, random

def rounds_to_all(n, seed=1):
    """Push-pull gossip: each round every node swaps with one random peer. Returns rounds until all know."""
    rng = random.Random(seed)
    knows = [False] * n
    knows[0] = True
    rounds = 0
    while not all(knows):
        rounds += 1
        before = list(knows)
        for i in range(n):
            j = rng.randrange(n)
            if before[i] or before[j]:
                knows[i] = knows[j] = True
    return rounds

for n in (100, 1000, 10000):
    print(n, rounds_to_all(n), round(math.log2(n), 1))
# 100 6 6.6
# 1000 9 10.0
# 10000 12 13.3
```

The cluster grew a hundredfold and the rounds only doubled (6 to 12): **logarithmic growth**. That is the central selling point, and the [first lesson](01-epidemic-gossip.md) measures it carefully.

## 3. Three styles of exchange

| Style | What a node does | Strength | Weakness |
|---|---|---|---|
| **Push** | Tells its peer what it knows | Fast while few nodes know | The tail is slow: the last uninformed nodes are rarely picked |
| **Pull** | Asks its peer "anything new?" | Fast when most nodes know | Slow start: asking an uninformed peer finds nothing |
| **Push-pull** | Both, in one exchange | Fastest overall | Larger messages |

Rule of thumb: push-pull by default. It needs roughly half the rounds of push alone in the simulations of the lesson.

## 4. Why it takes only about log N rounds

Early on, each informed node tells one new node per round, so the informed set **doubles** every round: 1, 2, 4, 8, ... That phase takes about `log2 N` rounds to reach most of the cluster. Late in the process most peers are informed, so an uninformed node asking a random peer almost always gets the news, and the number of uninformed nodes **collapses** quickly (with pull or push-pull it roughly squares each round, like 1% then 0.01%). Two phases of about `log N` each, with no coordinator to fail.

Practical numbers to remember: with one exchange per round, a 1,000-node cluster is fully informed in about 9 to 10 rounds, 10,000 nodes in about 12. If a round is one second, that is seconds, not minutes.

It is also **robust**: if a fifth of the messages are lost the spread costs about two extra rounds, and crashed nodes only waste the attempts aimed at them.

## 5. Gossip state, not events: the merge rule

In practice nodes do not gossip "event happened". They gossip **state with a version**: "node C: version 2, left". Peers keep, per item, the entry with the **higher version**. For the merge to be safe in a system with duplicated, reordered and repeated messages it must be:

- **Commutative:** merging A with B gives the same as merging B with A.
- **Associative:** the grouping of merges does not matter.
- **Idempotent:** merging the same thing twice changes nothing.

```python
def merge(a, b):
    """Merge two views name -> (version, state): keep the higher version."""
    out = dict(a)
    for k, v in b.items():
        if k not in out or v > out[k]:
            out[k] = v
    return out

x = {"A": (1, "up"), "B": (2, "left")}
y = {"B": (1, "up"), "C": (1, "up")}
z = {"C": (2, "left")}
print(merge(x, y) == merge(y, x))                              # True
print(merge(merge(x, y), z) == merge(x, merge(y, z)))          # True
print(merge(x, x) == x)                                        # True
print(sorted(merge(merge(x, y), z).items()))                   # [('A', (1, 'up')), ('B', (2, 'left')), ('C', (2, 'left'))]

def bad(a, b):                                                 # adds counters: NOT idempotent
    return {k: a.get(k, 0) + b.get(k, 0) for k in set(a) | set(b)}

def good(a, b):                                                # takes the maximum: idempotent
    return {k: max(a.get(k, 0), b.get(k, 0)) for k in set(a) | set(b)}

print(bad({"n": 3}, {"n": 3}), good({"n": 3}, {"n": 3}))       # {'n': 6} {'n': 3}
```

The property matters because gossip **delivers the same fact many times, by many paths, in any order**. A merge that double-counts (the `bad` function) corrupts state; a "take the higher version / maximum / union" merge is immune. Structures built from such merges are called **CRDTs** (conflict-free replicated data types).

## 6. Rumour mongering and anti-entropy

Gossip systems usually run two layers:

| Layer | Purpose | Cost | Guarantee |
|---|---|---|---|
| **Rumour mongering** | Spread **new** information quickly; a node stops pushing a rumour after it has hit informed peers a few times | Cheap, bursty | Probabilistic: a small fraction of nodes can miss it |
| **Anti-entropy** | Slow background **repair**: two nodes compare their whole state (or a digest) and fix differences | Steady, higher | Eventually every pair agrees |

Think of fire alerts: the fast one is the alarm that goes round the building; the slow one is the end-of-day roll call that finds anyone who slept through it. To keep comparing cheap, repair compares **digests**: a version per key, or a **Merkle tree** (a tree of hashes in which equal subtrees are skipped), so the cost follows the number of differences, not the amount of data. See the [second lesson](02-anti-entropy-and-membership.md).

## 7. When two copies disagree

Repair raises the question of which copy wins:

| Rule | Behaviour | Danger |
|---|---|---|
| **Last-writer-wins** | Higher timestamp wins | A concurrent write is silently lost; skewed clocks pick the winner |
| **Higher version, id tie-break** | Deterministic winner | Same loss if two writers are concurrent |
| **Vector clocks + siblings** | Keep concurrent values; the client or app merges | More metadata, resolution logic |
| **CRDT merge** | A merged value by construction | Only for data shaped as a CRDT |

Pick LWW only where losing a concurrent write is harmless (caches, "last seen").

## 8. Membership: gossip's most common job

The **membership list** says who is in the cluster and in what state (`up`, `suspect`, `left`, `down`). Each node keeps a copy, each entry has a version, and merging is the "higher version wins" rule above. Rules that matter:

- A departure is recorded as a **tombstone** (a higher-version `left` entry), not by deleting the entry; otherwise a stale peer reintroduces the node.
- A node that returns announces a still higher version (an **incarnation number**).
- The list feeds the **consistent-hash ring** that decides which node owns which key. While views differ, two nodes may disagree about an owner for a few rounds, so requests are forwarded or retried and operations are made idempotent.

Who decides that a node is down? That is **failure detection**, a related topic: see [failure detection](../failure-detection/README.md). The detector produces suspicions; gossip disseminates them.

## 9. Gossip or consensus?

| Question | Gossip | Consensus (Raft, Paxos, etcd, ZooKeeper) |
|---|---|---|
| Agreement | Eventual: all nodes converge soon | Exact: one history everyone agrees on |
| Scale | Thousands of nodes | A small group (3 to 7 voters) |
| During a partition | Both sides keep working and may diverge | The minority side stops (safety over availability) |
| Cost per node | Small, constant | A majority round trip per write |
| Suits | Membership, failure rumours, load statistics, caches | Leader election, locks, configuration, ownership |

If being wrong for a few seconds is harmless, gossip is enough. If two nodes believing different things causes damage (two leaders, two owners of one shard), decide through consensus. A frequent architecture combines them: gossip notices that a node looks dead; a consensus-backed coordinator decides what to do about it. See [consensus and Raft](../consensus/01-consensus-and-raft.md).

## 10. The tuning knobs

| Knob | Raise it and... |
|---|---|
| **Gossip interval** (time per round) | ...slower spread, less traffic |
| **Fanout** (peers per round) | ...faster spread, proportionally more messages |
| **Payload cap** (items per message) | ...fewer rounds for big updates, bigger packets |
| **Stop rule** `k` (rumour mongering) | ...smaller residue of missed nodes, more messages |
| **Repair period** | ...longer window of divergence, less repair load |

Convergence time is about `rounds * interval`, so estimate it for your cluster size and compare it with how stale a view you can tolerate.

## 11. Where gossip appears in real systems

Hedged: always check the documentation of the version you run.

- **Cassandra** gossips membership and node state, and repairs replica differences with Merkle-tree-based anti-entropy.
- **Consul and Serf** build on a SWIM-style gossip library for membership and failure detection.
- **Dynamo-style stores** use gossip for membership and Merkle trees plus versioning to repair replicas.
- **Cluster software** can share health and load summaries by gossip so every node has recent hints without a central database.
- **Peer-to-peer and blockchain networks** use gossip-like flooding to relay transactions and blocks.

## 12. Common mistakes

- Expecting gossip to tell you **when** everyone knows. It gives a probabilistic bound, not a confirmation.
- Using gossip for facts that must be exact (who holds the lock).
- A merge that is not idempotent (adding counters), so duplicated messages corrupt state.
- Deleting entries instead of writing tombstones, so departed members reappear.
- Last-writer-wins for data where concurrent writes matter.
- Never repairing: rumours alone leave a residue, and a node that was down misses everything.
- Leaving interval and fanout at defaults without computing convergence time for your cluster size.
- Ignoring the window of disagreement: routing decisions during convergence need forwarding, retries and idempotency.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|---|---|
| What is gossip? | Each node periodically exchanges state with a few random peers and merges it, so facts spread without a coordinator |
| How fast does it spread? | About `log N` rounds: 10 to 10,000 nodes costs only a few more rounds |
| Push, pull or push-pull? | Push is quick early and slow late, pull the reverse; push-pull is fastest and the default choice |
| How does it cope with loss and crashes? | Gracefully: redundancy means a lost message or a dead peer only wastes one attempt |
| What does fanout trade? | Higher fanout gives fewer rounds but proportionally more messages |
| What is the stop rule in rumour mongering? | An infective node loses interest after about `k` pushes to already-informed peers; larger `k` leaves a smaller residue at more message cost |
| What is anti-entropy? | A background exchange that compares state (or digests such as Merkle trees) and repairs differences, covering what rumours missed |
| What must a gossip merge be? | Commutative, associative and idempotent, such as take-higher-version, max or union |
| What does last-writer-wins lose? | Concurrent writes; vector clocks can detect them so siblings or a CRDT merge can keep both |
| Gossip or consensus? | Gossip for fuzzy, large-scale facts (membership, load); consensus for exact ones (leader, lock, ownership) |

## Sources

- [SWIM membership protocol (Das, Gupta, Motivala)](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf): gossip-style dissemination and incarnation numbers
- [memberlist default configuration](https://raw.githubusercontent.com/hashicorp/memberlist/master/config.go): LAN gossip interval
- [Serf internals: gossip protocol](https://github.com/hashicorp/serf/blob/master/docs/internals/gossip.html.markdown): Serf gossip is based on SWIM
- [Apache Cassandra: Dynamo architecture](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html): gossip and Merkle-tree repair
- [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf): gossip membership, Merkle trees and versioning
- [Ethereum consensus specs: networking](https://raw.githubusercontent.com/ethereum/consensus-specs/master/specs/phase0/p2p-interface.md?plain=1): a blockchain that spreads blocks by gossip

Back to the [part overview](../README.md).
