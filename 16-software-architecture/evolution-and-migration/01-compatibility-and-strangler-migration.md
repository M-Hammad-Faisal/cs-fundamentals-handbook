# Compatibility, API Versioning and the Strangler Pattern

**Prerequisites:** [API design in depth](../../07-networking/apis-realtime/02-api-design-in-depth.md), [safe database changes](../../14-cloud-devops/deployment-strategies/02-feature-flags-database-changes-and-rollback.md). **You will learn:** how to change interfaces while old and new code run together, how to retire a version, and how to replace a system piece by piece.

## 1. In plain words

Rebuilding a bridge that people are using: you cannot close it, so you build one lane at a time, move traffic over, and demolish the old lane only when nobody is on it.

Software is the same. At almost any moment, some **older** client, server, message or stored record is still around. A change is safe when both sides can live with each other.

| Direction | Question | Example |
|-----------|----------|---------|
| **Backward compatible** | Can new code read old data? | new service reads a message queued yesterday |
| **Forward compatible** | Can old code read new data? | an old app receives a response with a new field |

Rolling deployments need **both**.

## 2. Tolerant readers and defaults

A **tolerant reader** takes the fields it needs, ignores the rest, and supplies a default for what is missing.

```python
import json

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
```

A default must be **true** for old data. `"GBP"` is correct only if every old record really was in pounds. Also, tolerance is for unknown additions: still reject a missing required field or a wrong type.

## 3. Changing the meaning is also breaking

A shape check will not notice this:

```python
def old_client_shows(response):
    return f"£{response['price'] / 100:.2f}"      # expects pence

print(old_client_shows({"price": 500}))           # £5.00
print(old_client_shows({"price": 5}))             # £0.05
```

The second server started sending pounds. Same name, same type, wrong by a factor of a hundred. Add a new, clearly named field (`price_pounds`) rather than redefining an old one.

The table of safe and unsafe changes, and a mechanical checker, are in [API design in depth](../../07-networking/apis-realtime/02-api-design-in-depth.md).

## 4. Versioning, and retiring a version

Prefer compatible changes. Create a new version only when you cannot.

| Where the version goes | For | Against |
|------------------------|-----|---------|
| Path `/v2/orders` | visible, easy to route and log | URLs change |
| Header | stable URLs | harder to try by hand |
| Field inside a message | travels with queued and stored data | every reader must check it |

Do not keep two copies of the business rules. Keep one core and translate at the edge.

```python
def core_order(order_id):
    return {"id": order_id, "lines": [("pen", 2, 150), ("pad", 1, 300)]}

def present_v1(order):
    return {"id": order["id"], "total": sum(q * p for _, q, p in order["lines"])}

def present_v2(order):
    return {"id": order["id"], "total": {"amount": present_v1(order)["total"], "currency": "GBP"},
            "items": len(order["lines"])}

print(present_v1(core_order(7)))   # {'id': 7, 'total': 600}
print(present_v2(core_order(7)))
# {'id': 7, 'total': {'amount': 600, 'currency': 'GBP'}, 'items': 2}
```

Retire a version with evidence: announce a date, count who still calls it, contact them, and only then remove it.

```python
from collections import Counter

log = [("v1", "reports"), ("v2", "web"), ("v1", "reports"), ("v2", "mobile"),
       ("v1", "partner-x"), ("v2", "web")]

still_on_v1 = Counter(client for version, client in log if version == "v1")
print(sorted(still_on_v1.items()))     # [('partner-x', 1), ('reports', 2)]
print("safe to remove v1:", not still_on_v1)    # safe to remove v1: False
```

Look at a window long enough to include monthly and yearly jobs.

## 5. Events and stored data

Queued and stored messages outlive the code that wrote them, so a reader may meet any old version. One approach is **upcasting**: convert old versions step by step to the newest, so business code handles only one shape.

```python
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

print(upcast({"version": 1, "amount": 250}))
# {'version': 3, 'currency': 'GBP', 'amount_pence': 250}
```

For database columns, use **expand and contract**: add the new form, write both, backfill, switch reads, stop writing the old, remove it. The [existing lesson](../../14-cloud-devops/deployment-strategies/02-feature-flags-database-changes-and-rollback.md) walks through it with code. The same shape works for API fields, event fields and whole services.

## 6. The strangler pattern

Named by Martin Fowler after strangler fig plants, which grow around a tree and gradually take its place. Put a **facade** (a proxy or router) in front of the old system. Move one capability at a time to new code. The old system shrinks until it can be switched off.

```mermaid
flowchart LR
  Client --> Facade
  Facade -->|orders| New[New service]
  Facade -->|everything else| Old[Legacy system]
```

```python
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
```

Rolling back is just lowering the number, provided both sides can still read the same data.

### 6.1 Compare before you switch

In a **parallel run** (also called shadowing), the old answer is still the one returned while the new code runs beside it and differences are recorded. Only do this for calls without side effects, or stub the side effects: never charge a card twice to compare.

```python
def shadow(amounts):
    differences = []
    for amount in amounts:
        old, new = legacy("/invoices", amount)["vat"], modern("/invoices", amount)["vat"]
        if old != new:
            differences.append((amount, old, new))
    return differences

print(shadow([100, 250, 999, 1002, 1003]))
# [(999, 199, 200), (1003, 200, 201)]
```

The old code truncates, the new one rounds to the nearest penny. Neither difference is a crash, and no one had written the rule down. Decide which behaviour is wanted **before** switching.

## 7. What changes in real systems

- The hard part is usually **data**: while both systems run, one must be the owner of each fact, with changes copied to the other. See [data architecture](../data-architecture/README.md).
- An **anti-corruption layer** translates the old model into the new one so old concepts do not leak in. See [bounded contexts](../../04-oop/domain-driven-design/02-events-and-bounded-contexts.md).
- The facade needs to be reliable and fast, because everything passes through it.
- Mobile and partner clients can stay old for a very long time.
- Set a date for removing the old system, or you will run both for ever.

## 8. Common mistakes

- Renaming or redefining a field in place.
- Defaults that are false for old data.
- Removing a version without knowing who calls it.
- Copying business logic into each API version.
- Stopping a strangler migration half way and keeping both.
- Shadowing calls that send emails or move money.

## 9. Two real-world examples

Illustrative scenarios.

**The quiet yearly job.** A team removed an old endpoint after a month with no traffic. A year-end export still used it. They restored it, began logging client identity, and reviewed a full year of calls before the next removal.

**Invoices a penny apart.** A billing rewrite looked correct in tests. A parallel run showed pence differences on some totals because of rounding. Finance chose the intended rule, which was recorded and tested, before any customer saw a changed invoice.

## 10. Practice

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

## 11. Check yourself

1. What is the difference between backward and forward compatibility?
2. What does a tolerant reader do?
3. Why is changing units a breaking change?
4. What evidence lets you remove a version?
5. What is upcasting?
6. Name the steps of expand and contract.
7. What is the job of the facade in a strangler migration?
8. Why must side effects be stubbed in a parallel run?

<details>
<summary>Answers</summary>

1. Backward: new code reads old data. Forward: old code reads new data.
2. Uses what it needs, ignores unknown fields, defaults missing optional ones.
3. Old readers accept the value and compute the wrong result without any error.
4. Logs over a long enough window showing no callers, plus confirmation from known owners.
5. Converting old message versions to the newest before business code sees them.
6. Expand, write both, backfill, switch reads, stop writing old, contract.
7. To route each request to old or new code, so the move is gradual and reversible.
8. Otherwise the action happens twice.

</details>

[Back to Software Architecture](../README.md)
