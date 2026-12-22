# Modelling the Domain: Language, Value Objects, Entities, Aggregates and Repositories

**Prerequisites:** [Classes and objects](../classes-objects/README.md), [SOLID](../solid/README.md), [Composition and design](../composition-design/README.md). Everything below uses only the standard library.

## 1. In plain words

Most software bugs are not typing mistakes. They are **misunderstandings**: the developer understood the business a little differently from the people who run it. Domain-driven design (DDD) attacks this at the root. It says: build a model of the business in code, using the *business's own words*, and put the rules inside the model so they cannot be bypassed.

Think of a hospital. Nurses say "admit", "discharge" and "ward". If the code says `process_record(type=3)` and `move_to_state(7)`, every conversation between a nurse and a developer needs a translator, and the translator makes mistakes. If the code has `Patient.admit(ward)` and `Patient.discharge()`, a nurse can read it and say "no, you cannot discharge someone who was never admitted", which is precisely the bug you wanted to find early.

This lesson covers the **tactical building blocks** that make such a model:

1. Ubiquitous language: one shared vocabulary.
2. Value objects: things defined by their values (money, dates, emails).
3. Entities: things defined by identity (a customer, an order).
4. Aggregates and aggregate roots: clusters that protect their own rules.
5. Repositories: a collection-like door to storage.

## 2. Ubiquitous language

The **ubiquitous language** is the vocabulary that developers and domain experts share, and the code uses it too. When the business says "place an order" and "approval limit", the code has `Order.place()` and `APPROVAL_LIMIT`, not `process()` and `MAX_VAL`.

| Vague code | Language of the business | Why it matters |
|------------|-------------------------|----------------|
| `process(o)` | `order.place()` | The verb is something the business actually does |
| `status = 3` | `order.status == "placed"` | Anyone can read it |
| `flag_a` | `is_approved_by_manager` | Names carry rules |
| `data["amt"]` | `Money(cents=500)` | Types carry meaning and checks |
| `Manager`, `Handler`, `Util` | `Invoice`, `Refund`, `Shipment` | Nouns come from the business, not from patterns |

If the experts and the code disagree on a word, that is a finding, not a style issue. Either the code is wrong or the business has two meanings for one word (you will see why that matters in [events and bounded contexts](02-events-and-bounded-contexts.md)).

## 3. Value objects

A **value object** is defined entirely by its values, is **immutable**, and has no identity of its own. A five-dollar note is interchangeable with any other five-dollar note; nobody cares *which* one they hold. It also **validates itself**, so an invalid one can never exist.

```python
from dataclasses import dataclass, replace, FrozenInstanceError
import copy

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
print(a == b, a is b, len({a, b}))
# True False 1
try:
    a.cents = 1
except FrozenInstanceError as e:
    print("frozen:", type(e).__name__)
# frozen: FrozenInstanceError
print(a + Money(250), [str(m) for m in Money(100).split(3)], sum(m.cents for m in Money(100).split(3)))
# 7.50 USD ['0.34 USD', '0.33 USD', '0.33 USD'] 100
try:
    Money(5) + Money(5, "EUR")
except DomainError as e:
    print("rejected:", e)
# rejected: cannot add EUR to USD
```

Why bother, compared with a bare integer?

- **Equality by value**: `Money(500) == Money(500)`, and they hash the same, so they work in sets and as dictionary keys.
- **Immutability**: nobody can change the amount behind your back, so a value object can be shared freely.
- **Behaviour lives with the data**: adding, splitting, formatting. Dollars cannot be added to euros, and 100 cents shared three ways gives 34, 33 and 33 with nothing lost.

Dates and ranges make good value objects too. A `DateRange` that refuses to start after it ends removes a whole class of bugs wherever it is used:

```python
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

print(DateRange(1, 4).overlaps(DateRange(3, 6)), DateRange(1, 4).overlaps(DateRange(4, 6)))
# True False
```

Because the range is half-open, a stay that ends on day 4 and one that starts on day 4 do not overlap. Deciding that once, in one place, is exactly the point.

## 4. Entities

An **entity** is defined by an **identity** that persists while its attributes change. Customer number 7 is the same customer after she changes her name, her address and her email. Two customers with the same name are still two customers.

```python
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
print(before == after, before == other, before.name, after.name)
# True False Ada Ada Lovelace
before.rename("A. Lovelace")
print(before == after, before.name)
# True A. Lovelace
```

| | Value object | Entity |
|---|--------------|--------|
| Defined by | Its values | Its identity |
| Mutable? | No: make a new one | Yes, over its life |
| Equal when | All values match | Ids match |
| Example | `Money`, `DateRange`, `Email` | `Customer`, `Order` |
| Good default | Prefer this | Use when identity matters |

A good habit: make a concept a value object unless you can say "I need to track *this particular one* through time".

## 5. Aggregates and aggregate roots

Some objects only make sense as a group. An order and its lines are one thing to the business. An **aggregate** is such a cluster, treated as **one consistency unit**, and the only way in is through one object, the **aggregate root**. Outside code holds the root and asks it to do things; it never reaches in and edits a child directly.

Why? Because the group has **invariants**: rules that must always be true ("an order has at most ten lines", "a placed order cannot change"). If anyone could edit a child freely, the rules could be skipped. The root is the guard at the door.

```python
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
print(len(order.lines), order.lines[0].qty, str(order.total))
# 2 3 16.50 USD
```

The pen lines merged into one line of quantity 3, so the "no duplicate products" rule holds without any caller remembering it. Now try to cheat:

```python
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
```

Each trick fails: the `lines` property returns a tuple copy, the `Line` is a frozen value object, a conflicting price is refused, and a placed order is frozen. The rules cannot be bypassed because they live in the only code that can change the data.

### A second aggregate: invariants across children

A hotel room must never be double-booked. The invariant spans all the bookings, so it must be checked by the thing that owns all of them.

```python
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
print([(g, r.start, r.end) for g, r in room.bookings])
# [('ada', 1, 4), ('bob', 4, 6)]
```

If bookings were a loose table that any code could insert into, nothing could guarantee "no overlaps". Putting the rule on `Room.book` does.

### Keep aggregates small and refer by id

Notice `Order` stores `customer_id`, not a `Customer` object. **Aggregates refer to other aggregates by identity**, not by holding them. This keeps each aggregate small, so a change to one order does not load or lock the whole customer, their other orders and their addresses.

**The rule of thumb:** load and save whole aggregates, and keep one transaction inside one aggregate. If a rule spans two aggregates, it cannot be a simple invariant. It becomes a process with eventual consistency (the [next lesson](02-events-and-bounded-contexts.md) shows how).

## 6. Repositories as collections

A **repository** gives the domain the illusion of an in-memory collection of aggregates: you `add` one, you `get` one by id, you ask for ones that match a business question. The domain never sees SQL. The repository is declared in domain terms; each storage technology is an implementation.

```python
from typing import Protocol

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
print(len(repo), 2 in repo, [o.id for o in repo.placed_for(7)], repo.get(99))
# 3 True [1, 2] None
```

`placed_for(customer_id)` is a question in the business's words ("which of this customer's orders are placed?"), not a table query. The repository is also where **optimistic concurrency** lives. Two people load the same order, both change it, and the second save must not silently overwrite the first:

```python
first = repo.get(1)
second = repo.get(1)
repo.save(first)
try:
    repo.save(second)
except ConcurrencyError as e:
    print("conflict:", e)
# conflict: order 1 was changed by someone else
print(repo.get(1).version)
# 1
```

Each aggregate carries a `version`. A save succeeds only if the stored version still matches the one that was loaded; then it increments. The loser gets a clear error and can reload and retry. This works well because aggregates are small: conflicts are rare and narrow.

## 7. What changes in real systems

- **ORMs.** A database library can map tables to these classes, but keep the mapping at the edge. The aggregate itself should not import the ORM (see [clean architecture](../clean-architecture/README.md)).
- **Immutability costs little.** Value objects as frozen dataclasses are cheap and remove whole classes of aliasing bugs.
- **Identity comes from somewhere.** Real systems generate ids in the repository, in the database, or as UUIDs the domain creates itself. Choose one and be consistent.
- **Not everything is an aggregate.** Reports, search screens and dashboards usually read straight from the database; DDD modelling is for the parts that enforce rules.

## 8. Common mistakes

- **Anemic domain model.** `Order` is a bag of fields and an `OrderService` holds all the rules, so any code can create invalid orders. Put rules where the data is.
- **Everything is an entity.** Giving `Money` an id makes no sense. Prefer value objects.
- **Mutable value objects.** If a value can change, two holders can disagree about it.
- **Public setters and public lists.** `order.lines.append(...)` skips every rule. Expose tuples and methods that express intent.
- **Big aggregates.** An `Order` that contains the customer, the products and the invoices makes unrelated changes fight over the same record. Keep aggregates small and refer by id.
- **Repository per table.** Repositories are per aggregate root, not per database table. Lines have no repository of their own.
- **Reaching into the middle.** Code that fetches one `Line` and edits it, instead of asking the order.

## 9. Two real-world examples

**A booking system stops double-bookings.** Reservations were rows in a table and several features inserted them directly. Double-bookings crept in whenever one feature forgot the overlap check. Making `Room` the only door to its bookings put the overlap rule in a single method. The bug did not get fixed in many places; the places that could cause it stopped existing.

**A shop reconciles a split bill.** Dividing a total across three cardholders with floating-point arithmetic produced totals a cent off, and nobody could say where the cent went. Replacing the number with a `Money` value object that splits by integer cents (34, 33, 33) made the sum always equal the original, and the invariant is checkable in one test.

## 10. Practice

1. Create an `Email` value object that accepts only text containing one `@` and lowercases it. Show that two spellings of the same address are equal and that a bad one is rejected.
2. Prove that `Money(100).split(3)` and `Money(1).split(3)` never lose or invent a cent.
3. Show that adding the same SKU twice with the same price merges, and with a different price is refused, using a fresh order.
4. Show the `Room` boundary: a stay `[1, 4)` followed by `[4, 6)` is allowed, but `[3, 5)` against `[1, 4)` is not, and so is a one-day stay inside another.
5. Explain in a sentence why `Order` stores `customer_id` and not a `Customer`.
6. Using the repository, show that the first of two competing saves wins and the second can recover by reloading and retrying.

<details><summary>Solutions</summary>

1. Normalise in the constructor so equal addresses compare equal.

   ```python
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

   ```python
   for cents in (100, 1, 7):
       parts = Money(cents).split(3)
       print(cents, [m.cents for m in parts], sum(m.cents for m in parts) == cents)
   # 100 [34, 33, 33] True
   # 1 [1, 0, 0] True
   # 7 [3, 2, 2] True
   ```

3. A fresh order shows both outcomes:

   ```python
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

   ```python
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

   ```python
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

## 11. Check yourself

1. What is the ubiquitous language and who shares it?
2. What three properties describe a value object?
3. How does an entity differ from a value object?
4. What is an aggregate root, and why must outside code go through it?
5. What is an invariant? Give one from the lesson.
6. Why do aggregates refer to each other by id?
7. Why is a repository written in domain terms, and what does `placed_for` illustrate?
8. How does a version number prevent a lost update?

<details><summary>Answers</summary>

1. The shared vocabulary of developers and domain experts, used in conversation and in the code (class and method names).
2. It is defined by its values (equal when values match), immutable, and self-validating, with no identity.
3. An entity has an identity that persists while its attributes change; a value object has none and is replaced rather than changed.
4. The root is the single object through which an aggregate is accessed. Going through it guarantees the aggregate's invariants are checked on every change.
5. A rule that must always hold, such as "an order has at most ten lines" or "a room has no overlapping bookings".
6. It keeps each aggregate small, so changes do not load or lock unrelated data, and keeps transactions inside one aggregate.
7. So the domain asks business questions without knowing the storage technology. `placed_for` is a question in the business's words, answered however the technology likes.
8. A save only succeeds if the stored version matches the version that was loaded, then increments it. A second writer with the old version is rejected and must reload.

</details>

[Back to Object-Oriented Design](../README.md)
