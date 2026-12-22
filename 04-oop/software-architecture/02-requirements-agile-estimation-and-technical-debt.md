# Requirements, Agile Delivery, Estimation and Technical Debt

**Prerequisites:** [Engineering practice](../../00-career-path/engineering-practice.md) (estimates, technical debt), [Statistics for programmers](../../00-foundations/math-for-cs/statistics-for-programmers.md) (mean, median, percentiles) and [Probability distributions and Bayes](../../00-foundations/math-for-cs/probability-distributions-and-bayes.md). The class diagram in section 4 builds on [UML and class diagrams](../01-uml-and-class-diagrams.md). All code is standard-library Python and runs offline.

## 1. In plain words

Writing code is the easy half of software engineering. The other half is **deciding what to build, in what order, and when it will be ready**, with incomplete information and people who change their minds. This lesson is about that half, and it is full of numbers you can simulate.

Think of planning a long road trip. You know the distance, but not the traffic, the roadworks or how often you will stop for coffee. A good traveller gives a **range** ("between 6 and 8 hours, 7 is most likely"), checks progress at every junction and re-plans, and does not pretend the first guess was a promise. A software team does the same, with these ideas:

- **Requirements** say what the software must do and how well it must do it. The best ones are **examples that can be checked by a program**.
- **Agile and Kanban** are ways of working in small steps with frequent feedback, so a wrong guess is discovered after days, not after a year.
- **Flow metrics** (work in progress, throughput, cycle time) describe how work moves, and **Little's law** ties them together.
- **Estimation** is forecasting under uncertainty: use history and ranges, not hope.
- **Prioritisation** orders the work so that the most valuable, cheapest things come first.
- **Technical debt** is a loan: a shortcut now, paid back with interest later.
- **DORA metrics** measure how fast and how safely a team delivers.

## 2. Why software projects miss their dates

Two effects explain most late projects.

**The cone of uncertainty.** At the start of a project you know little, so the honest range for the final effort is huge. As you decide requirements, design and build, the range narrows. The idea is old (often credited to Barry Boehm's work in the 1980s, and popularised by Steve McConnell); the exact multipliers below are **illustrative**, not laws.

```python
import math, random, statistics

cone = [("idea only", 0.25, 4.0), ("requirements agreed", 0.5, 2.0), ("design done", 0.8, 1.25), ("code nearly done", 0.9, 1.1)]
estimate = 40                                                       # the single-number estimate, in days
for stage, low, high in cone:
    print(f"{stage:<20} {estimate * low:>4.0f} to {estimate * high:>4.0f} days")
# idea only              10 to  160 days
# requirements agreed    20 to   80 days
# design done            32 to   50 days
# code nearly done       36 to   44 days
```

If someone asks "is it 40 days?" at the first stage, the honest answer is "somewhere between 10 and 160", and the question is not a fair one.

**The planning fallacy.** People predict how long their own task will take by imagining the smooth path, and forget the interruptions, review rounds and surprises. Kahneman and Tversky named this the *planning fallacy* in the 1970s, and **Hofstadter's law** ("it always takes longer than you expect, even when you take into account Hofstadter's law") is the programmer's joke version.

There is also plain arithmetic. A task's duration cannot go below zero, but it can stretch a long way up, so durations are **right-skewed**. If you estimate the *typical* (median) case, the average is higher than your estimate:

```python
rng = random.Random(7)
actual = [rng.lognormvariate(math.log(3), 0.6) for _ in range(10_000)]   # 10,000 runs of a "3 day" task
q = statistics.quantiles(actual, n=20)
print(f"median {statistics.median(actual):.2f}, mean {statistics.fmean(actual):.2f}, 95th percentile {q[18]:.2f}, longest {max(actual):.1f}")
# median 3.00, mean 3.56, 95th percentile 8.05, longest 25.2
print(f"finished within 3 days: {sum(a <= 3 for a in actual) / len(actual):.0%}; took more than double: {sum(a > 6 for a in actual) / len(actual):.0%}")
# finished within 3 days: 50%; took more than double: 12%
```

So a "3 day" estimate is a coin flip, the long tail drags the mean up to about 3.6 days, and one run in eight takes more than twice as long. Add up many such tasks and the gap grows (section 8).

## 3. Requirements: what and how well

A **functional requirement** says *what the system does* ("a customer can pay by card"). A **non-functional requirement** (quality attribute) says *how well*: speed, availability, security, privacy, accessibility, maintainability ("the checkout page responds in under 300 ms for 95% of requests"). Non-functional requirements are the ones teams forget until production, and they often shape the architecture more than the features do. A requirement is useful only if you can tell whether it has been met, so avoid "fast", "secure", "user friendly" without a measurable target.

A **user story** is a short sentence from the user's point of view: *As a shopper, I want free shipping on large baskets, so that I am encouraged to buy more.* The story is a **reminder for a conversation**, not a specification. The details live in **acceptance criteria**: concrete examples of "done" for this story. A popular format is **Given / When / Then**: *given* a starting situation, *when* something happens, *then* a result is observable. The best acceptance criteria can be run by a computer. Here is a tiny helper, and the feature it checks:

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

Good stories are often described with the **INVEST** checklist: Independent, Negotiable, Valuable, Estimable, Small, Testable. If a story cannot be estimated or tested, it is not ready to be worked on.

## 4. UML in two diagrams

UML has many diagram types, and most teams use two of them regularly. Diagrams help most when they **explain structure or interaction that is hard to see in code**, are drawn for a specific conversation, and are cheap to throw away. They hurt when they are drawn upfront for every class and then allowed to rot. Sketch them on a whiteboard, or keep them as text next to the code so they can be reviewed in pull requests.

A **class diagram** shows the nouns and how they relate (the filled diamond means "owns and cannot exist without", the open arrow "knows about"). See the [UML and class diagrams](../01-uml-and-class-diagrams.md) lesson for the notation in detail.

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

A **sequence diagram** shows the verbs: who calls whom, in what order, for one scenario. It is the best tool for explaining a request that crosses several services.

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

## 5. Waterfall, agile and Kanban

**Waterfall** does the phases once, in order: requirements, design, build, test, release. It is often attributed to a 1970 paper by Winston Royce, who actually described the single-pass version as risky. It suits work where requirements are stable and mistakes are very expensive to fix later (some hardware, safety-critical and contract-driven work). Its weakness is that feedback from real users arrives at the end, when changes are costliest.

**Agile** (from the 2001 *Agile Manifesto*) is a family of approaches built on short cycles, working software at the end of each, and continuous feedback from users. It trades up-front certainty for **adaptability**: you learn by shipping small slices. Its weakness is that, without discipline, "agile" becomes "no plan, endless meetings".

**Kanban** (inspired by the card system used in Toyota's factories, and adapted to software by David Anderson and others) has no fixed iterations. Work flows across a board (To do, Doing, Done) and the team **limits work in progress** in each column. It suits continuous streams such as support, operations and maintenance.

| | Waterfall | Scrum (agile) | Kanban |
|---|-----------|---------------|--------|
| **Cadence** | one long pass | fixed sprints, often 1 to 4 weeks | continuous flow |
| **Change mid-way** | expensive, by formal change request | welcome between sprints | welcome at any time |
| **Planning** | detailed up front | per sprint, from a ranked backlog | per item, as capacity frees up |
| **Main control** | the plan | the sprint commitment | WIP limits |
| **Good for** | stable, high-stakes requirements | product teams learning from users | support, ops, mixed incoming work |
| **Risk** | late discovery of wrong assumptions | ceremony without outcomes | no natural rhythm for reflection |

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

A **definition of done** (DoD) is the team's shared checklist that every item must pass before it counts as finished. It stops "done, except for the tests". An item that misses even one entry is not done:

```python
definition_of_done = ["code reviewed", "tests pass in CI", "acceptance criteria demonstrated", "documentation updated", "deployed to staging"]

def is_done(checks):
    missing = [c for c in definition_of_done if c not in checks]
    return not missing, missing

print(is_done({"code reviewed", "tests pass in CI", "deployed to staging"}))
# (False, ['acceptance criteria demonstrated', 'documentation updated'])
```

## 6. Flow metrics and Little's law

Four words describe how work moves through a team:

- **Work in progress (WIP):** items started but not finished.
- **Throughput:** items finished per unit of time (per day or per sprint).
- **Cycle time:** how long one item takes from "started" to "finished". (**Lead time** starts earlier, when the request was made, so it includes waiting in the backlog.)
- **Queue:** items that are started but waiting, because nobody is free to work on them.

Picture a coffee shop. If 12 orders are in the shop and the baristas finish 1.5 orders a minute, an order spends on average 12 / 1.5 = 8 minutes in the shop. **Little's law** (John Little, 1961) states this for any stable system:

> average WIP = throughput × average cycle time, so cycle time = WIP / throughput.

It holds whatever the arrival pattern or job sizes, which is why it is so useful. Let us check it with a simulation. A team of 3 people always has a full backlog. We allow at most `wip_limit` items to be in progress, and each person works on one item at a time (oldest first); every working day an item being worked on finishes with probability 0.5, so a job takes 2 days of work on average. Items beyond the first three wait in the queue.

```python
def simulate_flow(wip_limit, workers=3, p_done=0.5, ticks=20_000, seed=3):
    rng = random.Random(seed)
    in_progress, cycle_times, wip_total = [], [], 0                 # in_progress holds each item's start tick, oldest first
    for t in range(ticks):
        while len(in_progress) < wip_limit:                         # pull new work only while under the limit
            in_progress.append(t)
        wip_total += len(in_progress)
        still = []
        for i, start in enumerate(in_progress):
            if i < workers and rng.random() < p_done:               # the first `workers` items are being worked on
                cycle_times.append(t - start + 1)
            else:
                still.append(start)
        in_progress = still
    return wip_total / ticks, len(cycle_times) / ticks, statistics.fmean(cycle_times)

print("limit   WIP  throughput  cycle  WIP/throughput")
# limit   WIP  throughput  cycle  WIP/throughput
for limit in (1, 2, 3, 6, 12, 24):
    wip, throughput, cycle = simulate_flow(limit)
    print(f"{limit:>5} {wip:5.1f} {throughput:11.3f} {cycle:6.2f} {wip / throughput:15.2f}")
#     1   1.0       0.499   2.00            2.00
#     2   2.0       1.000   2.00            2.00
#     3   3.0       1.496   2.01            2.01
#     6   6.0       1.496   4.01            4.01
#    12  12.0       1.496   8.02            8.02
#    24  24.0       1.496  16.04           16.05
```

Read the table from the bottom up. The last two columns agree on every row, which is Little's law: measured cycle time equals WIP divided by throughput. Throughput stops growing at about 1.5 items per day once there are 3 items in progress (3 people, 2 days per item): from then on, **extra WIP only adds waiting**. Cutting the limit from 12 to 3 brings the average cycle time down from 8.02 to 2.01 days with the same throughput (1.496), so every item reaches the customer four times sooner. Going too far has a price: with a limit of 1 or 2, people sit idle and throughput falls to 0.499 and 1.000.

Real teams see a second benefit that this model leaves out: less context switching, so limiting WIP often *raises* throughput too. The practical rule: **stop starting, start finishing**.

## 7. Estimating: points, time and Monte Carlo forecasts

**Why individual estimates are skewed.** Section 2 showed it: estimates cluster around the typical case, but reality has a long upper tail, and people are optimistic about their own work. A single number hides that.

**Story points versus time.** Estimating in hours or days invites comparison with a calendar and gets confused with commitments. **Story points** are a relative size ("this story is about twice that one") on a rough scale such as 1, 2, 3, 5, 8, 13, which reflects that large items are less certain. Points are only meaningful for one team, so never compare teams. What matters is that the team's **historical output**, in points or in finished items, gives a forecasting rate. Many teams now skip points and simply count finished items, which works well when items are sliced to similar size.

**Forecasting from history.** A team finished these numbers of items in its last 12 sprints. A naive forecast divides the backlog by the average. A **Monte Carlo forecast** replays history thousands of times:

1. Start a simulated project with the remaining backlog (40 items) and sprint count 0.
2. Add one sprint. Draw a random sprint from the history (with replacement) and subtract its throughput.
3. Repeat step 2 until nothing is left. The sprint count is one simulated outcome.
4. Do this 10,000 times, sort the outcomes, and read off percentiles. The 80th percentile is "80 percent of simulated futures finished by this sprint".

```python
history = [4, 7, 3, 6, 5, 8, 2, 6, 5, 4, 7, 3]                      # items finished in each of the last 12 sprints
backlog = 40

def forecast(history, backlog, runs=10_000, added=0, seed=1, cap=200):
    rng = random.Random(seed)
    results = []
    for _ in range(runs):
        remaining, sprints = backlog, 0
        while sprints < cap:
            sprints += 1
            remaining -= rng.choice(history)                        # one sprint, drawn from the real past
            if remaining <= 0:
                break
            remaining += added                                      # new scope arriving each sprint (0 by default)
        results.append(sprints)
    return sorted(results)

def percentile(sorted_values, p):
    return sorted_values[math.ceil(p / 100 * len(sorted_values)) - 1]

average = statistics.fmean(history)
print(average, math.ceil(backlog / average))                        # naive: average throughput, and sprints needed
# 5.0 8
runs = forecast(history, backlog)
print({p: percentile(runs, p) for p in (50, 80, 95)})
# {50: 8, 80: 9, 95: 10}
print(f"{sum(r <= 8 for r in runs) / len(runs):.0%} of simulated futures finish by sprint 8")
# 53% of simulated futures finish by sprint 8
```

The naive answer is 8 sprints (40 items / 5 per sprint). But the Monte Carlo forecast says the median outcome is also 8, only 53% of simulated futures finish by sprint 8, and you can be **80 percent confident by sprint 9** and 95 percent confident by sprint 10. The naive number is really a 50/50 bet, which is not what a stakeholder hears when you say "8 sprints". Notice that the real answer is a *distribution*, and you choose the confidence level to match the risk you can tolerate.

The method has assumptions: the future resembles the past (same team, same kind of work), sprints are independent, and 12 sprints is enough to represent the variation. Re-run it every sprint as the backlog shrinks.

## 8. Three-point estimates and why summing optimistic numbers fails

A **three-point (PERT) estimate** asks for an optimistic (O), most likely (M) and pessimistic (P) duration, and uses mean `(O + 4M + P) / 6` and standard deviation `(P - O) / 6` (the formulas in [engineering practice](../../00-career-path/engineering-practice.md)). The common mistake is to add up the optimistic or the most-likely numbers. Let us test that with eight tasks, drawing each task's duration from a skewed distribution (a Beta shape scaled between O and P, which is the distribution PERT assumes) and adding them up 10,000 times:

```python
def pert_sample(rng, o, m, p):
    a = 1 + 4 * (m - o) / (p - o)
    b = 1 + 4 * (p - m) / (p - o)
    return o + (p - o) * rng.betavariate(a, b)

tasks = [(1, 2, 8), (1, 3, 9), (2, 4, 10), (1, 2, 6), (2, 3, 12), (1, 1, 5), (2, 5, 14), (1, 2, 7)]   # (O, M, P) in days
optimistic = sum(t[0] for t in tasks)
likely = sum(t[1] for t in tasks)
pert_mean = sum((o + 4 * m + p) / 6 for o, m, p in tasks)
pert_sd = math.sqrt(sum(((p - o) / 6) ** 2 for o, m, p in tasks))   # independent tasks: variances add
print(optimistic, likely, round(pert_mean, 1), round(pert_sd, 1))
# 11 22 28.3 3.7

rng = random.Random(11)
totals = sorted(sum(pert_sample(rng, *t) for t in tasks) for _ in range(10_000))
print(f"simulated mean {statistics.fmean(totals):.1f} days")
# simulated mean 28.3 days
for label, plan in (("sum of optimistic", optimistic), ("sum of most likely", likely), ("sum of PERT means", pert_mean)):
    print(f"{label:<19} {plan:>5.1f} days: finished by then in {sum(t <= plan for t in totals) / len(totals):.1%} of runs")
# sum of optimistic    11.0 days: finished by then in 0.0% of runs
# sum of most likely   22.0 days: finished by then in 4.2% of runs
# sum of PERT means    28.3 days: finished by then in 51.7% of runs
print(round(percentile(totals, 80), 1), round(percentile(totals, 95), 1))
# 31.5 34.7
print(round(pert_mean + 0.84 * pert_sd, 1), round(pert_mean + 1.645 * pert_sd, 1))
# 31.5 34.5
```

The sum of the optimistic numbers (11 days) was never enough, and the sum of the most-likely numbers (22 days) was enough in only 4.2% of runs. Why? Each most-likely value is the single *mode*, but the pessimistic side is long, so the **mean** of every task sits above its mode, and the project total is the sum of the means (28.3 days). Adding the PERT means gives roughly a coin flip (51.7%): honest as an average, but still a 50 percent plan. For 80 percent confidence plan for about 31.5 days, and for 95 percent about 34.7. The last line shows that the quick normal approximation (mean plus 0.84 standard deviations, or plus 1.645) gives nearly the same answers (31.5 and 34.5), which is why the shortcut in the career-path lesson is useful. Note that the spread of the total (3.7 days) is smaller, in relative terms, than that of a single task: independent errors partly cancel. But **dependent** tasks (the same unclear requirement, the same overloaded reviewer) do not cancel, so do not trust the formula blindly.

## 9. Prioritisation: cost of delay and WSJF

If you can only do one thing at a time, the order matters. The **cost of delay** (CoD) is what it costs per week to *not* have an item yet (lost sales, ongoing bugs, penalties). **WSJF** (weighted shortest job first) orders items by `cost of delay / duration`: do first what hurts most to wait for and is quickest to finish. It is the scheduling idea known as the weighted-shortest-processing-time rule, which minimises total weighted waiting for a single worker. (In the SAFe framework WSJF is usually computed from a sum of business value, time criticality and risk reduction, divided by job size; the principle is the same.) Compare it with plain first-come, first-served on a small backlog, and check it against every possible order:

```python
from itertools import permutations

items = [("Rewrite settings page", 2, 5), ("Fix checkout bug", 20, 1), ("New dashboard", 8, 6),
         ("Security patch", 30, 2), ("Dark mode", 1, 3), ("Export to CSV", 6, 2)]    # (name, cost of delay per week, weeks of work)

def total_delay_cost(order):
    finish = total = 0
    for name, cod, weeks in order:
        finish += weeks                                             # the week this item is delivered
        total += cod * finish                                       # it cost `cod` for every week we waited
    return total

def wsjf_order(items):
    return sorted(items, key=lambda i: i[1] / i[2], reverse=True)

best = min(permutations(items), key=total_delay_cost)               # try all 720 orders
print(total_delay_cost(items), total_delay_cost(wsjf_order(items)), total_delay_cost(best))
# 777 279 279
print([i[0] for i in wsjf_order(items)])
# ['Fix checkout bug', 'Security patch', 'Export to CSV', 'New dashboard', 'Rewrite settings page', 'Dark mode']
```

First-come order costs 777 units of delay, WSJF costs 279 (about 2.8 times less), and the brute-force best of all 720 orders is also 279: for this problem WSJF is optimal, not just good. The big, valuable "New dashboard" is not first; the one-week bug fix and the two-week security patch are. The weak point is the input: cost of delay is a *guess*, so use rough values (1, 2, 3, 5, 8) and re-rank when you learn more.

## 10. Technical debt as a loan

Taking a shortcut is like borrowing. You get something now (speed), you owe the **principal** (the proper work you skipped) and you pay **interest** every sprint (slower changes, more bugs, more workarounds) until you repay. Let us model a team with 20 points of capacity per sprint:

- **Clean** sprint: doing the work properly delivers 16 points, and adds no debt.
- **Shortcut** sprint: delivers 20 points, but adds 4 points of debt (the cleanup that was skipped).
- **Repay** sprint: spend up to 8 points of capacity removing debt, and deliver what is left of the clean 16.
- **Interest:** every sprint, 10% of the outstanding debt is lost from delivery.

```python
def simulate_debt(policy, sprints=40, rate=0.1):
    debt = cumulative = 0.0
    totals = []
    for t in range(1, sprints + 1):
        mode = policy(t, debt)
        if mode == "repay" and debt <= 0:
            mode = "clean"
        interest = rate * debt
        if mode == "shortcut":
            raw = 20
            debt += 4
        elif mode == "clean":
            raw = 16
        else:                                                       # repay: part of the capacity pays down debt
            paid = min(8, debt)
            raw = 16 - paid
            debt -= paid
        cumulative += max(0, raw - interest)
        totals.append(cumulative)
    return totals

def always_clean(t, debt): return "clean"
def always_shortcut(t, debt): return "shortcut"
def shortcut_then_repay(k):
    def policy(t, debt):
        if t <= k:
            return "shortcut"
        return "repay" if debt > 0 else "clean"
    return policy

policies = {"always clean": always_clean, "always shortcut": always_shortcut,
            "3 shortcuts, repay": shortcut_then_repay(3), "8 shortcuts, repay": shortcut_then_repay(8)}
print(f"{'cumulative points at':<22}" + "".join(f"{'sprint ' + str(s):>10}" for s in (1, 5, 10, 20, 40)))
# cumulative points at    sprint 1  sprint 5 sprint 10 sprint 20 sprint 40
for name, policy in policies.items():
    totals = simulate_debt(policy)
    print(f"{name:<22}" + "".join(f"{totals[s - 1]:>10.1f}" for s in (1, 5, 10, 20, 40)))
# always clean                16.0      80.0     160.0     320.0     640.0
# always shortcut             20.0      96.0     182.0     324.0     488.0
# 3 shortcuts, repay          20.0      77.2     157.2     317.2     637.2
# 8 shortcuts, repay          20.0      96.0     159.2     300.8     620.8

def first_sprint_behind(rate):
    clean, shortcut = simulate_debt(always_clean, 100, rate), simulate_debt(always_shortcut, 100, rate)
    return next(i + 1 for i in range(100) if shortcut[i] < clean[i])

for rate in (0.05, 0.1, 0.2):
    print(f"interest {rate:.0%} per sprint: the shortcut team falls behind the clean team in sprint {first_sprint_behind(rate)}")
# interest 5% per sprint: the shortcut team falls behind the clean team in sprint 42
# interest 10% per sprint: the shortcut team falls behind the clean team in sprint 22
# interest 20% per sprint: the shortcut team falls behind the clean team in sprint 12
```

Three lessons are visible. First, the shortcut is **real and fast**: after sprint 1 the shortcut team has 20 points against 16, and it is still ahead at sprint 10 (182.0 against 160.0). Second, interest compounds into a **crossover**: with 10% interest the shortcut team's cumulative output falls behind the clean team in sprint 22, and by sprint 40 it has delivered 488 points against 640. Doubling the interest rate moves the crossover to sprint 12; halving it pushes it to sprint 42. The *interest rate* (how painful the shortcut is to live with) matters more than the shortcut itself. Third, **paying down is a loan repayment, not a refund**: both repay teams end below the clean team (637.2 and 620.8 against 640), but the earlier they repay, the less interest they lose. Shortcuts are rational only when delivering sooner is worth more than the interest, for example to hit a launch window or to test a risky idea quickly. The cure for reckless debt is to keep a visible list with the cost of each item and repay the debt that sits in code you change often (see [engineering practice](../../00-career-path/engineering-practice.md)).

## 11. Delivery metrics: the DORA four

The **DORA** research programme (DevOps Research and Assessment, now part of Google Cloud) studied thousands of teams and found that four measures describe delivery performance, two for speed and two for stability. Newer DORA reports have adjusted the names and added measures, so check the current definitions before copying thresholds into a dashboard.

| Metric | Question it answers | Kind |
|--------|---------------------|------|
| **Deployment frequency** | how often do we release to production? | speed |
| **Lead time for changes** | how long from commit to running in production? | speed |
| **Change failure rate** | what fraction of deployments cause a failure that needs a fix or rollback? | stability |
| **Time to restore service** | how long to recover when a deployment fails? | stability |

All four are easy to compute from a list of deployment records:

```python
from datetime import datetime

def at(day, hour):
    return datetime(2026, 3, day, hour)

deployments = [
    {"commit": at(2, 9), "deployed": at(2, 15), "failed": False},
    {"commit": at(3, 10), "deployed": at(4, 11), "failed": False},
    {"commit": at(5, 14), "deployed": at(6, 9), "failed": True, "restored": at(6, 10)},
    {"commit": at(9, 9), "deployed": at(9, 16), "failed": False},
    {"commit": at(11, 11), "deployed": at(12, 10), "failed": False},
    {"commit": at(12, 13), "deployed": at(13, 12), "failed": False},
    {"commit": at(16, 10), "deployed": at(17, 15), "failed": True, "restored": at(17, 19)},
    {"commit": at(18, 9), "deployed": at(18, 14), "failed": False},
    {"commit": at(23, 9), "deployed": at(24, 11), "failed": False},
    {"commit": at(25, 10), "deployed": at(26, 10), "failed": False},
]                                                                   # four weeks of deployments

def hours(delta):
    return delta.total_seconds() / 3600

weeks = 4
print(f"deployment frequency: {len(deployments) / weeks} per week")
# deployment frequency: 2.5 per week
print(f"median lead time: {statistics.median(hours(d['deployed'] - d['commit']) for d in deployments)} hours")
# median lead time: 23.0 hours
print(f"change failure rate: {sum(d['failed'] for d in deployments) / len(deployments):.0%}")
# change failure rate: 20%
print(f"median time to restore: {statistics.median(hours(d['restored'] - d['deployed']) for d in deployments if d['failed'])} hours")
# median time to restore: 2.5 hours
```

The point of the four together is that **speed and stability are not a trade-off**: strong teams deploy often *and* break less, because small changes are easier to test and to undo. Use them to see trends for your own team, not to rank teams against each other (see Goodhart's law in the next section).

## 12. Where this shows up in real teams, and how it goes wrong

In real teams, backlog tools (Jira, Linear, GitHub Projects and similar) record the data used above: start and finish dates give cycle time and throughput, board columns give WIP, and deployment pipelines give the DORA numbers. The numbers inform decisions only if the team trusts them, and the typical failures are human:

- **Scope creep:** the backlog grows while you work. The forecast function takes an `added` argument; try new items arriving every sprint.
- **Gold plating:** adding polish nobody asked for. It spends capacity that cost-of-delay ordering would have used elsewhere.
- **Estimates treated as commitments:** an 80 percent forecast becomes a promise, then pressure, then shortcuts, which is technical debt again.
- **Velocity as a performance target:** **Goodhart's law** says that when a measure becomes a target, it stops being a good measure. If managers reward points per sprint, teams inflate points. A tiny demonstration: the real output is the same in both runs, only the incentive differs.

```python
for added in (0, 1, 2):
    print(f"{added} new item(s) per sprint: 80 percent confident by sprint {percentile(forecast(history, backlog, added=added), 80)}")
# 0 new item(s) per sprint: 80 percent confident by sprint 9
# 1 new item(s) per sprint: 80 percent confident by sprint 11
# 2 new item(s) per sprint: 80 percent confident by sprint 15

def goodhart(target, sprints=12, seed=5):
    rng = random.Random(seed)
    inflation = 1.0
    rows = []
    for _ in range(sprints):
        done = 5 + rng.choice([-1, 0, 0, 1])                        # items genuinely finished this sprint
        if target:
            inflation *= 1.08                                       # points quietly inflate 8% per sprint
        rows.append((done, round(done * 3 * inflation)))            # honest size: 3 points per item
    return rows

honest, targeted = goodhart(False), goodhart(True)
for s in (0, 3, 7, 11):
    print(f"sprint {s + 1:>2}: items done {honest[s][0]} | points without a target {honest[s][1]:>2} | points when velocity is the target {targeted[s][1]:>2}")
# sprint  1: items done 5 | points without a target 15 | points when velocity is the target 16
# sprint  4: items done 6 | points without a target 18 | points when velocity is the target 24
# sprint  8: items done 4 | points without a target 12 | points when velocity is the target 22
# sprint 12: items done 6 | points without a target 18 | points when velocity is the target 45
```

The forecast moves from sprint 9 to 11 with one extra item per sprint and to 15 with two: scope growth hurts far more than most people expect, and you can only see it if you track it. In the second experiment the team finishes the same number of items each sprint, yet reported velocity climbs from 16 to 45 points when velocity becomes the target. Reported velocity is now a measure of the incentive, not of the work. Measure **outcomes** (customer value, cycle time, failure rate) and use velocity only for the team's own planning.

## 13. Common mistakes

- Quoting one number, or a most-likely number added up, as "the date".
- Averaging throughput into a single date and calling it 100 percent safe: it is about a coin flip.
- Starting many things at once: WIP rises, cycle time rises, and nothing is finished.
- Writing vague requirements ("fast", "easy") and non-functional requirements last.
- Treating a user story as a full specification instead of a start for a conversation.
- Accepting stories without a definition of done, so "done" differs per person.
- Measuring people with velocity, lines of code, or deployment counts (Goodhart's law).
- Taking on debt with no list, no owner and no repayment plan; or refusing all shortcuts, even when speed is worth the interest.
- Drawing UML for everything up front, and never updating it.
- Prioritising by who asks loudest instead of cost of delay.

## 14. Two real-world examples

**Example 1: The date that was only a coin flip.** A team told its stakeholders that a 40-item release would take 8 sprints because it averaged 5 items per sprint. Stakeholders heard "8", planned a launch event, and the team missed it by two sprints. On the next release the team ran a Monte Carlo forecast from its sprint history and presented a table: 50% by sprint 8, 80% by sprint 9, 95% by sprint 10. The stakeholders chose the 80% date for the public announcement and asked which items could be cut to bring the 50% date forward. The conversation moved from defending a number to managing risk.

**Example 2: The shortcut before the demo.** A small product team skipped input validation and tests to have a feature ready for a customer demo. It worked, and the deal progressed. Over the next quarter every change near that code needed manual checks, and two bugs reached customers. The team started a debt list with a rough cost for each item ("every change here costs half a day of manual testing"), ordered it with the same cost-of-delay thinking as features, and reserved a fixed slice of each sprint to repay the most expensive items first. The shortcut had been a reasonable loan, and the repayment was planned instead of avoided.

## 15. Practice

1. A board has 30 items in progress and the team finishes 5 items per week. What is the average cycle time? What would it be with a WIP limit of 10, if throughput stayed at 5 per week?
2. Write a Given / When / Then scenario for "a coupon `SAVE10` takes 10 percent off an order, and cannot be used twice on the same order", and run it with the `Scenario` class.
3. Forecast a backlog of 25 items from the history `[5, 5, 5]`. What do the 50th, 80th and 95th percentiles say, and why is the answer suspicious?
4. A new item arrives: `("Legal notice", 50, 1)`, with cost of delay 50 per week and one week of work. Add it to the backlog and find the new WSJF order and total delay cost.
5. In the debt model, find the highest interest rate (in steps of 0.01 up to 0.2) for which "always shortcut" still beats "always clean" after 40 sprints.
6. Using the deployment records, count deployments per ISO week and find which week had the most.

<details>
<summary>Solutions</summary>

1. By Little's law, cycle time = WIP / throughput.
   ```python
   print(30 / 5, 10 / 5)
   # 6.0 2.0
   ```
   Six weeks, then two weeks: the team finishes work at the same rate, but each item is delivered three times sooner.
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
3. ```python
   short = forecast([5, 5, 5], 25)
   print({p: percentile(short, p) for p in (50, 80, 95)})
   # {50: 5, 80: 5, 95: 5}
   ```
   Every percentile is 5 sprints, because the history has no variation, so the simulation can only repeat it. The forecast claims certainty that three data points cannot justify. Use more history, or widen the range by judgement.
4. ```python
   items2 = items + [("Legal notice", 50, 1)]
   order = wsjf_order(items2)
   print([i[0] for i in order])
   # ['Legal notice', 'Fix checkout bug', 'Security patch', 'Export to CSV', 'New dashboard', 'Rewrite settings page', 'Dark mode']
   print(total_delay_cost(items2), total_delay_cost(order))
   # 1777 396
   ```
   The legal notice has the highest ratio (50 per week of work), so it goes first, and everything else moves back by one week. With the new item added last (first-come order) the total delay cost is 1777; under WSJF it is 396.
5. ```python
   winning = [r / 100 for r in range(1, 21)
              if simulate_debt(always_shortcut, 40, r / 100)[-1] >= simulate_debt(always_clean, 40, r / 100)[-1]]
   print(max(winning))
   # 0.05
   ```
   Up to about 5% interest per sprint the shortcut still wins over 40 sprints (the exact break-even is 2/39 per sprint, about 5.1%). Above that, the interest outweighs the head start. The result depends entirely on the model's assumptions, but it shows why the *interest rate* is the number to estimate.
6. ```python
   from collections import Counter
   per_week = Counter(d["deployed"].isocalendar().week for d in deployments)
   print(sorted(per_week.items()))
   # [(10, 3), (11, 3), (12, 2), (13, 2)]
   ```
   Week 10 and week 11 each had three deployments, and weeks 12 and 13 had two each. Weekly counts show whether delivery is steady or bunched.

</details>

## 16. Check yourself

1. What is the cone of uncertainty and what does it say about early estimates?
2. Why do single-number estimates of individual tasks tend to be too low?
3. What is the difference between a functional and a non-functional requirement? Give one example each.
4. Why write acceptance criteria as Given / When / Then examples, ideally as automated tests?
5. State Little's law and explain why limiting WIP shortens cycle time without changing throughput.
6. Why is "40 items divided by 5 items per sprint is 8 sprints" only about a 50 percent forecast, and how does a Monte Carlo forecast improve on it?
7. Why does adding up the most-likely numbers of many tasks give a date that is usually missed?
8. What does the technical-debt model teach about when a shortcut is worth taking, and what is Goodhart's law?

<details>
<summary>Answers</summary>

1. The plausible range of the final effort is very wide at the start and narrows as decisions are made and work is done; so an early estimate must be a wide range, and a single number from that stage is not trustworthy.
2. Durations are right-skewed (they cannot drop below zero but can run very long), people estimate the smooth path, and the mean is above the typical case, so a "typical" estimate is met only about half the time.
3. A functional requirement says what the system does (a customer can pay by card); a non-functional requirement says how well (checkout responds in under 300 ms for 95 percent of requests).
4. Concrete examples remove ambiguity, double as tests, and fail loudly when the code or the understanding is wrong; automating them in CI keeps the requirement true over time.
5. Average WIP = throughput x average cycle time (cycle time = WIP / throughput). Once the team's capacity is saturated, extra items only wait in a queue, so throughput stays the same while cycle time grows with WIP; lowering WIP removes the waiting.
6. The average only describes the middle: about half of the real futures take longer. Monte Carlo replays the real variation in history thousands of times and gives percentiles, so you can state "80 percent confident by sprint N" and choose a confidence level.
7. Each task's mean is above its most likely value because the pessimistic tail is longer, so the sum of the modes is below the sum of the means, and the total is met in only a small share of runs (4.2 percent in the simulation).
8. A shortcut buys speed now and charges interest later, so it is worth it only when delivering earlier is worth more than the accumulated interest (for example a launch window), and it should come with a repayment plan. Goodhart's law: when a measure becomes a target, people optimise the measure, and it stops measuring what you cared about.

</details>

[Back to Object-Oriented Design](../README.md)
