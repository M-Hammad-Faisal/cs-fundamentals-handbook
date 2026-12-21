# Neural Networks: Exercises

These problems go with the [Neural Networks lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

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
# [0.0, 1.0, 1.0, 0.0]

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
# True 2.6049609524851376e-11

A1 = rng.normal(size=(3, 5)); A2 = rng.normal(size=(5, 2))
v = rng.normal(size=(1, 3))
# True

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
# 0.7616 -1.2599 0.8399 0.42
eps = 1e-6
num = (np.tanh((2.0 + eps) * -3.0 + 7.0) - np.tanh((2.0 - eps) * -3.0 + 7.0)) / (2 * eps)
# -1.2599
```

</details>

## Problems

### Neural Networks from Scratch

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Neural Networks from Scratch](01-neural-networks-from-scratch.md)
