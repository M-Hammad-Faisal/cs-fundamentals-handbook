# Software Architecture and Delivery: Exercises

These problems go with the [Software Architecture and Delivery lesson](README.md). Try each one before opening its solution.

## Problems

### Software Architecture

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

# Recipient(label='Ada Lovelace', needs_signature=True) Recipient(label='Bob', needs_signature=False)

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
# [] ['sqlalchemy', 'sqlite3']

ADR = """# ADR 7: Use the modular monolith for the first release
Status: accepted
Context: one team of six, unclear boundaries, one database.
Decision: one deployable with separate modules for sales and shipping; modules talk through interfaces.
Consequences: simple deploys and transactions now; splitting a module out later is cheap if the interfaces hold."""
# # ADR 7: Use the modular monolith for the first release 5
```

</details>

1. Add a `cancel()` method to an order: only a placed order can be cancelled, and it records an `OrderCancelled` event. Show the failure before placing.
2. Using a test double, prove that when the domain rejects an order the repository is never asked to save and no event is published.
3. Write a third adapter that stores orders as JSON text, and run the same use case through it.
4. Use the fitness-function helper with a custom forbidden set that only forbids `requests`.
5. Where should "the quantity must be a number" be checked, and where should "quantity must be positive"? Explain the split.
6. The shipping translator says a signature is required above 500.00 (50 000 cents). Show the boundary behaviour at exactly 50 000 and 50 001.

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
   o.place()
   o.cancel()
   print(o.status, o.events[-1])
   # before placing: only a placed order can be cancelled
   # cancelled OrderCancelled(order_id=9)
   ```

2. A recording repository counts saves.

   ```python no-run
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

4. Pass your own set:

   ```python no-run
   print(forbidden_imports("import requests\nimport json\n", forbidden={"requests"}))
   # ['requests']
   ```

5. "Is it a number at all?" is a **boundary** concern: the HTTP adapter parses and rejects malformed input before it reaches the domain. "Must be positive" is a **business rule** and lives in `Order.add_line`, so every entry point (web, batch, admin tool) gets it for free.

6. The comparison is strictly greater than, so exactly 50 000 does not need a signature:

   ```python no-run
   boundary = [to_recipient(SalesCustomer(1, "x", Money(c), False)).needs_signature for c in (50_000, 50_001)]
   print(boundary)
   # [False, True]
   ```

</details>

### Requirements, Agile Delivery, Estimation and Technical Debt

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math, random, statistics
from itertools import permutations
from datetime import datetime

cone = [("idea only", 0.25, 4.0), ("requirements agreed", 0.5, 2.0), ("design done", 0.8, 1.25), ("code nearly done", 0.9, 1.1)]
estimate = 40                                                       # the single-number estimate, in days
for stage, low, high in cone:
    print(f"{stage:<20} {estimate * low:>4.0f} to {estimate * high:>4.0f} days")
# idea only              10 to  160 days
# requirements agreed    20 to   80 days
# design done            32 to   50 days
# code nearly done       36 to   44 days

rng = random.Random(7)
actual = [rng.lognormvariate(math.log(3), 0.6) for _ in range(10_000)]   # 10,000 runs of a "3 day" task
q = statistics.quantiles(actual, n=20)
# median 3.00, mean 3.56, 95th percentile 8.05, longest 25.2
# finished within 3 days: 50%; took more than double: 12%

def shipping_cost(subtotal, express=False):
    base = 0 if subtotal >= 50 else 4.99
    return round(base + (7.5 if express else 0), 2)

class Scenario:
    def __init__(self, title):
        self.title, self.steps, self.ctx = title, [], {}
    def _add(self, kind, text, fn):
        self.steps.append((kind, text, fn))
        return self
    def given(self, text, fn): return self._add("Given", text, fn)
    def when(self, text, fn): return self._add("When", text, fn)
    def then(self, text, fn): return self._add("Then", text, fn)
    def run(self):
        lines, ok = [f"Scenario: {self.title}"], True
        for kind, text, fn in self.steps:
            if not ok:                                              # after a failure, report the rest as skipped
                lines.append(f"  [skipped] {kind} {text}")
                continue
            try:
                result = fn(self.ctx)
            except Exception as exc:
                ok = False
                lines.append(f"  [error]   {kind} {text}: {exc!r}")
                continue
            if kind == "Then" and result is not True:
                ok = False
                lines.append(f"  [FAILED]  {kind} {text}")
            else:
                lines.append(f"  [ok]      {kind} {text}")
        return ok, "\n".join(lines)

free = (Scenario("Free shipping from 50")
        .given("a basket of 60", lambda c: c.update(subtotal=60))
        .when("shipping is calculated", lambda c: c.update(cost=shipping_cost(c["subtotal"])))
        .then("shipping is free", lambda c: c["cost"] == 0))
small = (Scenario("Small baskets pay for delivery")
         .given("a basket of 49.99", lambda c: c.update(subtotal=49.99))
         .when("shipping is calculated", lambda c: c.update(cost=shipping_cost(c["subtotal"])))
         .then("shipping is free", lambda c: c["cost"] == 0)      # a wrong expectation, on purpose
         .then("a receipt is printed", lambda c: True))
for scenario in (free, small):
    ok, report = scenario.run()
    print(report)
    print("PASS" if ok else "FAIL")
# Scenario: Free shipping from 50
#   [ok]      Given a basket of 60
#   [ok]      When shipping is calculated
#   [ok]      Then shipping is free
# PASS
# Scenario: Small baskets pay for delivery
#   [ok]      Given a basket of 49.99
#   [ok]      When shipping is calculated
#   [FAILED]  Then shipping is free
#   [skipped] Then a receipt is printed
# FAIL

definition_of_done = ["code reviewed", "tests pass in CI", "acceptance criteria demonstrated", "documentation updated", "deployed to staging"]

def is_done(checks):
    missing = [c for c in definition_of_done if c not in checks]
    return not missing, missing

# (False, ['acceptance criteria demonstrated', 'documentation updated'])

def simulate_flow(wip_limit, workers=3, p_done=0.5, ticks=20_000, seed=3):
    rng = random.Random(seed)
    in_progress, cycle_times, wip_total = [], [], 0                 # in_progress holds each item's start tick, oldest first
    for t in range(ticks):
        while len(in_progress) < wip_limit:                         # pull new work only while under the limit
            in_progress.append(t)
        wip_total += len(in_progress)
        still = []
        for i, start in enumerate(in_progress):
            if i < workers and rng.random() < p_done:               # the first `workers` items are being worked on
                cycle_times.append(t - start + 1)
            else:
                still.append(start)
        in_progress = still
    return wip_total / ticks, len(cycle_times) / ticks, statistics.fmean(cycle_times)

# limit   WIP  throughput  cycle  WIP/throughput
for limit in (1, 2, 3, 6, 12, 24):
    wip, throughput, cycle = simulate_flow(limit)
    print(f"{limit:>5} {wip:5.1f} {throughput:11.3f} {cycle:6.2f} {wip / throughput:15.2f}")
#     1   1.0       0.499   2.00            2.00
#     2   2.0       1.000   2.00            2.00
#     3   3.0       1.496   2.01            2.01
#     6   6.0       1.496   4.01            4.01
#    12  12.0       1.496   8.02            8.02
#    24  24.0       1.496  16.04           16.05

history = [4, 7, 3, 6, 5, 8, 2, 6, 5, 4, 7, 3]                      # items finished in each of the last 12 sprints
backlog = 40

def forecast(history, backlog, runs=10_000, added=0, seed=1, cap=200):
    rng = random.Random(seed)
    results = []
    for _ in range(runs):
        remaining, sprints = backlog, 0
        while sprints < cap:
            sprints += 1
            remaining -= rng.choice(history)                        # one sprint, drawn from the real past
            if remaining <= 0:
                break
            remaining += added                                      # new scope arriving each sprint (0 by default)
        results.append(sprints)
    return sorted(results)

def percentile(sorted_values, p):
    return sorted_values[math.ceil(p / 100 * len(sorted_values)) - 1]

average = statistics.fmean(history)
# 5.0 8
runs = forecast(history, backlog)
# {50: 8, 80: 9, 95: 10}
# 53% of simulated futures finish by sprint 8

def pert_sample(rng, o, m, p):
    a = 1 + 4 * (m - o) / (p - o)
    b = 1 + 4 * (p - m) / (p - o)
    return o + (p - o) * rng.betavariate(a, b)

tasks = [(1, 2, 8), (1, 3, 9), (2, 4, 10), (1, 2, 6), (2, 3, 12), (1, 1, 5), (2, 5, 14), (1, 2, 7)]   # (O, M, P) in days
optimistic = sum(t[0] for t in tasks)
likely = sum(t[1] for t in tasks)
pert_mean = sum((o + 4 * m + p) / 6 for o, m, p in tasks)
pert_sd = math.sqrt(sum(((p - o) / 6) ** 2 for o, m, p in tasks))   # independent tasks: variances add
# 11 22 28.3 3.7

rng = random.Random(11)
totals = sorted(sum(pert_sample(rng, *t) for t in tasks) for _ in range(10_000))
# simulated mean 28.3 days
for label, plan in (("sum of optimistic", optimistic), ("sum of most likely", likely), ("sum of PERT means", pert_mean)):
    print(f"{label:<19} {plan:>5.1f} days: finished by then in {sum(t <= plan for t in totals) / len(totals):.1%} of runs")
# sum of optimistic    11.0 days: finished by then in 0.0% of runs
# sum of most likely   22.0 days: finished by then in 4.2% of runs
# sum of PERT means    28.3 days: finished by then in 51.7% of runs
# 31.5 34.7
# 31.5 34.5

items = [("Rewrite settings page", 2, 5), ("Fix checkout bug", 20, 1), ("New dashboard", 8, 6),
         ("Security patch", 30, 2), ("Dark mode", 1, 3), ("Export to CSV", 6, 2)]    # (name, cost of delay per week, weeks of work)

def total_delay_cost(order):
    finish = total = 0
    for name, cod, weeks in order:
        finish += weeks                                             # the week this item is delivered
        total += cod * finish                                       # it cost `cod` for every week we waited
    return total

def wsjf_order(items):
    return sorted(items, key=lambda i: i[1] / i[2], reverse=True)

best = min(permutations(items), key=total_delay_cost)               # try all 720 orders
# 777 279 279
# ['Fix checkout bug', 'Security patch', 'Export to CSV', 'New dashboard', 'Rewrite settings page', 'Dark mode']

def simulate_debt(policy, sprints=40, rate=0.1):
    debt = cumulative = 0.0
    totals = []
    for t in range(1, sprints + 1):
        mode = policy(t, debt)
        if mode == "repay" and debt <= 0:
            mode = "clean"
        interest = rate * debt
        if mode == "shortcut":
            raw = 20
            debt += 4
        elif mode == "clean":
            raw = 16
        else:                                                       # repay: part of the capacity pays down debt
            paid = min(8, debt)
            raw = 16 - paid
            debt -= paid
        cumulative += max(0, raw - interest)
        totals.append(cumulative)
    return totals

def always_clean(t, debt): return "clean"
def always_shortcut(t, debt): return "shortcut"
def shortcut_then_repay(k):
    def policy(t, debt):
        if t <= k:
            return "shortcut"
        return "repay" if debt > 0 else "clean"
    return policy

policies = {"always clean": always_clean, "always shortcut": always_shortcut,
            "3 shortcuts, repay": shortcut_then_repay(3), "8 shortcuts, repay": shortcut_then_repay(8)}
# cumulative points at    sprint 1  sprint 5 sprint 10 sprint 20 sprint 40
for name, policy in policies.items():
    totals = simulate_debt(policy)
    print(f"{name:<22}" + "".join(f"{totals[s - 1]:>10.1f}" for s in (1, 5, 10, 20, 40)))
# always clean                16.0      80.0     160.0     320.0     640.0
# always shortcut             20.0      96.0     182.0     324.0     488.0
# 3 shortcuts, repay          20.0      77.2     157.2     317.2     637.2
# 8 shortcuts, repay          20.0      96.0     159.2     300.8     620.8

def first_sprint_behind(rate):
    clean, shortcut = simulate_debt(always_clean, 100, rate), simulate_debt(always_shortcut, 100, rate)
    return next(i + 1 for i in range(100) if shortcut[i] < clean[i])

for rate in (0.05, 0.1, 0.2):
    print(f"interest {rate:.0%} per sprint: the shortcut team falls behind the clean team in sprint {first_sprint_behind(rate)}")
# interest 5% per sprint: the shortcut team falls behind the clean team in sprint 42
# interest 10% per sprint: the shortcut team falls behind the clean team in sprint 22
# interest 20% per sprint: the shortcut team falls behind the clean team in sprint 12

def at(day, hour):
    return datetime(2026, 3, day, hour)

deployments = [
    {"commit": at(2, 9), "deployed": at(2, 15), "failed": False},
    {"commit": at(3, 10), "deployed": at(4, 11), "failed": False},
    {"commit": at(5, 14), "deployed": at(6, 9), "failed": True, "restored": at(6, 10)},
    {"commit": at(9, 9), "deployed": at(9, 16), "failed": False},
    {"commit": at(11, 11), "deployed": at(12, 10), "failed": False},
    {"commit": at(12, 13), "deployed": at(13, 12), "failed": False},
    {"commit": at(16, 10), "deployed": at(17, 15), "failed": True, "restored": at(17, 19)},
    {"commit": at(18, 9), "deployed": at(18, 14), "failed": False},
    {"commit": at(23, 9), "deployed": at(24, 11), "failed": False},
    {"commit": at(25, 10), "deployed": at(26, 10), "failed": False},
]                                                                   # four weeks of deployments

def hours(delta):
    return delta.total_seconds() / 3600

weeks = 4
# deployment frequency: 2.5 per week
# median lead time: 23.0 hours
# change failure rate: 20%
# median time to restore: 2.5 hours

for added in (0, 1, 2):
    print(f"{added} new item(s) per sprint: 80 percent confident by sprint {percentile(forecast(history, backlog, added=added), 80)}")
# 0 new item(s) per sprint: 80 percent confident by sprint 9
# 1 new item(s) per sprint: 80 percent confident by sprint 11
# 2 new item(s) per sprint: 80 percent confident by sprint 15

def goodhart(target, sprints=12, seed=5):
    rng = random.Random(seed)
    inflation = 1.0
    rows = []
    for _ in range(sprints):
        done = 5 + rng.choice([-1, 0, 0, 1])                        # items genuinely finished this sprint
        if target:
            inflation *= 1.08                                       # points quietly inflate 8% per sprint
        rows.append((done, round(done * 3 * inflation)))            # honest size: 3 points per item
    return rows

honest, targeted = goodhart(False), goodhart(True)
for s in (0, 3, 7, 11):
    print(f"sprint {s + 1:>2}: items done {honest[s][0]} | points without a target {honest[s][1]:>2} | points when velocity is the target {targeted[s][1]:>2}")
# sprint  1: items done 5 | points without a target 15 | points when velocity is the target 16
# sprint  4: items done 6 | points without a target 18 | points when velocity is the target 24
# sprint  8: items done 4 | points without a target 12 | points when velocity is the target 22
# sprint 12: items done 6 | points without a target 18 | points when velocity is the target 45
```

</details>

1. A board has 30 items in progress and the team finishes 5 items per week. What is the average cycle time? What would it be with a WIP limit of 10, if throughput stayed at 5 per week?
2. Write a Given / When / Then scenario for "a coupon `SAVE10` takes 10 percent off an order, and cannot be used twice on the same order", and run it with the `Scenario` class.
3. Forecast a backlog of 25 items from the history `[5, 5, 5]`. What do the 50th, 80th and 95th percentiles say, and why is the answer suspicious?
4. A new item arrives: `("Legal notice", 50, 1)`, with cost of delay 50 per week and one week of work. Add it to the backlog and find the new WSJF order and total delay cost.
5. In the debt model, find the highest interest rate (in steps of 0.01 up to 0.2) for which "always shortcut" still beats "always clean" after 40 sprints.
6. Using the deployment records, count deployments per ISO week and find which week had the most.

<details>
<summary>Solutions</summary>

1. By Little's law, cycle time = WIP / throughput.
   ```python no-run
   print(30 / 5, 10 / 5)
   # 6.0 2.0
   ```
   Six weeks, then two weeks: the team finishes work at the same rate, but each item is delivered three times sooner.
2. ```python no-run
   def apply_coupon(total, code, used=False):
       if code == "SAVE10" and not used:
           return round(total * 0.9, 2)
       return total

   coupon = (Scenario("SAVE10 takes ten percent off once")
             .given("an order of 80", lambda c: c.update(total=80))
             .when("SAVE10 is applied", lambda c: c.update(after=apply_coupon(c["total"], "SAVE10")))
             .then("the total is 72", lambda c: c["after"] == 72.0)
             .when("SAVE10 is applied a second time", lambda c: c.update(again=apply_coupon(c["after"], "SAVE10", used=True)))
             .then("nothing more is taken off", lambda c: c["again"] == c["after"]))
   print(coupon.run()[1])
   # Scenario: SAVE10 takes ten percent off once
   #   [ok]      Given an order of 80
   #   [ok]      When SAVE10 is applied
   #   [ok]      Then the total is 72
   #   [ok]      When SAVE10 is applied a second time
   #   [ok]      Then nothing more is taken off
   ```
3. ```python no-run
   short = forecast([5, 5, 5], 25)
   print({p: percentile(short, p) for p in (50, 80, 95)})
   # {50: 5, 80: 5, 95: 5}
   ```
   Every percentile is 5 sprints, because the history has no variation, so the simulation can only repeat it. The forecast claims certainty that three data points cannot justify. Use more history, or widen the range by judgement.
4. ```python no-run
   items2 = items + [("Legal notice", 50, 1)]
   order = wsjf_order(items2)
   print([i[0] for i in order])
   # ['Legal notice', 'Fix checkout bug', 'Security patch', 'Export to CSV', 'New dashboard', 'Rewrite settings page', 'Dark mode']
   print(total_delay_cost(items2), total_delay_cost(order))
   # 1777 396
   ```
   The legal notice has the highest ratio (50 per week of work), so it goes first, and everything else moves back by one week. With the new item added last (first-come order) the total delay cost is 1777; under WSJF it is 396.
5. ```python no-run
   winning = [r / 100 for r in range(1, 21)
              if simulate_debt(always_shortcut, 40, r / 100)[-1] >= simulate_debt(always_clean, 40, r / 100)[-1]]
   print(max(winning))
   # 0.05
   ```
   Up to about 5% interest per sprint the shortcut still wins over 40 sprints (the exact break-even is 2/39 per sprint, about 5.1%). Above that, the interest outweighs the head start. The result depends entirely on the model's assumptions, but it shows why the *interest rate* is the number to estimate.
6. ```python no-run
   from collections import Counter
   per_week = Counter(d["deployed"].isocalendar().week for d in deployments)
   print(sorted(per_week.items()))
   # [(10, 3), (11, 3), (12, 2), (13, 2)]
   ```
   Week 10 and week 11 each had three deployments, and weeks 12 and 13 had two each. Weekly counts show whether delivery is steady or bunched.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Software Architecture](01-clean-architecture-and-domain-driven-design.md) · [Requirements, Agile Delivery, Estimation and Technical Debt](02-requirements-agile-estimation-and-technical-debt.md)
