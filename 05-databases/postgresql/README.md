# PostgreSQL

What PostgreSQL adds beyond standard SQL and SQLite: rich types, upserts, advanced indexes, MVCC and the tools to inspect it.

## Detailed lessons

- [PostgreSQL-specific features](01-postgresql-specific-features.md): data types, `RETURNING` and upserts, index types, locking queues with `SKIP LOCKED`, `LISTEN/NOTIFY`, `EXPLAIN` and `psql`. SQL run against PostgreSQL 18.6; see the note at the top of the lesson.
- [Inside PostgreSQL: MVCC, WAL and query plans](02-inside-postgresql-mvcc-wal-and-plans.md): row versions and snapshots, vacuum, the write-ahead log, BRIN and GIN, plan costs and operations, simulated in Python

The rest of this page is the concept overview and quick reference.

## 1. What it is

PostgreSQL is a free, open-source relational database that runs as a **server**: many clients connect to it at once. SQLite, by contrast, is a library that reads and writes one file inside your program.

Analogy: SQLite is a notebook in your bag; PostgreSQL is a library with a librarian, a catalogue and rules for many visitors.

| | SQLite | PostgreSQL |
|---|--------|------------|
| Runs as | part of your program | a separate server |
| Concurrent writers | one at a time | many, locking individual rows |
| Users and permissions | file permissions | roles and grants |
| Typical use | apps, tests, small sites | shared application databases |

## 2. Richer types

| Need | Type |
|------|------|
| Money and exact decimals | `numeric` |
| A moment in time | `timestamptz` |
| Flexible attributes | `jsonb` |
| Small lists | arrays such as `text[]` |
| Periods that must not overlap | range types with an exclusion constraint |

Why exact decimals matter:

```python
from decimal import Decimal

print(0.1 + 0.2 == 0.3)                                          # False
print(Decimal("0.1") + Decimal("0.2") == Decimal("0.3"))         # True
```

## 3. Statements worth knowing

- `INSERT ... RETURNING` hands back the generated values.
- `INSERT ... ON CONFLICT DO UPDATE` inserts or updates in one atomic step (an **upsert**).
- `SELECT ... FOR UPDATE SKIP LOCKED` lets workers take different jobs from a table.
- `LISTEN` / `NOTIFY` wakes other connections; messages are not stored.

```sql
INSERT INTO counters (page, hits) VALUES ('/home', 1)
ON CONFLICT (page) DO UPDATE SET hits = counters.hits + 1
RETURNING hits;
```

(Reference; not run here.)

The upsert idea in miniature, using a dictionary:

```python
hits = {}

def upsert(page):
    hits[page] = hits.get(page, 0) + 1
    return hits[page]

print(upsert("/home"), upsert("/home"), upsert("/about"))   # 1 2 1
```

A dictionary in one thread cannot race; the database gives the same "insert or update" answer while many clients write at once.

## 4. Indexes

| Index | Use it for |
|-------|-----------|
| B-tree (default) | equality, ranges, sorting |
| GIN | contents of jsonb, arrays, full text |
| GiST | overlap and nearness: ranges, geometry |
| BRIN | huge tables stored in value order, such as logs by time |
| Partial | only the rows you query |
| Expression | a computed value such as `lower(email)` |

Every index speeds some reads and costs something on writes.

## 5. MVCC and VACUUM

An update writes a **new version** of a row and leaves the old one for transactions that started earlier. So readers and writers do not block each other. The old versions are removed later by **VACUUM** (normally automatic).

```python
versions = [("price", 10, 1, 5), ("price", 12, 5, None)]     # key, value, created by, expired by

def read(snapshot):
    """Toy rule: every transaction numbered below the snapshot has committed."""
    for _, value, created, expired in versions:
        if created < snapshot and (expired is None or expired >= snapshot):
            return value

print(read(3), read(9))   # 10 12
```

A transaction left open for hours prevents the clean-up, and tables grow.

## 6. Durability: the write-ahead log

Changes are written to a log and flushed **before** the data files are updated. After a crash the log is replayed. The same log drives replicas and point-in-time recovery.

## 7. Transactions and isolation

| Level | What a transaction sees |
|-------|-------------------------|
| `READ COMMITTED` (default) | each statement sees what was committed before it began |
| `REPEATABLE READ` | one snapshot for the whole transaction |
| `SERIALIZABLE` | behaves as if transactions ran one at a time; may abort with error 40001, so retry |

Schema changes such as `CREATE TABLE` and `ALTER TABLE` are also transactional in most cases, so a failed migration can be rolled back.

## 8. Seeing what a query does

`EXPLAIN` shows the plan; `EXPLAIN (ANALYZE, BUFFERS)` runs the query and reports real rows and time.

| In the plan | Ask |
|-------------|-----|
| Seq Scan on a big table with a selective filter | is an index missing? |
| Estimated rows far from actual | are statistics stale (`ANALYZE`)? |
| Sort spilling to disk | is `work_mem` too small? |
| `loops` above 1 | have you multiplied time and rows by it? |

`ANALYZE` really executes the statement: wrap an `UPDATE` or `DELETE` in a transaction and roll it back.

## 9. Running it

Use a connection pooler, give each application the least privilege it needs, take backups and rehearse restoring them, and watch long transactions, dead tuples, slow queries and replication lag.

## 10. Where you meet it

Web application back ends, job queues, geographic data (PostGIS), vector search (pgvector) and many managed cloud database services.

## 11. Common mistakes

- `timestamp` where `timestamptz` was meant.
- `float` for money.
- Everything in one `jsonb` column, losing types and constraints.
- Idle open transactions.
- A new connection for every request.
- Assuming a replica is a backup.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Why prefer `timestamptz` and `numeric` for time and money? | `timestamptz` stores an unambiguous instant (UTC) and avoids time-zone errors; `numeric` is exact decimal arithmetic, unlike binary floating point. |
| What does `INSERT ... ON CONFLICT DO UPDATE` give you that "select, then insert or update" does not? | One atomic statement that is safe under concurrency; the two-step version races (two clients can both see "missing" and both insert). |
| Which index type for jsonb containment, for a huge append-only time series, and for "only open orders"? | GIN for jsonb containment; BRIN for the huge append-only series; a partial index (`WHERE status = 'open'`) for open orders. |
| What is MVCC, and what problem does it create that `VACUUM` solves? | Multi-version concurrency control keeps old row versions so readers and writers do not block each other; the old versions become dead space that `VACUUM` reclaims. |
| What does `FOR UPDATE SKIP LOCKED` do? | It locks the chosen rows and makes other transactions skip rows that are already locked, so workers can claim distinct jobs without waiting. |
| What holds back vacuum? | The oldest snapshot still in use, for example from a forgotten open transaction. |
| What is the WAL for? | Changes are logged durably first, which allows crash recovery, replication and point-in-time recovery. |
| `EXPLAIN` vs `EXPLAIN ANALYZE`? | The first only plans; the second also runs the statement and reports actual rows and times. |

Related: [relational SQL](../relational-sql/README.md), [indexes and query plans](../indexes-query-plans/README.md), [transactions and ACID](../transactions-acid/README.md).

Back to [databases](../README.md).
