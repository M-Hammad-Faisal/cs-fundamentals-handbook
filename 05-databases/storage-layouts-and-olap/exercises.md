# Storage Layouts and Analytics: Exercises

These problems go with the [Storage Layouts and Analytics lesson](README.md). Try each one before opening its solution.

## Problems

### Row Stores and Column Stores

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# [0, 1, 2, 3, None] 13
page.delete(1)
page.delete(3)
# None (2, 'EU', 19.0, 'Chen') 13
big = encode_row(99, "US", 1.0, "Fatima-bint-Abdullah")
# None
page.compact()
# 72
# 1 (99, 'US', 1.0, 'Fatima-bint-Abdullah')
# (2, 'EU', 19.0, 'Chen')

def scan_cost(n_rows, row_bytes, col_bytes, page_size=PAGE_SIZE):
    rows_per_page = (page_size - HEADER.size) // (row_bytes + SLOT.size)
    row_pages = math.ceil(n_rows / rows_per_page)           # pages a row store must read
    col_pages = math.ceil(n_rows * col_bytes / page_size)   # pages if the column were stored alone
    return rows_per_page, row_pages, col_pages

rpp, row_pages, col_pages = scan_cost(10_000_000, 100, 8)
# 39 256411 19532 13.1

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

# (992, 8)
# (505, 1495)

N = 200_000
rng = np.random.default_rng(42)
row_dtype = np.dtype([("order_id", "<i8"), ("customer_id", "<i4"), ("product_id", "<i4"),
                      ("region", "S2"), ("ts", "<i8"), ("amount", "<i8")])
# 34 {'order_id': 0, 'customer_id': 8, 'product_id': 12, 'region': 16, 'ts': 18, 'amount': 26}
rows = np.zeros(N, dtype=row_dtype)
rows["order_id"] = np.arange(N)
rows["customer_id"] = rng.integers(1, 5001, N)
rows["product_id"] = rng.integers(1, 201, N)
rows["region"] = np.array([b"EU", b"US", b"AP", b"LA"])[rng.choice(4, N, p=[0.25, 0.40, 0.25, 0.10])]
rows["ts"] = 1_700_000_000 + np.cumsum(rng.integers(1, 5, N))
rows["amount"] = rng.integers(500, 50_000, N)
cols = {name: np.ascontiguousarray(rows[name]) for name in row_dtype.names}
# {'order_id': 8, 'customer_id': 4, 'product_id': 4, 'region': 2, 'ts': 8, 'amount': 8} 6800000 6800000

eu = cols["region"] == b"EU"
# 50106 25107.249191713567
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE sales (order_id INT, customer_id INT, product_id INT, region TEXT, ts INT, amount INT)")
db.executemany("INSERT INTO sales VALUES (?,?,?,?,?,?)",
               zip(cols["order_id"].tolist(), cols["customer_id"].tolist(), cols["product_id"].tolist(),
                   [r.decode() for r in cols["region"].tolist()], cols["ts"].tolist(), cols["amount"].tolist()))
# 25107.249191713567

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
# 106250 6250 22456 28706
# 6800000 1837184
# 1661 489

uniq, inv = np.unique(cols["region"], return_inverse=True)
codes = inv.astype(np.uint8)
# [b'AP', b'EU', b'LA', b'US'] uint8 25581
```

</details>

1. Using `scan_cost`, find the pages to scan one 4-byte column in a row store of 50 million 120-byte rows, versus the column alone.
2. How many bytes does a full scan of `SELECT amount` cost in the column layout compared with `SELECT *`?
3. Insert 20-byte records into an empty 4 KB `SlottedPage` until one is refused. How many fit, and why is it not 204?
4. Fetch one whole row (`order_id` 12,345) in both layouts and count the distinct 64-byte lines touched.
5. Rerun `hot_workload` with scans and pool capacities 10, 20 and 40. What happens to the hits?
6. Delete every other record from a full page. How much contiguous free space is there before and after `compact()`?

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(scan_cost(50_000_000, 120, 4))
   # (33, 1515152, 48829)
   ```
   33 rows fit per page, so the row store reads 1,515,152 pages against 48,829 for the lone column, about 31 times more.
2. ```python no-run
   one = cols["amount"].nbytes
   everything = sum(c.nbytes for c in cols.values())
   print(one, everything, everything / one)
   # 1600000 6800000 4.25
   ```
   `SELECT *` reads all 6.8 MB against 1.6 MB for `amount` alone, and the ratio grows with the number of columns.
3. ```python no-run
   full = SlottedPage()
   count = 0
   while full.insert(b"x" * 20) is not None:
       count += 1
   print(count, full.free_space())
   # 170 12
   ```
   Each record also costs a 4-byte slot, and the header takes 4 bytes.
4. ```python no-run
   one_row = np.array([12_345])
   print(lines_touched((one_row * rowsz, rowsz)),
         sum(lines_touched((one_row * c.itemsize, c.itemsize)) for c in cols.values()))
   # 1 6
   ```
   The row store needs the line or two that hold the row; the column store needs one line in each of six arrays.
5. ```python no-run
   for capacity in (10, 20, 40):
       print(capacity, hot_workload(BufferPool(capacity), scan_pages=True)[0])
   # 10 505
   # 20 812
   # 40 982
   ```
   A bigger pool gives hot pages longer to be asked for again before scan pages push them out.
6. ```python no-run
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

### Compression and Fast Scans

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math, sqlite3
import numpy as np

N = 200_000                                      # the same seeded sales data as the row and column lesson
rng = np.random.default_rng(42)
row_dtype = np.dtype([("order_id", "<i8"), ("customer_id", "<i4"), ("product_id", "<i4"),
                      ("region", "S2"), ("ts", "<i8"), ("amount", "<i8")])
rows = np.zeros(N, dtype=row_dtype)
rows["order_id"] = np.arange(N)
rows["customer_id"] = rng.integers(1, 5001, N)
rows["product_id"] = rng.integers(1, 201, N)
rows["region"] = np.array([b"EU", b"US", b"AP", b"LA"])[rng.choice(4, N, p=[0.25, 0.40, 0.25, 0.10])]
rows["ts"] = 1_700_000_000 + np.cumsum(rng.integers(1, 5, N))
rows["amount"] = rng.integers(500, 50_000, N)    # cents
cols = {name: np.ascontiguousarray(rows[name]) for name in row_dtype.names}

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE sales (region TEXT, amount INT)")
db.executemany("INSERT INTO sales VALUES (?,?)",
               zip([r.decode() for r in cols["region"].tolist()], cols["amount"].tolist()))
uniq, inv = np.unique(cols["region"], return_inverse=True)
codes = inv.astype(np.uint8)                     # one small code per row
# [b'AP', b'EU', b'LA', b'US'] 200000 400000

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
# [(b'AP', 50025), (b'EU', 50106), (b'LA', 19917), (b'US', 79952)]
RUN_BYTES = 2 + 4                                            # 2-byte value, 4-byte count
unsorted_runs = len(rle_encode(cols["region"].tolist()))
# 400000 24 141058 846348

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
# 1474119 200059 7.4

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
# 2 50000 32
# [57] 00111001

code_eu = int(np.searchsorted(uniq, b"EU"))      # look "EU" up once in the dictionary
mask = codes == code_eu                          # compare 1-byte codes, no string decoding
positions = np.flatnonzero(mask)
amounts = cols["amount"][positions]              # fetch amount only where the filter passed
# 1 50106 25107 25107.249191713567
# 200000 50106
# 1200000 250106

def rle_filter(runs, target):
    out, start = [], 0
    for value, n in runs:
        if value == target:
            out.append((start, start + n))
        start += n
    return out

ranges = rle_filter(runs, b"EU")
# [(50025, 100131)] 4 50106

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
# (25107.249191713567, 200000) (25107.249191713567, 784) True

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
# 2001
# (2001, 3, 197, 3000)
# (2001, 200, 0, 200000)
part = ts // 3600                                # partition by hour
# 139 3
```

</details>

1. Show that RLE can lose even on a two-value column by encoding a perfectly alternating `EU, US, EU, US...` column of 10,000 values.
2. Write `choose_encoding(values)` that estimates the size under raw, RLE, dictionary and FOR and picks the smallest, then try it on several columns.
3. Compare zone map block sizes 100, 1,000 and 10,000 for the time-window query. What is the trade-off?
4. Compute total `amount` per region using the dictionary codes and `np.bincount`, and check against SQLite's `GROUP BY`.
5. How many bits per value does `product_id` (1 to 200) need, and how small does bit-packing make the column?
6. Sum `amount` over a run-length encoded column without decoding it: given runs of `(value, count)`, compute the total.

<details>
<summary>Solutions</summary>

1. ```python no-run
   alternating = [b"EU", b"US"] * 5000
   print(len(rle_encode(alternating)) * RUN_BYTES, len(alternating) * 2)
   # 60000 20000
   ```
   Every value starts a new run, so RLE needs 10,000 runs of 6 bytes (60,000) against 20,000 raw: three times worse. RLE needs runs, not just few distinct values.
2. ```python no-run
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
3. ```python no-run
   for block in (100, 1000, 10_000):
       _, scanned, skipped, touched = ZoneMap(ts, block).count_between(lo, hi)
       print(block, scanned, skipped, touched)
   # 100 21 1979 2100
   # 1000 3 197 3000
   # 10000 1 19 10000
   ```
   Smaller blocks skip more precisely (2,100 values touched) but need more min/max entries (2,000 against 20); larger blocks have tiny metadata but read more unneeded data.
4. ```python no-run
   by_region = np.bincount(codes, weights=cols["amount"], minlength=len(uniq))
   sql_totals = dict(db.execute("SELECT region, SUM(amount) FROM sales GROUP BY region").fetchall())
   print({r.decode(): int(t) for r, t in zip(uniq, by_region)} == sql_totals)
   # True
   print(sorted(sql_totals.items()))
   # [('AP', 1268290521), ('EU', 1258023828), ('LA', 505312569), ('US', 2019757215)]
   ```
   The codes are used directly as array indexes, so no strings are touched during aggregation.
5. ```python no-run
   products = cols["product_id"]
   bits = int(products.max()).bit_length()
   print(bits, products.nbytes, bitpack(products, bits).nbytes)
   # 8 800000 200000
   ```
6. ```python no-run
   amount_runs = rle_encode(np.sort(cols["amount"]).tolist())
   print(sum(v * n for v, n in amount_runs) == int(cols["amount"].sum()), len(amount_runs) < N)
   # True True
   ```
   Each run contributes `value * count`, so the work grows with the number of runs, not rows.

</details>

### Warehouses

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import sqlite3, random
from itertools import combinations
import numpy as np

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
# 3000 3000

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
# 8 80 True 15598137

pivot_sql = wh.execute("""SELECT category,
       SUM(CASE WHEN quarter = 1 THEN amount ELSE 0 END),
       SUM(CASE WHEN quarter = 2 THEN amount ELSE 0 END),
       SUM(CASE WHEN quarter = 3 THEN amount ELSE 0 END),
       SUM(CASE WHEN quarter = 4 THEN amount ELSE 0 END)
FROM sales_flat GROUP BY category ORDER BY category""").fetchall()
cat_index = {c: i for i, c in enumerate(categories)}
grid = np.zeros((3, 4), dtype=np.int64)
np.add.at(grid, ([cat_index[c] for c in flat["category"]], [q - 1 for q in flat["quarter"]]), flat["amount"])
# True
for c, row in zip(categories, grid):
    print(c.ljust(9) + "".join(str(v).rjust(9) for v in row))
# category        Q1       Q2       Q3       Q4
# Books      1453242  1402111  1316902  1310282
# Games      1351120  1233542  1181975  1337386
# Garden     1345077  1232796  1206072  1227632

h = sqlite3.connect(":memory:")
h.executescript("""
CREATE TABLE dim_store (store_key INTEGER PRIMARY KEY, store_code TEXT, region TEXT, valid_from TEXT, valid_to TEXT);
CREATE TABLE fact_sales (day TEXT, store_key INT, amount INT);
INSERT INTO dim_store VALUES (1, 'S1', 'EU', '2025-01-01', '9999-12-31');
INSERT INTO fact_sales VALUES ('2025-02-10', 1, 100), ('2025-03-05', 1, 200);
""")
by_region = "SELECT region, SUM(amount) FROM fact_sales JOIN dim_store USING (store_key) GROUP BY region ORDER BY region"

h.execute("SAVEPOINT try_type1")
h.execute("UPDATE dim_store SET region = 'US' WHERE store_code = 'S1'")     # type 1: overwrite
# [('US', 300)]
h.execute("ROLLBACK TO try_type1")

h.execute("UPDATE dim_store SET valid_to = '2025-06-01' WHERE store_key = 1")    # type 2: close the old row
h.execute("INSERT INTO dim_store VALUES (2, 'S1', 'US', '2025-06-01', '9999-12-31')")

def load_sale(day, store_code, amount):
    key = h.execute("SELECT store_key FROM dim_store WHERE store_code = ? AND ? >= valid_from AND ? < valid_to",
                    (store_code, day, day)).fetchone()[0]
    h.execute("INSERT INTO fact_sales VALUES (?,?,?)", (day, key, amount))

load_sale("2025-07-20", "S1", 500)
# [('EU', 300), ('US', 500)]

target = sqlite3.connect(":memory:")
target.execute("CREATE TABLE sales (sale_id INTEGER PRIMARY KEY, amount INT, updated INT)")
source = [(1, 100, 10), (2, 250, 11), (3, 80, 12)]                 # (sale_id, amount, updated)

def load(watermark):
    batch = [r for r in source if r[2] > watermark]
    target.executemany("""INSERT INTO sales VALUES (?,?,?) ON CONFLICT(sale_id)
                          DO UPDATE SET amount = excluded.amount, updated = excluded.updated""", batch)
    return len(batch), max([watermark] + [r[2] for r in batch])

def totals():
    return target.execute("SELECT COUNT(*), SUM(amount) FROM sales").fetchone()

sent, mark = load(0)
# 3 12 (3, 430)
load(0)                                                            # the same batch again, after a "crash"
# (3, 430)
source.append((2, 300, 13))                                        # sale 2 was corrected at the source
sent, mark = load(mark)
# 1 13 (3, 480)

wh.execute("""CREATE TABLE summary AS
SELECT category, quarter, SUM(amount) AS total FROM sales_flat GROUP BY category, quarter""")
# 12 15598137
wh.execute("INSERT INTO fact_sales VALUES (1, 3, 1, 1, 1000)")
# 1000
```

</details>

1. In the warehouse of section 2, list total amount per store region, highest first.
2. How many grouping sets do `rollup_sets` and `cube_sets` produce for four columns?
3. Compute each category's share of the grand total as a percentage with one decimal place.
4. In the type 2 example, find the region that was current for store `S1` on 2025-04-01 and on 2025-06-01.
5. Refresh the stale `summary` table from section 7 and check that the difference is zero.
6. Load the batch `[(3, 80, 12), (4, 40, 14)]` into the section 6 target twice. What are the final count and total?

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(wh.execute("""SELECT region, SUM(amount) AS total FROM fact_sales JOIN dim_store USING (store_id)
                       GROUP BY region ORDER BY total DESC""").fetchall())
   # [('EU', 5421165), ('AP', 5167417), ('US', 5010555)]
   ```
2. ```python no-run
   four = ["a", "b", "c", "d"]
   print(len(rollup_sets(four)), len(cube_sets(four)))
   # 5 16
   ```
   A rollup grows by one per column; a cube doubles.
3. ```python no-run
   grand = rollup_py[(None, None)]
   print([(c, round(100 * rollup_py[(c, None)] / grand, 1)) for c in categories])
   # [('Books', 35.1), ('Games', 32.7), ('Garden', 32.1)]
   ```
4. ```python no-run
   for day in ("2025-04-01", "2025-06-01"):
       print(day, h.execute("SELECT region FROM dim_store WHERE store_code = 'S1' AND ? >= valid_from AND ? < valid_to",
                            (day, day)).fetchone()[0])
   # 2025-04-01 EU
   # 2025-06-01 US
   ```
   The ranges include the start and exclude the end, so exactly one version matches any day.
5. ```python no-run
   wh.execute("DELETE FROM summary")
   wh.execute("INSERT INTO summary SELECT category, quarter, SUM(amount) FROM sales_flat GROUP BY category, quarter")
   print(wh.execute("SELECT (SELECT SUM(amount) FROM sales_flat) - (SELECT SUM(total) FROM summary)").fetchone()[0])
   # 0
   ```
6. ```python no-run
   source[:] = [(3, 80, 12), (4, 40, 14)]
   load(0); load(0)
   print(totals())
   # (4, 520)
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Row Stores and Column Stores](01-row-stores-and-column-stores.md) · [Compression and Fast Scans](02-compression-and-fast-scans.md) · [Warehouses](03-warehouses-star-schemas-and-pipelines.md)
