# Training Neural Networks in Practice: Softmax, Optimisers, Initialisation and Convolution

**Prerequisites:** [Neural networks from scratch](01-neural-networks-from-scratch.md) (forward pass, backpropagation, gradient check) and [Machine learning from scratch](../ml-foundations/01-machine-learning-from-scratch.md) (loss, learning rate, overfitting).

## 1. In plain words

The first lesson showed **how** a network learns. This one is about what makes it learn **well**: choosing among more than two classes, taking steps on small random samples, using a smarter step rule, starting from sensible weights, keeping the gradient alive through many layers, stopping the network from memorising, and reusing weights across an image.

Think of walking downhill in fog. You can survey the whole mountain before each step (slow), or feel the ground under a few footfalls and move (mini-batches). You can keep some speed from earlier steps (momentum) and take shorter steps where the ground is very steep (Adam). And where you start matters.

## 2. More than two classes: softmax and cross-entropy

For three or more classes the network gives one score (**logit**) per class. **Softmax** turns the scores into probabilities: exponentiate each one and divide by the total.

```python
import numpy as np

def softmax(z):
    z = z - z.max(axis=-1, keepdims=True)                    # avoids overflow, changes nothing
    e = np.exp(z)
    return e / e.sum(axis=-1, keepdims=True)

scores = np.array([2.0, 1.0, -1.0])
p = softmax(scores)
print(p.round(3).tolist(), round(float(p.sum()), 3))
print(softmax(scores + 1000).round(3).tolist())
# [0.705, 0.259, 0.035] 1.0
# [0.705, 0.259, 0.035]
```

Adding the same number to every score changes nothing, so subtracting the largest keeps `exp` from overflowing.

The loss is **cross-entropy**: minus the logarithm of the probability given to the correct class.

```python
for right in (0.9, 0.5, 0.1, 0.01):
    print(right, round(float(-np.log(right)), 2))
# 0.9 0.11
# 0.5 0.69
# 0.1 2.3
# 0.01 4.61
```

A confident right answer costs little; a confident wrong one costs a lot. With three classes, blind guessing costs `ln 3`, about 1.10, so a first loss far from that suggests a bug or badly scaled weights.

Softmax and cross-entropy together have a very simple gradient with respect to the scores: **probabilities minus the one-hot target** (a vector with 1 at the correct class and 0 elsewhere). A numerical check:

```python
def ce(z, target):
    return float(-np.log(softmax(z)[target]))

analytic = softmax(scores) - np.array([0.0, 1.0, 0.0])       # correct class is 1
eps = 1e-6
numeric = np.array([(ce(scores + eps * d, 1) - ce(scores - eps * d, 1)) / (2 * eps) for d in np.eye(3)])
print(analytic.round(3).tolist())
print(numeric.round(3).tolist())
# [0.705, -0.741, 0.035]
# [0.705, -0.741, 0.035]
```

The wrong classes are pushed down and the right class is pushed up, each in proportion to the mistake.

## 3. Mini-batches

Computing the gradient on all the data for every step is wasteful when the data is large. **Stochastic gradient descent (SGD)** with **mini-batches** shuffles the data, cuts it into batches and takes one step per batch. A full pass over the data is an **epoch**.

The data: three blobs of points, one per class, arranged so that a small network can separate them.

```python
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
```

All three read the data five times. The full batch made only 5 updates and has the highest loss. Batches of 32 made 95 updates and reached a much lower one. A batch of 1 updates most often, but each step is based on a single point, so it is noisy, and in real hardware it wastes the parallelism of the processor. Batches of 32 to 512 are a common compromise.

## 4. Momentum and Adam

Plain gradient descent struggles in a narrow valley: the loss is steep in one direction and nearly flat in another. A step small enough for the steep direction crawls along the flat one.

- **Momentum** keeps a running velocity: `v = 0.9 * v + gradient`, then `w -= lr * v`. Gradients that agree add up; gradients that flip sign cancel.
- **Adam** keeps a running average of the gradient (`m`) and of its square (`s`), and divides one by the square root of the other. Each parameter gets its own step size. The **bias correction** makes up for both averages starting at zero.

```python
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

print(loss(np.array([10.0, 1.0])))
for method, lr in (("sgd", 0.019), ("sgd", 0.021), ("momentum", 0.01), ("adam", 0.5)):
    print(method, lr, f"{optimise(method, lr):.0e}")
# 100.0
# sgd 0.019 1e+00
# sgd 0.021 9e+09
# momentum 0.01 4e-04
# adam 0.5 2e-03
```

The loss starts at 100. Plain SGD must keep `lr` below `2 / 100 = 0.02` or the steep direction explodes, as `0.021` shows. Momentum gets far lower in the same number of steps. Adam also copes well, although on a simple bowl like this it does not beat momentum: it is popular because it works reasonably on many problems with little tuning, not because it always wins.

A **learning-rate schedule** is the other common addition: start with a small warm-up, then decay, so early steps are safe and late steps settle.

## 5. Initialisation: keep the signal's size steady

Each layer multiplies the signal by its weights. If every layer makes it a little smaller, after many layers nothing is left; a little larger, and it blows up. Watch the spread of the activations after 20 layers of 256 neurons:

```python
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
```

- With **too small** weights the signal vanishes for both activations.
- With **too large** weights ReLU explodes, while tanh saturates near -1 and 1, where its slope is almost zero.
- **Xavier (Glorot)**, a standard deviation of about `sqrt(1 / inputs)`, suits tanh and similar activations.
- **He**, `sqrt(2 / inputs)`, suits ReLU: ReLU zeroes about half the values, and the factor 2 makes up for it.

## 6. Vanishing gradients

The backward pass multiplies too. Each sigmoid layer contributes a slope of at most 0.25, so the gradient reaching the first layer of a deep sigmoid network is tiny. The function below measures the size of the gradient at the first and last layer of a 15-layer network.

```python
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
```

A ratio near 1 means the early layers learn about as fast as the late ones. Sigmoid loses many orders of magnitude; tanh and ReLU (with matching initialisation) hold up far better.

**Residual connections** give the gradient a shortcut: the layer computes `h + f(h)`, so the backward pass always has an unchanged copy of the gradient to pass on.

```python
f, df, scale = kinds["sigmoid"]
first, last = layer_gradients(f, df, scale, residual=True)
print(first > last)
# True
```

Even with sigmoid, the first layer now receives at least as much gradient as the last. **Normalisation layers** (batch or layer normalisation) rescale values between layers and also help training stay stable and fast. **Exploding** gradients are usually tamed with **gradient clipping**: if the gradient's length exceeds a limit, scale it down.

## 7. Regularisation for networks

A large network can memorise a small noisy data set. Three common brakes:

- **Weight decay:** shrink every weight a little on every step.
- **Dropout:** during training, switch off a random share of hidden neurons and scale up the rest, so no neuron can rely on one particular partner. Use all neurons at prediction time.
- **Early stopping:** watch the loss on held-out data and keep the weights from the best moment.

```python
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
print(best_step < 1000, best_loss < plain[1])
# plain         train=0.0 held-out=3.0
# weight decay  train=0.4 held-out=0.6
# dropout       train=0.3 held-out=0.6
# True True
```

The plain network drives the training loss down and does worse on held-out points. Weight decay keeps the two much closer. For the plain network the best held-out loss came early in training, so **early stopping** would have kept a better model than training to the end. How much each brake helps depends on the problem; measure it on held-out data.

## 8. Convolution from scratch

An image of 28 by 28 pixels has 784 inputs. A fully connected layer gives each output its own weight for every pixel and must learn an edge separately at every position. A **convolution** slides one small filter across the image, reusing the same weights everywhere.

```python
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
print(convolve(image, vertical).astype(int).tolist()[0])
print(convolve(image, vertical.T).astype(int).tolist()[0])
# [0, 3, 3, 0]
# [0, 0, 0, 0]
```

The first filter answers strongly where brightness changes from left to right; the turned filter looks for a top-to-bottom change and finds none. The output is called a **feature map**. (Deep learning libraries call this operation convolution, although strictly it is cross-correlation: the filter is not flipped.)

The output size along one side is `(input + 2 * padding - kernel) // stride + 1`. **Padding** adds a border of zeros, and **stride** is how far the filter jumps.

```python
def out_size(n, k, padding=0, stride=1):
    return (n + 2 * padding - k) // stride + 1

print(out_size(28, 3), out_size(28, 3, padding=1), out_size(28, 3, padding=1, stride=2))
print(28 * 28 * 26 * 26, 3 * 3)
# 26 28 14
# 529984 9
```

The last line compares the weights needed to map 28 by 28 pixels to 26 by 26 outputs: fully connected against one shared 3 by 3 filter (biases not counted).

**Max pooling** keeps the largest value in each small square, shrinking the map and making it less sensitive to small shifts.

```python
def max_pool(a, size=2):
    h, w = a.shape[0] // size, a.shape[1] // size
    return a[:h * size, :w * size].reshape(h, size, w, size).max(axis=(1, 3))

print(max_pool(convolve(image, vertical)).astype(int).tolist())
# [[3, 3], [3, 3]]
```

Filters are **learned**, not designed. Start with zeros, and fit the filter so that its output matches the vertical-edge output on random images:

```python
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
print((kernel.round(1) + 0.0).tolist())
# [[-1.0, 0.0, 1.0], [-1.0, 0.0, 1.0], [-1.0, 0.0, 1.0]]
```

Gradient descent rediscovered the edge detector. The gradient of a shared weight is the sum (here the mean) of its effect at every position. A real **convolutional neural network** stacks many filters, activations and pooling layers: early layers tend to respond to edges, later ones to larger patterns.

## 9. What changes in real systems

- Frameworks such as PyTorch compute all of these gradients; you choose the layers, loss, optimiser and schedule.
- Common defaults to try first: Adam or AdamW (Adam with weight decay applied separately), He initialisation with ReLU-like activations, batch or layer normalisation.
- **Fine-tuning** a model already trained on a large data set is often a better start than training from scratch on a small one.
- GPUs work on whole batches at once, so batch size is often limited by memory.
- Results change a little with the random seed and the hardware; compare several runs.

## 10. Common mistakes

- Applying softmax and then passing the result to a loss function that applies it again.
- Forgetting to shuffle, so that each batch holds only one class.
- Leaving dropout switched on at prediction time.
- Using the same learning rate for SGD and Adam.
- Tuning against the test set; use a validation set for early stopping.
- Initialising a deep ReLU network with tiny weights and then blaming the optimiser.
- Not checking the first loss: for `C` balanced classes it should be near `ln C`.

## 11. Two real-world examples

Both are made-up scenarios chosen to show the method.

**Example 1: A loss that will not move.** An engineer's image classifier with ten classes starts at a loss near 2.3 and stays there. That is `ln 10`, pure guessing. They try to overfit a single batch of 16 images first; when that fails too, the bug is in the pipeline (labels shuffled separately from images), not in the network size.

**Example 2: Spotting defects on a factory line.** A small team has a few hundred photos of good and faulty parts. They start from a convolutional network trained on a large general image set, replace the last layer, and use flips and small rotations as extra training data. Dropout and early stopping on a validation set from a different production day keep the model from memorising.

## 12. Practice

1. Compute the softmax of `[0, 0, 0, 0]` and the cross-entropy when the correct class is the third.
2. A data set has 10,000 examples and the batch size is 64. How many steps is one epoch, keeping the last partial batch?
3. With a constant gradient of 1, momentum uses `v = 0.9 * v + 1`. What value does `v` approach? Check with a loop.
4. What is the output side length for a 32-pixel input, a 5 by 5 filter, padding 2 and stride 1?
5. How many parameters does a convolution layer have with 3 input channels, 16 filters of size 3 by 3, and biases?
6. Why is the gradient reaching layer 1 of a 10-layer sigmoid network small? Give the largest possible product of the activation slopes alone.

<details>
<summary>Solutions</summary>

1. ```python
   p = softmax(np.zeros(4))
   print(p.tolist(), round(float(-np.log(p[2])), 3))
   # [0.25, 0.25, 0.25, 0.25] 1.386
   ```
2. ```python
   print((10_000 + 63) // 64)
   # 157
   ```
3. ```python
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

## 13. Check yourself

1. What does softmax produce, and what is the cross-entropy loss?
2. What is the gradient of softmax plus cross-entropy with respect to the scores?
3. What is the difference between a step and an epoch?
4. What does momentum add to gradient descent, and what does Adam add?
5. Why does the scale of the initial weights matter?
6. Name two remedies for vanishing gradients.
7. How does dropout behave during training and during prediction?
8. Why does a convolution need far fewer weights than a fully connected layer?

<details>
<summary>Answers</summary>

1. Probabilities that are positive and sum to 1; the loss is minus the log of the probability of the correct class.
2. The probabilities minus the one-hot target.
3. A step is one parameter update (one mini-batch); an epoch is one pass over all the data.
4. Momentum adds a running velocity of past gradients; Adam also gives each parameter its own step size using running averages of the gradient and its square.
5. It decides whether the signal and gradient shrink, stay steady or explode across layers.
6. Any two of: ReLU-like activations, suitable initialisation, residual connections, normalisation layers.
7. During training it switches off random neurons and scales up the rest; at prediction time all neurons are used.
8. The same small filter is reused at every position.

</details>

[Back to AI and Machine Learning](../README.md)
