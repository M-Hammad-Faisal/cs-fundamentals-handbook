# Data Flow Diagrams, Attack Trees and Risk Scoring

**Prerequisites:** [Threat modeling and secure Python](01-threat-modeling-and-secure-python.md) (the four questions and STRIDE). **You will learn:** how to write a **data flow diagram** as data, generate threats **STRIDE per element**, find the cheapest route to a goal with an **attack tree**, **score and rank** risks honestly, write **abuse cases**, and tie it together in a small modelling tool you can run.

## 1. In plain words

A burglar alarm company does not stare at your house and hope for ideas. It takes the floor plan, marks every door and window, asks the same questions about each one, and then spends your money on the openings that matter. This lesson does that for software: the floor plan is a **data flow diagram**, the repeated questions are **STRIDE**, the burglar's route planning is an **attack tree**, and the spending decision is **risk scoring**.

## 2. The data flow diagram as data

A data flow diagram (DFD) needs only four kinds of element:

| Element | Meaning | Example | Usual drawing |
|---------|---------|---------|---------------|
| **External entity** | someone or something you do not control | a user, a payment provider | rectangle |
| **Process** | code you run | API server, worker | circle |
| **Data store** | data at rest | database, log file, queue | two parallel lines |
| **Data flow** | data moving between elements | an HTTPS request | arrow |

Each element also lives in a **trust zone**. A flow whose two ends are in different zones **crosses a trust boundary**. If you record zones, the computer can find the crossings for you.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Element:
    name: str
    kind: str          # "external", "process" or "store"
    zone: str

@dataclass(frozen=True)
class Flow:
    src: str
    dst: str
    data: str
    encrypted: bool = False

elements = {e.name: e for e in [
    Element("browser", "external", "internet"),
    Element("api", "process", "app"),
    Element("worker", "process", "app"),
    Element("db", "store", "data"),
    Element("mailer", "external", "third party"),
]}
flows = [
    Flow("browser", "api", "login form", encrypted=True),
    Flow("api", "db", "queries", encrypted=False),
    Flow("api", "worker", "reset job", encrypted=False),
    Flow("worker", "mailer", "reset email", encrypted=True),
]

def crosses(f: Flow) -> bool:
    return elements[f.src].zone != elements[f.dst].zone

for f in flows:
    mark = "CROSSES" if crosses(f) else "inside "
    print(f"{mark}  {f.src:>7} -> {f.dst:<7} {f.data}")
# CROSSES  browser -> api     login form
# CROSSES      api -> db      queries
# inside       api -> worker  reset job
# CROSSES   worker -> mailer  reset email
```

Note what a diagram forces you to notice: the reset job stays inside the application zone, but the email it produces leaves your control altogether.

## 3. STRIDE per element

Asking all six STRIDE questions about everything wastes time. A common convention (**STRIDE-per-element**) asks only the letters that usually make sense for each kind:

| Element kind | S | T | R | I | D | E |
|--------------|---|---|---|---|---|---|
| External entity | yes | | yes | | | |
| Process | yes | yes | yes | yes | yes | yes |
| Data store | | yes | yes, if it holds logs | yes | yes | |
| Data flow | | yes | | yes | yes | |

Read it as a starting point, not a law: a clever threat may not fit the grid.

```python
APPLIES = {"external": "SR", "process": "STRIDE", "store": "TID", "flow": "TID"}
NAMES = {"S": "Spoofing", "T": "Tampering", "R": "Repudiation",
         "I": "Information disclosure", "D": "Denial of service", "E": "Elevation of privilege"}

def questions():
    for e in elements.values():
        for letter in APPLIES[e.kind]:
            yield e.name, letter
    for f in flows:
        if crosses(f):                                   # start with flows that cross a boundary
            for letter in APPLIES["flow"]:
                if f.encrypted and letter in "TI":       # TLS already covers tampering and reading in transit
                    continue
                yield f"{f.src}->{f.dst}", letter

todo = list(questions())
print(len(todo), "questions")
# 24 questions
for name, letter in [q for q in todo if q[0] == "api->db"]:
    print(name, NAMES[letter])
# api->db Tampering
# api->db Information disclosure
# api->db Denial of service
```

The tool produces **questions**, not threats. A person turns "api->db, Information disclosure" into "anyone on the internal network can read queries because the connection has no TLS", or decides it does not apply and writes down why.

## 4. Attack trees: how would someone reach the goal?

STRIDE walks the system. An **attack tree** starts from the attacker's goal and works backwards. The root is the goal; an **OR** node needs any one child, an **AND** node needs all of them; leaves are concrete actions with an estimated cost.

```text
Take over a victim's account                       (OR)
├── guess the password                             (leaf)
├── phish the password AND get past the 2nd factor (AND)
└── abuse password reset                           (OR)
    ├── read the victim's mailbox                  (leaf)
    └── predict the reset token                    (leaf)
```

The cheapest attack is found by recursion: the minimum over an OR, the sum over an AND. The costs below are invented effort points, not money.

```python
@dataclass
class Node:
    name: str
    gate: str = "LEAF"                  # "OR", "AND" or "LEAF"
    cost: float = 0
    children: tuple = ()

def cheapest(node: Node):
    """Return (cost, list of leaf actions) for the cheapest way to achieve node."""
    if node.gate == "LEAF":
        return node.cost, [node.name]
    results = [cheapest(c) for c in node.children]
    if node.gate == "OR":
        return min(results, key=lambda r: r[0])
    return sum(r[0] for r in results), [leaf for r in results for leaf in r[1]]

guess = Node("guess password", cost=8)
phish = Node("phish password", cost=3)
second = Node("relay the one-time code", cost=4)
mailbox = Node("read victim mailbox", cost=9)
token = Node("predict reset token", cost=2)

tree = Node("take over account", "OR", children=(
    guess,
    Node("phish route", "AND", children=(phish, second)),
    Node("reset route", "OR", children=(mailbox, token)),
))
print(cheapest(tree))
# (2, ['predict reset token'])
```

The weak point is the predictable token. Fix it (use `secrets`, as in lesson 01, which raises the cost enormously) and ask again. The cheapest path **moves**, which is why you re-run the tree after every mitigation.

```python
INF = float("inf")
token.cost = INF                        # random 256-bit token: treat guessing as infeasible
print(cheapest(tree))
# (7, ['phish password', 'relay the one-time code'])
second.cost = INF                       # phishing-resistant second factor (for example a passkey)
print(cheapest(tree))
# (8, ['guess password'])
guess.cost = 40                         # rate limiting and lockout on login
print(cheapest(tree))
# (9, ['read victim mailbox'])
```

Attack trees can also carry other values on the leaves: probability (multiply over AND, combine as `1 - product(1 - p)` over OR, **assuming the children are independent**), required skill, or whether the action is detectable.

## 5. Scoring and ranking risk

**Risk = likelihood × impact** is the usual first tool. Put both on a 1 to 5 scale with words attached, so two people score alike.

| Score | Likelihood means | Impact means |
|-------|------------------|--------------|
| 1 | needs rare conditions | a nuisance, easily undone |
| 3 | a motivated attacker could | some users harmed, a day of clean-up |
| 5 | automated scanners will find it | most data lost or exposed |

The product hides something important: a rare catastrophe and a frequent nuisance can score the same.

```python
risks = [("database dumped", 1, 5), ("login page flooded", 5, 1), ("IDOR on notes", 4, 4)]
for name, likelihood, impact in risks:
    print(f"{name:<20} {likelihood} x {impact} = {likelihood * impact}")
# database dumped      1 x 5 = 5
# login page flooded   5 x 1 = 5
# IDOR on notes        4 x 4 = 16

def rank(r):
    name, likelihood, impact = r
    return (impact == 5, likelihood * impact)     # catastrophic items jump the queue

print([r[0] for r in sorted(risks, key=rank, reverse=True)])
# ['database dumped', 'IDOR on notes', 'login page flooded']
```

Other schemes you may meet: **DREAD** (five factors, widely criticised as subjective) and **CVSS** (a standard score for the **severity of a known vulnerability**, which is not the same as the risk to your system). Whichever you use, the numbers are **ordinal estimates**: use them to order a list, not to claim precision.

### Is a mitigation worth it?

A rough comparison multiplies how often something happens per year by what one occurrence costs. All figures here are made up for the arithmetic.

```python
def annual_loss(events_per_year, cost_per_event):
    return events_per_year * cost_per_event

before = annual_loss(0.5, 20_000)
after = annual_loss(0.05, 20_000)
control_cost = 3_000                      # per year
print(before, after, before - after - control_cost)
# 10000.0 1000.0 6000.0
```

A positive result suggests the control pays for itself. The estimate is only as good as the guesses, so try a pessimistic and an optimistic value.

## 6. Abuse cases

A **use case** says what a user should be able to do. An **abuse case** (or misuse case) says what an attacker wants to do with the same feature. Writing them beside each feature turns vague worry into testable requirements.

| Use case | Abuse case | Requirement that follows |
|----------|-----------|--------------------------|
| Reset my password | Reset someone else's password | token is random, single-use, short-lived |
| Share a note by link | Guess other people's links | links carry at least 128 random bits and can be revoked |
| Upload a photo | Upload a huge or hostile file | size limit, type check, store outside the web root |
| Apply a discount code | Apply it many times at once | redemption is atomic in the database |

Each abuse case should end up as a **test** that attempts the abuse and expects refusal.

```python
import secrets

class ResetTokens:
    def __init__(self):
        self.live = {}
    def issue(self, user, now):
        t = secrets.token_urlsafe(32)
        self.live[t] = (user, now + 900)          # 15 minutes
        return t
    def redeem(self, token, now):
        user, expires = self.live.pop(token, (None, 0))     # pop: single use
        return user if now <= expires else None

r = ResetTokens()
t = r.issue("ada", now=0)
print(r.redeem(t, now=60))
# ada
print(r.redeem(t, now=61))                        # abuse case: replay
# None
print(r.redeem(r.issue("ada", now=0), now=2000))  # abuse case: stale token
# None
```

## 7. A small modelling tool

Put the pieces in one file that lives beside the code. Every threat gets an owner decision: **mitigate**, **accept**, **transfer** or **eliminate**. The tool fails loudly when a serious threat has no decision, so it can run in a build pipeline.

```python
@dataclass
class Item:
    target: str
    letter: str
    text: str
    likelihood: int
    impact: int
    decision: str = ""          # mitigate / accept / transfer / eliminate
    note: str = ""

    @property
    def risk(self):
        return self.likelihood * self.impact

register = [
    Item("api->db", "I", "queries readable on the internal network", 2, 4, "mitigate", "require TLS"),
    Item("api", "E", "normal user reaches admin route", 3, 5, "mitigate", "role check in one middleware"),
    Item("mailer", "S", "lookalike sender phishes users", 4, 3),
    Item("db", "D", "disk fills with old jobs", 2, 3, "accept", "alert at 80 percent"),
]

def check(register, threshold=10):
    problems = []
    known = set(todo)
    for i in register:
        if (i.target, i.letter) not in known:
            problems.append(f"{i.target}/{i.letter}: not in the diagram")
        if i.risk >= threshold and not i.decision:
            problems.append(f"{i.target}/{i.letter}: risk {i.risk} has no decision")
    return problems

for line in check(register):
    print(line)
# mailer/S: risk 12 has no decision

covered = {(i.target, i.letter) for i in register}
print(f"{len(covered)} of {len(todo)} questions answered")
# 4 of 24 questions answered
```

The second number is honest: an unanswered question is not a safe one, only an unexamined one.

## 8. What changes in real systems

- Diagrams are kept at the level of **one feature or service**, not the whole company. A diagram that does not fit on a screen is not read.
- Tools such as OWASP Threat Dragon, the Microsoft Threat Modeling Tool and pytm (threat models as Python code) exist; the conversation they prompt matters more than the tool.
- The model is updated when a design changes: a new data flow, a new third party, a new kind of data.
- Privacy needs its own pass. STRIDE is about security; **LINDDUN** is a similar framework for privacy threats.
- Threat feeds and incident history inform likelihood better than intuition.

## 9. Common mistakes

- Drawing a network or deployment diagram and calling it a DFD: you need the **data** and where trust changes.
- Listing only threats you already know how to fix.
- Treating a score of 12 as meaningfully different from 13.
- Building an attack tree once and never re-running it after mitigations.
- Accepting a risk without saying **who** accepted it and when to look again.
- Leaving out insiders, leaked credentials and your own build pipeline.
- Producing a long document nobody turns into tickets or tests.

## 10. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: The forgotten log store.** A team modelled its API and database carefully but left the logging system off the diagram. Request logs contained session tokens and were readable by every employee. Adding the log store as a data store raises the Information disclosure question immediately.

**Example 2: The cheap side door.** A product required strong passwords and a second factor at login, but its "forgot password" flow asked only for a date of birth. An attack tree makes this obvious, because the recovery branch costs far less than the front door.

## 11. Practice

1. Add a `Flow("browser", "api", "avatar upload", encrypted=False)`. Which STRIDE questions does it add to the list?
2. Add a leaf "bribe a support agent" (cost 6) as another child of the root. After all the mitigations in section 4, what is the cheapest attack now?
3. Write `probability(node, p)` for attack trees, where `p` maps leaf names to probabilities and children are independent. Use it on an OR of two leaves with 0.5 each, and an AND of the same.
4. Two risks score 2 × 5 and 5 × 2. Give a rule that separates them and say why.
5. Write two abuse cases for a "share a note by link" feature that are not in the table.
6. Extend `check` to report an `accept` decision that has no note.

<details>
<summary>Solutions</summary>

1. ```python
   flows.append(Flow("browser", "api", "avatar upload", encrypted=False))
   extra = list(questions())[len(todo):]
   print([NAMES[letter] for _, letter in extra])
   # ['Tampering', 'Information disclosure', 'Denial of service']
   flows.pop()
   ```
2. ```python
   bigger = Node("take over account", "OR", children=tree.children + (Node("bribe a support agent", cost=6),))
   print(cheapest(bigger))
   # (6, ['bribe a support agent'])
   ```
   Technical fixes moved the attacker to people, so support staff need verification steps and audit logs.
3. ```python
   from math import prod
   def probability(node, p):
       if node.gate == "LEAF":
           return p[node.name]
       ps = [probability(c, p) for c in node.children]
       return prod(ps) if node.gate == "AND" else 1 - prod(1 - x for x in ps)
   pair = (Node("a"), Node("b"))
   p = {"a": 0.5, "b": 0.5}
   print(probability(Node("or", "OR", children=pair), p), probability(Node("and", "AND", children=pair), p))
   # 0.75 0.25
   ```
4. Rank the higher impact first (2 × 5 before 5 × 2): the worst outcome is harder to recover from, and likelihood estimates for rare events are the least reliable. Another team may choose differently, but should write the rule down.
5. Examples: a revoked link still works because of a cache; a link leaks through the `Referer` header or browser history; the shared view also exposes the owner's email address; a script creates millions of links.
6. ```python
   def check2(register):
       return check(register) + [f"{i.target}/{i.letter}: accepted without a reason"
                                 for i in register if i.decision == "accept" and not i.note]
   print(check2([Item("db", "D", "disk fills", 2, 3, "accept")]))
   # ['db/D: accepted without a reason']
   ```

</details>

## 12. Check yourself

1. What are the four element kinds in a data flow diagram?
2. What makes a flow cross a trust boundary?
3. Which STRIDE letters are usually asked about a data flow?
4. In an attack tree, how do you compute the cost of an OR node and of an AND node?
5. Why re-run the attack tree after adding a mitigation?
6. What does likelihood × impact hide?
7. What is the difference between a use case and an abuse case?
8. Why is a CVSS score not the same as your risk?

<details>
<summary>Answers</summary>

1. External entity, process, data store and data flow.
2. Its source and destination are in different trust zones.
3. Tampering, Information disclosure and Denial of service.
4. OR takes the minimum of the children; AND takes their sum (and needs all of the actions).
5. The attacker switches to the next cheapest route, which may be one you have not looked at.
6. A rare catastrophe and a frequent nuisance can get the same number.
7. A use case is what a legitimate user should be able to do; an abuse case is what an attacker tries to do with the feature, and it leads to a test that expects refusal.
8. It rates the severity of a vulnerability in general; your risk also depends on whether the flaw is reachable in your system, how likely attack is and what data is at stake.

</details>

[Back to Security](../README.md)
