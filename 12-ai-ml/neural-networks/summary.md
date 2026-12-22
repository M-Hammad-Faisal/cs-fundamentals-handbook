# Neural Networks: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What does a neuron compute? | A weighted sum of its inputs plus a bias, passed through a non-linear activation. |
| Why are hidden layers needed? | One neuron draws one straight line; layers learn intermediate representations that make problems such as XOR separable. |
| What is backpropagation? | The chain rule applied backwards from the loss, reusing the forward-pass values to get every parameter's gradient. |
| Why an activation function? | Without it any number of linear layers collapses into one linear function. |
| How do you test a backward pass? | Compare it with a numerical gradient (nudge a parameter up and down by a tiny amount). |
| What goes wrong in deep networks? | Vanishing or exploding gradients; fixes are ReLU, good initialisation, normalisation and residual connections. |
| What is autograd? | Software that records operations as a graph and applies the chain rule automatically (PyTorch, JAX). |
| What are softmax and cross-entropy? | Softmax turns scores into probabilities; cross-entropy is minus the log probability of the correct class. |
| What is a mini-batch and an epoch? | A mini-batch is the sample used for one update; an epoch is one pass over all the data. |
| Why convolution for images? | One small filter is reused at every position, so far fewer weights are needed. |

## Pitfalls

- No non-linearity between layers: any number of linear layers collapses into one.
- Initialising all weights equally (including zero): hidden neurons stay identical and never specialise.
- A wrong learning rate: `nan` or exploding loss means too high, no progress means too low; try values spaced by factors of 10.
- Writing a backward pass by hand without a gradient check against a numerical gradient.
- Judging by training loss only; watch validation loss, and remember a bigger network overfits more easily.
- Vanishing gradients in deep or saturating networks; ReLU, careful initialisation, normalisation and residual connections are the fixes.
- Forgetting that gradients must be added (`+=`) when a value is used more than once.
- Applying softmax and then passing the result to a loss function that applies it again.
- Forgetting to shuffle, so that each batch holds only one class.
- Leaving dropout switched on at prediction time.

## Self-check

- **What does one neuron compute?** A weighted sum of its inputs plus a bias, passed through a non-linear activation function.
- **Why can a single neuron not learn XOR?** It can only split the input space with one straight line, and no line separates the XOR cases (it is not linearly separable).
- **What is the role of the activation function?** It makes each layer non-linear, so stacking layers adds expressive power; without it any number of layers collapses into one linear function.
- **In one sentence, what is backpropagation?** The chain rule applied from the loss backwards through the network, giving the gradient of every parameter while reusing the values computed in the forward pass.
- **What is a gradient check?** A comparison of the gradient from your backpropagation code with a numerical estimate obtained by nudging each parameter; they should agree closely.
- **What is the vanishing gradient problem and two fixes?** In deep networks the gradient is a product of many small factors and shrinks towards zero, so early layers stop learning. Fixes include ReLU activations, careful initialisation, normalisation layers and residual connections.
- **What does softmax produce, and what is the cross-entropy loss?** Probabilities that are positive and sum to 1; the loss is minus the log of the probability of the correct class.
- **What is the gradient of softmax plus cross-entropy with respect to the scores?** The probabilities minus the one-hot target.
- **What is the difference between a step and an epoch?** A step is one parameter update (one mini-batch); an epoch is one pass over all the data.
- **What does momentum add to gradient descent, and what does Adam add?** Momentum adds a running velocity of past gradients; Adam also gives each parameter its own step size using running averages of the gradient and its square.
- **Why does the scale of the initial weights matter?** It decides whether the signal and gradient shrink, stay steady or explode across layers.
- **Name two remedies for vanishing gradients.** Any two of: ReLU-like activations, suitable initialisation, residual connections, normalisation layers.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Neural Networks from Scratch](01-neural-networks-from-scratch.md) · [Training Neural Networks in Practice](02-training-neural-networks-in-practice.md)
