# Software Architecture: Layers, Ports and Adapters, and Domain-Driven Design

**Prerequisites:** [SOLID](../solid/README.md), [Composition and design](../composition-design/README.md), [Testing in depth](../../08-modern-python/testing-in-depth/README.md). Everything below uses only the standard library.

## 1. In plain words

**Architecture is the set of decisions that are expensive to change later.** Which parts exist, who is allowed to talk to whom, where the data lives. Naming a variable is not architecture, because you can rename it in a minute. Deciding that your pricing rules are welded to your database schema is architecture, because undoing it means touching everything.

Think of a restaurant. The recipes (what the business knows) should not change just because the restaurant swaps its gas stove for an induction hob, or the waiters start taking orders on tablets instead of paper. If the recipe is written on the hob itself, every kitchen upgrade rewrites the recipe. Good architecture keeps the **recipes in the middle** and the **hobs, tablets and delivery apps around the edge**, so the edge can change without the middle noticing.

The big idea of this lesson in one sentence: **business rules should not know about databases, web frameworks or files; those details should depend on the business rules, not the other way round.**

Three tools, in order:

1. **Ports and adapters** (also called hexagonal or clean architecture): the structure that keeps the middle independent.
2. **Domain-driven design (DDD)**: how to model the middle so that it is correct and speaks the language of the business.
3. **Judgement**: when all of this is too much. For a small script it is.

## 2. The problem: a tangled version

Here is a "place an order" request handler as many first versions look. HTTP details, business rules and SQL all live in one function.

```python
import ast
import sqlite3
from dataclasses import dataclass, field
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

- To test the rule "orders over 1000.00 need approval" you need a database connection and an HTTP-shaped request.
- The same rule will be needed from a batch import and from an admin tool. Copy and paste is the only reuse on offer.
- Changing from SQLite to PostgreSQL, or from this web style to a queue consumer, means editing the function that holds the business rules.
- Money is a bare integer and nothing stops adding dollars to euros.

The cure is not "more layers for their own sake". It is one specific rule, the dependency rule.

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

`Protocol` means "anything with these methods fits"; neither adapter has to inherit from it (see [composition](../composition-design/README.md)).

The **use case** (application service) is the layer between the outside world and the domain. It orchestrates: build the aggregate, ask it to do the work, save it, publish its events. It contains no rules of its own and no SQL.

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

Now the payoff. The **same use case and the same request** run against two completely different storage technologies, and no business code changes:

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

The second payoff is testing. The core needs no database, no network and no files:

```python
def test_place_order_publishes_event():
    events = []
    use_case = PlaceOrder(InMemoryOrders(), events.append)
    order_id = use_case.execute("bob", [("pen", 100, 3)])
    assert order_id == 1 and events == [OrderPlaced(1, Money(300))]
test_place_order_publishes_event()
print("core test passed with no database, no HTTP, no files")
# core test passed with no database, no HTTP, no files
```

Keep a small number of slower **integration tests** that exercise the real adapters (does `SqliteOrders` really round-trip an order?). The architecture lets most tests be fast and a few be thorough.

## 5. Domain-driven design essentials

Ports and adapters protect the middle. **Domain-driven design** is about what to put *in* the middle and how to model it. The vocabulary is large; these are the parts that earn their place.

- **Ubiquitous language.** Developers and domain experts use the same words, and the code uses them too. If the business says "place an order" and "approval limit", the code has `Order.place()` and `APPROVAL_LIMIT`, not `process()` and `MAX_VAL`.
- **Value object.** Defined entirely by its values, immutable, with no identity. `Money(500, "USD")` equals any other `Money(500, "USD")`. It validates itself, so an invalid one cannot exist (see `Money` above: negative amounts and mixed currencies are impossible).
- **Entity.** Defined by identity that persists while its attributes change. Order number 1 is the same order whether it is a draft or placed.
- **Aggregate and aggregate root.** A cluster of objects treated as one consistency unit, entered only through one object, the root. `Order` owns its `Line`s; outside code cannot reach in and append to the list (the `lines` property hands out a tuple copy). **The rule: load and save whole aggregates, and keep each transaction within one aggregate.** This is what protects the invariants ("at most ten lines", "placed orders are frozen").
- **Domain event.** A fact that happened, in the past tense: `OrderPlaced`. The aggregate records it; the use case publishes it only **after** the save succeeds, so other parts of the system never hear about something that was rolled back.
- **Bounded context.** The same word means different things in different parts of a business. To Sales a "customer" has a credit limit and a VIP flag; to Shipping a "customer" is just somebody to hand a parcel to. Trying to build one giant `Customer` class for everyone creates a model nobody understands. Instead each context has its own model, and a translator sits between them.

The translator is called an **anti-corruption layer**. It stops one context's concepts leaking into another:

```python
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

def to_recipient(customer: SalesCustomer) -> Recipient:
    """The anti-corruption layer: Shipping does not learn what 'VIP' or 'credit limit' mean in Sales."""
    return Recipient(label=customer.name.title(), needs_signature=customer.credit_limit.cents > 50_000 or customer.vip)

print(to_recipient(SalesCustomer(7, "ada lovelace", Money(200_000), False)), to_recipient(SalesCustomer(8, "bob", Money(1_000), False)))
# Recipient(label='Ada Lovelace', needs_signature=True) Recipient(label='Bob', needs_signature=False)
```

Shipping now depends on `Recipient`, which it owns. If Sales renames "VIP" next year, only `to_recipient` changes.

## 6. Keeping the architecture honest: fitness functions and ADRs

Architecture rules that live only in a wiki get broken within months. A **fitness function** is an automated check that fails the build when an architecture rule is violated. The dependency rule is easy to check: parse the domain's source and list what it imports.

```python
FORBIDDEN = {"sqlite3", "http", "requests", "flask", "sqlalchemy"}

def forbidden_imports(source, forbidden=FORBIDDEN):
    found = []
    for node in ast.walk(ast.parse(source)):
        if isinstance(node, ast.Import):
            found += [a.name.split(".")[0] for a in node.names]
        elif isinstance(node, ast.ImportFrom) and node.module:
            found.append(node.module.split(".")[0])
    return sorted(set(found) & forbidden)

good_domain = "from dataclasses import dataclass\nimport math\n"
bad_domain = "import sqlite3\nfrom sqlalchemy.orm import Session\nimport math\n"
print(forbidden_imports(good_domain), forbidden_imports(bad_domain))
# [] ['sqlalchemy', 'sqlite3']
```

In a real project you would run this over every file in the `domain/` package as an ordinary test. Mature tools exist for it (import linters), but the idea is just this.

An **architecture decision record (ADR)** is a short, dated note that records one decision, so that future readers know *why*, not just *what*. A useful template has four parts:

```python
ADR = """# ADR 7: Use the modular monolith for the first release
Status: accepted
Context: one team of six, unclear boundaries, one database.
Decision: one deployable with separate modules for sales and shipping; modules talk through interfaces.
Consequences: simple deploys and transactions now; splitting a module out later is cheap if the interfaces hold."""
print(ADR.splitlines()[0], len(ADR.splitlines()))
# # ADR 7: Use the modular monolith for the first release 5
```

Write ADRs for decisions that are costly to reverse; skip them for the rest.

## 7. When NOT to use all this

Every layer and interface costs something: more files, more indirection, more names to learn. The benefit only shows when the domain has real rules that change independently of the technology around it.

| Situation | Reasonable approach |
|-----------|--------------------|
| A script, a one-off migration, a prototype | Plain functions. No ports. |
| Mostly "save a form to a table" (CRUD) | A thin framework layer; DDD tactics add little |
| Real business rules, several entry points, long life | Ports and adapters, aggregates, a fitness function |
| Several teams, independent release schedules | Bounded contexts as separate modules, perhaps services |

**Monolith or microservices?** Start with a **modular monolith**: one deployable, strict module boundaries (the fitness function above enforces them). Microservices solve organisational scaling (teams that must release independently) and cost you distributed-systems problems: network failures, no shared transaction, harder debugging. When a business process spans services you need patterns such as [sagas](../../11-distributed-systems/transactions/README.md). Split a module out only when you can name the concrete pain it relieves.

**Technical debt as interest.** Skipping the boundaries to ship faster is a loan. It is sometimes the right loan. See [Requirements, Agile Delivery, Estimation and Technical Debt](02-requirements-agile-estimation-and-technical-debt.md) for a simulation of how the interest accumulates.

## 8. Common mistakes

- **Anemic domain model.** Entities are bags of fields and all rules live in "service" classes, so any code can put an object in an invalid state. Put the rules where the data is.
- **Leaking the ORM.** Returning database row objects from the repository forces the whole application to know about the database again. Return domain objects.
- **An interface for everything.** One implementation and no foreseeable second one? An interface is just noise. Introduce a port where you genuinely have, or want in tests, a second implementation: the database, the clock, email, payment providers.
- **Architecture astronautics.** Seven layers and a mapping class per layer for a form that saves a name. Match the weight of the structure to the weight of the problem.
- **Big aggregates.** An `Order` that owns every customer, product and invoice makes every change contend for the same lock. Keep aggregates small and refer to others by id.
- **Publishing events before the save is safe.** Other systems then react to something that never happened.
- **Rules only in a document.** If nothing fails when the rule is broken, it will be broken.

## 9. Two real-world examples

**A subscription service changes payment provider.** The business rules (trial length, proration, what happens on failed payment) are in the domain; the provider is hidden behind a `PaymentGateway` port. Moving provider means writing one new adapter and running the existing domain tests against a fake. In a codebase where provider SDK calls are scattered through the rules, the same migration touches hundreds of places and the rules cannot be tested without a sandbox account.

**A retailer's "customer" means three things.** Marketing, billing and delivery each keep a `Customer` with different fields and different lifecycles. One shared class grows fields for everyone and every team fears changing it. Splitting into three bounded contexts, with an anti-corruption layer where billing hears about a marketing sign-up, lets each team change its own model. The cost is a little translation code at the seams.

## 10. Practice

1. Add a `cancel()` method to an order: only a placed order can be cancelled, and it records an `OrderCancelled` event. Show the failure before placing.
2. Using a test double, prove that when the domain rejects an order the repository is never asked to save and no event is published.
3. Write a third adapter that stores orders as JSON text, and run the same use case through it.
4. Use the fitness-function helper with a custom forbidden set that only forbids `requests`.
5. Where should "the quantity must be a number" be checked, and where should "quantity must be positive"? Explain the split.
6. The shipping translator says a signature is required above 500.00 (50 000 cents). Show the boundary behaviour at exactly 50 000 and 50 001.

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
   o.place()
   o.cancel()
   print(o.status, o.events[-1])
   # before placing: only a placed order can be cancelled
   # cancelled OrderCancelled(order_id=9)
   ```

2. A recording repository counts saves.

   ```python
   class RecordingOrders(InMemoryOrders):
       def __init__(self):
           super().__init__()
           self.saves = 0
       def save(self, order):
           self.saves += 1
           super().save(order)

   recording = RecordingOrders()
   published_events = []
   uc = PlaceOrder(recording, published_events.append)
   try:
       uc.execute("eve", [])
   except DomainError as e:
       print("rejected:", e)
   print(recording.saves, published_events)
   # rejected: an order needs at least one item
   # 0 []
   uc.execute("eve", [("pen", 100, 1)])
   print(recording.saves, len(published_events))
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

4. Pass your own set:

   ```python
   print(forbidden_imports("import requests\nimport json\n", forbidden={"requests"}))
   # ['requests']
   ```

5. "Is it a number at all?" is a **boundary** concern: the HTTP adapter parses and rejects malformed input before it reaches the domain. "Must be positive" is a **business rule** and lives in `Order.add_line`, so every entry point (web, batch, admin tool) gets it for free.

6. The comparison is strictly greater than, so exactly 50 000 does not need a signature:

   ```python
   boundary = [to_recipient(SalesCustomer(1, "x", Money(c), False)).needs_signature for c in (50_000, 50_001)]
   print(boundary)
   # [False, True]
   ```

</details>

## 11. Check yourself

1. What makes a decision "architectural"?
2. State the dependency rule in one sentence.
3. What is a port, and what is an adapter?
4. Why does the use case publish domain events only after saving?
5. What is the difference between a value object and an entity?
6. Why are aggregates kept small?
7. Name two situations where ports and adapters are not worth it.
8. What does a fitness function give you that a wiki page does not?

<details><summary>Answers</summary>

1. It is expensive to change later: it affects many parts or many people. Renaming a variable is not architectural; welding rules to a database schema is.
2. Source-code dependencies point inwards: infrastructure and frameworks depend on the domain, never the reverse.
3. A port is an interface the domain declares in its own terms for something it needs (such as storing orders). An adapter is a concrete implementation of it for one technology (SQLite, memory, JSON).
4. If the save fails or rolls back, nobody should hear about an event that did not happen.
5. A value object is defined by its values, is immutable and has no identity (`Money`). An entity has an identity that persists while its attributes change (an order).
6. Each aggregate is a consistency and locking boundary. Large aggregates make unrelated changes contend and slow every load and save.
7. A throwaway script or prototype, and a plain CRUD app with almost no business rules.
8. It is automated: the build fails when the rule is broken, so the rule survives staff changes and deadlines.

</details>

[Back to Object-Oriented Design](../README.md)
