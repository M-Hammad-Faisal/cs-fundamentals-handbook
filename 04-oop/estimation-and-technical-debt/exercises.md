# Estimation, Prioritisation and Technical Debt: Exercises

These problems go with the [Estimation, Prioritisation and Technical Debt lesson](README.md). Try each one before opening its solution.

## Problems

### Estimating and Forecasting Under Uncertainty

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import bisect
import math
import random
import statistics

cone = [("idea only", 0.25, 4.0), ("requirements agreed", 0.5, 2.0), ("design done", 0.8, 1.25), ("code nearly done", 0.9, 1.1)]
estimate = 40                                                       # the single-number estimate, in days
for stage, low, high in cone:
    print(f"{stage:<20} {estimate * low:>4.0f} to {estimate * high:>4.0f} days")
# idea only              10 to  160 days
# requirements agreed    20 to   80 days
# design done            32 to   50 days
# code nearly done       36 to   44 days

def normal(rng):                                                    # Box-Muller: two uniforms in, one standard normal out
    u1 = 1.0 - rng.random()                                         # in (0, 1], so the logarithm is defined
    u2 = rng.random()
    return math.sqrt(-2.0 * math.log(u1)) * math.cos(2.0 * math.pi * u2)

def lognormal(rng, median, sigma):
    return median * math.exp(sigma * normal(rng))

def percentile(sorted_values, p):
    return sorted_values[math.ceil(p / 100 * len(sorted_values)) - 1]

rng = random.Random(7)
actual = sorted(lognormal(rng, 3, 0.6) for _ in range(10_000))       # 10,000 runs of a "3 day" task

for p in (50, 80, 90, 95):
    print(f"to be {p}% sure, quote {percentile(actual, p):.1f} days for a task whose typical duration is 3")
# to be 50% sure, quote 3.0 days for a task whose typical duration is 3
# to be 80% sure, quote 5.0 days for a task whose typical duration is 3
# to be 90% sure, quote 6.5 days for a task whose typical duration is 3
# to be 95% sure, quote 8.1 days for a task whose typical duration is 3

rng = random.Random(21)
totals = sorted(sum(lognormal(rng, 3, 0.6) for _ in range(8)) for _ in range(10_000))

past_similar = [4, 6, 5, 9, 5, 7, 12, 6, 5, 8, 6, 15]               # actual days for the last twelve "add a report page" tasks
past_similar.sort()

SCALE = [1, 2, 3, 5, 8, 13]

def snap(value):
    return min(SCALE, key=lambda s: (abs(s - value), s))             # nearest point on the scale, the smaller on a tie

reference = ("add a form field", 3)                                  # the team agrees: this is a 3
ratios = {"add a form field": 1.0, "password reset": 1.8, "export to CSV": 0.6, "payment integration": 4.2, "rewrite search": 8.0}
for name, ratio in ratios.items():
    print(f"{name:<20} about {ratio:>3}x the reference -> {snap(reference[1] * ratio)} points")
# add a form field     about 1.0x the reference -> 3 points
# password reset       about 1.8x the reference -> 5 points
# export to CSV        about 0.6x the reference -> 2 points
# payment integration  about 4.2x the reference -> 13 points
# rewrite search       about 8.0x the reference -> 13 points

backlog_items = [3, 5, 2, 8, 3, 5, 5, 2, 3, 8]                       # sizes on team A's scale
team_a_velocity = [18, 21, 15, 20, 17, 19]                           # points per sprint, team A
scale_b = 1.7                                                        # team B calls the same work 1.7 times as many points
team_b_backlog = sum(backlog_items) * scale_b
team_b_velocity = [round(v * scale_b) for v in team_a_velocity]
sprints_a = sum(backlog_items) / statistics.fmean(team_a_velocity)
sprints_b = team_b_backlog / statistics.fmean(team_b_velocity)

history = [4, 7, 3, 6, 5, 8, 2, 6, 5, 4, 7, 3]                      # items finished in each of the last 12 sprints
backlog = 40

def pick(rng, values):
    return values[int(rng.random() * len(values))]                   # a uniform draw with replacement

def forecast(history, backlog, runs=10_000, added=0, seed=1, cap=200):
    rng = random.Random(seed)
    results = []
    for _ in range(runs):
        remaining, sprints = backlog, 0
        while sprints < cap:
            sprints += 1
            remaining -= pick(rng, history)                          # one sprint, drawn from the real past
            if remaining <= 0:
                break
            remaining += added                                       # new scope arriving each sprint (0 by default)
        results.append(sprints)
    return sorted(results)

average = statistics.fmean(history)
# 5.0 8
runs = forecast(history, backlog)

flat = forecast([5, 5, 5], 25)

def make_beta_sampler(a, b, n=2000):
    xs = [(i + 0.5) / n for i in range(n)]                           # n slices of the interval (0, 1)
    density = [x ** (a - 1) * (1 - x) ** (b - 1) for x in xs]
    total, running, cdf = sum(density), 0.0, []
    for d in density:
        running += d
        cdf.append(running / total)                                  # cumulative probability up to this slice
    return lambda u: xs[min(bisect.bisect_left(cdf, u), n - 1)]

def triangular_sample(rng, o, m, p):                                 # simpler alternative with the same three inputs
    u, c = rng.random(), (m - o) / (p - o)
    return o + math.sqrt(u * (p - o) * (m - o)) if u < c else p - math.sqrt((1 - u) * (p - o) * (p - m))

tasks = [(1, 2, 8), (1, 3, 9), (2, 4, 10), (1, 2, 6), (2, 3, 12), (1, 1, 5), (2, 5, 14), (1, 2, 7)]
optimistic = sum(t[0] for t in tasks)
likely = sum(t[1] for t in tasks)
pert_mean = sum((o + 4 * m + p) / 6 for o, m, p in tasks)
pert_sd = math.sqrt(sum(((p - o) / 6) ** 2 for o, m, p in tasks))   # independent tasks: variances add

samplers = [(o, p, make_beta_sampler(1 + 4 * (m - o) / (p - o), 1 + 4 * (p - m) / (p - o))) for o, m, p in tasks]
rng = random.Random(11)
totals = sorted(sum(o + (p - o) * s(rng.random()) for o, p, s in samplers) for _ in range(10_000))
for label, plan in (("sum of optimistic", optimistic), ("sum of most likely", likely), ("sum of PERT means", pert_mean)):
    print(f"{label:<19} {plan:>5.1f} days: finished by then in {sum(t <= plan for t in totals) / len(totals):.1%} of runs")
# sum of optimistic    11.0 days: finished by then in 0.0% of runs
# sum of most likely   22.0 days: finished by then in 4.3% of runs
# sum of PERT means    28.3 days: finished by then in 51.8% of runs

rng = random.Random(5)
tri_totals = sorted(sum(triangular_sample(rng, o, m, p) for o, m, p in tasks) for _ in range(10_000))
tri_mean = sum((o + m + p) / 3 for o, m, p in tasks)

for added in (0, 1, 2):
    print(f"{added} new item(s) per sprint: 80 percent confident by sprint {percentile(forecast(history, backlog, added=added), 80)}")
# 0 new item(s) per sprint: 80 percent confident by sprint 9
# 1 new item(s) per sprint: 80 percent confident by sprint 11
# 2 new item(s) per sprint: 80 percent confident by sprint 15

def team_sprint(rng, mean=5):
    return max(1, round(mean + 2 * normal(rng)))                     # the unknown "truth": items finished this sprint

def backtest(history_length, past_mean=5, teams=200, backlog=40, runs=300):
    hits, promises = 0, []
    for team in range(teams):
        rng = random.Random(1000 + team)
        past = [team_sprint(rng, past_mean) for _ in range(history_length)]    # what the team has seen so far
        promised = percentile(forecast(past, backlog, runs=runs, seed=team), 80)
        remaining, sprints = backlog, 0
        while remaining > 0:                                         # now let reality happen (always the true mean of 5)
            sprints += 1
            remaining -= team_sprint(rng)
        hits += sprints <= promised
        promises.append(promised)
    return hits / teams, min(promises), max(promises)

for length in (3, 6, 12, 24):
    coverage, low, high = backtest(length)
    print(f"history of {length:>2} sprints: '80 percent' date met {coverage:.0%} of the time; promised dates ranged from sprint {low} to {high}")
# history of  3 sprints: '80 percent' date met 78% of the time; promised dates ranged from sprint 6 to 19
# history of  6 sprints: '80 percent' date met 81% of the time; promised dates ranged from sprint 6 to 15
# history of 12 sprints: '80 percent' date met 82% of the time; promised dates ranged from sprint 7 to 13
# history of 24 sprints: '80 percent' date met 80% of the time; promised dates ranged from sprint 8 to 11

for past_mean in (5, 6.5):
    coverage, low, high = backtest(12, past_mean=past_mean)
    print(f"history taken at {past_mean} items per sprint, reality 5: '80 percent' date met {coverage:.0%} of the time")
# history taken at 5 items per sprint, reality 5: '80 percent' date met 82% of the time
# history taken at 6.5 items per sprint, reality 5: '80 percent' date met 34% of the time
```

</details>

1. In the cone of uncertainty a project is at the "requirements agreed" stage with a single-number estimate of 60 days. What range should you quote?
2. Using the Monte Carlo `forecast`, find the 50th, 80th and 95th percentile sprint for a backlog of 60 items with the same history. By how many sprints does the naive "backlog divided by average" answer underestimate the 80th percentile?
3. Forecast a backlog of 25 items from the history `[5, 5, 5]`. What do the percentiles say, and why is the answer suspicious?
4. Compute the PERT mean and standard deviation of one task with (O, M, P) = (2, 5, 14), and the plan for roughly 90 percent confidence using the normal approximation (mean plus 1.28 standard deviations).
5. For n identical independent tasks with PERT mean 3.5 and standard deviation 1.0 each, compute the buffer for 80 percent confidence (0.84 standard deviations of the total) as a percentage of the total mean, for n = 1, 4, 16. What happens as n grows, and what assumption does that rely on?
6. A task has a typical duration of 3 days and the skew of section 3. How many days must you quote to be 90 percent sure, and how does that compare with the mean?

<details>
<summary>Solutions</summary>

1. The multipliers for that stage are 0.5 and 2.0.
   ```python no-run
   print(60 * 0.5, 60 * 2.0)  # 30.0 120.0
   ```
   Quote "between 30 and 120 days"; a single number at this stage conveys precision that does not exist.
2. ```python no-run
   big = forecast(history, 60)
   print({p: percentile(big, p) for p in (50, 80, 95)}, math.ceil(60 / statistics.fmean(history)))  # {50: 12, 80: 13, 95: 15} 12
   ```
   The naive answer is 12 sprints, which is about the median; the 80th percentile is one sprint later and the 95th three sprints later than the naive figure.
3. ```python no-run
   short = forecast([5, 5, 5], 25)
   print({p: percentile(short, p) for p in (50, 80, 95)})  # {50: 5, 80: 5, 95: 5}
   ```
   Every percentile is 5 sprints, because the history has no variation. Use more history, or widen the range by judgement.
4. ```python no-run
   o, m, p = 2, 5, 14
   mean, sd = (o + 4 * m + p) / 6, (p - o) / 6
   print(mean, sd, round(mean + 1.28 * sd, 1))  # 6.0 2.0 8.6
   ```
   The mean (6.0) is above the most likely value (5) because of the long pessimistic tail, and a 90 percent plan is 8.6 days.
5. ```python no-run
   for n in (1, 4, 16):
       total_mean, total_sd = 3.5 * n, 1.0 * math.sqrt(n)
       print(n, f"{0.84 * total_sd / total_mean:.0%}")
   # 1 24%
   # 4 12%
   # 16 6%
   ```
   The relative buffer shrinks as tasks are added (24 percent, 12 percent, 6 percent), because independent errors partly cancel. That relies on independence: tasks that share a risk (the same unclear requirement or the same reviewer) do not cancel, and the real buffer stays larger.
6. ```python no-run
   rng = random.Random(7)
   sample = sorted(lognormal(rng, 3, 0.6) for _ in range(10_000))
   print(round(percentile(sample, 90), 1), round(statistics.fmean(sample), 2))  # 6.5 3.61
   ```
   To be 90 percent sure you quote about 6.5 days, more than twice the typical duration and well above the mean.

</details>

### Prioritisation and Technical Debt

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

for name, cod, weeks in wsjf_order(items):
    print(f"{name:<24} {cod:>6} {weeks:>5} {cod / weeks:>17.1f}")
# Fix checkout bug             20     1              20.0
# Security patch               30     2              15.0
# Export to CSV                 6     2               3.0
# New dashboard                 8     6               1.3
# Rewrite settings page         2     5               0.4
# Dark mode                     1     3               0.3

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

bundle_ratio = (work["A"][0] + work["B"][0]) / (work["A"][1] + work["B"][1])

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

register = [  # (name, principal in days, interest in days lost per sprint)
    ("flaky payment tests", 3, 2.0), ("hand-edited deployment script", 2, 1.5),
    ("no input validation on import", 6, 1.0), ("legacy report module", 20, 1.5),
    ("old logging library", 4, 0.25),
]
for name, principal, interest in sorted(register, key=lambda r: r[1] / r[2]):
    print(f"{name:<32} {principal:>9} {interest:>8} {principal / interest:>18.1f}")
# hand-edited deployment script            2      1.5                1.3
# flaky payment tests                      3      2.0                1.5
# no input validation on import            6      1.0                6.0
# legacy report module                    20      1.5               13.3
# old logging library                      4     0.25               16.0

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

</details>

1. A new item arrives: `("Legal notice", 50, 1)`, with cost of delay 50 per week and one week of work. Add it to the backlog and find the new WSJF order and the total delay cost, compared with adding it last in first-come order.
2. In the debt model, find the highest interest rate (in steps of 0.01 up to 0.2) for which "always shortcut" still beats "always clean" after 40 sprints.
3. Add the idea `("in-app chat", 6000, 2, 0.5, 5)` as `(name, reach, impact, confidence, effort)` to the RICE ideas. Where does it rank?
4. In the dependency example, change A's duration to 5 weeks (cost of delay still 1). Does doing A and B before C remain best? Compute the bundle ratio and brute-force it.
5. In the register, the "legacy report module" is about to be extended, which doubles its interest to 3 days per sprint. What is its new payback and where does it rank?
6. Use `moscow_plan` with a capacity of 30. Which items are chosen, and how many points are used?

<details>
<summary>Solutions</summary>

1. ```python no-run
   items2 = items + [("Legal notice", 50, 1)]
   order = wsjf_order(items2)
   print([i[0] for i in order])  # ['Legal notice', 'Fix checkout bug', 'Security patch', 'Export to CSV', 'New dashboard', 'Rewrite settings page', 'Dark mode']
   print(total_delay_cost(items2), total_delay_cost(order))  # 1777 396
   ```
   The legal notice has the highest ratio (50 per week of work), so it goes first, and everything else moves back by one week. With the new item added last (first-come order) the total delay cost is 1777; under WSJF it is 396.
2. ```python no-run
   winning = [r / 100 for r in range(1, 21)
              if simulate_debt(always_shortcut, 40, r / 100)[-1] >= simulate_debt(always_clean, 40, r / 100)[-1]]
   print(max(winning))  # 0.05
   ```
   Up to about 5% interest per sprint the shortcut still wins over 40 sprints (the exact break-even is 2/39 per sprint, about 5.1%). Above that, the interest outweighs the head start. The result depends entirely on the model's assumptions, but it shows why the *interest rate* is the number to estimate.
3. ```python no-run
   ideas["in-app chat"] = (6000, 2, 0.5, 5)
   scores = {name: rice(*args) for name, args in ideas.items()}
   print(sorted(scores.items(), key=lambda kv: -kv[1]))  # [('one-click checkout', 3200.0), ('dark mode', 2500.0), ('redesigned settings', 1350.0), ('in-app chat', 1200.0), ('referral programme', 1000.0)]
   ```
   It scores 1200 and ranks fourth of five: large reach and impact, pulled down by low confidence and high effort. Raising the confidence is the cheapest way to move it, and that means doing some research first.
4. ```python no-run
   work["A"] = (1, 5)
   orders = [o for o in permutations(work) if valid(o)]
   best_order = min(orders, key=cost)
   print(list(best_order), cost(best_order), (1 + 30) / (5 + 3))  # ['C', 'A', 'B'] 280 3.875
   ```
   The bundle ratio falls to 3.875, which is now below C's ratio of 4, so doing C first is best. A longer prerequisite weakens the case for the bundle, and the brute force confirms the order.
5. ```python no-run
   print(20 / 3)  # 6.666666666666667
   ```
   Its payback halves from 13.3 to about 6.7 sprints. It stays fourth in the ranking, but now only just behind "no input validation on import" (6.0), so it becomes a serious candidate once the two cheap items ahead of it are repaid. Interest that rises when code is about to be touched is exactly why change plans belong in the register.
6. ```python no-run
   print(moscow_plan(backlog, 30))  # (['login with email', 'password reset', 'export to CSV', 'social login', 'dark mode'], 29)
   ```
   Both musts (13 points) are taken first, then both "should" items (13 more, 26 in total), then "dark mode" (3 points, 29 in total). "In-app tips" (4 points) no longer fits, and the "won't" item never enters.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Estimating and Forecasting Under Uncertainty](01-estimating-and-forecasting.md) · [Prioritisation and Technical Debt](02-prioritisation-and-technical-debt.md)
