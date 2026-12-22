# Views and Decision Records

Architecture that lives only in one person's head cannot be checked, taught or changed safely. Views show the shape of a system to the people who need it, and decision records keep the reasons.

## Detailed lessons

- [Views, diagrams and decision records in practice](01-views-diagrams-and-adrs.md): stakeholders, C4 levels, diagrams as data, ADRs and design review

The rest of this page is the concept overview and quick reference.

## 1. Why one picture is not enough

A city has a road map and an underground map. Merge them and both become unreadable. Choose each picture by **who is reading** and **what they want to know**.

| Reader | Concern | Helpful view |
|--------|---------|--------------|
| Product owner | Who uses it, what it depends on | System context |
| Developer | How the parts talk, where code goes | Container, component |
| Operator | What runs where | Deployment |
| Security reviewer | Where data travels | Data flow |
| Anyone debugging | What happens in what order | Sequence |

## 2. The C4 levels

**Context, container, component, code**: four zoom levels from Simon Brown's C4 model. A C4 container is a running or deployable part (an application, a database), not specifically a Docker container. Most teams get the most value from the first two.

```mermaid
flowchart TD
    A[1 Context: system and its neighbours] --> B[2 Containers: apps and data stores]
    B --> C[3 Components: inside one container]
    C --> D[4 Code: inside one component]
```

## 3. What a good diagram has

- A title saying what it shows and at which level.
- Boxes that say what each thing is.
- Arrows with a direction and a label.
- One level of zoom, and a key if shapes or colours mean something.

## 4. Decision records

An **ADR** is a short, numbered file kept with the code.

| Section | Answers |
|---------|---------|
| Title | What was decided, in a few words |
| Status | Proposed, accepted, superseded |
| Context | What forced a choice: constraints, scenarios |
| Decision | What we will do |
| Consequences | What becomes easier, harder and now needs watching |

Write one when a choice is costly to reverse, affects several teams, or will make a future reader ask "why on earth?". Skip it for choices anyone can change in an afternoon.

## 5. Superseding, not rewriting

```python
log = [(3, "Send email during checkout", 7), (7, "Publish order events to a queue", None)]
print([title for _, title, replaced_by in log if replaced_by is None])
# ['Publish order events to a queue']
```

The old record stays, so readers can see what was tried and why it changed.

## 6. Design review

Its purpose is to find problems while changing the plan costs a conversation, not a rewrite. Circulate a short written design, collect written comments, meet only for open disagreements, name the decider, and record the result. Ask about failure, data, security, operation and how to undo it.

### A short record, complete

```text
# ADR 12: Store uploaded files in object storage

Status: accepted
Date: 2026-05-11

## Context
Two application instances must see the same files. Local disks are not shared.

## Decision
Store files in object storage and keep only their keys in the database.

## Options considered
A shared network disk (simple code, one more server to run).

## Consequences
Instances stay stateless. Deleting a record must also delete its file.
```

### From question to artefact

| Someone asks | Give them |
|--------------|-----------|
| "What does this system talk to?" | Context diagram |
| "Where would I add this feature?" | Container and component diagrams |
| "What happens when payment times out?" | Sequence diagram |
| "Why is it built like this?" | Decision records |
| "What could go wrong if we change it?" | Design document and review comments |

## 7. In real systems

- Documents rot. Fewer, higher-level diagrams that are updated beat a complete set that is wrong.
- Reviews work when authors are early and reviewers are kind and specific: attack the design, not the person.
- Rules drawn on diagrams can be enforced in tests; see [keeping architecture honest](../../04-oop/clean-architecture/02-keeping-architecture-honest.md).
- Domain boundaries are a view too; see [domain-driven design](../../04-oop/domain-driven-design/README.md).

### Health check for your documents

- Can a new person find the context diagram in a minute?
- Does each diagram match what is deployed today?
- Can you tell which decisions are still in force?

## 8. Common mistakes

- Drawing everything on one page.
- Unlabelled arrows.
- Records that state the decision but not the forces behind it.
- Review after the code is already written.
- No named decision maker, so discussions never close.

## 9. Where to go next

- [Quality attributes and trade-offs](../quality-attributes-and-trade-offs/README.md): the forces your records describe
- [Threat modelling](../../10-security/threat-modeling/README.md): a data flow view used for security

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is a view? | A representation of the system that answers certain concerns |
| Who decides which views? | The stakeholders and their questions |
| C4 levels? | Context, container, component, code |
| Container in C4? | A running or deployable application or data store |
| What is an ADR? | A short record of one significant decision and its reasons |
| ADR sections? | Title, status, context, decision, consequences |
| How is an ADR changed? | A new one supersedes it |
| When to review a design? | Before building, with effort matched to risk |
| Why diagrams as text? | Versioned, reviewable and checkable |

## Sources

- [IEEE 1471 (Wikipedia)](https://en.wikipedia.org/wiki/IEEE_1471): stakeholders, concerns and views, and succession by ISO/IEC/IEEE 42010
- [C4 model: diagrams](https://c4model.com/diagrams): the four levels and which most teams need
- [C4 model: container](https://c4model.com/abstractions/container): what a container is and is not
- [Documenting Architecture Decisions, Michael Nygard](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions): the ADR format and superseding records
- [arc42 overview](https://arc42.org/overview): the arc42 template
- [4+1 architectural view model (Wikipedia)](https://en.wikipedia.org/wiki/4%2B1_architectural_view_model): the views and their names
- [Architectural Blueprints: The 4+1 View Model, Philippe Kruchten](https://arxiv.org/abs/2006.04975): authorship of 4+1

Back to the [part overview](../README.md).
