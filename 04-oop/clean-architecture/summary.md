# Clean Architecture: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is the dependency rule? | Source-code dependencies point inwards; the domain imports no infrastructure. |
| What is a port? | An interface owned by the inside, written in the domain's words. |
| What is an adapter? | A concrete implementation (or caller) of a port for one technology. |
| Driving versus driven port? | Driving: outside calls in (use case). Driven: inside calls out (repository, mailer). |
| What does the use case layer do? | Orchestrates: load, ask the domain to act, save, publish. It holds no rules and no SQL. |
| What is the composition root? | The single place near the entry point that builds concrete objects and wires them together. |
| What is dependency injection? | Passing collaborators in as arguments instead of constructing them inside. |
| What is a unit of work? | One use case wrapped in one transaction: commit on success, roll back on failure. |
| Layered versus hexagonal? | Layered business code depends on the data layer; hexagonal inverts it so the data layer plugs into a port. |
| When is it overkill? | Scripts, prototypes and simple CRUD with few rules. |

## Pitfalls

- Letting the domain import the database or web framework, so rules cannot be tested alone.
- An interface for everything, and layers added for a form that saves a name.
- Returning ORM objects from the repository, which leaks the database back into the application.
- Putting rules in use cases while entities stay bags of fields (anemic model).
- Architecture rules kept in a wiki instead of an automated fitness function.

## Self-check

- **What makes a decision "architectural"?** It is expensive to change later: it affects many parts or many people. Renaming a variable is not architectural; welding rules to a database schema is.
- **State the dependency rule in one sentence.** Source-code dependencies point inwards: infrastructure and frameworks depend on the domain, never the reverse.
- **What is a port, and what is an adapter?** A port is an interface the domain declares in its own terms for something it needs (such as storing orders). An adapter is a concrete implementation of it for one technology (SQLite, memory, JSON).
- **Why does the use case publish domain events only after saving?** If the save fails or rolls back, nobody should hear about an event that did not happen.
- **Which layer should declare the repository port, and why?** The domain or application layer, the side that needs it. Then the adapter imports the port and the arrow points inwards. If the adapters owned the interface, the domain would have to import them.
- **Why should the repository return domain objects rather than database rows?** Row objects tie every caller to the database library and its quirks. Domain objects keep that knowledge inside the adapter, so swapping storage changes one class.
- **What is a fitness function, in one sentence?** An automated check that fails the build when an architecture rule is broken.
- **Why is an allow-list of imports stricter than a deny-list?** A deny-list only blocks what you thought of in advance. An allow-list flags any import not explicitly permitted, including a new library nobody anticipated.
- **Why are import cycles a problem, and how do you usually remove one?** A module in a cycle cannot be understood, tested or moved alone, and a change can ripple around the loop. Move the shared concept into a module both sides import, or invert one arrow with a port.
- **What four parts does the ADR template here have, and why record consequences?** Status, context, decision, consequences. Consequences record the trade-off accepted, so a later reader can tell whether the reasons still hold.
- **What is a characterisation test, and when do you write it?** A test that pins down what the code does now (not what it should do) so a refactoring can be proven to preserve behaviour. Write it before changing the code.
- **What does a modular monolith give up compared with microservices, and what does it keep?** It gives up independent deployment and independent scaling per module. It keeps simple deployment, in-process calls and ordinary database transactions, and with enforced boundaries it can be split later.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Ports and Adapters in Practice](01-ports-and-adapters-in-practice.md) · [Keeping Architecture Honest](02-keeping-architecture-honest.md)
