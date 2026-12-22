# Usability Evaluation: Exercises

These problems go with the [Usability Evaluation lesson](README.md). Try each one before opening its solution.

## Problems

### Running Usability Tests

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from collections import Counter
from statistics import median
import random

ui_words = {"checkout", "coupon", "apply", "settings", "submit"}

def giveaways(task):
    words = {w.strip(".,?!").lower() for w in task.split()}
    return sorted(words & ui_words)

for task in ["Apply the coupon at checkout.",
             "A friend sent you the code SPRING. Pay less for the mug you chose."]:
    print(giveaways(task))
# ['apply', 'checkout', 'coupon']
# []

tasks = ["search", "compare", "pay", "return"]
for p in range(len(tasks)):
    print(f"P{p + 1}", tasks[p:] + tasks[:p])
# P1 ['search', 'compare', 'pay', 'return']
# P2 ['compare', 'pay', 'return', 'search']
# P3 ['pay', 'return', 'search', 'compare']
# P4 ['return', 'search', 'compare', 'pay']

notes = [
    ("P1", "pay", "fail", "could not find coupon field"),
    ("P2", "pay", "assisted", "could not find coupon field"),
    ("P3", "pay", "success", ""),
    ("P4", "pay", "fail", "read delivery fee as discount"),
    ("P5", "pay", "success", "could not find coupon field"),
]
problems = {}
for who, _, _, problem in notes:
    if problem:
        problems.setdefault(problem, set()).add(who)
for problem, people in sorted(problems.items(), key=lambda item: -len(item[1])):
    print(len(people), problem, sorted(people))
# [('fail', 2), ('success', 2), ('assisted', 1)]
# 3 could not find coupon field ['P1', 'P2', 'P5']
# 1 read delivery fee as discount ['P4']

findings = {                          # problem: (heuristic, ratings from three evaluators)
    "no upload progress": (1, [3, 3, 2]),
    "no undo on delete": (3, [4, 3, 4]),
    "Delete vs Remove": (4, [1, 2, 1]),
    "vague error message": (9, [3, 2, 4]),
}
ranked = sorted(findings.items(), key=lambda kv: (-median(kv[1][1]), kv[0]))
for name, (heuristic, ratings) in ranked:
    print(f"severity {median(ratings)}  H{heuristic}  {name}")
# severity 4  H3  no undo on delete
# severity 3  H1  no upload progress
# severity 3  H9  vague error message
# severity 1  H4  Delete vs Remove

def found(p, n):
    return 1 - (1 - p) ** n

for n in [1, 3, 5, 10, 20]:
    print(f"{n:<3} {found(0.31, n):6.0%}  {found(0.10, n):6.0%}")
# n   p=0.31  p=0.10
# 1      31%     10%
# 3      67%     27%
# 5      84%     41%
# 10     98%     65%
# 20    100%     88%

rng = random.Random(7)
probabilities = [0.5, 0.3, 0.3, 0.15, 0.1, 0.05, 0.05, 0.02]

def study(n):
    return sum(any(rng.random() < p for _ in range(n)) for p in probabilities)

results = [study(5) for _ in range(1000)]
# 1 4.168 8
# 4.15

issues = [("coupon field hidden", 3, 3), ("typo in footer", 5, 1), ("card charged twice", 1, 4)]
for name, hits, severity in sorted(issues, key=lambda i: (-i[2], -i[1])):
    print(f"severity {severity}, seen by {hits}: {name}")
# severity 4, seen by 1: card charged twice
# severity 3, seen by 3: coupon field hidden
# severity 1, seen by 5: typo in footer
```

</details>

1. Rewrite "Use the filter to sort by price" as a goal.
2. With `p = 0.2`, how many participants are needed for at least a 90% chance of seeing a problem?
3. Classify: "she frowned and scrolled up twice" and "the menu is confusing".
4. Why should heuristic evaluators work alone first?
5. Write the participant orders for three tasks with simple rotation.
6. A participant asks "Should I click this?" What do you say?

<details>
<summary>Solutions</summary>

1. "You have 20 pounds. Find the cheapest kettle you could buy."
2. ```python no-run
   n = 1
   while found(0.2, n) < 0.9:
       n += 1
   print(n, round(found(0.2, n), 3))
   # 11 0.914
   ```
3. The first is an observation; the second is an interpretation.
4. So one person's opinion does not narrow what the others notice.
5. ```python no-run
   three = ["a", "b", "c"]
   print([three[i:] + three[:i] for i in range(3)])
   # [['a', 'b', 'c'], ['b', 'c', 'a'], ['c', 'a', 'b']]
   ```
6. "What would you do if I were not here?" Then stay quiet.

</details>

### Measuring Usability

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from statistics import NormalDist
from math import comb
from math import exp, log
from statistics import mean, median, stdev
import random
from collections import Counter

Z = NormalDist().inv_cdf(0.975)

def wald(k, n):
    p = k / n
    half = Z * (p * (1 - p) / n) ** 0.5
    return p - half, p + half

def adjusted_wald(k, n):
    n2 = n + Z * Z
    p2 = (k + Z * Z / 2) / n2
    half = Z * (p2 * (1 - p2) / n2) ** 0.5
    return max(0.0, p2 - half), min(1.0, p2 + half)

def wilson(k, n):
    p = k / n
    centre = (p + Z * Z / (2 * n)) / (1 + Z * Z / n)
    half = Z * (p * (1 - p) / n + Z * Z / (4 * n * n)) ** 0.5 / (1 + Z * Z / n)
    return centre - half, centre + half

def show(interval):
    return f"{100 * interval[0]:6.1f} to {100 * interval[1]:5.1f}"

for k, n in [(5, 5), (4, 5), (9, 12)]:
    print(f"{k}/{n}  wald {show(wald(k, n))} | adj {show(adjusted_wald(k, n))} | wilson {show(wilson(k, n))}")
# 5/5  wald  100.0 to 100.0 | adj   51.1 to 100.0 | wilson   56.6 to 100.0
# 4/5  wald   44.9 to 115.1 | adj   36.0 to  98.0 | wilson   37.6 to  96.4
# 9/12  wald   50.5 to  99.5 | adj   46.2 to  91.7 | wilson   46.8 to  91.1

def coverage(method, p, n):
    total = 0.0
    for k in range(n + 1):
        low, high = method(k, n)
        if low <= p <= high:
            total += comb(n, k) * p**k * (1 - p)**(n - k)
    return total

for p in [0.5, 0.8, 0.95]:
    print(p, round(coverage(wald, p, 10), 3), round(coverage(wilson, p, 10), 3))
# 0.5 0.891 0.979
# 0.8 0.886 0.967
# 0.95 0.4 0.914

seconds = [31, 35, 38, 42, 47, 55, 62, 71, 96, 240]
# 71.7 51.0 58.3

logs = [log(s) for s in seconds]
half = 2.262 * stdev(logs) / len(logs) ** 0.5
# 38 90

def sus(answers):
    if len(answers) != 10 or any(a not in (1, 2, 3, 4, 5) for a in answers):
        raise ValueError("SUS needs ten answers from 1 to 5")
    return 2.5 * sum(a - 1 if i % 2 == 0 else 5 - a for i, a in enumerate(answers))

# 100.0
# 50.0
# 50.0

responses = [
    [4, 2, 4, 1, 5, 2, 4, 2, 4, 2],
    [3, 3, 4, 2, 3, 2, 4, 3, 3, 3],
    [5, 1, 5, 1, 4, 1, 5, 1, 5, 2],
    [2, 4, 2, 3, 3, 4, 3, 4, 2, 4],
    [4, 2, 5, 2, 4, 2, 4, 1, 4, 2],
    [4, 2, 4, 3, 4, 2, 3, 2, 4, 2],
]
scores = [sus(r) for r in responses]
half = 2.571 * stdev(scores) / len(scores) ** 0.5      # t value, 5 degrees of freedom
# [80.0, 60.0, 95.0, 32.5, 80.0, 70.0]
# 69.6 46.9 92.2

def fisher_two_sided(k1, n1, k2, n2):
    total = k1 + k2
    def prob(x):
        return comb(n1, x) * comb(n2, total - x) / comb(n1 + n2, total)
    observed = prob(k1)
    lo, hi = max(0, total - n2), min(n1, total)
    return sum(prob(x) for x in range(lo, hi + 1) if prob(x) <= observed * (1 + 1e-9))

# 0.069
# 0.4

rng = random.Random(3)
population = [rng.choice([1, 2, 3, 4, 5]) for _ in range(20000)]
reply_chance = {1: 0.30, 2: 0.10, 3: 0.05, 4: 0.08, 5: 0.15}
replies = [score for score in population if rng.random() < reply_chance[score]]
# 3.01 2.51 2747

counts = Counter(replies)
for score in range(1, 6):
    print(score, "#" * round(counts[score] / 50))
# 1 ########################
# 2 #########
# 3 ####
# 4 ######
# 5 ############

def per_group(p1, p2, alpha=0.05, power=0.8):
    za = NormalDist().inv_cdf(1 - alpha / 2)
    zb = NormalDist().inv_cdf(power)
    variance = p1 * (1 - p1) + p2 * (1 - p2)
    return int((za + zb) ** 2 * variance / (p2 - p1) ** 2) + 1

# 3839 14749 36

def split_p(a, b):
    n = a + b
    z = (a - n / 2) / (n / 4) ** 0.5
    return 2 * (1 - NormalDist().cdf(abs(z)))

# 0.317 True
```

</details>

1. Give the Wilson interval for 7 of 10.
2. Score the SUS answers `[4,1,4,2,4,2,5,1,4,2]`.
3. Why report the median or geometric mean of task times?
4. Compute the sample size per group to detect 40% to 45%.
5. Rewrite "Do you agree our fast new app is better?" as neutral questions.
6. An experiment meant to split evenly shows 10,000 against 9,300 users. What do you do?

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(show(wilson(7, 10)))
   #   39.7 to  89.2
   ```
2. ```python no-run
   print(sus([4, 1, 4, 2, 4, 2, 5, 1, 4, 2]))
   # 82.5
   ```
3. A few very slow attempts pull the arithmetic mean far above the typical time.
4. ```python no-run
   print(per_group(0.40, 0.45))
   # 1531
   ```
5. "How would you rate the speed of the app?" and "Compared with the previous version, is this one worse, about the same or better?"
6. ```python no-run
   print(split_p(10000, 9300) < 0.001)
   # True
   ```
   Such a mismatch is very unlikely by chance. Find the cause before reading any results.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Running Usability Tests](01-running-usability-tests.md) · [Measuring Usability](02-measuring-usability.md)
