# Storage Layouts, Column Stores and Analytics (OLTP versus OLAP)

**Prerequisites:** [Indexes and query plans](../indexes-query-plans/README.md), [NoSQL and choosing a database](../nosql/README.md) and [CPU caches and the memory hierarchy](../../00-foundations/computer-basics/cpu-caches-and-memory-hierarchy.md). Basic SQL (`GROUP BY`, joins) is assumed. The LSM tree is covered in [logs, queues and LSM trees](../../11-distributed-systems/messaging-storage/01-logs-queues-and-lsm-trees.md) and B-trees in the indexes topic, so this lesson does not repeat them.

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
print(page.insert(big))                  # 13 bytes of gap, but the holes are scattered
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

Encoding makes it better still: `region` has four distinct values, so a 1-byte code per row (section 4) needs only 3,125 lines instead of 6,250:

```python
uniq, inv = np.unique(cols["region"], return_inverse=True)
codes = inv.astype(np.uint8)
print(uniq.tolist(), codes.dtype, lines_touched((idx * 1, 1)) + col_lines_amount)
# [b'AP', b'EU', b'LA', b'US'] uint8 25581
```

## 4. Compression that columns make easy

Values in one column have the same type and often repeat, so they compress far better than a mixed row. Less data to read also means faster scans.

**Run-length encoding (RLE)** replaces a run of equal values by `(value, count)`. Think of "five 4s in a row" instead of writing `4 4 4 4 4`. It shines on a **sorted, low-cardinality** column and is terrible on shuffled data.

```python
def rle_encode(values):
    runs = []
    for v in values:
        if runs and runs[-1][0] == v:
            runs[-1][1] += 1
        else:
            runs.append([v, 1])
    return [(v, n) for v, n in runs]

def rle_decode(runs):
    return [v for v, n in runs for _ in range(n)]

region_sorted = np.sort(cols["region"])
runs = rle_encode(region_sorted.tolist())
assert rle_decode(runs) == region_sorted.tolist()            # round trip
print(runs)
# [(b'AP', 50025), (b'EU', 50106), (b'LA', 19917), (b'US', 79952)]
RUN_BYTES = 2 + 4                                            # 2-byte value, 4-byte count
unsorted_runs = len(rle_encode(cols["region"].tolist()))
print(region_sorted.nbytes, len(runs) * RUN_BYTES, unsorted_runs, unsorted_runs * RUN_BYTES)
# 400000 24 141058 846348
```

Sorted, 400,000 bytes collapse to 24. Unsorted, there are 141,058 runs and RLE *doubles* the size (846,348 bytes). This is why the **sort order** of a column store matters so much.

**Dictionary encoding** replaces each distinct value by a small integer code and stores the dictionary once. Think of writing "Lahore" once on a legend and using the number 3 on the map.

```python
def dict_encode(values):
    dictionary, inverse = np.unique(values, return_inverse=True)
    dtype = np.uint8 if len(dictionary) <= 256 else np.uint16
    return dictionary, inverse.astype(dtype)

def dict_decode(dictionary, codes):
    return dictionary[codes]

cities = np.array(["Lahore", "Karachi", "Islamabad", "London", "Berlin", "Amsterdam", "Toronto", "Singapore"])
city = cities[rng.integers(0, len(cities), N)]
dictionary, city_codes = dict_encode(city)
assert (dict_decode(dictionary, city_codes) == city).all()   # round trip
raw_bytes = sum(len(c.encode()) for c in city.tolist())
dict_bytes = city_codes.nbytes + sum(len(c.encode()) for c in dictionary.tolist())
print(raw_bytes, dict_bytes, round(raw_bytes / dict_bytes, 1))
# 1474119 200059 7.4
```

**Frame of reference (FOR) and delta encoding** suit numbers that live in a narrow range. FOR stores `min` once and each value as a small offset from it; delta stores each value as the difference from the previous one (perfect for timestamps that only go up). **Bit-packing** then stores each small number in only as many *bits* as it needs.

```python
def for_encode(values):
    base = int(values.min())
    offsets = values - base
    top = int(offsets.max())
    dtype = next(d for d in (np.uint8, np.uint16, np.uint32, np.uint64) if top <= np.iinfo(d).max)
    return base, offsets.astype(dtype)

def for_decode(base, offsets):
    return offsets.astype(np.int64) + base

def delta_encode(values):
    return int(values[0]), np.diff(values)

def delta_decode(first, deltas):
    return np.concatenate([[first], first + np.cumsum(deltas)]).astype(np.int64)

ts = cols["ts"]
base, offs = for_encode(ts)
assert (for_decode(base, offs) == ts).all()
first, deltas = delta_encode(ts)
assert (delta_decode(first, deltas) == ts).all()
dbase, doffs = for_encode(deltas)
print(ts.nbytes, offs.dtype, offs.nbytes, doffs.dtype, doffs.nbytes, int(deltas.min()), int(deltas.max()))
# 1600000 uint32 800000 uint8 199999 1 4

def bitpack(values, width):
    v = np.asarray(values, dtype=np.uint64)
    bits = ((v[:, None] >> np.arange(width, dtype=np.uint64)) & 1).astype(np.uint8)
    return np.packbits(bits.ravel(), bitorder="little")

def bitunpack(packed, width, n):
    bits = np.unpackbits(packed, bitorder="little")[:n * width].reshape(n, width).astype(np.uint64)
    return (bits << np.arange(width, dtype=np.uint64)).sum(axis=1)

width = max(1, int(doffs.max()).bit_length())
packed = bitpack(doffs, width)
assert (bitunpack(packed, width, len(doffs)) == doffs).all()
print(width, packed.nbytes, ts.nbytes // packed.nbytes)
# 2 50000 32
print(bitpack([1, 2, 3, 0], 2).tolist(), format(int(bitpack([1, 2, 3, 0], 2)[0]), "08b"))
# [57] 00111001
```

The timestamps fall from 1,600,000 bytes to 800,000 with FOR alone, to 199,999 with delta + FOR into a byte, and to 50,000 when the 2-bit offsets are packed (32 times smaller). The last line shows the packing: values 1, 2, 3, 0 at 2 bits each become the single byte `00 11 10 01`, read right to left.

## 5. Working on encoded data: late materialisation

A good column engine does not decode first and filter later. It filters **on the codes**, and fetches other columns only for the surviving rows ("late materialisation").

```python
code_eu = int(np.searchsorted(uniq, b"EU"))      # look "EU" up once in the dictionary
mask = codes == code_eu                          # compare 1-byte codes, no string decoding
positions = np.flatnonzero(mask)
amounts = cols["amount"][positions]              # fetch amount only where the filter passed
print(code_eu, len(positions), int(amounts.sum()) // len(positions), amounts.mean())
# 1 50106 25107 25107.249191713567
print(N, len(positions))                         # codes examined versus rows that survive
# 200000 50106
print(N * 6, N + len(positions))                 # values built by "early" full-row versus late
# 1200000 250106
```

Early materialisation (stitching all six columns into rows before filtering) handles 1,200,000 values; late materialisation handles 250,106. Run-length data goes further: a filter on the RLE column examines runs, never rows.

```python
def rle_filter(runs, target):
    out, start = [], 0
    for value, n in runs:
        if value == target:
            out.append((start, start + n))
        start += n
    return out

ranges = rle_filter(runs, b"EU")
print(ranges, len(runs), ranges[0][1] - ranges[0][0])
# [(50025, 100131)] 4 50106
```

Four run headers were inspected and 50,106 matching rows were identified as one contiguous range, without reading a single row.

## 6. Vectorised execution

A classic engine (the "Volcano" or iterator model) passes **one tuple at a time** through each operator; the per-row overhead (function calls, branches) can dominate. A **vectorised** engine passes **batches** (often 1,000 or so values) and runs a tight loop over each batch, which suits caches and CPU SIMD instructions. Below, we count interpreter-level dispatches instead of timing.

```python
def avg_tuple_at_a_time(region_col, amount_col, target):
    dispatches = total = count = 0
    for region, amount in zip(region_col.tolist(), amount_col.tolist()):
        dispatches += 1                      # one pass through the interpreter loop per row
        if region == target:
            total += amount
            count += 1
    return total / count, dispatches

def avg_vectorised(region_col, amount_col, target, batch=1024):
    dispatches = total = count = 0
    for start in range(0, len(region_col), batch):
        r = region_col[start:start + batch]
        a = amount_col[start:start + batch]
        keep = r == target                   # 1 call: compare a whole batch
        total += int(a[keep].sum())          # 2 calls: select, then add up
        count += int(keep.sum())             # 1 call: count
        dispatches += 4
    return total / count, dispatches

slow = avg_tuple_at_a_time(cols["region"], cols["amount"], b"EU")
fast = avg_vectorised(cols["region"], cols["amount"], b"EU")
print(slow, fast, slow[0] == fast[0])
# (25107.249191713567, 200000) (25107.249191713567, 784) True
```

Same answer, 200,000 loop passes versus 784 batch calls. In a compiled engine the saving is of the same shape: per-row interpretation overhead is paid once per batch.

## 7. Partitioning and zone maps

Even the best scan is wasted if it reads data that cannot match. A **zone map** stores the **min and max of each block**; a block whose range misses the query range is skipped without being read. It is the column store's cheap cousin of an index. **Partitioning** does the same at coarser grain: data is split into files by a key (say, by hour) and the planner reads only partitions the predicate can reach.

```python
class ZoneMap:
    def __init__(self, column, block=1000):
        self.column, self.block = column, block
        starts = np.arange(0, len(column), block)
        self.mins = np.minimum.reduceat(column, starts)
        self.maxs = np.maximum.reduceat(column, starts)

    def count_between(self, lo, hi):
        scanned = values_touched = matches = 0
        for b in range(len(self.mins)):
            if self.maxs[b] < lo or self.mins[b] > hi:
                continue                      # no value in this block can match: skip it
            chunk = self.column[b * self.block:(b + 1) * self.block]
            scanned += 1
            values_touched += len(chunk)
            matches += int(((chunk >= lo) & (chunk <= hi)).sum())
        return matches, scanned, len(self.mins) - scanned, values_touched

lo, hi = int(ts[100_000]), int(ts[102_000])
shuffled = ts[np.random.default_rng(7).permutation(N)]
print(int(((ts >= lo) & (ts <= hi)).sum()))
# 2001
print(ZoneMap(ts).count_between(lo, hi))        # (matches, blocks scanned, skipped, values touched)
# (2001, 3, 197, 3000)
print(ZoneMap(shuffled).count_between(lo, hi))
# (2001, 200, 0, 200000)
part = ts // 3600                                # partition by hour
print(len(np.unique(part)), hi // 3600 - lo // 3600 + 1)
# 139 3
```

Both give the same 2,001 matches. On time-ordered data only 3 of 200 blocks are read (3,000 values); on shuffled data the min/max of every block spans nearly everything, so nothing is skipped (200,000 values). Hour partitioning would read 3 of the 139 partitions. The lesson: **zone maps are only as good as the data's physical order**, which is why warehouses let you choose a sort or clustering key.

## 8. Star schema and a small warehouse

Warehouses usually model data as a **star**: one big **fact table** (one row per event: a sale, a click) holding numbers and foreign keys, surrounded by small **dimension tables** (product, store, date) holding the descriptive text you group and filter by. Facts are narrow and huge; dimensions are wide and tiny, so joins are cheap.

```python
wh = sqlite3.connect(":memory:")
wh.executescript("""
CREATE TABLE dim_product (product_id INTEGER PRIMARY KEY, name TEXT, category TEXT);
CREATE TABLE dim_store   (store_id INTEGER PRIMARY KEY, city TEXT, region TEXT);
CREATE TABLE dim_date    (date_id INTEGER PRIMARY KEY, month INTEGER, quarter INTEGER);
CREATE TABLE fact_sales  (date_id INT, product_id INT, store_id INT, qty INT, amount INT);
""")
rnd = random.Random(7)
categories = ["Books", "Games", "Garden"]
regions = ["EU", "US", "AP"]
wh.executemany("INSERT INTO dim_product VALUES (?,?,?)",
               [(p, f"item{p}", categories[p % 3]) for p in range(1, 13)])
wh.executemany("INSERT INTO dim_store VALUES (?,?,?)",
               [(s, f"city{s}", regions[s % 3]) for s in range(1, 7)])
wh.executemany("INSERT INTO dim_date VALUES (?,?,?)", [(m, m, (m - 1) // 3 + 1) for m in range(1, 13)])

def fact_row():
    qty = rnd.randint(1, 5)
    return (rnd.randint(1, 12), rnd.randint(1, 12), rnd.randint(1, 6), qty, qty * rnd.randint(500, 3000))

wh.executemany("INSERT INTO fact_sales VALUES (?,?,?,?,?)", [fact_row() for _ in range(3000)])
wh.execute("""CREATE VIEW sales_flat AS
SELECT p.category, s.region, d.quarter, f.amount
FROM fact_sales f JOIN dim_product p USING (product_id)
                  JOIN dim_store s USING (store_id)
                  JOIN dim_date d USING (date_id)""")
flat_rows = wh.execute("SELECT category, region, quarter, amount FROM sales_flat").fetchall()
print(wh.execute("SELECT count(*) FROM fact_sales").fetchone()[0], len(flat_rows))
# 3000 3000
```

A **rollup** gives totals at each level of a hierarchy (category and region, then category alone, then the grand total); a **cube** gives every combination of the grouping columns. Many engines offer `GROUP BY ROLLUP/CUBE`; SQLite does not, so we build both from "grouping sets" in Python and check them against a `UNION ALL` of ordinary `GROUP BY` queries in SQLite. (The SQL text is assembled from our own fixed column names, never from user input.)

```python
dims = ["category", "region", "quarter"]
flat = dict(zip(dims + ["amount"], map(list, zip(*flat_rows))))

def group_sets_python(columns, dims, sets):
    out = {}
    for chosen in sets:
        for i, amount in enumerate(columns["amount"]):
            key = tuple(columns[d][i] if d in chosen else None for d in dims)
            out[key] = out.get(key, 0) + amount
    return out

def group_sets_sql(db, dims, sets):
    parts = []
    for chosen in sets:
        select = ", ".join(d if d in chosen else "NULL" for d in dims)
        group = " GROUP BY " + ", ".join(chosen) if chosen else ""
        parts.append("SELECT " + select + ", SUM(amount) FROM sales_flat" + group)
    return {tuple(r[:-1]): r[-1] for r in db.execute(" UNION ALL ".join(parts))}

def rollup_sets(dims):
    return [tuple(dims[:k]) for k in range(len(dims), -1, -1)]

def cube_sets(dims):
    return [c for k in range(len(dims), -1, -1) for c in combinations(dims, k)]

two = ["category", "region"]
rollup_py = group_sets_python(flat, two, rollup_sets(two))
rollup_sq = group_sets_sql(wh, two, rollup_sets(two))
print(len(rollup_py), rollup_py == rollup_sq)
# 13 True
for key in sorted(rollup_py, key=lambda k: tuple("~" if v is None else v for v in k)):
    print(key, rollup_py[key])
# ('Books', 'AP') 1735340
# ('Books', 'EU') 1793129
# ('Books', 'US') 1954068
# ('Books', None) 5482537
# ('Games', 'AP') 1648801
# ('Games', 'EU') 1810309
# ('Games', 'US') 1644913
# ('Games', None) 5104023
# ('Garden', 'AP') 1783276
# ('Garden', 'EU') 1817727
# ('Garden', 'US') 1410574
# ('Garden', None) 5011577
# (None, None) 15598137

cube_py = group_sets_python(flat, dims, cube_sets(dims))
cube_sq = group_sets_sql(wh, dims, cube_sets(dims))
print(len(cube_sets(dims)), len(cube_py), cube_py == cube_sq, cube_py[(None, None, None)])
# 8 80 True 15598137
```

A **pivot** turns one dimension's values into columns. Here, total amount (in cents) per category by quarter, checked against SQL `SUM(CASE WHEN ...)`:

```python
pivot_sql = wh.execute("""SELECT category,
       SUM(CASE WHEN quarter = 1 THEN amount ELSE 0 END),
       SUM(CASE WHEN quarter = 2 THEN amount ELSE 0 END),
       SUM(CASE WHEN quarter = 3 THEN amount ELSE 0 END),
       SUM(CASE WHEN quarter = 4 THEN amount ELSE 0 END)
FROM sales_flat GROUP BY category ORDER BY category""").fetchall()
cat_index = {c: i for i, c in enumerate(categories)}
grid = np.zeros((3, 4), dtype=np.int64)
np.add.at(grid, ([cat_index[c] for c in flat["category"]], [q - 1 for q in flat["quarter"]]), flat["amount"])
print(grid.tolist() == [list(r[1:]) for r in pivot_sql])
# True
print("category".ljust(9) + "".join(q.rjust(9) for q in ("Q1", "Q2", "Q3", "Q4")))
for c, row in zip(categories, grid):
    print(c.ljust(9) + "".join(str(v).rjust(9) for v in row))
# category        Q1       Q2       Q3       Q4
# Books      1453242  1402111  1316902  1310282
# Games      1351120  1233542  1181975  1337386
# Garden     1345077  1232796  1206072  1227632
```

## 9. Getting data in: ETL, ELT, batch and streaming

Analytical data usually comes from the OLTP systems, not typed in. Two patterns:

- **ETL** (extract, transform, load): clean and reshape data *before* loading it into the warehouse. Good when the warehouse is small or expensive, or when sensitive fields must be removed first.
- **ELT**: load raw data first, then transform *inside* the warehouse with SQL. Cheap storage and fast column engines made this popular: raw data is kept, and transformations can be re-run.

Separately, **batch** processing loads big chunks on a schedule (nightly, hourly); **streaming** processes events continuously (through a log such as the one in the LSM lesson) so dashboards stay minutes or seconds fresh. Batch is simpler and cheaper; streaming is needed only when freshness really matters. Many systems mix them: stream into a landing area, merge in micro-batches.

## 10. Where it shows up in real systems

(Described from general knowledge; details vary by version and product, so check each system's documentation.)

- **Parquet and ORC** are open columnar *file* formats. A Parquet file is split into row groups, each holding column chunks with dictionary/RLE/bit-packed encodings, a general compressor, and per-chunk min/max statistics that engines use like zone maps. Spark, DuckDB, ClickHouse and cloud warehouses can all read Parquet.
- **ClickHouse** is a column-store database built around data kept sorted by a chosen key, with a sparse index that skips ranges of rows.
- **DuckDB** is an embedded, in-process analytical database (think "SQLite for analytics") with vectorised execution; it can query Parquet files directly.
- **BigQuery, Snowflake and Redshift** are cloud warehouses. BigQuery and Snowflake separate storage from compute, so you can scale each independently; Snowflake prunes data using metadata about micro-partitions; Redshift uses columnar storage with sort and distribution keys and zone maps.
- **The lakehouse** idea puts open table formats (such as Apache Iceberg, Delta Lake and Apache Hudi) on top of Parquet files in cheap object storage, adding transactions, schema evolution and snapshots, so one copy of data serves both BI and data science.
- **HTAP** (hybrid transactional/analytical processing) tries to serve both workloads from one system, usually by keeping a row store for transactions and a column copy for analytics (several distributed SQL and in-memory databases do this). It works, but the two layouts pull in opposite directions (section 1), so the column side is typically a replica kept in sync, and a heavy analytical query can still compete with transactions for resources. One engine rarely does both *best*; many teams keep an OLTP database plus a separate warehouse instead.

| Situation | Choose |
|-----------|--------|
| Orders, accounts, inventory: many small updates by key | Row store (PostgreSQL, MySQL) |
| Dashboards over billions of events, mostly appended | Column store or warehouse |
| Single analyst, files on disk, no server | DuckDB over Parquet |
| Analytics on fresh data without a second system, moderate scale | HTAP engine or a read replica with a column index |
| Huge raw data for BI and ML together | Lakehouse (Parquet plus a table format) |
| Key-value lookups at huge scale | NoSQL store (see the NoSQL lesson) |

## 11. Common mistakes

- Running heavy analytics on the production OLTP database: big scans evict the hot pages (section 2) and slow every user. Use a replica or a warehouse.
- `SELECT *` on a column store: it reads every column's bytes (section 3), throwing away the main advantage. Name the columns you need.
- Many tiny files (for example a Parquet file per event or per minute): per-file overhead and metadata dominate. Compact into files of a sensible size.
- A poorly chosen sort key or partition key: unsorted data defeats RLE and zone maps (sections 4 and 7), and a high-cardinality partition key creates millions of partitions.
- Expecting a column store to handle frequent single-row updates: each row lives in many places, so row-level writes are expensive. Batch them.
- Dictionary-encoding a column with nearly unique values (such as ids): the dictionary becomes as big as the data.
- Summing money as floating point instead of integer cents (or decimals).

## 12. Two real-world examples

**Example 1: The slow dashboard.** A shop's order system ran on PostgreSQL, and the management dashboard queried the same database for revenue by region and month. At each refresh, response times for checkout became erratic, because the analytical scans competed with transactions for memory and I/O. Copying the orders into a column store each night (ELT) and pointing the dashboard at it removed the interference, and the dashboard queries also touched far less data because they needed three columns of a table with dozens.

**Example 2: Clustering by time.** A team stored event data in Parquet files in arbitrary order. Queries for "last hour" still opened nearly every file, since each file's min/max time range spanned the whole day. After rewriting the data sorted by event time and partitioned by day, the same query could skip almost every file using the statistics, exactly the effect seen in section 7 between ordered and shuffled data.

## 13. Practice

1. Using `scan_cost`, find the pages to scan one 4-byte column in a row store of 50 million 120-byte rows, versus the column alone.
2. Show that RLE can lose even on a two-value column by encoding a perfectly alternating `EU, US, EU, US...` column of 10,000 values.
3. Write `choose_encoding(values)` that estimates the size under raw, RLE, dictionary and FOR and picks the smallest, then try it on several columns.
4. Compare zone map block sizes 100, 1,000 and 10,000 for the time-window query. What is the trade-off?
5. Compute total `amount` per region using the dictionary codes and `np.bincount`, and check against SQLite's `GROUP BY`.
6. How many bytes does a full scan of `SELECT amount` cost in the column layout compared with `SELECT *`?

<details>
<summary>Solutions</summary>

1. ```python
   print(scan_cost(50_000_000, 120, 4))
   # (33, 1515152, 48829)
   ```
   33 rows fit per page, so the row store reads 1,515,152 pages against 48,829 for the lone column, about 31 times more.
2. ```python
   alternating = [b"EU", b"US"] * 5000
   print(len(rle_encode(alternating)) * RUN_BYTES, len(alternating) * 2)
   # 60000 20000
   ```
   Every value starts a new run, so RLE needs 10,000 runs of 6 bytes (60,000) against 20,000 raw: three times worse. RLE needs runs, not just few distinct values.
3. ```python
   def choose_encoding(values):
       n, size = len(values), values.dtype.itemsize
       sizes = {"raw": n * size}
       runs_n = int(np.count_nonzero(values[1:] != values[:-1])) + 1
       sizes["rle"] = runs_n * (size + 4)
       distinct = len(np.unique(values))
       if distinct <= 65536:
           sizes["dict"] = n * (1 if distinct <= 256 else 2) + distinct * size
       if values.dtype.kind in "iu":
           sizes["for"] = for_encode(values)[1].nbytes
       best = min(sizes, key=sizes.get)
       return best, sizes

   for name, col in [("region (sorted)", region_sorted), ("city", city), ("ts", cols["ts"]),
                     ("amount", cols["amount"]), ("customer_id", cols["customer_id"])]:
       print(name, choose_encoding(col)[0])
   # region (sorted) rle
   # city dict
   # ts for
   # amount for
   # customer_id for
   print(choose_encoding(cols["customer_id"])[1])
   # {'raw': 800000, 'rle': 1599720, 'dict': 420000, 'for': 400000}
   ```
   Real engines also combine schemes (for example delta, then FOR, then bit-packing).
4. ```python
   for block in (100, 1000, 10_000):
       _, scanned, skipped, touched = ZoneMap(ts, block).count_between(lo, hi)
       print(block, scanned, skipped, touched)
   # 100 21 1979 2100
   # 1000 3 197 3000
   # 10000 1 19 10000
   ```
   Smaller blocks skip more precisely (2,100 values touched) but need more min/max entries (2,000 against 20); larger blocks have tiny metadata but read more unneeded data.
5. ```python
   by_region = np.bincount(codes, weights=cols["amount"], minlength=len(uniq))
   sql_totals = dict(db.execute("SELECT region, SUM(amount) FROM sales GROUP BY region").fetchall())
   print({r.decode(): int(t) for r, t in zip(uniq, by_region)} == sql_totals)
   # True
   print(sql_totals)
   # {'AP': 1268290521, 'EU': 1258023828, 'LA': 505312569, 'US': 2019757215}
   ```
   The codes are used directly as array indexes, so no strings are touched during aggregation.
6. ```python
   one = cols["amount"].nbytes
   everything = sum(c.nbytes for c in cols.values())
   print(one, everything, everything // one)
   # 1600000 6800000 4
   ```
   `SELECT *` reads all 6.8 MB, 4 times as much as the 1.6 MB for `amount` alone, and the ratio grows with the number of columns.

</details>

## 14. Check yourself

1. What is the difference between OLTP and OLAP workloads?
2. Why does a row store read so much unneeded data when scanning one column?
3. What is a slotted page, and why do slot numbers survive compaction?
4. Why does a column layout use fewer cache lines for the same query?
5. When is run-length encoding good, and when does it backfire?
6. What is dictionary encoding, and how does it let you filter without decoding?
7. What is a zone map, and why does data order matter for it?
8. Why is HTAP hard, and why do many teams keep a separate warehouse?

<details>
<summary>Answers</summary>

1. OLTP means many small reads and writes of whole rows by key, with low latency; OLAP means few large scans and aggregations over a few columns of many rows.
2. Pages hold whole rows, so the bytes of one column are scattered between other fields and every page must be read.
3. A page with a directory of `(offset, length)` slots at the front and records packed from the back; compaction moves records but rewrites only the offsets, so `(page, slot)` addresses stay valid.
4. The CPU fetches 64-byte lines; in a column array each line holds only values the query needs, whereas in a row layout most of each line is other columns (106,250 lines against 28,706 in our example).
5. Good on sorted, low-cardinality columns (long runs); bad on shuffled or alternating data, where nearly every value starts a new run and the encoding is bigger than the raw data.
6. Replacing each distinct value with a small integer code and keeping a lookup table; to filter `region = 'EU'` you look up the code once and compare integer codes.
7. Min and max per block, used to skip blocks that cannot match; if the data is not clustered on the filtered column every block's range is wide and nothing is skipped.
8. Row layout suits transactions and column layout suits scans, so one engine tends to keep two copies or compromise; analytics can also compete with transactions for resources.

</details>

[Back to Databases](../README.md)
