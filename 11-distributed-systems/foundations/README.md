# Foundations of Distributed Systems

Partial failure, unreliable networks and why clocks cannot be trusted. These ideas sit under every other topic in this part.

## Detailed lessons

- [Failures, time and clocks](01-failures-time-and-clocks.md): failure models, a simulated network, Lamport and vector clocks
- [Consistency models, CAP and hybrid clocks](02-consistency-models-cap-and-hybrid-clocks.md): a history checker, CAP and PACELC, the two generals and hybrid logical clocks

The rest of this page is the concept overview and quick reference.

## 1. What makes it different

A program on one machine shares one memory and one clock, and usually fails as a whole. A **distributed system** is several machines that only talk by sending messages. It is like organising a project by post: a letter may be late or lost, and silence does not tell you why.

- **Partial failure:** some parts stop while others carry on.
- **Unreliable network:** messages are lost, delayed, duplicated or reordered.
- **No shared clock:** each machine's time is slightly wrong, differently.

## 2. The unanswered request

You send a request and hear nothing. Was the request lost, is the server dead or slow, or did it do the work and lose the reply? The sender cannot tell these apart. A **timeout** is only a guess.

The safe response is to make repeating harmless (**idempotency**):

```python
balance, seen = 100, set()

def pay(request_id, amount):
    global balance
    if request_id not in seen:
        seen.add(request_id)
        balance -= amount
    return balance

print(pay("r1", 30), pay("r1", 30), pay("r2", 10))
# 70 70 60
```

The retry of `r1` changed nothing. A real service must record the id and the effect together, durably. See [transactions](../transactions/README.md).

## 3. Failure models

| Model | A faulty node... |
|-------|------------------|
| Crash-stop | stops for good |
| Crash-recovery | stops, then returns with only what it saved |
| Omission | drops some messages |
| Timing | answers too late |
| Byzantine | does anything, including lying |

State which model you assume: an algorithm correct for crashes may be wrong for lies. [Failure detection](../failure-detection/README.md) covers how suspicion is formed.

### A retry, done politely

Retrying at once, for ever, can overload a server that is already struggling. Give each attempt a timeout, wait longer after each failure (**exponential backoff**), add randomness (**jitter**) so clients do not retry in step, stop after a limit, and reuse the same request id every time.

```python
print([min(8, 2 ** attempt) for attempt in range(6)])   # seconds, capped at 8, before jitter
# [1, 2, 4, 8, 8, 8]
```

## 4. Time and order

Wall clocks drift and are corrected, so a later event can carry an earlier time. Use a **monotonic** clock to measure durations, and **logical clocks** to order events.

| Clock | Holds | Tells you |
|-------|-------|-----------|
| Wall clock | time of day | roughly when, not the order |
| Monotonic | elapsed time on one machine | durations |
| Lamport | one counter | if a happened before b, then L(a) < L(b) |
| Vector | a counter per process | before, after or concurrent |
| Hybrid logical | physical time and a counter | causal order that stays close to real time |

```python
def lamport_receive(own, received):
    return max(own, received) + 1

print(lamport_receive(3, 9), lamport_receive(9, 3))
# 10 10
```

Vector clocks compare entry by entry. If neither side is at least as large everywhere, the two events are **concurrent**: neither knew of the other.

```python
def happened_before(a, b):
    return all(x <= y for x, y in zip(a, b)) and a != b

print(happened_before((1, 0), (2, 1)), happened_before((2, 0), (1, 1)), happened_before((1, 1), (2, 0)))
# True False False
```

The last two results are both `False`, so `(2, 0)` and `(1, 1)` are concurrent: two edits that a merge rule must reconcile.

## 5. What may a reader see?

Once data has copies, you must choose what reads promise.

| Model | Promise |
|-------|---------|
| Linearisable | behaves like one copy, respecting real time |
| Sequential | one order for everyone, keeping each client's own order |
| Causal | cause is always seen before effect |
| Read your writes, monotonic reads | promises to one client |
| Eventual | copies agree once writes stop |

Stronger promises are easier to program against and need more coordination.

An everyday example: you change your display name, reload, and see the old one because the reload reached a lagging copy. Nothing is broken under eventual consistency, but **read your writes** would have forbidden it. Choose per operation: a like counter can lag, a username claim or an account balance usually cannot.

| Operation | Usually enough |
|-----------|----------------|
| view count | eventual |
| your own profile after editing | read your writes |
| replies under a comment | causal |
| claiming a unique username, taking a lock | linearisable |

## 6. CAP and PACELC

During a network **partition**, a system cannot be both linearisable and available on every working node: it must refuse some requests or serve possibly stale data. **PACELC** adds that with no partition there is still a trade between **latency** and **consistency**. The common slogan "pick two of three" misleads, because you cannot choose to have no partitions.

## 7. What cannot be done

The **two generals** problem: over a link that may lose messages, no finite exchange makes both sides certain they agree. The related **FLP** result concerns [consensus](../consensus/README.md) with crashes and unbounded delays. Real systems do not beat these results; they choose what to sacrifice: retry until heard, decide by majority, or stop until the network heals.

## 8. Common mistakes

- Assuming the network is reliable, instant and unchanging.
- Reading a timeout as "it did not happen".
- Ordering events from different machines by wall-clock time.
- Using a clock that can jump to measure a timeout.
- Saying "consistent" without saying which model.
- Testing only on one healthy machine instead of injecting loss, delay and crashes.

Where this appears: any client calling a service, database replicas, message queues, and mobile apps that sync after being offline.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Time, Clocks, and the Ordering of Events (Lamport)](https://lamport.azurewebsites.net/pubs/time-clocks.pdf): happened-before and logical clocks
- [Logical Physical Clocks (Kulkarni et al.)](https://cse.buffalo.edu/tech-reports/2014-04.pdf): hybrid logical clocks
- [Perspectives on the CAP Theorem (Gilbert and Lynch)](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf): what CAP states
- [Consistency Tradeoffs in Modern Distributed Database System Design (Abadi)](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf): PACELC
- [Jepsen: consistency models](https://jepsen.io/consistency/models): how the consistency models relate
- [Impossibility of Distributed Consensus with One Faulty Process (FLP)](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf): the FLP result
- [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf): vector clocks and merging shopping carts
- [Riak: causal context](https://docs.riak.com/riak/kv/latest/learn/concepts/causal-context/index.html): vector clocks and siblings in Riak
- [Spanner: Google's Globally-Distributed Database](https://research.google.com/archive/spanner-osdi2012.pdf): TrueTime and waiting out clock uncertainty
- [CockroachDB: transaction layer](https://docs.cockroachlabs.com/docs/stable/architecture/transaction-layer): a database using hybrid logical clocks
- [Google Public NTP: leap smear](https://developers.google.com/time/smear): smearing leap seconds

Back to the [part overview](../README.md).
