# Lossless Compression: Run-Length, Huffman, LZ77 and Friends

**Prerequisites:** [Information and entropy](01-entropy-and-information.md), [Binary and data representation](../computer-basics/binary-and-data-representation.md). Python basics, including lists and dictionaries.

## 1. In plain words

**Lossless** compression gives back exactly the original bytes. It works by finding predictability and writing it down more briefly. There are only a few basic tricks:

| Trick | Predictability it uses | Everyday analogy |
|-------|------------------------|------------------|
| Run-length encoding | the same symbol repeated in a row | "five empty seats" |
| Huffman coding | some symbols far more common than others | short words for common things |
| LZ77 | a phrase seen earlier | "see paragraph 3" |
| Delta encoding | each value close to the previous one | "same as yesterday, plus 2" |
| Dictionary encoding | few distinct values, repeated often | a legend on a map |

Real compressors stack several of these.

## 2. Run-length encoding: the simplest idea

**Run-length encoding (RLE)** replaces a run of the same symbol by the symbol and a count: `aaaa` becomes `(a, 4)`.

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

RLE shines on long runs: 1000 identical characters become 5. It **backfires** when runs are short: `"abcdefgh"` doubles from 8 to 16, because every single character now carries a count too. Where it is used: simple bitmap formats, fax-style black and white images, and as one step inside columnar database formats where a column holds long runs of the same value.

## 3. Huffman coding: short codes for common symbols

Morse code gives the common letter E a single dot and the rare Q a long sequence. **Huffman coding** (1952) builds the best such code for given frequencies, one symbol at a time:

1. Count each symbol's frequency.
2. Repeatedly take the **two rarest** items and join them under a new node whose weight is their sum.
3. When one tree remains, the path from the root to a leaf (left = `0`, right = `1`) is that symbol's code.

Rare symbols end up deep in the tree (long codes); common symbols stay near the root (short codes). Because symbols only sit at leaves, no code is the prefix of another, so the bit stream decodes without separators.

```python
import heapq
from itertools import count
from math import ceil, log2
from collections import Counter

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
print(round(avg, 3), round(entropy([f / total_freq for f in freqs.values()]), 3), ceil(log2(len(freqs))))
# 2.24 2.22 3
```

The frequent `a` gets 1 bit, the rare `f` gets 4. The average is **2.24 bits per symbol**, against an entropy of about **2.22** (the floor) and **3** for a plain fixed-length code over six symbols. The general guarantee for an optimal symbol-by-symbol prefix code is `H <= average length < H + 1`. Huffman is optimal among such codes but can waste up to a bit per symbol when probabilities are not powers of 1/2 (a 99/1 coin still costs 1 bit per flip). Arithmetic coding and ANS-based coders (as used in zstd) avoid that loss and get closer to the entropy.

Now on real text, with a round-trip check:

```python
sample = ("the quick brown fox jumps over the lazy dog while the cat sleeps on the warm mat "
          "and the rain falls on the quiet town where people read the news and drink hot tea "
          "in the evening after the long day of work in the old streets near the river")
counts = Counter(sample)
h_text = entropy([n / len(sample) for n in counts.values()])
codes_t = huffman_codes(counts)
bits = huff_encode(sample, codes_t)
print(len(sample) * 8, len(sample) * ceil(log2(len(counts))), len(bits))
# 1904 1190 964
print(huff_decode(bits, codes_t) == sample)
# True
avg_t = len(bits) / len(sample)
print(round(avg_t, 3), round(h_text, 3), h_text <= avg_t < h_text + 1)
# 4.05 4.02 True
```

ASCII spends 1904 bits, a 5-bit fixed code (27 symbols need `ceil(log2 27) = 5`) spends 1190, Huffman spends 964, within 0.03 bits per character of the entropy. A real file format must also store the code table (or enough to rebuild it) so the decoder can work; on a small input that header can cancel the savings.

### Paying for the table: canonical codes

Formats such as DEFLATE do not store the codes themselves. They store only each symbol's code **length**; both sides then assign bit patterns by one fixed rule (shortest first, then alphabetical). That is a **canonical** Huffman code.

```python
def canonical(lengths):
    code, prev, out = 0, 0, {}
    for sym, n in sorted(lengths.items(), key=lambda kv: (kv[1], kv[0])):
        code <<= n - prev
        out[sym] = format(code, f"0{n}b")
        code, prev = code + 1, n
    return out

lengths = {s: len(c) for s, c in codes.items()}
print(canonical(lengths))
# {'a': '0', 'b': '100', 'c': '101', 'd': '110', 'e': '1110', 'f': '1111'}
```

Same lengths, so the same compressed size, and the table is just six small numbers.

## 4. LZ77: replace repeats with back-references

Huffman only uses how *often* each symbol occurs. It cannot see that `"abracadabra"` appears three times. **LZ77** (Lempel and Ziv, 1977) exploits repeated *sequences*: instead of writing a phrase again, write "go back `offset` bytes and copy `length` bytes".

The encoder keeps a **sliding window** of recent data and looks for the longest earlier match. The decoder copies one byte at a time, which also handles **overlapping** matches (copying bytes you have only just written), and that is how `"abab..."` shrinks to a single reference.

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
                out.append(out[-offset])                # one byte at a time (overlap-safe)
    return bytes(out)

msg = b"abracadabra abracadabra abracadabra"
toks = lz77_compress(msg)
print(toks)
# [97, 98, 114, 97, 99, 97, 100, (7, 4), 32, (12, 23)]
print(lz77_decompress(toks) == msg)
# True
print(len(msg), len(toks))
# 35 10
rep = b"ab" * 20
t2 = lz77_compress(rep)
print(t2, lz77_decompress(t2) == rep)
# [97, 98, (2, 38)] True
import random
rng = random.Random(7)
blob = rng.randbytes(300) + b"hello hello hello hello" + rng.randbytes(50)
print(lz77_decompress(lz77_compress(blob)) == blob)
# True
```

Read the tokens: the first seven are literals (`a b r a c a d`); `(7, 4)` means "go back 7, copy 4", which produces `abra`; then a space literal; then `(12, 23)` copies 23 bytes from 12 back, which covers the other two repeats at once. So 35 bytes became 10 tokens (a token is not one byte: a real format spends bits on each). The 40-byte `abab...` string is a literal `a`, a literal `b` and one back-reference `(2, 38)` that overlaps itself. The brute-force search here is slow; real implementations use hash tables to find candidate matches quickly.

### The window matters

A repeat that is further back than the window cannot be referenced.

```python
block = random.Random(3).randbytes(100)
data = block + bytes(200) + block
for window in (64, 255, 400):
    t = lz77_compress(data, window=window)
    print(window, len(t), lz77_decompress(t) == data)
# 64 202 True
# 255 202 True
# 400 103 True
```

Only the 400-byte window reaches back the 300 bytes to the first copy of the random block. Bigger windows find more repeats but cost memory and search time.

**DEFLATE**, the algorithm inside **zip, gzip and PNG** (and the `zlib` module), is essentially **LZ77 followed by Huffman coding**: LZ77 turns the data into literals and (length, distance) pairs, then Huffman codes compress those symbols, since some literals and some lengths are far more common than others. Its window is 32 KiB. PNG first applies simple prediction filters per row so that smooth image areas become runs of small numbers, which DEFLATE then squeezes. The lesson: real compressors **stack** a model (find repeats) on top of an entropy coder (spend fewer bits on likely symbols).

## 5. Delta and dictionary encoding: structure in tables and logs

Databases and log systems rely on two simple structural tricks, usually combined with a general compressor.

**Delta encoding** stores the *difference* from the previous value. Timestamps that grow by about 5 each step become small repeating numbers. **Dictionary encoding** replaces each repeated value (a log level, a country, a hostname) by a small integer and stores the list of distinct values once.

```python
import zlib

timestamps = [1700000000 + 5 * i + (i % 3 == 0) for i in range(1000)]
deltas = [timestamps[0]] + [b - a for a, b in zip(timestamps, timestamps[1:])]
print(deltas[:8], sorted(set(deltas[1:])))
# [1700000001, 4, 5, 6, 4, 5, 6, 4] [4, 5, 6]
restored = [deltas[0]]
for d in deltas[1:]:
    restored.append(restored[-1] + d)
print(restored == timestamps)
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

The 1000 timestamps hold only three distinct deltas (4, 5 and 6), so the delta list is highly repetitive and zlib shrinks it more than the raw timestamps. Columnar file formats and databases (Parquet-style formats are an example) use dictionary, run-length and delta encodings per column and then a general compressor on top. Storing a column's values together makes this work: a column of one type with many repeats is far more compressible than the same data mixed row by row.

## 6. What changes in real systems

- **Choose by trade-off, not by a single number.** gzip (DEFLATE) is supported nearly everywhere, with moderate ratio and speed. zstd typically offers a better ratio-to-speed trade-off across many levels and fast decompression, and suits logs, backups and data pipelines. brotli often reaches high ratios on HTML, CSS and JavaScript, so it is common for static web assets compressed once and downloaded many times. Measure on your own data.
- **Compression moves cost between resources.** It spends CPU to save disk, memory and network. For hot data read constantly, fast decompression matters more than the best ratio.
- **Random access versus ratio.** One stream over a whole file gives the best ratio but you must decompress from the start. Block-based compression (as many databases use) keeps seeks cheap at some cost in ratio.
- **Compression and secrets can leak.** If an attacker can inject text next to a secret and observe the compressed size, a correct guess compresses better. The **CRIME** (TLS compression) and **BREACH** (HTTP response compression) attacks exploited this, which is why TLS-level compression is switched off and responses that mix secrets with attacker-controlled text need care.
- **Do not roll your own** for production. Decompressors parse untrusted input and have a long history of bugs (and decompression bombs: tiny inputs that expand enormously). Use well-reviewed libraries and limit the output size.

```python
bomb = zlib.compress(bytes(1_000_000), 9)
d = zlib.decompressobj()
first = d.decompress(bomb, 10_000)
print(len(bomb) < 2000, len(first), bool(d.unconsumed_tail))
# True 10000 True
```

A megabyte of zeros arrives in under 2000 bytes. `max_length` (here 10,000) stops the output early; the unread input stays in `unconsumed_tail`.

## 7. Common mistakes

1. **Using RLE on data with short runs**, which can double the size.
2. **Forgetting the decoder's needs.** A Huffman code is useless without its table; a delta stream needs its first value.
3. **Compressing images or video that are already compressed**, or zipping JPEGs and expecting big savings.
4. **Expecting more than a small gain from stacking compressors.** After a good one, the output is close to random.
5. **Copying a back-reference as one slice.** Overlapping matches need byte-by-byte copying.
6. **Decompressing untrusted input without a size limit.**

## 8. Two real-world examples

**Example 1: Shrinking a month of application logs.** A team stores logs as text lines with a timestamp, a level, a service name and a message. The level and service names repeat on millions of lines, the timestamps are nearly consecutive, and many messages are one template with different numbers. Splitting the logs into columns, dictionary-encoding levels and services, delta-encoding timestamps and then applying a general compressor typically cuts storage by a large factor (the exact factor depends on the data). Recent days stay in a fast format for debugging; older days are compressed harder.

**Example 2: Serving a website quickly.** HTML, CSS and JavaScript are text with much repeated structure, so compressing them reduces download time, especially on slow mobile connections. The server compresses static files once ahead of time at a high level (slow, paid once) and uses a faster level for pages generated per request (paid every time). It does not bother with JPEG or video. For responses that hold a secret token beside user-supplied text, the team reviews whether response size could leak it, the situation BREACH-style attacks exploit.

## 9. Practice

1. Build the Huffman code by hand for frequencies `x=5, y=9, z=12, w=13, v=16, u=45`, then check with the code. What is the average code length per symbol?
2. Run-length encode `"112233"`. What breaks if you write the result as one string with the count right after each symbol? List three RLE edge cases.
3. What does the Huffman code for a one-symbol alphabet look like, and why is that a little odd given its entropy?
4. Decompress by hand the LZ77 tokens `[65, 66, (2, 5)]` (65 is `A`, 66 is `B`), then check.
5. Delta-encode `[100, 103, 106, 110, 110]`. Which part cannot be dropped?
6. Design question: you must store 50 GB of web server access logs per day for 90 days and still answer "all requests from one user in the last week" within seconds. What would you do?

<details>
<summary>Solutions</summary>

1. By hand: merge the two rarest, `x+y = 14`; then `z+w = 25`; then `14 + v(16) = 30`; then `25 + 30 = 55`; finally `u(45) + 55 = 100`. So `u` is 1 bit, `v`, `w` and `z` are 3 bits, and `x` and `y` are 4 bits. Average: `(45*1 + 16*3 + 13*3 + 12*3 + 9*4 + 5*4) / 100 = 2.24`.
   ```python
   f2 = {"x": 5, "y": 9, "z": 12, "w": 13, "v": 16, "u": 45}
   c2 = huffman_codes(f2)
   print({k: c2[k] for k in sorted(c2, key=lambda s: -f2[s])})
   # {'u': '0', 'v': '111', 'w': '101', 'z': '100', 'y': '1101', 'x': '1100'}
   print(sum(f2[s] * len(c2[s]) for s in f2) / sum(f2.values()))
   # 2.24
   ```
   The exact bit patterns depend on which child goes left, but the code lengths and the average stay the same.
2. ```python
   print(rle_encode("112233"), rle_decode(rle_encode("112233")) == "112233")
   # [('1', 2), ('2', 2), ('3', 2)] True
   ```
   Flattened into one string you get `"122232"`. That is ambiguous when the data contains digits: you cannot tell whether `"1222"` means `1` repeated 222 times or something else. Pairs, an escape or a length-prefixed format avoid it. Edge cases: the empty string (`[]`), a run longer than the count field can hold (a one-byte count caps at 255, so longer runs are split), and data with no runs, where RLE doubles the size.
3. ```python
   print(huffman_codes({"only": 10}))
   # {'only': '0'}
   ```
   Entropy is 0 (nothing is ever surprising), but a symbol-by-symbol prefix code cannot use fewer than 1 bit per symbol. Run-length or arithmetic coding would represent such a stream in almost no space.
4. After `AB`, go back 2 and copy 5, one byte at a time: `A`, `B`, `A`, `B`, `A`.
   ```python
   print(lz77_decompress([65, 66, (2, 5)]))
   # b'ABABABA'
   ```
5. ```python
   v = [100, 103, 106, 110, 110]
   print([v[0]] + [b - a for a, b in zip(v, v[1:])])
   # [100, 3, 3, 4, 0]
   ```
   The first value: without it the differences have no starting point.
6. A reasonable design: a column-oriented format, partitioned by day (and perhaps by a hash of user ID), dictionary encoding for method, status and path, delta encoding for timestamps and a general compressor such as zstd on top. Day partitions let "last week" skip older data, and sorting or indexing by user ID lets a query read only matching blocks. Compress recent days lightly and recompress older days harder. Measure ratio and query latency on a real day of data before fixing settings.

</details>

## 10. Check yourself

1. When does RLE make data bigger?
2. Why can a Huffman bit stream be decoded without separators?
3. What does a canonical Huffman code let a file format avoid storing?
4. How does LZ77 differ from Huffman coding in what it exploits?
5. How do zip, gzip and PNG combine the two?
6. Why must an LZ77 decoder copy byte by byte?
7. When do delta and dictionary encoding help?

<details>
<summary>Answers</summary>

1. When runs are short, especially with no repeats: every symbol then carries a count.
2. It is a prefix code: no codeword is the start of another, so the first match is the only one.
3. The bit patterns. Code lengths are enough, because both sides assign the patterns by the same rule.
4. Huffman exploits uneven symbol frequencies; LZ77 exploits repeated sequences.
5. DEFLATE runs LZ77 first and then Huffman-codes the literals, lengths and distances.
6. A match may overlap the output being written, so later bytes of the copy depend on earlier ones.
7. Delta: values close to their neighbours, such as timestamps. Dictionary: few distinct values repeated many times.

</details>

[Back to Foundations](../README.md)
