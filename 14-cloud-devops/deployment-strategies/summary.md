# Deployment Strategies: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Which strategy has downtime? | recreate |
| Which needs about double capacity? | blue-green |
| Which limits users exposed to a bad version? | canary (and percentage flags) |
| What must rolling and canary releases tolerate? | two versions running together on the same data |
| What should a canary be compared with? | a baseline running over the same period |
| What does a feature flag separate? | deploying code from releasing it |
| How do you rename a column safely? | expand, write both, backfill, switch reads, contract |
| When can you not simply roll back? | the data changed in a way old code cannot handle |
| What is blast radius? | how many users or requests a mistake can reach |

## Pitfalls

- Comparing the canary with yesterday instead of with a baseline running now.
- Judging on a handful of requests.
- Splitting per request, so one user sees both versions in one session.
- Renaming or dropping a column in the same release as the code that stops using it.
- Adding a `NOT NULL` column with no default while old code still inserts rows.
- Backfilling before every writer writes both.

## Self-check

- **What is the difference between deploying and releasing?** Deploying puts code on machines; releasing sends users to it.
- **Which strategy has downtime by design?** Recreate.
- **What do surge and unavailability each cost?** Surge costs extra machines for a while; unavailability costs serving capacity.
- **What does blue-green need that rolling does not?** A second full-sized environment and a switch that moves all traffic at once.
- **Why hash a user identifier instead of choosing randomly per request?** So one user stays on one version, and raising the percentage only adds users.
- **Why compare the canary with a baseline measured at the same time?** So that traffic spikes or a failing dependency affect both and cancel out.
- **What does a feature flag separate?** Deploying code from releasing a behaviour.
- **Why should a release flag be removed?** It adds code paths and combinations to test, and stale flags get flipped by mistake.
- **Why is a column rename dangerous during a rolling release?** Old and new copies share the database, and one of them will ask for a column that is not there.
- **Name the steps of expand and contract.** Expand, write both, backfill, switch reads, stop writing the old, contract.
- **Why backfill in batches?** To keep locks short and allow stopping and restarting.
- **When must the backfill run, relative to dual writing?** After every running writer writes both.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Rollout Strategies and Canary Analysis](01-rollout-strategies-and-canary-analysis.md) · [Feature Flags, Safe Database Changes and Rollback](02-feature-flags-database-changes-and-rollback.md)
