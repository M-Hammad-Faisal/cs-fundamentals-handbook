# Failure Detection

A **failure detector** is the part of a distributed system that guesses which nodes have crashed, using only the messages it receives. The guess is never certain, because a dead node and a slow one look the same from outside. This topic covers heartbeats and timeouts, how to judge a detector, the adaptive phi accrual detector, and SWIM's indirect probing.

## Detailed lessons

- [Heartbeats, timeouts and phi accrual](01-heartbeats-and-phi-accrual.md): the impossibility of perfect detection, fixed timeouts, quality metrics, the jittery-delay simulation, phi accrual, how timeouts are chosen, Chandra-Toueg classes
- [SWIM and indirect probing](02-swim-and-indirect-probing.md): single probe versus ping, ping-req, suspect and confirm, the maths of false positives, incarnation numbers and refutation, piggybacked dissemination

The rest of this page is the concept overview and quick reference.

## 1. The problem: silence is ambiguous

You monitor a server by watching for its **heartbeats**, small "still here" messages sent on a timer. One day they stop. The possible explanations:

- the server **crashed** (power, kernel panic, killed process);
- the server is **alive but stalled** (a long garbage-collection pause, a saturated disk, swapping);
- the **network** between you lost or delayed the messages (congestion, a bad cable, a partition);
- **your own** machine or link is the broken part.

All four produce the same observation: nothing arrives. Imagine standing outside a shop whose lights are off: closed for the day, power cut, or the staff are in the back room? You have to decide whether to wait or go elsewhere, and you can be wrong either way.

In a network with **no upper bound on delay** (an *asynchronous* network) this ambiguity can never be removed. Whatever time limit you choose, a slow-but-alive node can exceed it, and whatever you decide, the evidence for "crashed" and "very slow" is identical until the message finally arrives. So failure detection is **always a compromise**: you choose how often you can afford to be wrong, in which direction, and how quickly you want your answer.

## 2. Two ways to be wrong

| Mistake | Also called | What it costs |
|---|---|---|
| Declaring a healthy node dead | **False positive**, wrong suspicion | The node is evicted, its data re-replicated, its leadership taken, a failover started. All expensive; sometimes harmful if two nodes now both think they are in charge |
| Believing a dead node is alive | **Slow detection**, false negative | Requests keep going to a node that cannot answer; clients wait for timeouts; replicas stay under-replicated |

Make the detector **faster** (a shorter timeout) and it makes more false positives. Make it **safer** and it is slower. No setting does both.

## 3. Heartbeats and how to send them

| Style | Who talks | Notes |
|---|---|---|
| **Push heartbeat** | The monitored node sends "I am alive" every `T` seconds | Simple; the monitor only listens; load grows with the number of monitors |
| **Pull ping** | The monitor asks "are you alive?" and waits for an ack | The monitor controls timing; the ack proves the path works in both directions |
| **Piggybacked** | Liveness is inferred from normal traffic and replies | No extra messages when busy, but silence during idle periods needs a fallback ping |
| **Application-level check** | A request that exercises the real service (a small read or write) | Catches "process is up but cannot serve"; costs more |

A heartbeat from a separate health thread proves only that **the thread** is alive. A service whose main loop is deadlocked can still answer a bare "ping". Check what you actually care about.

## 4. A timeout in one picture

The simplest detector: if no heartbeat has arrived for `timeout` seconds, declare the node dead. The block below draws 10,000 healthy heartbeat gaps (nominal 1 s, with network jitter on both ends of each gap) and counts how many exceed each candidate timeout. Each one would be a false alarm.

```python
import math, random, statistics

rng = random.Random(3)
gaps = sorted(1.0 + rng.expovariate(10) - rng.expovariate(10) for _ in range(10000))   # jitter on both ends of a gap
print(f"gaps: median {gaps[5000]:.2f} s, 99th pct {gaps[9900]:.2f} s, 99.9th pct {gaps[9990]:.2f} s, max {gaps[-1]:.2f} s")
# gaps: median 1.00 s, 99th pct 1.40 s, 99.9th pct 1.59 s, max 1.77 s
print(f"{'timeout':>8} {'false alarms per 10000 beats':>30}")
for timeout in (1.1, 1.2, 1.3, 1.5, 2.0):
    print(f"{timeout:>8.1f} {sum(g > timeout for g in gaps):>30}")
#  timeout   false alarms per 10000 beats
#      1.1                           1817
#      1.2                            671
#      1.3                            239
#      1.5                             33
#      2.0                              0
```

A timeout of 1.1 s (just over the interval) raises a false alarm on almost one beat in five; 1.5 s on about one in 300; 2.0 s never in this sample. But a timeout of 2.0 s also means a real crash takes at least 2 s to notice. That is the trade-off in numbers, and the [lesson](01-heartbeats-and-phi-accrual.md) measures it on a longer trace with proper quality metrics.

## 5. Judging a detector: the quality metrics

| Metric | Meaning | Want |
|---|---|---|
| **Detection time** | From the crash to permanent suspicion | small |
| **Mistake recurrence time** | Time between two wrong suspicions of a healthy node | large |
| **Mistake duration** | How long a wrong suspicion lasts before a heartbeat corrects it | small |
| **Query accuracy** | Fraction of time the answer for a healthy node is "alive" | near 1 |

Two detectors with the same detection time can differ wildly in mistake rate, so compare them on all of them, in an environment like production.

## 6. Choosing a timeout: measure, then add margin

1. Collect real heartbeat gaps (or round-trip times) from the environment where the detector will run.
2. Decide the false-alarm rate you can afford (say one per 1,000 beats) and take that **percentile** of the gaps. Do not assume a normal curve: delays have heavier tails, so the normal formula underestimates.
3. Add margin for pauses your sample may not contain: garbage collection, virtual-machine stalls, noisy neighbours.
4. Re-measure when the network changes, or let the detector adapt.

A common first guess ("3 to 5 times the heartbeat interval") is a starting point to compare against measurements, not a replacement for them.

## 7. Adapting to the network: phi accrual

A fixed timeout is one number for all conditions: too tight when the network is busy, too loose when it is calm. The **phi accrual** detector keeps recent gap statistics and reports a **suspicion level** `phi`: minus the base-10 logarithm of the probability that a healthy node would be this late. Phi 1 means "a 10% chance", phi 2 "1%", phi 8 "one in a hundred million". You set a **threshold**; the equivalent number of seconds follows from what the detector has observed.

```python
def phi(silence, mean, std):
    """Suspicion after `silence` seconds, if healthy gaps are roughly normal with this mean and standard deviation."""
    z = (silence - mean) / std
    return -math.log10(max(0.5 * math.erfc(z / math.sqrt(2)), 1e-300))

print(round(phi(1.5, 1.0, 0.1), 1), round(phi(1.5, 1.0, 0.5), 1))
# 6.5 0.8
```

The same 1.5 s of silence means phi 6.5 (very suspicious) on a regular network with a 0.1 s standard deviation, and 0.8 (shrug) on a jittery network with a 0.5 s deviation. One threshold, two deadlines. Cassandra and Akka are well-known users of this idea (check the documentation of your version for defaults).

## 8. More than one observer: SWIM

A single monitor can be wrong because **its own path** to the target is bad. The **SWIM** protocol asks `k` other members to probe the target for you (**ping-req**), and if nobody reaches it marks it only **suspect**, giving it time to refute with a higher **incarnation number** before it is confirmed dead. The effect on false positives under message loss is dramatic:

```python
for loss in (0.05, 0.10, 0.20):
    single = 1 - (1 - loss) ** 2
    swim = single * (1 - (1 - loss) ** 4) ** 3
    print(f"loss {loss:.2f}: single probe wrongly accuses {single:.1%}, SWIM suspects {swim:.2%}")
# loss 0.05: single probe wrongly accuses 9.8%, SWIM suspects 0.06%
# loss 0.10: single probe wrongly accuses 19.0%, SWIM suspects 0.77%
# loss 0.20: single probe wrongly accuses 36.0%, SWIM suspects 7.41%
```

(`k = 3` helpers; a direct ping needs 2 messages to arrive, an indirect one needs 4.) Each node also probes only one member per period, so the load per node does not grow with the cluster, and the verdicts ride on the probe messages themselves. Details and simulations are in the [second lesson](02-swim-and-indirect-probing.md).

## 9. What the theory says: detector classes

The Chandra and Toueg classification describes detectors by two properties:

- **Completeness:** crashed nodes are eventually suspected (strongly: by every correct node; weakly: by at least one).
- **Accuracy:** healthy nodes are not suspected (strongly: never; weakly: at least one healthy node is never suspected; "eventually": only after some unknown time).

| Class | Plain meaning |
|---|---|
| **P** (perfect) | Never wrong, never misses a crash. Needs synchrony (known delay bounds) |
| **◇P** (eventually perfect) | May be wrong for a while, then correct for ever |
| **S** (strong) | Notices every crash; some healthy node is never suspected by anyone |
| **◇S** (eventually strong) | Same, but only after some unknown time |

Real systems on real networks aim for something like **◇P**: the network is only *eventually* well behaved, so the detector may err for a while. The result usually quoted (hedged) is that a class equivalent to ◇S is enough for consensus when a majority of nodes are correct, which is why consensus protocols such as Raft can use timeouts safely: a wrong suspicion costs time, not correctness.

## 10. Reacting to suspicion: graduated responses

Because every detector can be wrong, a good design **reacts in proportion to confidence** instead of treating "suspected" as "dead":

| Level | Evidence | Reasonable reaction |
|---|---|---|
| **Slow** | A few late heartbeats | Send less new traffic to it; hedge requests to another replica |
| **Suspected** | Direct and indirect probes fail | Stop routing new requests; keep its data and its place in the group |
| **Confirmed dead** | Suspicion timeout passed without refutation | Remove it from the membership; re-replicate; elect a new leader |
| **Rejoined** | Higher incarnation announced | Let it catch up before serving; check for stale data and leadership |

Make the **cheap, reversible** actions early and the **expensive, irreversible** ones late. A leader that is merely suspected must also be **fenced** so that, if it was only paused, it cannot corrupt state when it wakes up (a paused process can wake up still believing it is in charge; the resource must reject its stale writes).

## 11. Where it appears in real systems

Hedged: confirm details against the documentation of the version you run.

- **Cassandra** uses a phi-accrual-style detector on top of gossip to decide which nodes to treat as down.
- **Akka Cluster** documents a phi accrual detector with a configurable threshold.
- **Consul, Serf and memberlist** use a SWIM-derived protocol with indirect probes and suspicion.
- **Kubernetes** sets an unreachable node's `Ready` condition to `Unknown` after missed heartbeats and then, by default, waits 5 minutes before the first eviction request, a graduated reaction in practice.
- **Raft and other consensus systems** use randomised election timeouts as a detector for the leader.
- **Load balancers and service meshes** combine active health checks with passive outlier detection (ejecting a backend after repeated errors), which is application-level detection.

## 12. Common mistakes

- Treating "no heartbeat" as proof of death and taking an irreversible action on one missed beat.
- Copying a timeout from one environment to another.
- Setting the timeout from the average delay rather than a high percentile plus margin for pauses.
- Assuming delays are normally distributed; the real tail is heavier.
- A health check that proves only that a thread is alive, not that the service works.
- One observer, one path: a bad link on the monitor's side condemns healthy nodes.
- Evicting and re-replicating immediately, creating extra load that delays more heartbeats and produces more evictions.
- No hysteresis: a flapping node cycles in and out of the cluster.
- Forgetting fencing: a node declared dead may still be running and writing.
- Expecting a perfect detector instead of designing for mistakes.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Impossibility of Distributed Consensus with One Faulty Process (FLP)](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf): the limit on telling slow from crashed
- [The phi accrual failure detector (Hayashibara et al.)](https://oneofus.la/have-emacs-will-hack/files/HDY04.pdf): the phi definition
- [Akka: phi accrual failure detector](https://doc.akka.io/libraries/akka-core/current/typed/failure-detector.html): configurable threshold
- [Apache Cassandra: Dynamo architecture](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html): gossip with a phi accrual variant
- [Failure detector (Wikipedia)](https://en.wikipedia.org/wiki/Failure_detector): the Chandra and Toueg properties and classes
- [SWIM membership protocol (Das, Gupta, Motivala)](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf): indirect probes, suspicion and dissemination
- [Lifeguard: SWIM-ing with Situational Awareness](https://arxiv.org/pdf/1707.00788): nodes that account for their own slowness
- [HashiCorp memberlist README](https://github.com/hashicorp/memberlist): memberlist is SWIM-based
- [memberlist default configuration](https://raw.githubusercontent.com/hashicorp/memberlist/master/config.go): default number of indirect checks
- [Serf internals: gossip protocol](https://github.com/hashicorp/serf/blob/master/docs/internals/gossip.html.markdown): Serf is SWIM-based
- [Consul gossip](https://developer.hashicorp.com/consul/docs/concept/gossip): Consul uses Serf
- [Kubernetes: nodes](https://kubernetes.io/docs/concepts/architecture/nodes/): node heartbeats, Unknown status and eviction delay
- [In Search of an Understandable Consensus Algorithm (Raft, extended)](https://raft.github.io/raft.pdf): randomised election timeouts
- [Envoy: outlier detection](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier): passive outlier detection

Back to the [part overview](../README.md).
