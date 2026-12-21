# Calculus for Programmers: Derivatives, Gradients and Optimisation

**Prerequisites:** [Exponents and logarithms](exponents-and-logarithms.md), [sums and loops](sums-and-recurrences.md) and Python functions. You need to know what a graph of a function looks like; nothing else.

## 1. In plain words

**Calculus** is the mathematics of **change**. Its two big ideas are inverse to each other:

- The **derivative** answers "how fast is this changing right now?": the slope of a curve at a point. It tells a program which way to move to make a number smaller or larger.
- The **integral** answers "how much has accumulated?": the area under a curve. It turns a rate into a total.

For a programmer the derivative matters most, because **optimisation** (finding the best settings) is how machine learning, routing, scheduling and tuning work. Training a neural network is "compute the derivative of the loss with respect to every parameter, then move each parameter a little downhill". This lesson builds that intuition in code and then shows where integrals appear in everyday cost analysis.

## 2. The derivative as a slope

The slope of a straight line is "rise over run". A curve has a different slope at every point; zoom in far enough and it looks straight. The **derivative** `f'(x)` is the slope of that tiny straight piece. We can compute it directly from the definition: pick a tiny step `h` and measure the rise over the run on both sides of `x` (the **central difference**):

```python
import math

def derivative(f, x, h=1e-5):
    return (f(x + h) - f(x - h)) / (2 * h)

print(round(derivative(lambda x: x ** 2, 3), 6), round(derivative(math.sin, 0), 6), round(derivative(math.exp, 1), 6))
# 6.0 1.0 2.718282
errors = [(h, abs(derivative(math.sin, 1.0, h) - math.cos(1.0))) for h in (1e-1, 1e-3, 1e-5, 1e-8, 1e-12)]
print([(h, f"{e:.1e}") for h, e in errors])
# [(0.1, '9.0e-04'), (0.001, '9.0e-08'), (1e-05, '1.1e-11'), (1e-08, '3.0e-09'), (1e-12, '1.2e-05')]
```

The slope of `x²` at 3 is 6 (the rule is `2x`), the slope of `sin` at 0 is 1, and `e^x` is its own derivative (`e = 2.718...` at `x = 1`). The error table shows an important numerical lesson: making `h` smaller improves the answer **until** rounding error takes over. The best `h` here is about `1e-5`; at `1e-12` the subtraction of two nearly equal numbers loses most of the precision and the error grows again. This is also why gradient checking in the [neural networks lesson](../../12-ai-ml/neural-networks/01-neural-networks-from-scratch.md) uses `eps = 1e-6`.

**The rules you actually need** (each can be checked with the function above):

| Function | Derivative |
|----------|------------|
| constant `c` | `0` |
| `x^n` | `n x^(n-1)` |
| `e^x` | `e^x` |
| `ln x` | `1 / x` |
| `sin x`, `cos x` | `cos x`, `-sin x` |
| `f + g` | `f' + g'` |
| `f * g` | `f' g + f g'` (product rule) |
| `f(g(x))` | `f'(g(x)) * g'(x)` (**chain rule**) |

The **chain rule** is the star: it is exactly what backpropagation does layer by layer. Check it on `sin(x²)`, whose derivative is `cos(x²)` times the derivative of the inside, `2x`:

```python
f = lambda x: math.sin(x ** 2)
analytic = lambda x: 2 * x * math.cos(x ** 2)
print(round(derivative(f, 1.5), 6), round(analytic(1.5), 6))
# -1.884521 -1.884521
```

## 3. Gradients and gradient descent

For a function of several variables, the **gradient** is the vector of its **partial derivatives**: the slope along each axis, holding the others fixed. The gradient points in the direction of **steepest increase**, so moving against it decreases the function fastest. **Gradient descent** repeats one step: `position -= learning_rate * gradient`.

Here the function is a bowl, `f(x, y) = (x - 3)² + 2(y + 1)²`, with its lowest point at `(3, -1)`. The gradient is `(2(x - 3), 4(y + 1))`.

```python
def grad(x, y):
    return 2 * (x - 3), 4 * (y + 1)

x, y = 0.0, 0.0
for step in range(1, 61):
    gx, gy = grad(x, y)
    x, y = x - 0.1 * gx, y - 0.1 * gy
    if step in (1, 2, 5, 20, 60):
        print(step, round(x, 4), round(y, 4))
# 1 0.6 -0.4
# 2 1.08 -0.64
# 5 2.017 -0.9222
# 20 2.9654 -1.0
# 60 3.0 -1.0
```

From the start at `(0, 0)` the path slides towards `(3, -1)`, first quickly (large gradient), then slowly as the slope flattens near the bottom. The **learning rate** decides everything:

```python
for lr in (0.1, 0.45, 0.55):
    x, y = 0.0, 0.0
    for _ in range(30):
        gx, gy = grad(x, y)
        x, y = x - lr * gx, y - lr * gy
    print(lr, round(x, 3), round(y, 3))
# 0.1 2.996 -1.0
# 0.45 3.0 -0.999
# 0.55 3.0 236.376
```

At 0.55 the `x` coordinate converges but `y` explodes. The `y` direction is steeper (curvature 4 against 2), so its limit is stricter: each step multiplies the distance from the bottom by `1 - 4 * lr`, which is -1.2 at `lr = 0.55` (the error grows and flips sign every step). **The learning rate must be small enough for the steepest direction**, even though that makes the gentler directions slow. Real optimisers (momentum, Adam) adapt the step per direction to ease this.

**Local minima.** A bowl has one lowest point; many real functions have several. Gradient descent only goes downhill from where it starts, so the start matters:

```python
g = lambda x: x ** 4 - 3 * x ** 2 + x                                   # two valleys: a deep one and a shallow one
dg = lambda x: 4 * x ** 3 - 6 * x + 1
for start in (-2.0, 0.0, 2.0):
    x = start
    for _ in range(2000):
        x -= 0.01 * dg(x)
    print(start, round(x, 3), round(g(x), 3))
# -2.0 -1.301 -3.514
# 0.0 -1.301 -3.514
# 2.0 1.131 -1.07
```

Starts at -2 and 0 reach the deep valley (`x = -1.301`, value -3.514), but the start at 2 slides into the shallow one (`x = 1.131`, value only -1.07): a **local minimum**. Neural network losses are full of such traps and flat regions ("saddle points"), yet in high dimensions, good local minima turn out to be good enough, and tricks such as random restarts, mini-batch noise and momentum help.

## 4. Newton's method: using the slope to find roots

To solve `f(x) = 0` (for example `x² - 2 = 0`, whose root is √2), start with a guess, draw the tangent line at the guess, and jump to where the tangent crosses zero: `x_next = x - f(x) / f'(x)`. This is how many calculators and CPUs compute square roots.

```python
x = 1.0
values = []
for _ in range(5):
    x = x - (x * x - 2) / (2 * x)                                       # f(x) = x^2 - 2, f'(x) = 2x
    values.append(x)
print([round(v, 10) for v in values], math.sqrt(2))
# [1.5, 1.4166666667, 1.4142156863, 1.4142135624, 1.4142135624] 1.4142135623730951
print([f"{abs(v - math.sqrt(2)):.1e}" for v in values])
# ['8.6e-02', '2.5e-03', '2.1e-06', '1.6e-12', '0.0e+00']
```

The error goes `0.086, 0.0025, 0.0000021, 0.0000000000016, 0`: the number of correct digits **doubles** every step (**quadratic convergence**), so five steps are enough for full double precision. Compare gradient descent, which gains a fixed fraction per step. Newton's method needs the derivative (and for optimisation the second derivative), which is why large machine-learning models mostly use gradient-based methods that avoid it.

## 5. Integrals: from rates to totals

The **integral** `∫ f(x) dx` from `a` to `b` is the area under the curve. You can always approximate it by cutting the area into thin rectangles and adding them: a loop. Rates become totals: speed integrates to distance, requests per second to total requests, power to energy.

```python
def riemann(f, a, b, n):
    h = (b - a) / n
    return sum(f(a + (i + 0.5) * h) for i in range(n)) * h              # sum of rectangle areas (midpoint rule)

print([round(riemann(lambda x: x * x, 0, 1, n), 6) for n in (4, 16, 64, 1024)], round(1 / 3, 6))
# [0.328125, 0.333008, 0.333313, 0.333333] 0.333333
n = 1000
print(sum(range(n)), n * n // 2, round(riemann(lambda x: x, 0, n, 1000)))
# 499500 500000 500000
```

The area under `x²` from 0 to 1 is exactly `1/3`; the rectangle sums approach it as the rectangles get thinner. The last line connects calculus to **algorithm analysis**: the cost of a loop that does `i` units of work at step `i` is the sum `0 + 1 + ... + (n-1) = 499,500`, which is almost exactly the integral `∫ x dx = n²/2 = 500,000`. That is why `O(n²)` appears for nested loops: sums of the form `Σ i` behave like the integral of `x`, and `Σ 1/i` like the integral of `1/x`, which is `ln n` (the source of the `log n` in many algorithms).

## 6. Automatic differentiation: derivatives without formulas

Frameworks never ask you to derive formulas by hand; they differentiate your code. The simplest technique, **forward-mode automatic differentiation**, carries a value and its derivative together in a **dual number** and applies the derivative rules at every operation. Eighteen lines are enough for sums and products:

```python
class Dual:
    def __init__(self, value, deriv=0.0):
        self.value, self.deriv = value, deriv

    def __add__(self, other):
        other = other if isinstance(other, Dual) else Dual(other)
        return Dual(self.value + other.value, self.deriv + other.deriv)
    __radd__ = __add__

    def __mul__(self, other):
        other = other if isinstance(other, Dual) else Dual(other)
        return Dual(self.value * other.value, self.value * other.deriv + self.deriv * other.value)   # the product rule
    __rmul__ = __mul__

def forward_derivative(f, x):
    result = f(Dual(x, 1.0))                                            # seed: d(x)/dx = 1
    return result.value, result.deriv

print(forward_derivative(lambda x: x * x * x + 2 * x, 2.0))
# (12.0, 14.0)
print(forward_derivative(lambda x: 3 * x * x + x * 5 + 1, 4.0))
# (69.0, 29.0)
```

For `x³ + 2x` at `x = 2` the value is 12 and the derivative is `3x² + 2 = 14`, found with no symbolic algebra and no approximation error. This is exact, unlike the numerical `derivative` of section 2. Deep learning uses the **reverse mode** (the backward pass you built in the [neural networks lesson](../../12-ai-ml/neural-networks/01-neural-networks-from-scratch.md)), which is efficient when there are millions of inputs and one output (the loss).

## 7. Where calculus shows up in computing

| Area | Use |
|------|-----|
| Machine learning | gradient descent, backpropagation (the chain rule), loss surfaces |
| Optimisation | routing, scheduling, tuning, resource allocation: find the best settings |
| Graphics and simulation | physics engines integrate forces into motion; curves and surfaces |
| Numerical computing | root finding (Newton), integration, differential equations |
| Algorithm analysis | summations versus integrals to estimate loop costs |
| Control and signals | PID controllers, filters, audio and image processing |

## 8. Common mistakes

- Using a learning rate that is too large for the steepest direction (the loss grows or turns into `nan`).
- A numerical step `h` that is too small: rounding error grows (use about `1e-5` for central differences, not `1e-15`).
- Believing gradient descent finds the global minimum: it finds a nearby local one (or stalls on a flat region).
- Forgetting the chain rule when differentiating a function of a function.
- Using an exact formula where the derivative does not exist (a sharp corner, such as `abs` at 0) without handling it.
- Not scaling features, so one direction is far steeper than the others and training crawls.
- Differentiating by hand a long expression you could verify with a numerical check.

## 9. Two real-world examples

**Example 1: The loss that exploded.** A team's model trained fine for two hours and then its loss turned to `nan`. The cause was a learning rate that was fine on average but too large for a few rare, steep directions: one unlucky batch produced a huge gradient and the step overshot, exactly like the `y` coordinate at learning rate 0.55. **Gradient clipping** (capping the gradient's length) and a **warm-up** that raises the learning rate slowly fixed it. The geometry in section 3 is the whole explanation.

**Example 2: The square root in the game engine.** A game needed the inverse square root `1 / √x` of millions of vectors per frame for lighting. The famous fast-inverse-square-root routine used a clever bit-level first guess and **one Newton iteration** to reach good accuracy with a few multiplications and no division. Newton's method turned an expensive function into a cheap, nearly exact one.

## 10. Practice

1. Compute the derivative of `x³` at `x = 2` numerically and compare it with the rule `3x²`.
2. In the bowl example, what happens with `lr = 0.5`? Explain using the factor `1 - 4 * lr`.
3. Use Newton's method to find the cube root of 10 (solve `x³ - 10 = 0`).
4. Approximate `∫ sin x dx` from 0 to π (the exact value is 2) with 100 rectangles.
5. Use `forward_derivative` to differentiate `x⁴` at 3. Compare with `4x³`.
6. Why can gradient descent end at different answers from different starting points?

<details>
<summary>Solutions</summary>

1. ```python
   print(round(derivative(lambda x: x ** 3, 2), 4))
   # 12.0
   ```
   The rule gives `3 * 2² = 12`.
2. ```python
   y = 0.0
   for _ in range(10):
       y = y - 0.5 * 4 * (y + 1)
   print(y)
   # 0.0
   ```
   The factor is `1 - 4 * 0.5 = -1`: each step flips the distance to the bottom without shrinking it, so `y` oscillates between 0 and -2 forever and never converges (the threshold for stability is `lr < 0.5`).
3. ```python
   x = 2.0
   for _ in range(6):
       x = x - (x ** 3 - 10) / (3 * x * x)
   print(round(x, 8), round(10 ** (1 / 3), 8))
   # 2.15443469 2.15443469
   ```
4. ```python
   print(round(riemann(math.sin, 0, math.pi, 100), 5))
   # 2.00008
   ```
   The midpoint rule is within 0.0001 of 2 with only 100 rectangles.
5. ```python
   print(forward_derivative(lambda x: x * x * x * x, 3.0))
   # (81.0, 108.0)
   ```
   `3⁴ = 81` and `4 * 3³ = 108`.
6. Gradient descent only moves downhill from where it is, so it ends in the valley nearest its starting point; with several valleys (local minima) different starts reach different ones, as the `-2.0` and `2.0` starts did in section 3.

</details>

## 11. Check yourself

1. What does the derivative of a function measure?
2. What does the chain rule say, and where is it used in machine learning?
3. What is a gradient, and which way does it point?
4. Write one step of gradient descent.
5. What happens when the learning rate is too large for the steepest direction?
6. Why can gradient descent find a local rather than a global minimum?
7. How does Newton's method find a root?
8. What does an integral compute, and how can you approximate one?

<details>
<summary>Answers</summary>

1. The instantaneous rate of change: the slope of the curve at a point.
2. The derivative of a function of a function is the product of the derivatives: `f'(g(x)) * g'(x)`. Backpropagation applies it layer by layer from the loss to each parameter.
3. The vector of partial derivatives; it points in the direction of steepest increase of the function.
4. `parameters = parameters - learning_rate * gradient`.
5. The steps overshoot the bottom and the error grows (the loss rises or becomes `nan`).
6. It only follows the slope downhill from the starting point, so it stops in whichever valley it enters; other valleys may be deeper.
7. Starting from a guess, it follows the tangent line to where it crosses zero: `x_next = x - f(x) / f'(x)`, repeating until the value stops changing.
8. The area under a curve (an accumulated total); approximate it by adding the areas of many thin rectangles.

</details>

[Back to Foundations](../README.md)
