# Monte Carlo Tests: Matrix Checks, Primality and Minimum Cuts

**Prerequisites:** [Las Vegas, Monte Carlo and selection](01-las-vegas-monte-carlo-and-selection.md) and [number theory for programmers](../number-theory/01-number-theory-for-programmers.md) (modular arithmetic).

## 1. In plain words

Sometimes checking or finding an answer exactly is expensive, but a cheap random experiment is right often enough, and repeating it makes mistakes as rare as you like. This is like tasting a few spoonfuls of a large pot of soup: one spoonful can mislead, twenty stirred spoonfuls rarely do. All three algorithms here are **Monte Carlo** with **one-sided error**: one of the two possible answers is always trustworthy.

| Algorithm | Trustworthy answer | Can be wrong | One run fails with probability at most |
|-----------|--------------------|--------------|------------------------------------------|
| Freivalds | "the product is wrong" | "looks right" | 1/2 |
| Miller-Rabin | "composite" | "probably prime" | 1/4 |
| Karger | every reported cut is a real cut | it may not be the smallest | `1 - 2/(n(n-1))` |

## 2. Freivalds: checking a matrix product

Someone claims that `A x B = C` for large `n x n` matrices. Recomputing the product by the school method costs `O(n^3)`. Freivalds' trick: pick a random vector `r` of 0s and 1s and compare `A(Br)` with `Cr`. Each side is just matrix-times-vector, `O(n^2)`. If `C` is right the two always agree. If `C` is wrong they disagree with probability at least one half.

```python
import random
import math
from itertools import combinations

def mat_vec(m, v):
    return [sum(x * y for x, y in zip(row, v)) for row in m]

def freivalds(a, b, c, rng, rounds):
    """False means 'certainly A*B != C'; True means 'probably equal'."""
    for _ in range(rounds):
        r = [rng.randrange(2) for _ in range(len(c))]
        if mat_vec(a, mat_vec(b, r)) != mat_vec(c, r):
            return False
    return True

def mat_mul(a, b):
    columns = list(zip(*b))
    return [[sum(x * y for x, y in zip(row, col)) for col in columns] for row in a]

rng = random.Random(5)
size = 30
A = [[rng.randrange(10) for _ in range(size)] for _ in range(size)]
B = [[rng.randrange(10) for _ in range(size)] for _ in range(size)]
C = mat_mul(A, B)
wrong = [row[:] for row in C]
wrong[3][17] += 1                                                    # a single bad entry out of 900
print(freivalds(A, B, C, rng, 20), freivalds(A, B, wrong, rng, 20))
# True False
for rounds in (1, 2, 5, 10):
    fooled = sum(freivalds(A, B, wrong, rng, rounds) for _ in range(2000))
    print(rounds, "rounds: fooled", fooled / 2000, "| bound", 0.5 ** rounds)
# 1 rounds: fooled 0.4955 | bound 0.5
# 2 rounds: fooled 0.25 | bound 0.25
# 5 rounds: fooled 0.0325 | bound 0.03125
# 10 rounds: fooled 0.001 | bound 0.0009765625
```

A single wrong entry is noticed only when the random vector has a 1 in that column, so one round misses it about half of the time, and every further round halves the chance again (measured values wander a little around the bound).

## 3. Miller-Rabin: a Monte Carlo primality test

How do you tell whether a 300-digit number is prime? Trial division would outlast the universe. **Fermat's little theorem** says that if `p` is prime and `a` is not a multiple of `p`, then `a^(p-1) mod p = 1`. So pick a random `a`; if the result is not 1, `n` is **definitely composite**. But a result of 1 does not prove primality: some composites pass for many bases, and the **Carmichael numbers** (561 is the smallest) pass for **every** base coprime to them. Fermat's test can never be made reliable on those.

**Miller-Rabin** adds a second check. Write `n - 1 = 2^s * d` with `d` odd. For a prime `n`, the sequence `a^d, a^(2d), a^(4d), ..., a^((n-1))` (all mod `n`) must either start at 1 or contain `n - 1` before it reaches 1, because the only square roots of 1 modulo a prime are `1` and `-1`. A composite number that breaks this rule is caught; a base `a` that fails to catch a composite is a **liar**. The key theorem: for any odd composite `n`, **at most a quarter of the bases are liars**. So one random base has error probability at most `1/4`, and `k` independent bases give at most `4^-k` (with `k = 20`, below one in a trillion).

```python
def miller_rabin_round(n, a):
    """False means 'definitely composite'; True means 'probably prime' for this base."""
    d, s = n - 1, 0
    while d % 2 == 0:
        d //= 2
        s += 1
    x = pow(a, d, n)
    if x in (1, n - 1):
        return True
    for _ in range(s - 1):
        x = x * x % n
        if x == n - 1:
            return True
    return False

def is_probable_prime(n, rng, rounds=20):
    if n < 2:
        return False
    for p in (2, 3, 5, 7):
        if n % p == 0:
            return n == p
    return all(miller_rabin_round(n, rng.randrange(2, n - 1)) for _ in range(rounds))

def sieve(limit):
    flags = [True] * limit
    flags[0:2] = [False, False]
    for i in range(2, int(limit ** 0.5) + 1):
        if flags[i]:
            flags[i * i::i] = [False] * len(flags[i * i::i])
    return flags

LIMIT = 10_000
truth = sieve(LIMIT)
rng = random.Random(13)
wrong = [n for n in range(LIMIT) if is_probable_prime(n, rng) != truth[n]]
print("disagreements with the sieve below 10000:", wrong)
# disagreements with the sieve below 10000: []

def fermat_passes_all_coprime_bases(n):
    return all(pow(a, n - 1, n) == 1 for a in range(2, n) if math.gcd(a, n) == 1)

carmichael = [561, 1105, 1729, 2465, 2821, 6601, 8911]
print([(n, fermat_passes_all_coprime_bases(n), is_probable_prime(n, rng)) for n in carmichael])
# [(561, True, False), (1105, True, False), (1729, True, False), (2465, True, False), (2821, True, False), (6601, True, False), (8911, True, False)]

composites = [n for n in range(4, LIMIT) if not truth[n]]
fermat2 = [n for n in composites if pow(2, n - 1, n) == 1]
strong2 = [n for n in composites if miller_rabin_round(n, 2)]
print(len(fermat2), "composites below 10000 fool a single base-2 Fermat test;", len(strong2), "fool a single base-2 Miller-Rabin round")
# 22 composites below 10000 fool a single base-2 Fermat test; 5 fool a single base-2 Miller-Rabin round
print(strong2[:5])
# [2047, 3277, 4033, 4681, 8321]
```

The test never calls a prime composite (primes have no witnesses), so its only error is calling a composite "probably prime", and with 20 random bases that is vanishingly rare: it agrees with the sieve on all 10,000 numbers. The Carmichael numbers fool Fermat with every coprime base (the `True` in the second column), but Miller-Rabin rejects them. A single fixed base is not enough either (a few composites still fool base 2), which is why you repeat with several bases. For numbers below `2^64`, a fixed small set of bases is known to give a **deterministic** answer (see the [number theory lesson](../number-theory/01-number-theory-for-programmers.md)).

## 4. Karger's randomised minimum cut

A **cut** splits a graph's vertices into two non-empty groups; its size is the number of edges crossing between them. The **minimum cut** is the fewest edges whose removal disconnects the graph (think: the weakest link of a network). Karger's idea is almost silly: pick a random edge, **contract** it (merge its two endpoints into one super-vertex, keeping parallel edges, dropping self-loops), and repeat until only two super-vertices remain. The edges left between them form a cut.

Why it works: the minimum cut is small, so a random edge is **unlikely to be in it**. If it never contracts a min-cut edge, the final cut is a minimum cut. Probability that one run succeeds is at least `2 / (n (n-1))` (about `1/28` for `n = 8`), which is small, but runs are cheap and independent, so repeating `r` times fails with probability at most `(1 - 2/(n(n-1)))^r`. Contracting edges in a random order, skipping self-loops, is equivalent to repeatedly picking a random remaining edge, and a union-find structure does the merging.

```python
# two K4 cliques (vertices 0-3 and 4-7) joined by two bridge edges: the minimum cut has 2 edges
clique_a = list(combinations(range(4), 2))
clique_b = list(combinations(range(4, 8), 2))
edges = clique_a + clique_b + [(3, 4), (0, 7)]
N = 8

def karger_once(n, edges, rng):
    parent = list(range(n))
    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x
    order = edges[:]
    rng.shuffle(order)
    components = n
    for u, v in order:
        if components == 2:
            break
        ru, rv = find(u), find(v)
        if ru != rv:                                                 # skipping self-loops
            parent[ru] = rv
            components -= 1
    return sum(find(u) != find(v) for u, v in edges)

def brute_force_min_cut(n, edges):
    best = len(edges)
    for mask in range(1, 2 ** (n - 1)):                             # vertex n-1 is always on side 0
        best = min(best, sum(((mask >> u) & 1) != ((mask >> v) & 1) for u, v in edges))
    return best

true_min = brute_force_min_cut(N, edges)
rng = random.Random(17)
single = [karger_once(N, edges, rng) for _ in range(3000)]
print("true min cut:", true_min, "| single-run success rate:", round(single.count(true_min) / len(single), 3), "| guaranteed at least", round(2 / (N * (N - 1)), 3))
# true min cut: 2 | single-run success rate: 0.209 | guaranteed at least 0.036

def karger_repeated(n, edges, rng, repeats):
    return min(karger_once(n, edges, rng) for _ in range(repeats))

for repeats in (1, 5, 20, 60):
    successes = sum(karger_repeated(N, edges, rng, repeats) == true_min for _ in range(400))
    print(repeats, "repeats:", successes / 400)
# 1 repeats: 0.2375
# 5 repeats: 0.645
# 20 repeats: 0.9925
# 60 repeats: 1.0
```

One run succeeds only a fraction of the time (above the guaranteed `1/28`, because this graph's cut is unusually easy to find), but keeping the **best of 60 runs** succeeds almost always. This is **Monte Carlo with one-sided error**: the algorithm never reports a cut smaller than the true minimum (every output is a real cut), so repeating and keeping the minimum can only improve it. For `n` vertices, about `n^2 ln n` repetitions drive the failure chance below `1/n`; the Karger-Stein refinement is faster still.

## 5. What changes in real systems

- **Key generation** for RSA-style schemes picks random large odd numbers and runs a probabilistic primality test until one passes. Use a vetted cryptography library and a secure random source.
- **Deterministic variants:** for numbers below `2^64` a small fixed set of Miller-Rabin bases is known to give an exact answer.
- **Fingerprinting** uses the Freivalds idea widely: compare a short random summary of two large objects instead of the objects.
- **Minimum cuts in practice** are usually computed with max-flow (see [connectivity and max flow](../graph-algorithms/02-connectivity-scc-and-flow.md)) or deterministic cut algorithms; Karger's method is valued for its simplicity and for being easy to run in parallel.

## 6. Common mistakes

- Trusting the Fermat test, or a single Miller-Rabin base, for numbers an attacker may have chosen.
- Believing "probably prime" and "composite" are equally uncertain: "composite" is a proof.
- Multiplying failure probabilities for runs that are **not independent** (same seed, same base).
- Forgetting that Karger's single run usually fails on large graphs; the repetitions are part of the algorithm.
- Using floating-point matrices in Freivalds and comparing with `!=`: rounding makes correct products look wrong. Use integers or a tolerance.

## 7. Two real-world examples

*Checking work done elsewhere.* A program hands a heavy matrix multiplication to a faster but less trusted machine. It verifies the result with a few Freivalds rounds, which costs far less than redoing the work.

*Finding the weak point of a network.* A planner models sites as vertices and cables as edges and wants the fewest cables whose failure would split the network. Many randomised contraction runs, keeping the smallest cut seen, give a strong candidate with a quantifiable chance of missing a better one.

## 8. Practice

1. List the composites below 3,000 that fool a single Miller-Rabin round with base 2.
2. For the 8-vertex graph of section 4, a single Karger run succeeds with probability at least `2 / (n (n-1))`. How many independent runs guarantee a failure probability under 1%?
3. Use `is_probable_prime` to find the first prime larger than `10^12`.
4. Count how many of the bases from 2 to `n - 2` are liars for `n = 2047` and compare with the quarter bound.
5. Find a vector that fails to expose the wrong matrix of section 2, and say what property it has.
6. Run `karger_repeated` on a ring of 8 vertices. What is the minimum cut, and why is every run successful?

<details>
<summary>Solutions</summary>

1. Test every odd composite with one round at base 2.

```python
print([n for n in range(3, 3000, 2) if not truth[n] and miller_rabin_round(n, 2)])
# [2047]
```

This is the smallest **strong pseudoprime** to base 2. Adding base 3 catches it.

2. Solve `(27/28)^r < 0.01`.

```python
p = 2 / (8 * 7)
print(math.ceil(math.log(0.01) / math.log(1 - p)))
# 127
```

The bound is conservative: the measured success rate was much higher, so far fewer runs sufficed.

3. Scan upwards from the next integer.

```python
candidate = 10 ** 12 + 1
while not is_probable_prime(candidate, random.Random(91)):
    candidate += 1
print(candidate)
# 1000000000039
```

4. A liar is a base for which the round says "probably prime".

```python
liars = sum(miller_rabin_round(2047, a) for a in range(2, 2046))
print(liars, 2044, round(liars / 2044, 4))
# 240 2044 0.1174
```

Far below a quarter. The bound is about the worst composites, not typical ones.

5. Any vector with 0 in column 17 gives both sides the same value, because the changed entry is multiplied by 0.

```python
blind = [1] * size
blind[17] = 0
print(mat_vec(A, mat_vec(B, blind)) == mat_vec(wrong, blind))
# False
```

6. A ring needs 2 cut edges. Contracting a ring always leaves a smaller ring, so the final two super-vertices are joined by exactly 2 edges.

```python
ring = [(i, (i + 1) % 8) for i in range(8)]
print(brute_force_min_cut(8, ring), sorted({karger_once(8, ring, random.Random(s)) for s in range(200)}))
# 2 [2]
```

</details>

## 9. Check yourself

1. What does it mean that a test has one-sided error?
2. Why does Freivalds cost `O(n^2)` per round while multiplying costs more?
3. Why can Fermat's test never be made reliable for Carmichael numbers?
4. What second condition does Miller-Rabin add?
5. After `k` independent random bases, how likely is a composite to survive?
6. Why is a random edge unlikely to lie in a minimum cut?
7. Why can repeating Karger and keeping the minimum never make the answer worse?

<details>
<summary>Answers</summary>

1. One of its answers is always correct; only the other can be mistaken.
2. It multiplies matrices by vectors only: `Br`, then `A(Br)`, and `Cr`.
3. They pass for every base coprime to them, so only the rare bases sharing a factor reveal them.
4. The sequence of repeated squarings must start at 1 or reach `n - 1` before reaching 1, because a prime modulus has only the square roots `1` and `-1` of 1.
5. At most `4^-k`.
6. A minimum cut is small relative to the number of edges, since every vertex has degree at least the cut size.
7. Every output is the size of a real cut, so it is never below the true minimum.

</details>

[Back to Algorithms](../README.md)
