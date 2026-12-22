# Serialization Formats: Exercises

These problems go with the [Serialization Formats lesson](README.md). Try each one before opening its solution.

## Problems

### Binary Serialization

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import json
import struct

rec = {"id": 150, "name": "Ada", "score": -3, "tags": ["a", "b"]}
as_json = json.dumps(rec, separators=(",", ":")).encode()
# b'{"id":150,"name":"Ada","score":-3,"tags":["a","b"]}' 51
# b'\x96\x00\xfd\xff'

# 00000001 01000000
# (1,) (16777216,)

# 3fb999999999999a (0.1,)
# 3dcccccd (0.10000000149011612,)
# 5 5

def pack_frame(payload):
    return struct.pack(">I", len(payload)) + payload

def read_frames(buf, limit=1_000_000):
    pos = 0
    while pos < len(buf):
        if pos + 4 > len(buf):
            raise ValueError("truncated header")
        (n,) = struct.unpack_from(">I", buf, pos)
        if n > limit or pos + 4 + n > len(buf):
            raise ValueError("bad length")
        yield buf[pos + 4:pos + 4 + n]
        pos += 4 + n

stream = pack_frame(b"hello") + pack_frame(b"") + pack_frame(b"world")
# [b'hello', b'', b'world']
for bad in (stream[:-1], b"\xff\xff\xff\xff"):
    try:
        list(read_frames(bad))
    except ValueError as e:
        print(e)
# bad length
# bad length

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
            if pos + n > len(buf):
                raise ValueError("truncated field")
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

# {'id': 1}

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
SCHEMA_SILENT = {**SCHEMA_V1, 3: ("priority", "uint")}        # reused with the SAME wire type
# 5
```

</details>

1. Encode 1000 and `-1000` as varints (zigzag for the second), then decode `96 01` by hand.
2. Design a message for an order with an id, a customer name and a quantity. Make a **compatible** change adding a coupon code, and show an old reader coping.
3. What are the bytes of `struct.pack(">Hh", 1, -1)`?
4. What is the key byte for field 7 with wire type 2?
5. Decode the bytes `08 2a 12 02 68 69` with `SCHEMA_V1` by hand, then check.
6. A record stores `temperature` as a float `21.5`. Propose a smaller encoding and say what you give up.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(encode_varint(1000).hex(), encode_varint(zigzag(-1000)).hex())
   # e807 cf0f
   print(decode_varint(bytes.fromhex("9601")))
   # (150, 2)
   ```
   1000 is `1111101000`: low group `1101000` (with the continuation bit `0xE8`), then `0000111` (`0x07`). Zigzag of -1000 is 1999. For `96 01`: `0x96 & 0x7F = 22`, plus `1 << 7 = 128`, giving 150.
2. ```python no-run
   ORDER_V1 = {1: ("order_id", "uint"), 2: ("customer", "str"), 3: ("quantity", "uint")}
   ORDER_V2 = {**ORDER_V1, 4: ("coupon", "str")}              # new number, optional
   order = {"order_id": 77, "customer": "Grace", "quantity": 3}
   new_order = {**order, "coupon": "SPRING"}
   data = encode_msg(ORDER_V2, new_order)
   print(decode_msg(ORDER_V1, data))
   # {'order_id': 77, 'customer': 'Grace', 'quantity': 3}
   print(decode_msg(ORDER_V2, encode_msg(ORDER_V1, order)))
   # {'order_id': 77, 'customer': 'Grace', 'quantity': 3}
   ```
   Reusing 3 or changing `quantity` to a string would not be safe.
3. ```python no-run
   print(struct.pack(">Hh", 1, -1).hex())
   # 0001ffff
   ```
4. `(7 << 3) | 2 = 58`.
   ```python no-run
   print(hex((7 << 3) | 2))
   # 0x3a
   ```
5. `08` is field 1 varint, value 42; `12` is field 2 length-delimited, length 2, `hi`.
   ```python no-run
   print(decode_msg(SCHEMA_V1, bytes.fromhex("082a12026869")))
   # {'id': 42, 'name': 'hi'}
   ```
6. Store tenths as a zigzag varint: 215 takes 2 bytes instead of 4. You give up finer precision, and both sides must know the scale.
   ```python no-run
   print(len(struct.pack("<f", 21.5)), len(encode_varint(zigzag(215))))
   # 4 2
   ```

</details>

### Text Formats, Safe Deserialization and Versioning

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import json
from datetime import date
import base64
import csv
import io
import ast
import hashlib
import hmac

original = {"point": (1, 2), 1: "one", "ratio": 0.5, "none": None}
back = json.loads(json.dumps(original))
# {'point': [1, 2], '1': 'one', 'ratio': 0.5, 'none': None}
# False

def encode_extra(o):
    if isinstance(o, date):
        return {"$date": o.isoformat()}
    raise TypeError(f"cannot encode {type(o).__name__}")

def decode_extra(d):
    return date.fromisoformat(d["$date"]) if d.keys() == {"$date"} else d

text = json.dumps({"born": date(1815, 12, 10)}, default=encode_extra)
# {"born": {"$date": "1815-12-10"}}
# {'born': datetime.date(1815, 12, 10)}

# 9007199254740993 9007199254740993
# 9007199254740992.0 True
# {'a': 2}
# NaN
try:
    json.dumps(float("nan"), allow_nan=False)
except ValueError:
    print("refused: not valid JSON")
# refused: not valid JSON
try:
    json.dumps({"payload": b"\x00\xff"})
except TypeError as e:
    print(e)
# Object of type bytes is not JSON serializable

# AP8Q 40

def no_duplicates(pairs):
    keys = [k for k, _ in pairs]
    if len(keys) != len(set(keys)):
        raise ValueError("duplicate key")
    return dict(pairs)

try:
    json.loads('{"role": "user", "role": "admin"}', object_pairs_hook=no_duplicates)
except ValueError as e:
    print(e)
# duplicate key

log = "".join(json.dumps({"n": i, "msg": "a\nb"}) + "\n" for i in range(3))
# 3 [0, 1, 2]

rows = [["name", "note", "qty"], ["Ada", 'said "hi", left', 3], ["Grace", "two\nlines", 0]]
buf = io.StringIO()
csv.writer(buf).writerows(rows)
# 'name,note,qty\r\nAda,"said ""hi"", left",3\r\nGrace,"two\nlines",0\r\n'
parsed = list(csv.reader(io.StringIO(buf.getvalue(), newline="")))
# ['Ada', 'said "hi", left', '3']
# 3 4
# ['Ada', '"said ""hi""', ' left"', '3']

# {'id': 150, 'tags': ['a', 'b']}
try:
    ast.literal_eval("__import__('os').getcwd()")
except ValueError:
    print("refused: not a plain literal")
# refused: not a plain literal

def load_order(raw, max_bytes=200):
    if len(raw) > max_bytes:
        raise ValueError("too large")
    d = json.loads(raw)
    if not isinstance(d, dict):
        raise ValueError("not an object")
    qty = d.get("qty")
    if type(qty) is not int or not 1 <= qty <= 100:
        raise ValueError("bad qty")
    return {"qty": qty}

for raw in ('{"qty": 3, "admin": true}', '{"qty": true}', '[1]', '{"qty": -5}', '{'):
    try:
        print(load_order(raw))
    except ValueError as e:
        print("rejected:", type(e).__name__)
# {'qty': 3}
# rejected: ValueError
# rejected: ValueError
# rejected: ValueError
# rejected: JSONDecodeError

key = b"server-secret"

def sign(obj):
    body = json.dumps(obj, sort_keys=True, separators=(",", ":")).encode()
    return body, hmac.new(key, body, hashlib.sha256).hexdigest()

def verify(body, tag):
    if not hmac.compare_digest(tag, hmac.new(key, body, hashlib.sha256).hexdigest()):
        raise ValueError("bad signature")
    return json.loads(body)

body, tag = sign({"user": "ada", "role": "user"})
# {'role': 'user', 'user': 'ada'}
try:
    verify(body.replace(b'"user","user"', b'"admin","user"'), tag)
except ValueError as e:
    print(e)
# bad signature

def read_user(raw):
    d = json.loads(raw)
    version = d.get("v", 1)
    if version == 1:                                          # v1 had a single "name"
        first, _, last = d["name"].partition(" ")
        d = {"v": 2, "first": first, "last": last}
    elif version != 2:
        raise ValueError(f"unknown version {version}")
    return d["first"], d["last"]

# ('Ada', 'Lovelace')
# ('Grace', 'Hopper')
```

</details>

1. What does `json.loads(json.dumps({"a": (1,), 2: 3}))` return?
2. Encode 5 bytes in Base64. How long is the result?
3. Write one CSV row containing the field `x,y` and read it back.
4. Why is `ast.literal_eval` safer than `eval`, and is it safe for huge input?
5. A service will add a required `currency` field to orders. Give a safe rollout.
6. A signed token holds `{"role": "user"}`. A user edits it to `admin`. What happens, and what can the user still learn from the token?

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(json.loads(json.dumps({"a": (1,), 2: 3})))
   # {'a': [1], '2': 3}
   ```
2. ```python no-run
   print(base64.b64encode(b"hello"), len(base64.b64encode(b"hello")))
   # b'aGVsbG8=' 8
   ```
   Base64 turns each group of up to 3 bytes into 4 characters.
3. ```python no-run
   out = io.StringIO()
   csv.writer(out).writerow(["x,y", "z"])
   print(repr(out.getvalue()), next(csv.reader(io.StringIO(out.getvalue()))))
   # '"x,y",z\r\n' ['x,y', 'z']
   ```
4. It only builds literals and never calls functions. It is still not proof against hostile input: very large or deeply nested text can exhaust memory or the stack, so limit the size.
5. First deploy readers that accept orders with or without `currency` (using a documented default), then deploy writers that send it, and only after old writers and stored data are handled treat it as required.
6. Verification fails, because the tag no longer matches. The user can still read the contents: signing is not encryption.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Binary Serialization](01-binary-encoding-and-schemas.md) · [Text Formats, Safe Deserialization and Versioning](02-text-formats-safety-and-versioning.md)
