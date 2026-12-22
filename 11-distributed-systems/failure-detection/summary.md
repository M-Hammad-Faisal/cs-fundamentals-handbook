# Failure Detection: One-Page Summary

## Key facts

| Question | Answer |
|---|---|
| Why can't a detector be perfect? | A crashed node and a slow or unreachable one look identical; on an asynchronous network any timeout can be exceeded by a slow node |
| What are the two mistakes? | False positive (healthy node declared dead) and slow detection (dead node still trusted) |
| What does a longer timeout trade? | Fewer false alarms for a longer wait before a real crash is noticed |
| Which metrics judge a detector? | Detection time, mistake recurrence time, mistake duration and query accuracy |
| How do you choose a timeout? | Measure real gaps, take a high percentile for the affordable false-alarm rate, add margin for pauses, re-measure or adapt |
| What is phi accrual? | A suspicion level `-log10(P(healthy node this late))` computed from recent gaps; you set a threshold and it adapts the deadline to the network |
| What does SWIM add? | Indirect probes through `k` helpers, a suspect stage with refutation by incarnation number, and gossip piggybacked on probes |
| Why is SWIM's load constant per node? | Each node probes one random member per period, so a crashed node is first probed after about 1.6 periods at any cluster size |
| What does "eventually perfect" (◇P) mean? | The detector may err for an unknown time, then never again; this is what real networks can support |
| How should a system react to suspicion? | Gradually: cheap reversible steps first (stop routing), irreversible ones (re-replicate, elect) only after confirmation, with fencing |

## Pitfalls

- Believing a failure detector can be both perfectly accurate and fast.
- A fixed heartbeat timeout copied from another network.
- Declaring a node dead after one lost packet instead of suspecting it first.
- Ignoring that slow and dead look the same from outside.
- Reacting to a suspicion with expensive recovery before it is confirmed.

## Self-check

- **Why can no failure detector be both perfectly accurate and fast in an asynchronous network?** A slow node and a dead node look the same from outside: both are silent. A short timeout detects crashes quickly but wrongly condemns slow nodes; a long timeout avoids that but detects slowly. With unbounded delays there is always a delay longer than any timeout.
- **What are the two kinds of mistake a detector can make, and what does each cost?** A false positive (a healthy node declared dead) triggers evictions, re-replication or elections; slow detection or a missed failure keeps sending requests to a dead node.
- **Name three quality metrics for a detector and what each measures.** Detection time `T_D` (crash to permanent suspicion), mistake recurrence time `T_MR` (time between wrong suspicions), mistake duration `T_M` (how long a wrong suspicion lasts), query accuracy (fraction of time the answer is right).
- **What happens to a fixed timeout when the network gets slower, and what is the cost of choosing a very long one?** It produces many false alarms (313 in 5,000 heartbeats with a 1.5 s timeout in the simulation). A very long timeout is safe from false alarms but is always the minimum time to notice a real crash, even when the network is calm.
- **How does phi accrual differ from a fixed timeout, and what does a threshold of 8 mean?** A fixed timeout is one number of seconds. Phi accrual measures how unlikely the current silence is given the recent gaps and compares that with a threshold; phi 8 corresponds to about a one in 10^8 chance that a healthy node would be this late. Because it learns from observed gaps, the equivalent wait in seconds adapts to the network.
- **Why is the normal-distribution formula optimistic when choosing a timeout, and what should you do instead?** Real delays have heavier tails than a normal curve, so a timeout computed from `mean + z * std` produces more false alarms than predicted (29 versus 5 in the simulation). Use the empirical percentile of measured gaps from the real environment, add margin for pauses, and re-measure or use an adaptive detector.
- **What is wrong with declaring a node dead after one failed ping over one path?** The failure may be the prober's own link or one lost packet, not the target's crash. At 10% loss about 19% of probes of a healthy node fail (two messages must both arrive), so healthy nodes would be evicted constantly.
- **List SWIM's steps from the first ping to the verdict.** Ping a random member; if no ack, ask `k` helpers to ping-req it; if any helper gets an ack, the node is alive; if none, mark it suspect and spread that; confirm dead if no refutation arrives before the suspicion timeout.
- **Why does an indirect probe via a helper need four messages to succeed, and what does that do to the failure probability?** Request to the helper, the helper's ping, the target's ack, and the helper's report back must all arrive: `(1-p)^4`. A path therefore fails more often than a direct ping, but several independent helpers together fail much less often (`(1 - (1-p)^4)^k`).
- **Why does SWIM's load per node not grow with the cluster size, and how soon is a crashed node first probed?** Each node probes one member per period, whatever `N` is. The chance some member probes a given node in a round is about `1 - 1/e`, so a crashed node is first probed after about 1.6 rounds on average at any size.
- **What is an incarnation number, who may change it, and how does it let a falsely suspected node recover?** A counter owned by the member itself that increases only by its own action. A suspected member that hears the accusation announces `alive` with an incarnation above the suspicion's, which overrides it everywhere.
- **Why does `suspect(i)` override `alive(i)` but `alive(i)` not override `suspect(i)`?** A stale "alive" must not hide fresh bad news, so equal-incarnation `suspect` wins over `alive`. Only the node itself can issue a higher incarnation, which is the proof that its "alive" is newer than the accusation.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Heartbeats, Timeouts and the Phi Accrual Detector](01-heartbeats-and-phi-accrual.md) · [SWIM](02-swim-and-indirect-probing.md)
