# Database Internals: One-Page Summary

## Key facts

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

## Pitfalls

- Trusting stale or missing statistics: the optimiser picks a bad plan, and `ANALYZE` (or equivalent) fixes it.
- Believing estimates under correlated columns: the independence assumption can be off by orders of magnitude.
- Putting a function or implicit cast on an indexed column in a filter, which hides the index from the planner.
- Treating one join algorithm as always best: hash, sort-merge and index nested loop each win under different sizes and orderings.
- NULL handling in joins: `NULL = NULL` is not true, so NULL keys never match.
- Running heavy analytics on an OLTP database, or using `SELECT *` on a column store, which reads columns it does not need.
- Tiny files and badly chosen sort keys in analytical storage, which defeat compression and zone-map skipping.

## Self-check

- **List the stages from SQL text to result rows.** Parse, bind (analyse), build the logical plan, optimise, produce the physical plan, execute.
- **What is the difference between a logical plan and a physical plan?** The logical plan says *what* to compute as relational-algebra operators; the physical plan picks a concrete *algorithm* for each (index scan or full scan, hash join or nested loop).
- **In the iterator model, what do `open`, `next` and `close` do, and why does `LIMIT` stop early?** `open` prepares, `next` returns one row or `None`, `close` cleans up. A `Limit` operator simply stops calling `next` on its child once it has enough rows, so the work below it stops too (unless a blocking operator sits in between).
- **Which operators are blocking, and what does that mean?** Sort and hash aggregate (and the build side of a hash join). They must consume all of their input before producing any output.
- **When does an index nested-loop join beat a hash join?** When the outer side is small, because the cost is one index probe per outer row, while the hash join must read the whole other table to build its hash table.
- **Why can a hash join not handle `a.x < b.y`?** A hash table can only find rows with *equal* keys; an inequality needs ordering or a scan, so engines use nested loop or sort-merge-style approaches for it.
- **What is the difference between OLTP and OLAP workloads?** OLTP means many small reads and writes of whole rows by key, with low latency; OLAP means few large scans and aggregations over a few columns of many rows.
- **Why does a row store read so much unneeded data when scanning one column?** Pages hold whole rows, so the bytes of one column are scattered between other fields and every page must be read.
- **What is a slotted page, and why do slot numbers survive compaction?** A page with a directory of `(offset, length)` slots at the front and records packed from the back; compaction moves records but rewrites only the offsets, so `(page, slot)` addresses stay valid.
- **Why does a column layout use fewer cache lines for the same query?** The CPU fetches 64-byte lines; in a column array each line holds only values the query needs, whereas in a row layout most of each line is other columns (106,250 lines against 28,706 in our example).
- **When is run-length encoding good, and when does it backfire?** Good on sorted, low-cardinality columns (long runs); bad on shuffled or alternating data, where nearly every value starts a new run and the encoding is bigger than the raw data.
- **What is dictionary encoding, and how does it let you filter without decoding?** Replacing each distinct value with a small integer code and keeping a lookup table; to filter `region = 'EU'` you look up the code once and compare integer codes.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [How a Database Runs Your Query](01-query-execution-joins-and-the-optimizer.md) · [Storage Layouts, Column Stores and Analytics](02-storage-layouts-columnar-stores-and-olap.md)
