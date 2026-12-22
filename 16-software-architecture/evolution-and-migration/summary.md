# Evolution and Migration: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is backward compatibility? | new code can read old data |
| What is forward compatibility? | old code can read new data |
| When do you create a new API version? | when a compatible change is impossible |
| How do you rename something safely? | expand, write both, backfill, switch, contract |
| What is the strangler pattern? | route capability by capability from old to new |
| What is a fitness function? | an automatic check of an architectural quality |
| What comes before changing legacy code? | tests that record its current behaviour |
| How do you trust a data migration? | reconcile both sides |
| What should you build yourself? | what makes you different |

## Pitfalls

- Renaming or redefining a field in place.
- Defaults that are false for old data.
- Removing a version without knowing who calls it.
- Architecture rules that exist only in a slide.
- A check so noisy that people disable it.
- Rewriting everything at once with no comparison against the old behaviour.

## Self-check

- **What is the difference between backward and forward compatibility?** Backward: new code reads old data. Forward: old code reads new data.
- **What does a tolerant reader do?** Uses what it needs, ignores unknown fields, defaults missing optional ones.
- **Why is changing units a breaking change?** Old readers accept the value and compute the wrong result without any error.
- **What evidence lets you remove a version?** Logs over a long enough window showing no callers, plus confirmation from known owners.
- **What is upcasting?** Converting old message versions to the newest before business code sees them.
- **Name the steps of expand and contract.** Expand, write both, backfill, switch reads, stop writing old, contract.
- **What is a fitness function?** An automatic check that an architectural quality still holds.
- **Why use a baseline in an old codebase?** So new violations are blocked without fixing all the old ones first.
- **Why are dependency cycles a problem?** The parts can no longer be understood, tested or deployed separately.
- **What does a characterisation test record?** What the system does now, right or wrong.
- **Why not fix bugs during a move?** You could not tell an intended change from a migration error.
- **How do you know a data migration is complete and correct?** Reconcile counts, keys and contents, including changes made during the copy.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Compatibility, API Versioning and the Strangler Pattern](01-compatibility-and-strangler-migration.md) · [Fitness Functions, Legacy Migration and Build or Buy](02-fitness-functions-legacy-and-build-vs-buy.md)
