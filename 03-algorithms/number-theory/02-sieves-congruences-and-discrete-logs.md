# Sieves, Congruences and Discrete Logarithms

**Prerequisites:** [number theory for programmers](01-number-theory-for-programmers.md) (Euclid, modular inverses, primes, CRT), [hash tables](../../02-data-structures/hash-tables/01-hash-functions-and-collisions.md). **You will learn:** how one **sieve** can answer questions about every number up to `N`; how to solve **congruences** even when no inverse exists, and combine moduli that share factors; **Lucas's theorem**; the **order** of an element and **primitive roots**; the **baby-step giant-step** discrete logarithm; and **Pollard's rho** for finding factors.

## 1. In plain words

The first lesson gave the basic tools: remainders, GCD, powers, inverses and primes. This one answers the next questions. What if I need facts about a million numbers, not one? What if the inverse does not exist? Which exponent produced this remainder? How do I factor a number too big for trial division?

A useful picture for the second half is a clock. Multiplying by the same number again and again moves you round a set of positions until you return to the start. How long that loop is, and how hard it is to tell where you are on it, is the heart of public-key cryptography.

## 2. The smallest-prime-factor sieve

Instead of testing each number, record for every number its **smallest prime factor** (spf). Factoring then means reading the table and dividing, over and over.

```python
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
print(SPF[2:16])                                      # [2, 3, 2, 5, 2, 7, 2, 3, 2, 11, 2, 13, 2, 3]
print(factorize_fast(360, SPF), factorize_fast(99_991, SPF))     # [2, 2, 2, 3, 3, 5] [99991]
```

Each factorization takes `O(log n)` steps, because every step at least halves the number.

### Totients for every number at once

The same pattern computes Euler's totient `phi` for all numbers: for each prime `p`, apply the factor `(1 - 1/p)` to all its multiples.

```python
def totient_sieve(limit):
    phi = list(range(limit + 1))
    for p in range(2, limit + 1):
        if phi[p] == p:                               # untouched, so p is prime
            for multiple in range(p, limit + 1, p):
                phi[multiple] -= phi[multiple] // p
    return phi

PHI = totient_sieve(1000)
print(PHI[1:13])                                      # [1, 1, 2, 2, 4, 2, 6, 4, 6, 4, 10, 4]
print(sum(PHI[d] for d in range(1, 361) if 360 % d == 0))      # 360    the totients of the divisors of n add up to n
```

### The segmented sieve: primes in a far-off window

To list primes between `lo` and `hi` when `hi` is large, do not build a table up to `hi`. Sieve the small primes up to `sqrt(hi)`, then cross out their multiples inside the window only.

```python
from math import isqrt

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

print(primes_between(1, 30))                          # [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
print(primes_between(10**12, 10**12 + 100))           # [1000000000039, 1000000000061, 1000000000063, 1000000000091]
```

Memory is proportional to the window plus `sqrt(hi)`, not to `hi`.

## 3. Linear congruences

Solve `a x = b (mod m)`. Let `g = gcd(a, m)`.

- If `g` does not divide `b`, there is **no** solution.
- Otherwise divide `a`, `b` and `m` by `g`. Now `a/g` has an inverse, and there are exactly `g` solutions modulo `m`.

```python
from math import gcd

def solve_congruence(a, b, m):
    g = gcd(a, m)
    if b % g:
        return []
    a, b, step = a // g, b // g, m // g
    first = b * pow(a, -1, step) % step
    return [first + k * step for k in range(g)]

print(solve_congruence(3, 4, 7))                      # [6]    one solution
print(solve_congruence(6, 4, 10))                     # [4, 9]    two solutions
print(solve_congruence(6, 5, 10))                     # []    none: 2 does not divide 5
```

The same method solves the **linear Diophantine equation** `a x + m y = b` in whole numbers: it has a solution exactly when `gcd(a, m)` divides `b`.

### CRT when the moduli share factors

The first lesson's Chinese remainder theorem needs coprime moduli. In general, two conditions are compatible only if they agree modulo the gcd of the moduli, and the answer is then unique modulo their **lcm**.

```python
def merge(r1, m1, r2, m2):
    """Combine x = r1 (mod m1) and x = r2 (mod m2); None if they contradict."""
    g = gcd(m1, m2)
    if (r2 - r1) % g:
        return None
    step = m2 // g
    t = (r2 - r1) // g * pow(m1 // g, -1, step) % step
    combined = m1 * step                              # lcm(m1, m2)
    return (r1 + m1 * t) % combined, combined

print(merge(2, 6, 8, 10))                             # (8, 30)
print(merge(1, 4, 2, 6))                              # None    odd and even at once: impossible
```

## 4. Lucas's theorem: n choose k modulo a small prime

The factorial table from the first lesson needs `n < p`, because `p!` is `0` modulo `p`. **Lucas's theorem** handles large `n` with a small prime `p`: write `n` and `k` in base `p`, and multiply the binomials of the matching digits.

```python
from math import comb

def lucas(n, k, p):
    result = 1
    while n or k:
        n, a = divmod(n, p)
        k, b = divmod(k, p)
        result = result * comb(a, b) % p              # comb is 0 when b > a
    return result

print(lucas(1000, 300, 13), comb(1000, 300) % 13)     # 10 10
assert all(lucas(n, k, 7) == comb(n, k) % 7 for n in range(120) for k in range(n + 1))
print([lucas(8, k, 2) for k in range(9)])             # [1, 0, 0, 0, 0, 0, 0, 0, 1]    Pascal's row 8 modulo 2
```

## 5. Order and primitive roots

The **order** of `a` modulo `n` is the smallest `k > 0` with `a^k = 1`. It exists when `gcd(a, n) = 1`, and it divides `phi(n)`. A **primitive root** is an element whose order is `phi(n)`: its powers visit every unit.

```python
def order(a, p, prime_factors):
    """Order of a modulo the prime p, given the distinct prime factors of p - 1."""
    k = p - 1
    for q in prime_factors:
        while k % q == 0 and pow(a, k // q, p) == 1:  # strip factors that are not needed
            k //= q
    return k

p = 23
factors = sorted(set(factorize_fast(p - 1, SPF)))
print(factors)                                        # [2, 11]
print({a: order(a, p, factors) for a in (2, 3, 5, 22)})       # {2: 11, 3: 11, 5: 22, 22: 2}
print([g for g in range(2, p) if order(g, p, factors) == p - 1])   # [5, 7, 10, 11, 14, 15, 17, 19, 20, 21]
print(sorted({pow(2, k, p) for k in range(22)}))      # [1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18]    powers of 2 reach only half
```

## 6. The discrete logarithm: baby-step giant-step

Given `g`, `h` and `p`, find `x` with `g^x = h (mod p)`. Computing `g^x` is fast; going backwards has no known efficient method for well-chosen large primes. [Diffie-Hellman](../../10-security/key-exchange-and-signatures/01-diffie-hellman-and-man-in-the-middle.md) relies on that.

Trying every `x` costs `O(p)`. **Baby-step giant-step** costs `O(sqrt p)` time and memory. Write `x = i*s + j` with `s` about `sqrt(p)`. Store every `g^j` (baby steps), then walk `h * g^(-s*i)` (giant steps) until you hit a stored value.

```python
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

print(discrete_log(5, 8, 23))                         # 6
secret = 123_456
x = discrete_log(5, pow(5, secret, 1_000_003), 1_000_003)
print(x, pow(5, x, 1_000_003) == pow(5, secret, 1_000_003))     # 123456 True
print(discrete_log(2, 5, 23))                         # None    5 is not a power of 2
```

For a prime of about a million this needs about a thousand steps. For a 2048-bit prime, `sqrt(p)` is about `2^1024`, far beyond any computer.

## 7. Pollard's rho: finding a factor

Trial division needs about `p` steps to find a factor `p`. **Pollard's rho** typically needs about `sqrt(p)`. Iterate `x -> x^2 + c (mod n)`. Modulo the unknown factor `p` the sequence soon repeats (the birthday effect), and when two values agree modulo `p`, `gcd(difference, n)` reveals the factor.

```python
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
print(sorted((d, n // d)), steps)                     # [999983, 1000003] 606
```

Trial division would need hundreds of thousands of divisions here. The method must be given a composite number: check with Miller-Rabin first. It is still useless against RSA-sized numbers, whose factors are hundreds of digits long.

## 8. In real systems

- Sieves precompute tables used by hashing libraries, test generators and contest solutions.
- Cryptographic libraries choose groups whose order has a **large prime factor**, because a group order made only of small primes lets the discrete log be solved piece by piece (the Pohlig-Hellman method).
- The period of a linear congruential random generator is an order question, which is one reason such generators are unsuitable for secrets.
- Never write your own cryptography; use a vetted library.

## 9. Common mistakes

- Dividing a congruence by `g` without also dividing the modulus.
- Assuming CRT always has an answer when the moduli share a factor.
- Using Lucas's theorem with a composite modulus.
- Choosing `s` too small in baby-step giant-step, so large exponents are missed.
- Calling Pollard's rho on a prime, which loops for a very long time.
- Assuming every element is a primitive root: it matters which `g` you pick.

## 10. Two real-world examples

**Example 1: Lining up repeating jobs.** One task runs every 6 hours starting at hour 2, another every 10 hours starting at hour 8. `merge(2, 6, 8, 10)` says they coincide at hour 8 and then every 30 hours. Schedulers and calendar tools face exactly this question.

**Example 2: Why old parameters get retired.** A system that uses a small or badly chosen prime for key exchange can be broken by computing a discrete logarithm. That is why standards publish large vetted groups and libraries refuse small ones.

## 11. Practice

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

## 12. Check yourself

1. What does a smallest-prime-factor table make fast?
2. When does `a x = b (mod m)` have solutions, and how many?
3. When are two congruences with non-coprime moduli compatible?
4. What problem does Lucas's theorem solve that factorial tables cannot?
5. What is the order of an element, and what must it divide?
6. Why is baby-step giant-step `O(sqrt p)`?
7. Why does Pollard's rho find a factor `p` in roughly `sqrt(p)` steps?

<details>
<summary>Answers</summary>

1. Factoring any number up to the limit, in `O(log n)` steps each.
2. When `gcd(a, m)` divides `b`; there are then exactly `gcd(a, m)` solutions modulo `m`.
3. When the two remainders agree modulo the gcd of the moduli; the answer is unique modulo the lcm.
4. `n choose k` modulo a small prime when `n` is at least `p`, where `n!` is zero.
5. The smallest positive power giving 1; it divides `phi(n)`.
6. It splits the exponent into two halves of size about `sqrt(p)`: one half is stored, the other searched.
7. By the birthday effect, about `sqrt(p)` values are enough for two of them to agree modulo `p`, and the gcd then exposes `p`. This is a typical-case heuristic, not a guarantee.

</details>

[Back to algorithms](../README.md)
