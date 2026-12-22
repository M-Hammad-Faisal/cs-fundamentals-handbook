# Information Theory and Compression: Exercises

These problems go with the [Information Theory and Compression lesson](README.md). Try each one before opening its solution.

## Problems

### Information and Entropy

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from math import log2
from collections import Counter
import random
import zlib

for p in (1 / 2, 1 / 8, 1 / 1024):
    print(p, log2(1 / p))
# 0.5 1.0
# 0.125 3.0
# 0.0009765625 10.0
# 4.0

def entropy(probs):
    return sum(p * log2(1 / p) for p in probs if p > 0)

# 1.0
# 0.469
# 0.0808
# 0.0
# 3.0
# 8.0
# 1.75

for p in (0.0, 0.1, 0.25, 0.5, 0.75, 0.9, 1.0):
    h = entropy([p, 1 - p])
    print(f"{p:<5}{h:.3f} {'#' * round(h * 20)}")
# 0.0  0.000 
# 0.1  0.469 #########
# 0.25 0.811 ################
# 0.5  1.000 ####################
# 0.75 0.811 ################
# 0.9  0.469 #########
# 1.0  0.000 

sample = ("the quick brown fox jumps over the lazy dog while the cat sleeps on the warm mat "
          "and the rain falls on the quiet town where people read the news and drink hot tea "
          "in the evening after the long day of work in the old streets near the river")
letters = [c for c in sample if c.isalpha() or c == " "]
counts = Counter(letters)
total = sum(counts.values())
probs = {c: n / total for c, n in counts.items()}
h_text = entropy(probs.values())

# 238 27
# 4.02
# 4.755
# [(' ', 49), ('e', 30), ('t', 20), ('n', 15)]

def conditional_entropy(text):
    following = {}
    for a, b in zip(text, text[1:]):
        following.setdefault(a, Counter())[b] += 1
    pairs = len(text) - 1
    return sum(sum(c.values()) / pairs * entropy([n / sum(c.values()) for n in c.values()])
               for c in following.values())

# 4.02 2.34

ab = "ab" * 500
# 1.0 0.0

rng = random.Random(42)
random_bytes = rng.randbytes(10_000)
repetitive = b"abcabcabc" * 1111 + b"a"
# 10000 10000
z_rand = zlib.compress(random_bytes, 9)
z_rep = zlib.compress(repetitive, 9)
# True
# True
# True
text_bytes = sample.encode()
# True
# 120

n = 3
inputs = 2 ** n
shorter = sum(2 ** k for k in range(n))
# 8 7
# True

for k in (1, 8, 16):
    print(k, sum(2 ** j for j in range(100 - k + 1)) / 2 ** 100)
# 1 1.0
# 8 0.0078125
# 16 3.0517578125e-05

def byte_entropy(data):
    c = Counter(data)
    return entropy([v / len(data) for v in c.values()])

# 7.98 1.58
# 8.0 True
```

</details>

1. Compute the entropy of the distribution `[0.7, 0.2, 0.1]` in bits. Is it above or below `log2(3)`, and why?
2. How many bits of surprise are in rolling a 6 on a fair die? In rolling two sixes with two dice?
3. Why does compressing a file that is already compressed not help? Show it with `zlib`.
4. A source emits `A` with probability 0.5, `B` with 0.25 and `C` with 0.25. Give a yes/no question strategy that averages exactly the entropy.
5. A password is 8 characters, each chosen uniformly at random from the 26 lowercase letters. How many bits of entropy? How does it compare with 8 characters chosen from 62 letters and digits?
6. How many distinct files of exactly 2 bytes exist, and how many files are shorter than 2 bytes? What does this say about compressing all 2-byte files?

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(round(entropy([0.7, 0.2, 0.1]), 3), round(log2(3), 3))
   # 1.157 1.585
   ```
   Below. Uniform is the maximum for three outcomes; any skew makes the outcome more predictable and lowers entropy.
2. ```python no-run
   print(round(log2(6), 3), round(log2(36), 3))
   # 2.585 5.17
   ```
   The dice are independent, so their surprises add.
3. ```python no-run
   again = zlib.compress(z_rep, 9)
   print(len(z_rand) >= len(random_bytes), len(zlib.compress(z_rand, 9)) >= len(z_rand))
   # True True
   ```
   The first pass removed the predictability. What remains looks close to random, and random data cannot shrink. In the block above the second pass over compressed *random* data grows again. A very repetitive input can leave some pattern in its compressed form (compare `len(again)` with `len(z_rep)` yourself), but that is an exception you should not count on.
4. Ask "is it A?". If not, ask "is it B?". Average questions: `0.5*1 + 0.25*2 + 0.25*2 = 1.5`, which equals the entropy.
   ```python no-run
   print(entropy([0.5, 0.25, 0.25]))
   # 1.5
   ```
5. ```python no-run
   print(round(8 * log2(26), 1), round(8 * log2(62), 1))
   # 37.6 47.6
   ```
   About 37.6 bits against 47.6. Each extra bit doubles the guessing work, so 10 bits is roughly a thousand times harder.
6. ```python no-run
   print(256 ** 2, sum(256 ** k for k in range(2)))
   # 65536 257
   ```
   65,536 files of 2 bytes, but only 257 shorter ones (the empty file and 256 one-byte files). At most 257 of them could be made shorter.

</details>

### Lossless Compression

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from itertools import groupby
import heapq
from itertools import count
from math import ceil, log2
from collections import Counter
import random
import zlib

def rle_encode(s):
    return [(ch, len(list(g))) for ch, g in groupby(s)]

def rle_decode(pairs):
    return "".join(ch * n for ch, n in pairs)

def rle_size(pairs):
    return sum(1 + len(str(n)) for _, n in pairs)   # one character plus the digits of the count

# [('a', 4), ('b', 3), ('c', 2), ('a', 1)]
# aaaabbbcca
for s in ("a" * 1000, "abcdefgh", "aabbccdd"):
    pairs = rle_encode(s)
    print(len(s), rle_size(pairs), rle_decode(pairs) == s)
# 1000 5 True
# 8 16 True
# 8 8 True

def entropy(probs):
    return sum(p * log2(1 / p) for p in probs if p > 0)

def huffman_codes(freqs):
    tie = count()                                   # tie-breaker so the heap never compares tree nodes
    heap = [(f, next(tie), sym) for sym, f in freqs.items()]
    heapq.heapify(heap)
    if len(heap) == 1:                              # a one-symbol alphabet still needs one bit
        return {heap[0][2]: "0"}
    while len(heap) > 1:
        f1, _, left = heapq.heappop(heap)
        f2, _, right = heapq.heappop(heap)
        heapq.heappush(heap, (f1 + f2, next(tie), (left, right)))
    codes = {}
    def walk(node, prefix):
        if isinstance(node, tuple):
            walk(node[0], prefix + "0")
            walk(node[1], prefix + "1")
        else:
            codes[node] = prefix
    walk(heap[0][2], "")
    return codes

def huff_encode(text, codes):
    return "".join(codes[c] for c in text)

def huff_decode(bits, codes):
    reverse = {v: k for k, v in codes.items()}
    out, current = [], ""
    for b in bits:
        current += b
        if current in reverse:                      # prefix property: the first match is the symbol
            out.append(reverse[current])
            current = ""
    return "".join(out)

freqs = {"a": 45, "b": 13, "c": 12, "d": 16, "e": 9, "f": 5}
codes = huffman_codes(freqs)
for sym in sorted(codes, key=lambda s: (len(codes[s]), s)):
    print(sym, freqs[sym], codes[sym])
# a 45 0
# b 13 101
# c 12 100
# d 16 111
# e 9 1101
# f 5 1100

total_freq = sum(freqs.values())
avg = sum(freqs[s] * len(c) for s, c in codes.items()) / total_freq
# 2.24 2.22 3

sample = ("the quick brown fox jumps over the lazy dog while the cat sleeps on the warm mat "
          "and the rain falls on the quiet town where people read the news and drink hot tea "
          "in the evening after the long day of work in the old streets near the river")
counts = Counter(sample)
h_text = entropy([n / len(sample) for n in counts.values()])
codes_t = huffman_codes(counts)
bits = huff_encode(sample, codes_t)
# 1904 1190 964
# True
avg_t = len(bits) / len(sample)
# 4.05 4.02 True

def canonical(lengths):
    code, prev, out = 0, 0, {}
    for sym, n in sorted(lengths.items(), key=lambda kv: (kv[1], kv[0])):
        code <<= n - prev
        out[sym] = format(code, f"0{n}b")
        code, prev = code + 1, n
    return out

lengths = {s: len(c) for s, c in codes.items()}
# {'a': '0', 'b': '100', 'c': '101', 'd': '110', 'e': '1110', 'f': '1111'}

def lz77_compress(data, window=255, min_len=3):
    i, tokens = 0, []
    while i < len(data):
        best_len, best_off = 0, 0
        for j in range(max(0, i - window), i):          # try every start inside the window
            k = 0
            while i + k < len(data) and data[j + k] == data[i + k] and k < 255:
                k += 1
            if k > best_len:
                best_len, best_off = k, i - j
        if best_len >= min_len:
            tokens.append((best_off, best_len))         # a back-reference
            i += best_len
        else:
            tokens.append(data[i])                      # a literal byte
            i += 1
    return tokens

def lz77_decompress(tokens):
    out = bytearray()
    for t in tokens:
        if isinstance(t, int):
            out.append(t)
        else:
            offset, length = t
            for _ in range(length):
                out.append(out[-offset])                # one byte at a time (overlap-safe)
    return bytes(out)

msg = b"abracadabra abracadabra abracadabra"
toks = lz77_compress(msg)
# [97, 98, 114, 97, 99, 97, 100, (7, 4), 32, (12, 23)]
# True
# 35 10
rep = b"ab" * 20
t2 = lz77_compress(rep)
# [97, 98, (2, 38)] True
rng = random.Random(7)
blob = rng.randbytes(300) + b"hello hello hello hello" + rng.randbytes(50)
# True

block = random.Random(3).randbytes(100)
data = block + bytes(200) + block
for window in (64, 255, 400):
    t = lz77_compress(data, window=window)
    print(window, len(t), lz77_decompress(t) == data)
# 64 202 True
# 255 202 True
# 400 103 True

timestamps = [1700000000 + 5 * i + (i % 3 == 0) for i in range(1000)]
deltas = [timestamps[0]] + [b - a for a, b in zip(timestamps, timestamps[1:])]
# [1700000001, 4, 5, 6, 4, 5, 6, 4] [4, 5, 6]
restored = [deltas[0]]
for d in deltas[1:]:
    restored.append(restored[-1] + d)
# True

def as_bytes(nums):
    return b"".join(n.to_bytes(8, "big") for n in nums)

# True

column = ["error", "info", "info", "warn", "info", "error", "info", "info"] * 3
dictionary = sorted(set(column))
index = {v: i for i, v in enumerate(dictionary)}
encoded = [index[v] for v in column]
# ['error', 'info', 'warn'] [0, 1, 1, 2, 1, 0, 1, 1]
# True

bomb = zlib.compress(bytes(1_000_000), 9)
d = zlib.decompressobj()
first = d.decompress(bomb, 10_000)
# True 10000 True
```

</details>

1. Build the Huffman code by hand for frequencies `x=5, y=9, z=12, w=13, v=16, u=45`, then check with the code. What is the average code length per symbol?
2. Run-length encode `"112233"`. What breaks if you write the result as one string with the count right after each symbol? List three RLE edge cases.
3. What does the Huffman code for a one-symbol alphabet look like, and why is that a little odd given its entropy?
4. Decompress by hand the LZ77 tokens `[65, 66, (2, 5)]` (65 is `A`, 66 is `B`), then check.
5. Delta-encode `[100, 103, 106, 110, 110]`. Which part cannot be dropped?
6. Design question: you must store 50 GB of web server access logs per day for 90 days and still answer "all requests from one user in the last week" within seconds. What would you do?

<details>
<summary>Solutions</summary>

1. By hand: merge the two rarest, `x+y = 14`; then `z+w = 25`; then `14 + v(16) = 30`; then `25 + 30 = 55`; finally `u(45) + 55 = 100`. So `u` is 1 bit, `v`, `w` and `z` are 3 bits, and `x` and `y` are 4 bits. Average: `(45*1 + 16*3 + 13*3 + 12*3 + 9*4 + 5*4) / 100 = 2.24`.
   ```python no-run
   f2 = {"x": 5, "y": 9, "z": 12, "w": 13, "v": 16, "u": 45}
   c2 = huffman_codes(f2)
   print({k: c2[k] for k in sorted(c2, key=lambda s: -f2[s])})
   # {'u': '0', 'v': '111', 'w': '101', 'z': '100', 'y': '1101', 'x': '1100'}
   print(sum(f2[s] * len(c2[s]) for s in f2) / sum(f2.values()))
   # 2.24
   ```
   The exact bit patterns depend on which child goes left, but the code lengths and the average stay the same.
2. ```python no-run
   print(rle_encode("112233"), rle_decode(rle_encode("112233")) == "112233")
   # [('1', 2), ('2', 2), ('3', 2)] True
   ```
   Flattened into one string you get `"122232"`. That is ambiguous when the data contains digits: you cannot tell whether `"1222"` means `1` repeated 222 times or something else. Pairs, an escape or a length-prefixed format avoid it. Edge cases: the empty string (`[]`), a run longer than the count field can hold (a one-byte count caps at 255, so longer runs are split), and data with no runs, where RLE doubles the size.
3. ```python no-run
   print(huffman_codes({"only": 10}))
   # {'only': '0'}
   ```
   Entropy is 0 (nothing is ever surprising), but a symbol-by-symbol prefix code cannot use fewer than 1 bit per symbol. Run-length or arithmetic coding would represent such a stream in almost no space.
4. After `AB`, go back 2 and copy 5, one byte at a time: `A`, `B`, `A`, `B`, `A`.
   ```python no-run
   print(lz77_decompress([65, 66, (2, 5)]))
   # b'ABABABA'
   ```
5. ```python no-run
   v = [100, 103, 106, 110, 110]
   print([v[0]] + [b - a for a, b in zip(v, v[1:])])
   # [100, 3, 3, 4, 0]
   ```
   The first value: without it the differences have no starting point.
6. A reasonable design: a column-oriented format, partitioned by day (and perhaps by a hash of user ID), dictionary encoding for method, status and path, delta encoding for timestamps and a general compressor such as zstd on top. Day partitions let "last week" skip older data, and sorting or indexing by user ID lets a query read only matching blocks. Compress recent days lightly and recompress older days harder. Measure ratio and query latency on a real day of data before fixing settings.

</details>

### Lossy Compression

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import numpy as np
import zlib
from collections import Counter
from math import log2

t = np.linspace(0, 1, 200, endpoint=False)
signal = np.sin(2 * np.pi * 3 * t) + 0.3 * np.sin(2 * np.pi * 11 * t)

def quantise(x, bits):
    levels = 2 ** bits
    lo, hi = x.min(), x.max()
    step = (hi - lo) / (levels - 1)
    return np.round((x - lo) / step) * step + lo         # snap each value to the nearest of `levels` steps

for bits in (8, 4, 2):
    q = quantise(signal, bits)
    err = float(np.sqrt(np.mean((signal - q) ** 2)))
    print(bits, round(err, 4), 16 // bits)
# 8 0.0029 2
# 4 0.046 4
# 2 0.2487 8
q4 = quantise(signal, 4)
# True

# False False

def symbol_entropy(values):
    c = Counter(values)
    return sum(n / len(values) * log2(len(values) / n) for n in c.values())

noisy = np.random.default_rng(0).normal(128, 20, 4000).round().astype(int)
for step in (1, 4, 16, 64):
    q = (noisy // step).tolist()
    worst = int(np.abs(noisy - (np.array(q) * step + step // 2)).max())
    print(step, round(symbol_entropy(q), 2), worst)
# 1 6.34 0
# 4 4.36 2
# 16 2.4 8
# 64 1.01 32

N = 8
basis = np.array([[np.sqrt((1 if k == 0 else 2) / N) * np.cos(np.pi * (2 * n + 1) * k / (2 * N))
                   for n in range(N)] for k in range(N)])

def dct(x):
    return basis @ x

def idct(c):
    return basis.T @ c

row = np.array([52, 55, 61, 66, 70, 61, 64, 73], dtype=float)
coeffs = dct(row)
# [177.5, -14.4, -5.7, -6.7, 7.1, -3.1, -0.7, 2.4]
# True

def keep_largest(c, k):
    out = np.zeros_like(c)
    idx = np.argsort(-np.abs(c))[:k]
    out[idx] = c[idx]
    return out

for k in (1, 3, 5, 8):
    back = idct(keep_largest(coeffs, k))
    print(k, back.round().astype(int).tolist(), round(float(np.sqrt(np.mean((back - row) ** 2))), 2))
# 1 [63, 63, 63, 63, 63, 63, 63, 63] 6.63
# 3 [58, 54, 56, 64, 67, 64, 66, 72] 3.41
# 5 [53, 54, 61, 68, 67, 62, 65, 73] 1.41
# 8 [52, 55, 61, 66, 70, 61, 64, 73] 0.0

steps = np.array([4, 4, 6, 8, 12, 16, 24, 32])
stored = np.round(coeffs / steps).astype(int)
# [44, -4, -1, -1, 1, 0, 0, 0]
# [53, 51, 59, 70, 69, 60, 63, 75]

frame1 = np.array([0, 0, 10, 80, 200, 80, 10, 0, 0, 0, 0, 0])
frame2 = np.roll(frame1, 3)
frame2[5] += 2

def best_shift(prev, cur):
    return min(range(-5, 6), key=lambda s: (int(np.abs(cur - np.roll(prev, s)).sum()), abs(s)))

s = best_shift(frame1, frame2)
residual = frame2 - np.roll(frame1, s)
# 3 [0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0]
# 718 2

width, height = 1920, 1080
full = 3 * width * height
sub = width * height + 2 * (width // 2) * (height // 2)
# 6220800 3110400 2.0

def requantise(x, step):
    return np.round(x / step) * step

x = np.array(noisy, dtype=float)
once = requantise(x, 10)
# True
again = requantise(requantise(once, 13), 10)
for name, y in (("once", once), ("after re-encoding", again)):
    print(name, round(float(np.sqrt(np.mean((y - x) ** 2))), 2))
# once 2.93
# after re-encoding 5.6
```

</details>

1. A 16-bit mono recording at 44,100 samples per second lasts 60 seconds. How many bytes raw, and at 4 bits per sample?
2. Quantise the values `[3, 14, 15, 92, 65]` with a step of 10 (round to the nearest multiple). What is the largest error, and what bound does it obey?
3. Which of the three recipe steps loses information, and why are the others kept?
4. Using `dct` above, transform a flat row of eight 50s. Predict the result first.
5. Why does PNG, which is lossless, still "predict" pixels from neighbours?
6. A product photo and a company's invoice scan archive: lossy or lossless for each, and why?

<details>
<summary>Solutions</summary>

1. ```python no-run
   samples = 44_100 * 60
   print(samples * 16 // 8, samples * 4 // 8)
   # 5292000 1323000
   ```
   About 5.3 MB against 1.3 MB, before any lossless stage.
2. ```python no-run
   v = np.array([3, 14, 15, 92, 65])
   q = np.round(v / 10) * 10
   print(q.astype(int).tolist(), int(np.abs(v - q).max()))
   # [0, 10, 20, 90, 60] 5
   ```
   The error is at most half the step (5). Note that numpy rounds exact halves to the even neighbour, so 15 goes to 20 and 65 goes to 60.
3. Only quantisation. The transform puts the data in a form where rounding hurts less, and entropy coding turns the many small values into few bits; both can be undone.
4. A flat row has no waves, so only the first coefficient is non-zero: 50 times the square root of 8.
   ```python no-run
   c = dct(np.full(8, 50.0))
   print(round(float(c[0]), 2), bool(np.allclose(c[1:], 0)))
   # 141.42 True
   ```
5. Prediction is reversible. It only changes the numbers into small differences that DEFLATE compresses better.
6. The product photo can be lossy: a smaller page loads faster and tiny differences are unnoticed (keep the master). Invoices are records: use lossless, since a changed digit would matter. Some aggressive scan compression has been known to substitute similar-looking characters, so check the settings.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Information and Entropy](01-entropy-and-information.md) · [Lossless Compression](02-lossless-compression.md) · [Lossy Compression](03-lossy-compression.md)
