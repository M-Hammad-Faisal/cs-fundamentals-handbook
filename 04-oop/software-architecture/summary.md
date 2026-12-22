# Software Architecture and Delivery: One-Page Summary

## Key facts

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

## Pitfalls

- Letting the domain import the database or web framework, so rules cannot be tested alone.
- An anemic model: rules in services, entities as bags of fields, so invalid states are easy to create.
- An interface for everything, and layers added for a form that saves a name.
- Publishing domain events before the save has succeeded.
- Treating estimates as commitments, or velocity as a performance target (Goodhart's law).
- Forecasting from a single average instead of a range, and ignoring work in progress limits.

## Self-check

- **What makes a decision "architectural"?** It is expensive to change later: it affects many parts or many people. Renaming a variable is not architectural; welding rules to a database schema is.
- **State the dependency rule in one sentence.** Source-code dependencies point inwards: infrastructure and frameworks depend on the domain, never the reverse.
- **What is a port, and what is an adapter?** A port is an interface the domain declares in its own terms for something it needs (such as storing orders). An adapter is a concrete implementation of it for one technology (SQLite, memory, JSON).
- **Why does the use case publish domain events only after saving?** If the save fails or rolls back, nobody should hear about an event that did not happen.
- **What is the difference between a value object and an entity?** A value object is defined by its values, is immutable and has no identity (`Money`). An entity has an identity that persists while its attributes change (an order).
- **Why are aggregates kept small?** Each aggregate is a consistency and locking boundary. Large aggregates make unrelated changes contend and slow every load and save.
- **What is the cone of uncertainty and what does it say about early estimates?** The plausible range of the final effort is very wide at the start and narrows as decisions are made and work is done; so an early estimate must be a wide range, and a single number from that stage is not trustworthy.
- **Why do single-number estimates of individual tasks tend to be too low?** Durations are right-skewed (they cannot drop below zero but can run very long), people estimate the smooth path, and the mean is above the typical case, so a "typical" estimate is met only about half the time.
- **What is the difference between a functional and a non-functional requirement? Give one example each.** A functional requirement says what the system does (a customer can pay by card); a non-functional requirement says how well (checkout responds in under 300 ms for 95 percent of requests).
- **Why write acceptance criteria as Given / When / Then examples, ideally as automated tests?** Concrete examples remove ambiguity, double as tests, and fail loudly when the code or the understanding is wrong; automating them in CI keeps the requirement true over time.
- **State Little's law and explain why limiting WIP shortens cycle time without changing throughput.** Average WIP = throughput x average cycle time (cycle time = WIP / throughput). Once the team's capacity is saturated, extra items only wait in a queue, so throughput stays the same while cycle time grows with WIP; lowering WIP removes the waiting.
- **Why is "40 items divided by 5 items per sprint is 8 sprints" only about a 50 percent forecast, and how does a Monte Carlo forecast improve on it?** The average only describes the middle: about half of the real futures take longer. Monte Carlo replays the real variation in history thousands of times and gives percentiles, so you can state "80 percent confident by sprint N" and choose a confidence level.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Software Architecture](01-clean-architecture-and-domain-driven-design.md) · [Requirements, Agile Delivery, Estimation and Technical Debt](02-requirements-agile-estimation-and-technical-debt.md)
