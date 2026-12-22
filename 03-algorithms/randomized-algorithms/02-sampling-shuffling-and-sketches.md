# Random Sampling, Shuffling and Sketches

**Prerequisites:** [Las Vegas, Monte Carlo and selection](01-las-vegas-monte-carlo-and-selection.md), [probability, distributions and Bayes](../../00-foundations/math-for-cs/probability-distributions-and-bayes.md) and [hash tables, dict and set internals and Bloom filters](../../02-data-structures/hash-tables/03-dict-set-internals-and-bloom-filters.md).

## 1. In plain words

Three everyday jobs need randomness that is **fair**: pick a few items from a crowd too big to keep (sampling), put a deck into a random order (shuffling), and keep a rough tally of far more things than you have room to list (sketches). Each has a short correct method and a tempting wrong one.

## 2. Reservoir sampling: a fair sample from a stream of unknown length

You want one item chosen uniformly from a stream (log lines, tweets, sensor readings) that you can read **once** and whose length you do not know in advance. Analogy: a lottery host walks along an endless conveyor belt of tickets, holding one ticket in hand. When ticket number `i` goes by, the host swaps it for the one in hand with probability `1/i`.

Why that works: ticket `i` is picked up with probability `1/i` and then survives every later swap `j = i+1, ..., n` with probability `(1 - 1/j)`. The product telescopes:

`(1/i) * (i/(i+1)) * ((i+1)/(i+2)) * ... * ((n-1)/n) = 1/n`

so every ticket ends up in hand with the same probability `1/n`, whatever `n` turns out to be. For a sample of `k`, keep a reservoir of `k` items: the first `k` go in; item number `i > k` replaces a random reservoir slot with probability `k/i`. This is **Algorithm R**, and it uses `O(k)` memory.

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
print(sorted(counts.items()))
# [(0, 9076), (1, 9063), (2, 9044), (3, 9035), (4, 8990), (5, 9002), (6, 8884), (7, 8919), (8, 9043), (9, 8944)]
print("largest deviation from", expected_each, "is", round(max(abs(c - expected_each) for c in counts.values())))
# largest deviation from 9000.0 is 116
```
```

Each of the 10 items should appear in the sample about `30000 * 3 / 10 = 9000` times. The counts range from 8,884 to 9,076, and the largest deviation, 116, is about 1.5 standard deviations (the standard deviation of one count is `sqrt(30000 * 0.3 * 0.7) = 79`). With ten counts, the largest of them typically lies one to two standard deviations out, so this is exactly what a fair sampler looks like. A sampler that favoured early or late items would show a clear slope across the counts.

## 3. Shuffling: Fisher-Yates and the classic mistake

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

## 4. Hashing-based sketches

Hash functions turn random-looking choices into compact summaries. Three well-known structures trade exactness for tiny memory (the first is covered in [hash tables, dict and set internals and Bloom filters](../../02-data-structures/hash-tables/03-dict-set-internals-and-bloom-filters.md)):

- **Bloom filter**: "have I seen this?" in a bit array and several hash functions. Answers are "definitely not" or "probably yes"; it can give false positives, never false negatives.
- **Count-min sketch**: "about how many times have I seen this item?" A small grid of counters, one row per hash function. To add an item, increase one counter per row; to query it, take the **minimum** across rows. Collisions only ever add to a counter, so the estimate **never undercounts**, and it overcounts by at most `epsilon * N` (`N` = total items) with probability at least `1 - delta`, using width `ceil(e / epsilon)` and depth `ceil(ln(1 / delta))`.
- **HyperLogLog**: "about how many distinct items?" using a few kilobytes by tracking the longest run of leading zeros in hashed values. Not implemented here, but it is a Monte Carlo estimator with a typical error of a few per cent.

### 4.1 Count-min sketch

```python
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

### 4.2 A Bloom filter, and how full is too full

A Bloom filter sets `k` bits per item and answers "probably yes" only if all `k` bits of the query are set. With `m` bits, `n` items and `k` hash functions, the expected false positive rate is about `(1 - e^(-kn/m))^k`. The experiment below fixes `m` and `k` and keeps adding items.

```python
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

No stored item is ever missed. The false positive rate matches the formula closely and gets steadily worse as the filter fills: a filter sized for 1,000 items is close to useless at 4,000. Size it for the number of items you expect.

| Structure | Question | Error | Can delete? |
|-----------|----------|-------|-------------|
| `set` / `dict` | exact membership or count | none | yes |
| Bloom filter | is it in the set? | false positives only | not in the plain version |
| Count-min sketch | how often? | overcounts only (when only adding) | yes, with decrements that never go below the true count |
| HyperLogLog | how many distinct? | both directions, a few per cent | no |

## 5. What changes in real systems

- **Use the library:** `random.shuffle` is Fisher-Yates, and `random.sample` draws without replacement from a sequence you already hold. Reservoir sampling is for streams.
- **Security:** card games, lotteries and tokens need the `secrets` module (or `random.SystemRandom`), because the default generator is predictable.
- **Stable hashing:** sketches that are saved, merged or shared between processes need a hash that gives the same value everywhere. Python's `hash()` of a string changes between runs by default.
- **Merging:** two count-min sketches with identical size and hash functions merge by adding cells; two Bloom filters merge by OR-ing bits. That suits distributed counting.

## 6. Common mistakes

- Replacing a reservoir slot with probability `1/k` or a constant instead of `k/i`.
- Using an index range that is off by one (`randrange(i)` versus `randrange(i + 1)`), which silently biases a shuffle or a sample.
- Shuffling by swapping each position with a random position **anywhere**.
- Treating a sketch estimate as exact, or deleting from a plain Bloom filter.
- Building a sketch with `hash()` and then comparing results from two different runs.

## 7. Two real-world examples

*Sampling requests from a never-ending log.* Engineers want 1,000 requests to inspect, without storing everything and without knowing how many will arrive before the audit window closes. A reservoir holds exactly 1,000 entries and at any moment they are a fair sample of everything seen so far.

*Spotting unusually busy clients.* A gateway keeps a count-min sketch keyed by client address. Its memory is fixed however many addresses appear. An estimate may be somewhat high but never low, so a heavy client cannot slip under the threshold.

## 8. Practice

1. Write `reservoir_one(stream, rng)` that keeps a single uniform item, and check its frequencies on 5 items.
2. Show that the off-by-one "Sattolo" variant (pick `j` in `0..i-1` in Fisher-Yates) cannot produce every ordering of 4 items.
3. Compute the width and depth of a count-min sketch for `epsilon = 0.001` and `delta = 0.01`.
4. For a Bloom filter with `m = 10_000` bits and `n = 1_000` items, which `k` from 1 to 15 minimises the formula's false positive rate?
5. Merge two count-min sketches built from two halves of a stream and confirm that the result equals the sketch of the whole stream.
6. In a reservoir of size 10 over a stream of 1,000 items, what is the probability that item 1 survives to the end? Show the product and the simple answer.

<details>
<summary>Solutions</summary>

1. Item `i` replaces the held item with probability `1/i`.

```python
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

```python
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

```python
print(math.ceil(math.e / 0.001), math.ceil(math.log(1 / 0.01)))
# 2719 5
```

4. Evaluate the formula for each `k`. The theory says the best `k` is near `(m/n) ln 2`, about 6.9.

```python
rates = {k: (1 - math.exp(-k * 1000 / 10_000)) ** k for k in range(1, 16)}
best_k = min(rates, key=rates.get)
print(best_k, round(rates[best_k], 4))
# 7 0.0082
```

5. Cell-by-cell addition works because each cell is just a sum of increments.

```python
whole, first, second = (CountMinSketch(0.01, 0.01) for _ in range(3))
for index, item in enumerate(stream[:4000]):
    whole.add(item)
    (first if index < 2000 else second).add(item)
merged = [[x + y for x, y in zip(r1, r2)] for r1, r2 in zip(first.table, second.table)]
print(merged == whole.table)
# True
```

6. Item 1 is in the reservoir from the start and survives step `i` with probability `1 - 1/i` for each `i > 10`, so the product telescopes to `10/1000`.

```python
survive = 1.0
for i in range(11, 1001):
    survive *= 1 - 1 / i
print(round(survive, 6), 10 / 1000)
# 0.01 0.01
```

</details>

## 9. Check yourself

1. Why does reservoir sampling give each of `n` items the same chance, even though `n` is unknown at the start?
2. How much memory does a reservoir of size `k` need?
3. Why is "swap each position with a random position anywhere" a biased shuffle?
4. Why does a count-min sketch never undercount when items are only added?
5. Which kind of error can a Bloom filter make, and which can it not?
6. Why is Python's `hash()` a poor choice for a sketch that is saved to disk?
7. When should you use `secrets` rather than `random`?

<details>
<summary>Answers</summary>

1. Item `i` enters with probability `k/i` and survives each later step `j` with probability `1 - 1/j`; the product telescopes to `k/n`. The rule uses only the position seen so far.
2. `O(k)`, independent of the length of the stream.
3. It has `n^n` equally likely choice sequences but `n!` orderings, and `n^n` is not a multiple of `n!` for `n >= 3`.
4. Every occurrence increases the item's own cell in each row; collisions only add more, so the minimum is at least the true count.
5. False positives are possible; false negatives are not (in the plain filter with no deletions).
6. String hashes are randomised per process by default, so a reloaded sketch would look in different cells.
7. When someone could gain by predicting the value: tokens, keys, draws with money at stake.

</details>

[Back to Algorithms](../README.md)
