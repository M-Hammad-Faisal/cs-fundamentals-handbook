# Sparse Tables and Sqrt Decomposition

**Prerequisites:** [prefix sums and Fenwick trees](01-prefix-sums-and-fenwick.md), [Big-O](../../01-complexity/big-o/README.md). Related: [segment trees](02-segment-trees.md).

## 1. In plain words

Two more ways to precompute. A **sparse table** pre-prints the answer for every block whose length is a power of two, for data that never changes. **Sqrt decomposition** cuts the array into a few big blocks and remembers each block's total, like counting money in bundles of notes. Ranges are half-open: `a[l:r]` includes `l` and excludes `r`.

## 2. Sparse tables

`table[j][i]` is the answer for `a[i : i + 2^j]`, built from the row below: `table[j][i] = op(table[j-1][i], table[j-1][i + 2^(j-1)])`. There are about `log n` rows of up to `n` entries: `O(n log n)` build time and memory.

**The overlap trick.** For a query of length `L`, let `k` be the largest power with `2^k <= L`. Two blocks of length `2^k`, one starting at `l` and one ending at `r`, cover the whole range and may **overlap** in the middle. If the operation is **idempotent** (`op(x, x) = x`), seeing some elements twice does no harm, so the query is two lookups: `O(1)`. Minimum, maximum, gcd and bitwise and/or are idempotent. **Sum is not**.

```python
import math
import random

class SparseTable:
    """Static range queries for an idempotent operation (op(x, x) == x): min, max, gcd, and, or."""
    def __init__(self, values, op=min):
        self.op, n = op, len(values)
        self.table = [list(values)]                      # table[j][i] = op over values[i : i + 2**j]
        j = 1
        while (1 << j) <= n:
            prev, half = self.table[-1], 1 << (j - 1)
            self.table.append([op(prev[i], prev[i + half]) for i in range(n - (1 << j) + 1)])
            j += 1

    def query(self, l, r):                               # values[l:r], needs l < r
        k = (r - l).bit_length() - 1                     # biggest power of two that fits: 2**k <= r - l
        return self.op(self.table[k][l], self.table[k][r - (1 << k)])   # two blocks that may overlap

st = SparseTable([5, 2, 7, 1, 9, 3, 6, 4])
for row in st.table:
    print(row)
# [5, 2, 7, 1, 9, 3, 6, 4]
# [2, 2, 1, 1, 3, 3, 4]
# [1, 1, 1, 1, 3]
# [1]
print(st.query(2, 7), st.query(0, 8), st.query(3, 4))
# 1 1 1

wrong = SparseTable([5, 2, 7, 1, 9, 3, 6, 4], op=lambda a, b: a + b)
print(wrong.query(1, 4), 2 + 7 + 1)                      # overlapping blocks count the middle twice
# 17 10
```

The four printed rows are the table levels (block lengths 1, 2, 4, 8). The last line shows the failure on purpose: with `+` the query `a[1:4]` returns 17 instead of 10, because the middle element `7` is in both blocks. Use prefix sums for static sums.

**Which `k`?** For `query(2, 7)` the length is 5, so `k = 2`: the blocks are `a[2:6]` and `a[3:7]`, overlapping in three elements.

## 3. Returning the position, not just the value

Store **indices** and compare the values behind them. Choosing the smaller index value pair is still idempotent, so the trick holds:

```python
a = [5, 2, 7, 1, 9, 1, 6, 4]
where = SparseTable(range(len(a)), op=lambda i, j: min(i, j, key=lambda x: (a[x], x)))
print(where.query(0, 3), where.query(2, 8), where.query(4, 8))
# 1 3 5
```

Ties go to the leftmost position because the key is `(value, index)`.

## 4. Sqrt decomposition

Split the array into blocks of about `sqrt(n)` elements and store each block's total. A query walks a few single elements at the ragged edges and jumps over whole blocks; an update fixes one block total.

```python
class SqrtSum:
    """Point update + range sum with ~sqrt(n) blocks: O(1) update, O(sqrt n) query."""
    def __init__(self, values):
        self.a = list(values)
        self.b = max(1, math.isqrt(len(values)))         # block size
        self.blocks = [sum(self.a[i:i + self.b]) for i in range(0, len(self.a), self.b)]
    def update(self, i, value):
        self.blocks[i // self.b] += value - self.a[i]
        self.a[i] = value
    def range_sum(self, l, r):
        total, i = 0, l
        while i < r and i % self.b:                      # ragged left edge, element by element
            total += self.a[i]; i += 1
        while i + self.b <= r:                           # whole blocks in one step each
            total += self.blocks[i // self.b]; i += self.b
        while i < r:                                     # ragged right edge
            total += self.a[i]; i += 1
        return total

sq = SqrtSum([5, 2, 7, 1, 9, 3, 6, 4, 8])
print(sq.b, sq.blocks)
# 3 [14, 13, 18]
print(sq.range_sum(1, 8))
# 32
sq.update(4, 0)
print(sq.blocks, sq.range_sum(1, 8))
# [14, 4, 18] 23
```

**Why `sqrt(n)`?** A query costs about `2b` edge steps plus `n / b` block jumps. A bigger block makes the edges longer; a smaller one makes more jumps. The two are balanced when `b` is about `sqrt(n)`:

```python
def worst_steps(n, b):
    """Largest number of additions any range_sum needs with block size b."""
    worst = 0
    for l in range(n):
        for r in range(l + 1, n + 1):
            first = -(-l // b) * b                    # first block boundary at or after l
            last = r // b * b                         # last boundary at or before r
            steps = r - l if first > last else (first - l) + (last - first) // b + (r - last)
            worst = max(worst, steps)
    return worst

for b in (2, 5, 10, 20, 50):
    print(b, worst_steps(100, b))
# 2 50
# 5 26
# 10 26
# 20 41
# 50 98
```

For `n = 100` the block sizes 5 and 10 tie as the best of those tried, and both extremes are much worse.

### Range add on blocks

Keep one pending add per block, exactly like a lazy tag one level deep:

```python
class SqrtRangeAdd:
    def __init__(self, values):
        self.a = list(values)
        self.b = max(1, math.isqrt(len(values)))
        self.total = [sum(self.a[i:i + self.b]) for i in range(0, len(self.a), self.b)]
        self.add = [0] * len(self.total)
    def range_add(self, l, r, v):
        i = l
        while i < r:
            k = i // self.b
            end = min((k + 1) * self.b, len(self.a))
            if i == k * self.b and end <= r:          # the whole block: note it and move on
                self.add[k] += v
                self.total[k] += v * (end - i)
                i = end
            else:                                     # part of a block: change elements
                self.a[i] += v
                self.total[k] += v
                i += 1
    def value(self, i):
        return self.a[i] + self.add[i // self.b]

s = SqrtRangeAdd([0] * 10)
s.range_add(1, 8, 5)
print([s.value(i) for i in range(10)])
# [0, 5, 5, 5, 5, 5, 5, 5, 0, 0]
print(s.add, s.total)
# [0, 5, 0, 0] [10, 15, 10, 0]
```

## 5. Differential test

```python
def differential_static(seed, n=64):
    rng = random.Random(seed)
    a = [rng.randrange(1, 1000) for _ in range(n)]
    tables = [(SparseTable(a, min), min), (SparseTable(a, max), max),
              (SparseTable(a, math.gcd), lambda xs: math.gcd(*xs))]
    sq = SqrtSum(a)
    for l in range(n):
        for r in range(l + 1, n + 1):
            for table, ref in tables:
                assert table.query(l, r) == ref(a[l:r])
            assert sq.range_sum(l, r) == sum(a[l:r])
    return n * (n + 1) // 2

print(differential_static(0), differential_static(1))
# 2080 2080
```

Every possible range of a 64-element array (2080 ranges) is checked against brute force.

## 6. Choosing a range structure

| Structure | Build | Point update | Range query | Memory | Works for | Typical uses |
|-----------|-------|--------------|-------------|--------|-----------|--------------|
| Prefix sums | `O(n)` | `O(n)` (rebuild) | `O(1)` | `n` | invertible ops (sum, xor) | static totals, image sums |
| Fenwick tree | `O(n)` | `O(log n)` | `O(log n)` | `n` | invertible ops; counts | leaderboards, rank, inversion counting |
| Segment tree | `O(n)` | `O(log n)` | `O(log n)` | `2n` to `4n` | any associative op | min/max/gcd with updates |
| Lazy segment tree | `O(n)` | `O(log n)` range | `O(log n)` | two arrays of `4n` | ops with composable tags | range add, range assign |
| Sparse table | `O(n log n)` | none (rebuild) | `O(1)` | `n log n` | idempotent ops | static range minimum |
| Sqrt decomposition | `O(n)` | `O(1)` for sums | `O(sqrt n)` | `n` | almost anything | quick solutions, odd operations |

How to choose, in order:

1. Never updated? Sum: prefix sums. Min or max: sparse table.
2. Point updates and sums (or counts)? Fenwick tree: shortest code, smallest memory.
3. Point updates with min, max, gcd or anything non-invertible? Segment tree.
4. Range updates? Lazy segment tree (or two Fenwick trees for add plus sum).

## 7. What changes in real systems

- **Inside other algorithms.** The lowest common ancestor of two tree nodes reduces to a range minimum over an Euler tour of the tree; the longest common prefix of two suffixes reduces to a range minimum over the LCP array of a suffix array. Sparse tables give `O(1)` queries for both.
- **Memory.** `n log n` entries add up: for a million values that is about 20 million entries.
- **Blocks are everywhere.** Storing a summary per page or per chunk of a file is sqrt decomposition in spirit, with the block size chosen by the storage unit.

## 8. Common mistakes

1. **A sparse table with sum or product.** The overlap double counts.
2. **Querying an empty range.** `query(l, l)` has no block; require `l < r`.
3. **Updating the data and not rebuilding** the table.
4. **A block size of zero** for tiny arrays. Use `max(1, isqrt(n))`.
5. **Forgetting the pending block add** when reading one value.
6. **Updating a block minimum carelessly.** If the smallest value grows, the block must be rescanned.

## 9. Two real-world examples

*Both are illustrative scenarios, not descriptions of a specific product.*

**Last year's weather.** Analysts ask for the minimum temperature in any window of last year's data. It never changes, so a sparse table answers in two lookups.

**A log viewer.** Log lines are grouped into chunks, each remembering its error count. "Errors between line 10,000 and 90,000" adds whole chunks and scans only the two partial ones.

## 10. Practice

1. **Spread.** Given daily temperatures, answer "highest minus lowest in `a[l:r]`" in `O(1)`.
2. **Table size.** How many entries does a sparse table over 1,000 values hold?
3. **Common divisor.** Find the longest window of `[12, 18, 6, 9, 15, 4]` whose gcd is greater than 1.
4. **Block maximum.** Write a sqrt structure for point update and range maximum.
5. **By hand.** Which two blocks answer `query(1, 8)`?
6. **Trade-off.** You have 10 million updates and 10 queries. Which structure from the table, or none?

<details>
<summary>Solutions</summary>

1. Max and min are idempotent, so build two sparse tables and subtract.

```python
temps = [14, 9, 21, 17, 3, 12, 25, 8]
lo_tab, hi_tab = SparseTable(temps, min), SparseTable(temps, max)
def spread(l, r):
    return hi_tab.query(l, r) - lo_tab.query(l, r)
print(spread(1, 5), spread(4, 8))
# 18 22
```
```

2. Row `j` has `n - 2^j + 1` entries, for `j` from 0 to 9.

```python
print(sum(1000 - 2 ** j + 1 for j in range(10)), sum(map(len, SparseTable([0] * 1000).table)))
# 8987 8987
```

3. Each gcd query is `O(1)`, and a window that works stays workable when shrunk, so slide two pointers.

```python
g = SparseTable([12, 18, 6, 9, 15, 4], math.gcd)
best, l = 0, 0
for r in range(1, 7):
    while l < r and g.query(l, r) == 1:
        l += 1
    best = max(best, r - l)
print(best)
# 5
```

4. An update rescans one block, `O(sqrt n)`.

```python
class SqrtMax:
    def __init__(self, values):
        self.a = list(values)
        self.b = max(1, math.isqrt(len(values)))
        self.m = [max(self.a[i:i + self.b]) for i in range(0, len(self.a), self.b)]
    def update(self, i, v):
        self.a[i] = v
        k = i // self.b
        self.m[k] = max(self.a[k * self.b:(k + 1) * self.b])
    def query(self, l, r):
        best, i = -math.inf, l
        while i < r:
            if i % self.b == 0 and i + self.b <= r:
                best = max(best, self.m[i // self.b]); i += self.b
            else:
                best = max(best, self.a[i]); i += 1
        return best

m = SqrtMax([3, 8, 2, 9, 4, 7, 1, 5, 6])
m.update(3, 0)
print(m.query(0, 9), m.query(2, 6))
# 8 7
```

5. The length is 7, so `k = 2`: blocks `a[1:5]` and `a[4:8]`.
6. A plain array: `O(1)` per update, and 10 queries of `O(n)` are cheaper than paying `O(log n)` on 10 million updates.

</details>

## 11. Check yourself

1. What does `table[j][i]` store?
2. Why does a sparse table only work for idempotent operations, and what does that buy?
3. What is the build cost and memory of a sparse table?
4. Why are blocks of size about `sqrt(n)` used?
5. What does a sqrt structure do at the ragged edges of a query?
6. How is a block-level pending add like a lazy tag?
7. Name one problem that reduces to static range minimum.

<details>
<summary>Answers</summary>

1. The answer for the block of length `2^j` starting at `i`.
2. The two blocks may overlap, which is only harmless if `op(x, x) = x`. It buys `O(1)` queries.
3. `O(n log n)` for both.
4. It balances the edge steps (about the block size) against the block jumps (about `n` divided by it).
5. It handles those elements one at a time.
6. It records an update for a whole group without touching its members, and readers add it on.
7. Lowest common ancestor (via an Euler tour), or longest common prefix of two suffixes.

</details>

[Back to Data Structures](../README.md)
