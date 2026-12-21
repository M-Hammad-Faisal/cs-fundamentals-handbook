# Machine Learning Foundations: Exercises

These problems go with the [Machine Learning Foundations lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import numpy as np

rng = np.random.default_rng(0)
size = rng.uniform(40, 160, 60)                              # square metres
price = 1500 * size + 20_000 + rng.normal(0, 15_000, 60)     # the hidden rule plus noise
# [116.4  72.4  44.9] [188107. 111015. 113466.]

x = (size - size.mean()) / size.std()                        # feature with mean 0 and spread 1
y = price / 1000                                             # prices in thousands

w, b = 0.0, 0.0
lr = 0.1                                                     # learning rate
for step in range(200):
    pred = w * x + b
    error = pred - y
    loss = (error ** 2).mean()
    grad_w = 2 * (error * x).mean()
    grad_b = 2 * error.mean()
    w -= lr * grad_w
    b -= lr * grad_b
    if step in (0, 1, 5, 50, 199):
        print(step, round(loss, 1), round(w, 2), round(b, 2))
# 0 32714.1 10.62 34.45
# 1 21019.5 19.12 62.0
# 5 3717.1 39.19 127.08
# 50 229.0 53.11 172.23
# 199 229.0 53.11 172.23

A = np.column_stack([x, np.ones_like(x)])
w_star, b_star = np.linalg.lstsq(A, y, rcond=None)[0]        # the exact least-squares answer
# 53.11 172.23
# 1.49 22.1

for lr in (0.001, 0.1, 1.1):
    w = b = 0.0
    for _ in range(50):
        error = w * x + b - y
        w -= lr * 2 * (error * x).mean()
        b -= lr * 2 * error.mean()
    print(lr, round(((w * x + b - y) ** 2).mean()))
# 0.001 26820
# 0.1 229
# 1.1 2690346801666

rng = np.random.default_rng(1)
xs = np.sort(rng.uniform(-1, 1, 24))
ys = np.sin(3 * xs) + rng.normal(0, 0.25, 24)
train_x, test_x = xs[::2], xs[1::2]                          # alternate points: 12 to train, 12 to test
train_y, test_y = ys[::2], ys[1::2]
for degree in (1, 3, 5, 9):
    coef = np.polyfit(train_x, train_y, degree)
    train_error = ((np.polyval(coef, train_x) - train_y) ** 2).mean()
    test_error = ((np.polyval(coef, test_x) - test_y) ** 2).mean()
    print(degree, round(train_error, 3), round(test_error, 3))
# 1 0.083 0.174
# 3 0.033 0.056
# 5 0.023 0.069
# 9 0.019 58.967

rng = np.random.default_rng(2)
n = 200
hours = rng.uniform(0, 10, n)
passed = (rng.random(n) < 1 / (1 + np.exp(-(1.2 * hours - 6)))).astype(float)   # 1 = passed
X = (hours - hours.mean()) / hours.std()

def sigmoid(z):
    return 1 / (1 + np.exp(-z))

w = b = 0.0
for step in range(500):
    p = sigmoid(w * X + b)                                   # predicted probability of passing
    w -= 0.5 * ((p - passed) * X).mean()
    b -= 0.5 * (p - passed).mean()
p = sigmoid(w * X + b)
pred = p >= 0.5                                              # turn probabilities into yes/no at a threshold
# 4.73 0.0 0.905

tp = int((pred & (passed == 1)).sum()); fp = int((pred & (passed == 0)).sum())
fn = int((~pred & (passed == 1)).sum()); tn = int((~pred & (passed == 0)).sum())
# 93 10 9 88 0.903 0.912

labels = np.array([0] * 990 + [1] * 10)                      # 1 percent are fraud
always_zero = np.zeros(1000)                                 # a "model" that never flags anything
# 0.99 0.0

rng = np.random.default_rng(3)
pts = np.vstack([rng.normal([0, 0], 0.5, (30, 2)), rng.normal([4, 4], 0.5, (30, 2)), rng.normal([0, 4], 0.5, (30, 2))])
centers = pts[[0, 30, 60]].copy()                            # start from three of the points
for it in range(10):
    dist = ((pts[:, None, :] - centers[None, :, :]) ** 2).sum(axis=2)    # squared distance to every centre
    assign = dist.argmin(axis=1)
    centers = np.array([pts[assign == k].mean(axis=0) for k in range(3)])
# [[0.0, 0.0], [3.9, 4.0], [0.1, 4.0]] [30, 30, 30]
```

</details>

## Problems

### Machine Learning from Scratch

1. In the house-price training loop, how many steps does it take for the loss to drop below 240 with learning rate 0.1? (Write a loop that counts.)
2. Compute **R²** (the share of the variation in `y` that the model explains): `1 - sum(error²) / sum((y - mean(y))²)`, using the fitted line from the loop in section 3.
3. Explain why a model with a training error of zero is not necessarily good.
4. From the confusion matrix numbers in section 7 compute the **F1 score**, `2 * precision * recall / (precision + recall)`.
5. A teammate scales the whole data set with its mean and standard deviation, and then splits it into train and test. What is wrong, and why does it matter?
6. For the three-blob data, compute k-means for `k = 1` to 6 and the **inertia** (total squared distance from each point to its centre). Where is the "elbow"?

<details>
<summary>Solutions</summary>

1. ```python
   w = b = 0.0
   for step in range(1, 1000):
       error = w * x + b - y
       if (error ** 2).mean() < 240:
           print("steps", step)
           break
       w -= 0.1 * 2 * (error * x).mean()
       b -= 0.1 * 2 * error.mean()
   # steps 19
   ```
2. ```python
   w = b = 0.0
   for _ in range(200):
       error = w * x + b - y
       w -= 0.1 * 2 * (error * x).mean()
       b -= 0.1 * 2 * error.mean()
   pred = w * x + b
   print(round(1 - ((pred - y) ** 2).sum() / ((y - y.mean()) ** 2).sum(), 3))
   # 0.925
   ```
   The line explains about 92.5 percent of the variation in price; the rest is the noise we added.
3. It may have memorised the training examples, noise included (overfitting, as degree 9 showed). Only the error on data the model has not seen says whether it generalises.
4. ```python
   tp, fp, fn = 93, 10, 9
   precision, recall = tp / (tp + fp), tp / (tp + fn)
   print(round(2 * precision * recall / (precision + recall), 3))
   # 0.907
   ```
5. The test examples influenced the mean and standard deviation used to scale the training data, so information from the test set leaked into training (**data leakage**). The test score will be slightly optimistic. Split first, then compute the mean and standard deviation from the training part only and apply them to the test part.
6. ```python
   def inertia(points, k, iters=20, seed=0):
       r = np.random.default_rng(seed)
       centers = points[r.choice(len(points), k, replace=False)].copy()
       for _ in range(iters):
           d = ((points[:, None, :] - centers[None, :, :]) ** 2).sum(axis=2)
           a = d.argmin(axis=1)
           centers = np.array([points[a == j].mean(axis=0) if (a == j).any() else centers[j] for j in range(k)])
       d = ((points[:, None, :] - centers[None, :, :]) ** 2).sum(axis=2)
       return d.min(axis=1).sum()

   print([round(float(inertia(pts, k)), 1) for k in range(1, 7)])
   # [676.7, 296.5, 48.6, 41.3, 36.7, 33.8]
   ```
   The inertia drops sharply up to `k = 3` and only slowly after, so the elbow is at 3, matching the three blobs.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Machine Learning from Scratch](01-machine-learning-from-scratch.md)
