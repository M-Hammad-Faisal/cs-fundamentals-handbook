# Serialization Formats

How to turn objects in memory into bytes that can be stored or sent, and rebuild them later, safely and without breaking older programs.

## Detailed lessons

- [Binary serialization](01-binary-encoding-and-schemas.md): `struct`, byte order, framing, varints, zigzag, a protobuf-style format, schema evolution
- [Text formats, safety and versioning](02-text-formats-safety-and-versioning.md): JSON and CSV pitfalls, safe loading, validation, signing, rollouts

The rest of this page is the concept overview and quick reference.

## 1. The idea

An object in memory is full of addresses that mean nothing outside your process. **Serialization** writes it as a flat run of bytes in an agreed layout; **deserialization** reads it back.

Analogy: flat-packing furniture. You take it apart into a box with instructions, and whoever receives it must follow the same instructions to rebuild it.

```python
import json

user = {"id": 7, "name": "Ada"}
wire = json.dumps(user).encode()
print(wire)
# b'{"id": 7, "name": "Ada"}'
print(json.loads(wire) == user)
# True
```

## 2. Text or binary

| Family | Examples | Choose it when |
|--------|----------|----------------|
| Text | JSON, CSV, XML, YAML | people need to read it, many languages share it |
| Fixed binary | `struct` | the layout is small, stable and speed matters |
| Self-describing binary | MessagePack, CBOR | you want compactness without a schema |
| Schema binary | Protocol Buffers, Avro | high volume, long-lived, evolving data |

## 3. Numbers as bytes

Byte order must be agreed: the same bytes mean different numbers.

```python
data = (258).to_bytes(4, "big")
print(data.hex(), int.from_bytes(data, "big"), int.from_bytes(data, "little"))
# 00000102 258 33619968
```

A **varint** spends one byte on small numbers and more only when needed, and **zigzag** keeps small negative numbers small.

## 4. Schemas and field numbers

In protobuf-style formats only field **numbers** travel, not names. Readers skip numbers they do not know.

## 5. Old and new together

- **Backward compatible:** new code reads old data.
- **Forward compatible:** old code reads new data.

```python
message = {"id": 7, "name": "Ada", "email": "ada@example.com"}
print({k: message[k] for k in ("id", "name")})
# {'id': 7, 'name': 'Ada'}
```

An old reader takes what it knows and ignores the rest. Add fields, never silently change the meaning of one, never reuse a number, and upgrade readers before writers.

## 6. Text format pitfalls

```python
print(json.loads(json.dumps({1: (2, 3)})))
# {'1': [2, 3]}
print(float(2**53 + 1))
# 9007199254740992.0
```

Keys became strings, tuples became lists, and a reader that uses doubles loses precision on big integers.

## 7. Safety and real systems

Loading data must never run code. Do not unpickle untrusted bytes; use data-only formats, limit sizes and validate what you parsed. Serialization is everywhere: web APIs (JSON), service-to-service calls (often protobuf), message queues (often with a schema registry), database files and caches.

## 8. A worked example and how to choose

The same small record, written three ways:

```python
import json
import struct

record = {"id": 300, "temp": -4}
as_text = json.dumps(record, separators=(",", ":")).encode()
fixed = struct.pack("<Ih", record["id"], record["temp"])
tagged = bytes([0x08, 0xAC, 0x02, 0x10, 0x07])
print(len(as_text), len(fixed), len(tagged))
# 20 6 5
print(struct.unpack("<Ih", fixed))
# (300, -4)
```

The text version describes itself. The fixed version is meaningless without the format string. The tagged version is protobuf-style: key `08` (field 1), `AC 02` (the varint 300), key `10` (field 2), `07` (zigzag for -4).

Questions to ask before choosing:

| Question | If yes |
|----------|--------|
| Will people read or edit it by hand? | use a text format |
| Will old and new programs share it for years? | use a schema with explicit evolution rules |
| Is size or parsing speed a measured problem? | consider binary |
| Does it come from someone you do not trust? | data-only format, size limits, validation |
| Must nobody alter it? | add an HMAC or a signature |

Whatever you choose, write the format down, including byte order, text encoding (UTF-8 unless there is a reason not to), units and what a missing field means. Keep a few sample files from each released version and test that current code still reads them.

Words to know:

| Word | Plain meaning |
|------|---------------|
| Schema | a description of the fields and their types |
| Wire format | the exact layout of the bytes that travel |
| Endianness | which byte of a number comes first |
| Length prefix | a count saying how many bytes follow |
| Framing | marking where one message ends and the next begins |
| Tag or key | a small value saying which field comes next |
| Canonical form | one agreed way to write a value, needed before signing or comparing bytes |
| Deprecate | stop writing something while still accepting it on read |

A useful revision exercise: pick any record from a program you wrote, write down its bytes in two formats, then imagine adding a field next year. Ask which of your old readers and writers would still work, and what they would do with the new field.

## 9. Common mistakes

1. Forgetting byte order.
2. Reusing a field number.
3. Sending big IDs or money as bare JSON numbers.
4. Parsing CSV by splitting on commas.
5. Calling `pickle.loads`, `yaml.load` or `eval` on untrusted input.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is serialization? | Turning an in-memory object into bytes that can be stored or sent and rebuilt later. |
| Text or binary? | Text for readability and interchange; binary (often with a schema) for size and speed. |
| What is a varint? | A variable-length integer where small numbers take fewer bytes; used by protobuf. |
| Why zigzag? | It maps small negative numbers to small unsigned numbers. |
| What does a protobuf key hold? | The field number and the wire type. |
| How do you evolve a schema safely? | Add optional fields with new numbers; never reuse a number or change a type incompatibly. |
| Why send big IDs as strings in JSON? | Double-based readers are exact only up to 2^53. |
| Why never unpickle untrusted data? | It can execute arbitrary code; use a data-only format and validate. |

Back to the [part overview](../README.md).
