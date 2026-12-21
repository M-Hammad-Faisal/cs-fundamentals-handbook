# How a Database Runs Your Query: Operators, Join Algorithms and the Optimiser

**Prerequisites:** [The relational model and SQL](../relational-sql/README.md) (tables, joins, `GROUP BY`), [Indexes and query plans](../indexes-query-plans/README.md) (what an index is, `EXPLAIN`) and [Big-O notation](../../01-complexity/big-o/README.md). Everything is plain Python with the standard library; `sqlite3` is used as the referee that checks our answers.

## 1. In plain words

SQL is **declarative**: you say *what* rows you want, never *how* to find them. Think of asking a travel agent for "the cheapest way to Lisbon on Friday". The agent does not read every timetable in order; they consider several routes, estimate each one's cost, pick the cheapest, and only then book it. A database does the same in two stages:

1. **Plan**: turn the SQL text into a tree of small operations (scan, filter, join, sort) and choose the cheapest tree. The part that chooses is the **optimiser**.
2. **Execute**: run that tree, passing rows from one operation to the next.

This lesson builds both halves in miniature. You will write the executor (operators that pull rows from each other), four join algorithms with counters that show *why* one beats another, and a toy cost-based optimiser with statistics, selectivity estimates and a dynamic-programming search over join orders. Then you will see where real systems differ and how to read their plans.

## 2. From SQL text to rows: the pipeline

| Stage | What happens | Analogy |
|-------|--------------|---------|
| **Parse** | Text becomes a syntax tree; typos are caught here | Checking a sentence is grammatical |
| **Bind / analyse** | Names are resolved (`orders` is a real table, `amount` a real column), types checked, `*` expanded | Checking every word exists in the dictionary |
| **Logical plan** | A tree of **relational algebra** operators: *what* to compute, no algorithm yet | The agent's list of required legs of the trip |
| **Optimise** | Rewrite the tree (push filters down, flatten subqueries), choose a join order, estimate costs | Comparing routes by price |
| **Physical plan** | Each logical operator gets an algorithm (hash join or index nested-loop join, index scan or full scan) | Booking the actual flights |
| **Execute** | Operators run and stream rows to the client | Travelling |

Engines differ in detail (some skip steps, some merge them), but this is the shape you will see in every textbook and in PostgreSQL, MySQL and SQLite.

## 3. Relational algebra in five operators

A logical plan is written in **relational algebra**. A **relation** is a table treated as a *set* (or bag) of rows. Five operators cover most of SQL:

| Operator | Symbol | SQL | Meaning |
|----------|--------|-----|---------|
| Select | σ (sigma) | `WHERE` | keep rows that satisfy a condition |
| Project | π (pi) | the `SELECT` list | keep some columns |
| Join | ⋈ | `JOIN ... ON` | combine rows of two relations that match |
| Group | γ (gamma) | `GROUP BY` + aggregates | collapse rows into groups |
| Sort | τ (tau) | `ORDER BY` | order the rows |

A tiny example, with each operator as a Python expression:

```python
import sqlite3
import random
import math
from collections import Counter, defaultdict
from functools import cmp_to_key
from itertools import permutations

customers_small = [(1, "Asha", "PK"), (2, "Ben", "UK"), (3, "Chen", "PK"), (4, "Dara", "US")]
orders_small = [(10, 1, 50), (11, 1, 20), (12, 3, 70), (13, 4, 15), (14, 2, 90), (15, 3, 30)]

selected = [c for c in customers_small if c[2] == "PK"]                       # sigma: country = 'PK'
print(selected)
# [(1, 'Asha', 'PK'), (3, 'Chen', 'PK')]
projected = sorted({c[2] for c in customers_small})                           # pi: country (a set removes duplicates)
print(projected)
# ['PK', 'UK', 'US']
joined = [(c[1], o[2]) for c in customers_small for o in orders_small if c[0] == o[1]]   # join on id = customer_id
print(joined)
# [('Asha', 50), ('Asha', 20), ('Ben', 90), ('Chen', 70), ('Chen', 30), ('Dara', 15)]
totals = defaultdict(int)
for name, amount_ in joined:                                                  # gamma: SUM(amount) GROUP BY name
    totals[name] += amount_
print(sorted(totals.items(), key=lambda kv: -kv[1]))                          # tau: ORDER BY total DESC
# [('Chen', 100), ('Ben', 90), ('Asha', 70), ('Dara', 15)]
```

The query `SELECT name, SUM(amount) FROM customers JOIN orders ON ... GROUP BY name ORDER BY 2 DESC` is exactly this chain: join, then group, then sort. Because relational algebra has **algebraic laws** (for example, a filter on one table's column can move below a join), the optimiser may rewrite the tree into a cheaper but equivalent one.

## 4. The iterator ("Volcano") execution model

The most common way to run a physical plan is the **iterator model**, often called the **Volcano** model (after a 1990s research system). Every operator offers the same three calls:

- `open()`: get ready (allocate, open children).
- `next()`: return **one** row, or `None` when finished.
- `close()`: clean up.

Think of a **bucket brigade**: the top operator asks its child for one row, which asks *its* child, down to a scan that reads one row from the table. Rows flow up one at a time, so nothing is stored unless an operator must (a sort cannot output its first row until it has seen all input). Two consequences:

- **Pipelining**: a `LIMIT 3` over a scan and a filter stops pulling after three results, so most of the table is never read.
- **Blocking operators** (sort, hash aggregate) must consume all their input in `open()` before they can emit anything.

We build the operators on seeded in-memory tables and compare against `sqlite3`.

```python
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
print(mine == theirs)
# True
print(mine[:2])
# [(162, 3735), (49, 3621)]
print([(type(op).__name__, op.produced) for op in (scan, filt, agg, srt, plan)])
# [('Scan', 2000), ('Filter', 1220), ('HashAggregate', 200), ('Sort', 5), ('Limit', 5)]

# Laziness: LIMIT without a blocking operator stops the scan early
scan2 = Scan(ord_rows)
plan2 = Limit(Filter(scan2, lambda r: r[3] == "paid"), 3)
print(run(plan2) == db.execute("SELECT * FROM orders WHERE status='paid' LIMIT 3").fetchall())
# True
print(scan2.produced, "of", len(ord_rows), "rows scanned")
# 4 of 2000 rows scanned

# Project and a second plan: names of customers from NZ
plan3 = Project(Filter(Scan(cust_rows), lambda r: r[2] == "NZ"), lambda r: r[1])
print(run(plan3) == [n for (n,) in db.execute("SELECT name FROM customers WHERE country='NZ'")])
# True
```

Read the counters: the scan produced all 2,000 rows, the filter kept 1,220, the aggregate collapsed them into 200 groups, and the `Limit` pulled only 5 from the sort. The blocking operators (aggregate, sort) forced a full pass; the pipelined `LIMIT 3` query read just 4 rows.

Real engines add refinements: they pass **batches** of rows or whole **columns** per `next()` call (vectorised execution) to cut per-row overhead, or compile the plan into machine code. The logic of the operators is the same.

## 5. Join algorithms, implemented and counted

A join is the most expensive operator, so the physical plan's biggest decision is *which algorithm*. We will measure each by **counting work** (row comparisons, hash inserts, index probes), not seconds, so the numbers are exact and repeatable. Each function takes two lists of tuples and the position of the join key, and returns `(rows, work)`.

| Algorithm | Idea | Everyday analogy |
|-----------|------|------------------|
| **Nested-loop** | for each left row, scan all right rows | Checking every guest against the whole guest list |
| **Index nested-loop** | for each left row, look up matches in an index on the right | Looking each guest up in a sorted directory |
| **Hash join** | build a hash table on one side, probe it with the other | Putting name cards in alphabet boxes, then sorting arrivals into them |
| **Sort-merge** | sort both sides on the key, walk them in step | Two sorted decks of cards, advancing the lower card |

Important rule: in SQL, **`NULL` never equals anything**, not even another `NULL`. A row with a `NULL` join key matches nothing in an inner join. Python's `None == None` is `True`, so each implementation must skip `None` keys explicitly.

```python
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
print(dict(agree))
# {'nested loop': 30, 'index nested loop': 30, 'hash': 30, 'sort-merge': 30}
print(total_rows, null_keys)
# 6673 382
```

All four algorithms returned exactly the multiset of rows that `sqlite3` returned in each of 30 seeded trials. The tables had keys drawn from ranges as small as 3 (so many duplicates and big cross products), about 10% `NULL` keys (382 `NULL` keys appeared across the trials) and sizes down to empty. Duplicates are why sort-merge needs its "run of equal keys" loop, and why a join can return *more* rows than either input.

### When does each win? A cost table

Now the same four, on equal-sized tables with about one match per row, plus one lopsided case (20 rows joined to 20,000). The index for the index nested-loop join is assumed to exist already, so its build cost is not counted.

```python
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
print(f"{'sizes':<12}{'nested':>10}{'index NL':>10}{'hash':>10}{'merge':>10}{'rows out':>10}")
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
```

What the numbers say:

- **Nested loop** grows as `n * m` (quadratic): 4 million comparisons at 2,000 x 2,000. It wins only when one side is tiny (a handful of rows), because it needs no set-up.
- **Index nested loop** does one probe per outer row. With 20 outer rows it needs just 20 probes while the hash join must read all 20,000 rows to build its table. This is why a *small filtered result joined to a big indexed table* is the classic index-nested-loop case. (A real B-tree probe costs about `log n` page reads, not 1; the counter shows probes, and the toy cost model in section 7 charges `log2 m`.)
- **Hash join** is linear: `n + m`. It is the default choice for large unsorted inputs with an equality condition. It needs memory for the hash table (real engines spill to disk in partitions when it does not fit) and works **only for equality** joins.
- **Sort-merge** pays for sorting (about `n log n`) but then the merge itself is linear. It wins when the inputs are **already sorted** (say, both read through an index on the join key) or when the output must be sorted anyway. It also handles inequality joins better than a hash join.

## 6. Join order, and why it matters

For three tables there are several orders: `(A ⋈ B) ⋈ C`, `(B ⋈ C) ⋈ A`, and so on. All give the same final rows (join is associative and commutative), but the **intermediate results** differ enormously, and the intermediate size is what you pay for at the next step.

An example: 1,000 customers (only 10 are from `NZ`), 20,000 orders, 60,000 order items. The query asks for the items of orders of NZ customers.

```python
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
print("A: intermediate", len(oi), "rows, work", w1 + w2)
# A: intermediate 60000 rows, work 140010
print("B: intermediate", len(co), "rows, work", w3 + w4)
# B: intermediate 215 rows, work 80225
same = sorted((r[4], r[0], r[2]) for r in a_final) == sorted((r[0], r[2], r[4]) for r in b_final)
print("same answer:", same, len(a_final))
# same answer: True 621

check = sqlite3.connect(":memory:")
check.execute("CREATE TABLE c (id, country)"); check.execute("CREATE TABLE o (id, customer_id)"); check.execute("CREATE TABLE i (id, order_id)")
check.executemany("INSERT INTO c VALUES (?,?)", C); check.executemany("INSERT INTO o VALUES (?,?)", O); check.executemany("INSERT INTO i VALUES (?,?)", I)
print(check.execute("SELECT COUNT(*) FROM c JOIN o ON c.id = o.customer_id JOIN i ON i.order_id = o.id WHERE c.country = 'NZ'").fetchone()[0])
# 621
print(len(C_nz) * len(I), "rows if we joined customers_nz to items with no shared column (a cross product)")
# 600000 rows if we joined customers_nz to items with no shared column (a cross product)
```

Order A first joins orders to items and produces **60,000** intermediate rows, then throws almost all of them away when it meets the 10 NZ customers. Order B starts with the tiny filtered side and has only **215** intermediate rows: about 280 times fewer. The final answer (621 rows, confirmed by `sqlite3`) is identical. Note that *hash-join work* differs by less (140,010 against 80,225) because hash join cost is linear in its inputs; with nested-loop joins, the gap would be quadratic. The third option, joining `customers_nz` to `items` first, has no shared column, so it is a **cross product** (600,000 rows) and an optimiser avoids it.

With `n` tables there are `n!` left-deep orders (more if bushy trees are allowed), so a real optimiser cannot try them all for large `n`. That is the job of the search in the next section.

## 7. A toy cost-based optimiser

A **cost-based optimiser** (CBO) estimates the cost of candidate plans and picks the cheapest. To estimate, it needs **statistics** about the data, collected by a command such as `ANALYZE`. Think of a map-maker who cannot walk every road, so keeps a summary: "about 500 houses, 20 streets".

### Statistics and selectivity

We keep, per column: row count, **number of distinct values** (NDV), **min and max**, an **equi-width histogram** (equal-width buckets and how many rows fall in each) and a short list of **most common values** (MCV) with their frequencies. **Selectivity** is the fraction of rows a condition keeps, between 0 and 1.

Under two classic assumptions:

- **Uniformity**: values are spread evenly, so `col = x` keeps `1 / NDV` of the rows and `col < x` keeps `(x - min) / (max - min)`. (Histograms and MCV lists refine this when data is skewed.)
- **Independence**: separate conditions do not influence each other, so `A AND B` keeps `sel(A) * sel(B)`.

```python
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

print("amount < 100        est", round(N * amount.sel_less(100)), "actual", actual("SELECT COUNT(*) FROM orders WHERE amount < 100"))
# amount < 100        est 396 actual 395
print("status = 'open'     est", round(N * status.sel_eq("open")), "actual", actual("SELECT COUNT(*) FROM orders WHERE status = 'open'"))
# status = 'open'     est 393 actual 393
print("status = 'open' (uniform) est", round(N * status.sel_eq_uniform()))
# status = 'open' (uniform) est 667
print("customer_id = 7     est", round(N * cust_id.sel_eq(7)), "actual", actual("SELECT COUNT(*) FROM orders WHERE customer_id = 7"))
# customer_id = 7     est 10 actual 7
both = N * amount.sel_less(100) * status.sel_eq("paid")                         # independence: multiply the selectivities
print("amount<100 AND paid est", round(both), "actual", actual("SELECT COUNT(*) FROM orders WHERE amount < 100 AND status = 'paid'"))
# amount<100 AND paid est 242 actual 242
```

The histogram nails the range (396 against 395). For `status`, pure uniformity would guess 667 open orders (one third, since there are three values) against the real 393, because `paid` is far more common; remembering the most common values fixes it. `customer_id = 7` is estimated at 10 (`2000 / 200`) while the actual is 7: with random data any single value deviates a little from the average.

### Estimating join size

For `R ⋈ S` on one column the standard estimate is

`rows = |R| * |S| / max(NDV_R, NDV_S)`

The reasoning: each of `|R|` rows has `|S| / NDV_S` partners if every value is equally common (and the smaller set of values is contained in the larger).

```python
def est_join_rows(n_left, n_right, ndv_left, ndv_right):
    return n_left * n_right / max(ndv_left, ndv_right)                          # containment + uniformity assumption

o_cust = ColumnStats([r[1] for r in O])
print("customers_nz JOIN orders  est", round(est_join_rows(len(C_nz), len(O), len(C_nz), o_cust.ndv)), "actual", len(co))
# customers_nz JOIN orders  est 200 actual 215
print("orders JOIN items         est", round(est_join_rows(len(O), len(I), len(O), len(set(i[1] for i in I)))), "actual", len(oi))
# orders JOIN items         est 60000 actual 60000
```

The estimates (200 and 60,000) are close to the real sizes (215 and 60,000). The second is exact because every item references exactly one order.

### Choosing the access path and the join algorithm

For one table, the optimiser compares a **full scan** (read every row, in order, cheap per row) with an **index scan** (a few steps down the tree, then one random fetch per matching row). If the filter keeps many rows, the random fetches lose. The constants below are illustrative, not any real engine's.

```python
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
```

The crossover between index and full scan falls between 20% and 30% selectivity under these constants, which is why an index on a low-selectivity column (say, a status flag) is often ignored. The join-cost model reproduces the pattern from the measured table in section 5: index nested loop for a small outer side, hash for big unsorted inputs, plain nested loop for tiny inputs, and sort-merge when the inputs arrive sorted.

### Searching join orders with dynamic programming

The key observation: the best plan for joining a *set* of tables is built from the best plans for two smaller sets, so we can solve subsets of size 2, then 3, then 4, remembering the best answer for each (**dynamic programming**; see [dynamic programming](../../03-algorithms/dynamic-programming/README.md) for the technique). Here the cost of a plan is the sum of the sizes of all intermediate join results, and we never consider cross products. Because we split a set into *any* two parts, bushy plans are included.

```python
from itertools import combinations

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
print(plan3, round(cost3), round(rows3))
# ('items', ('customers_nz', 'orders')) 800 600
best4 = dp_join_order(cards, edges)
cost4, rows4, plan4 = best4[frozenset(cards)]
print(plan4, round(cost4), round(rows4))
# ('products', ('items', ('customers_nz', 'orders'))) 1400 600
print(len(best4), "subsets solved")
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
print(len(valid), "valid left-deep orders; best", round(min(valid.values())), "worst", round(max(valid.values())))
# 8 valid left-deep orders; best 1400 worst 120600
print(cost4 <= min(valid.values()))
# True
```

For three tables the search picks "join `customers_nz` with `orders` first, then add `items`" (estimated cost 800), the same order that the real execution in section 6 found cheapest. For four tables it reaches estimated cost 1,400, and a brute-force check over all 8 cross-product-free left-deep orders confirms none is cheaper; the worst of them is estimated at 120,600, about 86 times more. The 10 solved subsets are the connected sets of a four-table chain. This is the same idea PostgreSQL's planner and many others use (with extra tricks and cut-offs); because the number of subsets grows as `2^n`, engines switch to heuristics or randomised search for dozens of tables (PostgreSQL's default switch-over is around a dozen, from memory; check the documentation for your version).

### Where estimates go wrong

The independence assumption fails when columns are **correlated**. Suppose every city belongs to exactly one country. Then `city = 'city0' AND country = 'PK'` is the *same* filter as `city = 'city0'`; multiplying the two selectivities counts the same restriction twice.

```python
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
print("city='city0' AND country='PK'  estimate", round(est), "actual", real)
# city='city0' AND country='PK'  estimate 100 actual 504
impossible = pdb.execute("SELECT COUNT(*) FROM people WHERE city = 'city0' AND country = 'UK'").fetchone()[0]
print("city='city0' AND country='UK'  estimate", round(est), "actual", impossible)
# city='city0' AND country='UK'  estimate 100 actual 0
print("error factor", round(real / est, 1))
# error factor 5.0
```

The estimate is 100 rows and the truth is 504 (five times more), and for the impossible combination it still says 100 while the truth is 0. A five-fold error at the leaf compounds through a join tree: the optimiser may pick a nested-loop join for what it believes is a tiny input. Remedies in real systems include **multi-column statistics** (PostgreSQL's `CREATE STATISTICS`), sampling, and re-optimising at run time. Other classic causes of bad estimates: skewed values, stale statistics, conditions wrapped in functions, and many chained joins.

## 8. Reading real plans

SQLite's `EXPLAIN QUERY PLAN` shows the plan it chose. The wording differs between versions, so we only test stable keywords: `SCAN` (read the whole table), `SEARCH` (use an index to jump to rows) and `USING INDEX`.

```python
def plan_of(con, sql, params=()):
    return [row[3] for row in con.execute("EXPLAIN QUERY PLAN " + sql, params)]      # column 3 is the human-readable detail

q = "SELECT * FROM orders WHERE customer_id = 7"
before = plan_of(db, q)
print("SCAN" in before[0], "SEARCH" in before[0])
# True False
db.execute("CREATE INDEX idx_orders_customer ON orders(customer_id)")
after = plan_of(db, q)
print("SEARCH" in after[0], "USING INDEX" in after[0], "idx_orders_customer" in after[0])
# True True True
print("COVERING INDEX" in plan_of(db, "SELECT customer_id FROM orders WHERE customer_id = 7")[0],
      "COVERING INDEX" in after[0])
# True False
print("SCAN" in plan_of(db, "SELECT * FROM orders WHERE customer_id + 0 = 7")[0])
# True
print("SCAN" in plan_of(db, "SELECT * FROM orders WHERE CAST(customer_id AS TEXT) = '7'")[0])
# True

join_plan = plan_of(db, "SELECT * FROM customers JOIN orders ON orders.customer_id = customers.id WHERE customers.country = 'NZ'")
print(any(d.startswith("SCAN customers") for d in join_plan), any(d.startswith("SEARCH orders USING INDEX") for d in join_plan))
# True True

db.execute("ANALYZE")
print(db.execute("SELECT COUNT(*) FROM sqlite_stat1").fetchone()[0] > 0)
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
print(len(nz_ids), n_plus_one, len(statements), per_customer == joined_counts)
# 41 42 1 True
```

Reading the results:

- Before the index, the plan is a `SCAN`; after it, a `SEARCH ... USING INDEX`. This is the optimiser choosing the *access path* from section 7.
- Selecting only the indexed column gives a **covering index** plan (the index alone holds everything needed, no table fetch); `SELECT *` does not.
- Wrapping the indexed column in an expression (`customer_id + 0`, or `CAST`) hides it from the index, so the plan falls back to `SCAN`.
- The join plan scans `customers` (filtering NZ) and *searches* `orders` through the index, which is the "small outer side, indexed inner side" index nested-loop pattern.
- `ANALYZE` stored statistics in `sqlite_stat1`, the miniature of the statistics in section 7.
- The last lines show the **N+1** problem: 41 NZ customers cost 42 statements one by one, against 1 statement with a join, with identical results.

**PostgreSQL** gives much more. `EXPLAIN` prints the plan with the estimated cost and row count of every node (`Seq Scan`, `Index Scan`, `Hash Join`, `Nested Loop`, `Merge Join`, `Sort`, `HashAggregate`). `EXPLAIN ANALYZE` also **runs** the query and prints the *actual* rows and time per node next to the estimates. Comparing `rows=` (estimated) with `actual rows=` is the single best way to find a bad estimate like the correlated example above: a node where they differ by 10x or more is where the plan went wrong. Remember that `EXPLAIN ANALYZE` really executes the statement, so wrap data-changing statements in a transaction you roll back. See the [PostgreSQL lesson](../postgresql/README.md) for the engine-specific features, and the [indexes lab](../indexes-query-plans/01-indexes-lab.md) for more plan reading.

## 9. What else changes in real systems

- **Filter and projection push-down**: apply `WHERE` conditions as early as possible (ideally inside the scan or index lookup) and carry only the columns needed upwards, so fewer, narrower rows reach the expensive operators.
- **Subquery flattening** (unnesting): `WHERE x IN (SELECT ...)` can often be rewritten as a join, which opens up more join orders and algorithms.
- **Prepared statements and plan caching**: parsing and planning cost time, so many systems let you prepare a statement once with placeholders (`?` or `$1`) and execute it many times, caching the plan. Caching can hurt too: a plan chosen for a rare parameter value may be poor for a common one (engines such as PostgreSQL decide when to use a generic plan versus re-planning per value). Parameters also protect against SQL injection.
- **Parallel and distributed execution**, **vectorised** operators and **adaptive** execution that corrects the plan at run time all build on the same operators.

The first two are easy to demonstrate with the tables we already have:

```python
# Push the filter below the join: same answer, far fewer rows reach the join
late_join, work_late = hash_join(C, O, 0, 1)                         # join everything first ...
late = [r for r in late_join if r[1] == "NZ"]                        # ... filter afterwards
early, work_early = hash_join(C_nz, O, 0, 1)                         # filter first, then join
print(len(late_join), "joined rows, then", len(late), "kept; work", work_late)
# 20000 joined rows, then 215 kept; work 21000
print(len(early), "joined rows; work", work_early)
# 215 joined rows; work 20010
print(sorted(late) == sorted(early))
# True

# Subquery flattening: IN (subquery) and a join give the same rows when the subquery column is unique
nested = db.execute("SELECT id FROM orders WHERE customer_id IN (SELECT id FROM customers WHERE country = 'NZ') ORDER BY id").fetchall()
flat = db.execute("SELECT o.id FROM orders o JOIN customers c ON c.id = o.customer_id WHERE c.country = 'NZ' ORDER BY o.id").fetchall()
print(len(nested), nested == flat)
# 407 True
```

Pushing the filter down shrinks the join output from 20,000 rows to 215 with the same final answer (the saving here is small in raw work because the hash join is linear, but the 20,000 rows no longer need to be built, passed up or filtered later). The flattening works here because `customers.id` is unique, so the join cannot duplicate any order.

## 10. Common mistakes

- **Stale statistics**: after a big load or delete the optimiser still believes the old row counts and picks a plan for the wrong table size. Run `ANALYZE` (or rely on auto-analyse) after bulk changes.
- **Functions on indexed columns**: `WHERE lower(email) = ...` or `WHERE col + 0 = ...` cannot use a plain index on the column (section 8). Compare the bare column, or create an expression index.
- **Implicit casts**: comparing a column to a value of a different type (for example a number column against text, in engines that convert the column rather than the constant) can silently disable the index. Match the types in the query. Behaviour differs between engines, so check the plan.
- **`SELECT *`**: carries every column through every operator, defeats covering indexes and breaks when the schema changes. Name the columns you need.
- **N+1 queries**: one query for a list, then one more per item. Use a join, or fetch with `IN (...)`.
- **Trusting estimates blindly**: correlated columns, skew and many joins produce bad estimates; compare estimated and actual rows in the plan.
- **Reading the plan only once**: a plan on a ten-row test table says nothing about production size. Test with realistic data volumes.
- **Forgetting `NULL` semantics in joins**: `NULL = NULL` is not true, so rows with `NULL` keys vanish from an inner join.

## 11. Two real-world examples

**Example 1: The report that got slower overnight.** A reporting query joined a large `orders` table to a small `regions` table and ran in seconds for months. After a bulk import of several million rows, it began to take minutes. The plan showed a nested-loop join that scanned `orders` once per region: the optimiser still believed `orders` was small because its statistics were from before the import. Refreshing the statistics made it switch to a hash join. The lesson: the plan is only as good as the statistics, and a sudden slowdown after a data change is a prime suspect. (This is an illustrative scenario, not a specific incident.)

**Example 2: The page that made 300 queries.** A web page listed 50 customers with their latest orders. The application code ran one query for the customers and then one query per customer for orders, and later, another per order for its items. Each query was fast on its own and used its index, so the database looked healthy, yet the page needed hundreds of round trips. Replacing them with one join (or two queries using `IN`) cut the count to one or two and removed the network wait. The lesson: the optimiser can only improve one statement at a time; the number of statements is the application's responsibility.

## 12. Practice

1. Using the small relations in section 3, write the relational-algebra steps (selection, join, group) to find customers from `PK` whose total spend is at least 70, and compute the result.
2. How many rows does the `Scan` produce for `SELECT * FROM orders ORDER BY amount LIMIT 3` in our operator model? Why is it not 3?
3. Compare the work of the nested-loop and hash joins on two 300-row tables with keys from 1 to 300. By what factor do they differ?
4. Use the join-size formula to estimate `customers JOIN orders` (section 4 tables) and check the estimate with `sqlite3`.
5. What does `nested_loop_join([(None, "a")], [(None, "b")], 0, 0)` return, and why is that correct SQL behaviour?
6. Run `dp_join_order` on three tables `a` (1,000 rows), `b` (10 rows) and `c` (100 rows) joined in a chain `a-b-c` with `NDV(a.k)=1000`, `NDV(b.k)=10`, `NDV(b.m)=10`, `NDV(c.m)=100`. Which join happens first, and why?

<details>
<summary>Solutions</summary>

1. Select `PK` customers (σ), join to orders on `id = customer_id` (⋈), group by name with `SUM(amount)` (γ), keep totals of at least 70 (σ again, i.e. `HAVING`).
   ```python
   pk_totals = [(n, t) for n, t in sorted(totals.items()) if t >= 70 and any(c[1] == n and c[2] == "PK" for c in customers_small)]
   print(pk_totals)
   # [('Asha', 70), ('Chen', 100)]
   ```
2. A sort is a blocking operator: it must read all its input before it can emit the first row, so the scan runs to the end even though only 3 rows leave.
   ```python
   scan3 = Scan(ord_rows)
   print(len(run(Limit(Sort(scan3, key=lambda r: r[2]), 3))), scan3.produced)
   # 3 2000
   ```
3. ```python
   rows, work = hash_join(make_table("L", 300, 300, 0, random.Random(1)), make_table("R", 300, 300, 0, random.Random(2)), 0, 0)
   rows2, work2 = nested_loop_join(make_table("L", 300, 300, 0, random.Random(1)), make_table("R", 300, 300, 0, random.Random(2)), 0, 0)
   print(work, work2, len(rows) == len(rows2))
   # 600 90000 True
   ```
   Same rows, but 600 against 90,000 units of work: a factor of 150.
4. ```python
   print(round(est_join_rows(len(cust_rows), len(ord_rows), 200, ColumnStats([r[1] for r in ord_rows]).ndv)),
         db.execute("SELECT COUNT(*) FROM customers c JOIN orders o ON o.customer_id = c.id").fetchone()[0])
   # 2000 2000
   ```
   Every order belongs to exactly one customer, so the join has one row per order: 2,000.
5. ```python
   print(nested_loop_join([(None, "a")], [(None, "b")], 0, 0))
   # ([], 1)
   ```
   It returns no rows after one comparison. In SQL `NULL = NULL` is unknown, not true, so a `NULL` key matches nothing.
6. ```python
   b = dp_join_order({"a": 1000, "b": 10, "c": 100}, [("a", "b", 1000, 10), ("b", "c", 10, 100)])
   c, r, p = b[frozenset("abc")]
   print(p, round(c), round(r))
   # ('a', ('b', 'c')) 20 10
   ```
   It joins `b` and `c` first (estimated 10 rows), then adds `a`. Joining `a` and `b` first also gives 10 rows with these statistics, so the two orders tie at cost 20 and the search keeps the first it finds. Both avoid the cross product of `a` and `c` (100,000 rows), which is what a careless order would create.

</details>

## 13. Check yourself

1. List the stages from SQL text to result rows.
2. What is the difference between a logical plan and a physical plan?
3. In the iterator model, what do `open`, `next` and `close` do, and why does `LIMIT` stop early?
4. Which operators are blocking, and what does that mean?
5. When does an index nested-loop join beat a hash join?
6. Why can a hash join not handle `a.x < b.y`?
7. Why does join order matter even though every order gives the same rows?
8. What are the uniformity and independence assumptions, and when do they fail?

<details>
<summary>Answers</summary>

1. Parse, bind (analyse), build the logical plan, optimise, produce the physical plan, execute.
2. The logical plan says *what* to compute as relational-algebra operators; the physical plan picks a concrete *algorithm* for each (index scan or full scan, hash join or nested loop).
3. `open` prepares, `next` returns one row or `None`, `close` cleans up. A `Limit` operator simply stops calling `next` on its child once it has enough rows, so the work below it stops too (unless a blocking operator sits in between).
4. Sort and hash aggregate (and the build side of a hash join). They must consume all of their input before producing any output.
5. When the outer side is small, because the cost is one index probe per outer row, while the hash join must read the whole other table to build its hash table.
6. A hash table can only find rows with *equal* keys; an inequality needs ordering or a scan, so engines use nested loop or sort-merge-style approaches for it.
7. The intermediate results differ in size, and the size of each intermediate result is the input to the next join. A bad order can create millions of rows that are later discarded.
8. Uniformity: every value is equally common. Independence: separate conditions do not affect each other. They fail with skewed data (a few values dominate) and correlated columns (city and country), producing estimates that are off by large factors.

</details>

[Back to Databases](../README.md)
