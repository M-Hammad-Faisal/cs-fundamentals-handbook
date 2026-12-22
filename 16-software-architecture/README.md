# Part 16: Software Architecture

The decisions that are expensive to change: what qualities a system must have, how it is divided, where data lives, how parts talk, and how all of it evolves while people keep using it.

**Prerequisites:** Part 4 (object-oriented design), Part 5 (databases), Part 11 (distributed systems) and Part 14 (cloud and DevOps).

## Topics in this part

Read the topics in this order. Each has an overview, detailed lessons, exercises with solutions and a one-page summary (the full map is in the [index](../INDEX.md)).

<!-- topics:start -->
| Topic | Lessons | Exercises | Summary |
|-------|---------|-----------|---------|
| Quality Attributes and Trade-offs | [overview](quality-attributes-and-trade-offs/README.md)<br>[Quality scenarios and availability arithmetic](quality-attributes-and-trade-offs/01-scenarios-and-availability.md)<br>[Trade-off analysis and the limits of scoring](quality-attributes-and-trade-offs/02-trade-off-scoring.md) | [ex](quality-attributes-and-trade-offs/exercises.md) | [sum](quality-attributes-and-trade-offs/summary.md) |
| Views and Decision Records | [overview](views-and-decision-records/README.md)<br>[Views, diagrams and decision records in practice](views-and-decision-records/01-views-diagrams-and-adrs.md) | [ex](views-and-decision-records/exercises.md) | [sum](views-and-decision-records/summary.md) |
| Architecture Styles | [overview](architecture-styles/README.md)<br>[Dividing and Connecting a System](architecture-styles/01-dividing-and-connecting-a-system.md) | [ex](architecture-styles/exercises.md) | [sum](architecture-styles/summary.md) |
| Event-Driven Architecture | [overview](event-driven-architecture/README.md)<br>[Events, Brokers and Reliable Delivery](event-driven-architecture/01-events-brokers-and-reliable-delivery.md)<br>[Event Sourcing, CQRS and Sagas](event-driven-architecture/02-event-sourcing-cqrs-and-sagas.md) | [ex](event-driven-architecture/exercises.md) | [sum](event-driven-architecture/summary.md) |
| Data Architecture | [overview](data-architecture/README.md)<br>[Data Ownership, Pipelines and Change Data Capture](data-architecture/01-ownership-pipelines-and-change-data-capture.md)<br>[Caching, Consistency, Retention and Multi-Tenancy](data-architecture/02-caching-consistency-retention-and-tenancy.md) | [ex](data-architecture/exercises.md) | [sum](data-architecture/summary.md) |
| Evolution and Migration | [overview](evolution-and-migration/README.md)<br>[Compatibility, API Versioning and the Strangler Pattern](evolution-and-migration/01-compatibility-and-strangler-migration.md)<br>[Fitness Functions, Legacy Migration and Build or Buy](evolution-and-migration/02-fitness-functions-legacy-and-build-vs-buy.md) | [ex](evolution-and-migration/exercises.md) | [sum](evolution-and-migration/summary.md) |
| Teams and Architecture | [overview](teams-and-architecture/README.md)<br>[Team boundaries, ownership and influence](teams-and-architecture/01-team-boundaries-and-ownership.md) | [ex](teams-and-architecture/exercises.md) | [sum](teams-and-architecture/summary.md) |
<!-- topics:end -->

## How the lessons connect

Quality attributes say what matters and force the trade-offs. Views and decision records make those trade-offs visible. Architecture styles and event-driven design divide the system and connect the parts. Data architecture decides who owns which facts. Evolution and migration change a live system safely, and the last topic covers how teams shape the design.

## Related lessons

- [Clean architecture](../04-oop/clean-architecture/README.md)
- [Domain-driven design](../04-oop/domain-driven-design/README.md)
- [System design basics](../09-interview-playbook/system-design-basics/README.md)

Back to the [handbook home](../README.md) · [index](../INDEX.md).
