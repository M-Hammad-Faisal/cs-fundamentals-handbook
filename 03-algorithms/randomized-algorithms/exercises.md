# Randomised Algorithms: Exercises

These problems go with the [Randomised Algorithms lesson](README.md). Try each one before opening its solution.

## Problems

### Las Vegas, Monte Carlo and Randomised Selection

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# 10.4515 82

rng = random.Random(3)
trials = 5000
misses = sum(monte_carlo_find(array, rng, 10) is None for _ in range(trials))
# 0.3574 0.3486784401000001

def majority_failure(p_correct, runs):
    """Probability that at most half of an odd number of independent runs are correct."""
    return sum(math.comb(runs, i) * p_correct ** i * (1 - p_correct) ** (runs - i) for i in range(runs // 2 + 1))

for runs in (1, 5, 21, 101):
    print(runs, f"{majority_failure(0.7, runs):.2g}", f"{majority_failure(0.5, runs):.2g}")
# 1 0.3 0.5
# 5 0.16 0.5
# 21 0.026 0.5
# 101 1.3e-05 0.5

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
# first-element pivot on sorted input: 80199

runs = []
for seed in range(30):
    rng = random.Random(seed)
    runs.append(comparisons(sorted_input, lambda a: rng.choice(a)))
# random pivot, 30 seeded runs: min 3601 mean 3916 max 4409
# 2 n ln n = 4793 and n(n+1)/2 = 80200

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

counter = [0]
# 7 5000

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

</details>

1. Count the comparisons of the first-pivot quicksort on a **reverse-sorted** list of 300 numbers, and compare with the random-pivot average over 20 seeds.
2. Use quickselect to find the median of 1,001 seeded random integers and check it against `statistics.median`.
3. Estimate pi by Monte Carlo: sample points in the unit square and count how many fall inside the quarter circle. Try 100, 10,000 and 1,000,000 samples with a fixed seed.
4. A Monte Carlo test with one-sided error fails with probability at most `1/4`. How many independent runs push the failure chance below one in a million?
5. Turn the Monte Carlo search of section 2 into a Las Vegas one by retrying until it succeeds, and measure the average number of rounds with a budget of 10 probes.
6. Write `smallest_k(a, k, rng)` that returns the `k` smallest values in order, using one quickselect and then a sort of only those values.

<details>
<summary>Solutions</summary>

1. Reverse-sorted input is just as bad as sorted input for a first-element pivot.

```python no-run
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

```python no-run
import statistics
rng = random.Random(61)
values = [rng.randrange(100_000) for _ in range(1001)]
median = quickselect(values, 500, rng, [0])
print(median, statistics.median(values), median == statistics.median(values))
# 48182 48182 True
```

3. The fraction of points with `x*x + y*y <= 1` estimates `pi / 4`. The error shrinks roughly like `1 / sqrt(samples)`: 100 times more samples buys about 10 times less error.

```python no-run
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

```python no-run
print(math.ceil(math.log(10 ** -6) / math.log(1 / 4)))
# 10
```

5. Each round succeeds with probability `1 - 0.9^10`, so the expected number of rounds is its reciprocal.

```python no-run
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

```python no-run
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

### Random Sampling, Shuffling and Sketches

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random
import math
import hashlib
from collections import Counter
from itertools import product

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
# [(0, 9076), (1, 9063), (2, 9044), (3, 9035), (4, 8990), (5, 9002), (6, 8884), (7, 8919), (8, 9043), (9, 8944)]
# largest deviation from 9000.0 is 116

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
# [((0, 1, 2), 4), ((0, 2, 1), 5), ((1, 0, 2), 5), ((1, 2, 0), 5), ((2, 0, 1), 4), ((2, 1, 0), 4)]
# [((0, 1, 2), 1), ((0, 2, 1), 1), ((1, 0, 2), 1), ((1, 2, 0), 1), ((2, 0, 1), 1), ((2, 1, 0), 1)]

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
# table: 5 rows x 272 columns = 1360 counters for 9497 distinct items
# underestimates: 0 | largest overestimate: 198 | bound epsilon*N: 500.0
# items over the bound: 0
# most common item: ('item0', 4804) estimated 4868

class BloomFilter:
    def __init__(self, bits, hashes):
        self.bits, self.hashes = [False] * bits, hashes

    def _slots(self, item):
        for i in range(self.hashes):
            digest = hashlib.blake2b(f"{i}:{item}".encode(), digest_size=8).digest()
            yield int.from_bytes(digest, "big") % len(self.bits)

    def add(self, item):
        for slot in self._slots(item):
            self.bits[slot] = True

    def __contains__(self, item):
        return all(self.bits[slot] for slot in self._slots(item))

M, K = 10_000, 7
for n in (500, 1000, 2000, 4000):
    bloom = BloomFilter(M, K)
    for i in range(n):
        bloom.add(f"user{i}")
    missed = sum(f"user{i}" not in bloom for i in range(n))
    false_yes = sum(f"ghost{i}" in bloom for i in range(10_000))
    print(n, "missed:", missed, "| false positive rate:", false_yes / 10_000, "| formula:", round((1 - math.exp(-K * n / M)) ** K, 4))
# 500 missed: 0 | false positive rate: 0.0002 | formula: 0.0002
# 1000 missed: 0 | false positive rate: 0.0079 | formula: 0.0082
# 2000 missed: 0 | false positive rate: 0.1354 | formula: 0.1378
# 4000 missed: 0 | false positive rate: 0.6362 | formula: 0.6446
```

</details>

1. Write `reservoir_one(stream, rng)` that keeps a single uniform item, and check its frequencies on 5 items.
2. Show that the off-by-one "Sattolo" variant (pick `j` in `0..i-1` in Fisher-Yates) cannot produce every ordering of 4 items.
3. Compute the width and depth of a count-min sketch for `epsilon = 0.001` and `delta = 0.01`.
4. For a Bloom filter with `m = 10_000` bits and `n = 1_000` items, which `k` from 1 to 15 minimises the formula's false positive rate?
5. Merge two count-min sketches built from two halves of a stream and confirm that the result equals the sketch of the whole stream.
6. In a reservoir of size 10 over a stream of 1,000 items, what is the probability that item 1 survives to the end? Show the product and the simple answer.

<details>
<summary>Solutions</summary>

1. Item `i` replaces the held item with probability `1/i`.

```python no-run
def reservoir_one(stream, rng):
    held = None
    for i, item in enumerate(stream, start=1):
        if rng.randrange(i) == 0:
            held = item
    return held

rng = random.Random(81)
print(sorted(Counter(reservoir_one("abcde", rng) for _ in range(10_000)).items()))
# [('a', 2003), ('b', 1961), ('c', 1984), ('d', 2058), ('e', 1994)]
```

Each letter appears close to 2,000 times.

2. Enumerate every choice sequence. Only the single-cycle permutations appear: `3! = 6` of the `24`.

```python no-run
def sattolo(a, choices):
    a = list(a)
    for i, j in zip(range(len(a) - 1, 0, -1), choices):
        a[i], a[j] = a[j], a[i]
    return tuple(a)

results = Counter(sattolo(range(4), c) for c in product(*[range(i) for i in range(3, 0, -1)]))
print(len(results), any(p[0] == 0 for p in results))
# 6 False
```

No result leaves item 0 in place.

3. Use the two formulas.

```python no-run
print(math.ceil(math.e / 0.001), math.ceil(math.log(1 / 0.01)))
# 2719 5
```

4. Evaluate the formula for each `k`. The theory says the best `k` is near `(m/n) ln 2`, about 6.9.

```python no-run
rates = {k: (1 - math.exp(-k * 1000 / 10_000)) ** k for k in range(1, 16)}
best_k = min(rates, key=rates.get)
print(best_k, round(rates[best_k], 4))
# 7 0.0082
```

5. Cell-by-cell addition works because each cell is just a sum of increments.

```python no-run
whole, first, second = (CountMinSketch(0.01, 0.01) for _ in range(3))
for index, item in enumerate(stream[:4000]):
    whole.add(item)
    (first if index < 2000 else second).add(item)
merged = [[x + y for x, y in zip(r1, r2)] for r1, r2 in zip(first.table, second.table)]
print(merged == whole.table)
# True
```

6. Item 1 is in the reservoir from the start and survives step `i` with probability `1 - 1/i` for each `i > 10`, so the product telescopes to `10/1000`.

```python no-run
survive = 1.0
for i in range(11, 1001):
    survive *= 1 - 1 / i
print(round(survive, 6), 10 / 1000)
# 0.01 0.01
```

</details>

### Monte Carlo Tests

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random
import math
from itertools import combinations

def mat_vec(m, v):
    return [sum(x * y for x, y in zip(row, v)) for row in m]

def freivalds(a, b, c, rng, rounds):
    """False means 'certainly A*B != C'; True means 'probably equal'."""
    for _ in range(rounds):
        r = [rng.randrange(2) for _ in range(len(c))]
        if mat_vec(a, mat_vec(b, r)) != mat_vec(c, r):
            return False
    return True

def mat_mul(a, b):
    columns = list(zip(*b))
    return [[sum(x * y for x, y in zip(row, col)) for col in columns] for row in a]

rng = random.Random(5)
size = 30
A = [[rng.randrange(10) for _ in range(size)] for _ in range(size)]
B = [[rng.randrange(10) for _ in range(size)] for _ in range(size)]
C = mat_mul(A, B)
wrong = [row[:] for row in C]
wrong[3][17] += 1                                                    # a single bad entry out of 900
# True False
for rounds in (1, 2, 5, 10):
    fooled = sum(freivalds(A, B, wrong, rng, rounds) for _ in range(2000))
    print(rounds, "rounds: fooled", fooled / 2000, "| bound", 0.5 ** rounds)
# 1 rounds: fooled 0.4955 | bound 0.5
# 2 rounds: fooled 0.25 | bound 0.25
# 5 rounds: fooled 0.0325 | bound 0.03125
# 10 rounds: fooled 0.001 | bound 0.0009765625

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
# disagreements with the sieve below 10000: []

def fermat_passes_all_coprime_bases(n):
    return all(pow(a, n - 1, n) == 1 for a in range(2, n) if math.gcd(a, n) == 1)

carmichael = [561, 1105, 1729, 2465, 2821, 6601, 8911]
# [(561, True, False), (1105, True, False), (1729, True, False), (2465, True, False), (2821, True, False), (6601, True, False), (8911, True, False)]

composites = [n for n in range(4, LIMIT) if not truth[n]]
fermat2 = [n for n in composites if pow(2, n - 1, n) == 1]
strong2 = [n for n in composites if miller_rabin_round(n, 2)]
# 22 composites below 10000 fool a single base-2 Fermat test; 5 fool a single base-2 Miller-Rabin round
# [2047, 3277, 4033, 4681, 8321]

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

</details>

1. List the composites below 3,000 that fool a single Miller-Rabin round with base 2.
2. For the 8-vertex graph of section 4, a single Karger run succeeds with probability at least `2 / (n (n-1))`. How many independent runs guarantee a failure probability under 1%?
3. Use `is_probable_prime` to find the first prime larger than `10^12`.
4. Count how many of the bases from 2 to `n - 2` are liars for `n = 2047` and compare with the quarter bound.
5. Find a vector that fails to expose the wrong matrix of section 2, and say what property it has.
6. Run `karger_repeated` on a ring of 8 vertices. What is the minimum cut, and why is every run successful?

<details>
<summary>Solutions</summary>

1. Test every odd composite with one round at base 2.

```python no-run
print([n for n in range(3, 3000, 2) if not truth[n] and miller_rabin_round(n, 2)])
# [2047]
```

This is the smallest **strong pseudoprime** to base 2. Adding base 3 catches it.

2. Solve `(27/28)^r < 0.01`.

```python no-run
p = 2 / (8 * 7)
print(math.ceil(math.log(0.01) / math.log(1 - p)))
# 127
```

The bound is conservative: the measured success rate was much higher, so far fewer runs sufficed.

3. Scan upwards from the next integer.

```python no-run
candidate = 10 ** 12 + 1
while not is_probable_prime(candidate, random.Random(91)):
    candidate += 1
print(candidate)
# 1000000000039
```

4. A liar is a base for which the round says "probably prime".

```python no-run
liars = sum(miller_rabin_round(2047, a) for a in range(2, 2046))
print(liars, 2044, round(liars / 2044, 4))
# 240 2044 0.1174
```

Far below a quarter. The bound is about the worst composites, not typical ones.

5. Any vector with 0 in column 17 gives both sides the same value, because the changed entry is multiplied by 0.

```python no-run
blind = [1] * size
blind[17] = 0
print(mat_vec(A, mat_vec(B, blind)) == mat_vec(wrong, blind))
# False
```

6. A ring needs 2 cut edges. Contracting a ring always leaves a smaller ring, so the final two super-vertices are joined by exactly 2 edges.

```python no-run
ring = [(i, (i + 1) % 8) for i in range(8)]
print(brute_force_min_cut(8, ring), sorted({karger_once(8, ring, random.Random(s)) for s in range(200)}))
# 2 [2]
```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Las Vegas, Monte Carlo and Randomised Selection](01-las-vegas-monte-carlo-and-selection.md) · [Random Sampling, Shuffling and Sketches](02-sampling-shuffling-and-sketches.md) · [Monte Carlo Tests](03-randomised-testing-primality-and-cuts.md)
