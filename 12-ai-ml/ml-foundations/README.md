# Machine Learning Foundations

How a computer learns a rule from examples: the training loop, overfitting, classification and clustering, built from scratch in NumPy.

## Detailed lessons

- [Machine Learning from Scratch: Data, Models, Loss and Gradient Descent](01-machine-learning-from-scratch.md)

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

Back to the [part overview](../README.md).
