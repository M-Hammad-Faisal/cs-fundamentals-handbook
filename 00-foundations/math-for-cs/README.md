# Math for Computer Science

The mathematics that programmers actually use: for judging how fast code is, reasoning about whether it is correct, handling chance and data, and understanding machine learning. Each idea starts from scratch and can be checked with a short Python program.

## Detailed lessons

- [Exponents, logarithms and growth](exponents-and-logarithms.md): powers, logs (halving), growth rates, why `log n` is tiny and `2^n` is hopeless
- [Logic, sets and proofs](logic-sets-proofs.md): truth tables, De Morgan, gates, set operations, quantifiers, induction
- [Counting and probability](counting-and-probability.md): permutations, combinations, probability, expected value, the birthday paradox
- [Sequences, sums and recurrences](sums-and-recurrences.md): summations, loop counting, solving recurrences, the Master Theorem
- [Linear algebra](linear-algebra.md): vectors, dot product and cosine similarity, matrices as transformations, solving equations, eigenvectors, PageRank, PCA
- [Probability in practice](probability-distributions-and-bayes.md): Bayes' theorem, independence, naive Bayes, common distributions, central limit theorem, Markov chains, Monte Carlo
- [Statistics for programmers](statistics-for-programmers.md): percentiles, confidence intervals and the bootstrap, A/B tests and p-values, sample size, correlation and causation, Simpson's paradox
- [Calculus and gradients](calculus-and-gradients.md): derivatives, the chain rule, gradient descent, local minima, Newton's method, integrals, automatic differentiation
- [Graph theory basics](graph-theory-basics.md): degrees and the handshake lemma, trees, walks via matrix powers, bipartite graphs, Euler paths, colouring, planarity

**Study tip:** try the practice questions with pencil and paper first, then check them with code. Lessons 1 to 4 matter most for algorithms and interviews.

The rest of this page is the concept overview and quick reference.

## 1. Why a programmer needs this

| You want to know | The tool |
|------------------|----------|
| Will this still work with a million items? | Exponents, logarithms, sums |
| Is this condition or algorithm right? | Logic and induction |
| How likely is a collision or a failure? | Counting and probability |
| Are two documents similar? | Vectors |
| Did the change really make things faster? | Statistics |
| How does a model learn? | Gradients |
| Who is connected to whom? | Graphs |

## 2. Growth: powers and logarithms

`2^n` means "start at 1 and double `n` times". `log2(n)` asks the reverse: how many halvings take `n` down to 1? Guessing a number between 1 and a million, halving the range each time, needs only about 20 guesses.

```python
import math

for n in (10, 1_000, 1_000_000):
    print(n, math.ceil(math.log2(n)), n * n)
# 10 4 100
# 1000 10 1000000
# 1000000 20 1000000000000
```

## 3. Sums: counting what loops do

A loop inside a loop, where the inner one runs 1, 2, 3 and so on up to `n` times, does `n(n+1)/2` steps in total. That grows like `n^2`.

```python
n = 100
print(sum(range(1, n + 1)), n * (n + 1) // 2)  # 5050 5050
```

A **recurrence** describes a cost in terms of smaller cases. Merge sort splits the input in two and merges in linear time, `T(n) = 2T(n/2) + n`, which solves to about `n log n`.

## 4. Logic, sets and proof

Logic is the grammar of `if`. **De Morgan's laws** say that "not (A and B)" equals "(not A) or (not B)". With two values there are only four cases, so checking all of them is a proof.

```python
from itertools import product

print(all((not (a and b)) == ((not a) or (not b))
          for a, b in product([False, True], repeat=2)))  # True
print(sorted({1, 2, 3} & {2, 3, 4}))  # [2, 3]
```

**Induction** proves a statement for every `n` like a row of dominoes: show that the first falls, and that each one knocks over the next. Testing many values builds confidence but is not a proof.

## 5. Counting and chance

Ask two questions: does order matter, and can items repeat? Arranging is a **permutation**; choosing is a **combination**. Probability, when outcomes are equally likely, is wanted outcomes divided by all outcomes.

```python
print(math.perm(5, 2), math.comb(5, 2))  # 20 10

p_all_different = 1.0
for i in range(23):
    p_all_different *= (365 - i) / 365
print(round(1 - p_all_different, 3))     # 0.507
```

That is the **birthday paradox**: in a group of 23, a shared birthday is slightly more likely than not. Hash collisions arrive early for the same reason.

**Bayes' theorem** updates a belief after evidence. Suppose 1 in 1,000 people has a condition, a test catches 99% of cases and wrongly flags 5% of healthy people:

```python
true_alarms = 0.001 * 0.99
false_alarms = 0.999 * 0.05
print(round(true_alarms / (true_alarms + false_alarms), 3))  # 0.019
```

Under 2% of positives are real, because the condition is so rare.

## 6. Data and statistics

The **mean** is the average; the **median** is the middle value. One extreme value drags the mean a long way.

```python
import statistics

latencies_ms = [10, 11, 12, 12, 13, 14, 500]
print(round(statistics.mean(latencies_ms), 1), statistics.median(latencies_ms))  # 81.7 12
```

A **p-value** and a **confidence interval** help separate a real effect from luck. Correlation alone does not show that one thing causes another.

## 7. Vectors, slopes and graphs

A **vector** is a list of numbers. The **dot product** multiplies matching entries and adds them; dividing by both lengths gives **cosine similarity**.

```python
a, b = [3, 4], [4, 3]
dot = sum(x * y for x, y in zip(a, b))
print(dot, dot / (math.hypot(*a) * math.hypot(*b)))  # 24 0.96
```

A **derivative** is the slope at a point. **Gradient descent** walks downhill, like finding the valley floor in fog by feeling the slope under your feet.

```python
x = 0.0
for _ in range(50):
    x -= 0.1 * (2 * (x - 3))     # slope of (x - 3)^2
print(round(x, 3))  # 3.0
```

A **graph** is points (vertices) joined by lines (edges): cities and roads, people and friendships.

## 8. Common mistakes

| Mistake | Correct idea |
|---------|--------------|
| Believing `2^n` and `n^2` are similar | One is exponential, the other polynomial |
| Confusing "A given B" with "B given A" | Use Bayes' theorem |
| Ignoring how rare something is | Include the base rate |
| Reporting only the mean latency | Report percentiles too |
| "It worked for 1,000 inputs, so it is proven" | Testing is evidence, not proof |
| Adding probabilities of overlapping events | Subtract the overlap |

## 9. Where it appears in real systems

- Database indexes search in a logarithmic number of steps.
- Search and recommendation systems compare vectors.
- Spam filters and anomaly detectors use probability.
- Model training uses gradients; routing and build tools use graphs.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does `log2(n)` mean in plain words? | How many times you can halve `n` before reaching 1 (roughly the number of bits needed to count to `n`). |
| Why does the base of the logarithm not matter in Big-O? | Changing the base multiplies the logarithm by a constant, and Big-O ignores constant factors. |
| About how many steps does binary search need for 1,000,000 items? | About 20. |
| What happens to `n^2` if you double `n`? To `2^n` if you add 1 to `n`? | `n^2` becomes 4 times larger; `2^n` becomes twice as large. |
| Which grows faster, `n^100` or `2^n`? | `2^n`: exponential growth eventually beats any polynomial, even if only for very large `n`. |
| What is cosine similarity and where is it used? | The cosine of the angle between two vectors (1 same direction, 0 perpendicular); it compares embeddings and text vectors regardless of length. |
| Is matrix multiplication commutative? What does it cost? | No (`AB` can differ from `BA`), but it is associative; the standard method for two `n x n` matrices takes `n^3` multiplications. |
| What does Bayes' theorem do, and what is the base-rate fallacy? | `P(A given B) = P(B given A) P(A) / P(B)`; ignoring a rare prior makes a very accurate test still mostly wrong when it fires. |
| Why do percentiles beat the mean for latency? | Latency is skewed; a few slow requests drag the mean, while p95 and p99 describe what the slowest users feel. |
| What does a p-value mean? | The probability of a result at least this extreme if there were no real effect; it is not the probability the effect is real. |
| What is gradient descent in one line? | Move the parameters a small step against the gradient: `parameters -= learning_rate * gradient`. |
| What does the handshake lemma say? | The degrees of a graph add up to twice the number of edges, so the number of odd-degree vertices is even. |

Back to the [part overview](../README.md).
