# Test Design: Fakes, Databases, Command Lines, State and Flakiness

**Prerequisites:** [pytest, mocking and property testing](01-pytest-mocking-and-property-testing.md), [exceptions, logging and testing](../exceptions-logging-testing/README.md), [relational SQL](../../05-databases/relational-sql/README.md). **You will learn:** how to test code that touches **a database, a command line, time, randomness or `async`**; how to keep a **fake** honest with a shared contract test; how Hypothesis can test **sequences of operations**; how to hunt down **flaky** tests; and how to check that your tests would notice a bug. It needs `pip install pytest hypothesis`; the file blocks form one small project and were run with pytest.

## 1. In plain words

A function that only turns inputs into outputs is easy to test. Trouble starts when code reaches out: to a database, the clock, the screen, a network. It is like rehearsing a play: you do not need the real castle, but the door on the stage must open the same way the real one does, or the rehearsal proves nothing.

Ask three things: which part is pure logic (test it with plain values), can the rest be **passed in**, and who checks that the simple stand-in behaves like the real one?

## 2. A fake you can trust: the contract test

A **stub** returns fixed answers, a **mock** records calls, and a **fake** is a small working implementation, such as a dictionary standing in for a database. Fakes make tests readable, but they can drift from reality. A **contract test** runs the same tests against the fake **and** the real thing.

```python
# file: users.py
import sqlite3

class DuplicateEmail(Exception): ...

class MemoryUsers:                                   # the fake
    def __init__(self):
        self.rows = {}

    def add(self, email, name):
        key = email.lower()
        if key in self.rows:
            raise DuplicateEmail(email)
        self.rows[key] = name

    def find(self, email):
        return self.rows.get(email.lower())

class SqliteUsers:                                   # the real one
    SCHEMA = "CREATE TABLE users (email TEXT PRIMARY KEY COLLATE NOCASE, name TEXT NOT NULL)"

    def __init__(self, connection):
        self.db = connection

    def add(self, email, name):
        try:
            self.db.execute("INSERT INTO users VALUES (?, ?)", (email, name))
        except sqlite3.IntegrityError:
            raise DuplicateEmail(email) from None

    def find(self, email):
        row = self.db.execute("SELECT name FROM users WHERE email = ?", (email,)).fetchone()
        return row[0] if row else None
```

A fixture with `params` runs every test that uses it once per parameter:

```python
# file: test_users_contract.py
import sqlite3
import pytest
from users import DuplicateEmail, MemoryUsers, SqliteUsers

@pytest.fixture(params=["memory", "sqlite"])
def users(request):
    if request.param == "memory":
        yield MemoryUsers()
    else:
        connection = sqlite3.connect(":memory:")
        connection.execute(SqliteUsers.SCHEMA)
        yield SqliteUsers(connection)
        connection.close()

def test_unknown_user_is_none(users):
    assert users.find("nobody@example.com") is None

def test_email_is_case_insensitive(users):
    users.add("Ada@Example.com", "Ada")
    assert users.find("ada@example.com") == "Ada"

def test_duplicate_is_rejected(users):
    users.add("ada@example.com", "Ada")
    with pytest.raises(DuplicateEmail):
        users.add("ADA@example.com", "Other")
```

Three tests, two implementations: six results. Delete the `.lower()` calls from the fake and only `memory` runs fail: that is the drift you wanted to catch.

## 3. Sharing a real database without sharing state

Creating a schema for every test gets slow. Create it **once**, run each test inside a transaction, and **roll back**. Every test sees a clean table. Fixtures in `conftest.py` are found automatically by the test files beside it.

```python
# file: conftest.py
import sqlite3
import pytest
from users import SqliteUsers

@pytest.fixture(scope="session")
def database():
    connection = sqlite3.connect(":memory:", isolation_level=None)   # we issue BEGIN and ROLLBACK ourselves
    connection.execute(SqliteUsers.SCHEMA)
    yield connection
    connection.close()

@pytest.fixture
def clean_db(database):
    database.execute("BEGIN")
    yield database
    database.execute("ROLLBACK")
```

```python
# file: test_rollback.py
import pytest
from users import SqliteUsers

@pytest.mark.parametrize("run", [1, 2])
def test_starts_empty_every_time(clean_db, run):
    assert clean_db.execute("SELECT COUNT(*) FROM users").fetchone() == (0,)
    SqliteUsers(clean_db).add("ada@example.com", "Ada")      # would fail on run 2 without the rollback
```

This stops working if the code under test calls `COMMIT` itself. Then use savepoints (as ORMs can), or rebuild the database for those tests. And test against the **same database product** you run: SQLite accepts some things PostgreSQL rejects.

## 4. Testing a command-line tool

Keep `main(argv)` returning an exit code, and tests can call it directly. `capsys` captures what was printed; `tmp_path` supplies a throwaway folder.

```python
# file: wordcount.py
import argparse
import sys
from pathlib import Path

def main(argv=None):
    parser = argparse.ArgumentParser(prog="wordcount")
    parser.add_argument("path", type=Path)
    args = parser.parse_args(argv)
    if not args.path.is_file():
        print(f"wordcount: no such file: {args.path.name}", file=sys.stderr)
        return 1
    print(len(args.path.read_text(encoding="utf-8").split()))
    return 0
```

```python
# file: test_wordcount.py
import subprocess
import sys
from pathlib import Path
import pytest
from wordcount import main

def test_counts_words(tmp_path, capsys):
    target = tmp_path / "a.txt"
    target.write_text("to be or not to be", encoding="utf-8")
    assert main([str(target)]) == 0
    assert capsys.readouterr().out == "6\n"

def test_missing_file(tmp_path, capsys):
    assert main([str(tmp_path / "gone.txt")]) == 1
    captured = capsys.readouterr()
    assert captured.out == ""
    assert "no such file: gone.txt" in captured.err

def test_usage_error():
    with pytest.raises(SystemExit) as stopped:
        main([])
    assert stopped.value.code == 2

def test_end_to_end():                      # one real process proves the wiring; the rest stay in-process
    code = "import wordcount, sys; sys.exit(wordcount.main(['--help']))"
    done = subprocess.run([sys.executable, "-c", code], cwd=Path(__file__).parent,
                          capture_output=True, text=True, timeout=30)
    assert done.returncode == 0
    assert "usage: wordcount" in done.stdout
```

## 5. Time, randomness and `async`

Code that reads the clock or rolls dice gives a different answer each run. Make both **parameters**. For `async` code, a plain test can drive it with `asyncio.run`, so no plugin is needed (plugins such as `pytest-asyncio` are a convenience).

```python
# file: session.py
import asyncio
import random

class Session:
    def __init__(self, clock, lifetime=3600):
        self.clock = clock
        self.expires = clock() + lifetime

    def active(self):
        return self.clock() < self.expires

def pick_winner(names, rng=random):
    return rng.choice(sorted(names))

async def fetch_all(fetch, ids):
    return await asyncio.gather(*(fetch(i) for i in ids))
```

```python
# file: test_session.py
import asyncio
import random
from unittest.mock import AsyncMock
from session import Session, fetch_all, pick_winner

class FakeClock:
    now = 1000.0

    def __call__(self):
        return self.now

def test_session_expires_exactly_on_time():
    clock = FakeClock()
    session = Session(clock, lifetime=60)
    clock.now += 59.9
    assert session.active()
    clock.now = 1060.0
    assert not session.active()                 # the boundary, tested with no sleeping

def test_winner_is_repeatable_with_a_seed():
    names = {"cy", "ada", "bo"}
    first = pick_winner(names, random.Random(7))
    assert first == pick_winner(names, random.Random(7))
    assert first in names

def test_fetch_all_keeps_order():
    async def fetch(i):
        await asyncio.sleep(0 if i == 2 else 0.01)     # finishes out of order
        return i * 10
    assert asyncio.run(fetch_all(fetch, [1, 2])) == [10, 20]

def test_fetch_is_awaited_once_per_id():
    fetch = AsyncMock(return_value="ok")
    assert asyncio.run(fetch_all(fetch, [1, 2, 3])) == ["ok", "ok", "ok"]
    assert fetch.await_count == 3
```

Note the sorted names: iterating a set of strings can give a different order in a new process, so a seed alone would not make the winner repeatable.

## 6. Testing sequences: stateful property tests

Some bugs appear only after a particular **order** of operations. A Hypothesis **rule-based state machine** generates random sequences of calls and compares your object with a simple **model** after each step.

```python
# file: recent.py
class Recent:
    """Remembers the last `size` distinct items, newest first."""
    def __init__(self, size):
        self.size = size
        self.items = []

    def visit(self, item):
        if item in self.items:
            self.items.remove(item)
        self.items.insert(0, item)
        del self.items[self.size:]

    def forget(self, item):
        if item in self.items:
            self.items.remove(item)
```

```python
# file: test_recent_stateful.py
from hypothesis import settings, strategies as st
from hypothesis.stateful import RuleBasedStateMachine, invariant, rule
from recent import Recent

class RecentMachine(RuleBasedStateMachine):
    def __init__(self):
        super().__init__()
        self.real = Recent(size=3)
        self.last = None                       # the model: the latest visit, unless forgotten since

    @rule(item=st.sampled_from("abcde"))       # few values, so repeats happen often
    def visit(self, item):
        self.real.visit(item)
        self.last = item

    @rule(item=st.sampled_from("abcde"))
    def forget(self, item):
        self.real.forget(item)
        if item == self.last:
            self.last = None

    @invariant()
    def never_too_big(self):
        assert len(self.real.items) <= 3

    @invariant()
    def no_duplicates(self):
        assert len(self.real.items) == len(set(self.real.items))

    @invariant()
    def newest_first(self):
        if self.last is not None:
            assert self.real.items[0] == self.last

TestRecent = RecentMachine.TestCase
TestRecent.settings = settings(max_examples=100, stateful_step_count=30, deadline=None)
```

The last invariant is deliberately weak: it checks only the front item, and only while that visit has not been forgotten. State what you are sure of.

Remove the two lines that delete an existing item in `visit` and the machine fails on `no_duplicates`, then shrinks the run to a tiny script like this (abridged):

```text
state = RecentMachine()
state.visit(item='a')
state.visit(item='a')
state.teardown()
```

## 7. Running it all

Save the file blocks above into one folder and run:

```text
$ pytest -q
.................                                                        [100%]
17 passed in 1.09s
```

The whole random search of the state machine counts as one test; `pytest -v` lists every name.

## 8. Flaky tests

A **flaky** test passes and fails without any code change. It usually depends on something it does not control:

| Cause | Symptom | Cure |
|-------|---------|------|
| Shared state (globals, files, database rows) | Passes alone, fails in the full run | Fresh fixtures; roll back |
| Real time or `sleep` | Fails on a slow machine or at midnight | Fake clock; wait for an event, not a duration |
| Unseeded randomness | Fails now and then | Inject a seeded `random.Random` |
| Set or directory ordering | Fails on another machine | Sort before comparing |
| Network | Fails when a service is slow | Fake at the boundary; mark integration tests |
| Floating point | Off by a tiny amount | `pytest.approx` |

To investigate, run the failing test alone (`pytest file.py::name`), then repeat it, then run the file in another order (the `pytest-randomly` plugin shuffles). If it only fails after another test, that other test leaks state.

## 9. Would your tests notice a bug?

Change the code on purpose and see whether a test fails. In `Session.active`, turn `<` into `<=`: `test_session_expires_exactly_on_time` fails, so the boundary is covered. A change that no test notices is a missing test (or dead code). Tools such as `mutmut` automate this **mutation testing**.

For large text output (a rendered report), a **golden test** compares with a stored expected file. It catches every change, including harmless ones, so keep such files small and **read the difference** before accepting it.

## 10. What changes in real systems

- Fast tests run on every commit; slower ones run in [continuous integration](../engineering-workflow/01-ci-docker-pre-commit-and-publishing.md) with real services.
- Another team's API is faked at the HTTP boundary, plus a few contract tests against their sandbox.
- A flaky test is quarantined with an owner and a date, not retried forever.

## 11. Common mistakes

- A fake nobody compares with the real implementation.
- Committing in a test that relies on rollback.
- Testing a command line only through subprocesses (slow) or never through one (wiring untested).
- `time.sleep` to "wait long enough".
- A model in a stateful test that is a copy of the implementation, so both share the same bug.

## 12. Two real-world examples

**Example 1: The fake that was too kind.** A service's tests used an in-memory store that accepted duplicate usernames. The real database had a unique constraint, so sign-up crashed in production on a repeat name. A contract test run against both would have failed on the fake at once.

**Example 2: The Friday failures.** A billing test built "next business day" from the real date and failed only before weekends. Passing the date in made it deterministic, and two explicit cases now cover Friday and Saturday.

## 13. Practice

1. Add `remove(email)` to both user stores and a contract test for it.
2. Test that `main` counts an empty file as `0`.
3. Write a test showing that a `Session` with `lifetime=0` is never active.
4. Write `retry_async(fn, attempts)` which retries on `TimeoutError`, and test it with `AsyncMock`.
5. Add a fixture-free test that `pick_winner` raises `IndexError` for no names.
6. A test passes alone and fails in the full suite. List two likely causes and how to confirm each.

<details>
<summary>Solutions</summary>

1. In the fake, `self.rows.pop(email.lower(), None)`; in the real store, `self.db.execute("DELETE FROM users WHERE email = ?", (email,))`. Then:
   ```python
   def test_remove(users):
       users.add("ada@example.com", "Ada")
       users.remove("ADA@example.com")
       users.remove("ADA@example.com")          # removing twice is harmless
       assert users.find("ada@example.com") is None
   ```
2. ```python
   def test_empty_file(tmp_path, capsys):
       target = tmp_path / "empty.txt"
       target.write_text("", encoding="utf-8")
       assert main([str(target)]) == 0
       assert capsys.readouterr().out == "0\n"
   ```
3. ```python
   def test_zero_lifetime():
       assert not Session(FakeClock(), lifetime=0).active()
   ```
4. ```python
   import asyncio
   from unittest.mock import AsyncMock

   async def retry_async(fn, attempts):
       for n in range(attempts):
           try:
               return await fn()
           except TimeoutError:
               if n == attempts - 1:
                   raise

   def test_retry_async():
       fn = AsyncMock(side_effect=[TimeoutError, "ok"])
       assert asyncio.run(retry_async(fn, 3)) == "ok"
       assert fn.await_count == 2
   ```
5. ```python
   import pytest

   def test_no_names():
       with pytest.raises(IndexError):
           pick_winner([])
   ```
6. Leaked state (a global, cache or database row): run the suspects in pairs to find the test that leaves it behind. Order dependence or a patch never undone: run in reverse or shuffled order, and use `monkeypatch` or `with patch(...)` so changes are reverted.

</details>

## 14. Check yourself

1. How do a stub, a mock and a fake differ?
2. What problem does a contract test solve?
3. How does rolling back a transaction keep tests independent, and when does it fail?
4. How can you test a command-line tool without starting a process?
5. What should you do about code that reads the current time?
6. What can a stateful property test find that single-call properties may miss?
7. Name three causes of flaky tests.
8. What does mutation testing tell you that coverage does not?

<details>
<summary>Answers</summary>

1. A stub gives canned answers, a mock records how it was used, a fake is a simplified working implementation.
2. It keeps a fake behaving like the real implementation by running the same tests on both.
3. Each test's changes are discarded; it fails if the code commits on its own.
4. Give it a `main(argv)` that returns an exit code and use `capsys` for output.
5. Pass the clock or time in, so the test chooses it.
6. Bugs that depend on the order of several operations.
7. Any three of: shared state, real time, randomness, ordering, network, floating point.
8. Whether the tests actually fail when behaviour changes, not merely whether lines ran.

</details>

[Back to Modern Python](../README.md)
