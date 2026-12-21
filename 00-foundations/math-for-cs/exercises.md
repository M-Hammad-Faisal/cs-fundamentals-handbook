# Math for Computer Science: Exercises

These problems go with the [Math for Computer Science lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import math
import random

def collision_probability(n_items, n_slots):
    """Probability that at least two of n_items land in the same slot (all slots equally likely)."""
    p_no_collision = 1.0
    for i in range(n_items):
        p_no_collision *= (n_slots - i) / n_slots
    return 1 - p_no_collision

def halvings(n):
    """How many times can n be halved (integer division) until it reaches 1?"""
    steps = 0
    while n > 1:
        n //= 2
        steps += 1
    return steps
```

</details>

## Problems

### Exponents, Logarithms and Growth

1. Compute by hand: `2^8`, `3^4`, `10^-2`, `log2(64)`, `log10(100000)`.
2. How many halvings does it take to reduce 5,000 to 1? How many bits does 5,000 need?
3. A loop runs `for i in range(n): for j in range(n):`. How many iterations for n = 10, 1,000, 100,000?
4. If an algorithm takes `n^2` steps and 1,000 items take 1 second, how long do 10,000 items take?
5. Rank by growth: `n log n`, `n^3`, `log n`, `2^n`, `n`, `n^2`.

<details>
<summary>Solutions</summary>

**1.** 256, 81, 0.01, 6, 5.
```python
print(2 ** 8, 3 ** 4, 10 ** -2, math.log2(64), math.log10(100000))
```

**2.** `log2(5000) ≈ 12.3`, so 12 halvings; 5000 needs 13 bits.
```python
print(halvings(5000), (5000).bit_length())      # 12 13
```

**3.** `n^2`: 100; 1,000,000; 10,000,000,000 (ten billion: too slow in Python).

**4.** 10x more items means 100x more steps: 100 seconds.

**5.** From slowest growth to fastest: `log n`, `n`, `n log n`, `n^2`, `n^3`, `2^n`.

</details>

### Logic, Sets and Proofs

1. Build the truth table for `(A and not B) or (not A and B)`. What is it equal to?
2. Use De Morgan's law to simplify `not (x > 5 and y < 3)`.
3. Using sets, find the numbers below 50 divisible by 3 **or** 5 but **not** both.
4. Prove by induction that `1 + 3 + 5 + ... + (2n - 1) = n^2`.
5. How many subsets does a set of 10 elements have? How many have exactly 3 elements?
6. Write a loop invariant for a function that finds the maximum of a list.

<details>
<summary>Solutions</summary>

**1.** It is XOR (true when exactly one of A and B is true).
```python
from itertools import product
print(all(((a and not b) or (not a and b)) == (a != b) for a, b in product([0, 1], repeat=2)))     # True
```

**2.** `not (x > 5 and y < 3)` equals `x <= 5 or y >= 3`.

**3.**
```python
three, five = {n for n in range(50) if n % 3 == 0}, {n for n in range(50) if n % 5 == 0}
print(sorted(three ^ five))        # divisible by exactly one of 3 and 5
```

**4.** Base: n = 1: 1 = 1^2. Step: assume the sum of the first k odd numbers is k^2; adding the next odd number (2k + 1) gives k^2 + 2k + 1 = (k + 1)^2. ✓
```python
assert all(sum(2 * i - 1 for i in range(1, n + 1)) == n * n for n in range(1, 300))
```

**5.** 2^10 = 1,024 subsets; `math.comb(10, 3)` = 120 subsets with exactly three elements.

**6.** Invariant: "after processing the first `i` items, `best` is the maximum of those `i` items". True before the loop for the first element, preserved by `best = max(best, item)`, and at the end it covers the whole list.
```python
def maximum(items):
    best = items[0]
    for item in items[1:]:
        best = item if item > best else best      # invariant: best is the max of everything seen so far
    return best
print(maximum([3, 9, 2]))
```

</details>

### Counting and Probability

1. How many 8-character passwords use lowercase letters and digits? How many if no character may repeat?
2. In how many ways can 5 people line up? Choose a president, vice-president and treasurer from 10 people?
3. How many different 5-card hands from 52 cards? What is the probability of a specific hand?
4. A bag has 3 red and 2 blue balls. Draw two without replacement. Probability both are red?
5. Simulate the probability that in 10 coin flips you get at least 7 heads, and compute it exactly.
6. How many people are needed for a 50% collision chance in a hash table with 10,000 slots (approximately)?

<details>
<summary>Solutions</summary>

**1.**
```python
print(36 ** 8, math.perm(36, 8))             # 2821109907456 1220096908800
```

**2.** 5! = 120; P(10, 3) = 720 (`math.perm(10, 3)`).

**3.**
```python
print(math.comb(52, 5), 1 / math.comb(52, 5))        # 2598960 3.8e-07
```

**4.** `3/5 x 2/4 = 3/10`.
```python
from fractions import Fraction
print(Fraction(3, 5) * Fraction(2, 4))               # 3/10
```

**5.**
```python
exact = sum(math.comb(10, k) for k in range(7, 11)) / 2 ** 10
random.seed(0)
sim = sum(sum(random.random() < 0.5 for _ in range(10)) >= 7 for _ in range(50_000)) / 50_000
print(round(exact, 4), abs(sim - exact) < 0.01)      # 0.1719 True
```

**6.** About `1.18 x sqrt(10,000) = 118` items.
```python
print(round(collision_probability(118, 10_000), 2))   # 0.5
```

</details>

### Sequences, Sums and Recurrences

1. Find the exact number of iterations: `for i in range(n): for j in range(i, n):`.
2. Solve by unrolling: `T(n) = T(n-1) + 5`, `T(0) = 1`.
3. What does `T(n) = 2T(n/2) + 1` solve to? (tree traversal)
4. Use the Master Theorem for `T(n) = 4T(n/2) + n`.
5. Count how many times `print` runs: `i = n; while i >= 1: print(i); i //= 3`.
6. Prove by induction that `Fibonacci(n) < 2^n` for `n >= 1`.

<details>
<summary>Solutions</summary>

**1.** `n + (n-1) + ... + 1 = n(n+1)/2`.
```python
def f(n):
    steps = 0
    for i in range(n):
        for j in range(i, n):
            steps += 1
    return steps
print(f(10), 10 * 11 // 2)              # 55 55
```

**2.** `T(n) = T(n-1) + 5 = T(n-2) + 10 = ... = T(0) + 5n = 5n + 1`: `O(n)`.

**3.** a=2, b=2, `n^(log2 2) = n`, f = 1 is smaller: Case 1: `O(n)` (visiting every node once).

**4.** a=4, b=2, `n^2`; f = n grows slower: Case 1: `O(n^2)`.

**5.** The loop runs `floor(log3(n)) + 1` times: `O(log n)`.
```python
def runs(n):
    count, i = 0, n
    while i >= 1:
        count += 1; i //= 3
    return count
print(runs(1), runs(9), runs(10 ** 6), math.floor(math.log(10 ** 6, 3)) + 1)    # 1 3 13 13
```

**6.** Base: F(1) = 1 < 2, F(2) = 1 < 4. Step: assume F(k) < 2^k and F(k-1) < 2^(k-1); then F(k+1) = F(k) + F(k-1) < 2^k + 2^(k-1) < 2^k + 2^k = 2^(k+1). ✓

</details>

### Linear Algebra for Programmers

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math
import numpy as np

def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

def norm(a):
    return math.sqrt(dot(a, a))

def cosine(a, b):
    return dot(a, b) / (norm(a) * norm(b))

a, b = [3, 4], [4, 3]
# 24 5.0 0.96
# 0.0 1.0 -1.0
# 24.0 5.0

def matmul(A, B):
    rows, inner, cols = len(A), len(B), len(B[0])
    return [[sum(A[i][k] * B[k][j] for k in range(inner)) for j in range(cols)] for i in range(rows)]

A = [[1, 2], [3, 4]]
B = [[0, 1], [1, 0]]                                                 # swaps columns
# [[2, 1], [4, 3]] [[3, 4], [1, 2]]
# True
n = 100
# 1000000 1073741824

rotate90 = np.array([[0, -1], [1, 0]])
stretch_x = np.array([[2, 0], [0, 1]])
point = np.array([1, 1])
# [-1  1] [2 1]
# [-2  1] [-1  2]
# False

def solve(A, b):
    n = len(A)
    M = [list(map(float, A[i])) + [float(b[i])] for i in range(n)]    # the augmented matrix [A | b]
    for col in range(n):
        pivot = max(range(col, n), key=lambda r: abs(M[r][col]))     # partial pivoting
        if abs(M[pivot][col]) < 1e-12:
            raise ValueError("singular matrix")
        M[col], M[pivot] = M[pivot], M[col]
        for r in range(col + 1, n):                                  # eliminate the unknown below the pivot
            factor = M[r][col] / M[col][col]
            for c in range(col, n + 1):
                M[r][c] -= factor * M[col][c]
    x = [0.0] * n
    for i in range(n - 1, -1, -1):                                   # back-substitution
        x[i] = (M[i][n] - sum(M[i][j] * x[j] for j in range(i + 1, n))) / M[i][i]
    return x

A3 = [[2, 1, -1], [-3, -1, 2], [-2, 1, 2]]
b3 = [8, -11, -3]
x = solve(A3, b3)
# [2.0, 3.0, -1.0] True
try:
    solve([[1, 2], [2, 4]], [3, 6])
except ValueError as e:
    print(e)
# singular matrix
# -1.0 0.0

links = {"A": ["B", "C"], "B": ["C"], "C": ["A"], "D": ["C"]}        # who links to whom
pages = sorted(links)
index = {p: i for i, p in enumerate(pages)}
M = np.zeros((4, 4))
for page, outs in links.items():
    for target in outs:
        M[index[target], index[page]] = 1 / len(outs)                # a page splits its vote among its links
d = 0.85
G = d * M + (1 - d) / 4 * np.ones((4, 4))                            # follow a link 85% of the time, else jump anywhere
rank = np.ones(4) / 4
for step in range(100):
    rank = G @ rank                                                  # follow the links one more step
# {'A': 0.373, 'B': 0.196, 'C': 0.394, 'D': 0.037} 1.0
values, vectors = np.linalg.eig(G)
top = np.real(vectors[:, np.argmax(np.real(values))])
# 1.0 True

rng = np.random.default_rng(0)
x1 = rng.normal(0, 3, 200)
data = np.column_stack([x1, 0.5 * x1 + rng.normal(0, 1, 200)])        # two correlated measurements
centered = data - data.mean(axis=0)
cov = centered.T @ centered / (len(data) - 1)
vals, vecs = np.linalg.eigh(cov)                                     # eigenvalues and eigenvectors of a symmetric matrix
order = np.argsort(vals)[::-1]
vals, vecs = vals[order], vecs[:, order]
# [[8.36, 3.99], [3.99, 2.95]] [10.47, 0.84] [0.926, 0.074]
proj = centered @ vecs[:, :1]                                        # keep one coordinate instead of two
recon = proj @ vecs[:, :1].T
# 0.836
```

</details>

1. Compute the cosine similarity of `[1, 2, 3]` and `[2, 4, 6]`, and of `[1, 0, 1]` and `[0, 1, 0]`. Explain the results.
2. What is the shape of `(3 x 4) @ (4 x 2)`, and how many multiplications does it need?
3. Solve `x + y = 3` and `x - y = 1`.
4. Why does a singular matrix have no unique solution, and which number reveals it?
5. In the PageRank example, page `D` has no incoming links. Why is its rank `0.0375`?
6. Explain why "rotate then stretch" and "stretch then rotate" give different results.

<details>
<summary>Solutions</summary>

1. ```python
   print(round(cosine([1, 2, 3], [2, 4, 6]), 3), round(cosine([1, 0, 1], [0, 1, 0]), 3))
   # 1.0 0.0
   ```
   The second vector is exactly double the first, so they point the same way (1.0, length is ignored). The other pair shares no positions where both are non-zero, so they are perpendicular (0.0).
2. ```python
   print((np.ones((3, 4)) @ np.ones((4, 2))).shape)
   # (3, 2)
   ```
   The result has 3 x 2 = 6 entries, each a dot product of length 4, so `3 * 2 * 4 = 24` multiplications.
3. ```python
   print(np.linalg.solve([[1, 1], [1, -1]], [3, 1]).tolist())
   # [2.0, 1.0]
   ```
   Adding the two equations gives `2x = 4`, so `x = 2` and `y = 1`.
4. A singular matrix squashes some direction to zero, so different inputs give the same output and the equation cannot be undone; the second row is a multiple of the first (or a combination of others), which leaves fewer independent equations than unknowns. The determinant is 0 for exactly these matrices.
5. Nothing votes for `D`, so its only rank comes from the random jump: with probability 0.15 the reader lands on a random page, one of four, so `0.15 / 4 = 0.0375`. (Power iteration printed 0.037 because the rounding of the stored float falls just below `0.0375`.)
6. Matrix multiplication is not commutative: each matrix changes the point the next one sees. A stretch along the x-axis acts on a different direction after a rotation than before it.

</details>

### Probability in Practice

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math
import random
import numpy as np
from collections import Counter

prevalence, sensitivity, false_positive = 0.01, 0.99, 0.05
p_positive = sensitivity * prevalence + false_positive * (1 - prevalence)     # all the ways to test positive
posterior = sensitivity * prevalence / p_positive
# 0.0594 0.1667
rng = np.random.default_rng(0)
sick = rng.random(1_000_000) < prevalence
positive = np.where(sick, rng.random(1_000_000) < sensitivity, rng.random(1_000_000) < false_positive)
# 0.167 59176

rng = random.Random(1)
trials = 100_000
count_a = count_b = count_c = count_both = count_ac = 0
for _ in range(trials):
    d1, d2 = rng.randint(1, 6), rng.randint(1, 6)
    a, b, c = d1 == 6, d2 % 2 == 0, d1 + d2 >= 10
    count_a += a; count_b += b; count_c += c; count_both += a and b; count_ac += a and c
# 0.166 0.501 0.083 0.083
# 0.167 0.082 0.028

train = [("win money now", "spam"), ("free money offer", "spam"), ("win a free prize", "spam"),
         ("meeting at noon", "ham"), ("lunch tomorrow at noon", "ham"), ("project meeting notes", "ham"), ("free tomorrow for lunch", "ham")]
word_counts = {"spam": Counter(), "ham": Counter()}
class_counts = Counter()
for text, label in train:
    class_counts[label] += 1
    word_counts[label].update(text.split())
vocab = {w for c in word_counts.values() for w in c}

def classify(text):
    scores = {}
    for label in word_counts:
        total = sum(word_counts[label].values())
        logp = math.log(class_counts[label] / sum(class_counts.values()))          # the prior
        for w in text.split():
            logp += math.log((word_counts[label][w] + 1) / (total + len(vocab)))   # smoothed P(word | class)
        scores[label] = logp
    best = max(scores.values())
    exp = {k: math.exp(v - best) for k, v in scores.items()}                       # back from logs to probabilities
    z = sum(exp.values())
    return {k: round(v / z, 3) for k, v in exp.items()}

# {'spam': 0.82, 'ham': 0.18}
# {'spam': 0.042, 'ham': 0.958}
# {'spam': 0.335, 'ham': 0.665}

def binomial(n, k, p):
    return math.comb(n, k) * p ** k * (1 - p) ** (n - k)

# [0.001, 0.01, 0.044, 0.117, 0.205, 0.246, 0.205, 0.117, 0.044, 0.01, 0.001]
mean = sum(k * binomial(10, k, 0.3) for k in range(11))
variance = sum((k - mean) ** 2 * binomial(10, k, 0.3) for k in range(11))
# 3.0 2.1 3.0 2.1

rng = random.Random(2)
def trials_until_success(p):
    n = 1
    while rng.random() >= p:
        n += 1
    return n

runs = [trials_until_success(0.2) for _ in range(100_000)]
# 5.01 5.0

def poisson(lam, k):
    return math.exp(-lam) * lam ** k / math.factorial(k)

# [0.05, 0.149, 0.224, 0.224, 0.168, 0.101, 0.05, 0.022] 1.0

samples = np.random.default_rng(3).normal(100, 15, 100_000)             # e.g. IQ-style scores: mean 100, sd 15
within = [float(((samples > 100 - k * 15) & (samples < 100 + k * 15)).mean()) for k in (1, 2, 3)]
# [0.681, 0.955, 0.997]

rng = np.random.default_rng(4)
sigma = math.sqrt(35 / 12)
for n in (1, 10, 100, 1000):
    means = rng.integers(1, 7, size=(20_000, n)).mean(axis=1)
    print(n, round(float(means.mean()), 3), round(float(means.std()), 3), round(sigma / math.sqrt(n), 3))
# 1 3.498 1.713 1.708
# 10 3.502 0.537 0.54
# 100 3.502 0.17 0.171
# 1000 3.5 0.054 0.054

P = np.array([[0.9, 0.1], [0.5, 0.5]])                                  # rows: sunny, rainy
dist = np.array([0.0, 1.0])                                             # today it is rainy
for day in range(1, 6):
    dist = dist @ P
    print(day, dist.round(3).tolist())
# 1 [0.5, 0.5]
# 2 [0.7, 0.3]
# 3 [0.78, 0.22]
# 4 [0.812, 0.188]
# 5 [0.825, 0.175]
stationary = np.array([0.5, 0.5])
for _ in range(100):
    stationary = stationary @ P
# [0.8333, 0.1667] [0.8333, 0.1667]

for n in (100, 10_000, 1_000_000):
    pts = np.random.default_rng(5).random((n, 2))
    est = 4 * float(((pts ** 2).sum(axis=1) < 1).mean())
    print(n, round(est, 4), round(abs(est - math.pi), 5))
# 100 3.2 0.05841
# 10000 3.1452 0.00361
# 1000000 3.1416 4e-05
```

</details>

1. In the medical test, what happens to the posterior probability of being sick if the false-positive rate falls to 1 percent? What does this tell you about improving detectors for rare events?
2. What is the probability of at least one six in 4 rolls of a die? Compute it by formula.
3. What is the probability of exactly 3 heads in 10 fair coin flips?
4. A task succeeds with probability 0.25 on each attempt. How many attempts does it need on average?
5. By what factor must you increase the number of samples to halve the standard error?
6. In the weather chain, starting from a rainy day, what is the probability of a sunny day two days later?

<details>
<summary>Solutions</summary>

1. ```python
   fp = 0.01
   p_pos = sensitivity * prevalence + fp * (1 - prevalence)
   print(round(sensitivity * prevalence / p_pos, 2))
   # 0.5
   ```
   Cutting the false-positive rate from 5 percent to 1 percent raises the chance that a positive is real from 17 percent to 50 percent. For rare events the **false-positive rate** (not the detection rate) dominates the usefulness of the alarm.
2. ```python
   print(round(1 - (5 / 6) ** 4, 4))
   # 0.5177
   ```
   It is easier to compute the opposite (no six in four rolls, `(5/6)^4`) and subtract it from 1.
3. ```python
   print(round(binomial(10, 3, 0.5), 3))
   # 0.117
   ```
   It is the fourth entry of the table printed in section 4: `C(10,3) / 2^10 = 120 / 1024`.
4. The geometric distribution gives `1 / p = 1 / 0.25 = 4` attempts on average.
5. Four times as many, because the standard error is `σ / √n`: quadrupling `n` halves it.
6. ```python
   print(round(float(np.linalg.matrix_power(P, 2)[1][0]), 3))
   # 0.7
   ```
   There are two paths from rainy to sunny in two days: rainy to sunny (0.5) then sunny to sunny (0.9), or rainy to rainy (0.5) then rainy to sunny (0.5). Total `0.5 * 0.9 + 0.5 * 0.5 = 0.7`, the same value as day 2 in the table.

</details>

### Statistics for Programmers

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math
import numpy as np

rng = np.random.default_rng(0)
latency = rng.lognormal(mean=4.0, sigma=0.6, size=10_000)             # response times in ms: skewed, long right tail
# 65.5 54.3 42.1
# [54.3, 117.9, 146.0, 218.5]
with_outlier = np.append(latency[:99], 100_000)                       # one stuck request in a hundred
# 68.0 1067.3 57.8 58.0

sample = rng.normal(50, 10, 40)                                       # 40 measurements; true mean is 50
mean = sample.mean()
se = sample.std(ddof=1) / math.sqrt(len(sample))                      # ddof=1: the sample (not population) standard deviation
# 49.24 1.62 (46.07, 52.4)
boot = [rng.choice(sample, len(sample)).mean() for _ in range(5000)]
# (46.14, 52.39)
covered = 0
for _ in range(2000):
    s = rng.normal(50, 10, 40)
    m, e = s.mean(), s.std(ddof=1) / math.sqrt(40)
    covered += (m - 1.96 * e) <= 50 <= (m + 1.96 * e)
# 0.94

def two_proportion_p(success_a, n_a, success_b, n_b):
    pa, pb = success_a / n_a, success_b / n_b
    pooled = (success_a + success_b) / (n_a + n_b)
    se = math.sqrt(pooled * (1 - pooled) * (1 / n_a + 1 / n_b))
    z = (pb - pa) / se                                                # how many standard errors apart are they?
    return z, 2 * (1 - 0.5 * (1 + math.erf(abs(z) / math.sqrt(2))))   # two-sided p-value from the normal curve

# [1.9283, 0.0538]
# [0.7441, 0.4568]

rng2 = np.random.default_rng(1)
outcomes = np.array([1] * 440 + [0] * 19_560)                         # 440 conversions among 20,000 visitors
perm_diffs = []
for _ in range(5000):
    rng2.shuffle(outcomes)
    perm_diffs.append(outcomes[:10_000].mean() - outcomes[10_000:].mean())
observed = 240 / 10_000 - 200 / 10_000
# 0.0548

p0, delta = 0.02, 0.004
# 19600
false_positives = 0
for _ in range(200):                                                  # 200 "A/A tests": both groups identical
    a = rng2.random(5000) < 0.02
    b = rng2.random(5000) < 0.02
    z, p = two_proportion_p(int(a.sum()), 5000, int(b.sum()), 5000)
    false_positives += p < 0.05
# 8 0.04
# 0.642

def pearson(x, y):
    xm, ym = x - x.mean(), y - y.mean()
    return float((xm * ym).sum() / math.sqrt((xm ** 2).sum() * (ym ** 2).sum()))

rng3 = np.random.default_rng(2)
temperature = rng3.normal(20, 8, 365)
ice_cream = 5 * temperature + rng3.normal(0, 20, 365)                 # sales rise with heat
swimming_deaths = 0.1 * temperature + rng3.normal(0, 1, 365)          # more swimming in heat, more accidents
# 0.56
resid_x = ice_cream - np.polyval(np.polyfit(temperature, ice_cream, 1), temperature)
resid_y = swimming_deaths - np.polyval(np.polyfit(temperature, swimming_deaths, 1), temperature)
# -0.06
# 0.96 0.0

a_small, a_large = (81, 87), (192, 263)
b_small, b_large = (234, 270), (55, 80)
# 0.93 0.87 0.73 0.69
# 0.78 0.83
```

</details>

1. In the latency sample, what fraction of requests exceed 100 ms, and what fraction exceed 200 ms?
2. A confidence interval for a mean is `mean ± 1.96 * s / √n`. With `s = 10`, how wide (half-width) is it for `n = 40`, and for `n = 160`?
3. How many visitors per group do you need to detect a lift from 5 percent to 5.5 percent conversion (rule of thumb)?
4. Why does checking an A/B test every day and stopping at the first `p < 0.05` produce too many false wins?
5. In the kidney-stone data, which treatment is better, and why does the overall comparison point the other way?
6. Why is `r = 0` between `x` and `x²` on a symmetric range not evidence that they are unrelated?

<details>
<summary>Solutions</summary>

1. ```python
   print(round(float((latency > 100).mean()), 3), round(float((latency > 200).mean()), 3))
   # 0.159 0.015
   ```
   About 16 percent of requests are slower than 100 ms and 1.5 percent are slower than 200 ms. If your promise is "99 percent under 200 ms", this service just misses it.
2. ```python
   print(round(1.96 * 10 / math.sqrt(40), 2), round(1.96 * 10 / math.sqrt(160), 2))
   # 3.1 1.55
   ```
   Four times the data halves the width of the interval.
3. ```python
   print(round(16 * 0.05 * 0.95 / 0.005 ** 2))
   # 30400
   ```
   About 30,400 per group, and small effects on small rates need large tests.
4. Each look at the data is another chance for noise to cross the threshold. With five independent looks at the 5 percent level, the chance that at least one shows "significance" by luck is about `1 - 0.95^5 = 22.6 percent`, not 5 percent. Fix the sample size beforehand or use a sequential method designed for repeated looks.
5. Treatment A is better within both groups (93 against 87 percent for small stones, 73 against 69 percent for large ones). Overall B looks better only because it was given mostly to the easy small-stone cases and A mostly to the harder large-stone cases. The comparison must be made within comparable groups.
6. Pearson's `r` measures only **linear** association. On a symmetric range the relationship `y = x²` is a perfect U-shape that a straight line cannot follow, so `r` is 0 even though `y` is exactly determined by `x`. Always plot the data.

</details>

### Calculus for Programmers

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math

def derivative(f, x, h=1e-5):
    return (f(x + h) - f(x - h)) / (2 * h)

# 6.0 1.0 2.718282
errors = [(h, abs(derivative(math.sin, 1.0, h) - math.cos(1.0))) for h in (1e-1, 1e-3, 1e-5, 1e-8, 1e-12)]
# [(0.1, '9.0e-04'), (0.001, '9.0e-08'), (1e-05, '1.1e-11'), (1e-08, '3.0e-09'), (1e-12, '1.2e-05')]

f = lambda x: math.sin(x ** 2)
analytic = lambda x: 2 * x * math.cos(x ** 2)
# -1.884521 -1.884521

def grad(x, y):
    return 2 * (x - 3), 4 * (y + 1)

x, y = 0.0, 0.0
for step in range(1, 61):
    gx, gy = grad(x, y)
    x, y = x - 0.1 * gx, y - 0.1 * gy
    if step in (1, 2, 5, 20, 60):
        print(step, round(x, 4), round(y, 4))
# 1 0.6 -0.4
# 2 1.08 -0.64
# 5 2.017 -0.9222
# 20 2.9654 -1.0
# 60 3.0 -1.0

for lr in (0.1, 0.45, 0.55):
    x, y = 0.0, 0.0
    for _ in range(30):
        gx, gy = grad(x, y)
        x, y = x - lr * gx, y - lr * gy
    print(lr, round(x, 3), round(y, 3))
# 0.1 2.996 -1.0
# 0.45 3.0 -0.999
# 0.55 3.0 236.376

g = lambda x: x ** 4 - 3 * x ** 2 + x                                   # two valleys: a deep one and a shallow one
dg = lambda x: 4 * x ** 3 - 6 * x + 1
for start in (-2.0, 0.0, 2.0):
    x = start
    for _ in range(2000):
        x -= 0.01 * dg(x)
    print(start, round(x, 3), round(g(x), 3))
# -2.0 -1.301 -3.514
# 0.0 -1.301 -3.514
# 2.0 1.131 -1.07

x = 1.0
values = []
for _ in range(5):
    x = x - (x * x - 2) / (2 * x)                                       # f(x) = x^2 - 2, f'(x) = 2x
    values.append(x)
# [1.5, 1.4166666667, 1.4142156863, 1.4142135624, 1.4142135624] 1.4142135623730951
# ['8.6e-02', '2.5e-03', '2.1e-06', '1.6e-12', '0.0e+00']

def riemann(f, a, b, n):
    h = (b - a) / n
    return sum(f(a + (i + 0.5) * h) for i in range(n)) * h              # sum of rectangle areas (midpoint rule)

# [0.328125, 0.333008, 0.333313, 0.333333] 0.333333
n = 1000
# 499500 500000 500000

class Dual:
    def __init__(self, value, deriv=0.0):
        self.value, self.deriv = value, deriv

    def __add__(self, other):
        other = other if isinstance(other, Dual) else Dual(other)
        return Dual(self.value + other.value, self.deriv + other.deriv)
    __radd__ = __add__

    def __mul__(self, other):
        other = other if isinstance(other, Dual) else Dual(other)
        return Dual(self.value * other.value, self.value * other.deriv + self.deriv * other.value)   # the product rule
    __rmul__ = __mul__

def forward_derivative(f, x):
    result = f(Dual(x, 1.0))                                            # seed: d(x)/dx = 1
    return result.value, result.deriv

# (12.0, 14.0)
# (69.0, 29.0)
```

</details>

1. Compute the derivative of `x³` at `x = 2` numerically and compare it with the rule `3x²`.
2. In the bowl example, what happens with `lr = 0.5`? Explain using the factor `1 - 4 * lr`.
3. Use Newton's method to find the cube root of 10 (solve `x³ - 10 = 0`).
4. Approximate `∫ sin x dx` from 0 to π (the exact value is 2) with 100 rectangles.
5. Use `forward_derivative` to differentiate `x⁴` at 3. Compare with `4x³`.
6. Why can gradient descent end at different answers from different starting points?

<details>
<summary>Solutions</summary>

1. ```python
   print(round(derivative(lambda x: x ** 3, 2), 4))
   # 12.0
   ```
   The rule gives `3 * 2² = 12`.
2. ```python
   y = 0.0
   for _ in range(10):
       y = y - 0.5 * 4 * (y + 1)
   print(y)
   # 0.0
   ```
   The factor is `1 - 4 * 0.5 = -1`: each step flips the distance to the bottom without shrinking it, so `y` oscillates between 0 and -2 forever and never converges (the threshold for stability is `lr < 0.5`).
3. ```python
   x = 2.0
   for _ in range(6):
       x = x - (x ** 3 - 10) / (3 * x * x)
   print(round(x, 8), round(10 ** (1 / 3), 8))
   # 2.15443469 2.15443469
   ```
4. ```python
   print(round(riemann(math.sin, 0, math.pi, 100), 5))
   # 2.00008
   ```
   The midpoint rule is within 0.0001 of 2 with only 100 rectangles.
5. ```python
   print(forward_derivative(lambda x: x * x * x * x, 3.0))
   # (81.0, 108.0)
   ```
   `3⁴ = 81` and `4 * 3³ = 108`.
6. Gradient descent only moves downhill from where it is, so it ends in the valley nearest its starting point; with several valleys (local minima) different starts reach different ones, as the `-2.0` and `2.0` starts did in section 3.

</details>

### Graph Theory Basics

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import itertools
import random
from collections import deque
import numpy as np

def adjacency(n, edges):
    adj = {i: set() for i in range(n)}
    for a, b in edges:
        adj[a].add(b)
        adj[b].add(a)
    return adj

def components(adj):
    seen, count = set(), 0
    for start in adj:
        if start in seen:
            continue
        count += 1                                                    # found a new component: explore all of it
        queue = deque([start])
        seen.add(start)
        while queue:
            v = queue.popleft()
            for w in adj[v]:
                if w not in seen:
                    seen.add(w)
                    queue.append(w)
    return count

rng = random.Random(3)
n = 8
edges = [(a, b) for a, b in itertools.combinations(range(n), 2) if rng.random() < 0.4]
adj = adjacency(n, edges)
degrees = [len(adj[v]) for v in range(n)]
# 10 [4, 3, 1, 3, 2, 2, 2, 3] 20 20

def is_tree(n, edges):
    return len(edges) == n - 1 and components(adjacency(n, edges)) == 1

# True False False

A = np.zeros((n, n), dtype=int)
for a, b in edges:
    A[a, b] = A[b, a] = 1
A3 = np.linalg.matrix_power(A, 3)
triangles_matrix = int(np.trace(A3)) // 6
triangles_brute = sum(1 for a, b, c in itertools.combinations(range(n), 3) if b in adj[a] and c in adj[a] and c in adj[b])
# 2 2 1

def two_colour(n, edges):
    adj = adjacency(n, edges)
    colour = {}
    for start in range(n):
        if start in colour:
            continue
        colour[start] = 0
        queue = deque([start])
        while queue:
            v = queue.popleft()
            for w in adj[v]:
                if w not in colour:
                    colour[w] = 1 - colour[v]
                    queue.append(w)
                elif colour[w] == colour[v]:                          # two neighbours with the same colour: an odd cycle
                    return None
    return colour

# {0: 0, 1: 1, 3: 1, 2: 0} None

def has_euler_path(n, edges):
    adj = adjacency(n, edges)
    non_isolated = [v for v in adj if adj[v]]
    connected = components({v: adj[v] for v in non_isolated}) == 1
    odd = sum(1 for v in adj if len(adj[v]) % 2)
    return connected and odd in (0, 2)

konigsberg_degrees = [3, 3, 3, 5]
# 4 True False

def greedy_colour(adj, order):
    colour = {}
    for v in order:
        used = {colour[w] for w in adj[v] if w in colour}
        colour[v] = next(c for c in itertools.count() if c not in used)       # the smallest colour not used by a neighbour
    return colour

crown = [(i, 3 + j) for i in range(3) for j in range(3) if i != j]            # 3+3 vertices, bipartite
adjc = adjacency(6, crown)
# 3 2 True
order_by_degree = sorted(adj, key=lambda v: -len(adj[v]))                     # colour the busiest vertices first
# 3 5

k5 = list(itertools.combinations(range(5), 2))
# 10 9
```

</details>

1. Can 7 people each shake hands with exactly 3 others? Use the handshake lemma.
2. How many edges does the complete graph `K_10` have?
3. The graph with edges `(0,1), (1,2), (2,3), (3,4), (1,4)` has 5 vertices and 5 edges. Is it a tree?
4. In the path graph `0-1-2-3`, how many walks of length 3 go from vertex 0 to vertex 3, and how many of length 2?
5. Could someone walk over every bridge of Königsberg exactly once? Why or why not?
6. You must schedule classes into time slots so that classes sharing a student never overlap. How do you model it, and what does the answer represent?

<details>
<summary>Solutions</summary>

1. ```python
   print(7 * 3, (7 * 3) % 2)
   # 21 1
   ```
   Seven people with degree 3 would give a degree sum of 21, which is odd, but the sum must equal twice the number of handshakes, which is even. Impossible.
2. ```python
   print(10 * 9 // 2, len(list(itertools.combinations(range(10), 2))))
   # 45 45
   ```
   Each of the 10 vertices connects to 9 others, and each edge is counted twice: `10 * 9 / 2`.
3. ```python
   print(is_tree(5, [(0, 1), (1, 2), (2, 3), (3, 4), (1, 4)]))
   # False
   ```
   A tree on 5 vertices has exactly 4 edges. This graph has 5, so it contains a cycle (`1-2-3-4-1`).
4. ```python
   P = np.zeros((4, 4), dtype=int)
   for a, b in [(0, 1), (1, 2), (2, 3)]:
       P[a, b] = P[b, a] = 1
   print(int(np.linalg.matrix_power(P, 3)[0, 3]), int(np.linalg.matrix_power(P, 2)[0, 3]))
   # 1 0
   ```
   There is exactly one walk of length 3 (`0-1-2-3`) and none of length 2 (the vertices are three steps apart).
5. No. Königsberg has four land masses, all with an odd number of bridges (3, 3, 3 and 5). A walk over every edge once needs 0 or 2 odd-degree vertices; here there are 4.
6. Make each class a vertex and join two classes when they share a student. A proper colouring assigns slots (colours) with no clash; the chromatic number is the minimum number of slots, which is NP-hard to find exactly, so use greedy or a solver for a good answer.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Exponents, Logarithms and Growth](exponents-and-logarithms.md) · [Logic, Sets and Proofs](logic-sets-proofs.md) · [Counting and Probability](counting-and-probability.md) · [Sequences, Sums and Recurrences](sums-and-recurrences.md) · [Linear Algebra for Programmers](linear-algebra.md) · [Probability in Practice](probability-distributions-and-bayes.md) · [Statistics for Programmers](statistics-for-programmers.md) · [Calculus for Programmers](calculus-and-gradients.md) · [Graph Theory Basics](graph-theory-basics.md)
