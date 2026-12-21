# Math for Computer Science

Nine lessons with just the math you need for algorithms, data structures, databases, machine learning and everyday engineering decisions. Everything is explained from scratch and verified with short Python programs.

| # | Lesson | You will learn |
|---|--------|----------------|
| 1 | [Exponents, logarithms and growth](exponents-and-logarithms.md) | Powers, logs (halving), growth-rate table, why `log n` is tiny and `2^n` is hopeless |
| 2 | [Logic, sets and proofs](logic-sets-proofs.md) | Truth tables, De Morgan, gates, set operations, quantifiers, induction |
| 3 | [Counting and probability](counting-and-probability.md) | Permutations, combinations, probability, expected value, birthday paradox |
| 4 | [Sequences, sums and recurrences](sums-and-recurrences.md) | Summations, loop counting, solving recurrences, Master Theorem |
| 5 | [Linear algebra](linear-algebra.md) | Vectors, dot product and cosine similarity, matrices as transformations, solving equations, eigenvectors, PageRank, PCA |
| 6 | [Probability in practice](probability-distributions-and-bayes.md) | Bayes' theorem, independence, naive Bayes, binomial, geometric, Poisson and normal distributions, central limit theorem, Markov chains, Monte Carlo |
| 7 | [Statistics for programmers](statistics-for-programmers.md) | Percentiles, confidence intervals and the bootstrap, A/B tests and p-values, sample size, correlation versus causation, Simpson's paradox |
| 8 | [Calculus and gradients](calculus-and-gradients.md) | Derivatives, the chain rule, gradient descent, local minima, Newton's method, integrals, automatic differentiation |
| 9 | [Graph theory basics](graph-theory-basics.md) | Degrees and the handshake lemma, trees, walks via matrix powers, bipartite graphs, Euler paths, colouring, planarity |

**Study tip:** do the practice questions with pencil and paper first, then check with the Python code.

[Back to foundations](../README.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does `log2(n)` mean in plain words? | How many times you can halve `n` before reaching 1 (or the number of bits needed to count to `n`). |
| Why does the base of the logarithm not matter in Big-O? | Changing the base multiplies the logarithm by a constant, and Big-O ignores constant factors. |
| About how many steps does binary search need for 1,000,000 items? | About 20. |
| What happens to `n^2` if you double `n`? To `2^n` if you add 1 to `n`? | `n^2` becomes 4 times larger; `2^n` becomes twice as large. |
| Which grows faster, `n^100` or `2^n`? | `2^n`: exponential growth eventually beats any polynomial, even if only for very large `n`. |
| What is cosine similarity and where is it used? | The cosine of the angle between two vectors (1 same direction, 0 unrelated); it compares embeddings and text vectors regardless of length. |
| Is matrix multiplication commutative? What does it cost? | No (`AB` differs from `BA`), but it is associative; multiplying two `n x n` matrices takes `n^3` multiplications. |
| What does Bayes' theorem do, and what is the base-rate fallacy? | `P(A given B) = P(B given A) P(A) / P(B)`; ignoring a rare prior makes a very accurate test still mostly wrong when it fires. |
| Why do percentiles beat the mean for latency? | Latency is skewed; a few slow requests drag the mean, while p95 and p99 describe what the slowest users feel. |
| What does a p-value mean? | The probability of a result at least this extreme if there were no real effect; it is not the probability the effect is real. |
| What is gradient descent in one line? | Move the parameters a small step against the gradient: `parameters -= learning_rate * gradient`. |
| What does the handshake lemma say? | The degrees of a graph add up to twice the number of edges, so the number of odd-degree vertices is even. |

Back to the [part overview](../README.md).
