# Probability in Practice: Bayes' Theorem, Distributions, Markov Chains and Monte Carlo

**Prerequisites:** [Counting and probability](counting-and-probability.md) (events, expected value), [Python fundamentals](../python-fundamentals/README.md) and [NumPy basics](../../08-modern-python/data-with-numpy-pandas/01-numpy-and-pandas-essentials.md). We build every result twice: once with a formula and once by **simulation**, so you can see that the formulas are just summaries of what happens in the long run.

## 1. In plain words

Software constantly makes decisions under uncertainty: is this email spam, will this server fail this week, how many requests per second should we plan for, is the new design really better or did we get lucky? **Probability** gives the rules for reasoning about chance; **statistics** (next lesson) uses data to work backwards. This lesson covers the tools programmers use most:

1. **Conditional probability and Bayes' theorem:** how evidence should change your belief.
2. **Distributions:** the standard shapes of chance (binomial, geometric, Poisson, normal).
3. **The law of large numbers and the central limit theorem:** why averages become reliable.
4. **Markov chains:** processes where the next step depends only on the current state (PageRank, text generation, queueing).
5. **Monte Carlo:** computing answers by random sampling.

## 2. Conditional probability and Bayes' theorem

`P(A | B)` ("the probability of A given B") is the probability of A once you know B happened. **Bayes' theorem** turns a probability you know into the one you want:

```
P(A | B) = P(B | A) * P(A) / P(B)
```

Take a medical test. One person in a hundred has a condition (the **prior**, 1 percent). The test catches 99 percent of sick people (`P(positive | sick) = 0.99`) and wrongly flags 5 percent of healthy people (`P(positive | healthy) = 0.05`). You test positive. How likely is it that you are sick? Most people guess "about 99 percent". Bayes gives the real answer:

```python
import math
import random
import numpy as np

prevalence, sensitivity, false_positive = 0.01, 0.99, 0.05
p_positive = sensitivity * prevalence + false_positive * (1 - prevalence)     # all the ways to test positive
posterior = sensitivity * prevalence / p_positive
print(round(p_positive, 4), round(posterior, 4))
# 0.0594 0.1667
rng = np.random.default_rng(0)
sick = rng.random(1_000_000) < prevalence
positive = np.where(sick, rng.random(1_000_000) < sensitivity, rng.random(1_000_000) < false_positive)
print(round(float(sick[positive].mean()), 3), int(positive.sum()))
# 0.167 59176
```

About **5.9 percent** of everyone tests positive, and only **16.7 percent** of those positives are really sick. The simulation of a million people agrees (0.167). Why so low? Healthy people are so numerous (99 percent) that even a 5 percent false-positive rate produces many more false alarms (about 49,500) than true detections (about 9,900). This **base-rate fallacy** matters for any rare-event detector: fraud alerts, intrusion detection, bug-finding tools. A "99 percent accurate" detector for a rare event is mostly wrong when it fires.

**Independence.** Two events are **independent** if knowing one tells you nothing about the other: `P(A and B) = P(A) * P(B)`. We can test it by simulation:

```python
rng = random.Random(1)
trials = 100_000
count_a = count_b = count_c = count_both = count_ac = 0
for _ in range(trials):
    d1, d2 = rng.randint(1, 6), rng.randint(1, 6)
    a, b, c = d1 == 6, d2 % 2 == 0, d1 + d2 >= 10
    count_a += a; count_b += b; count_c += c; count_both += a and b; count_ac += a and c
print(round(count_a / trials, 3), round(count_b / trials, 3), round(count_both / trials, 3), round(count_a / trials * count_b / trials, 3))
# 0.166 0.501 0.083 0.083
print(round(count_c / trials, 3), round(count_ac / trials, 3), round(count_a / trials * count_c / trials, 3))
# 0.167 0.082 0.028
```

"First die is 6" (A) and "second die is even" (B) are independent: `P(A and B)` (0.083) equals `P(A) * P(B)` (0.083). But A and "the sum is at least 10" (C) are **dependent**: `P(A and C)` is 0.082, nearly three times the product 0.028, because a 6 on the first die makes a high total much more likely. Mistaking dependent events for independent ones (multiplying probabilities that should not be multiplied) is a classic error in reliability estimates.

## 3. Bayes at work: a naive Bayes spam filter

A **naive Bayes classifier** uses Bayes' theorem with a simplifying ("naive") assumption that words occur independently given the class. For a message, compute `P(class) * P(word1 | class) * P(word2 | class) * ...` for each class and pick the biggest. Multiplying many small numbers underflows, so we add **logarithms** instead; **Laplace smoothing** (adding 1 to every count) stops a word never seen in a class from zeroing the product.

```python
from collections import Counter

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

print(classify("free money"))
# {'spam': 0.82, 'ham': 0.18}
print(classify("lunch meeting tomorrow"))
# {'spam': 0.042, 'ham': 0.958}
print(classify("free lunch"))
# {'spam': 0.335, 'ham': 0.665}
```

With seven training emails it already separates the obvious cases. "free lunch" is ambiguous (the word "free" appears in both classes) and the model says so with 33.5 versus 66.5 percent instead of pretending to be sure. The same arithmetic, scaled to millions of emails, powered the first successful spam filters, and is the ancestor of the probabilistic outputs of modern classifiers.

## 4. The distributions programmers meet

A **distribution** says how likely each outcome is. Four to know:

| Distribution | Models | Formula or shape | Mean |
|--------------|--------|------------------|------|
| **Binomial**(n, p) | number of successes in `n` independent tries, each with probability `p` | `C(n,k) p^k (1-p)^(n-k)` | `n p` |
| **Geometric**(p) | tries until the first success | `(1-p)^(k-1) p` | `1 / p` |
| **Poisson**(λ) | events per time window when they happen independently at a steady average rate `λ` | `e^-λ λ^k / k!` | `λ` |
| **Normal** (Gaussian) | sums and averages of many small effects; measurement noise | bell curve with mean `μ` and standard deviation `σ` | `μ` |

```python
def binomial(n, k, p):
    return math.comb(n, k) * p ** k * (1 - p) ** (n - k)

print([round(binomial(10, k, 0.5), 3) for k in range(11)])
# [0.001, 0.01, 0.044, 0.117, 0.205, 0.246, 0.205, 0.117, 0.044, 0.01, 0.001]
mean = sum(k * binomial(10, k, 0.3) for k in range(11))
variance = sum((k - mean) ** 2 * binomial(10, k, 0.3) for k in range(11))
print(round(mean, 3), round(variance, 3), 10 * 0.3, round(10 * 0.3 * 0.7, 3))
# 3.0 2.1 3.0 2.1
```

Ten fair coin flips give 5 heads with probability 0.246, and 0 or 10 heads with probability 0.001. For `p = 0.3`, the mean computed from the distribution (3.0) and the variance (2.1) match the formulas `n p` and `n p (1 - p)`.

The geometric distribution answers "how many retries?":

```python
rng = random.Random(2)
def trials_until_success(p):
    n = 1
    while rng.random() >= p:
        n += 1
    return n

runs = [trials_until_success(0.2) for _ in range(100_000)]
print(round(sum(runs) / len(runs), 2), 1 / 0.2)
# 5.01 5.0
```

If each attempt succeeds 20 percent of the time, you need 5 attempts on average: `1 / p`. (Retry loops, [backoff](../../11-distributed-systems/transactions/01-idempotency-retries-and-sagas.md) and "how long until a job gets through" all follow this shape.)

The Poisson distribution models arrivals. If a server gets 3 requests per second on average, the number in any one second is Poisson with `λ = 3`:

```python
def poisson(lam, k):
    return math.exp(-lam) * lam ** k / math.factorial(k)

print([round(poisson(3, k), 3) for k in range(8)], round(sum(poisson(3, k) for k in range(60)), 3))
# [0.05, 0.149, 0.224, 0.224, 0.168, 0.101, 0.05, 0.022] 1.0
```

Even at an average of 3 per second, a second with 0 requests happens 5 percent of the time and a second with 7 happens 2.2 percent of the time: **average load is not peak load**, which is why capacity is planned for peaks. The probabilities sum to 1 as they must.

The **normal distribution** follows the **68-95-99.7 rule**: about 68 percent of values lie within one standard deviation of the mean, 95 percent within two, 99.7 percent within three:

```python
samples = np.random.default_rng(3).normal(100, 15, 100_000)             # e.g. IQ-style scores: mean 100, sd 15
within = [float(((samples > 100 - k * 15) & (samples < 100 + k * 15)).mean()) for k in (1, 2, 3)]
print([round(w, 3) for w in within])
# [0.681, 0.955, 0.997]
```

## 5. The law of large numbers and the central limit theorem

The **law of large numbers** says the average of many independent samples gets closer to the true expected value. The **central limit theorem (CLT)** says more: the distribution of the **average** of `n` samples is close to normal, with a spread (the **standard error**) of `σ / √n`, almost whatever the original distribution looks like. A die has mean 3.5 and standard deviation √(35/12) ≈ 1.708:

```python
rng = np.random.default_rng(4)
sigma = math.sqrt(35 / 12)
for n in (1, 10, 100, 1000):
    means = rng.integers(1, 7, size=(20_000, n)).mean(axis=1)
    print(n, round(float(means.mean()), 3), round(float(means.std()), 3), round(sigma / math.sqrt(n), 3))
# 1 3.498 1.713 1.708
# 10 3.502 0.537 0.54
# 100 3.502 0.17 0.171
# 1000 3.5 0.054 0.054
```

Each row is 20,000 experiments that average `n` dice. The average of the averages stays at 3.5, while the spread of the averages (third number) matches the theory `σ / √n` (fourth number): ten times as many rolls shrinks the uncertainty only about **three** times (`√10`), and **four times** as many samples halves it. This `1 / √n` law is behind every poll, A/B test and benchmark: precision gets expensive fast.

## 6. Markov chains

A **Markov chain** is a process that hops between states where the probabilities of the next state depend **only on the current state**, not on how you got there. A weather model: after a sunny day, 90 percent sunny and 10 percent rainy; after a rainy day, 50 percent each. Write the probabilities as a matrix `P` (row = today, column = tomorrow) and the distribution for the following day is a vector-matrix product ([linear algebra](linear-algebra.md)).

```python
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
print(stationary.round(4).tolist(), (np.linalg.matrix_power(P, 50)[0]).round(4).tolist())
# [0.8333, 0.1667] [0.8333, 0.1667]
```

Starting from a rainy day the chain forgets its start and settles into the **stationary distribution**: 83.3 percent sunny, 16.7 percent rainy, found by repeated multiplication or by raising the matrix to a high power. PageRank is a Markov chain on the web; the bigram text generator in [How LLMs work](../../12-ai-ml/llms-and-retrieval/01-how-large-language-models-work.md) is one on words; queues, caches ("what fraction of requests hit?") and many network protocols are analysed the same way.

## 7. Monte Carlo: answers from random sampling

When a quantity is hard to compute exactly, **sample** it. To estimate π, throw random points into the unit square: the share that lands inside the quarter circle `x² + y² < 1` is π/4.

```python
for n in (100, 10_000, 1_000_000):
    pts = np.random.default_rng(5).random((n, 2))
    est = 4 * float(((pts ** 2).sum(axis=1) < 1).mean())
    print(n, round(est, 4), round(abs(est - math.pi), 5))
# 100 3.2 0.05841
# 10000 3.1452 0.00361
# 1000000 3.1416 4e-05
```

The error shrinks roughly like `1 / √n`: a hundred times more points, ten times smaller error. Monte Carlo is used when formulas are impossible: pricing financial options, risk analysis, simulating a system under load, rendering light in films, and the randomised algorithms in [number theory](../../03-algorithms/number-theory/README.md) (Miller-Rabin primality testing). Always use a fixed random seed when you need reproducible results.

## 8. Common mistakes

- **The base-rate fallacy:** ignoring how rare the event is. Always combine the test's accuracy with the prior (Bayes).
- Multiplying probabilities of **dependent** events as if they were independent.
- **The gambler's fallacy:** believing that after five heads a tail is "due". Independent trials have no memory.
- Planning capacity from the **average** instead of the tail (Poisson bursts, 95th and 99th percentiles).
- Forgetting that precision improves only as `1 / √n`: ten times the data gives about three times the precision.
- Treating a simulation result as exact without estimating its error, or without fixing the seed.
- Using the normal distribution for data that is heavily skewed (response times, incomes, file sizes); these have long tails.
- Forgetting smoothing in naive Bayes so one unseen word makes a whole class impossible.

## 9. Two real-world examples

**Example 1: The fraud alert that cried wolf.** A bank built a fraud detector that caught 98 percent of fraud and flagged 2 percent of honest transactions. Fraud was 0.1 percent of transactions, so of every 1,000 alerts only about 47 were real fraud and 953 were false alarms. Analysts drowned in noise and stopped trusting the system. The team worked through Bayes' theorem, raised the alert threshold (accepting lower recall), added a second-stage model to review the first stage's alerts, and reported **precision** to management instead of "accuracy".

**Example 2: The capacity plan that ignored bursts.** A team sized a service for an average of 3 requests per second per instance. Requests arrive at random (a Poisson process), so in some seconds 8 or 9 arrived and the queue grew. Using the Poisson distribution to size for the 99.9th percentile of arrivals, plus a queue and load shedding, kept latency steady. The average never mattered; the tail did.

## 10. Practice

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

## 11. Check yourself

1. What does `P(A | B)` mean?
2. State Bayes' theorem and say what the prior is.
3. Why is a positive result from a very accurate test often still probably a false alarm for a rare condition?
4. What do independent events satisfy?
5. What do the binomial, geometric and Poisson distributions model?
6. What does the central limit theorem say about averages?
7. What is the Markov property?
8. How does Monte Carlo estimation improve with more samples?

<details>
<summary>Answers</summary>

1. The probability of A given that B is known to have happened.
2. `P(A | B) = P(B | A) P(A) / P(B)`; the prior `P(A)` is your belief in A before seeing the evidence B.
3. Because the condition is rare, healthy people vastly outnumber sick ones, so even a small false-positive rate produces more false alarms than true detections (the base-rate fallacy).
4. `P(A and B) = P(A) * P(B)`: knowing one event tells you nothing about the other.
5. Binomial: the number of successes in `n` independent tries; geometric: the number of tries until the first success; Poisson: the number of events in a window when they arrive independently at a steady average rate.
6. The average of many independent samples is approximately normally distributed around the true mean, with standard error `σ / √n`, whatever the original distribution.
7. The next state depends only on the current state, not on the earlier history.
8. The error shrinks like `1 / √n`: a hundred times more samples gives roughly ten times less error.

</details>

[Back to Foundations](../README.md)
