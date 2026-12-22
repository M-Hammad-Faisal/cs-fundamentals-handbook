# Views and Decision Records: Exercises

These problems go with the [Views and Decision Records lesson](README.md). Try each one before opening its solution.

## Problems

### Views, diagrams and decision records in practice

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python

stakeholders = {
    "new developer": {"where code lives", "how parts talk"},
    "operator":      {"what runs where", "how parts talk"},
    "security":      {"where data goes", "who calls what"},
    "product owner": {"who uses it", "outside dependencies"},
}
views = {
    "context":    {"who uses it", "outside dependencies"},
    "container":  {"how parts talk", "who calls what"},
    "component":  {"where code lives"},
    "deployment": {"what runs where"},
}

def uncovered(stakeholders, views):
    answered = set().union(*views.values())
    return sorted((person, c) for person, cs in stakeholders.items() for c in cs - answered)

# [('security', 'where data goes')]

containers = {
    "web":      {"team": "storefront",  "calls": ["api"]},
    "api":      {"team": "orders",      "calls": ["orders_db", "queue", "payments"]},
    "worker":   {"team": "fulfilment",  "calls": ["queue", "email"]},
    "orders_db": {"team": "orders",     "calls": []},
    "queue":    {"team": "orders",      "calls": []},
}
external = {"payments", "email"}

def mermaid(model):
    lines = ["flowchart LR"]
    for source, info in model.items():
        lines += [f"    {source} --> {target}" for target in info["calls"]]
    return "\n".join(lines)

# flowchart LR
#     web --> api
#     api --> orders_db
#     api --> queue
#     api --> payments
#     worker --> queue
#     worker --> email

def database_violations(model):
    return [(s, t) for s, info in model.items() for t in info["calls"]
            if t.endswith("_db") and model[s]["team"] != model[t]["team"]]

def unknown_targets(model, external):
    return sorted({t for info in model.values() for t in info["calls"]} - set(model) - external)

# []
# []

containers["worker"]["calls"].append("orders_db")     # someone takes a shortcut
# [('worker', 'orders_db')]

REQUIRED = ["Status:", "## Context", "## Decision", "## Consequences"]

def lint(text):
    return [part for part in REQUIRED if part not in text]

draft = """# ADR 8: Use a cache
Status: proposed
## Decision
Cache product pages.
"""
# ['## Context', '## Consequences']

adrs = {
    3: {"title": "Send email during checkout", "superseded_by": 7},
    7: {"title": "Send order events through a queue", "superseded_by": None},
}

def current(number):
    seen = set()
    while adrs[number]["superseded_by"] is not None:
        if number in seen:
            raise ValueError("cycle in ADR chain")
        seen.add(number)
        number = adrs[number]["superseded_by"]
    return number

# 7 Send order events through a queue

def review_level(reversible, teams_affected, touches_sensitive_data):
    if touches_sensitive_data or (not reversible and teams_affected > 1):
        return "written design and review meeting"
    if not reversible or teams_affected > 1:
        return "written design, comments only"
    return "normal code review"

# normal code review
# written design, comments only
# written design and review meeting
```

</details>

1. Which C4 level would you show a product owner, and why?
2. A diagram has an unlabelled line between "API" and "DB". Name two things it fails to say.
3. Write the consequences section for "we will store sessions in a shared cache".
4. An accepted ADR turns out to be wrong. What do you do?
5. Add a rule to the model: nothing may call `web`. How would you check it?
6. Which review level fits a reversible change to the logging format used by four teams?

<details><summary>Solutions</summary>

1. System context: it shows users and outside dependencies without internal technology.
2. Who initiates the call, and what travels or by which protocol.
3. For example: any application instance can serve any user; restarts no longer log people out; the cache is now required for login, needs monitoring, and losing it signs everyone out.
4. Write a new ADR that explains what changed, and mark the old one superseded with a link.
5. `[(s, t) for s, i in model.items() for t in i["calls"] if t == "web"]` should be empty.
6. By the example rule: a written design with comments only, because more than one team is affected but it is reversible.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Views, diagrams and decision records in practice](01-views-diagrams-and-adrs.md)
