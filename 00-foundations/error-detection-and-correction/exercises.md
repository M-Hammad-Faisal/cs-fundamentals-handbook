# Error Detection and Correction: Exercises

These problems go with the [Error Detection and Correction lesson](README.md). Try each one before opening its solution.

## Problems

### Detecting Errors

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import zlib
import random
import hashlib
import hmac

def parity_bit(data: bytes) -> int:
    return sum(bin(b).count("1") for b in data) % 2           # 1 if the count of 1-bits is odd

msg = b"Hi"
# 0b1001000 0b1101001 0
sent = msg + bytes([parity_bit(msg)])                         # frame = data + parity byte

def parity_ok(frame):
    return parity_bit(frame) == 0

# True
one = bytearray(sent)
one[0] ^= 0b00000100                                          # flip one bit
# False
two = bytearray(one)
two[1] ^= 0b00000001                                          # flip a second bit
# True

def sum_checksum(data):
    return sum(data) % 256

# 131 131
# 4 4

def fletcher16(data):
    s1 = s2 = 0
    for b in data:
        s1 = (s1 + b) % 255
        s2 = (s2 + s1) % 255                                   # the second sum remembers order
    return (s2 << 8) | s1

def adler32(data):
    a, b = 1, 0
    for x in data:
        a = (a + x) % 65521
        b = (b + a) % 65521
    return (b << 16) | a

# 0xc483 0xc583
# True
# 0 0 0

def luhn_ok(number):
    total = 0
    for i, ch in enumerate(reversed(number)):
        d = int(ch)
        if i % 2 == 1:
            d *= 2
            if d > 9:
                d -= 9
        total += d
    return total % 10 == 0

good_no = "79927398713"                                        # a standard textbook example
# True
typos = [good_no[:i] + d + good_no[i + 1:] for i in range(len(good_no)) for d in "0123456789" if d != good_no[i]]
# 99 0
# True True

def isbn13_ok(s):
    return sum(int(c) * (1 if i % 2 == 0 else 3) for i, c in enumerate(s)) % 10 == 0

# True False

def crc_bits(bits, poly=0b1011, width=3):
    reg = int(bits + "0" * width, 2)                          # message followed by `width` zero bits
    n = len(bits) + width
    for i in range(len(bits)):
        if reg >> (n - 1 - i) & 1:                            # a leading 1: cancel it with the polynomial
            reg ^= poly << (n - 1 - width - i)
    return reg

# 100

POLY = 0xEDB88320

def crc32_bitwise(data, crc=0):
    crc ^= 0xFFFFFFFF
    for byte in data:
        crc ^= byte
        for _ in range(8):                                    # one bit at a time
            crc = (crc >> 1) ^ POLY if crc & 1 else crc >> 1
    return crc ^ 0xFFFFFFFF

TABLE = []
for n in range(256):                                          # precompute the effect of each possible byte
    c = n
    for _ in range(8):
        c = (c >> 1) ^ POLY if c & 1 else c >> 1
    TABLE.append(c)

def crc32_table(data, crc=0):
    crc ^= 0xFFFFFFFF
    for byte in data:
        crc = TABLE[(crc ^ byte) & 0xFF] ^ (crc >> 8)         # eight bit-steps in one lookup
    return crc ^ 0xFFFFFFFF

check = b"123456789"                                          # the standard test string
# 0xcbf43926 0xcbf43926 0xcbf43926
# True

random.seed(1)
payload = bytes(random.randrange(256) for _ in range(64))
good = zlib.crc32(payload)

single_missed = 0
for i in range(len(payload) * 8):
    bad = bytearray(payload)
    bad[i // 8] ^= 1 << (i % 8)
    single_missed += zlib.crc32(bytes(bad)) == good
# 512 0

bursts = burst_missed = 0
for length in range(2, 33):
    for start in range(len(payload) * 8 - length + 1):
        middle = random.getrandbits(length - 2) if length > 2 else 0
        pattern = (1 << (length - 1)) | (middle << 1) | 1     # first and last bit flipped
        damaged = int.from_bytes(payload, "little") ^ (pattern << start)
        bad = damaged.to_bytes(len(payload), "little")
        bursts += 1
        burst_missed += zlib.crc32(bad) == good
# 15376 0

def crc8(data, poly=0x07):
    crc = 0
    for byte in data:
        crc ^= byte
        for _ in range(8):
            crc = ((crc << 1) ^ poly if crc & 0x80 else crc << 1) & 0xFF
    return crc

rng = random.Random(2)
original = rng.randbytes(16)
missed = sum(crc8(rng.randbytes(16)) == crc8(original) for _ in range(20_000))
# 82 78

x, y = b"pay alice 100", b"pay alice 900"
z = bytes(len(x))                                             # all zero bytes, same length

def xor(p, q):
    return bytes(i ^ j for i, j in zip(p, q))

# True

h1 = int.from_bytes(hashlib.sha256(x).digest(), "big")
h2 = int.from_bytes(hashlib.sha256(y).digest(), "big")
# 4fd0e8ada694a406 32
# 135 of 256 bits differ in SHA-256; 13 of 32 in CRC-32

key = b"secret-key"
tag = hmac.new(key, x, hashlib.sha256).hexdigest()
# e16c60c2083284de
# True
# False
```

</details>

1. Compute by hand, then in code, the 3-bit CRC (polynomial `1011`) of `11010011101100`. Then flip one message bit and show the CRC changes.
2. Find two different 3-byte messages with the same sum-mod-256 checksum but different CRC-32 values.
3. Add the even-parity bit to the 7-bit value `1010111`. Which 8-bit word is sent?
4. Show that Fletcher-16 catches swapping the bytes of `b"hi"` while the plain sum does not.
5. Find the check digit that makes `"7992739871?"` pass Luhn.
6. You download a large file and the website lists its SHA-256. What does a match prove, and what does it not prove?

<details>
<summary>Solutions</summary>

1. ```python no-run
   m = "11010011101100"
   print(format(crc_bits(m), "03b"))
   # 100
   flipped = m[:5] + ("1" if m[5] == "0" else "0") + m[6:]
   print(format(crc_bits(flipped), "03b"))
   # 010
   ```
   By hand: append `000`, then at each leading 1 XOR `1011` underneath until fewer than four significant bits remain.
2. ```python no-run
   p, q = b"\x01\x02\x03", b"\x03\x02\x01"
   print(sum_checksum(p) == sum_checksum(q), zlib.crc32(p) == zlib.crc32(q))
   # True False
   ```
   Any reordering keeps the sum; the CRC depends on position.
3. ```python no-run
   v = "1010111"
   print(v + str(v.count("1") % 2))
   # 10101111
   ```
   There are five 1s, so the parity bit is 1.
4. ```python no-run
   print(sum_checksum(b"hi") == sum_checksum(b"ih"), fletcher16(b"hi") == fletcher16(b"ih"))
   # True False
   ```
5. ```python no-run
   print([d for d in "0123456789" if luhn_ok("7992739871" + d)])
   # ['3']
   ```
   Exactly one digit works.
6. A match shows that your copy is the file that hash was computed from, so the download was not damaged. It does not prove the file is safe or genuine: someone who controlled the website could change both the file and the listed hash. A signature made with a key you already trust addresses that.

</details>

### Correcting Errors

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from itertools import product
from itertools import combinations
from functools import reduce

def distance(a, b):
    return sum(x != y for x, y in zip(a, b))

def rep_encode(bit):
    return [bit] * 3

def rep_decode(word):
    return int(sum(word) >= 2)

# 3
# 1 0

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

for value in range(16):
    bits = [(value >> i) & 1 for i in (3, 2, 1, 0)]
    for p in range(7):
        r = hamming_encode(bits)
        r[p] ^= 1
        assert hamming_decode(r)[0] == bits
# all 112 single-bit errors corrected

words = [hamming_encode(list(d)) for d in product((0, 1), repeat=4)]
# 3
reach = {tuple(w) for w in words}
for w in words:
    for i in range(7):
        reach.add(tuple(bit ^ (j == i) for j, bit in enumerate(w)))
# 128 128

r = codeword.copy()
r[0] ^= 1
r[4] ^= 1
# ([1, 1, 1, 1], 4)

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
# [0, 1, 1, 0, 0, 1, 1, 0] ('ok', [1, 0, 1, 1])
r = s.copy()
r[2] ^= 1
# ('corrected', [1, 0, 1, 1])
r = s.copy()
r[7] ^= 1
# ('corrected', [1, 0, 1, 1])
r = s.copy()
r[0] ^= 1
r[5] ^= 1
# ('double error detected', None)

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
# [9, 15, 14, 6]
# [9, 3, 14, 6]

def xor_blocks(blocks):
    return bytes(reduce(lambda p, q: p ^ q, column) for column in zip(*blocks))

disks = [b"AAAA", b"BBBB", b"CCCC"]
parity = xor_blocks(disks)
# b'@@@@'
survivors = [disks[0], disks[2], parity]                      # disk 1 has died
rebuilt = xor_blocks(survivors)
# b'BBBB' True

def encode_line(a, b, p=257):
    return [(x, (a + b * x) % p) for x in range(1, 6)]

def rebuild(point1, point2, p=257):
    (x1, y1), (x2, y2) = point1, point2
    b = (y2 - y1) * pow(x2 - x1, -1, p) % p
    return ((y1 - b * x1) % p, b)

points = encode_line(72, 105)
# [(1, 177), (2, 25), (3, 130), (4, 235), (5, 83)]
# (72, 105)
```

</details>

1. The received 7-bit Hamming word is `0110001`. Find the error position and the original data bits.
2. With four data blocks and one XOR parity block, lose the third block and recover it. Why does this fail if two are lost?
3. A code has minimum distance 5. How many errors can it detect, and how many can it correct?
4. Encode `[0, 1, 1, 0]` with Hamming(7,4) by hand, then check.
5. How many parity bits does single-error correction need for 26 data bits? For 27?
6. In the line code of section 8, rebuild `(72, 105)` from the first and third points. Why is one point not enough?

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(hamming_decode([0, 1, 1, 0, 0, 0, 1]))
   # ([1, 0, 1, 1], 6)
   ```
   By hand: `p1` covers positions 1,3,5,7 = 0,1,0,1, even, passes. `p2` covers 2,3,6,7 = 1,1,0,1, odd, adds 2. `p4` covers 4,5,6,7 = 0,0,0,1, odd, adds 4. Syndrome 6, so position 6 is wrong, giving `0110011` and data `1, 0, 1, 1`.
2. ```python no-run
   four = [b"data", b"more", b"info", b"last"]
   par = xor_blocks(four)
   print(xor_blocks(four[:2] + four[3:] + [par]))
   # b'info'
   ```
   One lost block is one unknown with one equation. Two lost blocks are two unknowns and still one equation; RAID 6 and Reed-Solomon add independent equations.
3. It detects 4 and corrects 2 (using it for correction reduces what it can also detect).
4. `c3, c5, c6, c7 = 0, 1, 1, 0`, so `p1 = 0^1^0 = 1`, `p2 = 0^1^0 = 1`, `p4 = 1^1^0 = 0`.
   ```python no-run
   print(hamming_encode([0, 1, 1, 0]))
   # [1, 1, 0, 0, 1, 1, 0]
   ```
5. ```python no-run
   print(parity_bits(26), parity_bits(27))
   # 5 6
   ```
   Five parity bits address 31 positions plus "none", exactly enough for 26 data bits.
6. ```python no-run
   print(rebuild(points[0], points[2]))
   # (72, 105)
   ```
   Infinitely many lines (here 257) pass through a single point.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Detecting Errors](01-checksums-and-crc.md) · [Correcting Errors](02-error-correcting-codes.md)
