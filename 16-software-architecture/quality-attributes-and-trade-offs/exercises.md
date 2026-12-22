# Quality Attributes and Trade-offs: Exercises

These problems go with the [Quality Attributes and Trade-offs lesson](README.md). Try each one before opening its solution.

## Problems

### Quality scenarios and availability arithmetic

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from dataclasses import dataclass, fields
import math

@dataclass
class Scenario:
    source: str
    stimulus: str
    artefact: str
    environment: str
    response: str
    measure: str

def problems(s):
    found = [f.name + " is empty" for f in fields(s) if not getattr(s, f.name).strip()]
    if s.measure and not any(ch.isdigit() for ch in s.measure):
        found.append("measure has no number")
    return found

good = Scenario("customer", "submits an order", "checkout", "peak load, one replica down",
                "order is accepted", "99% of requests under 800 ms")
vague = Scenario("user", "uses the site", "system", "", "it works", "fast")

# []
# ['environment is empty', 'measure has no number']

def percentile(values, p):
    ordered = sorted(values)
    rank = max(1, -(-len(ordered) * p // 100))      # nearest-rank, rounding up
    return ordered[rank - 1]

latencies = [100] * 90 + [300] * 8 + [4000] * 2
# 194.0
# 100 300 4000

def downtime_minutes(availability, days):
    return (1 - availability) * days * 24 * 60

for a in (0.99, 0.999, 0.9999, 0.99999):
    print(f"{a:.3%}  per 30 days: {downtime_minutes(a, 30):8.2f} min   per year: {downtime_minutes(a, 365):8.1f} min")
# 99.000%  per 30 days:   432.00 min   per year:   5256.0 min
# 99.900%  per 30 days:    43.20 min   per year:    525.6 min
# 99.990%  per 30 days:     4.32 min   per year:     52.6 min
# 99.999%  per 30 days:     0.43 min   per year:      5.3 min

def series(*parts):
    return math.prod(parts)

def parallel(*parts):
    return 1 - math.prod(1 - p for p in parts)

lb, app, db = 0.9999, 0.999, 0.999

single = series(lb, app, db)
redundant = series(lb, parallel(app, app), parallel(db, db))
# 0.997901 90.7
# 0.999898 4.4

def pair_with_common_cause(a, c):
    return (1 - c) * parallel(a, a)

for c in (0, 0.0001, 0.001):
    print(c, f"{pair_with_common_cause(0.999, c):.6f}")
# 0 0.999999
# 0.0001 0.999899
# 0.001 0.998999

def availability(mtbf_hours, mttr_hours):
    return mtbf_hours / (mtbf_hours + mttr_hours)

# 0.99800
# 0.99900
# 0.99900

for calls in (1, 10, 50, 100):
    print(calls, f"{1 - 0.99 ** calls:.3f}")
# 1 0.010
# 10 0.096
# 50 0.395
# 100 0.634

rated = [
    ("accepted orders are never lost",     "H", "M"),
    ("checkout answers within 800 ms",     "H", "H"),
    ("new payment provider in one week",   "M", "H"),
    ("admin report opens within 10 s",     "L", "L"),
]
ORDER = {"H": 0, "M": 1, "L": 2}

for name, value, difficulty in sorted(rated, key=lambda r: (ORDER[r[1]], ORDER[r[2]])):
    print(value, difficulty, name)
# H H checkout answers within 800 ms
# H M accepted orders are never lost
# M H new payment provider in one week
# L L admin report opens within 10 s
```

</details>

1. Rewrite "the search must be quick" as a six-part scenario.
2. A request passes through three components, each 99.9% available, all required. What is the availability and the downtime per 30 days?
3. One component is 99% available. How many independent copies give at least 99.99%?
4. A service has MTBF 200 hours and MTTR 4 hours. What availability is that, and what MTTR gives 99.9%?
5. A page makes 20 independent calls, each slower than 1 s with probability 0.5%. What share of pages is slow?
6. A service must be 99.95% available but has a required dependency at 99.9%. Name two ways out.

<details><summary>Solutions</summary>

1. For example: a shopper (source) types a query (stimulus) to the search service (artefact) at normal evening load (environment); results are returned (response) with 95% of queries under 300 ms measured at the server over 7 days (measure).
2. `0.999 ** 3` is about 0.997003, roughly 99.7%: about 129 minutes per 30 days.
3. `1 - 0.01 ** n >= 0.9999` needs `n = 2` (exactly 99.99%). Independence is assumed.
4. 200 / 204 is about 98.04%. For 99.9% with MTBF 200 h, MTTR = 200 × 0.001 / 0.999, about 0.2 h (12 minutes).
5. `1 - 0.995 ** 20`, about 0.095: nearly one page in ten.
6. Remove the hard dependency from the request path (cache, queue, degraded mode), or add independent redundancy for it (a second provider or region). Lowering the target is a third, honest option.

</details>

### Trade-off analysis and the limits of scoring

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

options = {
    "monolith":         {"simplicity": 5, "scalability": 2, "change_speed": 3, "monthly_cost": 900,  "p99_ms": 300},
    "modular monolith": {"simplicity": 4, "scalability": 3, "change_speed": 4, "monthly_cost": 1100, "p99_ms": 320},
    "microservices":    {"simplicity": 1, "scalability": 5, "change_speed": 4, "monthly_cost": 3200, "p99_ms": 450},
}

gates = {"monthly_cost": 3500, "p99_ms": 500}      # upper limits

def passing(options, gates):
    return [name for name, o in options.items()
            if all(o[key] <= limit for key, limit in gates.items())]

# ['monolith', 'modular monolith', 'microservices']
# ['monolith', 'modular monolith']

CRITERIA = ["simplicity", "scalability", "change_speed"]

def total(option, weights):
    return sum(weights[c] * option[c] for c in CRITERIA)

def ranking(options, weights):
    return sorted(((round(total(o, weights), 2), name) for name, o in options.items()), reverse=True)

weights = {"simplicity": 0.4, "scalability": 0.2, "change_speed": 0.4}
for score, name in ranking(options, weights):
    print(f"{score:.2f} {name}")
# 3.80 modular monolith
# 3.60 monolith
# 3.00 microservices

growth = {"simplicity": 0.1, "scalability": 0.6, "change_speed": 0.3}
for score, name in ranking(options, growth):
    print(f"{score:.2f} {name}")
# 4.30 microservices
# 3.40 modular monolith
# 2.60 monolith

def win_share(options, trials=10_000, seed=1):
    rng = random.Random(seed)
    wins = dict.fromkeys(options, 0)
    for _ in range(trials):
        raw = [rng.random() for _ in CRITERIA]
        w = {c: r / sum(raw) for c, r in zip(CRITERIA, raw)}
        wins[max(options, key=lambda n: total(options[n], w))] += 1
    return {n: round(k / trials, 2) for n, k in wins.items()}

# {'monolith': 0.17, 'modular monolith': 0.5, 'microservices': 0.34}

def dominates(a, b):
    return all(a[c] >= b[c] for c in CRITERIA) and any(a[c] > b[c] for c in CRITERIA)

def dominated(options):
    return sorted(name for name, o in options.items()
                  if any(dominates(other, o) for other in options.values()))

# []
options_plus = options | {"tangled monolith": {"simplicity": 3, "scalability": 2, "change_speed": 2}}
# ['tangled monolith']

def min_max_scores(table, weights):
    out = {name: 0.0 for name in table}
    for i, w in enumerate(weights):
        column = [row[i] for row in table.values()]
        low, high = min(column), max(column)
        for name, row in table.items():
            out[name] += w * (row[i] - low) / (high - low)
    return {n: round(v, 3) for n, v in out.items()}

# (speed, cheapness): bigger is better
two = {"A": (10, 4), "B": (6, 8)}
three = two | {"C": (0, 7)}

# {'A': 0.55, 'B': 0.45}
# {'A': 0.55, 'B': 0.78, 'C': 0.338}

stretch = {1: 1, 2: 2, 3: 3, 4: 4, 5: 9}     # same order, different gaps

stretched = {n: {c: stretch[o[c]] for c in CRITERIA} for n, o in options.items()}
# modular monolith
# monolith

def win_share_noisy(options, weights, trials=10_000, seed=2):
    rng = random.Random(seed)
    wins = dict.fromkeys(options, 0)
    for _ in range(trials):
        noisy = {n: {c: min(5, max(1, o[c] + rng.choice((-1, 0, 1)))) for c in CRITERIA}
                 for n, o in options.items()}
        wins[max(noisy, key=lambda n: total(noisy[n], weights))] += 1
    return {n: round(k / trials, 2) for n, k in wins.items()}

# {'monolith': 0.33, 'modular monolith': 0.63, 'microservices': 0.04}
```

</details>

1. Option X scores (3, 4), Y scores (3, 3), Z scores (5, 1) on two criteria. Which is dominated?
2. With weights 0.5 and 0.5, what are the totals of X, Y and Z?
3. For which weight `w` on the first criterion (second is `1 - w`) do X and Z tie?
4. Give one example of a gate and one of a weighted criterion for a school timetable system.
5. Why can rescaling by the best and worst option present cause rank reversal?
6. Your winner changes when one weight moves from 0.3 to 0.35. What do you do?

<details><summary>Solutions</summary>

1. Y: X is equal on the first and better on the second.
2. X = 3.5, Y = 3.0, Z = 3.0.
3. `3w + 4(1-w) = 5w + (1-w)` gives `4 - w = 1 + 4w`, so `w = 0.6`.
4. Gate: pupil data is stored where the law requires. Criterion: how quickly a clerk can change one lesson.
5. Each score is measured relative to the current minimum and maximum, so a new extreme stretches the scale and shrinks or grows the gaps between others.
6. Say the result is not robust, get better evidence or ask the priority owner to decide, and consider the option that is easier to reverse.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Quality scenarios and availability arithmetic](01-scenarios-and-availability.md) · [Trade-off analysis and the limits of scoring](02-trade-off-scoring.md)
