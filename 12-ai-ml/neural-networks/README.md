# Neural Networks

Neurons, layers and backpropagation: how a network learns what a straight line cannot, with a gradient check and a tiny autograd engine.

## Detailed lessons

- [Neural Networks from Scratch: Neurons, Layers and Backpropagation](01-neural-networks-from-scratch.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does a neuron compute? | A weighted sum of its inputs plus a bias, passed through a non-linear activation. |
| Why are hidden layers needed? | One neuron draws one straight line; layers learn intermediate representations that make problems such as XOR separable. |
| What is backpropagation? | The chain rule applied backwards from the loss, reusing the forward-pass values to get every parameter's gradient. |
| Why an activation function? | Without it any number of linear layers collapses into one linear function. |
| How do you test a backward pass? | Compare it with a numerical gradient (nudge a parameter up and down by a tiny amount). |
| What goes wrong in deep networks? | Vanishing or exploding gradients; fixes are ReLU, good initialisation, normalisation and residual connections. |
| What is autograd? | Software that records operations as a graph and applies the chain rule automatically (PyTorch, JAX). |

Back to the [part overview](../README.md).
