# Divide and Conquer

Split a problem into independent smaller copies, solve them recursively, combine the answers. Merge sort, binary search, fast multiplication and the Fast Fourier Transform are all this one idea.

## Detailed lessons

- [Divide and conquer](01-divide-and-conquer.md): the pattern, recurrences and the Master theorem (with a numeric check), maximum subarray, Karatsuba multiplication, closest pair of points, majority element, and how it differs from dynamic programming
- [Uneven splits, Strassen and the FFT](02-strassen-fft-and-uneven-splits.md): recursion trees for unequal pieces, Strassen matrix multiplication, the Fast Fourier Transform and cutoffs

The rest of this page is the concept overview and quick reference.

## 1. The idea in plain words

Imagine counting the coins in a huge jar. You tip it into two bowls, hand each bowl to a friend, and add their two totals. Each friend does the same, until someone holds so few coins that they just count them.

That is **divide and conquer**, in three steps:

| Step | Meaning | Coin jar | Merge sort |
|------|---------|----------|------------|
| **Divide** | make smaller copies of the same problem | tip into two bowls | cut the list in half |
| **Conquer** | solve each copy recursively; tiny ones directly (the base case) | friends count | sort each half |
| **Combine** | build the whole answer from the parts | add the totals | merge the two sorted halves |

Two conditions make it work. The smaller problems must be the **same kind** of problem, and they should be **independent**: solving one does not need the other.

## 2. A first worked example

Find the largest number in a list by holding a knockout tournament:

```text
             max(7, 9) = 9
            /              \
     max(7, 3) = 7     max(9, 4) = 9
      /      \           /      \
     7        3         9        4
```

```python
def largest(items, lo, hi):                  # the largest of items[lo:hi]
    if hi - lo == 1:
        return items[lo]                     # base case
    mid = (lo + hi) // 2                     # divide
    left = largest(items, lo, mid)           # conquer
    right = largest(items, mid, hi)
    return left if left > right else right   # combine

print(largest([7, 3, 9, 4], 0, 4))           # 9
```

It is no faster than a loop: every number must still be looked at. It shows the shape, and it shows that divide and conquer is not automatically faster.

## 3. Where the work happens

Algorithms differ in which of the three steps is hard.

| Algorithm | Divide | Conquer | Combine |
|-----------|--------|---------|---------|
| Binary search | compare with the middle | one half only | nothing |
| Merge sort | trivial | two halves | merge, `O(n)` |
| Quicksort | partition, `O(n)` | two sides | nothing |
| Karatsuba | split the digits | three products | additions and shifts |
| Closest pair | split by `x` | two halves | check a narrow strip |

When only one subproblem is kept, as in binary search, some books call it **decrease and conquer**.

## 4. Costs: the recurrence

If a problem of size `n` becomes `a` problems of size `n/b` plus `f(n)` other work, then `T(n) = a T(n/b) + f(n)`. Think of a tree: `a` says how fast it widens, `b` how fast the pieces shrink. There are about `log_b n` levels.

| Who does most of the work? | Sign | Result |
|----------------------------|------|--------|
| The leaves | many subproblems, cheap combine | `n^(log_b a)` |
| Every level equally | the two balance | `f(n) * log n` |
| The top | few subproblems, expensive combine | `f(n)` |

The table counts the work for three recurrences with `n = 1024`:

```python
def work(n, a, combine):
    if n == 1:
        return 1
    return a * work(n // 2, a, combine) + combine(n)

print(work(1024, 1, lambda n: 1))      # 11        one half, constant work: log n
print(work(1024, 2, lambda n: n))      # 11264     two halves, linear work: n log n
print(work(1024, 4, lambda n: n))      # 2096128   four halves, linear work: about 2n^2
```

The [first lesson](01-divide-and-conquer.md) states the Master theorem precisely; the [second](02-strassen-fft-and-uneven-splits.md) handles unequal pieces.

## 5. The clever step: fewer subproblems

Because a saving repeats at every level, removing even one recursive call changes the exponent.

| Problem | Obvious calls | Clever calls | Exponent |
|---------|---------------|--------------|----------|
| Multiply big numbers | 4 half-size | 3 (Karatsuba) | 2 to about 1.585 |
| Multiply matrices | 8 half-size | 7 (Strassen) | 3 to about 2.807 |
| Power `x^n` | 2 half-size | 1 (compute once, square it) | `n` to `log n` multiplications |

## 6. Divide and conquer, or something else?

| If... | Use |
|-------|-----|
| the subproblems are independent | divide and conquer |
| the same subproblem appears again and again | [dynamic programming](../dynamic-programming/README.md) |
| one locally best choice is provably safe | [a greedy algorithm](../greedy/README.md) |
| a single pass keeping a little state is enough | a plain loop (often the fastest) |

## 7. Designing one: a checklist

1. What is the base case, and is it small enough to solve directly?
2. How do I split so that the pieces are roughly equal?
3. Suppose the pieces are already solved. What is left to do?
4. Can an answer straddle the split? (Maximum subarray and closest pair both can.)
5. What recurrence does that give?
6. Check it against a brute-force version on random inputs.

Step 3 is the useful habit: trust the recursive calls, as you would in [recursion](../recursion-backtracking/01-recursion-fundamentals.md).

## 8. Where it appears in real systems

- **Sorting:** library sorts are built from merging or partitioning.
- **Large-scale data processing:** split the data across machines, work on each part, combine (the MapReduce shape).
- **Signal processing:** the Fast Fourier Transform underlies audio, image and radio processing.
- **Arbitrary-precision arithmetic:** big-number libraries switch to Karatsuba and faster methods as numbers grow.
- **Version control:** `git bisect` halves the history to find the commit that introduced a bug.
- **Graphics and games:** spatial trees split space to find nearby objects quickly.

## 9. Common mistakes

- A base case that misses a size (often the empty list), causing endless recursion.
- A split that does not shrink: `mid = lo` recursing on `(mid, hi)` never ends.
- Slicing lists in every call, which adds hidden `O(n)` copying.
- Forgetting answers that cross the dividing line.
- Using it on overlapping subproblems, which can become exponential.
- Expecting a speed-up just from splitting: the gain comes from a cheap combine or fewer subproblems.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Related: [sorting](../sorting/02-merge-sort-and-quicksort.md), [binary search](../searching/01-linear-and-binary-search.md), [selection by median of medians](../randomized-algorithms/01-las-vegas-monte-carlo-and-selection.md), [number theory](../number-theory/README.md).

Back to the [part overview](../README.md).
