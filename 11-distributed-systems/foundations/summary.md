# Foundations of Distributed Systems: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Name the three ways a request with no reply could have failed. | The request was lost; the server crashed (or is slow); the server did the work but the reply was lost. |
| What is the difference between crash-stop and Byzantine failures? | A crashed node simply stops; a Byzantine node may keep running but send wrong or malicious messages. |
| Why can't you order events across machines by wall-clock time? | Clocks drift and are adjusted by NTP, so a later event can carry an earlier timestamp. |
| State the Lamport clock rules and the guarantee they give. What is the guarantee's converse, and does it hold? | Increment on every event; send the counter with messages; on receive set `max(own, received) + 1`. Guarantee: `a → b` implies `L(a) < L(b)`. The converse (smaller timestamp means happened-before) does not hold. |
| How does a vector clock detect concurrent updates? | Each process keeps a counter per process; if neither vector dominates the other, neither event knew about the other, so they are concurrent. |
| What is linearisability? | The system behaves like a single copy: each operation takes effect at one instant between its start and end. |
| What does CAP actually say? | During a partition, a system cannot be both linearisable and available on every non-crashed node. |
| What does PACELC add? | Without a partition there is still a trade between latency and consistency. |
| What is the two generals result? | Over a lossy link, no protocol gives both sides certainty of agreement. |
| What is a hybrid logical clock? | The largest physical time seen plus a counter, giving causal order close to real time. |

## Pitfalls

- Using wall-clock timestamps to decide which write is newer.
- Reading `L(A) < L(B)` as proof that A caused B.
- Treating a timeout as proof that the other side did nothing.
- Testing only the failure-free path.
- Reading CAP as "choose two of three"; partitions are not something you opt out of.
- Confusing CAP's C (linearisability) with the C in ACID.
- Assuming `R + W > N` alone gives linearisability.

## Self-check

- **Name the three ways a request with no reply could have failed.** The request was lost; the server crashed (or is slow); the server did the work but the reply was lost.
- **What is the difference between crash-stop and Byzantine failures?** A crashed node simply stops; a Byzantine node may keep running but send wrong or malicious messages.
- **Why can't you order events across machines by wall-clock time?** Clocks drift and are adjusted by NTP, so a later event can carry an earlier timestamp.
- **State the Lamport clock rules and the guarantee they give. What is the guarantee's converse, and does it hold?** Increment on every event; send the counter with messages; on receive set `max(own, received) + 1`. Guarantee: `a → b` implies `L(a) < L(b)`. The converse (smaller timestamp means happened-before) does not hold.
- **How does a vector clock detect concurrent updates?** Each process keeps a counter per process; if neither vector dominates the other, neither event knew about the other, so they are concurrent.
- **Name two ways to resolve conflicting updates.** Last-write-wins (simple, may lose data), application-level merge (such as set union), or CRDTs.
- **What does linearisability require that sequential consistency does not?** It respects real time: an operation that finished before another started must be ordered first.
- **What may causal consistency let two clients disagree about?** The order of concurrent writes.
- **What does eventual consistency promise, and what does it not?** Replicas converge if writes stop; it promises nothing about what you read before then.
- **State CAP accurately.** During a network partition, a replicated system cannot be both linearisable and available on every non-crashed node.
- **What does the "ELC" part of PACELC add?** Even without a partition, stronger consistency costs latency.
- **Why can the two generals never be certain?** The sender of the last message never learns whether it arrived, so any essential message leaves a case where the two decide differently.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Failures, Time and Clocks in Distributed Systems](01-failures-time-and-clocks.md) · [Consistency Models, CAP and Hybrid Clocks](02-consistency-models-cap-and-hybrid-clocks.md)
