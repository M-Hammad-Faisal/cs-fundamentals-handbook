# Advanced Algorithms

Algorithms that trade certainty for speed or work in space: randomised, selection and approximation algorithms, and computational geometry (cross products, convex hulls, closest pairs, sweep lines).

## Detailed lessons

- [Randomised, Selection and Approximation Algorithms: Trading Certainty for Speed](01-randomized-and-approximation-algorithms.md)
- [Computational Geometry: Cross Products, Convex Hulls, Sweep Lines and Closest Pairs](02-computational-geometry.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Las Vegas or Monte Carlo? | Las Vegas is always correct but its running time is random; Monte Carlo is fast but has a small chance of a wrong answer. |
| What does quickselect do? | Finds the k-th smallest element in expected linear time by partitioning around a random pivot. |
| What is reservoir sampling for? | A uniform random sample of fixed size from a stream of unknown length in one pass. |
| What is an approximation ratio? | How far the answer can be from the optimum in the worst case (for example at most 2 times). |
| What is meet in the middle? | Split the input in two halves and combine their `2^(n/2)` partial solutions instead of enumerating `2^n`. |
| What does the cross product tell you? | The orientation of three points (left turn, right turn or collinear), the primitive of almost all geometry. |
| How is a convex hull computed? | Sort the points and build the lower and upper chains with a stack (Andrew's monotone chain), `O(n log n)`. |
| Why is floating point risky in geometry? | Nearly collinear points can give the wrong sign; use integers or exact fractions for predicates. |

Back to the [part overview](../README.md).
