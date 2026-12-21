# Statistics for Programmers: Summaries, Uncertainty, A/B Tests and Correlation

**Prerequisites:** [Probability in practice](probability-distributions-and-bayes.md) (distributions, the central limit theorem) and [NumPy basics](../../08-modern-python/data-with-numpy-pandas/01-numpy-and-pandas-essentials.md).

## 1. In plain words

Probability starts from a known model and asks what data it will produce. **Statistics runs the other way:** it starts from data and asks what we can conclude, and **how sure we are**. Every engineer needs it: reading a latency dashboard, deciding whether a new feature really improved conversion, interpreting a benchmark, judging a machine-learning model, noticing that a "trend" is just noise. The central habit of statistics is to attach a **range of uncertainty** to every number.

## 2. Summaries: mean, median, spread and percentiles

A data set is summarised by its centre (**mean**, **median**), its spread (**standard deviation**), and its tail (**percentiles**). The mean is the sum divided by the count; the median is the middle value; the **p95** is the value that 95 percent of observations fall below. Real-world measurements such as response times, file sizes and incomes are **skewed**: most values are small and a few are huge. Then the mean is misleading.

```python
import math
import numpy as np

rng = np.random.default_rng(0)
latency = rng.lognormal(mean=4.0, sigma=0.6, size=10_000)             # response times in ms: skewed, long right tail
print(round(float(latency.mean()), 1), round(float(np.median(latency)), 1), round(float(latency.std()), 1))
# 65.5 54.3 42.1
print([round(float(np.percentile(latency, q)), 1) for q in (50, 90, 95, 99)])
# [54.3, 117.9, 146.0, 218.5]
with_outlier = np.append(latency[:99], 100_000)                       # one stuck request in a hundred
print(round(float(latency[:99].mean()), 1), round(float(with_outlier.mean()), 1), round(float(np.median(latency[:99])), 1), round(float(np.median(with_outlier)), 1))
# 68.0 1067.3 57.8 58.0
```

The mean (65.5 ms) is higher than the median (54.3 ms) because of the long tail, and the standard deviation (42.1) is large. A typical user sees about 54 ms, but one in twenty waits more than 146 ms and one in a hundred more than 218 ms: **report percentiles for latency**, because the slowest requests are the ones that annoy users and break timeouts (see [SLOs](../../11-distributed-systems/observability/01-observability-logs-metrics-traces-slos.md)). The last line shows **robustness**: one stuck request moves the mean from 68 to 1,067 ms, while the median barely changes (57.8 to 58.0).

| Statistic | Strengths | Weakness |
|-----------|-----------|----------|
| Mean | uses all the data; adds up (total = mean x count) | dragged by outliers and skew |
| Median | robust to outliers | ignores the size of extremes |
| Standard deviation | measures typical distance from the mean | assumes a roughly symmetric shape |
| Percentiles (p95, p99) | describe the tail users feel | need plenty of data; cannot be averaged across servers |

## 3. How uncertain is a number? Standard error and confidence intervals

You measured 40 values and got an average of 49.24. The true average of the whole population is probably near, but not exactly, that. The **standard error** (`s / √n`) says how much a sample mean typically wobbles; a **95 percent confidence interval** is roughly `mean ± 1.96 standard errors`. Its meaning: if you repeated the whole experiment many times, about 95 percent of the intervals built this way would contain the true value.

The **bootstrap** gives the same answer without a formula: resample your own data (with replacement) thousands of times and look at how the mean varies. It works for medians, percentiles and other statistics with no easy formula.

```python
sample = rng.normal(50, 10, 40)                                       # 40 measurements; true mean is 50
mean = sample.mean()
se = sample.std(ddof=1) / math.sqrt(len(sample))                      # ddof=1: the sample (not population) standard deviation
print(round(float(mean), 2), round(float(se), 2), (round(float(mean - 1.96 * se), 2), round(float(mean + 1.96 * se), 2)))
# 49.24 1.62 (46.07, 52.4)
boot = [rng.choice(sample, len(sample)).mean() for _ in range(5000)]
print((round(float(np.percentile(boot, 2.5)), 2), round(float(np.percentile(boot, 97.5)), 2)))
# (46.14, 52.39)
covered = 0
for _ in range(2000):
    s = rng.normal(50, 10, 40)
    m, e = s.mean(), s.std(ddof=1) / math.sqrt(40)
    covered += (m - 1.96 * e) <= 50 <= (m + 1.96 * e)
print(covered / 2000)
# 0.94
```

The formula gives `(46.07, 52.40)` and the bootstrap gives almost the same `(46.14, 52.39)`: we are 95 percent confident the true mean lies between roughly 46 and 52. The last check repeats the experiment 2,000 times: the interval contained the true value 94 percent of the time, close to the promised 95 (slightly lower because with only 40 points the exact method uses a slightly wider multiplier than 1.96). Four times the data would halve the width, as `1 / √n` predicts.

## 4. Comparing two versions: the A/B test

You ship a new checkout page to half the visitors. Version A converts 200 of 10,000 visitors (2.0 percent) and version B converts 240 of 10,000 (2.4 percent). Is B better, or did chance favour it? The logic of a **hypothesis test**:

1. Assume the **null hypothesis**: there is no real difference.
2. Compute how surprising your result would be under it. The **p-value** is the probability of a difference at least this large if the null hypothesis were true.
3. If the p-value is below a chosen threshold (conventionally 0.05), call the result **statistically significant**.

```python
def two_proportion_p(success_a, n_a, success_b, n_b):
    pa, pb = success_a / n_a, success_b / n_b
    pooled = (success_a + success_b) / (n_a + n_b)
    se = math.sqrt(pooled * (1 - pooled) * (1 / n_a + 1 / n_b))
    z = (pb - pa) / se                                                # how many standard errors apart are they?
    return z, 2 * (1 - 0.5 * (1 + math.erf(abs(z) / math.sqrt(2))))   # two-sided p-value from the normal curve

print([round(v, 4) for v in two_proportion_p(200, 10_000, 240, 10_000)])
# [1.9283, 0.0538]
print([round(v, 4) for v in two_proportion_p(200, 10_000, 215, 10_000)])
# [0.7441, 0.4568]
```

The 2.0 versus 2.4 percent difference has `z = 1.93` and `p = 0.054`: **just above 0.05**, so not significant by the usual rule, even though the difference looks substantial. The second pair (2.0 versus 2.15 percent) has `p = 0.46`, indistinguishable from noise. Statistics gives us a second, formula-free check, a **permutation test**: pool all results, shuffle which ones count as A and B many times, and see how often chance alone produces a gap as large as the observed one.

```python
rng2 = np.random.default_rng(1)
outcomes = np.array([1] * 440 + [0] * 19_560)                         # 440 conversions among 20,000 visitors
perm_diffs = []
for _ in range(5000):
    rng2.shuffle(outcomes)
    perm_diffs.append(outcomes[:10_000].mean() - outcomes[10_000:].mean())
observed = 240 / 10_000 - 200 / 10_000
print(round(float((np.abs(perm_diffs) >= observed).mean()), 4))
# 0.0548
```

In 5.48 percent of random shuffles the gap was at least as large as the one observed: the same conclusion (p about 0.055) without any formula.

**What "significant" does not mean.** A p-value is not the probability that B is better, and "not significant" does not prove there is no effect: it may mean the test was too small. Three practical rules:

- **Choose the sample size first.** A rough rule: to detect a change of size `δ` from a rate `p`, you need about `16 * p * (1 - p) / δ²` visitors per group.
- **Do not peek and stop early.** Checking the p-value every day and stopping when it dips below 0.05 inflates false positives, because you give chance many chances to look impressive.
- **Beware of many comparisons.** Testing 20 independent metrics at the 5 percent level will on average flag one by luck.

```python
p0, delta = 0.02, 0.004
print(round(16 * p0 * (1 - p0) / delta ** 2))
# 19600
false_positives = 0
for _ in range(200):                                                  # 200 "A/A tests": both groups identical
    a = rng2.random(5000) < 0.02
    b = rng2.random(5000) < 0.02
    z, p = two_proportion_p(int(a.sum()), 5000, int(b.sum()), 5000)
    false_positives += p < 0.05
print(false_positives, round(false_positives / 200, 3))
# 8 0.04
print(round(1 - 0.95 ** 20, 3))
# 0.642
```

Detecting a lift from 2.0 to 2.4 percent reliably needs about **19,600 visitors per group**, twice what we had, which explains the borderline result. The A/A simulation shows the test is honest: when nothing differs, about 4 percent of tests (the target is 5) are falsely "significant". And with 20 independent comparisons there is a 64 percent chance that at least one is falsely flagged.

## 5. Correlation is not causation

The **correlation coefficient** `r` (Pearson) runs from -1 to 1 and measures how well two variables fit a **straight line**. Two warnings: it only sees linear relationships, and a strong correlation can come from a hidden third variable (a **confounder**).

```python
def pearson(x, y):
    xm, ym = x - x.mean(), y - y.mean()
    return float((xm * ym).sum() / math.sqrt((xm ** 2).sum() * (ym ** 2).sum()))

rng3 = np.random.default_rng(2)
temperature = rng3.normal(20, 8, 365)
ice_cream = 5 * temperature + rng3.normal(0, 20, 365)                 # sales rise with heat
swimming_deaths = 0.1 * temperature + rng3.normal(0, 1, 365)          # more swimming in heat, more accidents
print(round(pearson(ice_cream, swimming_deaths), 2))
# 0.56
resid_x = ice_cream - np.polyval(np.polyfit(temperature, ice_cream, 1), temperature)
resid_y = swimming_deaths - np.polyval(np.polyfit(temperature, swimming_deaths, 1), temperature)
print(round(pearson(resid_x, resid_y), 2))
# -0.06
print(round(pearson(np.arange(10.0), np.arange(10.0) ** 2), 2), round(pearson(np.arange(-5.0, 6.0), np.arange(-5.0, 6.0) ** 2), 2))
# 0.96 0.0
```

Ice-cream sales and drowning deaths correlate at 0.56, yet ice cream does not cause drowning: **temperature** drives both. Once we remove the part of each explained by temperature (the residuals) the correlation vanishes (-0.06). The last line shows the linear limit: `y = x²` on `0..9` correlates 0.96, but on the symmetric range `-5..5` it is exactly 0, though `y` is perfectly determined by `x`. To establish **causation** you need a randomised experiment (an A/B test assigns users by chance, so confounders are balanced) or careful causal reasoning.

**Simpson's paradox** is a striking confounding effect: a trend in every subgroup can reverse when the groups are combined. In a classic data set, treatment A succeeded in 81 of 87 small-stone cases and 192 of 263 large-stone cases; treatment B in 234 of 270 and 55 of 80:

```python
a_small, a_large = (81, 87), (192, 263)
b_small, b_large = (234, 270), (55, 80)
print(round(a_small[0] / a_small[1], 2), round(b_small[0] / b_small[1], 2), round(a_large[0] / a_large[1], 2), round(b_large[0] / b_large[1], 2))
# 0.93 0.87 0.73 0.69
print(round((a_small[0] + a_large[0]) / (a_small[1] + a_large[1]), 2), round((b_small[0] + b_large[0]) / (b_small[1] + b_large[1]), 2))
# 0.78 0.83
```

A wins in each subgroup (0.93 against 0.87 and 0.73 against 0.69), yet B wins overall (0.83 against 0.78), because B was mostly used on the easy small cases. The overall rate hides the difference in who received each treatment. The lesson for data work: always ask "are the groups comparable?" and break results down by the obvious confounders.

## 6. Statistics in an engineer's work

- **Performance and reliability:** report medians and percentiles with the number of runs; repeat benchmarks and compare distributions, not single runs; a [flaky test](../../08-modern-python/testing-in-depth/01-pytest-mocking-and-property-testing.md) is a statistical problem.
- **Experiments:** size A/B tests in advance, randomise properly and decide success metrics before looking.
- **Machine learning:** train/test splits and cross-validation are statistics; a model's accuracy on a small test set has a confidence interval too ([ML foundations](../../12-ai-ml/ml-foundations/01-machine-learning-from-scratch.md)).
- **Monitoring and alerting:** distinguishing a real shift from noise (anomaly detection) uses the same standard-error reasoning.

## 7. Common mistakes

- Reporting averages for skewed data (latency, size, income) instead of medians and percentiles.
- Averaging percentiles from different servers (a percentile cannot be averaged; merge the raw data or histograms).
- Quoting a number without its uncertainty or sample size; treating a tiny sample as fact.
- Reading a p-value as "the probability the hypothesis is true".
- Stopping an A/B test the moment it looks significant, or running many comparisons and reporting the winner.
- Treating "not significant" as "no effect" when the test was too small to see one.
- Inferring causation from correlation, or from a non-randomised comparison.
- Ignoring that groups differ (Simpson's paradox) and mixing populations.

## 8. Two real-world examples

**Example 1: The button colour that "won".** A team ran a test for three days, checked it every morning and stopped as soon as the green button showed `p = 0.04`. After launch the improvement vanished. Because they had looked six times, the real chance of seeing a "significant" result by luck was well above 5 percent. The next experiment fixed the sample size in advance (about 20,000 per group), looked once at the end, and found that the colour made no measurable difference, which saved them from a pointless redesign.

**Example 2: The faster database that was not.** An engineer benchmarked a new storage engine once and found it 8 percent faster. A colleague repeated each benchmark 30 times, plotted the distributions and reported medians with 95 percent bootstrap intervals: the intervals overlapped almost completely, and the difference came from a noisy neighbour on the first run's machine. The team adopted a rule: no performance claim without repeated measurements and an interval.

## 9. Practice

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

## 10. Check yourself

1. Why are percentiles better than the mean for latency?
2. What does the standard error measure?
3. What does a 95 percent confidence interval mean?
4. What is a p-value, and what is it not?
5. Why must you choose the sample size of an A/B test beforehand?
6. What is the multiple-comparisons problem?
7. Why does correlation not imply causation? Give an example.
8. What is Simpson's paradox?

<details>
<summary>Answers</summary>

1. Latency is skewed with a long tail: the mean is dragged by a few slow requests and hides what the slowest users experience, while percentiles (p95, p99) describe the tail directly.
2. How much a statistic such as the sample mean typically varies from sample to sample: `s / √n` for the mean.
3. If you repeated the experiment many times, about 95 percent of the intervals built this way would contain the true value.
4. The probability of seeing a result at least as extreme as the observed one if the null hypothesis (no effect) were true; it is not the probability that the hypothesis is true or that the effect is real.
5. So the test has enough power to detect the effect you care about, and to avoid stopping early when noise happens to look significant.
6. Testing many hypotheses at the 5 percent level will falsely flag about one in twenty by chance, so some "discoveries" are luck unless you correct for it.
7. A hidden third variable (a confounder) can drive both: temperature raises both ice-cream sales and drowning deaths, so the two correlate without either causing the other.
8. A trend that appears in every subgroup can reverse when the subgroups are combined, because the groups differ in size or composition.

</details>

[Back to Foundations](../README.md)
