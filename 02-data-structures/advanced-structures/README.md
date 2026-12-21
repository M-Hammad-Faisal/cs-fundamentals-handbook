# Advanced Data Structures

Structures that answer questions the basic ones cannot: randomised balanced trees (skip lists, treaps), range-query structures (Fenwick trees, segment trees, sparse tables) and spatial structures (grids, k-d trees, quadtrees).

## Detailed lessons

- [Skip Lists, Treaps and Range-Query Structures](01-skip-lists-treaps-and-range-query-structures.md)
- [Spatial Data Structures: Grids, k-d Trees and Quadtrees](02-spatial-structures-k-d-trees-and-quadtrees.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
