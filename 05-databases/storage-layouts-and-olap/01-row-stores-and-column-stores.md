# Row Stores and Column Stores: Pages, Buffers and Bytes Read

**Prerequisites:** [Indexes and query plans](../indexes-query-plans/README.md) and [CPU caches and the memory hierarchy](../../00-foundations/computer-basics/cpu-caches-and-memory-hierarchy.md). Basic SQL (`GROUP BY`) is assumed. This lesson uses NumPy. B-trees are covered in the indexes topic and LSM trees under [distributed systems](../../11-distributed-systems/README.md), so they are not repeated here.

## 1. In plain words

Think of a **filing cabinet of customer folders** versus a **spreadsheet**. A shop assistant who handles one customer at a time wants the whole folder: name, address, orders, all in one place. An analyst who asks "what was the average order value in Europe?" does not care about addresses; she wants one *column* of the spreadsheet and would like to ignore the rest.

Databases face exactly these two jobs, and they are best served by opposite physical layouts:

- **OLTP** (online transaction processing): many small reads and writes of *whole rows*, each touching a handful of records ("show order 8812", "add this payment").
- **OLAP** (online analytical processing): few, huge scans that touch *a few columns* of *millions of rows* ("average amount per region per month").

| | OLTP | OLAP |
|---|------|------|
| Typical query | fetch or update a few rows by key | aggregate over millions of rows |
| Rows touched per query | 1 to 100 | millions to billions |
| Columns touched | nearly all | a few |
| Write pattern | constant small inserts/updates | bulk loads, append-mostly |
| Latency goal | milliseconds | seconds to minutes is fine |
| Concurrency | thousands of short transactions | tens of heavy queries |
| Best layout | **row store** (+ B-tree indexes) | **column store** |
| Examples | PostgreSQL, MySQL, SQL Server | ClickHouse, DuckDB, BigQuery, Snowflake, Redshift |

The rest of the lesson shows *why* the layout matters by counting values and bytes, with no stopwatch involved, so the numbers are the same on every machine.

## 2. How a row store lays out records: the slotted page

Disks and SSDs are read in **pages** (commonly 4 to 16 KB; many databases use 8 KB, we use 4 KB). A row store packs whole rows into pages. Because rows vary in length (a name can be 4 or 40 characters), most engines use a **slotted page**:

```
| header | slot 0 | slot 1 | slot 2 |  ... free space ...  | rec 2 | rec 1 | rec 0 |
  grows ------>                                               <------ records grow
```

The **slot directory** at the front holds `(offset, length)` pairs; records are written from the back. A row is addressed as `(page, slot)`, and indexes store that address. Deleting just clears the slot, leaving a hole; **compaction** slides live records together without changing slot numbers, so every pointer stays valid.

```python
import struct, math, sqlite3, random
from collections import OrderedDict, defaultdict
from itertools import combinations
import numpy as np

PAGE_SIZE = 4096
HEADER = struct.Struct("<HH")        # number of slots, offset where the record area starts
SLOT = struct.Struct("<HH")          # record offset, record length (offset 0 means deleted)

class SlottedPage:
    def __init__(self, size=PAGE_SIZE):
        self.size = size
        self.buf = bytearray(size)
        self._set_header(0, size)

    def _set_header(self, n_slots, free_end):
        HEADER.pack_into(self.buf, 0, n_slots, free_end)

    @property
    def n_slots(self):
        return HEADER.unpack_from(self.buf, 0)[0]

    @property
    def free_end(self):
        return HEADER.unpack_from(self.buf, 0)[1]

    def _slot(self, i):
        return SLOT.unpack_from(self.buf, HEADER.size + i * SLOT.size)

    def _set_slot(self, i, offset, length):
        SLOT.pack_into(self.buf, HEADER.size + i * SLOT.size, offset, length)

    def free_space(self):                # contiguous gap between directory and records
        return self.free_end - (HEADER.size + self.n_slots * SLOT.size)

    def insert(self, record):
        n = self.n_slots
        reuse = next((i for i in range(n) if self._slot(i)[0] == 0), None)
        need = len(record) + (0 if reuse is not None else SLOT.size)
        if need > self.free_space():
            return None
        end = self.free_end - len(record)
        self.buf[end:end + len(record)] = record
        slot = n if reuse is None else reuse
        self._set_slot(slot, end, len(record))
        self._set_header(max(n, slot + 1), end)
        return slot

    def get(self, slot):
        offset, length = self._slot(slot)
        return None if offset == 0 else bytes(self.buf[offset:offset + length])

    def delete(self, slot):
        self._set_slot(slot, 0, 0)       # the bytes stay behind as a hole

    def compact(self):
        live = [(i, self.get(i)) for i in range(self.n_slots) if self._slot(i)[0] != 0]
        end = self.size
        for i, record in live:
            end -= len(record)
            self.buf[end:end + len(record)] = record
            self._set_slot(i, end, len(record))
        self._set_header(self.n_slots, end)

def encode_row(order_id, region, amount, name):
    return struct.pack("<i2sd", order_id, region.encode(), amount) + name.encode()

def decode_row(raw):
    order_id, region, amount = struct.unpack("<i2sd", raw[:14])
    return order_id, region.decode(), amount, raw[14:].decode()

page = SlottedPage(size=128)             # a tiny page so that it fills up quickly
names = ["Asha", "Bartholomew", "Chen", "Dmitri-Alexandrovich", "Eve"]
slots = [page.insert(encode_row(i, "EU", 9.5 * i, n)) for i, n in enumerate(names)]
print(slots, page.free_space())
# [0, 1, 2, 3, None] 13
page.delete(1)
page.delete(3)
print(page.get(1), decode_row(page.get(2)), page.free_space())
# None (2, 'EU', 19.0, 'Chen') 13
big = encode_row(99, "US", 1.0, "Fatima-bint-Abdullah")
print(page.insert(big))                  # only 13 bytes of gap, but the holes are scattered
# None
page.compact()
print(page.free_space())
# 72
print(page.insert(big), decode_row(page.get(1)))
# 1 (99, 'US', 1.0, 'Fatima-bint-Abdullah')
print(decode_row(page.get(2)))           # slot 2 still works after compaction
# (2, 'EU', 19.0, 'Chen')
```

The fifth record (`None`) did not fit; deleting two records left scattered holes but the contiguous gap stayed at 13 bytes, so the big record was still refused until `compact()` merged the holes.

**The cost of scanning one column.** A page holds *whole rows*. To sum one 8-byte column you must still read every page, because the column's bytes are scattered between the other fields.

```python
def scan_cost(n_rows, row_bytes, col_bytes, page_size=PAGE_SIZE):
    rows_per_page = (page_size - HEADER.size) // (row_bytes + SLOT.size)
    row_pages = math.ceil(n_rows / rows_per_page)           # pages a row store must read
    col_pages = math.ceil(n_rows * col_bytes / page_size)   # pages if the column were stored alone
    return rows_per_page, row_pages, col_pages

rpp, row_pages, col_pages = scan_cost(10_000_000, 100, 8)
print(rpp, row_pages, col_pages, round(row_pages / col_pages, 1))
# 39 256411 19532 13.1
```

Ten million 100-byte rows need about 256,000 page reads to scan one 8-byte column from a row store, against about 19,500 if that column lived by itself: roughly 13 times less I/O.

### The buffer pool

Reading from disk is slow, so the database keeps recently used pages in memory in a **buffer pool** (a cache of page frames, evicting the least recently used when full). OLTP loves it: the hot set of a few pages stays in memory. A big OLAP scan is the opposite: it streams through pages once and pushes the hot ones out ("cache pollution"). Real systems protect against this (for example by giving big scans a small private ring of buffers); the toy below shows the problem.

```python
class BufferPool:
    def __init__(self, capacity):
        self.capacity = capacity
        self.frames = OrderedDict()
        self.hits = self.misses = 0

    def get(self, page_id):
        if page_id in self.frames:
            self.frames.move_to_end(page_id)
            self.hits += 1
        else:
            self.misses += 1
            self.frames[page_id] = True
            if len(self.frames) > self.capacity:
                self.frames.popitem(last=False)     # evict the least recently used page

def hot_workload(pool, scan_pages=False):
    rng_py = random.Random(1)
    next_scan = 1000
    for _ in range(1000):
        pool.get(rng_py.randrange(8))            # 8 hot pages, as a busy OLTP system would touch
        if scan_pages:
            pool.get(next_scan)                  # a big scan walks through brand-new pages
            next_scan += 1
    return pool.hits, pool.misses

print(hot_workload(BufferPool(capacity=10)))
# (992, 8)
print(hot_workload(BufferPool(capacity=10), scan_pages=True))
# (505, 1495)
```

With no scan, 992 of 1000 requests hit memory. Interleave one scan page per request and the hot pages keep being evicted: only 505 requests hit (the 1,000 scan pages are always misses, and many hot requests miss too).

## 3. The column store layout and counting bytes

A **column store** keeps each column in its own array (its own pages or files). Row `i` is reassembled by taking element `i` of every array. We will answer

```sql
SELECT avg(amount) FROM sales WHERE region = 'EU'
```

on 200,000 seeded rows in both layouts. The row layout is a NumPy structured array (fields packed one after another, 34 bytes per row); the column layout is one contiguous array per field. `amount` is stored in cents as an integer so that every sum is exact.

```python
N = 200_000
rng = np.random.default_rng(42)
row_dtype = np.dtype([("order_id", "<i8"), ("customer_id", "<i4"), ("product_id", "<i4"),
                      ("region", "S2"), ("ts", "<i8"), ("amount", "<i8")])
print(row_dtype.itemsize, {k: v[1] for k, v in row_dtype.fields.items()})
# 34 {'order_id': 0, 'customer_id': 8, 'product_id': 12, 'region': 16, 'ts': 18, 'amount': 26}
rows = np.zeros(N, dtype=row_dtype)
rows["order_id"] = np.arange(N)
rows["customer_id"] = rng.integers(1, 5001, N)
rows["product_id"] = rng.integers(1, 201, N)
rows["region"] = np.array([b"EU", b"US", b"AP", b"LA"])[rng.choice(4, N, p=[0.25, 0.40, 0.25, 0.10])]
rows["ts"] = 1_700_000_000 + np.cumsum(rng.integers(1, 5, N))
rows["amount"] = rng.integers(500, 50_000, N)
cols = {name: np.ascontiguousarray(rows[name]) for name in row_dtype.names}
print({k: v.dtype.itemsize for k, v in cols.items()}, rows.nbytes, sum(c.nbytes for c in cols.values()))
# {'order_id': 8, 'customer_id': 4, 'product_id': 4, 'region': 2, 'ts': 8, 'amount': 8} 6800000 6800000

eu = cols["region"] == b"EU"
print(int(eu.sum()), cols["amount"][eu].mean())
# 50106 25107.249191713567
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE sales (order_id INT, customer_id INT, product_id INT, region TEXT, ts INT, amount INT)")
db.executemany("INSERT INTO sales VALUES (?,?,?,?,?,?)",
               zip(cols["order_id"].tolist(), cols["customer_id"].tolist(), cols["product_id"].tolist(),
                   [r.decode() for r in cols["region"].tolist()], cols["ts"].tolist(), cols["amount"].tolist()))
print(db.execute("SELECT avg(amount) FROM sales WHERE region = 'EU'").fetchone()[0])
# 25107.249191713567
```

NumPy and SQLite agree. Both layouts hold exactly 6,800,000 bytes: the layout changes nothing about total size, only about *which bytes a query must pull in*. Now count how many 64-byte cache lines (the unit in which the CPU fetches memory) the query touches, and how many 4 KB pages it reads from storage.

```python
LINE = 64

def lines_touched(*spans):
    # each span is (array of start byte offsets, size in bytes); count distinct 64-byte lines
    seen = np.concatenate([np.concatenate([s // LINE, (s + size - 1) // LINE]) for s, size in spans])
    return len(np.unique(seen))

idx = np.arange(N, dtype=np.int64)
rowsz = row_dtype.itemsize
off_region = row_dtype.fields["region"][1]
off_amount = row_dtype.fields["amount"][1]
match = np.flatnonzero(eu)

row_lines = lines_touched((idx * rowsz + off_region, 2), (match * rowsz + off_amount, 8))
col_lines_region = lines_touched((idx * 2, 2))
col_lines_amount = lines_touched((match * 8, 8))
print(row_lines, col_lines_region, col_lines_amount, col_lines_region + col_lines_amount)
# 106250 6250 22456 28706
print(row_lines * LINE, (col_lines_region + col_lines_amount) * LINE)
# 6800000 1837184
print(math.ceil(N * rowsz / 4096), math.ceil(N * 2 / 4096) + math.ceil(N * 8 / 4096))
# 1661 489
```

Both plans touch the same *values* (200,000 regions plus 50,106 amounts), yet the row layout pulls in 6.8 MB (every line of the table, since each 64-byte line holds fields of neighbouring rows) and the column layout 1.84 MB, about **3.7 times less** memory traffic. At the storage level it is 1,661 pages against 489. With more columns in the table the gap widens: a 40-column table would let the column store ignore 38 of 40 columns.

### The CPU cache effect, with those numbers

The CPU never fetches one byte; it fetches a 64-byte **cache line**. In the row layout a line holds about 1.9 rows, of which we want 10 bytes each, so most of every fetched line is wasted. In the column layout a line of `region` holds 32 values and a line of `amount` holds 8, and nearly all of it is useful. Fewer lines mean fewer trips to slow memory, and sequential access lets the hardware prefetcher run ahead. (Real gains also depend on the engine; the point here is the counted ratio: 106,250 lines against 28,706.) See the caches lesson for the latency numbers behind this.

Encoding makes it better still: `region` has four distinct values, so a 1-byte code per row (see [compression](02-compression-and-fast-scans.md)) needs only 3,125 lines instead of 6,250:

```python
uniq, inv = np.unique(cols["region"], return_inverse=True)
codes = inv.astype(np.uint8)
print(uniq.tolist(), codes.dtype, lines_touched((idx * 1, 1)) + col_lines_amount)
# [b'AP', b'EU', b'LA', b'US'] uint8 25581
```

## 4. What changes in real systems

- **Page sizes and overheads vary.** Real pages carry checksums, log positions and per-row headers, so fewer rows fit than the toy suggests.
- **Big values move out of the page.** Long text or binary values are usually stored separately, leaving a pointer in the row.
- **Updates leave old versions.** Engines with multi-version concurrency may write a new copy of a row and clean the old one later (see the [PostgreSQL topic](../postgresql/README.md)).
- **Column stores buffer writes.** Inserting one row means touching every column, so new rows are usually collected first and then written out as large sorted column chunks.
- **Hybrid layouts.** Some formats split a table into row groups and store each group column by column, keeping one row's values near each other while still allowing column pruning.

## 5. Common mistakes

- Running heavy analytics on the production OLTP database: big scans evict the hot pages (section 2) and slow every user. Use a replica or a warehouse.
- `SELECT *` on a column store: it reads every column's bytes (section 3), throwing away the main advantage. Name the columns you need.
- Expecting a column store to handle frequent single-row updates: each row lives in many places, so row-level writes are expensive. Batch them.
- Keeping an index entry or application pointer to a byte offset inside a page: compaction moves records, which is why the address is `(page, slot)`.
- Summing money as floating point instead of integer cents (or decimals).

## 6. Two real-world examples

**Example 1: The slow dashboard.** A shop's order system ran on PostgreSQL, and the management dashboard queried the same database for revenue by region and month. At each refresh, response times for checkout became erratic, because the analytical scans competed with transactions for memory and I/O. Copying the orders into a column store each night and pointing the dashboard at it removed the interference, and the dashboard queries also touched far less data because they needed three columns of a table with dozens.

**Example 2: The profile page.** A team moved user accounts into a column store because it was fast for reports. Loading one user's profile then had to visit a separate place for every column, and saving an edit was costly. The accounts went back to a row store, and reports read a copy.

## 7. Practice

1. Using `scan_cost`, find the pages to scan one 4-byte column in a row store of 50 million 120-byte rows, versus the column alone.
2. How many bytes does a full scan of `SELECT amount` cost in the column layout compared with `SELECT *`?
3. Insert 20-byte records into an empty 4 KB `SlottedPage` until one is refused. How many fit, and why is it not 204?
4. Fetch one whole row (`order_id` 12,345) in both layouts and count the distinct 64-byte lines touched.
5. Rerun `hot_workload` with scans and pool capacities 10, 20 and 40. What happens to the hits?
6. Delete every other record from a full page. How much contiguous free space is there before and after `compact()`?

<details>
<summary>Solutions</summary>

1. ```python
   print(scan_cost(50_000_000, 120, 4))
   # (33, 1515152, 48829)
   ```
   33 rows fit per page, so the row store reads 1,515,152 pages against 48,829 for the lone column, about 31 times more.
2. ```python
   one = cols["amount"].nbytes
   everything = sum(c.nbytes for c in cols.values())
   print(one, everything, everything / one)
   # 1600000 6800000 4.25
   ```
   `SELECT *` reads all 6.8 MB against 1.6 MB for `amount` alone, and the ratio grows with the number of columns.
3. ```python
   full = SlottedPage()
   count = 0
   while full.insert(b"x" * 20) is not None:
       count += 1
   print(count, full.free_space())
   # 170 12
   ```
   Each record also costs a 4-byte slot, and the header takes 4 bytes.
4. ```python
   one_row = np.array([12_345])
   print(lines_touched((one_row * rowsz, rowsz)),
         sum(lines_touched((one_row * c.itemsize, c.itemsize)) for c in cols.values()))
   # 1 6
   ```
   The row store needs the line or two that hold the row; the column store needs one line in each of six arrays.
5. ```python
   for capacity in (10, 20, 40):
       print(capacity, hot_workload(BufferPool(capacity), scan_pages=True)[0])
   # 10 505
   # 20 812
   # 40 982
   ```
   A bigger pool gives hot pages longer to be asked for again before scan pages push them out.
6. ```python
   half = SlottedPage()
   used = []
   while (s := half.insert(b"y" * 20)) is not None:
       used.append(s)
   for s in used[::2]:
       half.delete(s)
   before = half.free_space()
   half.compact()
   print(before, half.free_space())
   # 12 1712
   ```

</details>

## 8. Check yourself

1. What is the difference between OLTP and OLAP workloads?
2. Why does a row store read so much unneeded data when scanning one column?
3. What is a slotted page, and why do slot numbers survive compaction?
4. What does a buffer pool do, and how can a large scan harm it?
5. Why does a column layout use fewer cache lines for the same query?
6. Does storing data by column change its total uncompressed size?
7. Which layout suits fetching one complete record by key, and why?

<details>
<summary>Answers</summary>

1. OLTP means many small reads and writes of whole rows by key, with low latency; OLAP means few large scans and aggregations over a few columns of many rows.
2. Pages hold whole rows, so the bytes of one column are scattered between other fields and every page must be read.
3. A page with a directory of `(offset, length)` slots at the front and records packed from the back; compaction moves records but rewrites only the offsets, so `(page, slot)` addresses stay valid.
4. It keeps recently used pages in memory. A scan streams many pages through it and can evict the frequently used ones.
5. The CPU fetches 64-byte lines; in a column array each line holds only values the query needs, whereas in a row layout most of each line is other columns (106,250 lines against 28,706 in our example).
6. No. Both hold the same values; only which bytes sit together changes.
7. A row store, because all the fields are together in one place.

</details>

[Back to Databases](../README.md)
