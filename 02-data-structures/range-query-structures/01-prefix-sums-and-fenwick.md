# Prefix Sums and Fenwick Trees

**Prerequisites:** [array techniques](../arrays-strings/02-array-techniques.md), [Big-O](../../01-complexity/big-o/README.md). Related: [segment and Fenwick trees (short version)](../trees/04-segment-and-fenwick-trees.md).

## 1. In plain words

You keep a list of numbers and are asked again and again for the total of a stretch of it, while some numbers keep changing. **Prefix sums** are like the running balance on a bank statement: instant answers, but one correction spoils every later line. A **Fenwick tree** (also called a binary indexed tree) keeps totals of chunks whose sizes are powers of two, so both a correction and a question touch only a few chunks.

Conventions: arrays are 0-based, and a range `l, r` means the **half-open** slice `a[l:r]` (includes `l`, excludes `r`), exactly like Python slices.

| Approach | Update one value | Range sum |
|----------|------------------|-----------|
| Plain array, loop | `O(1)` | `O(n)` |
| Prefix sums | `O(n)` | `O(1)` |
| Fenwick tree | `O(log n)` | `O(log n)` |

## 2. Prefix sums

Keep the running total `prefix[i] = a[0] + ... + a[i-1]`. The sum of any range is the difference of two running totals: `sum(a[l:r]) = prefix[r] - prefix[l]`. Build `O(n)`, query `O(1)`.

```python
import random
from itertools import accumulate

sales = [5, 2, 7, 1, 9, 3, 6, 4]
prefix = [0, *accumulate(sales)]                  # prefix[i] = sum of the first i values
print(prefix)
# [0, 5, 7, 14, 15, 24, 27, 33, 37]

def static_range_sum(l, r):                       # sum of sales[l:r], half-open
    return prefix[r] - prefix[l]

print(static_range_sum(2, 6), sum(sales[2:6]))
# 20 20

sales[3] = 100                                    # one correction...
print(static_range_sum(2, 6), sum(sales[2:6]))    # ...and the prefix array is stale
# 20 119
```

The weakness: one change to `sales[3]` makes every later prefix entry wrong, and repairing costs `O(n)`.

### In two dimensions

For a grid, `P[r][c]` holds the sum of the rectangle from the top left corner up to but not including row `r` and column `c`. Any rectangle is then four lookups: the big corner, minus the strip above, minus the strip to the left, plus the corner that was removed twice.

```python
def prefix_2d(grid):
    rows, cols = len(grid), len(grid[0])
    P = [[0] * (cols + 1) for _ in range(rows + 1)]
    for r in range(rows):
        for c in range(cols):
            P[r + 1][c + 1] = grid[r][c] + P[r][c + 1] + P[r + 1][c] - P[r][c]
    return P

def rect_sum(P, r1, c1, r2, c2):                  # rows r1..r2-1, columns c1..c2-1
    return P[r2][c2] - P[r1][c2] - P[r2][c1] + P[r1][c1]

grid = [[3, 1, 4, 1],
        [5, 9, 2, 6],
        [5, 3, 5, 8]]
P = prefix_2d(grid)
print(rect_sum(P, 1, 1, 3, 3), 9 + 2 + 3 + 5)
# 19 19
```

## 3. The Fenwick tree

Instead of one total per prefix (too much to fix), keep *chunk totals*. Any weight can be balanced using weights 1, 2, 4, 8; likewise any prefix is a few chunks. The Fenwick tree, described by Peter Fenwick in the mid 1990s, stores cell `i` (counting from 1) as the sum of the `lowbit(i)` values that end at `i`, where `lowbit(i) = i & -i` is the value of the lowest set bit of `i`.

In two's complement, `-i` flips every bit above the lowest set bit and keeps that bit, so `i & -i` isolates it. The first part of the code prints which positions each cell covers:

```python
for i in range(1, 9):
    low = i & -i
    print(f"{i} = {i:04b}  lowbit = {low}  covers ({i - low}, {i}]")
# 1 = 0001  lowbit = 1  covers (0, 1]
# 2 = 0010  lowbit = 2  covers (0, 2]
# 3 = 0011  lowbit = 1  covers (2, 3]
# 4 = 0100  lowbit = 4  covers (0, 4]
# 5 = 0101  lowbit = 1  covers (4, 5]
# 6 = 0110  lowbit = 2  covers (4, 6]
# 7 = 0111  lowbit = 1  covers (6, 7]
# 8 = 1000  lowbit = 8  covers (0, 8]

class Fenwick:
    """Binary indexed tree over n values; public indices are 0-based, internal ones 1-based."""
    def __init__(self, n_or_values):
        if isinstance(n_or_values, int):
            self.n, values = n_or_values, [0] * n_or_values
        else:
            values = list(n_or_values); self.n = len(values)
        self.tree = [0] + values
        for i in range(1, self.n + 1):            # O(n) build: push each cell into its parent
            j = i + (i & -i)
            if j <= self.n:
                self.tree[j] += self.tree[i]

    def add(self, i, delta):                      # a[i] += delta
        i += 1
        while i <= self.n:
            self.tree[i] += delta
            i += i & -i                           # climb to the next cell that covers i

    def prefix(self, i):                          # sum of a[0:i]
        total = 0
        while i > 0:
            total += self.tree[i]
            i -= i & -i                           # strip the lowest set bit
        return total

    def range_sum(self, l, r):                    # sum of a[l:r]
        return self.prefix(r) - self.prefix(l)

fw = Fenwick([5, 2, 7, 1, 9, 3, 6, 4])
print(fw.tree[1:])
# [5, 7, 7, 15, 9, 12, 6, 37]
print(fw.range_sum(2, 6), fw.prefix(8))
# 20 37
fw.add(3, 99)                                     # sales[3] changes from 1 to 100
print(fw.range_sum(2, 6))
# 119

def update_path(i):                               # internal cells touched by add(i)
    i, out = i + 1, []
    while i <= 8:
        out.append(i); i += i & -i
    return out

def query_path(i):                                # internal cells read by prefix(i)
    out = []
    while i > 0:
        out.append(i); i -= i & -i
    return out

print(update_path(2), query_path(7))
# [3, 4, 8] [7, 6, 4]
```

The first eight output lines are the coverage table. As a picture for `n = 8`, cell `i` covers `(i - lowbit(i), i]`:

```text
position:   1   2   3   4   5   6   7   8
cell 8:    [------------------------------]
cell 4:    [--------------]
cell 6:                    [------]
cell 2:    [------]
cells 1, 3, 5, 7: one position each
```

- **Prefix query** `prefix(i)`: add cell `i`, then remove its lowest set bit (`i -= i & -i`) and repeat. For `i = 7`: cells 7, 6, 4, which cover `(6,7]`, `(4,6]`, `(0,4]`: all seven positions. At most about `log2 n` cells.
- **Point update** `add(i, d)`: add `d` to cell `i`, then jump to the next cell that covers it (`i += i & -i`). For position index 2 (internal cell 3): cells 3, 4, 8.
- **Range sum** is `prefix(r) - prefix(l)`.
- **Build** in `O(n)`: every cell pushes its total into its parent `i + lowbit(i)`.

The line `[5, 7, 7, 15, 9, 12, 6, 37]` is the tree array: for example cell 4 holds 15 = 5 + 2 + 7 + 1.

To **set** a value rather than add to it, keep a copy of the array and add the difference `new - old`.

## 4. Variants

**Range add, point query.** Store the **difference array** (`d[i] = a[i] - a[i-1]`) in a Fenwick tree; adding `v` to `a[l:r]` is `add(l, v)` and `add(r, -v)`, and a point query is a prefix sum.

**Order statistics.** Use the tree to store **counts** of each value; then "k-th smallest" is a binary descent over the cells, in `O(log n)`.

```python
class RangeAddPointQuery:
    """Add v to every a[l:r]; read one element. A Fenwick tree over the difference array."""
    def __init__(self, n):
        self.fw = Fenwick(n + 1)
    def range_add(self, l, r, v):
        self.fw.add(l, v)
        self.fw.add(r, -v)                        # cancel the bump at r (index n is a harmless spare cell)
    def point(self, i):
        return self.fw.prefix(i + 1)

class CountingFenwick(Fenwick):
    """Fenwick tree of non-negative counts that can also find the k-th smallest item."""
    def kth(self, k):                             # smallest index whose prefix count reaches k (1-based k)
        pos, step = 0, 1 << self.n.bit_length()
        while step:
            nxt = pos + step
            if nxt <= self.n and self.tree[nxt] < k:
                pos = nxt
                k -= self.tree[nxt]               # skip the whole block, then look inside what remains
            step >>= 1
        return pos                                # 0-based index of the answer

scores = CountingFenwick(100)                     # scores are integers 0..99
for s in [40, 90, 40, 75, 10, 60]:
    scores.add(s, 1)
print([scores.kth(k) for k in range(1, 7)])       # the 1st, 2nd, ... smallest score
# [10, 40, 40, 60, 75, 90]
print(scores.prefix(61))                          # how many scores are <= 60
# 4

def differential_fenwick(seed, ops=3000, n=37):
    rng = random.Random(seed)
    ref = [rng.randrange(-5, 20) for _ in range(n)]
    fw = Fenwick(ref)
    rap, rap_ref = RangeAddPointQuery(n), [0] * n
    cnt, cnt_ref = CountingFenwick(n), []
    for _ in range(ops):
        op = rng.randrange(5)
        if op == 0:
            i, d = rng.randrange(n), rng.randrange(-9, 10)
            ref[i] += d; fw.add(i, d)
        elif op == 1:
            l = rng.randrange(n + 1); r = rng.randrange(l, n + 1)
            assert fw.range_sum(l, r) == sum(ref[l:r])
        elif op == 2:
            l = rng.randrange(n + 1); r = rng.randrange(l, n + 1); v = rng.randrange(-4, 5)
            rap.range_add(l, r, v)
            for j in range(l, r): rap_ref[j] += v
        elif op == 3:
            i = rng.randrange(n)
            assert rap.point(i) == rap_ref[i]
        else:
            if cnt_ref and rng.random() < 0.5:
                k = rng.randrange(1, len(cnt_ref) + 1)
                assert cnt.kth(k) == sorted(cnt_ref)[k - 1]
            else:
                x = rng.randrange(n); cnt.add(x, 1); cnt_ref.append(x)
    return sum(ref)

print([differential_fenwick(s) for s in range(4)])
# [125, 319, 172, 268]
```

The first two lines of output are the order statistic demo (the six scores sorted, and four scores are at most 60). The differential test runs 3000 random operations per seed against plain lists: point updates with range sums, range add with point queries, and counting inserts with k-th smallest checks.

**Range add, range sum** needs two Fenwick trees. Adding `v` to `a[l:r]` raises the prefix sum up to `x` by `v * (x - l)` while `x` is inside the range, and by the constant `v * (r - l)` afterwards. Both cases fit the form `x * B1(x) - B2(x)`, where `B1` and `B2` are two difference arrays.

```python
class RangeAddRangeSum:
    """Start from all zeros. range_add and range_sum are both O(log n)."""
    def __init__(self, n):
        self.b1, self.b2 = Fenwick(n + 1), Fenwick(n + 1)
    def range_add(self, l, r, v):
        self.b1.add(l, v);     self.b1.add(r, -v)
        self.b2.add(l, v * l); self.b2.add(r, -v * r)
    def prefix(self, x):                          # sum of a[0:x]
        return self.b1.prefix(x) * x - self.b2.prefix(x)
    def range_sum(self, l, r):
        return self.prefix(r) - self.prefix(l)

rr = RangeAddRangeSum(8)
rr.range_add(1, 7, 10)
rr.range_add(0, 3, 2)
print([rr.range_sum(i, i + 1) for i in range(8)])
# [2, 12, 12, 10, 10, 10, 10, 0]
print(rr.range_sum(2, 5))
# 32

rng = random.Random(8)
rr, ref = RangeAddRangeSum(30), [0] * 30
for _ in range(2000):
    l = rng.randrange(31); r = rng.randrange(l, 31)
    if rng.random() < 0.5:
        v = rng.randrange(-5, 6)
        rr.range_add(l, r, v)
        for j in range(l, r): ref[j] += v
    else:
        assert rr.range_sum(l, r) == sum(ref[l:r])
print(sum(ref) == rr.range_sum(0, 30))
# True
```

## 5. What changes in real systems

- **Images.** The 2-D prefix table is known as a summed-area table or integral image; it gives the average brightness of any rectangle in four lookups.
- **Leaderboards and rank.** A counting Fenwick tree gives "my rank" and "who is 100th" in `O(log n)`, without sorting after every score.
- **Huge value ranges** are first compressed to ranks (sort the distinct values), or stored in a dictionary instead of a list.
- **Fixed-width integers.** Python integers never overflow. In C, Java or Rust, running sums can, so pick a wide enough type.
- **Memory layout.** Both structures are flat arrays, which is friendly to the CPU cache.

## 6. Common mistakes

1. **Mixing inclusive `[l, r]` and half-open `[l, r)`**, or 0-based and 1-based. Pick one and convert only at the edges.
2. **Fenwick index 0.** `0 & -0 == 0`, so an update at internal index 0 loops forever. Shift by one first.
3. **Using prefix sums on data that changes often.** Each change costs `O(n)`.
4. **Calling `add` when you meant "set".** Add the difference.
5. **Expecting a Fenwick tree to give range minimum.** Subtraction has no counterpart for `min`; use a segment tree.
6. **Negative counts in `kth`.** The descent needs non-negative counts.

## 7. Two real-world examples

*Both are illustrative scenarios, not descriptions of a specific product.*

**A game leaderboard.** Scores are integers from 0 to 100,000 and each player wants to see their rank. Keep a counting Fenwick tree indexed by score. When a score arrives, `add(score, 1)`; a player's rank is `total - prefix(score + 1) + 1`, and "who is in 100th place" is a `kth` descent. Each takes about 17 steps, with no sorting.

**A sales report.** A shop's closed months never change, so a prefix array answers "revenue from March to June" with one subtraction. The current month still receives corrections, so it lives in a Fenwick tree.

## 8. Practice

1. **Fenwick paths.** Which internal cells does `prefix(13)` read, and which cells does a point update at internal cell 10 touch when `n = 16`?
2. **Inversions.** Count pairs `i < j` with `a[i] > a[j]` in `O(n log n)` using a Fenwick tree.
3. **Balance point.** Using the prefix array of a list, find the first index `i` where the sum before `i` equals the sum after it.
4. **Largest rectangle sum.** Using `rect_sum`, find the largest sum of any 2 by 2 square in `grid`.
5. **Set a value.** Wrap `Fenwick` in a class with `set(i, value)`.
6. **Below a total.** With non-negative values, find how many leading items fit inside a budget, in `O(log n)`.

<details>
<summary>Solutions</summary>

1. `prefix(13)` reads cells 13, 12, 8 (strip the lowest set bit each time: 13 = 1101, 12 = 1100, 8 = 1000). An update at cell 10 touches 10, 12, 16 (10 + 2, 12 + 4; then 32 is past `n`).

```python
print(query_path(13))
# [13, 12, 8]
```

2. Walk from the right. For each value, count how many smaller values were already seen to its right (those form inversions), then record it. Compress the values to ranks first.

```python
def count_inversions(a):
    rank = {v: i for i, v in enumerate(sorted(set(a)))}
    fw, inv = Fenwick(len(rank)), 0
    for v in reversed(a):
        inv += fw.prefix(rank[v])                       # smaller values already seen to the right
        fw.add(rank[v], 1)
    return inv

demo = [4, 1, 3, 2, 5]
print(count_inversions(demo), sum(demo[i] > demo[j] for i in range(5) for j in range(i + 1, 5)))
# 4 4
```

3. The sum before `i` is `p[i]`; the sum after it is `p[n] - p[i + 1]`.

```python
def balance_point(a):
    p = [0, *accumulate(a)]
    return next((i for i in range(len(a)) if p[i] == p[-1] - p[i + 1]), -1)

print(balance_point([2, 4, 1, 3, 3]), balance_point([1, 2]))
# 2 -1
```

4. Each square costs four lookups, whatever its size.

```python
print(max(rect_sum(P, r, c, r + 2, c + 2) for r in range(2) for c in range(3)))
# 22
```

5. Remember the current values and add the difference.

```python
class SettableFenwick:
    def __init__(self, values):
        self.a, self.fw = list(values), Fenwick(values)
    def set(self, i, value):
        self.fw.add(i, value - self.a[i])
        self.a[i] = value

sf = SettableFenwick([5, 2, 7])
sf.set(1, 10)
print(sf.fw.prefix(3))
# 22
```

6. The same descent as `kth`: take a block whenever it still fits.

```python
def items_within(fw, budget):
    pos, step = 0, 1 << fw.n.bit_length()
    while step:
        if pos + step <= fw.n and fw.tree[pos + step] <= budget:
            pos += step
            budget -= fw.tree[pos]
        step >>= 1
    return pos

print(items_within(Fenwick([5, 2, 7, 1, 9]), 14), items_within(Fenwick([5, 2, 7, 1, 9]), 4))
# 3 0
```

</details>

## 9. Check yourself

1. How does a prefix array answer a range sum, and what does one update cost?
2. What does `i & -i` compute, and why does a Fenwick tree use it?
3. Which positions does internal cell 12 cover?
4. How does a difference array turn a range add into two point updates?
5. How do you find the k-th smallest item with a counting Fenwick tree?
6. Why is a Fenwick tree unsuitable for range minimum with arbitrary updates?
7. Why are four lookups enough for a rectangle sum?

<details>
<summary>Answers</summary>

1. `prefix[r] - prefix[l]`; an update costs `O(n)` because every later entry changes.
2. It isolates the lowest set bit. It gives the size of the chunk a cell covers, and the amount to subtract (query) or add (update) to move to the next cell.
3. `lowbit(12) = 4`, so positions `(8, 12]`, that is 9 to 12.
4. Adding `v` at `l` raises everything from `l` onwards; adding `-v` at `r` cancels it from `r` onwards.
5. Start with the largest power of two, and step right whenever the block's count is still less than `k`, subtracting it from `k`.
6. A range answer is made by subtracting one prefix from another, and `min` has no inverse.
7. The large corner minus the two strips, plus the overlap of the strips which was subtracted twice.

</details>

[Back to Data Structures](../README.md)
