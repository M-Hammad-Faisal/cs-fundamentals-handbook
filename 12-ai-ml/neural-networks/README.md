# Neural Networks

Layers of simple units that learn what a straight line cannot. This topic covers how a network computes, how it learns by backpropagation, and what it takes to train one well.

## Detailed lessons

- [Neural Networks from Scratch: Neurons, Layers and Backpropagation](01-neural-networks-from-scratch.md): perceptron, a two-layer network by hand, gradient check, a tiny autograd engine
- [Training Neural Networks in Practice](02-training-neural-networks-in-practice.md): softmax, mini-batches, momentum and Adam, initialisation, vanishing gradients, regularisation, convolution

The rest of this page is the concept overview and quick reference.

## 1. In plain words

A **neuron** multiplies each input by a weight, adds a bias and passes the result through a non-linear **activation**. A **neural network** stacks layers of neurons, each layer feeding the next.

Picture a factory line. The first station notices simple things, the next combines them, and the last makes the decision. Nobody tells the stations what to look for; training works that out.

It is [machine learning](../ml-foundations/README.md) with a more flexible model: the same loop of predict, measure the loss and nudge the parameters.

## 2. One neuron

```python
import numpy as np

x = np.array([1.0, 2.0])                    # two inputs
w = np.array([0.5, -0.25])                  # two weights
b = 0.5
z = float(x @ w + b)                        # weighted sum plus bias
print(z, round(float(1 / (1 + np.exp(-z))), 3))    # then the sigmoid activation
# 0.5 0.622
```

One neuron can only split its inputs with a straight line. It cannot learn XOR ("exactly one input is on").

## 3. Layers and activations

Hidden layers re-describe the inputs so that the final straight line is enough. Here XOR is solved with hand-picked weights and a step activation:

```python
def step(z):
    return (z > 0).astype(int)

X = np.array([[0, 0], [0, 1], [1, 0], [1, 1]])
hidden = step(X @ np.array([[1, 1], [1, 1]]) + np.array([-0.5, -1.5]))    # "either is on", "both are on"
out = step(hidden @ np.array([1, -1]) - 0.5)                              # "either, but not both"
print(out.tolist())
# [0, 1, 1, 0]
```

Without the activation, any stack of layers collapses into a single linear function.

| Activation | Output | Typical use |
|------------|--------|-------------|
| **ReLU** `max(0, z)` | 0 upwards | Hidden layers, the usual default |
| **tanh** | -1 to 1 | Hidden layers in small or recurrent networks |
| **sigmoid** | 0 to 1 | A yes/no probability at the output |
| **softmax** | Probabilities summing to 1 | Choosing one of many classes |

## 4. How it learns

1. **Forward pass:** compute the prediction layer by layer and keep the intermediate values.
2. **Loss:** compare with the label.
3. **Backward pass (backpropagation):** apply the chain rule from the loss back to every weight.
4. **Update:** move each weight against its gradient.

The backward pass costs about as much as the forward pass, which is what makes training large networks possible. Frameworks do it for you (**automatic differentiation**).

## 5. What training well involves

| Problem | Usual tool |
|---------|------------|
| Too much data for one step | Mini-batches |
| Slow or zig-zag descent | Momentum, Adam, learning-rate schedules |
| Signal fades or explodes across layers | He or Xavier initialisation, normalisation |
| Early layers stop learning | ReLU, residual connections |
| Network memorises noise | More data, weight decay, dropout, early stopping |

## 6. Shapes of network

| Kind | Idea | Used for |
|------|------|----------|
| Fully connected | Every input feeds every neuron | Tables, final layers |
| Convolutional | A small filter shared across positions | Images, audio |
| Recurrent | A state carried along a sequence | Older language and time-series models |
| Transformer | Attention between all positions | Text, and increasingly images and audio |

Transformers are covered in [large language models and retrieval](../llms-and-retrieval/README.md). The matrix and derivative tools behind all of these are in [linear algebra](../../00-foundations/math-for-cs/linear-algebra.md) and [calculus and gradients](../../00-foundations/math-for-cs/calculus-and-gradients.md).

### Counting parameters

A fully connected layer has `inputs * outputs` weights plus `outputs` biases. For a small digit classifier with 784 pixels, one hidden layer of 128 and 10 classes:

```python
def dense(n_in, n_out):
    return n_in * n_out + n_out

print(dense(784, 128), dense(128, 10), dense(784, 128) + dense(128, 10))
# 100480 1290 101770
```

Almost all the parameters are in the first layer, because every pixel connects to every neuron. Convolution exists to avoid exactly that.

## 7. When not to use one

- The data is a small table: try linear models and trees first.
- Every decision has to be explained to the person affected.
- A clear rule already solves the problem.
- There is no way to collect labelled examples or a model already trained on similar data.

## 8. When training fails

Check in this order; each step is cheaper than the next idea.

1. Look at a few inputs and labels exactly as the network receives them.
2. Check the first loss: with `C` balanced classes it should be near `ln C`.
3. Try to overfit a tiny batch. If the loss will not approach zero, suspect a bug.
4. Change the learning rate by factors of 10.
5. Watch training and validation loss together: both high means underfitting, a widening gap means overfitting.

## 9. Common mistakes

- Leaving out the activation between layers.
- Setting all initial weights to the same value, so hidden neurons stay identical.
- A learning rate that is far too high or too low.
- Writing a backward pass without a numerical gradient check.
- Watching only the training loss.
- Reaching for a bigger network before checking the data.
- Reading a high output probability as certainty.

## 10. Where it appears in real systems

Image recognition and defect inspection, speech recognition, translation, recommendation embeddings, and the language models behind chat assistants. Matrix multiplication dominates the cost, so they are usually trained on GPUs or other accelerators.

For small tables of data, trees or linear models are often as good and easier to explain.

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
| What are softmax and cross-entropy? | Softmax turns scores into probabilities; cross-entropy is minus the log probability of the correct class. |
| What is a mini-batch and an epoch? | A mini-batch is the sample used for one update; an epoch is one pass over all the data. |
| Why convolution for images? | One small filter is reused at every position, so far fewer weights are needed. |

Back to the [part overview](../README.md).
