# Approximation and Clever Exact Algorithms: One-Page Summary

## Key facts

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

## Pitfalls

- Treating the ratio as the typical error. It is a **worst-case** guarantee; typical results are usually much better.
- Quoting a ratio without checking its assumptions, such as the triangle inequality for TSP.
- Using the "pick the highest degree vertex" rule for vertex cover and calling it a 2-approximation: it is not.
- Forgetting that branch and bound has no worst-case guarantee.
- Using a bound that is not truly optimistic: it prunes the optimum away and the answer is silently wrong.
- Forgetting that meet in the middle needs memory of order `2^(n/2)`.

## Self-check

- **What is an approximation ratio?** The worst case, over all inputs, of the algorithm's value divided by the optimum (the other way round for maximisation).
- **How can you prove a ratio without knowing the optimum?** Compare with an easy lower bound on the optimum (upper bound for maximisation).
- **Why does the vertex-cover matching algorithm have ratio 2?** The matching edges share no endpoints, so any cover needs at least one vertex per edge; the algorithm takes two.
- **What does greedy set cover do at each step?** It takes the set covering the most still-uncovered elements.
- **Where does the triangle inequality enter the TSP argument?** In shortcutting: skipping already visited vertices must not make the walk longer.
- **Why does sorting jobs longest first help load balancing?** A long job placed last can sit on top of an already full machine; placing long jobs first leaves only small ones to even things out.
- **How much work does meet in the middle do for `n` numbers?** About `2^(n/2)` sums per half, plus matching, instead of `2^n` subsets.
- **What does it cost in memory?** The lists of half sums, about `2^(n/2)` entries.
- **What must be true of a bound for pruning to be safe?** It must never be worse than the true best achievable in that branch.
- **Why is the fractional knapsack a valid bound?** Allowing fractions only adds options, so its value is at least that of any 0/1 choice.
- **Why does `cover_at_most` have at most `2^k` leaves?** Each level branches two ways and reduces `k` by one.
- **What two things does the Held-Karp state record?** The set of visited cities and the current city.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Approximation Algorithms](01-approximation-algorithms.md) · [Exact but Clever Search](02-exact-but-clever-search.md)
