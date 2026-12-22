# Divide and Conquer: Exercises

These problems go with the [Divide and Conquer lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import math

def master(a, b, d):
    """Solve T(n) = a*T(n/b) + n^d and describe the growth."""
    c = math.log(a, b)
    if abs(d - c) < 1e-9:
        return f"Theta(n^{d:g} log n)"
    if d < c:
        return f"Theta(n^{c:.3f})"
    return f"Theta(n^{d:g})"

def count_mults(x, y, trick):
    if x < 10 or y < 10:
        return 1
    m = max(len(str(x)), len(str(y))) // 2
    base = 10 ** m
    x1, x0 = divmod(x, base); y1, y0 = divmod(y, base)
    parts = [(x1, y1), (x0, y0), (x1 + x0, y1 + y0)] if trick else [(x1, y1), (x0, y0), (x1, y0), (x0, y1)]
    return sum(count_mults(a, b, trick) for a, b in parts)
```

</details>

## Problems

1. Use `master` to classify: `T(n) = 2T(n/2) + 1`, `T(n) = 4T(n/2) + n²`, `T(n) = 8T(n/2) + n²`.
2. Write the recurrence for binary search and for merge sort and solve each.
3. Write a divide-and-conquer function that finds both the **minimum and maximum** of a list. How many comparisons does it use for `n = 8`?
4. Implement **power(x, n)** by divide and conquer and state its recurrence.
5. How many digit multiplications does the schoolbook method need for two 32-digit numbers? And Karatsuba (use `count_mults`)?
6. Write `count_inversions` by modifying merge sort (count, during the merge, how many left items each right item jumps over) and verify it on `[2, 4, 1, 3, 5]` (answer 3).
7. Why does the closest-pair strip check only a few neighbors per point?

<details>
<summary>Solutions</summary>

1. ```python
   print(master(2, 2, 0), master(4, 2, 2), master(8, 2, 2))
   # Theta(n^1.000)   Theta(n^2 log n)   Theta(n^3.000)
   ```
   `2T(n/2) + 1` is `Θ(n)` (leaves win); `4T(n/2) + n²` balances to `Θ(n² log n)`; `8T(n/2) + n²` is `Θ(n³)` (leaves win).
2. Binary search: `T(n) = T(n/2) + 1`, so `Θ(log n)` (`a = 1, b = 2, d = 0`, balanced case). Merge sort: `T(n) = 2T(n/2) + n`, so `Θ(n log n)`.
3. ```python
   def min_max(nums, lo=0, hi=None):
       if hi is None: hi = len(nums) - 1
       if lo == hi: return nums[lo], nums[lo], 0
       if hi == lo + 1:
           a, b = nums[lo], nums[hi]
           return (a, b, 1) if a < b else (b, a, 1)
       mid = (lo + hi) // 2
       lmin, lmax, lc = min_max(nums, lo, mid)
       rmin, rmax, rc = min_max(nums, mid + 1, hi)
       return min(lmin, rmin), max(lmax, rmax), lc + rc + 2
   print(min_max([5, 2, 9, 1, 7, 3, 8, 4]))                        # (1, 9, 10)
   ```
   For `n = 8` this uses 10 comparisons, fewer than the 14 of the naive two-pass method (`2(n - 1)`); in general `3n/2 - 2`.
4. ```python
   def power(x, n):
       if n == 0: return 1
       half = power(x, n // 2)
       return half * half if n % 2 == 0 else half * half * x
   print(power(3, 13))                                              # 1594323
   ```
   `T(n) = T(n/2) + 1`, so `Θ(log n)` multiplications.
5. ```python
   big = int("9" * 32)
   print(count_mults(big, big, False), count_mults(big, big, True))      # 1024 601
   ```
6. ```python
   def count_inversions(a):
       if len(a) <= 1: return a, 0
       mid = len(a) // 2
       left, x = count_inversions(a[:mid]); right, y = count_inversions(a[mid:])
       merged, i, j, cross = [], 0, 0, 0
       while i < len(left) and j < len(right):
           if left[i] <= right[j]: merged.append(left[i]); i += 1
           else: merged.append(right[j]); j += 1; cross += len(left) - i
       return merged + left[i:] + right[j:], x + y + cross
   print(count_inversions([2, 4, 1, 3, 5])[1])                      # 3
   ```
7. Inside the `δ`-wide strip, points are at least `δ` apart on each side of the line, so only a constant number of points (at most 6) can fit in the `δ x 2δ` window above a given point; anything farther up is at least `δ` away and cannot improve the best distance.

</details>

### Uneven Splits, Strassen and the Fast Fourier Transform

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from functools import lru_cache
import random
import cmath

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

random.seed(2)
for _ in range(200):
    p = [random.randint(-50, 50) for _ in range(random.randint(1, 30))]
    q = [random.randint(-50, 50) for _ in range(random.randint(1, 30))]
    assert multiply(p, q) == schoolbook(p, q)

def big_multiply(x, y):
    digits = lambda v: [int(c) for c in str(v)][::-1]       # least significant digit first
    coefficients = multiply(digits(x), digits(y))
    return sum(c * 10**i for i, c in enumerate(coefficients))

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

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Divide and Conquer](01-divide-and-conquer.md) · [Uneven Splits, Strassen and the Fast Fourier Transform](02-strassen-fft-and-uneven-splits.md)
