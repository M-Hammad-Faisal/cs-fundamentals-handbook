# Randomised Algorithms

A randomised algorithm flips coins on purpose. That buys speed, simplicity or protection from bad inputs, at the price of a running time or an answer that depends on chance.

## Detailed lessons

- [Las Vegas, Monte Carlo and randomised selection](01-las-vegas-monte-carlo-and-selection.md): the two promises, amplification, random pivots, quickselect, median of medians
- [Random sampling, shuffling and sketches](02-sampling-shuffling-and-sketches.md): reservoir sampling, Fisher-Yates, count-min sketch, Bloom filter
- [Monte Carlo tests: matrices, primality and minimum cuts](03-randomised-testing-primality-and-cuts.md): Freivalds, Miller-Rabin, Karger

The rest of this page is the concept overview and quick reference.

## 1. The idea

Imagine you must find a ripe mango in a crate where most are ripe but the bad ones are packed together. Always starting at the left is risky: someone could put all the bad ones there. Picking at random means no arrangement of the crate can reliably trap you.

A **deterministic** algorithm does the same thing every time for the same input, so it has specific worst inputs. A **randomised** algorithm makes the bad luck depend on its own dice. The guarantee becomes "for every input, it is very likely to do well".

## 2. Two kinds of promise

| Kind | Always correct? | Running time | Example |
|------|-----------------|--------------|---------|
| **Las Vegas** | yes | random, good on average | randomised quicksort, quickselect |
| **Monte Carlo** | no, small error chance | bounded | Miller-Rabin, Karger, Freivalds |

"Expected time" is an average over the algorithm's coin flips, not over inputs.

## 3. Amplification: repeat to be sure

If one independent try fails with probability `q`, then `k` tries all fail with probability `q^k`.

```python
import random

for k in (1, 10, 20):
    print(k, f"{0.5 ** k:.2g}")
# 1 0.5
# 10 0.00098
# 20 9.5e-07
```

This needs **independent** tries. Reusing a seed repeats the same mistake.

## 4. Choosing the pivot at random

Partition around a random element and, about half the time, the split is reasonably balanced. Sorting recurses into both sides (expected `O(n log n)`); selection recurses into only one (expected `O(n)`).

```python
def kth_smallest(items, k, rng):
    while True:
        pivot = rng.choice(items)
        less = [x for x in items if x < pivot]
        equal = [x for x in items if x == pivot]
        if k < len(less):
            items = less
        elif k < len(less) + len(equal):
            return pivot
        else:
            k -= len(less) + len(equal)
            items = [x for x in items if x > pivot]

print(kth_smallest([31, 4, 15, 9, 26, 5, 35], 3, random.Random(0)))
# 15
```

## 5. Sampling and shuffling fairly

- **Reservoir sampling** keeps a uniform sample of `k` items from a stream of unknown length: item number `i > k` enters with probability `k/i`.
- **Fisher-Yates** shuffles in `O(n)` by swapping each position, from the end, with a random position at or before it. `random.shuffle` does this for you.

## 6. Small memory, approximate answers

| Structure | Answers | Error direction |
|-----------|---------|-----------------|
| Bloom filter | seen this? | false positives only |
| Count-min sketch | how often? | overcounts only |
| HyperLogLog | how many distinct? | either way, small |

## 7. Where it appears

- Sorting and selection routines that protect themselves against crafted inputs.
- Cryptographic key generation (probable primes).
- Databases, caches and network monitors (sketches).
- Load balancing: sending a request to a random server, or the better of two random ones.
- Testing: random inputs compared with a brute-force answer, with the seed logged.

## 8. Worked example: a reservoir of one

Items arrive as `A`, `B`, `C`, and you keep only one. `A` is taken. `B` replaces it with probability 1/2. `C` replaces whatever is held with probability 1/3.

| Item | Chance it is picked up | Chance it then survives | Final chance |
|------|------------------------|-------------------------|--------------|
| A | 1 | 1/2 x 2/3 | 1/3 |
| B | 1/2 | 2/3 | 1/3 |
| C | 1/3 | nothing comes later | 1/3 |

All three end up equal, and nobody needed to know there would be three.

## 9. Worked example: a Fermat test that is fooled

Fermat's theorem says a prime `p` gives `a^(p-1) mod p = 1`. A result other than 1 proves a number composite. A result of 1 proves nothing:

```python
print(pow(2, 14, 15), pow(2, 340, 341), 341 == 11 * 31)
# 4 1 True
```

15 is exposed at once. 341 slips through with base 2 although it is `11 x 31`. This is why the stronger Miller-Rabin test, with several random bases, is used.

## 10. Which tool when

| Situation | Reach for |
|-----------|-----------|
| Quicksort or selection on data you do not control | random pivot, or a library routine with a worst-case guarantee |
| The k-th smallest, once | quickselect or a heap, not a full sort |
| A sample from data too big or too long to store | reservoir sampling |
| Is this big number prime? | Miller-Rabin |
| Roughly how many, or is it in the set, over huge streams | count-min, HyperLogLog, Bloom filter |
| Was this large computation done correctly? | a randomised check such as Freivalds |

## 11. Words to know

| Word | Meaning |
|------|---------|
| Expected time | The average running time over the algorithm's own random choices, for a fixed input. |
| Independent runs | Runs whose random choices do not influence each other. |
| One-sided error | Only one of the two answers can be wrong. |
| Pivot | The element used to split a list into smaller and larger parts. |
| Reservoir | The fixed-size sample kept while a stream goes by. |
| Seed | The starting value that makes a pseudo-random sequence repeatable. |
| Witness | A value that proves something, for example that a number is composite. |
| False positive | A "yes" that should have been "no". |

## 12. Common mistakes

- Using `random` where an attacker must not predict the value; use `secrets`.
- Hand-rolling a shuffle that swaps with any position.
- Saying "randomised" while using a fixed pivot.
- Treating a sketch or a "probably prime" answer as exact without stating the error.
- Forgetting to fix the seed in a test.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
