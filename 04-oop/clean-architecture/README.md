# Clean Architecture: Layers, Ports and Adapters

Clean architecture keeps the business rules in the middle of a program and pushes databases, web frameworks and other tools to the edge, so the edge can change without the middle noticing. It is one rule, the dependency rule, plus a few habits that make the rule cheap to live with.

## Detailed lessons

- [Ports and adapters in practice](01-ports-and-adapters-in-practice.md): the tangled version, the dependency rule, a domain core, ports, adapters, a use case run on two storage technologies, and testing with fakes
- [Keeping architecture honest](02-keeping-architecture-honest.md): fitness functions, layer and cycle checks, ADRs, modular monolith versus microservices, when not to use it, smells, and a worked refactoring

The rest of this page is the concept overview and quick reference.

## 1. The problem and the idea

**Architecture is the set of decisions that are expensive to change later.** Which parts exist, who may talk to whom, where the data lives.

Think of a restaurant. The recipes are what the business knows. The gas stove, the paper order pad and the delivery apps are tools. If the recipe is written on the stove, replacing the stove rewrites the recipe. So you keep **recipes in the middle** and **tools around the edge**, and you arrange it so the recipe never mentions a particular tool.

In software the "recipes" are business rules (an order over 1000.00 needs approval, a trial lasts 14 days). The "tools" are databases, web frameworks, queues, email providers and file formats. The tools change every few years; the rules change when the business changes. They should not be welded together.

## 2. The layers and the dependency rule

Clean architecture is drawn as concentric rings. The only rule that matters is the **dependency rule**: source-code dependencies point **inwards**. Inner rings never name outer rings.

| Layer (inside to outside) | What lives here | May import |
|---------------------------|-----------------|-----------|
| Domain (entities, value objects) | Rules, invariants, events, port definitions | Standard library only |
| Application (use cases) | Orchestration: load, ask the domain to act, save, publish | Domain |
| Adapters | Database code, HTTP handlers, queue consumers, email senders | Domain, application, libraries |
| Frameworks and drivers | The web framework, the database engine, the cloud SDK | Wherever the adapters use them |

Notice two things. First, "inward" is about **imports**, not run-time calls: at run time a request travels from the HTTP adapter to the use case to the domain and back out through a port to the database adapter. Second, the domain may use the standard library; what it must avoid is infrastructure.

A tiny runnable picture of what "the domain does not know the database" means:

```python
import ast
import sqlite3
from dataclasses import dataclass
from typing import Protocol

domain_source = '''
from dataclasses import dataclass
@dataclass(frozen=True)
class Money:
    cents: int
'''
adapter_source = '''
import sqlite3
from domain import Money
'''

def roots(source):
    return sorted({n.module.split(".")[0] for n in ast.walk(ast.parse(source)) if isinstance(n, ast.ImportFrom) and n.module}
                  | {a.name.split(".")[0] for n in ast.walk(ast.parse(source)) if isinstance(n, ast.Import) for a in n.names})

print("domain imports:", roots(domain_source))
# domain imports: ['dataclasses']
print("adapter imports:", roots(adapter_source))
# adapter imports: ['domain', 'sqlite3']
```

The adapter imports the domain; the domain imports no adapter. The arrow points inwards.

## 3. Layered versus hexagonal

Most people first meet **layered** architecture: presentation, business, data, each layer calling the one below. It is a good start but it has a hidden flaw: the business layer *depends on* the data layer, usually by constructing it. **Hexagonal** architecture (ports and adapters, the same idea as clean architecture) inverts that one arrow: the business layer declares what it needs, and the data layer plugs in.

```python
class DataLayer:
    """Layered: the data layer is a concrete class."""
    def __init__(self):
        self.db = sqlite3.connect(":memory:")
        self.db.execute("CREATE TABLE stock (sku TEXT PRIMARY KEY, qty INTEGER)")
        self.db.execute("INSERT INTO stock VALUES ('pen', 5)")
    def qty(self, sku):
        return self.db.execute("SELECT qty FROM stock WHERE sku = ?", (sku,)).fetchone()[0]
    def set_qty(self, sku, qty):
        self.db.execute("UPDATE stock SET qty = ? WHERE sku = ?", (qty, sku))

class LayeredService:
    def __init__(self):
        self.data = DataLayer()            # business layer builds its own database
    def reserve(self, sku, n):
        have = self.data.qty(sku)
        if n > have:
            raise ValueError("not enough stock")
        self.data.set_qty(sku, have - n)
        return have - n

class StockPort(Protocol):
    """Hexagonal: the business layer declares what it needs."""
    def qty(self, sku): ...
    def set_qty(self, sku, qty): ...

class FakeStock:
    def __init__(self, levels):
        self.levels = dict(levels)
    def qty(self, sku):
        return self.levels[sku]
    def set_qty(self, sku, qty):
        self.levels[sku] = qty

class HexService:
    def __init__(self, stock: StockPort):
        self.stock = stock                 # handed in from outside
    def reserve(self, sku, n):
        have = self.stock.qty(sku)
        if n > have:
            raise ValueError("not enough stock")
        self.stock.set_qty(sku, have - n)
        return have - n

import inspect
print(LayeredService().reserve("pen", 2), HexService(FakeStock({"pen": 5})).reserve("pen", 2))
# 3 3
print(list(inspect.signature(LayeredService).parameters), list(inspect.signature(HexService).parameters))
# [] ['stock']
```

Both give 3, but only the second can be tested without SQLite and swapped to another store without editing the rules.

| Aspect | Layered | Hexagonal / clean |
|--------|---------|-------------------|
| Direction of dependency | Top layer depends on lower layers, down to the database | Everything depends inwards on the domain |
| Business layer knows the database | Yes (it calls or builds the data layer) | No (it knows only a port) |
| Testing the rules | Usually needs the database or heavy mocks | A fake in memory is enough |
| Swapping a technology | Edits spread upward | One new adapter |
| Cost | Few files, quick to start | An extra interface per outside dependency |
| Good fit | Small CRUD apps | Real rules, several entry points, long life |

## 4. Ports and adapters: two kinds of port

A **port** is an interface owned by the inside. An **adapter** implements or calls it for one technology. There are two directions:

| | Driving (primary, inbound) | Driven (secondary, outbound) |
|---|---------------------------|------------------------------|
| Who starts it | The outside calls in | The inside calls out |
| Example port | The use case itself (`PlaceOrder.execute`) | `OrderRepository`, `Clock`, `PaymentGateway`, `Mailer` |
| Example adapter | HTTP handler, CLI command, queue consumer | SQLite repository, SMTP sender, in-memory fake |
| Who owns the interface | The application layer | The domain or application layer |

Driving adapters are thin translators: parse input, call the use case, map errors to a response. Driven adapters hide a technology behind the inside's vocabulary.

## 5. Dependency injection and the composition root

If the inside only knows ports, *someone* must choose real objects and hand them in. That someone is the **composition root**: one place, near the program's entry point, where everything is built and connected. It is the only code that is allowed to know every concrete class.

**Dependency injection** sounds grand but is just this: pass collaborators as arguments instead of constructing them inside. You do not need a framework.

```python
class Notifier(Protocol):
    def tell(self, message): ...

class PrintNotifier:
    def __init__(self):
        self.lines = []
    def tell(self, message):
        self.lines.append(message)

class SqliteStock:
    def __init__(self):
        self.db = sqlite3.connect(":memory:")
        self.db.execute("CREATE TABLE stock (sku TEXT PRIMARY KEY, qty INTEGER)")
        self.db.execute("INSERT INTO stock VALUES ('pen', 5)")
    def qty(self, sku):
        return self.db.execute("SELECT qty FROM stock WHERE sku = ?", (sku,)).fetchone()[0]
    def set_qty(self, sku, qty):
        self.db.execute("UPDATE stock SET qty = ? WHERE sku = ?", (qty, sku))

class ReserveWithNotice(HexService):
    def __init__(self, stock, notifier):
        super().__init__(stock)
        self.notifier = notifier
    def reserve(self, sku, n):
        left = super().reserve(sku, n)
        self.notifier.tell(f"{sku}: {left} left")
        return left

def build_app(environment):
    """The composition root: the only place that names concrete classes."""
    stock = SqliteStock() if environment == "prod" else FakeStock({"pen": 5})
    return ReserveWithNotice(stock, PrintNotifier())

for env in ("test", "prod"):
    app = build_app(env)
    print(env, type(app.stock).__name__, app.reserve("pen", 2), app.notifier.lines)
# test FakeStock 3 ['pen: 3 left']
# prod SqliteStock 3 ['pen: 3 left']
```

The use case class never changed between the two environments. Only `build_app` did. A wrong turn is the **service locator** (code reaching into a global registry to find its dependencies), which hides what a class needs and brings back the coupling.

## 6. Transaction boundaries: the unit of work

A use case often changes several things that must succeed or fail together. The **unit of work** pattern wraps one use case in one transaction: it commits when the use case finishes and rolls back if anything raises. The transaction belongs to the *use case layer* (it is the use case that knows what "one business action" is), not to the HTTP handler and not to a single repository method.

```python
class UnitOfWork:
    def __init__(self, db):
        self.db = db
    def __enter__(self):
        return self.db
    def __exit__(self, exc_type, exc, tb):
        if exc_type is None:
            self.db.commit()
        else:
            self.db.rollback()
        return False

bank = sqlite3.connect(":memory:")
bank.execute("CREATE TABLE accounts (name TEXT PRIMARY KEY, cents INTEGER)")
bank.executemany("INSERT INTO accounts VALUES (?, ?)", [("a", 1000), ("b", 0)])
bank.commit()

def transfer(db, src, dst, cents):
    with UnitOfWork(db) as tx:
        tx.execute("UPDATE accounts SET cents = cents - ? WHERE name = ?", (cents, src))
        if dst == "missing":
            raise LookupError("no such account")
        tx.execute("UPDATE accounts SET cents = cents + ? WHERE name = ?", (cents, dst))

def balances():
    return dict(bank.execute("SELECT name, cents FROM accounts ORDER BY name").fetchall())

transfer(bank, "a", "b", 300)
print(balances())
# {'a': 700, 'b': 300}
try:
    transfer(bank, "a", "missing", 500)
except LookupError as e:
    print("failed:", e, balances())
# failed: no such account {'a': 700, 'b': 300}
```

The failed transfer had already subtracted 500 from `a` when the error struck, yet the balances are unchanged: the rollback undid the half-finished work. Keep one use case to one aggregate per transaction where you can; when a business action spans several aggregates or services, use events and eventual consistency (see [Domain-Driven Design](../domain-driven-design/README.md)).

## 7. The testing pyramid, per layer

Each layer is tested in the cheapest way that still proves something.

| Layer | What to test | How | Speed | How many |
|-------|--------------|-----|-------|----------|
| Domain | Rules, invariants, edge cases | Plain unit tests, no fakes at all | Microseconds | Many |
| Application (use cases) | Orchestration: saves once, publishes after save, rejects bad input | Fakes for ports | Milliseconds | A good number |
| Driven adapters | The adapter really round-trips data | Integration test against the real technology | Slower | Few per adapter |
| Driving adapters | Request mapping and error codes | Call the handler with a fake use case or a fake repository | Fast | A few |
| Whole system | One or two main journeys end to end | The real wiring from `build_app` | Slowest | Very few |

Most of your confidence comes from the fast bottom of the pyramid, and that is only possible because the domain does not need a database to run.

## 8. When to use it

Use the full structure when the domain has real rules that change independently of the technology, there is more than one entry point, or the system will live for years. For a script, a prototype or a plain form-to-table CRUD app, a few functions are better. The second lesson covers this judgement and how to keep the structure from eroding.

## 9. Common mistakes

- **An interface for everything.** One implementation and no realistic second one? Write the plain class. Add a port where you have, or want in tests, a second implementation.
- **Leaking the ORM.** Repositories that return database row objects pull the database back into every caller.
- **Business rules in the adapter.** The HTTP handler checks "needs approval", so the batch importer forgets to.
- **Anemic domain.** Entities are bags of data and all rules live in service classes, so anyone can create invalid state.
- **Transactions in the wrong place.** A commit inside each repository method means a use case that changes two things is not atomic.
- **Ports shaped like the tool.** `run_sql(query)` is a database wearing a costume. Name ports in the domain's words.
- **Architecture only in a diagram.** If nothing fails when the dependency rule is broken, it will be broken.

## 10. Where it appears in real systems

- **Payment, email and storage providers** hidden behind ports, so a provider change is one new adapter.
- **Several front doors** to one use case: a web API, a command-line tool and a queue consumer calling the same code.
- **Fast test suites** where most tests build the use case with in-memory fakes.
- **Framework migrations**: because the rules do not import the framework, upgrading or replacing it is an adapter-layer job.
- **Modular monoliths** whose modules each have a small public interface, which can later be split into services.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is the dependency rule? | Source-code dependencies point inwards; the domain imports no infrastructure. |
| What is a port? | An interface owned by the inside, written in the domain's words. |
| What is an adapter? | A concrete implementation (or caller) of a port for one technology. |
| Driving versus driven port? | Driving: outside calls in (use case). Driven: inside calls out (repository, mailer). |
| What does the use case layer do? | Orchestrates: load, ask the domain to act, save, publish. It holds no rules and no SQL. |
| What is the composition root? | The single place near the entry point that builds concrete objects and wires them together. |
| What is dependency injection? | Passing collaborators in as arguments instead of constructing them inside. |
| What is a unit of work? | One use case wrapped in one transaction: commit on success, roll back on failure. |
| Layered versus hexagonal? | Layered business code depends on the data layer; hexagonal inverts it so the data layer plugs into a port. |
| When is it overkill? | Scripts, prototypes and simple CRUD with few rules. |

Back to the [part overview](../README.md).
