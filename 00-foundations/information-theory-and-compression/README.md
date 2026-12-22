# Information Theory and Compression

How much information data really contains, and how to store it in fewer bits. Entropy gives the limit; compression algorithms are ways of getting close to it.

## Detailed lessons

- [Information and entropy](01-entropy-and-information.md): surprise in bits, entropy of real text, models, the pigeonhole limit
- [Lossless compression](02-lossless-compression.md): run-length, Huffman, LZ77, DEFLATE, delta and dictionary encoding
- [Lossy compression](03-lossy-compression.md): quantisation, the DCT, frame differences, chroma subsampling

The rest of this page is the concept overview and quick reference.

## 1. Information is surprise

Imagine a weather report from a desert. "Sunny today" tells you almost nothing. "It is snowing" tells you a great deal. The less likely a message, the more information it carries.

We measure it in **bits**: an event with probability `p` carries `log2(1/p)` bits. One bit is the answer to one fair yes/no question.

## 2. Entropy: the average surprise

**Entropy** is the average over all the symbols a source can produce: `H = sum of p * log2(1/p)`.

```python
from math import log2

def entropy(probs):
    return sum(p * log2(1 / p) for p in probs if p > 0)

for name, probs in (("fair coin", [0.5, 0.5]), ("90/10 coin", [0.9, 0.1]), ("fair die", [1 / 6] * 6)):
    print(name, round(entropy(probs), 3))
# fair coin 1.0
# 90/10 coin 0.469
# fair die 2.585
```

A fair coin needs a whole bit per flip. A lopsided coin needs less than half a bit on average, if you code many flips together. Entropy depends on the **model**: a model that uses context ("after q comes u") finds less surprise in the same text.

## 3. Compression: removing predictability

Analogy: packing clothes. Folding removes the air; it cannot remove the cloth. Compression removes redundancy, and entropy says how much real content remains.

```python
import random
import zlib

for name, data in (("repeated", b"hello " * 1000), ("random", random.Random(1).randbytes(6000))):
    packed = zlib.compress(data, 9)
    print(name, len(data), len(packed) < len(data), zlib.decompress(packed) == data)
# repeated 6000 True True
# random 6000 False True
```

The repeated text shrinks, the random bytes do not.

## 4. The limits

- No lossless code can average fewer bits per symbol than the entropy of the source.
- No lossless compressor shrinks every input: there are `2^n` strings of `n` bits but only `2^n - 1` shorter ones, so some would have to share an output (the **pigeonhole principle**).

## 5. Lossless methods

| Method | Uses | Weak when |
|--------|------|-----------|
| Run-length | long runs of one symbol | runs are short (can double the size) |
| Huffman | uneven symbol frequencies | probabilities are very lopsided; tiny inputs (table overhead) |
| LZ77 | repeated sequences | nothing repeats within the window |
| Delta | neighbouring values are close | values jump about |
| Dictionary | few distinct values | almost every value is new |

**DEFLATE** (zip, gzip, PNG) is LZ77 followed by Huffman coding. A tiny taste of the run-length idea:

```python
from itertools import groupby

print([(ch, len(list(g))) for ch, g in groupby("aaaabbbcca")])
# [('a', 4), ('b', 3), ('c', 2), ('a', 1)]
```

## 6. Lossy methods

Photos, sound and video carry detail nobody notices. Lossy codecs **transform** the data, **quantise** it (round coarsely: the only step that loses anything) and then **entropy code** what is left.

```python
samples = [12, 13, 15, 40, 41, 43]
step = 5
coarse = [round(s / step) for s in samples]
print(coarse, [c * step for c in coarse])
# [2, 3, 3, 8, 8, 9] [10, 15, 15, 40, 40, 45]
```

The originals cannot be recovered from the rounded values.

## 7. Where it appears in real systems

- **Web:** servers compress text responses with gzip or brotli.
- **Files and images:** ZIP and PNG use DEFLATE; JPEG and video codecs are lossy.
- **Databases:** column stores combine dictionary, run-length and delta encoding with a general compressor.
- **Security:** key and password strength are measured in bits of entropy; compressing secrets next to attacker-supplied text can leak them through the size.

## 8. A worked example and how to choose

Take 16 symbols: eight `A`, four `B`, two `C` and two `D`. A fixed-length code spends 2 bits on each. A prefix code that gives short words to common symbols does better:

| Symbol | Share | Surprise | Code |
|--------|-------|----------|------|
| A | 1/2 | 1 bit | `0` |
| B | 1/4 | 2 bits | `10` |
| C | 1/8 | 3 bits | `110` |
| D | 1/8 | 3 bits | `111` |

```python
text = "A" * 8 + "B" * 4 + "C" * 2 + "D" * 2
code = {"A": "0", "B": "10", "C": "110", "D": "111"}
print(len(text) * 2, len("".join(code[ch] for ch in text)))
# 32 28
```

28 bits instead of 32, or 1.75 bits per symbol, which equals the entropy of these shares.

Choosing a method in practice:

| Your data | Reasonable choice |
|-----------|-------------------|
| Text, logs, JSON | a general compressor (gzip, zstd, brotli) |
| Columns in a database | dictionary, run-length or delta encoding, then a general compressor |
| Photos | JPEG or another lossy image format; keep a lossless master |
| Screenshots, diagrams | PNG (lossless) |
| Already compressed or encrypted | store as it is |

Measure on your own data: ratio, compression time and decompression time all matter, and which matters most depends on how often the data is written and read.

One more habit is worth keeping: always test that decompressing gives back what you put in before relying on a compressor or a format you wrote yourself.

## 9. Common mistakes

1. Expecting encrypted, random or already compressed data to shrink.
2. Encrypting before compressing instead of after.
3. Treating entropy as fixed by the data alone, ignoring the model.
4. Using lossy formats for data that must be exact, or re-saving JPEGs repeatedly.
5. Decompressing untrusted input with no size limit.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is information, in bits? | `log2(1/p)` for an event of probability `p`: rarer means more surprising. |
| What is entropy? | The average surprise in bits per symbol of a source; no lossless compressor can beat it on average. |
| Why can random data not be compressed? | It already has maximum entropy; and by counting (pigeonhole) no compressor can shrink every input. |
| How does Huffman coding work? | Give frequent symbols short codes and rare symbols long ones, by repeatedly merging the two least frequent nodes. |
| What does LZ77 do? | Replaces a repeated sequence with a back-reference: go back `offset`, copy `length`. |
| What are DEFLATE, gzip and PNG built on? | LZ77 back-references followed by Huffman coding. |
| When do delta and dictionary encoding help? | Delta for values close to their neighbours; dictionary for a few values repeated often. |
| What are the steps of lossy compression? | Transform, quantise (the only lossy step), entropy code. |
| Compress or encrypt first? | Compress first; ciphertext looks random and will not shrink. |

Back to the [part overview](../README.md).
