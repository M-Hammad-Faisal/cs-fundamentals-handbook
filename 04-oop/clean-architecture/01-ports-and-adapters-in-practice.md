# Ports and Adapters in Practice: Building a Clean Core

**Prerequisites:** [SOLID](../solid/README.md), [Composition and design](../composition-design/README.md), [Testing in depth](../../08-modern-python/testing-in-depth/README.md). Everything below uses only the standard library.

## 1. In plain words

**Architecture is the set of decisions that are expensive to change later.** Which parts exist, who may talk to whom, where the data lives. Renaming a variable is not architecture, because you can undo it in a minute. Welding your pricing rules to a database schema is architecture, because undoing it means touching everything.

Think of a restaurant. The recipes (what the business knows) should not change just because the restaurant swaps a gas stove for an induction hob, or waiters move from paper to tablets. If the recipe is scratched into the hob itself, every kitchen upgrade rewrites the recipe. Good architecture keeps the **recipes in the middle** and the **hobs, tablets and delivery apps around the edge**.

In this lesson you will take one small feature, "place an order", and build it three ways: tangled, then with a clean domain core, then with ports and adapters, and run the very same use case on two different storage technologies. Finally you will test it with no database at all.

## 2. The tangled version

Here is a request handler as many first versions look. HTTP details, business rules and SQL all live in one function.

```python
import sqlite3
from dataclasses import dataclass
from typing import Protocol

tangled_db = sqlite3.connect(":memory:")
tangled_db.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT, total_cents INTEGER, status TEXT)")

def handle_request(method, path, body):
    """HTTP parsing, business rules and SQL all in one function."""
    if method == "POST" and path == "/orders":
        if not body.get("items"):
            return 422, {"error": "an order needs at least one item"}
        total = sum(i["price_cents"] * i["qty"] for i in body["items"])
        if total > 100_000:
            return 422, {"error": "orders over 1000.00 need approval"}
        cur = tangled_db.execute("INSERT INTO orders (customer, total_cents, status) VALUES (?, ?, 'placed')", (body["customer"], total))
        return 201, {"id": cur.lastrowid, "total_cents": total}
    return 404, {"error": "not found"}

print(handle_request("POST", "/orders", {"customer": "ada", "items": [{"price_cents": 250, "qty": 2}]}))
# (201, {'id': 1, 'total_cents': 500})
print(handle_request("POST", "/orders", {"customer": "ada", "items": []}))
# (422, {'error': 'an order needs at least one item'})
```

It works. The trouble shows up when you try to live with it:

- To test "orders over 1000.00 need approval" you need a database connection and an HTTP-shaped request.
- The same rule is needed from a batch import and an admin tool. Copy and paste is the only reuse on offer.
- Moving from SQLite to PostgreSQL, or from a web handler to a queue consumer, means editing the function that holds the business rules.
- Money is a bare integer. Nothing stops adding dollars to euros.

The cure is not "more layers for their own sake". It is one specific rule.

## 3. The dependency rule and the domain core

**The dependency rule:** source-code dependencies point **inwards**, towards the business rules. The domain imports nothing about databases or the web. The database code and the web code import the domain.

```text
   [ HTTP adapter ]   [ SQLite adapter ]   [ test fakes ]      <- outside: details
          \                  |                   /
           v                 v                  v
        [ use cases (application layer) ]                       <- orchestration
                         |
                         v
        [ domain: entities, value objects, rules ]              <- inside: knows nothing of the outside
```

Start from the inside. The domain is plain Python: no `sqlite3`, no `http`.

```python
class DomainError(Exception):
    pass

@dataclass(frozen=True)
class Money:
    cents: int
    currency: str = "USD"
    def __post_init__(self):
        if self.cents < 0:
            raise DomainError("money cannot be negative")
    def __add__(self, other):
        if other.currency != self.currency:
            raise DomainError(f"cannot add {other.currency} to {self.currency}")
        return Money(self.cents + other.cents, self.currency)
    def times(self, n):
        return Money(self.cents * n, self.currency)
    def __str__(self):
        return f"{self.cents // 100}.{self.cents % 100:02d} {self.currency}"

@dataclass(frozen=True)
class OrderPlaced:
    order_id: int
    total: Money

@dataclass(frozen=True)
class Line:
    sku: str
    unit_price: Money
    qty: int

class Order:
    """Aggregate root: all changes go through its methods, so its rules cannot be bypassed."""
    MAX_LINES = 10
    APPROVAL_LIMIT = Money(100_000)

    def __init__(self, order_id, customer):
        self.id, self.customer = order_id, customer
        self._lines, self.status = [], "draft"
        self.events = []

    @property
    def lines(self):
        return tuple(self._lines)

    @property
    def total(self):
        total = Money(0)
        for line in self._lines:
            total = total + line.unit_price.times(line.qty)
        return total

    def add_line(self, sku, unit_price, qty):
        if self.status != "draft":
            raise DomainError("a placed order cannot be changed")
        if qty <= 0:
            raise DomainError("quantity must be positive")
        if len(self._lines) >= self.MAX_LINES:
            raise DomainError("an order has at most 10 lines")
        self._lines.append(Line(sku, unit_price, qty))

    def place(self):
        if not self._lines:
            raise DomainError("an order needs at least one item")
        if self.total.cents > self.APPROVAL_LIMIT.cents:
            raise DomainError("orders over 1000.00 need approval")
        self.status = "placed"
        self.events.append(OrderPlaced(self.id, self.total))

order = Order(1, "ada")
order.add_line("pen", Money(250), 2)
order.place()
print(order.status, order.total, order.events)
# placed 5.00 USD [OrderPlaced(order_id=1, total=Money(cents=500, currency='USD'))]
for action in (lambda: order.add_line("ink", Money(900), 1), lambda: Money(5) + Money(5, "EUR"), lambda: Order(2, "bob").place()):
    try:
        action()
    except DomainError as e:
        print("rejected:", e)
# rejected: a placed order cannot be changed
# rejected: cannot add EUR to USD
# rejected: an order needs at least one item
```

This core can be tested in microseconds, reused from anywhere, and read by a business person. Nothing in it can be bypassed: you cannot add a line to a placed order or add dollars to euros, because the rules live inside the objects that own the data.

### The edges of the rule

Two details that confuse people at first:

- The domain may use the **standard library** (`dataclasses`, `decimal`, `datetime`). The rule is about not depending on *infrastructure*: databases, web frameworks, file formats, message brokers, cloud SDKs.
- "Inwards" is about **imports**, not about who calls whom at run time. At run time the HTTP adapter calls the use case, which calls the domain, which (through a port) calls the database adapter. The source code of the domain never names the database adapter.

## 4. Ports and adapters

The domain needs *somewhere to keep orders* but must not know where. So it declares what it needs as a **port**: an interface written in the domain's own words. Each concrete technology is an **adapter** that implements the port.

```python
class OrderRepository(Protocol):
    def next_id(self) -> int: ...
    def save(self, order: Order) -> None: ...
    def get(self, order_id: int) -> Order | None: ...

class InMemoryOrders:
    def __init__(self):
        self._orders, self._next = {}, 1
    def next_id(self):
        self._next += 1
        return self._next - 1
    def save(self, order):
        self._orders[order.id] = order
    def get(self, order_id):
        return self._orders.get(order_id)

class SqliteOrders:
    def __init__(self):
        self.db = sqlite3.connect(":memory:")
        self.db.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT, status TEXT)")
        self.db.execute("CREATE TABLE lines (order_id INTEGER, sku TEXT, price_cents INTEGER, qty INTEGER)")
    def next_id(self):
        return (self.db.execute("SELECT COALESCE(MAX(id), 0) FROM orders").fetchone()[0]) + 1
    def save(self, order):
        with self.db:
            self.db.execute("INSERT OR REPLACE INTO orders VALUES (?, ?, ?)", (order.id, order.customer, order.status))
            self.db.execute("DELETE FROM lines WHERE order_id = ?", (order.id,))
            self.db.executemany("INSERT INTO lines VALUES (?, ?, ?, ?)", [(order.id, l.sku, l.unit_price.cents, l.qty) for l in order.lines])
    def get(self, order_id):
        row = self.db.execute("SELECT customer, status FROM orders WHERE id = ?", (order_id,)).fetchone()
        if row is None:
            return None
        order = Order(order_id, row[0])
        for sku, cents, qty in self.db.execute("SELECT sku, price_cents, qty FROM lines WHERE order_id = ?", (order_id,)):
            order.add_line(sku, Money(cents), qty)
        order.status = row[1]
        return order
```

`Protocol` means "anything with these methods fits"; neither adapter has to inherit from it (see [composition](../composition-design/README.md)). The port speaks the domain's language (`save(order)`, `get(order_id)`), not the database's language (`execute`, `commit`, rows).

Notice what `SqliteOrders.get` does: it **rebuilds** a domain `Order` from rows and returns that. It does not hand out a row object. That is the adapter's job: translate between the outside representation and the inside one.

## 5. The use case and the thin HTTP adapter

The **use case** (application service) sits between the outside world and the domain. It orchestrates: build the aggregate, ask it to do the work, save it, publish its events. It contains no rules of its own and no SQL.

```python
class PlaceOrder:
    """The use case: orchestrates the domain and the ports; knows nothing about HTTP or SQL."""
    def __init__(self, orders: OrderRepository, publish):
        self.orders, self.publish = orders, publish
    def execute(self, customer, items):
        order = Order(self.orders.next_id(), customer)
        for sku, cents, qty in items:
            order.add_line(sku, Money(cents), qty)
        order.place()
        self.orders.save(order)
        for event in order.events:
            self.publish(event)
        return order.id

def post_orders(use_case, body):
    """A thin HTTP-style adapter: translate the request in, translate errors out."""
    try:
        items = [(i["sku"], i["price_cents"], i["qty"]) for i in body["items"]]
        order_id = use_case.execute(body["customer"], items)
    except DomainError as e:
        return 422, {"error": str(e)}
    except KeyError as e:
        return 400, {"error": f"missing field {e}"}
    return 201, {"id": order_id}
```

Look at the order of work in `execute`: the events are published **after** `save` returned. If the save raises, the loop never runs and nobody hears about an order that does not exist.

The HTTP adapter does three jobs only: parse the incoming shape, call the use case, and map errors to status codes (`DomainError` becomes 422, a missing field becomes 400). It holds no business rule.

## 6. The same use case on two adapters

Now the payoff. The **same use case and the same requests** run against two completely different storage technologies, and no business code changes:

```python
request = {"customer": "ada", "items": [{"sku": "pen", "price_cents": 250, "qty": 2}]}
for name, repo in (("memory", InMemoryOrders()), ("sqlite", SqliteOrders())):
    published = []
    use_case = PlaceOrder(repo, published.append)
    print(name, post_orders(use_case, request), post_orders(use_case, {"customer": "ada", "items": []}), post_orders(use_case, {}), len(published))
    saved = repo.get(1)
    print(name, saved.status, str(saved.total), published[0])
# memory (201, {'id': 1}) (422, {'error': 'an order needs at least one item'}) (400, {'error': "missing field 'items'"}) 1
# memory placed 5.00 USD OrderPlaced(order_id=1, total=Money(cents=500, currency='USD'))
# sqlite (201, {'id': 1}) (422, {'error': 'an order needs at least one item'}) (400, {'error': "missing field 'items'"}) 1
# sqlite placed 5.00 USD OrderPlaced(order_id=1, total=Money(cents=500, currency='USD'))
```

The output is identical apart from the label. The rejected order and the malformed request never reached storage, and only one event was published.

## 7. Testing with fakes

The second payoff is testing. The core needs no database, no network and no files. A **fake** is a small working stand-in (like `InMemoryOrders`); a **spy** records what happened so a test can inspect it.

```python
def test_place_order_publishes_event():
    events = []
    use_case = PlaceOrder(InMemoryOrders(), events.append)
    order_id = use_case.execute("bob", [("pen", 100, 3)])
    assert order_id == 1 and events == [OrderPlaced(1, Money(300))]
test_place_order_publishes_event()
print("core test passed with no database, no HTTP, no files")
# core test passed with no database, no HTTP, no files

class SpyOrders(InMemoryOrders):
    """A fake that also counts saves, so a test can assert 'nothing was saved'."""
    def __init__(self):
        super().__init__()
        self.saves = 0
    def save(self, order):
        self.saves += 1
        super().save(order)

spy, seen = SpyOrders(), []
case = PlaceOrder(spy, seen.append)
try:
    case.execute("eve", [("pen", 100, 0)])
except DomainError as e:
    print("rejected:", e)
# rejected: quantity must be positive
print("saves:", spy.saves, "events:", seen)
# saves: 0 events: []
```

Keep a small number of slower **integration tests** that exercise the real adapters (does `SqliteOrders` really round-trip an order?). The architecture lets most tests be fast and a few be thorough.

```python
def test_sqlite_round_trip():
    repo = SqliteOrders()
    original = Order(repo.next_id(), "zoe")
    original.add_line("ink", Money(900), 2)
    original.place()
    repo.save(original)
    loaded = repo.get(original.id)
    assert (loaded.status, loaded.total, loaded.lines) == (original.status, original.total, original.lines)
test_sqlite_round_trip()
print("adapter round trip passed")
# adapter round trip passed
```

## 8. Where each piece goes

A small project layout that follows the dependency rule:

| Folder | Holds | May import |
|--------|-------|-----------|
| `domain/` | `Money`, `Order`, events, port definitions | standard library only |
| `application/` | use cases such as `PlaceOrder` | `domain` |
| `adapters/` | `SqliteOrders`, HTTP handlers, email senders | `domain`, `application`, third-party libraries |
| `main.py` | builds the objects and connects them | everything |

Ports are declared **with the domain or application layer** (the side that needs them), not with the adapters. That is what makes the arrow point inwards.

## 9. Common mistakes

- **An anemic domain model.** Entities are bags of fields and all rules live in "service" classes, so any code can put an object in an invalid state. Put the rules where the data is.
- **Leaking the ORM.** Returning database row objects from the repository forces the whole application to know about the database again. Return domain objects.
- **An interface for everything.** One implementation and no foreseeable second one? An interface is noise. Introduce a port where you genuinely have, or want in tests, a second implementation: the database, the clock, email, payment providers.
- **Business rules in the adapter.** "Over 1000.00 needs approval" inside the HTTP handler means the batch importer will skip it.
- **Publishing events before the save is safe.** Other systems then react to something that never happened.
- **Ports shaped like the technology.** A port called `run_sql(query)` is a database in disguise. Name it in the domain's words.

## 10. Two real-world examples

**A subscription service changes payment provider.** The business rules (trial length, proration, what happens on failed payment) are in the domain; the provider is hidden behind a `PaymentGateway` port. Moving provider means writing one new adapter and running the existing domain tests against a fake. In a codebase where provider SDK calls are scattered through the rules, the same migration touches hundreds of places and the rules cannot be tested without a sandbox account.

**A booking system gets a second front door.** It began as a web app. Months later the business wants bookings to arrive from a partner's file drop and from a scheduled job. Because the booking rules live in a use case that takes plain arguments, the new entry points are two thin adapters that parse their own input and call the same use case. Nothing about price rules or double-booking checks is copied.

## 11. Practice

1. Add a `cancel()` method to an order: only a placed order can be cancelled, and it records an `OrderCancelled` event. Show the failure before placing.
2. Using a test double, prove that when the domain rejects an order the repository is never asked to save and no event is published, and that a valid order saves exactly once.
3. Write a third adapter that stores orders as JSON text, and run the same use case through it.
4. Write a fake clock port (`now()`) and a use case that stamps the placement time, so a test can assert an exact timestamp.
5. Where should "the quantity must be a number" be checked, and where should "quantity must be positive"? Explain the split.
6. Make the HTTP adapter return 404 for an unknown path and 405 for a wrong method on `/orders`, without touching the use case. Show three calls.

<details><summary>Solutions</summary>

1. The subclass keeps the earlier `Order` untouched; in real code you would add the method to `Order` itself.

   ```python
   @dataclass(frozen=True)
   class OrderCancelled:
       order_id: int

   class CancellableOrder(Order):
       def cancel(self):
           if self.status != "placed":
               raise DomainError("only a placed order can be cancelled")
           self.status = "cancelled"
           self.events.append(OrderCancelled(self.id))

   o = CancellableOrder(9, "eve")
   o.add_line("pen", Money(100), 1)
   try:
       o.cancel()
   except DomainError as e:
       print("before placing:", e)
   # before placing: only a placed order can be cancelled
   o.place()
   o.cancel()
   print(o.status, o.events[-1])
   # cancelled OrderCancelled(order_id=9)
   ```

2. The spy repository from section 7 already counts saves.

   ```python
   spy2, events2 = SpyOrders(), []
   uc = PlaceOrder(spy2, events2.append)
   try:
       uc.execute("eve", [])
   except DomainError as e:
       print("rejected:", e)
   # rejected: an order needs at least one item
   print(spy2.saves, events2)
   # 0 []
   uc.execute("eve", [("pen", 100, 1)])
   print(spy2.saves, len(events2))
   # 1 1
   ```

3. Any class with `next_id`, `save` and `get` fits the port.

   ```python
   import json

   class JsonOrders:
       """A third adapter: orders stored as JSON text."""
       def __init__(self):
           self.store, self._next = {}, 1
       def next_id(self):
           self._next += 1
           return self._next - 1
       def save(self, order):
           self.store[order.id] = json.dumps({"customer": order.customer, "status": order.status, "lines": [[l.sku, l.unit_price.cents, l.qty] for l in order.lines]})
       def get(self, order_id):
           raw = self.store.get(order_id)
           if raw is None:
               return None
           data = json.loads(raw)
           order = Order(order_id, data["customer"])
           for sku, cents, qty in data["lines"]:
               order.add_line(sku, Money(cents), qty)
           order.status = data["status"]
           return order

   json_repo = JsonOrders()
   print(post_orders(PlaceOrder(json_repo, lambda e: None), request), json_repo.get(1).total)
   # (201, {'id': 1}) 5.00 USD
   ```

4. A `Clock` port with a real and a fixed implementation. The use case receives whichever one it is given.

   ```python
   from datetime import datetime, timezone

   class SystemClock:
       def now(self):
           return datetime.now(timezone.utc)

   class FixedClock:
       def __init__(self, moment):
           self.moment = moment
       def now(self):
           return self.moment

   class PlaceOrderStamped(PlaceOrder):
       def __init__(self, orders, publish, clock):
           super().__init__(orders, publish)
           self.clock, self.placed_at = clock, {}
       def execute(self, customer, items):
           order_id = super().execute(customer, items)
           self.placed_at[order_id] = self.clock.now()
           return order_id

   fixed = FixedClock(datetime(2030, 1, 2, 3, 4, 5, tzinfo=timezone.utc))
   stamped = PlaceOrderStamped(InMemoryOrders(), lambda e: None, fixed)
   oid = stamped.execute("ann", [("pen", 100, 1)])
   print(stamped.placed_at[oid].isoformat())
   # 2030-01-02T03:04:05+00:00
   ```

5. "Is it a number at all?" is a **boundary** concern: the HTTP adapter parses and rejects malformed input before it reaches the domain. "Must be positive" is a **business rule** and lives in `Order.add_line`, so every entry point (web, batch, admin tool) gets it for free.

6. Routing is adapter work, so it lives in a small router function in front of `post_orders`.

   ```python
   def route(use_case, method, path, body):
       if path != "/orders":
           return 404, {"error": "not found"}
       if method != "POST":
           return 405, {"error": "method not allowed"}
       return post_orders(use_case, body)

   routed = PlaceOrder(InMemoryOrders(), lambda e: None)
   print(route(routed, "POST", "/orders", request), route(routed, "GET", "/orders", {}), route(routed, "POST", "/nope", {}))
   # (201, {'id': 1}) (405, {'error': 'method not allowed'}) (404, {'error': 'not found'})
   ```

</details>

## 12. Check yourself

1. What makes a decision "architectural"?
2. State the dependency rule in one sentence.
3. What is a port, and what is an adapter?
4. Why does the use case publish domain events only after saving?
5. Which layer should declare the repository port, and why?
6. Why should the repository return domain objects rather than database rows?
7. Name two situations where ports and adapters are not worth it.
8. What is the difference between a fake and a spy, and which one did `InMemoryOrders` start as?

<details><summary>Answers</summary>

1. It is expensive to change later: it affects many parts or many people. Renaming a variable is not architectural; welding rules to a database schema is.
2. Source-code dependencies point inwards: infrastructure and frameworks depend on the domain, never the reverse.
3. A port is an interface the domain declares in its own terms for something it needs (such as storing orders). An adapter is a concrete implementation of it for one technology (SQLite, memory, JSON).
4. If the save fails or rolls back, nobody should hear about an event that did not happen.
5. The domain or application layer, the side that needs it. Then the adapter imports the port and the arrow points inwards. If the adapters owned the interface, the domain would have to import them.
6. Row objects tie every caller to the database library and its quirks. Domain objects keep that knowledge inside the adapter, so swapping storage changes one class.
7. A throwaway script or prototype, and a plain CRUD app with almost no business rules.
8. A fake is a lightweight working implementation (`InMemoryOrders`). A spy also records calls (`SpyOrders` counts saves) so a test can assert what happened. `InMemoryOrders` is a fake; `SpyOrders` adds the spying.

</details>

[Back to Object-Oriented Design](../README.md)
