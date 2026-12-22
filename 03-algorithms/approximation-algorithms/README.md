# Approximation and Clever Exact Algorithms

Some problems have no known fast exact method. You can then accept a slightly worse answer with a proven limit, or keep the exact answer and search far more cleverly.

## Detailed lessons

- [Approximation algorithms](01-approximation-algorithms.md): vertex cover, set cover, metric TSP, load balancing, knapsack with rounding
- [Exact but clever search](02-exact-but-clever-search.md): meet in the middle, branch and bound, parameterised search, subset dynamic programming

The rest of this page is the concept overview and quick reference.

## 1. The situation

Many useful optimisation problems are **NP-hard**: no polynomial-time exact algorithm is known, and finding one would prove `P = NP`. Brute force grows like `2^n` or `n!`, which stops being usable very quickly.

```python
import math

for n in (10, 20, 40):
    print(n, 2 ** n, math.factorial(n))
# 10 1024 3628800
# 20 1048576 2432902008176640000
# 40 1099511627776 815915283247897734345611269596115894272000000000
```

NP-hard does not mean every instance is hard. Small inputs, small answers and well-behaved data are often easy.

## 2. Your options

| Option | Keeps | Gives up |
|--------|-------|----------|
| Approximation algorithm | polynomial time, a proven bound | optimality |
| Clever exact search | optimality | a time guarantee better than exponential |
| Heuristic | speed, often good answers | any proof |
| Restrict the problem | both | generality |

## 3. What a ratio means

For a minimisation problem, a **2-approximation** never returns more than twice the optimum, on **any** input. It says nothing about typical behaviour, which is often far better. Proofs compare the answer with an easy **lower bound** on the optimum.

## 4. A first example: vertex cover

A vertex cover touches every edge (guards placed at corridor junctions). Take any uncovered edge and pick **both** ends. The chosen edges share no endpoints, so every cover needs at least one vertex from each: you use at most twice as many.

```python
def cover(edges):
    chosen = set()
    for u, v in edges:
        if u not in chosen and v not in chosen:
            chosen |= {u, v}
    return sorted(chosen)

print(cover([(0, 1), (0, 2), (0, 3)]))
# [0, 1]
```

The best answer for this star is just vertex 0: the factor of 2 really can happen.

## 5. Other classic guarantees

| Problem | Method | Guarantee |
|---------|--------|-----------|
| Set cover | take the set covering the most new elements | about `ln n` |
| Metric TSP | walk a minimum spanning tree | 2 |
| Load balancing | longest job first, to the least loaded machine | `4/3` |
| 0/1 knapsack | scale and round values | `1 - epsilon` |

## 6. Staying exact

- **Meet in the middle:** solve two halves and match them.
- **Branch and bound:** skip any branch whose best possible value cannot win.
- **Parameterised search:** exponential only in the size of the answer.
- **Subset dynamic programming:** remember which items are used, not their order.

## 7. Where it appears

- Delivery routing, shift rostering and data-centre job placement.
- Choosing which servers, sensors or tests cover everything.
- Integer-programming solvers inside planning software.
- Compilers, where register allocation is related to graph colouring and is usually handled by heuristics.

## 8. Worked example: greedy set cover

Shifts must cover hours 1 to 6. Person A can work `{1, 2, 3, 4}`, B `{1, 2, 5}`, C `{3, 4, 6}`.

| Step | Still uncovered | Best choice | Newly covered |
|------|-----------------|-------------|---------------|
| 1 | 1 2 3 4 5 6 | A | 4 hours |
| 2 | 5 6 | B (ties with C) | 1 hour |
| 3 | 6 | C | 1 hour |

Greedy uses three people, yet B and C alone cover everything. A choice that looks best now can be wrong overall, and the guarantee limits how wrong.

## 9. Worked example: meet in the middle

Does a subset of `[8, 3, 11, 5]` add up to 16? Split it and list the sums of each half.

```python
def sums(numbers):
    out = [0]
    for x in numbers:
        out += [s + x for s in out]
    return sorted(out)

left, right = sums([8, 3]), sums([11, 5])
print(left, right)
# [0, 3, 8, 11] [0, 5, 11, 16]
print([(a, b) for a in left for b in right if a + b == 16])
# [(0, 16), (11, 5)]
```

Two lists of 4 replace 16 subsets. At 40 numbers, two lists of about a million replace about a trillion. (Real code looks each value up instead of using the nested loop shown here.)

## 10. Choosing a method

1. Is `n` small, say under 20 for subsets? Brute force is fine and easy to trust.
2. Are the numbers small integers? Try a dynamic programming table.
3. Is the answer small? Try a parameterised search.
4. Can you bound a partial solution well? Try branch and bound, with a time limit.
5. None of these, but a proven limit is needed? Use an approximation algorithm.
6. Otherwise use a heuristic, and measure it against a lower bound.

## 11. Words to know

| Word | Meaning |
|------|---------|
| Optimum (OPT) | The value of the best possible solution. |
| Lower bound | A value that no solution of a minimisation problem can go below. |
| NP-hard | At least as hard as every problem in NP; no polynomial method is known. |
| Matching | A set of edges that share no endpoints. |
| Makespan | The time at which the last machine finishes. |
| Pruning | Skipping a branch of a search that cannot matter. |
| Relaxation | An easier version of a problem, such as allowing fractions. |
| Heuristic | A rule that often works but has no proven guarantee. |

## 12. Common mistakes

- Reading a worst-case ratio as the expected error.
- Ignoring assumptions, such as the triangle inequality for TSP.
- Calling a heuristic an approximation algorithm when there is no proof.
- Reaching for approximation when `n` is small enough to solve exactly.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is an approximation ratio? | The worst-case factor between the algorithm's answer and the optimum. |
| How is a ratio proved? | By comparing with an easy bound that no solution can beat. |
| How do you approximate vertex cover? | Take both ends of uncovered edges; at most twice the optimum. |
| How do you approximate set cover? | Greedily take the set covering the most uncovered elements; about `ln n`. |
| What does metric TSP need? | The triangle inequality; a spanning-tree walk then gives at most twice the optimum. |
| What is an FPTAS? | A scheme reaching any accuracy `epsilon` in time polynomial in `n` and `1/epsilon`. |
| What is meet in the middle? | Split in halves and match partial results, turning `2^n` work into about `2^(n/2)`. |
| What is branch and bound? | Tree search that prunes branches which cannot beat the best solution so far. |
| When is exact search feasible? | When `n` or the answer size is small, or bounds prune well. |

Back to the [part overview](../README.md).
