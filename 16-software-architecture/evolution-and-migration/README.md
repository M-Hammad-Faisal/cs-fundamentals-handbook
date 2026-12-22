# Evolution and Migration

How to change a system that people are using: keep old and new working together, replace parts gradually, and check automatically that the design is not drifting.

## Detailed lessons

- [Compatibility, API versioning and the strangler pattern](01-compatibility-and-strangler-migration.md): tolerant readers, retiring versions, upcasting events, routing and parallel runs
- [Fitness functions, legacy migration and build or buy](02-fitness-functions-legacy-and-build-vs-buy.md): architecture checks in the build, characterisation tests, reconciliation and total cost

The rest of this page is the concept overview and quick reference.

## 1. The idea

Renovating a shop that stays open: one aisle at a time, signs for customers, and no wall removed until you know what it holds up. In software, the "shop stays open" part means old clients, old messages and old data exist alongside new code.

Good evolution has three habits:

1. Make every step **small and compatible**.
2. Keep a way **back** until you are sure.
3. **Remove** the old thing, or you carry both for ever.

## 2. Compatibility

| Kind | Meaning |
|------|---------|
| Backward | new code reads old data |
| Forward | old code reads new data |

```python
message = {"id": 1, "total": 500, "note": "new field"}
print(message["id"], message["total"], message.get("currency", "GBP"))
# 1 500 GBP
```

Adding optional things is usually safe. Removing, renaming, retyping or **changing the meaning** is not. Details are in [API design](../../07-networking/apis-realtime/02-api-design-in-depth.md).

## 3. Versioning

Version only when you cannot stay compatible. Keep one set of business rules and translate at the edges. Before removing a version, check real traffic over a period long enough to include rare jobs.

| Step in retiring a version | Why |
|----------------------------|-----|
| Announce a date and a replacement | callers can plan |
| Record who calls it | you know whom to contact |
| Watch the count fall | evidence, not hope |
| Remove code, tests and documents | nothing left half alive |

## 4. Expand and contract

```text
expand -> write both -> backfill -> switch reads -> stop writing old -> contract
```

Also called parallel change. It works for columns, fields, events and services. The worked example is in [safe database changes](../../14-cloud-devops/deployment-strategies/02-feature-flags-database-changes-and-rollback.md).

## 5. Strangler pattern

Put a router in front of the old system and move one capability at a time.

```mermaid
flowchart LR
  Client --> Router
  Router --> New
  Router --> Old
```

```python
moved = {"/search", "/catalogue"}
for path in ("/search", "/checkout"):
    print(path, "new" if path in moved else "old")
# /search new
# /checkout old
```

| Approach | Value arrives | Way back |
|----------|---------------|----------|
| Big-bang rewrite | at the end | hard |
| Strangler | slice by slice | change the route |

## 6. Fitness functions

Automatic checks for decisions you care about: allowed imports, no cycles, a latency budget, no breaking schema changes. In an old codebase, record existing violations and block new ones.

```python
allowed = {("web", "domain"), ("db", "domain")}
used = {("web", "domain"), ("domain", "db")}
print(sorted(used - allowed))   # [('domain', 'db')]
```

## 7. Legacy migration

1. Find out what it really does (**characterisation tests**, logs, users).
2. Choose a boundary and move it without changing behaviour.
3. Copy data in resumable batches, capture later changes, **reconcile**.
4. Cut over with a written plan and a way back.
5. Switch the old part off.

## 8. Build or buy

| Lean towards building | Lean towards buying or adopting |
|-----------------------|---------------------------------|
| it sets you apart | it is a common need |
| nothing fits | a mature solution exists |
| you can maintain it for years | mistakes are costly (security, payments) |

Count several years of running and maintaining, and know how to leave. A written [decision record](../views-and-decision-records/README.md) keeps the assumptions visible.

## 9. Common mistakes

- Breaking changes hidden in an unchanged field name.
- No owner or end date for the old system.
- Rewriting without knowing current behaviour.
- Migrating data without comparing the two sides.
- Rules that nobody and nothing enforces.
- Ignoring maintenance when pricing a home-grown tool.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Schema evolution and compatibility (Confluent)](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html): backward and forward compatibility
- [Tolerant Reader, Martin Fowler](https://martinfowler.com/bliki/TolerantReader.html): reading only what you need
- [Parallel Change, Danilo Sato](https://martinfowler.com/bliki/ParallelChange.html): expand, migrate, contract
- [Strangler Fig Application, Martin Fowler](https://martinfowler.com/bliki/StranglerFigApplication.html): the pattern's name and the risk of rebuilding at once
- [Anti-Corruption Layer (Microsoft)](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer): translating between old and new models
- [Scientist (GitHub)](https://github.com/github/scientist): running old and new code side by side, and the side-effect warning
- [Architectural fitness function (Thoughtworks Radar)](https://www.thoughtworks.com/radar/techniques/architectural-fitness-function): the term and its source book
- [Building Evolutionary Architectures (Thoughtworks)](https://www.thoughtworks.com/insights/books/building-evolutionary-architectures): the book's authors
- [Key points of Working Effectively with Legacy Code](https://understandlegacycode.com/blog/key-points-of-working-effectively-with-legacy-code/): Feathers on legacy code and characterisation tests
- [Migration strategies (AWS)](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html): rehosting
- [graphlib (Python docs)](https://docs.python.org/3/library/graphlib.html): cycle detection with `CycleError`

Back to the [part overview](../README.md).
