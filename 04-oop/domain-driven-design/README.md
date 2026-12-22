# Domain-Driven Design

Domain-driven design (DDD) is a way of building software for a complicated business by modelling that business in code, using its own words, and putting its rules inside the model where they cannot be bypassed. It has two halves: strategic design (how to carve a big system into parts) and tactical design (the building blocks inside one part).

## Detailed lessons

- [Modelling the domain](01-modelling-the-domain.md): ubiquitous language, value objects, entities, aggregates and aggregate roots that protect invariants, and repositories as collections
- [Events and bounded contexts](02-events-and-bounded-contexts.md): domain events published after commit, an outbox sketch, eventual consistency, bounded contexts, context maps and the anti-corruption layer

The rest of this page is the concept overview and quick reference.

## 1. The idea

Most expensive software mistakes are not typos. They are **misunderstandings** between the people who know the business and the people who write the code. DDD attacks that gap directly.

Think of a hospital. Nurses talk about "admitting", "discharging" and "wards". If the code speaks the same language (`patient.admit(ward)`), a nurse can read it and spot a wrong rule ("you cannot discharge someone who was never admitted"). If the code says `process(type=3)`, every conversation needs a translator, and translators make mistakes.

DDD is worth it when the **rules are the hard part**: pricing, insurance, scheduling, logistics, finance. It is a poor fit when the hard part is plumbing, or when the application just stores and shows forms.

## 2. Strategic versus tactical design

| | Strategic design | Tactical design |
|---|------------------|-----------------|
| Question | How do we divide the whole business into parts, and how do the parts relate? | How do we model the inside of one part? |
| Scale | Teams, products, systems | Classes and modules |
| Main tools | Ubiquitous language, bounded contexts, context maps, subdomains | Value objects, entities, aggregates, repositories, domain events, domain services |
| Who is involved | Domain experts, architects, team leads | Developers, with experts for rules |
| Do first? | Yes: wrong boundaries are costly | After you know which part deserves a rich model |

A common failure is doing tactical DDD everywhere (aggregates for a settings screen) while skipping strategic DDD (nobody agreed what "customer" means).

**Subdomains** help you spend effort wisely:

| Kind | Meaning | Example | Treatment |
|------|---------|---------|-----------|
| Core | What makes the business different and wins customers | A pricing engine, a matching algorithm | Best people, richest model, build in house |
| Supporting | Needed, but not a differentiator | Customer onboarding rules | Simpler model, build or adapt |
| Generic | Solved problem everyone has | Authentication, email sending, payments | Buy or use a library |

## 3. The tactical building blocks

| Block | One-line meaning | Example |
|-------|-----------------|---------|
| Value object | Defined by its values; immutable; validates itself | `Money`, `DateRange`, `Email` |
| Entity | Defined by an identity that persists as attributes change | `Customer`, `Order` |
| Aggregate and root | A cluster that is one consistency unit, entered only through its root | `Order` owning its lines |
| Repository | A collection-like door to storage for aggregates | `orders.get(id)`, `orders.placed_for(customer_id)` |
| Domain event | A past-tense fact the business cares about | `OrderPlaced` |
| Domain service | A domain operation that belongs to no single entity | `transfer(from, to, amount)` |
| Factory | Builds a valid aggregate when construction is not trivial | `Order.start(customer_id)` |

The two lessons explain these in code. This page adds the pieces they only touch: domain services versus application services, and rules that cross aggregates.

## 4. Ubiquitous language and bounded contexts

The **ubiquitous language** is the vocabulary shared by experts and developers, used in conversation and in the code. A **bounded context** is the boundary inside which one model and one vocabulary stay consistent.

Why both? Because language drifts across a large business. Sales says "customer" and means someone with a credit limit; Shipping says "customer" and means someone to deliver to. The honest answer is two models, each with its own precise meaning, and a translator where they meet (an anti-corruption layer). Trying to unify them produces a class nobody dares to change.

## 5. Domain services versus application services

Two kinds of "service" are easy to confuse. The difference is simple:

| | Domain service | Application service (use case) |
|---|----------------|-------------------------------|
| Contains | Business rules that do not fit one entity | Orchestration: load, call the domain, save, publish |
| Knows about | Only domain objects and domain words | Repositories, transactions, events, the outside world |
| Has state | No | Holds references to ports, no business state |
| Example | "Moving money between two accounts keeps the total constant" | "Handle the transfer request: load both accounts, call the rule, save both, announce it" |
| Test with | Plain unit tests | Fakes for the ports |

```python
class DomainError(Exception):
    pass

class Account:
    def __init__(self, name, cents):
        self.name, self.cents = name, cents
    def withdraw(self, amount):
        if amount > self.cents:
            raise DomainError(f"{self.name} has only {self.cents}")
        self.cents -= amount
    def deposit(self, amount):
        self.cents += amount

def transfer(source, target, amount):
    """Domain service: a rule involving two accounts that belongs to neither."""
    if amount <= 0:
        raise DomainError("amount must be positive")
    source.withdraw(amount)
    target.deposit(amount)

class TransferMoney:
    """Application service: orchestrates, holds no business rule."""
    def __init__(self, accounts, publish):
        self.accounts, self.publish = accounts, publish
    def execute(self, source_name, target_name, amount):
        source, target = self.accounts[source_name], self.accounts[target_name]
        transfer(source, target, amount)
        self.publish(("TransferMade", source_name, target_name, amount))

accounts = {"a": Account("a", 1000), "b": Account("b", 0)}
seen = []
use_case = TransferMoney(accounts, seen.append)
use_case.execute("a", "b", 300)
print({k: v.cents for k, v in accounts.items()}, seen)
# {'a': 700, 'b': 300} [('TransferMade', 'a', 'b', 300)]
try:
    use_case.execute("a", "b", 5000)
except DomainError as e:
    print("rejected:", e, {k: v.cents for k, v in accounts.items()})
# rejected: a has only 700 {'a': 700, 'b': 300}
```

The rule (positive amount, enough money) lives in the domain; the use case only wires things together and announces the result. A smell: a domain service that loads from the database or sends email has become an application service in disguise. The opposite smell: putting *all* logic in services leaves entities anaemic.

## 6. Invariants that span aggregates

An **invariant** inside one aggregate is enforced immediately, because one transaction covers the whole aggregate. Two kinds of rule are harder:

| Kind of rule | Example | How to enforce it |
|--------------|---------|-------------------|
| Within one aggregate | "An order has at most ten lines" | The root checks it on every change; immediate |
| Across aggregates, must never fail | "Usernames are unique" | Let storage enforce it (unique index) and translate the failure |
| Across aggregates, may settle later | "Confirmed orders have stock reserved" | Events, then a compensating action if it fails: **eventual consistency** |
| Across the whole system, a report | "Total revenue today" | A read model rebuilt from events or queries; not an invariant at all |

The uniqueness case is instructive. A set of all usernames is not part of any single user aggregate, so the domain asks a port and the database has the last word:

```python
class UsernameTaken(Exception):
    pass

class Directory:
    """Port implementation; a real database would use a unique index as the final guard."""
    def __init__(self):
        self.names = set()
    def is_taken(self, name):
        return name in self.names
    def reserve(self, name):
        if name in self.names:                # the 'unique index'
            raise UsernameTaken(name)
        self.names.add(name)

def register(directory, name):
    if directory.is_taken(name):              # friendly early answer
        raise UsernameTaken(name)
    directory.reserve(name)                   # the real guard, safe under races

d = Directory()
register(d, "ada")
for name in ("ada", "bob"):
    try:
        register(d, name)
        print(name, "registered")
    except UsernameTaken:
        print(name, "is taken")
# ada is taken
# bob registered
```

The early `is_taken` check gives a polite error; the reservation that cannot be skipped is what stays correct if two people register the same name at the same moment. For the "may settle later" kind, the second lesson builds a full order-and-stock example with events and a rejection that cancels the order.

## 7. Event storming in a short table

**Event storming** is a workshop where experts and developers put sticky notes on a long wall to discover how the business works. It is a quick way to find the language, the aggregates and the contexts together. The usual order of colours (varies by group, so treat this as one common convention):

| Step | Sticky note | Example for an online shop | What it reveals |
|------|-------------|---------------------------|-----------------|
| 1 | Domain event (past tense) | `OrderPlaced`, `PaymentReceived`, `ParcelShipped` | The story, in the experts' words |
| 2 | Command (what triggers an event) | Place order, Pay, Ship | Actions the system must support |
| 3 | Actor | Customer, warehouse clerk | Who does it |
| 4 | Aggregate | `Order`, `Payment`, `Parcel` | What owns which rules |
| 5 | Policy ("whenever X, then Y") | Whenever `PaymentReceived`, ship the parcel | Reactions, often event handlers |
| 6 | Boundaries | Sales, Payments, Shipping | Candidate bounded contexts |
| 7 | Hot spots | "Who decides refunds?" | Disagreements to resolve |

When experts disagree about a word on the wall, you have found a context boundary.

## 8. When DDD is overkill

| Situation | Better approach |
|-----------|-----------------|
| CRUD: store and show forms | A framework's models; no aggregates |
| Reports and dashboards | Query the database directly |
| A tiny team with one small system | One model, modules, no separate contexts |
| Generic problems (login, email) | Use an existing library or service |
| Rules are simple and stable | Plain functions and data classes |

Use DDD where the **rules are complex, change often, and matter**. Even then, start strategic: agree the language and the boundaries before you build a rich model.

## 9. Common mistakes

- **Anemic domain model.** Entities are bags of fields; services hold all the rules; anyone can create invalid state.
- **Aggregates that are too big.** Every change contends for the same record. Keep them small and refer to other aggregates by id.
- **A repository per table.** Repositories exist per aggregate root.
- **One model for the whole company.** The giant shared `Customer`.
- **Domain model that imports the database or web framework.** The domain should stay free of infrastructure (see [clean architecture](../clean-architecture/README.md)).
- **Tactical patterns without a language.** Class names like `Manager` and `Processor` mean the experts are not in the conversation.
- **Expecting instant consistency across aggregates.** Plan for the in-between state.
- **Treating events as commands.** An event states a fact; listeners decide what to do.

## 10. Where it appears in real systems

- **Banking and insurance** model accounts, policies and claims with strict invariants and long lifecycles.
- **E-commerce** separates catalogue, ordering, payment and shipping into contexts that talk through events.
- **Logistics and scheduling** put hard rules (no double-booking, capacity limits) into aggregates.
- **Microservices** are often drawn along bounded-context lines; the context map predicts which integrations need translators.
- **Event-driven systems** use domain events with an outbox so state changes and notifications never disagree.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is DDD for? | Modelling a complex business in code, in its own words, with rules inside the model. |
| Strategic versus tactical? | Strategic: contexts, language and how parts relate. Tactical: building blocks inside one part. |
| Value object versus entity? | Value object: defined by values, immutable. Entity: defined by identity over time. |
| What is an aggregate root? | The single entry point to a cluster that is one consistency unit; it guards the invariants. |
| How big should an aggregate be? | As small as the invariants allow; refer to others by id. |
| What is a bounded context? | A boundary within which one model and one meaning of each word hold. |
| What does an anti-corruption layer do? | Translates between contexts (or a legacy system) so foreign concepts do not leak in. |
| Domain service versus application service? | Domain: a rule that fits no entity. Application: orchestrates load, call, save, publish. |
| How do rules across aggregates work? | Events and compensating actions give eventual consistency; uniqueness is guarded by storage. |
| When is DDD overkill? | CRUD, reports, tiny systems and generic problems. |

Back to the [part overview](../README.md).
