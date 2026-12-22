# Query Execution and Optimisation: Exercises

These problems go with the [Query Execution and Optimisation lesson](README.md). Try each one before opening its solution.

## Problems

### Query Execution

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import sqlite3
import random
import math
from collections import Counter, defaultdict
from functools import cmp_to_key
from itertools import permutations
import heapq

customers_small = [(1, "Asha", "PK"), (2, "Ben", "UK"), (3, "Chen", "PK"), (4, "Dara", "US")]
orders_small = [(10, 1, 50), (11, 1, 20), (12, 3, 70), (13, 4, 15), (14, 2, 90), (15, 3, 30)]

selected = [c for c in customers_small if c[2] == "PK"]                       # sigma: country = 'PK'
# [(1, 'Asha', 'PK'), (3, 'Chen', 'PK')]
projected = sorted({c[2] for c in customers_small})                           # pi: country (a set removes duplicates)
# ['PK', 'UK', 'US']
joined = [(c[1], o[2]) for c in customers_small for o in orders_small if c[0] == o[1]]   # join on id = customer_id
# [('Asha', 50), ('Asha', 20), ('Ben', 90), ('Chen', 70), ('Chen', 30), ('Dara', 15)]
totals = defaultdict(int)
for name, amount_ in joined:                                                  # gamma: SUM(amount) GROUP BY name
    totals[name] += amount_
# [('Chen', 100), ('Ben', 90), ('Asha', 70), ('Dara', 15)]

random.seed(2024)
N_CUST, N_ORD = 200, 2000
COUNTRIES = ["PK", "UK", "US", "DE", "NZ"]
cust_rows = [(i, f"c{i}", random.choice(COUNTRIES)) for i in range(1, N_CUST + 1)]
ord_rows = [(i, random.randint(1, N_CUST), random.randint(5, 500), random.choice(["paid", "paid", "paid", "open", "void"]))
            for i in range(1, N_ORD + 1)]

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE customers (id INTEGER, name TEXT, country TEXT)")
db.execute("CREATE TABLE orders (id INTEGER, customer_id INTEGER, amount INTEGER, status TEXT)")
db.executemany("INSERT INTO customers VALUES (?,?,?)", cust_rows)
db.executemany("INSERT INTO orders VALUES (?,?,?,?)", ord_rows)

class Operator:
    """Volcano model: open() prepares, next() returns one row or None, close() cleans up."""
    def __init__(self):
        self.produced = 0                          # rows this operator has handed to its parent
    def open(self): pass
    def next(self): raise NotImplementedError
    def close(self): pass

class Scan(Operator):
    def __init__(self, table):
        super().__init__(); self.table = table
    def open(self):
        self.pos = 0
    def next(self):
        if self.pos >= len(self.table):
            return None
        row = self.table[self.pos]; self.pos += 1; self.produced += 1
        return row

class Filter(Operator):
    def __init__(self, child, predicate):
        super().__init__(); self.child, self.predicate = child, predicate
    def open(self): self.child.open()
    def next(self):
        while (row := self.child.next()) is not None:     # keep pulling until a row passes
            if self.predicate(row):
                self.produced += 1
                return row
        return None
    def close(self): self.child.close()

class Project(Operator):
    def __init__(self, child, fn):
        super().__init__(); self.child, self.fn = child, fn
    def open(self): self.child.open()
    def next(self):
        row = self.child.next()
        if row is None:
            return None
        self.produced += 1
        return self.fn(row)
    def close(self): self.child.close()

class Limit(Operator):
    def __init__(self, child, n):
        super().__init__(); self.child, self.n = child, n
    def open(self): self.child.open()
    def next(self):
        if self.produced >= self.n:
            return None                                    # stop pulling: the child is never asked again
        row = self.child.next()
        if row is not None:
            self.produced += 1
        return row
    def close(self): self.child.close()

class Sort(Operator):                                      # blocking: must see every input row before emitting one
    def __init__(self, child, key, reverse=False):
        super().__init__(); self.child, self.key, self.reverse = child, key, reverse
    def open(self):
        self.child.open()
        buffer = []
        while (row := self.child.next()) is not None:
            buffer.append(row)
        self.buffer = sorted(buffer, key=self.key, reverse=self.reverse); self.pos = 0
    def next(self):
        if self.pos >= len(self.buffer):
            return None
        row = self.buffer[self.pos]; self.pos += 1; self.produced += 1
        return row
    def close(self): self.child.close()

class HashAggregate(Operator):                             # blocking too: groups in a dict, then emits
    def __init__(self, child, group_key, init, step):
        super().__init__(); self.child, self.group_key, self.init, self.step = child, group_key, init, step
    def open(self):
        self.child.open()
        groups = {}
        while (row := self.child.next()) is not None:
            k = self.group_key(row)
            groups[k] = self.step(groups.get(k, self.init), row)
        self.out = list(groups.items()); self.pos = 0
    def next(self):
        if self.pos >= len(self.out):
            return None
        k, acc = self.out[self.pos]; self.pos += 1; self.produced += 1
        return (k, acc)
    def close(self): self.child.close()

def run(plan):
    plan.open()
    rows = []
    while (row := plan.next()) is not None:
        rows.append(row)
    plan.close()
    return rows

# SELECT customer_id, SUM(amount) AS total FROM orders WHERE status='paid'
#   GROUP BY customer_id ORDER BY total DESC, customer_id LIMIT 5
scan = Scan(ord_rows)
filt = Filter(scan, lambda r: r[3] == "paid")
agg = HashAggregate(filt, group_key=lambda r: r[1], init=0, step=lambda acc, r: acc + r[2])
srt = Sort(agg, key=lambda kv: (-kv[1], kv[0]))
plan = Limit(srt, 5)
mine = run(plan)
theirs = db.execute("""SELECT customer_id, SUM(amount) AS total FROM orders WHERE status='paid'
                       GROUP BY customer_id ORDER BY total DESC, customer_id LIMIT 5""").fetchall()
# True
# [(162, 3735), (49, 3621)]
# [('Scan', 2000), ('Filter', 1220), ('HashAggregate', 200), ('Sort', 5), ('Limit', 5)]

# Laziness: LIMIT without a blocking operator stops the scan early
scan2 = Scan(ord_rows)
plan2 = Limit(Filter(scan2, lambda r: r[3] == "paid"), 3)
# True
# 4 of 2000 rows scanned

# Project and a second plan: names of customers from NZ
plan3 = Project(Filter(Scan(cust_rows), lambda r: r[2] == "NZ"), lambda r: r[1])
# True

log = []

def g_scan(table):
    for row in table:
        log.append(f"scan {row}")
        yield row

def g_filter(rows, predicate):
    for row in rows:
        if predicate(row):
            log.append(f"keep {row}")
            yield row

def g_limit(rows, n):
    if n <= 0:
        return
    for count, row in enumerate(rows, 1):
        yield row
        if count == n:
            return                      # return before asking the child for another row

pipeline = g_limit(g_filter(g_scan([5, 12, 7, 30, 41, 8]), lambda x: x > 10), 2)
# []
# [12, 30]
# scan 5
# scan 12
# keep 12
# scan 7
# scan 30
# keep 30

def g_sort(rows):
    buffer = list(rows)                 # drain the child completely first
    log.append(f"sort {len(buffer)} rows")
    yield from sorted(buffer)

log.clear()
# [5, 7]
# ['scan 5', 'scan 12', 'scan 7', 'scan 30', 'sort 4 rows']

amounts = [r[2] for r in ord_rows]
# True 2000
```

</details>

1. Using the small relations in section 3, write the relational-algebra steps (selection, join, group) to find customers from `PK` whose total spend is at least 70, and compute the result.
2. How many rows does the `Scan` produce for `SELECT * FROM orders ORDER BY amount LIMIT 3` in our operator model? Why is it not 3?
3. Write a `Distinct` operator that emits each row only the first time it sees it. Run it over the customer countries. Is it blocking?
4. Write an `Offset` operator that skips the first `n` rows. How many rows does the scan produce for `OFFSET 1000 LIMIT 5`?
5. For the filter `status = 'void'` followed by `LIMIT 2`, how many rows does the scan read? Compare with the number of void orders in the table.
6. A global `COUNT(*)` needs how much memory in `HashAggregate`? Build it and print the result and the number of groups.

<details>
<summary>Solutions</summary>

1. Select `PK` customers (σ), join to orders on `id = customer_id` (⋈), group by name with `SUM(amount)` (γ), keep totals of at least 70 (σ again, i.e. `HAVING`).
   ```python no-run
   pk_totals = [(n, t) for n, t in sorted(totals.items()) if t >= 70 and any(c[1] == n and c[2] == "PK" for c in customers_small)]
   print(pk_totals)
   # [('Asha', 70), ('Chen', 100)]
```
2. A sort is a blocking operator: it must read all its input before it can emit the first row, so the scan runs to the end even though only 3 rows leave.
   ```python no-run
   scan3 = Scan(ord_rows)
   print(len(run(Limit(Sort(scan3, key=lambda r: r[2]), 3))), scan3.produced)
   # 3 2000
```
3. It is not blocking: a row can be emitted as soon as it is seen for the first time. Its memory grows with the number of distinct rows.
   ```python no-run
   class Distinct(Operator):
       def __init__(self, child):
           super().__init__(); self.child = child
       def open(self):
           self.child.open(); self.seen = set()
       def next(self):
           while (row := self.child.next()) is not None:
               if row not in self.seen:
                   self.seen.add(row); self.produced += 1
                   return row
           return None
       def close(self): self.child.close()

   print(sorted(run(Distinct(Project(Scan(cust_rows), lambda r: r[2])))))
   # ['DE', 'NZ', 'PK', 'UK', 'US']
```
4. The skipped rows are still produced and then thrown away, so large offsets get steadily slower.
   ```python no-run
   class Offset(Operator):
       def __init__(self, child, n):
           super().__init__(); self.child, self.n = child, n
       def open(self):
           self.child.open(); self.skipped = 0
       def next(self):
           while self.skipped < self.n and self.child.next() is not None:
               self.skipped += 1
           row = self.child.next()
           if row is not None:
               self.produced += 1
           return row
       def close(self): self.child.close()

   scan4 = Scan(ord_rows)
   print(len(run(Limit(Offset(scan4, 1000), 5))), scan4.produced)
   # 5 1005
```
5. The scan stops at the second match, so the rarer the value, the further it must read.
   ```python no-run
   scan5 = Scan(ord_rows)
   run(Limit(Filter(scan5, lambda r: r[3] == "void"), 2))
   print(scan5.produced, sum(r[3] == "void" for r in ord_rows))
   # 19 387
```
6. One accumulator: constant memory, although it must still read every row.
   ```python no-run
   counter = HashAggregate(Scan(ord_rows), group_key=lambda r: (), init=0, step=lambda acc, r: acc + 1)
   result = run(counter)
   print(result, len(result))
   # [((), 2000)] 1
```

</details>

### Join Algorithms and Join Order

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import sqlite3
import random
import math
from collections import Counter, defaultdict
from functools import cmp_to_key
from itertools import permutations, combinations

random.seed(2024)                                  # the same seeded tables as the other lessons in this topic
N_CUST, N_ORD = 200, 2000
COUNTRIES = ["PK", "UK", "US", "DE", "NZ"]
cust_rows = [(i, f"c{i}", random.choice(COUNTRIES)) for i in range(1, N_CUST + 1)]
ord_rows = [(i, random.randint(1, N_CUST), random.randint(5, 500), random.choice(["paid", "paid", "paid", "open", "void"]))
            for i in range(1, N_ORD + 1)]

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE customers (id INTEGER, name TEXT, country TEXT)")
db.execute("CREATE TABLE orders (id INTEGER, customer_id INTEGER, amount INTEGER, status TEXT)")
db.executemany("INSERT INTO customers VALUES (?,?,?)", cust_rows)
db.executemany("INSERT INTO orders VALUES (?,?,?,?)", ord_rows)
# 200 2000

# Each join takes two lists of tuples and the position of the join key in each, and returns (rows, work).
# NULL (None) never equals anything in SQL, so rows with a None key can never match.

def nested_loop_join(left, right, li, ri):
    out, comparisons = [], 0
    for l in left:
        for r in right:
            comparisons += 1
            if l[li] is not None and l[li] == r[ri]:
                out.append(l + r)
    return out, comparisons

def build_index(rows, ci):                       # a dict standing in for a B-tree index: key -> list of rows
    index = defaultdict(list)
    for row in rows:
        if row[ci] is not None:
            index[row[ci]].append(row)
    return index

def index_nested_loop_join(left, index, li):
    out, probes = [], 0
    for l in left:
        probes += 1                              # one index lookup per outer row
        for r in index.get(l[li], ()) if l[li] is not None else ():
            out.append(l + r)
    return out, probes

def hash_join(left, right, li, ri):
    build_left = len(left) <= len(right)         # build the hash table on the smaller input
    build, probe, bi, pi = (left, right, li, ri) if build_left else (right, left, ri, li)
    table, work, out = defaultdict(list), 0, []
    for row in build:                            # build phase
        work += 1
        if row[bi] is not None:
            table[row[bi]].append(row)
    for row in probe:                            # probe phase
        work += 1
        if row[pi] is None:
            continue
        for match in table.get(row[pi], ()):
            out.append(match + row if build_left else row + match)
    return out, work

def sort_merge_join(left, right, li, ri):
    work = 0
    def sorted_counting(rows, ci):
        nonlocal work
        def cmp(a, b):
            nonlocal work
            work += 1
            return (a[ci] > b[ci]) - (a[ci] < b[ci])
        return sorted((r for r in rows if r[ci] is not None), key=cmp_to_key(cmp))
    L, R = sorted_counting(left, li), sorted_counting(right, ri)
    out, i, j = [], 0, 0
    while i < len(L) and j < len(R):
        work += 1                                # one key comparison per merge step
        if L[i][li] < R[j][ri]:
            i += 1
        elif L[i][li] > R[j][ri]:
            j += 1
        else:                                    # equal keys: emit the cross product of the two runs of duplicates
            key, i2, j2 = L[i][li], i, j
            while i2 < len(L) and L[i2][li] == key: i2 += 1
            while j2 < len(R) and R[j2][ri] == key: j2 += 1
            out += [l + r for l in L[i:i2] for r in R[j:j2]]
            i, j = i2, j2
    return out, work

def make_table(prefix, n, key_range, null_rate, rng):
    return [((None if rng.random() < null_rate else rng.randint(1, key_range)), f"{prefix}{i}") for i in range(n)]

def sqlite_join(left, right):
    con = sqlite3.connect(":memory:")
    con.execute("CREATE TABLE l (k INTEGER, p TEXT)"); con.execute("CREATE TABLE r (k INTEGER, p TEXT)")
    con.executemany("INSERT INTO l VALUES (?,?)", left); con.executemany("INSERT INTO r VALUES (?,?)", right)
    return con.execute("SELECT l.k, l.p, r.k, r.p FROM l JOIN r ON l.k = r.k").fetchall()

rng = random.Random(11)
agree, total_rows, null_keys = Counter(), 0, 0
for trial in range(30):
    left = make_table("L", rng.randint(0, 120), rng.choice([3, 20, 200]), 0.1, rng)
    right = make_table("R", rng.randint(0, 120), rng.choice([3, 20, 200]), 0.1, rng)
    expected = Counter(sqlite_join(left, right))
    total_rows += sum(expected.values())
    null_keys += sum(k is None for k, _ in left + right)
    results = {
        "nested loop": nested_loop_join(left, right, 0, 0)[0],
        "index nested loop": index_nested_loop_join(left, build_index(right, 0), 0)[0],
        "hash": hash_join(left, right, 0, 0)[0],
        "sort-merge": sort_merge_join(left, right, 0, 0)[0],
    }
    for name, rows in results.items():
        agree[name] += Counter(rows) == expected
# {'nested loop': 30, 'index nested loop': 30, 'hash': 30, 'sort-merge': 30}
# 6673 382

def work_table(left, right):
    index = build_index(right, 0)                       # assume this index already exists on the right table
    return {
        "nested loop": nested_loop_join(left, right, 0, 0)[1],
        "index nested loop": index_nested_loop_join(left, index, 0)[1],
        "hash": hash_join(left, right, 0, 0)[1],
        "sort-merge": sort_merge_join(left, right, 0, 0)[1],
    }

rng = random.Random(5)
scenarios = [("100 x 100", 100, 100), ("500 x 500", 500, 500), ("2000 x 2000", 2000, 2000), ("20 x 20000", 20, 20000)]
# sizes           nested  index NL      hash     merge  rows out
for label, n, m in scenarios:
    left = make_table("L", n, max(n, m), 0, rng)
    right = make_table("R", m, max(n, m), 0, rng)
    w = work_table(left, right)
    rows_out = len(hash_join(left, right, 0, 0)[0])
    print(f"{label:<12}{w['nested loop']:>10}{w['index nested loop']:>10}{w['hash']:>10}{w['sort-merge']:>10}{rows_out:>10}")
# 100 x 100        10000       100       200      1181       102
# 500 x 500       250000       500      1000      8202       522
# 2000 x 2000    4000000      2000      4000     40910      2007
# 20 x 20000     400000        20     20020    279525        26

rng = random.Random(99)
C = [(i, "NZ" if i % 100 == 0 else "XX") for i in range(1, 1001)]                  # 1,000 customers, 10 from NZ
O = [(i, rng.randint(1, 1000)) for i in range(1, 20001)]                          # 20,000 orders: (id, customer_id)
I = [(i, rng.randint(1, 20000)) for i in range(1, 60001)]                         # 60,000 items:  (id, order_id)
C_nz = [c for c in C if c[1] == "NZ"]                                              # the filter, applied first

# Order A: (orders JOIN items) JOIN customers_nz
oi, w1 = hash_join(O, I, 0, 1)                         # o.id = i.order_id
a_final, w2 = hash_join(oi, C_nz, 1, 0)                # o.customer_id = c.id
# Order B: (customers_nz JOIN orders) JOIN items
co, w3 = hash_join(C_nz, O, 0, 1)                      # c.id = o.customer_id
b_final, w4 = hash_join(co, I, 2, 1)                   # o.id = i.order_id
# A: intermediate 60000 rows, work 140010
# B: intermediate 215 rows, work 80225
same = sorted((r[4], r[0], r[2]) for r in a_final) == sorted((r[0], r[2], r[4]) for r in b_final)
# same answer: True 621

check = sqlite3.connect(":memory:")
check.execute("CREATE TABLE c (id, country)"); check.execute("CREATE TABLE o (id, customer_id)"); check.execute("CREATE TABLE i (id, order_id)")
check.executemany("INSERT INTO c VALUES (?,?)", C); check.executemany("INSERT INTO o VALUES (?,?)", O); check.executemany("INSERT INTO i VALUES (?,?)", I)
# 621
# 600000 rows if we joined customers_nz to items with no shared column (a cross product)

def hash_variant(left, right, kind):
    table = build_index(right, 0)                  # NULL keys are never stored
    out = []
    for l in left:
        matches = table.get(l[0], []) if l[0] is not None else []
        if kind == "left":
            out += [l + r for r in matches] or [l + (None, None)]
        elif kind == "semi" and matches:
            out.append(l)
        elif kind == "anti" and not matches:
            out.append(l)
    return out

people = [(1, "Asha"), (2, "Ben"), (3, "Chen"), (None, "Zed")]
visits = [(1, "Mon"), (1, "Tue"), (3, "Fri"), (None, "Sat")]
for kind in ("left", "semi", "anti"):
    print(kind, hash_variant(people, visits, kind))
# left [(1, 'Asha', 1, 'Mon'), (1, 'Asha', 1, 'Tue'), (2, 'Ben', None, None), (3, 'Chen', 3, 'Fri'), (None, 'Zed', None, None)]
# semi [(1, 'Asha'), (3, 'Chen')]
# anti [(2, 'Ben'), (None, 'Zed')]

sq = sqlite3.connect(":memory:")
sq.execute("CREATE TABLE p (k, name)"); sq.execute("CREATE TABLE v (k, day)")
sq.executemany("INSERT INTO p VALUES (?,?)", people); sq.executemany("INSERT INTO v VALUES (?,?)", visits)
# []
# [('Ben',), ('Zed',)]

def partitioned_hash_join(left, right, parts):
    buckets_l, buckets_r = [[] for _ in range(parts)], [[] for _ in range(parts)]
    for rows, buckets in ((left, buckets_l), (right, buckets_r)):
        for row in rows:
            if row[0] is not None:
                buckets[row[0] % parts].append(row)        # the key alone decides the partition
    out, largest_build = [], 0
    for l, r in zip(buckets_l, buckets_r):
        rows, _ = hash_join(l, r, 0, 0)
        out += rows
        largest_build = max(largest_build, min(len(l), len(r)))
    return out, largest_build

rng = random.Random(8)
big_l = make_table("L", 4000, 4000, 0, rng)
big_r = make_table("R", 4000, 4000, 0, rng)
whole = Counter(hash_join(big_l, big_r, 0, 0)[0])
for parts in (1, 4, 16):
    rows, largest = partitioned_hash_join(big_l, big_r, parts)
    print(parts, largest, Counter(rows) == whole)
# 1 4000 True
# 4 1004 True
# 16 262 True

skewed = [(7, f"s{i}") for i in range(4000)]               # every row has the same key
# 4000

# Push the filter below the join: same answer, far fewer rows reach the join
late_join, work_late = hash_join(C, O, 0, 1)                         # join everything first ...
late = [r for r in late_join if r[1] == "NZ"]                        # ... filter afterwards
early, work_early = hash_join(C_nz, O, 0, 1)                         # filter first, then join
# 20000 joined rows, then 215 kept; work 21000
# 215 joined rows; work 20010
# True

# Subquery flattening: IN (subquery) and a join give the same rows when the subquery column is unique
nested = db.execute("SELECT id FROM orders WHERE customer_id IN (SELECT id FROM customers WHERE country = 'NZ') ORDER BY id").fetchall()
flat = db.execute("SELECT o.id FROM orders o JOIN customers c ON c.id = o.customer_id WHERE c.country = 'NZ' ORDER BY o.id").fetchall()
# 407 True
```

</details>

1. Compare the work of the nested-loop and hash joins on two 300-row tables with keys from 1 to 300. By what factor do they differ?
2. What does `nested_loop_join([(None, "a")], [(None, "b")], 0, 0)` return, and why is that correct SQL behaviour?
3. Join a table of 50 rows that all have key 1 with another such table. How many rows come out, and how much work does the hash join report?
4. Run `sort_merge_join` on inputs that are already sorted and on the same rows shuffled. Are the outputs equal as multisets, and which reports more work?
5. Use a semi join to list the ids of customers who have at least one `void` order, and check the count with `sqlite3`.
6. Using section 4, work out the hash-join work for the order "customers_nz with orders, then items" if there were no `NZ` customers at all.

<details>
<summary>Solutions</summary>

1. ```python no-run
   rows, work = hash_join(make_table("L", 300, 300, 0, random.Random(1)), make_table("R", 300, 300, 0, random.Random(2)), 0, 0)
   rows2, work2 = nested_loop_join(make_table("L", 300, 300, 0, random.Random(1)), make_table("R", 300, 300, 0, random.Random(2)), 0, 0)
   print(work, work2, len(rows) == len(rows2))
   # 600 90000 True
   ```
   Same rows, but 600 against 90,000 units of work: a factor of 150.
2. ```python no-run
   print(nested_loop_join([(None, "a")], [(None, "b")], 0, 0))
   # ([], 1)
   ```
   It returns no rows after one comparison. In SQL `NULL = NULL` is unknown, not true, so a `NULL` key matches nothing.
3. ```python no-run
   ones = [(1, i) for i in range(50)]
   rows3, work3 = hash_join(ones, ones, 0, 0)
   print(len(rows3), work3)
   # 2500 100
   ```
   The result is 2,500 rows. The counter shows only 100 because it counts build and probe rows, not output rows; producing the output is extra work that no algorithm can avoid.
4. ```python no-run
   ordered_l = [(i, "L") for i in range(1, 1001)]
   ordered_r = [(i, "R") for i in range(1, 1001)]
   mixed_l, mixed_r = ordered_l[:], ordered_r[:]
   random.Random(4).shuffle(mixed_l); random.Random(5).shuffle(mixed_r)
   a_rows, a_work = sort_merge_join(ordered_l, ordered_r, 0, 0)
   b_rows, b_work = sort_merge_join(mixed_l, mixed_r, 0, 0)
   print(Counter(a_rows) == Counter(b_rows), a_work, b_work)
   # True 2998 18295
   ```
   Sorted input needs far fewer comparisons, which is why sort-merge likes inputs that arrive in key order.
5. ```python no-run
   void_keys = [(r[1], "void") for r in ord_rows if r[3] == "void"]
   semi = hash_variant([(c[0], c[1]) for c in cust_rows], void_keys, "semi")
   print(len(semi), db.execute("SELECT COUNT(DISTINCT customer_id) FROM orders WHERE status='void'").fetchone()[0])
   # 175 175
   ```
6. ```python no-run
   empty, w_first = hash_join([], O, 0, 1)
   none_left, w_second = hash_join(empty, I, 2, 1)
   print(w_first, w_second, len(none_left))
   # 20000 60000 0
   ```
   A simple hash join still reads the other input in full. Real engines can often notice an empty build side and skip the probe.

</details>

### The Cost-Based Optimiser and Reading Query Plans

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import sqlite3
import random
import math
from collections import Counter, defaultdict
from functools import cmp_to_key
from itertools import permutations, combinations

random.seed(2024)                                  # the same seeded tables as the other lessons in this topic
N_CUST, N_ORD = 200, 2000
COUNTRIES = ["PK", "UK", "US", "DE", "NZ"]
cust_rows = [(i, f"c{i}", random.choice(COUNTRIES)) for i in range(1, N_CUST + 1)]
ord_rows = [(i, random.randint(1, N_CUST), random.randint(5, 500), random.choice(["paid", "paid", "paid", "open", "void"]))
            for i in range(1, N_ORD + 1)]

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE customers (id INTEGER, name TEXT, country TEXT)")
db.execute("CREATE TABLE orders (id INTEGER, customer_id INTEGER, amount INTEGER, status TEXT)")
db.executemany("INSERT INTO customers VALUES (?,?,?)", cust_rows)
db.executemany("INSERT INTO orders VALUES (?,?,?,?)", ord_rows)
def hash_join(left, right, li, ri):
    build_left = len(left) <= len(right)
    build, probe, bi, pi = (left, right, li, ri) if build_left else (right, left, ri, li)
    table, work, out = defaultdict(list), 0, []
    for row in build:
        work += 1
        if row[bi] is not None:
            table[row[bi]].append(row)
    for row in probe:
        work += 1
        for match in table.get(row[pi], ()) if row[pi] is not None else ():
            out.append(match + row if build_left else row + match)
    return out, work

rng = random.Random(99)                                                          # the three-table example from the join lesson
C = [(i, "NZ" if i % 100 == 0 else "XX") for i in range(1, 1001)]                # 1,000 customers, 10 from NZ
O = [(i, rng.randint(1, 1000)) for i in range(1, 20001)]                         # 20,000 orders: (id, customer_id)
I = [(i, rng.randint(1, 20000)) for i in range(1, 60001)]                        # 60,000 items:  (id, order_id)
C_nz = [c for c in C if c[1] == "NZ"]
oi = hash_join(O, I, 0, 1)[0]                                                    # orders joined to items
co = hash_join(C_nz, O, 0, 1)[0]                                                 # NZ customers joined to orders
# 60000 215

class ColumnStats:
    """What an optimiser keeps per column (a miniature of what ANALYZE gathers)."""
    def __init__(self, values, buckets=10, n_mcv=3):
        values = [v for v in values if v is not None]
        self.n = len(values)
        self.ndv = len(set(values))
        counts = Counter(values)
        self.mcv = {v: c / self.n for v, c in counts.most_common(n_mcv)}       # most common values and their frequency
        numeric = all(isinstance(v, (int, float)) for v in values)
        self.lo, self.hi = (min(values), max(values)) if numeric else (None, None)
        self.histogram = None
        if numeric and self.hi > self.lo:                                       # equi-width histogram
            self.histogram = [0] * buckets
            width = (self.hi - self.lo) / buckets
            for v in values:
                self.histogram[min(int((v - self.lo) / width), buckets - 1)] += 1

    def sel_eq_uniform(self):
        return 1 / self.ndv                                                     # uniformity: every value equally common

    def sel_eq(self, value):
        if value in self.mcv:
            return self.mcv[value]
        rest_ndv = self.ndv - len(self.mcv)
        return (1 - sum(self.mcv.values())) / rest_ndv if rest_ndv > 0 else 0.0

    def sel_less(self, x):                                                      # fraction of rows with value < x
        if x <= self.lo: return 0.0
        if x > self.hi: return 1.0
        width = (self.hi - self.lo) / len(self.histogram)
        full, frac = divmod((x - self.lo) / width, 1)
        below = sum(self.histogram[:int(full)]) + (self.histogram[int(full)] * frac if int(full) < len(self.histogram) else 0)
        return below / self.n

amount = ColumnStats([r[2] for r in ord_rows])
status = ColumnStats([r[3] for r in ord_rows])
cust_id = ColumnStats([r[1] for r in ord_rows])
N = len(ord_rows)

def actual(sql):
    return db.execute(sql).fetchone()[0]

# amount < 100        est 396 actual 395
# status = 'open'     est 393 actual 393
# status = 'open' (uniform) est 667
# customer_id = 7     est 10 actual 7
both = N * amount.sel_less(100) * status.sel_eq("paid")                         # independence: multiply the selectivities
# amount<100 AND paid est 242 actual 242

def est_join_rows(n_left, n_right, ndv_left, ndv_right):
    return n_left * n_right / max(ndv_left, ndv_right)                          # containment + uniformity assumption

o_cust = ColumnStats([r[1] for r in O])
# customers_nz JOIN orders  est 200 actual 215
# orders JOIN items         est 60000 actual 60000

HASH_SETUP = 30           # fixed cost of creating a hash table (illustrative)
RANDOM_PENALTY = 4        # an illustrative constant: fetching scattered rows costs more than reading in order

def scan_choice(n_rows, selectivity):
    full = n_rows
    index = math.log2(n_rows) + selectivity * n_rows * RANDOM_PENALTY
    return ("index scan" if index < full else "full scan"), round(full), round(index)

for sel in (0.001, 0.05, 0.2, 0.3, 0.9):
    print(f"selectivity {sel:<5}", scan_choice(100_000, sel))
# selectivity 0.001 ('index scan', 100000, 417)
# selectivity 0.05  ('index scan', 100000, 20017)
# selectivity 0.2   ('index scan', 100000, 80017)
# selectivity 0.3   ('full scan', 100000, 120017)
# selectivity 0.9   ('full scan', 100000, 360017)

def join_costs(n, m, right_indexed=False, sorted_inputs=False):
    costs = {"nested loop": n * m, "hash": n + m + HASH_SETUP}
    costs["sort-merge"] = (n + m) if sorted_inputs else n * math.log2(max(n, 2)) + m * math.log2(max(m, 2)) + n + m
    if right_indexed:
        costs["index nested loop"] = n * (math.log2(max(m, 2)) + 1)
    return {k: round(v) for k, v in costs.items()}

for n, m, idx, presorted in ((20, 20000, True, False), (2000, 2000, False, False), (5, 5, False, False), (100_000, 100_000, False, True)):
    costs = join_costs(n, m, idx, presorted)
    print(f"{n} x {m}, index={idx}, sorted={presorted}:", min(costs, key=costs.get), costs)
# 20 x 20000, index=True, sorted=False: index nested loop {'nested loop': 400000, 'hash': 20050, 'sort-merge': 305861, 'index nested loop': 306}
# 2000 x 2000, index=False, sorted=False: hash {'nested loop': 4000000, 'hash': 4030, 'sort-merge': 47863}
# 5 x 5, index=False, sorted=False: nested loop {'nested loop': 25, 'hash': 40, 'sort-merge': 33}
# 100000 x 100000, index=False, sorted=True: sort-merge {'nested loop': 10000000000, 'hash': 200030, 'sort-merge': 200000}

def dp_join_order(cards, edges):
    """cards: {table: rows after its own filters}. edges: (table_a, table_b, ndv_a, ndv_b) join predicates.
    Cost = sum of the sizes of all intermediate join results (a classic simple cost model).
    Returns {subset: (cost, rows, plan)} built bottom-up over subsets, cross products excluded."""
    def rows_of(subset):
        r = 1.0
        for t in sorted(subset):
            r *= cards[t]
        for a, b, na, nb in edges:
            if a in subset and b in subset:
                r /= max(na, nb)
        return r
    best = {frozenset([t]): (0.0, cards[t], t) for t in cards}
    tables = sorted(cards)
    for size in range(2, len(tables) + 1):
        for combo in combinations(tables, size):
            subset = frozenset(combo)
            rows = rows_of(subset)
            for k in range(1, size):
                for left_combo in combinations(combo, k):
                    left, right = frozenset(left_combo), subset - frozenset(left_combo)
                    if left not in best or right not in best:
                        continue                                              # that half was not joinable without a cross product
                    if not any((a in left and b in right) or (a in right and b in left) for a, b, _, _ in edges):
                        continue
                    cost = best[left][0] + best[right][0] + rows
                    if subset not in best or cost < best[subset][0]:
                        best[subset] = (cost, rows, (best[left][2], best[right][2]))
    return best

cards = {"customers_nz": 10, "orders": 20000, "items": 60000, "products": 500}
edges = [("customers_nz", "orders", 10, 1000), ("orders", "items", 20000, 20000), ("items", "products", 500, 500)]
best3 = dp_join_order({k: cards[k] for k in ("customers_nz", "orders", "items")}, edges[:2])
cost3, rows3, plan3 = best3[frozenset(["customers_nz", "orders", "items"])]
# ('items', ('customers_nz', 'orders')) 800 600
best4 = dp_join_order(cards, edges)
cost4, rows4, plan4 = best4[frozenset(cards)]
# ('products', ('items', ('customers_nz', 'orders'))) 1400 600
# 10 subsets solved

# brute force: every left-deep order that avoids cross products
def left_deep_cost(order):
    cost, joined = 0.0, {order[0]}
    for t in order[1:]:
        if not any((a in joined and b == t) or (b in joined and a == t) for a, b, _, _ in edges):
            return None
        joined.add(t)
        r = 1.0
        for x in sorted(joined):
            r *= cards[x]
        for a, b, na, nb in edges:
            if a in joined and b in joined:
                r /= max(na, nb)
        cost += r
    return cost
valid = {o: left_deep_cost(o) for o in permutations(cards) if left_deep_cost(o) is not None}
# 8 valid left-deep orders; best 1400 worst 120600
# True

# Correlated columns: every city belongs to exactly one country
rng = random.Random(3)
CITY_COUNTRY = {f"city{i}": COUNTRIES[i % 5] for i in range(20)}          # 20 cities, 4 per country
people = []
for i in range(10000):
    city = rng.choice(list(CITY_COUNTRY))
    people.append((i, city, CITY_COUNTRY[city]))
pdb = sqlite3.connect(":memory:")
pdb.execute("CREATE TABLE people (id INTEGER, city TEXT, country TEXT)")
pdb.executemany("INSERT INTO people VALUES (?,?,?)", people)
city_stats = ColumnStats([p[1] for p in people], n_mcv=0)
country_stats = ColumnStats([p[2] for p in people], n_mcv=0)

est = len(people) * city_stats.sel_eq_uniform() * country_stats.sel_eq_uniform()       # independence assumption
real = pdb.execute("SELECT COUNT(*) FROM people WHERE city = 'city0' AND country = 'PK'").fetchone()[0]
# city='city0' AND country='PK'  estimate 100 actual 504
impossible = pdb.execute("SELECT COUNT(*) FROM people WHERE city = 'city0' AND country = 'UK'").fetchone()[0]
# city='city0' AND country='UK'  estimate 100 actual 0
# error factor 5.0

def plan_of(con, sql, params=()):
    return [row[3] for row in con.execute("EXPLAIN QUERY PLAN " + sql, params)]      # column 3 is the human-readable detail

q = "SELECT * FROM orders WHERE customer_id = 7"
before = plan_of(db, q)
# True False
db.execute("CREATE INDEX idx_orders_customer ON orders(customer_id)")
after = plan_of(db, q)
# True True True
print("COVERING INDEX" in plan_of(db, "SELECT customer_id FROM orders WHERE customer_id = 7")[0],
      "COVERING INDEX" in after[0])
# True False
# True
# True

join_plan = plan_of(db, "SELECT * FROM customers JOIN orders ON orders.customer_id = customers.id WHERE customers.country = 'NZ'")
# True True

db.execute("ANALYZE")
# True

# N+1: one query per customer versus one join
nz_ids = [r[0] for r in db.execute("SELECT id FROM customers WHERE country = 'NZ'")]
statements = []
db.set_trace_callback(statements.append)
per_customer = {cid: db.execute("SELECT COUNT(*) FROM orders WHERE customer_id = ?", (cid,)).fetchone()[0] for cid in nz_ids}
n_plus_one = len(statements) + 1                              # the +1 is the query that fetched nz_ids
statements.clear()
joined_counts = dict(db.execute("""SELECT c.id, COUNT(o.id) FROM customers c LEFT JOIN orders o ON o.customer_id = c.id
                                   WHERE c.country = 'NZ' GROUP BY c.id""").fetchall())
db.set_trace_callback(None)
# 41 42 1 True
```

</details>

1. Use the join-size formula to estimate `customers JOIN orders` (the seeded tables above) and check the estimate with `sqlite3`.
2. Run `dp_join_order` on three tables `a` (1,000 rows), `b` (10 rows) and `c` (100 rows) joined in a chain `a-b-c` with `NDV(a.k)=1000`, `NDV(b.k)=10`, `NDV(b.m)=10`, `NDV(c.m)=100`. Which join happens first, and why?
3. Estimate the rows for `amount >= 400` with the histogram and compare with the true count.
4. For a table of 1,000,000 rows, find the selectivity at which `scan_choice` stops preferring the index, to the nearest 1%.
5. `people` has 20 cities and 5 countries. What does the independence assumption estimate for `city = 'city1' AND country = 'UK'`, and what is the true count?
6. Add an index on `orders(status, amount)` and check that `SELECT amount FROM orders WHERE status = 'open'` uses a covering index.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(round(est_join_rows(len(cust_rows), len(ord_rows), 200, ColumnStats([r[1] for r in ord_rows]).ndv)),
         db.execute("SELECT COUNT(*) FROM customers c JOIN orders o ON o.customer_id = c.id").fetchone()[0])
   # 2000 2000
   ```
   Every order belongs to exactly one customer, so the join has one row per order: 2,000.
2. ```python no-run
   b = dp_join_order({"a": 1000, "b": 10, "c": 100}, [("a", "b", 1000, 10), ("b", "c", 10, 100)])
   c, r, p = b[frozenset("abc")]
   print(p, round(c), round(r))
   # ('a', ('b', 'c')) 20 10
   ```
   It joins `b` and `c` first (estimated 10 rows), then adds `a`. Joining `a` and `b` first also gives 10 rows with these statistics, so the two orders tie at cost 20 and the search keeps the first it finds. Both avoid the cross product of `a` and `c` (100,000 rows), which is what a careless order would create.
3. ```python no-run
   print(round(N * (1 - amount.sel_less(400))), db.execute("SELECT COUNT(*) FROM orders WHERE amount >= 400").fetchone()[0])
   # 380 380
   ```
4. ```python no-run
   print(next(p for p in range(1, 101) if scan_choice(1_000_000, p / 100)[0] == "full scan"))
   # 25
   ```
   The answer is near `1 / RANDOM_PENALTY`, because the tree descent is tiny beside the row fetches.
5. ```python no-run
   print(round(est), pdb.execute("SELECT COUNT(*) FROM people WHERE city = 'city1' AND country = 'UK'").fetchone()[0])
   # 100 479
   ```
   `city1` is in the UK, so the country condition removes nothing, yet the estimate multiplies it in anyway.
6. ```python no-run
   db.execute("CREATE INDEX idx_status_amount ON orders(status, amount)")
   print("COVERING INDEX idx_status_amount" in plan_of(db, "SELECT amount FROM orders WHERE status = 'open'")[0])
   # True
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Query Execution](01-operators-and-the-iterator-model.md) · [Join Algorithms and Join Order](02-join-algorithms-and-join-order.md) · [The Cost-Based Optimiser and Reading Query Plans](03-cost-based-optimiser-and-reading-plans.md)
