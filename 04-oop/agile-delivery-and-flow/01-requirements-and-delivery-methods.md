# Requirements and Delivery Methods: From Vague Wish to Done

**Prerequisites:** [Engineering practice](../../00-career-path/engineering-practice.md) (the habits around estimates and reviews) and [UML and class diagrams](../01-uml-and-class-diagrams.md) (the notation used in section 5). All code is standard-library Python and runs offline.

## 1. In plain words

Writing code is the easy half of software engineering. The other half is **deciding what to build**, agreeing what "finished" means, and organising the work so that a wrong guess is discovered after days, not after a year. This lesson covers the front half of that: requirements, user stories, acceptance criteria you can run, the two diagrams most teams actually draw, and the main ways of organising delivery (waterfall, Scrum, Kanban).

Think of ordering a wedding cake. "Something nice, not too sweet" is a wish. "Three tiers, vanilla and lemon, nut-free, delivered by 14:00 on Saturday, serves 60" is a requirement: anyone can check it. A good baker also shows you a sketch and a tasting slice early, because it is cheaper to hear "I wanted chocolate" in week one than on the wedding day. Agile delivery is that habit applied to software.

## 2. Functional and non-functional requirements

A **functional requirement** says *what the system does*: "a customer can pay by card". A **non-functional requirement** (also called a **quality attribute**) says *how well* it does it. Teams forget the second kind until production, yet it often shapes the architecture more than the features do.

| Quality | Vague wish | Measurable version |
|---------|-----------|--------------------|
| Performance | "fast" | checkout responds in under 300 ms for 95% of requests |
| Availability | "always up" | 99.9% of minutes in a month are served (about 43 minutes of allowed downtime) |
| Security | "secure" | passwords stored as salted hashes; 5 failed logins lock the account for 15 minutes |
| Scalability | "scales" | handles 10 times today's peak of 200 requests per second with no code change, only more servers |
| Accessibility | "accessible" | every page passes the WCAG 2.2 AA checks in the automated audit |
| Maintainability | "clean code" | a new developer ships a small change within their first week |

A requirement is useful only if you can tell whether it has been met. A crude but effective test is to look for **vague words** and for **no number at all**. Here is a tiny linter that does exactly that:

```python
import math
import random
import re
import statistics

VAGUE = {"fast", "quick", "easy", "secure", "scalable", "robust", "intuitive", "reliable", "user friendly"}

def check_requirement(text):
    problems = []
    lowered = text.lower()
    for word in sorted(VAGUE):
        if re.search(rf"\b{word}\b", lowered):
            problems.append(f"vague word '{word}'")
    if not re.search(r"\d", text):
        problems.append("no number to measure against")
    return problems

requirements = [
    "The checkout page must be fast.",
    "The checkout page responds in under 300 ms for 95% of requests.",
    "The system must be secure and scalable.",
    "Passwords are stored as salted hashes; 5 failed logins lock the account for 15 minutes.",
    "Search results are easy to scan.",
]
for r in requirements:
    print(check_requirement(r) or "ok", "<-", r)
# ["vague word 'fast'", 'no number to measure against'] <- The checkout page must be fast.
# ok <- The checkout page responds in under 300 ms for 95% of requests.
# ["vague word 'scalable'", "vague word 'secure'", 'no number to measure against'] <- The system must be secure and scalable.
# ok <- Passwords are stored as salted hashes; 5 failed logins lock the account for 15 minutes.
# ["vague word 'easy'", 'no number to measure against'] <- Search results are easy to scan.
```

The linter is crude (a number can still be meaningless), but it makes the habit concrete: every quality word needs a target and a way to measure it.

## 3. User stories and the INVEST checklist

A **user story** is a short sentence from the user's point of view:

> As a shopper, I want free shipping on large baskets, so that I am encouraged to buy more.

The story is a **reminder for a conversation**, not a specification. The details live in the **acceptance criteria** (section 4). Good stories are usually checked against **INVEST**: **I**ndependent, **N**egotiable, **V**aluable, **E**stimable, **S**mall, **T**estable. If a story cannot be estimated or tested, it is not ready to be worked on.

Most of INVEST can be checked mechanically, except "negotiable", which needs a human:

```python
STORY = re.compile(r"^As an? (?P<who>.+?), I want (?P<what>.+?),? so that (?P<why>.+?)\.?$")

def parse_story(text):
    m = STORY.match(text.strip())
    return m.groupdict() if m else None

print(parse_story("As a shopper, I want free shipping on large baskets, so that I am encouraged to buy more."))  # {'who': 'shopper', 'what': 'free shipping on large baskets', 'why': 'I am encouraged to buy more'}
print(parse_story("Add a free shipping feature."))  # None

def invest_report(story):
    checks = {
        "Independent": not story.get("depends_on"),
        "Valuable": bool(parse_story(story["text"])),
        "Estimable": story.get("estimate_days") is not None,
        "Small": (story.get("estimate_days") or 99) <= 3,
        "Testable": len(story.get("criteria", [])) >= 1,
    }
    checks["Negotiable"] = "needs a human"
    return checks

ready = {"text": "As a shopper, I want free shipping on large baskets, so that I am encouraged to buy more.",
         "estimate_days": 2, "criteria": ["basket of 60 ships free", "basket of 49.99 pays 4.99"], "depends_on": []}
epic = {"text": "Redesign the whole checkout.", "estimate_days": 30, "criteria": [], "depends_on": ["payments v2"]}
for name, story in (("ready", ready), ("epic", epic)):
    report = invest_report(story)
    print(name, [k for k, v in report.items() if v is False], report["Negotiable"])
# ready [] needs a human
# epic ['Independent', 'Valuable', 'Small', 'Testable'] needs a human
```

The "epic" fails four checks. That is the signal to **split** it: into slices that each deliver something a user can see (for example "pay by card", then "save the card", then "pay with a wallet"), never into technical layers ("database part", "UI part") that nobody can use alone.

## 4. Acceptance criteria you can run

A popular format for acceptance criteria is **Given / When / Then**: *given* a starting situation, *when* something happens, *then* a result is observable. The best acceptance criteria can be run by a computer. Here is the feature, and a tiny helper that runs scenarios:

```python
def shipping_cost(subtotal, express=False):
    base = 0 if subtotal >= 50 else 4.99
    return round(base + (7.5 if express else 0), 2)

class Scenario:
    def __init__(self, title):
        self.title, self.steps, self.ctx = title, [], {}
    def _add(self, kind, text, fn):
        self.steps.append((kind, text, fn))
        return self
    def given(self, text, fn): return self._add("Given", text, fn)
    def when(self, text, fn): return self._add("When", text, fn)
    def then(self, text, fn): return self._add("Then", text, fn)
    def run(self):
        lines, ok = [f"Scenario: {self.title}"], True
        for kind, text, fn in self.steps:
            if not ok:                                              # after a failure, report the rest as skipped
                lines.append(f"  [skipped] {kind} {text}")
                continue
            try:
                result = fn(self.ctx)
            except Exception as exc:
                ok = False
                lines.append(f"  [error]   {kind} {text}: {exc!r}")
                continue
            if kind == "Then" and result is not True:
                ok = False
                lines.append(f"  [FAILED]  {kind} {text}")
            else:
                lines.append(f"  [ok]      {kind} {text}")
        return ok, "\n".join(lines)

free = (Scenario("Free shipping from 50")
        .given("a basket of 60", lambda c: c.update(subtotal=60))
        .when("shipping is calculated", lambda c: c.update(cost=shipping_cost(c["subtotal"])))
        .then("shipping is free", lambda c: c["cost"] == 0))
small = (Scenario("Small baskets pay for delivery")
         .given("a basket of 49.99", lambda c: c.update(subtotal=49.99))
         .when("shipping is calculated", lambda c: c.update(cost=shipping_cost(c["subtotal"])))
         .then("shipping is free", lambda c: c["cost"] == 0)      # a wrong expectation, on purpose
         .then("a receipt is printed", lambda c: True))
for scenario in (free, small):
    ok, report = scenario.run()
    print(report)
    print("PASS" if ok else "FAIL")
# Scenario: Free shipping from 50
#   [ok]      Given a basket of 60
#   [ok]      When shipping is calculated
#   [ok]      Then shipping is free
# PASS
# Scenario: Small baskets pay for delivery
#   [ok]      Given a basket of 49.99
#   [ok]      When shipping is calculated
#   [FAILED]  Then shipping is free
#   [skipped] Then a receipt is printed
# FAIL
```

The second scenario fails, and that is the point: a requirement written as an executable example **disagrees loudly** when the code or the expectation is wrong. In real projects you would write the same idea in `pytest` (or with a BDD tool such as `behave` or `pytest-bdd`) and run it in CI. See [testing in depth](../../08-modern-python/testing-in-depth/01-pytest-mocking-and-property-testing.md).

When one rule has many examples, write a **scenario outline**: one template and a table of examples (called *Examples* in Gherkin, the Given/When/Then language). The table is the specification, and the boundary rows (49.99 versus 50) are where bugs live:

```python
examples = [  # (subtotal, express, expected cost)
    (0, False, 4.99), (49.99, False, 4.99), (50, False, 0), (50.01, False, 0),
    (49.99, True, 12.49), (50, True, 7.5), (120, True, 7.5),
]
print(f"{'subtotal':>8} {'express':>7} {'expected':>8} {'actual':>7}  result")  # subtotal express expected  actual  result
for subtotal, express, expected in examples:
    actual = shipping_cost(subtotal, express)
    print(f"{subtotal:>8} {str(express):>7} {expected:>8} {actual:>7}  {'ok' if actual == expected else 'FAILED'}")
#        0   False     4.99    4.99  ok
#    49.99   False     4.99    4.99  ok
#       50   False        0       0  ok
#    50.01   False        0       0  ok
#    49.99    True    12.49   12.49  ok
#       50    True      7.5     7.5  ok
#      120    True      7.5     7.5  ok
```

Seven rows replace seven separate tests and read like a table in a requirements document, which is why product owners, testers and developers can all review them.

## 5. UML in two diagrams

UML has many diagram types, and most teams use two regularly. Diagrams help most when they **explain structure or interaction that is hard to see in code**, are drawn for one specific conversation, and are cheap to throw away. They hurt when they are drawn upfront for every class and then left to rot. Sketch them on a whiteboard, or keep them as text next to the code so pull requests can review them.

A **class diagram** shows the nouns and how they relate (the filled diamond means "owns and cannot exist without", the open arrow "knows about"). The notation is covered in [UML and class diagrams](../01-uml-and-class-diagrams.md).

```mermaid
classDiagram
    class Customer {
        +String email
        +placeOrder(basket) Order
    }
    class Order {
        +Date placedAt
        +total() Money
    }
    class OrderLine {
        +int quantity
        +Money unitPrice
    }
    Customer "1" --> "0..*" Order : places
    Order "1" *-- "1..*" OrderLine : contains
    Order ..> PaymentGateway : uses
```

A **sequence diagram** shows the verbs: who calls whom, in what order, for one scenario. It is the best tool for explaining a request that crosses several services, and the first thing to draw when two teams disagree about "who calls whom".

```mermaid
sequenceDiagram
    participant U as Customer
    participant W as Web app
    participant S as Order service
    participant P as Payment provider
    U->>W: click "Pay"
    W->>S: createOrder(basket)
    S->>P: charge(amount, token)
    P-->>S: approved
    S-->>W: order confirmed
    W-->>U: show receipt
```

A rule of thumb: class diagram for **what exists**, sequence diagram for **what happens**. If you are tempted by a third diagram, ask which conversation it would serve.

## 6. Waterfall, agile and Kanban

**Waterfall** does the phases once, in order: requirements, design, build, test, release. It is often attributed to a 1970 paper by Winston Royce, who actually described the single-pass version as risky. It suits work where requirements are stable and mistakes are very expensive to fix later (some hardware, safety-critical and contract-driven work). Its weakness is that feedback from real users arrives at the end, when changes cost the most.

**Agile** (from the 2001 *Agile Manifesto*) is a family of approaches built on short cycles, working software at the end of each, and continuous feedback from users. It trades up-front certainty for **adaptability**. Its weakness is that, without discipline, "agile" becomes "no plan, endless meetings".

**Kanban** (inspired by the card system used in Toyota's factories, and adapted to software by David Anderson and others) has no fixed iterations. Work flows across a board (To do, Doing, Done) and the team **limits work in progress** in each column. It suits continuous streams such as support, operations and maintenance. The numbers behind WIP limits are in [Flow metrics, Little's law and DORA](02-flow-metrics-littles-law-and-dora.md).

| | Waterfall | Scrum (agile) | Kanban |
|---|-----------|---------------|--------|
| **Cadence** | one long pass | fixed sprints, often 1 to 4 weeks | continuous flow |
| **Change mid-way** | expensive, by formal change request | welcome between sprints | welcome at any time |
| **Planning** | detailed up front | per sprint, from a ranked backlog | per item, as capacity frees up |
| **Main control** | the plan | the sprint commitment | WIP limits |
| **Good for** | stable, high-stakes requirements | product teams learning from users | support, ops, mixed incoming work |
| **Risk** | late discovery of wrong assumptions | ceremony without outcomes | no natural rhythm for reflection |

Why does feedback frequency matter so much? Here is a toy model. A project has 12 weekly slices of work, and each slice rests on an assumption that is wrong with probability 25%. A wrong slice is only discovered at the next review, and the longer it sits there, the more work is built on top of it, so rework costs `1 + 0.5 x (weeks it sat before discovery)` weeks. Waterfall reviews once, at the end. The agile variants review every 4, 2 or 1 weeks:

```python
def rework_weeks(seed, slices=12, p_wrong=0.25, review_every=None):
    rng = random.Random(seed)
    total = 0.0
    for week in range(1, slices + 1):
        if rng.random() >= p_wrong:
            continue                                                # this slice's assumption was fine
        if review_every is None:
            found = slices                                          # waterfall: discovered at final acceptance
        else:
            found = min(slices, math.ceil(week / review_every) * review_every)
        total += 1 + 0.5 * (found - week)
    return total

def average_rework(review_every, p_wrong=0.25, trials=4000):
    return statistics.fmean(rework_weeks(s, 12, p_wrong, review_every) for s in range(trials))

print(f"{'review cadence':<22} {'avg rework (weeks)':>18}")  # review cadence         avg rework (weeks)
for label, cadence in (("waterfall (once)", None), ("every 4 weeks", 4), ("every 2 weeks", 2), ("every week", 1)):
    print(f"{label:<22} {average_rework(cadence):>18.2f}")
# waterfall (once)                    11.36
# every 4 weeks                        5.29
# every 2 weeks                        3.78
# every week                           3.02
```

Reviewing every 4 weeks cuts the average rework from about 11.4 weeks to about 5.3, and weekly reviews cut it to about 3.0, while the number of wrong assumptions is identical in every row. That is the whole case for agile in one table: it does not make people less wrong, it makes wrongness **cheaper**. The model is simplistic (real rework does not grow linearly), so read it as the shape of the effect, not as a forecast.

## 7. Scrum events and the definition of done

**Scrum** is the most common agile framework. Its events and artefacts, in brief (the official *Scrum Guide* is the authority and changes slightly between editions):

| Item | When | Purpose |
|------|------|---------|
| **Product backlog** | always | the ranked list of everything wanted; the product owner orders it |
| **Sprint** | fixed length, up to a month | a time box that ends with a usable increment |
| **Sprint planning** | start of the sprint | choose items from the top of the backlog and agree a sprint goal |
| **Sprint backlog** | during the sprint | the chosen items plus the team's plan for them |
| **Daily standup** (daily scrum) | every day, about 15 minutes | the team syncs on progress and blockers, not a status report to a manager |
| **Sprint review** | end of the sprint | show the working increment to stakeholders and gather feedback |
| **Retrospective** | after the review | the team inspects how it works and picks one or two improvements |

Do not confuse the two checklists. **Acceptance criteria** belong to **one story** ("a basket of 60 ships free"). The **definition of done** (DoD) belongs to **every story** and is the team's shared quality bar ("reviewed, tested, documented, deployed to staging"). It stops "done, except for the tests". An item that misses even one entry is not done:

```python
definition_of_done = ["code reviewed", "tests pass in CI", "acceptance criteria demonstrated", "documentation updated", "deployed to staging"]

def is_done(checks):
    missing = [c for c in definition_of_done if c not in checks]
    return not missing, missing

print(is_done({"code reviewed", "tests pass in CI", "deployed to staging"}))  # (False, ['acceptance criteria demonstrated', 'documentation updated'])
```

The DoD also protects the sprint review: only items that pass it count toward the increment, so the demo shows real, shippable work:

```python
sprint = {
    "free shipping": {"code reviewed", "tests pass in CI", "acceptance criteria demonstrated", "documentation updated", "deployed to staging"},
    "coupon codes": {"code reviewed", "tests pass in CI", "acceptance criteria demonstrated"},
    "gift wrap": {"code reviewed"},
}
for story, checks in sprint.items():
    done, missing = is_done(checks)
    print(f"{story:<14} {'DONE' if done else 'not done':<9} missing: {len(missing)}")
# free shipping  DONE      missing: 0
# coupon codes   not done  missing: 2
# gift wrap      not done  missing: 4
print("increment:", [s for s, c in sprint.items() if is_done(c)[0]])  # increment: ['free shipping']
```

Two stories that are "90% finished" contribute nothing to the increment. Counting only finished items is also what keeps the flow metrics in the next lesson honest.

## 8. A worked retrospective

The retrospective is the cheapest improvement mechanism a team owns, and it fails most often because it ends with complaints instead of **actions**. A useful format: collect cards, group them, vote, and turn the top one or two problems into actions that each have an **owner** and a **date**. Here is one team's board after dot-voting:

```python
cards = [  # (column, card, votes)
    ("went well", "pairing on the payment bug", 5),
    ("went well", "the demo produced a real change request", 3),
    ("went well", "on-call handover notes", 1),
    ("went badly", "flaky tests blocked three merges", 7),
    ("went badly", "review requests waited two days", 6),
    ("went badly", "acceptance criteria on story 14 were unclear", 4),
    ("went badly", "standup overran", 1),
]
by_column = {}
for column, card, votes in cards:
    by_column.setdefault(column, []).append((votes, card))
for column in sorted(by_column):
    print(f"{column}: {sum(v for v, _ in by_column[column])} votes in total")
# went badly: 18 votes in total
# went well: 9 votes in total

problems = sorted(by_column["went badly"], reverse=True)
top_two = problems[:2]
actions = [
    {"problem": top_two[0][1], "action": "quarantine the three flakiest tests and fix them", "owner": "Sana", "due": "next Friday"},
    {"problem": top_two[1][1], "action": "agree a 4 hour review target and a review rota", "owner": "Omar", "due": "Wednesday"},
]
for a in actions:
    assert a["owner"] and a["due"], "an action without an owner and a date will not happen"
    print(f"- {a['action']} (for: {a['problem']}; {a['owner']}, {a['due']})")
# - quarantine the three flakiest tests and fix them (for: flaky tests blocked three merges; Sana, next Friday)
# - agree a 4 hour review target and a review rota (for: review requests waited two days; Omar, Wednesday)
```

Two actions, each with a named person and a date, beat a page of twelve good intentions. Next retrospective, **start by checking last time's actions**: that single habit is what turns the event from a ritual into a feedback loop.

## 9. What changes in real systems

- **Requirements tools.** Stories live in Jira, Linear or GitHub Issues, but the acceptance criteria that matter are the ones that run in CI (pytest, `behave`, Cypress or Playwright).
- **Non-functional requirements become service level objectives.** "300 ms for 95%" is exactly the shape of an SLO, measured continuously in production.
- **Frameworks are mixed.** Many teams use sprints for planning plus Kanban-style WIP limits ("Scrumban"), and run support work on a pure Kanban board.
- **Regulated work still iterates.** Even where a documented, phase-gated process is required, teams often build in small increments inside it.

## 10. Common mistakes

- Writing vague requirements ("fast", "easy") and non-functional requirements last.
- Treating a user story as a full specification instead of a start for a conversation.
- Splitting stories by technical layer, so nothing is usable until every layer is done.
- Accepting stories without a definition of done, so "done" differs per person.
- Drawing UML for everything up front and never updating it.
- Holding retrospectives that produce no owned, dated action.
- Doing the ceremonies without the feedback: a demo nobody outside the team attends changes nothing.

## 11. Two real-world examples

**Example 1: The "fast" requirement.** A team was told the new search page "must be fast". It shipped, the stakeholder said it felt slow, and a week was lost arguing. On the rewrite the product owner and tech lead agreed a number (results in under 500 ms for 95% of searches, measured on the staging dataset) and added it as an automated check to the pipeline. The next regression failed the build the same afternoon, which turned an opinion into a fact.

**Example 2: Splitting the big story.** A team faced a story called "customer accounts" that kept slipping. They sliced it by what a user could do instead of by layer: sign up with email, log in, reset a forgotten password, delete the account. Each slice had three or four acceptance criteria, shipped to staging in a few days, and could be shown to a real user. The first slice already revealed that people wanted social login, a change that would have cost weeks if discovered at the end.

## 12. Practice

1. Run `check_requirement` on these two and rewrite each so it returns `ok`: "Reports load quickly." and "The API is reliable."
2. Write a Given / When / Then scenario for "a coupon `SAVE10` takes 10 percent off an order, and cannot be used twice on the same order", and run it with the `Scenario` class.
3. `parse_story("As a user I want dark mode.")` returns `None`. Find the two things missing from the sentence and write a version that parses.
4. Run `invest_report` on a story with `estimate_days` of 8, one acceptance criterion and no dependencies. Which letters fail, and how would you fix the story?
5. In the rework model, compare waterfall with weekly reviews when `p_wrong` is 0.1 and when it is 0.4. Does the ratio between the two stay the same?
6. Add the entry `"security scan clean"` to the definition of done and re-run `is_done` on the checks of "free shipping". Which stories are still done?

<details>
<summary>Solutions</summary>

1. Both lack a number, and the second also contains a vague word.
   ```python
   for text in ("Reports load quickly.", "The API is reliable.",
                "Reports open in under 2 seconds for 95% of requests.",
                "The API is available for 99.9% of minutes in a month."):
       print(check_requirement(text) or "ok", "<-", text)
   # ['no number to measure against'] <- Reports load quickly.
   # ["vague word 'reliable'", 'no number to measure against'] <- The API is reliable.
   # ok <- Reports open in under 2 seconds for 95% of requests.
   # ok <- The API is available for 99.9% of minutes in a month.
   ```
   Note that "quickly" is not on the vague list, so the linter only catches the missing number there. A linter is a prompt for a human conversation, not a replacement for it.
2. ```python
   def apply_coupon(total, code, used=False):
       if code == "SAVE10" and not used:
           return round(total * 0.9, 2)
       return total

   coupon = (Scenario("SAVE10 takes ten percent off once")
             .given("an order of 80", lambda c: c.update(total=80))
             .when("SAVE10 is applied", lambda c: c.update(after=apply_coupon(c["total"], "SAVE10")))
             .then("the total is 72", lambda c: c["after"] == 72.0)
             .when("SAVE10 is applied a second time", lambda c: c.update(again=apply_coupon(c["after"], "SAVE10", used=True)))
             .then("nothing more is taken off", lambda c: c["again"] == c["after"]))
   print(coupon.run()[1])
   # Scenario: SAVE10 takes ten percent off once
   #   [ok]      Given an order of 80
   #   [ok]      When SAVE10 is applied
   #   [ok]      Then the total is 72
   #   [ok]      When SAVE10 is applied a second time
   #   [ok]      Then nothing more is taken off
   ```
3. The sentence is missing the comma after the user type and, more importantly, the "so that ..." reason (the value).
   ```python
   print(parse_story("As a night-time reader, I want dark mode, so that the screen does not hurt my eyes."))  # {'who': 'night-time reader', 'what': 'dark mode', 'why': 'the screen does not hurt my eyes'}
   ```
   The missing "so that" is the important part: without it nobody can judge whether the story is valuable or what a cheaper alternative would be.
4. ```python
   story = {"text": ready["text"], "estimate_days": 8, "criteria": ["one example"], "depends_on": []}
   print([k for k, v in invest_report(story).items() if v is False])  # ['Small']
   ```
   Only "Small" fails. Split the story into two slices of about 3 days (for example "free shipping for standard delivery" and "express delivery pricing"), each with its own criteria.
5. ```python
   for p in (0.1, 0.4):
       wf, weekly = average_rework(None, p), average_rework(1, p)
       print(f"p_wrong {p}: waterfall {wf:.2f}, weekly {weekly:.2f}, ratio {wf / weekly:.1f}")
   # p_wrong 0.1: waterfall 4.47, weekly 1.19, ratio 3.7
   # p_wrong 0.4: waterfall 18.08, weekly 4.81, ratio 3.8
   ```
   The ratio is almost the same: the expected cost scales with the number of wrong assumptions, and the benefit comes from the review cadence. What changes is the absolute saving, which is larger when more assumptions are wrong.
6. ```python
   definition_of_done.append("security scan clean")
   for story, checks in sprint.items():
       print(story, is_done(checks)[0])
   # free shipping False
   # coupon codes False
   # gift wrap False
   ```
   No story is done any more, because none of them recorded the new check. A changed definition of done applies to new work; existing items need the check added (or an explicit decision to grandfather them).

</details>

## 13. Check yourself

1. What is the difference between a functional and a non-functional requirement? Give one example of each.
2. Why should a requirement contain a number or an observable condition?
3. Why is a user story called "a reminder for a conversation"?
4. Name the six INVEST letters and say which one a program cannot check.
5. Why write acceptance criteria as Given / When / Then examples, ideally as automated tests?
6. What does a scenario outline add compared with a single scenario?
7. How do a class diagram and a sequence diagram differ in purpose?
8. What is the difference between acceptance criteria and the definition of done?

<details>
<summary>Answers</summary>

1. A functional requirement says what the system does (a customer can pay by card); a non-functional requirement says how well (checkout responds in under 300 ms for 95 percent of requests).
2. Without a measurable target nobody can say whether it was met, so it becomes an argument of opinions instead of a check.
3. The sentence is too short to specify behaviour; its value is to trigger the discussion in which the details and acceptance criteria are agreed.
4. Independent, Negotiable, Valuable, Estimable, Small, Testable. Negotiable (whether the story is open to discussion about how to deliver it) needs a human.
5. Concrete examples remove ambiguity, double as tests, and fail loudly when the code or the understanding is wrong; automating them keeps the requirement true over time.
6. One template plus a table of examples, so many input and output combinations (especially boundaries) are specified and tested in a compact, reviewable form.
7. A class diagram shows structure (the things and their relationships); a sequence diagram shows behaviour over time (who calls whom, in what order, for one scenario).
8. Acceptance criteria are specific to one story and say what it must do; the definition of done is the shared quality bar every story must pass (reviewed, tested, documented, deployed).

</details>

[Back to Object-Oriented Design](../README.md)
