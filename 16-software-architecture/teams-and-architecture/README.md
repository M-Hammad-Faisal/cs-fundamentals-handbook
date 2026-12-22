# Teams and Architecture

Software structure and team structure push on each other. An architect who ignores who will own, change and run each part is only drawing.

## Detailed lessons

- [Team boundaries, ownership and influence](01-team-boundaries-and-ownership.md): Conway's law, measuring cross-team coupling, team types, ownership and the architect's role

The rest of this page is the concept overview and quick reference.

## 1. Conway's law

Melvin Conway wrote in 1968 that organisations which design systems are constrained to produce designs that copy their communication structures. Think of a house built by teams that never meet: the rooms fit badly at the joins.

Treat it as a strong tendency. It suggests two questions for any design: **which team owns each part**, and **how often must those teams talk to deliver a normal change?**

## 2. Good boundaries

| Sign of a good boundary | Sign of a poor one |
|-------------------------|--------------------|
| Most changes stay inside one team | Every feature needs several teams |
| The interface changes rarely | The interface changes weekly |
| One team owns each piece of data | Several teams write the same tables |
| A team can test and release alone | Releases are coordinated in a big meeting |

Business areas (bounded contexts) are often a better starting line than technical layers.

```python
needs = [("checkout", "web"), ("checkout", "api"), ("checkout", "database")]
layer_teams = {"web": "A", "api": "B", "database": "C"}
print(len({layer_teams[part] for _, part in needs}))     # teams needed for one feature
# 3
```

## 3. Team types

*Team Topologies* (Skelton and Pais) describes **stream-aligned**, **platform**, **enabling** and **complicated-subsystem** teams. Stream-aligned teams are the primary kind; platform and complicated-subsystem teams reduce their load, and enabling teams coach them. Keep what a team owns small enough to understand.

## 4. Ownership

Every service, library, database and scheduled job needs a named team for fixes, upgrades, alerts and decisions. Record it where people look, such as a service catalogue or a code owners file. Removing something nobody needs is also ownership.

### Signs that ownership is unclear

- An alert fires and people ask whose it is.
- A library is several versions behind because upgrading is nobody's job.
- Changes wait for one person who "knows that part".
- A database table is written by two services that disagree about its rules.

The fixes are ordinary: name a team, write down how to run the thing, and move knowledge between people through pairing and review.

### Interaction between teams

| Mode | Use it when | Watch for |
|------|-------------|-----------|
| Collaboration | Two teams must discover something together | It is costly; set an end |
| X-as-a-service | The need is well understood | The service needs documentation and support |
| Facilitating | One team is helping another learn | Do not turn into doing the work for them |

## 5. The architect's role

| Does | Avoids |
|------|--------|
| Identifies costly, hard-to-reverse decisions | Deciding every detail |
| Makes trade-offs visible and records them | Keeping reasons in their head |
| Connects business goals and technical choices | Speaking only in one of those languages |
| Coaches others to design | Becoming the bottleneck |
| Stays close to the code | Drawing from a distance |

## 6. Influence

Listen first, bring evidence, state costs in the other person's terms, write proposals down, make the good path the easy path, and accept decisions that go against you once your concern is recorded. See [decision records](../views-and-decision-records/README.md).

### A first week with an existing system

1. List the deployable parts and the owner of each.
2. Ask each team what slows a normal change.
3. Check the history for files or modules that change together across owners.
4. Draw one context and one container diagram and ask people to correct them.
5. Pick one painful boundary and agree a small, reversible improvement.

Listening first avoids redesigning something whose constraints you have not yet heard.

## 7. In real systems

- Microservices are often adopted so that teams can release independently. With one small team, a well-structured single application is usually simpler.
- Delivery measures help show whether boundaries work; see [flow metrics](../../04-oop/agile-delivery-and-flow/02-flow-metrics-littles-law-and-dora.md).
- Team changes are changes to people's work. Explain the reason and review the result.

### A worked example (illustrative)

One team owns an online shop and releases twice a week. It grows to three teams, and releases start to queue because everyone edits the same order code.

1. History shows that delivery changes and payment changes rarely touch the same files.
2. The teams take ordering, delivery and payments as their areas.
3. Inside the existing application, each area gets its own module and data tables, with a narrow interface.
4. Only an area that still needs separate releases or scaling is then moved into its own service.

The team boundary and the module boundary were agreed together. No new network call was needed to get most of the benefit.

### Questions to ask of any design

| Question | A worrying answer |
|----------|-------------------|
| Who owns this part? | "We all do" |
| Who must be told before it changes? | "Not sure" |
| Can the team release it alone? | "Only with two other teams" |
| Who is alerted when it fails? | "Whoever notices" |

## 8. Common mistakes

- Designing services first and staffing them afterwards.
- Shared components with no owner.
- Reorganising so often that no one learns a part well.
- An architecture group that hands down diagrams and takes no feedback.

## 9. Where to go next

- [Domain-driven design](../../04-oop/domain-driven-design/README.md): finding business boundaries
- [Clean architecture](../../04-oop/clean-architecture/README.md): keeping dependencies pointing the right way
- [Estimation and technical debt](../../04-oop/estimation-and-technical-debt/README.md): arguing for the work a boundary needs

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [How Do Committees Invent?, Melvin Conway](https://www.melconway.com/Home/Committees_Paper.html): Conway's observation, 1968
- [Conway's Law, Martin Fowler](https://martinfowler.com/bliki/ConwaysLaw.html): the inverse Conway manoeuvre and its limits
- [Team Topologies: key concepts](https://teamtopologies.com/key-concepts): team types, interaction modes and cognitive load
- [TeamTopologies, Martin Fowler](https://martinfowler.com/bliki/TeamTopologies.html): stream-aligned teams as the primary kind
- [The Architect Elevator, Gregor Hohpe](https://martinfowler.com/articles/architect-elevator.html): the architect elevator

Back to the [part overview](../README.md).
