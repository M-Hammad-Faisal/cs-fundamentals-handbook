# Architecture Styles

A style says what the parts of a system are and how they may talk. Choose one for the problem and the team you have.

## Detailed lessons

- [Dividing and connecting a system](01-dividing-and-connecting-a-system.md): coupling checks, the main styles, sync against async, and how to choose

The rest of this page is the concept overview and quick reference.

## 1. The idea

Houses, terraces and tower blocks all give people somewhere to live, but they differ in what is shared and what can be changed alone. Software styles differ in the same way. No style is best; each buys something and charges for it.

## 2. Coupling and cohesion

**Coupling** is how much one part must change, wait or fail because of another. **Cohesion** is how strongly the contents of a part belong together. Aim for high cohesion and low coupling.

| Kind of coupling | Example | Sign of trouble |
|------------------|---------|-----------------|
| Code | One module imports another's internals | Small changes ripple |
| Data | Two parts read the same tables | Nobody dares change the schema |
| Time | Caller waits for the callee | One outage becomes many |
| Deployment | Parts must be released together | Release meetings |

## 3. The styles

| Style | Divides by | Good at | Price |
|-------|-----------|---------|-------|
| **Layered** | Technical role | Familiar, simple to start | Features cross every layer |
| **Modular monolith** | Business capability, one deployment | Clear ownership, cheap calls | Scales and releases as one unit |
| **Microservices** | Capability, separate deployments | Team autonomy, separate scaling | Network failure, operations |
| **Pipeline** | Processing stage | Data transformation | Poor fit for interactive work |
| **Serverless** | Functions run on demand | Spiky load, little to operate | Cold starts, limits, provider reliance |

Real systems mix them.

## 4. Keeping a boundary real

A boundary that nothing enforces soon disappears. A few lines can check it.

```python
imports = [("orders", "billing.api"), ("reports", "billing.tables")]

for source, target in imports:
    owner = target.split(".")[0]
    allowed = source == owner or target.endswith(".api")
    print(source, "->", target, "ok" if allowed else "BROKEN")
# orders -> billing.api ok
# reports -> billing.tables BROKEN
```

## 5. Synchronous or asynchronous

A synchronous call waits for an answer. An asynchronous one hands over a message and continues. Waiting is simpler to reason about, but availabilities multiply along the chain.

```python
for hops in (1, 5, 10):
    print(hops, f"{0.999 ** hops:.3%}")
# 1 99.900%
# 5 99.501%
# 10 99.004%
```

This assumes failures are independent. A queue lets work wait out an outage, but the caller learns only that the work was accepted, and duplicates must be handled.

| Use synchronous when | Use asynchronous when |
|----------------------|-----------------------|
| The user needs the answer to continue | The work can finish later |
| The operation is quick | The work is slow or bursty |
| Failure should be reported at once | The receiver may be down for a while |

## 6. How to choose

1. Write down the qualities that matter most, with numbers where possible.
2. Count the teams that must release independently.
3. Note which changes must be atomic.
4. Check what the team can operate and debug.
5. Pick the simplest option that meets these, and record what would make you revisit it.

For a new product and one team, a modular monolith is a sensible default. Extract a service when there is a concrete reason: a different scaling need, a separate team, or isolation from failures or sensitive data.

## 7. Signs a choice is not working

| Symptom | Likely cause | First move |
|---------|--------------|------------|
| Most changes touch many parts | Boundaries follow layers, not capabilities | Regroup by capability |
| Services are released in lockstep | Shared data or incompatible interfaces | Separate the data, version the interface |
| One slow dependency stalls everything | Synchronous chain without timeouts | Add timeouts; move non-urgent work to a queue |
| Nobody can find where a flow fails | No tracing or correlation IDs | Add them before adding more services |

## 8. Where it appears

A worked choice (illustrative): a team of five builds an online shop. Payments hold sensitive data and reports are slow. They start with one deployment split into catalogue, orders, payments and reporting modules, and send report generation through a queue. They would revisit this if a second team took over payments, or if reporting began to slow checkout. The reason and the trigger are written down, so the next person can tell whether the decision still holds.

```text
   browser
      |
  [ shop: catalogue | orders | payments ] ---> database
      |
    queue ---> [ report worker ]
```

Other places the styles show up:

- A web application can be layered inside each module.
- Compilers and data jobs are pipelines.
- Image resizing and scheduled jobs are typical examples of work that suits serverless.
- Organisations with several teams can run services owned by separate teams.

## Common mistakes

- Picking a style by popularity.
- Services that share a database (a distributed monolith).
- Synchronous chains with no timeouts.
- A "modular" codebase with no enforced boundaries.
- Splitting before the domain is understood, then paying to move boundaries across the network.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Software package metrics (Wikipedia)](https://en.wikipedia.org/wiki/Software_package_metrics): Robert Martin's instability measure
- [Hexagonal Architecture, Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/): storage implementing an interface the application declares
- [Microservices, Lewis and Fowler](https://martinfowler.com/articles/microservices.html): independent deployment, owned data, failure and costs
- [MonolithFirst, Martin Fowler](https://martinfowler.com/bliki/MonolithFirst.html): starting with a monolith
- [The distributed monolith (TechTarget)](https://www.techtarget.com/searchapparchitecture/tip/The-distributed-monolith-What-it-is-and-how-to-escape-it): the term and the shared-database warning sign
- [How Do Committees Invent?, Melvin Conway](https://www.melconway.com/Home/Committees_Paper.html): Conway's law, 1968
- [Lambda execution environment (AWS)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html): cold starts and statelessness
- [Lambda function timeout (AWS)](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html): execution time limits
- [Lambda pricing (AWS)](https://aws.amazon.com/lambda/pricing/): billing per request and duration

Back to the [part overview](../README.md).
