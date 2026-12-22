# Query Execution and Optimisation

How a database turns a line of SQL into work: a tree of small operators, a choice of join algorithms, and an optimiser that estimates costs to pick a plan.

## Detailed lessons

- [Query execution and the iterator model](01-operators-and-the-iterator-model.md): the pipeline from SQL to rows, relational algebra, and operators you build and run
- [Join algorithms and join order](02-join-algorithms-and-join-order.md): nested loop, index, hash and sort-merge joins, counted, plus outer, semi and partitioned joins
- [The cost-based optimiser and reading plans](03-cost-based-optimiser-and-reading-plans.md): statistics, selectivity, a join-order search and `EXPLAIN`

The rest of this page is the concept overview and quick reference.

## 1. The idea

SQL is **declarative**: you say *what* rows you want, never *how* to find them. It is like asking for directions to the station rather than listing every turn. The database must work out the turns itself:

1. **Plan**: turn the SQL into a tree of operations and pick a cheap tree. This is the **optimiser**.
2. **Execute**: run the tree, passing rows from one operation to the next. This is the **executor**.

The same query can be answered by many trees. All give the same rows, but the work they do can differ by many orders of magnitude.

## 2. From SQL text to rows

| Stage | Question it answers |
|-------|---------------------|
| Parse | Is this valid SQL? |
| Bind (analyse) | Do these tables and columns exist, with sensible types? |
| Logical plan | *What* must be computed (filter, join, group, sort)? |
| Optimise | Which rewrite and join order is cheapest? |
| Physical plan | Which *algorithm* does each step use? |
| Execute | Produce the rows |

A plan reads from the bottom up:

```text
            Limit 5
              |
          Sort by total
              |
     Aggregate SUM by customer
              |
          Hash join
          /        \
  Index scan      Full scan
  customers        orders
```

## 3. Operators pull rows

In the common **iterator** (Volcano) model, each operator asks its child for one row at a time. Python generators behave the same way.

```python
def scan(rows):
    for row in rows:
        print("  read", row)
        yield row

def where(rows, test):
    return (row for row in rows if test(row))

result = where(scan([3, 8, 1, 9, 4]), lambda x: x > 5)
print(next(result))
#   read 3
#   read 8
# 8
```

The engine stopped after the second row because nothing asked for more. Some operators cannot work this way:

| Kind | Examples | Behaviour |
|------|----------|-----------|
| Pipelined | scan, filter, projection, limit | emits rows as they arrive |
| Blocking | sort, hash aggregate, hash-join build | must read all its input first |

## 4. Three families of join

```python
orders = [(101, 2), (102, 1), (103, 2)]            # (order_id, customer_id)
names = {1: "Asha", 2: "Ben"}                      # a hash table on the smaller side
print([(oid, names[cid]) for oid, cid in orders if cid in names])
# [(101, 'Ben'), (102, 'Asha'), (103, 'Ben')]
```

| Algorithm | Rough cost for sizes n and m | Best when |
|-----------|------------------------------|-----------|
| Nested loop | n x m | one side is tiny |
| Index nested loop | n index lookups | small outer side, index on the inner side |
| Hash join | n + m | large unsorted inputs, equality condition |
| Sort-merge | sort both, then n + m | inputs already sorted, or sorted output wanted |

Outer joins keep unmatched rows, semi joins (`EXISTS`) ask only whether a match exists, and anti joins (`NOT EXISTS`) keep the rows with none.

## 5. Order matters

Joining is like filtering a guest list: remove people early and every later step is shorter. If one condition leaves 10 customers out of 1,000, start there, so the intermediate result stays small. With `n` tables there are many possible orders, so optimisers search them with dynamic programming, and fall back on heuristics when there are too many.

## 6. How the optimiser guesses

It keeps **statistics**: row counts, distinct values, histograms and most common values. From these it estimates **selectivity**, the fraction of rows a condition keeps.

```python
rows, distinct_cities, distinct_countries = 10_000, 20, 5
print(rows // distinct_cities)                             # city = ?
# 500
print(rows // (distinct_cities * distinct_countries))      # city = ? AND country = ?
# 100
```

The second line assumes the two conditions are **independent**. If every city lies in one country, the true answer for a matching pair is still about 500, so the estimate is five times too low. Estimates are guesses, and errors grow through each further join.

## 7. Reading a plan

```python
import sqlite3

con = sqlite3.connect(":memory:")
con.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, email TEXT)")
con.execute("CREATE INDEX idx_email ON users(email)")
for sql in ("SELECT * FROM users WHERE email = 'a@example.com'",
            "SELECT * FROM users WHERE lower(email) = 'a@example.com'"):
    detail = con.execute("EXPLAIN QUERY PLAN " + sql).fetchone()[3]
    print(detail.split()[0])
# SEARCH
# SCAN
```

`SEARCH` means the index was used to jump to the rows; `SCAN` means everything was read. Wrapping the column in a function hid it from the index. In PostgreSQL, `EXPLAIN ANALYZE` shows estimated and actual row counts side by side; a large gap marks where the plan went wrong. It really runs the statement, so roll back data changes.

## 8. Common mistakes

- Assuming the query runs in the order it is written.
- Expecting `LIMIT` to be cheap when a sort sits underneath it.
- Leaving statistics stale after a large load or delete.
- Applying a function or type conversion to an indexed column.
- Forgetting that `NULL` keys never match in a join.
- Sending one query per item from application code (the N+1 problem) instead of one join.
- Judging a plan on a tiny test table.

## 9. Where it appears in real systems

PostgreSQL, MySQL, SQLite, SQL Server and Oracle all plan and execute queries in this general shape, with differences in detail. Analytical engines pass batches of values rather than single rows (see [storage layouts and analytics](../storage-layouts-and-olap/README.md)). Object-relational mappers generate SQL for you, so reading plans is how you find out what your code really asked for. Engine specifics are in the [PostgreSQL topic](../postgresql/README.md).

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| How does SQL become rows? | Parse, analyse, build a logical plan, optimise into a physical plan, then execute operators that pass rows along. |
| What is the iterator model? | Each operator has `open`, `next` and `close` and pulls one row at a time from its child. |
| Which operators block? | Sort, hash aggregate and the build side of a hash join must read all their input first. |
| Which join algorithms exist? | Nested loop (with or without an index), hash join and sort-merge; each wins in different situations. |
| Why does join order matter? | Intermediate result sizes differ hugely, and each feeds the next step. |
| What does the optimiser use? | Statistics (row counts, distinct values, histograms) to estimate selectivity and cost. |
| Why do bad plans happen? | Stale statistics, correlated columns or skew break the assumptions behind the estimates. |
| How do I see the plan? | `EXPLAIN` (or `EXPLAIN QUERY PLAN` in SQLite); `EXPLAIN ANALYZE` in PostgreSQL adds actual rows. |

Back to the [part overview](../README.md).
