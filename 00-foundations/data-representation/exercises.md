# Data Representation: Exercises

These problems go with the [Data Representation lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
from math import log2, ceil
from collections import Counter
import zlib, random
from itertools import groupby
import heapq
from itertools import count
import numpy as np
import zlib
import random
import hashlib, hmac
from functools import reduce
import json, struct
import base64
import ast

def entropy(probs):
    return sum(p * log2(1 / p) for p in probs if p > 0)

# 1.0
# 0.469
# 0.0808
# 0.0
# 3.0
# 8.0
# 1.75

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
inputs = 2 ** n                                   # all bit strings of length n
shorter = sum(2 ** k for k in range(n))           # all strings of length 0, 1, ..., n-1
# 8 7
# True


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
# 2.24 2.22 3

codes_t = huffman_codes(counts)
bits = huff_encode(sample, codes_t)
# 1904 1190 964
# True
avg_t = len(bits) / len(sample)
# 4.05 4.02 True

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
# [97, 98, 114, 97, 99, 97, 100, (7, 4), 32, (12, 23)]
# True
# 35 10
rep = b"ab" * 20
t2 = lz77_compress(rep)
# [97, 98, (2, 38)] True
rng2 = random.Random(7)
blob = rng2.randbytes(300) + b"hello hello hello hello" + rng2.randbytes(50)
# True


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
# True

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

def parity_bit(data: bytes) -> int:
    return sum(bin(b).count("1") for b in data) % 2           # 1 if the count of 1-bits is odd

msg = b"Hi"
# 0b1001000 0b1101001 0
sent = msg + bytes([parity_bit(msg)])                         # frame = data + parity byte (here the parity of the data)
def parity_ok(frame): return parity_bit(frame) == 0

# True
one = bytearray(sent); one[0] ^= 0b00000100                   # flip one bit
# False
two = bytearray(one); two[1] ^= 0b00000001                    # flip a second bit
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

# 0xc483 0xc583
def adler32(data):
    a, b = 1, 0
    for x in data:
        a = (a + x) % 65521
        b = (b + a) % 65521
    return (b << 16) | a

# True
# 0 0 0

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

a, b = b"\x01\x03", b"\x02\x02"
# True False

x, y = b"pay alice 100", b"pay alice 900"
z = bytes(len(x))                                             # all zero bytes, same length
xor = lambda p, q: bytes(i ^ j for i, j in zip(p, q))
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

r = codeword.copy(); r[0] ^= 1; r[4] ^= 1                     # two flips
# ([1, 1, 1, 1], 4)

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
# [0, 1, 1, 0, 0, 1, 1, 0] ('ok', [1, 0, 1, 1])
r = s.copy(); r[2] ^= 1; print(secded_decode(r))              # one error in the data/parity part
# ('corrected', [1, 0, 1, 1])
r = s.copy(); r[7] ^= 1; print(secded_decode(r))              # the extra parity bit itself flips
# ('corrected', [1, 0, 1, 1])
r = s.copy(); r[0] ^= 1; r[5] ^= 1; print(secded_decode(r))   # two errors
# ('double error detected', None)


def xor_blocks(blocks):
    return bytes(reduce(lambda p, q: p ^ q, column) for column in zip(*blocks))

disks = [b"AAAA", b"BBBB", b"CCCC"]
parity = xor_blocks(disks)
# b'@@@@'
survivors = [disks[0], disks[2], parity]                      # disk 1 has died
recovered = xor_blocks(survivors)
# b'BBBB' True


rec = {"id": 150, "name": "Ada", "score": -3, "tags": ["a", "b"]}
as_json = json.dumps(rec, separators=(",", ":")).encode()
# b'{"id":150,"name":"Ada","score":-3,"tags":["a","b"]}' 51
# b'\x96\x00\xfd\xff'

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

def zigzag(n):                                                # 64-bit signed -> unsigned
    return (n << 1) ^ (n >> 63)

def unzigzag(z):
    return (z >> 1) ^ -(z & 1)

# [0, 1, 2, 3, 4, 127, 126]
# True
minus_one = encode_varint(-1 & (2**64 - 1))                   # -1 as raw 64-bit two's complement
# ffffffffffffffffff01 10 01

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
# 08960112034164611805220161220162 16
# True
# JSON: 51 bytes; protobuf-style: 16 bytes

SCHEMA_V2 = {**SCHEMA_V1, 5: ("email", "str")}                # new field, new number
new_rec = {**rec, "email": "ada@example.com"}
new_wire = encode_msg(SCHEMA_V2, new_rec)

# {'id': 150, 'name': 'Ada', 'score': -3, 'tags': ['a', 'b']}
# {'id': 150, 'name': 'Ada', 'score': -3, 'tags': ['a', 'b']}

SCHEMA_BAD = {**SCHEMA_V1, 3: ("nickname", "str")}            # number 3 reused with a different type
try:
    decode_msg(SCHEMA_BAD, wire)
except ValueError as e:
    print(e)
# field 3: wire type 0 does not match schema

# 00000001 01000000
# (1,) (16777216,)

# 3fb999999999999a (0.1,)
# 3dcccccd (0.10000000149011612,)
# 5 5

# 9007199254740993 9007199254740993
# 9007199254740992.0 True
# {'a': 2}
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
# AP8Q 40

# {'id': 150, 'tags': ['a', 'b']}
try:
    ast.literal_eval("__import__('os').getcwd()")             # a call is not a literal: refused
except ValueError:
    print("refused: not a plain literal")
# refused: not a plain literal
```

</details>

## Problems

### Information, Entropy and Compression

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

### Error Detection, Error Correction and Serialization Formats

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Information, Entropy and Compression](01-information-theory-and-compression.md) · [Error Detection, Error Correction and Serialization Formats](02-error-detection-and-serialization.md)
