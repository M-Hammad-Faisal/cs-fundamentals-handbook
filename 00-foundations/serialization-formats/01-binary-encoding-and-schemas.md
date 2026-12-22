# Binary Serialization: struct, Varints, Schemas and Evolution

**Prerequisites:** [Binary and data representation](../computer-basics/binary-and-data-representation.md) (bits, bytes, hex, two's complement), [Logic gates to an ALU](../computer-architecture/01-logic-gates-to-an-alu.md) (XOR and the endianness section). Standard library only.

## 1. In plain words

An object in memory is a web of pointers into your process's address space. Another machine (or the same program tomorrow) cannot use those addresses. **Serialization** (also *encoding* or *marshalling*) turns the object into a flat sequence of bytes with an agreed layout; **deserialization** rebuilds it. You need it for files, network messages, caches, databases and queues.

Everyday analogy: a shipping label. Both sides must agree on where the address goes and what each box means, or the parcel is useless.

| Family | Examples | Strengths | Weaknesses |
|--------|----------|-----------|------------|
| Text | JSON, CSV, XML, YAML | readable, any language, easy debugging | bigger, slower to parse, awkward numbers and binary |
| Binary, fixed layout | `struct`, C structs | tiny, very fast | brittle: both sides must agree on every byte |
| Binary, self-describing | MessagePack, CBOR | compact, no schema needed | field names still travel with every record |
| Binary with schema | Protocol Buffers, Avro, Thrift | compact, fast, rules for evolving | needs schema and tooling; not readable |

This lesson builds the binary side. Text formats and safety are in [the next lesson](02-text-formats-safety-and-versioning.md).

## 2. The same record, two ways

```python
import json
import struct

rec = {"id": 150, "name": "Ada", "score": -3, "tags": ["a", "b"]}
as_json = json.dumps(rec, separators=(",", ":")).encode()
print(as_json, len(as_json))
# b'{"id":150,"name":"Ada","score":-3,"tags":["a","b"]}' 51
print(struct.pack("<Hh", 150, -3))
# b'\x96\x00\xfd\xff'
```

JSON repeats the field names in every record. The fixed `struct` layout (2-byte unsigned, then 2-byte signed) drops them, but both sides must know the layout by heart. Schema-based binary formats sit in the middle.

## 3. `struct`: fixed layouts and byte order

`struct.pack` converts numbers to bytes using a **format** string. The first character selects byte order: `<` little-endian, `>` big-endian (network order), `=` native order with standard sizes, `@` native order, sizes and padding. For files and networks, always choose `<` or `>`.

```python
print(struct.pack(">I", 1).hex(), struct.pack("<I", 1).hex())
# 00000001 01000000
print(struct.unpack("<I", bytes.fromhex("01000000")), struct.unpack(">I", bytes.fromhex("01000000")))
# (1,) (16777216,)
```

Reading the same four bytes with the wrong order gives 16,777,216 instead of 1, with no error: the classic silent bug. Floats follow IEEE 754: `f` is a 4-byte single, `d` an 8-byte double. The decimal `0.1` has no exact binary form, and single precision rounds it much more coarsely:

```python
print(struct.pack(">d", 0.1).hex(), struct.unpack(">d", struct.pack(">d", 0.1)))
# 3fb999999999999a (0.1,)
print(struct.pack(">f", 0.1).hex(), struct.unpack(">f", struct.pack(">f", 0.1)))
# 3dcccccd (0.10000000149011612,)
print(struct.calcsize("<BI"), struct.calcsize("=BI"))
# 5 5
```

A double round-trips exactly, a float does not. There is no padding with `<` or `=`; with `@` the same format can have a machine-dependent size, another reason to avoid it in stored data.

### Framing several records

A fixed layout cannot hold text of any length. The usual answer is a **length prefix**: say how many bytes follow. It also lets a reader split a stream into messages.

```python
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
print(list(read_frames(stream)))
# [b'hello', b'', b'world']
for bad in (stream[:-1], b"\xff\xff\xff\xff"):
    try:
        list(read_frames(bad))
    except ValueError as e:
        print(e)
# bad length
# bad length
```

The length is a number chosen by the sender, so check it **before** using it.

## 4. Varints and zigzag

Most integers in real data are small, yet a fixed 4- or 8-byte integer always costs full price. A **varint** (as in LEB128 and Protocol Buffers) uses as many bytes as needed: each byte carries **7 bits of payload** plus a top bit meaning "more bytes follow". The **least significant group comes first**.

Worked example: 300 is `100101100` in binary. Split into 7-bit groups from the right: `0000010` and `0101100`. Output the low group first with the continuation bit set (`10101100` = `0xAC`), then the high group (`0x02`). So 300 is `AC 02`.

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

Values below 128 fit in one byte, below 16,384 in two. Negative numbers are a problem: in two's complement `-1` is all ones, so a naive varint needs the maximum length. **Zigzag** encoding interleaves signs, mapping `0, -1, 1, -2, 2` to `0, 1, 2, 3, 4`.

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

The decoder above trusts its input. A real one rejects truncated data (here it would raise `IndexError`) and caps the number of bytes, or a long run of continuation bits builds an enormous integer.

## 5. A tiny Protocol-Buffers-style message format

Protocol Buffers (protobuf) encodes a message as a series of **fields**, each a **key** followed by a **value**. The key is a varint holding `(field_number << 3) | wire_type`. The wire type says how to read (or skip) the value:

| Wire type | Meaning | Used for |
|-----------|---------|----------|
| 0 | varint | integers, booleans, enums |
| 1 | 8 fixed bytes | `double`, `fixed64` |
| 2 | varint length, then bytes | strings, bytes, nested messages |
| 5 | 4 fixed bytes | `float`, `fixed32` |

Field **names never appear on the wire**, only numbers; the schema maps numbers to names. This minimal version supports wire types 0 and 2.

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
print(wire.hex(), len(wire))
# 08960112034164611805220161220162 16
print(decode_msg(SCHEMA_V1, wire) == rec)
# True
print("JSON:", len(as_json), "bytes; protobuf-style:", len(wire), "bytes")
# JSON: 51 bytes; protobuf-style: 16 bytes
```

Reading the hex: `08` is field 1, wire type 0; `9601` is the varint 150; `12 03 416461` is field 2, length 3, `"Ada"`; `18 05` is field 3 with zigzag value 5, which is `-3`; `22 01 61` and `22 01 62` are the two tags. Under a third of the JSON size for this record, and no quotes or braces to scan. Savings shrink when records are mostly long text, since the text itself is the same size either way.

One consequence of "optional means omitted": an empty list and a missing field look identical on the wire.

```python
print(decode_msg(SCHEMA_V1, encode_msg(SCHEMA_V1, {"id": 1, "tags": []})))
# {'id': 1}
```

## 6. Schema evolution

Old and new versions run at the same time: a year-old phone app talks to today's server. Two properties matter:

- **Backward compatible:** new code can read data written by old code.
- **Forward compatible:** old code can read data written by new code.

The wire format gives both if you follow the rules:

1. **Adding a field** with a **new number** is safe. Old readers skip unknown numbers (the wire type says how far). New readers treat a missing field as unset and use a default.
2. **Never reuse a field number**, even for a removed field. Retire it (protobuf has a `reserved` keyword).
3. **Never change a field's type** incompatibly (a string into an integer).
4. Make new fields optional.

```python
SCHEMA_V2 = {**SCHEMA_V1, 5: ("email", "str")}                # new field, new number
new_rec = {**rec, "email": "ada@example.com"}
new_wire = encode_msg(SCHEMA_V2, new_rec)

print(decode_msg(SCHEMA_V1, new_wire))
# {'id': 150, 'name': 'Ada', 'score': -3, 'tags': ['a', 'b']}
print(decode_msg(SCHEMA_V2, wire))
# {'id': 150, 'name': 'Ada', 'score': -3, 'tags': ['a', 'b']}
```

The first line is forward compatibility (the old reader ignores field 5); the second is backward compatibility (the new reader sees no email). Now the forbidden move: `score` is deleted and number 3 is later reused for text.

```python
SCHEMA_BAD = {**SCHEMA_V1, 3: ("nickname", "str")}            # number 3 reused with a different type
try:
    decode_msg(SCHEMA_BAD, wire)
except ValueError as e:
    print(e)
# field 3: wire type 0 does not match schema
SCHEMA_SILENT = {**SCHEMA_V1, 3: ("priority", "uint")}        # reused with the SAME wire type
print(decode_msg(SCHEMA_SILENT, wire)["priority"])
# 5
```

The first mismatch is loud. The second is the dangerous case: an old score of -3 is silently read as priority 5. That is why the rule is absolute.

One limit of this toy: it drops unknown fields. A program that decodes and re-encodes a message would lose them. Real protobuf libraries generally preserve unknown fields in binary form, which matters for services that pass messages on.

## 7. What changes in real systems

- **Schema files** (`.proto` and similar) are the source of truth and code is generated from them.
- **Schema registries** (used with Avro or protobuf in message systems) store every version and tag each message with the id of the schema that wrote it.
- **Version byte.** Fixed layouts have no built-in evolution, so put a version where a reader can see it first.
- **Limits.** Real parsers bound message size and nesting depth.

## 8. Common mistakes

1. **Forgetting byte order** in a `struct` format.
2. **Reusing a field number** or changing its type.
3. **Trusting a length prefix** without checking it against a limit and the buffer.
4. **Encoding negative numbers as plain varints** when zigzag would be far smaller.
5. **Assuming a binary format is secret.** It is only unfamiliar; anyone can decode it.

## 9. Two real-world examples

**Example 1: The app update that reused a field number.** A mobile app and its server exchanged binary messages. A developer removed an old "retry count" integer and reused its number for a new "priority" integer. Older app versions kept sending a retry count, the server read it as a priority, and some users' messages were reordered. Nothing crashed, because the wire types matched. The fix was to reserve the old number, give "priority" a new one, and add a test that replays messages recorded from each released version.

**Example 2: Readings from a small sensor.** A battery-powered sensor sends a reading every few seconds over a slow radio link. Text with field names wasted most of each packet. A fixed little-endian layout with a version byte, and scaled integers instead of floats, fits far more readings per transmission, and the version byte lets the gateway accept old and new devices.

## 10. Practice

1. Encode 1000 and `-1000` as varints (zigzag for the second), then decode `96 01` by hand.
2. Design a message for an order with an id, a customer name and a quantity. Make a **compatible** change adding a coupon code, and show an old reader coping.
3. What are the bytes of `struct.pack(">Hh", 1, -1)`?
4. What is the key byte for field 7 with wire type 2?
5. Decode the bytes `08 2a 12 02 68 69` with `SCHEMA_V1` by hand, then check.
6. A record stores `temperature` as a float `21.5`. Propose a smaller encoding and say what you give up.

<details>
<summary>Solutions</summary>

1. ```python
   print(encode_varint(1000).hex(), encode_varint(zigzag(-1000)).hex())
   # e807 cf0f
   print(decode_varint(bytes.fromhex("9601")))
   # (150, 2)
   ```
   1000 is `1111101000`: low group `1101000` (with the continuation bit `0xE8`), then `0000111` (`0x07`). Zigzag of -1000 is 1999. For `96 01`: `0x96 & 0x7F = 22`, plus `1 << 7 = 128`, giving 150.
2. ```python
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
3. ```python
   print(struct.pack(">Hh", 1, -1).hex())
   # 0001ffff
   ```
4. `(7 << 3) | 2 = 58`.
   ```python
   print(hex((7 << 3) | 2))
   # 0x3a
   ```
5. `08` is field 1 varint, value 42; `12` is field 2 length-delimited, length 2, `hi`.
   ```python
   print(decode_msg(SCHEMA_V1, bytes.fromhex("082a12026869")))
   # {'id': 42, 'name': 'hi'}
   ```
6. Store tenths as a zigzag varint: 215 takes 2 bytes instead of 4. You give up finer precision, and both sides must know the scale.
   ```python
   print(len(struct.pack("<f", 21.5)), len(encode_varint(zigzag(215))))
   # 4 2
   ```

</details>

## 11. Check yourself

1. Why can memory addresses not be saved and reloaded elsewhere?
2. What goes wrong if byte order differs between writer and reader?
3. How does a varint store 300?
4. Why is zigzag needed for negative numbers?
5. What does a protobuf field key contain?
6. Name three rules for evolving a schema safely.
7. Why is reusing a number with the same wire type worse than with a different one?

<details>
<summary>Answers</summary>

1. They point into one process's address space and mean nothing elsewhere.
2. Numbers are read wrongly, usually without any error.
3. As 7-bit groups, low group first, each with a continuation bit: `AC 02`.
4. Two's complement negatives have the top bits set, so they would need the maximum length.
5. The field number and the wire type.
6. New fields get new numbers and are optional; never reuse a number; never change a type incompatibly; readers skip unknown fields. (Any three.)
7. Nothing fails, so wrong meanings spread silently.

</details>

[Back to Foundations](../README.md)
