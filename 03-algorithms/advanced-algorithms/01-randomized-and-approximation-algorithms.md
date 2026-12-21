# Randomised, Selection and Approximation Algorithms: Trading Certainty for Speed

**Prerequisites:** [Sorting](../sorting/README.md) (quicksort and partitioning), [probability, distributions and Bayes](../../00-foundations/math-for-cs/probability-distributions-and-bayes.md) (expected value, independent events) and [Turing machines, decidability and NP](../../01-complexity/theory-of-computation/02-turing-machines-decidability-and-np.md) (why some problems are believed to have no fast exact algorithm).

## 1. In plain words

Sometimes the exact answer is too slow, and sometimes there is no known fast way to get it at all. There are two honest ways out, and this lesson covers both.

**Use coin flips.** Imagine a teacher who wants to check whether a class of 300 students did their homework. Checking everyone takes all afternoon. Checking 10 random students takes minutes, and if 30% of the class cheated, the chance that all 10 spot checks miss every cheat is tiny. A **randomised algorithm** makes random choices on purpose, and a clever choice of what to randomise makes bad inputs impossible to design in advance. An adversary cannot hand you "the worst input" if the worst case depends on dice they cannot see.

**Accept a slightly worse answer.** A delivery driver visiting 40 houses does not need the provably shortest route; a route at most 10% longer, found in a second, is worth far more than the perfect one found next year. An **approximation algorithm** runs in polynomial time and comes with a **guarantee**: its answer is never worse than a known factor times the best possible.

| Idea | What you give up | What you get | Example in this lesson |
|------|------------------|--------------|------------------------|
| **Las Vegas** | running time becomes random | answer always correct | randomised quicksort, quickselect |
| **Monte Carlo** | a small, controllable chance of a wrong answer | speed (often a huge gain) | Miller-Rabin, Karger, count-min sketch |
| **Approximation** | optimality | polynomial time and a proven bound | vertex cover, set cover, metric TSP |
| **Clever exact search** | nothing, but only helps on some inputs | far less work than brute force | meet in the middle, branch and bound |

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

The Las Vegas version needs `1 / 0.1 = 10` probes on average (the expected value of a geometric distribution), with an occasional long unlucky run, but it never returns a wrong answer. The Monte Carlo version with 10 probes always stops, yet misses with probability `0.9^10`, about 35%. Raising the budget shrinks the error **exponentially**: each extra independent probe multiplies the failure chance by 0.9. This **amplification by repetition** is the single most useful trick in the lesson, and it appears again in Miller-Rabin and Karger's algorithm.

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

**Selection** asks for the k-th smallest element, for example the median, without sorting everything. Think of finding the 50th tallest person in a crowd of 1000: you do not need the crowd in order. Pick a pivot, partition into smaller, equal and larger groups, and then **throw away the side that cannot contain the answer** and recurse into just one side. Sorting recurses into both sides; selection recurses into one, and that is why the work drops from `n log n` to expected `O(n)`: with a random pivot the problem shrinks by a constant factor on average, so the total is `n + n/2 + n/4 + ...` which is about `2n` to `3n`.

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

## 5. Median of medians: worst-case linear selection

Can we get a **guarantee** instead of an expectation? Yes: choose the pivot deliberately so that it is **provably in the middle 40% to 70%** of the data, never at an end. The classic recipe (Blum, Floyd, Pratt, Rivest and Tarjan, 1973):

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

## 6. Reservoir sampling: a fair sample from a stream of unknown length

You want one item chosen uniformly from a stream (log lines, tweets, sensor readings) that you can read **once** and whose length you do not know in advance. Analogy: a lottery host walks along an endless conveyor belt of tickets, holding one ticket in hand. When ticket number `i` goes by, the host swaps it for the one in hand with probability `1/i`.

Why that works: ticket `i` is picked up with probability `1/i` and then survives every later swap `j = i+1, ..., n` with probability `(1 - 1/j)`. The product telescopes:

`(1/i) * (i/(i+1)) * ((i+1)/(i+2)) * ... * ((n-1)/n) = 1/n`

so every ticket ends up in hand with the same probability `1/n`, whatever `n` turns out to be. For a sample of `k`, keep a reservoir of `k` items: the first `k` go in; item number `i > k` replaces a random reservoir slot with probability `k/i`. This is **Algorithm R**, and it uses `O(k)` memory.

```python
def reservoir_sample(stream, k, rng):
    reservoir = []
    for i, item in enumerate(stream, start=1):
        if i <= k:
            reservoir.append(item)
        else:
            j = rng.randrange(i)                                     # uniform in 0..i-1
            if j < k:                                                # happens with probability k/i
                reservoir[j] = item
    return reservoir

rng = random.Random(11)
runs = 30_000
counts = Counter()
for _ in range(runs):
    counts.update(reservoir_sample(iter(range(10)), 3, rng))          # a one-pass iterator, length unknown to the code
expected_each = runs * 3 / 10
print(sorted(counts.items()))
# [(0, 9076), (1, 9063), (2, 9044), (3, 9035), (4, 8990), (5, 9002), (6, 8884), (7, 8919), (8, 9043), (9, 8944)]
print("largest deviation from", expected_each, "is", round(max(abs(c - expected_each) for c in counts.values())))
# largest deviation from 9000.0 is 116
```

Each of the 10 items should appear in the sample about `30000 * 3 / 10 = 9000` times. The counts range from 8,884 to 9,076, and the largest deviation, 116, is about 1.5 standard deviations (the standard deviation of one count is `sqrt(30000 * 0.3 * 0.7) = 79`). With ten counts, the largest of them typically lies one to two standard deviations out, so this is exactly what a fair sampler looks like. A sampler that favoured early or late items would show a clear slope across the counts.

## 7. Shuffling: Fisher-Yates and the classic mistake

To shuffle a deck fairly, every one of the `n!` orderings must be equally likely. **Fisher-Yates** does it in `O(n)`: walk from the last position down, and swap each position with a random position at or before it. The tempting "obvious" version swaps each position with a random position **anywhere** in the array, and it is subtly biased. The proof is a counting argument: the naive version makes `n^n` equally likely random choices, but `n^n` is not divisible by `n!` for `n >= 3`, so the permutations cannot all be equally likely.

```python
def fisher_yates(a, choices):
    a = list(a)
    for i, j in zip(range(len(a) - 1, 0, -1), choices):              # j is in 0..i
        a[i], a[j] = a[j], a[i]
    return tuple(a)

def naive_shuffle(a, choices):
    a = list(a)
    for i, j in enumerate(choices):                                  # j is in 0..n-1: anywhere
        a[i], a[j] = a[j], a[i]
    return tuple(a)

n = 3
naive = Counter(naive_shuffle(range(n), c) for c in product(range(n), repeat=n))                   # all 27 equally likely choice sequences
fair = Counter(fisher_yates(range(n), c) for c in product(*[range(i + 1) for i in range(n - 1, 0, -1)]))  # all 3*2 = 6
print(sorted(naive.items()))
# [((0, 1, 2), 4), ((0, 2, 1), 5), ((1, 0, 2), 5), ((1, 2, 0), 5), ((2, 0, 1), 4), ((2, 1, 0), 4)]
print(sorted(fair.items()))
# [((0, 1, 2), 1), ((0, 2, 1), 1), ((1, 0, 2), 1), ((1, 2, 0), 1), ((2, 0, 1), 1), ((2, 1, 0), 1)]
```

Enumerating every possible sequence of random choices gives exact counts (no sampling noise). Fisher-Yates reaches each of the 6 orderings exactly once out of 6. The naive version has 27 equally likely choice sequences spread over 6 orderings, so the counts cannot be equal: three orderings occur 5 times and the other three only 4 times (a probability of 5/27 = 18.5 percent against 4/27 = 14.8 percent, instead of 16.7 percent each). The bias is mild for 3 items, but it is real and it grows more tangled for larger decks. In Python use `random.shuffle` (a correct Fisher-Yates), not a hand-rolled variant, and never sort by `random()` with a comparison function.

## 8. Miller-Rabin: a Monte Carlo primality test

How do you tell whether a 300-digit number is prime? Trial division would outlast the universe. **Fermat's little theorem** says that if `p` is prime and `a` is not a multiple of `p`, then `a^(p-1) mod p = 1`. So pick a random `a`; if the result is not 1, `n` is **definitely composite**. But a result of 1 does not prove primality: some composites pass for many bases, and the **Carmichael numbers** (561 is the smallest) pass for **every** base coprime to them. Fermat's test can never be made reliable on those.

**Miller-Rabin** adds a second check. Write `n - 1 = 2^s * d` with `d` odd. For a prime `n`, the sequence `a^d, a^(2d), a^(4d), ..., a^((n-1))` (all mod `n`) must either start at 1 or contain `n - 1` before it reaches 1, because the only square roots of 1 modulo a prime are `1` and `-1`. A composite number that breaks this rule is caught; a base `a` that fails to catch a composite is a **liar**. The key theorem: for any odd composite `n`, **at most a quarter of the bases are liars**. So one random base has error probability at most `1/4`, and `k` independent bases give at most `4^-k` (with `k = 20`, below one in a trillion).

```python
def miller_rabin_round(n, a):
    """False means 'definitely composite'; True means 'probably prime' for this base."""
    d, s = n - 1, 0
    while d % 2 == 0:
        d //= 2
        s += 1
    x = pow(a, d, n)
    if x in (1, n - 1):
        return True
    for _ in range(s - 1):
        x = x * x % n
        if x == n - 1:
            return True
    return False

def is_probable_prime(n, rng, rounds=20):
    if n < 2:
        return False
    for p in (2, 3, 5, 7):
        if n % p == 0:
            return n == p
    return all(miller_rabin_round(n, rng.randrange(2, n - 1)) for _ in range(rounds))

def sieve(limit):
    flags = [True] * limit
    flags[0:2] = [False, False]
    for i in range(2, int(limit ** 0.5) + 1):
        if flags[i]:
            flags[i * i::i] = [False] * len(flags[i * i::i])
    return flags

LIMIT = 10_000
truth = sieve(LIMIT)
rng = random.Random(13)
wrong = [n for n in range(LIMIT) if is_probable_prime(n, rng) != truth[n]]
print("disagreements with the sieve below 10000:", wrong)
# disagreements with the sieve below 10000: []

def fermat_passes_all_coprime_bases(n):
    return all(pow(a, n - 1, n) == 1 for a in range(2, n) if math.gcd(a, n) == 1)

carmichael = [561, 1105, 1729, 2465, 2821, 6601, 8911]
print([(n, fermat_passes_all_coprime_bases(n), is_probable_prime(n, rng)) for n in carmichael])
# [(561, True, False), (1105, True, False), (1729, True, False), (2465, True, False), (2821, True, False), (6601, True, False), (8911, True, False)]

composites = [n for n in range(4, LIMIT) if not truth[n]]
fermat2 = [n for n in composites if pow(2, n - 1, n) == 1]
strong2 = [n for n in composites if miller_rabin_round(n, 2)]
print(len(fermat2), "composites below 10000 fool a single base-2 Fermat test;", len(strong2), "fool a single base-2 Miller-Rabin round")
# 22 composites below 10000 fool a single base-2 Fermat test; 5 fool a single base-2 Miller-Rabin round
print(strong2[:5])
# [2047, 3277, 4033, 4681, 8321]
```

The test never calls a prime composite (primes have no witnesses), so its only error is calling a composite "probably prime", and with 20 random bases that is vanishingly rare: it agrees with the sieve on all 10,000 numbers. The Carmichael numbers fool Fermat with every coprime base (the `True` in the second column), but Miller-Rabin rejects them. A single fixed base is not enough either (a few composites still fool base 2), which is why you repeat with several bases. For numbers below `2^64`, a fixed small set of bases is known to give a **deterministic** answer (see the [number theory lesson](../number-theory/01-number-theory-for-programmers.md)).

## 9. Karger's randomised minimum cut

A **cut** splits a graph's vertices into two non-empty groups; its size is the number of edges crossing between them. The **minimum cut** is the fewest edges whose removal disconnects the graph (think: the weakest link of a network). Karger's idea is almost silly: pick a random edge, **contract** it (merge its two endpoints into one super-vertex, keeping parallel edges, dropping self-loops), and repeat until only two super-vertices remain. The edges left between them form a cut.

Why it works: the minimum cut is small, so a random edge is **unlikely to be in it**. If it never contracts a min-cut edge, the final cut is a minimum cut. Probability that one run succeeds is at least `2 / (n (n-1))` (about `1/28` for `n = 8`), which is small, but runs are cheap and independent, so repeating `r` times fails with probability at most `(1 - 2/(n(n-1)))^r`. Contracting edges in a random order, skipping self-loops, is equivalent to repeatedly picking a random remaining edge, and a union-find structure does the merging.

```python
# two K4 cliques (vertices 0-3 and 4-7) joined by two bridge edges: the minimum cut has 2 edges
clique_a = list(combinations(range(4), 2))
clique_b = list(combinations(range(4, 8), 2))
edges = clique_a + clique_b + [(3, 4), (0, 7)]
N = 8

def karger_once(n, edges, rng):
    parent = list(range(n))
    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x
    order = edges[:]
    rng.shuffle(order)
    components = n
    for u, v in order:
        if components == 2:
            break
        ru, rv = find(u), find(v)
        if ru != rv:                                                 # skipping self-loops
            parent[ru] = rv
            components -= 1
    return sum(find(u) != find(v) for u, v in edges)

def brute_force_min_cut(n, edges):
    best = len(edges)
    for mask in range(1, 2 ** (n - 1)):                             # vertex n-1 is always on side 0
        best = min(best, sum(((mask >> u) & 1) != ((mask >> v) & 1) for u, v in edges))
    return best

true_min = brute_force_min_cut(N, edges)
rng = random.Random(17)
single = [karger_once(N, edges, rng) for _ in range(3000)]
print("true min cut:", true_min, "| single-run success rate:", round(single.count(true_min) / len(single), 3), "| guaranteed at least", round(2 / (N * (N - 1)), 3))
# true min cut: 2 | single-run success rate: 0.209 | guaranteed at least 0.036

def karger_repeated(n, edges, rng, repeats):
    return min(karger_once(n, edges, rng) for _ in range(repeats))

for repeats in (1, 5, 20, 60):
    successes = sum(karger_repeated(N, edges, rng, repeats) == true_min for _ in range(400))
    print(repeats, "repeats:", successes / 400)
# 1 repeats: 0.2375
# 5 repeats: 0.645
# 20 repeats: 0.9925
# 60 repeats: 1.0
```

One run succeeds only a fraction of the time (above the guaranteed `1/28`, because this graph's cut is unusually easy to find), but keeping the **best of 60 runs** succeeds almost always. This is **Monte Carlo with one-sided error**: the algorithm never reports a cut smaller than the true minimum (every output is a real cut), so repeating and keeping the minimum can only improve it. For `n` vertices, about `n^2 ln n` repetitions drive the failure chance below `1/n`; the Karger-Stein refinement is faster still.

## 10. Hashing-based sketches in one page

Hash functions turn random-looking choices into compact summaries. Three well-known structures trade exactness for tiny memory (the first is covered in [hash tables, dict and set internals and Bloom filters](../../02-data-structures/hash-tables/03-dict-set-internals-and-bloom-filters.md)):

- **Bloom filter**: "have I seen this?" in a bit array and several hash functions. Answers are "definitely not" or "probably yes"; it can give false positives, never false negatives.
- **Count-min sketch**: "about how many times have I seen this item?" A small grid of counters, one row per hash function. To add an item, increase one counter per row; to query it, take the **minimum** across rows. Collisions only ever add to a counter, so the estimate **never undercounts**, and it overcounts by at most `epsilon * N` (`N` = total items) with probability at least `1 - delta`, using width `ceil(e / epsilon)` and depth `ceil(ln(1 / delta))`.
- **HyperLogLog**: "about how many distinct items?" using a few kilobytes by tracking the longest run of leading zeros in hashed values. Not implemented here, but it is a Monte Carlo estimator with a typical error of a few per cent.

```python
import hashlib

class CountMinSketch:
    def __init__(self, epsilon, delta):
        self.width = math.ceil(math.e / epsilon)
        self.depth = math.ceil(math.log(1 / delta))
        self.table = [[0] * self.width for _ in range(self.depth)]

    def _slot(self, row, item):                                      # blake2b gives the same value in every run (unlike str hash())
        digest = hashlib.blake2b(f"{row}:{item}".encode(), digest_size=8).digest()
        return int.from_bytes(digest, "big") % self.width

    def add(self, item):
        for row in range(self.depth):
            self.table[row][self._slot(row, item)] += 1

    def estimate(self, item):
        return min(self.table[row][self._slot(row, item)] for row in range(self.depth))

rng = random.Random(21)
vocabulary = [f"item{i}" for i in range(20_000)]
weights = [1 / (rank + 1) for rank in range(20_000)]                   # a few items are very common, most are rare
stream = rng.choices(vocabulary, weights=weights, k=50_000)
exact = Counter(stream)

sketch = CountMinSketch(epsilon=0.01, delta=0.01)
for item in stream:
    sketch.add(item)

errors = [sketch.estimate(item) - exact[item] for item in vocabulary]
bound = 0.01 * len(stream)
print("table:", sketch.depth, "rows x", sketch.width, "columns =", sketch.depth * sketch.width, "counters for", len(exact), "distinct items")
# table: 5 rows x 272 columns = 1360 counters for 9497 distinct items
print("underestimates:", sum(e < 0 for e in errors), "| largest overestimate:", max(errors), "| bound epsilon*N:", bound)
# underestimates: 0 | largest overestimate: 198 | bound epsilon*N: 500.0
print("items over the bound:", sum(e > bound for e in errors))
# items over the bound: 0
print("most common item:", exact.most_common(1)[0], "estimated", sketch.estimate(exact.most_common(1)[0][0]))
# most common item: ('item0', 4804) estimated 4868
```

The sketch never undercounts (the first number is always 0), and the overestimates stay within the promised bound for essentially every item, even though the table is much smaller than a dictionary of exact counts would be on a big stream. This is how systems track "heavy hitters" (the most frequent queries, IPs or keys) in constant memory.

## 11. Approximation algorithms

Many important optimisation problems are **NP-hard**: no polynomial-time exact algorithm is known, and one would prove `P = NP`. An **approximation algorithm** runs in polynomial time and returns a solution whose value is within a provable factor of the optimum.

The **approximation ratio** of a minimisation algorithm is `ALG / OPT`, the worst case over all inputs: a **2-approximation** never returns more than twice the optimum. (For maximisation problems the ratio is `OPT / ALG`, so ratios are always `>= 1`.) Two details matter: the guarantee holds for **every** input, and it is relative to the unknown optimum, so proofs compare against a **lower bound** on `OPT` that is easy to compute. All three algorithms below follow that pattern.

### 11.1 Vertex cover: a 2-approximation

A **vertex cover** is a set of vertices touching every edge (guards in a corridor network, where each guard watches all edges at their node). Finding the smallest one is NP-hard.

Algorithm: repeatedly take any uncovered edge `(u, v)`, add **both** endpoints to the cover, and delete all edges touching them. The chosen edges share no endpoints (a **maximal matching**), and any cover, including the optimal one, must contain at least one endpoint of each matching edge, so `OPT >= |matching|`. The algorithm returns `2 * |matching|` vertices, hence at most `2 * OPT`.

### 11.2 Set cover: the greedy `ln n` approximation

Given a universe of elements and a family of sets, pick the fewest sets whose union is the whole universe (shifts that must cover every hour of a week). **Greedy**: repeatedly choose the set that covers the most still-uncovered elements. It is a `H(s)`-approximation, where `s` is the size of the largest set and `H(s) = 1 + 1/2 + ... + 1/s` is about `ln s + 0.58`, so about `ln n` in the worst case, and under standard complexity assumptions that is about the best any polynomial algorithm can do.

### 11.3 Metric TSP: a 2-approximation through a spanning tree

The **travelling salesman problem** asks for the shortest round trip through all cities. For **metric** distances (they obey the triangle inequality: a direct road is never longer than a detour, as for straight-line distances), build a **minimum spanning tree** (MST), then walk it in **preorder** (visit a vertex the first time you reach it, skipping repeats). Why it is within a factor of 2: the MST weighs no more than the optimal tour (delete one edge of the tour and you have a spanning tree), a full walk around the MST traverses each edge twice (`2 * MST <= 2 * OPT`), and skipping already-visited vertices is a shortcut that the triangle inequality guarantees cannot lengthen the walk. Without the triangle inequality, no constant-factor approximation is possible unless `P = NP`.

```python
def vertex_cover_2approx(edges):
    covered, cover = set(), set()
    for u, v in edges:
        if u not in covered and v not in covered:                    # an edge of the matching: take both ends
            cover |= {u, v}
            covered |= {u, v}
    return cover

def brute_force_vertex_cover(n, edges):
    for size in range(n + 1):
        for subset in combinations(range(n), size):
            chosen = set(subset)
            if all(u in chosen or v in chosen for u, v in edges):
                return size

def greedy_set_cover(universe, sets):
    uncovered, chosen = set(universe), []
    while uncovered:
        best = max(range(len(sets)), key=lambda i: len(sets[i] & uncovered))
        chosen.append(best)
        uncovered -= sets[best]
    return chosen

def brute_force_set_cover(universe, sets):
    for size in range(1, len(sets) + 1):
        for subset in combinations(range(len(sets)), size):
            if set().union(*(sets[i] for i in subset)) >= set(universe):
                return size

rng = random.Random(31)
worst_vc = 0.0
for _ in range(200):
    n = 8
    edges = [e for e in combinations(range(n), 2) if rng.random() < 0.3]
    if not edges:
        continue
    cover = vertex_cover_2approx(edges)
    assert all(u in cover or v in cover for u, v in edges)           # it really is a cover
    worst_vc = max(worst_vc, len(cover) / brute_force_vertex_cover(n, edges))
print("vertex cover: worst ratio over 200 random graphs =", worst_vc)
# vertex cover: worst ratio over 200 random graphs = 2.0

worst_sc, universe = 0.0, range(12)
for _ in range(300):
    sets = [set(rng.sample(universe, rng.randint(2, 6))) for _ in range(8)]
    leftover = set(universe) - set().union(*sets)
    sets += [{x} for x in leftover]                                  # make sure a cover exists
    greedy = greedy_set_cover(universe, sets)
    assert set().union(*(sets[i] for i in greedy)) == set(universe)
    worst_sc = max(worst_sc, len(greedy) / brute_force_set_cover(universe, sets))
print("set cover: worst ratio over 300 random instances =", round(worst_sc, 3), "| harmonic bound H(6) =", round(sum(1 / i for i in range(1, 7)), 3))
# set cover: worst ratio over 300 random instances = 1.333 | harmonic bound H(6) = 2.45

def euclid(p, q):
    return math.dist(p, q)

def mst_preorder_tour(points):
    n = len(points)
    in_tree, parent = {0}, {}
    best = {i: (euclid(points[0], points[i]), 0) for i in range(1, n)}
    children = {i: [] for i in range(n)}
    while len(in_tree) < n:                                          # Prim's algorithm
        v = min(best, key=lambda i: best[i][0])
        children[best[v][1]].append(v)
        in_tree.add(v)
        del best[v]
        for i in best:
            d = euclid(points[v], points[i])
            if d < best[i][0]:
                best[i] = (d, v)
    tour, stack = [], [0]
    while stack:                                                     # preorder walk of the tree
        v = stack.pop()
        tour.append(v)
        stack.extend(reversed(children[v]))
    return tour

def tour_length(points, tour):
    return sum(euclid(points[tour[i]], points[tour[(i + 1) % len(tour)]]) for i in range(len(tour)))

def brute_force_tsp(points):
    from itertools import permutations
    n = len(points)
    return min(tour_length(points, (0,) + p) for p in permutations(range(1, n)))

worst_tsp = 0.0
for _ in range(40):
    pts = [(rng.random(), rng.random()) for _ in range(8)]
    approx = tour_length(pts, mst_preorder_tour(pts))
    worst_tsp = max(worst_tsp, approx / brute_force_tsp(pts))
print("metric TSP: worst ratio over 40 random instances =", round(worst_tsp, 3))
# metric TSP: worst ratio over 40 random instances = 1.397
```

All three stay at or below their guarantees. The measured ratios on random instances are well below the worst case, which is typical: the guarantee is about the **worst** input, and random inputs are rarely that unkind. Practical solvers for these problems use heuristics and local search that do much better on real data but come with no proof.

## 12. Exact but clever: meet in the middle and branch and bound

Not every hard problem needs an approximation. Sometimes you can keep the exactness and cut the work by a large factor.

### 12.1 Meet in the middle for subset sum

**Subset sum** asks whether some subset of `n` numbers adds up to a target `T`. Brute force tries `2^n` subsets. **Meet in the middle** splits the numbers into two halves, lists all `2^(n/2)` subset sums of each half, sorts one list, and looks for a pair `(x, y)` with `x + y = T`. Instead of searching a giant haystack, you build two small ones and match them: the work drops from `2^n` to about `2^(n/2)` (times a small factor for sorting). For `n = 40`, that is about a million instead of a trillion.

```python
def subset_sums(nums):
    sums = [(0, ())]
    for x in nums:
        sums += [(s + x, chosen + (x,)) for s, chosen in sums]
    return sums

def meet_in_the_middle(nums, target):
    half = len(nums) // 2
    left, right = subset_sums(nums[:half]), subset_sums(nums[half:])
    ops = len(left) + len(right)                                     # the work of building both lists
    right_by_sum = {}
    for s, chosen in right:
        right_by_sum.setdefault(s, chosen)
    for s, chosen in left:
        ops += 1                                                     # one lookup per left sum
        if target - s in right_by_sum:
            return chosen + right_by_sum[target - s], ops
    return None, ops

rng = random.Random(41)
for n in (10, 14, 16):                                               # small enough to verify by brute force
    nums = [rng.randrange(1, 1000) for _ in range(n)]
    for target in (sum(nums[::2]), sum(nums) + 1):                   # one reachable target, one impossible one
        found, ops = meet_in_the_middle(nums, target)
        brute = any(s == target for s, _ in subset_sums(nums))
        assert (found is not None) == brute
        assert found is None or sum(found) == target
print("meet in the middle agrees with brute force on 6 checks")
# meet in the middle agrees with brute force on 6 checks

n = 36
nums = [rng.randrange(10 ** 6, 10 ** 7) for _ in range(n)]
target = sum(nums[1::3])                                             # a subset that definitely exists
found, ops = meet_in_the_middle(nums, target)
print("n =", n, "| found a valid subset:", sum(found) == target, "| operations:", ops, "| brute force would try:", 2 ** n)
# n = 36 | found a valid subset: True | operations: 524449 | brute force would try: 68719476736
```

### 12.2 Branch and bound for 0/1 knapsack

In the **0/1 knapsack** you pick items (each has a value and a weight) to maximise total value within a weight limit. Branch and bound explores the binary tree of take-it-or-leave-it decisions but **prunes** any branch that provably cannot beat the best solution found so far. The proof of "cannot beat" is a **bound**: the **fractional relaxation** lets you take part of an item, which is solvable greedily (best value per kilogram first) and always at least as good as any real 0/1 choice. If even that optimistic value cannot beat the current best, the whole subtree is skipped.

```python
def knapsack_branch_and_bound(values, weights, capacity):
    items = sorted(range(len(values)), key=lambda i: values[i] / weights[i], reverse=True)
    v = [values[i] for i in items]
    w = [weights[i] for i in items]
    n = len(items)
    best = 0
    nodes = 0

    def bound(i, value, room):                                       # optimistic value of the remaining items, fractions allowed
        for j in range(i, n):
            if w[j] <= room:
                room -= w[j]
                value += v[j]
            else:
                return value + v[j] * room / w[j]
        return value

    def explore(i, value, room):
        nonlocal best, nodes
        nodes += 1
        best = max(best, value)
        if i == n or bound(i, value, room) <= best:
            return                                                   # prune: cannot beat the best so far
        if w[i] <= room:
            explore(i + 1, value + v[i], room - w[i])                # take item i
        explore(i + 1, value, room)                                  # leave item i

    explore(0, 0, capacity)
    return best, nodes

def knapsack_dp(values, weights, capacity):
    table = [0] * (capacity + 1)
    for val, wt in zip(values, weights):
        for c in range(capacity, wt - 1, -1):
            table[c] = max(table[c], table[c - wt] + val)
    return table[capacity]

rng = random.Random(51)
for n in (15, 20, 25):
    weights = [rng.randrange(5, 40) for _ in range(n)]
    values = [w + rng.randrange(0, 15) for w in weights]             # values correlated with weights: a harder case
    capacity = sum(weights) // 2
    best, nodes = knapsack_branch_and_bound(values, weights, capacity)
    assert best == knapsack_dp(values, weights, capacity)
    print("n =", n, "| best value:", best, "| nodes explored:", nodes, "| full tree:", 2 ** (n + 1) - 1)
# n = 15 | best value: 255 | nodes explored: 27 | full tree: 65535
# n = 20 | best value: 320 | nodes explored: 92 | full tree: 2097151
# n = 25 | best value: 481 | nodes explored: 72 | full tree: 67108863
```

The answer always matches the dynamic programming result, but the search touches only a sliver of the full tree on these instances. Branch and bound has **no worst-case guarantee** (a nasty instance can force exponential work), so it is a practical tool, not a theorem. Industrial integer-programming solvers are, at heart, very sophisticated branch and bound.

## 13. Where it shows up, and what changes in real systems

- **Randomised pivots and introselect** sit inside standard-library sorts and selection routines. `random.shuffle` is Fisher-Yates; the `random.sample` function draws samples without replacement.
- **Primality testing** is what makes generating RSA keys practical (probable primes with an error far below hardware fault rates).
- **Sketches** (Bloom filter, count-min, HyperLogLog) appear in databases, caches, network monitoring and analytics pipelines, wherever exact counting costs too much memory.
- **Reservoir sampling** feeds log sampling, A/B test auditing and machine-learning data pipelines.
- **Approximation and heuristics** underpin routing, scheduling, clustering and compilers' register allocation; real solvers often combine a fast approximation to get a starting answer and local search to improve it.
- **Randomness in production** must be **seeded and reproducible** where debugging matters: log the seed, so a failure on random input can be replayed. Tests of randomised code should either fix the seed or assert **statistical** properties with generous tolerances.
- **Security**: use a cryptographically secure source (Python's `secrets`) when an attacker must not predict the randomness (tokens, keys); the default `random` module is fine for simulations and algorithms but is predictable.

**Which tool when**

| Situation | Reach for |
|-----------|-----------|
| Quicksort or selection on data you do not control | random pivot; introselect from a library |
| Need the k-th smallest, once | quickselect or a heap, not a full sort |
| Sample from data too big or too long to store | reservoir sampling |
| Primality of a big number | Miller-Rabin |
| "Roughly how many / is it in the set" over huge streams | count-min, Bloom, HyperLogLog |
| NP-hard optimisation with a need for a proven bound | an approximation algorithm |
| NP-hard problem, `n` around 30 to 40, exact answer needed | meet in the middle or branch and bound |

## 14. Common mistakes

- Confusing the two promises: Las Vegas means correct with random time; Monte Carlo means bounded time with possible error. Say which one your algorithm is.
- Calling an algorithm "randomised quicksort" and then using a predictable pivot (first or last element), or seeding a random generator with a constant in production where an adversary could exploit it.
- Hand-rolling a shuffle (swap with any random index, or sort by a random key with inconsistent comparisons) instead of using Fisher-Yates.
- Using `random.randint(0, i)` where the range is off by one, which silently biases a shuffle or a reservoir sample.
- Trusting the Fermat test, or a single Miller-Rabin base, for numbers that might be adversarial; always use enough independent random bases or a known deterministic set.
- Using the wrong error probability: failures of **independent** repetitions multiply, but repeating with the **same** seed or the same base is not independent.
- Treating an approximation ratio as the typical error. It is a **worst-case** guarantee; typical results are usually much better, and a ratio of 2 is not a promise that the answer is "about twice".
- Using a TSP approximation that needs the **triangle inequality** on data that does not satisfy it (for example travel times on one-way roads).
- Believing a Bloom filter or count-min sketch can be used for exact answers, or that deleting from a plain Bloom filter is safe.
- Forgetting that branch and bound has no worst-case guarantee and that meet in the middle needs memory of order `2^(n/2)`.
- Writing a randomised test that fails one run in a thousand because the seed is not fixed.

## 15. Two real-world examples

**Example 1: Picking a sample of requests from a never-ending log.** A web service handles millions of requests a day, and engineers want a uniform sample of 1,000 requests to inspect for a quality audit, without storing everything and without knowing how many requests will arrive before the audit window closes. Reservoir sampling keeps exactly 1,000 entries and, at any moment, they are a fair random sample of everything seen so far. The same service keeps a count-min sketch of request paths to spot the handful of paths receiving unusually heavy traffic, using a few megabytes regardless of traffic, and accepts that an estimate may be slightly high but never low.

**Example 2: Planning routes with a deadline.** A courier company must plan round trips through dozens of stops each morning before drivers leave. An exact solution is out of reach for that many stops, so the planner builds a quick tour from a minimum spanning tree (which carries a worst-case guarantee under road-distance assumptions) and then improves it with local swaps for as long as time allows. For a small high-value job with 30 packages and a few constraints, it instead runs an exact branch-and-bound search and stops when the proof of optimality completes. The engineering decision is not "exact versus approximate" but "how much time is the answer worth, and do we need a guarantee".

## 16. Practice

1. Count the comparisons that the first-pivot quicksort from section 3 uses on a **reverse-sorted** list of 300 numbers, and compare them with the random-pivot average over 20 seeds.
2. Use quickselect to find the median of a list of 1,001 seeded random integers and check it against `statistics.median`.
3. Estimate the value of pi by Monte Carlo: sample random points in the unit square and count how many fall inside the quarter circle. Show how the error behaves for 100, 10,000 and 1,000,000 samples (use a fixed seed).
4. List the composites below 3,000 that fool a single Miller-Rabin round with base 2 (strong pseudoprimes to base 2).
5. Build a path graph `0-1-2-3` and show that the vertex-cover 2-approximation can return exactly twice the optimum, so the factor 2 is tight.
6. For the 8-vertex graph in section 9, a single Karger run succeeds with probability at least `2 / (n (n-1))`. How many independent repetitions guarantee a failure probability under 1%? Compute the number.

<details>
<summary>Solutions</summary>

1. Reverse-sorted input is just as bad as sorted for a first-element pivot:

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

2. The median of 1,001 values is the element of index 500:

   ```python
   import statistics
   rng = random.Random(61)
   values = [rng.randrange(100_000) for _ in range(1001)]
   median = quickselect(values, 500, rng, [0])
   print(median, statistics.median(values), median == statistics.median(values))
   # 48182 48182 True
```

3. The fraction of points with `x*x + y*y <= 1` estimates `pi / 4`. The error shrinks roughly like `1 / sqrt(samples)`: 100 times more samples buys about 10 times less error, which is why Monte Carlo is slow to get very precise.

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

4. Test every composite with one round at base 2:

   ```python
   print([n for n in range(3, 3000, 2) if not truth[n] and n > 2 and miller_rabin_round(n, 2)])
   # [2047]
```

   These are the strong pseudoprimes to base 2 (the smallest is 2047). Using a second base such as 3 catches all of them in this range.

5. Scanning the edges in order, the algorithm takes edge `(0, 1)` (both endpoints), skips `(1, 2)` since 1 is covered, and takes `(2, 3)`: four vertices. The optimum `{1, 2}` has two.

   ```python
   path = [(0, 1), (1, 2), (2, 3)]
   print(len(vertex_cover_2approx(path)), brute_force_vertex_cover(4, path))
   # 4 2
```

6. Failure after `r` independent runs is at most `(1 - 1/28)^r`; solve `(27/28)^r < 0.01`:

   ```python
   p = 2 / (8 * 7)
   print(math.ceil(math.log(0.01) / math.log(1 - p)))
   # 127
```

   The bound is conservative: the measured success rate in section 9 was much higher, so far fewer runs sufficed in practice.

</details>

## 17. Check yourself

1. What is the difference between a Las Vegas and a Monte Carlo algorithm? Give one example of each.
2. Why does a random pivot make quicksort's running time independent of the input order?
3. Why does quickselect run in expected linear time, when sorting needs `n log n`?
4. In median of medians, why are groups of 5 used, and why is the result a guaranteed `O(n)`?
5. Explain why reservoir sampling gives each of `n` items the same chance `1/n`, even though `n` is unknown at the start.
6. Why is "swap each position with a random position anywhere" a biased shuffle?
7. What does it mean that Miller-Rabin has one-sided error, and how do you make the error probability as small as you like?
8. What is an approximation ratio, and why does the vertex-cover matching algorithm have ratio 2?

<details>
<summary>Answers</summary>

1. A Las Vegas algorithm is always correct but its running time is random (randomised quicksort, quickselect). A Monte Carlo algorithm has bounded time but may give a wrong answer with small probability (Miller-Rabin, Karger's min cut, count-min sketch).
2. The pivot is chosen by coin flips, not by position, so the sequence of splits depends only on the random choices. The expected number of comparisons is about `2 n ln n` for every input, and a bad input cannot be prepared in advance.
3. Each step discards the side that cannot contain the answer and recurses into just one side, which on average is a constant fraction of the data. The work forms a geometric series (`n + n/2 + ...`), totalling `O(n)`; sorting must handle both sides.
4. The median of the group medians has at least `3n/10` elements on each side, so the recursive call after partitioning is on at most `7n/10` elements. With `T(n) <= T(n/5) + T(7n/10) + cn` and `1/5 + 7/10 < 1`, the total is linear. Groups of 3 give `1/3 + 2/3 = 1`, which is not enough.
5. Item `i` enters the reservoir with probability `1/i` and survives each later step `j` with probability `1 - 1/j`; the product telescopes to `1/n`. The rule uses only the position `i` seen so far, never the final length.
6. It has `n^n` equally likely sequences of random choices but `n!` orderings, and `n^n` is not a multiple of `n!` for `n >= 3`, so the orderings cannot all be equally likely. Fisher-Yates uses `n!` sequences and hits each ordering exactly once.
7. A prime is never declared composite, so an answer of "composite" is certain, and only "probably prime" can be wrong. For any composite, at most a quarter of the bases are liars, so `k` independent random bases leave an error of at most `4^-k`.
8. It is the worst-case ratio of the algorithm's value to the optimum (for minimisation). The matching edges share no endpoints, so any cover needs at least one vertex per matching edge (`OPT >= |M|`), while the algorithm outputs two vertices per matching edge (`2|M| <= 2 OPT`).

</details>

[Back to Algorithms](../README.md)
