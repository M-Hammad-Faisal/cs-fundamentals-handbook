# Prioritisation and Technical Debt

**Prerequisites:** [Engineering practice](../../00-career-path/engineering-practice.md) (the short section on technical debt) and [Estimating and forecasting](01-estimating-and-forecasting.md) (capacity per sprint). All code is standard-library Python and runs offline, and every simulation here is deterministic.

## 1. In plain words

A team never has time to do everything. Two questions decide whether the time it has is well spent:

1. **In what order should we do things?** (prioritisation)
2. **What do we owe the future because of shortcuts we already took?** (technical debt)

Think of a kitchen at lunch rush with one cook. The order in which tickets are cooked changes how long the customers wait in total, even though the cook works equally hard. Cook the quick, urgent ones first and the total waiting drops. Meanwhile, if the cook never cleans the grill ("we will do it after lunch"), every plate takes a little longer, and the longer the grill stays dirty the slower the whole kitchen gets. The dirty grill is **technical debt**: a loan whose interest is paid in slower work.

This lesson gives you:

- **cost of delay** and **WSJF** (weighted shortest job first), checked against every possible order,
- how dependencies bend the rule,
- **MoSCoW** and **RICE** as lightweight alternatives, each with a tiny scoring function,
- **technical debt** as a loan with a simulation: crossover, pay-down variants and "how long will this code live?",
- a **debt register** you can rank and a repayment plan you can simulate,
- how to **talk about debt with stakeholders** without jargon.

## 2. Cost of delay and WSJF

The **cost of delay** (CoD) is what it costs per week to *not* have an item yet: lost sales, ongoing bugs, penalties, a competitor's head start. **WSJF** orders items by `cost of delay / duration`: do first what hurts most to wait for and is quickest to finish. It is the scheduling idea known as the weighted-shortest-processing-time rule, which minimises total weighted waiting for a single worker. (In the SAFe framework WSJF is usually computed from a sum of business value, time criticality and risk reduction, divided by job size; the principle is the same.)

Why does it work? Take two neighbouring items. If item X (cost of delay `cx`, duration `tx`) goes first, item Y waits `tx` weeks and costs `cy * tx`. If Y goes first, X waits `ty` weeks and costs `cx * ty`. X first is better exactly when `cy * tx < cx * ty`, that is when `cx / tx > cy / ty`. Swapping any neighbouring pair that breaks this inequality improves the plan, so the best order is sorted by the ratio.

Compare it with plain first-come, first-served on a small backlog, and check it against every possible order:

```python
import math
import statistics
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
print(total_delay_cost(items), total_delay_cost(wsjf_order(items)), total_delay_cost(best))  # 777 279 279
print([i[0] for i in wsjf_order(items)])  # ['Fix checkout bug', 'Security patch', 'Export to CSV', 'New dashboard', 'Rewrite settings page', 'Dark mode']
```

First-come order costs 777 units of delay, WSJF costs 279 (about 2.8 times less), and the brute-force best of all 720 orders is also 279: for this problem WSJF is optimal, not just good. The big, valuable "New dashboard" is not first; the one-week bug fix and the two-week security patch are. The weak point is the input: cost of delay is a *guess*, so use rough values (1, 2, 3, 5, 8) and re-rank when you learn more.

Here is the same ranking as a table with the ratio visible, which is what you would show to a stakeholder:

```python
print(f"{'item':<24} {'CoD/wk':>6} {'weeks':>5} {'CoD/week of work':>17}")  # item                     CoD/wk weeks  CoD/week of work
for name, cod, weeks in wsjf_order(items):
    print(f"{name:<24} {cod:>6} {weeks:>5} {cod / weeks:>17.1f}")
# Fix checkout bug             20     1              20.0
# Security patch               30     2              15.0
# Export to CSV                 6     2               3.0
# New dashboard                 8     6               1.3
# Rewrite settings page         2     5               0.4
# Dark mode                     1     3               0.3
```

## 3. When dependencies bend the rule

WSJF assumes you may do the items in any order. Often you cannot: the dashboard needs the reporting API first. A purely greedy "pick the best available ratio" can then be wrong, because a low-ratio item may **unlock** a high-ratio one. Take three items, where B needs A:

```python
work = {"A": (1, 1), "B": (30, 3), "C": (4, 1)}                     # name: (cost of delay per week, weeks of work)
needs = {"B": {"A"}}                                                # B cannot start before A is done

def cost(order):
    return total_delay_cost([(n,) + work[n] for n in order])

def valid(order):
    return all(needs.get(n, set()) <= set(order[:i]) for i, n in enumerate(order))

def greedy():                                                       # always take the best ratio among the items that are available
    done, order = set(), []
    while len(order) < len(work):
        available = [n for n in work if n not in done and needs.get(n, set()) <= done]
        pick = max(available, key=lambda n: work[n][0] / work[n][1])
        order.append(pick)
        done.add(pick)
    return order

orders = [o for o in permutations(work) if valid(o)]
best_order = min(orders, key=cost)
print("greedy:", greedy(), cost(greedy()), "| best:", list(best_order), cost(best_order))  # greedy: ['C', 'A', 'B'] 156 | best: ['A', 'B', 'C'] 141
```

Greedy picks C first (ratio 4 against A's 1) and pays more, because the real prize, B (ratio 10), is only reachable through A. The fix is to price the **bundle**: A and B together have cost of delay 31 and duration 4, a ratio of 7.75, which beats C:

```python
bundle_ratio = (work["A"][0] + work["B"][0]) / (work["A"][1] + work["B"][1])
print(round(bundle_ratio, 2), "versus", work["C"][0] / work["C"][1])  # 7.75 versus 4.0
```

In practice: when an item blocks valuable work, estimate the value of the **chain**, not the item. This is also why "enabler" work (build the API, upgrade the framework) needs a story about what it unlocks, and why teams that only look at isolated ratios underfund it.

## 4. MoSCoW and RICE

WSJF needs numbers for cost of delay. Two lighter schemes are common.

**MoSCoW** sorts items into four buckets for a fixed time box:

| Bucket | Meaning | Test |
|--------|---------|------|
| **Must have** | without it the release is pointless or illegal | would we cancel the release without it? |
| **Should have** | important, but there is a workaround for now | painful to leave out, not fatal |
| **Could have** | nice to have, only if there is time | the first to go when the plan slips |
| **Won't have (this time)** | explicitly out of scope for now | written down, so nobody is surprised |

A commonly quoted rule of thumb is to plan the Musts at well under the whole capacity (often cited as about 60 percent), so slippage has somewhere to go. A tiny planner:

```python
backlog = [("login with email", "must", 8), ("password reset", "must", 5), ("export to CSV", "should", 5),
           ("dark mode", "could", 3), ("social login", "should", 8), ("in-app tips", "could", 4), ("audit log", "won't", 6)]

def moscow_plan(backlog, capacity):
    chosen, used = [], 0
    for bucket in ("must", "should", "could"):
        for name, b, size in backlog:
            if b == bucket and used + size <= capacity:
                chosen.append(name)
                used += size
    return chosen, used

musts = sum(size for _, b, size in backlog if b == "must")
print(musts, "points of musts;", moscow_plan(backlog, 22))  # 13 points of musts; (['login with email', 'password reset', 'export to CSV', 'dark mode'], 21)
```

**RICE** scores a feature by `Reach x Impact x Confidence / Effort`. Reach is how many users in a period; impact is a rough scale (for example 0.25 minimal, 0.5 low, 1 medium, 2 high, 3 massive); confidence is how sure you are of those guesses, between 0 and 1; effort is person-months. The division by effort is the same idea as WSJF's division by duration, and **confidence** is the honest part: a wild guess is penalised.

```python
def rice(reach, impact, confidence, effort):
    return reach * impact * confidence / effort

ideas = {"one-click checkout": (8000, 2, 0.8, 4), "redesigned settings": (3000, 1, 0.9, 2),
         "referral programme": (12000, 1, 0.5, 6), "dark mode": (5000, 0.5, 1.0, 1)}
scores = {name: rice(*args) for name, args in ideas.items()}
for name in sorted(scores, key=scores.get, reverse=True):
    print(f"{name:<22} {scores[name]:>8.0f}")
# one-click checkout         3200
# dark mode                  2500
# redesigned settings        1350
# referral programme         1000
```

Notice that "referral programme" reaches the most users but ranks last, because of low confidence and high effort. Treat all of these scores as a **conversation starter**: if the stakeholder disagrees with the ranking, ask which input they would change, and re-run it.

| Method | Needs | Strength | Weakness |
|--------|-------|----------|----------|
| WSJF | cost of delay, duration | optimal for one worker, time-sensitive work | cost of delay is a guess |
| MoSCoW | only judgement | quick, fits fixed deadlines | no ordering inside a bucket; everything drifts into "must" |
| RICE | reach, impact, confidence, effort | compares unlike features, penalises uncertainty | false precision from multiplying guesses |

## 5. Technical debt as a loan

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
print(f"{'cumulative points at':<22}" + "".join(f"{'sprint ' + str(s):>10}" for s in (1, 5, 10, 20, 40)))  # cumulative points at    sprint 1  sprint 5 sprint 10 sprint 20 sprint 40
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

Three lessons are visible. First, the shortcut is **real and fast**: after sprint 1 the shortcut team has 20 points against 16, and it is still ahead at sprint 10 (182.0 against 160.0). Second, interest compounds into a **crossover**: with 10% interest the shortcut team's cumulative output falls behind the clean team in sprint 22, and by sprint 40 it has delivered 488 points against 640. Doubling the interest rate moves the crossover to sprint 12; halving it pushes it to sprint 42. The *interest rate* (how painful the shortcut is to live with) matters more than the shortcut itself. Third, **paying down is a loan repayment, not a refund**: both repay teams end below the clean team (637.2 and 620.8 against 640), but the earlier they repay, the less interest they lose.

## 6. When is a shortcut worth it? It depends on how long the code lives

The model says shortcuts hurt over 40 sprints. But if the code only has to survive until a launch, or until an experiment is judged, the same shortcut wins. Ask: for a project that lasts `H` sprints, what is the best number of shortcut sprints before switching to repaying?

```python
print(f"{'horizon':>7} {'best shortcut sprints':>22} {'best total':>11} {'always clean':>13}")  # horizon  best shortcut sprints  best total  always clean
for horizon in (3, 6, 10, 15, 20, 30, 40):
    results = {k: simulate_debt(shortcut_then_repay(k), horizon)[-1] for k in range(horizon + 1)}
    k = max(results, key=results.get)
    print(f"{horizon:>7} {k:>22} {results[k]:>11.1f} {simulate_debt(always_clean, horizon)[-1]:>13.1f}")
#       3                      3        58.8          48.0
#       6                      6       114.0          96.0
#      10                     10       182.0         160.0
#      15                     15       258.0         240.0
#      20                     20       324.0         320.0
#      30                      0       480.0         480.0
#      40                      0       640.0         640.0
```

For horizons up to 20 sprints the best policy is to shortcut all the way: the debt never comes due in time, and the shortcut team ends ahead (324.0 against 320.0 at 20 sprints, though the lead is already thin). By 30 sprints the best number of shortcut sprints drops to zero, because the interest has overtaken the head start. So a shortcut is a **rational loan** when delivering sooner is worth more than the interest over the code's lifetime: a launch window, a throwaway prototype, an experiment to test an idea. It is a bad loan on a core module that will be touched for years. Most "temporary" code lives longer than anyone plans, so write down the expected lifetime when you take the shortcut.

## 7. A debt register you can rank

Debt that nobody can see gets repaid in the wrong order or not at all. A **debt register** is a short list where every item has a name, a **principal** (how long the proper fix takes), and an **interest** (how much extra time it costs the team each sprint while it stays). The ratio tells you which loans to repay first:

```python
register = [  # (name, principal in days, interest in days lost per sprint)
    ("flaky payment tests", 3, 2.0), ("hand-edited deployment script", 2, 1.5),
    ("no input validation on import", 6, 1.0), ("legacy report module", 20, 1.5),
    ("old logging library", 4, 0.25),
]
print(f"{'item':<32} {'principal':>9} {'interest':>8} {'payback (sprints)':>18}")  # item                             principal interest  payback (sprints)
for name, principal, interest in sorted(register, key=lambda r: r[1] / r[2]):
    print(f"{name:<32} {principal:>9} {interest:>8} {principal / interest:>18.1f}")
# hand-edited deployment script            2      1.5                1.3
# flaky payment tests                      3      2.0                1.5
# no input validation on import            6      1.0                6.0
# legacy report module                    20      1.5               13.3
# old logging library                      4     0.25               16.0
```

**Payback** (principal divided by interest per sprint) says how many sprints it takes for the repair to pay for itself. Items with a payback of a few sprints are better investments than most features. The "legacy report module" has a big principal and a moderate interest, so it waits, unless something changes (it is about to be extended, which would multiply its interest).

Now simulate a repayment plan. Suppose the team can spend 3 days per sprint on debt. Compare repaying in ranked order, repaying biggest-interest first, and doing nothing, over 12 sprints, counting the total days lost to interest:

```python
def days_lost(order_key, budget=3.0, sprints=12):
    todo = {name: [principal, interest] for name, principal, interest in register}      # remaining principal, current interest
    lost = 0.0
    queue = sorted(register, key=order_key) if order_key else []
    for _ in range(sprints):
        lost += sum(i for _, i in todo.values())                    # this sprint's interest
        left = budget if order_key else 0.0
        for name, _, _ in queue:
            if left <= 0 or todo[name][0] <= 0:
                continue
            spend = min(left, todo[name][0])
            todo[name][0] -= spend
            left -= spend
            if todo[name][0] <= 0:
                todo[name][1] = 0.0                                 # the loan is repaid: its interest stops
    return lost

print("no repayment:", days_lost(None))  # no repayment: 75.0
print("lowest payback first:", days_lost(lambda r: r[1] / r[2]))  # lowest payback first: 29.0
print("biggest interest first:", days_lost(lambda r: -r[2]))  # biggest interest first: 32.5
print("smallest principal first:", days_lost(lambda r: r[1]))  # smallest principal first: 29.25
```

Doing nothing costs the most (75 days lost to interest in 12 sprints, against 29 when repaying in payback order). Among the plans, ordering by payback (interest per day of repair) loses the fewest days (biggest-interest-first loses 32.5 and smallest-principal-first 29.25), which is the same logic as WSJF applied to debt: the interest is the cost of delay and the principal is the duration. The ranking is not the only thing that matters (a fix that also unblocks a feature can jump the queue), but it gives a defensible starting order.

## 8. Talking about debt with stakeholders

"We need to refactor" is a sentence that managers hear as "we want to play with code". Translate the register into the language of time and risk. Each item should say **what it costs now, what it will cost if left, what the fix costs, and what you get back**:

| Instead of | Say |
|------------|-----|
| "The code is messy." | "Every change to the import module costs about half a day of manual checking." |
| "We need a refactoring sprint." | "I propose spending 3 days of each sprint on three items that pay for themselves within 2 to 4 sprints." |
| "This is tech debt." | "This shortcut got us the demo date. It will cost us 1 day per sprint until we fix it, which takes 6 days." |
| "Quality is slipping." | "Two customer-facing bugs this quarter came from the same module." |

A small helper that turns a register entry into such a sentence keeps the numbers honest:

```python
def explain(name, principal, interest):
    payback = principal / interest
    return (f"{name}: costs the team {interest:g} day(s) every sprint; fixing it takes {principal:g} day(s) "
            f"and pays for itself in about {payback:.0f} sprint(s).")

for entry in register[:3]:
    print(explain(*entry))
# flaky payment tests: costs the team 2 day(s) every sprint; fixing it takes 3 day(s) and pays for itself in about 2 sprint(s).
# hand-edited deployment script: costs the team 1.5 day(s) every sprint; fixing it takes 2 day(s) and pays for itself in about 1 sprint(s).
# no input validation on import: costs the team 1 day(s) every sprint; fixing it takes 6 day(s) and pays for itself in about 6 sprint(s).
```

Three habits help. **Make it visible**: debt in a list with owners, not in people's heads. **Attach money or time**: a number, even a rough one, beats an adjective. **Agree a standing budget** (for example a fixed share of every sprint) instead of negotiating a "cleanup sprint" that never gets approved. And when you take new debt on purpose, say so, with its expected lifetime and its payback plan.

## 9. What changes in real systems

- **Where debt hides.** In tickets labelled "tech debt", in TODO comments, in flaky tests, in slow builds and in code that everyone is afraid to change. Churn data (which files change most) shows where interest is actually paid.
- **Different kinds of debt.** Deliberate and prudent ("ship now, fix after launch") is a loan; inadvertent and reckless ("we did not know better") is closer to a leak. Teams talk about both, but they call for different responses.
- **Automation helps.** Linters, dependency updates and test coverage reports lower the interest rate of many small debts.
- **Prioritisation is never final.** Cost of delay changes: a regulation arrives, a competitor ships. Re-rank regularly, and keep the inputs visible so changes are easy to argue about.

## 10. Common mistakes

- Prioritising by who asks loudest, or by the order requests arrived.
- Using WSJF or RICE as an oracle: the inputs are guesses, so show them and re-check when they change.
- Everything is a "must": MoSCoW with no cap means no prioritisation.
- Ranking items in isolation when one of them unlocks others.
- Taking on debt with no list, no owner and no repayment plan; or refusing all shortcuts, even when speed is worth the interest.
- Calling any code you dislike "tech debt", so stakeholders stop believing the term.
- A "cleanup sprint" instead of a steady budget: it gets cancelled whenever a deadline is near.

## 11. Two real-world examples

**Example 1: The loudest request.** A team's backlog was ordered by whoever pinged it most recently. A product manager asked for each item's cost of delay per week in rough units (1, 2, 3, 5, 8) and the estimated weeks of work, then sorted by the ratio. The one-week bug that was costing real orders every day moved to the top, a large favourite feature moved down, and nobody argued, because the reasoning was on the page and anyone could challenge a number.

**Example 2: The shortcut before the demo.** A small product team skipped input validation and tests to have a feature ready for a customer demo. It worked, and the deal progressed. Over the next quarter every change near that code needed manual checks, and two bugs reached customers. The team started a debt list with a rough cost for each item ("every change here costs half a day of manual testing"), ordered it by payback, and reserved a fixed slice of each sprint to repay the most expensive items first. The shortcut had been a reasonable loan, and the repayment was planned instead of avoided.

## 12. Practice

1. A new item arrives: `("Legal notice", 50, 1)`, with cost of delay 50 per week and one week of work. Add it to the backlog and find the new WSJF order and the total delay cost, compared with adding it last in first-come order.
2. In the debt model, find the highest interest rate (in steps of 0.01 up to 0.2) for which "always shortcut" still beats "always clean" after 40 sprints.
3. Add the idea `("in-app chat", 6000, 2, 0.5, 5)` as `(name, reach, impact, confidence, effort)` to the RICE ideas. Where does it rank?
4. In the dependency example, change A's duration to 5 weeks (cost of delay still 1). Does doing A and B before C remain best? Compute the bundle ratio and brute-force it.
5. In the register, the "legacy report module" is about to be extended, which doubles its interest to 3 days per sprint. What is its new payback and where does it rank?
6. Use `moscow_plan` with a capacity of 30. Which items are chosen, and how many points are used?

<details>
<summary>Solutions</summary>

1. ```python
   items2 = items + [("Legal notice", 50, 1)]
   order = wsjf_order(items2)
   print([i[0] for i in order])  # ['Legal notice', 'Fix checkout bug', 'Security patch', 'Export to CSV', 'New dashboard', 'Rewrite settings page', 'Dark mode']
   print(total_delay_cost(items2), total_delay_cost(order))  # 1777 396
   ```
   The legal notice has the highest ratio (50 per week of work), so it goes first, and everything else moves back by one week. With the new item added last (first-come order) the total delay cost is 1777; under WSJF it is 396.
2. ```python
   winning = [r / 100 for r in range(1, 21)
              if simulate_debt(always_shortcut, 40, r / 100)[-1] >= simulate_debt(always_clean, 40, r / 100)[-1]]
   print(max(winning))  # 0.05
   ```
   Up to about 5% interest per sprint the shortcut still wins over 40 sprints (the exact break-even is 2/39 per sprint, about 5.1%). Above that, the interest outweighs the head start. The result depends entirely on the model's assumptions, but it shows why the *interest rate* is the number to estimate.
3. ```python
   ideas["in-app chat"] = (6000, 2, 0.5, 5)
   scores = {name: rice(*args) for name, args in ideas.items()}
   print(sorted(scores.items(), key=lambda kv: -kv[1]))  # [('one-click checkout', 3200.0), ('dark mode', 2500.0), ('redesigned settings', 1350.0), ('in-app chat', 1200.0), ('referral programme', 1000.0)]
   ```
   It scores 1200 and ranks fourth of five: large reach and impact, pulled down by low confidence and high effort. Raising the confidence is the cheapest way to move it, and that means doing some research first.
4. ```python
   work["A"] = (1, 5)
   orders = [o for o in permutations(work) if valid(o)]
   best_order = min(orders, key=cost)
   print(list(best_order), cost(best_order), (1 + 30) / (5 + 3))  # ['C', 'A', 'B'] 280 3.875
   ```
   The bundle ratio falls to 3.875, which is now below C's ratio of 4, so doing C first is best. A longer prerequisite weakens the case for the bundle, and the brute force confirms the order.
5. ```python
   print(20 / 3)  # 6.666666666666667
   ```
   Its payback halves from 13.3 to about 6.7 sprints. It stays fourth in the ranking, but now only just behind "no input validation on import" (6.0), so it becomes a serious candidate once the two cheap items ahead of it are repaid. Interest that rises when code is about to be touched is exactly why change plans belong in the register.
6. ```python
   print(moscow_plan(backlog, 30))  # (['login with email', 'password reset', 'export to CSV', 'social login', 'dark mode'], 29)
   ```
   Both musts (13 points) are taken first, then both "should" items (13 more, 26 in total), then "dark mode" (3 points, 29 in total). "In-app tips" (4 points) no longer fits, and the "won't" item never enters.

</details>

## 13. Check yourself

1. What is the cost of delay, and why does dividing it by duration give a good ordering?
2. Why is WSJF optimal for a single worker when items can be done in any order, and what does the brute-force check show?
3. How can dependencies make a plain greedy WSJF ordering wrong, and what is the fix?
4. How do MoSCoW and RICE differ, and what is the purpose of the confidence term in RICE?
5. In the technical-debt model, what are principal and interest, and what does the crossover mean?
6. Why can the same shortcut be right for a prototype and wrong for a core module?
7. What does "payback" mean in a debt register, and why rank by it?
8. How would you explain a debt item to a stakeholder who does not read code?

<details>
<summary>Answers</summary>

1. The cost of delay is what it costs per week not to have the item. Dividing by duration tells you how much delay cost you stop per week of work, and doing the highest ratio first minimises total waiting cost, because any neighbouring pair in the wrong order can be swapped to improve the total.
2. By the pairwise swap argument, sorting by cost of delay divided by duration cannot be improved by swapping neighbours. The brute force over all 720 orders found the same minimum (279) as WSJF, which is far below the first-come order (777).
3. A low-ratio item may unlock a high-ratio one, so greedy picks the wrong item first. The fix is to value the chain: treat the prerequisite and the item it unlocks as one bundle with the combined cost of delay and duration.
4. MoSCoW sorts into buckets for a fixed time box and needs only judgement; RICE gives a numeric score from reach, impact, confidence and effort. The confidence term discounts items whose inputs are guesses so that a wild claim does not outrank a well-understood one.
5. Principal is the proper work skipped; interest is the extra cost per sprint of living with it. The crossover is the sprint at which the cumulative output of the shortcut team falls below that of the clean team because the interest has overtaken the head start.
6. Interest accumulates over the lifetime of the code. A prototype or a launch-window feature may be gone before the debt comes due; a core module will pay the interest for years.
7. Payback is the principal divided by the interest per sprint: the number of sprints before the fix has paid for itself. Items with short paybacks return more than they cost, so repaying them first minimises the total interest paid.
8. State what it costs now (time or bugs per sprint), what the fix costs, when the fix pays for itself, and what happens if it is left, using numbers rather than adjectives.

</details>

[Back to Object-Oriented Design](../README.md)
