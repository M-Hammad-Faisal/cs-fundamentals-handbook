# Divide and Conquer: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What are the three steps? | Divide into smaller copies, conquer them recursively, combine the answers. |
| Master theorem for `T(n) = aT(n/b) + n^d`, `c = log_b a` | `d < c` gives `n^c`; `d = c` gives `n^d log n`; `d > c` gives `n^d`. |
| Binary search | `T(n) = T(n/2) + 1`, `O(log n)` |
| Merge sort | `T(n) = 2T(n/2) + n`, `O(n log n)` |
| Karatsuba multiplication | `T(n) = 3T(n/2) + n`, `O(n^1.585)` |
| Strassen matrix multiplication | `T(n) = 7T(n/2) + n^2`, `O(n^2.807)` |
| Closest pair of points | `O(n log^2 n)` simple, `O(n log n)` tuned |
| Fast Fourier Transform | `T(n) = 2T(n/2) + n`, `O(n log n)` |
| Unequal pieces | Draw the recursion tree and add up the levels. |
| When not to use it | When subproblems overlap: use dynamic programming. |

**Master theorem** for `T(n) = aT(n/b) + n^d` with `c = log_b a`: `d < c` gives `n^c`; `d = c` gives `n^d log n`; `d > c` gives `n^d`.

Related: [sorting](../sorting/02-merge-sort-and-quicksort.md), [binary search](../searching/01-linear-and-binary-search.md), [dynamic programming](../dynamic-programming/README.md) (for overlapping subproblems), [number theory](../number-theory/01-number-theory-for-programmers.md).

## Pitfalls

- A wrong recurrence (forgetting the cost of combining) leads to the wrong Master theorem case.
- Unbalanced splits: quicksort degrades to `O(n²)` with bad pivots, so pick the pivot randomly.
- Slicing inside recursion copies the data: pass indices.
- Missing base cases and too deep recursion.
- Using divide and conquer on overlapping subproblems (use DP).
- Applying the Master theorem to subproblems of different sizes.
- Counting only multiplications for Strassen and expecting the same speed-up in wall-clock time.
- Forgetting to pad the FFT input: a size smaller than the product's length wraps high coefficients round onto low ones.

## Self-check

- **What are the three steps of divide and conquer?** Divide into smaller copies of the problem, conquer them recursively (base case directly), combine the answers.
- **What does the Master theorem say for `T(n) = 2T(n/2) + n`?** `a = 2, b = 2, d = 1`: balanced, so `Θ(n log n)`.
- **How does Karatsuba reduce four multiplications to three?** It computes the cross terms `x1*y0 + x0*y1` as `(x1 + x0)(y1 + y0) - x1*y1 - x0*y0`, reusing two products it already needs.
- **What are the three possible locations of the best slice in the maximum-subarray problem?** Entirely in the left half, entirely in the right half, or crossing the middle.
- **How do you decide between divide and conquer and dynamic programming?** If subproblems are independent, plain divide and conquer; if the same subproblems recur in different branches, cache them (dynamic programming).
- **Why are divide-and-conquer algorithms easy to parallelize?** The subproblems are independent, so they can be solved on different cores or machines and merged.
- **When can you not use the Master theorem, and what do you use instead?** When subproblems differ in size (or `f(n)` is not a polynomial); draw the recursion tree and sum the levels, or use Akra-Bazzi.
- **Why is `T(n) = T(n/5) + T(7n/10) + n` linear?** Each level does nine tenths of the work of the one above, so the total is a geometric series bounded by `10n`.
- **How many block multiplications does Strassen use, and why does removing one matter so much?** Seven instead of eight; the saving applies at every level, changing the exponent from 3 to about 2.807.
- **What does the FFT do with the even and odd coefficients?** It transforms each half separately, then combines them as `Even(x²) + x * Odd(x²)`.
- **Why evaluate at roots of unity rather than at 0, 1, 2 and so on?** Their squares are again roots of unity, half as many, so the subproblems really do halve.
- **Why must the FFT input be padded?** The transform computes a product that wraps round modulo its size, so the size must be at least the length of the true product.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Divide and Conquer](01-divide-and-conquer.md) · [Uneven Splits, Strassen and the Fast Fourier Transform](02-strassen-fft-and-uneven-splits.md)
