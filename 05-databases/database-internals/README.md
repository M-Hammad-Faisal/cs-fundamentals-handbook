# Database Internals

What happens inside a database: how a query becomes a plan of operators, the join algorithms and cost-based optimiser that choose it, and how row stores, column stores and compression serve transactions and analytics.

## Detailed lessons

- [How a Database Runs Your Query: Operators, Join Algorithms and the Optimiser](01-query-execution-joins-and-the-optimizer.md)
- [Storage Layouts, Column Stores and Analytics (OLTP versus OLAP)](02-storage-layouts-columnar-stores-and-olap.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| How does SQL become rows? | Parse, analyse, build a logical plan, optimise into a physical plan, then execute operators that pass rows along (the iterator model). |
| Which join algorithms exist? | Nested loop (with or without an index), hash join (build and probe) and sort-merge join; each wins in different situations. |
| What does the optimiser use? | Statistics (row counts, distinct values, histograms) to estimate selectivity and cost, then picks join order, access paths and algorithms. |
| Why do bad plans happen? | Stale statistics, correlated columns or skew break the uniformity and independence assumptions behind the estimates. |
| OLTP or OLAP? | OLTP: many small reads and writes of whole rows; OLAP: few huge scans over a few columns. |
| Why are column stores fast for analytics? | They read only the needed columns and compress each one well (run-length, dictionary, delta), and process batches of values. |
| What is a zone map? | Min and max values per block, letting a scan skip blocks that cannot match. |
| What is a star schema? | One large fact table surrounded by small dimension tables, the usual warehouse design. |

Back to the [part overview](../README.md).
