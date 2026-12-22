# Standard Library Toolbox

Regular expressions, dates and time zones, subprocesses and command-line tools, plus the files, formats and containers that real scripts need. All of it ships with Python: nothing to install.

## Detailed lessons

- [The standard library toolbox](01-regex-datetime-subprocess-argparse.md): `re`, `datetime` and `zoneinfo`, `subprocess`, `argparse`
- [Files, data formats and handy containers](02-files-data-formats-and-containers.md): `pathlib`, JSON, CSV, TOML, safe file replacement, `collections`, `itertools`, `Decimal`, hashes

The rest of this page is the concept overview and quick reference.

## 1. The idea: look before you build

"Batteries included" means Python arrives with a toolbox. A home cook does not forge a knife before making dinner. Before writing a helper, ask whether a module already does it: it will have handled the awkward cases you have not met yet.

| The job | Module |
|---------|--------|
| Find a pattern in text | `re` |
| Dates, times, zones | `datetime`, `zoneinfo` |
| Run another program | `subprocess` |
| Read command-line options | `argparse` |
| Paths, copies, temporary files | `pathlib`, `shutil`, `tempfile` |
| Data formats | `json`, `csv`, `tomllib` |
| Counting, queues, priorities | `collections`, `heapq`, `bisect` |
| Loop building blocks | `itertools`, `functools` |
| Money, fingerprints, tokens | `decimal`, `hashlib`, `secrets` |

## 2. Text patterns with `re`

A regular expression describes the **shape** of text: `\d{4}` means four digits. Use `fullmatch` to validate the whole string and `search` to find something inside it.

```python
import re

ORDER_ID = re.compile(r"ORD-(?P<year>\d{4})-(?P<number>\d+)")

print(bool(ORDER_ID.fullmatch("ORD-2026-17")), bool(ORDER_ID.fullmatch("see ORD-2026-17")))
# True False
print(ORDER_ID.search("see ORD-2026-17 today")["number"])
# 17
```

One surprise: `$` also matches just before a final newline, another reason to prefer `fullmatch` for validation. Do not use a regex to parse HTML or JSON.

## 3. Time: instants and wall clocks

An **instant** is one moment, the same for everyone. A **wall clock reading** depends on where you stand. Store instants in UTC and convert when showing them.

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

meeting = datetime(2026, 7, 1, 12, 0, tzinfo=timezone.utc)
for zone in ("Europe/London", "Asia/Karachi"):
    print(zone, meeting.astimezone(ZoneInfo(zone)).strftime("%H:%M"))
# Europe/London 13:00
# Asia/Karachi 17:00
```

For a **future local appointment** ("09:00 in London every Monday"), keep the local time and the zone name, because the rules for a zone can change before the date arrives.

## 4. Running programs and offering a command line

`subprocess` is how your script calls other programs; `argparse` is how other people call your script. Both deal in a **list of arguments** and an **exit code** (0 means success).

```python
import subprocess, sys

done = subprocess.run([sys.executable, "-c", "import sys; print(sys.argv[1:])", "a b", "; ls"],
                      capture_output=True, text=True, check=True, timeout=10)
print(done.stdout.strip())
# ['a b', '; ls']
```

The `; ls` arrived as ordinary text. With no shell involved, nothing interpreted it.

```python
import argparse

parser = argparse.ArgumentParser(prog="greet")
parser.add_argument("name")
parser.add_argument("--times", type=int, default=1)
args = parser.parse_args(["Ada", "--times", "2"])
print(args.name, args.times)
# Ada 2
```

## 5. Files and formats

Use `Path` objects, name the encoding, and let a parser handle each format.

| Format | Good for | Watch out for |
|--------|----------|---------------|
| Plain text | Logs, notes | Encoding |
| JSON | Data between programs | Few types: tuples become lists, keys become strings |
| CSV | Tables for spreadsheets | Everything is a string; quoting |
| TOML | Configuration people edit | The standard library only reads it |
| `pickle` | Private Python-only caches | **Never** load data you did not create: it can run code |

```python
import json

print(json.loads(json.dumps({1: (2, 3)})))
# {'1': [2, 3]}
```

To change an important file, write a new one beside it and rename it over the old one with `os.replace`, so a crash cannot leave half a file.

## 6. The right container

| You need | Use |
|----------|-----|
| Count things | `Counter` |
| A dict of lists | `defaultdict(list)` |
| A queue, or "the last N" | `deque` |
| Always take the smallest next | `heapq` |
| Find a position in sorted data | `bisect` |

```python
from collections import Counter, deque

words = "to be or not to be".split()
print(Counter(words).most_common(2))
# [('to', 2), ('be', 2)]
last_two = deque(words, maxlen=2)
print(list(last_two))
# ['to', 'be']
```

## 7. When the standard library is not enough

| Need | Common third-party choice |
|------|---------------------------|
| Friendlier HTTP | `httpx`, `requests` |
| Richer command lines | Typer, Click |
| Validating structured data | Pydantic |
| Large tables | [pandas](../data-with-numpy-pandas/README.md) |

Each dependency must be installed, updated and trusted ([packaging](../packaging-tooling/README.md)), so add one for a real reason.

## 8. Common mistakes

- `match` or `search` for validation instead of `fullmatch`.
- Naive datetimes, or storing local times.
- `shell=True` with input from outside; no timeout; ignored exit codes.
- Text files opened without an encoding; CSV split on commas.
- Writing over the only copy of a file.
- `random` used for tokens (use `secrets`); floats used for money (use `Decimal` or whole cents).
- Naming your own file `json.py` or `csv.py`, which hides the real module.

## 9. Where it appears in real systems

Build and deployment scripts, log processing, scheduled jobs, data import and export, and small internal tools. These are often the programs that run unattended, which is why timeouts, exit codes and safe file writes matter.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| When should you use `fullmatch` instead of `match` or `search`? | When the entire string must fit the pattern (validation); `match` only anchors at the start and `search` finds a match anywhere. |
| What do named groups and `re.VERBOSE` buy you? | Readable, self-documenting patterns and results accessed by name instead of position. |
| Why store times in UTC and keep an IANA zone name for display? | UTC is unambiguous and comparable; the zone name lets you apply the right local rules (including DST) when showing a time to a person. |
| Why is "tomorrow at noon" sometimes not 24 hours away? | Daylight saving changes make some days 23 or 25 hours long; wall-clock arithmetic and elapsed-time arithmetic differ. |
| Why pass a list to `subprocess.run`, and what does `check=True` do? | A list bypasses the shell so arguments cannot inject commands; `check=True` raises `CalledProcessError` if the exit code is non-zero. |
| Why name the encoding when opening text? | So the same bytes mean the same text on every machine. |
| How do you replace a file without risking a half-written one? | Write a temporary file in the same folder, then `os.replace` it over the target. |
| Why use the `csv` module? | It handles quoted commas, quotes and line breaks that splitting on commas breaks. |
| Which module for unguessable tokens? | `secrets`, never `random`. |

Back to the [part overview](../README.md).
