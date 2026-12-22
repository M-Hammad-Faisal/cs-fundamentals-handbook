# Query Execution and Optimisation: One-Page Summary

## Key facts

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

## Pitfalls

- **Believing the written order is the run order.** `SELECT` is written first but `FROM` and `WHERE` run before it. This is why a column alias from `SELECT` is not usable in `WHERE` in standard SQL.
- **Expecting `LIMIT` to make any query cheap.** A sort or aggregate below it still consumes all its input (section 4).
- **Forgetting `NULL` semantics in joins**: `NULL = NULL` is not true, so rows with `NULL` keys vanish from an inner join.
- **Missing join condition.** Leaving it out gives a cross product: every row with every row.
- **Stale statistics**: after a big load or delete the optimiser still believes the old row counts and picks a plan for the wrong table size. Run `ANALYZE` (or rely on auto-analyse) after bulk changes.
- **Functions on indexed columns**: `WHERE lower(email) = ...` or `WHERE col + 0 = ...` cannot use a plain index on the column (section 4). Compare the bare column, or create an expression index.

## Self-check

- **List the stages from SQL text to result rows.** Parse, bind (analyse), build the logical plan, optimise, produce the physical plan, execute.
- **What is the difference between a logical plan and a physical plan?** The logical plan says *what* to compute as relational-algebra operators; the physical plan picks a concrete *algorithm* for each (index scan or full scan, hash join or nested loop).
- **In the iterator model, what do `open`, `next` and `close` do, and why does `LIMIT` stop early?** `open` prepares, `next` returns one row or `None`, `close` cleans up. A `Limit` operator simply stops calling `next` on its child once it has enough rows, so the work below it stops too (unless a blocking operator sits in between).
- **Which operators are blocking, and what does that mean?** Sort and hash aggregate (and the build side of a hash join). They must consume all of their input before producing any output.
- **Which relational-algebra operator matches `WHERE`, and which matches the `SELECT` list?** `WHERE` is selection (σ); the `SELECT` list is projection (π).
- **Why may the optimiser move a filter below a join?** Because of algebraic laws: filtering one input first gives the same result as filtering the joined rows, as long as the condition uses only that input's columns (outer joins need more care).
- **Name the four join algorithms and the idea behind each.** Nested loop (compare every pair), index nested loop (look up each outer row in an index), hash join (build a table on one side, probe with the other), sort-merge (sort both, walk in step).
- **When does an index nested-loop join beat a hash join?** When the outer side is small, because the cost is one index probe per outer row, while the hash join must read the whole other table to build or probe its hash table.
- **Why can a hash join not handle `a.x < b.y`?** A hash table can only find rows with *equal* keys; an inequality needs ordering or a scan, so engines use nested loop or sort-merge-style approaches for it.
- **When is sort-merge a good choice?** When the inputs already arrive sorted on the join key, or the output is wanted in that order.
- **Why does join order matter even though every order gives the same rows?** The intermediate results differ in size, and the size of each intermediate result is the input to the next join. A bad order can create a great many rows that are later discarded.
- **How does a semi join differ from an inner join?** A semi join returns each left row at most once and no right columns, however many matches there are.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Query Execution](01-operators-and-the-iterator-model.md) · [Join Algorithms and Join Order](02-join-algorithms-and-join-order.md) · [The Cost-Based Optimiser and Reading Query Plans](03-cost-based-optimiser-and-reading-plans.md)
