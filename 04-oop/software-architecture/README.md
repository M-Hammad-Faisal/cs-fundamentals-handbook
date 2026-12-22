# Software Architecture and Delivery

How to structure software so the business rules stay independent of frameworks and databases, and how teams plan, estimate and deliver it.

## Detailed lessons

- [Software Architecture: Layers, Ports and Adapters, and Domain-Driven Design](01-clean-architecture-and-domain-driven-design.md)
- [Requirements, Agile Delivery, Estimation and Technical Debt](02-requirements-agile-estimation-and-technical-debt.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is architecture? | The decisions that are expensive to change later. |
| What is the dependency rule? | Dependencies point inwards: infrastructure depends on the domain, never the reverse. |
| Port vs adapter? | A port is an interface in the domain's words; an adapter implements it for one technology. |
| What is an aggregate? | A cluster of objects changed as one consistency unit through a single root. |
| What is an anti-corruption layer? | A translator that stops one bounded context's concepts leaking into another. |
| What does Little's law say? | Cycle time = work in progress / throughput. |
| Why forecast with Monte Carlo? | A range of outcomes from past throughput is more honest than one average. |
| What is technical debt? | A shortcut that speeds delivery now and charges interest on later work. |

Back to the [part overview](../README.md).
