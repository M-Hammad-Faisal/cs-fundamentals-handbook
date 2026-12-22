# Event-Driven Architecture: Exercises

These problems go with the [Event-Driven Architecture lesson](README.md). Try each one before opening its solution.

## Problems

### Events, Brokers and Reliable Delivery

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from dataclasses import dataclass, asdict
from collections import deque
import sqlite3, json
import zlib

@dataclass(frozen=True)
class SeatReserved:
    event_id: str      # unique, used to detect duplicates
    booking_id: str    # the entity it is about, used for ordering
    version: int       # 1, 2, 3 ... for that entity
    seat: str

e = SeatReserved("e-1", "b-7", 1, "12A")
# {'event_id': 'e-1', 'booking_id': 'b-7', 'version': 1, 'seat': '12A'}

work = deque(["m1", "m2", "m3", "m4"])
# {'worker A': ['m1', 'm2'], 'worker B': ['m3', 'm4']} 0

log = ["m1", "m2", "m3", "m4"]
offsets = {"billing": 0, "search": 0}

def read(group, n):
    start = offsets[group]
    offsets[group] = min(start + n, len(log))
    return log[start:offsets[group]]

# ['m1', 'm2', 'm3', 'm4'] ['m1', 'm2'] {'billing': 4, 'search': 2}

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
# 1
# crashed done ['evt-o1', 'evt-o1']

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

# ['applied', 'duplicate skipped']
# 40

events = [("b-7", 1, "Reserved"), ("b-9", 1, "Reserved"), ("b-7", 2, "Paid"), ("b-7", 3, "Cancelled")]
partitions = [[], [], []]
for key, version, kind in events:
    partitions[zlib.crc32(key.encode()) % 3].append((key, version, kind))
for number, content in enumerate(partitions):
    print(number, content)
# 0 [('b-9', 1, 'Reserved')]
# 1 []
# 2 [('b-7', 1, 'Reserved'), ('b-7', 2, 'Paid'), ('b-7', 3, 'Cancelled')]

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
# {'b-7': (3, 'Cancelled')}
```

</details>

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

### Event Sourcing, CQRS and Sagas

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# 75 70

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
# ok
try:
    withdraw(50, seen)
except Conflict as error:
    print(error)
# expected version 3, stream is at 4
# refused 25

snapshot = (3, replay(store[:3]))
version, balance = snapshot
# (3, 75) 25

def upcast(event):
    if "currency" not in event:
        return {**event, "currency": "EUR"}
    return event

old, new = {"amount": 5}, {"amount": 7, "currency": "GBP"}
# [{'amount': 5, 'currency': 'EUR'}, {'amount': 7, 'currency': 'GBP'}]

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
# {'ada': 50} behind by 2
view.catch_up()
# {'ada': 50, 'bo': 20} behind by 0

def read(view, owner, at_least):
    if view.position < at_least:
        return "not caught up"
    return view.rows.get(owner, 0)

fresh = Balances()
fresh.catch_up(limit=1)
# not caught up
fresh.catch_up(limit=1)
# 50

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

# ['OrderPlaced', 'StockReserved', 'PaymentTaken', 'OrderConfirmed']
# ['OrderPlaced', 'StockReserved', 'PaymentFailed', 'StockReleased', 'OrderCancelled']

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
# cancelled ['reserve', 'charge', 'ship failed', 'refund', 'release']
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Events, Brokers and Reliable Delivery](01-events-brokers-and-reliable-delivery.md) · [Event Sourcing, CQRS and Sagas](02-event-sourcing-cqrs-and-sagas.md)
