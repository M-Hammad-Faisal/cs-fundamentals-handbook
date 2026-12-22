# Consensus: One-Page Summary

## Key facts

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

## Pitfalls

- Even-sized clusters (4 nodes tolerate no more failures than 3).
- Skipping the log up-to-date check when voting (the experiment shows it breaks safety).
- Serving reads from a leader that has been partitioned away without confirming leadership.
- Building your own consensus protocol instead of using a proven implementation.
- Committing an old-term entry by counting replicas.
- Serving reads from "the leader" without confirming leadership.
- Truncating the log past the applied index, or forgetting to store the snapshot's last term.

## Self-check

- **What are agreement, validity and termination?** Agreement: no two nodes decide differently; validity: the decided value was proposed by some node; termination: a decision is eventually reached.
- **What does the FLP result say, and how do real algorithms respond?** In a fully asynchronous system with even one crash, no deterministic algorithm can always terminate. Real algorithms keep safety always and give up liveness during bad network periods (using timeouts and randomisation to make progress likely).
- **What is a term, and why does a higher term always win?** A term is a numbered epoch with at most one leader; a node seeing a higher term knows its information is stale and steps down.
- **List the steps of a Raft election.** A follower times out, increments its term, becomes a candidate, votes for itself, requests votes; nodes grant one vote per term to an up-to-date candidate; a majority makes it leader, which sends heartbeats.
- **When is a log entry committed?** When the leader has stored it on a majority of nodes (and, directly, for an entry of its own term); it then applies it and followers learn the commit index.
- **Why can a minority partition not make progress, and why is that desirable?** It cannot gather a majority of votes or acknowledgements, so it cannot elect a leader or commit; this prevents two sides of a partition from making conflicting decisions (split brain).
- **Why is "stored on a majority" not enough to commit an entry from an earlier term?** A server with a newer last term but without the entry can still win an election and overwrite it.
- **What does a new leader's no-op achieve?** It gives the leader a current-term entry to commit, which commits everything before it and tells the leader the true commit index.
- **What must a snapshot record besides the state?** The index and term of the last entry it covers, and the membership configuration at that point.
- **When does a leader send a snapshot instead of entries?** When the follower needs entries that the leader has already discarded.
- **Why add a new server as a learner first?** So it can catch up without counting towards majorities and stalling commits.
- **What problem does pre-vote solve?** A cut-off or removed server raising its term and forcing a healthy leader to step down.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Consensus and Raft](01-consensus-and-raft.md) · [Raft in Depth](02-raft-commit-snapshots-membership-reads.md)
