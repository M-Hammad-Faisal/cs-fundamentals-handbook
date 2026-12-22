# Serverless: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is serverless? | The provider runs and scales the servers; you supply functions and settings |
| What is a cold start? | Extra delay while a new instance is created and initialised |
| When are cold starts common? | Rare traffic and sudden bursts |
| How much concurrency do I need? | Arrival rate times duration |
| What happens at the limit? | Events are throttled, retried or left queued |
| Can an event arrive twice? | Yes, assume at-least-once delivery |
| How is a handler made idempotent? | Unique event id stored in the same transaction as the effect |
| What is a dead-letter queue? | A place for messages that keep failing, to inspect and replay |
| Where does state live? | In a database or object store, never only in the instance |
| When to avoid it? | Steady heavy load, strict latency, long jobs, long-lived connections |

## Pitfalls

- Keeping user data in module-level variables, where it leaks into the next request.
- Assuming an instance will still be there next time, or that a background thread keeps running after the handler returns. Many platforms freeze the instance.
- Judging latency by the mean and missing the cold-start tail.
- Assuming exactly-once delivery.
- Generating the idempotency key inside the handler, so every retry gets a new one.
- Checking for duplicates and writing the effect in two separate steps.

## Self-check

- **What does "serverless" take off your hands, and what remains yours?** Provisioning, patching, scaling and restarting machines go to the provider. Your code, data, permissions, limits, cost and failure handling remain yours.
- **What are the three outcomes when an event arrives at the platform?** Use a warm idle instance, create a new one (cold start), or throttle.
- **Why can low traffic have a higher share of cold starts than high traffic?** Events spaced further apart than the keep-alive period each find no instance.
- **What may safely be kept at module level, and what may not?** Reusable resources such as clients and configuration are safe; per-request or per-user data is not.
- **State the concurrency estimate and what happens to it when a dependency slows down.** Concurrency = arrival rate x duration. Longer duration raises the instances needed in proportion.
- **Why can a concurrency limit be a good thing?** It protects downstream systems such as a database, and caps runaway cost.
- **What is a visibility timeout for?** It hides a message while one worker handles it, and returns it if that worker never acknowledges.
- **Why does deleting after the work give at-least-once delivery?** A crash before the delete causes redelivery, so work is never lost but may repeat.
- **What is a dead-letter queue and what must go with it?** A holding place for messages that keep failing; it needs alerting and a way to replay.
- **Why must the processed id and the effect share a transaction?** Otherwise a crash between the two either loses the effect or repeats it.
- **Why is check-then-act unsafe with many instances?** Two instances can both see "not processed" before either writes.
- **What can you do when the effect is in another company's system?** Send an idempotency key if supported; otherwise keep a status record and accept a small risk of duplicates, or reconcile later.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Functions, Events, Cold Starts And Concurrency](01-functions-events-and-cold-starts.md) · [Queues, Retries And Idempotent Handlers](02-queues-and-idempotent-handlers.md)
