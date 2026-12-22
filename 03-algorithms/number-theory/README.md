# Number Theory

The arithmetic of whole numbers: divisibility, remainders and primes. It underlies hashing, cryptography, random number generators and a large family of interview and contest problems.

## Detailed lessons

- [Number theory for programmers](01-number-theory-for-programmers.md): GCD and extended Euclid, modular arithmetic, fast exponentiation, modular inverses, sieve of Eratosthenes, Miller-Rabin, factorization, Euler's totient, `nCr` mod a prime, fast Fibonacci, the Chinese remainder theorem
- [Sieves, congruences and discrete logarithms](02-sieves-congruences-and-discrete-logs.md): factor and totient sieves, the segmented sieve, linear congruences, general CRT, Lucas's theorem, primitive roots, baby-step giant-step, Pollard's rho

The rest of this page is the concept overview and quick reference.

## 1. Remainders: arithmetic on a clock

A 12-hour clock shows 3 o'clock five hours after 10 o'clock: `(10 + 5) % 12 = 3`. **Modular arithmetic** is arithmetic where only the remainder matters.

```python
print((10 + 5) % 12)          # 3     the clock
print((0 + 100) % 7)          # 2     100 days after day 0 of a week is day 2
print(-1 % 12)                # 11    one hour before 0 (Python keeps the result non-negative)
```

`a = b (mod m)` reads "a is congruent to b modulo m" and means `m` divides `a - b`.

| Operation | May you reduce before doing it? |
|-----------|---------------------------------|
| Add, subtract, multiply | Yes |
| Power | Reduce the base yes, the exponent no |
| Divide | No: multiply by an **inverse** instead |

## 2. Divisibility and the GCD

`d` divides `n` when `n % d == 0`. The **greatest common divisor** of two numbers is the largest number dividing both. Picture tiling a `48 x 18` floor with the largest possible square tiles: the side is `gcd(48, 18) = 6`.

**Euclid's algorithm** replaces the pair `(a, b)` by `(b, a % b)` until `b` is zero.

```python
def gcd_trace(a, b):
    while b:
        print(a, b)
        a, b = b, a % b
    return a

print("gcd =", gcd_trace(48, 18))
# 48 18
# 18 12
# 12 6
# gcd = 6
```

The **extended** version also returns `x` and `y` with `ax + by = gcd(a, b)`, which is how inverses are found.

## 3. Inverses: division without fractions

The inverse of `b` modulo `m` is the number that multiplies with `b` to give 1. It exists only when `gcd(b, m) = 1`.

```python
print(pow(3, -1, 10))                          # 7     because 3 * 7 = 21 = 1 (mod 10)
print([3 * k % 10 for k in range(10)])         # [0, 3, 6, 9, 2, 5, 8, 1, 4, 7]
print([4 * k % 10 for k in range(10)])         # [0, 4, 8, 2, 6, 0, 4, 8, 2, 6]
```

Multiplying by 3 reaches every remainder, so it can be undone. Multiplying by 4 never reaches 1 and sends different inputs to the same output, so it cannot.

## 4. Fast powers

`a^n mod m` takes about `log2 n` squarings, not `n` multiplications: square the base, halve the exponent.

```python
print(pow(2, 10**18, 1_000_000_007))           # 719476260
print((10**18).bit_length())                   # 60    rounds of squaring needed
```

## 5. Primes

A **prime** has exactly two positive divisors. Every integer above 1 is a product of primes in exactly one way, apart from order.

| Need | Method |
|------|--------|
| Is this small number prime? | trial division up to `sqrt(n)` |
| Every prime up to `N` | sieve of Eratosthenes |
| Is this huge number prime? | Miller-Rabin |
| Factor a small number | trial division, or a smallest-prime-factor table |
| Factor a medium-sized number | Pollard's rho |
| Factor a product of two huge primes | no efficient method is known for ordinary computers |

## 6. Easy one way, hard the other

Much of public-key cryptography rests on gaps like these:

| Easy | Believed hard | Used by |
|------|---------------|---------|
| multiply two large primes | factor the product | RSA |
| compute `g^x mod p` | recover `x` (the discrete logarithm) | Diffie-Hellman |

"Believed" matters: nobody has proved these hard, and a large enough quantum computer would break both with Shor's algorithm. See [key exchange and signatures](../../10-security/key-exchange-and-signatures/README.md).

## 7. A small worked example: toy RSA

Toy numbers only; real keys are thousands of bits and use padding from a vetted library.

```python
p, q = 61, 53
n, phi = p * q, (p - 1) * (q - 1)
e = 17
d = pow(e, -1, phi)
cipher = pow(65, e, n)
print(n, phi, d, cipher, pow(cipher, d, n))    # 3233 3120 2753 2790 65
```

Every ingredient above appears: primes, the totient, an inverse and a fast power.

## 8. Where it appears in real systems

- **Hash tables and sharding:** a hash ends in `% buckets`.
- **Checksums:** bank account (IBAN), book (ISBN) and card (Luhn) numbers use remainder rules to catch typing mistakes.
- **Random generators:** linear congruential generators are one multiplication and one remainder.
- **Cryptography:** RSA, Diffie-Hellman and elliptic curves compute with remainders.
- **Fixed-width integers:** hardware arithmetic wraps round modulo `2^32` or `2^64`.

A quick way to choose a tool:

- "Do these cycles ever line up?" is a GCD, LCM or Chinese remainder question.
- "Count the ways, modulo a prime" needs factorials and inverses.
- "Very large exponent or term number" needs repeated squaring.

## 9. Common mistakes

- Dividing with `/` in modular code: it produces floats and loses precision.
- Asking for an inverse when the two numbers are not coprime.
- Reducing the exponent modulo `m`. Under Euler's theorem it reduces modulo `phi(m)`, and only for a base coprime to `m`.
- Testing divisors all the way to `n` instead of `sqrt(n)`.
- Using `random` for keys instead of `secrets`.
- In C or Java, letting a product overflow before taking the remainder, or forgetting that `%` can be negative.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| GCD / LCM | `O(log n)`; `math.gcd`, `math.lcm` |
| Modular power `a^n mod m` | `O(log n)`; `pow(a, n, m)` |
| Modular inverse | `O(log m)`; `pow(b, -1, m)`, only when `gcd(b, m) = 1` |
| All primes up to `N` | Sieve with a `bytearray`, `O(N log log N)` |
| Is `n` prime? | `O(sqrt n)` trial division, or Miller-Rabin in `O(k log^3 n)` bit operations |
| Factorize `n` | Trial division `O(sqrt n)`; Pollard's rho for larger factors |
| `nCr mod p` | `O(1)` after `O(N)` setup of factorials when `n < p`; Lucas's theorem for small `p` |
| Solve `ax = b (mod m)` | Solvable only if `gcd(a, m)` divides `b` |
| Combine remainders | Chinese remainder theorem; unique modulo the lcm |
| Discrete logarithm | Baby-step giant-step `O(sqrt p)`; infeasible for large well-chosen primes |

Used by: [hash tables](../../02-data-structures/hash-tables/01-hash-functions-and-collisions.md), [RSA and TLS](../../07-networking/tls-security/01-cryptography-and-tls-lab.md), [Rabin-Karp](../string-algorithms/01-string-matching-and-suffix-structures.md).

Back to the [part overview](../README.md).
