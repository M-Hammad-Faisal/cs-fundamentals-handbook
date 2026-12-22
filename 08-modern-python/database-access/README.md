# Database Access

From sqlite3 to the SQLAlchemy ORM, sessions, relationships and the N+1 problem.

## Detailed lessons

- [Database access from Python](01-sqlalchemy-and-database-access.md): the DB-API, models and sessions, `select()`, the N+1 problem, repositories and FastAPI
- [Sessions in depth](02-object-states-concurrency-and-migrations.md): object states, savepoints, lost updates, loading strategies, bulk writes, pagination, migrations and pooling

The rest of this page is the concept overview and quick reference.

## 1. Two worlds that must be joined

A relational database holds **tables and rows** and speaks SQL. A Python program holds **objects**. Data access code is the translator between them. For SQL itself, start with [relational SQL](../../05-databases/relational-sql/README.md).

| Level | You write | You get back | Like |
|-------|-----------|--------------|------|
| Driver (DB-API), e.g. `sqlite3` | SQL strings | tuples | speaking the language yourself |
| SQLAlchemy Core | SQL built from Python expressions | rows | a phrase book |
| ORM | classes and attribute changes | objects | an interpreter |

Higher levels save typing but hide what is being sent. Read the SQL your code produces.

## 2. The basic cycle, and why placeholders matter

Connect, execute with parameters, fetch, commit.

```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.execute("CREATE TABLE users (name TEXT, role TEXT)")
conn.executemany("INSERT INTO users VALUES (?, ?)", [("ada", "admin"), ("bob", "viewer")])
conn.commit()

typed = "nobody' OR '1'='1"
unsafe = f"SELECT name FROM users WHERE name = '{typed}'"       # never do this
print(sorted(conn.execute(unsafe).fetchall()))
print(conn.execute("SELECT name FROM users WHERE name = ?", (typed,)).fetchall())
# [('ada',), ('bob',)]
# []
conn.close()
```

The pasted text became part of the command and returned everyone. With `?` it stayed an ordinary value. This is [SQL injection](../../10-security/web-vulnerabilities/README.md).

## 3. Transactions: all or nothing

A **transaction** groups changes so that they happen together or not at all, like paying and receiving your goods in one step.

```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.execute("CREATE TABLE accounts (name TEXT, balance INTEGER CHECK (balance >= 0))")
conn.executemany("INSERT INTO accounts VALUES (?, ?)", [("a", 50), ("b", 0)])
conn.commit()

try:
    with conn:                      # commits on success, rolls back on an exception
        conn.execute("UPDATE accounts SET balance = balance + 80 WHERE name = 'b'")
        conn.execute("UPDATE accounts SET balance = balance - 80 WHERE name = 'a'")
except sqlite3.IntegrityError:
    print("transfer refused")
print(conn.execute("SELECT * FROM accounts ORDER BY name").fetchall())
# transfer refused
# [('a', 50), ('b', 0)]
conn.close()
```

The first update had succeeded, yet it was undone with the second. More in [transactions and ACID](../../05-databases/transactions-acid/README.md). Note that `with conn` does not close the connection.

## 4. The ORM's words

| Word | Meaning |
|------|---------|
| **Engine** | the source of connections (a pool) plus the database dialect |
| **Model** | a class mapped to a table |
| **Session** | a basket of tracked objects, written in one transaction |
| **Relationship** | an attribute that follows a foreign key |
| **Lazy loading** | fetching related rows only when first touched |
| **Eager loading** | fetching them up front |
| **Migration** | a versioned change to the schema |

Use one session per request or unit of work, and never share one between threads.

## 5. The N+1 problem

Ask for 100 authors, then touch each one's books in a loop, and you may send 1 + 100 queries. It is like walking to the shop once for every item on the list. It passes tests with 3 rows and fails in production with 3,000.

Fix it by loading together (`selectinload`, `joinedload`), joining, or letting the database total things with `GROUP BY`. Find it by counting queries.

## 6. Two writers at once

"Read a value, change it in Python, write it back" can silently lose another user's change. Do the arithmetic in SQL, check a version number, or lock the row. Lesson 2 runs all of this.

## 7. Where this appears in real systems

Almost every web service is a thin layer over a database. Request handlers open a session, call a function that reads or writes, and commit. Deployments run migrations. Performance work often starts by reading the query log and checking [indexes](../../05-databases/indexes-query-plans/README.md). Django's ORM and other libraries use the same ideas under different names.

## 8. Choosing a tool

| Situation | Reasonable choice |
|-----------|-------------------|
| a small script | the driver |
| reporting with complex queries | parameterised SQL or Core |
| an application with many related entities | the ORM |
| an async service | SQLAlchemy's async support with an async driver |

## 9. Common mistakes

- Formatting values into SQL text.
- Forgetting to commit, or never closing sessions.
- Loading a whole table to filter it in Python.
- Ignoring the queries the ORM generates.
- Changing tables by hand instead of with migrations.
- Holding a transaction open during a slow network call.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What are the DB-API steps, and why use `?` placeholders? | Connect, create a cursor, execute with parameters, fetch, commit. Placeholders send values separately from the SQL text, preventing injection. |
| What are an Engine, a model and a Session? | The engine is the connection pool and dialect; a model is a class mapped to a table; a session is a unit of work that tracks objects and writes changes in a transaction. |
| What is the unit-of-work pattern? | The session records which objects were added, changed or deleted and writes them together on commit. |
| What is the N+1 problem and how do you detect and fix it? | One query for the parents plus one per parent for a lazy-loaded relationship; detect by counting or logging queries; fix with eager loading (`selectinload`, `joinedload`), joins or aggregation in SQL. |
| When would you use a set-based `UPDATE` instead of changing objects? | When changing many rows by a rule: one statement in the database is far faster than loading each object into Python. |
| `flush` or `commit`? | `flush` sends SQL inside the open transaction; `commit` also makes it permanent. |
| How do you prevent lost updates? | Atomic SQL, a version column (optimistic locking) or a row lock. |
| What is a migration? | A numbered, reviewed schema change applied once, in order. |
| What happens when the connection pool is exhausted? | Callers wait up to the timeout and then get an error. |

Back to the [part overview](../README.md).
