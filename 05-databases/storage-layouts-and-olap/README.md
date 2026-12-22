# Storage Layouts and Analytics

How a database arranges the same table on disk decides which questions are cheap: row stores for transactions, column stores and warehouses for analytics.

## Detailed lessons

- [Row stores and column stores](01-row-stores-and-column-stores.md): slotted pages, the buffer pool, and counting the bytes each layout reads
- [Compression and fast scans](02-compression-and-fast-scans.md): run-length, dictionary and delta encoding, late materialisation, vectorised execution and zone maps
- [Warehouses, star schemas and pipelines](03-warehouses-star-schemas-and-pipelines.md): fact and dimension tables, rollups, history, safe loading and real systems

The rest of this page is the concept overview and quick reference.

## 1. The idea

A table is two-dimensional, but disk and memory are one long line of bytes. So the database must choose what sits next to what.

```text
Table            Row layout                    Column layout
id region amt    [1 EU 50][2 US 70][3 EU 20]   [1 2 3] [EU US EU] [50 70 20]
```

A **row layout** is like a stack of completed forms: take one and you have everything about one customer. A **column layout** is like one list per question: all the regions together, all the amounts together.

## 2. Two kinds of work

| | OLTP (transactions) | OLAP (analytics) |
|---|------|------|
| Typical query | fetch or update a few rows by key | aggregate over very many rows |
| Columns touched | nearly all | a few |
| Writes | constant small changes | bulk loads, mostly appends |
| Best layout | row store with indexes | column store |

## 3. Why layout matters

Storage and memory are read in blocks: a **page** from disk, a **cache line** by the CPU. Whatever shares a block with your data comes along whether you want it or not.

```python
rows, fields, field_bytes, page = 1_000_000, 10, 8, 4096
row_layout = rows * fields * field_bytes // page       # sum one column, whole rows stored together
column_layout = rows * field_bytes // page             # the column stored by itself
print(row_layout, column_layout)
# 19531 1953
```

About ten times fewer pages, because only one field in ten is wanted (the sums ignore page headers). Fetching one whole record is the reverse: one place in a row store, ten places in a column store.

## 4. Pages and the buffer pool

```text
| header | slot 0 | slot 1 |   free space   | record 1 | record 0 |
```

A row store usually uses **slotted pages**: a small directory of slots at the front, records packed from the back. A row's address is (page, slot), so records can be moved within the page without breaking indexes. Recently used pages are cached in the **buffer pool**. A large analytical scan can push the frequently used pages out of it, which is one reason to keep heavy reports away from the transaction database.

## 5. Making columns small and fast

A column store does four things to a query such as "average amount in the EU": it reads only `region` and `amount`, compresses each, filters before fetching, and works through them in batches.

```python
from itertools import groupby

column = ["AP"] * 4 + ["EU"] * 3 + ["US"] * 5
print([(value, len(list(run))) for value, run in groupby(column)])          # run-length
# [('AP', 4), ('EU', 3), ('US', 5)]
names = sorted(set(column))
print(names, [names.index(v) for v in column])                              # dictionary
# ['AP', 'EU', 'US'] [0, 0, 0, 0, 1, 1, 1, 2, 2, 2, 2, 2]
times = [1000, 1002, 1003, 1007]
print(times[0], [b - a for a, b in zip(times, times[1:])])                  # delta
# 1000 [2, 1, 4]
```

| Technique | Idea | Works best on |
|-----------|------|---------------|
| Run-length | value and repeat count | sorted columns with few values |
| Dictionary | small code per distinct value | repeated strings |
| Delta / frame of reference | store small differences | timestamps, numbers in a narrow range |
| Late materialisation | filter first, fetch other columns later | selective filters |
| Vectorised execution | process a batch per step | large scans |

## 6. Skipping data

A **zone map** keeps the minimum and maximum of each block. **Partitioning** splits data into separate files by a key. Both only help when the data is physically grouped by the filtered column.

```python
blocks = [(1, 100), (101, 200), (201, 300)]                   # (min, max) of each block
print([i for i, (lo, hi) in enumerate(blocks) if hi >= 150 and lo <= 160])
# [1]
```

## 7. Warehouses

A **data warehouse** collects data from operational systems for analysis. The common shape is a **star schema**:

```text
      dim_date
         |
dim_store - fact_sales - dim_product
```

The **fact table** has one row per event, holding numbers and keys. **Dimension tables** hold the words you group by. Say what one fact row means (its **grain**) first. Rollups, cubes and pivots summarise facts; materialised summaries store the results.

Data arrives by **ETL** (transform, then load) or **ELT** (load, then transform), in **batches** or as a **stream**. Make loads safe to repeat.

A tiny rollup shows the idea of totals at several levels:

```python
sales = [("Books", "EU", 10), ("Books", "US", 5), ("Games", "EU", 7)]
totals = {}
for category, region, amount in sales:
    for key in ((category, region), (category, "all"), ("all", "all")):
        totals[key] = totals.get(key, 0) + amount
for key in sorted(totals):
    print(key, totals[key])
# ('Books', 'EU') 10
# ('Books', 'US') 5
# ('Books', 'all') 15
# ('Games', 'EU') 7
# ('Games', 'all') 7
# ('all', 'all') 22
```

When a dimension value changes, decide whether history should follow it (overwrite the row) or stay as it was (add a new versioned row).

| Situation | Reasonable choice |
|-----------|-------------------|
| Many small updates by key | row store |
| Dashboards over very large, mostly appended data | column store or warehouse |
| One analyst with files and no server | an embedded analytical engine over Parquet |
| Both on fresh data at moderate scale | a read replica or a hybrid (HTAP) engine |

## 8. Where it appears in real systems

PostgreSQL and MySQL are row stores. ClickHouse, DuckDB, BigQuery, Snowflake and Redshift are column-oriented. Parquet and ORC are columnar file formats, and table formats such as Apache Iceberg and Delta Lake add transactions on top of such files. Details vary by product and version, so check the documentation. How a query is planned over any of these is covered in [query execution and optimisation](../query-execution-and-optimization/README.md).

## 9. Common mistakes

- Running big reports on the production transaction database.
- Using `SELECT *` on a column store.
- Choosing a sort or partition key that does not match the usual filters.
- Writing many tiny files, or updating a column store one row at a time.
- Loading data with a job that doubles totals when retried.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| OLTP or OLAP? | OLTP: many small reads and writes of whole rows; OLAP: few huge scans over a few columns. |
| What is a slotted page? | A page with a slot directory at the front and records from the back; rows are addressed by (page, slot). |
| What does the buffer pool do? | Caches recently used pages in memory; large scans can evict the hot ones. |
| Why are column stores fast for analytics? | They read only the needed columns, compress each one well and process batches of values. |
| Which encodings matter? | Run-length, dictionary, delta or frame of reference, plus bit-packing. |
| What is a zone map? | Min and max values per block, letting a scan skip blocks that cannot match. |
| What is a star schema? | One large fact table surrounded by small dimension tables. |
| ETL or ELT? | ETL transforms before loading; ELT loads raw data and transforms inside the warehouse. |

Back to the [part overview](../README.md).
