# Views and Decision Records: One-Page Summary

## Key facts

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

## Pitfalls

- One diagram that mixes people, servers, classes and data flow.
- Boxes and lines with no labels or direction.
- Writing the ADR months later from memory.
- Listing only benefits under consequences.
- Editing an old record so that the past looks wiser.
- Treating review as approval theatre, with no time to change anything.

## Self-check

- **What is the difference between a view and a concern?** A concern is a question someone has; a view is a representation that answers it.
- **What are the four C4 levels?** System context, container, component, code.
- **What does "container" mean in C4?** A separately running or deployable thing such as an application or a data store.
- **Name the usual parts of an ADR.** Title, status, context, decision, consequences.
- **Why not edit an accepted ADR?** The history of why you thought so is lost; supersede it instead.
- **Why keep diagrams as text?** They can be versioned, reviewed, diffed and checked.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Views, diagrams and decision records in practice](01-views-diagrams-and-adrs.md)
