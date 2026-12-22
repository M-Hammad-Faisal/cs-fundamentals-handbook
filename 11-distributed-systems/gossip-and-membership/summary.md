# Gossip Protocols and Membership: One-Page Summary

## Key facts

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

## Pitfalls

- Expecting gossip to give consensus: it is eventually consistent, not agreed.
- Last-writer-wins silently dropping a concurrent write.
- Deleting a key without a tombstone, so it comes back from a lagging node.
- Hashing with `key % N` so one node change moves most keys; use a ring.
- A gossip interval or fanout copied from another cluster size.

## Self-check

- **Describe push, pull and push-pull gossip. Which one is best at the start and which at the end?** Push: an informed node sends news to a random peer (good early, when many nodes are uninformed). Pull: a node asks a random peer for news (good late, when most peers are informed). Push-pull does both and is the fastest overall.
- **Why do gossip rounds grow roughly with `log N`, and what does that mean when the cluster grows 100-fold?** In the early phase the informed set roughly doubles per round and in the late phase the uninformed set shrinks quickly, so each phase takes about `log N` rounds. A 100-fold bigger cluster adds only a few rounds (in the table, N from 100 to 10,000 took push-pull from 6.5 to 11.8 rounds).
- **Why does 20% message loss cost only a couple of extra rounds, while a node crash costs nothing extra beyond the wasted attempts?** Redundancy: every node keeps trying every round, so a lost message is just one failed attempt among many. A crashed peer wastes only the attempts that pick it, and the live nodes still find each other.
- **What does raising the fanout buy, and what does it cost?** More peers contacted per round makes the spread faster (fewer rounds), but the number of messages per round, and in total, rises in proportion.
- **What are the S, I and R states in rumour mongering, and what does the parameter `k` control?** S: has not heard it; I: knows it and keeps spreading it; R: knows it but has lost interest. `k` is the average number of wasted pushes before an infective node stops: bigger `k` leaves a smaller residue but sends more messages.
- **Why is a probabilistic stop rule not enough on its own, and what is added to fix it?** The rumour can die out before reaching everyone, leaving a residue of nodes that never heard it. A slower background anti-entropy exchange that compares and repairs state sweeps up what the rumour missed.
- **What is anti-entropy, and why are rumours alone not enough?** Anti-entropy is a periodic exchange in which two nodes compare their data and fix the differences. Rumours spread a message once; a node that was down or missed a message needs the repair loop to catch up.
- **What does last-writer-wins lose, and how can a vector clock detect it?** When two writes are concurrent it keeps one (by timestamp or tie-break) and silently discards the other. A vector clock shows the two writes were concurrent (neither dominates), so both can be kept.
- **What does a store do with concurrent values when it keeps siblings, and who resolves them?** It keeps all values that are not causally dominated, as siblings. The application (or a CRDT merge rule) combines them, and writes the result back with a clock that dominates the siblings.
- **How does a Merkle tree find the differing keys, and why does the cost depend on the number of differences rather than the data size?** Both nodes hash buckets of keys into a tree and compare the roots; if they differ, they compare children and descend only into subtrees whose hashes differ. Identical subtrees are skipped entirely, so the work is about differences times tree depth.
- **Why must a departing node's entry stay as a tombstone for a while, and how does a node that returns beat it?** A stale peer holding an older `up` entry would otherwise hand it back and resurrect the member. A returning node announces itself with a version higher than its tombstone (an incarnation number).
- **While membership views differ, what can go wrong with key ownership, and how do real systems cope?** Two nodes can believe different nodes own a key, so a request may arrive at a non-owner. Systems forward or redirect, retry, and make operations idempotent.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Epidemic Gossip](01-epidemic-gossip.md) · [Anti-Entropy, Merkle Trees and Gossiped Membership](02-anti-entropy-and-membership.md)
