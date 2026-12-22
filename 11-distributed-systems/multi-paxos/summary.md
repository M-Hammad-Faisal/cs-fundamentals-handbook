# Multi-Paxos and Paxos Variants: One-Page Summary

## Key facts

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

## Pitfalls

- A new leader that ignores values already accepted in earlier slots.
- Changing membership in one step to a set that does not overlap the old majority.
- Confusing accepted with chosen for a log slot.
- Applying a command twice after a client retry because there is no de-duplication.
- Assuming Paxos and Raft give different guarantees: they give the same ones.

## Self-check

- **Why does Multi-Paxos need only phase 2 for each command once a leader is stable?** Phase 1 (prepare) does not depend on the value, so one prepare with one ballot can cover all slots. The leader keeps its promise from a majority, and each command is a phase 2 for the next free slot, unless a higher ballot appears.
- **What does an acceptor's `Promise` contain in Multi-Paxos, and what does a new leader do with it?** The promise carries the acceptor's accepted proposal for every slot (slot to ballot and value). The new leader takes the highest-ballot value per slot, re-proposes it under its own ballot, and fills gaps below the highest known slot with no-ops.
- **What is a no-op for, and why is it safe to put one in a gap?** A no-op fills a slot where no promise reported a value, so the log has no hole and replicas can move past it. It is safe because any value that could have been chosen in that slot would have been reported by an acceptor in the new leader's majority.
- **How many messages does one command cost for `N` acceptors with a stable leader, and what does a full single-decree run cost?** `2N` messages (`N` accepts and `N` accepted) and one round trip with a stable leader; `4N` and two round trips for a full single-decree run.
- **Why can a stale leader not corrupt the log?** Its `Accept`s carry an old ballot, and the acceptors have promised a higher one, so they refuse; the leader learns it is deposed. Only the acceptors' ballot rule decides what is accepted.
- **Why must a replica stop applying at the first gap?** The state machine is order-sensitive: applying a later slot before an earlier one could give a different state than other replicas. It waits until the missing slot is chosen and known.
- **Name three things Raft makes explicit that Multi-Paxos leaves open.** A strong leader, logs without holes (log matching), an election rule that only up-to-date candidates can win, a specified membership change, and a complete description of snapshots (any three).
- **How does a Raft leader repair a follower whose log disagrees with its own?** The leader sends `AppendEntries` with the previous index and term; the follower refuses if its previous entry differs, the leader backs up one entry at a time until the logs agree, and the follower then deletes its conflicting suffix and takes the leader's entries.
- **Why does Multi-Paxos let a node with an empty log become leader safely?** Phase 1 returns everything the acceptors have accepted, so the leader learns every value that may have been chosen, re-proposes it and patches gaps with no-ops. The safety comes from the acceptors' rules, not from the leader's log being complete.
- **What is the single condition Flexible Paxos relies on?** Every phase 1 quorum must intersect every phase 2 quorum (`q1 + q2 > N` for plain size-based quorums); phase 2 quorums need not be majorities.
- **Why is replacing a 3-node cluster by 3 different nodes in one step unsafe, and how do joint consensus and one-at-a-time changes avoid the problem?** Majorities of the old and the new configuration can be disjoint, so two sets of nodes can decide differently. Joint consensus requires a majority of both during the transition, and one-at-a-time changes guarantee that consecutive configurations' majorities overlap.
- **What exactly is a snapshot, and what is the rule for discarding log entries?** A snapshot is the state machine's state as of a known applied slot (plus the configuration then in force). Entries may be discarded only up to that slot, once the snapshot is durable, and the leader must be able to send the snapshot to followers who need older entries.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Multi-Paxos](01-multi-paxos-log-replication.md) · [Paxos Versus Raft, Membership, Snapshots and Variants](02-paxos-vs-raft-and-variants.md)
