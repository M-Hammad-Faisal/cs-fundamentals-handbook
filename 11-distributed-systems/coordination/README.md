# Coordination: Gossip, Failure Detection, Leases and Paxos

How a cluster learns who is alive and who is in charge: gossip protocols, failure detectors, leases with fencing tokens, service discovery, and Paxos, the classic consensus algorithm that Raft was designed to make understandable.

## Detailed lessons

- [Gossip, Failure Detection, Leases and Service Discovery](01-gossip-failure-detection-leases-and-service-discovery.md)
- [Paxos and Multi-Paxos: Agreement from First Principles](02-paxos-and-multi-paxos.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
