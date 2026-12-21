# Error Detection, Error Correction and Serialization Formats

**Prerequisites:** [Binary and data representation](../computer-basics/binary-and-data-representation.md) (bits, bytes, hex), [Logic gates to an ALU](../computer-architecture/01-logic-gates-to-an-alu.md) (XOR and the endianness section). Python basics only; every example uses the standard library.

## 1. In plain words

Data lives a double life. It is **stored and sent as bytes**, and bytes get damaged: a cosmic ray flips a bit in memory, a scratch spoils a disc, a noisy cable garbles a packet. Separately, the objects in your program (a dictionary, a user record) are **not bytes at all** until you turn them into some agreed byte layout so they can be saved or sent.

This lesson has two halves:

- **Part 1, data that survives noise.** Add a little *redundancy* so the receiver can **detect** damage (parity, checksums, CRC) or even **repair** it (Hamming codes, RAID parity).
- **Part 2, turning objects into bytes.** *Serialization* formats (JSON, CSV, `struct`, Protocol Buffers style) and the rules that let old and new programs keep talking to each other.

Everyday analogy for part 1: reading a phone number aloud and adding "that is eleven digits in total". The extra remark carries no new information, but if the listener counts ten they know something was lost. Smarter schemes add enough extra information to say *which* digit went wrong. Analogy for part 2: a shipping label. Both sides must agree on where the address goes and what each box means, or the parcel is useless.

| Tool | Detects | Repairs | Typical cost |
|------|---------|---------|--------------|
| Parity bit | any odd number of flipped bits | no | 1 bit |
| Simple sum / Fletcher / Adler | many errors, but with known blind spots | no | 8 to 32 bits |
| CRC | all short bursts and all single-bit errors (with a good polynomial) | no | 16 to 32 bits |
| Cryptographic hash | any change, even by an attacker (if the hash itself is protected) | no | 256 bits |
| Hamming code | 2 errors (with an extra bit) | 1 error | about log2(n) bits |
| Parity block (RAID) | a lost whole block | yes, if you know which block is gone | one block per group |

## 2. The parity bit

**Parity** counts the 1 bits. With *even parity* you add one extra bit so the total number of 1s is even. The receiver recounts: an odd total means something flipped.

Worked example. The letter `H` is `1001000` (two 1s) and `i` is `1101001` (four 1s). Six 1s is already even, so the parity bit is `0`. Flip any single bit and the count becomes odd, so the receiver notices. Flip two bits and the count is even again, so the damage is invisible.

```python
def parity_bit(data: bytes) -> int:
    return sum(bin(b).count("1") for b in data) % 2           # 1 if the count of 1-bits is odd

msg = b"Hi"
print(bin(msg[0]), bin(msg[1]), parity_bit(msg))
# 0b1001000 0b1101001 0
sent = msg + bytes([parity_bit(msg)])                         # frame = data + parity byte (here the parity of the data)
def parity_ok(frame): return parity_bit(frame) == 0

print(parity_ok(sent))
# True
one = bytearray(sent); one[0] ^= 0b00000100                   # flip one bit
print(parity_ok(bytes(one)))
# False
two = bytearray(one); two[1] ^= 0b00000001                    # flip a second bit
print(parity_ok(bytes(two)))
# True
```

Parity is cheap, but it catches only an **odd** number of flips and tells you nothing about *where*. It is still used where errors are rare and speed matters (some buses, serial links, and as one ingredient of stronger codes below).

## 3. Checksums: add up the bytes

A **checksum** is a small number computed from the data and sent along with it. The simplest one adds all bytes modulo 256.

```python
def sum_checksum(data):
    return sum(data) % 256

print(sum_checksum(b"AB"), sum_checksum(b"BA"))
# 131 131
print(sum_checksum(b"\x01\x03"), sum_checksum(b"\x02\x02"))
# 4 4
```

Both lines show the weakness: a plain sum ignores **order** (`AB` and `BA` collide), and any change that adds to one byte and subtracts from another cancels out (`1,3` and `2,2`). Two compensating errors go unseen.

**Fletcher** and **Adler** fix the order problem by keeping *two* running sums, where the second sum accumulates the first, so a byte's position changes its weight. Adler-32 (used inside zlib and PNG) does the same with the prime 65521.

```python
import zlib

def fletcher16(data):
    s1 = s2 = 0
    for b in data:
        s1 = (s1 + b) % 255
        s2 = (s2 + s1) % 255                                   # the second sum remembers order
    return (s2 << 8) | s1

print(hex(fletcher16(b"AB")), hex(fletcher16(b"BA")))
# 0xc483 0xc583
def adler32(data):
    a, b = 1, 0
    for x in data:
        a = (a + x) % 65521
        b = (b + a) % 65521
    return (b << 16) | a

print(adler32(b"Wikipedia") == zlib.adler32(b"Wikipedia"))
# True
print(fletcher16(b"\x00\xff"), fletcher16(b"\xff\x00"), fletcher16(b"\x00\x00"))
# 0 0 0
```

The last line is a known blind spot: modulo 255, the byte `0xFF` counts as zero, so these three different messages share one checksum. Every checksum compresses data into a few bits, so collisions always exist; the question is **which damage patterns slip through**. For real links, engineers use a CRC instead.

## 4. CRC: division with no carries

A **cyclic redundancy check** treats the message as one huge binary number and takes the **remainder** after dividing by a fixed *polynomial*, using arithmetic where there are no carries (addition is XOR). In effect: shift, and whenever a 1 falls off the end, XOR in the polynomial.

Worked example by hand (3-bit CRC, polynomial `1011`, message `11010011101100`): append three zeros, then repeatedly XOR the polynomial under every leading 1. The remainder left at the end is `100`. The code below does exactly that.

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

The CRC-32 used by Ethernet, ZIP, PNG and gzip does the same on bytes, with the (bit-reversed) polynomial `0xEDB88320`, an initial value of all ones and a final inversion. First the slow bitwise version, then a **table** version that handles a whole byte per step, both checked against `zlib.crc32`.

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
```

Now the claim worth testing: a CRC-32 detects **every** single-bit flip and **every** burst of 32 bits or fewer (a burst is a stretch of damage whose first and last bits are wrong and whose middle can be anything). Test all single flips in a 64-byte message and all bursts of length 2 to 32 at every position:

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

All 512 single flips and all 15,376 bursts were caught. For longer random damage a 32-bit CRC still misses about 1 in 2^32 (roughly 1 in 4 billion), the unavoidable price of a 32-bit tag. Compare the plain sum from section 3 on the same kind of damage:

```python
a, b = b"\x01\x03", b"\x02\x02"
print(sum_checksum(a) == sum_checksum(b), zlib.crc32(a) == zlib.crc32(b))
# True False
```

## 5. Checksum versus cryptographic hash versus HMAC

A CRC defends against **accidents**. It does nothing against an **attacker**, because a CRC is *linear*: for equal-length messages, `crc(x XOR y XOR z) = crc(x) XOR crc(y) XOR crc(z)` (with `z` all zeros). An attacker can therefore compute exactly which extra bits to flip so the CRC stays unchanged.

```python
x, y = b"pay alice 100", b"pay alice 900"
z = bytes(len(x))                                             # all zero bytes, same length
xor = lambda p, q: bytes(i ^ j for i, j in zip(p, q))
print(zlib.crc32(xor(xor(x, y), z)) == zlib.crc32(x) ^ zlib.crc32(y) ^ zlib.crc32(z))
# True
```

A **cryptographic hash** such as SHA-256 is designed so that finding two inputs with the same hash is infeasible, and flipping one input bit changes about half the output bits:

```python
import hashlib, hmac
h1 = int.from_bytes(hashlib.sha256(x).digest(), "big")
h2 = int.from_bytes(hashlib.sha256(y).digest(), "big")
print(hashlib.sha256(x).hexdigest()[:16], len(hashlib.sha256(x).digest()))
# 4fd0e8ada694a406 32
print(bin(h1 ^ h2).count("1"), "of 256 bits differ in SHA-256;", bin(zlib.crc32(x) ^ zlib.crc32(y)).count("1"), "of 32 in CRC-32")
# 135 of 256 bits differ in SHA-256; 13 of 32 in CRC-32
```

But a plain hash is **not** enough against an attacker either: whoever can change the message can simply recompute the hash and replace it. Integrity against an attacker needs a **secret**. An **HMAC** mixes a secret key into the hash, so only someone with the key can produce a valid tag:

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

## 6. Hamming codes: repairing one flipped bit

Detection tells you to ask for a retransmission. Sometimes you cannot ask (RAM, a disc, a deep-space probe), so you want the receiver to **repair** the data. **Hamming(7,4)** stores 4 data bits in a 7-bit codeword using 3 parity bits placed at positions 1, 2 and 4 (the powers of two). Each parity bit covers the positions whose binary index contains that power:

- `p1` (position 1) covers positions 1, 3, 5, 7
- `p2` (position 2) covers positions 2, 3, 6, 7
- `p4` (position 4) covers positions 4, 5, 6, 7

When a bit flips, the parities that now fail form a binary number, the **syndrome**, and that number is **the position of the bad bit**. Analogy: three yes/no questions, each halving the suspects, together point at exactly one of seven positions.

```python
def hamming_encode(d):                                        # d = [d1, d2, d3, d4]
    c = [0] * 8                                               # index 0 unused; positions 1..7
    c[3], c[5], c[6], c[7] = d
    c[1] = c[3] ^ c[5] ^ c[7]
    c[2] = c[3] ^ c[6] ^ c[7]
    c[4] = c[5] ^ c[6] ^ c[7]
    return c[1:]

def hamming_decode(word):
    c = [0] + list(word)
    syndrome = (c[1] ^ c[3] ^ c[5] ^ c[7]) + 2 * (c[2] ^ c[3] ^ c[6] ^ c[7]) + 4 * (c[4] ^ c[5] ^ c[6] ^ c[7])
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

The syndrome equals the corrupted position every time, and the data comes back intact. The same holds for all 16 possible data values (`assert` below runs all 112 cases).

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

**Two errors fool plain Hamming.** The decoder assumes at most one flip, so with two it "repairs" the wrong bit and silently returns bad data:

```python
r = codeword.copy(); r[0] ^= 1; r[4] ^= 1                     # two flips
print(hamming_decode(r))
# ([1, 1, 1, 1], 4)
```

The data should be `[1, 0, 1, 1]`, but we got `[1, 1, 1, 1]` with no warning. The fix is **SECDED** (single error correct, double error detect): add one more bit holding the **overall parity** of the 7 bits. Then:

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
    syndrome = (c[1] ^ c[3] ^ c[5] ^ c[7]) + 2 * (c[2] ^ c[3] ^ c[6] ^ c[7]) + 4 * (c[4] ^ c[5] ^ c[6] ^ c[7])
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
r = s.copy(); r[2] ^= 1; print(secded_decode(r))              # one error in the data/parity part
# ('corrected', [1, 0, 1, 1])
r = s.copy(); r[7] ^= 1; print(secded_decode(r))              # the extra parity bit itself flips
# ('corrected', [1, 0, 1, 1])
r = s.copy(); r[0] ^= 1; r[5] ^= 1; print(secded_decode(r))   # two errors
# ('double error detected', None)
```

## 7. Where redundancy shows up in real systems

- **ECC RAM.** Server memory commonly stores extra bits with every word (for example 8 check bits per 64 data bits) using a SECDED-style code, so a single flipped bit is silently fixed and a double flip raises an error instead of corrupting data.
- **QR codes and CDs: Reed-Solomon.** Hamming works on single bits. **Reed-Solomon** codes treat data as symbols (bytes) and add extra symbols, so they repair whole damaged symbols and therefore bursts. A QR code stays readable with a smudge over part of it, and audio CDs survive scratches, because of this idea (plus interleaving, which spreads a burst across many codewords).
- **RAID parity.** Several disks hold data blocks and one holds their XOR. Any one lost block is the XOR of everything that remains, because `a ^ a = 0`.

```python
from functools import reduce

def xor_blocks(blocks):
    return bytes(reduce(lambda p, q: p ^ q, column) for column in zip(*blocks))

disks = [b"AAAA", b"BBBB", b"CCCC"]
parity = xor_blocks(disks)
print(parity)
# b'@@@@'
survivors = [disks[0], disks[2], parity]                      # disk 1 has died
recovered = xor_blocks(survivors)
print(recovered, recovered == disks[1])
# b'BBBB' True
```

This repairs a **known** lost block (an *erasure*), which is easier than finding an unknown bad one. Real RAID 5 rotates the parity block across disks, and rebuilding a disk means reading all the others, which is why a second failure during a rebuild is the nightmare scenario.

## 8. Serialization: from objects to bytes

An object in memory is a web of pointers into your process's address space. Another machine (or the same program tomorrow) cannot use those addresses. **Serialization** (or *encoding*, *marshalling*) turns the object into a flat sequence of bytes with an agreed layout; **deserialization** rebuilds it. You need it for files, network messages, caches, databases and queues.

| Family | Examples | Strengths | Weaknesses |
|--------|----------|-----------|------------|
| Text | JSON, CSV, XML, YAML | humans can read and edit them; any language; easy debugging | bigger, slower to parse, number and binary handling is awkward |
| Binary, fixed layout | `struct`, C structs | tiny, very fast | brittle: both sides must agree on every byte, order and size |
| Binary, self-describing | MessagePack, CBOR | compact like binary, no schema needed | field names still travel with every record |
| Binary with schema | Protocol Buffers, Avro, Thrift | compact, fast, strong rules for evolving | needs the schema and tooling; not human-readable |

The same record in two encodings shows the size gap that matters at scale:

```python
import json, struct

rec = {"id": 150, "name": "Ada", "score": -3, "tags": ["a", "b"]}
as_json = json.dumps(rec, separators=(",", ":")).encode()
print(as_json, len(as_json))
# b'{"id":150,"name":"Ada","score":-3,"tags":["a","b"]}' 51
print(struct.pack("<Hh", 150, -3))                            # a fixed layout: 2-byte unsigned + 2-byte signed
# b'\x96\x00\xfd\xff'
```

JSON repeats the field names in every record; the fixed `struct` layout drops them but both sides must know the layout by heart. Schema-based binary formats sit in the middle, which the next sections build.

## 9. Varints and zigzag

Most integers in real data are small, yet a fixed 4- or 8-byte integer always costs full price. A **varint** (variable-length integer, as in LEB128 and Protocol Buffers) uses as many bytes as needed: each byte carries **7 bits of payload** plus a top bit meaning "more bytes follow". The **least significant group comes first**.

Worked example: 300 is `100101100` in binary. Split into 7-bit groups from the right: `0000010` and `0101100`. Output the low group first with the continuation bit set (`10101100` = `0xAC`), then the high group (`00000010` = `0x02`). So 300 is `AC 02`.

```python
def encode_varint(n):
    if n < 0:
        raise ValueError("unsigned only")
    out = bytearray()
    while True:
        low = n & 0x7F                                        # next 7 bits
        n >>= 7
        if n:
            out.append(low | 0x80)                            # more bytes follow
        else:
            out.append(low)
            return bytes(out)

def decode_varint(buf, pos=0):
    result = shift = 0
    while True:
        b = buf[pos]
        pos += 1
        result |= (b & 0x7F) << shift
        if not b & 0x80:
            return result, pos                                # value and the position after it
        shift += 7

for n in (0, 1, 127, 128, 300, 16384, 2**32):
    e = encode_varint(n)
    print(n, e.hex(), decode_varint(e))
# 0 00 (0, 1)
# 1 01 (1, 1)
# 127 7f (127, 1)
# 128 8001 (128, 2)
# 300 ac02 (300, 2)
# 16384 808001 (16384, 3)
# 4294967296 8080808010 (4294967296, 5)
```

Values below 128 fit in one byte, below 16,384 in two. Negative numbers are a problem: in two's complement `-1` is all ones, so a naive varint needs the maximum length (10 bytes for 64 bits). **Zigzag** encoding interleaves signs, mapping small magnitudes to small unsigned numbers: `0, -1, 1, -2, 2` become `0, 1, 2, 3, 4`.

```python
def zigzag(n):                                                # 64-bit signed -> unsigned
    return (n << 1) ^ (n >> 63)

def unzigzag(z):
    return (z >> 1) ^ -(z & 1)

print([zigzag(n) for n in (0, -1, 1, -2, 2, -64, 63)])
# [0, 1, 2, 3, 4, 127, 126]
print(all(unzigzag(zigzag(n)) == n for n in range(-1000, 1000)))
# True
minus_one = encode_varint(-1 & (2**64 - 1))                   # -1 as raw 64-bit two's complement
print(minus_one.hex(), len(minus_one), encode_varint(zigzag(-1)).hex())
# ffffffffffffffffff01 10 01
```

## 10. A tiny Protocol-Buffers-style message format

Protocol Buffers (protobuf) encodes a message as a series of **fields**. Each field is a **key** followed by a **value**. The key is a varint holding `(field_number << 3) | wire_type`. The wire type says how to read (or skip) the value:

| Wire type | Meaning | Used for |
|-----------|---------|----------|
| 0 | varint | integers, booleans, enums |
| 1 | 8 fixed bytes | `double`, `fixed64` |
| 2 | length-delimited: varint length, then bytes | strings, bytes, nested messages |
| 5 | 4 fixed bytes | `float`, `fixed32` |

Field **names never appear on the wire**, only numbers; the schema maps numbers to names. Here is a minimal version supporting wire types 0 and 2 (unsigned ints, zigzag signed ints, strings and repeated strings).

```python
VARINT, LEN = 0, 2
WIRE = {"uint": VARINT, "sint": VARINT, "str": LEN, "rep_str": LEN}

SCHEMA_V1 = {1: ("id", "uint"), 2: ("name", "str"), 3: ("score", "sint"), 4: ("tags", "rep_str")}

def encode_msg(schema, obj):
    out = bytearray()
    for num, (name, kind) in schema.items():
        if name not in obj:
            continue                                          # optional field: just omit it
        v = obj[name]
        key = encode_varint((num << 3) | WIRE[kind])
        if kind == "uint":
            out += key + encode_varint(v)
        elif kind == "sint":
            out += key + encode_varint(zigzag(v))
        elif kind == "str":
            b = v.encode()
            out += key + encode_varint(len(b)) + b
        elif kind == "rep_str":
            for s in v:                                       # repeated: one key per element
                b = s.encode()
                out += key + encode_varint(len(b)) + b
    return bytes(out)

def decode_msg(schema, buf):
    obj, pos = {}, 0
    while pos < len(buf):
        key, pos = decode_varint(buf, pos)
        num, wire_type = key >> 3, key & 7
        if wire_type == VARINT:
            raw, pos = decode_varint(buf, pos)
        elif wire_type == LEN:
            n, pos = decode_varint(buf, pos)
            raw = buf[pos:pos + n]
            pos += n
        else:
            raise ValueError(f"unsupported wire type {wire_type}")
        if num not in schema:
            continue                                          # unknown field: skipped safely
        name, kind = schema[num]
        if WIRE[kind] != wire_type:
            raise ValueError(f"field {num}: wire type {wire_type} does not match schema")
        if kind == "uint":
            obj[name] = raw
        elif kind == "sint":
            obj[name] = unzigzag(raw)
        elif kind == "str":
            obj[name] = raw.decode()
        else:
            obj.setdefault(name, []).append(raw.decode())
    return obj

wire = encode_msg(SCHEMA_V1, rec)
print(wire.hex(), len(wire))
# 08960112034164611805220161220162 16
print(decode_msg(SCHEMA_V1, wire) == rec)
# True
print("JSON:", len(as_json), "bytes; protobuf-style:", len(wire), "bytes")
# JSON: 51 bytes; protobuf-style: 16 bytes
```

Reading the hex: `08` is field 1, wire type 0; `9601` is the varint 150; `12 03 416461` is field 2, length 3, `"Ada"`; `18 05` is field 3 with zigzag value 5, which is `-3`; `22 01 61` and `22 01 62` are the two tags. About a third of the JSON size for this record, and also faster to parse because there are no quotes or braces to scan.

## 11. Schema evolution: changing the format without breaking anyone

In real systems old and new versions run at the same time: a phone app that is a year old talks to today's server. Two properties matter:

- **Backward compatible:** new code can read data written by old code.
- **Forward compatible:** old code can read data written by new code.

The wire format gives both for free if you follow the rules:

1. **Adding a field** with a **new number** is safe. Old readers skip numbers they do not know (the wire type tells them how many bytes to skip). New readers treat a missing field as "not set" and use a default.
2. **Never reuse a field number**, even for a removed field. Old data and old readers still attach the old meaning to that number. Retire it (protobuf has a `reserved` keyword for this).
3. **Never change a field's type** in an incompatible way (a string into an integer).
4. Make new fields optional; do not make something required later.

An old reader and a new writer:

```python
SCHEMA_V2 = {**SCHEMA_V1, 5: ("email", "str")}                # new field, new number
new_rec = {**rec, "email": "ada@example.com"}
new_wire = encode_msg(SCHEMA_V2, new_rec)

print(decode_msg(SCHEMA_V1, new_wire))                        # forward: the old reader ignores field 5
# {'id': 150, 'name': 'Ada', 'score': -3, 'tags': ['a', 'b']}
print(decode_msg(SCHEMA_V2, wire))                            # backward: the new reader sees no email
# {'id': 150, 'name': 'Ada', 'score': -3, 'tags': ['a', 'b']}
```

Now the forbidden move: someone deletes `score` and later reuses number 3 for a text field. Old stored data still carries a varint under field 3:

```python
SCHEMA_BAD = {**SCHEMA_V1, 3: ("nickname", "str")}            # number 3 reused with a different type
try:
    decode_msg(SCHEMA_BAD, wire)
except ValueError as e:
    print(e)
# field 3: wire type 0 does not match schema
```

Here the mismatch is loud. If the reused field had the *same* wire type (say a new integer where `score` used to be), nothing would fail: old scores would be silently read as the new meaning. That is the dangerous case, which is why the rule is absolute.

## 12. Floating point and byte order in `struct`

`struct.pack` converts numbers to bytes with an explicit **format**. The first character selects byte order: `<` little-endian, `>` big-endian (network order), `=` native order with standard sizes, `@` native with native sizes and padding. For files and networks, always choose `<` or `>` explicitly. (Endianness is covered in [Logic gates to an ALU](../computer-architecture/01-logic-gates-to-an-alu.md).)

```python
print(struct.pack(">I", 1).hex(), struct.pack("<I", 1).hex())
# 00000001 01000000
print(struct.unpack("<I", bytes.fromhex("01000000")), struct.unpack(">I", bytes.fromhex("01000000")))
# (1,) (16777216,)
```

Reading the same four bytes with the wrong byte order gives 16,777,216 instead of 1, and no error: this is the classic silent bug. Floats follow IEEE 754: `f` is a 4-byte single, `d` an 8-byte double. The decimal `0.1` has no exact binary form, so it is rounded, and the single-precision rounding is much coarser:

```python
print(struct.pack(">d", 0.1).hex(), struct.unpack(">d", struct.pack(">d", 0.1)))
# 3fb999999999999a (0.1,)
print(struct.pack(">f", 0.1).hex(), struct.unpack(">f", struct.pack(">f", 0.1)))
# 3dcccccd (0.10000000149011612,)
print(struct.calcsize("<BI"), struct.calcsize("=BI"))         # no padding with < or =
# 5 5
```

A double round-trips exactly (the same 64 bits come back), a float does not. Note that with `@` the compiler-style padding can make the same format a different size (and the layout machine-dependent), which is another reason to avoid it in stored or transmitted data.

## 13. JSON pitfalls

JSON is everywhere, and it has sharp edges:

- **Big integers.** JSON's grammar allows any digits, but many implementations, JavaScript above all, read every number as an IEEE double. Doubles represent integers exactly only up to 2^53 (9,007,199,254,740,992). Beyond that, neighbours merge. Python's `json` keeps big ints exact, but a JavaScript client in the same system will not. Send big IDs as **strings**.
- **No binary type.** Bytes must be encoded as text, usually Base64, which costs about a third more space.
- **No comments, no trailing commas.** Fine for data, painful for config files (hence JSONC, YAML, TOML).
- **Duplicate keys.** The standard does not say what happens; parsers differ (Python keeps the last). That ambiguity has been a source of security bugs when two components read the same document differently.
- **NaN and Infinity** are not valid JSON, but Python writes them by default.

```python
print(json.dumps(2**53 + 1), json.loads("9007199254740993"))
# 9007199254740993 9007199254740993
print(float(2**53 + 1), float(2**53 + 1) == 2**53)            # what a double-based reader sees
# 9007199254740992.0 True
print(json.loads('{"a": 1, "a": 2}'))                         # duplicate key: last one silently wins here
# {'a': 2}
print(json.dumps(float("nan")))                               # invalid JSON produced by default
# NaN
try:
    json.dumps(float("nan"), allow_nan=False)
except ValueError as e:
    print(e)
# Out of range float values are not JSON compliant: nan
try:
    json.dumps({"payload": b"\x00\xff"})
except TypeError as e:
    print(e)
# Object of type bytes is not JSON serializable
import base64
print(base64.b64encode(b"\x00\xff\x10").decode(), len(base64.b64encode(bytes(30))))
# AP8Q 40
```

Thirty raw bytes become 40 characters in Base64. The 53-bit limit is the same reason money and big database IDs should not travel as bare JSON numbers.

## 14. Security: never deserialize untrusted data with a format that can run code

Some serialization formats describe not just data but **instructions to rebuild objects**. Python's `pickle` is the best-known case: loading a pickle can call arbitrary functions with arbitrary arguments, so `pickle.loads(data_from_a_stranger)` is equivalent to **running the stranger's code on your machine**. The Python documentation warns about this explicitly. (This lesson deliberately does not show an exploit; the lesson is to never put yourself in the position.) The same family of problems exists in other languages: Java native serialization, PHP `unserialize`, and YAML loaders that construct arbitrary objects.

Rules of thumb:

- For anything that crosses a trust boundary (network, uploaded files, cookies, message queues anyone can write to), use a **data-only** format: JSON, Protocol Buffers, MessagePack, CBOR. They produce plain values (numbers, strings, lists, maps), never code.
- Use the safe loader variants (`yaml.safe_load`), and `ast.literal_eval` rather than `eval` for Python literals.
- If you must use `pickle` for your own private data, **authenticate it first** with an HMAC (section 5) and check the tag before loading, so only data you wrote can reach the loader. Prefer not to use it at all.
- Even data-only formats need **limits and validation**: maximum size, maximum nesting depth, expected types and ranges. A tiny message claiming a length of 4 GB should not make your server allocate 4 GB.

```python
import ast
print(ast.literal_eval("{'id': 150, 'tags': ['a', 'b']}"))    # parses literals only; calls nothing
# {'id': 150, 'tags': ['a', 'b']}
try:
    ast.literal_eval("__import__('os').getcwd()")             # a call is not a literal: refused
except ValueError:
    print("refused: not a plain literal")
# refused: not a plain literal
```

## 15. Versioning and compatibility in practice

- **Put a version where you can read it first** (a header field or schema id) for formats without built-in evolution, such as fixed `struct` layouts. The reader then picks the right parsing path.
- **Be liberal in what you accept, strict in what you send.** Ignore unknown fields (as the old reader above did) so that adding a field does not break old clients; do not *write* garbage.
- **Roll out readers before writers.** Deploy the new code that *understands* a new field everywhere before any component starts *producing* it.
- **Keep a compatibility test:** store sample bytes produced by each released version and check that the current code still reads them (backward) and that the previous release can read the newest output (forward).
- **Deprecate, do not delete:** stop writing a field, keep tolerating it on read, and reserve its number.
- **Schema registries** (used with Avro or protobuf in message systems) store every schema version centrally and tag each message with the id of the schema that wrote it.

## 16. Common mistakes

1. **Using a checksum for security.** CRC and plain hashes stop accidents, not attackers. Use HMAC or signatures.
2. **Assuming a bigger checksum detects everything.** There is always a collision somewhere; know which error patterns your code catches (CRC: bursts; sum: very little).
3. **Trusting plain Hamming with two errors.** It silently produces wrong data; add the overall parity bit (SECDED) when double errors matter.
4. **Forgetting byte order.** Always write `<` or `>` in `struct` formats and document the order in your format.
5. **Reusing a field number** (or changing its type) after removing a field.
6. **Sending large integers or money as bare JSON numbers** to JavaScript clients.
7. **Calling `pickle.loads`, `yaml.load` or `eval` on untrusted input.**
8. **Comparing MACs with `==`** instead of `hmac.compare_digest`.
9. **Not bounding sizes** while parsing: a length prefix is an attacker-controlled number.

## 17. Two real-world examples

**Example 1: The synced folder that slowly rotted.** A small tool copied photos between machines and verified each chunk with a simple byte-sum. Occasionally a chunk arrived with two bytes swapped by a faulty network adapter; the sum matched, so the corruption was accepted and spread into backups. The team switched to a CRC per chunk to catch transmission damage and a SHA-256 of each whole file, stored separately, to verify the final result. Each tool did its job: the CRC was cheap and caught line noise early, and the hash caught anything that slipped past and any later change.

**Example 2: The app update that reused a field number.** A mobile app and its server exchanged binary messages. When a developer removed an old "retry count" integer, she reused its field number for a new "priority" integer, thinking nobody would miss the old one. Older app versions still in the wild kept sending a retry count, and the server read it as a priority, so some users' messages were reordered in strange ways. Nothing crashed, because the wire types matched. The fix was to restore the old number as reserved, give "priority" a fresh number, and add a compatibility test that replays messages recorded from each released app version.

## 18. Practice

1. Compute by hand, then in code, the 3-bit CRC (polynomial `x^3 + x + 1`, that is `1011`) of the message `11010011101100`. Then flip one message bit and show the CRC changes.
2. Find two different 3-byte messages with the same plain sum-mod-256 checksum but different CRC-32 values.
3. The received 7-bit Hamming word is `0110001`. Find the error position and the original 4 data bits.
4. Encode 1000 and `-1000` as varints (use zigzag for the second), then decode `96 01` by hand.
5. Design a message for an order with an id, a customer name and a quantity. Then make a **compatible** change that adds a coupon code, and show an old reader coping with new data.
6. With four data blocks and one XOR parity block, lose block 2 and recover it. Then explain why this fails if two blocks are lost.

<details>
<summary>Solutions</summary>

1. ```python
   m = "11010011101100"
   print(format(crc_bits(m), "03b"))
   # 100
   flipped = m[:5] + ("1" if m[5] == "0" else "0") + m[6:]
   print(format(crc_bits(flipped), "03b"))
   # 011
   ```
   By hand: append `000`, then at each leading 1 XOR `1011` underneath, until fewer than four significant bits remain; the leftover is `100`. Receivers recompute the CRC over message plus CRC and expect a zero remainder.
2. ```python
   p, q = b"\x01\x02\x03", b"\x03\x02\x01"
   print(sum_checksum(p) == sum_checksum(q), zlib.crc32(p) == zlib.crc32(q))
   # True False
   ```
   Any reordering keeps the sum; CRC depends on position, so it differs.
3. ```python
   word = [0, 1, 1, 0, 0, 0, 1]
   print(hamming_decode(word))
   # ([1, 0, 1, 1], 6)
   ```
   Checking by hand: `p1` covers positions 1,3,5,7 = 0,1,0,1, parity even, passes (0). `p2` covers 2,3,6,7 = 1,1,0,1, odd, fails (adds 2). `p4` covers 4,5,6,7 = 0,0,0,1, odd, fails (adds 4). Syndrome 2 + 4 = 6, so position 6 is wrong. Fix it to get `0110011`, whose data bits (positions 3, 5, 6, 7) are `1, 0, 1, 1`.
4. ```python
   print(encode_varint(1000).hex(), encode_varint(zigzag(-1000)).hex())
   # e807 cf0f
   print(decode_varint(bytes.fromhex("9601")))
   # (150, 2)
   ```
   1000 is `1111101000`: low group `1101000` (`0x68`, with the continuation bit `0xE8`), then `0000111` (`0x07`). Zigzag of -1000 is 1999, which is `cf 0f`. By hand for `96 01`: `0x96 & 0x7F = 0x16 = 22`, plus `1 << 7 = 128`, giving 150.
5. ```python
   ORDER_V1 = {1: ("order_id", "uint"), 2: ("customer", "str"), 3: ("quantity", "uint")}
   ORDER_V2 = {**ORDER_V1, 4: ("coupon", "str")}              # new number, optional
   order = {"order_id": 77, "customer": "Grace", "quantity": 3}
   new_order = {**order, "coupon": "SPRING"}
   data = encode_msg(ORDER_V2, new_order)
   print(decode_msg(ORDER_V1, data))                          # old reader: ignores the coupon
   # {'order_id': 77, 'customer': 'Grace', 'quantity': 3}
   print(decode_msg(ORDER_V2, encode_msg(ORDER_V1, order)))   # new reader: no coupon is fine
   # {'order_id': 77, 'customer': 'Grace', 'quantity': 3}
   ```
   Adding field 4 as optional is safe both ways. Reusing 3 or changing `quantity` to a string would not be.
6. ```python
   blocks = [b"data", b"more", b"info", b"last"]
   par = xor_blocks(blocks)
   rest = blocks[:2] + blocks[3:] + [par]                     # block index 2 (the third) is lost
   print(xor_blocks(rest))
   # b'info'
   ```
   With one lost block there is one unknown and one equation (XOR of everything is zero), so it can be solved. With two lost blocks there are two unknowns and still one equation, so the data cannot be recovered. Stronger schemes (RAID 6, Reed-Solomon) add more independent parity blocks.

</details>

## 19. Check yourself

1. Why does a single parity bit miss two flipped bits?
2. Give two reasons a plain sum is a weak checksum.
3. What does a CRC guarantee that a simple sum does not, and why is it still not safe against an attacker?
4. Why is a plain SHA-256 hash not enough to protect a message from tampering in transit, and what fixes that?
5. In Hamming(7,4), what does the syndrome tell you, and why can plain Hamming give wrong answers with two errors?
6. How does a varint store 300, and why is zigzag needed for negative numbers?
7. Name three rules for evolving a protobuf-style schema without breaking old readers or writers.
8. Why is `pickle.loads` on data from the internet dangerous, and what should you use instead?

<details>
<summary>Answers</summary>

1. Parity only checks whether the count of 1 bits is odd or even. Two flips change the count by 0 or 2, so the parity is unchanged and the damage looks fine.
2. It ignores order (`AB` equals `BA`), and compensating errors (one byte up, another down) cancel out. It also uses few bits, so many unrelated messages share a value.
3. A good CRC guarantees detection of all single-bit errors and all bursts up to the CRC's width (32 bits for CRC-32), which a sum cannot promise. It is linear and has no secret, so an attacker can adjust the message to keep the CRC unchanged.
4. Whoever can alter the message can recompute the hash and replace it, because the hash needs no secret. An HMAC (or a digital signature) uses a secret key so only key holders can produce a valid tag.
5. The syndrome, read as a binary number, is the position of the flipped bit (0 means no error). The decoder assumes at most one flip; with two it computes a syndrome that points at an innocent position and "corrects" the wrong bit, silently returning bad data. An extra overall parity bit (SECDED) lets it detect the double case.
6. 300 is split into 7-bit groups, low group first, each with a continuation bit: `AC 02`. Negative numbers in two's complement have the top bits all set, so they would always need the maximum length; zigzag maps small negative and positive numbers to small unsigned numbers (0, -1, 1, -2 become 0, 1, 2, 3).
7. Add new fields with new numbers and make them optional; never reuse or renumber a field (reserve removed numbers); never change a field's type incompatibly; make readers skip unknown fields. (Any three of these.)
8. Unpickling can execute arbitrary code chosen by whoever wrote the bytes, so it is remote code execution. Use a data-only format (JSON, protobuf, MessagePack, CBOR), validate sizes and types, and if you must use pickle on your own data, authenticate it with an HMAC before loading.

</details>

[Back to Foundations](../README.md)
