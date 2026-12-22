# Serialization Formats: One-Page Summary

## Key facts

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

## Pitfalls

- **Forgetting byte order** in a `struct` format.
- **Reusing a field number** or changing its type.
- **Trusting a length prefix** without checking it against a limit and the buffer.
- **Sending large integers or money as bare JSON numbers** to double-based readers.
- **Splitting CSV with `split(",")`.**
- **Calling `pickle.loads`, `yaml.load` or `eval` on untrusted input.**

## Self-check

- **Why can memory addresses not be saved and reloaded elsewhere?** They point into one process's address space and mean nothing elsewhere.
- **What goes wrong if byte order differs between writer and reader?** Numbers are read wrongly, usually without any error.
- **How does a varint store 300?** As 7-bit groups, low group first, each with a continuation bit: `AC 02`.
- **Why is zigzag needed for negative numbers?** Two's complement negatives have the top bits set, so they would need the maximum length.
- **What does a protobuf field key contain?** The field number and the wire type.
- **Name three rules for evolving a schema safely.** New fields get new numbers and are optional; never reuse a number; never change a type incompatibly; readers skip unknown fields. (Any three.)
- **Name two things JSON cannot represent directly.** Bytes, dates, sets, tuples or non-string keys. (Any two.)
- **Why can large integers be corrupted between systems?** Readers that use doubles are exact only up to 2^53.
- **Why are duplicate keys a risk?** Parsers may pick different values for the same key.
- **Why should CSV be read with a library?** Fields can contain commas, quotes and newlines.
- **Why is `pickle.loads` on data from the internet dangerous?** Loading can execute code chosen by whoever wrote the bytes.
- **Why validate after parsing?** Well-formed text can still have wrong types, ranges or sizes.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Binary Serialization](01-binary-encoding-and-schemas.md) · [Text Formats, Safe Deserialization and Versioning](02-text-formats-safety-and-versioning.md)
