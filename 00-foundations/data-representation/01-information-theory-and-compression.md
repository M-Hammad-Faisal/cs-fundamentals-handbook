# Information, Entropy and Compression: How Much Does Data Really Contain?

**Prerequisites:** [Binary and data representation](../computer-basics/binary-and-data-representation.md) (bits and bytes), [Exponents and logarithms](../math-for-cs/exponents-and-logarithms.md) (`log2`), [Probability, distributions and Bayes](../math-for-cs/probability-distributions-and-bayes.md) (probabilities and expected values). Python basics are enough for the code.

## 1. In plain words

Think of a game of twenty questions. You pick one of eight equally likely animals and I must find it using only yes/no questions. Three questions always suffice (halve the candidates each time). So the answer carries **3 bits** of information. If I already know the animal is almost certainly a cat, I will guess "cat?" first and usually need one question, so the answer carries very little information.

That is the whole idea of **information theory**, founded by Claude Shannon in 1948:

- Information is **surprise**. A likely event tells you little; an unlikely one tells you a lot.
- The **bit** is the unit: one fair yes/no answer.
- **Entropy** is the *average* surprise of a source, which equals the average number of yes/no questions you need per symbol if you ask cleverly.
- **Compression** removes predictability. Data that is predictable (repeated, skewed, structured) has low entropy and shrinks; data that is unpredictable (random, already compressed, encrypted) has high entropy and does not.

Everyday analogy: a packing service. Clothes fold flat, so a wardrobe shrinks into a small box. A box of already tightly folded clothes does not shrink further, and a solid steel block has no air to remove. Compression is folding away the "air" (redundancy); entropy tells you how much real "stuff" is left.

| Term | Plain meaning |
|------|---------------|
| **Information** of an event with probability `p` | `log2(1/p)` bits of surprise |
| **Entropy** `H` | average information per symbol: `H = sum of p * log2(1/p)` |
| **Lossless** compression | the exact original comes back |
| **Lossy** compression | a close-enough copy comes back; some detail is gone for good |
| **Prefix code** | no codeword is the start of another, so a bit stream decodes unambiguously |

## 2. Bits as surprise, and entropy in code

An event with probability `p` has information `log2(1/p)` bits: probability 1/2 is 1 bit, 1/8 is 3 bits, 1/1024 is 10 bits. Entropy is the probability-weighted average of that.

```python
from math import log2, ceil
from collections import Counter

def entropy(probs):
    return sum(p * log2(1 / p) for p in probs if p > 0)

print(entropy([0.5, 0.5]))                  # fair coin
# 1.0
print(round(entropy([0.9, 0.1]), 4))        # biased coin
# 0.469
print(round(entropy([0.99, 0.01]), 4))      # very biased coin
# 0.0808
print(entropy([1.0]))                       # a certain outcome
# 0.0
print(entropy([1 / 8] * 8))                 # eight equal outcomes
# 3.0
print(entropy([1 / 256] * 256))             # uniform random bytes
# 8.0
print(round(entropy([0.5, 0.25, 0.125, 0.125]), 4))
# 1.75
```

Reading the results:

- A **fair coin** is the hardest to predict for two outcomes: exactly 1 bit per flip. You cannot store a stream of fair flips in fewer bits on average.
- A **90/10 coin** has only 0.469 bits per flip. You mostly see the common face, so a clever code needs fewer than half a bit per flip on average.
- A **certain outcome** has zero entropy: no question needed.
- **Uniform** over `n` outcomes has entropy `log2(n)`, the maximum for `n` outcomes. Uniform random bytes have 8 bits per byte: every bit is already doing real work.
- The last distribution (1/2, 1/4, 1/8, 1/8) gives 1.75 bits. Ask "is it A?" (half the time yes), then "is it B?", then "C or D?". Average questions: `1*0.5 + 2*0.25 + 3*0.125 + 3*0.125 = 1.75`. Entropy equals the average number of well-chosen yes/no questions.

## 3. Entropy of real data: letters and bytes

Real data is not uniform. In English some letters (and the space) are far more common than others. We can estimate the entropy of "one letter at a time" from a text sample by counting.

```python
sample = ("the quick brown fox jumps over the lazy dog while the cat sleeps on the warm mat "
          "and the rain falls on the quiet town where people read the news and drink hot tea "
          "in the evening after the long day of work in the old streets near the river")
letters = [c for c in sample if c.isalpha() or c == " "]
counts = Counter(letters)
total = sum(counts.values())
probs = {c: n / total for c, n in counts.items()}
h_text = entropy(probs.values())

print(len(letters), len(counts))                  # characters, distinct symbols
# 238 27
print(round(h_text, 3))                           # bits per character, letter frequencies only
# 4.02
print(round(log2(len(counts)), 3))                # if all 27 symbols were equally likely
# 4.755
print(counts.most_common(4))
# [(' ', 49), ('e', 30), ('t', 20), ('n', 15)]
```

With 27 symbols, equal likelihood would cost 4.755 bits per character; the real skew brings it to about 4.02. Plain ASCII spends 8. So even this crude model says text could shrink to roughly half of its ASCII size using letter frequencies alone.

Important: entropy is always **relative to a model** of the data. This number only uses single-letter frequencies. A model that knows "q is almost always followed by u" or that "the" is common sees less surprise, so its entropy is lower. Good text compressors (and language models) are exactly better and better models. With long contexts, English is often estimated at somewhere around one to two bits per letter, but that figure depends heavily on the model and the text, so treat it as a rough range.

## 4. The limits: you cannot beat entropy

**Shannon's source coding theorem** (informally): for data from a source with entropy `H` bits per symbol, no lossless code can use fewer than `H` bits per symbol on average, and good codes get close to `H`. Compression is not magic; it can only remove predictability, and entropy measures how much is left.

Two practical consequences:

1. **Random data is incompressible.** Uniform random bytes have 8 bits of entropy per byte. There is no pattern to exploit.
2. **Repetitive data compresses enormously.** Its entropy per symbol, under a model that notices the repetition, is tiny.

```python
import zlib, random

rng = random.Random(42)
random_bytes = rng.randbytes(10_000)
repetitive = b"abcabcabc" * 1111 + b"a"
print(len(random_bytes), len(repetitive))
# 10000 10000
z_rand = zlib.compress(random_bytes, 9)
z_rep = zlib.compress(repetitive, 9)
print(len(z_rand) >= len(random_bytes))           # random data does not shrink (it grows a little)
# True
print(len(z_rep) < len(repetitive) // 50)         # repetitive data shrinks by more than 50 times
# True
print(zlib.decompress(z_rep) == repetitive)       # lossless: exact bytes come back
# True
text_bytes = sample.encode()
print(len(zlib.compress(text_bytes, 9)) < len(text_bytes))
# True
print(round(h_text * len(letters) / 8))           # bytes needed at 4.02 bits/char (letter frequencies only)
# 120
```

I print comparisons rather than exact compressed sizes because the exact bytes can differ between zlib builds. The shape of the result never changes: random bytes come back slightly *bigger* (the format needs a header and a "stored" marker), repetitive bytes collapse. One honest footnote: output from a seeded generator is not truly random, since the seed and algorithm describe it in a few bytes. `zlib` cannot discover that, and genuine random data (coin flips, hardware noise, encrypted data) has no short description at all.

The 120 bytes is only the letter-frequency bound for this text. A real compressor can do better or worse because it also exploits repeated phrases such as "the", while paying overhead on a tiny input.

### The pigeonhole proof that no compressor shrinks everything

Suppose a lossless compressor made **every** input shorter. Count the inputs and the available shorter outputs for `n`-bit strings:

```python
n = 3
inputs = 2 ** n                                   # all bit strings of length n
shorter = sum(2 ** k for k in range(n))           # all strings of length 0, 1, ..., n-1
print(inputs, shorter)
# 8 7
print(2 ** n - 1 == shorter)                      # always one fewer: 1 + 2 + 4 + ... + 2^(n-1) = 2^n - 1
# True
```

There are `2^n` inputs but only `2^n - 1` strictly shorter outputs. By the **pigeonhole principle** (more pigeons than holes), two different inputs must share an output, and then no decompressor can tell them apart. So every lossless compressor must leave some inputs the same size or **bigger**. A compressor is a bet: it shrinks the inputs people actually have (text, logs, images with patterns) and pays for it on inputs they rarely have (random noise). This is also why "compress everything repeatedly down to nothing" is impossible, and why claims of a "universal compressor that beats all others" are always wrong.

## 5. Run-length encoding: the simplest idea

**Run-length encoding (RLE)** replaces a run of the same symbol by the symbol and a count: `aaaa` becomes `(a, 4)`. Analogy: a roll call that says "five empty seats" instead of listing five empty seats.

```python
from itertools import groupby

def rle_encode(s):
    return [(ch, len(list(g))) for ch, g in groupby(s)]

def rle_decode(pairs):
    return "".join(ch * n for ch, n in pairs)

def rle_size(pairs):
    return sum(1 + len(str(n)) for _, n in pairs)   # one character plus the digits of the count

print(rle_encode("aaaabbbcca"))
# [('a', 4), ('b', 3), ('c', 2), ('a', 1)]
print(rle_decode(rle_encode("aaaabbbcca")))
# aaaabbbcca
for s in ("a" * 1000, "abcdefgh", "aabbccdd"):
    pairs = rle_encode(s)
    print(len(s), rle_size(pairs), rle_decode(pairs) == s)
# 1000 5 True
# 8 16 True
# 8 8 True
```

RLE shines on data with long runs: 1000 identical characters become 5. It **backfires** when runs are short: `"abcdefgh"` doubles from 8 to 16, because every single character now carries a count too. Where it is used: simple bitmap formats, fax-style black and white images, and as one step inside columnar database formats where a column holds long runs of the same value.

## 6. Huffman coding: short codes for common symbols

Morse code gives the common letter E a single dot and the rare Q a long sequence. **Huffman coding** (1952) does this optimally, one symbol at a time:

1. Count each symbol's frequency.
2. Repeatedly take the **two rarest** items and join them under a new node whose weight is their sum.
3. When one tree remains, the path from the root to a leaf (left = `0`, right = `1`) is that symbol's code.

Rare symbols end up deep in the tree (long codes); common symbols stay near the root (short codes). Because symbols only sit at leaves, no code is the prefix of another, so the bit stream decodes without separators.

```python
import heapq
from itertools import count

def huffman_codes(freqs):
    tie = count()                                   # tie-breaker so the heap never compares the tree nodes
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
print(round(avg, 3), round(entropy([f / total_freq for f in freqs.values()]), 3), ceil(log2(len(freqs))))
# 2.24 2.22 3
```

The frequent `a` gets 1 bit, the rare `f` gets 4. The average is **2.24 bits per symbol**, against an entropy of **2.22** (the floor no code can beat) and **3** for a plain fixed-length code over six symbols. The general guarantee for symbol-by-symbol prefix codes is `H <= average length < H + 1`. Huffman is optimal among such codes but can waste up to a bit per symbol when probabilities are not powers of 1/2 (a 99/1 coin still costs 1 bit per flip). Arithmetic coding and ANS-based coders (as in zstd) avoid that loss and get closer to the entropy.

Now on the real text sample, with a round-trip check:

```python
codes_t = huffman_codes(counts)
bits = huff_encode(sample, codes_t)
print(len(sample) * 8, len(sample) * ceil(log2(len(counts))), len(bits))   # ASCII bits, fixed-length bits, Huffman bits
# 1904 1190 964
print(huff_decode(bits, codes_t) == sample)         # lossless round trip
# True
avg_t = len(bits) / len(sample)
print(round(avg_t, 3), round(h_text, 3), h_text <= avg_t < h_text + 1)
# 4.05 4.02 True
```

ASCII spends 1904 bits, a 5-bit fixed code (27 symbols need `ceil(log2 27) = 5`) spends 1190, Huffman spends 964, within 0.03 bits per character of the entropy. A real file format must also store the code table (or the frequencies) so the decoder can rebuild the tree; on a small input that header can cancel the savings.

## 7. LZ77: replace repeats with back-references

Huffman only uses how *often* each symbol occurs. It cannot see that `"abracadabra"` appears three times. **LZ77** (Lempel and Ziv, 1977) exploits repeated *sequences*: instead of writing a phrase again, write "go back `offset` bytes and copy `length` bytes". Analogy: "see paragraph 3" instead of retyping paragraph 3.

The encoder keeps a **sliding window** of recent data and looks for the longest earlier match. The decoder copies one byte at a time, which also handles **overlapping** matches (copying from bytes you have only just written), and that is how `"abab..."` shrinks to a single reference.

```python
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
                out.append(out[-offset])                # copy one byte at a time (overlap-safe)
    return bytes(out)

msg = b"abracadabra abracadabra abracadabra"
toks = lz77_compress(msg)
print(toks)
# [97, 98, 114, 97, 99, 97, 100, (7, 4), 32, (12, 23)]
print(lz77_decompress(toks) == msg)
# True
print(len(msg), len(toks))                             # 35 bytes became 10 tokens
# 35 10
rep = b"ab" * 20
t2 = lz77_compress(rep)
print(t2, lz77_decompress(t2) == rep)
# [97, 98, (2, 38)] True
rng2 = random.Random(7)
blob = rng2.randbytes(300) + b"hello hello hello hello" + rng2.randbytes(50)
print(lz77_decompress(lz77_compress(blob)) == blob)    # round trip on mixed random and repetitive data
# True
```

Read the tokens: the first seven are literals (`a b r a c a d`); `(7, 4)` means "go back 7, copy 4" which produces `abra`; then a space literal; then `(12, 23)` copies 23 bytes from 12 back, which covers the other two repeats at once. The 40-byte `abab...` string is a literal `a`, a literal `b` and one back-reference `(2, 38)` that overlaps itself. The brute-force search here is slow (quadratic); real implementations use hash tables to find candidate matches quickly.

**DEFLATE**, the algorithm inside **zip, gzip and PNG** (and the `zlib` module used above), is essentially **LZ77 followed by Huffman coding**: LZ77 turns the data into literals and (length, distance) pairs, then Huffman codes compress those symbols, since some literals and some lengths are far more common than others. PNG first applies simple prediction filters per row so that smooth image areas become runs of small numbers, which DEFLATE then squeezes. The lesson: real compressors **stack** a model (find repeats) on top of an entropy coder (spend fewer bits on likely symbols).

## 8. Lossy compression: throwing away what you will not miss

Lossless methods cannot go below entropy, and photos, audio and video have high entropy at full precision (sensor noise, tiny variations). **Lossy** compression changes the problem: it first throws away detail people barely notice, which lowers the entropy, and *then* uses lossless coding on what is left.

The standard recipe has three steps:

1. **Transform** the data into a form where importance is easy to separate. JPEG splits an image into 8 by 8 blocks and applies a discrete cosine transform (DCT), turning pixel values into "how much smooth gradient, how much fine detail". Audio coders such as MP3 use related frequency transforms.
2. **Quantise**: round the transformed values to a coarser grid, more coarsely for parts the eye or ear is least sensitive to. This is the only step that loses information. Many fine-detail values become zero.
3. **Entropy code** the result losslessly (Huffman or arithmetic coding, plus run-length tricks for the many zeros).

Video adds one more idea: most of a frame equals the previous frame, so codecs store **motion-compensated differences** (a block moved this way, plus a small correction) instead of every frame in full. Audio codecs also use a **psychoacoustic model** to drop sounds a louder neighbouring sound would mask.

A tiny numeric demonstration of the quantisation step. We "store" a signal with 8, 4 and 2 bits per sample and measure the root-mean-square error against the original:

```python
import numpy as np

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
    print(bits, round(err, 4), 16 // bits)               # bits per sample, error, shrink factor versus 16-bit samples
# 8 0.0029 2
# 4 0.046 4
# 2 0.2487 8
q4 = quantise(signal, 4)
print(len(np.unique(q4)) <= 16)                          # only 16 distinct values remain at 4 bits
# True
```

Each bit removed doubles the step size and roughly doubles the error; in return the file shrinks. A real codec picks the trade-off per part of the signal. The key point is that the process is **one way**: once rounded, the original values cannot be recovered. Never re-save a JPEG repeatedly or keep only lossy copies of originals you may need later.

## 9. Dictionary and delta encoding: structure in tables and logs

Databases and log systems rely on two simple structural tricks, usually combined with a general compressor.

**Delta encoding** stores the *difference* from the previous value. Timestamps that grow by about 5 each step become small repeating numbers, which compress far better than large, ever-changing ones. **Dictionary encoding** replaces each repeated value (a log level, a country, a hostname) by a small integer and stores the list of distinct values once.

```python
timestamps = [1700000000 + 5 * i + (i % 3 == 0) for i in range(1000)]
deltas = [timestamps[0]] + [b - a for a, b in zip(timestamps, timestamps[1:])]
print(deltas[:8], sorted(set(deltas[1:])))
# [1700000001, 4, 5, 6, 4, 5, 6, 4] [4, 5, 6]
restored = [deltas[0]]
for d in deltas[1:]:
    restored.append(restored[-1] + d)
print(restored == timestamps)                           # lossless round trip
# True

def as_bytes(nums):
    return b"".join(n.to_bytes(8, "big") for n in nums)

print(len(zlib.compress(as_bytes(deltas), 9)) < len(zlib.compress(as_bytes(timestamps), 9)))
# True

column = ["error", "info", "info", "warn", "info", "error", "info", "info"] * 3
dictionary = sorted(set(column))
index = {v: i for i, v in enumerate(dictionary)}
encoded = [index[v] for v in column]
print(dictionary, encoded[:8])
# ['error', 'info', 'warn'] [0, 1, 1, 2, 1, 0, 1, 1]
print([dictionary[i] for i in encoded] == column)
# True
```

The 1000 timestamps hold only three distinct deltas (4, 5 and 6), so the delta list is highly repetitive and zlib shrinks it more than it can shrink the raw timestamps, even though both were stored in 8 bytes per number. Columnar file formats and databases (Parquet-style formats are an example) use dictionary, run-length and delta encodings per column and then a general compressor on top. Storing a column's values together makes this work: a column of one type with many repeats is far more compressible than the same data mixed row by row.

## 10. What changes in real systems

- **Compress, then encrypt; never the reverse.** Good encryption output looks random, so it cannot be compressed (section 4). Compress first, then encrypt.
- **Compression and secrets can leak.** If an attacker can inject text next to a secret and observe the compressed size, a correct guess compresses better. Attacks named **CRIME** (TLS compression) and **BREACH** (HTTP response compression) exploited this, which is why TLS-level compression is switched off and responses that mix secrets with attacker-controlled text need care.
- **Do not roll your own** for production. Compressors parse untrusted input and have a long history of bugs (decompression bombs, memory errors, mismatched edge cases). Use the standard library or well-reviewed libraries; write your own only to learn, as here.
- **Choose by trade-off, not by a single number.** gzip (DEFLATE) is universal and supported everywhere, with moderate ratio and speed. zstd typically offers a better ratio-to-speed trade-off across many levels and fast decompression, and works well for logs, backups and data pipelines. brotli often reaches high ratios on text such as HTML, CSS and JavaScript, so it is common for static web assets that are compressed once and downloaded many times. Measure on your own data, as ratios and speeds depend heavily on the content.
- **Already compressed data does not compress again.** JPEG, MP3, MP4, ZIP and encrypted files are near their entropy. Trying again wastes CPU and often grows the file slightly.
- **Compression moves cost between resources.** It spends CPU to save disk, memory and network. For hot data read constantly, fast decompression matters more than the best ratio.
- **Random access versus ratio.** Compressing a whole file in one stream gives the best ratio but you must decompress from the start. Block-based compression (as many databases use) keeps seeks cheap at some cost in ratio.

## 11. Common mistakes

1. **Thinking compression always helps.** By the pigeonhole argument some inputs must grow, and tiny inputs often grow because of headers.
2. **Compressing after encrypting.** Ciphertext looks random, so it will not shrink.
3. **Compressing images or video that are already compressed**, or zipping JPEGs and expecting big savings.
4. **Treating entropy as a property of the data alone.** It depends on the model: letter frequencies alone give about 4 bits per letter, richer models give less.
5. **Using RLE on data with short runs**, which can double the size (section 5).
6. **Forgetting the decoder's needs.** A Huffman code is useless without its table; a delta stream needs its first value.
7. **Using lossy compression for data you must reproduce exactly**, such as source code, financial records or scientific measurements, or repeatedly re-encoding lossy files so errors accumulate.
8. **Expecting more than a small gain from stacking compressors.** After the first good one, the output is close to random.

## 12. Two real-world examples

**Example 1: Shrinking a month of application logs.** A team stores structured logs as lines of text with a timestamp, a log level, a service name and a message. Plain text is wasteful: the level and service names repeat on millions of lines, the timestamps are nearly consecutive, and many messages are the same template with different numbers. Splitting the logs into columns, dictionary-encoding the levels and services, delta-encoding the timestamps and then applying a general-purpose compressor typically cuts storage by a large factor compared with raw text (the exact factor depends on the data). The team keeps a short recent window in a fast format for debugging and compresses older days harder, since rarely read data can afford slower, tighter compression.

**Example 2: Serving a website quickly.** A web server sends HTML, CSS and JavaScript. These are text with a lot of repeated structure, so compressing them before sending reduces download time, especially on slow mobile connections. The server compresses static files once ahead of time at a high level (slow but small, paid once) and uses a faster, lighter level for pages generated per request (paid every time). The same server does not bother compressing JPEG or video files, which are already compressed. For responses that contain a secret token alongside user-supplied text, the team reviews whether compression could leak the secret through response size, the situation BREACH-style attacks exploit.

## 13. Practice

1. Compute the entropy of the distribution `[0.7, 0.2, 0.1]` in bits. Is it above or below `log2(3)`, and why?
2. Build the Huffman code by hand for frequencies `x=5, y=9, z=12, w=13, v=16, u=45`, then check with the code. What is the average code length per symbol?
3. Run-length encode `"112233"`. What breaks if you write the result as a single string such as `"122223..."` with the count right after each symbol? List three RLE edge cases.
4. Why does compressing a file that is already compressed (or encrypted) not help? Show it with `zlib`.
5. What does the Huffman code for a one-symbol alphabet look like, and why is that a little odd given its entropy?
6. Design question: you must store 50 GB of web server access logs per day for 90 days and still answer "all requests from one user in the last week" within seconds. What would you do?

<details>
<summary>Solutions</summary>

1. ```python
   print(round(entropy([0.7, 0.2, 0.1]), 3))
   # 1.157
   ```
   About 1.157 bits, below `log2(3) = 1.585`. Uniform is the maximum for three outcomes; any skew makes the outcome more predictable and lowers entropy.
2. By hand: merge the two rarest, `x+y = 14`; then `z+w = 25`; then `14 + v(16) = 30`; then `25 + 30 = 55`; finally `u(45) + 55 = 100`. So `u` is 1 bit, `v`, `w` and `z` are 3 bits, and `x` and `y` are 4 bits. Average: `(45*1 + 16*3 + 13*3 + 12*3 + 9*4 + 5*4) / 100 = 2.24`. Check:
   ```python
   f2 = {"x": 5, "y": 9, "z": 12, "w": 13, "v": 16, "u": 45}
   c2 = huffman_codes(f2)
   print({k: c2[k] for k in sorted(c2, key=lambda s: -f2[s])})
   # {'u': '0', 'v': '111', 'w': '101', 'z': '100', 'y': '1101', 'x': '1100'}
   print(sum(f2[s] * len(c2[s]) for s in f2) / sum(f2.values()))
   # 2.24
   ```
   The exact bit patterns can differ when two weights tie (left and right may swap), but the code lengths and the average stay the same.
3. ```python
   print(rle_encode("112233"), rle_decode(rle_encode("112233")) == "112233")
   # [('1', 2), ('2', 2), ('3', 2)] True
   ```
   If you flatten the result into one string with the count right after each symbol, you get `"122232"`. That is ambiguous when the data itself contains digits: you cannot tell whether `"1222"` means symbol `1` repeated 222 times or symbol `1` twice followed by something else. Using pairs (or an escape or length-prefixed format) avoids that. Other edge cases: the empty string (`[]`), a run longer than the count field can hold (a single-byte count caps runs at 255, so longer runs need splitting), and data with no runs at all, where RLE doubles the size.
4. ```python
   again = zlib.compress(z_rep, 9)
   print(len(again) >= len(z_rep))
   # True
   ```
   The first pass removed the predictability. What remains looks random, and random data cannot shrink (it needs at least its entropy in bits). The output tends to grow slightly because of headers. Encrypted data is the same: its whole purpose is to look random.
5. ```python
   print(huffman_codes({"only": 10}))
   # {'only': '0'}
   ```
   Entropy is 0 (nothing is ever surprising), but a symbol-by-symbol prefix code cannot use fewer than 1 bit per symbol, so Huffman assigns `0`. This is the extreme case of Huffman's "up to one bit per symbol" overhead; run-length or arithmetic coding would represent a stream of one repeated symbol in almost no space.
6. A reasonable design: write logs in a column-oriented format, partitioned by day (and perhaps by hash of user ID), with dictionary encoding for repeated fields (method, status code, path), delta encoding for timestamps and a general compressor such as zstd on top. Partitioning by day lets you ignore older data for "last week" queries, and an index or sort order on user ID lets you read only the matching blocks. Keep the last few days in a lower compression level for fast reads and recompress older days harder. Measure the ratio and query latency on a real day of data before committing to settings. Raw access logs are highly repetitive, so large savings are normal, but the amount depends on your traffic.

</details>

## 14. Check yourself

1. How many bits of information does an event with probability 1/16 carry?
2. What does entropy measure, in terms of yes/no questions?
3. Why is the entropy of a fair coin higher than that of a biased coin?
4. State the pigeonhole argument for why no lossless compressor can shrink every input.
5. Why does zlib fail to shrink random bytes but shrink repeated text so well?
6. How does LZ77 differ from Huffman coding in what it exploits, and how do zip, gzip and PNG combine them?
7. What are the three typical steps of lossy compression, and which one actually loses information?
8. Why should you compress before encrypting, and what do CRIME and BREACH show?

<details>
<summary>Answers</summary>

1. `log2(16) = 4` bits.
2. The average number of well-chosen yes/no questions needed to identify one symbol from the source. Equivalently, the minimum average number of bits per symbol for any lossless code.
3. A fair coin is the least predictable two-outcome source (1 bit per flip). A biased coin is easier to guess, so each flip carries less surprise on average, for example 0.469 bits at 90/10.
4. There are `2^n` bit strings of length `n` but only `2^n - 1` strictly shorter strings. Two inputs would have to share an output, so decoding could not be unique; therefore some inputs cannot get shorter.
5. Random bytes have maximum entropy (8 bits per byte) and no repeats, so there is nothing to remove, and the format adds a little overhead. Repeated text contains many repeated sequences that LZ77 replaces with short references, and the leftover symbols are skewed, so Huffman coding helps further.
6. Huffman exploits uneven symbol frequencies (common symbols get short codes); LZ77 exploits repeated sequences (replace a repeat with a back-reference). DEFLATE, used by zip, gzip and PNG, runs LZ77 first and then Huffman-codes the literals and references.
7. Transform (for example DCT), quantise (round coarsely), then entropy code. Only quantisation loses information; the other two steps can be undone exactly.
8. Encrypted output looks random, so compressing it afterwards gives no gain; compressing first removes the redundancy. CRIME and BREACH showed that compressing secrets together with attacker-controlled text can leak the secret through the compressed size, so compression and secrets must be handled carefully.

</details>

[Back to Foundations](../README.md)
