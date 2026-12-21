# Advanced Data Structures: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Why does a skip list work? | Each element is promoted to the next level with probability 1/2, giving expected `O(log n)` search without rebalancing. |
| What is a treap? | A binary search tree on keys that is also a heap on random priorities, so it is balanced in expectation. |
| What does a Fenwick tree give you? | Point updates and prefix sums in `O(log n)` with an array and the trick `i & -i`. |
| Segment tree versus Fenwick tree? | A segment tree supports more operations (min, max, lazy range updates); a Fenwick tree is smaller and simpler for sums. |
| When is a sparse table the right choice? | Static data and idempotent queries such as range minimum: `O(n log n)` build, `O(1)` query. |
| How does a k-d tree find nearest neighbours? | Splits space by alternating axes and prunes subtrees whose splitting plane is farther than the best match so far. |
| Why do k-d trees fail in high dimensions? | Almost every branch can contain a close point, so little can be pruned (curse of dimensionality); approximate methods take over. |
| Quadtree versus grid? | A quadtree adapts to uneven density; a grid is simpler when points are spread evenly. |

## Pitfalls

- Skipping the brute-force differential test: structures such as skip lists, treaps and segment trees fail on rare operation sequences.
- Off-by-one errors in 1-indexed Fenwick trees and inclusive versus half-open ranges in segment trees.
- Using a sparse table for an operation that is not idempotent (sums), where overlapping intervals double count.
- Forgetting lazy propagation's push-down before reading a child, or sizing a recursive segment tree too small (use 4n).
- A treap or skip list with a fixed or low-quality random source, which loses the expected `O(log n)` guarantee.
- Using a k-d tree in high dimensions, where almost nothing can be pruned; use approximate methods there.
- Measuring distance in degrees of latitude and longitude as if they were flat coordinates (use haversine or 3-D unit vectors).

## Self-check

- **Why is a skip list balanced without any rebalancing code?** Each key's height comes from independent coin flips, so on average half the keys appear on each next lane up. The lanes automatically thin out like a balanced tree, whatever the insertion order.
- **What is the expected height of a skip list node when `p = 1/2`, and what distribution describes node heights?** 2 (that is `1/(1-p)`); heights follow a geometric distribution: `P(height >= k+1) = 1/2^k`.
- **What two invariants does a treap maintain, and what does a rotation preserve?** BST order on keys and max-heap order on random priorities. A rotation changes the shape but keeps the in-order sequence of keys, so BST order survives while the heap order is repaired.
- **Why does a treap stay shallow when keys arrive in sorted order?** The shape depends only on the random priorities (it equals a BST built in priority order), not on the order the keys arrived, so it behaves like a random BST: expected depth `O(log n)`.
- **What does `i & -i` compute, and why does a Fenwick tree use it?** It isolates the lowest set bit. It gives the size of the chunk a cell covers, and the amount to subtract (query) or add (update) to hop to the next cell.
- **When would you choose a segment tree over a Fenwick tree?** When the operation is not invertible (minimum, maximum, gcd), when you need range updates, or when each node needs richer data than a single number.
- **Why can a sorted list or a B-tree on one coordinate not answer "points near here" efficiently?** One ordering keeps points close along one axis only; points that are close in 2-D can be far apart in the list, so a query would still have to scan almost everything.
- **What is the one idea shared by grids, k-d trees and quadtrees?** Divide space into regions and skip every region that cannot contain an answer, instead of measuring the distance to every point.
- **How does a grid answer a radius query, and what happens if the cells are far too large?** It opens only the cells overlapping the query region (the circle's bounding box) and checks the points inside. With cells far too large each cell holds most of the data, so the query degenerates to brute force.
- **In k-d tree nearest-neighbour search, when may the far side of a splitting plane be skipped?** When the distance from the query to the splitting plane is larger than the distance to the best point found so far (for k-NN, the k-th best so far): every point on the far side is at least as far as the plane.
- **Why is a max-heap used for k nearest neighbours, and what does its top element represent?** The heap keeps the k best candidates, with the worst of them on top. A new point only matters if it beats the top, and the top's distance is also the pruning bound for the far side.
- **Why does a k-d tree stop helping around 32 dimensions?** With about `log2 n` levels the tree can split on only that many coordinates, and distances concentrate (nearest and farthest become similar), so the splitting plane is nearly always closer than the best point and nothing is pruned.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Skip Lists, Treaps and Range-Query Structures](01-skip-lists-treaps-and-range-query-structures.md) · [Spatial Data Structures](02-spatial-structures-k-d-trees-and-quadtrees.md)
