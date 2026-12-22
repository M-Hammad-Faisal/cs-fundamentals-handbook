# Randomised Algorithms: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Las Vegas or Monte Carlo? | Las Vegas is always correct with random time; Monte Carlo is time-bounded with a small chance of error. |
| Why pick a random pivot? | No fixed input can be bad on purpose; expected quicksort time is `O(n log n)`. |
| What does quickselect do? | Finds the k-th smallest in expected linear time by keeping only one side of each partition. |
| How is worst-case linear selection possible? | Median of medians chooses a pivot that is guaranteed not to be near either end. |
| What is reservoir sampling for? | A uniform fixed-size sample from a stream of unknown length in one pass. |
| How do you shuffle fairly? | Fisher-Yates: swap position `i` with a random position in `0..i`. |
| How do you reduce Monte Carlo error? | Repeat independently; with one-sided error the failure chance is `q^k`. |
| What is Miller-Rabin? | A primality test that is certain about "composite" and wrong about "probably prime" with probability at most `4^-k`. |
| What does a count-min sketch promise? | It never undercounts, and overcounts by a bounded amount with high probability. |

## Pitfalls

- Confusing the two promises: Las Vegas means correct with random time; Monte Carlo means bounded time with possible error.
- Calling it "randomised quicksort" and then using the first or last element as the pivot.
- Replacing a reservoir slot with probability `1/k` or a constant instead of `k/i`.
- Using an index range that is off by one (`randrange(i)` versus `randrange(i + 1)`), which silently biases a shuffle or a sample.
- Trusting the Fermat test, or a single Miller-Rabin base, for numbers an attacker may have chosen.
- Believing "probably prime" and "composite" are equally uncertain: "composite" is a proof.

## Self-check

- **What is the difference between a Las Vegas and a Monte Carlo algorithm?** Las Vegas is always correct with random running time (randomised quicksort, quickselect). Monte Carlo has bounded running time and a small chance of a wrong answer (the bounded probe search, Miller-Rabin).
- **When can you turn one kind into the other?** Las Vegas becomes Monte Carlo by stopping after a time limit. Monte Carlo becomes Las Vegas when there is a fast correctness check, by repeating until it passes.
- **Why does a random pivot make quicksort's running time independent of the input order?** The pivot is chosen by coin flips, not by position, so the splits depend on the dice. Expected comparisons are about `2 n ln n` for every input of distinct values.
- **Why does quickselect run in expected linear time when sorting needs `n log n`?** It discards one side and continues with the other, so the work is a geometric series totalling `O(n)`; sorting must handle both sides.
- **In median of medians, why groups of 5, and why is the result `O(n)`?** The median of the group medians has at least about `3n/10` elements on each side, so the recursive call is on at most about `7n/10`. Since `1/5 + 7/10 < 1` the total is linear; groups of 3 give `1/3 + 2/3 = 1`, which is not enough.
- **Why do real libraries prefer introselect to pure median of medians?** Its constant factor is much larger. Introselect is fast in the usual case and keeps a guarantee as a fallback.
- **Why does reservoir sampling give each of `n` items the same chance, even though `n` is unknown at the start?** Item `i` enters with probability `k/i` and survives each later step `j` with probability `1 - 1/j`; the product telescopes to `k/n`. The rule uses only the position seen so far.
- **How much memory does a reservoir of size `k` need?** `O(k)`, independent of the length of the stream.
- **Why is "swap each position with a random position anywhere" a biased shuffle?** It has `n^n` equally likely choice sequences but `n!` orderings, and `n^n` is not a multiple of `n!` for `n >= 3`.
- **Why does a count-min sketch never undercount when items are only added?** Every occurrence increases the item's own cell in each row; collisions only add more, so the minimum is at least the true count.
- **Which kind of error can a Bloom filter make, and which can it not?** False positives are possible; false negatives are not (in the plain filter with no deletions).
- **Why is Python's `hash()` a poor choice for a sketch that is saved to disk?** String hashes are randomised per process by default, so a reloaded sketch would look in different cells.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Las Vegas, Monte Carlo and Randomised Selection](01-las-vegas-monte-carlo-and-selection.md) · [Random Sampling, Shuffling and Sketches](02-sampling-shuffling-and-sketches.md) · [Monte Carlo Tests](03-randomised-testing-primality-and-cuts.md)
