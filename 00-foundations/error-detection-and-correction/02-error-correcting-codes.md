# Correcting Errors: Hamming Codes, SECDED and Parity Blocks

**Prerequisites:** [Detecting errors](01-checksums-and-crc.md), [Binary and data representation](../computer-basics/binary-and-data-representation.md), XOR from [Logic gates to an ALU](../computer-architecture/01-logic-gates-to-an-alu.md). Standard library only.

## 1. In plain words

Detection tells you to ask for a retransmission. Sometimes you cannot ask (memory, a disc, a distant space probe), so the receiver must **repair** the data. The price is more redundancy.

Everyday analogy: a spelling alphabet. If you say "Bravo" and the line crackles, the listener can still tell it was not "Delta", because the allowed words are far apart. Error-correcting codes do the same with bits: only some bit patterns are **codewords**, chosen to be far from each other, and a damaged word is mapped to the nearest one.

## 2. Distance, and the simplest code

The **Hamming distance** between two words is the number of positions where they differ. If all codewords are at least distance `d` apart:

- up to `d - 1` flips are **detected**,
- up to `(d - 1) // 2` flips are **corrected**.

The simplest correcting code repeats each bit three times and takes a majority vote.

```python
from itertools import product

def distance(a, b):
    return sum(x != y for x, y in zip(a, b))

def rep_encode(bit):
    return [bit] * 3

def rep_decode(word):
    return int(sum(word) >= 2)

print(distance(rep_encode(0), rep_encode(1)))
# 3
print(rep_decode([1, 0, 1]), rep_decode([1, 0, 0]))
# 1 0
```

It corrects one flip per triple, but stores 3 bits for every 1. The second print also shows the failure: two flips on a `1` give a confident `0`. Can we do better than 3 times?

## 3. Hamming(7,4)

**Hamming(7,4)** stores 4 data bits in a 7-bit codeword using 3 parity bits at positions 1, 2 and 4 (the powers of two). Each parity bit covers the positions whose binary index contains that power:

- `p1` (position 1) covers positions 1, 3, 5, 7
- `p2` (position 2) covers positions 2, 3, 6, 7
- `p4` (position 4) covers positions 4, 5, 6, 7

When a bit flips, the parities that now fail form a binary number, the **syndrome**, and that number is **the position of the bad bit**. Three yes/no questions together point at exactly one of seven positions, or say "no error".

```python
def hamming_encode(d):                                        # d = [d1, d2, d3, d4]
    c = [0] * 8                                               # index 0 unused; positions 1..7
    c[3], c[5], c[6], c[7] = d
    c[1] = c[3] ^ c[5] ^ c[7]
    c[2] = c[3] ^ c[6] ^ c[7]
    c[4] = c[5] ^ c[6] ^ c[7]
    return c[1:]

def syndrome_of(c):                                           # c is 1-indexed
    return (c[1] ^ c[3] ^ c[5] ^ c[7]) + 2 * (c[2] ^ c[3] ^ c[6] ^ c[7]) + 4 * (c[4] ^ c[5] ^ c[6] ^ c[7])

def hamming_decode(word):
    c = [0] + list(word)
    syndrome = syndrome_of(c)
    if syndrome:
        c[syndrome] ^= 1                                      # flip the culprit back
    return [c[3], c[5], c[6], c[7]], syndrome

codeword = hamming_encode([1, 0, 1, 1])
print(codeword)
# [0, 1, 1, 0, 0, 1, 1]
for pos in range(1, 8):                                       # inject a single error at every position
    received = codeword.copy()
    received[pos - 1] ^= 1
    data, syndrome = hamming_decode(received)
    print(pos, syndrome, data)
# 1 1 [1, 0, 1, 1]
# 2 2 [1, 0, 1, 1]
# 3 3 [1, 0, 1, 1]
# 4 4 [1, 0, 1, 1]
# 5 5 [1, 0, 1, 1]
# 6 6 [1, 0, 1, 1]
# 7 7 [1, 0, 1, 1]
```

The syndrome equals the corrupted position every time, and the data comes back intact. That holds for all 16 data values:

```python
for value in range(16):
    bits = [(value >> i) & 1 for i in (3, 2, 1, 0)]
    for p in range(7):
        r = hamming_encode(bits)
        r[p] ^= 1
        assert hamming_decode(r)[0] == bits
print("all 112 single-bit errors corrected")
# all 112 single-bit errors corrected
```

Why does it work? Check the distance over all 16 codewords:

```python
words = [hamming_encode(list(d)) for d in product((0, 1), repeat=4)]
print(min(distance(a, b) for a in words for b in words if a != b))
# 3
reach = {tuple(w) for w in words}
for w in words:
    for i in range(7):
        reach.add(tuple(bit ^ (j == i) for j, bit in enumerate(w)))
print(len(reach), 2 ** 7)
# 128 128
```

The minimum distance is 3, so one error is correctable. The second result is striking: the 16 codewords and their one-flip neighbours fill **all** 128 possible words with no overlap. Nothing is wasted (this is called a *perfect* code), and therefore every 2-flip word looks like a 1-flip neighbour of some *other* codeword.

## 4. Two errors, and SECDED

The decoder assumes at most one flip. With two it "repairs" the wrong bit and silently returns bad data:

```python
r = codeword.copy()
r[0] ^= 1
r[4] ^= 1
print(hamming_decode(r))
# ([1, 1, 1, 1], 4)
```

The data should be `[1, 0, 1, 1]`, but we got `[1, 1, 1, 1]` with no warning. The fix is **SECDED** (single error correct, double error detect): add one more bit holding the **overall parity** of the 7 bits.

| Syndrome | Overall parity | Meaning |
|----------|----------------|---------|
| 0 | OK | no error |
| any | wrong | one error: correct it (if the syndrome is 0, the extra bit itself flipped) |
| non-zero | OK | two errors: detected, not correctable |

```python
def secded_encode(d):
    w = hamming_encode(d)
    return w + [sum(w) % 2]

def secded_decode(w):
    c = [0] + list(w[:7])
    overall = sum(w) % 2                                      # parity over all 8 bits
    syndrome = syndrome_of(c)
    if syndrome == 0 and overall == 0:
        return "ok", [c[3], c[5], c[6], c[7]]
    if overall == 1:                                          # odd number of flips: assume exactly one
        if syndrome:
            c[syndrome] ^= 1
        return "corrected", [c[3], c[5], c[6], c[7]]
    return "double error detected", None                      # even flips but a bad syndrome

s = secded_encode([1, 0, 1, 1])
print(s, secded_decode(s))
# [0, 1, 1, 0, 0, 1, 1, 0] ('ok', [1, 0, 1, 1])
r = s.copy()
r[2] ^= 1
print(secded_decode(r))
# ('corrected', [1, 0, 1, 1])
r = s.copy()
r[7] ^= 1
print(secded_decode(r))
# ('corrected', [1, 0, 1, 1])
r = s.copy()
r[0] ^= 1
r[5] ^= 1
print(secded_decode(r))
# ('double error detected', None)
```

The three damaged cases are: one error in the data or parity part, a flip of the extra bit itself, and two errors. Three flips are beyond the design: they look like one, so the "correction" is wrong.

```python
from itertools import combinations

tally = {}
for flips in (1, 2, 3):
    for positions in combinations(range(8), flips):
        r = [bit ^ (i in positions) for i, bit in enumerate(s)]
        status, data = secded_decode(r)
        outcome = "detected" if data is None else ("right" if data == [1, 0, 1, 1] else "wrong")
        tally[flips, outcome] = tally.get((flips, outcome), 0) + 1
for k in sorted(tally):
    print(k, tally[k])
# (1, 'right') 8
# (2, 'detected') 28
# (3, 'wrong') 56
```

## 5. The cost shrinks as words grow

To correct one error among `m` data bits you need `r` parity bits with `2^r >= m + r + 1`: the syndrome must name every position, plus "no error".

```python
def parity_bits(m):
    r = 0
    while 2 ** r < m + r + 1:
        r += 1
    return r

for m in (4, 8, 16, 32, 64, 128):
    r = parity_bits(m)
    print(m, r, r + 1, f"{(r + 1) / m:.0%}")
# 4 3 4 100%
# 8 4 5 62%
# 16 5 6 38%
# 32 6 7 22%
# 64 7 8 12%
# 128 8 9 7%
```

Columns: data bits, parity bits, SECDED check bits, overhead. For 64 data bits, 8 check bits (12.5%) suffice, against 100% for 4 data bits. The catch: a longer word is more likely to collect two errors.

## 6. Bursts and interleaving

Real damage often comes in **bursts**: a scratch wipes neighbouring bits, far more than a single-error code can fix. **Interleaving** stores several codewords column by column, so a burst is spread one bit per codeword.

```python
blocks = [hamming_encode([int(b) for b in f"{v:04b}"]) for v in (9, 3, 14, 6)]

def interleave(ws):
    return [w[i] for i in range(7) for w in ws]

def deinterleave(stream, n):
    return [stream[k::n] for k in range(n)]

def recovered(ws):
    return [int("".join(map(str, hamming_decode(w)[0])), 2) for w in ws]

def damage(stream, start, length):
    return [b ^ (start <= i < start + length) for i, b in enumerate(stream)]

plain = [b for w in blocks for b in w]
print(recovered([damage(plain, 8, 4)[i:i + 7] for i in range(0, 28, 7)]))
# [9, 15, 14, 6]
print(recovered(deinterleave(damage(interleave(blocks), 8, 4), 4)))
# [9, 3, 14, 6]
```

The same 4-bit burst ruins one block stored in order, but interleaved it costs each codeword one bit, all repairable. The data was 9, 3, 14, 6.

## 7. Erasures: parity blocks and RAID

If you **know which piece is missing** (an *erasure*, such as a dead disk), one XOR parity block can rebuild it, because `a ^ a = 0`.

```python
from functools import reduce

def xor_blocks(blocks):
    return bytes(reduce(lambda p, q: p ^ q, column) for column in zip(*blocks))

disks = [b"AAAA", b"BBBB", b"CCCC"]
parity = xor_blocks(disks)
print(parity)
# b'@@@@'
survivors = [disks[0], disks[2], parity]                      # disk 1 has died
rebuilt = xor_blocks(survivors)
print(rebuilt, rebuilt == disks[1])
# b'BBBB' True
```

XOR parity cannot tell *which* block is bad if one silently returns wrong bytes; it only shows that something is inconsistent. Real RAID 5 rotates the parity block across disks, and rebuilding reads all the others, which is why a second failure during a rebuild is the nightmare scenario. RAID is not a backup: a deleted file is deleted from the parity too.

## 8. Symbol codes: Reed-Solomon

Hamming works on single bits. **Reed-Solomon** codes treat data as symbols (bytes) and add extra symbols: with `2t` of them they can repair up to `t` wrong symbols anywhere, or `2t` erased ones. A damaged byte counts once however many of its bits are wrong, which suits bursts. QR codes and audio CDs rely on this idea (CDs add interleaving).

The core idea in miniature: two numbers define a straight line, so send several points of the line; any two correct points rebuild it.

```python
def encode_line(a, b, p=257):
    return [(x, (a + b * x) % p) for x in range(1, 6)]

def rebuild(point1, point2, p=257):
    (x1, y1), (x2, y2) = point1, point2
    b = (y2 - y1) * pow(x2 - x1, -1, p) % p
    return ((y1 - b * x1) % p, b)

points = encode_line(72, 105)
print(points)
# [(1, 177), (2, 25), (3, 130), (4, 235), (5, 83)]
print(rebuild(points[1], points[4]))
# (72, 105)
```

Five points carry two values, and any three may be erased. (Real Reed-Solomon uses higher-degree polynomials over special finite fields and can also locate wrong symbols; this toy only handles known losses.)

## 9. What changes in real systems

- **ECC memory** stores extra bits with each word (for example 8 check bits per 64) using a SECDED-style code: single flips are fixed silently (and usually logged), double flips raise an error.
- **Scrubbing** reads memory or disks periodically so single errors are repaired before a second one joins them.
- **Networks** often prefer detection plus retransmission; forward error correction is used where a round trip is slow or impossible, or a resend would arrive too late.
- **Large storage** uses erasure codes across machines: for example 6 data and 3 parity pieces survive any 3 losses at 1.5 times the space, against 3 times for three full copies, at the cost of more work to rebuild.

## 10. Common mistakes

1. **Trusting plain Hamming with two errors.** Add the overall parity bit (SECDED).
2. **Confusing erasures with errors.** Repairing a known lost block is much easier than finding an unknown bad one.
3. **Ignoring bursts** and protecting long contiguous runs with a single-error code.
4. **Treating RAID as a backup.**
5. **Believing correction removes the need for detection.** Beyond its limit a code can "correct" to the wrong data, so keep an end-to-end checksum.

## 11. Two real-world examples

**Example 1: The server that kept going.** A machine's monitoring shows a slowly rising count of corrected memory errors on one module. Nothing has failed, because ECC repairs each one. The team replaces the module at a quiet time, before two flips land in one word.

**Example 2: The scratched label.** A warehouse prints codes on parcels that get scuffed. They choose a QR code with a higher error-correction level: fewer characters fit, but the code still scans with part of it damaged.

## 12. Practice

1. The received 7-bit Hamming word is `0110001`. Find the error position and the original data bits.
2. With four data blocks and one XOR parity block, lose the third block and recover it. Why does this fail if two are lost?
3. A code has minimum distance 5. How many errors can it detect, and how many can it correct?
4. Encode `[0, 1, 1, 0]` with Hamming(7,4) by hand, then check.
5. How many parity bits does single-error correction need for 26 data bits? For 27?
6. In the line code of section 8, rebuild `(72, 105)` from the first and third points. Why is one point not enough?

<details>
<summary>Solutions</summary>

1. ```python
   print(hamming_decode([0, 1, 1, 0, 0, 0, 1]))
   # ([1, 0, 1, 1], 6)
   ```
   By hand: `p1` covers positions 1,3,5,7 = 0,1,0,1, even, passes. `p2` covers 2,3,6,7 = 1,1,0,1, odd, adds 2. `p4` covers 4,5,6,7 = 0,0,0,1, odd, adds 4. Syndrome 6, so position 6 is wrong, giving `0110011` and data `1, 0, 1, 1`.
2. ```python
   four = [b"data", b"more", b"info", b"last"]
   par = xor_blocks(four)
   print(xor_blocks(four[:2] + four[3:] + [par]))
   # b'info'
   ```
   One lost block is one unknown with one equation. Two lost blocks are two unknowns and still one equation; RAID 6 and Reed-Solomon add independent equations.
3. It detects 4 and corrects 2 (using it for correction reduces what it can also detect).
4. `c3, c5, c6, c7 = 0, 1, 1, 0`, so `p1 = 0^1^0 = 1`, `p2 = 0^1^0 = 1`, `p4 = 1^1^0 = 0`.
   ```python
   print(hamming_encode([0, 1, 1, 0]))
   # [1, 1, 0, 0, 1, 1, 0]
   ```
5. ```python
   print(parity_bits(26), parity_bits(27))
   # 5 6
   ```
   Five parity bits address 31 positions plus "none", exactly enough for 26 data bits.
6. ```python
   print(rebuild(points[0], points[2]))
   # (72, 105)
   ```
   Infinitely many lines (here 257) pass through a single point.

</details>

## 13. Check yourself

1. What minimum distance is needed to correct one error?
2. In Hamming(7,4), what does the syndrome tell you?
3. Why can plain Hamming give wrong answers with two errors?
4. How does SECDED tell one error from two?
5. What is the difference between an error and an erasure?
6. How does interleaving help against bursts?
7. Why does the relative overhead of Hamming codes fall as words get longer?

<details>
<summary>Answers</summary>

1. 3.
2. The position of the flipped bit, or 0 for none (assuming at most one flip).
3. The two flips produce a syndrome that points at an innocent position, which is then "corrected".
4. One flip makes the overall parity wrong; two leave it right while the syndrome is non-zero.
5. An erasure is a loss at a known position; an error is wrong data at an unknown one.
6. It spreads neighbouring damaged bits across different codewords.
7. The number of parity bits grows only with the logarithm of the number of data bits.

</details>

[Back to Foundations](../README.md)
