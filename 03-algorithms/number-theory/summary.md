# Number Theory: One-Page Summary

## Key facts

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

Used by: [hash tables](../../02-data-structures/hash-tables/01-hash-functions-and-collisions.md), [RSA and TLS](../../07-networking/tls-security/01-cryptography-and-tls-lab.md), [Rabin-Karp](../string-algorithms/01-string-matching-and-suffix-structures.md).

## Pitfalls

- Writing `a ** n % m` instead of `pow(a, n, m)`: the first builds a gigantic number.
- Modular inverse exists only when `gcd(b, m) = 1`; `pow(b, -1, m)` raises `ValueError` otherwise.
- `%` on negative numbers differs between languages (Python returns a non-negative result for a positive modulus).
- Trial division up to `n` instead of `sqrt(n)`; using float `sqrt` on big integers (use `math.isqrt`).
- Forgetting to reduce modulo at every step in other languages, where integers overflow.
- Dividing a congruence by `g` without also dividing the modulus.
- Assuming CRT always has an answer when the moduli share a factor.
- Using Lucas's theorem with a composite modulus.

## Self-check

- **What does Euclid's algorithm compute and why is it fast?** The GCD of two numbers via `gcd(a, b) = gcd(b, a mod b)`; the numbers shrink by at least half every two steps, so it takes `O(log)` steps.
- **When does a modular inverse exist, and how do you compute it?** When `gcd(b, m) = 1`; with extended Euclid (coefficient of `b`), or `b^(m-2)` for prime `m` (Fermat).
- **Why is `power_mod` `O(log n)`?** Each step halves the exponent (square the base, shift the bits of `n`), so about `log2 n` iterations.
- **How does the sieve of Eratosthenes work and what does it cost?** Cross out multiples of each prime up to `sqrt(N)`; the survivors are primes. `O(N log log N)` time, `O(N)` memory.
- **Why can Miller-Rabin handle numbers trial division cannot?** It tests a property that all primes satisfy and composites almost never do, using modular exponentiation: polynomial in the number of digits, versus `sqrt(n)` for trial division.
- **Why do we reduce modulo `m` at every step?** It keeps numbers small (bounded by `m`) and gives the same final remainder because `+`, `-`, `*` respect congruence.
- **What does a smallest-prime-factor table make fast?** Factoring any number up to the limit, in `O(log n)` steps each.
- **When does `a x = b (mod m)` have solutions, and how many?** When `gcd(a, m)` divides `b`; there are then exactly `gcd(a, m)` solutions modulo `m`.
- **When are two congruences with non-coprime moduli compatible?** When the two remainders agree modulo the gcd of the moduli; the answer is unique modulo the lcm.
- **What problem does Lucas's theorem solve that factorial tables cannot?** `n choose k` modulo a small prime when `n` is at least `p`, where `n!` is zero.
- **What is the order of an element, and what must it divide?** The smallest positive power giving 1; it divides `phi(n)`.
- **Why is baby-step giant-step `O(sqrt p)`?** It splits the exponent into two halves of size about `sqrt(p)`: one half is stored, the other searched.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Number Theory for Programmers](01-number-theory-for-programmers.md) · [Sieves, Congruences and Discrete Logarithms](02-sieves-congruences-and-discrete-logs.md)
