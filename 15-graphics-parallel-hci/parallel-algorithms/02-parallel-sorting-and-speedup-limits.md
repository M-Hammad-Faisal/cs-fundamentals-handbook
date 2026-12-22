# Parallel Merge Sort, Sorting Networks And The Limits Of Speed-up

**Prerequisites:** [work, span, map, reduce and scan](01-work-span-map-reduce-scan.md), [merge sort and quicksort](../../03-algorithms/sorting/02-merge-sort-and-quicksort.md). **You will learn:** why the obvious parallel merge sort disappoints, how to parallelise the merge, how **sorting networks** work, and what **Amdahl** and **Gustafson** say about speed-up.

## 1. In plain words

Merge sort splits a list in half, sorts each half, then merges. The two halves do not touch each other, so two people can sort them at once. The catch is the last step: one person still has to merge the two big piles, card by card, while everyone else watches.

This lesson counts **comparisons** (work) and **rounds or dependent comparisons** (span), with no timing.

## 2. Parallel sorting of halves, sequential merge

We model the two recursive calls as running side by side: their work **adds**, but their span is the **larger** of the two. The merge then adds its own comparisons to both.

```python
import random

def merge(left, right):
    out, i, j, comps = [], 0, 0, 0
    while i < len(left) and j < len(right):
        comps += 1
        if right[j] < left[i]:
            out.append(right[j]); j += 1
        else:
            out.append(left[i]); i += 1
    return out + left[i:] + right[j:], comps

def msort_simple(a):
    if len(a) <= 1:
        return a, 0, 0
    mid = len(a) // 2
    left, w1, s1 = msort_simple(a[:mid])
    right, w2, s2 = msort_simple(a[mid:])
    out, c = merge(left, right)
    return out, w1 + w2 + c, max(s1, s2) + c

rng = random.Random(7)
for n in (256, 1024, 4096, 16384):
    data = [rng.random() for _ in range(n)]
    out, w, s = msort_simple(data)
    assert out == sorted(data)
    print(n, w, s, round(w / s, 1))
# 256 1731 501 3.5
# 1024 8948 2032 4.4
# 4096 43997 8177 5.4
# 16384 208650 32748 6.4
```

The last column is the parallelism. It grows very slowly, roughly like `log n`. The span is dominated by the merges on the longest path: about `n + n/2 + n/4 + ...`, which is close to `2n`.

## 3. Parallel merge

To merge sorted lists `A` and `B` in parallel:

1. Take the **middle** element `x` of the longer list.
2. **Binary search** for `x` in the other list.
3. Now `x` has a known final position. Everything before it can be merged independently of everything after it.

```python
def lower_bound(a, x):
    lo, hi, comps = 0, len(a), 0
    while lo < hi:
        mid = (lo + hi) // 2
        comps += 1
        if a[mid] < x:
            lo = mid + 1
        else:
            hi = mid
    return lo, comps

def pmerge(a, b):
    if len(a) < len(b):
        a, b = b, a
    if not a:
        return [], 0, 0
    i = len(a) // 2
    j, c = lower_bound(b, a[i])
    left, w1, s1 = pmerge(a[:i], b[:j])
    right, w2, s2 = pmerge(a[i + 1:], b[j:])
    return left + [a[i]] + right, w1 + w2 + c, max(s1, s2) + c

print(pmerge([2, 5, 8, 9, 14], [1, 3, 10])[0])
# [1, 2, 3, 5, 8, 9, 10, 14]
```

Taking the middle of the longer list guarantees that neither side is bigger than three quarters of the total, so the recursion depth is logarithmic. Each level costs one binary search, giving a merge span of about `log^2 n`.

```python
def msort_parallel(a):
    if len(a) <= 1:
        return a, 0, 0
    mid = len(a) // 2
    left, w1, s1 = msort_parallel(a[:mid])
    right, w2, s2 = msort_parallel(a[mid:])
    out, w3, s3 = pmerge(left, right)
    return out, w1 + w2 + w3, max(s1, s2) + s3

rng = random.Random(7)
for n in (256, 1024, 4096, 16384):
    data = [rng.random() for _ in range(n)]
    out, w, s = msort_parallel(data)
    assert out == sorted(data)
    print(n, w, s, round(w / s, 1))
# 256 1779 114 15.6
# 1024 9433 206 45.8
# 4096 46630 345 135.2
# 16384 222616 535 416.1
```

Compare with section 2: the work is in the same range, while the span now grows like `log^3 n`, so the parallelism keeps climbing. At small sizes the gain is modest, which is why real libraries use a sequential merge sort below a grain size.

| Version | Work | Span |
|---------|------|------|
| Sequential merge sort | `n log n` | `n log n` |
| Parallel halves, sequential merge | `n log n` | `n` |
| Parallel halves, parallel merge | `n log n` | `log^3 n` |

(Better merges exist that reduce the span further; this one is the easiest to follow.)

## 4. Sorting networks

A **sorting network** is a fixed list of **compare-exchange** steps: look at positions `i` and `j`, and swap if they are out of order. The positions compared never depend on the data. That makes a network perfect for hardware and graphics processors, where every worker follows the same script.

Comparisons that share no position can run in the same round.

```python
def run_network(values, rounds):
    a = list(values)
    for r in rounds:
        for i, j in r:
            if a[i] > a[j]:
                a[i], a[j] = a[j], a[i]
    return a

four = [[(0, 1), (2, 3)], [(0, 2), (1, 3)], [(1, 2)]]
a = [4, 3, 2, 1]
for r in four:
    a = run_network(a, [r])
    print(r, a)
# [(0, 1), (2, 3)] [3, 4, 1, 2]
# [(0, 2), (1, 3)] [1, 2, 3, 4]
# [(1, 2)] [1, 2, 3, 4]
```

Five comparisons, three rounds, for any input of length 4.

### The zero-one principle

How do you know a network is correct? The **zero-one principle** says: if a comparison network sorts every input made of 0s and 1s, it sorts every input. So for width `n` you need only `2^n` tests, not `n!` orderings.

```python
from itertools import product

def is_sorting_network(n, rounds):
    return all(run_network(bits, rounds) == sorted(bits) for bits in product((0, 1), repeat=n))

print(is_sorting_network(4, four))
# True
print(is_sorting_network(4, four[:2]))
# False
```

### Odd-even transposition sort

The simplest network: alternate between comparing pairs starting at even and at odd positions. It is bubble sort arranged in rounds, and `n` rounds are enough.

```python
def odd_even(n, rounds=None):
    rounds = n if rounds is None else rounds
    return [[(i, i + 1) for i in range(r % 2, n - 1, 2)] for r in range(rounds)]

net = odd_even(8)
print(len(net), sum(len(r) for r in net), is_sorting_network(8, net))
# 8 28 True
print(is_sorting_network(8, odd_even(8, 7)))
# False
```

### Bitonic sort

A **bitonic** sequence rises and then falls (or a rotation of that). Bitonic sort builds such sequences and merges them with very regular compare-exchanges. It needs a power-of-two width in its basic form.

```python
def bitonic_network(n):
    rounds = []
    size = 2
    while size <= n:
        rounds.append([(start + k, start + size - 1 - k)          # mirror step
                       for start in range(0, n, size) for k in range(size // 2)])
        half = size // 4
        while half:
            rounds.append([(start + k, start + k + half)          # half cleaners
                           for start in range(0, n, 2 * half) for k in range(half)])
            half //= 2
        size *= 2
    return rounds

for n in (8, 16):
    net = bitonic_network(n)
    print(n, "rounds", len(net), "comparisons", sum(len(r) for r in net), is_sorting_network(n, net))
# 8 rounds 6 comparisons 24 True
# 16 rounds 10 comparisons 80 True
print(run_network([6, 1, 7, 3, 8, 2, 5, 4], bitonic_network(8)))
# [1, 2, 3, 4, 5, 6, 7, 8]
```

| Width | Network | Rounds | Comparisons |
|-------|---------|--------|-------------|
| 8 | odd-even transposition | 8 | 28 |
| 8 | bitonic | 6 | 24 |
| 16 | odd-even transposition | 16 | 120 |
| 16 | bitonic | 10 | 80 |

Check the odd-even row for width 16 yourself:

```python
net = odd_even(16)
print(len(net), sum(len(r) for r in net))
# 16 120
```

In general odd-even transposition uses `n` rounds and `n(n-1)/2` comparisons. Bitonic sort uses `log n (log n + 1) / 2` rounds and about `n log^2 n / 4` comparisons. That is more work than merge sort, traded for a fixed, regular pattern.

## 5. Amdahl and Gustafson

The [computer architecture lesson](../../00-foundations/computer-architecture/02-a-tiny-cpu-assembly-and-pipelining.md) introduces Amdahl's law. In short, if a fraction `p` of a job can be split over `n` workers:

- **Amdahl** (the job size is fixed): speed-up `= 1 / ((1 - p) + p / n)`.
- **Gustafson** (the job grows to fill the machine, and `p` is measured on the parallel run): speed-up `= (1 - p) + p * n`.

```python
def amdahl(p, n):
    return 1 / ((1 - p) + p / n)

def gustafson(p, n):
    return (1 - p) + p * n

for n in (4, 16, 256):
    print(n, round(amdahl(0.95, n), 2), round(gustafson(0.95, n), 2))
# 4 3.48 3.85
# 16 9.14 15.25
# 256 18.62 243.25
```

They do not contradict each other. They answer different questions: "How much sooner does *this* job finish?" and "How much *bigger* a job can I finish in the same time?" Note that the two `p` values are measured differently, so one number cannot simply be plugged into both for the same program.

Amdahl is a special case of the span law: the serial part is a chain that no number of processors can shorten.

## 6. What changes in real systems

- Communication costs: moving data between cores or machines can outweigh the arithmetic.
- **Load imbalance:** a round ends only when its slowest worker finishes. **Work stealing** lets idle workers take tasks from busy ones.
- Graphics processors often use radix sort or merge-based sorts for large inputs; bitonic sorting networks are used on them too.
- Speed-up can fall as processors are added, when they queue for the same lock or memory.

## 7. Common mistakes

- Parallelising the recursive calls of merge sort and expecting an `n`-fold gain while the merge stays sequential.
- Spawning a new task for every tiny subproblem.
- Testing a sorting network on a few random inputs instead of all 0 and 1 inputs.
- Running two compare-exchanges that share a position in the same round.
- Quoting an Amdahl figure as if it included communication costs. It does not.

## 8. Two real-world examples (illustrative)

- **Database query (illustrative).** A large sort is split into chunks sorted on separate cores, then merged. If the final merge is single threaded, it sets the floor on the query time, so the engine partitions the key range and merges each range separately.
- **Median filter on a camera chip (illustrative).** Each pixel needs the median of a 3 by 3 neighbourhood. A small fixed network of compare-exchanges does this with no branching on the data, which suits hardware.

## 9. Practice

1. Two recursive calls have (work, span) of (50, 8) and (70, 12), and the combine step is sequential with cost 10. Give the total work and span.
2. In `pmerge`, why is the middle taken from the longer list?
3. Apply the four-wire network to `[9, 2, 7, 1]` and give the list after each round.
4. How many 0 and 1 inputs must be checked to verify a 10-wide network? How many orderings of 10 distinct values are there?
5. A job is 80 percent parallel. What is Amdahl's speed-up on 4 processors, and its limit?
6. With 64 processors and `p = 0.9` measured on the parallel run, what is Gustafson's speed-up?

<details>
<summary>Solutions</summary>

1. Work `50 + 70 + 10 = 130`. Span `max(8, 12) + 10 = 22`.
2. It ensures each subproblem holds at most about three quarters of the elements, so the depth stays logarithmic.
3. After round 1: `[2, 9, 1, 7]`. After round 2: `[1, 7, 2, 9]`. After round 3: `[1, 2, 7, 9]`.
4. `2^10 = 1024` inputs, against `10! = 3628800` orderings.
5. `1 / (0.2 + 0.8 / 4) = 2.5`; the limit is `1 / 0.2 = 5`.
6. `0.1 + 0.9 * 64 = 57.7`.

</details>

## 10. Check yourself

1. How do work and span combine for two calls that run in parallel?
2. Why does a sequential merge limit the parallelism of merge sort?
3. What role does binary search play in the parallel merge?
4. What is a compare-exchange?
5. What makes a sorting network suited to hardware?
6. State the zero-one principle.
7. What is assumed to stay fixed in Amdahl's law, and what in Gustafson's?

<details>
<summary>Answers</summary>

1. Work adds; span takes the maximum.
2. The top merge alone is a chain of about `n` comparisons, so the span cannot be smaller than that.
3. It finds where the middle element of one list falls in the other, splitting the merge into two independent parts.
4. Compare two positions and swap them if they are out of order.
5. Its comparisons are fixed in advance and do not depend on the data.
6. A comparison network that sorts every 0 and 1 input sorts every input.
7. Amdahl fixes the size of the job; Gustafson fixes the running time and lets the job grow.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
