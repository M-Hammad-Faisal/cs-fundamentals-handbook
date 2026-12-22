# Segment Trees and Lazy Propagation

**Prerequisites:** [trees](../trees/README.md), [prefix sums and Fenwick trees](01-prefix-sums-and-fenwick.md), [Big-O](../../01-complexity/big-o/README.md). Related: [the compact bottom-up version](../trees/04-segment-and-fenwick-trees.md).

## 1. In plain words

A segment tree is a tournament bracket. The leaves are the values; every internal node stores the combined answer of the range its two children cover; the root answers for the whole array. A query for `a[l:r]` (half-open, like a Python slice) uses only a few nodes that fit inside the range, `O(log n)` of them. It is more general than a Fenwick tree: any **associative** operation with an **identity** element works (sum with identity 0, minimum with identity infinity, gcd with 0).

```text
values: [5, 2, 7, 1, 9, 3, 6, 4]        sum tree
                   37 [0:8]
            15 [0:4]        22 [4:8]
         7 [0:2]  8 [2:4]  12 [4:6]  10 [6:8]
        5   2    7   1     9   3     6   4
```

Node 1 is the root, and node `k` has children `2k` and `2k + 1`.

## 2. Build, update, query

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
print(sum_tree.t[1], min_tree.t[1])
# 37 1
print(sum_tree.query(2, 6), min_tree.query(2, 6))
# 20 1
sum_tree.update(3, 100); min_tree.update(3, 100)
print(sum_tree.query(2, 6), min_tree.query(2, 6))
# 119 3
```

The same class gave a sum tree and a minimum tree just by passing a different `combine` and `identity`. The identity makes the "no overlap" case harmless: it contributes nothing.

**Trace of `query(2, 6)` on the sum tree.** The root covers `[0:8]` and only partly overlaps, so ask both halves. Node `[0:4]` asks `[0:2]` (outside, gives 0) and `[2:4]` (inside, gives 8). Node `[4:8]` asks `[4:6]` (inside, gives 12) and `[6:8]` (outside, gives 0). Total 20.

## 3. Richer node values

The node value can be anything that two halves can be merged into. To answer "what is the minimum, and how many times does it occur?", store pairs:

```python
def min_count(a, b):
    if a[0] != b[0]:
        return min(a, b)                              # the smaller minimum wins
    return (a[0], a[1] + b[1])                        # a tie: add the counts

mc = SegmentTree([(v, 1) for v in [4, 2, 7, 2, 9, 2, 5, 8]], min_count, (INF, 0))
print(mc.query(0, 8), mc.query(2, 5))
# (2, 3) (2, 1)
```

Order matters for some operations. String joining is associative but not commutative, and the tree still works because it always combines left before right:

```python
words = SegmentTree(list("segments"), lambda a, b: a + b, "")
print(words.query(1, 6))
# egmen
```

An **average** is not associative (an average of averages is wrong when the halves differ in size), so store `(sum, count)` and divide at the end.

## 4. Lazy propagation: range updates

"Add 10 to every element in `a[l:r]`" touches up to `n` leaves, `O(n)`.

A manager announces "everyone in this department gets 10 extra". Rather than phoning every employee, she pins a note on the department door: "+10 pending, for everyone inside". The note is only passed down when somebody needs to look inside. That note is a **lazy tag**.

Rules: when a range update **fully covers** a node, update that node's own answer (sum grows by `v * length`), store `v` in its tag, and stop. Whenever a later operation must go **below** a node, first **push** the tag down to its two children. Every operation then touches `O(log n)` nodes.

```python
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
print(lz.range_sum(0, 8), lz.range_sum(2, 4))
# 97 28
print([i for i, v in enumerate(lz.lazy) if v])           # nodes that still hold a delayed add
# [5, 6, 9, 14]
```

After adding 10 to six cells (positions 1 to 6), the total grew from 37 to 97, and `sum(a[2:4]) = 7 + 10 + 1 + 10 = 28`. The delayed adds sit on nodes 5, 6, 9 and 14, which together cover exactly positions 1 to 6. The query for `a[2:4]` landed exactly on node 5, so nothing needed pushing.

## 5. Range add with range minimum

The same pattern works for minimum. Adding `v` to every value in a node shifts its minimum by exactly `v` (not `v * length`):

```python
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
print([free.range_min(h, h + 1) for h in range(6)], free.range_min(0, 6))
# [8, 3, 3, 1, 6, 6] 1
```

## 6. How many nodes does a query touch?

Count the recursive calls and watch them grow with `log n`, not with `n`:

```python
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
```

Each time `n` grows 16-fold, the number of calls rises by the same fixed amount.

## 7. Differential test

```python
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

print([differential_segments(s) for s in range(4)])
# [184, 1682, 2668, -203]
```

Point updates with range minimum, and range add with both lazy trees, are compared with plain lists over 2500 operations per seed.

## 8. What changes in real systems

- **Block summaries in databases.** PostgreSQL's BRIN index keeps the minimum and maximum of each block range so whole chunks can be skipped. That is the idea of one level of a segment tree.
- **Iterative versions** store the leaves at positions `n` to `2n - 1` in an array of size `2n`; they avoid recursion and are faster for point updates.
- **Other lazy tags.** "Assign `v` to the range" works too, but then a newer tag replaces the older one, and combining assign with add needs a fixed rule for which applies first.
- **Fixed-width integers** can overflow in sums; Python's do not.

## 9. Common mistakes

1. **A wrong identity.** `min` needs `+infinity`, `max` needs `-infinity`, sum and gcd need 0.
2. **A non-associative operation** (such as averaging two averages).
3. **Forgetting to push the lazy tag** before descending, in queries as well as updates.
4. **Scaling the minimum by the length.** A sum grows by `v * length`; a minimum grows by `v`.
5. **Not recombining** the parent after changing a child.
6. **An array that is too small.** Use `4n` for the recursive layout.
7. **Mixing inclusive and half-open ranges.**

## 10. Two real-world examples

*Both are illustrative scenarios, not descriptions of a specific product.*

**A sensor dashboard.** Today's temperature readings are corrected and appended all day, and users ask for the minimum in any window. A segment tree with `min` handles both in `O(log n)`.

**Room booking.** Each booking lowers the free capacity over a stretch of hours; before accepting one, the system asks for the minimum free capacity over that stretch. A lazy minimum tree does both steps in `O(log n)`.

## 11. Practice

1. **First big value.** On a max segment tree, find the leftmost index whose value is at least `x` in `O(log n)`.
2. **Range gcd.** Build a gcd tree over `[12, 18, 24, 9, 30]` and query two ranges.
3. **Accept a booking.** Using `LazyMinTree`, write `book(tree, l, r, k)` that books `k` seats only if enough are free.
4. **Averages.** Build a tree that returns the average of `a[l:r]`.
5. **Last occurrence count.** With `min_count`, how many times does the minimum occur in `[3, 1, 1, 4, 1]`?
6. **Range maximum subarray.** What four values would a node need to answer "best contiguous sum inside `a[l:r]`"?

<details>
<summary>Solutions</summary>

1. Descend from the root. If the left child's maximum is at least `x`, go left; otherwise go right. If the root's maximum is below `x`, no index qualifies.

```python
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

```python
import math
g = SegmentTree([12, 18, 24, 9, 30], math.gcd, 0)
print(g.query(0, 3), g.query(2, 5))
# 6 3
```

3. Ask for the minimum first, then update.

```python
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

```python
avg = SegmentTree([(v, 1) for v in [10, 20, 60, 30]],
                  lambda a, b: (a[0] + b[0], a[1] + b[1]), (0, 0))
total, count = avg.query(0, 3)
print(total / count)
# 30.0
```

5. Build the pairs and query everything.

```python
t = SegmentTree([(v, 1) for v in [3, 1, 1, 4, 1]], min_count, (INF, 0))
print(t.query(0, 5))
# (1, 3)
```

6. The total, the best prefix, the best suffix and the best inside. The parent's best is the largest of the left best, the right best, and left suffix plus right prefix.

</details>

## 12. Check yourself

1. What two properties must the operation and its starting value have?
2. When would you choose a segment tree over a Fenwick tree?
3. What happens in the three cases of a query: no overlap, full cover, partial overlap?
4. What is lazy propagation and when must the tag be pushed down?
5. Why does a sum node grow by `v * length` but a minimum node by `v`?
6. How would you support an average?
7. Why does the order of combining matter for string joining?

<details>
<summary>Answers</summary>

1. The operation must be associative, and the value must be an identity for it.
2. When the operation has no inverse (minimum, maximum, gcd), when you need range updates, or when each node needs richer data than one number.
3. Return the identity; return the stored value; recurse into both halves and combine.
4. It delays a range update as a tag on a fully covered node. The tag is pushed to the children just before any operation descends below that node.
5. Every one of the `length` values grows by `v`, so their sum grows by `v * length` while the smallest of them grows by only `v`.
6. Store `(sum, count)` in each node and divide after the query.
7. It is not commutative, so left must always be combined before right.

</details>

[Back to Data Structures](../README.md)
