# Files, Data Formats and Handy Containers

**Prerequisites:** [files, modules and errors](../../00-foundations/python-fundamentals/05-files-modules-errors.md), [strings, lists, dicts and sets](../../00-foundations/python-fundamentals/04-strings-lists-dicts-sets.md), [generators and functional tools](../generators-functional/README.md). **You will learn:** how to handle paths with **`pathlib`**, read and write **text, JSON, CSV and TOML** without corrupting them, **replace a file safely**, work with temporary folders and archives, and pick the right **container or helper** (`Counter`, `deque`, `heapq`, `bisect`, `itertools`, `Decimal`, `hashlib`, `secrets`). Everything is standard library and was run with the outputs shown.

## 1. In plain words

Most scripts do the same chores: find files, read them, reshape the data, write results. The standard library already contains a careful tool for each chore, like a toolbox where every spanner is the right size. Writing your own version (joining paths with `+`, splitting CSV on commas) works until the first awkward input.

All file examples below happen inside a temporary folder, so running this page leaves nothing behind.

## 2. Paths with `pathlib`

A `Path` is an object that knows how paths work. The `/` operator joins parts using the right separator for the operating system.

```python
import tempfile
from pathlib import Path, PurePosixPath

p = PurePosixPath("/srv/data/reports/sales.2026.csv")   # "Pure" paths only manipulate text
print(p.name, p.stem, p.suffix, p.suffixes)
# sales.2026.csv sales.2026 .csv ['.2026', '.csv']
print(p.parent, "|", p.with_suffix(".json").name)
# /srv/data/reports | sales.2026.json
print(p.relative_to("/srv/data"))
# reports/sales.2026.csv

tmp = tempfile.TemporaryDirectory()                     # removed by tmp.cleanup() at the end
root = Path(tmp.name)
(root / "logs" / "2026").mkdir(parents=True, exist_ok=True)
for name in ("logs/app.log", "logs/2026/jan.log", "logs/notes.txt"):
    (root / name).write_text("x\n", encoding="utf-8")

print(sorted(f.name for f in (root / "logs").glob("*.log")))
# ['app.log']
print(sorted(f.relative_to(root).as_posix() for f in root.rglob("*.log")))
# ['logs/2026/jan.log', 'logs/app.log']
print((root / "logs").exists(), (root / "logs").is_dir(), (root / "nope.txt").exists())
# True True False
```

`glob` looks in one folder; `rglob` searches all folders below. Neither promises an order, so **sort** when order matters.

## 3. Text and bytes: always name the encoding

A file holds **bytes**. Text is those bytes decoded with an **encoding**. If you do not name one, the default has depended on the machine in many Python versions (Python 3.15 moves to UTF-8 by default), so say what you mean.

```python
note = root / "note.txt"
note.write_text("café\n", encoding="utf-8")
print(note.read_bytes())
# b'caf\xc3\xa9\n'
print(len(note.read_text(encoding="utf-8").strip()), "characters,", note.stat().st_size, "bytes")
# 4 characters, 6 bytes
print(note.read_bytes().decode("latin-1").strip(), "<- the wrong encoding gives garbage, not an error")
# cafÃ© <- the wrong encoding gives garbage, not an error

with note.open("a", encoding="utf-8") as handle:         # "a" appends; "w" would erase first
    handle.write("second line\n")
with note.open(encoding="utf-8") as handle:
    for number, line in enumerate(handle, start=1):      # one line at a time: fine for huge files
        print(number, line.rstrip("\n"))
# 1 café
# 2 second line
```

## 4. JSON, CSV and TOML

**JSON** is for nested data exchanged between programs. Only a few types exist, so some Python values change shape on the way through:

```python
import json
from datetime import date

data = {"id": 7, "tags": ("a", "b"), 1: None, "ok": True, "city": "Zürich"}
text = json.dumps(data)
print(text)
# {"id": 7, "tags": ["a", "b"], "1": null, "ok": true, "city": "Z\u00fcrich"}
print(json.loads(text))
# {'id': 7, 'tags': ['a', 'b'], '1': None, 'ok': True, 'city': 'Zürich'}
try:
    json.dumps({"when": date(2026, 3, 14)})
except TypeError as error:
    print(error)
# Object of type date is not JSON serializable
print(json.dumps({"when": date(2026, 3, 14)}, default=date.isoformat))
# {"when": "2026-03-14"}
print(json.dumps({"b": 1, "a": "é"}, sort_keys=True, ensure_ascii=False))
# {"a": "é", "b": 1}
```

The tuple came back as a list, and the integer key `1` as the string `"1"`. A round trip is not always the identity.

**CSV** looks trivial and is not: a field may contain commas, quotes or line breaks.

```python
import csv

table = root / "people.csv"
rows = [{"name": "Lovelace, Ada", "note": 'said "hi"'}, {"name": "Bo", "note": "two\nlines"}]
with table.open("w", newline="", encoding="utf-8") as handle:      # newline="" lets csv control line endings
    writer = csv.DictWriter(handle, fieldnames=["name", "note"])
    writer.writeheader()
    writer.writerows(rows)

print(table.read_text(encoding="utf-8").splitlines()[1])
# "Lovelace, Ada","said ""hi"""
with table.open(newline="", encoding="utf-8") as handle:
    back = list(csv.DictReader(handle))
print(back == rows, len(back))
# True 2
print(len('"Lovelace, Ada",x'.split(",")), "pieces from split, but the line has 2 fields")
# 3 pieces from split, but the line has 2 fields
```

Every value read from CSV is a **string**; convert numbers and dates yourself.

**TOML** is for configuration written by people (`pyproject.toml` is one). The standard library reads it, and keeps types:

```python
import tomllib

config = tomllib.loads("""
title = "demo"
[server]
port = 8080
debug = false
hosts = ["a.example", "b.example"]
""")
print(config)
# {'title': 'demo', 'server': {'port': 8080, 'debug': False, 'hosts': ['a.example', 'b.example']}}
```

`tomllib` only reads. To load a file, open it in binary mode: `tomllib.load(handle)` with `open("rb")`.

## 5. Replacing a file safely

Writing straight over a file first empties it. If the program crashes half way, you have half a file. The usual fix: write a **temporary file in the same folder**, then **rename it over** the target in one step with `os.replace`.

```python
import os

def write_atomically(path, text):
    fd, temp_name = tempfile.mkstemp(dir=path.parent, suffix=".tmp")
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as handle:
            handle.write(text)
            handle.flush()
            os.fsync(handle.fileno())        # ask the OS to put the bytes on disk
        os.replace(temp_name, path)          # readers see the old file or the new one
    except BaseException:
        Path(temp_name).unlink(missing_ok=True)
        raise

settings = root / "settings.json"
write_atomically(settings, '{"version": 1}')
try:
    write_atomically(settings, 12345)        # not a str: fails part way through
except TypeError:
    print("write failed; file still says", settings.read_text(encoding="utf-8"))
# write failed; file still says {"version": 1}
print(sorted(f.name for f in root.glob("*.tmp")))
# []
```

The same folder matters, because a rename across different file systems cannot be done in one step. See [file systems](../../06-operating-systems/file-systems-io/README.md) for why `fsync` exists.

## 6. Temporary folders, copying and archives

```python
import shutil
import zipfile

backup = root / "backup"
shutil.copytree(root / "logs", backup)
print(sorted(f.name for f in backup.rglob("*") if f.is_file()))
# ['app.log', 'jan.log', 'notes.txt']

archive = shutil.make_archive(str(root / "logs-archive"), "zip", root_dir=root / "logs")
with zipfile.ZipFile(archive) as bundle:
    print(sorted(n for n in bundle.namelist() if not n.endswith("/")))
# ['2026/jan.log', 'app.log', 'notes.txt']
shutil.rmtree(backup)                        # deletes the whole tree, no undo
print(backup.exists())
# False
```

Treat archives from other people as untrusted: entries can have names that try to escape the target folder, or expand to an enormous size. For `tarfile`, pass `filter="data"` when extracting.

## 7. Containers that save code

```python
from collections import Counter, defaultdict, deque

votes = Counter("abacabad")
print(votes.most_common(2))
# [('a', 4), ('b', 2)]
print(sorted((votes - Counter("aab")).items()), votes["zzz"])
# [('a', 2), ('b', 1), ('c', 1), ('d', 1)] 0

graph = defaultdict(list)                    # a missing key starts as an empty list
for a, b in [("x", "y"), ("x", "z"), ("y", "z")]:
    graph[a].append(b)
print(dict(graph))
# {'x': ['y', 'z'], 'y': ['z']}

recent = deque(maxlen=3)                     # old items fall off the other end
for n in range(6):
    recent.append(n)
print(list(recent))
# [3, 4, 5]
```

A `deque` also adds and removes at **both ends** quickly, whereas `list.pop(0)` shifts every remaining item ([performance](../performance-profiling/README.md)).

`heapq` keeps the smallest item first ([heaps](../../02-data-structures/heaps/README.md)); `bisect` searches a sorted list ([searching](../../03-algorithms/searching/README.md)):

```python
import bisect
import heapq

jobs = []
for priority, name in [(3, "backup"), (1, "alert"), (2, "email")]:
    heapq.heappush(jobs, (priority, name))
print([heapq.heappop(jobs)[1] for _ in range(3)])
# ['alert', 'email', 'backup']
print(heapq.nlargest(2, [5, 1, 9, 3]), heapq.nsmallest(2, [5, 1, 9, 3]))
# [9, 5] [1, 3]

limits, grades = [40, 50, 60, 70], "FDCBA"
print([grades[bisect.bisect_right(limits, score)] for score in (39, 40, 65, 70, 99)])
# ['F', 'D', 'B', 'A', 'A']
```

## 8. `itertools`, exact numbers, hashes and random tokens

`itertools` builds loops lazily, one item at a time:

```python
from itertools import accumulate, batched, chain, combinations, pairwise, product

print(list(chain([1, 2], [3])), list(accumulate([1, 2, 3, 4])))
# [1, 2, 3] [1, 3, 6, 10]
print(list(batched("abcdefg", 3)))
# [('a', 'b', 'c'), ('d', 'e', 'f'), ('g',)]
print(list(pairwise([10, 13, 11])))
# [(10, 13), (13, 11)]
print(["".join(c) for c in combinations("abc", 2)], len(list(product("ab", "xyz"))))
# ['ab', 'ac', 'bc'] 6
```

`Decimal` does decimal arithmetic, which money needs. Build it from **strings**:

```python
from decimal import Decimal, ROUND_HALF_UP

print(0.1 + 0.2, Decimal("0.1") + Decimal("0.2"))
# 0.30000000000000004 0.3
print(round(2.675, 2), Decimal("2.675").quantize(Decimal("0.01"), rounding=ROUND_HALF_UP))
# 2.67 2.68
```

A **hash** is a fingerprint of bytes; `secrets` makes values nobody can guess. `random` is for simulations, never for passwords or tokens.

```python
import hashlib
import random
import secrets

print(hashlib.sha256(b"hello").hexdigest()[:16])
# 2cf24dba5fb0a30e
with note.open("rb") as handle:
    print(hashlib.file_digest(handle, "sha256").hexdigest() == hashlib.sha256(note.read_bytes()).hexdigest())
# True
rng = random.Random(1)
print(rng.sample(range(10), 3) == random.Random(1).sample(range(10), 3))
# True
token = secrets.token_urlsafe(16)
print(len(token), secrets.compare_digest(token, token))
# 22 True
tmp.cleanup()
print(root.exists())
# False
```

A plain SHA-256 is right for spotting changed files, **not** for storing passwords; see [secure Python](../../10-security/threat-modeling/01-threat-modeling-and-secure-python.md).

## 9. What changes in real systems

- Files are often on network or cloud storage, where rename may not be atomic. Check what the storage promises.
- Two processes writing the same file need coordination; atomic replace prevents half files, not lost updates. A database such as [SQLite](../database-access/README.md) solves both.
- Large inputs are **streamed** line by line, not read whole.
- Paths that come from users must be checked: resolve them and confirm they stay inside the intended folder (`is_relative_to`).

## 10. Common mistakes

- Building paths with string `+`, or assuming the current folder is the script's folder (use `Path(__file__).parent`).
- Leaving out `encoding="utf-8"`, or `newline=""` for CSV.
- Splitting CSV on commas, or expecting numbers back from it.
- Overwriting the only copy of a file in place.
- Relying on the order of `glob` or `iterdir`.
- `Decimal(0.1)` instead of `Decimal("0.1")`; `random` for secrets.

## 11. Two real-world examples

**Example 1: The half-written state file.** A background job saved its progress by writing over one JSON file. A restart during a write left the file truncated and the job could not start. Writing to a temporary file and using `os.replace` removed the failure.

**Example 2: The address that broke an import.** An importer split each line on commas. The first customer with a comma in the company name shifted every later column. Switching to `csv.DictReader` fixed it, and a test row with commas and quotes keeps it fixed.

## 12. Practice

1. For `PurePosixPath("/a/b/report.tar.gz")`, print the name, the suffixes and the name without any suffix.
2. Write `[{"n": 1}, {"n": 2}]` as **JSON Lines** (one object per line) into a `StringIO`, read it back and sum `n`.
3. Given the CSV text `item,qty\n"nuts, mixed",2\nrice,5\n`, total the quantities.
4. Keep the three highest of the scores `[12, 80, 45, 99, 3, 67]` without sorting the whole list yourself.
5. Group `["eat", "tea", "tan", "ate", "nat"]` into anagrams.
6. Find which of these byte strings have equal content using hashes: `{"a": b"cat", "b": b"dog", "c": b"cat"}`.

<details>
<summary>Solutions</summary>

1. ```python
   q = PurePosixPath("/a/b/report.tar.gz")
   print(q.name, q.suffixes, q.name.removesuffix("".join(q.suffixes)))
   # report.tar.gz ['.tar', '.gz'] report
   ```
2. ```python
   import io
   buffer = io.StringIO()
   for record in [{"n": 1}, {"n": 2}]:
       buffer.write(json.dumps(record) + "\n")
   buffer.seek(0)
   print(sum(json.loads(line)["n"] for line in buffer))
   # 3
   ```
3. ```python
   source = io.StringIO('item,qty\n"nuts, mixed",2\nrice,5\n')
   print(sum(int(row["qty"]) for row in csv.DictReader(source)))
   # 7
   ```
4. ```python
   print(heapq.nlargest(3, [12, 80, 45, 99, 3, 67]))
   # [99, 80, 67]
   ```
5. ```python
   groups = defaultdict(list)
   for word in ["eat", "tea", "tan", "ate", "nat"]:
       groups["".join(sorted(word))].append(word)
   print(list(groups.values()))
   # [['eat', 'tea', 'ate'], ['tan', 'nat']]
   ```
6. ```python
   same = defaultdict(list)
   for key, content in {"a": b"cat", "b": b"dog", "c": b"cat"}.items():
       same[hashlib.sha256(content).hexdigest()].append(key)
   print([keys for keys in same.values() if len(keys) > 1])
   # [['a', 'c']]
   ```

</details>

## 13. Check yourself

1. Why use `pathlib` instead of joining strings?
2. Why pass `encoding=` when opening text files?
3. Which Python values change type through a JSON round trip?
4. Why is `line.split(",")` wrong for CSV?
5. How does writing a temporary file and renaming it protect data?
6. When is a `deque` better than a list?
7. When do you use `secrets` rather than `random`?

<details>
<summary>Answers</summary>

1. It handles separators and path parts correctly and reads clearly.
2. So the same bytes are read the same way on every machine and Python version.
3. Tuples become lists and non-string keys become strings; dates and sets cannot be encoded without help.
4. Quoted fields may contain commas, quotes and line breaks.
5. The target is only ever replaced by a complete file, so a crash leaves the old version.
6. When adding or removing at the front, or keeping only the last N items.
7. Whenever the value must be unguessable: tokens, passwords, reset links.

</details>

[Back to Modern Python](../README.md)
