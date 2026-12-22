# Parallel Algorithms: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is work? | The total number of operations |
| What is span? | The longest chain of dependent operations |
| What bounds the time on `p` processors? | At least `max(W/p, S)`, at most `W/p + S` with greedy scheduling |
| What does map need? | Independent elements with no shared side effects |
| What does reduce need? | An associative operator |
| What is a scan? | All running totals, inclusive or exclusive |
| Why parallelise the merge in merge sort? | A sequential merge keeps the span around `n` |
| What is a sorting network? | A fixed, data-independent sequence of compare-exchanges |
| Amdahl or Gustafson? | Fixed job size, or job that grows with the machine |
| Data or task parallelism? | Same operation on many data, or different jobs at once |

## Pitfalls

- Reducing with a non-associative operator, such as subtraction or a plain average of averages.
- Expecting parallel floating point results to match sequential ones bit for bit.
- Judging an algorithm by span alone and ignoring that it does much more work.
- Parallelising the recursive calls of merge sort and expecting an `n`-fold gain while the merge stays sequential.
- Spawning a new task for every tiny subproblem.
- Testing a sorting network on a few random inputs instead of all 0 and 1 inputs.

## Self-check

- **What do work and span count?** Work counts all operations; span counts the longest chain of dependent ones.
- **What does it mean for a parallel algorithm to be work-efficient?** Its total work grows at the same rate as the best sequential algorithm's.
- **Why must a reduce operator be associative?** The tree groups values differently from a left-to-right loop.
- **Why is commutativity not needed for the tree reduce shown here?** The tree only regroups; it never swaps the left and right operands.
- **What is the difference between an inclusive and an exclusive scan?** Inclusive includes the current element in its total; exclusive stops just before it.
- **Why does Blelloch's scan do less work than the doubling method?** It reuses partial sums stored in a tree instead of adding at almost every position in every round.
- **How do work and span combine for two calls that run in parallel?** Work adds; span takes the maximum.
- **Why does a sequential merge limit the parallelism of merge sort?** The top merge alone is a chain of about `n` comparisons, so the span cannot be smaller than that.
- **What role does binary search play in the parallel merge?** It finds where the middle element of one list falls in the other, splitting the merge into two independent parts.
- **What is a compare-exchange?** Compare two positions and swap them if they are out of order.
- **What makes a sorting network suited to hardware?** Its comparisons are fixed in advance and do not depend on the data.
- **State the zero-one principle.** A comparison network that sorts every 0 and 1 input sorts every input.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Work, Span, Map, Reduce And Scan](01-work-span-map-reduce-scan.md) · [Parallel Merge Sort, Sorting Networks And The Limits Of Speed-up](02-parallel-sorting-and-speedup-limits.md)
