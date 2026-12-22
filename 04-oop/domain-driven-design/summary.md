# Domain-Driven Design: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is DDD for? | Modelling a complex business in code, in its own words, with rules inside the model. |
| Strategic versus tactical? | Strategic: contexts, language and how parts relate. Tactical: building blocks inside one part. |
| Value object versus entity? | Value object: defined by values, immutable. Entity: defined by identity over time. |
| What is an aggregate root? | The single entry point to a cluster that is one consistency unit; it guards the invariants. |
| How big should an aggregate be? | As small as the invariants allow; refer to others by id. |
| What is a bounded context? | A boundary within which one model and one meaning of each word hold. |
| What does an anti-corruption layer do? | Translates between contexts (or a legacy system) so foreign concepts do not leak in. |
| Domain service versus application service? | Domain: a rule that fits no entity. Application: orchestrates load, call, save, publish. |
| How do rules across aggregates work? | Events and compensating actions give eventual consistency; uniqueness is guarded by storage. |
| When is DDD overkill? | CRUD, reports, tiny systems and generic problems. |

## Pitfalls

- A huge aggregate that every change contends on; keep aggregates small and refer to others by id.
- Publishing a domain event before the save has succeeded, so others react to something that never happened.
- One shared `Customer` model for every team instead of bounded contexts and a translator.
- Using DDD tactics for plain CRUD where there are no real rules.
- Assuming a rule that spans two aggregates can be enforced in one transaction.

## Self-check

- **What is the ubiquitous language and who shares it?** The shared vocabulary of developers and domain experts, used in conversation and in the code (class and method names).
- **What three properties describe a value object?** It is defined by its values (equal when values match), immutable, and self-validating, with no identity.
- **How does an entity differ from a value object?** An entity has an identity that persists while its attributes change; a value object has none and is replaced rather than changed.
- **What is an aggregate root, and why must outside code go through it?** The root is the single object through which an aggregate is accessed. Going through it guarantees the aggregate's invariants are checked on every change.
- **What is an invariant? Give one from the lesson.** A rule that must always hold, such as "an order has at most ten lines" or "a room has no overlapping bookings".
- **Why do aggregates refer to each other by id?** It keeps each aggregate small, so changes do not load or lock unrelated data, and keeps transactions inside one aggregate.
- **What is a domain event, and why is its name in the past tense?** A fact about something that already happened (`OrderPlaced`). It is past tense because it cannot be undone and listeners react to what has occurred, not to a request.
- **Why must events be published only after the change is saved?** If the save fails or rolls back, nobody should hear about an event that did not happen.
- **What problem does the outbox pattern solve that "save then publish" does not?** The crash gap between saving and publishing. The outbox stores the event in the same transaction as the change, so a stored change always has its event waiting to be sent.
- **Why can an outbox relay deliver a message twice, and how do consumers cope?** The relay may publish a row and crash before marking it sent, so it publishes it again after restart (at-least-once delivery). Consumers are idempotent: they record the message id and skip ones they have already handled.
- **What does eventual consistency mean, and when is it used instead of one transaction?** Different aggregates (or services) become consistent after a short delay, via events and compensating actions, instead of being locked together in one transaction. It is used when a rule spans aggregates.
- **What is a bounded context, and why not share one `Customer` class?** A boundary within which one model and vocabulary are consistent. A single shared class would need every team's fields and meanings, and every team would fear changing it.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Modelling the Domain](01-modelling-the-domain.md) · [Events and Bounded Contexts](02-events-and-bounded-contexts.md)
