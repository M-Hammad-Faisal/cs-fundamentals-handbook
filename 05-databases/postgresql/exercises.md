# PostgreSQL: Exercises

These problems go with the [PostgreSQL lesson](README.md). Try each one before opening its solution.

(These need a PostgreSQL server; use the Docker command from the top.)

## Problems

1. Create a table `products(id, name, attrs jsonb)`, insert two rows with different attributes and query those where `attrs @> '{"color": "red"}'`. Add a GIN index and check with `EXPLAIN` whether it is used (you may need enough rows, or `SET enable_seqscan = off` to see the index choice).
2. Write an upsert that counts logins per user in `logins(user_id primary key, n)`.
3. Create a partial index so that looking up *unshipped* orders for a customer is fast. Why is it smaller than a full index?
4. Using `FOR UPDATE SKIP LOCKED`, write the claim query for a worker; why can two workers not get the same job?
5. Explain how an `UPDATE` works under MVCC and why `VACUUM` is needed.
6. A query shows `rows=1` estimated but `rows=250000` actual. What do you do first?

<details>
<summary>Solutions</summary>

1. ```sql
   CREATE TABLE products (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text, attrs jsonb);
   INSERT INTO products (name, attrs) VALUES ('shirt', '{"color": "red", "size": "M"}'), ('mug', '{"material": "clay"}');
   SELECT name FROM products WHERE attrs @> '{"color": "red"}';          -- shirt
   CREATE INDEX products_attrs_gin ON products USING gin (attrs);
   ```
   On two rows the planner will choose a sequential scan anyway; with thousands of rows (or `SET enable_seqscan = off` for the experiment) `EXPLAIN` shows a Bitmap Index Scan on `products_attrs_gin`.
2. ```sql
   INSERT INTO logins (user_id, n) VALUES (42, 1)
   ON CONFLICT (user_id) DO UPDATE SET n = logins.n + 1;
   ```
3. ```sql
   CREATE INDEX orders_unshipped_idx ON orders (customer_id) WHERE shipped_at IS NULL;
   ```
   It contains only rows still unshipped (a small fraction), so it is smaller, cheaper to maintain and faster to scan; queries must include `shipped_at IS NULL` to use it.
4. ```sql
   SELECT id FROM jobs WHERE status = 'queued' ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED;
   ```
   The first worker locks the row; a second worker's query skips locked rows and takes the next one, so no job is claimed twice and nobody waits.
5. The `UPDATE` writes a new row version and marks the old one with the transaction id that expired it; transactions with older snapshots still see the old version. Once no snapshot can see the old version it is dead space, which `VACUUM` reclaims for reuse.
6. Run `ANALYZE table_name` to refresh statistics (a bad estimate leads the planner to pick a poor join or scan); if it persists, check for correlated columns (extended statistics: `CREATE STATISTICS`) or skewed data, and look at the query for expressions the planner cannot estimate.

</details>

### Inside PostgreSQL

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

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

db.commit(writer)
later = db.begin()

oops = db.begin(); db.update(oops, "stock", 0); db.rollback(oops)
check = db.begin()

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

db.commit(long_reader)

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

def brin(values, per_block):
    blocks = [values[i:i + per_block] for i in range(0, len(values), per_block)]
    return [(min(b), max(b)) for b in blocks]

def blocks_to_read(summary, wanted):
    return sum(low <= wanted <= high for low, high in summary)

times = list(range(10_000))
shuffled = times.copy()
random.Random(1).shuffle(shuffled)

rows = {1: ["red", "cotton"], 2: ["blue", "cotton"], 3: ["red", "wool"]}
gin = {}
for row_id, tags in rows.items():
    for tag in tags:
        gin.setdefault(tag, set()).add(row_id)

def seq_scan_cost(pages, rows):
    return pages * 1.0 + rows * (0.01 + 0.0025)

def index_scan_cost(matching):               # much simplified: one random page per match
    return matching * (4.0 + 0.005 + 0.01)

pages, rows = 1_000, 100_000
for matching in (10, 500, 1_000, 10_000):
    cheaper = "index" if index_scan_cost(matching) < seq_scan_cost(pages, rows) else "seq"
    print(matching, round(index_scan_cost(matching)), cheaper)
# 10 40 index
# 500 2007 index
# 1000 4015 seq
# 10000 40150 seq

nodes = [("customers", 1, 200, 0.10, 1), ("orders", 10, 10, 0.003, 200)]
for name, estimated, actual, ms, loops in nodes:
    print(f"{name:9} total_rows={actual * loops:5} total_ms={ms * loops:.1f} off_by={actual / estimated:g}x")
# customers total_rows=  200 total_ms=0.1 off_by=200x
# orders    total_rows= 2000 total_ms=0.6 off_by=1x

for n in (1_000, 1_000_000, 100_000_000):
    print(f"{n:>11,} rows -> vacuum after {int(50 + 0.2 * n):>10,} dead")
#       1,000 rows -> vacuum after        250 dead
#   1,000,000 rows -> vacuum after    200,050 dead
# 100,000,000 rows -> vacuum after 20,000,050 dead
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [PostgreSQL-Specific Features](01-postgresql-specific-features.md) · [Inside PostgreSQL](02-inside-postgresql-mvcc-wal-and-plans.md)
