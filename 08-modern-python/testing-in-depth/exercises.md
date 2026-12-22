# Testing in Depth: Exercises

These problems go with the [Testing in Depth lesson](README.md). Try each one before opening its solution.

## Problems

1. Add a parametrized test for `parse_money` covering `"$1,000"`, `".5"` and `"1e2"`. What does your implementation return for each, and are those the results you want?
2. Write a fixture `db` using `sqlite3.connect(":memory:")` that creates a `users` table, yields the connection and closes it afterwards, and a test that inserts and reads a row.
3. Test `send_with_retry` so that `time.sleep` (if you add a back-off) is never really called: how would you do it by injection and by `monkeypatch`?
4. Write a Hypothesis property for `apply_discount`: for any non-negative price and percent in range, the result is at most the price and never negative.
5. Find a property for a function `unique(xs)` that removes duplicates while keeping order.
6. Why is `Mock(spec=Cart)` safer than `Mock()`?

<details>
<summary>Setup: the <code>pricing.py</code> module from the lesson (the solutions import it)</summary>

```python
# file: pricing.py
from decimal import Decimal, ROUND_HALF_UP

def parse_money(text: str) -> Decimal:
    """'$12.50' -> Decimal('12.50'); raises ValueError for anything that is not money."""
    cleaned = text.strip().lstrip("$").replace(",", "")
    try:
        value = Decimal(cleaned)
    except Exception:
        raise ValueError(f"not a money amount: {text!r}") from None
    if value < 0:
        raise ValueError("money cannot be negative")
    return value.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

def apply_discount(price: Decimal, percent: int) -> Decimal:
    if not 0 <= percent <= 100:
        raise ValueError("percent must be between 0 and 100")
    return (price * (100 - percent) / 100).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
```

</details>

<details>
<summary>Solutions</summary>

**1.**
```python
# file: test_exercise_1.py
import pytest
from decimal import Decimal
from pricing import parse_money
@pytest.mark.parametrize("text, expected", [("$1,000", "1000.00"), (".5", "0.50"), ("1e2", "100.00")])
def test_more_money_formats(text, expected):
    assert parse_money(text) == Decimal(expected)
```
All three pass: `"1e2"` is accepted as 100 because `Decimal` understands scientific notation. If you do not want that, tighten the parser with a regular expression; the test documents the decision.

**2.**
```python
# file: test_exercise_2.py
import sqlite3, pytest
@pytest.fixture
def db():
    conn = sqlite3.connect(":memory:")
    conn.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)")
    yield conn
    conn.close()
def test_insert_and_read(db):
    db.execute("INSERT INTO users (name) VALUES (?)", ("ada",))
    assert db.execute("SELECT name FROM users").fetchone() == ("ada",)
```

**3.** By injection: give `send_with_retry` a `sleep=time.sleep` parameter and pass `lambda s: None` in tests. By `monkeypatch`: `monkeypatch.setattr("notifier.time.sleep", lambda s: None)` (the module must `import time`). Injection is simpler and needs no knowledge of the module's imports.

**4.**
```python
# file: test_exercise_4.py
from decimal import Decimal
from hypothesis import given, strategies as st
from pricing import apply_discount
@given(st.decimals(min_value=0, max_value=10**6, places=2), st.integers(0, 100))
def test_discount_bounds(price, percent):
    result = apply_discount(price, percent)
    assert Decimal(0) <= result <= price
```

**5.** For example: the result has no duplicates (`len(set(r)) == len(r)`), every element of `r` is in `xs`, every element of `xs` is in `r`, and the elements appear in the same order as their first occurrence in `xs` (compare with a slow reference implementation).

**6.** `Mock(spec=Cart)` only allows attributes and methods that `Cart` really has, so a misspelt method or a call that no longer exists raises `AttributeError` instead of silently passing.

</details>

### Test Design

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import sqlite3
import pytest
from users import DuplicateEmail, MemoryUsers, SqliteUsers
from users import SqliteUsers
import argparse
import sys
from pathlib import Path
import subprocess
from wordcount import main
import asyncio
import random
from unittest.mock import AsyncMock
from session import Session, fetch_all, pick_winner
from hypothesis import settings, strategies as st
from hypothesis.stateful import RuleBasedStateMachine, invariant, rule
from recent import Recent

# file: users.py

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

# file: test_users_contract.py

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

# file: conftest.py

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

# file: test_rollback.py

@pytest.mark.parametrize("run", [1, 2])
def test_starts_empty_every_time(clean_db, run):
    assert clean_db.execute("SELECT COUNT(*) FROM users").fetchone() == (0,)
    SqliteUsers(clean_db).add("ada@example.com", "Ada")      # would fail on run 2 without the rollback

# file: wordcount.py

def main(argv=None):
    parser = argparse.ArgumentParser(prog="wordcount")
    parser.add_argument("path", type=Path)
    args = parser.parse_args(argv)
    if not args.path.is_file():
        print(f"wordcount: no such file: {args.path.name}", file=sys.stderr)
        return 1
    print(len(args.path.read_text(encoding="utf-8").split()))
    return 0

# file: test_wordcount.py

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

# file: session.py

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

# file: test_session.py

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

# file: test_recent_stateful.py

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

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Testing in Depth](01-pytest-mocking-and-property-testing.md) · [Test Design](02-test-design-and-hard-to-test-code.md)
