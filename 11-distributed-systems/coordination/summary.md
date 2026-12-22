# Coordination: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is gossip? | Each node periodically shares what it knows with a few random peers; information reaches all `N` nodes in about `log N` rounds without a central coordinator. |
| How do you detect a failed node? | Heartbeats or probes with a timeout; adaptive detectors (phi accrual) and indirect probing (SWIM) reduce false alarms. |
| Why is a lease alone not safe? | A paused leader can wake after its lease expired and act as if it were still in charge; fencing tokens let storage reject stale leaders. |
| What are fencing tokens? | Numbers that increase with each lease grant; a resource rejects any request carrying a token older than one it has already seen. |
| What do Paxos acceptors promise? | Not to accept any proposal numbered lower than the highest prepare they have promised, and to report any value they already accepted. |
| Why must a proposer adopt a previously accepted value? | It guarantees that once a value is chosen, every later successful proposal carries the same value (safety). |
| How is Multi-Paxos different from single-decree Paxos? | A stable leader skips the prepare phase for later log slots, so each command needs one round trip. |
| Paxos or Raft? | Same guarantees; Raft makes the leader, the log and membership changes explicit, which is why it is easier to implement correctly. |

## Pitfalls

- Treating a lease as safe without fencing tokens: a paused leader wakes up and writes anyway.
- A fixed heartbeat timeout copied from another network.
- Last-writer-wins silently dropping a concurrent write.
- Trusting DNS answers to follow instance changes faster than their TTL allows.
- An acceptor that does not persist its promises, or two proposers sharing a ballot number.
- Reaching for gossip when you actually need consensus on a single value.

## Self-check

- **Why can no failure detector be both perfectly accurate and fast in an asynchronous network?** A slow node and a dead node look the same from outside: both are silent. A short timeout detects crashes quickly but wrongly condemns slow nodes; a long timeout avoids that but detects slowly. You choose a trade-off.
- **Describe push, pull and push-pull gossip. Which one is best at the start and which at the end?** Push: an informed node sends news to a random peer (best early, when many nodes are uninformed). Pull: a node asks a random peer for news (best late, when most peers are informed). Push-pull does both and is the fastest overall.
- **Why do gossip rounds grow roughly with `log N`, and what does that mean when the cluster grows 100-fold?** In the early phase the informed set roughly doubles per round and in the late phase the uninformed set shrinks quickly, so each phase takes about `log N` rounds. A 100-fold bigger cluster adds only a few rounds (in the table, N from 100 to 10,000 took push-pull from 6.5 to 11.8 rounds).
- **What does last-writer-wins lose, and what could detect it?** When two writes are concurrent it keeps one (by timestamp or tie-break) and silently discards the other. A vector clock can detect that the writes were concurrent, so both can be kept and merged.
- **How does phi accrual differ from a fixed timeout, and what does a threshold of 8 mean?** A fixed timeout is one number in seconds. Phi accrual measures how unlikely the current silence is given the recent heartbeat gaps and compares it with a threshold; phi 8 corresponds to about a one in 10^8 chance that a healthy node would be this late. Because it learns from the observed gaps, the equivalent wait in seconds adapts to the network.
- **What are the steps of SWIM's probing, and why is the suspect state useful?** Ping the target; if no ack, ask `k` others to ping it (ping-req, independent paths); if still none, mark it suspect and gossip that; confirm dead only if it does not refute within a grace period. This avoids declaring a healthy node dead because of one lost packet or one bad link.
- **State the three requirements of single-decree consensus and what FLP says about them.** Agreement (no two different values chosen), validity (the chosen value was proposed by someone) and termination (a value is eventually chosen). FLP: with a fully asynchronous network and even one possible crash, no algorithm can guarantee termination, so Paxos keeps safety always and gives up liveness when the network misbehaves.
- **Name the three Paxos roles and give the committee analogy for each.** Proposers suggest values and drive the two phases (members bringing a motion). Acceptors make promises and accept proposals and are the fault-tolerant memory (voters with a notebook). Learners find out which value was chosen (the secretary reading the minutes).
- **What does an acceptor promise in phase 1, and when does it accept in phase 2?** In phase 1 it promises to ignore any ballot lower than the one in the `Prepare`, and reports the last proposal it accepted. In phase 2 it accepts an `Accept(b, v)` only if `b` is at least its current promise. Both are written to disk before replying.
- **Which value must a proposer send in phase 2, and why the **highest**-numbered one?** If any promise reported an accepted value, the value attached to the **highest** ballot among them; otherwise its own value. The highest one is the only one guaranteed to agree with anything already chosen: the acceptor shared with the earlier majority reports a ballot at least as high as the chosen one, and by induction every ballot from the chosen one up to the new one carries the same value.
- **Explain, using quorum intersection, why a value that has been chosen cannot be replaced.** A chosen value was accepted by a majority. Any later proposer needs promises from a majority, which overlaps the first one. The shared acceptor accepted the value before it promised the later ballot (otherwise it would have refused the accept), so its promise reveals the value (or a higher-ballot proposal with the same value) and the proposer must carry it forward.
- **What can go wrong if acceptors do not persist their state, and what if two proposers share a ballot number?** Without persistence an acceptor can forget a promise or an accepted value after a restart, so the shared acceptor no longer carries the information, and a later proposer can get a different value chosen. With a shared ballot number two proposers may both obtain promises for the same ballot and then send different values, so uniqueness (round plus proposer id) is required.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Gossip, Failure Detection, Leases and Service Discovery](01-gossip-failure-detection-leases-and-service-discovery.md) · [Paxos and Multi-Paxos](02-paxos-and-multi-paxos.md)
