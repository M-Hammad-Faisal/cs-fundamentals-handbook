# Cloud Cost Management: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What drives a charge? | Quantity used times unit price |
| Where do I start? | The largest lines of the bill |
| Why tag resources? | To know who owns each cost |
| What about shared costs? | Split by a published rule; show what is unallocated |
| How do I rightsize? | High percentile of measured use plus headroom, CPU and memory |
| When to commit? | For the steady base, when use exceeds 1 minus the discount |
| When to use spot? | Work that can be interrupted and repeated |
| What do lifecycle rules do? | Move or delete data automatically by age |
| What is a unit cost? | Cost divided by a business measure such as orders |
| How do I avoid surprises? | Budgets, anomaly alerts and size limits |

## Pitfalls

- Optimising a small line because it is easy, while a large one is untouched.
- Free-text tags with no allowed list.
- Hiding unallocated spend by spreading it over everyone.
- Sizing from average CPU and ignoring memory, disk and network.
- Committing before rightsizing, or to the peak rather than the base.
- Running a single stateful database on spot capacity.

## Self-check

- **Name four families of cloud charge and what each grows with.** Compute (size x time), storage (gigabytes x time), data transfer (gigabytes moved), requests (calls).
- **Why should you sort costs before optimising?** To spend effort where the money is.
- **What makes tags useful rather than decorative?** Required keys, allowed values and automatic checks.
- **Why keep an `unallocated` bucket visible?** It shows how much cannot be explained and pushes someone to fix it.
- **What is the difference between showback and chargeback?** Showback reports costs; chargeback moves money between budgets.
- **Why can a rising bill be good news?** If the business grows faster, cost per unit falls.
- **Why size from a high percentile rather than the average?** The average hides busy periods; the percentile plus headroom covers them without paying for rare extremes.
- **What is the trade you make with a commitment?** A lower price in exchange for paying whether or not you use it.
- **What must a job be able to do to run safely on spot?** Be interrupted and resume or repeat without harm.
- **When is a cold storage class a bad choice?** When data is read often or needed immediately.
- **In what order should you apply the levers, and why?** Remove waste, rightsize, then commit, so you do not lock in waste.
- **Why can moving millions of small files to a cold tier cost more than it saves?** Per-object fees and minimum sizes add up.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Bills, Tags And Unit Economics](01-bills-tags-and-unit-economics.md) · [Rightsizing, Purchase Options And Storage Lifecycle](02-rightsizing-commitments-and-storage-lifecycle.md)
