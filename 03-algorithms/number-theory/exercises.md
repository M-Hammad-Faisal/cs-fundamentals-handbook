# Number Theory: Exercises

These problems go with the [Number Theory lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import math, random

def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

def lcm(a, b):
    return a // gcd(a, b) * b                        # divide first to keep numbers small

def extended_gcd(a, b):
    if b == 0:
        return a, 1, 0                               # gcd(a, 0) = a = a*1 + 0*0
    g, x, y = extended_gcd(b, a % b)
    return g, y, x - (a // b) * y                    # back-substitute

def mod_inverse(b, m):
    g, x, _ = extended_gcd(b % m, m)
    if g != 1:
        raise ValueError(f"{b} has no inverse modulo {m}")
    return x % m

def sieve(limit):
    is_p = bytearray([1]) * (limit + 1)
    is_p[0:2] = b"\x00\x00"
    for p in range(2, int(limit ** 0.5) + 1):
        if is_p[p]:
            is_p[p * p::p] = bytearray(len(range(p * p, limit + 1, p)))      # cross out multiples starting at p*p
    return [i for i, flag in enumerate(is_p) if flag]

def factorize(n):
    factors = {}
    d = 2
    while d * d <= n:
        while n % d == 0:
            factors[d] = factors.get(d, 0) + 1
            n //= d
        d += 1 if d == 2 else 2
    if n > 1:
        factors[n] = factors.get(n, 0) + 1                      # whatever is left is a prime
    return factors

def divisor_count(n):
    count = 1
    for exponent in factorize(n).values():
        count *= exponent + 1
    return count

def crt(remainders, moduli):
    x, m = 0, 1
    for r, mod in zip(remainders, moduli):
        # solve x + m*t = r (mod mod) for t using the modular inverse of m
        t = (r - x) * pow(m, -1, mod) % mod
        x += m * t
        m *= mod
    return x % m, m
```

</details>

## Problems

1. Compute `gcd(1071, 462)` by hand with Euclid's steps.
2. Find `x, y` with `35x + 15y = gcd(35, 15)` using `extended_gcd`.
3. What is `7^222 mod 10`? (use `pow`, then explain the pattern of last digits of powers of 7)
4. Find the inverse of 17 modulo 3120. (It is RSA's `d` for `e = 17`, `phi = 3120`.)
5. How many primes are below 1000? Verify with the sieve.
6. Factor 123456 and count its divisors.
7. Write `lcm_of_list(nums)` for a list.
8. How many trailing zeros does `100!` have? (Hint: count factors of 5.)
9. A number leaves remainder 1 mod 4, 2 mod 9 and 3 mod 5. Find the smallest such positive number using `crt`.

<details>
<summary>Solutions</summary>

1. `1071 % 462 = 147`, `462 % 147 = 21`, `147 % 21 = 0`: gcd is **21**.
   ```python
   print(gcd(1071, 462))                                        # 21
   ```
2. ```python
   print(extended_gcd(35, 15))                                  # (5, 1, -2)    35*1 + 15*(-2) = 5
   ```
3. ```python
   print(pow(7, 222, 10), [pow(7, k, 10) for k in range(1, 9)])      # 9 [7, 9, 3, 1, 7, 9, 3, 1]
   ```
   The last digit cycles with period 4 (7, 9, 3, 1); `222 % 4 = 2`, the second element: 9.
4. ```python
   print(mod_inverse(17, 3120))                                 # 2753
   ```
5. ```python
   print(len(sieve(1000)))                                      # 168
   ```
6. ```python
   print(factorize(123456), divisor_count(123456))              # {2: 6, 3: 1, 643: 1} 28
   ```
   (`123456 = 2^6 * 3 * 643`, divisors `(6+1)(1+1)(1+1) = 28`.)
7. ```python
   from functools import reduce
   def lcm_of_list(nums):
       return reduce(lcm, nums, 1)
   print(lcm_of_list([4, 6, 10, 15]))                           # 60
   ```
8. ```python
   n, count, p = 100, 0, 5
   while p <= n:
       count += n // p
       p *= 5
   print(count, len(str(math.factorial(100))) - len(str(math.factorial(100)).rstrip("0")))      # 24 24
   ```
9. ```python
   print(crt([1, 2, 3], [4, 9, 5]))                             # (173, 180)
   ```
   The smallest positive is 173 (check: `173 % 4 = 1`, `173 % 9 = 2`, `173 % 5 = 3`).

</details>

### Sieves, Congruences and Discrete Logarithms

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from math import isqrt
from math import gcd
from math import comb

def spf_sieve(limit):
    spf = list(range(limit + 1))                      # assume each number is its own smallest factor
    for p in range(2, int(limit**0.5) + 1):
        if spf[p] == p:                               # p is prime
            for multiple in range(p * p, limit + 1, p):
                if spf[multiple] == multiple:
                    spf[multiple] = p
    return spf

def factorize_fast(n, spf):
    factors = []
    while n > 1:
        factors.append(spf[n])
        n //= spf[n]
    return factors

SPF = spf_sieve(100_000)

def totient_sieve(limit):
    phi = list(range(limit + 1))
    for p in range(2, limit + 1):
        if phi[p] == p:                               # untouched, so p is prime
            for multiple in range(p, limit + 1, p):
                phi[multiple] -= phi[multiple] // p
    return phi

PHI = totient_sieve(1000)

def primes_between(lo, hi):
    """Primes p with lo <= p <= hi."""
    root = isqrt(hi)
    small = spf_sieve(root)
    window = bytearray([1]) * (hi - lo + 1)
    for p in range(2, root + 1):
        if small[p] == p:
            start = max(p * p, (lo + p - 1) // p * p)     # first multiple of p inside the window, not p itself
            for multiple in range(start, hi + 1, p):
                window[multiple - lo] = 0
    return [lo + i for i, flag in enumerate(window) if flag and lo + i >= 2]

def solve_congruence(a, b, m):
    g = gcd(a, m)
    if b % g:
        return []
    a, b, step = a // g, b // g, m // g
    first = b * pow(a, -1, step) % step
    return [first + k * step for k in range(g)]

def merge(r1, m1, r2, m2):
    """Combine x = r1 (mod m1) and x = r2 (mod m2); None if they contradict."""
    g = gcd(m1, m2)
    if (r2 - r1) % g:
        return None
    step = m2 // g
    t = (r2 - r1) // g * pow(m1 // g, -1, step) % step
    combined = m1 * step                              # lcm(m1, m2)
    return (r1 + m1 * t) % combined, combined

def lucas(n, k, p):
    result = 1
    while n or k:
        n, a = divmod(n, p)
        k, b = divmod(k, p)
        result = result * comb(a, b) % p              # comb is 0 when b > a
    return result

assert all(lucas(n, k, 7) == comb(n, k) % 7 for n in range(120) for k in range(n + 1))

def order(a, p, prime_factors):
    """Order of a modulo the prime p, given the distinct prime factors of p - 1."""
    k = p - 1
    for q in prime_factors:
        while k % q == 0 and pow(a, k // q, p) == 1:  # strip factors that are not needed
            k //= q
    return k

p = 23
factors = sorted(set(factorize_fast(p - 1, SPF)))

def discrete_log(g, h, p):
    s = isqrt(p - 1) + 1
    baby, value = {}, 1
    for j in range(s):
        baby.setdefault(value, j)                     # keep the smallest j
        value = value * g % p
    stride = pow(g, -s, p)                            # g^(-s)
    target = h % p
    for i in range(s):
        if target in baby:
            return i * s + baby[target]
        target = target * stride % p
    return None

secret = 123_456
x = discrete_log(5, pow(5, secret, 1_000_003), 1_000_003)

def pollard_rho(n):
    """Return a non-trivial factor of an odd composite n."""
    c = 1
    while True:
        slow = fast = 2
        d = 1
        steps = 0
        while d == 1:
            slow = (slow * slow + c) % n              # one step
            fast = (fast * fast + c) % n              # two steps
            fast = (fast * fast + c) % n
            d = gcd(abs(slow - fast), n)
            steps += 1
        if d != n:
            return d, steps
        c += 1                                        # unlucky cycle: try another constant

n = 1_000_003 * 999_983
d, steps = pollard_rho(n)
```

</details>

1. Use `factorize_fast` to find how many distinct prime factors 30030 has.
2. Which number up to 1000 has the most divisors? Use the spf table.
3. Solve `14 x = 30 (mod 100)`.
4. Find the smallest `x` with `x = 3 (mod 8)` and `x = 7 (mod 12)`.
5. What is `C(10^6, 5) mod 11`? Check it with `math.comb`.
6. Find the smallest primitive root modulo 41.

<details>
<summary>Solutions</summary>

1. ```python
   print(factorize_fast(30030, SPF), len(set(factorize_fast(30030, SPF))))      # [2, 3, 5, 7, 11, 13] 6
   ```
2. ```python
   from collections import Counter
   from math import prod

   def divisors(n):
       return prod(e + 1 for e in Counter(factorize_fast(n, SPF)).values())

   best = max(range(1, 1001), key=divisors)           # max keeps the first of any ties
   print(best, divisors(best))                        # 840 32
   ```
3. ```python
   print(solve_congruence(14, 30, 100))               # [45, 95]
   ```
4. ```python
   print(merge(3, 8, 7, 12))                          # (19, 24)
   ```
5. ```python
   print(lucas(10**6, 5, 11), comb(10**6, 5) % 11)    # 0 0
   ```
6. ```python
   fs = sorted(set(factorize_fast(40, SPF)))
   print(next(g for g in range(2, 41) if order(g, 41, fs) == 40))      # 6
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Number Theory for Programmers](01-number-theory-for-programmers.md) · [Sieves, Congruences and Discrete Logarithms](02-sieves-congruences-and-discrete-logs.md)
