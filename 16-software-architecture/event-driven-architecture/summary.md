# Event-Driven Architecture: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Event against command? | A fact for any listeners; a request to one handler |
| Queue against log? | Removed when consumed; kept and read by offset |
| Common delivery guarantee? | At-least-once |
| Outbox? | Event saved in the same transaction as the data, relayed later |
| Idempotent consumer? | Processing twice has the effect of once |
| Ordering? | Usually only within a partition; key by entity |
| Event sourcing? | Store events, derive state |
| CQRS? | Separate write and read models |
| Saga? | Local transactions plus compensations |
| Choreography against orchestration? | React to events; follow a coordinator |

## Pitfalls

- Publishing directly after a commit and hoping the process does not die.
- Remembering processed IDs in memory, which a restart erases.
- Recording the ID in a separate transaction from the effect.
- Event sourcing a whole system when one part needs history.
- Events such as `RowUpdated` that record a change but not its meaning.
- Editing stored events to fix a bug.

## Self-check

- **How does an event differ from a command?** It reports a fact and has any number of listeners; a command asks one handler to act.
- **What is the difference between a queue and a log?** A queue removes consumed messages; a log keeps them and readers track offsets.
- **What problem does the outbox solve?** Saving data and publishing a message atomically.
- **Why can the outbox still deliver duplicates?** The relay may publish and crash before recording that it did.
- **How does a consumer become idempotent?** By recording each event ID with its effect, or by making the effect naturally repeatable.
- **Where do partitioned brokers usually guarantee order?** Within a partition.
- **What is stored in event sourcing?** The sequence of events; state is derived from it.
- **What is a snapshot, and can it be lost safely?** Saved state at a version; yes, it can be rebuilt.
- **What does an upcaster do?** Converts old event shapes to the current one when read.
- **What does CQRS separate?** The model that changes data from the model that answers queries.
- **Why can a read model be out of date?** It is often updated after the write, asynchronously.
- **How do choreography and orchestration differ?** Services react to events, against one coordinator directing the steps.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Events, Brokers and Reliable Delivery](01-events-brokers-and-reliable-delivery.md) · [Event Sourcing, CQRS and Sagas](02-event-sourcing-cqrs-and-sagas.md)
