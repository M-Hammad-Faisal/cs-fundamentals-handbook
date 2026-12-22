# Text Formats, Safe Deserialization and Versioning

**Prerequisites:** [Binary serialization](01-binary-encoding-and-schemas.md), Python dictionaries, lists and exceptions. Standard library only. HMAC is explained in [Detecting errors](../error-detection-and-correction/01-checksums-and-crc.md).

## 1. In plain words

Text formats such as **JSON** and **CSV** are bytes you can read. That makes them easy to debug and to share between languages, but each has sharp edges: what counts as a number, how to quote a comma, what happens to a type that the format lacks. And any format that can rebuild *arbitrary objects* can be a security hole.

Analogy: a handwritten form. Anyone can read it, but "1,000" may mean a thousand to one reader and one to another unless the rules are agreed.

| Format | Types it has | Good for | Watch out for |
|--------|--------------|----------|---------------|
| JSON | object, array, string, number, boolean, null | APIs, documents | big integers, bytes, dates |
| CSV | text only | tables, spreadsheets | quoting, everything is a string |
| XML / YAML / TOML | varies | documents / configuration | parser features, surprising type guessing |

## 2. JSON: what survives a round trip

JSON has fewer types than Python, so a round trip can change your data without any error.

```python
import json

original = {"point": (1, 2), 1: "one", "ratio": 0.5, "none": None}
back = json.loads(json.dumps(original))
print(back)
# {'point': [1, 2], '1': 'one', 'ratio': 0.5, 'none': None}
print(back == original)
# False
```

The tuple came back as a list, and the integer key `1` came back as the string `"1"`. Dates, sets and custom classes are not supported at all; you choose an encoding and reverse it yourself.

```python
from datetime import date

def encode_extra(o):
    if isinstance(o, date):
        return {"$date": o.isoformat()}
    raise TypeError(f"cannot encode {type(o).__name__}")

def decode_extra(d):
    return date.fromisoformat(d["$date"]) if d.keys() == {"$date"} else d

text = json.dumps({"born": date(1815, 12, 10)}, default=encode_extra)
print(text)
# {"born": {"$date": "1815-12-10"}}
print(json.loads(text, object_hook=decode_extra))
# {'born': datetime.date(1815, 12, 10)}
```

This is a private convention: another program reading the same text sees only an object with an odd key. Write it down.

## 3. JSON pitfalls

- **Big integers.** JSON's grammar allows any digits, but many implementations, JavaScript above all, read every number as an IEEE double, exact for integers only up to 2^53. Send big IDs as **strings**.
- **No binary type.** Bytes must be text, usually Base64, which costs about a third more space.
- **No comments, no trailing commas.** Fine for data, painful for configuration.
- **Duplicate keys.** Behaviour is not reliably defined across parsers (Python keeps the last). Two components reading one document differently has been a source of security bugs.
- **NaN and Infinity** are not valid JSON, but Python writes them by default.

```python
print(json.dumps(2**53 + 1), json.loads("9007199254740993"))
# 9007199254740993 9007199254740993
print(float(2**53 + 1), float(2**53 + 1) == 2**53)
# 9007199254740992.0 True
print(json.loads('{"a": 1, "a": 2}'))
# {'a': 2}
print(json.dumps(float("nan")))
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
import base64

print(base64.b64encode(b"\x00\xff\x10").decode(), len(base64.b64encode(bytes(30))))
# AP8Q 40
```

Python keeps big integers exact, but a double-based reader sees `9007199254740992`. Thirty raw bytes become 40 characters in Base64.

A strict loader can reject duplicate keys:

```python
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
```

### JSON Lines

To stream many records, put one JSON document per line. A reader can process them one at a time, and a new record is just an append.

```python
log = "".join(json.dumps({"n": i, "msg": "a\nb"}) + "\n" for i in range(3))
print(len(log.splitlines()), [json.loads(line)["n"] for line in log.splitlines()])
# 3 [0, 1, 2]
```

This works because JSON escapes newlines inside strings.

## 4. CSV

CSV looks trivial: values separated by commas. It is not, because values may contain commas, quotes and newlines.

```python
import csv
import io

rows = [["name", "note", "qty"], ["Ada", 'said "hi", left', 3], ["Grace", "two\nlines", 0]]
buf = io.StringIO()
csv.writer(buf).writerows(rows)
print(repr(buf.getvalue()))
# 'name,note,qty\r\nAda,"said ""hi"", left",3\r\nGrace,"two\nlines",0\r\n'
parsed = list(csv.reader(io.StringIO(buf.getvalue(), newline="")))
print(parsed[1])
# ['Ada', 'said "hi", left', '3']
print(len(parsed), len(buf.getvalue().splitlines()))
# 3 4
print(buf.getvalue().split("\r\n")[1].split(","))
# ['Ada', '"said ""hi""', ' left"', '3']
```

Use the `csv` module: it quotes and unquotes correctly. Splitting on commas or lines breaks (3 rows but 4 lines, and a torn field). Note that `3` came back as the string `'3'`: CSV has no types, so the reader must know them. When opening files, pass `newline=""` as the module's documentation asks. Spreadsheet programs may treat a cell starting with `=` as a formula, so be careful when exporting text that strangers typed.

## 5. Security: never deserialize untrusted data with a format that can run code

Some formats describe not just data but **instructions to rebuild objects**. Python's `pickle` is the best-known case: loading a pickle can call arbitrary functions, so `pickle.loads(data_from_a_stranger)` is equivalent to **running the stranger's code on your machine**. The Python documentation warns about this explicitly. (This lesson deliberately shows no exploit.) Similar problems exist elsewhere: Java native serialization, PHP `unserialize`, and YAML loaders that construct arbitrary objects.

Rules of thumb:

- Across a trust boundary (network, uploads, cookies, queues others can write to), use a **data-only** format: JSON, Protocol Buffers, MessagePack, CBOR.
- Use safe loader variants (`yaml.safe_load`), and `ast.literal_eval` rather than `eval` for Python literals.
- If you must use `pickle` for your own private data, **authenticate it** with an HMAC and check the tag before loading. Prefer not to use it.
- Even data-only formats need **limits and validation**: size, nesting depth, types and ranges.

```python
import ast

print(ast.literal_eval("{'id': 150, 'tags': ['a', 'b']}"))
# {'id': 150, 'tags': ['a', 'b']}
try:
    ast.literal_eval("__import__('os').getcwd()")
except ValueError:
    print("refused: not a plain literal")
# refused: not a plain literal
```

### Validate after parsing

A successful parse only means the text was well formed, not that it is what you expected.

```python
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
```

`type(qty) is not int` matters: `True` is an instance of `int` in Python. The function returns only the fields it checked, so the extra `admin` does not travel further.

### Signing data you hand out

```python
import hashlib
import hmac

key = b"server-secret"

def sign(obj):
    body = json.dumps(obj, sort_keys=True, separators=(",", ":")).encode()
    return body, hmac.new(key, body, hashlib.sha256).hexdigest()

def verify(body, tag):
    if not hmac.compare_digest(tag, hmac.new(key, body, hashlib.sha256).hexdigest()):
        raise ValueError("bad signature")
    return json.loads(body)

body, tag = sign({"user": "ada", "role": "user"})
print(verify(body, tag))
# {'role': 'user', 'user': 'ada'}
try:
    verify(body.replace(b'"user","user"', b'"admin","user"'), tag)
except ValueError as e:
    print(e)
# bad signature
```

Sign and verify the **exact bytes**, and parse only after the check passes. Signing does not hide the content.

## 6. Versioning and compatibility in practice

- **Put a version where you can read it first** for formats without built-in evolution.
- **Ignore unknown fields** on read (where that is safe), and write only what the current schema defines.
- **Roll out readers before writers:** deploy code that *understands* a field everywhere before anything *produces* it.
- **Keep a compatibility test:** store sample bytes from each released version and check that current code still reads them, and that the previous release reads the newest output.
- **Deprecate, do not delete:** stop writing a field, keep tolerating it on read, and do not reuse its name or number.

A reader that upgrades old records on the way in keeps the rest of the program simple:

```python
def read_user(raw):
    d = json.loads(raw)
    version = d.get("v", 1)
    if version == 1:                                          # v1 had a single "name"
        first, _, last = d["name"].partition(" ")
        d = {"v": 2, "first": first, "last": last}
    elif version != 2:
        raise ValueError(f"unknown version {version}")
    return d["first"], d["last"]

print(read_user('{"name": "Ada Lovelace"}'))
# ('Ada', 'Lovelace')
print(read_user('{"v": 2, "first": "Grace", "last": "Hopper", "extra": 1}'))
# ('Grace', 'Hopper')
```

## 7. What changes in real systems

- **APIs** publish a schema (for example OpenAPI or JSON Schema) and validate requests against it.
- **Compression** often shrinks repeated JSON field names well, so measure before moving to binary for size alone.
- **Dates and times** travel as ISO 8601 strings with a time zone, or as numbers with a stated unit.
- **Money** travels as an integer in the smallest unit or a decimal string, not a binary float.

## 8. Common mistakes

1. **Sending large integers or money as bare JSON numbers** to double-based readers.
2. **Splitting CSV with `split(",")`.**
3. **Calling `pickle.loads`, `yaml.load` or `eval` on untrusted input.**
4. **Assuming parsed means valid.**
5. **Assuming a round trip preserves types.**
6. **Producing a new field before every reader can handle it.**

## 9. Two real-world examples

**Example 1: Two identifiers that became one.** A backend returned 64-bit record ids as JSON numbers. A browser page showed the right data for small ids, but for large ones two different records appeared to share an id, and "delete" hit the wrong one. The fix was to send ids as strings.

**Example 2: The cache that trusted its contents.** An application stored pickled objects in a shared cache. A review pointed out that anyone able to write to the cache could run code inside the application. The team moved to JSON with a version field and validation, which also meant a deploy no longer broke on objects pickled by the old code.

## 10. Practice

1. What does `json.loads(json.dumps({"a": (1,), 2: 3}))` return?
2. Encode 5 bytes in Base64. How long is the result?
3. Write one CSV row containing the field `x,y` and read it back.
4. Why is `ast.literal_eval` safer than `eval`, and is it safe for huge input?
5. A service will add a required `currency` field to orders. Give a safe rollout.
6. A signed token holds `{"role": "user"}`. A user edits it to `admin`. What happens, and what can the user still learn from the token?

<details>
<summary>Solutions</summary>

1. ```python
   print(json.loads(json.dumps({"a": (1,), 2: 3})))
   # {'a': [1], '2': 3}
   ```
2. ```python
   print(base64.b64encode(b"hello"), len(base64.b64encode(b"hello")))
   # b'aGVsbG8=' 8
   ```
   Base64 turns each group of up to 3 bytes into 4 characters.
3. ```python
   out = io.StringIO()
   csv.writer(out).writerow(["x,y", "z"])
   print(repr(out.getvalue()), next(csv.reader(io.StringIO(out.getvalue()))))
   # '"x,y",z\r\n' ['x,y', 'z']
   ```
4. It only builds literals and never calls functions. It is still not proof against hostile input: very large or deeply nested text can exhaust memory or the stack, so limit the size.
5. First deploy readers that accept orders with or without `currency` (using a documented default), then deploy writers that send it, and only after old writers and stored data are handled treat it as required.
6. Verification fails, because the tag no longer matches. The user can still read the contents: signing is not encryption.

</details>

## 11. Check yourself

1. Name two things JSON cannot represent directly.
2. Why can large integers be corrupted between systems?
3. Why are duplicate keys a risk?
4. Why should CSV be read with a library?
5. Why is `pickle.loads` on data from the internet dangerous?
6. Why validate after parsing?
7. Why roll out readers before writers?

<details>
<summary>Answers</summary>

1. Bytes, dates, sets, tuples or non-string keys. (Any two.)
2. Readers that use doubles are exact only up to 2^53.
3. Parsers may pick different values for the same key.
4. Fields can contain commas, quotes and newlines.
5. Loading can execute code chosen by whoever wrote the bytes.
6. Well-formed text can still have wrong types, ranges or sizes.
7. So that nothing receives data it cannot understand.

</details>

[Back to Foundations](../README.md)
