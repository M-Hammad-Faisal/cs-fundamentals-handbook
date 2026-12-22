# Join Algorithms and Join Order

**Prerequisites:** [Query execution and the iterator model](01-operators-and-the-iterator-model.md) and [Big-O notation](../../01-complexity/big-o/README.md). [Indexes and query plans](../indexes-query-plans/README.md) helps with the index-based join.

## 1. In plain words

A **join** matches rows of one table with rows of another, such as each order with its customer. Imagine pairing 500 returned library books with 500 borrower cards. You could hold up each book and read through every card; you could first sort cards into labelled boxes; or you could sort both piles and walk down them together. The answer is the same each time, but the effort is very different. A database makes this choice for every join, and also chooses the *order* in which to join several tables.

The code below builds the small tables that later sections use.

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
print(len(cust_rows), len(ord_rows))
# 200 2000
```

## 2. Join algorithms, implemented and counted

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

## 3. When does each win? A cost table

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
- **Index nested loop** does one probe per outer row. With 20 outer rows it needs just 20 probes while the hash join must read all 20,000 rows to build its table. This is why a *small filtered result joined to a big indexed table* is the classic index-nested-loop case. (A real B-tree probe costs about `log n` page reads, not 1; the counter shows probes, and the toy cost model in [the optimiser lesson](03-cost-based-optimiser-and-reading-plans.md) charges `log2 m`.)
- **Hash join** is linear: `n + m`. It is the default choice for large unsorted inputs with an equality condition. It needs memory for the hash table (real engines spill to disk in partitions when it does not fit) and works **only for equality** joins.
- **Sort-merge** pays for sorting (about `n log n`) but then the merge itself is linear. It wins when the inputs are **already sorted** (say, both read through an index on the join key) or when the output must be sorted anyway. It also handles inequality joins better than a hash join.

## 4. Join order, and why it matters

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

With `n` tables there are `n!` left-deep orders (more if bushy trees are allowed), so a real optimiser cannot try them all for large `n`. That is the job of the search in [the optimiser lesson](03-cost-based-optimiser-and-reading-plans.md).

## 5. Outer, semi and anti joins

The same hash table answers three other questions. Only the probe step changes.

| Join | Question | Output | SQL |
|------|----------|--------|-----|
| Inner | which pairs match? | matching pairs | `JOIN` |
| Left outer | all left rows, with matches if any | pairs, plus unmatched left rows padded with `NULL` | `LEFT JOIN` |
| Semi | which left rows have at least one match? | left rows, each once | `EXISTS`, `IN` |
| Anti | which left rows have no match? | left rows | `NOT EXISTS` |

```python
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
```

Asha has two visits, so the left join lists her twice and the semi join once. The `NULL` key on the left never matches, so it is padded in the left join and counted as "no match" by the anti join. Note that SQL's `NOT IN` behaves differently from `NOT EXISTS` when the subquery contains a `NULL`: it then returns no rows at all.

```python
sq = sqlite3.connect(":memory:")
sq.execute("CREATE TABLE p (k, name)"); sq.execute("CREATE TABLE v (k, day)")
sq.executemany("INSERT INTO p VALUES (?,?)", people); sq.executemany("INSERT INTO v VALUES (?,?)", visits)
print(sq.execute("SELECT name FROM p WHERE k NOT IN (SELECT k FROM v)").fetchall())
# []
print(sq.execute("SELECT name FROM p WHERE NOT EXISTS (SELECT 1 FROM v WHERE v.k = p.k) ORDER BY name").fetchall())
# [('Ben',), ('Zed',)]
```

## 6. When the hash table does not fit: partitioned hash join

If the build side is bigger than memory, the engine splits **both** inputs into partitions by hashing the join key. Rows with equal keys always land in the same partition number, so each pair of partitions can be joined on its own. This is often called a **Grace hash join**.

```python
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
print(partitioned_hash_join(skewed, [(7, "x")] * 3 + skewed, 16)[1])
# 4000
```

More partitions mean a smaller hash table for each, at the price of writing every row out and reading it back. **Skew** defeats the idea: rows with one common key cannot be split apart, so that partition stays as large as before.

## 7. What changes in real systems

- **Filter and projection push-down**: apply `WHERE` conditions as early as possible (ideally inside the scan or index lookup) and carry only the columns needed upwards, so fewer, narrower rows reach the expensive operators.
- **Subquery flattening** (unnesting): `WHERE x IN (SELECT ...)` can often be rewritten as a join, which opens up more join orders and algorithms.
- **Block nested loop** and caching variants read the outer side in chunks to cut repeated passes over the inner side.
- **Distributed joins** must first bring matching keys together, by sending the small table to every node or by reshuffling both tables on the join key.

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

## 8. Common mistakes

- **Forgetting `NULL` semantics in joins**: `NULL = NULL` is not true, so rows with `NULL` keys vanish from an inner join.
- **Missing join condition.** Leaving it out gives a cross product: every row with every row.
- **Assuming a join returns at most as many rows as its larger input.** Duplicate keys multiply rows, and totals computed afterwards are inflated.
- **No index on the foreign key.** Without it, a small filtered outer side cannot use an index nested-loop join.
- **Joining on mismatched types.** A conversion applied to the column can stop an index being used.
- **N+1 queries**: one query for a list, then one more per item. Use a join, or fetch with `IN (...)`.

## 9. Two real-world examples

**Example 1: The doubled revenue figure.** A report joined orders to payments and summed the order amount. Orders paid in two instalments appeared twice, so their amounts were counted twice. Summing payments per order first, then joining, fixed it. (Illustrative scenario.)

**Example 2: The page that made 300 queries.** A web page listed 50 customers with their latest orders. The application code ran one query for the customers and then one query per customer for orders, and later, another per order for its items. Each query was fast on its own and used its index, so the database looked healthy, yet the page needed hundreds of round trips. Replacing them with one join (or two queries using `IN`) cut the count to one or two and removed the network wait. The lesson: the optimiser can only improve one statement at a time; the number of statements is the application's responsibility.

## 10. Practice

1. Compare the work of the nested-loop and hash joins on two 300-row tables with keys from 1 to 300. By what factor do they differ?
2. What does `nested_loop_join([(None, "a")], [(None, "b")], 0, 0)` return, and why is that correct SQL behaviour?
3. Join a table of 50 rows that all have key 1 with another such table. How many rows come out, and how much work does the hash join report?
4. Run `sort_merge_join` on inputs that are already sorted and on the same rows shuffled. Are the outputs equal as multisets, and which reports more work?
5. Use a semi join to list the ids of customers who have at least one `void` order, and check the count with `sqlite3`.
6. Using section 4, work out the hash-join work for the order "customers_nz with orders, then items" if there were no `NZ` customers at all.

<details>
<summary>Solutions</summary>

1. ```python
   rows, work = hash_join(make_table("L", 300, 300, 0, random.Random(1)), make_table("R", 300, 300, 0, random.Random(2)), 0, 0)
   rows2, work2 = nested_loop_join(make_table("L", 300, 300, 0, random.Random(1)), make_table("R", 300, 300, 0, random.Random(2)), 0, 0)
   print(work, work2, len(rows) == len(rows2))
   # 600 90000 True
   ```
   Same rows, but 600 against 90,000 units of work: a factor of 150.
2. ```python
   print(nested_loop_join([(None, "a")], [(None, "b")], 0, 0))
   # ([], 1)
   ```
   It returns no rows after one comparison. In SQL `NULL = NULL` is unknown, not true, so a `NULL` key matches nothing.
3. ```python
   ones = [(1, i) for i in range(50)]
   rows3, work3 = hash_join(ones, ones, 0, 0)
   print(len(rows3), work3)
   # 2500 100
   ```
   The result is 2,500 rows. The counter shows only 100 because it counts build and probe rows, not output rows; producing the output is extra work that no algorithm can avoid.
4. ```python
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
5. ```python
   void_keys = [(r[1], "void") for r in ord_rows if r[3] == "void"]
   semi = hash_variant([(c[0], c[1]) for c in cust_rows], void_keys, "semi")
   print(len(semi), db.execute("SELECT COUNT(DISTINCT customer_id) FROM orders WHERE status='void'").fetchone()[0])
   # 175 175
   ```
6. ```python
   empty, w_first = hash_join([], O, 0, 1)
   none_left, w_second = hash_join(empty, I, 2, 1)
   print(w_first, w_second, len(none_left))
   # 20000 60000 0
   ```
   A simple hash join still reads the other input in full. Real engines can often notice an empty build side and skip the probe.

</details>

## 11. Check yourself

1. Name the four join algorithms and the idea behind each.
2. When does an index nested-loop join beat a hash join?
3. Why can a hash join not handle `a.x < b.y`?
4. When is sort-merge a good choice?
5. Why does join order matter even though every order gives the same rows?
6. How does a semi join differ from an inner join?
7. Why does partitioning both inputs let a hash join work with little memory, and what can stop it?
8. What is a cross product and when does it appear?

<details>
<summary>Answers</summary>

1. Nested loop (compare every pair), index nested loop (look up each outer row in an index), hash join (build a table on one side, probe with the other), sort-merge (sort both, walk in step).
2. When the outer side is small, because the cost is one index probe per outer row, while the hash join must read the whole other table to build or probe its hash table.
3. A hash table can only find rows with *equal* keys; an inequality needs ordering or a scan, so engines use nested loop or sort-merge-style approaches for it.
4. When the inputs already arrive sorted on the join key, or the output is wanted in that order.
5. The intermediate results differ in size, and the size of each intermediate result is the input to the next join. A bad order can create a great many rows that are later discarded.
6. A semi join returns each left row at most once and no right columns, however many matches there are.
7. Equal keys share a partition number, so partitions can be joined separately. Heavy skew on one key leaves one partition too large.
8. Every row of one input paired with every row of the other; it appears when no join condition links them.

</details>

[Back to Databases](../README.md)
