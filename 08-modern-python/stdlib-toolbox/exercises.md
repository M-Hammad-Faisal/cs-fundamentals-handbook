# Standard Library Toolbox: Exercises

These problems go with the [Standard Library Toolbox lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import re
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo
import subprocess, sys
import argparse

def build_parser():
    parser = argparse.ArgumentParser(prog="todo", description="A tiny to-do manager.")
    parser.add_argument("--db", default="todo.json", help="storage file (default: %(default)s)")
    parser.add_argument("-v", "--verbose", action="count", default=0, help="repeat for more detail (-vv)")
    sub = parser.add_subparsers(dest="command", required=True)          # git-style subcommands

    add = sub.add_parser("add", help="add a task")
    add.add_argument("title")
    add.add_argument("--priority", type=int, choices=range(1, 4), default=2, help="1 (high) to 3 (low)")
    add.add_argument("--tag", action="append", default=[], help="repeatable: --tag a --tag b")

    done = sub.add_parser("done", help="mark a task done")
    done.add_argument("task_id", type=int)

    ls = sub.add_parser("list", help="show tasks")
    group = ls.add_mutually_exclusive_group()
    group.add_argument("--open", action="store_true")
    group.add_argument("--done", dest="only_done", action="store_true")
    return parser
```

</details>

## Problems

1. Write a regex that extracts all hashtags (`#word`, letters, digits and underscore) from a tweet, lower-cased and without duplicates (keep first appearance order).
2. Validate a UK-style postcode loosely with `fullmatch` (one or two letters, one or two digits, a space, a digit and two letters). Test it on four valid and four invalid examples.
3. A flight departs `2026-10-24 22:00` in `Asia/Karachi` and lands `2026-10-25 06:30` in `Europe/London` (local times). How long is the flight? (UK clocks go back on 2026-10-25 at 02:00.)
4. Run `git --version` (or `python --version`) with `subprocess.run`, capture the output and handle the case where the program does not exist (`FileNotFoundError`).
5. Add an `export` subcommand to the `todo` parser with a `--format` choice of `json` or `csv`, defaulting to `json`, and test parsing.
6. Explain why `datetime.now()` (naive) is a poor choice for a timestamp stored in a database.

<details>
<summary>Solutions</summary>

1. ```python
   def hashtags(text):
       seen = []
       for tag in re.findall(r"#(\w+)", text):
           tag = tag.lower()
           if tag not in seen:
               seen.append(tag)
       return seen
   print(hashtags("Loving #Python and #python3! #Python #AI_2026"))
   # ['python', 'python3', 'ai_2026']
   ```
2. ```python
   POSTCODE = re.compile(r"[A-Za-z]{1,2}\d{1,2} \d[A-Za-z]{2}")
   good = ["M1 1AE", "SW1 2AA", "EC1 4AB", "B33 8TH"]
   bad = ["", "12345", "M1AE", "SW1 2A"]
   print([bool(POSTCODE.fullmatch(p)) for p in good], [bool(POSTCODE.fullmatch(p)) for p in bad])
   # [True, True, True, True] [False, False, False, False]
   ```
   (Real postcodes have more rules; "loose but safe" is a sensible first filter.)
3. ```python
   depart = datetime(2026, 10, 24, 22, 0, tzinfo=ZoneInfo("Asia/Karachi"))
   arrive = datetime(2026, 10, 25, 6, 30, tzinfo=ZoneInfo("Europe/London"))
   print(arrive.astimezone(timezone.utc) - depart.astimezone(timezone.utc))
   # 13:30:00
   ```
   Convert both to UTC and subtract: Karachi (UTC+5) 22:00 is 17:00 UTC; London at 06:30 on 25 October is already back on GMT (UTC+0), so 06:30 UTC; the flight is 13 hours 30 minutes. (Had you subtracted the naive local clock readings, 22:00 to 06:30, you would get 8.5 hours: wrong.)
4. ```python
   try:
       out = subprocess.run(["git", "--version"], capture_output=True, text=True, check=True, timeout=5)
       print(out.stdout.strip().startswith("git version"))
   except FileNotFoundError:
       print("git is not installed")
   # True
   ```
5. ```python
   parser2 = build_parser()
   sub_actions = [a for a in parser2._actions if isinstance(a, argparse._SubParsersAction)][0]
   export = sub_actions.add_parser("export", help="export tasks")
   export.add_argument("--format", choices=["json", "csv"], default="json")
   print(parser2.parse_args(["export"]).format, parser2.parse_args(["export", "--format", "csv"]).format)
   # json csv
   ```
   (The cleaner way is to add the subparser inside `build_parser`; this shows the idea.)
6. A naive local timestamp does not say which zone it is in, so it cannot be compared across servers or users, and it silently changes meaning when the server's zone or DST rules change. Store aware UTC instants.

</details>

### Files, Data Formats and Handy Containers

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import tempfile
from pathlib import Path, PurePosixPath
import json
from datetime import date
import csv
import tomllib
import os
import shutil
import zipfile
from collections import Counter, defaultdict, deque
import bisect
import heapq
from itertools import accumulate, batched, chain, combinations, pairwise, product
from decimal import Decimal, ROUND_HALF_UP
import hashlib
import random
import secrets

p = PurePosixPath("/srv/data/reports/sales.2026.csv")   # "Pure" paths only manipulate text
# sales.2026.csv sales.2026 .csv ['.2026', '.csv']
# /srv/data/reports | sales.2026.json
# reports/sales.2026.csv

tmp = tempfile.TemporaryDirectory()                     # removed by tmp.cleanup() at the end
root = Path(tmp.name)
(root / "logs" / "2026").mkdir(parents=True, exist_ok=True)
for name in ("logs/app.log", "logs/2026/jan.log", "logs/notes.txt"):
    (root / name).write_text("x\n", encoding="utf-8")

# ['app.log']
# ['logs/2026/jan.log', 'logs/app.log']
# True True False

note = root / "note.txt"
note.write_text("café\n", encoding="utf-8")
# b'caf\xc3\xa9\n'
# 4 characters, 6 bytes
# cafÃ© <- the wrong encoding gives garbage, not an error

with note.open("a", encoding="utf-8") as handle:         # "a" appends; "w" would erase first
    handle.write("second line\n")
with note.open(encoding="utf-8") as handle:
    for number, line in enumerate(handle, start=1):      # one line at a time: fine for huge files
        print(number, line.rstrip("\n"))
# 1 café
# 2 second line

data = {"id": 7, "tags": ("a", "b"), 1: None, "ok": True, "city": "Zürich"}
text = json.dumps(data)
# {"id": 7, "tags": ["a", "b"], "1": null, "ok": true, "city": "Z\u00fcrich"}
# {'id': 7, 'tags': ['a', 'b'], '1': None, 'ok': True, 'city': 'Zürich'}
try:
    json.dumps({"when": date(2026, 3, 14)})
except TypeError as error:
    print(error)
# Object of type date is not JSON serializable
# {"when": "2026-03-14"}
# {"a": "é", "b": 1}

table = root / "people.csv"
rows = [{"name": "Lovelace, Ada", "note": 'said "hi"'}, {"name": "Bo", "note": "two\nlines"}]
with table.open("w", newline="", encoding="utf-8") as handle:      # newline="" lets csv control line endings
    writer = csv.DictWriter(handle, fieldnames=["name", "note"])
    writer.writeheader()
    writer.writerows(rows)

# "Lovelace, Ada","said ""hi"""
with table.open(newline="", encoding="utf-8") as handle:
    back = list(csv.DictReader(handle))
# True 2
# 3 pieces from split, but the line has 2 fields

config = tomllib.loads("""
title = "demo"
[server]
port = 8080
debug = false
hosts = ["a.example", "b.example"]
""")
# {'title': 'demo', 'server': {'port': 8080, 'debug': False, 'hosts': ['a.example', 'b.example']}}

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
# []

backup = root / "backup"
shutil.copytree(root / "logs", backup)
# ['app.log', 'jan.log', 'notes.txt']

archive = shutil.make_archive(str(root / "logs-archive"), "zip", root_dir=root / "logs")
with zipfile.ZipFile(archive) as bundle:
    print(sorted(n for n in bundle.namelist() if not n.endswith("/")))
# ['2026/jan.log', 'app.log', 'notes.txt']
shutil.rmtree(backup)                        # deletes the whole tree, no undo
# False

votes = Counter("abacabad")
# [('a', 4), ('b', 2)]
# [('a', 2), ('b', 1), ('c', 1), ('d', 1)] 0

graph = defaultdict(list)                    # a missing key starts as an empty list
for a, b in [("x", "y"), ("x", "z"), ("y", "z")]:
    graph[a].append(b)
# {'x': ['y', 'z'], 'y': ['z']}

recent = deque(maxlen=3)                     # old items fall off the other end
for n in range(6):
    recent.append(n)
# [3, 4, 5]

jobs = []
for priority, name in [(3, "backup"), (1, "alert"), (2, "email")]:
    heapq.heappush(jobs, (priority, name))
# ['alert', 'email', 'backup']
# [9, 5] [1, 3]

limits, grades = [40, 50, 60, 70], "FDCBA"
# ['F', 'D', 'B', 'A', 'A']

# [1, 2, 3] [1, 3, 6, 10]
# [('a', 'b', 'c'), ('d', 'e', 'f'), ('g',)]
# [(10, 13), (13, 11)]
# ['ab', 'ac', 'bc'] 6

# 0.30000000000000004 0.3
# 2.67 2.68

# 2cf24dba5fb0a30e
with note.open("rb") as handle:
    print(hashlib.file_digest(handle, "sha256").hexdigest() == hashlib.sha256(note.read_bytes()).hexdigest())
# True
rng = random.Random(1)
# True
token = secrets.token_urlsafe(16)
# 22 True
tmp.cleanup()
# False
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [The Standard Library Toolbox](01-regex-datetime-subprocess-argparse.md) · [Files, Data Formats and Handy Containers](02-files-data-formats-and-containers.md)
