# Data Architecture: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Who may write a fact? | its one owning component |
| What is derived data? | a rebuildable copy of the system of record |
| How should a load behave when repeated? | the same result, for example upsert by key |
| What does polling miss? | deletes and in-between values |
| What is change data capture? | publishing every insert, update and delete in order |
| What is wrong with dual writes? | not atomic, so stores drift |
| How do you choose consistency? | per operation, by the cost of reading old data |
| What does a retention rule need? | a period, an owner and every copy listed |
| Which tenancy model isolates most? | a database per tenant |

## Pitfalls

- Two services writing the same table.
- Treating a search index or cache as the only copy of something.
- Loads that append, so a retry doubles the totals.
- Caching permissions or balances without saying how old they may be.
- Invalidation with no TTL behind it.
- One consistency setting for every operation.

## Self-check

- **What is a system of record?** The one place whose value is authoritative for a fact.
- **Why is a shared database hard to undo?** Other teams come to rely on its private tables, so the owner cannot change them without breaking unknown readers.
- **What makes a load idempotent?** Repeating it leaves the same result, for example upsert by key.
- **What does polling for new versions miss?** Deletes, and intermediate values between polls.
- **Why prefer an outbox to capturing business tables directly?** You choose the published shape, so your internal schema stays free to change.
- **What is wrong with writing to two stores from application code?** The two writes are not atomic, so a failure between them leaves the stores different.
- **What is the difference between TTL and invalidation?** TTL expires the copy by age; invalidation removes it because the source changed.
- **Why keep a TTL even with invalidation?** An invalidation message can be lost, and the TTL bounds the damage.
- **What does read your writes promise?** A writer sees their own change on later reads.
- **Where should a "never below zero" rule live?** Inside one owning component and one transaction.
- **Why is deletion harder than insertion?** Copies exist in many places, including ones you cannot easily rewrite.
- **What is crypto-shredding?** Destroying the key so encrypted data can no longer be read.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Data Ownership, Pipelines and Change Data Capture](01-ownership-pipelines-and-change-data-capture.md) · [Caching, Consistency, Retention and Multi-Tenancy](02-caching-consistency-retention-and-tenancy.md)
