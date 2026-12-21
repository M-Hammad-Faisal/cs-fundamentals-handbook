# Math for Computer Science: One-Page Summary

## Key facts

- **Logarithms:** `log₂ n` is how many times you can halve `n`; `2¹⁰ = 1024 ≈ 10³`, so `log₂ 10⁶ ≈ 20` and `log₂ 10⁹ ≈ 30`. The base does not matter in Big-O (it only changes a constant).
- **Rules:** `aᵐ·aⁿ = aᵐ⁺ⁿ`, `(aᵐ)ⁿ = aᵐⁿ`, `log(xy) = log x + log y`, `log(xᵏ) = k·log x`.
- **Sums to know:** `1 + 2 + … + n = n(n+1)/2` (so `Θ(n²)`), `1 + 2 + 4 + … + 2ᵏ = 2ᵏ⁺¹ - 1` (the last term dominates), `Σ 1/i ≈ ln n` (the harmonic series).
- **Counting:** sum rule adds alternatives, product rule multiplies sequential choices; orderings of `n` items `n!`; ordered picks `n!/(n-k)!`; unordered picks `C(n,k) = n!/(k!(n-k)!)`; subsets of `n` items `2ⁿ`.
- **Probability:** `P(A or B) = P(A) + P(B) - P(A and B)`; independent events multiply; expected value is linear. **Birthday paradox:** a collision becomes likely after about `√N` random draws from `N` values (23 people for 365 days).
- **Logic and proofs:** De Morgan's laws; `p → q` is false only when `p` is true and `q` false; the contrapositive is equivalent; prove with direct argument, contradiction or induction (base case plus step); disprove "for all" with one counterexample.
- **Recurrences:** `T(n-1) + c` is `O(n)`, `T(n/2) + c` is `O(log n)`, `2T(n/2) + n` is `O(n log n)`, `T(n-1) + n` is `O(n²)`, `2T(n-1)` is `O(2ⁿ)`.
- **Linear algebra:** the dot product multiplies matching entries and adds; cosine similarity `a.b / (|a||b|)` compares direction. A matrix is a transformation, multiplication composes them (not commutative, `n^3` work); solve `A x = b` with `solve`, never an inverse; eigenvectors are directions a matrix only stretches (PageRank is one, PCA uses the covariance matrix's).
- **Probability in practice:** Bayes `P(A|B) = P(B|A) P(A) / P(B)`; binomial mean `n p`, geometric mean `1 / p`, Poisson mean `λ`; 68-95-99.7 for the normal curve; averages of `n` samples have standard error `σ / √n`; a Markov chain's next state depends only on the current one; Monte Carlo error shrinks like `1 / √n`.
- **Statistics:** report medians and percentiles for skewed data; a 95 percent interval is about `mean ± 1.96 s / √n`; an A/B test needs about `16 p (1 - p) / δ²` users per group, one planned look and a single main metric; correlation sees only straight-line association and never proves causation.
- **Calculus:** the derivative is the slope; the chain rule `f'(g(x)) g'(x)` is backpropagation; gradient descent follows `-gradient` and its learning rate must suit the steepest direction; Newton's method `x - f/f'` doubles the correct digits per step; sums of `i` behave like the integral of `x`.
- **Graph theory:** the degrees sum to `2E`; a connected graph on `n` vertices is a tree exactly when it has `n - 1` edges; `A^k` counts walks of length `k`; bipartite means no odd cycle; an Euler walk needs 0 or 2 odd-degree vertices; greedy colouring uses at most max degree + 1 colours; planar graphs have at most `3V - 6` edges.

## Pitfalls

- Treating `log n` as `n/2`, or forgetting it is the number of halvings.
- Mixing up permutations (order matters) and combinations (it does not).
- Assuming events are independent without a reason.
- "Proving" a for-all claim with examples; off-by-one in the number of terms of a sum.
- Using `/` when you meant integer division `//`.
- Using a mean for skewed data, or averaging percentiles from different servers.
- The base-rate fallacy: a "99 percent accurate" detector for a rare event is mostly wrong when it fires.
- Stopping an A/B test as soon as `p < 0.05`, or running many comparisons and reporting the winner.
- Reading a correlation as causation, or forgetting that Pearson's `r` only sees linear relationships.
- Multiplying matrices of the wrong shape, or assuming `A @ B == B @ A`; inverting a matrix to solve an equation.
- A learning rate too large for the steepest direction (the loss explodes), or a numerical step `h` so small that rounding error dominates.
- Treating a graph's Euler path (every edge) as if it were a Hamiltonian path (every vertex), which is NP-complete.

## Self-check

- **What does `log2(n)` mean in plain words?** How many times you can halve `n` before reaching 1 (or the number of bits needed to count to `n`).
- **Why does the base of the logarithm not matter in Big-O?** Changing the base multiplies the logarithm by a constant, and Big-O ignores constant factors.
- **About how many steps does binary search need for 1,000,000 items?** About 20.
- **What happens to `n^2` if you double `n`? To `2^n` if you add 1 to `n`?** `n^2` becomes 4 times larger; `2^n` becomes twice as large.
- **Which grows faster, `n^100` or `2^n`?** `2^n`: exponential growth eventually beats any polynomial, even if only for very large `n`.
- **What does De Morgan's law say?** The negation of an AND is the OR of the negations, and the negation of an OR is the AND of the negations.
- **What is the difference between `A | B` and `A & B` for sets?** Union keeps elements in either set; intersection keeps only elements in both.
- **How do you disprove a "for all" statement?** With a single counterexample.
- **What are the two steps of induction?** The base case, and the inductive step (if true for k then true for k + 1).
- **How are recursion and induction related?** The base case of a recursive function matches the base case of the proof; the recursive call matches the inductive hypothesis.
- **Why is `all([])` True?** Vacuous truth: with no elements, there is nothing that violates the claim.
- **Sum rule versus product rule?** Sum rule adds the ways for alternative choices; product rule multiplies the ways for sequential independent choices.
- **What are the dot product and the norm of a vector?** The dot product multiplies matching entries and adds them; the norm is the square root of a vector's dot product with itself (its length).
- **Why is cosine similarity useful for comparing embeddings?** It compares direction and ignores length, so two items with the same meaning but different magnitude still look alike.
- **What must be true about the shapes of two matrices to multiply them?** The number of columns of the first must equal the number of rows of the second; the result has the first's rows and the second's columns.
- **What does `P(A | B)` mean?** The probability of A given that B is known to have happened.
- **State Bayes' theorem and say what the prior is.** `P(A | B) = P(B | A) P(A) / P(B)`; the prior `P(A)` is your belief in A before seeing the evidence B.
- **Why is a positive result from a very accurate test often still probably a false alarm for a rare condition?** Because the condition is rare, healthy people vastly outnumber sick ones, so even a small false-positive rate produces more false alarms than true detections (the base-rate fallacy).
- **Why are percentiles better than the mean for latency?** Latency is skewed with a long tail: the mean is dragged by a few slow requests and hides what the slowest users experience, while percentiles (p95, p99) describe the tail directly.
- **What does the standard error measure?** How much a statistic such as the sample mean typically varies from sample to sample: `s / √n` for the mean.
- **What does a 95 percent confidence interval mean?** If you repeated the experiment many times, about 95 percent of the intervals built this way would contain the true value.
- **What does the derivative of a function measure?** The instantaneous rate of change: the slope of the curve at a point.
- **What does the chain rule say, and where is it used in machine learning?** The derivative of a function of a function is the product of the derivatives: `f'(g(x)) * g'(x)`. Backpropagation applies it layer by layer from the loss to each parameter.
- **What is a gradient, and which way does it point?** The vector of partial derivatives; it points in the direction of steepest increase of the function.
- **What does the handshake lemma say?** The sum of the degrees equals twice the number of edges, so the number of odd-degree vertices is even.
- **How many edges does a tree on `n` vertices have, and why is there exactly one path between two vertices?** `n - 1`; it is connected (so at least one path exists) and has no cycle (so a second path would create one).
- **What does entry `(i, j)` of the matrix `A^k` count?** The number of walks of length `k` from vertex `i` to vertex `j`.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Exponents, Logarithms and Growth](exponents-and-logarithms.md) · [Logic, Sets and Proofs](logic-sets-proofs.md) · [Counting and Probability](counting-and-probability.md) · [Sequences, Sums and Recurrences](sums-and-recurrences.md) · [Linear Algebra for Programmers](linear-algebra.md) · [Probability in Practice](probability-distributions-and-bayes.md) · [Statistics for Programmers](statistics-for-programmers.md) · [Calculus for Programmers](calculus-and-gradients.md) · [Graph Theory Basics](graph-theory-basics.md)
