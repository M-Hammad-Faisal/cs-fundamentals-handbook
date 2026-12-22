# Side Channels and Constant-Time Code: Exercises

These problems go with the [Side Channels and Constant-Time Code lesson](README.md). Try each one before opening its solution.

## Problems

### Timing Attacks and Constant-Time Code

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

# (False, 1)
# (False, 3)
# (False, 3)
# (False, 3)

counts = {c: naive_equal(b"k" + c.encode() + b"??????", SECRET)[1] for c in "7ab"}
# {'7': 3, 'a': 2, 'b': 2}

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

# (b'k7q2xm9d', 256)
# (b'aaaaaaaa', 288)
# 2821109907456

# 288 1410554953728

rows = [(c, naive_equal(b"k7" + c.encode() + b"?????", SECRET)[1]) for c in "q2xa"]
# [('q', 4), ('2', 3), ('x', 3), ('a', 3)]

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
# (b'j4kmaxh5', 57600)

# True False

def select_branchy(bit, a, b):
    if bit:                      # branches on the secret bit: leaks through timing
        return a
    return b

def select_ct(bit, a, b):
    mask = -bit & 0xFFFFFFFF     # bit=1 -> 0xFFFFFFFF, bit=0 -> 0x00000000
    return ((a & mask) | (b & ~mask)) & 0xFFFFFFFF

# 10 20
# 10 20
# 0xffffffff 0x0
# True

def ct_is_zero(x):
    x &= 0xFFFFFFFF
    return 1 ^ (((x | -x) & 0xFFFFFFFF) >> 31)

# [1, 0, 0, 0, 0]

def ct_equal_ints(a, b):
    return ct_is_zero(a ^ b)

# 1 0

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

</details>

1. How many byte comparisons does `naive_equal(b"k7q2x???", SECRET)` make? Explain the number.
2. For a 10-character secret over our 36-character alphabet, what is the maximum number of guesses for the byte-by-byte attack (no noise), and how does it compare to brute force on average?
3. Show that comparing MACs hides the length: print the digest length of `mac(b"")` and `mac(b"a" * 1000)`.
4. Write `ct_min(a, b)` for small non-negative integers with no `if` and no `min`, using the mask trick. Test it on `(3, 9)`, `(9, 3)`, `(5, 5)` and `(0, 7)`.
5. With noise standard deviation 2.0 and 200 repeats, what is the standard error of each average, and how does it compare to the 1.0 signal?
6. For `pow_branchy`, show that the operation count equals the number of bits plus the number of 1 bits, for the three exponents used above.

<details>
<summary>Solutions</summary>

1. Six comparisons. The first five bytes `k7q2x` match, which is 5 comparisons, then the sixth byte `?` mismatches `m` and is also counted before the early return.
   ```python no-run
   print(naive_equal(b"k7q2x???", SECRET))
   # (False, 6)
   ```
2. At most `36 * 10 = 360` guesses with the attack, versus a brute-force average of half of `36**10`.
   ```python no-run
   print(36 * 10, 36 ** 10 // 2)
   # 360 1828079220031488
   ```
   So 360 guesses against an average of about 1.8 quadrillion (1,828,079,220,031,488) for brute force.
3. Both digests are 32 bytes.
   ```python no-run
   print(len(mac(b"")), len(mac(b"a" * 1000)))
   # 32 32
   ```
4. If `a - b` is negative then `a < b`, and `d >> 63` is `-1` (all ones); otherwise it is `0`. Pick `a` under the mask and `b` under its complement.
   ```python no-run
   def ct_min(a, b):
       d = a - b
       mask = d >> 63
       return (a & mask) | (b & ~mask)

   print([ct_min(a, b) for a, b in ((3, 9), (9, 3), (5, 5), (0, 7))])
   # [3, 3, 5, 0]
   ```
5. The standard error is `sigma / sqrt(repeats)`:
   ```python no-run
   print(round(2 / 200 ** 0.5, 3))
   # 0.141
   ```
   About 0.14, roughly seven times smaller than the signal of 1.0, so the correct letter stands out. At 1 repeat the error is 2.0, twice the signal, and the attack fails.
6. Each bit costs one squaring and each 1 bit costs one extra multiply.
   ```python no-run
   for e in (0b10000001, 0b11111111, 0b10101010):
       print(pow_branchy(3, e, 1000003)[1], len(format(e, "b")) + bin(e).count("1"))
   # 10 10
   # 16 16
   # 12 12
   ```

</details>

### Cache and Speculation Side Channels

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python

HIT, MISS = 1, 100

class Cache:
    """A tiny set-associative cache with LRU replacement. Costs are made-up units, not real timings."""
    def __init__(self, sets=64, ways=4, line=64):
        self.sets, self.ways, self.line = sets, ways, line
        self.rows = [[] for _ in range(sets)]      # each row lists tags, most recently used last

    def locate(self, addr):
        block = addr // self.line
        return block % self.sets, block // self.sets   # (set index, tag)

    def access(self, addr):
        s, tag = self.locate(addr)
        row = self.rows[s]
        if tag in row:
            row.remove(tag)
            row.append(tag)
            return HIT
        if len(row) == self.ways:
            row.pop(0)                              # evict the least recently used line
        row.append(tag)
        return MISS

    def flush(self, addr):
        s, tag = self.locate(addr)
        if tag in self.rows[s]:
            self.rows[s].remove(tag)

c = Cache()
# [100, 1, 100, 1]
c.flush(0)
# 100
# (0, 0) (1, 0) (0, 1)

c = Cache()
stride = c.sets * c.line                   # addresses this far apart share a set
# [100, 100, 100, 100, 100]
# [100, 100, 100, 100, 100]
c = Cache()
# [100, 100, 100, 100] 1 100 1 100

TABLE = 0x10000                              # shared table: 16 entries, one cache line each

def victim_lookup(cache, nibble):
    cache.access(TABLE + nibble * 64)        # secret-dependent memory access

def flush_reload(secret_nibble):
    cache = Cache()
    for v in range(16):
        cache.flush(TABLE + v * 64)          # 1. flush
    victim_lookup(cache, secret_nibble)      # 2. victim runs
    return [cache.access(TABLE + v * 64) for v in range(16)]   # 3. reload and time

t = flush_reload(0xA)
# [100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 1, 100, 100, 100, 100, 100]
# 10 15

def recover_bytes(secret):
    out = bytearray()
    for byte in secret:
        hi = flush_reload(byte >> 4)         # victim looks up the high nibble
        lo = flush_reload(byte & 15)         # then the low nibble
        out.append(hi.index(HIT) * 16 + lo.index(HIT))
    return bytes(out)

# b'Key42'

ATT = 0x40000                                # the attacker's own buffer

def prime_probe(secret_nibble):
    cache = Cache()
    for s in range(cache.sets):
        for w in range(cache.ways):
            cache.access(ATT + (w * cache.sets + s) * 64)   # prime: fill every way of every set
    victim_lookup(cache, secret_nibble)                    # victim evicts one attacker line
    cost = []
    for s in range(cache.sets):
        cost.append(sum(cache.access(ATT + (w * cache.sets + s) * 64) for w in range(cache.ways)))
    return cost, cache

cost, cache = prime_probe(11)
slow = [s for s, c in enumerate(cost) if c > cache.ways * HIT]
# [4, 400] [11]
base_set = (TABLE // 64) % cache.sets
# 11 11

class Predictor:
    def __init__(self):
        self.counter = 0                       # 0..3; predicts "taken" when 2 or more
    def predict(self):
        return self.counter >= 2
    def update(self, taken):
        self.counter = min(3, self.counter + 1) if taken else max(0, self.counter - 1)

ARRAY1_SIZE = 8
SIZE_ADDR = 0x1000                             # where the bound lives in memory
PROBE = 0x100000                               # array2: one cache line per possible byte value
# array1 is the first 8 bytes; the bytes after it are a secret that must never be read via array1
memory = bytearray(b"\x01\x02\x03\x04\x05\x06\x07\x08" + b"S3cret!")

class Machine:
    def __init__(self):
        self.cache = Cache(sets=256, ways=4)
        self.pred = Predictor()
        self.speculated = 0

    def victim(self, x, mode="vulnerable"):
        """if x < ARRAY1_SIZE: touch PROBE[array1[x] * 64]. Returns the architectural result."""
        resolve_cost = self.cache.access(SIZE_ADDR)      # slow if the bound is not cached
        taken_predicted = self.pred.predict()
        actual = x < ARRAY1_SIZE
        if mode == "masked":
            x &= ARRAY1_SIZE - 1                         # mitigation: force the index in range
        # Speculation only gets ahead if the branch resolves slowly and the predictor guessed "taken"
        if taken_predicted and resolve_cost == MISS and mode != "fenced":
            self.speculated += 1
            self.cache.access(PROBE + memory[x] * 64)    # runs even when x is out of bounds
        self.pred.update(actual)
        if actual:
            v = memory[x]
            self.cache.access(PROBE + v * 64)
            return v
        return None                                      # architecturally, nothing is read

    def probe_hits(self):
        return [v for v in range(256) if self.cache.access(PROBE + v * 64) == HIT]

def attack(index, mode="vulnerable", trains=6, flush_size=True):
    m = Machine()
    for i in range(trains):
        m.victim(i % ARRAY1_SIZE, mode)                  # 1. train: in-bounds calls
    m.speculated = 0
    for v in range(256):
        m.cache.flush(PROBE + v * 64)                    # 2. flush the probe array...
    if flush_size:
        m.cache.flush(SIZE_ADDR)                         #    ...and the bound
    result = m.victim(index, mode)                       # 3. out-of-bounds call
    return result, m.speculated, m.probe_hits()          # 4. probe

# (None, 1, [83])
# S
secret = bytes(attack(8 + i)[2][0] for i in range(7))
# b'S3cret!'

for t in range(4):
    print(t, attack(8, trains=t)[1:])
# 0 (0, [])
# 1 (0, [])
# 2 (1, [83])
# 3 (1, [83])
# (None, 0, [])

# (None, 0, [])
# [[1], [2], [3], [4], [5], [6], [7]]
```

</details>

1. Run `flush_reload` for the nibbles 0, 7 and 15 and print the recovered index for each.
2. Use `recover_bytes` on the two bytes `b"\x00\xff"`. Does it work for the extreme values?
3. Run `prime_probe` for nibbles 0, 7 and 15. For each, print the nibble, the slow set and the recovered value.
4. In `attack`, vary `trains` from 0 to 3 (already shown in section 6). Explain exactly why 2 is the threshold, using the `Predictor` class.
5. What happens when the attacker does not flush the bound (`flush_size=False`)? Explain in terms of the speculation window.
6. For the masked mitigation, what does the attacker learn when they ask for index 8 to 14? Is that a leak of the secret?

<details>
<summary>Solutions</summary>

1. Each run recovers the nibble used by the victim.
   ```python no-run
   print([flush_reload(n).index(HIT) for n in (0, 7, 15)])
   # [0, 7, 15]
   ```
2. Yes: both extremes are recovered.
   ```python no-run
   print(recover_bytes(b"\x00\xff"))
   # b'\x00\xff'
   ```
3. The slow set is the table's base set plus the nibble (the base set here is 0, so they coincide).
   ```python no-run
   for n in (0, 7, 15):
       cost, cache = prime_probe(n)
       slow = [s for s, c in enumerate(cost) if c > cache.ways * HIT]
       print(n, slow, (slow[0] - base_set) % 64)
   # 0 [0] 0
   # 7 [7] 7
   # 15 [15] 15
   ```
4. The counter starts at 0 and each in-bounds (taken) call adds 1. `predict` returns true only when `counter >= 2`, so it takes two in-bounds calls to flip the prediction. With 0 or 1 training calls the CPU predicts "not taken" and never runs the body speculatively.
5. The bound is then a cache hit, so `resolve_cost` is `HIT`: the branch resolves immediately, there is no window to run the body early, and nothing is left in the cache.
   ```python no-run
   print(attack(8, flush_size=False))
   # (None, 0, [])
   ```
6. The attacker sees `[1] ... [7]`, which are the legal values of `array1` selected by the masked index (`x & 7`), not the secret bytes. No secret leaks, because the speculative read can never leave the array. (In real software, masking must be applied to the exact index used in the exact place; it is a careful engineering technique, not a general fix.)
   ```python no-run
   print([attack(8 + i, "masked")[2] for i in range(7)])
   # [[1], [2], [3], [4], [5], [6], [7]]
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Timing Attacks and Constant-Time Code](01-timing-attacks-and-constant-time.md) · [Cache and Speculation Side Channels](02-cache-and-speculation-side-channels.md)
