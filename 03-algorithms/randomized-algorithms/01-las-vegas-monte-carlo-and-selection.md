# Las Vegas, Monte Carlo and Randomised Selection

**Prerequisites:** [Merge sort and quicksort](../sorting/02-merge-sort-and-quicksort.md) (partitioning) and [probability, distributions and Bayes](../../00-foundations/math-for-cs/probability-distributions-and-bayes.md) (expected value, independent events).

## 1. In plain words

A teacher wants to know whether a class of 300 students did their homework. Checking everyone takes all afternoon. Checking 10 random students takes minutes, and if 30% of the class skipped it, the chance that all 10 spot checks miss every one of them is under 3%. A **randomised algorithm** makes random choices on purpose, and a clever choice of what to randomise makes bad inputs impossible to design in advance. An adversary cannot hand you "the worst input" if the worst case depends on dice they cannot see.

This lesson covers the two promises a randomised algorithm can make, then uses them to sort and to select.

## 2. Las Vegas and Monte Carlo

Two names, two promises (both are named after casinos, not after algorithms).

- A **Las Vegas** algorithm **always returns a correct answer**, but how long it takes depends on its random choices. You measure its **expected** running time.
- A **Monte Carlo** algorithm **always finishes in a bounded time**, but its answer may be **wrong with some small probability**. You measure its **error probability**.

A Las Vegas algorithm can be turned into a Monte Carlo one (stop after a time limit and give up), and a Monte Carlo algorithm with a fast correctness check can be turned into a Las Vegas one (repeat until the check passes). The best way to feel the difference is to solve the same tiny problem both ways: find the position of any `1` in an array where only 10% of the entries are `1`.

```python
import random
import math
from collections import Counter
from itertools import combinations, product

array = [1] * 20 + [0] * 180                                         # 10% ones
random.Random(1).shuffle(array)

def las_vegas_find(arr, rng):
    """Probe random positions until a 1 is found. Always right; the number of probes is random."""
    probes = 0
    while True:
        probes += 1
        i = rng.randrange(len(arr))
        if arr[i] == 1:
            return i, probes

def monte_carlo_find(arr, rng, max_probes):
    """Give up after max_probes. Fast and bounded, but may wrongly report 'none'."""
    for _ in range(max_probes):
        i = rng.randrange(len(arr))
        if arr[i] == 1:
            return i
    return None

rng = random.Random(2)
probe_counts = [las_vegas_find(array, rng)[1] for _ in range(2000)]
print(sum(probe_counts) / len(probe_counts), max(probe_counts))
# 10.4515 82

rng = random.Random(3)
trials = 5000
misses = sum(monte_carlo_find(array, rng, 10) is None for _ in range(trials))
print(misses / trials, 0.9 ** 10)
# 0.3574 0.3486784401000001
```

The Las Vegas version needs `1 / 0.1 = 10` probes on average (the expected value of a geometric distribution), with an occasional long unlucky run, but it never returns a wrong answer. The Monte Carlo version with 10 probes always stops, yet misses with probability `0.9^10`, about 35%. Raising the budget shrinks the error **exponentially**: each extra independent probe multiplies the failure chance by 0.9. This **amplification by repetition** is the single most useful trick with random algorithms, and it appears again in [Miller-Rabin and Karger's algorithm](03-randomised-testing-primality-and-cuts.md).

### 2.1 Amplifying a two-sided error by majority vote

The search above has **one-sided** error: a found `1` is certainly right, only "none" can be wrong. Some tests can be wrong in **either** direction. Then a single good answer proves nothing, but a **majority vote** over independent runs still helps, provided each run is right more than half of the time. The exact failure probability is a binomial sum:

```python
def majority_failure(p_correct, runs):
    """Probability that at most half of an odd number of independent runs are correct."""
    return sum(math.comb(runs, i) * p_correct ** i * (1 - p_correct) ** (runs - i) for i in range(runs // 2 + 1))

for runs in (1, 5, 21, 101):
    print(runs, f"{majority_failure(0.7, runs):.2g}", f"{majority_failure(0.5, runs):.2g}")
# 1 0.3 0.5
# 5 0.16 0.5
# 21 0.026 0.5
# 101 1.3e-05 0.5
```

With a 70% correct test the failure chance collapses as the number of runs grows. With a 50% test (a coin) it never moves: repetition amplifies an advantage, it cannot create one.

| Kind of error | How to combine runs | Failure after `k` independent runs |
|---------------|---------------------|------------------------------------|
| One-sided (one answer is certain) | believe the certain answer if it ever appears | at most `q^k`, where `q` is the failure chance of one run |
| Two-sided, better than a coin | majority vote | shrinks exponentially in `k`, more slowly |
| No better than a coin | nothing helps | stays at one half |

## 3. Randomised quicksort: no input is the worst input

Quicksort picks a **pivot**, splits the array into smaller and larger parts, and recurses (see [merge sort and quicksort](../sorting/02-merge-sort-and-quicksort.md)). If the pivot always lands near the middle, the work is about `n log n`. If it lands at an end every time, the parts have sizes `n-1` and `0`, and the work is about `n^2 / 2`. A fixed rule such as "use the first element" is a standing invitation: an already sorted array is exactly the bad case, and sorted data is very common in real systems.

The fix is to pick the pivot **uniformly at random**. Every element is equally likely to be the pivot, so about half of the time the pivot lands in the middle half of the sorted order and the split is reasonably balanced. No input can be bad on purpose, because the bad luck depends on the dice, not on the data. The expected number of comparisons is about `2 n ln n`, roughly `1.39 n log2 n`.

We count one comparison per element per partition (each element is compared once against the pivot):

```python
def quicksort(a, choose_pivot, counter):
    if len(a) <= 1:
        return a
    pivot = choose_pivot(a)
    counter[0] += len(a)                                             # each element is compared with the pivot once
    less = [x for x in a if x < pivot]
    equal = [x for x in a if x == pivot]
    more = [x for x in a if x > pivot]
    return quicksort(less, choose_pivot, counter) + equal + quicksort(more, choose_pivot, counter)

def comparisons(data, choose_pivot):
    counter = [0]
    result = quicksort(data, choose_pivot, counter)
    assert result == sorted(data)
    return counter[0]

n = 400
sorted_input = list(range(n))
first_pivot = lambda a: a[0]
print("first-element pivot on sorted input:", comparisons(sorted_input, first_pivot))
# first-element pivot on sorted input: 80199

runs = []
for seed in range(30):
    rng = random.Random(seed)
    runs.append(comparisons(sorted_input, lambda a: rng.choice(a)))
print("random pivot, 30 seeded runs: min", min(runs), "mean", round(sum(runs) / len(runs)), "max", max(runs))
# random pivot, 30 seeded runs: min 3601 mean 3916 max 4409
print("2 n ln n =", round(2 * n * math.log(n)), "and n(n+1)/2 =", n * (n + 1) // 2)
# 2 n ln n = 4793 and n(n+1)/2 = 80200
```

The fixed pivot does the full quadratic work on sorted input, while the random pivot needs about 3,900 comparisons on average (the formula `2 n ln n` is an asymptotic estimate and slightly overstates it for `n = 400`), the same order of magnitude on every run, because getting a very unlucky sequence of pivots is exponentially unlikely. The adversarial input did not change; only the algorithm's willingness to be predictable did. This is a **Las Vegas** algorithm: the output is always correctly sorted (the `assert` checks it), and only the running time varies.

## 4. Quickselect: the k-th smallest in expected linear time

**Selection** asks for the k-th smallest element, for example the median, without sorting everything. Think of finding the 50th tallest person in a crowd of 1000: you do not need the crowd in order. Pick a pivot, partition into smaller, equal and larger groups, then **throw away the side that cannot contain the answer** and continue with one side only. Sorting handles both sides; selection handles one, so with a random pivot the problem shrinks by a constant factor on average and the total is a geometric series: expected `O(n)`, a small multiple of `n`.

```python
def quickselect(a, k, rng, counter):
    """k-th smallest (0-based). Las Vegas: always correct, expected O(n) comparisons."""
    while True:
        pivot = rng.choice(a)
        counter[0] += len(a)
        less = [x for x in a if x < pivot]
        equal = [x for x in a if x == pivot]
        if k < len(less):
            a = less
        elif k < len(less) + len(equal):
            return pivot
        else:
            k -= len(less) + len(equal)
            a = [x for x in a if x > pivot]

rng = random.Random(5)
data = [rng.randrange(10_000) for _ in range(2001)]
expected = sorted(data)

ok = all(quickselect(data, k, random.Random(k), [0]) == expected[k] for k in range(0, 2001, 37))
print("matches sorted() for 55 values of k:", ok)
# matches sorted() for 55 values of k: True

for size in (1000, 2000, 4000, 8000):
    sample = [rng.randrange(10 ** 9) for _ in range(size)]
    counter = [0]
    quickselect(sample, size // 2, rng, counter)
    print(size, counter[0], round(counter[0] / size, 2))
# 1000 2100 2.1
# 2000 6125 3.06
# 4000 15560 3.89
# 8000 30729 3.84
```

The last column (comparisons per element) stays within a small constant as `n` doubles, which is what "linear" looks like in measurements. Each run is still random, so single values wander, but they wander around a constant. The worst case, with astronomically bad luck, is still `O(n^2)`.

### 4.1 Why duplicates need the middle group

The `equal` list is not decoration. If values equal to the pivot were sent to one side, an array of identical values would shrink by only the pivot each round, which is quadratic. With a three-way split it finishes in one round:

```python
counter = [0]
print(quickselect([7] * 5000, 2500, random.Random(0), counter), counter[0])
# 7 5000
```

One partition, 5,000 comparisons, done. Columns with few distinct values (status codes, ages, ratings) are common, so this case matters.

## 5. Median of medians: worst-case linear selection

Can we get a **guarantee** instead of an expectation? Yes: choose the pivot deliberately so that it is **provably in the middle 30% to 70%** of the data, never at an end. The classic recipe (Blum, Floyd, Pratt, Rivest and Tarjan, 1973):

1. Split the array into groups of **5**.
2. Find the median of each group (cheap: five elements).
3. Find the median of those medians **recursively** with the same algorithm. Call it the pivot.
4. Partition around that pivot and recurse into one side, as in quickselect.

**Why the pivot is good.** About half of the group medians are at most the pivot. Each of those groups has two more elements below its own median, so at least `3 * (n/10) = 3n/10` elements are `<=` the pivot. By the mirror argument at least `3n/10` elements are `>=` it. So whichever side we recurse into holds **at most `7n/10`** elements. The work satisfies

`T(n) <= T(n/5) + T(7n/10) + c n`

and because `1/5 + 7/10 = 9/10 < 1`, the recursion tree's total shrinks geometrically and `T(n) = O(n)`.

**Why groups of 5?** With groups of 3 the two subproblems would be `n/3` and `2n/3`, which add up to exactly `n`, and the recurrence is only `O(n log n)`. Five is the smallest odd group size that makes the sum drop below `n` (groups of 7 also work, and so do larger ones, with a bigger constant for the group sorting).

```python
def median_of_medians_select(a, k, counter):
    """k-th smallest (0-based) in worst-case O(n) time. Deterministic."""
    if len(a) <= 5:
        counter[0] += len(a)
        return sorted(a)[k]
    counter[0] += len(a)                                             # cost of sorting the small groups
    groups = [sorted(a[i:i + 5]) for i in range(0, len(a), 5)]
    medians = [g[len(g) // 2] for g in groups]
    pivot = median_of_medians_select(medians, len(medians) // 2, counter)
    counter[0] += len(a)                                             # cost of partitioning
    less = [x for x in a if x < pivot]
    equal = [x for x in a if x == pivot]
    if k < len(less):
        return median_of_medians_select(less, k, counter)
    if k < len(less) + len(equal):
        return pivot
    more = [x for x in a if x > pivot]
    return median_of_medians_select(more, k - len(less) - len(equal), counter)

rng = random.Random(8)
for trial in range(300):
    size = rng.randrange(1, 120)
    sample = [rng.randrange(40) for _ in range(size)]                # many duplicates on purpose
    k = rng.randrange(size)
    assert median_of_medians_select(sample, k, [0]) == sorted(sample)[k]
print("300 random tests passed")
# 300 random tests passed

for size in (1000, 2000, 4000, 8000):
    counter = [0]
    median_of_medians_select(list(range(size)), size // 2, counter)  # sorted input is no problem
    print(size, counter[0], round(counter[0] / size, 2))
# 1000 5892 5.89
# 2000 12205 6.1
# 4000 24922 6.23
# 8000 50508 6.31
```

The work per element stays flat even on sorted input, and it would on any input. The catch is that this constant (about 5 to 10 element visits per item, plus lots of list building) is much bigger than quickselect's. That is why real libraries do not use median of medians as their main routine. They use quickselect with a good pivot rule, and fall back to a guaranteed method only if the recursion goes badly: this hybrid is called **introselect** (C++ `std::nth_element` implementations commonly work this way, and NumPy's `partition` uses an introselect variant; check your version's documentation for details). Median of medians is the proof that worst-case linear selection **exists**, and a safety net.

## 6. What changes in real systems

- **Introselect and introsort** start with the fast randomised or heuristic pivot and switch to a guaranteed method if the recursion goes too deep.
- **In Python**, `sorted` uses Timsort, which is deterministic; `statistics.median` sorts; `heapq.nsmallest(k, data)` is a good choice when `k` is small.
- **Seeds:** log the seed of a randomised run so that a failure can be replayed. Use `secrets`, not `random`, when an attacker must not predict the choices.
- **Predictable randomness is not protection:** a pivot chosen by a generator with a known seed can be attacked just like a fixed pivot.

| Situation | Reach for |
|-----------|-----------|
| The k-th smallest, once | quickselect, not a full sort |
| The smallest 10 of a stream | a heap of size 10 |
| A hard worst-case time limit | median of medians or introselect |
| Many selections on unchanged data | sort once, then index |

## 7. Common mistakes

- Confusing the two promises: Las Vegas means correct with random time; Monte Carlo means bounded time with possible error.
- Calling it "randomised quicksort" and then using the first or last element as the pivot.
- Forgetting the equal group, which turns many duplicates into quadratic time.
- Quoting expected time as if it were a worst-case guarantee.
- Repeating a Monte Carlo test with the **same seed**: the runs are not independent and the error does not shrink.
- Writing a randomised test that fails one run in a thousand because the seed is not fixed.

## 8. Two real-world examples

*A dashboard showing median response time.* A monitoring job holds a large batch of latency values and needs only the middle one. Sorting them all does far more work than needed; a selection routine partitions until the middle position is settled.

*A service that sorts user-supplied data.* If the sort used a fixed pivot, someone could send a crafted list that makes every request quadratic and ties up the server. A random pivot, or a library sort with a worst-case guarantee, removes that lever.

## 9. Practice

1. Count the comparisons of the first-pivot quicksort on a **reverse-sorted** list of 300 numbers, and compare with the random-pivot average over 20 seeds.
2. Use quickselect to find the median of 1,001 seeded random integers and check it against `statistics.median`.
3. Estimate pi by Monte Carlo: sample points in the unit square and count how many fall inside the quarter circle. Try 100, 10,000 and 1,000,000 samples with a fixed seed.
4. A Monte Carlo test with one-sided error fails with probability at most `1/4`. How many independent runs push the failure chance below one in a million?
5. Turn the Monte Carlo search of section 2 into a Las Vegas one by retrying until it succeeds, and measure the average number of rounds with a budget of 10 probes.
6. Write `smallest_k(a, k, rng)` that returns the `k` smallest values in order, using one quickselect and then a sort of only those values.

<details>
<summary>Solutions</summary>

1. Reverse-sorted input is just as bad as sorted input for a first-element pivot.

```python
reverse_input = list(range(300, 0, -1))
print(comparisons(reverse_input, first_pivot))
# 45149
averages = []
for seed in range(20):
    r = random.Random(seed)
    averages.append(comparisons(reverse_input, lambda a: r.choice(a)))
print(round(sum(averages) / len(averages)), "average with a random pivot")
# 2755 average with a random pivot
```

2. The median of 1,001 values has index 500.

```python
import statistics
rng = random.Random(61)
values = [rng.randrange(100_000) for _ in range(1001)]
median = quickselect(values, 500, rng, [0])
print(median, statistics.median(values), median == statistics.median(values))
# 48182 48182 True
```

3. The fraction of points with `x*x + y*y <= 1` estimates `pi / 4`. The error shrinks roughly like `1 / sqrt(samples)`: 100 times more samples buys about 10 times less error.

```python
rng = random.Random(71)
for samples in (100, 10_000, 1_000_000):
    inside = sum(rng.random() ** 2 + rng.random() ** 2 <= 1 for _ in range(samples))
    estimate = 4 * inside / samples
    print(samples, round(estimate, 4), "error", round(abs(estimate - math.pi), 4))
# 100 3.4 error 0.2584
# 10000 3.116 error 0.0256
# 1000000 3.1408 error 0.0008
```

4. Solve `(1/4)^k < 10^-6`.

```python
print(math.ceil(math.log(10 ** -6) / math.log(1 / 4)))
# 10
```

5. Each round succeeds with probability `1 - 0.9^10`, so the expected number of rounds is its reciprocal.

```python
rng = random.Random(72)
def rounds_until_found():
    rounds = 1
    while monte_carlo_find(array, rng, 10) is None:
        rounds += 1
    return rounds
print(sum(rounds_until_found() for _ in range(2000)) / 2000, round(1 / (1 - 0.9 ** 10), 3))
# 1.5465 1.535
```

6. Find the k-th smallest, keep what is below it, and top up with copies of it.

```python
def smallest_k(a, k, rng):
    if k == 0:
        return []
    kth = quickselect(a, k - 1, rng, [0])
    below = sorted(x for x in a if x < kth)
    return below + [kth] * (k - len(below))

print(smallest_k([9, 4, 7, 4, 1, 8], 3, random.Random(1)))
# [1, 4, 4]
```

</details>

## 10. Check yourself

1. What is the difference between a Las Vegas and a Monte Carlo algorithm?
2. When can you turn one kind into the other?
3. Why does a random pivot make quicksort's running time independent of the input order?
4. Why does quickselect run in expected linear time when sorting needs `n log n`?
5. In median of medians, why groups of 5, and why is the result `O(n)`?
6. Why do real libraries prefer introselect to pure median of medians?
7. When does majority voting reduce error, and when is it useless?

<details>
<summary>Answers</summary>

1. Las Vegas is always correct with random running time (randomised quicksort, quickselect). Monte Carlo has bounded running time and a small chance of a wrong answer (the bounded probe search, Miller-Rabin).
2. Las Vegas becomes Monte Carlo by stopping after a time limit. Monte Carlo becomes Las Vegas when there is a fast correctness check, by repeating until it passes.
3. The pivot is chosen by coin flips, not by position, so the splits depend on the dice. Expected comparisons are about `2 n ln n` for every input of distinct values.
4. It discards one side and continues with the other, so the work is a geometric series totalling `O(n)`; sorting must handle both sides.
5. The median of the group medians has at least about `3n/10` elements on each side, so the recursive call is on at most about `7n/10`. Since `1/5 + 7/10 < 1` the total is linear; groups of 3 give `1/3 + 2/3 = 1`, which is not enough.
6. Its constant factor is much larger. Introselect is fast in the usual case and keeps a guarantee as a fallback.
7. When each independent run is correct with probability above one half. At exactly one half the vote is itself a coin flip.

</details>

[Back to Algorithms](../README.md)
