# Parallel Algorithms: Exercises

These problems go with the [Parallel Algorithms lesson](README.md). Try each one before opening its solution.

## Problems

### Work, Span, Map, Reduce And Scan

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import operator

def reduce_rounds(values, op):
    work = span = 0
    level = list(values)
    while len(level) > 1:
        nxt = [op(level[i], level[i + 1]) for i in range(0, len(level) - 1, 2)]
        work += len(nxt)
        if len(level) % 2:
            nxt.append(level[-1])
        span += 1
        level = nxt
        print("round", span, level)
    return level[0], work, span

# round 1 [4, 7, 5, 9]
# round 2 [11, 14]
# round 3 [25]
# (25, 7, 3)

def measure(n):
    values = list(range(n))
    work = span = 0
    while len(values) > 1:
        pairs = len(values) // 2
        values = [values[2 * i] + values[2 * i + 1] for i in range(pairs)] + values[2 * pairs:]
        work += pairs
        span += 1
    return work, span

for n in (8, 1000, 1024, 10**6):
    w, s = measure(n)
    print(n, w, s, round(w / s, 1))
# 8 7 3 2.3
# 1000 999 10 99.9
# 1024 1023 10 102.3
# 1000000 999999 20 49999.9

def steps_with_p(n, p):
    total, size = 0, n
    while size > 1:
        ops = size // 2
        total += -(-ops // p)
        size -= ops
    return total

W, S = 1023, 10
for p in (1, 2, 4, 16, 512, 4096):
    t = steps_with_p(1024, p)
    print(p, t, "lower", max(-(-W // p), S), "upper", round(W / p + S, 1), "speedup", round(W / t, 1))
# 1 1023 lower 1023 upper 1033.0 speedup 1.0
# 2 512 lower 512 upper 521.5 speedup 2.0
# 4 257 lower 256 upper 265.8 speedup 4.0
# 16 67 lower 64 upper 73.9 speedup 15.3
# 512 10 lower 10 upper 12.0 speedup 102.3
# 4096 10 lower 10 upper 10.2 speedup 102.3

def parallel_map(f, values, p):
    rounds = []
    for start in range(0, len(values), p):
        rounds.append([f(v) for v in values[start:start + p]])
    return [x for r in rounds for x in r], len(rounds)

# ([1, 4, 9, 16, 25, 36, 49], 3)
# ([1, 4, 9, 16, 25, 36, 49], 1)

def tree_reduce(values, op):
    level = list(values)
    while len(level) > 1:
        level = [op(level[i], level[i + 1]) if i + 1 < len(level) else level[i]
                 for i in range(0, len(level), 2)]
    return level[0]

def left_reduce(values, op):
    acc = values[0]
    for v in values[1:]:
        acc = op(acc, v)
    return acc

nums = [10, 3, 2, 1]
# 4 6
words = ["par", "all", "el", "ism"]
# parallelism parallelism

floats = [1e16, 1.0, -1e16, 1.0]
# 1.0 0.0

def add_pair(a, b):
    return (a[0] + b[0], a[1] + b[1])

marks = [70, 80, 90, 60, 100]
total, count = tree_reduce([(m, 1) for m in marks], add_pair)
# 400 5 80.0

def scan_doubling(values):
    cur, d, work, span = list(values), 1, 0, 0
    while d < len(cur):
        cur = [cur[i] + cur[i - d] if i >= d else cur[i] for i in range(len(cur))]
        work += len(cur) - d
        span += 1
        print("offset", d, cur)
        d *= 2
    return cur, work, span

# offset 1 [3, 4, 8, 7, 4, 5, 7, 9]
# offset 2 [3, 4, 11, 11, 12, 12, 11, 14]
# offset 4 [3, 4, 11, 11, 15, 16, 22, 25]
# ([3, 4, 11, 11, 15, 16, 22, 25], 17, 3)

def blelloch_scan(values):
    a, n = list(values), len(values)
    assert n & (n - 1) == 0, "length must be a power of two"
    work = span = 0
    d = 1
    while d < n:                                  # up sweep
        for i in range(0, n, 2 * d):
            a[i + 2 * d - 1] += a[i + d - 1]
            work += 1
        span, d = span + 1, d * 2
    print("after up sweep  ", a)
    a[n - 1] = 0
    d = n // 2
    while d >= 1:                                 # down sweep
        for i in range(0, n, 2 * d):
            left = a[i + d - 1]
            a[i + d - 1] = a[i + 2 * d - 1]
            a[i + 2 * d - 1] += left
            work += 1
        span, d = span + 1, d // 2
    return a, work, span

# after up sweep   [3, 4, 7, 11, 4, 5, 6, 25]
# ([0, 3, 4, 11, 11, 15, 16, 22], 14, 6)

for n in (8, 1024, 2**20):
    k = n.bit_length() - 1
    print(n, "loop", (n - 1, n - 1), "doubling", (n * k - n + 1, k), "blelloch", (2 * (n - 1), 2 * k))
# 8 loop (7, 7) doubling (17, 3) blelloch (14, 6)
# 1024 loop (1023, 1023) doubling (9217, 10) blelloch (2046, 20)
# 1048576 loop (1048575, 1048575) doubling (19922945, 20) blelloch (2097150, 40)

def parallel_filter(values, keep):
    flags = [1 if keep(v) else 0 for v in values]       # map
    positions, running = [], 0
    for f in flags:                                     # stands in for an exclusive scan
        positions.append(running)
        running += f
    out = [None] * running
    for v, f, pos in zip(values, flags, positions):     # map: independent writes
        if f:
            out[pos] = v
    return flags, positions, out

for row in parallel_filter([5, 12, 7, 20, 3, 18], lambda v: v % 2 == 0):
    print(row)
# [0, 1, 0, 1, 0, 1]
# [0, 0, 1, 1, 2, 2]
# [12, 20, 18]

def finish_times(tasks, deps):
    done = {}
    for name in tasks:                                  # listed in dependency order
        start = max((done[d] for d in deps.get(name, [])), default=0)
        done[name] = start + tasks[name]
    return done

tasks = {"load": 2, "audio": 3, "physics": 5, "draw": 4}
deps = {"audio": ["load"], "physics": ["load"], "draw": ["physics"]}
done = finish_times(tasks, deps)
# work 14 span 11 {'load': 2, 'audio': 5, 'physics': 7, 'draw': 11}
```

</details>

1. An algorithm has work 4,000 and span 20. What is its parallelism, and what are the lower and upper bounds on time with 50 processors?
2. Draw the reduce rounds for `[2, 9, 4, 7, 5]` with `max`.
3. Is `op(a, b) = (a + b) / 2` associative? Show with one example.
4. Compute by hand the inclusive and exclusive scans of `[5, 2, 8, 1]`.
5. Which pair would you carry to reduce a list to its largest and second largest values? Write the combine function.
6. A program has tasks `A` (4), `B` (6), `C` (3), `D` (2), where `C` needs `A`, and `D` needs both `B` and `C`. Find work and span.

<details>
<summary>Solutions</summary>

1. Parallelism `4000 / 20 = 200`. Lower bound `max(4000 / 50, 20) = 80`. Upper bound `4000 / 50 + 20 = 100`.
2. Round 1: `[9, 7, 5]` (the 5 is carried). Round 2: `[9, 5]`. Round 3: `[9]`.
3. No. With 0, 0, 4: `((0+0)/2 + 4)/2 = 2`, but `(0 + (0+4)/2)/2 = 1`.
4. Inclusive `[5, 7, 15, 16]`; exclusive `[0, 5, 7, 15]`.
5. Carry the two largest seen so far:
   ```python no-run
   def top_two(a, b):
       return tuple(sorted(a + b, reverse=True)[:2])

   print(tree_reduce([(v,) for v in [4, 9, 1, 7, 3]], top_two))
   # (9, 7)
   ```
6. Work `4 + 6 + 3 + 2 = 15`. `C` finishes at 7, `B` at 6, so `D` starts at 7 and finishes at 9. Span 9.

</details>

### Parallel Merge Sort, Sorting Networks And The Limits Of Speed-up

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random
from itertools import product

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

# [1, 2, 3, 5, 8, 9, 10, 14]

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

def is_sorting_network(n, rounds):
    return all(run_network(bits, rounds) == sorted(bits) for bits in product((0, 1), repeat=n))

# True
# False

def odd_even(n, rounds=None):
    rounds = n if rounds is None else rounds
    return [[(i, i + 1) for i in range(r % 2, n - 1, 2)] for r in range(rounds)]

net = odd_even(8)
# 8 28 True
# False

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
# [1, 2, 3, 4, 5, 6, 7, 8]

net = odd_even(16)
# 16 120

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

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Work, Span, Map, Reduce And Scan](01-work-span-map-reduce-scan.md) · [Parallel Merge Sort, Sorting Networks And The Limits Of Speed-up](02-parallel-sorting-and-speedup-limits.md)
