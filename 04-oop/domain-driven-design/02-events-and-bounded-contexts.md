# Events and Bounded Contexts: Reacting to Facts and Drawing Boundaries

**Prerequisites:** [Classes and objects](../classes-objects/README.md), [SOLID](../solid/README.md), [Composition and design](../composition-design/README.md). Everything below uses only the standard library, and this lesson does not reuse code from the previous one.

## 1. In plain words

Two ideas decide whether a growing system stays understandable.

**Domain events.** When something important happens (an order is placed), other parts of the business often need to react: reserve stock, send a confirmation, update a report. If the order code calls all of them directly, it must know about all of them, and every new reaction means editing the order. Instead, the order just records a **fact**, "an order was placed", and anyone interested listens. Think of a noticeboard in a staff room: the kitchen pins "table 4 has ordered"; the bar and the cashier each read it and do their own job. The kitchen does not phone them.

**Bounded contexts.** The same word means different things in different parts of a business. To the sales team a "customer" has a credit limit and a VIP flag. To the warehouse a "customer" is just somebody to hand a parcel to. Trying to build one giant `Customer` class for everybody creates a model nobody understands. Instead, each area gets its **own model with its own meaning of the word**, and a translator sits where they meet.

In this lesson you will:

1. Record domain events and publish them only after a successful save.
2. Build an **outbox** so an event can never be lost or invented, even if the program crashes.
3. Handle a rule that spans two aggregates with **eventual consistency**.
4. Draw bounded contexts, use an **anti-corruption layer**, and read a context map.
5. Decide when all this is overkill.

## 2. Domain events

A **domain event** is a fact that already happened, named in the past tense: `OrderPlaced`, `PaymentFailed`. It is immutable (nobody can un-happen it) and carries just enough data to react to.

```python
import json
import sqlite3
from collections import deque
from dataclasses import dataclass

class DomainError(Exception):
    pass

@dataclass(frozen=True)
class OrderPlaced:
    order_id: int
    customer_id: int
    total_cents: int

class Order:
    def __init__(self, order_id, customer_id, lines):
        self.id, self.customer_id, self.lines = order_id, customer_id, list(lines)   # lines: (sku, cents, qty)
        self.status, self.events = "draft", []
    @property
    def total_cents(self):
        return sum(cents * qty for _, cents, qty in self.lines)
    def place(self):
        if not self.lines:
            raise DomainError("an order needs at least one item")
        self.status = "placed"
        self.events.append(OrderPlaced(self.id, self.customer_id, self.total_cents))

o = Order(1, 7, [("pen", 250, 2)])
o.place()
print(o.status, o.events)
# placed [OrderPlaced(order_id=1, customer_id=7, total_cents=500)]
```

The aggregate **records** the event; it does not send it anywhere. That keeps the domain free of messaging code and easy to test: after `place()` you look at `o.events`.

## 3. Publish after the save, never before

When should the event go out? Only once the change is safely stored. Publishing first creates **ghost events**: other systems act on something that then fails to happen.

```python
class FlakyStore:
    def __init__(self, fail):
        self.fail, self.saved = fail, []
    def save(self, order):
        if self.fail:
            raise ConnectionError("database down")
        self.saved.append(order.id)

def place_publish_first(order, store, publish):
    order.place()
    for e in order.events:
        publish(e)            # wrong: announced before it is safe
    store.save(order)

def place_publish_after(order, store, publish):
    order.place()
    store.save(order)         # if this raises, nothing is announced
    for e in order.events:
        publish(e)

for label, flow in (("publish first", place_publish_first), ("publish after", place_publish_after)):
    heard = []
    try:
        flow(Order(2, 7, [("pen", 250, 1)]), FlakyStore(fail=True), heard.append)
    except ConnectionError:
        pass
    print(label, "-> listeners heard", len(heard), "event(s) for an order that was never saved")
# publish first -> listeners heard 1 event(s) for an order that was never saved
# publish after -> listeners heard 0 event(s) for an order that was never saved
```

"Publish after" is better but still has a gap: the program could crash **between** the save and the publish. The order is stored, but nobody ever hears about it. The next section closes that gap.

## 4. The outbox pattern

The **outbox** idea: write the event to a table **in the same database transaction** as the change. A separate **relay** later reads unsent rows and publishes them. Because order and event are stored atomically, you get both or neither.

```python
class OutboxStore:
    def __init__(self):
        self.db = sqlite3.connect(":memory:")
        self.db.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY, customer_id INTEGER, status TEXT, total_cents INTEGER)")
        self.db.execute("CREATE TABLE outbox (seq INTEGER PRIMARY KEY AUTOINCREMENT, kind TEXT, payload TEXT, sent INTEGER DEFAULT 0)")
    def save(self, order, crash_midway=False):
        with self.db:                                    # one transaction: commit or roll back both writes
            self.db.execute("INSERT OR REPLACE INTO orders VALUES (?, ?, ?, ?)", (order.id, order.customer_id, order.status, order.total_cents))
            if crash_midway:
                raise RuntimeError("crash between the two writes")
            for e in order.events:
                self.db.execute("INSERT INTO outbox (kind, payload) VALUES (?, ?)", (type(e).__name__, json.dumps(e.__dict__)))
    def counts(self):
        return (self.db.execute("SELECT COUNT(*) FROM orders").fetchone()[0], self.db.execute("SELECT COUNT(*) FROM outbox").fetchone()[0])

store = OutboxStore()
bad = Order(1, 7, [("pen", 250, 2)])
bad.place()
try:
    store.save(bad, crash_midway=True)
except RuntimeError as e:
    print("save failed:", e)
# save failed: crash between the two writes
print("orders, outbox rows after the failed save:", store.counts())
# orders, outbox rows after the failed save: (0, 0)

for i in (1, 2):
    good = Order(i, 7, [("pen", 250, i)])
    good.place()
    store.save(good)
print("orders, outbox rows after two good saves:", store.counts())
# orders, outbox rows after two good saves: (2, 2)
```

The failed save left **no order and no event**: the transaction rolled both back. Now the relay:

```python
def relay(store, publish, crash_after=None):
    """Publish unsent outbox rows in order; mark each sent only after publishing it."""
    rows = store.db.execute("SELECT seq, kind, payload FROM outbox WHERE sent = 0 ORDER BY seq").fetchall()
    for n, (seq, kind, payload) in enumerate(rows):
        publish({"id": seq, "kind": kind, **json.loads(payload)})
        if crash_after == n:
            raise RuntimeError("relay crashed after publishing, before marking sent")
        with store.db:
            store.db.execute("UPDATE outbox SET sent = 1 WHERE seq = ?", (seq,))

delivered = []
try:
    relay(store, delivered.append, crash_after=0)
except RuntimeError as e:
    print(e)
# relay crashed after publishing, before marking sent
relay(store, delivered.append)
print([(m["id"], m["kind"], m["order_id"]) for m in delivered])
# [(1, 'OrderPlaced', 1), (1, 'OrderPlaced', 1), (2, 'OrderPlaced', 2)]
```

Message 1 was delivered **twice**: the relay crashed after publishing it but before recording that fact, so the retry sent it again. This is **at-least-once delivery**, the honest guarantee of nearly every real messaging system. You cannot easily get "exactly once", so you make the receiver safe against duplicates.

```python
processed, effects = set(), []

def handle_once(message):
    """An idempotent consumer: the same message id has its effect at most once."""
    if message["id"] in processed:
        return
    processed.add(message["id"])
    effects.append(f"reserve stock for order {message['order_id']}")

for m in delivered:
    handle_once(m)
print(effects)
# ['reserve stock for order 1', 'reserve stock for order 2']
```

Two messages were delivered three times in total, yet each had its effect exactly once. **Idempotent** means doing it twice has the same result as doing it once. The unique message id is what makes that possible.

## 5. Rules that span aggregates: eventual consistency

Inside one aggregate the invariants hold immediately. But "an order may only be confirmed if stock exists" involves two aggregates (the order and the stock item). Locking both in one transaction would couple them and slow everything. Instead the rule becomes a **process**:

1. The order is placed and says so with an event.
2. Stock hears the event and tries to reserve.
3. Stock announces success or failure.
4. The order reacts: confirms, or cancels.

For a short time the system is **eventually consistent**: the order is "placed" before stock has agreed. That window is a business reality you design for, not a bug.

```python
@dataclass(frozen=True)
class OrderPlacedForStock:
    order_id: int
    sku: str
    qty: int

@dataclass(frozen=True)
class StockReserved:
    order_id: int

@dataclass(frozen=True)
class StockRejected:
    order_id: int
    reason: str

class StockItem:
    """A separate aggregate with its own invariant: available never goes below zero."""
    def __init__(self, sku, available):
        self.sku, self.available = sku, available
    def reserve(self, qty):
        if qty > self.available:
            raise DomainError(f"only {self.available} of {self.sku} left")
        self.available -= qty

class Bus:
    """A tiny in-process event bus: events queue up and are handled later, one at a time."""
    def __init__(self):
        self.handlers, self.queue = {}, deque()
    def subscribe(self, kind, fn):
        self.handlers.setdefault(kind, []).append(fn)
    def publish(self, event):
        self.queue.append(event)
    def run(self):
        while self.queue:
            event = self.queue.popleft()
            for fn in self.handlers.get(type(event).__name__, []):
                fn(event)

bus = Bus()
stock = {"pen": StockItem("pen", 5)}
order_status = {1: "placed", 2: "placed", 3: "placed"}

def reserve_stock(e):
    try:
        stock[e.sku].reserve(e.qty)
        bus.publish(StockReserved(e.order_id))
    except DomainError as err:
        bus.publish(StockRejected(e.order_id, str(err)))

def confirm_order(e):
    order_status[e.order_id] = "confirmed"

def cancel_order(e):
    order_status[e.order_id] = "cancelled"

bus.subscribe("OrderPlacedForStock", reserve_stock)
bus.subscribe("StockReserved", confirm_order)
bus.subscribe("StockRejected", cancel_order)

for order_id, qty in ((1, 3), (2, 3), (3, 1)):
    bus.publish(OrderPlacedForStock(order_id, "pen", qty))
print("before the bus runs:", order_status)
# before the bus runs: {1: 'placed', 2: 'placed', 3: 'placed'}
bus.run()
print("after the bus runs: ", order_status, "pen left:", stock["pen"].available)
# after the bus runs:  {1: 'confirmed', 2: 'cancelled', 3: 'confirmed'} pen left: 1
```

Orders 1 and 3 fit (3 plus 1 of the 5 pens), order 2 asked for 3 when only 2 remained, so it was rejected and cancelled. Each aggregate kept its own rule; no transaction spanned them. The rejected order is the **compensating action**: the way the process undoes an optimistic step when a later step fails. Long-running versions of this idea are called sagas (see [distributed transactions](../../11-distributed-systems/transactions/README.md)).

## 6. Bounded contexts

A **bounded context** is a boundary inside which one model and one vocabulary are consistent. Outside it, the same word may mean something else. The point is not the boundary line itself but that you stop pretending there is one universal model.

| Word | In Sales | In Shipping | In Billing |
|------|----------|-------------|-----------|
| Customer | Credit limit, VIP flag, account manager | A name and an address to deliver to | A legal entity with a tax number |
| Order | A negotiated deal with discounts | A list of parcels to pack | An invoice to collect |
| Product | A price and a description | Weight and dimensions | A tax category |

One shared `Customer` would need every field for every team, and every team would fear changing it. Separate models let each team change its own.

## 7. The anti-corruption layer

Contexts still have to talk. The **anti-corruption layer (ACL)** is a translator at the boundary so that one context's concepts do not leak into another's. It is especially valuable when the other side is a legacy or third-party system with an awkward model.

```python
@dataclass(frozen=True)
class Money:
    cents: int

@dataclass(frozen=True)
class SalesCustomer:
    id: int
    name: str
    credit_limit: Money
    vip: bool

@dataclass(frozen=True)
class Recipient:
    label: str
    needs_signature: bool

def from_legacy_crm(record):
    """ACL into Sales: the old CRM's cryptic fields never reach the Sales model."""
    flags = {"Y": True, "N": False}
    if record["VIP_FLG"] not in flags:
        raise DomainError(f"unknown VIP flag {record['VIP_FLG']!r}")
    return SalesCustomer(int(record["CUST_ID"]), record["CUST_NM"].strip().title(), Money(int(float(record["CR_LIM"]) * 100)), flags[record["VIP_FLG"]])

def to_recipient(customer):
    """ACL into Shipping: Shipping does not learn what 'VIP' or 'credit limit' mean in Sales."""
    return Recipient(label=customer.name, needs_signature=customer.credit_limit.cents > 50_000 or customer.vip)

legacy = {"CUST_ID": "7", "CUST_NM": "  ada LOVELACE ", "CR_LIM": "2000.00", "VIP_FLG": "N"}
sales_view = from_legacy_crm(legacy)
print(sales_view)
# SalesCustomer(id=7, name='Ada Lovelace', credit_limit=Money(cents=200000), vip=False)
print(to_recipient(sales_view), to_recipient(SalesCustomer(8, "Bob", Money(1_000), False)))
# Recipient(label='Ada Lovelace', needs_signature=True) Recipient(label='Bob', needs_signature=False)
try:
    from_legacy_crm({**legacy, "VIP_FLG": "?"})
except DomainError as e:
    print("rejected:", e)
# rejected: unknown VIP flag '?'
```

Shipping depends on `Recipient`, which it owns. If Sales renames "VIP" next year, or the legacy CRM changes `CR_LIM` to `CREDIT_LIMIT`, only one translator function changes. Without it, the legacy system's strange names would spread through every context that touches customers.

## 8. Context maps

A **context map** is a diagram or table of how contexts relate, because the relationship decides how much translation you need. Common relationships:

| Relationship | Meaning | When it fits |
|--------------|---------|--------------|
| Shared kernel | Two teams co-own a small common model | Tightly allied teams, very small shared part |
| Customer / supplier | Downstream team asks, upstream team plans for it | A friendly upstream that will listen |
| Conformist | Downstream accepts the upstream model as is | Upstream will not change and its model is good enough |
| Anti-corruption layer | Downstream translates the upstream model | Upstream is legacy, awkward or third-party |
| Open host service / published language | Upstream offers a stable, documented interface | One supplier, many consumers |
| Separate ways | No integration at all | The link costs more than it is worth |

A small map for the shop in this lesson might read: Sales is upstream of Shipping (Shipping uses an ACL); a legacy CRM is upstream of Sales (Sales uses an ACL); Billing conforms to Sales' order numbers; Marketing goes its own way.

## 9. When DDD is overkill

Tactical patterns and event machinery cost files, concepts and moving parts. Use them where the domain's rules are the hard part.

| Situation | Reasonable approach |
|-----------|--------------------|
| Form that saves rows to a table (CRUD) | Plain framework models; skip aggregates and events |
| Reporting, search, dashboards | Read directly from the database; no aggregates |
| One small team, one small system | Keep a single model; maybe separate modules, not separate contexts |
| Complex rules, several teams, a language that differs by team | Bounded contexts, aggregates, events |
| Cross-system reactions that must not be lost | Events with an outbox and idempotent consumers |

If you cannot name a rule that the aggregate protects or a team that needs its own meaning of a word, you probably do not need the pattern yet.

## 10. Common mistakes

- **Publishing before saving.** Listeners react to something that is then rolled back (section 3).
- **Fire-and-forget without an outbox.** A crash between save and publish silently loses the event.
- **Assuming exactly-once delivery.** Duplicates happen. Make consumers idempotent with a unique message id.
- **Events that are commands in disguise.** `SendEmail` is an order to someone; `OrderPlaced` is a fact. Name events as facts and let listeners decide what to do.
- **Fat events.** Putting the whole aggregate in the event couples every listener to its shape. Include what listeners need, and ids to look up the rest.
- **One model to rule them all.** A giant shared `Customer` is how teams end up afraid of each other's changes.
- **Forgetting the translator.** Sharing classes across contexts "to save time" quietly merges the models again.
- **Expecting immediate consistency across aggregates.** Design the user experience for the in-between state ("order received, confirming stock").

## 11. Two real-world examples

**A marketplace confirms orders asynchronously.** Placing an order records an event in the same transaction as the order. A relay forwards it to the stock and payment systems. If the message broker is down for an hour, orders still succeed and events queue in the outbox, then drain when the broker returns. Consumers ignore duplicate message ids, so retries are safe.

**Two meanings of "account" in a bank's software.** The savings team and the fraud team both used the word. Savings meant a balance with interest rules; fraud meant a pattern of activity to watch. One shared class kept growing fields both teams were afraid to change. Separating them into two contexts with a small published interface between them let each side evolve, at the cost of a translation step at the boundary.

## 12. Practice

1. Add an `OrderCancelled` event to the outbox flow: save an order, record the cancellation event, run the relay, and show the delivery order by sequence number.
2. Show that running the relay a second time with no new events delivers nothing.
3. Deliver the same message three times to `handle_once` and show the effect happened once.
4. Show the boundary of the shipping rule: a credit limit of exactly 50 000 cents does not need a signature, 50 001 does, and a VIP always does.
5. A new rule says "at most 10 pens per order". Which aggregate should enforce it, and where?
6. In the stock simulation, order 1 asks for 5 pens and order 2 asks for 1. Run it and say which is confirmed and why.

<details><summary>Solutions</summary>

1. Use a new store and a small event class; the relay delivers by sequence number.

   ```python
   @dataclass(frozen=True)
   class OrderCancelled:
       order_id: int

   store2 = OutboxStore()
   o_a = Order(10, 7, [("pen", 100, 1)])
   o_a.place()
   o_a.status = "cancelled"
   o_a.events.append(OrderCancelled(10))
   store2.save(o_a)
   got = []
   relay(store2, got.append)
   print([(m["id"], m["kind"]) for m in got])
   # [(1, 'OrderPlaced'), (2, 'OrderCancelled')]
   ```

2. Everything is already marked sent:

   ```python
   again = []
   relay(store2, again.append)
   print(again)
   # []
   ```

3. Repeated delivery has no extra effect:

   ```python
   processed.clear()
   effects.clear()
   message = {"id": 99, "kind": "OrderPlaced", "order_id": 5}
   for _ in range(3):
       handle_once(message)
   print(len(effects), effects)
   # 1 ['reserve stock for order 5']
   ```

4. The comparison is strictly greater than:

   ```python
   for cents, vip in ((50_000, False), (50_001, False), (1_000, True)):
       print(cents, vip, to_recipient(SalesCustomer(1, "x", Money(cents), vip)).needs_signature)
   # 50000 False False
   # 50001 False True
   # 1000 True True
   ```

5. The rule is about the order's own lines, so `Order` enforces it, in its method that adds or merges a line. Putting it in the stock aggregate would be wrong because stock does not know about other orders' sizes, and putting it in an HTTP handler would let a batch import skip it.

6. Events are handled in the order published, so order 1 takes all five pens and order 2 is rejected:

   ```python
   bus2 = Bus()
   stock2 = {"pen": StockItem("pen", 5)}
   status2 = {1: "placed", 2: "placed"}

   def reserve2(e):
       try:
           stock2[e.sku].reserve(e.qty)
           bus2.publish(StockReserved(e.order_id))
       except DomainError as err:
           bus2.publish(StockRejected(e.order_id, str(err)))

   bus2.subscribe("OrderPlacedForStock", reserve2)
   bus2.subscribe("StockReserved", lambda e: status2.__setitem__(e.order_id, "confirmed"))
   bus2.subscribe("StockRejected", lambda e: status2.__setitem__(e.order_id, "cancelled"))
   bus2.publish(OrderPlacedForStock(1, "pen", 5))
   bus2.publish(OrderPlacedForStock(2, "pen", 1))
   bus2.run()
   print(status2, stock2["pen"].available)
   # {1: 'confirmed', 2: 'cancelled'} 0
   ```

</details>

## 13. Check yourself

1. What is a domain event, and why is its name in the past tense?
2. Why must events be published only after the change is saved?
3. What problem does the outbox pattern solve that "save then publish" does not?
4. Why can an outbox relay deliver a message twice, and how do consumers cope?
5. What does eventual consistency mean, and when is it used instead of one transaction?
6. What is a bounded context, and why not share one `Customer` class?
7. What does an anti-corruption layer do?
8. Name two situations where DDD is overkill.

<details><summary>Answers</summary>

1. A fact about something that already happened (`OrderPlaced`). It is past tense because it cannot be undone and listeners react to what has occurred, not to a request.
2. If the save fails or rolls back, nobody should hear about an event that did not happen.
3. The crash gap between saving and publishing. The outbox stores the event in the same transaction as the change, so a stored change always has its event waiting to be sent.
4. The relay may publish a row and crash before marking it sent, so it publishes it again after restart (at-least-once delivery). Consumers are idempotent: they record the message id and skip ones they have already handled.
5. Different aggregates (or services) become consistent after a short delay, via events and compensating actions, instead of being locked together in one transaction. It is used when a rule spans aggregates.
6. A boundary within which one model and vocabulary are consistent. A single shared class would need every team's fields and meanings, and every team would fear changing it.
7. It translates between one context's model and another's (or a legacy system's) at the boundary, so foreign concepts and names do not leak in.
8. Simple CRUD forms, and reporting or search screens. Also small single-team systems with no complex rules.

</details>

[Back to Object-Oriented Design](../README.md)
