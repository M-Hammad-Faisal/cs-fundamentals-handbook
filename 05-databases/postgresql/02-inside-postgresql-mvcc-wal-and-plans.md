# Inside PostgreSQL: MVCC, WAL and Query Plans

**Prerequisites:** [PostgreSQL-specific features](01-postgresql-specific-features.md), [transactions and ACID](../transactions-acid/README.md), [indexes and query plans](../indexes-query-plans/README.md). **You will learn:** how PostgreSQL decides which **row version** you see; what **VACUUM** can and cannot remove; how the **write-ahead log** survives a crash; why some **index types** are tiny; how to read an **execution plan**; and what to watch when running a server.

No server is needed. The Python here is a **simplified model** that shows the ideas; it is not PostgreSQL's actual code. SQL blocks are reference only and are not run here.

## 1. In plain words

Picture a shared ledger written in pen. You never rub out a line: to change it you strike it through, note who struck it and write a new line below. Each reader is told "consider only entries finished before you sat down", so nobody has to wait for anyone. Now and then a cleaner removes struck lines that **no current reader** could still need. Separately, every change is first jotted in a diary, so if the ledger is damaged mid-write it can be repaired from the diary.

The lines are **row versions**, the rule is a **snapshot**, the cleaner is **VACUUM** and the diary is the **WAL**.

## 2. MVCC: versions and snapshots

Every row version (a **tuple**) carries `xmin`, the transaction that created it, and `xmax`, the transaction that expired it (empty if still current). A **snapshot** records which transactions had finished when it was taken.

```python
class Database:
    def __init__(self):
        self.next_xid, self.committed, self.running, self.tuples = 1, set(), set(), []

    def begin(self):
        xid, self.next_xid = self.next_xid, self.next_xid + 1
        self.running.add(xid)
        return xid

    def commit(self, xid):
        self.running.remove(xid)
        self.committed.add(xid)

    def rollback(self, xid):
        self.running.remove(xid)                     # never added to committed

    def snapshot(self, xid):
        return {"me": xid, "upper": self.next_xid, "running": set(self.running)}

    def insert(self, xid, key, value):
        self.tuples.append({"key": key, "value": value, "xmin": xid, "xmax": None})

    def update(self, xid, key, value):               # sketch: no write-write conflict handling
        old = self._visible(self.snapshot(xid), key)
        old["xmax"] = xid
        self.insert(xid, key, value)

    def _done(self, xid, snap):
        """Had this transaction's work happened, from this snapshot's point of view?"""
        if xid == snap["me"]:
            return True
        return xid < snap["upper"] and xid not in snap["running"] and xid in self.committed

    def _visible(self, snap, key):
        for t in self.tuples:
            if t["key"] == key and self._done(t["xmin"], snap):
                if t["xmax"] is None or not self._done(t["xmax"], snap):
                    return t
        return None

    def read(self, snap, key):
        found = self._visible(snap, key)
        return found["value"] if found else None

db = Database()
setup = db.begin(); db.insert(setup, "stock", 10); db.commit(setup)

reader = db.begin(); old_view = db.snapshot(reader)
writer = db.begin(); db.update(writer, "stock", 9)

print(db.read(old_view, "stock"))                   # 10
print(db.read(db.snapshot(writer), "stock"))        # 9
db.commit(writer)
print(db.read(old_view, "stock"))                   # 10
later = db.begin()
print(db.read(db.snapshot(later), "stock"))         # 9
print(len(db.tuples))                               # 2
```

The reader did not wait for the writer, and its answer did not change. Two versions now exist. Which snapshot you hold depends on the isolation level: `READ COMMITTED` takes a new one for **each statement**, `REPEATABLE READ` keeps one for the **whole transaction**.

A rolled-back transaction needs no undo of the data: its versions are simply never visible.

```python
oops = db.begin(); db.update(oops, "stock", 0); db.rollback(oops)
check = db.begin()
print(db.read(db.snapshot(check), "stock"), len(db.tuples))   # 9 3
```

Readers and writers do not block each other, but **two writers of the same row do**: the second waits for the first to finish.

## 3. VACUUM and the horizon

A version may be removed once **no present or future snapshot can see it**: it was created by a transaction that rolled back, or it was expired by a committed transaction older than everything any open snapshot might not see. That cut-off is called the **horizon**.

```python
def horizon(db, open_snapshots):
    limits = [db.next_xid]
    for snap in open_snapshots:
        limits.append(min(snap["running"] | {snap["upper"]}))
    return min(limits)

def vacuum(db, open_snapshots):
    limit, keep = horizon(db, open_snapshots), []
    for t in db.tuples:
        aborted = t["xmin"] not in db.committed and t["xmin"] not in db.running
        expired = t["xmax"] in db.committed and t["xmax"] < limit
        if not (aborted or expired):
            keep.append(t)
    removed = len(db.tuples) - len(keep)
    db.tuples = keep
    return removed

for xid in (reader, later, check):
    db.commit(xid)

long_reader = db.begin(); pinned = db.snapshot(long_reader)
for amount in (8, 7, 6):
    xid = db.begin(); db.update(xid, "stock", amount); db.commit(xid)

print(len(db.tuples), vacuum(db, [pinned]), len(db.tuples))   # 6 2 4
print(db.read(pinned, "stock"))                               # 9
db.commit(long_reader)
print(vacuum(db, []), len(db.tuples))                         # 3 1
```

The two removed first were the aborted version and one that had expired before the long reader began. The three updates made **after** it could not be cleaned until it finished. **One forgotten transaction holds back cleaning for the whole database.**

Plain `VACUUM` makes space reusable inside the table but usually does **not** return it to the operating system. `VACUUM FULL` rewrites the table and does, but locks it. Vacuum also **freezes** very old rows, because transaction IDs are a limited 32-bit counter that wraps around; this is why autovacuum must not be disabled.

## 4. The write-ahead log

Changing data pages on disk one by one is slow and can be interrupted. So PostgreSQL first appends a description of each change to the **WAL** and makes that durable; the data pages can be written later. After a crash it **replays** the log from the last **checkpoint** (a point where earlier changes are known to be on disk).

```python
def recover(disk, wal):
    """Redo committed changes. Each page remembers the last log position (LSN) applied to it."""
    committed = {xid for _, xid, kind, *_ in wal if kind == "commit"}
    pages = {name: dict(page) for name, page in disk.items()}
    applied = 0
    for lsn, xid, kind, *change in wal:
        if kind == "set" and xid in committed:
            name, value = change
            if pages[name]["lsn"] < lsn:
                pages[name] = {"value": value, "lsn": lsn}
                applied += 1
    return {n: p["value"] for n, p in pages.items()}, applied

wal = [(1, 100, "set", "alice", 70), (2, 100, "set", "bob", 80), (3, 100, "commit"),
       (4, 101, "set", "alice", 0)]                        # 101 never committed
disk = {"alice": {"value": 70, "lsn": 1},                  # this page reached the disk before the crash
        "bob": {"value": 50, "lsn": 0}}                    # this one did not

print(recover(disk, wal))        # ({'alice': 70, 'bob': 80}, 1)
```

Only `bob` needed redoing, and replaying again would change nothing because of the LSN check. This sketch skips uncommitted records. Real PostgreSQL replays all of them and relies on MVCC to keep uncommitted versions invisible, which is why it needs no undo pass.

The same log also feeds **replicas** and **point-in-time recovery**: keep a base backup plus the archived WAL and you can replay to the moment just before a mistake.

## 5. Why some indexes are tiny

**BRIN** stores only the minimum and maximum for each range of table blocks. That is useful only when values follow their physical order.

```python
import random

def brin(values, per_block):
    blocks = [values[i:i + per_block] for i in range(0, len(values), per_block)]
    return [(min(b), max(b)) for b in blocks]

def blocks_to_read(summary, wanted):
    return sum(low <= wanted <= high for low, high in summary)

times = list(range(10_000))
shuffled = times.copy()
random.Random(1).shuffle(shuffled)

print(len(brin(times, 100)))                                   # 100
print(blocks_to_read(brin(times, 100), 4321))                  # 1
print(blocks_to_read(brin(shuffled, 100), 4321))               # 96
```

**GIN** is an inverted index: for every element (a word, an array item, a JSON key or value) it lists the rows containing it.

```python
rows = {1: ["red", "cotton"], 2: ["blue", "cotton"], 3: ["red", "wool"]}
gin = {}
for row_id, tags in rows.items():
    for tag in tags:
        gin.setdefault(tag, set()).add(row_id)

print(sorted(gin["red"] & gin["cotton"]))   # [1]
print(sorted(gin["red"] | gin["wool"]))     # [1, 3]
```

The price: one inserted row may touch many entries, so writes cost more. **B-tree** remains the default for equality, ranges and ordering ([indexes lab](../indexes-query-plans/01-indexes-lab.md)); **GiST** handles overlap and nearness, such as ranges and geometry.

## 6. How the planner chooses, and how to read a plan

The planner estimates a **cost** for each option, in arbitrary units, and takes the cheapest. The defaults include `seq_page_cost = 1`, `random_page_cost = 4`, `cpu_tuple_cost = 0.01` and `cpu_operator_cost = 0.0025`.

```python
def seq_scan_cost(pages, rows):
    return pages * 1.0 + rows * (0.01 + 0.0025)

def index_scan_cost(matching):               # much simplified: one random page per match
    return matching * (4.0 + 0.005 + 0.01)

pages, rows = 1_000, 100_000
print(seq_scan_cost(pages, rows))            # 2250.0
for matching in (10, 500, 1_000, 10_000):
    cheaper = "index" if index_scan_cost(matching) < seq_scan_cost(pages, rows) else "seq"
    print(matching, round(index_scan_cost(matching)), cheaper)
# 10 40 index
# 500 2007 index
# 1000 4015 seq
# 10000 40150 seq
```

So an index is not automatically used: fetching many scattered rows one by one costs more than reading everything in order. PostgreSQL's real formulas also account for caching, ordering and bitmap scans. Join strategies are covered in [the optimiser lesson](../database-internals/01-query-execution-joins-and-the-optimizer.md).

A plan is a tree, read from the **innermost** nodes outwards. An illustrative example:

```text
Nested Loop  (cost=0.57..120.00 rows=10) (actual time=0.05..0.90 rows=2000 loops=1)
  ->  Index Scan on customers  (rows=1) (actual time=0.02..0.10 rows=200 loops=1)
  ->  Index Scan on orders     (rows=10) (actual time=0.001..0.003 rows=10 loops=200)
```

Two habits:

1. **Multiply by `loops`.** `actual time` and `rows` are averages per loop.
2. **Compare estimated with actual rows.** Find the lowest node where they differ badly.

```python
nodes = [("customers", 1, 200, 0.10, 1), ("orders", 10, 10, 0.003, 200)]
for name, estimated, actual, ms, loops in nodes:
    print(f"{name:9} total_rows={actual * loops:5} total_ms={ms * loops:.1f} off_by={actual / estimated:g}x")
# customers total_rows=  200 total_ms=0.1 off_by=200x
# orders    total_rows= 2000 total_ms=0.6 off_by=1x
```

Here the bad estimate is on `customers`; it is why the planner expected 10 joined rows and got 2000.

## 7. Operating a server: what changes in real systems

Autovacuum processes a table once dead tuples exceed `threshold + scale_factor * rows` (defaults 50 and 0.2):

```python
for n in (1_000, 1_000_000, 100_000_000):
    print(f"{n:>11,} rows -> vacuum after {int(50 + 0.2 * n):>10,} dead")
#       1,000 rows -> vacuum after        250 dead
#   1,000,000 rows -> vacuum after    200,050 dead
# 100,000,000 rows -> vacuum after 20,000,050 dead
```

For very large tables, lower the scale factor per table.

| Watch | Why | Where |
|-------|-----|-------|
| Long or idle-in-transaction sessions | hold back the horizon | `pg_stat_activity` |
| Dead tuples, last autovacuum | bloat | `pg_stat_user_tables` |
| Slowest and most frequent queries | where tuning pays | `pg_stat_statements` |
| Replication lag and slots | an unused slot keeps WAL until the disk fills | `pg_stat_replication`, `pg_replication_slots` |
| Connections | each is a process | use a pooler |
| Restores | an untested backup is a hope | rehearse them |

```sql
ALTER TABLE events SET (autovacuum_vacuum_scale_factor = 0.01);
SET idle_in_transaction_session_timeout = '5min';
CREATE INDEX CONCURRENTLY events_time_idx ON events USING brin (created_at);
```

## 8. Common mistakes

- Turning autovacuum off because it "uses I/O".
- Leaving a transaction open while waiting for a user or a remote call.
- Expecting `VACUUM` to shrink the files.
- Using BRIN on randomly ordered values.
- Reading `actual time` without multiplying by `loops`.
- Treating a replica as a backup: a `DROP TABLE` is replicated too.
- Turning off `fsync` for speed on data you care about.

## 9. Two real-world examples

**Example 1: the report that bloated the shop.** A reporting job kept one transaction open for hours while the order tables were updated constantly. Dead versions piled up. Running the report against a replica, in shorter transactions, let vacuum keep up.

**Example 2: a disk that filled overnight.** A test replica was switched off but its replication slot stayed. The primary kept every WAL file for it. Dropping the unused slot released them, and an alert on retained WAL was added.

## 10. Practice

1. In `Database`, take a snapshot **after** `writer` updates but before it commits. What does it read after the commit?
2. Why can a rolled-back update be left in the table without harm?
3. A table gets updates while a transaction has been open for a day. Which versions can vacuum remove?
4. In `recover`, what is returned if the crash happened before the commit record was written?
5. Using the cost functions, find the first number of matching rows for which the sequential scan is cheaper.
6. A node shows `actual time=0.00..0.50 rows=3 loops=4000`. What are the total rows and approximate time?

<details>
<summary>Solutions</summary>

1. ```python
   d = Database(); a = d.begin(); d.insert(a, "k", 1); d.commit(a)
   w = d.begin(); d.update(w, "k", 2); r = d.begin(); snap = d.snapshot(r); d.commit(w)
   print(d.read(snap, "k"))   # 1
   ```
   `w` was still running when the snapshot was taken.
2. Its transaction is not committed, so no snapshot treats its versions (or its expiry of old ones) as having happened. Vacuum removes the new versions later.
3. Only those that expired before the horizon held by that transaction (and versions from aborted transactions).
4. ```python
   print(recover(disk, wal[:2]))   # ({'alice': 70, 'bob': 50}, 0)
   ```
   Neither change is redone. `alice` already shows 70 on disk; real PostgreSQL hides it through MVCC visibility, which this redo sketch does not model.
5. ```python
   print(next(m for m in range(1, 10_000) if index_scan_cost(m) >= seq_scan_cost(1_000, 100_000)))   # 561
   ```
6. 3 x 4000 = 12,000 rows and 0.50 x 4000 = 2000 ms.

</details>

## 11. Check yourself

1. What do `xmin` and `xmax` record?
2. Why do readers not block writers?
3. What stops vacuum removing a dead version?
4. What does "write-ahead" mean?
5. When is BRIN a good choice?
6. Why might the planner ignore an index?
7. What should you compare first in `EXPLAIN ANALYZE`?
8. Why is a replica not a backup?

<details>
<summary>Answers</summary>

1. The transaction that created the row version and the one that expired it.
2. A writer makes a new version, and readers keep seeing the version their snapshot allows.
3. Some open snapshot might still need it.
4. The change is recorded durably in the log before the data page is written.
5. A very large table whose column values follow the physical row order.
6. When many rows match, or statistics say so, a sequential scan is cheaper.
7. Estimated rows against actual rows.
8. It faithfully copies mistakes, including deletions.

</details>

[Back to Databases](../README.md)
