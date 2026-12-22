# Events, Brokers and Reliable Delivery

**Prerequisites:** [logs, queues and LSM trees](../../11-distributed-systems/messaging-storage/01-logs-queues-and-lsm-trees.md), [idempotency, retries and sagas](../../11-distributed-systems/transactions/01-idempotency-retries-and-sagas.md). **You will learn:** how to design messages, how to publish them without losing any, and how to consume them safely when they arrive twice or out of order.

## 1. In plain words

A **command** asks for something to be done: "reserve this seat". It has one handler, which may refuse. An **event** states that something has happened: "seat reserved". It is in the past tense, cannot be refused, and may have no listeners or twenty.

The difference is who knows whom. A command sender knows the receiver. An event publisher does not know its subscribers, so you can add a new one without touching it. The price is that nobody can see the whole flow by reading one place.

| | Command | Event |
|---|---------|-------|
| Name | `ReserveSeat` | `SeatReserved` |
| Meaning | Please do this | This happened |
| Handlers | One | Any number |
| Can be refused | Yes | No |

## 2. What goes in an event

```python
from dataclasses import dataclass, asdict

@dataclass(frozen=True)
class SeatReserved:
    event_id: str      # unique, used to detect duplicates
    booking_id: str    # the entity it is about, used for ordering
    version: int       # 1, 2, 3 ... for that entity
    seat: str

e = SeatReserved("e-1", "b-7", 1, "12A")
print(asdict(e))
# {'event_id': 'e-1', 'booking_id': 'b-7', 'version': 1, 'seat': '12A'}
```

A **thin** event carries only identifiers, so consumers call back for details and are coupled in time again. A **fat** event carries the data, so consumers work alone but depend on more fields. Publish what consumers need, not your internal tables. Once published, a schema is an interface: add optional fields, and do not rename or repurpose existing ones.

## 3. Brokers: queue or log

A **broker** holds messages between senders and receivers. Two shapes are common.

```python
from collections import deque

work = deque(["m1", "m2", "m3", "m4"])
print({"worker A": [work.popleft(), work.popleft()], "worker B": [work.popleft(), work.popleft()]}, len(work))
# {'worker A': ['m1', 'm2'], 'worker B': ['m3', 'm4']} 0

log = ["m1", "m2", "m3", "m4"]
offsets = {"billing": 0, "search": 0}

def read(group, n):
    start = offsets[group]
    offsets[group] = min(start + n, len(log))
    return log[start:offsets[group]]

print(read("billing", 4), read("search", 2), offsets)
# ['m1', 'm2', 'm3', 'm4'] ['m1', 'm2'] {'billing': 4, 'search': 2}
```

| | Queue | Log |
|---|-------|-----|
| After consumption | Message is removed | Message stays until retention ends |
| Several independent readers | Needs a copy per reader | Each keeps its own offset |
| Replay old messages | Usually no | Yes, within retention |
| Typical fit | Sharing out jobs | Publishing events |

Products differ and many offer both, so read the guarantees of the one you use.

## 4. The dual write and the outbox

"Save the order, then publish the event" writes to two systems. A crash between them loses the event; publishing first can announce an order that was never saved. The **outbox** writes the event into the same database transaction as the data. A separate relay publishes it afterwards.

```python
import sqlite3, json

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE orders(id TEXT PRIMARY KEY, total INTEGER)")
db.execute("CREATE TABLE outbox(seq INTEGER PRIMARY KEY, event TEXT, sent INTEGER DEFAULT 0)")

def place_order(order_id, total):
    with db:   # one transaction: both rows or neither
        db.execute("INSERT INTO orders VALUES (?, ?)", (order_id, total))
        event = {"event_id": "evt-" + order_id, "type": "OrderPlaced", "order": order_id, "total": total}
        db.execute("INSERT INTO outbox(event) VALUES (?)", (json.dumps(event),))

published = []

def relay(crash_before_mark=False):
    rows = db.execute("SELECT seq, event FROM outbox WHERE sent = 0 ORDER BY seq").fetchall()
    for seq, event in rows:
        published.append(json.loads(event))
        if crash_before_mark:
            return "crashed"
        with db:
            db.execute("UPDATE outbox SET sent = 1 WHERE seq = ?", (seq,))
    return "done"

place_order("o1", 40)
try:
    place_order("o1", 40)
except sqlite3.IntegrityError:
    print("duplicate order rejected")
# duplicate order rejected
print(db.execute("SELECT COUNT(*) FROM outbox").fetchone()[0])
# 1
print(relay(crash_before_mark=True), relay(), [p["event_id"] for p in published])
# crashed done ['evt-o1', 'evt-o1']
```

The rejected order left no stray event. But the relay crashed after publishing and before marking, so the event went out **twice**. That is **at-least-once** delivery: the outbox prevents loss, not duplicates.

A relay can poll the table as here, or read the database's change log (change data capture).

## 5. Idempotent consumers

A consumer must give the same result if a message is processed twice. Record the event ID **in the same transaction** as the effect.

```python
db.execute("CREATE TABLE processed(event_id TEXT PRIMARY KEY)")
db.execute("CREATE TABLE revenue(total INTEGER)")
db.execute("INSERT INTO revenue VALUES (0)")

def handle(event):
    try:
        with db:
            db.execute("INSERT INTO processed VALUES (?)", (event["event_id"],))
            db.execute("UPDATE revenue SET total = total + ?", (event["total"],))
        return "applied"
    except sqlite3.IntegrityError:
        return "duplicate skipped"

print([handle(p) for p in published])
# ['applied', 'duplicate skipped']
print(db.execute("SELECT total FROM revenue").fetchone()[0])
# 40
```

For an effect outside your database, such as sending an email, pass an idempotency key to the receiving service if it accepts one; otherwise a small risk of a repeat remains. "Exactly-once" features of brokers cover particular boundaries, not every side effect. See [queues and idempotent handlers](../../14-cloud-devops/serverless/02-queues-and-idempotent-handlers.md).

## 6. Ordering

Brokers that partition a topic usually promise order **within a partition** only. Send all events about one entity to the same partition by using its ID as the key.

```python
import zlib

events = [("b-7", 1, "Reserved"), ("b-9", 1, "Reserved"), ("b-7", 2, "Paid"), ("b-7", 3, "Cancelled")]
partitions = [[], [], []]
for key, version, kind in events:
    partitions[zlib.crc32(key.encode()) % 3].append((key, version, kind))
for number, content in enumerate(partitions):
    print(number, content)
# 0 [('b-9', 1, 'Reserved')]
# 1 []
# 2 [('b-7', 1, 'Reserved'), ('b-7', 2, 'Paid'), ('b-7', 3, 'Cancelled')]
```

(`zlib.crc32` is used because Python's `hash` of a string changes between runs.)

Retries and parallel workers can still reorder messages. A version number per entity lets the consumer notice.

```python
state = {}     # booking -> (version, status)
parked = {}    # (booking, version) -> status

def apply(key, version, kind):
    current = state.get(key, (0, None))[0]
    if version <= current:
        return "old, ignored"
    if version > current + 1:
        parked[key, version] = kind
        return "early, parked"
    state[key] = (version, kind)
    while (key, state[key][0] + 1) in parked:
        next_version = state[key][0] + 1
        state[key] = (next_version, parked.pop((key, next_version)))
    return "applied"

for message in [("b-7", 1, "Reserved"), ("b-7", 3, "Cancelled"), ("b-7", 2, "Paid"), ("b-7", 2, "Paid")]:
    print(message[1], apply(*message))
# 1 applied
# 3 early, parked
# 2 applied
# 2 old, ignored
print(state)
# {'b-7': (3, 'Cancelled')}
```

If each event carries the full current state, you can simply keep the highest version and skip parking. If events are changes, you need every one, in order, and a plan for a gap that never fills (alert, then reload from the source).

## 7. Messages that keep failing

Retry with backoff, then move the message to a **dead-letter queue** with the error, and alert on it. Setting it aside keeps the rest flowing, but for one entity it breaks ordering, so later events for that entity may need to wait too. More in [stream processing](../../11-distributed-systems/messaging-storage/02-stream-processing-windows-watermarks-and-backpressure.md).

## 8. What changes in real systems

- Processed-ID tables grow; delete entries older than the longest possible redelivery.
- Outbox rows need cleaning, and relay lag needs a metric.
- A correlation ID in every message makes a flow traceable.
- Schemas are checked for compatibility before release.

## 9. Common mistakes

- Publishing directly after a commit and hoping the process does not die.
- Remembering processed IDs in memory, which a restart erases.
- Recording the ID in a separate transaction from the effect.
- Naming events like commands (`SendEmail`) and expecting exactly one listener.
- Assuming order across partitions.
- A dead-letter queue that nobody reads.

## 10. Two real-world examples

Illustrative scenarios.

### Example 1: Search results after a product change
The catalogue saves a change and an outbox row together. A search indexer consumes the event and updates its index by product ID and version, so a late older event cannot overwrite a newer one.

### Example 2: A receipt sent twice
A worker sends a receipt, then crashes before acknowledging the message. The message is redelivered. Passing the order ID as an idempotency key to the mail service lets it reject the repeat, if it supports keys.

## 11. Practice

1. Classify as command or event: `CancelBooking`, `InvoiceOverdue`, `ResizeImage`, `UserRegistered`.
2. In `relay`, what would go wrong if rows were marked sent before publishing?
3. Why must the insert into `processed` and the update of `revenue` share a transaction?
4. A consumer has version 4 and receives 6. What should it do if events are changes? And if each carries full state?
5. Events for one customer must be ordered. What key do you choose, and what problem might one very large customer cause?
6. A new field is needed on `OrderPlaced`. How do you add it safely?

<details>
<summary>Solutions</summary>

1. Command, event, command, event.
2. A crash after marking and before publishing would lose the event.
3. Otherwise a crash between them either applies the effect twice or records it as done without doing it.
4. Changes: park it or request a retry until 5 arrives. Full state: apply 6 and ignore 5 if it arrives later.
5. The customer ID. A very large customer can overload one partition (a hot key).
6. Add it as optional with a sensible default; deploy consumers that tolerate its absence; do not change existing fields.

</details>

## 12. Check yourself

1. How does an event differ from a command?
2. What is the difference between a queue and a log?
3. What problem does the outbox solve?
4. Why can the outbox still deliver duplicates?
5. How does a consumer become idempotent?
6. Where do partitioned brokers usually guarantee order?
7. What is a dead-letter queue for?

<details>
<summary>Answers</summary>

1. It reports a fact and has any number of listeners; a command asks one handler to act.
2. A queue removes consumed messages; a log keeps them and readers track offsets.
3. Saving data and publishing a message atomically.
4. The relay may publish and crash before recording that it did.
5. By recording each event ID with its effect, or by making the effect naturally repeatable.
6. Within a partition.
7. To set aside messages that keep failing so they can be examined.

</details>

[Back to Software Architecture](../README.md)
