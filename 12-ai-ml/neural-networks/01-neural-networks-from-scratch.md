# Neural Networks from Scratch: Neurons, Layers and Backpropagation

**Prerequisites:** [Machine learning from scratch](../ml-foundations/01-machine-learning-from-scratch.md) (loss, gradient descent, logistic regression) and [NumPy essentials](../../08-modern-python/data-with-numpy-pandas/01-numpy-and-pandas-essentials.md). You do not need calculus beyond "the slope of a curve", and the one rule we use (the chain rule) is explained below.

## 1. In plain words

A **neuron** is the logistic regression you already know: multiply each input by a weight, add them up with a bias, and pass the result through a **non-linear function** (an *activation*). A **neural network** is many neurons arranged in **layers**, where each layer's outputs are the next layer's inputs. The network is still just a function with adjustable parameters, trained by the same loop as before: predict, measure the loss, nudge every parameter down its gradient.

The new problem is **how to compute the gradient for parameters buried several layers deep**. The answer is **backpropagation**: apply the **chain rule** from calculus, working backwards from the loss. The chain rule says that if `c` depends on `b` and `b` depends on `a`, then "how much `c` changes when `a` changes" is "how much `c` changes with `b`" times "how much `b` changes with `a`". Backpropagation is that sentence applied layer by layer, reusing the numbers computed on the way forward.

## 2. One neuron, and what it cannot do

A single neuron draws one straight line through the input space and says "above the line: 1, below: 0". The classic **perceptron** learning rule nudges the weights whenever it makes a mistake.

```python
import numpy as np

inputs = np.array([[0, 0], [0, 1], [1, 0], [1, 1]])

def train_perceptron(targets, epochs=25):
    w = np.zeros(2)
    b = 0.0
    for _ in range(epochs):
        for x, t in zip(inputs, targets):
            out = 1 if x @ w + b > 0 else 0
            w += (t - out) * x                               # a mistake moves the weights toward the right answer
            b += (t - out)
    return [1 if x @ w + b > 0 else 0 for x in inputs]

for name, t in (("AND", [0, 0, 0, 1]), ("OR", [0, 1, 1, 1]), ("XOR", [0, 1, 1, 0])):
    outs = train_perceptron(t)
    print(name, outs, outs == t)
# AND [0, 0, 0, 1] True
# OR [0, 1, 1, 1] True
# XOR [1, 1, 0, 0] False
```

It learns AND and OR but never XOR ("exactly one input is on"). No single straight line separates the XOR cases `(0,1), (1,0)` from `(0,0), (1,1)`, so XOR is not **linearly separable**. Minsky and Papert analysed limits like this in their 1969 book *Perceptrons*, which is often (though not without dispute) blamed for cooling interest in neural networks. Stacking neurons into trained layers gets past the limit.

## 3. A two-layer network, forward and backward

Add a **hidden layer** of four neurons between input and output. The forward pass (with `X` the inputs, one row per example):

```
z1 = X @ W1 + b1        hidden pre-activation
h  = tanh(z1)           hidden activation (squashes to -1..1)
z2 = h @ W2 + b2        output pre-activation
p  = sigmoid(z2)        predicted probability
loss = -mean( y*log(p) + (1-y)*log(1-p) )     cross-entropy
```

The backward pass applies the chain rule from the loss back to each parameter. With `N` examples:

```
dz2 = (p - y) / N                  # cross-entropy through a sigmoid simplifies to this
dW2 = h.T @ dz2     db2 = sum(dz2)
dh  = dz2 @ W2.T                   # push the error back through W2
dz1 = dh * (1 - h**2)              # tanh has slope 1 - tanh(z)^2
dW1 = X.T @ dz1     db1 = sum(dz1)
```

Each line reuses a value from the line above, which is why backpropagation costs about as much as the forward pass.

```python
X = inputs.astype(float)
Y = np.array([[0.0], [1.0], [1.0], [0.0]])                   # XOR targets
rng = np.random.default_rng(1)
W1 = rng.normal(0, 1, (2, 4)); b1 = np.zeros(4)              # small random start
W2 = rng.normal(0, 1, (4, 1)); b2 = np.zeros(1)

def sigmoid(z):
    return 1 / (1 + np.exp(-z))

for step in range(5001):
    h = np.tanh(X @ W1 + b1)                                 # forward
    p = sigmoid(h @ W2 + b2)
    loss = -(Y * np.log(p) + (1 - Y) * np.log(1 - p)).mean()
    dz2 = (p - Y) / len(X)                                   # backward
    dW2 = h.T @ dz2; db2 = dz2.sum(axis=0)
    dh = dz2 @ W2.T
    dz1 = dh * (1 - h ** 2)
    dW1 = X.T @ dz1; db1 = dz1.sum(axis=0)
    W1 -= 0.5 * dW1; b1 -= 0.5 * db1; W2 -= 0.5 * dW2; b2 -= 0.5 * db2      # gradient descent step
    if step in (0, 100, 1000, 5000):
        print(step, round(loss, 4))
# 0 0.6712
# 100 0.1231
# 1000 0.0051
# 5000 0.0009
print(p.round(2).ravel().tolist())
# [0.0, 1.0, 1.0, 0.0]
```

The network solved XOR: the hidden layer learned to re-describe the four points so that a single line can separate them. That is the central idea of deep learning: **layers learn useful intermediate representations**.

**Check your backpropagation with a numerical gradient.** Nudge one parameter up and down by a tiny `eps`, see how the loss changes, and compare with the formula. If they agree, the derivation is almost certainly right. Professionals do this whenever they write a new layer.

```python
def loss_fn(W1, b1, W2, b2):
    h = np.tanh(X @ W1 + b1)
    p = sigmoid(h @ W2 + b2)
    return -(Y * np.log(p) + (1 - Y) * np.log(1 - p)).mean()

h = np.tanh(X @ W1 + b1); p = sigmoid(h @ W2 + b2)
dz2 = (p - Y) / len(X); dW2 = h.T @ dz2
dz1 = (dz2 @ W2.T) * (1 - h ** 2); dW1 = X.T @ dz1           # analytic gradient from backprop
eps = 1e-6
numeric = np.zeros_like(W1)
for i in range(W1.shape[0]):
    for j in range(W1.shape[1]):
        W1[i, j] += eps; up = loss_fn(W1, b1, W2, b2)
        W1[i, j] -= 2 * eps; down = loss_fn(W1, b1, W2, b2)
        W1[i, j] += eps                                      # restore
        numeric[i, j] = (up - down) / (2 * eps)
print(float(np.abs(numeric - dW1).max()) < 1e-6, float(np.abs(numeric - dW1).max()))
# True 2.6049609524851376e-11
```

The two methods agree to eleven decimal places.

## 4. Why the non-linearity matters

Without an activation function, stacked layers collapse: a linear function of a linear function is still one linear function.

```python
A1 = rng.normal(size=(3, 5)); A2 = rng.normal(size=(5, 2))
v = rng.normal(size=(1, 3))
print(np.allclose((v @ A1) @ A2, v @ (A1 @ A2)))
# True
```

Two layers without activations are exactly one layer with the weight matrix `A1 @ A2`. The activation is what lets depth add power. Common choices:

| Activation | Formula | Notes |
|------------|---------|-------|
| **ReLU** | `max(0, z)` | the default for hidden layers: cheap and gradients do not fade for positive `z` |
| **tanh** | `(e^z - e^-z) / (e^z + e^-z)` | output in -1..1, centred; fades for large `|z|` |
| **sigmoid** | `1 / (1 + e^-z)` | output in 0..1; used for probabilities at the output |
| **softmax** | `e^zi / sum(e^zj)` | turns a vector into probabilities that sum to 1 (multi-class output) |

## 5. A task a straight line cannot solve

Points in two rings: an inner ring of radius 1 and an outer ring of radius 2.2, with noise. No straight line separates them, so logistic regression should fail and a small network should succeed.

```python
rng = np.random.default_rng(4)
angles = rng.uniform(0, 2 * np.pi, 400)
radius = np.where(np.arange(400) < 200, 1.0, 2.2) + rng.normal(0, 0.15, 400)
P = np.column_stack([radius * np.cos(angles), radius * np.sin(angles)])
T = (np.arange(400) >= 200).astype(float).reshape(-1, 1)     # 0 = inner ring, 1 = outer ring
order = rng.permutation(400)
P, T = P[order], T[order]
Ptrain, Ttrain, Ptest, Ttest = P[:300], T[:300], P[300:], T[300:]

def fit_logistic(steps=3000, lr=0.5):
    w = np.zeros((2, 1)); b = np.zeros(1)
    for _ in range(steps):
        p = sigmoid(Ptrain @ w + b)
        dz = (p - Ttrain) / len(Ptrain)
        w -= lr * (Ptrain.T @ dz); b -= lr * dz.sum(axis=0)
    return lambda Q: sigmoid(Q @ w + b) >= 0.5

def fit_mlp(hidden, steps=3000, lr=0.5, seed=0):
    r = np.random.default_rng(seed)
    W1 = r.normal(0, 1, (2, hidden)); b1 = np.zeros(hidden)
    W2 = r.normal(0, 1, (hidden, 1)); b2 = np.zeros(1)
    for _ in range(steps):
        h = np.tanh(Ptrain @ W1 + b1)
        p = sigmoid(h @ W2 + b2)
        dz2 = (p - Ttrain) / len(Ptrain)
        dz1 = (dz2 @ W2.T) * (1 - h ** 2)
        W2 -= lr * (h.T @ dz2); b2 -= lr * dz2.sum(axis=0)
        W1 -= lr * (Ptrain.T @ dz1); b1 -= lr * dz1.sum(axis=0)
    return lambda Q: sigmoid(np.tanh(Q @ W1 + b1) @ W2 + b2) >= 0.5

for name, predict in (("linear", fit_logistic()), ("mlp-8", fit_mlp(8))):
    print(name, (predict(Ptrain) == Ttrain).mean().round(3), (predict(Ptest) == Ttest).mean().round(3))
# linear 0.513 0.54
# mlp-8 1.0 1.0
```

The linear model is no better than a coin flip (about 51 percent on training data and 54 percent on the held-out test points), while the network with eight hidden neurons separates the rings perfectly on both. Same data, same loss, same training loop; only the model changed.

## 6. Backpropagation on any graph: a tiny autograd engine

We wrote the gradients of one particular network by hand. Real frameworks (PyTorch, JAX, TensorFlow) do something more general: they record every operation as a node in a **computation graph** and run the chain rule backwards automatically (**automatic differentiation**, "autograd"). Here is the whole idea in about 40 lines for single numbers:

```python
class Value:
    def __init__(self, data, parents=()):
        self.data, self.grad, self._parents, self._backward = data, 0.0, parents, lambda: None

    def __add__(self, other):
        other = other if isinstance(other, Value) else Value(other)
        out = Value(self.data + other.data, (self, other))
        def backward():
            self.grad += out.grad                            # d(a+b)/da = 1
            other.grad += out.grad
        out._backward = backward
        return out

    def __mul__(self, other):
        other = other if isinstance(other, Value) else Value(other)
        out = Value(self.data * other.data, (self, other))
        def backward():
            self.grad += other.data * out.grad               # d(a*b)/da = b
            other.grad += self.data * out.grad
        out._backward = backward
        return out

    def tanh(self):
        t = float(np.tanh(self.data))
        out = Value(t, (self,))
        def backward():
            self.grad += (1 - t ** 2) * out.grad             # d tanh(a)/da = 1 - tanh(a)^2
        out._backward = backward
        return out

    def backward(self):
        order, seen = [], set()
        def visit(v):                                        # topological order: parents before children
            if v not in seen:
                seen.add(v)
                for parent in v._parents:
                    visit(parent)
                order.append(v)
        visit(self)
        self.grad = 1.0                                      # d(loss)/d(loss) = 1
        for v in reversed(order):
            v._backward()

a, b_, c = Value(2.0), Value(-3.0), Value(7.0)
f = (a * b_ + c).tanh()                                      # f = tanh(a*b + c)
f.backward()
print(round(f.data, 4), round(a.grad, 4), round(b_.grad, 4), round(c.grad, 4))
# 0.7616 -1.2599 0.8399 0.42
eps = 1e-6
num = (np.tanh((2.0 + eps) * -3.0 + 7.0) - np.tanh((2.0 - eps) * -3.0 + 7.0)) / (2 * eps)
print(round(float(num), 4))
# -1.2599
```

Each operation knows only its **local** derivative, and `backward` multiplies them along the graph. The result for `a` (-1.2599) matches the numerical slope. A real framework does the same with whole arrays (tensors) instead of single numbers and adds hundreds of operations plus GPU kernels.

## 7. What changes in real projects

- **Mini-batches:** instead of all the data per step, use random batches of, say, 32 to 512 examples. A pass through all the data is an **epoch**.
- **Better optimisers:** **momentum** and **Adam** adapt the step for each parameter and train much faster than plain gradient descent.
- **Initialisation:** weights start as small random numbers (never all equal, see Practice 5); schemes such as He or Xavier keep the signal's size steady across layers.
- **Vanishing and exploding gradients:** in deep networks the gradient is a product of many factors; if each is below 1 it shrinks to nothing (early layers stop learning), if above 1 it explodes. ReLU, careful initialisation, normalisation layers and **residual connections** (add the input to the output of a block) are the standard fixes.
- **Regularisation:** **weight decay** (penalise large weights), **dropout** (randomly switch off neurons during training), early stopping and data augmentation fight overfitting.
- **Architectures:** layers can be specialised: **convolutional** networks share weights across image positions, **recurrent** networks carry state through a sequence, and **transformers** (next topic) use attention.
- **Hardware:** matrix multiplication dominates the cost, which is why GPUs and TPUs, which do it quickly in parallel, matter so much to deep learning.

## 8. Common mistakes

- Forgetting the non-linearity between layers (the network is then just a linear model).
- Initialising every weight to the same value (including zero): all hidden neurons stay identical and learn the same thing.
- A learning rate that is too high (loss turns `nan`) or too low (nothing seems to happen). Try values spaced by factors of 10.
- Not shuffling the training data, or leaking test data into training.
- Judging by training loss only; always watch validation loss.
- Writing backpropagation by hand and not gradient-checking it.
- Assuming a bigger network is always better: more parameters need more data and overfit more easily.
- Treating output probabilities as certainty: an untrained or overconfident network can output 0.99 and be wrong.

## 9. Two real-world examples

**Example 1: Reading handwritten digits.** In 1989 researchers trained a network to read handwritten ZIP code digits from US mail, and by 1998 a system built on convolutional networks was reading amounts on several million US cheques a day. A convolutional network takes the pixel grid of a digit and passes it through layers that, roughly speaking, respond first to edges and later to larger shapes, ending in ten outputs, one per digit. It learns with the same kind of training loop as this lesson. By 2015 researchers were describing such networks as comparable with people at recognising handwritten digits.

**Example 2: Learning the next song (a made-up design).** Suppose a streaming service trains a network to predict which track a listener will play next from their recent history. Each song becomes a learned vector (an **embedding**); the network's hidden layers combine the vectors of recent songs into a prediction. The engineering effort is mostly in data pipelines, evaluation on future (not shuffled) data and monitoring for drift, not in the network itself.

## 10. Practice

1. How many parameters does a network with 2 inputs, 4 hidden neurons and 1 output have (weights and biases)?
2. The derivative of `tanh` is `1 - tanh(z)²`. Compute it at `z = 0` and at `z = 5`. What does the second number tell you about training when neurons saturate?
3. Use the `Value` class to compute the gradient of `f = x * x + x` at `x = 3`. Check it against the formula `2x + 1`. Why does the code use `+=` for gradients?
4. What does a gradient check compare, and why use a central difference `(f(x+eps) - f(x-eps)) / (2*eps)`?
5. Train the XOR network with every weight and bias starting at zero. What happens to the outputs, and why?
6. Name three ways to reduce overfitting in a neural network.

<details>
<summary>Solutions</summary>

1. Input to hidden: `2 * 4` weights plus 4 biases; hidden to output: `4 * 1` weights plus 1 bias. Total `8 + 4 + 4 + 1 = 17`.
2. ```python
   print(float(1 - np.tanh(5.0) ** 2), round(float(1 - np.tanh(0.0) ** 2), 1))
   # 0.0001815832309438603 1.0
   ```
   At `z = 0` the slope is 1; at `z = 5` it is about 0.00018. A **saturated** neuron passes almost no gradient back, so the weights feeding it barely change (the **vanishing gradient** problem). This is one reason ReLU replaced tanh and sigmoid in hidden layers.
3. ```python
   x = Value(3.0)
   f = x * x + x
   f.backward()
   print(f.data, x.grad)
   # 12.0 7.0
   ```
   `2 * 3 + 1 = 7`, which matches. The node `x` is used three times (twice in the product and once in the sum), and each use contributes a part of the gradient, so every `backward` function must **add** (`+=`) to the node's gradient instead of overwriting it.
4. It compares the gradient from your backpropagation code with a numerical estimate of the slope obtained by nudging a parameter. The central difference has error proportional to `eps²` instead of `eps` for the one-sided version, so it is accurate enough to catch real mistakes.
5. ```python
   W1 = np.zeros((2, 4)); b1 = np.zeros(4); W2 = np.zeros((4, 1)); b2 = np.zeros(1)
   for _ in range(2000):
       h = np.tanh(X @ W1 + b1); p = sigmoid(h @ W2 + b2)
       dz2 = (p - Y) / 4; dW2 = h.T @ dz2; dz1 = (dz2 @ W2.T) * (1 - h ** 2)
       W1 -= 0.5 * (X.T @ dz1); b1 -= 0.5 * dz1.sum(axis=0); W2 -= 0.5 * dW2; b2 -= 0.5 * dz2.sum(axis=0)
   print(p.round(2).ravel().tolist())
   # [0.5, 0.5, 0.5, 0.5]
   ```
   The network never learns. With `W2` all zeros, no gradient reaches the hidden layer, and with identical hidden neurons it could not tell them apart anyway: they would all get the same update (the **symmetry** problem). Random initialisation breaks the symmetry.
6. For example: more training data or data augmentation, a smaller network, weight decay, dropout, early stopping when the validation loss starts to rise.

</details>

## 11. Check yourself

1. What does one neuron compute?
2. Why can a single neuron not learn XOR?
3. What is the role of the activation function?
4. In one sentence, what is backpropagation?
5. What is a gradient check?
6. What is the vanishing gradient problem and two fixes?
7. Why are random initial weights better than all zeros?
8. How does an autograd engine differ from a hand-written backward pass?

<details>
<summary>Answers</summary>

1. A weighted sum of its inputs plus a bias, passed through a non-linear activation function.
2. It can only split the input space with one straight line, and no line separates the XOR cases (it is not linearly separable).
3. It makes each layer non-linear, so stacking layers adds expressive power; without it any number of layers collapses into one linear function.
4. The chain rule applied from the loss backwards through the network, giving the gradient of every parameter while reusing the values computed in the forward pass.
5. A comparison of the gradient from your backpropagation code with a numerical estimate obtained by nudging each parameter; they should agree closely.
6. In deep networks the gradient is a product of many small factors and shrinks towards zero, so early layers stop learning. Fixes include ReLU activations, careful initialisation, normalisation layers and residual connections.
7. With identical weights all hidden neurons compute and learn the same thing; random values break the symmetry so each neuron can specialise.
8. An autograd engine records the operations as a graph while running the forward pass and applies the chain rule automatically for any combination of operations, instead of you deriving the formulas for one fixed network.

</details>

[Back to AI and Machine Learning](../README.md)
