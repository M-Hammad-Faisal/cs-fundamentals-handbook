# Error Detection and Correction

How to notice that data has been damaged, and how to repair it. Both work by adding a little **redundancy**: extra bits computed from the data.

## Detailed lessons

- [Detecting errors](01-checksums-and-crc.md): parity, checksums, check digits, CRC, hashes and HMAC
- [Correcting errors](02-error-correcting-codes.md): Hamming distance, Hamming(7,4), SECDED, interleaving, RAID parity, Reed-Solomon

The rest of this page is the concept overview and quick reference.

## 1. The idea

Memory, disks and networks are not perfect: bits flip and blocks disappear. You cannot spot a wrong bit in raw data, because every pattern looks valid. So you make **only some patterns valid**, by adding information computed from the data.

Analogy: a shopping list with "5 items" written at the bottom. If you count four, something is missing. You know there is a problem, but not which item: that is **detection**. To say *which* item, you need more notes: that is the road to **correction**.

## 2. Parity: one extra bit

Make the number of 1 bits even.

```python
def parity(bits):
    return sum(bits) % 2

word = [1, 0, 1, 1]
sent = word + [parity(word)]
one_flip = [sent[0] ^ 1] + sent[1:]
two_flips = [sent[0] ^ 1, sent[1] ^ 1] + sent[2:]
print(parity(sent), parity(one_flip), parity(two_flips))
# 0 1 0
```

`0` means "looks fine". One flip is caught, two flips are not.

## 3. Checksums and CRC

A **checksum** summarises data in a small number. A plain sum is weak because order does not matter. A **CRC** (remainder of a carry-less division) depends on position and is guaranteed to catch every single-bit error and every short burst.

```python
import zlib

a, b = b"AB", b"BA"
print(sum(a) == sum(b), zlib.crc32(a) == zlib.crc32(b))
# True False
```

## 4. Accidents versus attackers

| Need | Use |
|------|-----|
| Catch accidental corruption | CRC-32 |
| Identify content, compare with a hash you trust | SHA-256 |
| Detect deliberate tampering | HMAC with a secret key, or a digital signature |

An attacker who can change your data can also recompute a CRC or a plain hash.

## 5. Correcting errors

Keep valid words **far apart**, counted in differing bits (the Hamming distance). A damaged word is then closest to the one that was sent. The simplest example sends everything three times and votes.

```python
received = [1, 0, 1]
print(int(sum(received) >= 2))
# 1
```

**Hamming(7,4)** does far better: 3 parity bits protect 4 data bits and their failures spell out the position of the bad bit. With one more parity bit (**SECDED**) it also notices double errors.

## 6. Erasures

When you know *which* block is gone, one XOR parity block rebuilds it. This is the idea behind RAID 5.

```python
x, y = 0b1100, 0b1010
p = x ^ y
print(p ^ y == x)
# True
```

**Reed-Solomon** codes extend this to many losses and to wrong symbols.

## 7. Where it appears in real systems

- Network frames, ZIP and PNG files carry CRCs.
- Server memory uses ECC (SECDED-style codes).
- QR codes and CDs use Reed-Solomon.
- RAID and large storage clusters use parity and erasure codes.
- Signed cookies, tokens and webhooks use HMAC or signatures.

## 8. A worked example and how to choose

A two-dimensional parity check shows how extra structure turns detection into correction. Arrange bits in a grid and keep a parity bit for every row and every column. One flipped bit breaks exactly one row and one column, and their crossing is the culprit.

```python
grid = [[1, 0, 1], [0, 1, 1], [1, 1, 0]]
rows = [sum(r) % 2 for r in grid]
cols = [sum(c) % 2 for c in zip(*grid)]
grid[1][2] ^= 1
bad_row = [i for i, r in enumerate(grid) if sum(r) % 2 != rows[i]]
bad_col = [i for i, c in enumerate(zip(*grid)) if sum(c) % 2 != cols[i]]
print(bad_row, bad_col)
# [1] [2]
grid[bad_row[0]][bad_col[0]] ^= 1
print(grid)
# [[1, 0, 1], [0, 1, 1], [1, 1, 0]]
```

Detect or correct?

| Situation | Usual choice | Why |
|-----------|--------------|-----|
| Network with a quick round trip | detect, then retransmit | cheaper than sending repair data every time |
| Memory | correct (ECC) | there is no other copy to ask for |
| Disks and clusters | checksums plus parity or erasure codes | find the bad piece, then rebuild it |
| Printed codes, optical discs | strong correction | damage is expected and cannot be re-sent |

Every code has a limit. Beyond it, damage may pass unnoticed or be "repaired" into the wrong data, so important data deserves an independent end-to-end check.

Words to know:

| Word | Plain meaning |
|------|---------------|
| Redundancy | extra bits that carry no new information |
| Codeword | a bit pattern the code allows |
| Syndrome | the pattern of failed checks; in Hamming codes it names the bad position |
| Burst | several damaged bits close together |
| Interleaving | mixing codewords so that a burst is shared among them |
| Erasure | a loss whose position is known |
| Forward error correction | sending repair data up front so no retransmission is needed |

When revising, rebuild the ideas in order: parity spots one flip, several overlapping parities locate it, and one more parity notices a second flip. Then ask what happens when the damage is larger than the code was designed for.

## 9. Common mistakes

1. Using a checksum where security is needed.
2. Assuming a check detects everything: every short tag has collisions.
3. Forgetting that plain Hamming mis-corrects double errors.
4. Treating RAID as a backup.
5. Comparing MACs with `==` instead of `hmac.compare_digest`.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does a parity bit catch? | Any odd number of flipped bits; it cannot locate them. |
| Why is a plain sum weak? | It ignores order and compensating changes cancel out. |
| What does CRC-32 guarantee? | Detects all single-bit errors and all bursts of 32 bits or fewer. |
| Checksum, CRC or HMAC? | CRC for accidents; a keyed HMAC or a signature against attackers. |
| What is Hamming distance? | The number of differing positions; distance 3 lets one error be corrected. |
| What does a Hamming code do? | Adds parity bits so a single flipped bit can be located and corrected. |
| What is SECDED? | Hamming plus an overall parity bit: corrects one error, detects two. |
| Error or erasure? | An erasure is at a known position and is easier to repair, for example with XOR parity. |

Back to the [part overview](../README.md).
