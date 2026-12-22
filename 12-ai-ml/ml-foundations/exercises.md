# Machine Learning Foundations: Exercises

These problems go with the [Machine Learning Foundations lesson](README.md). Try each one before opening its solution.

## Problems

### Machine Learning from Scratch

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

1. In the house-price training loop, how many steps does it take for the loss to drop below 240 with learning rate 0.1? (Write a loop that counts.)
2. Compute **R²** (the share of the variation in `y` that the model explains): `1 - sum(error²) / sum((y - mean(y))²)`, using the fitted line from the loop in section 3.
3. Explain why a model with a training error of zero is not necessarily good.
4. From the confusion matrix numbers in section 7 compute the **F1 score**, `2 * precision * recall / (precision + recall)`.
5. A teammate scales the whole data set with its mean and standard deviation, and then splits it into train and test. What is wrong, and why does it matter?
6. For the three-blob data, compute k-means for `k = 1` to 6 and the **inertia** (total squared distance from each point to its centre). Where is the "elbow"?

<details>
<summary>Solutions</summary>

1. ```python no-run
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
2. ```python no-run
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
4. ```python no-run
   tp, fp, fn = 93, 10, 9
   precision, recall = tp / (tp + fp), tp / (tp + fn)
   print(round(2 * precision * recall / (precision + recall), 3))
   # 0.907
   ```
5. The test examples influenced the mean and standard deviation used to scale the training data, so information from the test set leaked into training (**data leakage**). The test score will be slightly optimistic. Split first, then compute the mean and standard deviation from the training part only and apply them to the test part.
6. ```python no-run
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

### Evaluating and Choosing Models

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import numpy as np

def make_data(n, seed):
    rng = np.random.default_rng(seed)
    X = rng.uniform(-1, 1, (n, 2))
    y = (X[:, 0] ** 2 + X[:, 1] ** 2 < 0.5).astype(int)      # 1 = inside the circle
    flip = rng.random(n) < 0.1                               # one label in ten is wrong
    return X, np.where(flip, 1 - y, y)

def knn_predict(X_train, y_train, X_new, k):
    d = ((X_new[:, None, :] - X_train[None, :, :]) ** 2).sum(axis=2)   # squared distances
    nearest = np.argsort(d, axis=1, kind="stable")[:, :k]
    return (y_train[nearest].mean(axis=1) > 0.5).astype(int)           # majority vote

X, y = make_data(200, seed=0)
scores = []
for split_seed in range(5):
    order = np.random.default_rng(split_seed).permutation(len(X))
    train, test = order[:160], order[160:]
    pred = knn_predict(X[train], y[train], X[test], k=5)
    scores.append(float((pred == y[test]).mean()))
# [0.875, 0.875, 0.95, 0.975, 0.9]

def cross_validate(fit, X, y, folds=5, seed=0):
    order = np.random.default_rng(seed).permutation(len(X))
    scores = []
    for test in np.array_split(order, folds):
        train = np.setdiff1d(order, test)
        predict = fit(X[train], y[train])                    # fit returns a predict function
        scores.append(float((predict(X[test]) == y[test]).mean()))
    return scores

def knn(k):
    return lambda Xtr, ytr: (lambda Xnew: knn_predict(Xtr, ytr, Xnew, k))

scores = cross_validate(knn(5), X, y)
# [0.825, 0.95, 0.775, 0.85, 0.875]
# 0.86 0.06

for k in (1, 3, 9, 21, 151):
    train_acc = float((knn_predict(X, y, X, k) == y).mean())
    cv_acc = float(np.mean(cross_validate(knn(k), X, y)))
    print(k, round(train_acc, 2), round(cv_acc, 2))
# 1 1.0 0.78
# 3 0.93 0.84
# 9 0.93 0.82
# 21 0.87 0.82
# 151 0.62 0.61

X_test, y_test = make_data(1000, seed=99)
best = max((1, 3, 9, 21, 151), key=lambda k: np.mean(cross_validate(knn(k), X, y)))
# 3 0.85

x = np.linspace(-1, 1, 20)
truth = np.sin(3 * x)
rng = np.random.default_rng(1)
for degree in (1, 3, 9):
    preds = []
    for _ in range(300):                                     # 300 training sets with fresh noise
        noisy = truth + rng.normal(0, 0.3, len(x))
        preds.append(np.polyval(np.polyfit(x, noisy, degree), x))
    preds = np.array(preds)
    bias2 = float(((preds.mean(axis=0) - truth) ** 2).mean())
    variance = float(preds.var(axis=0).mean())
    print(degree, f"{bias2:.3f} {variance:.3f} {bias2 + variance:.3f}")
# 1 0.196 0.009 0.205
# 3 0.004 0.017 0.021
# 9 0.000 0.044 0.044

rng = np.random.default_rng(3)
xs = np.linspace(-1, 1, 15)
ys = np.sin(3 * xs) + rng.normal(0, 0.3, 15)
x_new = np.linspace(-0.95, 0.95, 200)
y_new = np.sin(3 * x_new)

def features(x, degree=9):
    return np.vander(x, degree + 1, increasing=True)         # columns 1, x, x^2, ... x^9

def ridge(A, b, lam):
    penalty = lam * np.eye(A.shape[1])
    penalty[0, 0] = 0.0                                      # do not penalise the constant term
    return np.linalg.solve(A.T @ A + penalty, A.T @ b)

for lam in (1e-6, 0.01, 0.1, 10.0):
    w = ridge(features(xs), ys, lam)
    train = float(((features(xs) @ w - ys) ** 2).mean())
    new = float(((features(x_new) @ w - y_new) ** 2).mean())
    print(lam, f"size={float(np.linalg.norm(w)):.1f} train={train:.3f} new={new:.3f}")
# 1e-06 size=29.4 train=0.063 new=0.090
# 0.01 size=5.7 train=0.116 new=0.031
# 0.1 size=2.8 train=0.162 new=0.026
# 10.0 size=0.3 train=0.637 new=0.354

rng = np.random.default_rng(4)
labels = np.array([1] * 50 + [0] * 150)
score = np.where(labels == 1, rng.normal(2.0, 1.0, 200), rng.normal(0.0, 1.0, 200))

for t in (3.0, 2.0, 1.0, 0.0):
    flagged = score >= t
    tpr = float(flagged[labels == 1].mean())
    fpr = float(flagged[labels == 0].mean())
    precision = float(labels[flagged].mean())
    print(t, round(tpr, 2), round(fpr, 2), round(precision, 2))
# 3.0 0.14 0.0 1.0
# 2.0 0.42 0.02 0.88
# 1.0 0.86 0.16 0.64
# 0.0 0.98 0.47 0.41

thresholds = np.concatenate([[np.inf], np.sort(score)[::-1]])
tpr = np.array([(score[labels == 1] >= t).mean() for t in thresholds])
fpr = np.array([(score[labels == 0] >= t).mean() for t in thresholds])
area = float((np.diff(fpr) * (tpr[1:] + tpr[:-1]) / 2).sum())           # trapezium rule

pos, neg = score[labels == 1], score[labels == 0]
pairs = float((pos[:, None] > neg[None, :]).mean())                     # every positive against every negative
# 0.908 0.908

rng = np.random.default_rng(5)
noise = rng.normal(size=(60, 2000))
coin = np.array([0, 1] * 30)

def top_features(X, y, n=20):
    gap = np.abs(X[y == 1].mean(axis=0) - X[y == 0].mean(axis=0))
    return np.argsort(gap)[::-1][:n]                         # features that differ most between classes

def centroid(Xtr, ytr):                                      # predict the class with the nearer average point
    c0, c1 = Xtr[ytr == 0].mean(axis=0), Xtr[ytr == 1].mean(axis=0)
    return lambda Q: (((Q - c1) ** 2).sum(axis=1) < ((Q - c0) ** 2).sum(axis=1)).astype(int)

def centroid_with_selection(Xtr, ytr):
    chosen = top_features(Xtr, ytr)                          # chosen from the training folds only
    predict = centroid(Xtr[:, chosen], ytr)
    return lambda Q: predict(Q[:, chosen])

leaky = cross_validate(centroid, noise[:, top_features(noise, coin)], coin)
honest = cross_validate(centroid_with_selection, noise, coin)
# 0.93 0.32

def gini(y):
    if len(y) == 0:
        return 0.0
    p = y.mean()
    return float(1 - p ** 2 - (1 - p) ** 2)

def best_split(X, y):
    best = None
    for f in range(X.shape[1]):
        values = np.unique(X[:, f])
        for t in (values[:-1] + values[1:]) / 2:             # thresholds halfway between neighbours
            left = X[:, f] < t
            cost = (left.sum() * gini(y[left]) + (~left).sum() * gini(y[~left])) / len(y)
            if best is None or cost < best[0]:
                best = (cost, f, float(t))
    return best

def build(X, y, depth):
    if depth == 0 or gini(y) == 0:
        return int(y.mean() > 0.5)                           # a leaf: the majority class
    _, f, t = best_split(X, y)
    left = X[:, f] < t
    return (f, t, build(X[left], y[left], depth - 1), build(X[~left], y[~left], depth - 1))

def classify(node, row):
    while isinstance(node, tuple):
        f, t, left, right = node
        node = left if row[f] < t else right
    return node

def tree(depth):
    def fit(Xtr, ytr):
        root = build(Xtr, ytr, depth)
        return lambda Q: np.array([classify(root, row) for row in Q])
    return fit

X, y = make_data(200, seed=0)
cost, f, t = best_split(X, y)
# 0.478 0.421 0 0.7
for depth in (1, 2, 4, 6, 10):
    train_acc = float((tree(depth)(X, y)(X) == y).mean())
    cv_acc = float(np.mean(cross_validate(tree(depth), X, y)))
    print(depth, round(train_acc, 2), round(cv_acc, 2))
# 1 0.6 0.59
# 2 0.75 0.7
# 4 0.92 0.8
# 6 0.97 0.78
# 10 1.0 0.77
```

</details>

1. With 90 rows and 9-fold cross-validation, how many rows does each model train on, and how many models are trained?
2. Compute the Gini impurity of a group with 8 positives and 2 negatives.
3. Write `leave_one_out(fit, X, y)`: cross-validation where every fold is a single row. Apply it to 5-NN on `make_data(200, seed=0)`.
4. A model scores 0.99 on training data and 0.70 in cross-validation. Is this bias or variance, and name two remedies.
5. A classifier gives every input the same score. What is its AUC by the pairs definition, if ties count as half?
6. A teammate fills missing ages with the average age of the whole data set and then splits into train and test. What should they do instead?

<details>
<summary>Solutions</summary>

1. Each fold holds 10 rows, so each model trains on 80 rows, and 9 models are trained.
2. ```python no-run
   share = 8 / 10
   print(round(1 - share ** 2 - (1 - share) ** 2, 2))
   # 0.32
   ```
3. ```python no-run
   def leave_one_out(fit, X, y):
       return float(np.mean(cross_validate(fit, X, y, folds=len(X))))

   print(round(leave_one_out(knn(5), X, y), 2))
   # 0.9
   ```
4. Variance (overfitting): the gap between training and validation is large. Remedies: more data, a simpler model (smaller depth, larger `k`), or stronger regularisation.
5. Every pair is a tie, so the AUC is 0.5, the same as guessing.
6. Split first, compute the average age from the training part only, and use that same number to fill missing values in both parts. Inside cross-validation, repeat this within every fold.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Machine Learning from Scratch](01-machine-learning-from-scratch.md) · [Evaluating and Choosing Models](02-evaluating-and-choosing-models.md)
