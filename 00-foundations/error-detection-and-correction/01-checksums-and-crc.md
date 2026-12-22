# Detecting Errors: Parity, Checksums, CRC, Hashes and MACs

**Prerequisites:** [Binary and data representation](../computer-basics/binary-and-data-representation.md) (bits, bytes, hex), [Logic gates to an ALU](../computer-architecture/01-logic-gates-to-an-alu.md) (XOR). Python basics only; every example uses the standard library.

## 1. In plain words

Data is stored and sent as bytes, and bytes get damaged: a stray particle flips a bit in memory, a scratch spoils a disc, a noisy cable garbles a packet. To **detect** damage we send a little extra information computed from the data. The receiver computes it again and compares.

Everyday analogy: reading a phone number aloud and adding "that is eleven digits in total". The extra remark carries no new information, but if the listener counts ten they know something was lost.

| Tool | Catches | Typical size |
|------|---------|--------------|
| Parity bit | any odd number of flipped bits | 1 bit |
| Simple sum / Fletcher / Adler | many errors, with known blind spots | 8 to 32 bits |
| CRC | all single-bit errors and all short bursts (with a good polynomial) | 16 to 32 bits |
| Cryptographic hash | any change, if the hash itself is protected | 256 bits |
| HMAC | any change, even by an attacker without the key | 256 bits |

Repairing damage is the subject of [error-correcting codes](02-error-correcting-codes.md).

## 2. The parity bit

**Parity** counts the 1 bits. With *even parity* you add one extra bit so the total number of 1s is even. An odd total at the receiver means something flipped.

Worked example. The letter `H` is `1001000` (two 1s) and `i` is `1101001` (four 1s). Six 1s is already even, so the parity bit is `0`.

```python
def parity_bit(data: bytes) -> int:
    return sum(bin(b).count("1") for b in data) % 2           # 1 if the count of 1-bits is odd

msg = b"Hi"
print(bin(msg[0]), bin(msg[1]), parity_bit(msg))
# 0b1001000 0b1101001 0
sent = msg + bytes([parity_bit(msg)])                         # frame = data + parity byte

def parity_ok(frame):
    return parity_bit(frame) == 0

print(parity_ok(sent))
# True
one = bytearray(sent)
one[0] ^= 0b00000100                                          # flip one bit
print(parity_ok(bytes(one)))
# False
two = bytearray(one)
two[1] ^= 0b00000001                                          # flip a second bit
print(parity_ok(bytes(two)))
# True
```

Parity is cheap, but it catches only an **odd** number of flips and says nothing about *where*. It is still used where errors are rare and speed matters (some serial links) and as an ingredient of stronger codes.

## 3. Checksums: add up the bytes

A **checksum** is a small number computed from the data and sent with it. The simplest adds all bytes modulo 256.

```python
def sum_checksum(data):
    return sum(data) % 256

print(sum_checksum(b"AB"), sum_checksum(b"BA"))
# 131 131
print(sum_checksum(b"\x01\x03"), sum_checksum(b"\x02\x02"))
# 4 4
```

Both lines show the weakness: a plain sum ignores **order** (`AB` and `BA` collide), and a change that adds to one byte and subtracts from another cancels out (`1,3` and `2,2`).

**Fletcher** and **Adler** fix the order problem by keeping *two* running sums, where the second accumulates the first, so a byte's position changes its weight. Adler-32 (used by zlib streams) does this modulo the prime 65521.

```python
import zlib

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

print(hex(fletcher16(b"AB")), hex(fletcher16(b"BA")))
# 0xc483 0xc583
print(adler32(b"Wikipedia") == zlib.adler32(b"Wikipedia"))
# True
print(fletcher16(b"\x00\xff"), fletcher16(b"\xff\x00"), fletcher16(b"\x00\x00"))
# 0 0 0
```

The last line is a known blind spot: modulo 255, the byte `0xFF` counts as zero, so three different messages share one checksum. Every checksum squeezes data into a few bits, so collisions always exist; the question is **which damage patterns slip through**.

### Check digits: checksums for humans

Card numbers and ISBNs end in a check digit designed against *typing* mistakes. The **Luhn** algorithm (card numbers) doubles every second digit from the right.

```python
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
print(luhn_ok(good_no))
# True
typos = [good_no[:i] + d + good_no[i + 1:] for i in range(len(good_no)) for d in "0123456789" if d != good_no[i]]
print(len(typos), sum(luhn_ok(t) for t in typos))
# 99 0
print(luhn_ok("091"), luhn_ok("901"))
# True True
```

Every single wrong digit is caught, but swapping an adjacent `0` and `9` is not. ISBN-13 uses alternating weights 1 and 3:

```python
def isbn13_ok(s):
    return sum(int(c) * (1 if i % 2 == 0 else 3) for i, c in enumerate(s)) % 10 == 0

print(isbn13_ok("9780306406157"), isbn13_ok("9780306406158"))
# True False
```

A check digit is not security: anyone can compute a valid one.

## 4. CRC: division with no carries

A **cyclic redundancy check** treats the message as one huge binary number and takes the **remainder** after dividing by a fixed *polynomial*, using arithmetic without carries (addition is XOR).

Worked example: a 3-bit CRC, polynomial `1011`, message `11010011101100`. Append three zeros, then repeatedly XOR the polynomial under every leading 1. The remainder left at the end is `100`.

```python
def crc_bits(bits, poly=0b1011, width=3):
    reg = int(bits + "0" * width, 2)                          # message followed by `width` zero bits
    n = len(bits) + width
    for i in range(len(bits)):
        if reg >> (n - 1 - i) & 1:                            # a leading 1: cancel it with the polynomial
            reg ^= poly << (n - 1 - width - i)
    return reg

print(format(crc_bits("11010011101100"), "03b"))
# 100
```

The CRC-32 used by Ethernet, ZIP, PNG and gzip does the same on bytes, with the (bit-reversed) polynomial `0xEDB88320`, an initial value of all ones and a final inversion. First a slow bitwise version, then a **table** version that handles a whole byte per step, both checked against `zlib.crc32`.

```python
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
print(hex(crc32_bitwise(check)), hex(crc32_table(check)), hex(zlib.crc32(check)))
# 0xcbf43926 0xcbf43926 0xcbf43926
print(zlib.crc32(b"789", zlib.crc32(b"123456")) == zlib.crc32(check))
# True
```

The second line shows that a CRC can be computed **in chunks**: feed the previous value back in, so a huge file never has to be in memory at once.

Now the claim worth testing: CRC-32 detects **every** single-bit flip and **every** burst of 32 bits or fewer (a burst is a stretch of damage whose first and last bits are wrong and whose middle can be anything). We test all single flips in a 64-byte message, and one random burst of each length 2 to 32 at every start position:

```python
import random

random.seed(1)
payload = bytes(random.randrange(256) for _ in range(64))
good = zlib.crc32(payload)

single_missed = 0
for i in range(len(payload) * 8):
    bad = bytearray(payload)
    bad[i // 8] ^= 1 << (i % 8)
    single_missed += zlib.crc32(bytes(bad)) == good
print(len(payload) * 8, single_missed)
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
print(bursts, burst_missed)
# 15376 0
```

All single flips and all the sampled bursts were caught, as the theory guarantees. For long random damage a 32-bit CRC still misses about 1 in 2^32 (roughly 1 in 4 billion), the price of a 32-bit tag. A shorter CRC misses far more. With an 8-bit tag expect about 1 in 256:

```python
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
print(missed, round(20_000 / 256))
# 82 78
```

## 5. CRC versus cryptographic hash versus HMAC

A CRC defends against **accidents**. It does nothing against an **attacker**, because it is *linear*: for equal-length messages, `crc(x XOR y XOR z) = crc(x) XOR crc(y) XOR crc(z)`. An attacker can therefore compute which extra bits to flip so the CRC stays unchanged.

```python
x, y = b"pay alice 100", b"pay alice 900"
z = bytes(len(x))                                             # all zero bytes, same length

def xor(p, q):
    return bytes(i ^ j for i, j in zip(p, q))

print(zlib.crc32(xor(xor(x, y), z)) == zlib.crc32(x) ^ zlib.crc32(y) ^ zlib.crc32(z))
# True
```

A **cryptographic hash** such as SHA-256 is designed so that finding two inputs with the same hash is infeasible, and changing the input changes about half the output bits:

```python
import hashlib
import hmac

h1 = int.from_bytes(hashlib.sha256(x).digest(), "big")
h2 = int.from_bytes(hashlib.sha256(y).digest(), "big")
print(hashlib.sha256(x).hexdigest()[:16], len(hashlib.sha256(x).digest()))
# 4fd0e8ada694a406 32
print(bin(h1 ^ h2).count("1"), "of 256 bits differ in SHA-256;", bin(zlib.crc32(x) ^ zlib.crc32(y)).count("1"), "of 32 in CRC-32")
# 135 of 256 bits differ in SHA-256; 13 of 32 in CRC-32
```

But a plain hash is **not** enough against an attacker either: whoever can change the message can recompute the hash. Integrity against an attacker needs a **secret**. An **HMAC** mixes a secret key into the hash, so only a key holder can produce a valid tag:

```python
key = b"secret-key"
tag = hmac.new(key, x, hashlib.sha256).hexdigest()
print(tag[:16])
# e16c60c2083284de
print(hmac.compare_digest(tag, hmac.new(key, x, hashlib.sha256).hexdigest()))
# True
print(hmac.compare_digest(tag, hmac.new(key, y, hashlib.sha256).hexdigest()))
# False
```

Use `hmac.compare_digest` rather than `==` so the comparison time does not leak how many leading characters matched. The same idea powers signed cookies and tokens: see [authentication, sessions and JWT](../../10-security/authentication/01-authn-authz-sessions-jwt.md).

| Need | Use |
|------|-----|
| Catch accidental corruption cheaply on a link or file | CRC-32 (or CRC-32C) |
| Identify or deduplicate content, detect tampering when the hash is stored safely | SHA-256 |
| Prove a message came from someone holding a key | HMAC-SHA-256 (or a digital signature) |

## 6. What changes in real systems

- **Checks happen at several layers.** A network frame, a transport segment and a file format may each carry their own check. A lower layer's check does not protect against damage that happens in memory before or after it, so important data gets an **end-to-end** check too.
- **Detection needs an action.** Networks retransmit; storage systems read another copy; a program may simply refuse the file.
- **Polynomials differ.** CRC-32C uses another polynomial and has hardware support on many processors. Both sides must use the same one.

## 7. Common mistakes

1. **Using a checksum for security.** CRCs and plain hashes stop accidents, not attackers.
2. **Assuming a bigger checksum detects everything.** There is always a collision somewhere; know which patterns your code catches.
3. **Trusting one parity bit** when two flips are plausible.
4. **Comparing MACs with `==`.**
5. **Storing the check beside the data with nothing protecting it** and expecting it to stop deliberate tampering.

## 8. Two real-world examples

**Example 1: The synced folder that slowly rotted.** A small tool copied photos between machines and verified each chunk with a byte sum. Occasionally a chunk arrived with two bytes swapped by a faulty adapter; the sum matched, so the corruption was accepted and spread into backups. The team switched to a CRC per chunk to catch transmission damage and a SHA-256 of each whole file, stored separately, to verify the result.

**Example 2: The webhook anyone could forge.** A service accepted "payment received" messages with a SHA-256 of the body in a header. Anyone could write a fake body and hash it. The fix was an HMAC with a secret shared with the sender, compared using `compare_digest`, plus a timestamp inside the signed data to limit replays.

## 9. Practice

1. Compute by hand, then in code, the 3-bit CRC (polynomial `1011`) of `11010011101100`. Then flip one message bit and show the CRC changes.
2. Find two different 3-byte messages with the same sum-mod-256 checksum but different CRC-32 values.
3. Add the even-parity bit to the 7-bit value `1010111`. Which 8-bit word is sent?
4. Show that Fletcher-16 catches swapping the bytes of `b"hi"` while the plain sum does not.
5. Find the check digit that makes `"7992739871?"` pass Luhn.
6. You download a large file and the website lists its SHA-256. What does a match prove, and what does it not prove?

<details>
<summary>Solutions</summary>

1. ```python
   m = "11010011101100"
   print(format(crc_bits(m), "03b"))
   # 100
   flipped = m[:5] + ("1" if m[5] == "0" else "0") + m[6:]
   print(format(crc_bits(flipped), "03b"))
   # 010
   ```
   By hand: append `000`, then at each leading 1 XOR `1011` underneath until fewer than four significant bits remain.
2. ```python
   p, q = b"\x01\x02\x03", b"\x03\x02\x01"
   print(sum_checksum(p) == sum_checksum(q), zlib.crc32(p) == zlib.crc32(q))
   # True False
   ```
   Any reordering keeps the sum; the CRC depends on position.
3. ```python
   v = "1010111"
   print(v + str(v.count("1") % 2))
   # 10101111
   ```
   There are five 1s, so the parity bit is 1.
4. ```python
   print(sum_checksum(b"hi") == sum_checksum(b"ih"), fletcher16(b"hi") == fletcher16(b"ih"))
   # True False
   ```
5. ```python
   print([d for d in "0123456789" if luhn_ok("7992739871" + d)])
   # ['3']
   ```
   Exactly one digit works.
6. A match shows that your copy is the file that hash was computed from, so the download was not damaged. It does not prove the file is safe or genuine: someone who controlled the website could change both the file and the listed hash. A signature made with a key you already trust addresses that.

</details>

## 10. Check yourself

1. Why does a single parity bit miss two flipped bits?
2. Give two reasons a plain sum is a weak checksum.
3. What does a CRC guarantee that a simple sum does not?
4. Why is a CRC not safe against an attacker?
5. Why is a plain SHA-256 not enough to protect a message in transit, and what fixes it?
6. Why compare MACs with `compare_digest`?
7. What kind of mistake is a check digit designed for?

<details>
<summary>Answers</summary>

1. Two flips change the count of 1s by 0 or 2, so odd or even stays the same.
2. It ignores order, and compensating changes cancel out.
3. Detection of all single-bit errors and all bursts up to its width.
4. It is linear and has no secret, so the message can be adjusted to keep the same CRC.
5. Whoever alters the message can recompute the hash. An HMAC (or a signature) needs a key.
6. So the time taken does not reveal how much of a guessed tag was right.
7. Human typing mistakes such as one wrong digit or many adjacent swaps.

</details>

[Back to Foundations](../README.md)
