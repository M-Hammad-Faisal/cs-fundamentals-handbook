# Trade-off analysis and the limits of scoring

**Prerequisites:** [Quality scenarios and availability arithmetic](01-scenarios-and-availability.md).

## 1. In plain words

Choosing a design is like choosing a flat. One is cheap but far away, another is close but small. No flat wins on everything, so you decide what you care about most. A **trade-off** means that improving one quality costs you another: copies of data improve read speed and availability but make writes and consistency harder.

A scoring table helps a group talk. It does not make the decision, and this lesson shows exactly how it can mislead.

## 2. Gates before scores

Some requirements are not negotiable: a legal rule, a budget ceiling, a latency limit. These are **gates**. An option that fails a gate is out, however well it scores elsewhere.

The three options below are for one shop's order system. Scores run from 1 (poor) to 5 (good) and are team judgements.

```python
options = {
    "monolith":         {"simplicity": 5, "scalability": 2, "change_speed": 3, "monthly_cost": 900,  "p99_ms": 300},
    "modular monolith": {"simplicity": 4, "scalability": 3, "change_speed": 4, "monthly_cost": 1100, "p99_ms": 320},
    "microservices":    {"simplicity": 1, "scalability": 5, "change_speed": 4, "monthly_cost": 3200, "p99_ms": 450},
}

gates = {"monthly_cost": 3500, "p99_ms": 500}      # upper limits

def passing(options, gates):
    return [name for name, o in options.items()
            if all(o[key] <= limit for key, limit in gates.items())]

print(passing(options, gates))
# ['monolith', 'modular monolith', 'microservices']
print(passing(options, {"monthly_cost": 2000, "p99_ms": 500}))
# ['monolith', 'modular monolith']
```

## 3. The weighted scoring matrix

Give each criterion a weight that adds up to 1, multiply, and add.

```python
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
```

The table looks objective. It is not: both the scores and the weights are opinions written as numbers.

## 4. Sensitivity: how fragile is the winner?

Change the weights and watch. Suppose growth becomes the main worry:

```python
growth = {"simplicity": 0.1, "scalability": 0.6, "change_speed": 0.3}
for score, name in ranking(options, growth):
    print(f"{score:.2f} {name}")
# 4.30 microservices
# 3.40 modular monolith
# 2.60 monolith
```

Rather than try weights by hand, sample many and count how often each option wins. The seed makes the run repeatable.

```python
import random

def win_share(options, trials=10_000, seed=1):
    rng = random.Random(seed)
    wins = dict.fromkeys(options, 0)
    for _ in range(trials):
        raw = [rng.random() for _ in CRITERIA]
        w = {c: r / sum(raw) for c, r in zip(CRITERIA, raw)}
        wins[max(options, key=lambda n: total(options[n], w))] += 1
    return {n: round(k / trials, 2) for n, k in wins.items()}

print(win_share(options))
# {'monolith': 0.17, 'modular monolith': 0.5, 'microservices': 0.34}
```

If one option wins under nearly all weights, stop arguing about weights. If the winner flips, the weights are the real decision, so discuss those with whoever owns the priority.

## 5. Dominance: the one firm conclusion

Option A **dominates** B if A is at least as good on every criterion and better on one. No choice of positive weights can then prefer B.

```python
def dominates(a, b):
    return all(a[c] >= b[c] for c in CRITERIA) and any(a[c] > b[c] for c in CRITERIA)

def dominated(options):
    return sorted(name for name, o in options.items()
                  if any(dominates(other, o) for other in options.values()))

print(dominated(options))
# []
options_plus = options | {"tangled monolith": {"simplicity": 3, "scalability": 2, "change_speed": 2}}
print(dominated(options_plus))
# ['tangled monolith']
```

Remove dominated options early. Everything left is a genuine trade-off.

## 6. Limit: adding an option can reorder the rest

Teams often rescale raw measures to the range 0 to 1 ("min-max"). The result then depends on which options happen to be in the table.

```python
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

print(min_max_scores(two, (0.55, 0.45)))
# {'A': 0.55, 'B': 0.45}
print(min_max_scores(three, (0.55, 0.45)))
# {'A': 0.55, 'B': 0.78, 'C': 0.338}
```

With two options A beats B. Adding C, which nobody would pick, makes B beat A. This is called **rank reversal**. Fixed scales agreed in advance ("5 means under 200 ms") avoid it.

## 7. Limit: ordinal scores are not quantities

A 1-to-5 score says that 4 is better than 2, not that it is twice as good. Another scale that keeps the same order is equally valid, and it can change the winner.

```python
stretch = {1: 1, 2: 2, 3: 3, 4: 4, 5: 9}     # same order, different gaps

stretched = {n: {c: stretch[o[c]] for c in CRITERIA} for n, o in options.items()}
print(ranking(options, weights)[0][1])
# modular monolith
print(ranking(stretched, weights)[0][1])
# monolith
```

## 8. Sensitivity points, trade-off points and what to write down

The Software Engineering Institute's **ATAM** (Architecture Tradeoff Analysis Method) gives useful vocabulary:

| Term | Meaning | Example |
|------|---------|---------|
| Sensitivity point | A decision that strongly affects one quality | Cache lifetime affects freshness |
| Trade-off point | A decision that affects several qualities in opposite directions | Synchronous replication: safer data, slower writes |
| Risk | A decision that may cause a problem | One shared database for all teams |

After the discussion, record what was chosen, what was given up and what would make you reconsider. See [views and decision records](../views-and-decision-records/README.md).

### Uncertain scores, not only uncertain weights

The scores are guesses too. Suppose each may be wrong by one point. Jitter them all and count wins again, this time keeping the agreed weights.

```python
def win_share_noisy(options, weights, trials=10_000, seed=2):
    rng = random.Random(seed)
    wins = dict.fromkeys(options, 0)
    for _ in range(trials):
        noisy = {n: {c: min(5, max(1, o[c] + rng.choice((-1, 0, 1)))) for c in CRITERIA}
                 for n, o in options.items()}
        wins[max(noisy, key=lambda n: total(noisy[n], weights))] += 1
    return {n: round(k / trials, 2) for n, k in wins.items()}

print(win_share_noisy(options, weights))
# {'monolith': 0.33, 'modular monolith': 0.63, 'microservices': 0.04}
```

The favourite still leads, but it now loses in more than one trial out of three. Ties go to the option listed first, which slightly favours it: one more reason to read small differences as "undecided". When the share is this spread out, spend your effort on evidence for the scores that differ most, not on a second decimal place.

## 9. What changes in real systems

- Scores are cheap; evidence is better. A two-day prototype or load test replaces a guess about `p99_ms`.
- Reversibility matters. A choice that is cheap to undo deserves less analysis than a data store you will keep for years.
- "Do nothing" and "buy it" are options and belong in the table.
- Cost includes people: on-call load, learning time and hiring, not only the monthly bill.

In short: apply gates, drop dominated options, test how fragile the result is, then decide and write down why.

## Common mistakes

- Adjusting weights until the favourite wins, then calling the result objective.
- Treating a difference of 0.1 between totals as meaningful.
- Letting a strong score hide a failed must-have.
- Listing only options the author can defend, plus one obvious straw man.
- Recording the winner but not the assumptions it depends on.

## Two real-world examples

**Choosing a message broker (illustrative).** A matrix puts two products within a few hundredths of each other. The team notices that one already runs in production and people know how to operate it. That fact, not the total, settles it, and they write it down as the reason.

**Splitting a reporting service (illustrative).** Weighted scores favour a new service. A gate check shows the data must stay in one region and the proposed managed tool is not offered there, so the option is removed before any argument about weights.

## Practice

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

## Check yourself

1. What is the difference between a gate and a weighted criterion?
2. What does a sensitivity analysis tell you?
3. What does it mean for one option to dominate another?
4. What is rank reversal?
5. Why are 1-to-5 scores risky to add up?
6. What is a trade-off point?
7. What should be recorded after the decision?

<details><summary>Answers</summary>

1. A gate is pass or fail; a criterion can be outweighed by others.
2. Whether the winner survives reasonable changes to weights or scores.
3. It is no worse on every criterion and better on at least one.
4. Adding or removing an option changes the order of the others.
5. They give order only; the size of the gaps is an assumption.
6. A decision that helps one quality and harms another.
7. The choice, the alternatives, what was given up, the assumptions and when to revisit.

</details>

[Back to Software Architecture](../README.md)
