# Range Query Structures

How to answer "what is the sum (or minimum) of positions `l` to `r`?" quickly, again and again, even while the values change.

## Detailed lessons

- [Prefix sums and Fenwick trees](01-prefix-sums-and-fenwick.md): running totals, `i & -i`, range updates, k-th smallest
- [Segment trees and lazy propagation](02-segment-trees.md): any associative operation, range updates
- [Sparse tables and sqrt decomposition](03-sparse-tables-and-sqrt-decomposition.md): static `O(1)` queries, block summaries

The rest of this page is the concept overview and quick reference.

## 1. The one idea

**Spend a little extra memory on summaries, so that a question that would take a long walk takes a short hop.** Think of a shop's till: instead of recounting every coin, you keep totals per bag, and add up a few bags.

Ranges on this page are **half-open**: `a[l:r]` includes `l` and excludes `r`, like Python slices.

## 2. Two questions to ask first

1. **Does the data change?** If not, precompute once. If so, the summaries must be cheap to repair.
2. **What is the operation?** Its properties decide which structures can work.

| Property | Meaning | Examples | Needed by |
|----------|---------|----------|-----------|
| Associative | grouping does not matter | sum, min, max, gcd, string joining | segment tree, sparse table |
| Invertible | it can be undone | sum, xor | prefix sums, Fenwick range queries |
| Idempotent | using a value twice changes nothing | min, max, gcd | sparse table `O(1)` query |

## 3. Prefix sums: the static answer

```python
from itertools import accumulate

a = [5, 2, 7, 1, 9, 3, 6, 4]
prefix = [0, *accumulate(a)]
print(prefix)
# [0, 5, 7, 14, 15, 24, 27, 33, 37]
print(prefix[6] - prefix[2], sum(a[2:6]))
# 20 20
```

Query `O(1)`, but changing one value costs `O(n)`.

## 4. Chunk totals: Fenwick trees

Cell `i` (counting from 1) holds the total of the last `i & -i` values ending at `i`. A prefix is a handful of cells.

```python
tree = [0] * 9
for i in range(1, 9):
    tree[i] = sum(a[i - (i & -i):i])

def prefix_sum(i):
    total = 0
    while i:
        total += tree[i]
        i &= i - 1                      # clear the lowest set bit
    return total

print(tree[1:])
# [5, 7, 7, 15, 9, 12, 6, 37]
print(prefix_sum(6) - prefix_sum(2))
# 20
```

## 5. A tree of answers: segment trees

Each node stores the combined answer of its two children, so any range is covered by `O(log n)` nodes. This compact version keeps the leaves at positions `n` to `2n - 1`:

```python
n = len(a)
seg = [0] * n + a
for i in range(n - 1, 0, -1):
    seg[i] = min(seg[2 * i], seg[2 * i + 1])

def range_min(l, r):
    best, l, r = float("inf"), l + n, r + n
    while l < r:
        if l & 1:
            best = min(best, seg[l]); l += 1
        if r & 1:
            r -= 1; best = min(best, seg[r])
        l //= 2; r //= 2
    return best

print(range_min(0, 3), range_min(4, 8))
# 2 3
```

For "add `v` to a whole range", a **lazy tag** records the change on a few high nodes and hands it down only when needed.

## 6. Answer sheets and bundles

A **sparse table** stores the answer for every power-of-two block. Two overlapping blocks cover any range:

```python
table = [a]
j = 1
while 2 ** j <= len(a):
    prev, half = table[-1], 2 ** (j - 1)
    table.append([min(prev[i], prev[i + half]) for i in range(len(a) - 2 ** j + 1)])
    j += 1

l, r = 0, 7
k = (r - l).bit_length() - 1
print(k, min(table[k][l], table[k][r - 2 ** k]))
# 2 1
```

**Sqrt decomposition** keeps totals for blocks of about `sqrt(n)` items: `O(1)` update, `O(sqrt n)` query, and it adapts to almost any operation.

## 7. Choosing

| Situation | Use |
|-----------|-----|
| Static, sums | prefix sums |
| Static, min, max or gcd | sparse table |
| Point updates, sums or counts | Fenwick tree |
| Point updates, min, max or gcd | segment tree |
| Range updates | lazy segment tree |
| Unusual operation, moderate size | sqrt decomposition |
| Very few queries | a plain loop |

## 8. Where they appear

- **Images:** summed-area tables give the sum of any rectangle in four lookups.
- **Databases:** block-range indexes such as PostgreSQL's BRIN keep the minimum and maximum per chunk.
- **Games and ranking:** counting Fenwick trees answer "what is my rank?".
- **String and tree algorithms:** range minimum underlies lowest common ancestor and common prefix queries.

## 9. Common mistakes

1. Mixing inclusive and half-open ranges.
2. Updating index 0 of a Fenwick tree, which loops forever.
3. Using a sparse table for sums.
4. Choosing the wrong identity (0 for a minimum gives wrong answers).
5. Forgetting to push lazy tags before reading below them.
6. Building a clever structure when the data is tiny or queries are rare.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Static range sums? | Prefix sums: `O(n)` build, `O(1)` query, `prefix[r] - prefix[l]`. |
| What does a Fenwick tree give you? | Point updates and prefix sums in `O(log n)` with one array and `i & -i`. |
| Segment tree versus Fenwick tree? | A segment tree supports more operations (min, max, lazy range updates); a Fenwick tree is smaller and simpler for sums. |
| What must a segment tree operation be? | Associative, with an identity element. |
| What is lazy propagation? | A pending range update stored on a node and pushed to its children only when an operation goes below it. |
| When is a sparse table the right choice? | Static data and idempotent queries such as range minimum: `O(n log n)` build, `O(1)` query. |
| Why not use a sparse table for sums? | The two blocks overlap, so some values would be counted twice. |
| What is sqrt decomposition? | Block totals of size about `sqrt(n)`, giving `O(sqrt n)` queries with very simple code. |
| Range add and range sum? | A lazy segment tree, or two Fenwick trees. |

Back to the [part overview](../README.md).
