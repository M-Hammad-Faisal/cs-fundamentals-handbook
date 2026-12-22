# Information and Entropy: How Much Does Data Really Contain?

**Prerequisites:** [Binary and data representation](../computer-basics/binary-and-data-representation.md) (bits and bytes), [Exponents and logarithms](../math-for-cs/exponents-and-logarithms.md) (`log2`), [Probability, distributions and Bayes](../math-for-cs/probability-distributions-and-bayes.md) (probabilities and expected values). Python basics are enough for the code.

## 1. In plain words

Think of a game of twenty questions. You pick one of eight equally likely animals and I must find it using only yes/no questions. Three questions always suffice (halve the candidates each time). So the answer carries **3 bits** of information. If I already know the animal is almost certainly a cat, I will guess "cat?" first and usually need one question, so the answer carries very little information.

That is the whole idea of **information theory**, founded by Claude Shannon in 1948:

- Information is **surprise**. A likely event tells you little; an unlikely one tells you a lot.
- The **bit** is the unit: one fair yes/no answer.
- **Entropy** is the *average* surprise of a source. It is the floor on the average number of yes/no questions you need per symbol if you ask cleverly.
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

An event with probability `p` has information `log2(1/p)` bits: probability 1/2 is 1 bit, 1/8 is 3 bits, 1/1024 is 10 bits. Why a logarithm? Because surprise from independent events should **add**. Two fair coin flips have probability 1/4 and carry 1 + 1 = 2 bits.

```python
from math import log2

for p in (1 / 2, 1 / 8, 1 / 1024):
    print(p, log2(1 / p))
# 0.5 1.0
# 0.125 3.0
# 0.0009765625 10.0
print(log2(1 / (1 / 2 * 1 / 8)))
# 4.0
```

Entropy is the probability-weighted average of that surprise.

```python
def entropy(probs):
    return sum(p * log2(1 / p) for p in probs if p > 0)

print(entropy([0.5, 0.5]))
# 1.0
print(round(entropy([0.9, 0.1]), 4))
# 0.469
print(round(entropy([0.99, 0.01]), 4))
# 0.0808
print(entropy([1.0]))
# 0.0
print(entropy([1 / 8] * 8))
# 3.0
print(entropy([1 / 256] * 256))
# 8.0
print(round(entropy([0.5, 0.25, 0.125, 0.125]), 4))
# 1.75
```

Reading the results, in order:

- A **fair coin** is the hardest two-outcome source to predict: exactly 1 bit per flip. You cannot store a stream of fair flips in fewer bits on average.
- A **90/10 coin** has only 0.469 bits per flip. You mostly see the common face, so a clever code needs fewer than half a bit per flip on average.
- A **99/1 coin** is almost certain: about 0.08 bits.
- A **certain outcome** has zero entropy: no question needed.
- **Uniform** over `n` outcomes has entropy `log2(n)`, the maximum for `n` outcomes. Uniform random bytes have 8 bits per byte: every bit is already doing real work.
- The last distribution (1/2, 1/4, 1/8, 1/8) gives 1.75 bits. Ask "is it A?" (half the time yes), then "is it B?", then "is it C?". Average questions: `1*0.5 + 2*0.25 + 3*0.125 + 3*0.125 = 1.75`. Here the probabilities are powers of 1/2, so the best question strategy hits the entropy exactly. Otherwise it can only come close.

### The two-outcome curve

The entropy of a coin that lands heads with probability `p` rises from 0 to 1 and falls back again, symmetrically.

```python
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
```

A small step away from certainty costs a lot: at `p = 0.1` you are already near half a bit.

## 3. Entropy of real data: letters and bytes

Real data is not uniform. In English some letters (and the space) are far more common than others. We can estimate the entropy of "one letter at a time" from a text sample by counting.

```python
from collections import Counter

sample = ("the quick brown fox jumps over the lazy dog while the cat sleeps on the warm mat "
          "and the rain falls on the quiet town where people read the news and drink hot tea "
          "in the evening after the long day of work in the old streets near the river")
letters = [c for c in sample if c.isalpha() or c == " "]
counts = Counter(letters)
total = sum(counts.values())
probs = {c: n / total for c, n in counts.items()}
h_text = entropy(probs.values())

print(len(letters), len(counts))
# 238 27
print(round(h_text, 3))
# 4.02
print(round(log2(len(counts)), 3))
# 4.755
print(counts.most_common(4))
# [(' ', 49), ('e', 30), ('t', 20), ('n', 15)]
```

With 27 symbols, equal likelihood would cost 4.755 bits per character; the real skew brings it to about 4.02. Plain ASCII spends 8. So even this crude model says text could shrink to roughly half of its ASCII size using letter frequencies alone.

## 4. Entropy depends on the model

Entropy is always **relative to a model** of the data. The number above only uses single-letter frequencies. A model that knows "q is almost always followed by u" or that "the" is common sees less surprise. We can measure this: group the characters by the character **before** them and compute the entropy inside each group. This is the *conditional entropy*.

```python
def conditional_entropy(text):
    following = {}
    for a, b in zip(text, text[1:]):
        following.setdefault(a, Counter())[b] += 1
    pairs = len(text) - 1
    return sum(sum(c.values()) / pairs * entropy([n / sum(c.values()) for n in c.values()])
               for c in following.values())

print(round(h_text, 2), round(conditional_entropy(sample), 2))
# 4.02 2.34
```

Knowing the previous letter cuts the surprise by more than half on this sample. Be careful: 238 characters is far too few to estimate pair statistics, so the second figure is optimistic (many letters were only ever seen followed by one thing). The direction is real, the exact value is not. Good text compressors (and language models) are better and better models. With long contexts, English is often estimated at somewhere around one to two bits per letter, but that figure depends heavily on the model and the text, so treat it as a rough range.

A sharper example: the string `abababab...` has two equally common symbols, so a one-symbol model says 1 bit each. A model that looks one symbol back sees no surprise at all.

```python
ab = "ab" * 500
print(entropy([0.5, 0.5]), conditional_entropy(ab))
# 1.0 0.0
```

## 5. The limits: you cannot beat entropy

**Shannon's source coding theorem** (informally): for data from a source with entropy `H` bits per symbol, no lossless code can use fewer than `H` bits per symbol on average, and good codes get close to `H`. Compression is not magic; it can only remove predictability, and entropy measures how much is left.

Two practical consequences:

1. **Random data is incompressible.** Uniform random bytes have 8 bits of entropy per byte. There is no pattern to exploit.
2. **Repetitive data compresses enormously.** Its entropy per symbol, under a model that notices the repetition, is tiny.

```python
import random
import zlib

rng = random.Random(42)
random_bytes = rng.randbytes(10_000)
repetitive = b"abcabcabc" * 1111 + b"a"
print(len(random_bytes), len(repetitive))
# 10000 10000
z_rand = zlib.compress(random_bytes, 9)
z_rep = zlib.compress(repetitive, 9)
print(len(z_rand) >= len(random_bytes))
# True
print(len(z_rep) < len(repetitive) // 50)
# True
print(zlib.decompress(z_rep) == repetitive)
# True
text_bytes = sample.encode()
print(len(zlib.compress(text_bytes, 9)) < len(text_bytes))
# True
print(round(h_text * len(letters) / 8))
# 120
```

The code prints comparisons rather than exact compressed sizes because the exact bytes can differ between zlib builds. The shape of the result does not change: random bytes come back slightly *bigger* (the format needs a header and block markers), repetitive bytes collapse (more than 50 times smaller). One honest footnote: output from a seeded generator is not truly random, since the seed and algorithm describe it in a few bytes. `zlib` cannot discover that, and genuine random data (coin flips, hardware noise) has no short description at all.

The last number, 120 bytes, is only the letter-frequency bound for this text. A real compressor can do better or worse because it also exploits repeated phrases such as "the", while paying overhead on a tiny input.

## 6. The pigeonhole proof that no compressor shrinks everything

Suppose a lossless compressor made **every** input shorter. Count the inputs and the available shorter outputs for `n`-bit strings:

```python
n = 3
inputs = 2 ** n
shorter = sum(2 ** k for k in range(n))
print(inputs, shorter)
# 8 7
print(2 ** n - 1 == shorter)
# True
```

There are `2^n` inputs but only `2^n - 1` strictly shorter outputs (`1 + 2 + 4 + ... + 2^(n-1)`, counting the empty string). By the **pigeonhole principle** (more pigeons than holes), two different inputs must share an output, and then no decompressor can tell them apart. So a lossless compressor that shrinks some input must leave some other input **bigger**. A compressor is a bet: it shrinks the inputs people actually have (text, logs, images with patterns) and pays for it on inputs they rarely have (random noise). This is also why "compress everything repeatedly down to nothing" is impossible, and why claims of a universal compressor that shrinks anything are always wrong.

The same counting shows that even modest savings are rare. At most this fraction of all inputs can shrink by at least `k` bits:

```python
for k in (1, 8, 16):
    print(k, sum(2 ** j for j in range(100 - k + 1)) / 2 ** 100)
# 1 1.0
# 8 0.0078125
# 16 3.0517578125e-05
```

Fewer than 1 in 128 strings of 100 bits can lose even a whole byte (8 bits), whatever the algorithm.

## 7. What changes in real systems

- **Compress, then encrypt; never the reverse.** Good encryption output looks random, so it cannot be compressed. Compress first, then encrypt.
- **Already compressed data does not compress again.** JPEG, MP3, MP4, ZIP and encrypted files are near their entropy. Trying again wastes CPU and often grows the file slightly.
- **A byte-frequency entropy check is a cheap guess.** Some systems sample a block and skip compression when it already looks close to 8 bits per byte. It is only a hint: it cannot see repeated sequences.
- **Passwords and keys use the same word.** A 128-bit random key has 128 bits of entropy. A memorable password of the same length has far less, because people's choices are predictable.

```python
def byte_entropy(data):
    c = Counter(data)
    return entropy([v / len(data) for v in c.values()])

print(round(byte_entropy(random_bytes), 2), round(byte_entropy(repetitive), 2))
# 7.98 1.58
print(round(byte_entropy(bytes(range(256)) * 40), 2), len(zlib.compress(bytes(range(256)) * 40, 9)) < 1000)
# 8.0 True
```

The second line is the trap: the bytes 0 to 255 repeated look maximally random to a frequency count (8.0 bits), yet compress extremely well because the *sequence* repeats.

## 8. Common mistakes

1. **Thinking compression always helps.** By the pigeonhole argument some inputs must grow, and tiny inputs often grow because of headers.
2. **Treating entropy as a property of the data alone.** It depends on the model: letter frequencies alone give about 4 bits per letter, richer models give less.
3. **Compressing after encrypting.** Ciphertext looks random, so it will not shrink.
4. **Trusting an entropy estimate from a tiny sample.** With few observations, contexts look more predictable than they are.
5. **Mixing up bits and bytes** when turning bits per symbol into a file size.

## 9. Two real-world examples

**Example 1: The backup that would not shrink.** A team adds compression to a nightly backup and sees almost no saving for one folder. It holds photos and video, which are already compressed, and an encrypted archive. They stop compressing those file types and spend the CPU on the database dumps, which are repetitive text and shrink a lot.

**Example 2: A guessable reset code.** A service builds "random" reset codes from the current date plus two random digits. The code looks long, but an attacker who knows the date only faces 100 possibilities, under 7 bits of entropy. Length is not entropy; unpredictability is. The fix is to draw the whole code from a cryptographic random source (Python's `secrets` module).

## 10. Practice

1. Compute the entropy of the distribution `[0.7, 0.2, 0.1]` in bits. Is it above or below `log2(3)`, and why?
2. How many bits of surprise are in rolling a 6 on a fair die? In rolling two sixes with two dice?
3. Why does compressing a file that is already compressed not help? Show it with `zlib`.
4. A source emits `A` with probability 0.5, `B` with 0.25 and `C` with 0.25. Give a yes/no question strategy that averages exactly the entropy.
5. A password is 8 characters, each chosen uniformly at random from the 26 lowercase letters. How many bits of entropy? How does it compare with 8 characters chosen from 62 letters and digits?
6. How many distinct files of exactly 2 bytes exist, and how many files are shorter than 2 bytes? What does this say about compressing all 2-byte files?

<details>
<summary>Solutions</summary>

1. ```python
   print(round(entropy([0.7, 0.2, 0.1]), 3), round(log2(3), 3))
   # 1.157 1.585
   ```
   Below. Uniform is the maximum for three outcomes; any skew makes the outcome more predictable and lowers entropy.
2. ```python
   print(round(log2(6), 3), round(log2(36), 3))
   # 2.585 5.17
   ```
   The dice are independent, so their surprises add.
3. ```python
   again = zlib.compress(z_rep, 9)
   print(len(z_rand) >= len(random_bytes), len(zlib.compress(z_rand, 9)) >= len(z_rand))
   # True True
   ```
   The first pass removed the predictability. What remains looks close to random, and random data cannot shrink. In the block above the second pass over compressed *random* data grows again. A very repetitive input can leave some pattern in its compressed form (compare `len(again)` with `len(z_rep)` yourself), but that is an exception you should not count on.
4. Ask "is it A?". If not, ask "is it B?". Average questions: `0.5*1 + 0.25*2 + 0.25*2 = 1.5`, which equals the entropy.
   ```python
   print(entropy([0.5, 0.25, 0.25]))
   # 1.5
   ```
5. ```python
   print(round(8 * log2(26), 1), round(8 * log2(62), 1))
   # 37.6 47.6
   ```
   About 37.6 bits against 47.6. Each extra bit doubles the guessing work, so 10 bits is roughly a thousand times harder.
6. ```python
   print(256 ** 2, sum(256 ** k for k in range(2)))
   # 65536 257
   ```
   65,536 files of 2 bytes, but only 257 shorter ones (the empty file and 256 one-byte files). At most 257 of them could be made shorter.

</details>

## 11. Check yourself

1. How many bits of information does an event with probability 1/16 carry?
2. What does entropy measure, in terms of yes/no questions?
3. Why is the entropy of a fair coin higher than that of a biased coin?
4. State the pigeonhole argument for why no lossless compressor can shrink every input.
5. Why does zlib fail to shrink random bytes but shrink repeated text so well?
6. Why can two models give different entropy for the same text?
7. Why should you compress before encrypting?

<details>
<summary>Answers</summary>

1. `log2(16) = 4` bits.
2. The average number of well-chosen yes/no questions needed to identify a symbol from the source; more precisely, the lower limit on average bits per symbol for any lossless code.
3. A fair coin is the least predictable two-outcome source (1 bit per flip). A biased coin is easier to guess, so each flip carries less surprise on average, for example 0.469 bits at 90/10.
4. There are `2^n` bit strings of length `n` but only `2^n - 1` strictly shorter strings. If all got shorter, two inputs would share an output and decoding could not be unique.
5. Random bytes have maximum entropy and no repeats, so there is nothing to remove, and the format adds a little overhead. Repeated text contains many repeated sequences and uneven symbol frequencies.
6. Surprise is measured against what the model predicts. A model that uses context predicts better, so each symbol is less surprising.
7. Encrypted output looks random, so compressing it afterwards gives no gain; compressing first removes the redundancy.

</details>

[Back to Foundations](../README.md)
