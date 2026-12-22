# Warehouses: Star Schemas, Rollups and Getting Data In

**Prerequisites:** [Row stores and column stores](01-row-stores-and-column-stores.md), [NoSQL and choosing a database](../nosql/README.md) and SQL joins with `GROUP BY` from [the relational model](../relational-sql/README.md). This lesson uses NumPy.

## 1. In plain words

A shop's tills record each sale as it happens. Head office does not query the tills; it collects the records into one large, tidy store built for questions such as "sales per category per quarter". That store is a **data warehouse**. This lesson covers how its tables are shaped, how summaries are computed, and how data gets into it.

```python
import sqlite3, random
from itertools import combinations
import numpy as np
```

## 2. Star schema and a small warehouse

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

## 3. Rollups, cubes and pivots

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

## 4. Keeping history: slowly changing dimensions

A dimension row can change: a store moves from one region to another. Overwriting it (called **type 1**) silently moves all past sales to the new region. Keeping the old row and adding a new one with a validity range (**type 2**) preserves history. Each version gets its own **surrogate key**, and each sale points to the version that was current when it happened.

```python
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
print(h.execute(by_region).fetchall())
# [('US', 300)]
h.execute("ROLLBACK TO try_type1")

h.execute("UPDATE dim_store SET valid_to = '2025-06-01' WHERE store_key = 1")    # type 2: close the old row
h.execute("INSERT INTO dim_store VALUES (2, 'S1', 'US', '2025-06-01', '9999-12-31')")

def load_sale(day, store_code, amount):
    key = h.execute("SELECT store_key FROM dim_store WHERE store_code = ? AND ? >= valid_from AND ? < valid_to",
                    (store_code, day, day)).fetchone()[0]
    h.execute("INSERT INTO fact_sales VALUES (?,?,?)", (day, key, amount))

load_sale("2025-07-20", "S1", 500)
print(h.execute(by_region).fetchall())
# [('EU', 300), ('US', 500)]
```

With type 1 the February and March sales jump to the US. With type 2 they stay in the EU and only the July sale counts for the US.

## 5. Getting data in: ETL, ELT, batch and streaming

Analytical data usually comes from the OLTP systems, not typed in. Two patterns:

- **ETL** (extract, transform, load): clean and reshape data *before* loading it into the warehouse. Good when the warehouse is small or expensive, or when sensitive fields must be removed first.
- **ELT**: load raw data first, then transform *inside* the warehouse with SQL. Cheap storage and fast column engines made this popular: raw data is kept, and transformations can be re-run.

Separately, **batch** processing loads big chunks on a schedule (nightly, hourly); **streaming** processes events continuously (through an append-only log) so dashboards stay minutes or seconds fresh. Batch is simpler and cheaper; streaming is needed only when freshness really matters. Many systems mix them: stream into a landing area, merge in micro-batches.

## 6. Loading safely: run it twice, get the same result

Load jobs fail and get re-run, and sources resend records. A load is **idempotent** if running it again changes nothing. Give each event a unique id and insert with "replace on conflict", and remember the newest change time (a **watermark**) so the next run asks only for newer rows.

```python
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
print(sent, mark, totals())
# 3 12 (3, 430)
load(0)                                                            # the same batch again, after a "crash"
print(totals())
# (3, 430)
source.append((2, 300, 13))                                        # sale 2 was corrected at the source
sent, mark = load(mark)
print(sent, mark, totals())
# 1 13 (3, 480)
```

A plain `INSERT` without the key would have doubled the totals on the second run. A watermark on change time can miss rows that commit late with an older timestamp, so real pipelines often re-read a small overlap, which idempotence makes harmless.

## 7. Materialised summaries

Dashboards ask the same question again and again. A **materialised view** (or summary table) stores the answer, trading freshness and storage for speed. It must be refreshed when facts change.

```python
wh.execute("""CREATE TABLE summary AS
SELECT category, quarter, SUM(amount) AS total FROM sales_flat GROUP BY category, quarter""")
print(wh.execute("SELECT COUNT(*) FROM summary").fetchone()[0], wh.execute("SELECT SUM(total) FROM summary").fetchone()[0])
# 12 15598137
wh.execute("INSERT INTO fact_sales VALUES (1, 3, 1, 1, 1000)")
print(wh.execute("SELECT SUM(amount) FROM sales_flat").fetchone()[0] - wh.execute("SELECT SUM(total) FROM summary").fetchone()[0])
# 1000
```

Twelve summary rows stand in for three thousand facts, and after one new sale the summary is stale by exactly that amount.

## 8. Where it shows up in real systems

(Described from general knowledge; details vary by version and product, so check each system's documentation.)

- **Parquet and ORC** are open columnar *file* formats. A Parquet file is split into row groups, each holding column chunks with dictionary/RLE/bit-packed encodings, a general compressor, and per-chunk min/max statistics that engines use like zone maps. Spark, DuckDB, ClickHouse and cloud warehouses can all read Parquet.
- **ClickHouse** is a column-store database built around data kept sorted by a chosen key, with a sparse index that skips ranges of rows.
- **DuckDB** is an embedded, in-process analytical database (think "SQLite for analytics") with vectorised execution; it can query Parquet files directly.
- **BigQuery, Snowflake and Redshift** are cloud warehouses. BigQuery and Snowflake separate storage from compute, so you can scale each independently; Snowflake prunes data using metadata about micro-partitions; Redshift uses columnar storage with sort and distribution keys and zone maps.
- **The lakehouse** idea puts open table formats (such as Apache Iceberg, Delta Lake and Apache Hudi) on top of Parquet files in cheap object storage, adding transactions, schema evolution and snapshots, so one copy of data serves both BI and data science.
- **HTAP** (hybrid transactional/analytical processing) tries to serve both workloads from one system, usually by keeping a row store for transactions and a column copy for analytics (several distributed SQL and in-memory databases do this). It works, but the two layouts pull in opposite directions (see [row and column stores](01-row-stores-and-column-stores.md)), so the column side is typically a replica kept in sync, and a heavy analytical query can still compete with transactions for resources. One engine rarely does both *best*; many teams keep an OLTP database plus a separate warehouse instead.

| Situation | Choose |
|-----------|--------|
| Orders, accounts, inventory: many small updates by key | Row store (PostgreSQL, MySQL) |
| Dashboards over billions of events, mostly appended | Column store or warehouse |
| Single analyst, files on disk, no server | DuckDB over Parquet |
| Analytics on fresh data without a second system, moderate scale | HTAP engine or a read replica with a column index |
| Huge raw data for BI and ML together | Lakehouse (Parquet plus a table format) |
| Key-value lookups at huge scale | NoSQL store (see the NoSQL lesson) |

## 9. Common mistakes

- **Unclear grain.** Decide what one fact row means (one order, or one line of an order) before adding columns; mixing grains makes sums wrong.
- **Adding up things that do not add.** Amounts can be summed; percentages, averages and account balances over time cannot simply be added.
- **Overwriting dimension history** when reports must show how things were at the time.
- **Loads that are not idempotent**, so a retry doubles the totals.
- Running heavy analytics on the production OLTP database instead of a replica or warehouse.

## 10. Two real-world examples

**Example 1: The quarter that changed.** A sales report for last year gave different regional totals this month than last month, although no old sale had changed. Stores had been reassigned and the store table overwritten. Keeping versioned dimension rows made past reports stable.

**Example 2: The nightly job that ran twice.** A scheduler retried a load after a timeout, and the next morning revenue had doubled. Loading by a unique sale id turned the retry into a harmless update.

## 11. Practice

1. In the warehouse of section 2, list total amount per store region, highest first.
2. How many grouping sets do `rollup_sets` and `cube_sets` produce for four columns?
3. Compute each category's share of the grand total as a percentage with one decimal place.
4. In the type 2 example, find the region that was current for store `S1` on 2025-04-01 and on 2025-06-01.
5. Refresh the stale `summary` table from section 7 and check that the difference is zero.
6. Load the batch `[(3, 80, 12), (4, 40, 14)]` into the section 6 target twice. What are the final count and total?

<details>
<summary>Solutions</summary>

1. ```python
   print(wh.execute("""SELECT region, SUM(amount) AS total FROM fact_sales JOIN dim_store USING (store_id)
                       GROUP BY region ORDER BY total DESC""").fetchall())
   # [('EU', 5421165), ('AP', 5167417), ('US', 5010555)]
   ```
2. ```python
   four = ["a", "b", "c", "d"]
   print(len(rollup_sets(four)), len(cube_sets(four)))
   # 5 16
   ```
   A rollup grows by one per column; a cube doubles.
3. ```python
   grand = rollup_py[(None, None)]
   print([(c, round(100 * rollup_py[(c, None)] / grand, 1)) for c in categories])
   # [('Books', 35.1), ('Games', 32.7), ('Garden', 32.1)]
   ```
4. ```python
   for day in ("2025-04-01", "2025-06-01"):
       print(day, h.execute("SELECT region FROM dim_store WHERE store_code = 'S1' AND ? >= valid_from AND ? < valid_to",
                            (day, day)).fetchone()[0])
   # 2025-04-01 EU
   # 2025-06-01 US
   ```
   The ranges include the start and exclude the end, so exactly one version matches any day.
5. ```python
   wh.execute("DELETE FROM summary")
   wh.execute("INSERT INTO summary SELECT category, quarter, SUM(amount) FROM sales_flat GROUP BY category, quarter")
   print(wh.execute("SELECT (SELECT SUM(amount) FROM sales_flat) - (SELECT SUM(total) FROM summary)").fetchone()[0])
   # 0
   ```
6. ```python
   source[:] = [(3, 80, 12), (4, 40, 14)]
   load(0); load(0)
   print(totals())
   # (4, 520)
   ```

</details>

## 12. Check yourself

1. What is a fact table, and what is a dimension table?
2. What is the difference between a rollup and a cube?
3. What does overwriting a dimension row do to past reports?
4. What is the difference between ETL and ELT?
5. When is streaming worth its extra complexity?
6. What makes a load idempotent, and why does it matter?
7. What do you give up by using a materialised summary?
8. Why is HTAP hard, and why do many teams keep a separate warehouse?

<details>
<summary>Answers</summary>

1. A fact table has one row per event, with measures and foreign keys; a dimension table holds the descriptive columns you group and filter by.
2. A rollup gives subtotals along one hierarchy of columns; a cube gives every combination.
3. It re-labels history, so old totals move to the new value.
4. ETL transforms before loading; ELT loads raw data and transforms inside the warehouse.
5. When results must be only seconds or minutes old and someone acts on that freshness.
6. Running it again gives the same result, usually by keying on a unique id. Jobs do get retried.
7. Freshness (until refreshed) and extra storage and upkeep.
8. Row layout suits transactions and column layout suits scans, so one engine tends to keep two copies or compromise; analytics can also compete with transactions for resources.

</details>

[Back to Databases](../README.md)
