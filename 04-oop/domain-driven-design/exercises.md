# Domain-Driven Design: Exercises

These problems go with the [Domain-Driven Design lesson](README.md). Try each one before opening its solution.

## Problems

### Modelling the Domain

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from dataclasses import dataclass, replace, FrozenInstanceError
import copy
from typing import Protocol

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
    def split(self, parts):
        """Share the money fairly: no cent is lost or invented."""
        base, extra = divmod(self.cents, parts)
        return [Money(base + (1 if i < extra else 0), self.currency) for i in range(parts)]
    def __str__(self):
        return f"{self.cents // 100}.{self.cents % 100:02d} {self.currency}"

a, b = Money(500), Money(500)
# True False 1
try:
    a.cents = 1
except FrozenInstanceError as e:
    print("frozen:", type(e).__name__)
# frozen: FrozenInstanceError
# 7.50 USD ['0.34 USD', '0.33 USD', '0.33 USD'] 100
try:
    Money(5) + Money(5, "EUR")
except DomainError as e:
    print("rejected:", e)
# rejected: cannot add EUR to USD

@dataclass(frozen=True)
class DateRange:
    """Half-open range of day numbers: start is included, end is not."""
    start: int
    end: int
    def __post_init__(self):
        if self.start >= self.end:
            raise DomainError("a range must end after it starts")
    def overlaps(self, other):
        return self.start < other.end and other.start < self.end

# True False

class Customer:
    def __init__(self, customer_id, name):
        self.id, self.name = customer_id, name
    def rename(self, name):
        self.name = name
    def __eq__(self, other):
        return isinstance(other, Customer) and self.id == other.id
    def __hash__(self):
        return hash(self.id)

before = Customer(7, "Ada")
after = Customer(7, "Ada Lovelace")
other = Customer(8, "Ada")
# True False Ada Ada Lovelace
before.rename("A. Lovelace")
# True A. Lovelace

@dataclass(frozen=True)
class Line:
    sku: str
    unit_price: Money
    qty: int

class Order:
    """Aggregate root: every change goes through a method that checks the invariants."""
    MAX_LINES = 10
    APPROVAL_LIMIT = Money(100_000)

    def __init__(self, order_id, customer_id):
        self.id, self.customer_id = order_id, customer_id
        self._lines, self.status, self.version = [], "draft", 0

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
        for i, line in enumerate(self._lines):
            if line.sku == sku:                       # same product: merge, do not duplicate
                if line.unit_price != unit_price:
                    raise DomainError("price differs from the existing line")
                self._lines[i] = replace(line, qty=line.qty + qty)
                return
        if len(self._lines) >= self.MAX_LINES:
            raise DomainError("an order has at most 10 lines")
        self._lines.append(Line(sku, unit_price, qty))

    def place(self):
        if not self._lines:
            raise DomainError("an order needs at least one item")
        if self.total.cents > self.APPROVAL_LIMIT.cents:
            raise DomainError("orders over 1000.00 need approval")
        self.status = "placed"

order = Order(1, customer_id=7)
order.add_line("pen", Money(250), 2)
order.add_line("pen", Money(250), 1)
order.add_line("ink", Money(900), 1)
# 2 3 16.50 USD

for attempt in (lambda: order.lines.append("x"), lambda: setattr(order.lines[0], "qty", 99), lambda: order.add_line("pen", Money(300), 1)):
    try:
        attempt()
    except (AttributeError, FrozenInstanceError, DomainError) as e:
        print(type(e).__name__, "-", e)
# AttributeError - 'tuple' object has no attribute 'append'
# FrozenInstanceError - cannot assign to field 'qty'
# DomainError - price differs from the existing line
order.place()
try:
    order.add_line("cap", Money(100), 1)
except DomainError as e:
    print("rejected:", e)
# rejected: a placed order cannot be changed

class Room:
    def __init__(self, number):
        self.number, self._bookings = number, []
    @property
    def bookings(self):
        return tuple(self._bookings)
    def book(self, guest, stay: DateRange):
        for _, existing in self._bookings:
            if existing.overlaps(stay):
                raise DomainError(f"room {self.number} is already booked for those dates")
        self._bookings.append((guest, stay))

room = Room(101)
room.book("ada", DateRange(1, 4))
room.book("bob", DateRange(4, 6))
try:
    room.book("cy", DateRange(3, 5))
except DomainError as e:
    print("rejected:", e)
# rejected: room 101 is already booked for those dates
# [('ada', 1, 4), ('bob', 4, 6)]

class ConcurrencyError(Exception):
    pass

class OrderRepository(Protocol):
    def next_id(self) -> int: ...
    def add(self, order: Order) -> None: ...
    def get(self, order_id: int) -> Order | None: ...
    def placed_for(self, customer_id: int) -> list[Order]: ...
    def save(self, order: Order) -> None: ...

class InMemoryOrders:
    """Stores copies, like a real database would, and guards against lost updates."""
    def __init__(self):
        self._rows, self._next = {}, 1
    def next_id(self):
        self._next += 1
        return self._next - 1
    def add(self, order):
        self._rows[order.id] = copy.deepcopy(order)
    def get(self, order_id):
        row = self._rows.get(order_id)
        return copy.deepcopy(row) if row else None
    def placed_for(self, customer_id):
        return [copy.deepcopy(o) for o in sorted(self._rows.values(), key=lambda o: o.id)
                if o.customer_id == customer_id and o.status == "placed"]
    def save(self, order):
        stored = self._rows[order.id]
        if stored.version != order.version:
            raise ConcurrencyError(f"order {order.id} was changed by someone else")
        order.version += 1
        self._rows[order.id] = copy.deepcopy(order)
    def __len__(self):
        return len(self._rows)
    def __contains__(self, order_id):
        return order_id in self._rows

repo = InMemoryOrders()
for who, sku in ((7, "pen"), (7, "ink"), (8, "cap")):
    o = Order(repo.next_id(), who)
    o.add_line(sku, Money(100), 1)
    o.place()
    repo.add(o)
# 3 True [1, 2] None

first = repo.get(1)
second = repo.get(1)
repo.save(first)
try:
    repo.save(second)
except ConcurrencyError as e:
    print("conflict:", e)
# conflict: order 1 was changed by someone else
# 1
```

</details>

1. Create an `Email` value object that accepts only text containing one `@` and lowercases it. Show that two spellings of the same address are equal and that a bad one is rejected.
2. Prove that `Money(100).split(3)` and `Money(1).split(3)` never lose or invent a cent.
3. Show that adding the same SKU twice with the same price merges, and with a different price is refused, using a fresh order.
4. Show the `Room` boundary: a stay `[1, 4)` followed by `[4, 6)` is allowed, but `[3, 5)` against `[1, 4)` is not, and so is a one-day stay inside another.
5. Explain in a sentence why `Order` stores `customer_id` and not a `Customer`.
6. Using the repository, show that the first of two competing saves wins and the second can recover by reloading and retrying.

<details><summary>Solutions</summary>

1. Normalise in the constructor so equal addresses compare equal.

   ```python no-run
   @dataclass(frozen=True)
   class Email:
       value: str
       def __post_init__(self):
           text = self.value.strip().lower()
           if text.count("@") != 1 or text.startswith("@") or text.endswith("@"):
               raise DomainError("not an email address")
           object.__setattr__(self, "value", text)

   print(Email("Ada@Example.com") == Email(" ada@example.com "))
   # True
   try:
       Email("nope")
   except DomainError as e:
       print("rejected:", e)
   # rejected: not an email address
   ```

2. Sum the shares:

   ```python no-run
   for cents in (100, 1, 7):
       parts = Money(cents).split(3)
       print(cents, [m.cents for m in parts], sum(m.cents for m in parts) == cents)
   # 100 [34, 33, 33] True
   # 1 [1, 0, 0] True
   # 7 [3, 2, 2] True
   ```

3. A fresh order shows both outcomes:

   ```python no-run
   o3 = Order(50, 1)
   o3.add_line("pen", Money(250), 1)
   o3.add_line("pen", Money(250), 4)
   print(o3.lines[0].qty)
   # 5
   try:
       o3.add_line("pen", Money(260), 1)
   except DomainError as e:
       print("rejected:", e)
   # rejected: price differs from the existing line
   ```

4. The half-open range makes the boundaries exact:

   ```python no-run
   r = Room(7)
   r.book("a", DateRange(1, 4))
   r.book("b", DateRange(4, 6))
   for name, stay in (("overlap", DateRange(3, 5)), ("inside", DateRange(2, 3))):
       try:
           r.book(name, stay)
       except DomainError as e:
           print(name, "rejected")
   # overlap rejected
   # inside rejected
   print(len(r.bookings))
   # 2
   ```

5. To keep the aggregate small: changing an order should not load or lock the customer, and the customer's own rules (name, address) are not the order's business. The id is enough to look the customer up when needed.

6. The loser reloads and applies its change on top of the winner's:

   ```python no-run
   a1 = repo.get(2)
   a2 = repo.get(2)
   a1.status = "shipped"
   repo.save(a1)
   a2.status = "cancelled"
   try:
       repo.save(a2)
   except ConcurrencyError:
       a2 = repo.get(2)
       print("reloaded, status is", a2.status, "version", a2.version)
       a2.status = "cancelled"
       repo.save(a2)
   # reloaded, status is shipped version 1
   print(repo.get(2).status, repo.get(2).version)
   # cancelled 2
   ```

</details>

### Events and Bounded Contexts

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# placed [OrderPlaced(order_id=1, customer_id=7, total_cents=500)]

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
# orders, outbox rows after the failed save: (0, 0)

for i in (1, 2):
    good = Order(i, 7, [("pen", 250, i)])
    good.place()
    store.save(good)
# orders, outbox rows after two good saves: (2, 2)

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
# [(1, 'OrderPlaced', 1), (1, 'OrderPlaced', 1), (2, 'OrderPlaced', 2)]

processed, effects = set(), []

def handle_once(message):
    """An idempotent consumer: the same message id has its effect at most once."""
    if message["id"] in processed:
        return
    processed.add(message["id"])
    effects.append(f"reserve stock for order {message['order_id']}")

for m in delivered:
    handle_once(m)
# ['reserve stock for order 1', 'reserve stock for order 2']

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
# before the bus runs: {1: 'placed', 2: 'placed', 3: 'placed'}
bus.run()
# after the bus runs:  {1: 'confirmed', 2: 'cancelled', 3: 'confirmed'} pen left: 1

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
# SalesCustomer(id=7, name='Ada Lovelace', credit_limit=Money(cents=200000), vip=False)
# Recipient(label='Ada Lovelace', needs_signature=True) Recipient(label='Bob', needs_signature=False)
try:
    from_legacy_crm({**legacy, "VIP_FLG": "?"})
except DomainError as e:
    print("rejected:", e)
# rejected: unknown VIP flag '?'
```

</details>

1. Add an `OrderCancelled` event to the outbox flow: save an order, record the cancellation event, run the relay, and show the delivery order by sequence number.
2. Show that running the relay a second time with no new events delivers nothing.
3. Deliver the same message three times to `handle_once` and show the effect happened once.
4. Show the boundary of the shipping rule: a credit limit of exactly 50 000 cents does not need a signature, 50 001 does, and a VIP always does.
5. A new rule says "at most 10 pens per order". Which aggregate should enforce it, and where?
6. In the stock simulation, order 1 asks for 5 pens and order 2 asks for 1. Run it and say which is confirmed and why.

<details><summary>Solutions</summary>

1. Use a new store and a small event class; the relay delivers by sequence number.

   ```python no-run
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

   ```python no-run
   again = []
   relay(store2, again.append)
   print(again)
   # []
   ```

3. Repeated delivery has no extra effect:

   ```python no-run
   processed.clear()
   effects.clear()
   message = {"id": 99, "kind": "OrderPlaced", "order_id": 5}
   for _ in range(3):
       handle_once(message)
   print(len(effects), effects)
   # 1 ['reserve stock for order 5']
   ```

4. The comparison is strictly greater than:

   ```python no-run
   for cents, vip in ((50_000, False), (50_001, False), (1_000, True)):
       print(cents, vip, to_recipient(SalesCustomer(1, "x", Money(cents), vip)).needs_signature)
   # 50000 False False
   # 50001 False True
   # 1000 True True
   ```

5. The rule is about the order's own lines, so `Order` enforces it, in its method that adds or merges a line. Putting it in the stock aggregate would be wrong because stock does not know about other orders' sizes, and putting it in an HTTP handler would let a batch import skip it.

6. Events are handled in the order published, so order 1 takes all five pens and order 2 is rejected:

   ```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Modelling the Domain](01-modelling-the-domain.md) · [Events and Bounded Contexts](02-events-and-bounded-contexts.md)
