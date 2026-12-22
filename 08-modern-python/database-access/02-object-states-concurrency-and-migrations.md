# Sessions in Depth: Object States, Safe Updates, Loading and Migrations

**Prerequisites:** [database access from Python](01-sqlalchemy-and-database-access.md), [transactions and ACID](../../05-databases/transactions-acid/README.md), [indexes and query plans](../../05-databases/indexes-query-plans/README.md). **You will learn:** what the **session** really tracks (object states, the identity map, flush and expiry), **savepoints**, how to stop **lost updates**, how to choose a **loading strategy**, how to write many rows with **bulk statements** and **upserts**, how to page through big tables, how **migrations** work, and how the **connection pool** behaves. Uses `pip install sqlalchemy`; everything runs on SQLite.

## 1. In plain words

Think of a session as a **shopping basket** at a till. Items you pick up are noted, changes are remembered, and nothing is paid for until you check out (`commit`). Walk away and the basket is emptied (`rollback`).

Three things go wrong for people who do not know what the basket is doing: an object "expires" and cannot be read, two people overwrite each other's change, and a page that was fast with 10 rows crawls with 10,000.

## 2. Setup

```python
from sqlalchemy import ForeignKey, create_engine, event, func, inspect, select, update
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, relationship

class Base(DeclarativeBase):
    pass

class Team(Base):
    __tablename__ = "teams"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(unique=True)
    players: Mapped[list["Player"]] = relationship(back_populates="team", order_by="Player.name")

class Player(Base):
    __tablename__ = "players"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(unique=True)
    score: Mapped[int] = mapped_column(default=0)
    team_id: Mapped[int] = mapped_column(ForeignKey("teams.id"))
    team: Mapped[Team] = relationship(back_populates="players")

engine = create_engine("sqlite://", connect_args={"autocommit": False})   # standard transaction behaviour (Python 3.12+)
Base.metadata.create_all(engine)

with Session(engine) as s, s.begin():
    s.add_all([Team(name="red", players=[Player(name="ana", score=10), Player(name="bo", score=20)]),
               Team(name="blue", players=[Player(name="cy", score=30)])])

statements = []
@event.listens_for(engine, "before_cursor_execute")
def record(conn, cursor, statement, parameters, context, executemany):
    statements.append(statement.split()[0])
```

The `autocommit=False` setting matters: the old default behaviour of `sqlite3` delays `BEGIN` in a way that breaks savepoints.

## 3. The four object states

| State | Meaning |
|-------|---------|
| **transient** | a new Python object the session has never seen |
| **pending** | added to the session, not yet written |
| **persistent** | written (or loaded) and tracked by a session |
| **detached** | has a row, but its session is closed |

```python
def state(obj):
    info = inspect(obj)
    return next(n for n in ("transient", "pending", "persistent", "detached", "deleted") if getattr(info, n))

with Session(engine) as s:
    red = s.scalar(select(Team).where(Team.name == "red"))
    dee = Player(name="dee", team_id=red.id)
    print(state(dee))
    s.add(dee)
    print(state(dee), dee.id)
    s.flush()                        # send the INSERT now, still inside the transaction
    print(state(dee), dee.id is not None)
    s.rollback()
    print(state(dee))
# transient
# pending None
# persistent True
# transient
print(state(red))
# detached
```

**`flush`** sends pending SQL to the database without ending the transaction, so you can read a generated id. **`commit`** flushes and then makes it permanent. Queries **autoflush** first by default, so they see your pending changes.

## 4. Identity map and expiry

Within one session, one row is **one object**:

```python
with Session(engine) as s:
    a = s.scalar(select(Player).where(Player.name == "ana"))
    b = s.get(Player, a.id)
    print(a is b)
# True
```

After `commit`, the session **expires** loaded values, so the next access reloads fresh data. If the session is already closed there is nothing to reload from:

```python
from sqlalchemy.orm.exc import DetachedInstanceError

with Session(engine) as s:
    ana = s.scalar(select(Player).where(Player.name == "ana"))
    ana.score += 1
    s.commit()                        # ana's attributes are now expired
try:
    ana.score
except DetachedInstanceError:
    print("expired and detached: cannot reload")
# expired and detached: cannot reload

with Session(engine, expire_on_commit=False) as s:
    ana = s.scalar(select(Player).where(Player.name == "ana"))
    s.commit()
print(ana.name, ana.score)
# ana 11
```

The usual cures: turn the data into plain values (or a response model) **before** closing, load what you need eagerly, or use `expire_on_commit=False` knowing the values may be stale.

## 5. Savepoints: undo part of a transaction

`begin_nested()` creates a **savepoint**. A failure inside it rolls back to that point, and the outer transaction carries on. It suits "import many rows, skip the bad ones".

```python
from sqlalchemy.exc import IntegrityError

skipped = []
with Session(engine) as s, s.begin():
    blue = s.scalar(select(Team).where(Team.name == "blue"))
    for name in ["eve", "ana", "fay"]:          # "ana" already exists
        try:
            with s.begin_nested():
                s.add(Player(name=name, team_id=blue.id))
        except IntegrityError:
            skipped.append(name)

with Session(engine) as s:
    print(skipped, s.scalars(select(Player.name).order_by(Player.name)).all())
# ['ana'] ['ana', 'bo', 'cy', 'eve', 'fay']
```

## 6. Stopping lost updates

Two users read `score = 11`, each adds 5, each writes 16. One addition has vanished.

```python
def score_of(name):
    with Session(engine) as s:
        return s.scalar(select(Player.score).where(Player.name == name))

s1, s2 = Session(engine), Session(engine)
p1 = s1.scalar(select(Player).where(Player.name == "ana")); v1 = p1.score; s1.commit()
p2 = s2.scalar(select(Player).where(Player.name == "ana")); v2 = p2.score; s2.commit()
p1.score = v1 + 5; s1.commit()          # written from a value read earlier
p2.score = v2 + 5; s2.commit()          # overwrites the first change
s1.close(); s2.close()
print(score_of("ana"))
# 16
```

**Fix A: let the database do the arithmetic.** The read and write become one statement:

```python
for _ in range(2):
    with Session(engine) as s, s.begin():
        s.execute(update(Player).where(Player.name == "ana").values(score=Player.score + 5))
print(score_of("ana"))
# 26
```

Add the rule to the `WHERE` clause and check `rowcount` to make "spend only if you can afford it" safe:

```python
def spend(name, cost):
    with Session(engine) as s, s.begin():
        result = s.execute(update(Player).where(Player.name == name, Player.score >= cost)
                           .values(score=Player.score - cost))
        return result.rowcount == 1

print(spend("ana", 20), spend("ana", 20), score_of("ana"))
# True False 6
```

**Fix B: optimistic locking.** A version column is checked on every update. If someone else changed the row first, you get `StaleDataError` and can reload and retry.

```python
from sqlalchemy.orm.exc import StaleDataError

class Doc(Base):
    __tablename__ = "docs"
    id: Mapped[int] = mapped_column(primary_key=True)
    body: Mapped[str]
    version: Mapped[int] = mapped_column(nullable=False)
    __mapper_args__ = {"version_id_col": version}

Base.metadata.create_all(engine)
with Session(engine) as s, s.begin():
    s.add(Doc(id=1, body="draft"))

first, second = Session(engine, expire_on_commit=False), Session(engine, expire_on_commit=False)
d1 = first.get(Doc, 1); first.commit()
d2 = second.get(Doc, 1); second.commit()
d1.body = "edit by ana"; first.commit()
d2.body = "edit by bo"
try:
    second.commit()
except StaleDataError:
    second.rollback()
    print("conflict: reload and retry")
print(d1.version)
first.close(); second.close()
# conflict: reload and retry
# 2
```

| Approach | Holds a lock? | Best when |
|----------|---------------|-----------|
| Atomic `UPDATE` | only for the statement | the change is a simple expression |
| Version column | no | conflicts are rare, or a person edits for minutes |
| `SELECT ... FOR UPDATE` | until commit | conflicts are common and the logic needs the row (not supported by SQLite) |

## 7. Loading strategies

| Strategy | SQL issued | Suits |
|----------|-----------|-------|
| lazy (default) | one more query per parent, on first access | you rarely touch the relationship |
| `selectinload` | one extra query using `IN (...)` | collections |
| `joinedload` | one query with a `JOIN` | many-to-one, small collections |
| `raiseload` | none: raises instead of loading | catching accidental N+1 |

```python
from sqlalchemy.orm import joinedload, raiseload, selectinload

for label, option in [("selectin", selectinload(Team.players)), ("joined", joinedload(Team.players))]:
    with Session(engine) as s:
        statements.clear()
        teams = s.scalars(select(Team).options(option).order_by(Team.name)).unique().all()
        print(label, len(statements), [(t.name, len(t.players)) for t in teams])
# selectin 2 [('blue', 3), ('red', 2)]
# joined 1 [('blue', 3), ('red', 2)]

from sqlalchemy.exc import InvalidRequestError
with Session(engine) as s:
    team = s.scalars(select(Team).options(raiseload(Team.players))).first()
    try:
        team.players
    except InvalidRequestError:
        print("lazy load blocked")
# lazy load blocked
```

A joined load repeats the parent's columns on every child row, so SQLAlchemy asks for `.unique()`, and large or multiple collections multiply the rows. If you need only a few columns, select those columns and build no objects at all.

## 8. Writing many rows: bulk insert and upsert

Passing a **list of dictionaries** to `insert` sends one statement with many parameter sets. An **upsert** inserts, or updates when a unique value already exists.

```python
from sqlalchemy import insert
from sqlalchemy.dialects.sqlite import insert as sqlite_insert

with Session(engine) as s, s.begin():
    red_id = s.scalar(select(Team.id).where(Team.name == "red"))
    statements.clear()
    s.execute(insert(Player), [{"name": f"p{i:03}", "score": i, "team_id": red_id} for i in range(100)])
    print(statements)
# ['INSERT']

stmt = sqlite_insert(Player).values([{"name": "ana", "score": 100, "team_id": red_id},
                                     {"name": "gus", "score": 7, "team_id": red_id}])
stmt = stmt.on_conflict_do_update(index_elements=[Player.name], set_={"score": stmt.excluded.score})
with Session(engine) as s, s.begin():
    s.execute(stmt)
print(score_of("ana"), score_of("gus"))
# 100 7
```

PostgreSQL has the same idea in its own dialect. Bulk statements skip much of the ORM's per-object work, including some cascades and events.

## 9. Paging through big tables

`OFFSET 100000` makes the database walk past 100,000 rows. **Keyset pagination** remembers the last key seen and asks for what comes after it, which an index can jump to.

```python
def page_after(s, last_id, size):
    return s.execute(select(Player.id, Player.name).where(Player.id > last_id).order_by(Player.id).limit(size)).all()

with Session(engine) as s:
    last, pages, seen = 0, 0, 0
    while rows := page_after(s, last, 40):
        last, pages, seen = rows[-1].id, pages + 1, seen + len(rows)
    print(pages, seen, s.scalar(select(func.count()).select_from(Player)))
# 3 106 106
```

The trade-off: you can go "next" cheaply but cannot jump to page 57.

## 10. Migrations

A **migration** is a numbered change to the schema, applied once, in order. Alembic does this for SQLAlchemy. The core idea fits in a few lines of `sqlite3`:

```python
import sqlite3

MIGRATIONS = [
    "CREATE TABLE users (id INTEGER PRIMARY KEY, fullname TEXT NOT NULL)",
    "ALTER TABLE users ADD COLUMN display_name TEXT",                                  # expand
    "UPDATE users SET display_name = fullname WHERE display_name IS NULL",             # backfill
]

def migrate(conn):
    done = conn.execute("PRAGMA user_version").fetchone()[0]
    for number, sql in enumerate(MIGRATIONS[done:], start=done + 1):
        with conn:                                   # commit, or roll back on error
            conn.execute("BEGIN")
            conn.execute(sql)
            conn.execute(f"PRAGMA user_version = {number}")   # our own integer, never user input
    return done, conn.execute("PRAGMA user_version").fetchone()[0]

db = sqlite3.connect(":memory:", isolation_level=None)
print(migrate(db))
print(migrate(db))
# (0, 3)
# (3, 3)
db.close()
```

Running it twice does nothing the second time. To **rename a column** without downtime, do it in releases: add the new column, write both, backfill, read the new one, stop writing the old, drop it.

## 11. The connection pool

Opening a connection is costly, so the engine keeps a few and lends them out. When all are busy, a request **waits**, then fails.

```python
from sqlalchemy.exc import TimeoutError as PoolTimeout
from sqlalchemy.pool import QueuePool

small = create_engine("sqlite://", poolclass=QueuePool, pool_size=1, max_overflow=0, pool_timeout=0.1)
held = small.connect()
try:
    small.connect()
except PoolTimeout:
    print("pool exhausted")
held.close()
with small.connect():
    print("available again")
# pool exhausted
# available again
```

A leaked session (never closed) holds its connection, and under load this looks like the database "hanging". Across many processes, the total possible connections is processes times (pool size plus overflow).

## 12. What changes in real systems

- Use the production database in integration tests: SQLite differs in types, locking and `FOR UPDATE`.
- Enforce rules with **constraints** (unique, foreign key, check), not only Python checks. SQLite needs `PRAGMA foreign_keys=ON`.
- Retry whole transactions on deadlock or serialisation errors, not single statements.
- `pool_pre_ping=True` replaces connections that the server or network has silently closed.
- Review migrations like code, and know which ones lock a large table.

## 13. Common mistakes

- Reading ORM objects after the session closed.
- Read-modify-write in Python for counters and balances.
- Catching `IntegrityError` and carrying on without rolling back.
- Using `joinedload` on several large collections at once.
- Offset pagination deep into large tables.
- Editing a migration that has already run somewhere: add a new one.

## 14. Two real-world examples

**Example 1: The overwritten profile.** Two support staff edited one customer record, and the second save silently removed the first. A version column turned the silent loss into a "this record changed, reload" message.

**Example 2: The slow export.** A nightly job paged through a large table with `OFFSET`, and each page was slower than the last. Keyset pagination on the primary key made every page cost about the same.

## 15. Practice

1. What state is an object in after `session.delete(obj)` and `flush`, before commit?
2. Write `rename(player_id, new_name)` that returns `False` instead of raising if the name is taken.
3. Write one `UPDATE` that adds 1 to every player in team `blue`, and print how many rows changed.
4. Use a single query to return each team's name and total score, highest first.
5. Why does `commit` expire objects, and when would you turn that off?
6. You must make `users.email` required and unique on a live system with some empty rows. Give the migration steps.

<details>
<summary>Solutions</summary>

1. ```python
   with Session(engine) as s:
       gus = s.scalar(select(Player).where(Player.name == "gus"))
       s.delete(gus)
       s.flush()
       print(state(gus))
       s.rollback()
       print(state(gus))
   # deleted
   # persistent
   ```
2. ```python
   def rename(player_id, new_name):
       try:
           with Session(engine) as s, s.begin():
               s.get(Player, player_id).name = new_name
           return True
       except IntegrityError:
           return False
   with Session(engine) as s:
       ids = dict(s.execute(select(Player.name, Player.id).where(Player.name.in_(["bo", "cy"]))).all())
   print(rename(ids["bo"], "cy"), rename(ids["bo"], "bob"))
   # False True
   ```
3. ```python
   with Session(engine) as s, s.begin():
       blue_ids = select(Team.id).where(Team.name == "blue")
       print(s.execute(update(Player).where(Player.team_id.in_(blue_ids)).values(score=Player.score + 1)).rowcount)
   # 3
   ```
4. ```python
   with Session(engine) as s:
       total = func.sum(Player.score)
       print(s.execute(select(Team.name, total).join(Team.players).group_by(Team.id).order_by(total.desc())).all())
   # [('red', 5077), ('blue', 33)]
   ```
5. So that later reads see what is in the database now, including changes by others and server defaults. Turn it off when you only need to read the values after commit (for example to build a response) and staleness is acceptable.
6. Deploy code that always writes an email; backfill or clean the empty and duplicate rows; create the unique index (using the database's non-blocking option if it has one); then add the `NOT NULL` rule. Each step is a separate migration.

</details>

## 16. Check yourself

1. Name the four main object states.
2. How do `flush` and `commit` differ?
3. What is the identity map?
4. What does a savepoint let you do?
5. How does a version column detect a conflicting write?
6. When is `selectinload` preferable to `joinedload`?
7. Why is keyset pagination faster for deep pages?
8. What happens when every pooled connection is in use?

<details>
<summary>Answers</summary>

1. Transient, pending, persistent and detached (deleted is a further short-lived one).
2. `flush` sends SQL inside the open transaction; `commit` flushes and makes it permanent.
3. The session's record that one primary key corresponds to one object.
4. Roll back part of a transaction while keeping the rest.
5. The update includes the old version in its `WHERE`; if no row matches, someone else changed it.
6. For collections, especially large ones, because it does not multiply parent rows.
7. The index jumps to the last key instead of reading and discarding all earlier rows.
8. The request waits up to the pool timeout, then raises an error.

</details>

[Back to Modern Python](../README.md)
