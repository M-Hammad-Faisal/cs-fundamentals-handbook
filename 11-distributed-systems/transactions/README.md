# Distributed Transactions and Reliability Patterns

Idempotency, retries, circuit breakers, sagas and the outbox, plus atomic commit: how to keep one business operation correct when it touches several machines.

## Detailed lessons

- [Idempotency, retries, circuit breakers, sagas and the outbox](01-idempotency-retries-and-sagas.md): the everyday patterns for services that call each other
- [Atomic commit and isolation across services](02-atomic-commit-and-isolation-across-services.md): two-phase and three-phase commit under crashes and partitions, and what sagas do not isolate

The rest of this page is the concept overview and quick reference.

## 1. The problem

Inside one database, a [transaction](../../05-databases/transactions-acid/README.md) gives all-or-nothing for free. Now let "place an order" touch an orders service, a payment provider and a warehouse, each with its own storage. No single `COMMIT` covers them, and any message can be lost.

Imagine booking a holiday by post: flight, hotel and car from three companies. A letter may never arrive, and no reply does not mean no booking.

## 2. The unanswered request

When a call times out, there are several possibilities and the caller cannot tell them apart:

| What happened | Work done? |
|---------------|-----------|
| The request was lost | No |
| The server crashed while working | Maybe partly |
| The reply was lost | Yes |
| The server is just slow | Not yet, but it may still finish |

So the caller retries, and the receiver must cope with seeing the same request twice.

## 3. Idempotency

An operation is **idempotent** if doing it twice equals doing it once. Make any operation idempotent by giving it an ID and remembering which IDs are done.

```python
done, balance = set(), 100

def withdraw(request_id, amount):
    global balance
    if request_id not in done:
        done.add(request_id)
        balance -= amount
    return balance

print(withdraw("r1", 30), withdraw("r1", 30), withdraw("r2", 30))
# 70 70 40
```

In a real service the ID check and the change happen in **one database transaction**, backed by a unique constraint.

## 4. Retries and circuit breakers

| Tool | What it does | Guards against |
|------|--------------|----------------|
| Timeout | Stop waiting | A call that hangs for ever |
| Retry with exponential backoff | Wait longer each time | Short failures |
| Jitter | Randomise the wait | Everyone retrying at once |
| Retry limit or budget | Cap the extra traffic | Retry storms |
| Circuit breaker | Stop calling a failing dependency for a while | Wasting threads and slowing recovery |

The waiting times before jitter double up to a cap:

```python
print([min(5.0, 0.1 * 2 ** n) for n in range(8)])
# [0.1, 0.2, 0.4, 0.8, 1.6, 3.2, 5.0, 5.0]
```

## 5. Three ways to coordinate

| Approach | Idea | You get | You pay |
|----------|------|---------|---------|
| Two-phase commit | Everyone votes, then one decision | All-or-nothing | Blocking if the coordinator is lost |
| Saga | Local transactions, undone by compensations | Availability, no long locks | No isolation; you write the undo logic |
| Outbox | Save data and the event in one local transaction | No lost events | Delivery is at-least-once |

## 6. Two-phase commit in one picture

```text
coordinator          participants
   |---- prepare ------->|   write "yes" to disk, keep locks
   |<------ yes ---------|
   write "commit" to disk        <- the decision is made here
   |---- commit -------->|   apply, release locks
```

A participant that has voted yes is **in doubt** until it hears the decision. Three-phase commit adds a pre-commit round to avoid waiting, but a network partition can make it decide both ways, so it is rarely used. Systems that need atomic commit at scale usually replicate the coordinator's decision with [consensus](../consensus/01-consensus-and-raft.md).

What each crash means:

| Crash happens | Outcome after recovery |
|---------------|------------------------|
| A participant, before voting | The transaction aborts |
| A participant, after voting yes | It restarts in doubt and asks for the decision |
| The coordinator, before writing a decision | It aborts on restart; participants wait until then |
| The coordinator, after writing a decision | It re-sends the same decision |

## 7. Sagas and their isolation gap

A saga runs steps one by one; on failure it runs **compensations** in reverse. Every step is visible as soon as it commits, so others can act on data that is later undone. Countermeasures:

- **Pending states:** show tentative data as not yet usable.
- **Commutative compensations:** add back 30, do not restore "the old balance".
- **Version checks:** re-check before acting on something read earlier.
- **Order steps** so irreversible ones come last.

A saga has two styles: **orchestration** (one coordinator directs the steps, easier to follow) and **choreography** (services react to each other's events, looser coupling but harder to trace).

## 8. The outbox and exactly-once

"Write to my database, then publish a message" can fail between the two. Write the message into an **outbox table** in the same transaction, and let a relay publish it. The relay may publish twice, so consumers deduplicate.

A failing network gives you a choice between possibly losing a message and possibly repeating it. What you can build is **at-least-once delivery plus idempotent processing**, which has the effect of exactly once.

## 9. Choosing

| Situation | Reasonable first choice |
|-----------|------------------------|
| All data fits in one database | A normal transaction; do not distribute |
| Long business process across services | Saga, orchestrated |
| Publish an event after a change | Outbox |
| Calling a third-party API | Idempotency key, timeout, bounded retries |
| Shards of one database product | Its built-in distributed transactions |

## 10. Common mistakes

- Creating a new idempotency key on each retry.
- Retrying at every layer, so attempts multiply.
- Treating a timeout as "it failed".
- Expecting a saga to hide its intermediate steps.
- Compensations that are not safe to run twice.
- Publishing to a broker and writing to the database as two unrelated steps.

These patterns appear in payment APIs, order pipelines, queue consumers, workflow engines and service meshes.

Start with lesson 01, then lesson 02 for what happens when a coordinator dies.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does idempotent mean, and which of `SET x=5` and `x += 5` is idempotent? | Doing it twice equals doing it once; `SET x=5` is idempotent, `x += 5` is not. |
| How does an idempotency key work, and who generates it? | The client creates one unique key per logical operation and sends it on every retry; the server stores the result under the key and returns it instead of repeating the work. |
| Why add jitter to exponential backoff? | Without jitter all clients retry at the same instants, producing synchronised bursts; randomising spreads the load. |
| Describe the three circuit breaker states. | Closed (normal, counting failures), open (reject immediately during a cool-down), half-open (allow one trial; success closes, failure re-opens). |
| What is a saga, and what is a compensating action? | A sequence of local transactions across services; if one fails, compensating actions undo the earlier steps (for example refund a charge). |
| What does the outbox pattern solve? | Losing an event between the database write and the publish, by saving both in one local transaction. |
| Why can two-phase commit block? | A participant that voted yes must hold its locks until it learns the decision. |
| What goes wrong with three-phase commit? | In a network partition the two sides can decide differently. |
| What isolation does a saga give? | None by itself; use pending states, commutative updates or version checks. |

## Sources

- [Stripe API: idempotent requests](https://docs.stripe.com/api/idempotent_requests): idempotency keys
- [AWS Builders' Library: timeouts, retries and backoff with jitter](https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter): backoff, jitter and retry amplification
- [PostgreSQL: PREPARE TRANSACTION](https://www.postgresql.org/docs/current/sql-prepare-transaction.html): prepared transactions keep their locks
- [Spanner: Google's Globally-Distributed Database](https://research.google.com/archive/spanner-osdi2012.pdf): two-phase commit over Paxos groups
- [CockroachDB: transaction layer](https://docs.cockroachlabs.com/docs/stable/architecture/transaction-layer): atomic commit across ranges
- [Percolator (Peng and Dabek)](https://research.google.com/pubs/archive/36726.pdf): the primary lock as commit point

Back to the [part overview](../README.md).
