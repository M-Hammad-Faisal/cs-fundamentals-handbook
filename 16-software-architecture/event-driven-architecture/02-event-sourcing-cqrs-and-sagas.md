# Event Sourcing, CQRS and Sagas

**Prerequisites:** [events, brokers and reliable delivery](01-events-brokers-and-reliable-delivery.md), [atomic commit and isolation across services](../../11-distributed-systems/transactions/02-atomic-commit-and-isolation-across-services.md). **You will learn:** how to store history instead of current state, how to build read models from it, and how to coordinate a process across services.

## 1. In plain words

A bank statement does not just show your balance; it lists every movement, and the balance follows from the list. **Event sourcing** stores data that way. **CQRS** (command query responsibility segregation) uses one model to change data and another to read it. A **saga** is a multi-step process where each step commits on its own and failures are undone by further steps.

They are three separate tools. You can use any one without the others, and many systems need neither of the first two.

## 2. Event sourcing

```python
def apply(balance, event):
    kind, amount = event
    return balance + amount if kind == "deposited" else balance - amount

def replay(events, start=0):
    balance = start
    for event in events:
        balance = apply(balance, event)
    return balance

history = [("deposited", 100), ("withdrawn", 30), ("deposited", 5)]
print(replay(history), replay(history[:2]))
# 75 70
```

The current state is a fold over the events, and replaying a prefix shows the past. New events are decided by checking rules against that state:

```python
class Conflict(Exception):
    pass

store = list(history)

def withdraw(amount, expected_version):
    if expected_version != len(store):
        raise Conflict(f"expected version {expected_version}, stream is at {len(store)}")
    if amount > replay(store):
        return "refused"
    store.append(("withdrawn", amount))
    return "ok"

seen = len(store)
print(withdraw(50, seen))
# ok
try:
    withdraw(50, seen)
except Conflict as error:
    print(error)
# expected version 3, stream is at 4
print(withdraw(50, len(store)), replay(store))
# refused 25
```

The version check is **optimistic concurrency**: two writers cannot both act on the same old state. In a database, a unique key on (stream, version) enforces it.

## 3. Snapshots and old event shapes

Long streams are slow to replay. A **snapshot** saves the state at a version, and you replay only what came after. It is a cache: delete it and nothing is lost.

```python
snapshot = (3, replay(store[:3]))
version, balance = snapshot
print(snapshot, replay(store[version:], balance))
# (3, 75) 25
```

Events are kept for a long time, so code must read old shapes. An **upcaster** converts them when read, leaving the stored record alone.

```python
def upcast(event):
    if "currency" not in event:
        return {**event, "currency": "EUR"}
    return event

old, new = {"amount": 5}, {"amount": 7, "currency": "GBP"}
print([upcast(e) for e in (old, new)])
# [{'amount': 5, 'currency': 'EUR'}, {'amount': 7, 'currency': 'GBP'}]
```

Costs: querying needs read models, mistakes are corrected by new events rather than edits, and erasing personal data is awkward. One approach is to keep personal data outside the events; another is to encrypt it per person and destroy the key. Check what your legal obligations require.

## 4. CQRS and projections

A **projection** reads events and builds a table shaped for one question. It is usually updated after the write, so it lags.

```python
log = [("opened", "ada", 0), ("deposited", "ada", 50), ("opened", "bo", 0), ("deposited", "bo", 20)]

class Balances:
    def __init__(self):
        self.rows, self.position = {}, 0

    def catch_up(self, limit=None):
        for kind, owner, amount in log[self.position:][:limit]:
            self.rows[owner] = self.rows.get(owner, 0) + amount
            self.position += 1

view = Balances()
view.catch_up(limit=2)
print(view.rows, "behind by", len(log) - view.position)
# {'ada': 50} behind by 2
view.catch_up()
print(view.rows, "behind by", len(log) - view.position)
# {'ada': 50, 'bo': 20} behind by 0
```

A user who has just paid and sees the old balance thinks the payment failed. Common remedies: show the value returned by the write, make the reader wait until the view reaches the write's position, or read that one screen from the write model.

```python
def read(view, owner, at_least):
    if view.position < at_least:
        return "not caught up"
    return view.rows.get(owner, 0)

fresh = Balances()
fresh.catch_up(limit=1)
print(read(fresh, "ada", at_least=2))
# not caught up
fresh.catch_up(limit=1)
print(read(fresh, "ada", at_least=2))
# 50
```

Because the log is kept, a new or corrected projection can be rebuilt from the start. Replaying must not send emails or charge cards again, so keep side effects out of projections.

CQRS does not require event sourcing: a second table or a search index fed from ordinary data is already a separate read model.

## 5. Sagas

The [sagas lesson](../../11-distributed-systems/transactions/01-idempotency-retries-and-sagas.md) builds one with compensations. The architectural question is who drives it.

**Choreography:** each service reacts to the previous event.

```python
handlers = {
    "OrderPlaced":    lambda o: "StockReserved",
    "StockReserved":  lambda o: "PaymentFailed" if o["card"] == "bad" else "PaymentTaken",
    "PaymentFailed":  lambda o: "StockReleased",
    "PaymentTaken":   lambda o: "OrderConfirmed",
    "StockReleased":  lambda o: "OrderCancelled",
}

def choreography(order):
    trail = ["OrderPlaced"]
    while trail[-1] in handlers:
        trail.append(handlers[trail[-1]](order))
    return trail

print(choreography({"card": "good"}))
# ['OrderPlaced', 'StockReserved', 'PaymentTaken', 'OrderConfirmed']
print(choreography({"card": "bad"}))
# ['OrderPlaced', 'StockReserved', 'PaymentFailed', 'StockReleased', 'OrderCancelled']
```

**Orchestration:** one coordinator tells each service what to do and records progress, so it can resume after a crash.

```python
STEPS = [("reserve", "release"), ("charge", "refund"), ("ship", None)]

def orchestrate(journal, fail_on=None):
    done = []
    for action, undo in STEPS:
        if action == fail_on:
            journal.append(action + " failed")
            for compensation in reversed(done):
                journal.append(compensation)
            return "cancelled"
        journal.append(action)
        if undo:
            done.append(undo)
    return "completed"

journal = []
print(orchestrate(journal, fail_on="ship"), journal)
# cancelled ['reserve', 'charge', 'ship failed', 'refund', 'release']
```

This toy keeps the journal in memory. A real coordinator writes it durably before and after each step, and every step is idempotent because it may be repeated after a restart.

| | Choreography | Orchestration |
|---|--------------|---------------|
| Flow is visible | Spread across services | In one place |
| Adding a listener | Easy | Easy |
| Changing the sequence | Touches several services | Change the coordinator |
| Risk | Hidden cycles, hard tracing | Coordinator absorbs business logic |
| Fits | Short, stable flows | Longer flows with branches and time limits |

## 6. What changes in real systems

- Event stores are append-only, so access control and retention matter.
- Projection lag is measured and alerted on.
- Sagas need timeouts: what happens if no reply ever comes?
- Some steps cannot be undone (an email sent), so place them late.
- Sagas do not isolate: others can see a half-finished order. A "pending" status makes that explicit.

## 7. Common mistakes

- Event sourcing a whole system when one part needs history.
- Events such as `RowUpdated` that record a change but not its meaning.
- Editing stored events to fix a bug.
- Side effects inside replay.
- Ignoring lag in the user interface.
- A saga with no compensation or timeout for some step.

## 8. Two real-world examples

Illustrative scenarios.

### Example 1: A ledger
Money movements are a natural event stream: auditors ask how a balance arose. Corrections are new entries that reverse old ones.

### Example 2: A holiday booking
Flight, hotel and car are booked from separate services with time limits. An orchestrator records each step and cancels earlier bookings if a later one fails, noting that cancellation may carry a fee.

## 9. Practice

1. Replay `[("deposited", 10), ("withdrawn", 4), ("withdrawn", 4)]` by hand.
2. Why does `withdraw` check the version before the balance?
3. A snapshot is found to be wrong because of a bug in `apply`. What do you do?
4. The `Balances` projection must also count deposits per owner. How do you introduce it on existing data?
5. In the orchestrator, what is written to the journal if `charge` fails?
6. A step sends a parcel. Where in the saga should it go, and why?

<details>
<summary>Solutions</summary>

1. 10, then 6, then 2.
2. A stale caller decided on old information, so the decision should be remade, not merely rechecked.
3. Fix the code, delete the snapshot and rebuild it from the events.
4. Add the new projection, replay the log from position zero, then switch readers to it.
5. `reserve`, `charge failed`, `release`.
6. As late as possible, after the steps that can fail, because it is hard to undo.

</details>

## 10. Check yourself

1. What is stored in event sourcing?
2. What is a snapshot, and can it be lost safely?
3. What does an upcaster do?
4. What does CQRS separate?
5. Why can a read model be out of date?
6. How do choreography and orchestration differ?
7. What is a compensation?
8. Does a saga provide isolation?

<details>
<summary>Answers</summary>

1. The sequence of events; state is derived from it.
2. Saved state at a version; yes, it can be rebuilt.
3. Converts old event shapes to the current one when read.
4. The model that changes data from the model that answers queries.
5. It is often updated after the write, asynchronously.
6. Services react to events, against one coordinator directing the steps.
7. A new action that counteracts an earlier committed step.
8. No; other requests can see intermediate states.

</details>

[Back to Software Architecture](../README.md)
