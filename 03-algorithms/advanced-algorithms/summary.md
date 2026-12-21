# Advanced Algorithms: One-Page Summary

## Key facts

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

## Pitfalls

- Confusing the two randomised promises: Las Vegas is always correct with random time; Monte Carlo has bounded time and a small chance of error.
- A "random" pivot or shuffle that is predictable (a fixed seed in production) or biased (swapping with any index instead of Fisher-Yates).
- Trusting the Fermat test, or one Miller-Rabin base, on numbers that may be adversarial.
- Reading an approximation ratio as the typical error: it is a worst-case guarantee, usually much better in practice.
- Using the metric TSP approximation on data without the triangle inequality (one-way roads, travel times).
- Testing geometry with float equality or sign checks: near-collinear points give the wrong orientation; use integers or exact fractions.
- Forgetting degenerate cases (duplicate points, collinear points, a ray through a vertex, y pointing down on screens) and that branch and bound has no worst-case guarantee.

## Self-check

- **What is the difference between a Las Vegas and a Monte Carlo algorithm? Give one example of each.** A Las Vegas algorithm is always correct but its running time is random (randomised quicksort, quickselect). A Monte Carlo algorithm has bounded time but may give a wrong answer with small probability (Miller-Rabin, Karger's min cut, count-min sketch).
- **Why does a random pivot make quicksort's running time independent of the input order?** The pivot is chosen by coin flips, not by position, so the sequence of splits depends only on the random choices. The expected number of comparisons is about `2 n ln n` for every input, and a bad input cannot be prepared in advance.
- **Why does quickselect run in expected linear time, when sorting needs `n log n`?** Each step discards the side that cannot contain the answer and recurses into just one side, which on average is a constant fraction of the data. The work forms a geometric series (`n + n/2 + ...`), totalling `O(n)`; sorting must handle both sides.
- **In median of medians, why are groups of 5 used, and why is the result a guaranteed `O(n)`?** The median of the group medians has at least `3n/10` elements on each side, so the recursive call after partitioning is on at most `7n/10` elements. With `T(n) <= T(n/5) + T(7n/10) + cn` and `1/5 + 7/10 < 1`, the total is linear. Groups of 3 give `1/3 + 2/3 = 1`, which is not enough.
- **Explain why reservoir sampling gives each of `n` items the same chance `1/n`, even though `n` is unknown at the start.** Item `i` enters the reservoir with probability `1/i` and survives each later step `j` with probability `1 - 1/j`; the product telescopes to `1/n`. The rule uses only the position `i` seen so far, never the final length.
- **Why is "swap each position with a random position anywhere" a biased shuffle?** It has `n^n` equally likely sequences of random choices but `n!` orderings, and `n^n` is not a multiple of `n!` for `n >= 3`, so the orderings cannot all be equally likely. Fisher-Yates uses `n!` sequences and hits each ordering exactly once.
- **What does the sign of `cross(o, a, b)` tell you?** Whether `b` is to the left of the directed line from `o` through `a` (positive, counter-clockwise turn), to the right (negative, clockwise) or on the line (zero). Its absolute value is twice the triangle's area.
- **Why can floating point give a wrong answer for an orientation test, and what are two remedies?** Rounding errors can turn an exact zero into a tiny non-zero value or round a tiny true value to zero, flipping the decision. Use integers (scaled coordinates, no overflow in Python), exact `Fraction`s, or adaptive exact arithmetic; if floats are unavoidable, use a deliberate tolerance.
- **What does the shoelace formula compute, and what does a negative result mean?** Twice the signed area is the sum of `x_i * y_(i+1) - x_(i+1) * y_i` over the edges; half of it is the area. Negative means the vertices are listed clockwise (when y points up).
- **In ray casting, why is a half-open rule used for edges, and why are horizontal edges safe?** So that a ray passing exactly through a vertex is not counted twice or zero times; the vertex is treated as slightly above the ray. A horizontal edge has both endpoints at the same height, so it is never counted, which is correct.
- **Why does monotone chain pop on `cross <= 0` rather than `< 0`, and what is its running time?** Popping on `<= 0` removes both right turns and collinear points, so only true corners remain. The sort dominates, so it runs in `O(n log n)`; the scans are linear.
- **Why must the farthest pair of a point set be hull vertices, and what do rotating calipers save?** Moving a point outward increases distance, so the extreme points are corners of the hull. Rotating calipers walk two pointers around the hull once, checking only antipodal pairs in `O(h)` instead of all `h^2` pairs.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Randomised, Selection and Approximation Algorithms](01-randomized-and-approximation-algorithms.md) · [Computational Geometry](02-computational-geometry.md)
