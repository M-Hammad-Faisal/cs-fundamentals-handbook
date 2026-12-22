# Distributed Transactions and Reliability Patterns: One-Page Summary

## Key facts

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

## Pitfalls

- Retrying without backoff, which turns a small outage into a retry storm.
- Retrying a non-idempotent call (a charge) with no idempotency key.
- Compensations that can fail or that are not idempotent.
- Updating the database and then publishing the event in a separate step with no outbox.
- Assuming exactly-once delivery exists.
- Replying "yes" before the vote is safely on disk.
- Letting a participant that voted yes abort on its own after a timeout.
- Believing 3PC is simply "2PC without blocking".

## Self-check

- **What does idempotent mean, and which of `SET x=5` and `x += 5` is idempotent?** Doing it twice equals doing it once; `SET x=5` is idempotent, `x += 5` is not.
- **How does an idempotency key work, and who generates it?** The client creates one unique key per logical operation and sends it on every retry; the server stores the result under the key and returns it instead of repeating the work.
- **Why add jitter to exponential backoff?** Without jitter all clients retry at the same instants, producing synchronized bursts; randomising spreads the load.
- **Describe the three circuit breaker states.** Closed (normal, counting failures), open (reject immediately during a cool-down), half-open (allow one trial; success closes, failure re-opens).
- **What is a saga, and what is a compensating action?** A sequence of local transactions across services; if one fails, compensating actions undo the earlier steps (for example refund a charge).
- **What problem does the outbox pattern solve?** It makes "update the database and publish an event" atomic by writing the event into the same local transaction, with a relay delivering it at-least-once.
- **What is the commit point in 2PC?** The coordinator durably writing its decision.
- **What does "in doubt" mean?** A participant has voted yes and does not yet know the outcome; it must keep its locks.
- **What does a recovering coordinator do if its log has no decision?** It aborts.
- **When can participants finish 2PC without the coordinator?** When one of them knows the decision, or one has not voted yet.
- **What does 3PC's pre-commit phase make possible?** Surviving participants can infer whether commit was possible and finish without the coordinator.
- **Why does a partition break 3PC?** Each side applies the timeout rule to different information, and unreachable looks like crashed.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Idempotency, Retries, Circuit Breakers, Sagas and the Outbox](01-idempotency-retries-and-sagas.md) · [Atomic Commit and Isolation Across Services](02-atomic-commit-and-isolation-across-services.md)
