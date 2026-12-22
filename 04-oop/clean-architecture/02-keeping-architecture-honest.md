# Keeping Architecture Honest: Fitness Functions, ADRs and a Worked Refactoring

**Prerequisites:** [Ports and adapters in practice](01-ports-and-adapters-in-practice.md), [Composition and design](../composition-design/README.md). Everything below uses only the standard library, and this lesson does not reuse code from the previous one.

## 1. In plain words

A good structure on day one is easy. Keeping it good for three years, through deadlines and new team members, is the hard part. Architecture rules that live only in a wiki get broken within months, quietly, one convenient import at a time.

Think of a building's fire doors. A poster saying "keep the fire door closed" is a wish. A door with a self-closing arm and an alarm when it is propped open is a **control**. This lesson is about turning architecture wishes into controls: tests that fail the build, short written records of why decisions were made, and the judgement to know when a structure is too heavy for the job.

You will build:

1. An import scanner that enforces the dependency rule.
2. A layer checker and a cycle detector for a whole codebase.
3. An ADR (architecture decision record) validator.
4. A module-boundary check for a modular monolith.
5. A worked refactoring: a tangled module turned into a clean one, with a safety net.

## 2. Fitness functions: rules that fail the build

A **fitness function** is an automated check that fails when an architecture rule is violated. The dependency rule is easy to check: parse the domain's source and list what it imports. Python's `ast` module reads code without running it.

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
print(forbidden_imports(good_domain), forbidden_imports(bad_domain))
# [] ['sqlalchemy', 'sqlite3']
```

In a real project you would run this over every file in the `domain/` package as an ordinary test, so a pull request that adds `import sqlite3` to the domain goes red. Mature import-linting tools exist, but the idea is just this.

A deny-list has a weakness: it only blocks what you thought of. Next you will flip it into an allow-list.

## 3. A layer checker for a whole codebase

Describe each layer and what it may import, then scan every module. To keep the example runnable, the "codebase" is a dictionary from module name to source text.

```python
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
print(layer_violations(codebase))
# []

broken = dict(codebase)
broken["domain.pricing"] = "from adapters.sqlite_orders import SqliteOrders\n"
broken["application.report"] = "import requests\nfrom adapters.http import post\n"
for line in layer_violations(broken):
    print(line)
# application.report: application may not import adapters
# application.report: application may not use third-party 'requests'
# domain.pricing: domain may not import adapters
```

An allow-list is stricter than the deny-list: a brand new library imported into the domain is flagged even though nobody thought to forbid it. Each message names the module and the broken rule, so the fix is obvious.

## 4. Cycles between modules

Even inside the rules, modules can import each other in a loop (`a` needs `b`, `b` needs `c`, `c` needs `a`). A cycle means you cannot understand, test or move one of them alone. A depth-first search finds one.

```python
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

print(find_cycle(import_graph(codebase)))
# None

looping = {
    "shop.cart": "from shop.pricing import price\n",
    "shop.pricing": "from shop.discounts import discount\n",
    "shop.discounts": "from shop.cart import Cart\n",
}
print(find_cycle(import_graph(looping)))
# ['shop.cart', 'shop.pricing', 'shop.discounts', 'shop.cart']
```

The usual cure for a cycle is to move the shared concept into a new module that both sides import, or to invert one arrow with a port.

## 5. Architecture decision records (ADRs)

An **ADR** is a short, dated note that records one decision, so future readers know *why*, not just *what*. Without it, the next team either repeats the debate or reverses a decision whose reasons they never knew. A useful template has four parts: status, context, decision, consequences.

```python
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

print(check_adr(ADR))
# {'title': 'ADR 7: Use the modular monolith for the first release', 'missing': []}
print(check_adr("# ADR 8: Use a queue\nStatus: proposed\nDecision: use one."))
# {'title': 'ADR 8: Use a queue', 'missing': ['Context', 'Consequences']}
```

Even this tiny validator is a fitness function: a pull request that adds an ADR without a "Consequences" line fails. Write ADRs for decisions that are costly to reverse (storage, messaging, module boundaries, security model); skip them for the rest. When a decision is overturned, do not delete the old ADR. Mark it `superseded by ADR 12` so the history stays readable.

## 6. Modular monolith or microservices?

**Start with a modular monolith**: one deployable, strict module boundaries. Each module exposes a small public `api` and hides its internals. You can enforce that with the same scanning trick:

```python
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
print(boundary_violations(monolith))
# ['shipping.rates reaches into sales.internal']
```

`shipping.rates` reaches past the front door into `sales.internal`. Fix it by adding what it needs to `sales.api`, so Sales can still change its insides freely.

| Question | Modular monolith | Microservices |
|----------|------------------|---------------|
| Deployment | One unit, one release | Many units, each released separately |
| Transactions across modules | One database transaction | None; use sagas and eventual consistency |
| Failure modes | A bug crashes the process | Network timeouts, partial failure, retries |
| Debugging | One stack trace | Distributed tracing across services |
| Team scaling | Works up to a handful of teams | Lets many teams release independently |
| Cost of getting boundaries wrong | A refactor | A cross-service migration |

Microservices solve an **organisational** problem (teams that must release independently) and cost you distributed-systems problems. When a business process spans services you need patterns such as [sagas](../../11-distributed-systems/transactions/README.md). Split a module out only when you can name the concrete pain it relieves. If your module boundaries are enforced, splitting later is cheap; if they are not, microservices just turn spaghetti into networked spaghetti.

## 7. When NOT to use all this

Every layer and interface costs something: more files, more indirection, more names to learn. The benefit only shows when the domain has real rules that change independently of the technology around it.

| Situation | Reasonable approach |
|-----------|--------------------|
| A script, a one-off migration, a prototype | Plain functions. No ports. |
| Mostly "save a form to a table" (CRUD) | A thin framework layer; clean-architecture ceremony adds little |
| Real business rules, several entry points, long life | Ports and adapters, an aggregate core, fitness functions |
| Several teams, independent release schedules | Separate modules per team, perhaps services |

A useful test: **imagine the second adapter.** If you can name a realistic second database, client or entry point (or you need a fake for tests), a port pays for itself. If the answer is "never", write the plain function.

## 8. Architecture smells

Smells are symptoms that suggest, but do not prove, a structural problem. A cheap measurement can surface some of them. Fan-in (how many modules import this one) and fan-out (how many it imports) are easy to compute from the import graph.

```python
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
print(sorted(fan_in.items(), key=lambda kv: (-kv[1], kv[0])))
# [('app.utils', 3), ('app.orders', 2), ('app.billing', 1), ('app.reports', 0)]
print(sorted(fan_out.items(), key=lambda kv: (-kv[1], kv[0])))
# [('app.reports', 3), ('app.billing', 2), ('app.orders', 1), ('app.utils', 0)]
```

`app.utils` is imported by everyone: a "utils" or "common" module with high fan-in tends to become a dumping ground that every change touches. `app.reports` depends on everything: it breaks whenever anything changes.

| Smell | What you see | Usual fix |
|-------|--------------|-----------|
| Big ball of mud | Any module imports any module; cycles | Introduce layers, break cycles, add fitness functions |
| God module / utils dump | Very high fan-in, unrelated functions | Split by concept, move code next to its users |
| Anemic domain | Entities hold fields; rules sit in `*Service` classes | Move rules into the entity or value object |
| Leaky abstraction | Callers catch `sqlite3.Error` or read row tuples | Translate in the adapter; return domain objects and domain errors |
| Shotgun surgery | One small change edits many files | Group things that change together |
| Distributed monolith | Services that must be released together | Merge them back, or fix the boundary |

## 9. A worked refactoring

Here is a tangled "send monthly invoices" function: SQL, pricing rules and delivery all in one loop.

```python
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
print(sent)
# ['to ada: 38.00', 'to bob: 10.00', 'to cy: 171.00']
```

**Step 1: a safety net.** Before changing anything, record the current behaviour as a **characterisation test**. It does not say the behaviour is right, only that the refactoring must not change it.

```python
golden = list(sent)
print(len(golden), "invoices recorded")
# 3 invoices recorded
```

**Step 2: extract the rules into a pure function.** Pure means: same inputs, same output, no database, no sending. This is the domain core.

```python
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

print(monthly_price_cents(Subscription("t", "team", 25, 30)), monthly_price_cents(Subscription("t", "solo", 1, 3)))
# 17100 1000
```

**Step 3: name the two things the use case needs from outside**, as ports, and write the use case.

```python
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
```

**Step 4: adapters** for the real database and for delivery, plus the check that behaviour is unchanged.

```python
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
print(mailer.outbox == golden)
# True
print(mailer.outbox)
# ['to ada: 38.00', 'to bob: 10.00', 'to cy: 171.00']
```

The characterisation test passes, so the behaviour is preserved. Now the payoff: the pricing rules can be tested with no database and no mail, and a new rule is a one-function change.

```python
class FixedSource:
    def __init__(self, subs):
        self.subs = subs
    def all(self):
        return self.subs

edge = [Subscription("a", "team", 20, 11), Subscription("b", "team", 21, 12)]
check_mailer = ListMailer()
SendInvoices(FixedSource(edge), check_mailer).execute()
print(check_mailer.outbox)
# ['to a: 160.00', 'to b: 143.64']
```

Team seats 20 with 11 months gets no discount (`16000` cents), while 21 seats with 12 months gets both (`16800 * 90 // 100 * 95 // 100`, see Practice problem 5). Boundaries (`> 20`, `>= 12`) are exactly where bugs hide, and now they are cheap to test.

## 10. Common mistakes

- **Rules nobody checks.** If nothing fails when the rule is broken, it will be broken. Automate the one or two rules that matter most.
- **A fitness function that is too clever.** If developers cannot read the failure message, they will disable the test. Say which module broke which rule.
- **ADRs for everything.** Fifty one-line ADRs about naming are noise; write them for hard-to-reverse choices.
- **Refactoring without a safety net.** Record current behaviour first, then move code in small steps, running the test each time.
- **Splitting into services too early.** Distribution multiplies the cost of every wrong boundary.
- **Big aggregates.** An `Order` that owns every customer, product and invoice makes every change contend for the same lock. Keep aggregates small and refer to others by id (see [Domain-Driven Design](../domain-driven-design/README.md)).

## 11. Two real-world examples

**A team stops dependency drift with one test.** A web application's domain package slowly grew imports of the web framework "just for a type hint". A single test that scanned the package for forbidden imports turned each such import into a failing build, and a new developer learned the rule from the failure message instead of from a wiki page nobody read.

**A startup keeps a modular monolith for years.** Billing, accounts and notifications are separate modules in one deployable, talking through small `api` modules. When notifications need to scale and be owned by another team, the module is lifted out, because everything it uses is already behind an interface. The boundary checks made the split an afternoon of wiring, not a rewrite.

## 12. Practice

1. Extend `layer_violations` so that two different adapter modules may not import each other. Show a violating example.
2. Use `find_cycle` to show that a two-module cycle (`a` imports `b`, `b` imports `a`) is detected, and that a chain without a loop returns `None`.
3. Write `check_adr` output for an ADR that has all four parts but a blank line between them. Is "Status" still found?
4. Use `boundary_violations` to prove that moving `shipping.rates` to import `sales.api` fixes the problem.
5. Show the exact price for 21 team seats at 12 months with `monthly_price_cents`, and confirm the order of the two discounts (volume first, then loyalty) matters because of integer rounding.
6. Add a `Mailer` that fails on one customer, and show how a use case that catches the failure per customer keeps going. Keep it a few lines.

<details><summary>Solutions</summary>

1. Add a rule inside the loop that compares sibling adapter modules.

   ```python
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

   ```python
   two = {"a.x": "from a.y import f\n", "a.y": "from a.x import g\n"}
   chain = {"a.x": "from a.y import f\n", "a.y": "z = 1\n"}
   print(find_cycle(import_graph(two)), find_cycle(import_graph(chain)))
   # ['a.x', 'a.y', 'a.x'] None
   ```

3. Yes. Blank lines contain no colon, so they are ignored:

   ```python
   spaced = "# ADR 9: Spaced\nStatus: accepted\n\nContext: c\n\nDecision: d\n\nConsequences: q"
   print(check_adr(spaced))
   # {'title': 'ADR 9: Spaced', 'missing': []}
   ```

4. After the fix there is nothing left to report:

   ```python
   fixed = {**monolith, "shipping.rates": "from sales.api import price_of\n"}
   print(boundary_violations(fixed))
   # []
   ```

5. 21 seats cost 16800 cents; 90 percent of it is 15120, then 95 percent of that is 14364. With these round numbers the other order gives the same answer, so find a price where integer division makes them differ:

   ```python
   print(monthly_price_cents(Subscription("t", "team", 21, 12)))
   # 14364
   print(next((p, p * 90 // 100 * 95 // 100, p * 95 // 100 * 90 // 100) for p in range(1, 400) if p * 90 // 100 * 95 // 100 != p * 95 // 100 * 90 // 100))
   # (11, 8, 9)
   ```

   At 11 cents the two orders differ by a cent (volume first gives 8, loyalty first gives 9). That is why the order of rounding steps belongs in a test, not in someone's memory.

6. Catch the failure per customer and carry on:

   ```python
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

## 13. Check yourself

1. What is a fitness function, in one sentence?
2. Why is an allow-list of imports stricter than a deny-list?
3. Why are import cycles a problem, and how do you usually remove one?
4. What four parts does the ADR template here have, and why record consequences?
5. What is a characterisation test, and when do you write it?
6. What does a modular monolith give up compared with microservices, and what does it keep?
7. What does a very high fan-in on a `utils` module suggest?
8. How do you decide whether a port is worth creating?

<details><summary>Answers</summary>

1. An automated check that fails the build when an architecture rule is broken.
2. A deny-list only blocks what you thought of in advance. An allow-list flags any import not explicitly permitted, including a new library nobody anticipated.
3. A module in a cycle cannot be understood, tested or moved alone, and a change can ripple around the loop. Move the shared concept into a module both sides import, or invert one arrow with a port.
4. Status, context, decision, consequences. Consequences record the trade-off accepted, so a later reader can tell whether the reasons still hold.
5. A test that pins down what the code does now (not what it should do) so a refactoring can be proven to preserve behaviour. Write it before changing the code.
6. It gives up independent deployment and independent scaling per module. It keeps simple deployment, in-process calls and ordinary database transactions, and with enforced boundaries it can be split later.
7. A dumping ground: unrelated code collected in one place so every change touches it. Split by concept and move code next to its users.
8. Ask whether you can name a realistic second implementation or need a fake in tests (database, clock, email, payment). If not, a plain function is simpler.

</details>

[Back to Object-Oriented Design](../README.md)
