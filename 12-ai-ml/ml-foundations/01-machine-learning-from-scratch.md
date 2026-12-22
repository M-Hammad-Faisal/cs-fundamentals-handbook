# Machine Learning from Scratch: Data, Models, Loss and Gradient Descent

**Prerequisites:** [Python fundamentals](../../00-foundations/python-fundamentals/README.md), [NumPy and pandas essentials](../../08-modern-python/data-with-numpy-pandas/01-numpy-and-pandas-essentials.md) and the idea of a function from [math for CS](../../00-foundations/math-for-cs/README.md). No machine learning background is needed.

## 1. In plain words

Normally you write the **rules** and the computer applies them: "if the size is over 100 square metres, add this much to the price". In **machine learning (ML)** you give the computer **examples** (past sales with their prices) and it works out the rules itself. The rules it finds are a **model**: a function with adjustable numbers called **parameters**.

Think of a chef tasting a soup and adjusting the salt. Each taste gives an error ("too bland"), and the chef nudges the salt in the direction that reduces it. Training a model is the same loop: **predict, measure the error, nudge the parameters, repeat.** The rest of this lesson is that one loop, written out in about ten lines of NumPy, then used to explain overfitting, classification and clustering.

## 2. The vocabulary

| Word | Meaning | House-price example |
|------|---------|---------------------|
| **Feature** | An input the model sees | size in square metres |
| **Label** (target) | The answer we want to predict | price |
| **Model** | A function from features to a prediction | `price = w * size + b` |
| **Parameters** | The adjustable numbers inside the model | `w` and `b` |
| **Loss** | One number saying how wrong the predictions are (smaller is better) | mean squared error |
| **Training** | Searching for parameters that make the loss small | gradient descent |
| **Inference** | Using the trained model on new inputs | pricing a house you have not seen |

The main kinds of learning:

- **Supervised:** examples come with labels. **Regression** predicts a number (a price); **classification** predicts a category (spam or not).
- **Unsupervised:** no labels; find structure, such as groups of similar customers (**clustering**).
- **Reinforcement:** an agent acts, receives rewards and learns a policy (games, robotics). Not covered here.

## 3. Linear regression and gradient descent

We invent a small data set: 60 houses where the real price is 1,500 per square metre plus 20,000, plus noise (no house sells for exactly the formula).

```python
import numpy as np

rng = np.random.default_rng(0)
size = rng.uniform(40, 160, 60)                              # square metres
price = 1500 * size + 20_000 + rng.normal(0, 15_000, 60)     # the hidden rule plus noise
print(size[:3].round(1), price[:3].round(0))
# [116.4  72.4  44.9] [188107. 111015. 113466.]
```

The model is a straight line `prediction = w * x + b`. The **loss** is the **mean squared error** (MSE): the average of `(prediction - truth)²`. Squaring makes every error positive and punishes big mistakes more.

**Gradient descent** minimises the loss. The **gradient** says, for each parameter, how the loss changes if you nudge that parameter. Move each parameter a small step **against** its gradient and the loss goes down. The step size is the **learning rate**. For MSE the gradients are `2 * mean(error * x)` for `w` and `2 * mean(error)` for `b`.

Before training we **scale** the feature (subtract the mean, divide by the standard deviation) and express prices in thousands, so both parameters move at a similar pace.

```python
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
```

The loss falls fast and then flattens at 229 (in thousands squared, so about 15 thousand of typical error, which is exactly the noise we added). Training has **converged**. We can check the answer against the exact solution that linear algebra gives in one step, and convert back to real units:

```python
A = np.column_stack([x, np.ones_like(x)])
w_star, b_star = np.linalg.lstsq(A, y, rcond=None)[0]        # the exact least-squares answer
print(round(w_star, 2), round(b_star, 2))
# 53.11 172.23
print(round(w / size.std(), 2), round(b - w * size.mean() / size.std(), 1))   # price per m2 and base price, in thousands
# 1.49 22.1
```

Gradient descent found the same line as the exact method, and recovered the hidden rule: about **1.49 thousand per square metre** (true value 1.5) and a base price of **22.1 thousand** (true value 20). Why use gradient descent when an exact formula exists? Because only simple models have one. For neural networks with millions of parameters there is no such shortcut, and they are trained with variants of the loop above.

## 4. The learning rate

The learning rate is the one setting that can ruin training.

```python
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
```

- **Too small (0.001):** steps are tiny, so after 50 steps the loss is still 26,820.
- **Good (0.1):** converged to 229.
- **Too large (1.1):** every step overshoots the valley and lands higher up the other side; the loss **explodes** to billions.

If the loss goes up or turns into `nan`, lower the learning rate first.

## 5. Overfitting and the train/test split

A model can get good at the examples it has seen by memorising their noise. That is **overfitting**, and the danger is that the training error looks wonderful while the model is useless on new data. The cure is to keep some data **hidden** during training and measure the error there. The hidden part is the **test set**.

Here we fit curves of increasing flexibility (polynomials of degree 1, 3, 5, 9) to noisy points from a smooth wave:

```python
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
```

| Degree | Train error | Test error | Verdict |
|--------|-------------|------------|---------|
| 1 | 0.083 | 0.174 | **Underfit**: too simple to follow the wave |
| 3 | 0.033 | 0.056 | **About right**: lowest test error |
| 5 | 0.023 | 0.069 | Starting to chase noise |
| 9 | 0.019 | 58.967 | **Overfit**: best on training, terrible on new points |

Training error only ever goes down as the model gets more flexible; **test error is the number that matters**. This pattern, called the **bias-variance trade-off**, appears everywhere: too simple a model has high bias, too flexible a model has high variance. Remedies for overfitting: more data, a simpler model, **regularisation** (penalise large parameters), early stopping, and always evaluating on data the model never trained on. In practice you use three splits: **train** (fit the parameters), **validation** (choose settings such as the degree) and **test** (one final honest check, used once).

## 6. Classification with logistic regression

To predict a category we make the model output a probability. The **sigmoid** function squeezes any number into the range 0 to 1: `sigmoid(z) = 1 / (1 + e^-z)`. **Logistic regression** is a linear model passed through a sigmoid; the loss is the **cross-entropy** (it punishes confident wrong answers hard), and its gradient has the same simple shape as before: `mean((p - label) * x)`.

Example: predict whether a student passes from the hours they studied.

```python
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
print(round(w, 2), round(b, 2), round((pred == passed).mean(), 3))
# 4.73 0.0 0.905
```

The model is right about 90.5 percent of the time.

## 7. Measuring a classifier honestly

**Accuracy** (the share of correct answers) can mislead. A **confusion matrix** counts the four outcomes: true positives (tp), false positives (fp), false negatives (fn) and true negatives (tn).

```python
tp = int((pred & (passed == 1)).sum()); fp = int((pred & (passed == 0)).sum())
fn = int((~pred & (passed == 1)).sum()); tn = int((~pred & (passed == 0)).sum())
print(tp, fp, fn, tn, round(tp / (tp + fp), 3), round(tp / (tp + fn), 3))
# 93 10 9 88 0.903 0.912
```

- **Precision** = `tp / (tp + fp)` = 0.903: when the model says "pass", how often is it right?
- **Recall** = `tp / (tp + fn)` = 0.912: of the students who really pass, how many does it find?

Which matters more depends on the cost of each mistake. For a cancer screening you want high recall (do not miss sick people); for a spam filter you want high precision (never hide a real email).

The **accuracy trap** appears when one class is rare:

```python
labels = np.array([0] * 990 + [1] * 10)                      # 1 percent are fraud
always_zero = np.zeros(1000)                                 # a "model" that never flags anything
print((always_zero == labels).mean(), always_zero[labels == 1].sum() / labels.sum())
# 0.99 0.0
```

A useless model scores **99 percent accuracy** and **0 percent recall**. Always compare against a trivial **baseline** and look at precision and recall (or the F1 score, their harmonic mean) when classes are imbalanced.

## 8. Learning without labels: k-means

**k-means** groups points into `k` clusters: pick `k` starting centres, assign every point to its nearest centre, move each centre to the average of its points, and repeat.

```python
rng = np.random.default_rng(3)
pts = np.vstack([rng.normal([0, 0], 0.5, (30, 2)), rng.normal([4, 4], 0.5, (30, 2)), rng.normal([0, 4], 0.5, (30, 2))])
centers = pts[[0, 30, 60]].copy()                            # start from three of the points
for it in range(10):
    dist = ((pts[:, None, :] - centers[None, :, :]) ** 2).sum(axis=2)    # squared distance to every centre
    assign = dist.argmin(axis=1)
    centers = np.array([pts[assign == k].mean(axis=0) for k in range(3)])
print((centers.round(1) + 0.0).tolist(), np.bincount(assign).tolist())
# [[0.0, 0.0], [3.9, 4.0], [0.1, 4.0]] [30, 30, 30]
```

It recovered the three blobs we generated (centres near (0, 0), (4, 4) and (0, 4), thirty points each) without ever seeing a label. You must choose `k` yourself; Practice 6 shows the "elbow" method for that.

## 9. How this relates to real tools

Everything above scales up without changing shape. A **neural network** ([next lesson](../neural-networks/01-neural-networks-from-scratch.md)) is a model with many layers of parameters; a **large language model** ([later](../llms-and-retrieval/01-how-large-language-models-work.md)) is a neural network trained to predict the next word. Libraries such as **scikit-learn** (classic ML), **PyTorch** and **JAX** (deep learning) compute the gradients for you and run on GPUs, but the loop is the same: predict, measure loss, nudge parameters.

A real project is mostly not modelling: it is collecting and cleaning data, choosing a metric that matches the business goal, splitting data correctly, deploying the model and **monitoring** it, because the world changes and a model's accuracy decays (**drift**).

## 10. Common mistakes

- **Evaluating on the training data.** Training error is always optimistic; use a held-out test set.
- **Data leakage:** information from the test set sneaks into training. Examples: scaling with statistics of the whole data set before splitting, duplicate rows on both sides of the split, or a feature that is computed from the label. Split first, then fit every transformation on the training part only.
- **Trusting accuracy on imbalanced classes** (the 99 percent trap above).
- **Skipping the baseline.** Compare with "always predict the average" or "always predict the most common class" before celebrating.
- **Forgetting to scale features**, which makes gradient descent slow or unstable.
- **Randomly splitting time-ordered data.** If you predict the future, train on the past and test on later data.
- **Tuning on the test set.** Each time you peek and adjust, the test score stops being honest; use a separate validation set.
- **Treating a model as a fact.** It reproduces patterns in its data, including bias; check who is missing from the data and how errors are distributed.

## 11. Two real-world examples

These are simplified illustrations, not reports of particular companies.

**Example 1: Spam filtering.** Hand-written rules ("contains FREE and a link") are easy for spammers to dodge. A learned classifier (logistic regression or naive Bayes over word counts) is retrained on newly reported spam, so it adapts. Engineers care about precision (a lost real email is worse than a missed spam) and monitor drift, because spammers change tactics.

**Example 2: Predicting delivery times.** A food-delivery app regresses the time from features such as distance, restaurant preparation history, time of day and weather. The loss used for training (squared error) is not what customers feel: a late delivery hurts more than an early one. Teams therefore choose an asymmetric metric and compare against a simple baseline (distance divided by an average speed) to prove the model is worth its complexity.

## 12. Practice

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

## 13. Check yourself

1. What is the difference between a feature, a label and a parameter?
2. Describe one step of gradient descent in words.
3. What happens if the learning rate is too large? Too small?
4. What is overfitting, and how do you detect it?
5. Why do we keep a test set that is never used for training?
6. Why can a 99 percent accurate classifier be useless?
7. What do precision and recall each measure?
8. What is the difference between classification and clustering?

<details>
<summary>Answers</summary>

1. A feature is an input the model sees, a label is the answer to predict, and a parameter is an adjustable number inside the model that training learns.
2. Compute the predictions, measure the loss, compute how the loss changes with each parameter (the gradient), and move every parameter a small step in the opposite direction.
3. Too large: steps overshoot and the loss grows or becomes `nan`. Too small: training works but takes very many steps.
4. The model fits the training data (including noise) so well that it does badly on new data; you detect it when training error keeps falling while validation or test error rises.
5. To get an honest estimate of how the model behaves on unseen data; if the test set influenced training or tuning, the score would be optimistic.
6. If one class is rare, always predicting the common class gets high accuracy while finding none of the cases you care about (zero recall).
7. Precision: of the items the model flagged, the share that were right. Recall: of the items that were truly positive, the share the model found.
8. Classification is supervised (it predicts known labels from labelled examples); clustering is unsupervised (it finds groups with no labels).

</details>

[Back to AI and Machine Learning](../README.md)
