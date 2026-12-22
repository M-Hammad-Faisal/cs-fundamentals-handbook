# Views, diagrams and decision records in practice

**Prerequisites:** [clean architecture](../../04-oop/clean-architecture/README.md) helps but is not required.

## 1. In plain words

A house has a floor plan, a wiring diagram and a plumbing diagram. None shows "the house"; each answers one person's questions. Software is the same. A **view** is a picture or table of the system from one angle, for readers with particular **concerns**. An **architecture decision record** (ADR) is a short note saying what was decided and why, like the label an electrician leaves inside a fuse box.

## 2. Start from the reader

List who needs to understand the system and what they worry about. The standard ISO/IEC/IEEE 42010 uses this idea: stakeholders have concerns, and views are chosen to address them.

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

print(uncovered(stakeholders, views))
# [('security', 'where data goes')]
```

The gap tells you which view is missing: here, a data flow view.

## 3. Zoom levels: the C4 model

Simon Brown's **C4 model** describes a system at four zoom levels, like a map.

| Level | Shows | Typical reader |
|-------|-------|----------------|
| 1. System context | The system, its users and neighbouring systems | Everyone |
| 2. Container | Separately runnable or deployable parts: web app, service, database, queue | Developers, operators |
| 3. Component | The main building blocks inside one container | Developers of that container |
| 4. Code | Classes and functions | Usually left to the IDE |

In C4, a "container" is not necessarily a Docker container. It is anything that has to be running for the system to work.

Context:

```mermaid
flowchart LR
    shopper([Shopper]) --> shop[Online shop]
    clerk([Warehouse clerk]) --> shop
    shop --> pay[Payment provider]
    shop --> mail[Email service]
```

Containers inside the shop:

```mermaid
flowchart LR
    web[Web app] -->|HTTPS| api[Order API]
    api -->|SQL| db[(Orders database)]
    api -->|publishes| queue[[Order queue]]
    worker[Fulfilment worker] -->|consumes| queue
    api -->|HTTPS| pay[Payment provider]
    worker -->|SMTP| mail[Email service]
```

Every arrow has a direction and a label, and each box says what it is. For behaviour over time, add a sequence diagram:

```mermaid
sequenceDiagram
    participant W as Web app
    participant A as Order API
    participant P as Payment provider
    participant Q as Order queue
    W->>A: place order
    A->>P: authorise payment
    P-->>A: approved
    A->>Q: order accepted
    A-->>W: confirmation
```

## 4. Keep the model as data

Hand-drawn diagrams drift. If the model is text in the repository, it can be reviewed, diffed and checked.

```python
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

print(mermaid(containers))
# flowchart LR
#     web --> api
#     api --> orders_db
#     api --> queue
#     api --> payments
#     worker --> queue
#     worker --> email
```

Now a rule can be tested: no container outside a database's owning team may call it.

```python
def database_violations(model):
    return [(s, t) for s, info in model.items() for t in info["calls"]
            if t.endswith("_db") and model[s]["team"] != model[t]["team"]]

def unknown_targets(model, external):
    return sorted({t for info in model.values() for t in info["calls"]} - set(model) - external)

print(database_violations(containers))
# []
print(unknown_targets(containers, external))
# []

containers["worker"]["calls"].append("orders_db")     # someone takes a shortcut
print(database_violations(containers))
# [('worker', 'orders_db')]
```

## 5. Architecture decision records

Michael Nygard's 2011 article "Documenting Architecture Decisions" popularised a short format:

```text
# ADR 7: Send order events through a queue

Status: accepted
Date: 2026-03-04

## Context
Email and stock updates make checkout slow and fail when the mail service is down.

## Decision
The order API publishes an "order accepted" message. A worker handles email and stock.

## Consequences
Checkout no longer waits for email. Stock is updated a little later.
We must handle duplicate messages and watch the queue length.
```

Keep one decision per record, numbered, stored next to the code. An accepted record is not rewritten: a new one **supersedes** it, so the history of thinking survives. Adding the options you rejected and why is a common and useful extension.

```python
REQUIRED = ["Status:", "## Context", "## Decision", "## Consequences"]

def lint(text):
    return [part for part in REQUIRED if part not in text]

draft = """# ADR 8: Use a cache
Status: proposed
## Decision
Cache product pages.
"""
print(lint(draft))
# ['## Context', '## Consequences']
```

## 6. Following the chain of decisions

```python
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

print(current(3), adrs[current(3)]["title"])
# 7 Send order events through a queue
```

## 7. Design review

A **design review** asks other people to find problems while they are still cheap. A light process:

1. The author writes a page or two: problem, constraints, quality scenarios, options, proposal, risks, rollout and how to undo it.
2. Reviewers read before meeting and comment in writing.
3. The meeting handles only open disagreements.
4. A named person decides, and the result becomes an ADR.

Questions worth asking:

| Area | Question |
|------|----------|
| Problem | What happens if we do nothing? |
| Qualities | Which scenarios must hold, and how will we check them? |
| Failure | What happens when each dependency is slow or down? |
| Data | Who owns it, and how is it migrated? |
| Security | What new way in or out does this create? See [threat modelling](../../10-security/threat-modeling/README.md) |
| Operation | How will we know it is broken, and who is woken? |
| Reversal | How do we back out? |

Match effort to risk. A reversible change inside one team rarely needs a meeting.

```python
def review_level(reversible, teams_affected, touches_sensitive_data):
    if touches_sensitive_data or (not reversible and teams_affected > 1):
        return "written design and review meeting"
    if not reversible or teams_affected > 1:
        return "written design, comments only"
    return "normal code review"

print(review_level(True, 1, False))
# normal code review
print(review_level(True, 3, False))
# written design, comments only
print(review_level(False, 2, False))
# written design and review meeting
```

This rule is an example to adapt, not a standard.

## 8. What changes in real systems

- Diagrams go stale. Keep few, keep them high level, and update them in the same change as the code.
- Records are written for a reader who was not there: give constraints, not only conclusions.
- You can also generate diagrams from infrastructure or tracing data, which shows what exists but not what was intended.
- Other templates exist, such as arc42 for whole-system documentation, and Philippe Kruchten's "4+1" views (logical, process, development, physical, plus scenarios).

## Common mistakes

- One diagram that mixes people, servers, classes and data flow.
- Boxes and lines with no labels or direction.
- Writing the ADR months later from memory.
- Listing only benefits under consequences.
- Editing an old record so that the past looks wiser.
- Treating review as approval theatre, with no time to change anything.

## Two real-world examples

**Onboarding (illustrative).** A new developer asks why orders go through a queue. The answer is a one-page record that names the slow mail service. Since that service has been replaced, the team can re-examine the decision knowing what it rested on.

**A late surprise (illustrative).** In review, someone from operations asks who restarts the new worker at night. Nobody has an answer, so the plan gains an alert, a runbook and an owner before release rather than after the first incident.

## Practice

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

## Check yourself

1. What is the difference between a view and a concern?
2. What are the four C4 levels?
3. What does "container" mean in C4?
4. Name the usual parts of an ADR.
5. Why not edit an accepted ADR?
6. Why keep diagrams as text?
7. What should a reviewer ask about failure?
8. When is a heavy review not worth it?

<details><summary>Answers</summary>

1. A concern is a question someone has; a view is a representation that answers it.
2. System context, container, component, code.
3. A separately running or deployable thing such as an application or a data store.
4. Title, status, context, decision, consequences.
5. The history of why you thought so is lost; supersede it instead.
6. They can be versioned, reviewed, diffed and checked.
7. What happens when each dependency is slow or unavailable.
8. When the change is small, reversible and inside one team.

</details>

[Back to Software Architecture](../README.md)
