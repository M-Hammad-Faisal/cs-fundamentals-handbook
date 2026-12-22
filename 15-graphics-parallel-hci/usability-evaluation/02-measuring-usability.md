# Measuring Usability: Success Rates, SUS, Surveys And A/B Tests

**Prerequisites:** [Statistics for programmers](../../00-foundations/math-for-cs/statistics-for-programmers.md) (confidence intervals, p-values), [Running usability tests](01-running-usability-tests.md).

## 1. In plain words

Toss a coin five times and get four heads: you would not declare the coin unfair. Usability numbers from a few people are the same. Every measure needs its **uncertainty** beside it.

## 2. Success rate with a confidence interval

The simple formula `p ± 1.96 * sqrt(p(1-p)/n)` (the "Wald" interval) behaves badly for small `n`. The **Wilson** interval and the **adjusted Wald** interval (add `z*z/2` successes and `z*z/2` failures, then use the Wald formula) behave much better.

```python
from statistics import NormalDist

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
```

Wald claims certainty from 5 out of 5 and goes above 100% for 4 out of 5. Report like this: "4 of 5 completed the task (95% interval about 38% to 96%)".

### Checking that the interval does its job

"95%" should mean the interval contains the truth in about 95% of studies. We can compute that exactly by summing the binomial probability of each possible result.

```python
from math import comb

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
```

With 10 participants and a true rate of 95%, the Wald "95%" interval is right only 40% of the time.

## 3. Task time

Times are usually **skewed**: most people are quick, a few take very long. The mean is dragged upwards. The median or the **geometric mean** (the mean of the logarithms, converted back) usually describes the typical person better for small samples.

```python
from math import exp, log
from statistics import mean, median, stdev

seconds = [31, 35, 38, 42, 47, 55, 62, 71, 96, 240]
print(round(mean(seconds), 1), median(seconds), round(exp(mean(map(log, seconds))), 1))
# 71.7 51.0 58.3
```

For an interval, work on the logarithms and use the **t distribution**, which widens intervals for small samples. The standard library has no t table, so we type in the value for 9 degrees of freedom (2.262).

```python
logs = [log(s) for s in seconds]
half = 2.262 * stdev(logs) / len(logs) ** 0.5
print(round(exp(mean(logs) - half)), round(exp(mean(logs) + half)))
# 38 90
```

Decide in advance how to treat failed attempts. Usually time is reported for successful tasks only, alongside the success rate; otherwise giving up quickly looks like efficiency.

## 4. The System Usability Scale

SUS was introduced by John Brooke. After using the system, each person rates ten statements from 1 to 5. Odd-numbered statements are worded positively and even-numbered ones negatively.

| Item | Short form of the statement |
|---|---|
| 1 | I would use this often |
| 2 | Unnecessarily complex |
| 3 | Easy to use |
| 4 | I would need technical support |
| 5 | Functions well integrated |
| 6 | Too much inconsistency |
| 7 | Most people would learn it quickly |
| 8 | Cumbersome to use |
| 9 | I felt confident |
| 10 | Much to learn before I could get going |

The table paraphrases; use the original wording in a real study.

```python
def sus(answers):
    if len(answers) != 10 or any(a not in (1, 2, 3, 4, 5) for a in answers):
        raise ValueError("SUS needs ten answers from 1 to 5")
    return 2.5 * sum(a - 1 if i % 2 == 0 else 5 - a for i, a in enumerate(answers))

print(sus([5, 1, 5, 1, 5, 1, 5, 1, 5, 1]))
print(sus([3] * 10))
print(sus([5] * 10))
# 100.0
# 50.0
# 50.0
```

Someone who ticks 5 everywhere scores 50, because the negative items cancel the positive ones. Check for such patterns.

```python
responses = [
    [4, 2, 4, 1, 5, 2, 4, 2, 4, 2],
    [3, 3, 4, 2, 3, 2, 4, 3, 3, 3],
    [5, 1, 5, 1, 4, 1, 5, 1, 5, 2],
    [2, 4, 2, 3, 3, 4, 3, 4, 2, 4],
    [4, 2, 5, 2, 4, 2, 4, 1, 4, 2],
    [4, 2, 4, 3, 4, 2, 3, 2, 4, 2],
]
scores = [sus(r) for r in responses]
print(scores)
half = 2.571 * stdev(scores) / len(scores) ** 0.5      # t value, 5 degrees of freedom
print(round(mean(scores), 1), round(mean(scores) - half, 1), round(mean(scores) + half, 1))
# [80.0, 60.0, 95.0, 32.5, 80.0, 70.0]
# 69.6 46.9 92.2
```

With six people the interval runs from about 47 to 92: too wide to claim anything about an average. SUS is not a percentage, single items are not meant to be read as separate scales, and the score does not say what to fix.

## 5. Comparing two designs with small samples

Suppose 11 of 12 succeed with design B and 6 of 12 with design A. **Fisher's exact test** asks: if the design made no difference, how likely is a split at least this lopsided? It works for small counts.

```python
def fisher_two_sided(k1, n1, k2, n2):
    total = k1 + k2
    def prob(x):
        return comb(n1, x) * comb(n2, total - x) / comb(n1 + n2, total)
    observed = prob(k1)
    lo, hi = max(0, total - n2), min(n1, total)
    return sum(prob(x) for x in range(lo, hi + 1) if prob(x) <= observed * (1 + 1e-9))

print(round(fisher_two_sided(11, 12, 6, 12), 3))
print(round(fisher_two_sided(9, 12, 6, 12), 3))
# 0.069
# 0.4
```

Even 92% against 50% does not pass the usual 0.05 line with 12 per group. That is not proof of no difference; the study is too small to say. Report the difference and its uncertainty, and combine it with what you observed.

**Within-subjects** (each person tries both) needs fewer people but must rotate the order. **Between-subjects** (different people for each) avoids learning effects but needs more people.

## 6. Surveys

A survey collects what people **say**, not what they do.

| Problem | Example | Better |
|---|---|---|
| Leading | "How much do you love the new design?" | "How would you rate the new design?" |
| Double-barrelled | "Is it fast and clear?" | ask two questions |
| Vague period | "Do you use it often?" | "How many days last week did you use it?" |
| Unbalanced scale | good, very good, excellent | equal positive and negative options |
| Agreeing habit | all statements positive | mix directions, as SUS does |

Who answers matters as much as how many. If mostly frustrated or delighted users reply, the result is biased, and a bigger sample does not repair it.

```python
import random

rng = random.Random(3)
population = [rng.choice([1, 2, 3, 4, 5]) for _ in range(20000)]
reply_chance = {1: 0.30, 2: 0.10, 3: 0.05, 4: 0.08, 5: 0.15}
replies = [score for score in population if rng.random() < reply_chance[score]]
print(round(mean(population), 2), round(mean(replies), 2), len(replies))
# 3.01 2.51 2747
```

Thousands of replies still give the wrong average. For single ratings on an ordered scale, show the distribution and the median as well as any mean.

```python
from collections import Counter

counts = Counter(replies)
for score in range(1, 6):
    print(score, "#" * round(counts[score] / 50))
# 1 ########################
# 2 #########
# 3 ####
# 4 ######
# 5 ############
```

## 7. A/B tests

An A/B test randomly shows one of two versions to live users and compares one chosen metric. The mechanics (null hypothesis, p-values, why not to peek) are in [the statistics lesson](../../00-foundations/math-for-cs/statistics-for-programmers.md); here are the usability points.

Plan the sample size first. This standard normal approximation assumes a two-sided 5% test with 80% power.

```python
def per_group(p1, p2, alpha=0.05, power=0.8):
    za = NormalDist().inv_cdf(1 - alpha / 2)
    zb = NormalDist().inv_cdf(power)
    variance = p1 * (1 - p1) + p2 * (1 - p2)
    return int((za + zb) ** 2 * variance / (p2 - p1) ** 2) + 1

print(per_group(0.10, 0.12), per_group(0.10, 0.11), per_group(0.50, 0.80))
# 3839 14749 36
```

Halving the difference you want to detect roughly quadruples the traffic needed. Only very large effects show up with a few dozen people.

Check that the split is what you asked for. A **sample ratio mismatch** suggests a bug, such as one version crashing before it logs.

```python
def split_p(a, b):
    n = a + b
    z = (a - n / 2) / (n / 4) ** 0.5
    return 2 * (1 - NormalDist().cdf(abs(z)))

print(round(split_p(5050, 4950), 3), split_p(5300, 4700) < 0.001)
# 0.317 True
```

An A/B test says **which** version did better on the metric, not **why**, and a metric can be won by a worse experience (more clicks because people are lost). Watch a **guardrail metric** too, such as errors or cancellations.

## 8. What changes in real systems

- Define each metric precisely in code: when does a task start and end?
- Log attempts that fail or are abandoned, not only successes.
- Respect consent and privacy rules for analytics.
- Returning users may react to **change itself** at first; run long enough to see past novelty, and cover full weekly cycles.
- Track the same tasks and questionnaire across releases to see trends.

## 9. Common mistakes

- Percentages without counts.
- Using the Wald interval on tiny samples.
- Averaging times that include abandoned tasks.
- Calling a SUS score a percentage.
- Reading "not significant" as "the same".
- Trying many metrics and reporting the one that moved.

## 10. Two real-world examples (illustrative)

**Example 1: A perfect pilot.** Five of five testers completed a new sign-up, and the team announced 100% success. The interval reaches down to about 57%, and after release many first-time users struggled with a step the testers, all experienced, took for granted.

**Example 2: More clicks, unhappier users.** A redesign increased clicks on help links. Read alone it looked like engagement; session observation showed people could no longer find the answer on the main page.

## 11. Practice

1. Give the Wilson interval for 7 of 10.
2. Score the SUS answers `[4,1,4,2,4,2,5,1,4,2]`.
3. Why report the median or geometric mean of task times?
4. Compute the sample size per group to detect 40% to 45%.
5. Rewrite "Do you agree our fast new app is better?" as neutral questions.
6. An experiment meant to split evenly shows 10,000 against 9,300 users. What do you do?

<details>
<summary>Solutions</summary>

1. ```python
   print(show(wilson(7, 10)))
   #   39.7 to  89.2
   ```
2. ```python
   print(sus([4, 1, 4, 2, 4, 2, 5, 1, 4, 2]))
   # 82.5
   ```
3. A few very slow attempts pull the arithmetic mean far above the typical time.
4. ```python
   print(per_group(0.40, 0.45))
   # 1531
   ```
5. "How would you rate the speed of the app?" and "Compared with the previous version, is this one worse, about the same or better?"
6. ```python
   print(split_p(10000, 9300) < 0.001)
   # True
   ```
   Such a mismatch is very unlikely by chance. Find the cause before reading any results.

</details>

## 12. Check yourself

1. Why is the Wald interval poor for small samples?
2. What does a 95% confidence interval promise?
3. How are odd and even SUS items scored?
4. Why might a large survey still be wrong?
5. When is Fisher's exact test useful?
6. What is a sample ratio mismatch?
7. What can an A/B test not tell you?
8. Why exclude or separate failed attempts from task time?

<details>
<summary>Answers</summary>

1. It can give zero width or go outside 0 to 100%, and often covers the truth far less than promised.
2. The method captures the true value in about 95% of repeated studies.
3. Odd: answer minus 1. Even: 5 minus answer. The sum is multiplied by 2.5.
4. The people who reply may differ from the people you care about.
5. For comparing success counts from small groups.
6. An observed traffic split that differs from the planned one by more than chance explains.
7. Why one version did better.
8. A quick surrender would otherwise look like fast performance.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
