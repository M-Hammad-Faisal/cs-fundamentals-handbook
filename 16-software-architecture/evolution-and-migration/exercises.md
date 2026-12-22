# Evolution and Migration: Exercises

These problems go with the [Evolution and Migration lesson](README.md). Try each one before opening its solution.

## Problems

### Compatibility, API Versioning and the Strangler Pattern

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import json
from collections import Counter

def strict_read(raw):
    data = json.loads(raw)
    if set(data) != {"id", "total"}:
        raise ValueError("unexpected shape")
    return data["id"], data["total"]

def tolerant_read(raw):
    data = json.loads(raw)
    return data["id"], data["total"], data.get("currency", "GBP")

old = '{"id": 1, "total": 500}'
new = '{"id": 2, "total": 700, "currency": "EUR"}'

for raw in (old, new):
    try:
        print("strict:", strict_read(raw))
    except ValueError as error:
        print("strict:", error)
    print("tolerant:", tolerant_read(raw))
# strict: (1, 500)
# tolerant: (1, 500, 'GBP')
# strict: unexpected shape
# tolerant: (2, 700, 'EUR')

def old_client_shows(response):
    return f"£{response['price'] / 100:.2f}"      # expects pence

def core_order(order_id):
    return {"id": order_id, "lines": [("pen", 2, 150), ("pad", 1, 300)]}

def present_v1(order):
    return {"id": order["id"], "total": sum(q * p for _, q, p in order["lines"])}

def present_v2(order):
    return {"id": order["id"], "total": {"amount": present_v1(order)["total"], "currency": "GBP"},
            "items": len(order["lines"])}

# {'id': 7, 'total': {'amount': 600, 'currency': 'GBP'}, 'items': 2}

log = [("v1", "reports"), ("v2", "web"), ("v1", "reports"), ("v2", "mobile"),
       ("v1", "partner-x"), ("v2", "web")]

still_on_v1 = Counter(client for version, client in log if version == "v1")

def v1_to_v2(event):
    return {**event, "version": 2, "currency": "GBP"}

def v2_to_v3(event):
    event = dict(event)
    event["amount_pence"] = event.pop("amount")
    return {**event, "version": 3}

UPCASTERS = {1: v1_to_v2, 2: v2_to_v3}

def upcast(event):
    while event["version"] in UPCASTERS:
        event = UPCASTERS[event["version"]](event)
    return event

# {'version': 3, 'currency': 'GBP', 'amount_pence': 250}

def legacy(path, amount):
    return {"handled": "legacy", "vat": int(amount * 0.2)}

def modern(path, amount):
    return {"handled": "new", "vat": (amount * 20 + 50) // 100}

ROUTES = {"/invoices": 0}              # percentage sent to the new code

def route(path, user_id, amount):
    handler = modern if user_id % 100 < ROUTES.get(path, 0) else legacy
    return handler(path, amount)["handled"]

users = range(200)
for percent in (0, 10, 50, 100):
    ROUTES["/invoices"] = percent
    print(percent, sum(route("/invoices", u, 999) == "new" for u in users))
# 0 0
# 10 20
# 50 100
# 100 200

def shadow(amounts):
    differences = []
    for amount in amounts:
        old, new = legacy("/invoices", amount)["vat"], modern("/invoices", amount)["vat"]
        if old != new:
            differences.append((amount, old, new))
    return differences

# [(999, 199, 200), (1003, 200, 201)]
```

</details>

1. Is adding a new value to an enum in a response backward compatible, forward compatible, both or neither?
2. Write `v3_to_v4` that renames `currency` to `currency_code`, and say what else must change.
3. A consumer treats a missing `priority` as `"low"`. When is that default dangerous?
4. In `route`, a user sometimes sees new behaviour and sometimes old as they move between pages. What would cause that, and how does `user_id % 100` help?
5. Give two ways to find out whether anyone still reads a database column.
6. Plan the first slice of a strangler migration for a shop: which capability would you move first, and why?

<details>
<summary>Solutions</summary>

1. New code still reads old data, so it is backward compatible. Old clients may not handle the new value, so it is not safely forward compatible unless they have a fallback.
2. `def v3_to_v4(e): e = dict(e); e["currency_code"] = e.pop("currency"); e["version"] = 4; return e`, then add `3: v3_to_v4` to `UPCASTERS`, and make readers use the new name.
3. When old messages without the field were actually urgent, or a producer bug drops it: urgent work silently waits.
4. Random or per-request choice would do it. Hashing or taking a remainder of a stable id keeps each user on one side.
5. Database query logs or access statistics, and searching code and report definitions. Neither alone is complete.
6. A read-only, low-risk capability with a clear boundary, such as product browsing: it proves the facade, data feed and monitoring before touching payments.

</details>

### Fitness Functions, Legacy Migration and Build or Buy

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import ast
from graphlib import TopologicalSorter, CycleError
import hashlib

SOURCES = {
    "web.orders": "import domain.order\nfrom db import session\n",
    "domain.order": "from dataclasses import dataclass\nimport db.models\n",
    "db.models": "from domain import order\n",
    "db.session": "import sqlite3\n",
}
ALLOWED = {"web": {"domain"}, "db": {"domain"}, "domain": set()}

def imports(source):
    for node in ast.walk(ast.parse(source)):
        if isinstance(node, ast.Import):
            yield from (alias.name for alias in node.names)
        elif isinstance(node, ast.ImportFrom) and node.module:
            yield node.module

def violations(sources):
    found = []
    for module, source in sorted(sources.items()):
        layer = module.split(".")[0]
        for target in imports(source):
            other = target.split(".")[0]
            if other in ALLOWED and other != layer and other not in ALLOWED[layer]:
                found.append(f"{module} -> {target}")
    return found

for problem in violations(SOURCES):
    print(problem)
# domain.order -> db.models
# web.orders -> db

baseline = {"web.orders -> db"}

def check(sources, baseline):
    current = set(violations(sources))
    return sorted(current - baseline), sorted(baseline - current)

# (['domain.order -> db.models'], [])
SOURCES["web.orders"] = "import domain.order\n"
SOURCES["domain.order"] = "from dataclasses import dataclass\n"
# ([], ['web.orders -> db'])

def has_cycle(graph):
    try:
        list(TopologicalSorter(graph).static_order())
        return False
    except CycleError:
        return True

def p95(samples):
    ordered = sorted(samples)
    return ordered[-(-95 * len(ordered) // 100) - 1]

release = [80] * 18 + [240, 900]

def legacy_shipping(weight_kg, country):
    cost = 4 + weight_kg * 2
    if country != "GB":
        cost += 10
    if weight_kg > 20:
        cost = cost - 3
    return cost

cases = [(1, "GB"), (20, "GB"), (21, "GB"), (5, "FR")]
golden = {case: legacy_shipping(*case) for case in cases}
for case, cost in golden.items():
    print(case, cost)
# (1, 'GB') 6
# (20, 'GB') 44
# (21, 'GB') 43
# (5, 'FR') 24

def new_shipping(weight_kg, country):
    return 4 + 2 * weight_kg + (10 if country != "GB" else 0)

source = {i: f"user{i}@example.com" for i in range(1, 8)}
target, checkpoint = {}, 0

def copy_batch(after, size=3):
    keys = sorted(k for k in source if k > after)[:size]
    for k in keys:
        target[k] = source[k].lower()
    return keys[-1] if keys else None

while (last := copy_batch(checkpoint)) is not None:
    checkpoint = last                     # saved, so a crash resumes here

def digest(table):
    return hashlib.sha256(repr(sorted(table.items())).encode()).hexdigest()

del target[4]
source[5] = "changed@example.com"
missing = sorted(source.keys() - target.keys())
different = sorted(k for k in source.keys() & target.keys() if source[k] != target[k])

def total(upfront, yearly, years):
    return upfront + yearly * years

for years in (1, 3, 6):
    build = total(upfront=60_000, yearly=10_000, years=years)     # includes maintenance time
    buy = total(upfront=5_000, yearly=24_000, years=years)        # includes integration work
    print(years, build, buy)
# 1 70000 29000
# 3 90000 77000
# 6 120000 149000

weights = {"fit": 3, "cost": 2, "lock_in_risk": 2, "team_skill": 1}
options = {
    "build": {"fit": 5, "cost": 2, "lock_in_risk": 5, "team_skill": 3},
    "buy": {"fit": 3, "cost": 4, "lock_in_risk": 2, "team_skill": 4},
}
for name, scores in options.items():
    print(name, sum(weights[k] * scores[k] for k in weights))   # higher is better
# build 32
# buy 25
```

</details>

1. Add a fitness function that fails if any module under `domain` imports `requests` or `sqlite3`.
2. Why should a baseline only ever shrink?
3. Write one more characterisation case for `legacy_shipping` that would expose a boundary mistake.
4. A migration script crashed at row 500 of 900 and was restarted. What two properties make this safe?
5. In the cost example, find the first whole year in which building is cheaper.
6. Your team wants to write its own message queue. What would you ask?

<details>
<summary>Solutions</summary>

1. `[f"{m} -> {t}" for m, s in SOURCES.items() if m.startswith("domain.") for t in imports(s) if t.split(".")[0] in {"requests", "sqlite3"}]` must be empty.
2. If new entries may be added, the check no longer prevents anything.
3. For example `(20, "FR")` or `(0, "GB")`: weights at and around limits, and each country branch.
4. A saved checkpoint so it resumes, and idempotent writes so a repeated batch does no harm.
5. Build is `60000 + 10000y`, buy is `5000 + 24000y`. Building is cheaper when `y > 3.93`, so year 4.
6. Is queuing what makes us different? What do existing queues lack? Who will operate, secure and fix it in three years? What is the cost compared with using one?

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Compatibility, API Versioning and the Strangler Pattern](01-compatibility-and-strangler-migration.md) · [Fitness Functions, Legacy Migration and Build or Buy](02-fitness-functions-legacy-and-build-vs-buy.md)
