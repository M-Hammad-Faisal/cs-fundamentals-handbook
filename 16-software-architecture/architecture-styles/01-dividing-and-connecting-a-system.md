# Dividing and Connecting a System

**Prerequisites:** [clean architecture](../../04-oop/clean-architecture/README.md), [domain-driven design](../../04-oop/domain-driven-design/README.md). **You will learn:** how to check a layered or modular design with code, what a network call costs in latency and availability, and how to choose a style from the needs of the system.

## 1. In plain words

An architecture style answers two questions: **what are the parts**, and **how may they talk**. Think of a restaurant. One cook doing everything is quick to organise. Stations in one kitchen (grill, salad, pastry) let cooks work without tripping over each other. Separate kitchens in separate buildings let each hire and expand alone, but now every shared dish needs a courier.

The word that matters is **coupling**: how much one part must change, wait or fail because of another. Its partner is **cohesion**: how strongly the things inside one part belong together. A good division has high cohesion inside and low coupling between.

## 2. Coupling is something you can measure

Write the dependencies as a graph. An edge `a -> b` means "a imports or calls b".

```python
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
```

**Fan-in** counts who depends on you, **fan-out** counts whom you depend on. `fan_out / (fan_in + fan_out)` is Robert Martin's instability measure: near 0 means many depend on it and it depends on little, so change it carefully. Treat it as a hint for where to look, not a score to optimise.

## 3. Layered architecture

Split by technical role, and let calls go only downwards.

```text
web      (HTTP, screens)
  |
app      (use cases)
  |
domain   (business rules)
  |
data     (storage)
```

A rule that nothing checks is soon broken, so check it. Add cycle detection too, because parts in a cycle cannot be understood, tested or released alone.

```python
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

print(upward(deps))
# [('domain.billing', 'web.orders')]
print(" -> ".join(find_cycle(deps)))
# web.orders -> app.orders -> domain.billing -> web.orders
```

One bad import from `domain.billing` to `web.orders` broke the layering and created a cycle. Running a check like this in the build keeps the design honest ([more on that](../../04-oop/clean-architecture/02-keeping-architecture-honest.md)).

Note that `domain -> data` is allowed here. Hexagonal and clean architecture reverse that arrow: the domain declares an interface and storage implements it.

Layering has a cost. A new feature usually touches every layer, so teams that own one layer each must coordinate for almost everything.

## 4. Modular monolith

Split by **business capability** first (orders, billing, catalogue), still deployed as one program. Each module offers a small public interface and hides its insides and its tables.

```python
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

print(boundary_breaks(modules))
# [('reports.job', 'billing.internal')]
```

`reports.job` reached into billing's insides. Fix it by adding what reports needs to `billing.api`. The same discipline applies to data: if one module reads another's tables, the boundary is only drawn on paper.

A modular monolith keeps one deployment, one database transaction when you need it, and function calls that do not time out. It also keeps the option to extract a module later, because the seam already exists.

## 5. Microservices

Each capability is a separate program, with its own data, deployed on its own schedule. You gain independent releases, independent scaling and failure isolation (only if you design for it). You pay with network calls, partial failure, versioned interfaces, distributed tracing and more infrastructure.

The test is **independent deployability**. If two services must always be released together, or share tables, you have a **distributed monolith**: the costs of both and the benefits of neither.

Conway's law (Melvin Conway, 1968) observes that system designs tend to mirror the communication structure of the organisation that builds them. Services pay off most when separate teams need to move separately.

## 6. Pipeline

Data flows one way through stages, each with one job: compilers, data import, media processing, build systems. Stages are easy to test and reorder, as long as they agree on what passes between them.

```python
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
print(total(valid(parse(raw))))
# {'ada': 12, 'bo': 2}
```

The bad row vanished without a trace. A real pipeline counts rejects or sends them to a side channel.

## 7. Serverless

You deploy functions, and the platform runs as many copies as traffic needs, down to none. It suits spiky or occasional work and small teams. The price: cold starts, execution time limits, state kept elsewhere, more reliance on one provider's services, and a bill that grows with every call. See [functions and cold starts](../../14-cloud-devops/serverless/01-functions-events-and-cold-starts.md).

Serverless is a way to **run** parts. It combines with the other styles; it does not decide where your boundaries go.

## 8. Synchronous and asynchronous calls

**Synchronous:** the caller waits for the answer, like a phone call. **Asynchronous:** the caller hands over a message and carries on, like a letter.

In a synchronous chain, latencies add and availabilities multiply (assuming failures are independent, which is optimistic).

```python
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
```

Six dependencies that are each "three nines" give noticeably less than three nines together. A queue removes the downstream service from the user's request, so its outage delays work instead of failing it.

```python
from collections import deque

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

print("sync  accepted, failed, processed, waiting:", run("sync"))
# sync  accepted, failed, processed, waiting: (8, 4, 8, 0)
print("async accepted, failed, processed, waiting:", run("async"))
# async accepted, failed, processed, waiting: (12, 0, 12, 0)
```

The asynchronous version accepted all twelve requests and caught up, because the worker can do two per tick and only one arrives. With no spare capacity the backlog would never shrink.

The cost: "accepted" is not "done". The user needs a status to check, someone must watch queue depth, and messages can arrive twice ([event-driven architecture](../event-driven-architecture/README.md) covers this). Queues do not help when the caller needs the answer now, such as a password check.

## 9. How to choose

Start from the needs, not from the fashion. Ask:

1. How many teams must release independently?
2. Does any part need very different scaling or isolation?
3. How often must several parts change together atomically?
4. Who will run this at 3 a.m., and with what tools?

A weighted score makes the argument visible. The numbers below are judgements made up for this example, not measurements.

```python
options = {                  # scores 1 (poor) to 5 (good)
    "modular monolith": {"simple to run": 5, "team autonomy": 3, "independent scaling": 2},
    "microservices":    {"simple to run": 1, "team autonomy": 5, "independent scaling": 5},
    "serverless":       {"simple to run": 4, "team autonomy": 3, "independent scaling": 4},
}

def rank(weights):
    scores = {name: sum(weights[k] * v for k, v in s.items()) for name, s in options.items()}
    return sorted(scores.items(), key=lambda item: -item[1])

print(rank({"simple to run": 5, "team autonomy": 1, "independent scaling": 1}))
# [('modular monolith', 30), ('serverless', 27), ('microservices', 15)]
print(rank({"simple to run": 1, "team autonomy": 5, "independent scaling": 4}))
# [('microservices', 46), ('serverless', 35), ('modular monolith', 28)]
```

Different weights, different winner. That is the point: agree on the weights first, then score, then record the decision and what would change it. A sensible default for a new product with one team is a modular monolith, because boundaries are cheap to move inside one program and expensive to move between services.

## 10. What changes in real systems

- Most systems mix styles: a monolith, a few services extracted for scale, a pipeline for reports.
- Every synchronous call needs a timeout; retries need backoff and [idempotency](../../11-distributed-systems/transactions/01-idempotency-retries-and-sagas.md).
- Interfaces between services must stay compatible while old and new versions run together.
- Boundaries are enforced by build rules, database permissions and review, not by diagrams.

## 11. Common mistakes

- Choosing microservices for a small team because large companies use them.
- Sharing one database between services, so no schema can change alone.
- Splitting by technical layer into services, so every feature needs every service.
- Long synchronous chains with no timeouts.
- Calling a program modular while any file may import any other.
- Using a queue to hide a consumer that is permanently too slow.

## 12. Two real-world examples

Illustrative scenarios.

### Example 1: A booking product with one team
The team builds a modular monolith with modules for availability, booking and payment. Sending confirmation emails goes through a queue, because users need not wait for the mail provider. Only that part is asynchronous.

### Example 2: Video processing beside a web application
Uploads are handled by the web application, while conversion runs as a separate pipeline of workers. Conversion needs far more CPU and may take minutes, so it scales and fails separately from page requests.

## 13. Practice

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

## 14. Check yourself

1. What is the difference between coupling and cohesion?
2. How does a modular monolith differ from a layered one?
3. What is a distributed monolith?
4. Why do availabilities multiply in a synchronous chain?
5. What does a queue buy, and what does it cost?
6. When does a pipeline fit well?
7. Why is serverless not a replacement for choosing boundaries?
8. What does Conway's law suggest for service boundaries?

<details>
<summary>Answers</summary>

1. Coupling is dependence between parts; cohesion is how well the contents of one part belong together.
2. It divides first by business capability with public interfaces; layering divides by technical role.
3. Services that cannot be changed or released independently, with network costs on top.
4. The request succeeds only if every hop succeeds.
5. It absorbs bursts and outages; it adds delay, duplicate handling and something more to monitor.
6. When data moves one way through distinct transformations.
7. It says how code runs and scales, not which responsibilities belong together.
8. Boundaries work best when they match how teams are able to communicate and own things.

</details>

[Back to Software Architecture](../README.md)
