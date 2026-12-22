# Neural Networks: Exercises

These problems go with the [Neural Networks lesson](README.md). Try each one before opening its solution.

## Problems

### Neural Networks from Scratch

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

1. How many parameters does a network with 2 inputs, 4 hidden neurons and 1 output have (weights and biases)?
2. The derivative of `tanh` is `1 - tanh(z)²`. Compute it at `z = 0` and at `z = 5`. What does the second number tell you about training when neurons saturate?
3. Use the `Value` class to compute the gradient of `f = x * x + x` at `x = 3`. Check it against the formula `2x + 1`. Why does the code use `+=` for gradients?
4. What does a gradient check compare, and why use a central difference `(f(x+eps) - f(x-eps)) / (2*eps)`?
5. Train the XOR network with every weight and bias starting at zero. What happens to the outputs, and why?
6. Name three ways to reduce overfitting in a neural network.

<details>
<summary>Solutions</summary>

1. Input to hidden: `2 * 4` weights plus 4 biases; hidden to output: `4 * 1` weights plus 1 bias. Total `8 + 4 + 4 + 1 = 17`.
2. ```python no-run
   print(float(1 - np.tanh(5.0) ** 2), round(float(1 - np.tanh(0.0) ** 2), 1))
   # 0.0001815832309438603 1.0
   ```
   At `z = 0` the slope is 1; at `z = 5` it is about 0.00018. A **saturated** neuron passes almost no gradient back, so the weights feeding it barely change (the **vanishing gradient** problem). This is one reason ReLU replaced tanh and sigmoid in hidden layers.
3. ```python no-run
   x = Value(3.0)
   f = x * x + x
   f.backward()
   print(f.data, x.grad)
   # 12.0 7.0
   ```
   `2 * 3 + 1 = 7`, which matches. The node `x` is used three times (twice in the product and once in the sum), and each use contributes a part of the gradient, so every `backward` function must **add** (`+=`) to the node's gradient instead of overwriting it.
4. It compares the gradient from your backpropagation code with a numerical estimate of the slope obtained by nudging a parameter. The central difference has error proportional to `eps²` instead of `eps` for the one-sided version, so it is accurate enough to catch real mistakes.
5. ```python no-run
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

### Training Neural Networks in Practice

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import numpy as np

def softmax(z):
    z = z - z.max(axis=-1, keepdims=True)                    # avoids overflow, changes nothing
    e = np.exp(z)
    return e / e.sum(axis=-1, keepdims=True)

scores = np.array([2.0, 1.0, -1.0])
p = softmax(scores)
# [0.705, 0.259, 0.035] 1.0
# [0.705, 0.259, 0.035]

for right in (0.9, 0.5, 0.1, 0.01):
    print(right, round(float(-np.log(right)), 2))
# 0.9 0.11
# 0.5 0.69
# 0.1 2.3
# 0.01 4.61

def ce(z, target):
    return float(-np.log(softmax(z)[target]))

analytic = softmax(scores) - np.array([0.0, 1.0, 0.0])       # correct class is 1
eps = 1e-6
numeric = np.array([(ce(scores + eps * d, 1) - ce(scores - eps * d, 1)) / (2 * eps) for d in np.eye(3)])
# [0.705, -0.741, 0.035]
# [0.705, -0.741, 0.035]

def make_blobs(n_per_class, spread, seed):
    rng = np.random.default_rng(seed)
    centres = np.array([[0.0, 1.5], [-1.3, -0.8], [1.3, -0.8]])
    X = np.vstack([rng.normal(c, spread, (n_per_class, 2)) for c in centres])
    y = np.repeat(np.arange(3), n_per_class)
    order = rng.permutation(len(y))
    return X[order], y[order]

def train(X, y, batch, epochs=5, lr=0.3, hidden=16, seed=0):
    rng = np.random.default_rng(seed)
    W1 = rng.normal(0, 0.5, (2, hidden)); b1 = np.zeros(hidden)
    W2 = rng.normal(0, 0.5, (hidden, 3)); b2 = np.zeros(3)
    steps = 0
    for _ in range(epochs):
        order = rng.permutation(len(y))                      # reshuffle every epoch
        for start in range(0, len(y), batch):
            i = order[start:start + batch]
            h = np.tanh(X[i] @ W1 + b1)
            d2 = softmax(h @ W2 + b2)
            d2[np.arange(len(i)), y[i]] -= 1                 # probabilities minus one-hot
            d2 /= len(i)
            d1 = (d2 @ W2.T) * (1 - h ** 2)
            W2 -= lr * (h.T @ d2); b2 -= lr * d2.sum(axis=0)
            W1 -= lr * (X[i].T @ d1); b1 -= lr * d1.sum(axis=0)
            steps += 1
    probs = softmax(np.tanh(X @ W1 + b1) @ W2 + b2)
    loss = float(-np.log(probs[np.arange(len(y)), y]).mean())
    return steps, loss, float((probs.argmax(axis=1) == y).mean())

X, y = make_blobs(200, 0.6, seed=1)
for batch in (600, 32, 1):
    steps, loss, acc = train(X, y, batch)
    print(batch, steps, round(loss, 2), round(acc, 2))
# 600 5 0.22 0.97
# 32 95 0.06 0.98
# 1 3000 0.13 0.96

curvature = np.array([1.0, 100.0])                           # flat in one direction, steep in the other

def loss(w):
    return float(0.5 * (curvature * w ** 2).sum())

def optimise(method, lr, steps=100):
    w = np.array([10.0, 1.0])
    v = np.zeros(2); m = np.zeros(2); s = np.zeros(2)
    for t in range(1, steps + 1):
        g = curvature * w
        if method == "sgd":
            w = w - lr * g
        elif method == "momentum":
            v = 0.9 * v + g
            w = w - lr * v
        else:                                                # adam
            m = 0.9 * m + 0.1 * g
            s = 0.999 * s + 0.001 * g ** 2
            w = w - lr * (m / (1 - 0.9 ** t)) / (np.sqrt(s / (1 - 0.999 ** t)) + 1e-8)
    return loss(w)

for method, lr in (("sgd", 0.019), ("sgd", 0.021), ("momentum", 0.01), ("adam", 0.5)):
    print(method, lr, f"{optimise(method, lr):.0e}")
# 100.0
# sgd 0.019 1e+00
# sgd 0.021 9e+09
# momentum 0.01 4e-04
# adam 0.5 2e-03

def signal_after(depth, scale, activation, width=256):
    rng = np.random.default_rng(0)
    h = rng.normal(0, 1, (500, width))
    for _ in range(depth):
        h = activation(h @ rng.normal(0, scale, (width, width)))
    return float(h.std())

def relu(z):
    return np.maximum(0, z)

n = 256
for name, scale in (("too small", 0.01), ("too large", 0.2), ("Xavier", (1 / n) ** 0.5), ("He", (2 / n) ** 0.5)):
    print(f"{name:10} tanh={signal_after(20, scale, np.tanh):.0e} relu={signal_after(20, scale, relu):.0e}")
# too small  tanh=1e-16 relu=1e-19
# too large  tanh=8e-01 relu=1e+07
# Xavier     tanh=2e-01 relu=1e-03
# He         tanh=6e-01 relu=1e+00

def layer_gradients(activation, slope, scale, depth=15, width=64, residual=False):
    rng = np.random.default_rng(0)
    h = rng.normal(0, 1, (100, width))
    weights, zs = [], []
    for _ in range(depth):
        W = rng.normal(0, scale, (width, width))
        z = h @ W
        weights.append(W); zs.append(z)
        h = h + activation(z) if residual else activation(z)
    grad = np.ones_like(h) / h.size                          # gradient of the mean output
    sizes = []
    for W, z in zip(weights[::-1], zs[::-1]):
        d = grad * slope(z)
        sizes.append(float(np.abs(d).mean()))
        grad = d @ W.T + (grad if residual else 0)
    return sizes[-1], sizes[0]                               # first layer, last layer

def sigmoid(z):
    return 1 / (1 + np.exp(-z))

kinds = {
    "sigmoid": (sigmoid, lambda z: sigmoid(z) * (1 - sigmoid(z)), (1 / 64) ** 0.5),
    "tanh": (np.tanh, lambda z: 1 - np.tanh(z) ** 2, (1 / 64) ** 0.5),
    "relu": (relu, lambda z: (z > 0).astype(float), (2 / 64) ** 0.5),
}
for name, (f, df, scale) in kinds.items():
    first, last = layer_gradients(f, df, scale)
    print(f"{name:8} first/last = {first / last:.0e}")
# sigmoid  first/last = 1e-09
# tanh     first/last = 2e-01
# relu     first/last = 3e+00

f, df, scale = kinds["sigmoid"]
first, last = layer_gradients(f, df, scale, residual=True)
# True

def fit(decay=0.0, dropout=0.0, steps=3000, lr=0.5, hidden=64):
    Xtr, ytr = make_blobs(15, 1.1, seed=2)                   # 45 noisy training points
    Xva, yva = make_blobs(300, 1.1, seed=3)                  # 900 held-out points
    rng = np.random.default_rng(0)
    W1 = rng.normal(0, 1, (2, hidden)); b1 = np.zeros(hidden)
    W2 = rng.normal(0, 0.1, (hidden, 3)); b2 = np.zeros(3)

    def nll(Xs, ys):
        p = softmax(np.tanh(Xs @ W1 + b1) @ W2 + b2)
        return float(-np.log(p[np.arange(len(ys)), ys] + 1e-12).mean())

    best = (99.0, 0)
    for step in range(1, steps + 1):
        h = np.tanh(Xtr @ W1 + b1)
        keep = (rng.random(h.shape) >= dropout) / (1 - dropout)
        hd = h * keep
        d2 = softmax(hd @ W2 + b2)
        d2[np.arange(len(ytr)), ytr] -= 1
        d2 /= len(ytr)
        d1 = (d2 @ W2.T) * keep * (1 - h ** 2)
        W2 -= lr * (hd.T @ d2 + decay * W2); b2 -= lr * d2.sum(axis=0)
        W1 -= lr * (Xtr.T @ d1 + decay * W1); b1 -= lr * d1.sum(axis=0)
        if step % 10 == 0:
            v = nll(Xva, yva)
            if v < best[0]:
                best = (v, step)
    return nll(Xtr, ytr), nll(Xva, yva), best

plain = fit()
decayed = fit(decay=0.01)
dropped = fit(dropout=0.5)
for name, (tr, va, _) in (("plain", plain), ("weight decay", decayed), ("dropout", dropped)):
    print(f"{name:13} train={tr:.1f} held-out={va:.1f}")
best_loss, best_step = plain[2]
# plain         train=0.0 held-out=3.0
# weight decay  train=0.4 held-out=0.6
# dropout       train=0.3 held-out=0.6
# True True

def convolve(image, kernel):
    kh, kw = kernel.shape
    H, W = image.shape
    out = np.zeros((H - kh + 1, W - kw + 1))
    for r in range(out.shape[0]):
        for c in range(out.shape[1]):
            out[r, c] = (image[r:r + kh, c:c + kw] * kernel).sum()
    return out

image = np.zeros((6, 6))
image[:, 3:] = 1                                             # dark left half, bright right half
vertical = np.array([[-1.0, 0, 1], [-1, 0, 1], [-1, 0, 1]])
# [0, 3, 3, 0]
# [0, 0, 0, 0]

def out_size(n, k, padding=0, stride=1):
    return (n + 2 * padding - k) // stride + 1

# 26 28 14
# 529984 9

def max_pool(a, size=2):
    h, w = a.shape[0] // size, a.shape[1] // size
    return a[:h * size, :w * size].reshape(h, size, w, size).max(axis=(1, 3))

# [[3, 3], [3, 3]]

rng = np.random.default_rng(0)
images = rng.normal(0, 1, (20, 8, 8))
targets = [convolve(im, vertical) for im in images]
kernel = np.zeros((3, 3))
for step in range(200):
    grad = np.zeros((3, 3))
    for im, t in zip(images, targets):
        error = convolve(im, kernel) - t
        for i in range(3):
            for j in range(3):                               # every position shares weight (i, j)
                grad[i, j] += (error * im[i:i + 6, j:j + 6]).mean()
    kernel -= 0.3 * grad / len(images)
# [[-1.0, 0.0, 1.0], [-1.0, 0.0, 1.0], [-1.0, 0.0, 1.0]]
```

</details>

1. Compute the softmax of `[0, 0, 0, 0]` and the cross-entropy when the correct class is the third.
2. A data set has 10,000 examples and the batch size is 64. How many steps is one epoch, keeping the last partial batch?
3. With a constant gradient of 1, momentum uses `v = 0.9 * v + 1`. What value does `v` approach? Check with a loop.
4. What is the output side length for a 32-pixel input, a 5 by 5 filter, padding 2 and stride 1?
5. How many parameters does a convolution layer have with 3 input channels, 16 filters of size 3 by 3, and biases?
6. Why is the gradient reaching layer 1 of a 10-layer sigmoid network small? Give the largest possible product of the activation slopes alone.

<details>
<summary>Solutions</summary>

1. ```python no-run
   p = softmax(np.zeros(4))
   print(p.tolist(), round(float(-np.log(p[2])), 3))
   # [0.25, 0.25, 0.25, 0.25] 1.386
   ```
2. ```python no-run
   print((10_000 + 63) // 64)
   # 157
   ```
3. ```python no-run
   v = 0.0
   for _ in range(200):
       v = 0.9 * v + 1
   print(round(v, 2))
   # 10.0
   ```
   It approaches `1 / (1 - 0.9) = 10`, so steady gradients are amplified up to ten times.
4. `(32 + 4 - 5) // 1 + 1 = 32`: the size is preserved.
5. Each filter has `3 * 3 * 3 = 27` weights plus 1 bias, so `16 * 28 = 448`.
6. The chain rule multiplies one slope per layer and the sigmoid's slope is at most 0.25, so the slopes alone give at most `0.25 ** 10`, about one millionth. The weights also enter the product, so the real value can differ.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Neural Networks from Scratch](01-neural-networks-from-scratch.md) · [Training Neural Networks in Practice](02-training-neural-networks-in-practice.md)
