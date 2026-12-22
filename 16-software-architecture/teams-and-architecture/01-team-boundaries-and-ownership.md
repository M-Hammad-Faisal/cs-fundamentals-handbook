# Team boundaries, ownership and influence

**Prerequisites:** [domain-driven design](../../04-oop/domain-driven-design/README.md) helps but is not required.

## 1. In plain words

As an illustration, give one compiler to four groups and do not be surprised to get four passes. In 1968 Melvin Conway observed that organisations tend to design systems that copy their own communication structure ("How Do Committees Invent?"). This is **Conway's law**. It is an observation about tendency, not a law of physics, but it is worth planning for: if two parts of a system are owned by people who rarely talk, the interface between them will reflect that.

## 2. Why communication is the limit

With `n` people there are `n(n-1)/2` possible pairs. Splitting into small teams with narrow interfaces cuts the number of conversations that must happen.

```python
def pairs(n):
    return n * (n - 1) // 2

print(pairs(5), pairs(10), pairs(40))
# 10 45 780

def split_pairs(teams, size):
    return teams * pairs(size) + pairs(teams)     # inside each team, plus one link per team pair

print(split_pairs(8, 5))
# 108
```

The split only helps if teams really can work through narrow interfaces. If every change needs five teams, the conversations come back.

## 3. Measure how teams and modules line up

Draw which module depends on which, assign each module a team, and count the dependencies that cross a team boundary.

```python
depends = {
    "catalogue": ["search"],
    "search":    ["catalogue"],
    "basket":    ["pricing", "catalogue"],
    "pricing":   ["basket"],
    "payments":  ["basket", "invoices"],
    "invoices":  ["payments"],
}

def crossing(depends, owner):
    return [(a, b) for a, targets in depends.items() for b in targets if owner[a] != owner[b]]

by_layer = {"catalogue": "web", "basket": "web", "payments": "logic",
            "pricing": "logic", "search": "data", "invoices": "data"}
by_domain = {"catalogue": "discovery", "search": "discovery", "basket": "ordering",
             "pricing": "ordering", "payments": "billing", "invoices": "billing"}

print(len(crossing(depends, by_layer)))
# 7
print(crossing(depends, by_domain))
# [('basket', 'catalogue'), ('payments', 'basket')]
```

The same code and the same number of teams give very different coordination costs. Teams arranged around business areas keep related changes together here; teams arranged by technical layer do not.

## 4. Search for a better split

For small systems you can try every assignment of six modules to three teams of two.

```python
from itertools import permutations

modules = sorted(depends)

def best_split():
    results = set()
    for order in permutations(modules):
        groups = tuple(sorted(tuple(sorted(order[i:i + 2])) for i in (0, 2, 4)))
        owner = {m: i for i, group in enumerate(groups) for m in group}
        results.add((len(crossing(depends, owner)), groups))
    return min(results), len(results)

(cost, groups), tried = best_split()
print(tried, cost)
# 15 2
print(groups)
# (('basket', 'pricing'), ('catalogue', 'search'), ('invoices', 'payments'))
```

Real decisions also weigh skills, time zones and people, and a count of arrows says nothing about how often each one causes work.

## 5. Look at what actually changes together

Dependencies show what could be coupled. Version history shows what **is**. If two modules often change in the same commit and have different owners, you have found a costly boundary.

```python
from collections import Counter
from itertools import combinations

commits = [
    {"basket", "pricing"}, {"basket", "pricing"}, {"basket", "pricing", "payments"},
    {"search"}, {"search", "catalogue"}, {"payments", "invoices"}, {"invoices"},
    {"basket"}, {"catalogue"}, {"pricing", "basket"},
]

together = Counter(pair for c in commits for pair in combinations(sorted(c), 2))

def costly(together, owner, at_least=2):
    return sorted((n, pair) for pair, n in together.items()
                  if n >= at_least and owner[pair[0]] != owner[pair[1]])

print(together[("basket", "pricing")])
# 4
print(costly(together, by_layer))
# [(4, ('basket', 'pricing'))]
print(costly(together, by_domain))
# []
```

History also includes renames and mass reformatting, so filter those before trusting the numbers.

## 6. Team shapes

The book *Team Topologies* (Matthew Skelton and Manuel Pais) names four:

| Team type | Purpose |
|-----------|---------|
| Stream-aligned | Delivers value for one area of the business, end to end |
| Platform | Offers self-service tools so other teams need less specialist knowledge |
| Enabling | Helps other teams learn a skill, then steps back |
| Complicated-subsystem | Looks after a part that needs deep specialist knowledge |

It also names three ways of interacting: **collaboration**, **X-as-a-service** and **facilitating**. A recurring theme is **cognitive load**: a team that owns more than it can understand will look after some of it badly.

The **inverse Conway manoeuvre** means arranging teams to encourage the architecture you want. It takes time and affects people's jobs, so it is not a diagram exercise.

## 7. Ownership

Every running thing needs a team that fixes it, upgrades it and can say no. "Everyone owns it" usually means nobody does.

```python
services = ["catalogue", "search", "basket", "pricing", "payments", "invoices", "legacy-export"]
owners = {m: by_domain[m] for m in modules}

def orphans(services, owners):
    return [s for s in services if s not in owners]

def load(owners):
    return sorted(Counter(owners.values()).items())

print(orphans(services, owners))
# ['legacy-export']
print(load(owners))
# [('billing', 2), ('discovery', 2), ('ordering', 2)]
```

| Model | Who may change the code | Trade-off |
|-------|------------------------|-----------|
| Strong ownership | Only the owning team | Clear, but others wait |
| Open contribution with an owner | Anyone proposes; the owner reviews | Less waiting, needs review time |
| Shared by all | Anyone | Flexible in a small group, drifts in a large one |

## 8. The architect's role and influence

"Architect" may be a job title or a hat that senior engineers wear. The work is roughly: find the decisions that are costly to change, make sure they are made well and recorded, keep the parts consistent enough, and help others decide the rest themselves. Gregor Hohpe's image of the **architect elevator** describes travelling between the engine room and the boardroom and translating each way.

Influence usually comes without authority:

- Start from the other team's problem, not your preferred solution.
- Show evidence: a measurement or a prototype beats an opinion.
- Say the cost in the listener's terms: delay, risk, money.
- Write it down and ask for objections early.
- Offer a paved path that is easier than going your own way.
- Disagree openly, then support the decision that was taken.
- Keep writing and reading code often enough to know what your advice costs.

## 9. Keeping teams independent with explicit interfaces

A boundary only reduces conversations if the provider knows what it must not break. One technique is a **consumer contract**: each consuming team writes down the fields it relies on, and the provider checks every change against them.

```python
contracts = {                       # consumer team -> fields it needs from an order
    "fulfilment": {"id", "address", "items"},
    "billing":    {"id", "total", "currency"},
}

def broken(contracts, provided):
    return {team: sorted(need - provided) for team, need in sorted(contracts.items()) if need - provided}

current = {"id", "address", "items", "total", "currency", "note"}
proposed = (current - {"note", "total"}) | {"total_minor_units"}

print(broken(contracts, current))
# {}
print(broken(contracts, proposed))
# {'billing': ['total']}
```

Removing `note` affects nobody who declared it, but renaming `total` breaks billing. The provider now knows exactly whom to talk to. Safe ways to make such a change (add the new field, move consumers, remove the old one) are part of [safe database changes](../../14-cloud-devops/deployment-strategies/02-feature-flags-database-changes-and-rollback.md) and apply to interfaces too.

Field names are only half of a contract: meaning, units and timing can change while the names stay the same.

## 10. What changes in real systems

- Organisation charts are not communication charts; who actually asks whom matters.
- Reorganisations leave code behind. Hand over ownership explicitly, including alerts and documentation.
- Some shared standards (logging, authentication) are worth more than local freedom; most choices are not.
- A platform nobody is forced or helped to use may go unused, so treat other teams as customers.

## Common mistakes

- Splitting teams by technical layer and then wondering why each feature needs three of them.
- Creating more services than there are people to run them.
- An architect who decides alone and is absent when it is built.
- Treating Conway's law as destiny, or ignoring it completely.
- Leaving ownership of old systems implicit.
- Using commit counts to judge individual people.

## Two real-world examples

**Three layers (illustrative).** A company-wide front-end team, back-end team and database team need a meeting for every new field. After regrouping around customer areas, most fields are added by one team, while a small group keeps shared database standards.

**The unowned job (illustrative).** A nightly export fails and no team claims it. The author left long ago. The team assigns an owner, then asks whether anyone still reads the file; if not, deleting it is the best architecture work of the week.

## Practice

1. How many possible pairs are there among 12 people?
2. Four teams of 3 with one link between each pair of teams: how many links?
3. A feature needs web, API and database teams. Name one change to reduce hand-offs.
4. Two modules change together in most commits but have different owners. Give two options.
5. Which team type fits a group building the deployment pipeline everyone uses?
6. You think a team's design will not scale. How do you raise it?

<details><summary>Solutions</summary>

1. 66.
2. `4 * 3 + 6 = 18`.
3. Form a team with all three skills around that business area, or give one team permission to contribute across the layers with review.
4. Move both under one owner (or merge them), or design a stable interface so that changes no longer travel together.
5. A platform team.
6. Ask what load they expect, show a calculation or load test, propose the smallest change and record the risk if they keep the design.

</details>

## Check yourself

1. State Conway's law.
2. What is the inverse Conway manoeuvre?
3. What does a cross-team dependency cost?
4. What can commit history show that a dependency graph cannot?
5. Name the four team types in *Team Topologies*.
6. What is cognitive load in this context?
7. Why is "everyone owns it" risky?
8. How can an architect influence without authority?

<details><summary>Answers</summary>

1. Organisations tend to produce designs that mirror their communication structures.
2. Shaping teams to encourage the architecture you want.
3. Coordination: waiting, meetings and negotiated interfaces.
4. Which parts really change together.
5. Stream-aligned, platform, enabling, complicated-subsystem.
6. How much a team has to know to look after what it owns.
7. No one is clearly responsible for upkeep and incidents.
8. With evidence, clear costs, early written proposals and an easy path to follow.

</details>

[Back to Software Architecture](../README.md)
