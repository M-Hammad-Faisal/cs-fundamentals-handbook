# Range Query Structures: Exercises

These problems go with the [Range Query Structures lesson](README.md). Try each one before opening its solution.

## Problems

### Prefix Sums and Fenwick Trees

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random
from itertools import accumulate

sales = [5, 2, 7, 1, 9, 3, 6, 4]
prefix = [0, *accumulate(sales)]                  # prefix[i] = sum of the first i values
# [0, 5, 7, 14, 15, 24, 27, 33, 37]

def static_range_sum(l, r):                       # sum of sales[l:r], half-open
    return prefix[r] - prefix[l]

# 20 20

sales[3] = 100                                    # one correction...
# 20 119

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
# 19 19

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
# [5, 7, 7, 15, 9, 12, 6, 37]
# 20 37
fw.add(3, 99)                                     # sales[3] changes from 1 to 100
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

# [3, 4, 8] [7, 6, 4]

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
# [10, 40, 40, 60, 75, 90]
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

# [125, 319, 172, 268]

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
# [2, 12, 12, 10, 10, 10, 10, 0]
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
# True
```

</details>

1. **Fenwick paths.** Which internal cells does `prefix(13)` read, and which cells does a point update at internal cell 10 touch when `n = 16`?
2. **Inversions.** Count pairs `i < j` with `a[i] > a[j]` in `O(n log n)` using a Fenwick tree.
3. **Balance point.** Using the prefix array of a list, find the first index `i` where the sum before `i` equals the sum after it.
4. **Largest rectangle sum.** Using `rect_sum`, find the largest sum of any 2 by 2 square in `grid`.
5. **Set a value.** Wrap `Fenwick` in a class with `set(i, value)`.
6. **Below a total.** With non-negative values, find how many leading items fit inside a budget, in `O(log n)`.

<details>
<summary>Solutions</summary>

1. `prefix(13)` reads cells 13, 12, 8 (strip the lowest set bit each time: 13 = 1101, 12 = 1100, 8 = 1000). An update at cell 10 touches 10, 12, 16 (10 + 2, 12 + 4; then 32 is past `n`).

```python no-run
print(query_path(13))
# [13, 12, 8]
```

2. Walk from the right. For each value, count how many smaller values were already seen to its right (those form inversions), then record it. Compress the values to ranks first.

```python no-run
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

```python no-run
def balance_point(a):
    p = [0, *accumulate(a)]
    return next((i for i in range(len(a)) if p[i] == p[-1] - p[i + 1]), -1)

print(balance_point([2, 4, 1, 3, 3]), balance_point([1, 2]))
# 2 -1
```

4. Each square costs four lookups, whatever its size.

```python no-run
print(max(rect_sum(P, r, c, r + 2, c + 2) for r in range(2) for c in range(3)))
# 22
```

5. Remember the current values and add the difference.

```python no-run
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

```python no-run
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

### Segment Trees and Lazy Propagation

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

INF = float("inf")

class SegmentTree:
    """Recursive segment tree over any associative `combine` with an `identity` (a monoid)."""
    def __init__(self, values, combine, identity):
        self.n, self.combine, self.identity = len(values), combine, identity
        self.t = [identity] * (4 * self.n)               # 4n cells is always enough for the recursive layout
        self._build(1, 0, self.n, values)

    def _build(self, node, lo, hi, values):              # node covers values[lo:hi]
        if hi - lo == 1:
            self.t[node] = values[lo]; return
        mid = (lo + hi) // 2
        self._build(2 * node, lo, mid, values)
        self._build(2 * node + 1, mid, hi, values)
        self.t[node] = self.combine(self.t[2 * node], self.t[2 * node + 1])

    def update(self, i, value, node=1, lo=0, hi=None):   # set values[i] = value
        hi = self.n if hi is None else hi
        if hi - lo == 1:
            self.t[node] = value; return
        mid = (lo + hi) // 2
        if i < mid: self.update(i, value, 2 * node, lo, mid)
        else:       self.update(i, value, 2 * node + 1, mid, hi)
        self.t[node] = self.combine(self.t[2 * node], self.t[2 * node + 1])

    def query(self, l, r, node=1, lo=0, hi=None):        # combine of values[l:r]
        hi = self.n if hi is None else hi
        if r <= lo or hi <= l:   return self.identity    # no overlap: contributes nothing
        if l <= lo and hi <= r:  return self.t[node]     # fully inside: use the stored answer
        mid = (lo + hi) // 2                             # partial overlap: ask both halves
        return self.combine(self.query(l, r, 2 * node, lo, mid),
                            self.query(l, r, 2 * node + 1, mid, hi))

values = [5, 2, 7, 1, 9, 3, 6, 4]
sum_tree = SegmentTree(values, lambda a, b: a + b, 0)
min_tree = SegmentTree(values, min, INF)
# 37 1
# 20 1
sum_tree.update(3, 100); min_tree.update(3, 100)
# 119 3

def min_count(a, b):
    if a[0] != b[0]:
        return min(a, b)                              # the smaller minimum wins
    return (a[0], a[1] + b[1])                        # a tie: add the counts

mc = SegmentTree([(v, 1) for v in [4, 2, 7, 2, 9, 2, 5, 8]], min_count, (INF, 0))
# (2, 3) (2, 1)

words = SegmentTree(list("segments"), lambda a, b: a + b, "")
# egmen

class LazySumTree:
    """Range add + range sum, both O(log n). `lazy[node]` is an add promised to every cell below the node."""
    def __init__(self, values):
        self.n = len(values)
        self.sum, self.lazy = [0] * (4 * self.n), [0] * (4 * self.n)
        self._build(1, 0, self.n, values)

    def _build(self, node, lo, hi, values):
        if hi - lo == 1:
            self.sum[node] = values[lo]; return
        mid = (lo + hi) // 2
        self._build(2 * node, lo, mid, values)
        self._build(2 * node + 1, mid, hi, values)
        self.sum[node] = self.sum[2 * node] + self.sum[2 * node + 1]

    def _apply(self, node, lo, hi, v):                   # add v to a whole node, delay the children
        self.sum[node] += v * (hi - lo)
        self.lazy[node] += v

    def _push(self, node, lo, hi):                       # hand the promise down one level
        if self.lazy[node]:
            mid = (lo + hi) // 2
            self._apply(2 * node, lo, mid, self.lazy[node])
            self._apply(2 * node + 1, mid, hi, self.lazy[node])
            self.lazy[node] = 0

    def range_add(self, l, r, v, node=1, lo=0, hi=None):
        hi = self.n if hi is None else hi
        if r <= lo or hi <= l: return
        if l <= lo and hi <= r:
            self._apply(node, lo, hi, v); return         # stop here: the children can wait
        self._push(node, lo, hi)
        mid = (lo + hi) // 2
        self.range_add(l, r, v, 2 * node, lo, mid)
        self.range_add(l, r, v, 2 * node + 1, mid, hi)
        self.sum[node] = self.sum[2 * node] + self.sum[2 * node + 1]

    def range_sum(self, l, r, node=1, lo=0, hi=None):
        hi = self.n if hi is None else hi
        if r <= lo or hi <= l: return 0
        if l <= lo and hi <= r: return self.sum[node]
        self._push(node, lo, hi)                         # children must be up to date before we read them
        mid = (lo + hi) // 2
        return self.range_sum(l, r, 2 * node, lo, mid) + self.range_sum(l, r, 2 * node + 1, mid, hi)

lz = LazySumTree([5, 2, 7, 1, 9, 3, 6, 4])
lz.range_add(1, 7, 10)                                   # add 10 to six cells in one operation
# 97 28
# [5, 6, 9, 14]

class LazyMinTree:
    def __init__(self, values):
        self.n = len(values)
        self.mn, self.lazy = [INF] * (4 * self.n), [0] * (4 * self.n)
        self._build(1, 0, self.n, values)
    def _build(self, node, lo, hi, values):
        if hi - lo == 1:
            self.mn[node] = values[lo]; return
        mid = (lo + hi) // 2
        self._build(2 * node, lo, mid, values)
        self._build(2 * node + 1, mid, hi, values)
        self.mn[node] = min(self.mn[2 * node], self.mn[2 * node + 1])
    def _apply(self, node, v):
        self.mn[node] += v
        self.lazy[node] += v
    def _push(self, node):
        if self.lazy[node]:
            self._apply(2 * node, self.lazy[node])
            self._apply(2 * node + 1, self.lazy[node])
            self.lazy[node] = 0
    def range_add(self, l, r, v, node=1, lo=0, hi=None):
        hi = self.n if hi is None else hi
        if r <= lo or hi <= l: return
        if l <= lo and hi <= r:
            self._apply(node, v); return
        self._push(node)
        mid = (lo + hi) // 2
        self.range_add(l, r, v, 2 * node, lo, mid)
        self.range_add(l, r, v, 2 * node + 1, mid, hi)
        self.mn[node] = min(self.mn[2 * node], self.mn[2 * node + 1])
    def range_min(self, l, r, node=1, lo=0, hi=None):
        hi = self.n if hi is None else hi
        if r <= lo or hi <= l: return INF
        if l <= lo and hi <= r: return self.mn[node]
        self._push(node)
        mid = (lo + hi) // 2
        return min(self.range_min(l, r, 2 * node, lo, mid), self.range_min(l, r, 2 * node + 1, mid, hi))

free = LazyMinTree([8, 8, 8, 8, 8, 8])                 # free seats in six consecutive hours
free.range_add(1, 4, -5)                               # a booking of 5 seats for hours 1..3
free.range_add(3, 6, -2)
# [8, 3, 3, 1, 6, 6] 1

class CountingTree(SegmentTree):
    calls = 0
    def query(self, l, r, node=1, lo=0, hi=None):
        CountingTree.calls += 1
        return super().query(l, r, node, lo, hi)

for n in (16, 256, 4096):
    t = CountingTree([1] * n, lambda a, b: a + b, 0)
    CountingTree.calls = 0
    total = t.query(1, n - 1)                          # the awkward case: ragged at both ends
    print(n, total, CountingTree.calls)
# 16 14 15
# 256 254 31
# 4096 4094 47

def differential_segments(seed, ops=2500, n=53):
    rng = random.Random(seed)
    ref = [rng.randrange(-20, 50) for _ in range(n)]
    seg = SegmentTree(ref, min, INF)
    lazy_ref, lazy, low = list(ref), LazySumTree(ref), LazyMinTree(ref)
    for _ in range(ops):
        l = rng.randrange(n); r = rng.randrange(l + 1, n + 1)
        op = rng.randrange(4)
        if op == 0:
            i, v = rng.randrange(n), rng.randrange(-20, 50)
            ref[i] = v; seg.update(i, v)
        elif op == 1:
            v = rng.randrange(-5, 6)
            lazy.range_add(l, r, v); low.range_add(l, r, v)
            for j in range(l, r): lazy_ref[j] += v
        elif op == 2:
            assert seg.query(l, r) == min(ref[l:r])
        else:
            assert lazy.range_sum(l, r) == sum(lazy_ref[l:r])
            assert low.range_min(l, r) == min(lazy_ref[l:r])
    return sum(lazy_ref)

# [184, 1682, 2668, -203]
```

</details>

1. **First big value.** On a max segment tree, find the leftmost index whose value is at least `x` in `O(log n)`.
2. **Range gcd.** Build a gcd tree over `[12, 18, 24, 9, 30]` and query two ranges.
3. **Accept a booking.** Using `LazyMinTree`, write `book(tree, l, r, k)` that books `k` seats only if enough are free.
4. **Averages.** Build a tree that returns the average of `a[l:r]`.
5. **Last occurrence count.** With `min_count`, how many times does the minimum occur in `[3, 1, 1, 4, 1]`?
6. **Range maximum subarray.** What four values would a node need to answer "best contiguous sum inside `a[l:r]`"?

<details>
<summary>Solutions</summary>

1. Descend from the root. If the left child's maximum is at least `x`, go left; otherwise go right. If the root's maximum is below `x`, no index qualifies.

```python no-run
def first_at_least(tree, x):
    if tree.t[1] < x: return -1
    node, lo, hi = 1, 0, tree.n
    while hi - lo > 1:
        mid = (lo + hi) // 2
        if tree.t[2 * node] >= x: node, hi = 2 * node, mid
        else:                     node, lo = 2 * node + 1, mid
    return lo

mx = SegmentTree([3, 8, 2, 9, 4, 7], max, -INF)
print(first_at_least(mx, 5), first_at_least(mx, 9), first_at_least(mx, 10))
# 1 3 -1
```

2. `math.gcd` with identity 0, since `gcd(0, x) = x`.

```python no-run
import math
g = SegmentTree([12, 18, 24, 9, 30], math.gcd, 0)
print(g.query(0, 3), g.query(2, 5))
# 6 3
```

3. Ask for the minimum first, then update.

```python no-run
def book(tree, l, r, k):
    if tree.range_min(l, r) < k:
        return False
    tree.range_add(l, r, -k)
    return True

hours = LazyMinTree([4, 4, 4, 4])
print(book(hours, 0, 3, 3), book(hours, 2, 4, 2), book(hours, 3, 4, 4))
# True False True
```

4. Merge `(sum, count)` pairs and divide at the end.

```python no-run
avg = SegmentTree([(v, 1) for v in [10, 20, 60, 30]],
                  lambda a, b: (a[0] + b[0], a[1] + b[1]), (0, 0))
total, count = avg.query(0, 3)
print(total / count)
# 30.0
```

5. Build the pairs and query everything.

```python no-run
t = SegmentTree([(v, 1) for v in [3, 1, 1, 4, 1]], min_count, (INF, 0))
print(t.query(0, 5))
# (1, 3)
```

6. The total, the best prefix, the best suffix and the best inside. The parent's best is the largest of the left best, the right best, and left suffix plus right prefix.

</details>

### Sparse Tables and Sqrt Decomposition

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# 1 1 1

wrong = SparseTable([5, 2, 7, 1, 9, 3, 6, 4], op=lambda a, b: a + b)
# 17 10

a = [5, 2, 7, 1, 9, 1, 6, 4]
where = SparseTable(range(len(a)), op=lambda i, j: min(i, j, key=lambda x: (a[x], x)))
# 1 3 5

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
# 3 [14, 13, 18]
# 32
sq.update(4, 0)
# [14, 4, 18] 23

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
# [0, 5, 5, 5, 5, 5, 5, 5, 0, 0]
# [0, 5, 0, 0] [10, 15, 10, 0]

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

# 2080 2080
```

</details>

1. **Spread.** Given daily temperatures, answer "highest minus lowest in `a[l:r]`" in `O(1)`.
2. **Table size.** How many entries does a sparse table over 1,000 values hold?
3. **Common divisor.** Find the longest window of `[12, 18, 6, 9, 15, 4]` whose gcd is greater than 1.
4. **Block maximum.** Write a sqrt structure for point update and range maximum.
5. **By hand.** Which two blocks answer `query(1, 8)`?
6. **Trade-off.** You have 10 million updates and 10 queries. Which structure from the table, or none?

<details>
<summary>Solutions</summary>

1. Max and min are idempotent, so build two sparse tables and subtract.

```python no-run
temps = [14, 9, 21, 17, 3, 12, 25, 8]
lo_tab, hi_tab = SparseTable(temps, min), SparseTable(temps, max)
def spread(l, r):
    return hi_tab.query(l, r) - lo_tab.query(l, r)
print(spread(1, 5), spread(4, 8))
# 18 22
```
```

2. Row `j` has `n - 2^j + 1` entries, for `j` from 0 to 9.

```python no-run
print(sum(1000 - 2 ** j + 1 for j in range(10)), sum(map(len, SparseTable([0] * 1000).table)))
# 8987 8987
```

3. Each gcd query is `O(1)`, and a window that works stays workable when shrunk, so slide two pointers.

```python no-run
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

```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Prefix Sums and Fenwick Trees](01-prefix-sums-and-fenwick.md) · [Segment Trees and Lazy Propagation](02-segment-trees.md) · [Sparse Tables and Sqrt Decomposition](03-sparse-tables-and-sqrt-decomposition.md)
