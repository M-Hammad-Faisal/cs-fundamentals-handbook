# Architecture Styles: Exercises

These problems go with the [Architecture Styles lesson](README.md). Try each one before opening its solution.

## Problems

### Dividing and Connecting a System

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from collections import deque

deps = {
    "web.orders": ["app.orders"],
    "app.orders": ["domain.orders", "domain.billing"],
    "domain.orders": ["data.orders"],
    "domain.billing": ["data.billing", "web.orders"],
    "data.orders": [],
    "data.billing": [],
}

def metrics(graph):
    fan_in = {m: 0 for m in graph}
    for targets in graph.values():
        for t in targets:
            fan_in[t] += 1
    return {m: (fan_in[m], len(graph[m])) for m in graph}

for module, (fan_in, fan_out) in metrics(deps).items():
    instability = fan_out / (fan_in + fan_out)
    print(f"{module:15} in={fan_in} out={fan_out} instability={instability:.2f}")
# web.orders      in=1 out=1 instability=0.50
# app.orders      in=1 out=2 instability=0.67
# domain.orders   in=1 out=1 instability=0.50
# domain.billing  in=1 out=2 instability=0.67
# data.orders     in=1 out=0 instability=0.00
# data.billing    in=1 out=0 instability=0.00

RANK = {"web": 3, "app": 2, "domain": 1, "data": 0}

def upward(graph):
    return [(a, b) for a, targets in graph.items() for b in targets
            if RANK[b.split(".")[0]] > RANK[a.split(".")[0]]]

def find_cycle(graph):
    done, path = set(), []
    def visit(node):
        if node in path:
            return path[path.index(node):] + [node]
        if node in done:
            return None
        path.append(node)
        for nxt in graph[node]:
            found = visit(nxt)
            if found:
                return found
        path.pop()
        done.add(node)
        return None
    for start in graph:
        found = visit(start)
        if found:
            return found
    return None

# [('domain.billing', 'web.orders')]
# web.orders -> app.orders -> domain.billing -> web.orders

modules = {
    "orders.api": ["orders.internal", "billing.api"],
    "orders.internal": [],
    "billing.api": ["billing.internal"],
    "billing.internal": [],
    "reports.job": ["billing.internal", "orders.api"],
}

def boundary_breaks(graph):
    return [(a, b) for a, targets in graph.items() for b in targets
            if a.split(".")[0] != b.split(".")[0] and not b.endswith(".api")]

# [('reports.job', 'billing.internal')]

def parse(lines):
    for line in lines:
        name, _, amount = line.partition(",")
        yield name, amount

def valid(rows):
    for name, amount in rows:
        if amount.isdigit():
            yield name, int(amount)

def total(rows):
    sums = {}
    for name, amount in rows:
        sums[name] = sums.get(name, 0) + amount
    return sums

raw = ["ada,5", "bo,x", "ada,7", "bo,2"]
# {'ada': 12, 'bo': 2}

def chain(hops):
    latency = sum(ms for ms, _ in hops)
    availability = 1.0
    for _, a in hops:
        availability *= a
    return latency, availability

for n in (1, 3, 6):
    latency, availability = chain([(20, 0.999)] * n)
    down = (1 - availability) * 30 * 24 * 60
    print(n, "hops:", latency, "ms,", f"{availability:.4%}", f"about {down:.0f} min down per 30 days")
# 1 hops: 20 ms, 99.9000% about 43 min down per 30 days
# 3 hops: 60 ms, 99.7003% about 129 min down per 30 days
# 6 hops: 120 ms, 99.4015% about 259 min down per 30 days

def run(mode, ticks=12, outage=range(3, 7)):
    ok = failed = 0
    queue, done = deque(), 0
    for t in range(ticks):
        up = t not in outage
        if mode == "sync":
            ok, failed = ok + up, failed + (not up)
            done += up
        else:
            queue.append(t)
            ok += 1
            for _ in range(2):
                if up and queue:
                    queue.popleft()
                    done += 1
    return ok, failed, done, len(queue)

# sync  accepted, failed, processed, waiting: (8, 4, 8, 0)
# async accepted, failed, processed, waiting: (12, 0, 12, 0)

options = {                  # scores 1 (poor) to 5 (good)
    "modular monolith": {"simple to run": 5, "team autonomy": 3, "independent scaling": 2},
    "microservices":    {"simple to run": 1, "team autonomy": 5, "independent scaling": 5},
    "serverless":       {"simple to run": 4, "team autonomy": 3, "independent scaling": 4},
}

def rank(weights):
    scores = {name: sum(weights[k] * v for k, v in s.items()) for name, s in options.items()}
    return sorted(scores.items(), key=lambda item: -item[1])

# [('modular monolith', 30), ('serverless', 27), ('microservices', 15)]
# [('microservices', 46), ('serverless', 35), ('modular monolith', 28)]
```

</details>

1. Module `x` has fan-in 6 and fan-out 2. Work out its instability and say how carefully to change it.
2. In the `deps` graph, which single dependency would you remove to fix both problems, and how could billing still notify the web side?
3. Three services with availabilities 99.9%, 99.5% and 99.9% are called in series. Estimate the combined availability.
4. Change `boundary_breaks` so that a module named `shared` may be used by anyone. What is the risk of such a module?
5. A checkout must charge a card, reserve stock and send a receipt. Which calls should be synchronous?
6. Two services must always be deployed together. Name two likely causes and a remedy.

<details>
<summary>Solutions</summary>

1. `2 / (6 + 2) = 0.25`. It is fairly stable: many depend on it, so keep its interface compatible.
2. Remove `domain.billing -> web.orders`. Billing can raise an event or call an interface that it owns, which the web side subscribes to or implements.
3. `0.999 * 0.995 * 0.999`, about 99.3%.
4. Also allow `b.startswith("shared.")`. The risk is a dumping ground that everyone depends on, so any change to it affects everyone.
5. Charging and reserving usually need an answer before confirming the order. The receipt can be asynchronous.
6. Shared tables, or an interface changed without backward compatibility. Give each its own data and version the interface; or merge them, if they are really one thing.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Dividing and Connecting a System](01-dividing-and-connecting-a-system.md)
