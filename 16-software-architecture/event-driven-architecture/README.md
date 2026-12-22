# Event-Driven Architecture

Parts of a system communicate by announcing what has happened. It loosens coupling in time and knowledge, and asks you to handle delay, duplicates and order.

## Detailed lessons

- [Events, brokers and reliable delivery](01-events-brokers-and-reliable-delivery.md): events and commands, queues and logs, the outbox, idempotent consumers and ordering
- [Event sourcing, CQRS and sagas](02-event-sourcing-cqrs-and-sagas.md): storing history, building read models and coordinating multi-step processes

The rest of this page is the concept overview and quick reference.

## 1. The idea

A phone call needs both people at once. A notice board does not: you pin a note, and whoever cares reads it later, including people you have never met. An event-driven system works like the board.

```text
orders --OrderPlaced--> [ broker ] --> billing
                                   --> email
                                   --> analytics  (added later; orders unchanged)
```

## 2. Events and commands

A **command** (`SendInvoice`) asks one handler to act and may be refused. An **event** (`OrderPlaced`) records a fact in the past tense for any number of listeners.

```python
subscribers = {}

def subscribe(kind, handler):
    subscribers.setdefault(kind, []).append(handler)

def publish(kind, data):
    return [handler(data) for handler in subscribers.get(kind, [])]

subscribe("OrderPlaced", lambda d: f"bill {d}")
subscribe("OrderPlaced", lambda d: f"email {d}")
print(publish("OrderPlaced", "o1"))
# ['bill o1', 'email o1']
print(publish("OrderShipped", "o1"))
# []
```

This in-process version calls listeners immediately and loses everything on a crash. A broker adds storage and independence.

## 3. What delivery really gives you

Many setups are **at-least-once**: a message is not lost, but may arrive again. So consumers must be idempotent.

```python
seen, total = set(), 0
for event_id, amount in [("e1", 10), ("e2", 5), ("e1", 10)]:
    if event_id not in seen:
        seen.add(event_id)
        total += amount
print(total)
# 15
```

In production the seen IDs live in the database, updated in the same transaction as the effect.

## 4. The patterns

| Pattern | Problem it solves | Price |
|---------|-------------------|-------|
| **Outbox** | Saving data and publishing must not diverge | A relay, duplicates |
| **Idempotent consumer** | The same message arrives twice | A record of processed IDs |
| **Partition by key** | Events for one entity must stay in order | Hot keys, limited parallelism |
| **Dead-letter queue** | One bad message blocks others | Someone must act on it |
| **Event sourcing** | The history itself is needed | Replay, schema evolution |
| **CQRS** | Reads need a different shape from writes | Lag, more moving parts |
| **Saga** | One process spans several services | Compensations, visible half-done states |

## 5. When to use it, and when not

| Good fit | Poor fit |
|----------|----------|
| Several parts react to the same fact | The caller needs an answer now |
| Work can lag by seconds or more | A rule must hold across data at once |
| Load arrives in bursts | A small application with one team and one database |
| Consumers will be added later | No one can monitor queues and lag |

## 6. A worked walk-through

A customer places an order. Follow it and ask at each step what happens if the process dies right there.

| Step | What happens | If it dies here |
|------|--------------|-----------------|
| 1 | Order and outbox row are saved in one transaction | Before commit, nothing happened; after it, both exist |
| 2 | The relay publishes `OrderPlaced` | The row is unmarked, so it is published again |
| 3 | Billing receives it and records the event ID with the charge request | The message is redelivered; the ID shows whether it was recorded |
| 4 | Billing calls the payment provider with an idempotency key | The retry uses the same key |
| 5 | Billing publishes `PaymentTaken` through its own outbox | Same protection as step 1 |

Step 3 has a trap: if billing marks the event as processed before step 4 has succeeded, a crash skips the charge. Store the pending charge with the ID, and let a retry finish it.

The customer's screen should say "order received" until payment is known, not "paid".

### Questions to ask before adopting it

- Who owns each event's schema, and how may it change?
- How late may each consumer be before someone notices or cares?
- How would you replay or repair after a consumer bug?
- How would you follow one order across all the services?

## 7. Where it appears

- Sending notifications after an action.
- Keeping search indexes and reports up to date.
- Ledgers and audit trails.
- Order fulfilment across payment, stock and delivery.

## Common mistakes

- Treating an event bus as a way to call a specific service.
- Publishing internal table rows as events, so consumers depend on your schema.
- Assuming exactly-once delivery or global order.
- Writing to the database and the broker separately.
- Flows that nobody can trace, with no correlation ID.
- Using event sourcing or CQRS by default.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [What do you mean by Event-Driven?, Martin Fowler](https://martinfowler.com/articles/201701-event-driven.html): events and commands, thin and fat events, hidden flows
- [Apache Kafka design](https://kafka.apache.org/41/design/design/): ordering per partition, keys, delivery guarantees and their limits
- [RabbitMQ: acknowledgements and confirms](https://www.rabbitmq.com/docs/confirms): removal on acknowledgement and redelivery
- [Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html): the outbox, its relay and duplicates
- [Idempotent requests (Stripe)](https://docs.stripe.com/api/idempotent_requests): one service's idempotency keys
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html): dead-letter queues and their effect on ordering
- [PYTHONHASHSEED (Python docs)](https://docs.python.org/3/using/cmdline.html): string hashes differing between runs
- [Event Sourcing, Martin Fowler](https://martinfowler.com/eaaDev/EventSourcing.html): replay, snapshots and side effects during replay
- [CQRS, Martin Fowler](https://martinfowler.com/bliki/CQRS.html): separate models, and caution about using them
- [Saga pattern](https://microservices.io/patterns/data/saga.html): choreography, orchestration, compensation and lack of isolation

Back to the [part overview](../README.md).
