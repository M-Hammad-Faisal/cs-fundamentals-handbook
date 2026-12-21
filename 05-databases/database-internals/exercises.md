# Database Internals: Exercises

These problems go with the [Database Internals lesson](README.md). Try each one before opening its solution.

## Problems

### How a Database Runs Your Query

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import sqlite3
import random
import math
from collections import Counter, defaultdict
from functools import cmp_to_key
from itertools import permutations
from itertools import combinations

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

### Storage Layouts, Column Stores and Analytics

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
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [How a Database Runs Your Query](01-query-execution-joins-and-the-optimizer.md) · [Storage Layouts, Column Stores and Analytics](02-storage-layouts-columnar-stores-and-olap.md)
