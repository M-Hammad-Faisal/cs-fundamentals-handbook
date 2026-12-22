# Machine Learning Foundations

How a computer learns a rule from examples instead of being told it: the training loop, honest evaluation and choosing between models, all built from scratch in NumPy.

## Detailed lessons

- [Machine Learning from Scratch: Data, Models, Loss and Gradient Descent](01-machine-learning-from-scratch.md): the training loop, linear and logistic regression, overfitting, precision and recall, k-means
- [Evaluating and Choosing Models](02-evaluating-and-choosing-models.md): cross-validation, bias and variance, regularisation, ROC and AUC, data leakage, k-nearest neighbours and decision trees

The rest of this page is the concept overview and quick reference.

## 1. Rules from examples

In ordinary programming you write the rules. In **machine learning** you supply examples and the computer finds the rules. The result is a **model**: a function with adjustable numbers (**parameters**).

A child learns "dog" the same way. Nobody gives a definition; the child sees many dogs and not-dogs, guesses, and gets corrected.

| Word | Meaning |
|------|---------|
| **Feature** | An input the model sees (size of a house) |
| **Label** | The answer to predict (its price) |
| **Loss** | One number for how wrong the predictions are |
| **Training** | Adjusting parameters to make the loss small |
| **Inference** | Using the trained model on new inputs |
| **Hyperparameter** | A setting you choose before training |

## 2. Kinds of learning

| Kind | Data | Typical question | Example method |
|------|------|------------------|----------------|
| **Regression** (supervised) | Inputs with numeric labels | How much? | Linear regression |
| **Classification** (supervised) | Inputs with category labels | Which one? | Logistic regression, k-NN, trees |
| **Clustering** (unsupervised) | Inputs only | What groups exist? | k-means |
| **Reinforcement** | Actions and rewards | What should I do next? | Q-learning |

## 3. The training loop

Predict, measure the loss, find which direction lowers it, take a small step, repeat. That step rule is **gradient descent** (see [calculus and gradients](../../00-foundations/math-for-cs/calculus-and-gradients.md)).

Here the hidden rule is `y = 3x`, and one parameter `w` has to find it:

```python
import numpy as np

x = np.array([1.0, 2.0, 3.0, 4.0])
y = 3 * x
w = 0.0
for step in range(20):
    grad = 2 * ((w * x - y) * x).mean()      # how the mean squared error changes with w
    w -= 0.05 * grad                         # 0.05 is the learning rate
print(round(float(w), 3))
# 3.0
```

A learning rate that is too small crawls; one that is too large overshoots and the loss grows.

## 4. Generalisation is the goal

A model that has memorised its examples is like a student who memorised last year's answers. What matters is the score on data it has **not** seen.

| Split | Used for |
|-------|----------|
| **Train** | Fitting the parameters |
| **Validation** (or cross-validation folds) | Choosing hyperparameters and models |
| **Test** | One final, honest check |

- **Underfitting** (high bias): the model is too simple; training and new-data error are both high.
- **Overfitting** (high variance): the model follows noise; training error is low and new-data error is high.

More data, a simpler model and **regularisation** (a penalty on large parameters) all reduce overfitting.

## 5. Judging a classifier

Accuracy alone misleads when one class is rare:

```python
labels = np.array([1] * 5 + [0] * 95)        # 5 percent positives
never = np.zeros(100)                        # a model that always says no
print(float((never == labels).mean()), float(never[labels == 1].mean()))
# 0.95 0.0
```

It is 95 percent accurate and finds nothing. Use these instead:

| Measure | Question it answers |
|---------|---------------------|
| **Precision** | Of those flagged, how many were right? |
| **Recall** | Of the real positives, how many were found? |
| **F1** | One number balancing the two |
| **ROC AUC** | How well do the scores rank positives above negatives? |

The threshold that turns a score into yes or no is a business choice, based on the cost of each kind of mistake.

## 6. A first set of models

| Model | Idea in one line | Watch out for |
|-------|------------------|---------------|
| Linear / logistic regression | A weighted sum of features | Misses curved patterns unless you add features |
| k-nearest neighbours | Let the closest examples vote | Slow to predict; features need scaling |
| Decision tree | A chain of yes/no questions | Deep trees overfit |
| Forests and boosting | Many trees combined | Harder to explain |
| k-means | Move `k` centres to the middle of their points | You must choose `k` |
| Neural network | Layers of weighted sums and non-linearities | Needs more data; see [neural networks](../neural-networks/README.md) |

Start with the simplest model and a trivial **baseline**. A complex model has to earn its place.

### A worked confusion matrix

A filter checks 100 emails, 20 of which are spam. It flags 25, and 15 of those really are spam.

| | Flagged | Not flagged |
|---|---|---|
| **Spam** | 15 (true positives) | 5 (false negatives) |
| **Not spam** | 10 (false positives) | 70 (true negatives) |

Accuracy is `(15 + 70) / 100 = 0.85`, precision is `15 / 25 = 0.6` and recall is `15 / 20 = 0.75`. A filter that never flags anything would score 0.80 accuracy, so 0.85 is less impressive than it sounds.

## 7. A project from start to finish

1. State the decision the prediction will drive, and what each kind of mistake costs.
2. Collect data that looks like what the model will see in use.
3. Set the test set aside before doing anything else.
4. Measure a trivial baseline.
5. Train simple models and compare them with cross-validation.
6. Look at the examples the best model gets wrong.
7. Run the test set once, then deploy with monitoring and a way to fall back.

## 8. Common mistakes

- Reporting the training score as the model's quality.
- **Data leakage:** test or future information reaching training, for example by scaling all the data before splitting it.
- Tuning against the test set until it looks good.
- Randomly splitting time-ordered data.
- Trusting accuracy on rare classes.
- Treating a model's output as fact. It repeats the patterns, gaps and biases of its data.

## 9. Where it appears in real systems

Spam and fraud filtering, product and video recommendations, delivery time estimates, search ranking, demand forecasting and medical image triage. In each, most of the work is around the model: collecting and cleaning data, choosing a metric, deploying, and monitoring for **drift** as the world changes.

The uncertainty of a measured score is a statistics question; see [statistics for programmers](../../00-foundations/math-for-cs/statistics-for-programmers.md). Text models are covered in [large language models and retrieval](../llms-and-retrieval/README.md).

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is the training loop? | Predict, measure the loss, compute the gradient, nudge every parameter against it, repeat. |
| Regression or classification? | Regression predicts a number (a price); classification predicts a category (spam or not). |
| What is loss, and which one for which task? | One number for how wrong the predictions are: mean squared error for regression, cross-entropy for classification. |
| What does the learning rate do? | It sets the step size: too small is slow, too large overshoots and the loss explodes. |
| How do you detect overfitting? | Training error keeps falling while error on held-out data rises; always evaluate on data the model never trained on. |
| Why not just use accuracy? | With rare classes a useless model can score 99 percent; look at precision, recall and a baseline. |
| Supervised or unsupervised? | Supervised learns from labelled examples; unsupervised (k-means) finds structure without labels. |
| What is cross-validation? | Train and test k times on different folds and average, so every row is tested once. |
| What is data leakage? | Test or future information reaching training; fit every data-dependent step on the training part only. |
| What does AUC measure? | How often a random positive is scored above a random negative: 0.5 is guessing, 1.0 is perfect. |

## Sources

They cover this page and its lessons. Numbers produced by the code blocks come from running them.

- [scikit-learn: cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html): train, validation and test data, k-fold, pipelines
- [scikit-learn: common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html): data leakage and feature selection on random data
- [scikit-learn: linear models](https://scikit-learn.org/stable/modules/linear_model.html): ridge, lasso setting weights to zero
- [scikit-learn: decision trees](https://scikit-learn.org/stable/modules/tree.html): overfitting and instability of trees
- [scikit-learn: ensembles](https://scikit-learn.org/stable/modules/ensemble.html): random forests and gradient boosting for tabular data
- [scikit-learn: bias and variance with bagging](https://scikit-learn.org/stable/auto_examples/ensemble/plot_bias_variance.html): the decomposition, and averaging trees to lower variance
- [scikit-learn: nearest neighbours](https://scikit-learn.org/stable/modules/neighbors.html): k-NN keeps the training data
- [scikit-learn: roc_auc_score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html): ROC AUC
- [Google ML Crash Course: ROC and AUC](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc): AUC as a ranking probability, precision-recall for imbalance
- [scikit-learn: precision-recall](https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html): precision-recall curves for rare classes
- [Google ML glossary](https://developers.google.com/machine-learning/glossary): accuracy on imbalanced classes
- [Paul Graham: A Plan for Spam](https://paulgraham.com/spam.html): rules against a Bayesian filter, cost of false positives
- [Google ML Crash Course: monitoring](https://developers.google.com/machine-learning/crash-course/production-ml-systems/monitoring): monitoring data and live quality
- [Hugging Face: Q-learning](https://huggingface.co/learn/deep-rl-course/unit2/q-learning): Q-learning as a reinforcement method

Back to the [part overview](../README.md).
