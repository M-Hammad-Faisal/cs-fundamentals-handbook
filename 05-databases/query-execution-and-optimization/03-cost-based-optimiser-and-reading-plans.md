# The Cost-Based Optimiser and Reading Query Plans

**Prerequisites:** [Join algorithms and join order](02-join-algorithms-and-join-order.md), [indexes and query plans](../indexes-query-plans/README.md) (what an index is, `EXPLAIN`) and [dynamic programming](../../03-algorithms/dynamic-programming/README.md) for the join-order search.

## 1. In plain words

The **optimiser** is the travel agent of the database: it compares ways of answering your query, guesses the price of each and books the cheapest. It cannot try them for real, so it guesses from a summary of the data. Good summaries give good plans. Wrong summaries give plans that are sensible for data you do not have.

The code below rebuilds the tables used in the join lesson.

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
print(len(oi), len(co))
# 60000 215
```

## 2. A toy cost-based optimiser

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

The crossover between index and full scan falls between 20% and 30% selectivity under these constants, which is why an index on a low-selectivity column (say, a status flag) is often ignored. The join-cost model reproduces the pattern from the measured table in [the join lesson](02-join-algorithms-and-join-order.md): index nested loop for a small outer side, hash for big unsorted inputs, plain nested loop for tiny inputs, and sort-merge when the inputs arrive sorted.

### Searching join orders with dynamic programming

The key observation: the best plan for joining a *set* of tables is built from the best plans for two smaller sets, so we can solve subsets of size 2, then 3, then 4, remembering the best answer for each (**dynamic programming**; see [dynamic programming](../../03-algorithms/dynamic-programming/README.md) for the technique). Here the cost of a plan is the sum of the sizes of all intermediate join results, and we never consider cross products. Because we split a set into *any* two parts, bushy plans are included.

```python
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

For three tables the search picks "join `customers_nz` with `orders` first, then add `items`" (estimated cost 800), the same order that the real execution in [the join lesson](02-join-algorithms-and-join-order.md) found cheapest. For four tables it reaches estimated cost 1,400, and a brute-force check over all 8 cross-product-free left-deep orders confirms none is cheaper; the worst of them is estimated at 120,600, about 86 times more. The 10 solved subsets are the connected sets of a four-table chain. This is the same idea PostgreSQL's planner and many others use (with extra tricks and cut-offs); because the number of subsets grows as `2^n`, engines switch to heuristics or randomised search for dozens of tables (PostgreSQL's default switch-over is around a dozen, from memory; check the documentation for your version).

## 3. Where estimates go wrong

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

## 4. Reading real plans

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

- Before the index, the plan is a `SCAN`; after it, a `SEARCH ... USING INDEX`. This is the optimiser choosing the *access path* from section 2.
- Selecting only the indexed column gives a **covering index** plan (the index alone holds everything needed, no table fetch); `SELECT *` does not.
- Wrapping the indexed column in an expression (`customer_id + 0`, or `CAST`) hides it from the index, so the plan falls back to `SCAN`.
- The join plan scans `customers` (filtering NZ) and *searches* `orders` through the index, which is the "small outer side, indexed inner side" index nested-loop pattern.
- `ANALYZE` stored statistics in `sqlite_stat1`, the miniature of the statistics in section 2.
- The last lines show the **N+1** problem: 41 NZ customers cost 42 statements one by one, against 1 statement with a join, with identical results.

**PostgreSQL** gives much more. `EXPLAIN` prints the plan with the estimated cost and row count of every node (`Seq Scan`, `Index Scan`, `Hash Join`, `Nested Loop`, `Merge Join`, `Sort`, `HashAggregate`). `EXPLAIN ANALYZE` also **runs** the query and prints the *actual* rows and time per node next to the estimates. Comparing `rows=` (estimated) with `actual rows=` is the single best way to find a bad estimate like the correlated example above: a node where they differ by 10x or more is where the plan went wrong. Remember that `EXPLAIN ANALYZE` really executes the statement, so wrap data-changing statements in a transaction you roll back. See the [PostgreSQL topic](../postgresql/README.md) for the engine-specific features, and the [indexes lab](../indexes-query-plans/01-indexes-lab.md) for more plan reading.

## 5. What changes in real systems

Real optimisers follow the same plan of attack with far richer inputs.

| Toy version here | Real engines |
|------------------|--------------|
| cost = intermediate row counts | separate costs for sequential pages, random pages and CPU work, set by configuration |
| exact statistics over all rows | statistics from a sample, refreshed by `ANALYZE` or automatically |
| single-column histograms | optional multi-column statistics, expression statistics |
| every connected subset searched | heuristics or randomised search when there are many tables |
| one fixed plan | some systems re-optimise or switch strategy while running |

- **Plan caching.** A cached plan for a parameterised query may suit one value and be poor for another.
- **Hints.** Some databases let you force an index or join type. Treat this as a last resort: fix the statistics or the query first, because a forced plan stays forced as the data changes.

## 6. Common mistakes

- **Stale statistics**: after a big load or delete the optimiser still believes the old row counts and picks a plan for the wrong table size. Run `ANALYZE` (or rely on auto-analyse) after bulk changes.
- **Functions on indexed columns**: `WHERE lower(email) = ...` or `WHERE col + 0 = ...` cannot use a plain index on the column (section 4). Compare the bare column, or create an expression index.
- **Implicit casts**: comparing a column to a value of a different type (for example a number column against text, in engines that convert the column rather than the constant) can silently disable the index. Match the types in the query. Behaviour differs between engines, so check the plan.
- **Trusting estimates blindly**: correlated columns, skew and many joins produce bad estimates; compare estimated and actual rows in the plan.
- **Reading the plan only once**: a plan on a ten-row test table says nothing about production size. Test with realistic data volumes.

## 7. Two real-world examples

**Example 1: The report that got slower overnight.** A reporting query joined a large `orders` table to a small `regions` table and ran in seconds for months. After a bulk import of several million rows, it began to take minutes. The plan showed a nested-loop join that scanned `orders` once per region: the optimiser still believed `orders` was small because its statistics were from before the import. Refreshing the statistics made it switch to a hash join. The lesson: the plan is only as good as the statistics, and a sudden slowdown after a data change is a prime suspect. (This is an illustrative scenario, not a specific incident.)

**Example 2: The index that was "ignored".** A developer added an index on an order status column and saw the query still scan the table. Most rows had the status being searched for, so fetching them one by one through the index would have cost more than reading everything. A search for the rare status did use the index.

## 8. Practice

1. Use the join-size formula to estimate `customers JOIN orders` (the seeded tables above) and check the estimate with `sqlite3`.
2. Run `dp_join_order` on three tables `a` (1,000 rows), `b` (10 rows) and `c` (100 rows) joined in a chain `a-b-c` with `NDV(a.k)=1000`, `NDV(b.k)=10`, `NDV(b.m)=10`, `NDV(c.m)=100`. Which join happens first, and why?
3. Estimate the rows for `amount >= 400` with the histogram and compare with the true count.
4. For a table of 1,000,000 rows, find the selectivity at which `scan_choice` stops preferring the index, to the nearest 1%.
5. `people` has 20 cities and 5 countries. What does the independence assumption estimate for `city = 'city1' AND country = 'UK'`, and what is the true count?
6. Add an index on `orders(status, amount)` and check that `SELECT amount FROM orders WHERE status = 'open'` uses a covering index.

<details>
<summary>Solutions</summary>

1. ```python
   print(round(est_join_rows(len(cust_rows), len(ord_rows), 200, ColumnStats([r[1] for r in ord_rows]).ndv)),
         db.execute("SELECT COUNT(*) FROM customers c JOIN orders o ON o.customer_id = c.id").fetchone()[0])
   # 2000 2000
   ```
   Every order belongs to exactly one customer, so the join has one row per order: 2,000.
2. ```python
   b = dp_join_order({"a": 1000, "b": 10, "c": 100}, [("a", "b", 1000, 10), ("b", "c", 10, 100)])
   c, r, p = b[frozenset("abc")]
   print(p, round(c), round(r))
   # ('a', ('b', 'c')) 20 10
   ```
   It joins `b` and `c` first (estimated 10 rows), then adds `a`. Joining `a` and `b` first also gives 10 rows with these statistics, so the two orders tie at cost 20 and the search keeps the first it finds. Both avoid the cross product of `a` and `c` (100,000 rows), which is what a careless order would create.
3. ```python
   print(round(N * (1 - amount.sel_less(400))), db.execute("SELECT COUNT(*) FROM orders WHERE amount >= 400").fetchone()[0])
   # 380 380
   ```
4. ```python
   print(next(p for p in range(1, 101) if scan_choice(1_000_000, p / 100)[0] == "full scan"))
   # 25
   ```
   The answer is near `1 / RANDOM_PENALTY`, because the tree descent is tiny beside the row fetches.
5. ```python
   print(round(est), pdb.execute("SELECT COUNT(*) FROM people WHERE city = 'city1' AND country = 'UK'").fetchone()[0])
   # 100 479
   ```
   `city1` is in the UK, so the country condition removes nothing, yet the estimate multiplies it in anyway.
6. ```python
   db.execute("CREATE INDEX idx_status_amount ON orders(status, amount)")
   print("COVERING INDEX idx_status_amount" in plan_of(db, "SELECT amount FROM orders WHERE status = 'open'")[0])
   # True
   ```

</details>

## 9. Check yourself

1. What statistics does an optimiser keep about a column?
2. What are the uniformity and independence assumptions, and when do they fail?
3. How is the size of an equality join estimated?
4. Why can a full scan beat an index scan?
5. How does dynamic programming avoid trying every join order from scratch?
6. In a PostgreSQL plan, what is the difference between `EXPLAIN` and `EXPLAIN ANALYZE`?
7. What is a covering index?
8. What would you check first when a query suddenly becomes slow after a bulk load?

<details>
<summary>Answers</summary>

1. Row count, number of distinct values, minimum and maximum, a histogram and the most common values.
2. Uniformity: every value is equally common. Independence: separate conditions do not affect each other. They fail with skewed data (a few values dominate) and correlated columns (city and country), producing estimates that are off by large factors.
3. `|R| * |S| / max(NDV_R, NDV_S)`.
4. An index scan fetches rows one by one from scattered places; if many rows match, reading the table in order is cheaper.
5. The best plan for a set of tables is built from the remembered best plans of two smaller sets.
6. `EXPLAIN` shows estimates only; `EXPLAIN ANALYZE` runs the statement and shows actual rows and times as well.
7. An index that holds every column the query needs, so the table itself is not read.
8. Whether the statistics are stale, by comparing estimated and actual rows, and running `ANALYZE`.

</details>

[Back to Databases](../README.md)
