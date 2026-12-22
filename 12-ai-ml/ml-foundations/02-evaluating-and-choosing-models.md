# Evaluating and Choosing Models: Cross-Validation, ROC, Leakage, Neighbours and Trees

**Prerequisites:** [Machine learning from scratch](01-machine-learning-from-scratch.md) (loss, train and test sets, overfitting, precision and recall) and [statistics for programmers](../../00-foundations/math-for-cs/statistics-for-programmers.md) (mean, spread, uncertainty).

## 1. In plain words

The first lesson showed how to **train** a model. This one is about the harder question: **how good is it really, and which one should you pick?**

Think of a student preparing for an exam. Practice papers they have already seen say little about the exam. One mock exam says something, but it might have been an easy one. Several different mock exams, none seen before, give a fairer picture. And if the answers leaked beforehand, the score means nothing at all. Those are, in order: training error, a single test split, **cross-validation** and **data leakage**.

Along the way you will build two new models from scratch, **k-nearest neighbours** and a **decision tree**, because choosing between models needs more than one kind of model.

## 2. One split is a lottery

Here is a two-class problem that no straight line solves well: the class depends on whether a point lies inside a circle. About one label in ten is flipped on purpose, so no model can be perfect.

The first model is **k-nearest neighbours (k-NN)**. It has no training loop. To classify a new point, find the `k` closest training points and let them vote. It is the model version of "ask your neighbours".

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
print(scores)
# [0.875, 0.875, 0.95, 0.975, 0.9]
```

Same data, same model, same settings. Only the random choice of which 40 points to hide changed, and the score moved by ten percentage points. With 40 test points each one is worth 2.5 points of accuracy.

## 3. k-fold cross-validation

**Cross-validation** uses every example for testing exactly once. Cut the data into `k` equal parts (**folds**). Train on `k - 1` of them, test on the one left out, rotate, and average the `k` scores.

```
fold 1:  [TEST ][train][train][train][train]
fold 2:  [train][TEST ][train][train][train]
...
fold 5:  [train][train][train][train][TEST ]
```

```python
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
print(scores)
print(round(float(np.mean(scores)), 2), round(float(np.std(scores)), 2))
# [0.825, 0.95, 0.775, 0.85, 0.875]
# 0.86 0.06
```

Report both numbers: the mean is your estimate, the spread says how much to trust it. Now use it to **choose** `k`:

```python
for k in (1, 3, 9, 21, 151):
    train_acc = float((knn_predict(X, y, X, k) == y).mean())
    cv_acc = float(np.mean(cross_validate(knn(k), X, y)))
    print(k, round(train_acc, 2), round(cv_acc, 2))
# 1 1.0 0.78
# 3 0.93 0.84
# 9 0.93 0.82
# 21 0.87 0.82
# 151 0.62 0.61
```

- `k = 1` scores perfectly on its own training data (each point is its own nearest neighbour) and worse on unseen data: **overfitting**.
- `k = 151` asks almost everybody, so it mostly predicts the common class: **underfitting**.
- The middle values win.

A setting you choose before training, such as `k`, is a **hyperparameter**. The cross-validation score of the winning value is slightly optimistic, because you picked the winner by looking at it. Keep a final test set that takes no part in the choice:

```python
X_test, y_test = make_data(1000, seed=99)
best = max((1, 3, 9, 21, 151), key=lambda k: np.mean(cross_validate(knn(k), X, y)))
print(best, round(float((knn_predict(X, y, X_test, best) == y_test).mean()), 2))
# 3 0.85
```

For data with an order in time, do not shuffle: train on the past and test on the period after it. For data with several rows per person, keep all of a person's rows in the same fold.

## 4. Bias and variance, measured

Lesson 01 showed that very simple and very flexible models both do badly. The reason has two parts, and you can measure them if you can draw many training sets:

- **Bias:** how far the *average* prediction is from the truth. The model is too rigid to follow the pattern.
- **Variance:** how much predictions jump from one training set to another. The model follows the noise.

Think of darts: bias is aiming at the wrong spot, variance is a shaky hand.

```python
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
```

The straight line has high bias and low variance. Degree 9 has almost no bias and several times the variance of the line. Degree 3 has the smallest total. The expected squared error on a new noisy point is **bias² + variance + noise**, and no model can remove the noise.

| Symptom | Likely problem | What helps |
|---------|----------------|------------|
| Training and validation error both high | High bias (underfitting) | More features, a more flexible model, less regularisation |
| Training error low, validation error much higher | High variance (overfitting) | More data, a simpler model, more regularisation |
| Both low, live results poor | Data differs from production, or leakage | Check how the data was collected and split |

## 5. Regularisation: a leash on the parameters

**Regularisation** adds a penalty for large parameters to the loss. **Ridge regression** minimises `sum(error²) + lam * sum(w²)`. The number `lam` sets how short the leash is. It has an exact solution, so no training loop is needed.

```python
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
```

As `lam` grows the weights shrink and the training error rises. The error on new points first falls, then rises again when the leash is so tight that the model cannot bend. Choose `lam` by cross-validation, exactly as you chose `k`.

The variant that penalises `sum(|w|)` instead (**lasso**) tends to set some weights to exactly zero, which also selects features. Scale the features first: a penalty on weights is only fair when the features have comparable units.

## 6. Thresholds, ROC and AUC

A classifier usually produces a **score**, and you choose the threshold that turns it into yes or no. Moving the threshold trades one kind of mistake for the other.

- **True positive rate (TPR)**, the same as recall: of the real positives, the share flagged.
- **False positive rate (FPR)**: of the real negatives, the share wrongly flagged.

The **ROC curve** plots TPR against FPR for every threshold.

```python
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
```

A lower threshold catches more of the positives and raises more false alarms. No threshold is "correct"; it depends on what each mistake costs.

The **AUC** (area under the ROC curve) summarises the whole curve in one number: 0.5 is guessing, 1.0 is perfect. It also equals the probability that a randomly chosen positive gets a higher score than a randomly chosen negative. Both readings in code:

```python
thresholds = np.concatenate([[np.inf], np.sort(score)[::-1]])
tpr = np.array([(score[labels == 1] >= t).mean() for t in thresholds])
fpr = np.array([(score[labels == 0] >= t).mean() for t in thresholds])
area = float((np.diff(fpr) * (tpr[1:] + tpr[:-1]) / 2).sum())           # trapezium rule

pos, neg = score[labels == 1], score[labels == 0]
pairs = float((pos[:, None] > neg[None, :]).mean())                     # every positive against every negative
print(round(area, 3), round(pairs, 3))
# 0.908 0.908
```

AUC does not depend on the threshold, or on the scale of the scores. It can look comfortable when positives are very rare, because a small FPR of a huge negative class is still many false alarms. In that case also look at the **precision-recall curve**.

## 7. Data leakage: the score that lies

**Leakage** means information that will not be available at prediction time, or that belongs to the test set, sneaks into training. The symptom is a wonderful score and a disappointing product.

A dramatic demonstration. The data below is **pure noise**: 60 rows, 2,000 random features, random labels. Nothing can be learned, so an honest estimate should be no better than guessing (on so few rows it can easily land well below 50 percent).

```python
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
print(round(float(np.mean(leaky)), 2), round(float(np.mean(honest)), 2))
# 0.93 0.32
```

The only difference is **when** the features were chosen. Choosing them from all the rows let the test rows vote on which columns to use, and cross-validation then "proved" a skill that does not exist.

Common leaks:

- Scaling, filling missing values or selecting features before splitting.
- The same customer, patient or duplicate row on both sides of the split.
- A feature recorded *after* the outcome, such as "account closed date" when predicting who will close.
- Random splits of time-ordered data, so the model is trained on the future.

The rule: **everything that learns from data belongs inside `fit`**, as in `centroid_with_selection`.

## 8. Decision trees from scratch

A **decision tree** asks a chain of yes/no questions ("is `x0 < 0.3`?") and ends at a leaf that gives the answer. To build one, try every possible question and keep the one that leaves the two sides **purest**. Then repeat on each side.

Purity is often measured with **Gini impurity**, `1 - sum(share of each class²)`: 0 when a group holds one class only, 0.5 when two classes are mixed evenly.

```python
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
print(round(gini(y), 3), round(cost, 3), f, round(t, 2))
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

Depth is the tree's flexibility knob. A deep enough tree memorises the training set, flipped labels included, and its cross-validation score shows the price. Limit the depth or require a minimum number of rows per leaf.

| | k-NN | Decision tree | Logistic regression |
|---|------|---------------|---------------------|
| Training cost | Almost none (stores the data) | Moderate (searches splits) | Moderate (gradient descent) |
| Prediction cost | High (compares with every row) | Very low | Very low |
| Needs scaled features | Yes | No | Yes, for gradient descent and penalties |
| Boundary shape | Very flexible | Boxes aligned with the axes | A straight line or plane |
| Easy to explain | "These similar cases" | "These questions" | Weight per feature |

One tree is unstable: small changes to the data can change its first question. **Random forests** average many trees built on resampled data and random feature subsets, which lowers variance. **Gradient boosting** adds small trees one after another, each correcting the errors left so far. Both are strong choices for table-shaped data.

## 9. What changes in real systems

- Use a tested library (scikit-learn has all of this) and put preprocessing and model in one **pipeline** object, so cross-validation refits every step inside each fold.
- Pick the metric before training, from the cost of each mistake.
- Compare with a **baseline** (the majority class, or the current rule) using the same folds.
- Record the data version, random seed and settings so that a result can be reproduced.
- After deployment, monitor the live metric and the distribution of the inputs, and retrain when they drift.

## 10. Common mistakes

- Choosing a hyperparameter on the test set and then reporting the test score.
- Reporting one split's score as if it had no uncertainty.
- Fitting a scaler or feature selector on all the data before cross-validation.
- Shuffling time-series data or spreading one person's rows over several folds.
- Calling a model better because of a difference smaller than the spread between folds.
- Using AUC alone when positives are very rare.
- Assuming a more flexible model is better because its training score is higher.

## 11. Two real-world examples

Both are made-up scenarios chosen to show the problem.

**Example 1: A readmission model.** A team predicts which hospital patients will return within a month. Cross-validation looks excellent until someone notices that one feature counts follow-up appointments, some of which are booked only after a readmission. Removing it lowers the score to an honest and still useful level. The lesson: ask of every feature, "would I know this at the moment of prediction?"

**Example 2: Choosing a fraud threshold.** A payment team has a model that scores each transaction. They do not change the model to get fewer false alarms; they move the threshold, and set it so that the number of flagged transactions matches what the review team can check in a day. The ROC and precision-recall curves show what each choice catches and costs.

## 12. Practice

1. With 90 rows and 9-fold cross-validation, how many rows does each model train on, and how many models are trained?
2. Compute the Gini impurity of a group with 8 positives and 2 negatives.
3. Write `leave_one_out(fit, X, y)`: cross-validation where every fold is a single row. Apply it to 5-NN on `make_data(200, seed=0)`.
4. A model scores 0.99 on training data and 0.70 in cross-validation. Is this bias or variance, and name two remedies.
5. A classifier gives every input the same score. What is its AUC by the pairs definition, if ties count as half?
6. A teammate fills missing ages with the average age of the whole data set and then splits into train and test. What should they do instead?

<details>
<summary>Solutions</summary>

1. Each fold holds 10 rows, so each model trains on 80 rows, and 9 models are trained.
2. ```python
   share = 8 / 10
   print(round(1 - share ** 2 - (1 - share) ** 2, 2))
   # 0.32
   ```
3. ```python
   def leave_one_out(fit, X, y):
       return float(np.mean(cross_validate(fit, X, y, folds=len(X))))

   print(round(leave_one_out(knn(5), X, y), 2))
   # 0.9
   ```
4. Variance (overfitting): the gap between training and validation is large. Remedies: more data, a simpler model (smaller depth, larger `k`), or stronger regularisation.
5. Every pair is a tie, so the AUC is 0.5, the same as guessing.
6. Split first, compute the average age from the training part only, and use that same number to fill missing values in both parts. Inside cross-validation, repeat this within every fold.

</details>

## 13. Check yourself

1. Why is a single train/test split an unreliable estimate on small data?
2. Describe k-fold cross-validation.
3. What are bias and variance?
4. What does ridge regularisation add to the loss, and what happens as its strength grows?
5. What do the axes of a ROC curve show?
6. What is data leakage? Give one example.
7. How does a decision tree choose a question?
8. What happens to k-NN when `k` is 1, and when `k` is nearly the size of the data?

<details>
<summary>Answers</summary>

1. The score depends heavily on which few rows happen to be hidden.
2. Split the data into `k` folds; train `k` times, each time testing on a different fold, and average the scores.
3. Bias is error from the model being too rigid on average; variance is how much its predictions change between training sets.
4. A penalty on the squared size of the weights. Stronger values shrink the weights: variance falls, bias rises.
5. False positive rate across and true positive rate up, one point per threshold.
6. Information from the test set or the future entering training, such as selecting features using all the rows.
7. It tries every feature and threshold and keeps the split whose two sides have the lowest weighted impurity.
8. With `k = 1` it memorises the training data (high variance); with huge `k` it mostly predicts the common class (high bias).

</details>

[Back to AI and Machine Learning](../README.md)
