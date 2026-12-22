# Range Query Structures: One-Page Summary

## Key facts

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

## Pitfalls

- **Mixing inclusive `[l, r]` and half-open `[l, r)`**, or 0-based and 1-based. Pick one and convert only at the edges.
- **Fenwick index 0.** `0 & -0 == 0`, so an update at internal index 0 loops forever. Shift by one first.
- **A wrong identity.** `min` needs `+infinity`, `max` needs `-infinity`, sum and gcd need 0.
- **A non-associative operation** (such as averaging two averages).
- **A sparse table with sum or product.** The overlap double counts.
- **Querying an empty range.** `query(l, l)` has no block; require `l < r`.

## Self-check

- **How does a prefix array answer a range sum, and what does one update cost?** `prefix[r] - prefix[l]`; an update costs `O(n)` because every later entry changes.
- **What does `i & -i` compute, and why does a Fenwick tree use it?** It isolates the lowest set bit. It gives the size of the chunk a cell covers, and the amount to subtract (query) or add (update) to move to the next cell.
- **Which positions does internal cell 12 cover?** `lowbit(12) = 4`, so positions `(8, 12]`, that is 9 to 12.
- **How does a difference array turn a range add into two point updates?** Adding `v` at `l` raises everything from `l` onwards; adding `-v` at `r` cancels it from `r` onwards.
- **How do you find the k-th smallest item with a counting Fenwick tree?** Start with the largest power of two, and step right whenever the block's count is still less than `k`, subtracting it from `k`.
- **Why is a Fenwick tree unsuitable for range minimum with arbitrary updates?** A range answer is made by subtracting one prefix from another, and `min` has no inverse.
- **What two properties must the operation and its starting value have?** The operation must be associative, and the value must be an identity for it.
- **When would you choose a segment tree over a Fenwick tree?** When the operation has no inverse (minimum, maximum, gcd), when you need range updates, or when each node needs richer data than one number.
- **What happens in the three cases of a query: no overlap, full cover, partial overlap?** Return the identity; return the stored value; recurse into both halves and combine.
- **What is lazy propagation and when must the tag be pushed down?** It delays a range update as a tag on a fully covered node. The tag is pushed to the children just before any operation descends below that node.
- **Why does a sum node grow by `v * length` but a minimum node by `v`?** Every one of the `length` values grows by `v`, so their sum grows by `v * length` while the smallest of them grows by only `v`.
- **How would you support an average?** Store `(sum, count)` in each node and divide after the query.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Prefix Sums and Fenwick Trees](01-prefix-sums-and-fenwick.md) · [Segment Trees and Lazy Propagation](02-segment-trees.md) · [Sparse Tables and Sqrt Decomposition](03-sparse-tables-and-sqrt-decomposition.md)
