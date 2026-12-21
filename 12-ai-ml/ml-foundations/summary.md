# Machine Learning Foundations: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is the training loop? | Predict, measure the loss, compute the gradient, nudge every parameter against it, repeat. |
| Regression or classification? | Regression predicts a number (a price); classification predicts a category (spam or not). |
| What is loss, and which one for which task? | One number for how wrong the predictions are: mean squared error for regression, cross-entropy for classification. |
| What does the learning rate do? | It sets the step size: too small is slow, too large overshoots and the loss explodes. |
| How do you detect overfitting? | Training error keeps falling while error on held-out data rises; always evaluate on data the model never trained on. |
| Why not just use accuracy? | With rare classes a useless model can score 99 percent; look at precision, recall and a baseline. |
| Supervised or unsupervised? | Supervised learns from labelled examples; unsupervised (k-means) finds structure without labels. |

## Pitfalls

- Evaluating on the training data: training error is always optimistic, so keep a held-out test set.
- Data leakage: scaling with statistics of the whole data set before splitting, duplicate rows on both sides of the split, or a feature computed from the label. Split first, then fit every transformation on the training part only.
- Trusting accuracy on imbalanced classes (a model that never flags fraud scores 99 percent); check precision, recall and a trivial baseline.
- A learning rate that is too large (the loss explodes) or too small (training crawls); unscaled features make both worse.
- Tuning settings on the test set, which then stops being an honest estimate; use a separate validation set.
- Randomly splitting time-ordered data: train on the past, test on the future.
- Forgetting drift: the world changes and a deployed model's accuracy decays, so monitor it.

## Self-check

- **What is the difference between a feature, a label and a parameter?** A feature is an input the model sees, a label is the answer to predict, and a parameter is an adjustable number inside the model that training learns.
- **Describe one step of gradient descent in words.** Compute the predictions, measure the loss, compute how the loss changes with each parameter (the gradient), and move every parameter a small step in the opposite direction.
- **What happens if the learning rate is too large? Too small?** Too large: steps overshoot and the loss grows or becomes `nan`. Too small: training works but takes very many steps.
- **What is overfitting, and how do you detect it?** The model fits the training data (including noise) so well that it does badly on new data; you detect it when training error keeps falling while validation or test error rises.
- **Why do we keep a test set that is never used for training?** To get an honest estimate of how the model behaves on unseen data; if the test set influenced training or tuning, the score would be optimistic.
- **Why can a 99 percent accurate classifier be useless?** If one class is rare, always predicting the common class gets high accuracy while finding none of the cases you care about (zero recall).

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Machine Learning from Scratch](01-machine-learning-from-scratch.md)
