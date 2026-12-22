# Teams and Architecture: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is Conway's law? | Systems tend to mirror the communication structure of their makers |
| Inverse Conway manoeuvre? | Arrange teams to encourage the wanted architecture |
| Possible pairs among n people? | n(n-1)/2 |
| What makes a good boundary? | Most changes stay within one team |
| Four team types? | Stream-aligned, platform, enabling, complicated-subsystem |
| What is cognitive load here? | How much a team must understand to look after its parts |
| Who should own a service? | One named team |
| What does an architect do? | Handles costly decisions and helps others decide the rest |
| How to influence without authority? | Listen, show evidence, write it down, make the good path easy |

## Pitfalls

- Splitting teams by technical layer and then wondering why each feature needs three of them.
- Creating more services than there are people to run them.
- An architect who decides alone and is absent when it is built.
- Treating Conway's law as destiny, or ignoring it completely.
- Leaving ownership of old systems implicit.
- Using commit counts to judge individual people.

## Self-check

- **State Conway's law.** Organisations tend to produce designs that mirror their communication structures.
- **What is the inverse Conway manoeuvre?** Shaping teams to encourage the architecture you want.
- **What does a cross-team dependency cost?** Coordination: waiting, meetings and negotiated interfaces.
- **What can commit history show that a dependency graph cannot?** Which parts really change together.
- **Name the four team types in *Team Topologies*.** Stream-aligned, platform, enabling, complicated-subsystem.
- **What is cognitive load in this context?** How much a team has to know to look after what it owns.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Team boundaries, ownership and influence](01-team-boundaries-and-ownership.md)
