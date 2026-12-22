# Teams and Architecture: Exercises

These problems go with the [Teams and Architecture lesson](README.md). Try each one before opening its solution.

## Problems

### Team boundaries, ownership and influence

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from itertools import permutations
from collections import Counter
from itertools import combinations

def pairs(n):
    return n * (n - 1) // 2

# 10 45 780

def split_pairs(teams, size):
    return teams * pairs(size) + pairs(teams)     # inside each team, plus one link per team pair

# 108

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

# 7
# [('basket', 'catalogue'), ('payments', 'basket')]

modules = sorted(depends)

def best_split():
    results = set()
    for order in permutations(modules):
        groups = tuple(sorted(tuple(sorted(order[i:i + 2])) for i in (0, 2, 4)))
        owner = {m: i for i, group in enumerate(groups) for m in group}
        results.add((len(crossing(depends, owner)), groups))
    return min(results), len(results)

(cost, groups), tried = best_split()
# 15 2
# (('basket', 'pricing'), ('catalogue', 'search'), ('invoices', 'payments'))

commits = [
    {"basket", "pricing"}, {"basket", "pricing"}, {"basket", "pricing", "payments"},
    {"search"}, {"search", "catalogue"}, {"payments", "invoices"}, {"invoices"},
    {"basket"}, {"catalogue"}, {"pricing", "basket"},
]

together = Counter(pair for c in commits for pair in combinations(sorted(c), 2))

def costly(together, owner, at_least=2):
    return sorted((n, pair) for pair, n in together.items()
                  if n >= at_least and owner[pair[0]] != owner[pair[1]])

# 4
# [(4, ('basket', 'pricing'))]
# []

services = ["catalogue", "search", "basket", "pricing", "payments", "invoices", "legacy-export"]
owners = {m: by_domain[m] for m in modules}

def orphans(services, owners):
    return [s for s in services if s not in owners]

def load(owners):
    return sorted(Counter(owners.values()).items())

# ['legacy-export']
# [('billing', 2), ('discovery', 2), ('ordering', 2)]

contracts = {                       # consumer team -> fields it needs from an order
    "fulfilment": {"id", "address", "items"},
    "billing":    {"id", "total", "currency"},
}

def broken(contracts, provided):
    return {team: sorted(need - provided) for team, need in sorted(contracts.items()) if need - provided}

current = {"id", "address", "items", "total", "currency", "note"}
proposed = (current - {"note", "total"}) | {"total_minor_units"}

# {}
# {'billing': ['total']}
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Team boundaries, ownership and influence](01-team-boundaries-and-ownership.md)
