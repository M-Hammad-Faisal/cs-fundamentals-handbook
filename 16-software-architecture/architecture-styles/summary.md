# Architecture Styles: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is a style? | The kinds of parts and the allowed ways they talk |
| Coupling against cohesion? | Dependence between parts; belonging within a part |
| Layered? | Split by technical role, calls go downwards |
| Modular monolith? | Capability modules with public interfaces, one deployment |
| Microservices test? | Can each be changed and released on its own? |
| Pipeline? | One-way stages that transform data |
| Serverless? | Functions run and billed on demand |
| Sync chain risk? | Latency adds, availability multiplies |
| Async cost? | Delay, duplicates, status tracking, monitoring |
| Default for one team? | Modular monolith |

## Pitfalls

- Choosing microservices for a small team because large companies use them.
- Sharing one database between services, so no schema can change alone.
- Splitting by technical layer into services, so every feature needs every service.
- Long synchronous chains with no timeouts.
- Calling a program modular while any file may import any other.
- Using a queue to hide a consumer that is permanently too slow.

## Self-check

- **What is the difference between coupling and cohesion?** Coupling is dependence between parts; cohesion is how well the contents of one part belong together.
- **How does a modular monolith differ from a layered one?** It divides first by business capability with public interfaces; layering divides by technical role.
- **What is a distributed monolith?** Services that cannot be changed or released independently, with network costs on top.
- **Why do availabilities multiply in a synchronous chain?** The request succeeds only if every hop succeeds.
- **What does a queue buy, and what does it cost?** It absorbs bursts and outages; it adds delay, duplicate handling and something more to monitor.
- **When does a pipeline fit well?** When data moves one way through distinct transformations.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Dividing and Connecting a System](01-dividing-and-connecting-a-system.md)
