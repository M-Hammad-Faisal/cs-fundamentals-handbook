# Timing Attacks and Constant-Time Code

**Prerequisites:** [Threat modeling](../threat-modeling/README.md) and [applied cryptography](../authenticated-encryption/README.md) (helpful, for MACs and hashes). **You will learn:** how a comparison that stops at the first difference leaks a secret through its running time, how an attacker recovers a token one byte at a time using only the **operation count** as the signal, why noise only slows the attack down, how `hmac.compare_digest` and constant-work comparison close the leak, and the rules of constant-time coding (no secret-dependent branches or indices) with a simulated branch-free select. Everything is a **simulation**: we count operations instead of measuring time, so every output is exactly reproducible and nothing here attacks real software.

## 1. In plain words

Imagine a bank clerk checking your PIN against the one on file. She reads digit by digit and says "wrong" the moment one differs. You cannot see the screen, but you can see **how long she takes**. If a guess starting `1` gets an instant "wrong" and a guess starting `4` makes her pause for one more digit, you have learned the first digit is `4` without ever being told. Repeat for the second digit, and so on. A 4-digit PIN falls in at most 40 tries instead of 10,000.

That is a **timing side channel**. The program's answer ("wrong") reveals nothing, but its **behaviour** (how much work it did) reveals how close the guess was. The fix is equally simple to say: make the work the same no matter how close the guess is.

We cannot measure nanoseconds reliably in a textbook, so we do what a careful analysis does: we **count the operations** that would cost time. The count stands in for the clock. Real attacks measure real time, with noise, and have to repeat guesses; section 4 models exactly that.

## 2. Early exit: an equality check that talks

An ordinary equality check such as `==` may stop at the first difference, as a hand-written loop with an early `return` does. Here is a version that also reports how many byte comparisons it made. The count stands in for time.

```python
import hmac
import hashlib
import random

ALPHABET = "abcdefghijklmnopqrstuvwxyz0123456789"
SECRET = b"k7q2xm9d"

def naive_equal(a, b):
    """Returns (equal, byte comparisons made). The count stands in for the time taken."""
    if len(a) != len(b):
        return False, 0
    n = 0
    for x, y in zip(a, b):
        n += 1
        if x != y:
            return False, n
    return True, n

def ct_equal(a, b):
    """Models a constant-work compare: looks at every byte, never exits early."""
    if len(a) != len(b):
        return False, 0
    diff = 0
    for x, y in zip(a, b):
        diff |= x ^ y                    # accumulate differences; never branch on them
    return diff == 0, len(a)

print(naive_equal(b"abc", b"xbc"))
# (False, 1)
print(naive_equal(b"abc", b"abd"))
# (False, 3)
print(ct_equal(b"abc", b"xbc"))
# (False, 3)
print(ct_equal(b"abc", b"abd"))
# (False, 3)
```

Both guesses are wrong, yet the naive version took 1 step for the first and 3 for the second. The constant-work version took 3 steps for both, so the work tells you nothing.

Look at the signal for our 8-byte secret `k7q2xm9d`. We fix the first letter as `k` and vary the second:

```python
counts = {c: naive_equal(b"k" + c.encode() + b"??????", SECRET)[1] for c in "7ab"}
print(counts)
# {'7': 3, 'a': 2, 'b': 2}
```

The guess starting `k7` made 3 comparisons (two bytes matched, the third mismatched); `ka` and `kb` made 2. One extra comparison is the whole leak, and it is enough.

## 3. Recovering a secret one byte at a time

The attack is a loop. For each position, try every letter, keep the one that made the **most** comparisons, and move on. The `?` characters pad the guess to full length so the length check passes.

```python
def recover(oracle, length):
    known, guesses = b"", 0
    for pos in range(length):
        best, best_count = None, -1
        for c in ALPHABET:
            guess = known + c.encode() + b"?" * (length - pos - 1)
            ok, count = oracle(guess, SECRET)
            guesses += 1
            if ok:
                return guess, guesses
            if count > best_count:       # more comparisons = more leading bytes were right
                best, best_count = c, count
        known += best.encode()
    return known, guesses

print(recover(naive_equal, 8))
# (b'k7q2xm9d', 256)
print(recover(ct_equal, 8))
# (b'aaaaaaaa', 288)
print(len(ALPHABET) ** 8)
# 2821109907456
```

Against the naive comparison the attacker recovered all 8 bytes in **256 guesses**. Brute force over this 36-letter alphabet is up to 36 to the power 8, which is 2,821,109,907,456 guesses. Against the constant-work comparison every guess made the same number of comparisons, so there was no best letter; the attacker got `aaaaaaaa` (the first letter always wins ties) after the full 288 guesses, which is 36 letters times 8 positions with no information gained.

Why 256 and not 288? The last byte stops early: once the final letter is right, `naive_equal` returns `True` and the loop returns immediately, so the attacker did not need to try the rest of the alphabet.

```python
print(36 * 8, 36 ** 8 // 2)
# 288 1410554953728
```

The cost drops from the order of `36^n` guesses (about 1.4 trillion on average for 8 bytes, half of 36^8) to at most `36 * n` (288). That is the difference between "impossible" and "an afternoon".

### One position in detail

At position 3 (the prefix `k7` is already known), every letter makes at least 3 comparisons because the first two bytes match. The right letter makes more:

```python
rows = [(c, naive_equal(b"k7" + c.encode() + b"?????", SECRET)[1]) for c in "q2xa"]
print(rows)
# [('q', 4), ('2', 3), ('x', 3), ('a', 3)]
```

The correct third byte is `q`: it is the only one that pushes the count to 4. The attacker simply picks the maximum.

## 4. When the signal is noisy

A real clock is noisy: scheduling, caches and network jitter add random delay. A one-comparison difference is a few nanoseconds and the noise can be thousands of times larger. Does that stop the attack? No. It makes the attacker **repeat each guess and average**, which shrinks the noise by the square root of the repeat count. We model this: each observation is the true count plus Gaussian noise (seeded, so the output is reproducible).

```python
def noisy(oracle, rng, sigma):
    def observe(guess, secret):
        ok, n = oracle(guess, secret)
        return ok, n + rng.gauss(0, sigma)
    return observe

def recover_avg(oracle, length, repeats):
    known, guesses = b"", 0
    for pos in range(length):
        scores = {}
        for c in ALPHABET:
            guess = known + c.encode() + b"?" * (length - pos - 1)
            total = 0.0
            for _ in range(repeats):
                ok, t = oracle(guess, SECRET)
                guesses += 1
                if ok:
                    return guess, guesses
                total += t
            scores[c] = total / repeats
        known += max(sorted(scores), key=lambda c: scores[c]).encode()
    return known, guesses

for repeats in (1, 5, 25, 200):
    rng = random.Random(7)
    print(repeats, recover_avg(noisy(naive_equal, rng, 2.0), 8, repeats))
# 1 (b'18z0ig1e', 288)
# 5 (b'0plfbatk', 1440)
# 25 (b'qibk8w2h', 7200)
# 200 (b'k7q2xm9d', 51001)
rng = random.Random(7)
print(recover_avg(noisy(ct_equal, rng, 2.0), 8, 200))
# (b'j4kmaxh5', 57600)
```

The noise has standard deviation 2.0 while the signal is 1.0, so a single observation is useless and even 25 repeats fail (there are 36 candidates per position, and the best-looking one is often a lucky noisy one). With 200 repeats the standard error of each average is about `2 / sqrt(200) = 0.14`, far below the signal, and the secret is recovered, using 51,001 guesses in total. The same effort against the constant-work comparison yields garbage, because there is no signal to amplify.

The lesson: **a small, noisy leak is still a leak.** "It is only one nanosecond" is a statement about cost to the attacker, not about possibility. Researchers have measured differences of this size across networks by taking many samples.

## 5. The fix: constant work, and `hmac.compare_digest`

The real Python tool is `hmac.compare_digest(a, b)`. It is implemented to take the same time for equal-length inputs regardless of where they differ:

```python
print(hmac.compare_digest(SECRET, b"k7q2xm9d"), hmac.compare_digest(SECRET, b"k7q2xm9e"))
# True False
```

Our `ct_equal` models the idea, but pure Python is **not** truly constant-time (the interpreter, integer caching and the CPU can all vary), which is exactly why you use the library function and not your own loop.

Two cautions that catch people:

1. **Length leaks.** If the lengths differ, comparison functions return early. We saw it in `naive_equal`: wrong-length guesses cost 0 comparisons, the right length costs at least 1.

   ```python
   for n in (4, 6, 8, 10):
       print(n, naive_equal(b"k" * n, SECRET))
   # 4 (False, 0)
   # 6 (False, 0)
   # 8 (False, 2)
   # 10 (False, 0)
   ```

   Only the correct length (8) produced a non-zero count, so an attacker learns the secret's length first. The standard remedy is to compare **fixed-length values**: compute a keyed hash (MAC) of both sides and compare the digests. The digest length never depends on the secret.

2. **Compare MACs, not raw secrets.** Hash the guess with a server-side key and compare against the stored MAC:

   ```python
   KEY = b"server-key"
   def mac(m):
       return hmac.new(KEY, m, hashlib.sha256).digest()

   EXPECTED = mac(SECRET)

   def verify(token):
       return hmac.compare_digest(mac(token), EXPECTED)

   print(verify(b"k7q2xm9d"), verify(b"k7q2xm9"), verify(b"short"))
   # True False False
   print(len(mac(b"x")), len(mac(b"x" * 100)))
   # 32 32
   ```

   Whatever the guess length, both digests are 32 bytes. Even if the comparison did leak, the attacker would learn about the **MAC** of the guess, which is unpredictable without the key, so byte-by-byte recovery of the secret no longer works.

`compare_digest` fixes only the comparison. A timing leak elsewhere (a database lookup that is faster for existing usernames, an error path that returns sooner) is a separate leak you must find and close.

## 6. Constant-time coding rules

For code that handles secrets (keys, tokens, passwords, private exponents):

| Rule | Why | Safer pattern |
|------|-----|---------------|
| Never **branch** on a secret value | Branches take different paths, so different time | Compute with masks and arithmetic |
| Never use a secret as an **index or address** | Memory access patterns leave a cache footprint (lesson 2) | Scan the whole table, or use bit-sliced code |
| Avoid operations with **operand-dependent speed** | Some CPUs divide or multiply faster for small operands | Use fixed-width constant-time primitives |
| Compare secrets with a **constant-time function** | Early exit leaks the match length | `hmac.compare_digest` on fixed-length values |
| Prefer **vetted libraries** | They are written and reviewed with all these rules | Do not write your own crypto |
| **Test** the result | Compilers and CPUs can undo careful source code | Dedicated constant-time test tools |

### A branch-free select

The workhorse of constant-time code is the **select**: choose `a` if a secret bit is 1, else `b`, **without an `if`**. The trick: turn the bit into a mask of all ones or all zeros and combine with AND and OR.

```python
def select_branchy(bit, a, b):
    if bit:                      # branches on the secret bit: leaks through timing
        return a
    return b

def select_ct(bit, a, b):
    mask = -bit & 0xFFFFFFFF     # bit=1 -> 0xFFFFFFFF, bit=0 -> 0x00000000
    return ((a & mask) | (b & ~mask)) & 0xFFFFFFFF

print(select_branchy(1, 10, 20), select_branchy(0, 10, 20))
# 10 20
print(select_ct(1, 10, 20), select_ct(0, 10, 20))
# 10 20
print(hex(-1 & 0xFFFFFFFF), hex(-0 & 0xFFFFFFFF))
# 0xffffffff 0x0
print(all(select_ct(bit, a, b) == select_branchy(bit, a, b)
          for bit in (0, 1) for a in range(0, 300, 37) for b in range(0, 300, 41)))
# True
```

Both versions give the same answers, but the second executes the **same instructions** whatever `bit` is. (Python itself is not constant-time, so this shows the pattern, not a guarantee.)

### Equality without branching

The same idea builds a branch-free "is this zero?" test. For a 32-bit `x`, the value `x | -x` has its top bit set exactly when `x` is non-zero:

```python
def ct_is_zero(x):
    x &= 0xFFFFFFFF
    return 1 ^ (((x | -x) & 0xFFFFFFFF) >> 31)

print([ct_is_zero(v) for v in (0, 1, 5, 2**31, 2**32 - 1)])
# [1, 0, 0, 0, 0]

def ct_equal_ints(a, b):
    return ct_is_zero(a ^ b)

print(ct_equal_ints(7, 7), ct_equal_ints(7, 8))
# 1 0
```

`a ^ b` is zero exactly when `a == b`, and the result is a 0 or 1 that you can feed into `select_ct`, so a whole decision tree can be built without a single secret-dependent `if`.

### A leaky algorithm: square-and-multiply

A classic real leak is modular exponentiation with a secret exponent (RSA and Diffie-Hellman do this). The textbook loop does an extra multiply for every 1 bit, so the **number of operations reveals how many 1 bits the key has** (and a precise trace reveals which ones). Counting operations:

```python
def pow_branchy(base, exp, mod):
    result, ops = 1, 0
    for bit in format(exp, "b"):
        result = result * result % mod; ops += 1
        if bit == "1":                     # secret-dependent branch
            result = result * base % mod; ops += 1
    return result, ops

def pow_ct(base, exp, mod):
    result, ops = 1, 0
    for bit in format(exp, "b"):
        result = result * result % mod; ops += 1
        mult = result * base % mod; ops += 1     # always multiply
        mask = -int(bit)                          # -1 if bit is 1, else 0
        result = (mult & mask) | (result & ~mask) # keep it only if the bit is 1
    return result, ops

for e in (0b10000001, 0b11111111, 0b10101010):
    print(bin(e), pow_branchy(3, e, 1000003), pow_ct(3, e, 1000003), pow(3, e, 1000003))
# 0b10000001 (911837, 10) (911837, 16) 911837
# 0b11111111 (526677, 16) (526677, 16) 526677
# 0b10101010 (947511, 12) (947511, 16) 947511
```

All three agree with Python's built-in `pow`, but the branchy version did 10, 16 and 12 operations for exponents with 2, 8 and 4 one-bits, so its running time exposes the key's **Hamming weight** (number of 1 bits). The constant version always does 16 (8 squarings and 8 multiplies). It costs more work on average and that is the price of not leaking. Real libraries use more efficient fixed-pattern methods, but the principle is identical.

## 7. Secret-dependent indices

Rule 2 deserves its own demonstration because it is the one people forget. A lookup `table[secret]` takes the same number of instructions whatever the secret, but it touches a **different memory line**, and lesson 2 shows the cache turns that into a leak. Here we model "which cache line was touched" (16 table entries per line) for a lookup and for a full scan:

```python
def table_lookup(table, secret):
    touched = {secret // 16}            # only the line holding table[secret]
    return table[secret], touched

def table_scan(table, secret):
    out, touched = 0, set()
    for i, v in enumerate(table):
        touched.add(i // 16)            # every line is touched, always
        mask = -(i == secret)           # -1 only at the secret index
        out |= v & mask
    return out, touched

tab = [(i * 7 + 3) % 256 for i in range(256)]
for s in (5, 200):
    a = table_lookup(tab, s)
    b = table_scan(tab, s)
    print(s, a[0], sorted(a[1]), b[0], len(b[1]))
# 5 38 [0] 38 16
# 200 123 [12] 123 16
```

Both return the right value (38 for index 5, 123 for index 200). The direct lookup touched line 0 for secret 5 and line 12 for secret 200, so which line was touched **names the secret's high bits**. The scan touched all 16 lines in both cases, so the footprint is identical. The price is reading 256 entries instead of 1, which is why real implementations prefer designs that avoid big secret-indexed tables altogether (or use hardware AES instructions).

## 8. What changes in real systems

- **Use the library.** `hmac.compare_digest` in Python, `crypto.timingSafeEqual` in Node.js, `subtle.ConstantTimeCompare` in Go, and constant-time comparisons in OpenSSL and libsodium. Application code almost never needs to implement the primitives, only to choose the right one.
- **Where it matters.** Anywhere an attacker can submit many guesses and observe response time, or share hardware with the victim: API tokens, signature and MAC checks, password-reset codes, cryptographic libraries, TLS stacks.
- **Rate limiting is a second layer.** Even a perfect comparison benefits from limiting the number of guesses per client and using short-lived, high-entropy tokens, so the attack budget in section 4 is not available.
- **Constant time is a property of the whole stack.** The compiler may turn branch-free source back into branches, and CPUs may have operand-dependent instruction timings, so serious libraries ship tests and review the generated code.
- **Remote timing is real but harder.** Network jitter is large, so attacks need many samples and are easier from the same machine or data centre, but "it is over a network" is not a defence.

## 9. Common mistakes

- Comparing secrets with `==` (tokens, API keys, MACs, password-reset codes).
- Writing your own "constant-time" loop that still returns early on a length mismatch or on first difference.
- Applying `compare_digest` to **variable-length** secrets and thinking the length is hidden.
- Fixing the comparison but leaving a branch on the secret elsewhere (an error message, a different code path for "user exists").
- Assuming a timing leak is harmless because it is tiny; the attacker averages.
- Branching on or indexing with secret key bits in hand-written cryptography.
- Trusting that the source looks branch-free: the compiler may reintroduce branches, so test the compiled code.
- Returning different error messages or HTTP status codes for "wrong user" and "wrong password" (a logical, not timing, leak, but the same idea).

## 10. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A webhook signature check.** A service receives webhooks signed with a shared key and verifies the signature with `==` on the hex strings. A malicious sender who can post to the endpoint many thousands of times, from a machine on the same network, may be able to measure small response-time differences and recover the correct signature byte by byte for a payload of their choosing. The fix is one line (`hmac.compare_digest` on the byte or hex strings), plus rejecting requests with old timestamps so signatures cannot be forged at leisure.

**Example 2: A cryptographic library audit.** A reviewer reads a library's modular exponentiation and finds an `if key_bit:` inside the main loop, and a lookup into a precomputed table indexed by key bits. Both leak: one through running time, one through cache footprint. The maintainers replace them with a fixed-window method that always scans the whole table, add tests that run the routine with many different keys and compare instruction traces, and re-run the tests on each compiler release. The lesson is that constant-time code is verified, not assumed.

## 11. Practice

1. How many byte comparisons does `naive_equal(b"k7q2x???", SECRET)` make? Explain the number.
2. For a 10-character secret over our 36-character alphabet, what is the maximum number of guesses for the byte-by-byte attack (no noise), and how does it compare to brute force on average?
3. Show that comparing MACs hides the length: print the digest length of `mac(b"")` and `mac(b"a" * 1000)`.
4. Write `ct_min(a, b)` for small non-negative integers with no `if` and no `min`, using the mask trick. Test it on `(3, 9)`, `(9, 3)`, `(5, 5)` and `(0, 7)`.
5. With noise standard deviation 2.0 and 200 repeats, what is the standard error of each average, and how does it compare to the 1.0 signal?
6. For `pow_branchy`, show that the operation count equals the number of bits plus the number of 1 bits, for the three exponents used above.

<details>
<summary>Solutions</summary>

1. Six comparisons. The first five bytes `k7q2x` match, which is 5 comparisons, then the sixth byte `?` mismatches `m` and is also counted before the early return.
   ```python
   print(naive_equal(b"k7q2x???", SECRET))
   # (False, 6)
   ```
2. At most `36 * 10 = 360` guesses with the attack, versus a brute-force average of half of `36**10`.
   ```python
   print(36 * 10, 36 ** 10 // 2)
   # 360 1828079220031488
   ```
   So 360 guesses against an average of about 1.8 quadrillion (1,828,079,220,031,488) for brute force.
3. Both digests are 32 bytes.
   ```python
   print(len(mac(b"")), len(mac(b"a" * 1000)))
   # 32 32
   ```
4. If `a - b` is negative then `a < b`, and `d >> 63` is `-1` (all ones); otherwise it is `0`. Pick `a` under the mask and `b` under its complement.
   ```python
   def ct_min(a, b):
       d = a - b
       mask = d >> 63
       return (a & mask) | (b & ~mask)

   print([ct_min(a, b) for a, b in ((3, 9), (9, 3), (5, 5), (0, 7))])
   # [3, 3, 5, 0]
   ```
5. The standard error is `sigma / sqrt(repeats)`:
   ```python
   print(round(2 / 200 ** 0.5, 3))
   # 0.141
   ```
   About 0.14, roughly seven times smaller than the signal of 1.0, so the correct letter stands out. At 1 repeat the error is 2.0, twice the signal, and the attack fails.
6. Each bit costs one squaring and each 1 bit costs one extra multiply.
   ```python
   for e in (0b10000001, 0b11111111, 0b10101010):
       print(pow_branchy(3, e, 1000003)[1], len(format(e, "b")) + bin(e).count("1"))
   # 10 10
   # 16 16
   # 12 12
   ```

</details>

## 12. Check yourself

1. Why does `==` on secrets leak, and what exactly does the attacker observe?
2. Why does the byte-by-byte attack turn an exponential search into a linear one?
3. Why does noise not make a tiny timing leak safe?
4. What does `hmac.compare_digest` guarantee, and what does it not?
5. Why is comparing MACs better than comparing raw secrets of unknown length?
6. State the two main rules of constant-time coding and why each matters.
7. How does the mask trick select a value without a branch?
8. Why can a Python loop that "looks" constant-time still be unsafe?

<details>
<summary>Answers</summary>

1. The comparison returns at the first mismatching byte, so the time (here, the comparison count) grows with the number of correct leading bytes. The attacker observes response time as a function of the guess.
2. The attacker confirms one position at a time, so the cost is about `alphabet size * length` guesses instead of `alphabet size ^ length`.
3. The attacker repeats each guess and averages. The standard error shrinks with the square root of the number of repeats, so a small signal is recovered at the price of more samples.
4. It compares equal-length inputs without an early exit based on where they differ. It does not hide the length, and it does not protect other leaks in the surrounding code.
5. A MAC has fixed length, so length cannot leak, and it is keyed, so the attacker cannot predict how a guess maps to a digest and cannot recover the secret byte by byte even if a small leak remains.
6. Do not branch on secrets (different paths take different time) and do not index memory with secrets (the access pattern leaves a cache footprint). Compare with a constant-time function and prefer vetted libraries.
7. A secret bit becomes a mask of all ones or all zeros (`-bit`); `(a & mask) | (b & ~mask)` keeps `a` for ones and `b` for zeros, and the same instructions run either way.
8. Python's interpreter, memory allocation and the CPU introduce data-dependent timing, and a compiler or runtime can reintroduce early exits. Constant-time properties need a vetted implementation and dedicated testing, not just reading the source.

</details>

[Back to Security](../README.md)
