# Uneven Splits, Strassen and the Fast Fourier Transform

**Prerequisites:** [divide and conquer](01-divide-and-conquer.md) (recurrences and the Master theorem), [sums and recurrences](../../00-foundations/math-for-cs/sums-and-recurrences.md), [linear algebra](../../00-foundations/math-for-cs/linear-algebra.md) (matrix multiplication). **You will learn:** how to solve recurrences the Master theorem cannot, using a **recursion tree**; how **Strassen** multiplies matrices with seven products instead of eight; how the **FFT** multiplies polynomials in `O(n log n)`; and why real code stops recursing before the pieces get tiny.

## 1. In plain words

The first lesson used splits where every piece has the same size. Real problems are not always so tidy. A manager might give one helper a fifth of the pile and another helper seven tenths of it. And sometimes the clever part is not the split at all, but finding a way to need **fewer pieces**: if a job seems to need eight smaller jobs, and some algebra shows that seven are enough, the saving repeats at every level of the recursion.

## 2. Recursion trees for uneven splits

The **recursion tree** method is: write the work done at each level, then add the levels up.

For `T(n) = T(n/5) + T(7n/10) + n` the Master theorem does not apply, because the two subproblems differ in size. Look at the levels:

```text
level 0:                       n                                   work n
level 1:            n/5                  7n/10                     work 0.9 n
level 2:      n/25    7n/50        7n/50      49n/100              work 0.81 n
```

Each level does `0.9` times the work of the level above, because `1/5 + 7/10 = 9/10`. A shrinking geometric series is dominated by its first term: the total is at most `n / (1 - 0.9) = 10n`, so `T(n) = O(n)`. This is the recurrence behind [median of medians](../randomized-algorithms/01-las-vegas-monte-carlo-and-selection.md).

If the fractions add to exactly 1, every level costs about `n` and you get `n log n`. If they add to more than 1, the levels grow and the leaves dominate. The same three-way story as the Master theorem, for unequal pieces.

```python
from functools import lru_cache

def total_work(n, fractions):
    """T(n) = sum of T(n * p // q) over the fractions, plus n."""
    @lru_cache(maxsize=None)
    def t(m):
        if m <= 1:
            return 1
        return m + sum(t(m * p // q) for p, q in fractions)
    return t(n)

for n in (10**3, 10**4, 10**5, 10**6):
    shrinking = total_work(n, ((1, 5), (7, 10)))            # fractions add to 0.9
    exact = total_work(n, ((1, 3), (2, 3)))                 # fractions add to 1
    print(n, round(shrinking / n, 2), round(exact / n, 1))
# 1000 6.53 10.5
# 10000 7.6 14.2
# 100000 8.32 17.9
# 1000000 8.83 21.3
```

The first ratio levels off below 10: linear. The second keeps climbing by a steady amount each time `n` is multiplied by 10: that is the `log n` factor.

| Sum of the size fractions | Level costs | Result for `+ n` work |
|---------------------------|-------------|-----------------------|
| Less than 1 | shrink geometrically | `O(n)` |
| Exactly 1 | all about equal | `O(n log n)` |
| More than 1 | grow geometrically | polynomially more than `n`; the leaves dominate |

## 3. Strassen matrix multiplication

Multiplying two `n x n` matrices with three nested loops takes `n³` scalar multiplications. Cut each matrix into four half-size blocks:

```text
| A B |   | E F |     | AE + BG    AF + BH |
| C D | x | G H |  =  | CE + DG    CF + DH |
```

That is **eight** block multiplications: `T(n) = 8T(n/2) + n²`, which is still `Θ(n³)`. Strassen (published 1969) found **seven** products of sums and differences from which all four blocks can be rebuilt:

```text
M1 = (A + D)(E + H)      M2 = (C + D) E          M3 = A (F - H)
M4 = D (G - E)           M5 = (A + B) H          M6 = (C - A)(E + F)
M7 = (B - D)(G + H)

top left  = M1 + M4 - M5 + M7          top right    = M3 + M5
bottom left = M2 + M4                  bottom right = M1 - M2 + M3 + M6
```

So `T(n) = 7T(n/2) + n² = Θ(n^log2(7))`, about `Θ(n^2.807)`.

```python
import random

def add(x, y):
    return [[a + b for a, b in zip(p, q)] for p, q in zip(x, y)]

def sub(x, y):
    return [[a - b for a, b in zip(p, q)] for p, q in zip(x, y)]

def classic(x, y, ops):
    n = len(x)
    ops[0] += n * n * n                                     # count scalar multiplications
    columns = list(zip(*y))
    return [[sum(a * b for a, b in zip(row, col)) for col in columns] for row in x]

def strassen(x, y, ops, cutoff=1):
    n = len(x)                                              # n must be a power of two
    if n <= cutoff:
        return classic(x, y, ops)
    h = n // 2
    a, b = [r[:h] for r in x[:h]], [r[h:] for r in x[:h]]
    c, d = [r[:h] for r in x[h:]], [r[h:] for r in x[h:]]
    e, f = [r[:h] for r in y[:h]], [r[h:] for r in y[:h]]
    g, k = [r[:h] for r in y[h:]], [r[h:] for r in y[h:]]   # k plays the role of H above
    m1 = strassen(add(a, d), add(e, k), ops, cutoff)
    m2 = strassen(add(c, d), e, ops, cutoff)
    m3 = strassen(a, sub(f, k), ops, cutoff)
    m4 = strassen(d, sub(g, e), ops, cutoff)
    m5 = strassen(add(a, b), k, ops, cutoff)
    m6 = strassen(sub(c, a), add(e, f), ops, cutoff)
    m7 = strassen(sub(b, d), add(g, k), ops, cutoff)
    top = [p + q for p, q in zip(add(sub(add(m1, m4), m5), m7), add(m3, m5))]
    bottom = [p + q for p, q in zip(add(m2, m4), add(add(sub(m1, m2), m3), m6))]
    return top + bottom

random.seed(1)
for size in (2, 4, 8, 16, 32):
    x = [[random.randint(-9, 9) for _ in range(size)] for _ in range(size)]
    y = [[random.randint(-9, 9) for _ in range(size)] for _ in range(size)]
    c_ops, s_ops = [0], [0]
    assert classic(x, y, c_ops) == strassen(x, y, s_ops)
    print(size, c_ops[0], s_ops[0])
# 2 8 7
# 4 64 49
# 8 512 343
# 16 4096 2401
# 32 32768 16807
```

The saving is only in multiplications. Strassen does many more additions, allocates temporary blocks, and with floating-point numbers it accumulates somewhat more rounding error. That is why libraries that use it at all switch to the ordinary method below a size threshold, and many numerical libraries stick to a highly tuned `n³` method.

## 4. The Fast Fourier Transform

**Problem.** Multiply two polynomials with `n` coefficients. The direct method pairs every term with every term: `n²`.

**Idea.** A polynomial of degree below `n` is fixed by its values at `n` different points. In value form, multiplication is trivial: multiply the values point by point. So:

```text
coefficients --(evaluate)--> values --(multiply point by point)--> values --(interpolate)--> coefficients
```

Evaluating at arbitrary points still costs `n²`. The trick is to choose the `n` complex **roots of unity** (`n` points spaced evenly round the unit circle) and split the polynomial into its even and odd coefficients:

```text
P(x) = Even(x²) + x * Odd(x²)
```

Squaring the `n` roots of unity gives only `n/2` different points, and `P(-x)` reuses the same two half results with a minus sign. So `T(n) = 2T(n/2) + n = Θ(n log n)`.

```python
import cmath

def fft(a, invert=False):
    n = len(a)                                              # a power of two
    if n == 1:
        return list(a)
    even = fft(a[0::2], invert)
    odd = fft(a[1::2], invert)
    sign = 1 if invert else -1
    out = [0] * n
    for k in range(n // 2):
        t = cmath.exp(sign * 2j * cmath.pi * k / n) * odd[k]
        out[k] = even[k] + t                                # value at root k
        out[k + n // 2] = even[k] - t                       # value at the opposite root
    return out

def multiply(p, q):
    size = 1
    while size < len(p) + len(q) - 1:                       # room for every coefficient of the product
        size *= 2
    fp = fft(p + [0] * (size - len(p)))
    fq = fft(q + [0] * (size - len(q)))
    values = fft([a * b for a, b in zip(fp, fq)], invert=True)
    return [round(v.real / size) for v in values[:len(p) + len(q) - 1]]     # inverse needs a division by size

def schoolbook(p, q):
    out = [0] * (len(p) + len(q) - 1)
    for i, a in enumerate(p):
        for j, b in enumerate(q):
            out[i + j] += a * b
    return out

print(multiply([1, 2], [3, 4]))                             # [3, 10, 8]    (1 + 2x)(3 + 4x) = 3 + 10x + 8x^2
random.seed(2)
for _ in range(200):
    p = [random.randint(-50, 50) for _ in range(random.randint(1, 30))]
    q = [random.randint(-50, 50) for _ in range(random.randint(1, 30))]
    assert multiply(p, q) == schoolbook(p, q)
print("FFT product matched schoolbook on 200 random pairs")  # FFT product matched schoolbook on 200 random pairs
```

The `round` is safe only while the floating-point error stays below 0.5, which holds for small coefficients and moderate sizes. Exact work on large data uses a **number-theoretic transform**: the same recursion with roots of unity modulo a prime.

### Multiplying big integers

A number is a polynomial evaluated at 10, so multiply the digit lists and then carry:

```python
def big_multiply(x, y):
    digits = lambda v: [int(c) for c in str(v)][::-1]       # least significant digit first
    coefficients = multiply(digits(x), digits(y))
    return sum(c * 10**i for i, c in enumerate(coefficients))

print(big_multiply(31415926, 27182818), 31415926 * 27182818)   # 853973398759468 853973398759468
```

## 5. When to stop recursing

Recursing all the way to size 1 pays function-call and bookkeeping costs for almost no useful work. Real code switches to the simple method below a **cutoff**. We can see the trade-off by counting both kinds of scalar operation in Strassen:

```python
def strassen_cost(n, cutoff):
    """Scalar multiplications plus additions for an n x n product."""
    if n <= cutoff:
        return n**3 + n * n * (n - 1)
    return 7 * strassen_cost(n // 2, cutoff) + 18 * (n // 2) ** 2    # 18 block additions and subtractions per level

for cutoff in (1, 2, 4, 8, 16, 32, 1024):
    print(cutoff, strassen_cost(1024, cutoff))
# 1 1971035287
# 2 1446438396
# 4 1192787152
# 8 1100550336
# 16 1108079872
# 32 1181223936
# 1024 2146435072
```

The last row is the classic method. Recursing all the way down and not recursing at all are both worse than a cutoff in the middle. On real hardware it is found by measuring, because memory access often matters more than arithmetic.

## 6. In real systems

- Numerical libraries multiply matrices in **blocks** sized to fit the CPU cache; this is the divide idea used for locality, whether or not Strassen is used.
- FFT libraries (FFTW, NumPy's `fft`) are iterative, handle sizes that are not powers of two, and reuse precomputed roots.
- Big-number libraries pick between schoolbook, Karatsuba, Toom-Cook and FFT-based methods by operand size. CPython's `int` uses schoolbook and Karatsuba.
- Database engines and data frameworks split joins and sorts into pieces that fit in memory, then combine.

## 7. Common mistakes

- Applying the Master theorem to subproblems of different sizes.
- Counting only multiplications for Strassen and expecting the same speed-up in wall-clock time.
- Forgetting to pad the FFT input: a size smaller than the product's length wraps high coefficients round onto low ones.
- Forgetting to divide by `size` after the inverse transform.
- Comparing floating-point FFT results with `==` instead of rounding (for integers) or using a tolerance.
- Running the recursive Strassen on a size that is not a power of two without padding.

## 8. Two real-world examples

**Example 1: Blurring a large image.** Applying a wide filter directly costs the number of pixels times the number of filter weights. Transforming image and filter with a 2D FFT, multiplying point by point and transforming back costs `O(N log N)`, which wins once the filter is large.

**Example 2: Finding one sound inside a recording.** Sliding a short clip along a long recording and scoring each offset is a polynomial multiplication with one input reversed (a correlation). The FFT computes the score for every offset at once.

## 9. Practice

1. For `T(n) = T(n/4) + T(3n/4) + n`, what does the recursion tree predict?
2. How many scalar multiplications does `strassen` with `cutoff=1` use for `n = 64`? How many does the classic method use?
3. Call `multiply([1, 1], [1, 1])` and then square the result again. What are the coefficients of `(1 + x)^4`?
4. Use `multiply` to count the ways to get each total with two six-sided dice.
5. Pad and multiply two `3 x 3` matrices using `strassen`.
6. Find the best cutoff among powers of two for `strassen_cost(256, c)`.

<details>
<summary>Solutions</summary>

1. The fractions add to 1, so every full level costs `n` and there are `Θ(log n)` levels: `Θ(n log n)`.
2. ```python
   print(7**6, 64**3)                                        # 117649 262144
   ```
   `64 = 2^6`, so there are `7^6` multiplications against `64^3`.
3. ```python
   square = multiply([1, 1], [1, 1])
   print(multiply(square, square))                           # [1, 4, 6, 4, 1]
   ```
4. ```python
   die = [0] + [1] * 6                                       # index = face value
   ways = multiply(die, die)
   print(ways[2:])                                           # [1, 2, 3, 4, 5, 6, 5, 4, 3, 2, 1]    totals 2 to 12
   ```
5. ```python
   def pad(m, size):
       return [row + [0] * (size - len(row)) for row in m] + [[0] * size for _ in range(size - len(m))]

   a3 = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
   product = strassen(pad(a3, 4), pad(a3, 4), [0])
   print([row[:3] for row in product[:3]])                   # [[30, 36, 42], [66, 81, 96], [102, 126, 150]]
   ```
6. ```python
   print(min((strassen_cost(256, 2**k), 2**k) for k in range(9)))    # (22195392, 8)    (operations, cutoff)
   ```

</details>

## 10. Check yourself

1. When can you not use the Master theorem, and what do you use instead?
2. Why is `T(n) = T(n/5) + T(7n/10) + n` linear?
3. How many block multiplications does Strassen use, and why does removing one matter so much?
4. What does the FFT do with the even and odd coefficients?
5. Why evaluate at roots of unity rather than at 0, 1, 2 and so on?
6. Why must the FFT input be padded?
7. Why do implementations use a cutoff?

<details>
<summary>Answers</summary>

1. When subproblems differ in size (or `f(n)` is not a polynomial); draw the recursion tree and sum the levels, or use Akra-Bazzi.
2. Each level does nine tenths of the work of the one above, so the total is a geometric series bounded by `10n`.
3. Seven instead of eight; the saving applies at every level, changing the exponent from 3 to about 2.807.
4. It transforms each half separately, then combines them as `Even(x²) + x * Odd(x²)`.
5. Their squares are again roots of unity, half as many, so the subproblems really do halve.
6. The transform computes a product that wraps round modulo its size, so the size must be at least the length of the true product.
7. For tiny inputs the overhead of splitting and adding costs more than it saves.

</details>

[Back to algorithms](../README.md)
