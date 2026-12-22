# Fitness Functions, Legacy Migration and Build or Buy

**Prerequisites:** [compatibility and the strangler pattern](01-compatibility-and-strangler-migration.md), [testing in depth](../../08-modern-python/testing-in-depth/README.md). **You will learn:** how to make architecture rules fail a build, how to take over an old system without breaking it, and how to decide what not to write yourself.

## 1. In plain words

A smoke alarm does not design your house, but it tells you at once when something is wrong. A **fitness function** is an automatic check that tells you the architecture is drifting from what you decided. The term is used in the book *Building Evolutionary Architectures* (Ford, Parsons and Kua).

| Quality you care about | Possible check |
|------------------------|----------------|
| Layers stay separate | no forbidden imports |
| No tangles | no dependency cycles |
| Fast enough | a latency budget in a load test |
| Compatible | a schema comparison against the last release |
| Secure | dependency and secret scanning |

## 2. A dependency rule that fails the build

Rule: `web` may use `domain`, `db` may use `domain`, `domain` uses nothing of ours. Python's `ast` module reads imports without running the code.

```python
import ast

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
```

In a test this is one line: `assert violations(SOURCES) == []`. The domain importing the database is what [clean architecture](../../04-oop/clean-architecture/README.md) forbids.

## 3. Ratchet: stop it getting worse

An old codebase may have hundreds of violations. A check that always fails gets switched off. Instead, record the current ones as a **baseline**, fail only on new ones, and shrink the list over time.

```python
baseline = {"web.orders -> db"}

def check(sources, baseline):
    current = set(violations(sources))
    return sorted(current - baseline), sorted(baseline - current)

print(check(SOURCES, baseline))
# (['domain.order -> db.models'], [])
SOURCES["web.orders"] = "import domain.order\n"
SOURCES["domain.order"] = "from dataclasses import dataclass\n"
print(check(SOURCES, baseline))
# ([], ['web.orders -> db'])
```

The second list says a baseline entry is fixed: delete it so it cannot come back.

Cycles deserve their own check, because a cycle means the parts cannot be changed or deployed separately.

```python
from graphlib import TopologicalSorter, CycleError

def has_cycle(graph):
    try:
        list(TopologicalSorter(graph).static_order())
        return False
    except CycleError:
        return True

print(has_cycle({"orders": {"billing"}, "billing": {"accounts"}}))     # False
print(has_cycle({"orders": {"billing"}, "billing": {"orders"}}))       # True
```

## 4. Budgets for running qualities

Structure checks run on code. Other qualities need measurements and a threshold.

```python
def p95(samples):
    ordered = sorted(samples)
    return ordered[-(-95 * len(ordered) // 100) - 1]

release = [80] * 18 + [240, 900]
print(p95(release))                                   # 240
print("within budget" if p95(release) <= 300 else "over budget")   # within budget
```

Timing tests on shared build machines are noisy, so use generous limits there and check real budgets against production measurements: see [percentiles and alerting](../../11-distributed-systems/observability/02-percentiles-sampling-alerting-and-incidents.md).

## 5. Migrating a legacy system

**Legacy** code is code you must change but do not safely understand. Michael Feathers, in *Working Effectively with Legacy Code*, describes it as code without tests.

| Option | When it fits | Risk |
|--------|--------------|------|
| Leave it, wrap it | stable, rarely changed | knowledge fades |
| Move it as it is (**rehost**) | the platform is the problem | problems move with it |
| Refactor in place | code is sound enough to test | slow |
| Replace piece by piece (strangler) | clear boundaries can be found | two systems for a while |
| Rewrite and switch at once | small, well understood system | hidden behaviour is lost; no value until the end |

### 5.1 Characterisation tests

Before changing anything, record what the system **actually does**, including behaviour that looks odd.

```python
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
```

A 21 kg parcel is cheaper than a 20 kg one. That may be a bug or a promise made to a customer. **Do not fix it in the same change as the move.** Keep behaviour, migrate, then change it on purpose.

```python
def new_shipping(weight_kg, country):
    return 4 + 2 * weight_kg + (10 if country != "GB" else 0)

print([c for c in cases if new_shipping(*c) != golden[c]])   # [(21, 'GB')]
```

### 5.2 Move data in batches and reconcile

Never trust a migration because it finished. Compare the two sides.

```python
import hashlib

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

print(len(source), len(target), digest(source) == digest(target))   # 7 7 True
del target[4]
source[5] = "changed@example.com"
missing = sorted(source.keys() - target.keys())
different = sorted(k for k in source.keys() & target.keys() if source[k] != target[k])
print(missing, different)                 # [4] [5]
```

Row 5 changed **after** it was copied. A one-off copy is not enough while the source stays live: capture changes too ([change data capture](../data-architecture/01-ownership-pipelines-and-change-data-capture.md)).

### 5.3 The cut-over plan

Write it before the day: the steps, who does each, how success is measured, the point of no return, and how to go back before it. Rehearse with realistic data.

## 6. Build or buy

The options are to write it, buy a product or service, or adopt open-source software and run it yourself.

Start with one question: **is this what makes us different?** Build the parts that do; use existing solutions for common needs such as sign-in, payments and email delivery.

Compare **total cost over several years**, not the first month.

```python
def total(upfront, yearly, years):
    return upfront + yearly * years

for years in (1, 3, 6):
    build = total(upfront=60_000, yearly=10_000, years=years)     # includes maintenance time
    buy = total(upfront=5_000, yearly=24_000, years=years)        # includes integration work
    print(years, build, buy)
# 1 70000 29000
# 3 90000 77000
# 6 120000 149000
```

The figures are invented; the lesson is that the answer can flip with the time horizon, so state your assumptions. A score helps a discussion, not replace it.

```python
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

If a small change in one weight reverses the result, the options are close and the number settles nothing.

Before buying, check: how you get your data **out**, what happens if the price changes or the supplier closes, service limits, security and legal review, and the cost of integrating. Keep a thin interface of your own around the supplier (an **adapter**) so replacing it touches one place.

## 7. What changes in real systems

- Fitness functions live in the delivery pipeline beside the tests; give each one an owner and a reason.
- Migrations compete with feature work, so deliver value per slice.
- Record the decision and the assumptions behind it, and revisit when they change.

## 8. Common mistakes

- Architecture rules that exist only in a slide.
- A check so noisy that people disable it.
- Rewriting everything at once with no comparison against the old behaviour.
- Fixing bugs and migrating in the same step.
- Declaring success without reconciling data.
- Comparing purchase price with build time and ignoring years of maintenance.
- Buying with no way to export your data.

## 9. Two real-world examples

Illustrative scenarios.

**The layer that leaked.** A rule said that business logic never imports the web framework, but nothing checked it. After many releases it was everywhere. A baseline check stopped new cases at once, and old ones were removed as files were touched.

**Sign-in written at home.** A small team built its own password reset and session handling, then spent release after release on security fixes. Moving to an established identity provider behind an adapter freed them for product work, at the price of a recurring fee and dependence on a supplier.

## 10. Practice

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

## 11. Check yourself

1. What is a fitness function?
2. Why use a baseline in an old codebase?
3. Why are dependency cycles a problem?
4. What does a characterisation test record?
5. Why not fix bugs during a move?
6. How do you know a data migration is complete and correct?
7. What question starts a build or buy decision?
8. What does an adapter around a supplier give you?

<details>
<summary>Answers</summary>

1. An automatic check that an architectural quality still holds.
2. So new violations are blocked without fixing all the old ones first.
3. The parts can no longer be understood, tested or deployed separately.
4. What the system does now, right or wrong.
5. You could not tell an intended change from a migration error.
6. Reconcile counts, keys and contents, including changes made during the copy.
7. Is this part of what makes us different?
8. One place to change if the supplier is replaced.

</details>

[Back to Software Architecture](../README.md)
