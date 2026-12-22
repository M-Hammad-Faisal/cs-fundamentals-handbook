# Estimation, Prioritisation and Technical Debt

Nobody can know exactly how long software will take, and nobody has time to build everything. This topic is about forecasting honestly under uncertainty, choosing what to do first, and managing the shortcuts that buy speed today at the price of speed tomorrow.

## Detailed lessons

- [Estimating and forecasting](01-estimating-and-forecasting.md): cone of uncertainty, planning fallacy and skew, story points vs time, Monte Carlo forecasts from throughput, three-point (PERT) estimates, scope creep, backtesting calibration
- [Prioritisation and technical debt](02-prioritisation-and-technical-debt.md): cost of delay and WSJF with a brute-force check, dependencies, MoSCoW and RICE, technical debt as interest, a debt register, talking to stakeholders

The rest of this page is the concept overview and quick reference.

## 1. The concept in one picture

Three linked questions drive the topic:

```text
  How long will it take?   ->  forecast a RANGE with a confidence level
  What should go first?    ->  order by value per unit of work (cost of delay / duration)
  What do we owe?          ->  track shortcuts as debt with a principal and an interest rate
```

Analogy: running a small removals company. You quote customers a window ("between 4 and 6 hours, 90 percent sure"), you decide which jobs to take first when a day is full, and you note down the truck you did not service, because it will cost you on the road later.

## 2. Estimates are ranges, and ranges are skewed

An estimate made early is a guess with a wide error bar (the **cone of uncertainty**: the plausible range narrows as you learn). People also estimate the smooth path and forget interruptions (the **planning fallacy**). A task cannot take less than nothing but can take very long, so durations have a long right tail, and the average sits above the typical case.

You can see this without any randomness. Suppose a task takes 1, 2 or 6 days with equal chance. The "typical" (median) duration is 2 days. Plan three such tasks as 3 x 2 = 6 days and check every possible outcome:

```python
from itertools import product

durations = [1, 2, 6]
outcomes = [sum(combo) for combo in product(durations, repeat=3)]    # all 27 equally likely combinations
plan = 3 * 2
print(len(outcomes), "outcomes; mean per task", sum(durations) / 3, "; plan", plan)  # 27 outcomes; mean per task 3.0 ; plan 6
print(f"finished within {plan} days: {sum(o <= plan for o in outcomes)} of {len(outcomes)}")  # finished within 6 days: 8 of 27
print("worst case:", max(outcomes), "| to be sure of 80% plan for", sorted(outcomes)[int(0.8 * len(outcomes)) - 1])  # worst case: 18 | to be sure of 80% plan for 13
```

The plan built from typical values is met in only a minority of outcomes. A single number hides this; a range with a confidence level ("done by day 9 with about 80 percent confidence") does not.

**Story points** are a relative size ("about twice that story"), meaningful inside one team only. What forecasts are built on is the team's own **history**: how many points or items it finishes per sprint.

## 3. Forecasting from history: Monte Carlo

Dividing the backlog by the average speed gives a middle-of-the-road answer: about half of the real futures take longer. A **Monte Carlo forecast** replays the team's actual sprint results at random, many times, until the backlog is empty, and reads percentiles from the results.

```python
import random

history = [4, 7, 3, 6, 5, 8, 2, 6, 5, 4, 7, 3]                      # items finished in the last 12 sprints
backlog = 40
rng = random.Random(1)
outcomes = []
for _ in range(5000):
    remaining, sprints = backlog, 0
    while remaining > 0:
        remaining -= history[int(rng.random() * len(history))]      # draw a past sprint at random
        sprints += 1
    outcomes.append(sprints)
outcomes.sort()
print("naive:", backlog / (sum(history) / len(history)), "sprints")  # naive: 8.0 sprints
print({p: outcomes[int(p / 100 * len(outcomes)) - 1] for p in (50, 80, 95)})  # {50: 8, 80: 9, 95: 10}
```

The naive answer (8.0) is the 50 percent line. The 80 and 95 percent answers are later, and you choose the one that matches how costly lateness is. The method assumes the future resembles the past, so a stale or tiny history gives false confidence. **Three-point (PERT)** estimates apply the same idea to individual tasks: ask for optimistic, most likely and pessimistic values, use `(O + 4M + P) / 6` as the mean, and never add up the optimistic numbers. **Scope creep** matters because new items arriving each sprint cut the *net* progress, so even one extra item per sprint moves the date a long way.

## 4. Prioritisation: cost of delay and value per effort

If you can only do one thing at a time, order matters. The **cost of delay** is what it costs per week not to have an item. **WSJF** (weighted shortest job first) sorts items by `cost of delay / duration`: do first what hurts most to wait for and is quickest to finish. It minimises total waiting cost for a single worker (swapping any adjacent pair that breaks the ordering makes things worse).

```python
items = [("Rewrite settings page", 2, 5), ("Fix checkout bug", 20, 1), ("New dashboard", 8, 6), ("Security patch", 30, 2)]

def waiting_cost(order):
    finish = total = 0
    for _, cod, weeks in order:
        finish += weeks
        total += cod * finish
    return total

wsjf = sorted(items, key=lambda i: i[1] / i[2], reverse=True)
print("as requested:", waiting_cost(items), "| by WSJF:", waiting_cost(wsjf))  # as requested: 646 | by WSJF: 210
print([name for name, _, _ in wsjf])  # ['Fix checkout bug', 'Security patch', 'New dashboard', 'Rewrite settings page']
```

Lighter alternatives exist. **MoSCoW** sorts items into Must, Should, Could and Won't for a fixed deadline (and only works if the Musts are capped). **RICE** scores `Reach x Impact x Confidence / Effort`, where confidence discounts guesses. All of them are conversation starters, because the inputs are estimates. Be careful with **dependencies**: an item with a low ratio may unlock a valuable one, so price the chain, not the item.

## 5. Technical debt: a loan with interest

Taking a shortcut is borrowing. You gain speed now, you owe the skipped work (the **principal**) and you pay **interest** every sprint as slower changes and more bugs, until you repay.

| Term | In code terms |
|------|----------------|
| Principal | the days of work needed to do it properly |
| Interest | extra days lost each sprint while it remains (workarounds, manual checks, bugs) |
| Payback | principal / interest: sprints until the fix has paid for itself |
| Bankruptcy | so much debt that most capacity goes on interest |

```python
capacity = 20.0
debt = 0.0
for sprint in range(1, 9):
    debt += 4                                                       # each sprint we take a shortcut that adds 4 points of debt
    interest = 0.1 * debt                                           # 10% of the debt is lost from delivery every sprint
    print(f"sprint {sprint}: debt {debt:>4.1f}, interest {interest:>3.1f}, capacity left {capacity - interest:>4.1f}")
# sprint 1: debt  4.0, interest 0.4, capacity left 19.6
# sprint 2: debt  8.0, interest 0.8, capacity left 19.2
# sprint 3: debt 12.0, interest 1.2, capacity left 18.8
# sprint 4: debt 16.0, interest 1.6, capacity left 18.4
# sprint 5: debt 20.0, interest 2.0, capacity left 18.0
# sprint 6: debt 24.0, interest 2.4, capacity left 17.6
# sprint 7: debt 28.0, interest 2.8, capacity left 17.2
# sprint 8: debt 32.0, interest 3.2, capacity left 16.8
```

The interest grows linearly with the debt, so total lost capacity grows faster and faster: the shortcut team starts ahead and falls behind at a crossover that depends on the interest rate. A shortcut is a **rational loan** when the code will not live long (a prototype, a launch window) and a bad one on a core module. The practical tool is a **debt register**: a list with owners, a principal and an interest estimate per item, repaid in order of lowest payback, with a steady budget per sprint instead of an occasional "cleanup sprint".

## 6. Talking to stakeholders

Say what it costs, not that it is "messy": "every change here costs half a day of manual testing; fixing it takes 3 days and pays for itself in 6 sprints." Attach numbers, show the alternatives, and agree a standing budget. The same habit applies to estimates: state the confidence level and the assumptions, and update them when facts change.

## 7. Where this appears in real systems

- **Backlog tools** hold start and finish dates that give throughput for forecasts.
- **Roadmaps** with confidence bands, "now / next / later" columns and cost-of-delay tags.
- **Code quality tooling**: linters, dependency update bots and coverage reports lower the interest of many small debts.
- **Architecture decision records and debt registers** document shortcuts deliberately taken.
- **Incident reviews**: recurring causes show where unpaid debt is charging interest.

## 8. Common mistakes

- Quoting one number as "the date" and treating it as a promise.
- Adding up optimistic or most-likely estimates.
- Comparing story points between teams, or using velocity as a target.
- Forecasting from three data points or from a different team's history.
- Letting everything become a "Must".
- Prioritising by who asks loudest instead of by cost of delay.
- Hiding debt, or using "tech debt" for any code you dislike.
- Running only "cleanup sprints" that are cancelled whenever a deadline is near.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is the cone of uncertainty? | The plausible range of the final effort is widest at the start and narrows as you decide and build, so early estimates must be wide. |
| Why are single estimates usually too low? | Durations are right-skewed and people picture the smooth path (planning fallacy); a "typical" estimate is met about half the time. |
| Story points vs time? | Points are a relative size, valid within one team; forecasts use the team's own throughput history. |
| How does a Monte Carlo forecast work? | Replay randomly drawn past sprints until the backlog is empty, repeat thousands of times, read percentiles. |
| Why is backlog / average speed only a 50% date? | The average describes the middle, so about half of real futures take longer. |
| PERT mean and standard deviation? | Mean (O + 4M + P) / 6; standard deviation (P - O) / 6; never add up the optimistic or most-likely values. |
| What is WSJF? | Order by cost of delay divided by duration; optimal for one worker with independent items. |
| MoSCoW vs RICE? | MoSCoW buckets items for a fixed deadline; RICE scores reach x impact x confidence / effort. |
| What are principal, interest and payback in technical debt? | Principal is the work skipped, interest the extra cost per sprint, payback is principal divided by interest. |
| When is a shortcut worth it? | When delivering sooner is worth more than the interest over the code's lifetime, and a repayment plan exists. |

Back to the [part overview](../README.md).
