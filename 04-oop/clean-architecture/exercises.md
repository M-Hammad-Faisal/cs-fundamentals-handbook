# Clean Architecture: Exercises

These problems go with the [Clean Architecture lesson](README.md). Try each one before opening its solution.

## Problems

### Ports and Adapters in Practice

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

# (201, {'id': 1, 'total_cents': 500})
# (422, {'error': 'an order needs at least one item'})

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
# placed 5.00 USD [OrderPlaced(order_id=1, total=Money(cents=500, currency='USD'))]
for action in (lambda: order.add_line("ink", Money(900), 1), lambda: Money(5) + Money(5, "EUR"), lambda: Order(2, "bob").place()):
    try:
        action()
    except DomainError as e:
        print("rejected:", e)
# rejected: a placed order cannot be changed
# rejected: cannot add EUR to USD
# rejected: an order needs at least one item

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

def test_place_order_publishes_event():
    events = []
    use_case = PlaceOrder(InMemoryOrders(), events.append)
    order_id = use_case.execute("bob", [("pen", 100, 3)])
    assert order_id == 1 and events == [OrderPlaced(1, Money(300))]
test_place_order_publishes_event()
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
# saves: 0 events: []

def test_sqlite_round_trip():
    repo = SqliteOrders()
    original = Order(repo.next_id(), "zoe")
    original.add_line("ink", Money(900), 2)
    original.place()
    repo.save(original)
    loaded = repo.get(original.id)
    assert (loaded.status, loaded.total, loaded.lines) == (original.status, original.total, original.lines)
test_sqlite_round_trip()
# adapter round trip passed
```

</details>

1. Add a `cancel()` method to an order: only a placed order can be cancelled, and it records an `OrderCancelled` event. Show the failure before placing.
2. Using a test double, prove that when the domain rejects an order the repository is never asked to save and no event is published, and that a valid order saves exactly once.
3. Write a third adapter that stores orders as JSON text, and run the same use case through it.
4. Write a fake clock port (`now()`) and a use case that stamps the placement time, so a test can assert an exact timestamp.
5. Where should "the quantity must be a number" be checked, and where should "quantity must be positive"? Explain the split.
6. Make the HTTP adapter return 404 for an unknown path and 405 for a wrong method on `/orders`, without touching the use case. Show three calls.

<details><summary>Solutions</summary>

1. The subclass keeps the earlier `Order` untouched; in real code you would add the method to `Order` itself.

   ```python no-run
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

   ```python no-run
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

   ```python no-run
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

   ```python no-run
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

   ```python no-run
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

### Keeping Architecture Honest

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import ast
import sqlite3
import sys
from dataclasses import dataclass
from typing import Protocol

FORBIDDEN = {"sqlite3", "http", "requests", "flask", "sqlalchemy"}

def imported_roots(source):
    """Top-level package names imported by a piece of source code."""
    found = []
    for node in ast.walk(ast.parse(source)):
        if isinstance(node, ast.Import):
            found += [a.name.split(".")[0] for a in node.names]
        elif isinstance(node, ast.ImportFrom) and node.module:
            found.append(node.module.split(".")[0])
    return sorted(set(found))

def forbidden_imports(source, forbidden=FORBIDDEN):
    return sorted(set(imported_roots(source)) & forbidden)

good_domain = "from dataclasses import dataclass\nimport math\n"
bad_domain = "import sqlite3\nfrom sqlalchemy.orm import Session\nimport math\n"
# [] ['sqlalchemy', 'sqlite3']

LAYER_RULES = {
    "domain": set(),                          # may import only the standard library
    "application": {"domain"},
    "adapters": {"domain", "application"},    # plus any third-party library
}
STDLIB = set(sys.stdlib_module_names)

def layer_violations(modules):
    problems = []
    for name, source in sorted(modules.items()):
        layer = name.split(".")[0]
        for root in imported_roots(source):
            if root in LAYER_RULES:
                if root != layer and root not in LAYER_RULES[layer]:
                    problems.append(f"{name}: {layer} may not import {root}")
            elif root not in STDLIB and layer != "adapters":
                problems.append(f"{name}: {layer} may not use third-party '{root}'")
    return problems

codebase = {
    "domain.order": "from dataclasses import dataclass\nimport math\n",
    "domain.ports": "from typing import Protocol\n",
    "application.place_order": "from domain.order import Order\nfrom domain.ports import OrderRepository\n",
    "adapters.sqlite_orders": "import sqlite3\nfrom domain.order import Order\n",
    "adapters.http": "from application.place_order import PlaceOrder\nimport flask\n",
}
# []

broken = dict(codebase)
broken["domain.pricing"] = "from adapters.sqlite_orders import SqliteOrders\n"
broken["application.report"] = "import requests\nfrom adapters.http import post\n"
for line in layer_violations(broken):
    print(line)
# application.report: application may not import adapters
# application.report: application may not use third-party 'requests'
# domain.pricing: domain may not import adapters

def import_graph(modules):
    graph = {}
    for name, source in modules.items():
        graph[name] = sorted(m for m in modules if any(
            n.module == m for n in ast.walk(ast.parse(source)) if isinstance(n, ast.ImportFrom)))
    return graph

def find_cycle(graph):
    state = {}                      # missing = new, 1 = on the current path, 2 = finished
    def visit(node, path):
        state[node] = 1
        for nxt in graph.get(node, []):
            if state.get(nxt) == 1:
                return path[path.index(nxt):] + [nxt]
            if nxt not in state:
                found = visit(nxt, path + [nxt])
                if found:
                    return found
        state[node] = 2
        return None
    for start in sorted(graph):
        if start not in state:
            found = visit(start, [start])
            if found:
                return found
    return None

# None

looping = {
    "shop.cart": "from shop.pricing import price\n",
    "shop.pricing": "from shop.discounts import discount\n",
    "shop.discounts": "from shop.cart import Cart\n",
}
# ['shop.cart', 'shop.pricing', 'shop.discounts', 'shop.cart']

ADR = """# ADR 7: Use the modular monolith for the first release
Status: accepted
Context: one team of six, unclear boundaries, one database.
Decision: one deployable with separate modules for sales and shipping; modules talk through interfaces.
Consequences: simple deploys and transactions now; splitting a module out later is cheap if the interfaces hold."""

REQUIRED = ("Status", "Context", "Decision", "Consequences")

def check_adr(text):
    lines = text.splitlines()
    present = {line.split(":")[0] for line in lines[1:] if ":" in line}
    return {"title": lines[0].lstrip("# "), "missing": [r for r in REQUIRED if r not in present]}

# {'title': 'ADR 7: Use the modular monolith for the first release', 'missing': []}
# {'title': 'ADR 8: Use a queue', 'missing': ['Context', 'Consequences']}

def boundary_violations(modules):
    """A module may import another module only through its 'api'."""
    problems = []
    for name, source in sorted(modules.items()):
        mine = name.split(".")[0]
        for node in ast.walk(ast.parse(source)):
            if isinstance(node, ast.ImportFrom) and node.module:
                parts = node.module.split(".")
                if parts[0] != mine and parts[0] in {m.split(".")[0] for m in modules} and parts[1:2] != ["api"]:
                    problems.append(f"{name} reaches into {node.module}")
    return problems

monolith = {
    "sales.api": "from sales.internal import discounts\n",
    "sales.internal": "x = 1\n",
    "shipping.labels": "from sales.api import price_of\n",
    "shipping.rates": "from sales.internal import discounts\n",
}
# ['shipping.rates reaches into sales.internal']

def fan_in_out(modules):
    graph = import_graph(modules)
    fan_out = {m: len(deps) for m, deps in graph.items()}
    fan_in = {m: sum(m in deps for deps in graph.values()) for m in graph}
    return fan_in, fan_out

hub_world = {
    "app.utils": "x = 1\n",
    "app.orders": "from app.utils import x\n",
    "app.billing": "from app.utils import x\nfrom app.orders import y\n",
    "app.reports": "from app.utils import x\nfrom app.orders import y\nfrom app.billing import z\n",
}
fan_in, fan_out = fan_in_out(hub_world)
# [('app.utils', 3), ('app.orders', 2), ('app.billing', 1), ('app.reports', 0)]
# [('app.reports', 3), ('app.billing', 2), ('app.orders', 1), ('app.utils', 0)]

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE subs (customer TEXT, plan TEXT, seats INTEGER, months INTEGER)")
db.executemany("INSERT INTO subs VALUES (?, ?, ?, ?)", [("ada", "team", 5, 14), ("bob", "solo", 1, 3), ("cy", "team", 25, 30)])
sent = []

def send_monthly_invoices():
    for customer, plan, seats, months in db.execute("SELECT customer, plan, seats, months FROM subs ORDER BY customer").fetchall():
        price = 1000 if plan == "solo" else 800 * seats
        if seats > 20:
            price = price * 90 // 100
        if months >= 12:
            price = price * 95 // 100
        sent.append(f"to {customer}: {price // 100}.{price % 100:02d}")

send_monthly_invoices()
# ['to ada: 38.00', 'to bob: 10.00', 'to cy: 171.00']

golden = list(sent)
# 3 invoices recorded

@dataclass(frozen=True)
class Subscription:
    customer: str
    plan: str
    seats: int
    months: int

def monthly_price_cents(sub):
    price = 1000 if sub.plan == "solo" else 800 * sub.seats
    if sub.seats > 20:
        price = price * 90 // 100        # volume discount
    if sub.months >= 12:
        price = price * 95 // 100        # loyalty discount
    return price

# 17100 1000

class SubscriptionSource(Protocol):
    def all(self) -> list[Subscription]: ...

class Mailer(Protocol):
    def send(self, to: str, text: str) -> None: ...

class SendInvoices:
    def __init__(self, source: SubscriptionSource, mailer: Mailer):
        self.source, self.mailer = source, mailer
    def execute(self):
        for sub in self.source.all():
            cents = monthly_price_cents(sub)
            self.mailer.send(sub.customer, f"{cents // 100}.{cents % 100:02d}")

class SqliteSubscriptions:
    def __init__(self, connection):
        self.connection = connection
    def all(self):
        rows = self.connection.execute("SELECT customer, plan, seats, months FROM subs ORDER BY customer").fetchall()
        return [Subscription(*row) for row in rows]

class ListMailer:
    def __init__(self):
        self.outbox = []
    def send(self, to, text):
        self.outbox.append(f"to {to}: {text}")

mailer = ListMailer()
SendInvoices(SqliteSubscriptions(db), mailer).execute()
# True
# ['to ada: 38.00', 'to bob: 10.00', 'to cy: 171.00']

class FixedSource:
    def __init__(self, subs):
        self.subs = subs
    def all(self):
        return self.subs

edge = [Subscription("a", "team", 20, 11), Subscription("b", "team", 21, 12)]
check_mailer = ListMailer()
SendInvoices(FixedSource(edge), check_mailer).execute()
# ['to a: 160.00', 'to b: 143.64']
```

</details>

1. Extend `layer_violations` so that two different adapter modules may not import each other. Show a violating example.
2. Use `find_cycle` to show that a two-module cycle (`a` imports `b`, `b` imports `a`) is detected, and that a chain without a loop returns `None`.
3. Write `check_adr` output for an ADR that has all four parts but a blank line between them. Is "Status" still found?
4. Use `boundary_violations` to prove that moving `shipping.rates` to import `sales.api` fixes the problem.
5. Show the exact price for 21 team seats at 12 months with `monthly_price_cents`, and confirm the order of the two discounts (volume first, then loyalty) matters because of integer rounding.
6. Add a `Mailer` that fails on one customer, and show how a use case that catches the failure per customer keeps going. Keep it a few lines.

<details><summary>Solutions</summary>

1. Add a rule inside the loop that compares sibling adapter modules.

   ```python no-run
   def layer_violations_strict(modules):
       problems = layer_violations(modules)
       for name, source in sorted(modules.items()):
           if name.startswith("adapters."):
               for node in ast.walk(ast.parse(source)):
                   if isinstance(node, ast.ImportFrom) and node.module and node.module.startswith("adapters.") and node.module != name:
                       problems.append(f"{name}: adapters may not import each other ({node.module})")
       return problems

   print(layer_violations_strict({**codebase, "adapters.http": "from adapters.sqlite_orders import SqliteOrders\n"}))
   # ['adapters.http: adapters may not import each other (adapters.sqlite_orders)']
   ```

2. Both outcomes:

   ```python no-run
   two = {"a.x": "from a.y import f\n", "a.y": "from a.x import g\n"}
   chain = {"a.x": "from a.y import f\n", "a.y": "z = 1\n"}
   print(find_cycle(import_graph(two)), find_cycle(import_graph(chain)))
   # ['a.x', 'a.y', 'a.x'] None
   ```

3. Yes. Blank lines contain no colon, so they are ignored:

   ```python no-run
   spaced = "# ADR 9: Spaced\nStatus: accepted\n\nContext: c\n\nDecision: d\n\nConsequences: q"
   print(check_adr(spaced))
   # {'title': 'ADR 9: Spaced', 'missing': []}
   ```

4. After the fix there is nothing left to report:

   ```python no-run
   fixed = {**monolith, "shipping.rates": "from sales.api import price_of\n"}
   print(boundary_violations(fixed))
   # []
   ```

5. 21 seats cost 16800 cents; 90 percent of it is 15120, then 95 percent of that is 14364. With these round numbers the other order gives the same answer, so find a price where integer division makes them differ:

   ```python no-run
   print(monthly_price_cents(Subscription("t", "team", 21, 12)))
   # 14364
   print(next((p, p * 90 // 100 * 95 // 100, p * 95 // 100 * 90 // 100) for p in range(1, 400) if p * 90 // 100 * 95 // 100 != p * 95 // 100 * 90 // 100))
   # (11, 8, 9)
   ```

   At 11 cents the two orders differ by a cent (volume first gives 8, loyalty first gives 9). That is why the order of rounding steps belongs in a test, not in someone's memory.

6. Catch the failure per customer and carry on:

   ```python no-run
   class FlakyMailer(ListMailer):
       def send(self, to, text):
           if to == "a":
               raise ConnectionError("smtp down")
           super().send(to, text)

   def send_all_tolerant(source, mailer):
       failed = []
       for sub in source.all():
           try:
               mailer.send(sub.customer, str(monthly_price_cents(sub)))
           except ConnectionError:
               failed.append(sub.customer)
       return failed

   flaky = FlakyMailer()
   print(send_all_tolerant(FixedSource(edge), flaky), flaky.outbox)
   # ['a'] ['to b: 14364']
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Ports and Adapters in Practice](01-ports-and-adapters-in-practice.md) · [Keeping Architecture Honest](02-keeping-architecture-honest.md)
