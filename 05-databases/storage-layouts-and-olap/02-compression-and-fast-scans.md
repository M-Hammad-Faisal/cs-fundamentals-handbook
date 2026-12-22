# Compression and Fast Scans: Encodings, Late Materialisation and Zone Maps

**Prerequisites:** [Row stores and column stores](01-row-stores-and-column-stores.md) and, for the iterator model, [query execution](../query-execution-and-optimization/01-operators-and-the-iterator-model.md). This lesson uses NumPy.

## 1. In plain words

A column holds many values of one kind, often repeating. That makes three shortcuts possible. **Compress** it, like writing "20 x EU" instead of EU twenty times. **Work on the short form**, without expanding it first. And **skip** whole blocks whose smallest and largest values show they cannot match, like ignoring a drawer labelled "A to F" when you want "Smith".

The code below rebuilds the sales table used in the previous lesson.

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
print(uniq.tolist(), codes.nbytes, cols["region"].nbytes)
# [b'AP', b'EU', b'LA', b'US'] 200000 400000
```

## 2. Compression that columns make easy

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

## 3. Working on encoded data: late materialisation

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

## 4. Vectorised execution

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

## 5. Partitioning and zone maps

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
print(ZoneMap(ts).count_between(lo, hi))        # tuple is (matches, blocks scanned, skipped, values touched)
# (2001, 3, 197, 3000)
print(ZoneMap(shuffled).count_between(lo, hi))
# (2001, 200, 0, 200000)
part = ts // 3600                                # partition by hour
print(len(np.unique(part)), hi // 3600 - lo // 3600 + 1)
# 139 3
```

Both give the same 2,001 matches. On time-ordered data only 3 of 200 blocks are read (3,000 values); on shuffled data the min/max of every block spans nearly everything, so nothing is skipped (200,000 values). Hour partitioning would read 3 of the 139 partitions. The lesson: **zone maps are only as good as the data's physical order**, which is why warehouses let you choose a sort or clustering key.

## 6. What changes in real systems

- Encodings are chosen per chunk of a column, often layered (dictionary, then run-length or bit-packing) and followed by a general-purpose compressor.
- A general compressor saves space but must be undone before reading; lightweight encodings can often be queried directly.
- Filters and aggregates use CPU vector instructions over batches.
- Skipping data comes in several forms: zone maps, partitions, and Bloom filters that answer "definitely not here" for equality lookups.

## 7. Common mistakes

- Many tiny files (for example a Parquet file per event or per minute): per-file overhead and metadata dominate. Compact into files of a sensible size.
- A poorly chosen sort key or partition key: unsorted data defeats RLE and zone maps (sections 2 and 5), and a high-cardinality partition key creates millions of partitions.
- Dictionary-encoding a column with nearly unique values (such as ids): the dictionary becomes as big as the data.
- Wrapping the partition column in a function in the filter, so the engine cannot tell which partitions to skip.

## 8. Two real-world examples

**Example 1: Clustering by time.** A team stored event data in Parquet files in arbitrary order. Queries for "last hour" still opened nearly every file, since each file's min/max time range spanned the whole day. After rewriting the data sorted by event time and partitioned by day, the same query could skip almost every file using the statistics, exactly the effect seen in section 5 between ordered and shuffled data.

**Example 2: The status column.** A log table stored a full severity word on every row. With dictionary encoding each row held a small code, and a filter for errors compared codes rather than strings.

## 9. Practice

1. Show that RLE can lose even on a two-value column by encoding a perfectly alternating `EU, US, EU, US...` column of 10,000 values.
2. Write `choose_encoding(values)` that estimates the size under raw, RLE, dictionary and FOR and picks the smallest, then try it on several columns.
3. Compare zone map block sizes 100, 1,000 and 10,000 for the time-window query. What is the trade-off?
4. Compute total `amount` per region using the dictionary codes and `np.bincount`, and check against SQLite's `GROUP BY`.
5. How many bits per value does `product_id` (1 to 200) need, and how small does bit-packing make the column?
6. Sum `amount` over a run-length encoded column without decoding it: given runs of `(value, count)`, compute the total.

<details>
<summary>Solutions</summary>

1. ```python
   alternating = [b"EU", b"US"] * 5000
   print(len(rle_encode(alternating)) * RUN_BYTES, len(alternating) * 2)
   # 60000 20000
   ```
   Every value starts a new run, so RLE needs 10,000 runs of 6 bytes (60,000) against 20,000 raw: three times worse. RLE needs runs, not just few distinct values.
2. ```python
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
3. ```python
   for block in (100, 1000, 10_000):
       _, scanned, skipped, touched = ZoneMap(ts, block).count_between(lo, hi)
       print(block, scanned, skipped, touched)
   # 100 21 1979 2100
   # 1000 3 197 3000
   # 10000 1 19 10000
   ```
   Smaller blocks skip more precisely (2,100 values touched) but need more min/max entries (2,000 against 20); larger blocks have tiny metadata but read more unneeded data.
4. ```python
   by_region = np.bincount(codes, weights=cols["amount"], minlength=len(uniq))
   sql_totals = dict(db.execute("SELECT region, SUM(amount) FROM sales GROUP BY region").fetchall())
   print({r.decode(): int(t) for r, t in zip(uniq, by_region)} == sql_totals)
   # True
   print(sorted(sql_totals.items()))
   # [('AP', 1268290521), ('EU', 1258023828), ('LA', 505312569), ('US', 2019757215)]
   ```
   The codes are used directly as array indexes, so no strings are touched during aggregation.
5. ```python
   products = cols["product_id"]
   bits = int(products.max()).bit_length()
   print(bits, products.nbytes, bitpack(products, bits).nbytes)
   # 8 800000 200000
   ```
6. ```python
   amount_runs = rle_encode(np.sort(cols["amount"]).tolist())
   print(sum(v * n for v, n in amount_runs) == int(cols["amount"].sum()), len(amount_runs) < N)
   # True True
   ```
   Each run contributes `value * count`, so the work grows with the number of runs, not rows.

</details>

## 10. Check yourself

1. When is run-length encoding good, and when does it backfire?
2. What is dictionary encoding, and how does it let you filter without decoding?
3. What is the difference between frame-of-reference and delta encoding?
4. What is late materialisation?
5. How does vectorised execution reduce overhead?
6. What is a zone map, and why does data order matter for it?
7. How does partitioning differ from a zone map?
8. Why is bit-packing usually combined with another encoding?

<details>
<summary>Answers</summary>

1. Good on sorted, low-cardinality columns (long runs); bad on shuffled or alternating data, where nearly every value starts a new run and the encoding is bigger than the raw data.
2. Replacing each distinct value with a small integer code and keeping a lookup table; to filter `region = 'EU'` you look up the code once and compare integer codes.
3. Frame of reference stores each value as an offset from one base (the minimum); delta stores each value as the difference from the one before.
4. Filtering first and fetching the other columns only for rows that survive.
5. It does the per-operator overhead once per batch of values instead of once per row.
6. Min and max per block, used to skip blocks that cannot match; if the data is not clustered on the filtered column every block's range is wide and nothing is skipped.
7. Partitioning physically splits the data by a key so whole files are skipped; a zone map is small metadata about blocks, without moving rows.
8. It helps only when the numbers are small, and encodings such as FOR, delta or dictionary make them small.

</details>

[Back to Databases](../README.md)
