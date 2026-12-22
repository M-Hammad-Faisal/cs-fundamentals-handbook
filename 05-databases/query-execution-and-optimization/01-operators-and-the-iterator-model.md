# Query Execution: the Pipeline, Relational Algebra and the Iterator Model

**Prerequisites:** [The relational model and SQL](../relational-sql/README.md) (tables, joins, `GROUP BY`) and [Big-O notation](../../01-complexity/big-o/README.md). Everything is plain Python with the standard library; `sqlite3` is used as the referee that checks our answers.

## 1. In plain words

SQL is **declarative**: you say *what* rows you want, never *how* to find them. Think of asking a travel agent for "the cheapest way to Lisbon on Friday". The agent does not read every timetable in order; they consider several routes, estimate each one's cost, pick the cheapest, and only then book it. A database does the same in two stages:

1. **Plan**: turn the SQL text into a tree of small operations (scan, filter, join, sort) and choose the cheapest tree. The part that chooses is the **optimiser**.
2. **Execute**: run that tree, passing rows from one operation to the next.

This lesson builds the **executor** in miniature: operators that pull rows from each other. [Join algorithms and join order](02-join-algorithms-and-join-order.md) and [the cost-based optimiser](03-cost-based-optimiser-and-reading-plans.md) follow it.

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

## 5. The same operators as Python generators

A Python generator is the iterator model with the bookkeeping done for you: `next()` resumes the function until its next `yield`, and closing the generator is `close()`. Writing the plan this way makes the pull-based flow easy to see. Below, every operator logs when it handles a row, so you can watch the order in which work really happens.

```python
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
print(log)                              # building the plan does no work
# []
print(list(pipeline))
# [12, 30]
print(*log, sep="\n")
# scan 5
# scan 12
# keep 12
# scan 7
# scan 30
# keep 30
```

The log interleaves `scan` and `keep`: rows travel up one at a time, not scan-everything-then-filter. The values 7 onwards after the second match are never touched. Now put a blocking operator in the middle and watch the order change.

```python
def g_sort(rows):
    buffer = list(rows)                 # drain the child completely first
    log.append(f"sort {len(buffer)} rows")
    yield from sorted(buffer)

log.clear()
print(list(g_limit(g_sort(g_scan([5, 12, 7, 30])), 2)))
# [5, 7]
print(log)
# ['scan 5', 'scan 12', 'scan 7', 'scan 30', 'sort 4 rows']
```

All four rows are scanned and sorted before the first one comes out. That is why `ORDER BY ... LIMIT 2` on an unindexed column still reads the whole table, while `LIMIT 2` alone may read two rows. An index that already holds rows in the wanted order removes the sort node, and the early stop returns.

### A top-N shortcut

A full sort keeps every row in memory. When the query only wants the smallest `k`, engines can keep a small **heap** of the best `k` seen so far. The input is still read completely, but memory drops from `n` rows to `k`.

```python
import heapq

amounts = [r[2] for r in ord_rows]
print(heapq.nsmallest(3, amounts) == sorted(amounts)[:3], len(amounts))
# True 2000
```

## 6. What changes in real systems

- **Batches and compilation.** Calling `next()` once per row costs a function call per row per operator. Vectorised engines pass batches; compiling engines generate code for the whole pipeline. See [compression and fast scans](../storage-layouts-and-olap/02-compression-and-fast-scans.md) for a counted experiment.
- **Parallelism.** A plan can run several copies of a scan or join on different slices of the data, with an exchange or gather operator that combines the streams.
- **Memory limits.** A sort or hash table that does not fit in its memory budget writes temporary files to disk, which is much slower. PostgreSQL's `work_mem` setting controls that budget per operation.
- **Prepared statements and plan caching**: parsing and planning cost time, so many systems let you prepare a statement once with placeholders (`?` or `$1`) and execute it many times, caching the plan. Caching can hurt too: a plan chosen for a rare parameter value may be poor for a common one (engines such as PostgreSQL decide when to use a generic plan versus re-planning per value). Parameters also protect against SQL injection.

## 7. Common mistakes

- **Believing the written order is the run order.** `SELECT` is written first but `FROM` and `WHERE` run before it. This is why a column alias from `SELECT` is not usable in `WHERE` in standard SQL.
- **Expecting `LIMIT` to make any query cheap.** A sort or aggregate below it still consumes all its input (section 4).
- **`SELECT *`**: carries every column through every operator, defeats covering indexes and breaks when the schema changes. Name the columns you need.
- **Relying on row order without `ORDER BY`.** Rows come out in whatever order the chosen operators produce them, and a new plan may change it.
- **Confusing set and bag.** Relational algebra is often taught on sets, but SQL keeps duplicates unless you say `DISTINCT`.

## 8. Two real-world examples

**Example 1: A search box that shows ten results.** A product page runs a filtered query with `LIMIT 10`. With no `ORDER BY`, the engine can stop as soon as ten rows pass the filter. Someone then adds "sort by newest", and with no index on the date the engine must read and sort every matching row to return the same ten. (Illustrative scenario.)

**Example 2: Exporting a large table.** A script reads millions of rows to write a file. Fetching them all into one list exhausts memory; iterating over the cursor in batches keeps memory flat, because the database side and the program side both work as a stream.

## 9. Practice

1. Using the small relations in section 3, write the relational-algebra steps (selection, join, group) to find customers from `PK` whose total spend is at least 70, and compute the result.
2. How many rows does the `Scan` produce for `SELECT * FROM orders ORDER BY amount LIMIT 3` in our operator model? Why is it not 3?
3. Write a `Distinct` operator that emits each row only the first time it sees it. Run it over the customer countries. Is it blocking?
4. Write an `Offset` operator that skips the first `n` rows. How many rows does the scan produce for `OFFSET 1000 LIMIT 5`?
5. For the filter `status = 'void'` followed by `LIMIT 2`, how many rows does the scan read? Compare with the number of void orders in the table.
6. A global `COUNT(*)` needs how much memory in `HashAggregate`? Build it and print the result and the number of groups.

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
3. It is not blocking: a row can be emitted as soon as it is seen for the first time. Its memory grows with the number of distinct rows.
   ```python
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
   ```python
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
   ```python
   scan5 = Scan(ord_rows)
   run(Limit(Filter(scan5, lambda r: r[3] == "void"), 2))
   print(scan5.produced, sum(r[3] == "void" for r in ord_rows))
   # 19 387
```
6. One accumulator: constant memory, although it must still read every row.
   ```python
   counter = HashAggregate(Scan(ord_rows), group_key=lambda r: (), init=0, step=lambda acc, r: acc + 1)
   result = run(counter)
   print(result, len(result))
   # [((), 2000)] 1
```

</details>

## 10. Check yourself

1. List the stages from SQL text to result rows.
2. What is the difference between a logical plan and a physical plan?
3. In the iterator model, what do `open`, `next` and `close` do, and why does `LIMIT` stop early?
4. Which operators are blocking, and what does that mean?
5. Which relational-algebra operator matches `WHERE`, and which matches the `SELECT` list?
6. Why may the optimiser move a filter below a join?
7. How is a Python generator like an operator in the iterator model?
8. Why does `ORDER BY x LIMIT 5` get much cheaper with an index on `x`?

<details>
<summary>Answers</summary>

1. Parse, bind (analyse), build the logical plan, optimise, produce the physical plan, execute.
2. The logical plan says *what* to compute as relational-algebra operators; the physical plan picks a concrete *algorithm* for each (index scan or full scan, hash join or nested loop).
3. `open` prepares, `next` returns one row or `None`, `close` cleans up. A `Limit` operator simply stops calling `next` on its child once it has enough rows, so the work below it stops too (unless a blocking operator sits in between).
4. Sort and hash aggregate (and the build side of a hash join). They must consume all of their input before producing any output.
5. `WHERE` is selection (σ); the `SELECT` list is projection (π).
6. Because of algebraic laws: filtering one input first gives the same result as filtering the joined rows, as long as the condition uses only that input's columns (outer joins need more care).
7. It produces one value each time it is asked, pauses in between, and does no work until asked.
8. The index already stores rows in order of `x`, so the engine reads the first five entries and stops, with no sort.

</details>

[Back to Databases](../README.md)
