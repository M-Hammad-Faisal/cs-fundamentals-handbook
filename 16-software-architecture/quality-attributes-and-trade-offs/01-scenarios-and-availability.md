# Quality scenarios and availability arithmetic

**Prerequisites:** [observability and SLOs](../../11-distributed-systems/observability/README.md) helps but is not required.

## 1. In plain words

"The system must be fast and reliable" cannot be built or tested. It is like asking a builder for a "strong enough" bridge: strong enough for bicycles, or for lorries? A **quality attribute** (also called a non-functional requirement) is a property such as availability, latency or modifiability. It becomes useful only when you say what happens, under which conditions, and what number counts as success.

This lesson turns vague wishes into scenarios, then does the arithmetic that tells you whether a proposed design can meet an availability target at all.

## 2. Writing a quality scenario

The book *Software Architecture in Practice* (Bass, Clements and Kazman) describes a scenario in six parts:

| Part | Question | Example |
|------|----------|---------|
| Source | Who or what causes it? | A customer |
| Stimulus | What arrives? | Submits an order |
| Artefact | Which part is affected? | Checkout service |
| Environment | Under what conditions? | Peak load, one database replica down |
| Response | What should happen? | The order is accepted |
| Measure | How do we know? | 99% of requests under 800 ms |

The measure is the part people leave out. Keep scenarios as data and you can check them automatically.

```python
from dataclasses import dataclass, fields

@dataclass
class Scenario:
    source: str
    stimulus: str
    artefact: str
    environment: str
    response: str
    measure: str

def problems(s):
    found = [f.name + " is empty" for f in fields(s) if not getattr(s, f.name).strip()]
    if s.measure and not any(ch.isdigit() for ch in s.measure):
        found.append("measure has no number")
    return found

good = Scenario("customer", "submits an order", "checkout", "peak load, one replica down",
                "order is accepted", "99% of requests under 800 ms")
vague = Scenario("user", "uses the site", "system", "", "it works", "fast")

print(problems(good))
# []
print(problems(vague))
# ['environment is empty', 'measure has no number']
```

A digit check is crude: "under 1 second sometimes" would pass. It only catches the most common failure, so a person still has to read the scenario.

## 3. From scenario to measurable target

A target needs four things: **what is measured**, the **threshold**, the **proportion** of cases that must meet it, and the **time window**. For example: "the proportion of checkout requests answered successfully within 800 ms, measured at the load balancer, is at least 99% over 30 days."

Averages hide the people who suffer. A **percentile** says what a given share of requests stays under.

```python
def percentile(values, p):
    ordered = sorted(values)
    rank = max(1, -(-len(ordered) * p // 100))      # nearest-rank, rounding up
    return ordered[rank - 1]

latencies = [100] * 90 + [300] * 8 + [4000] * 2
print(sum(latencies) / len(latencies))
# 194.0
print(percentile(latencies, 50), percentile(latencies, 95), percentile(latencies, 99))
# 100 300 4000
```

The mean looks comfortable while 2 requests in every 100 take four seconds.

## 4. What the nines mean

**Availability** is the share of time (or of requests) for which the service works. Each extra "nine" cuts the allowed downtime by a factor of ten.

```python
def downtime_minutes(availability, days):
    return (1 - availability) * days * 24 * 60

for a in (0.99, 0.999, 0.9999, 0.99999):
    print(f"{a:.3%}  per 30 days: {downtime_minutes(a, 30):8.2f} min   per year: {downtime_minutes(a, 365):8.1f} min")
# 99.000%  per 30 days:   432.00 min   per year:   5256.0 min
# 99.900%  per 30 days:    43.20 min   per year:    525.6 min
# 99.990%  per 30 days:     4.32 min   per year:     52.6 min
# 99.999%  per 30 days:     0.43 min   per year:      5.3 min
```

The allowed downtime is often called the **error budget**: you may spend it on failures and on risky releases. Ask what the users need. A target that is stricter than their own network connection costs money they will never notice.

## 5. Parts in series and in parallel

If a request needs **every** component, the availabilities multiply (**series**). If it needs **at least one** of several copies, multiply the failure probabilities instead (**parallel**). Both formulas assume failures are independent.

```python
import math

def series(*parts):
    return math.prod(parts)

def parallel(*parts):
    return 1 - math.prod(1 - p for p in parts)

lb, app, db = 0.9999, 0.999, 0.999

single = series(lb, app, db)
redundant = series(lb, parallel(app, app), parallel(db, db))
print(f"{single:.6f}", f"{downtime_minutes(single, 30):.1f}")
# 0.997901 90.7
print(f"{redundant:.6f}", f"{downtime_minutes(redundant, 30):.1f}")
# 0.999898 4.4
```

Two lessons follow. A chain is always weaker than its weakest link. And after you duplicate the weak parts, the part you did not duplicate (here the load balancer) dominates.

### Independence is the fine print

Two copies on the same rack, running the same release with the same bug, fail together. A simple model: with probability `c` a shared cause takes out both.

```python
def pair_with_common_cause(a, c):
    return (1 - c) * parallel(a, a)

for c in (0, 0.0001, 0.001):
    print(c, f"{pair_with_common_cause(0.999, c):.6f}")
# 0 0.999999
# 0.0001 0.999899
# 0.001 0.998999
```

A shared cause that happens one time in a thousand erases the whole benefit of the second copy.

## 6. Recovery time matters as much as failure rate

In steady state, availability = MTBF / (MTBF + MTTR), where MTBF is mean time between failures and MTTR is mean time to repair.

```python
def availability(mtbf_hours, mttr_hours):
    return mtbf_hours / (mtbf_hours + mttr_hours)

print(f"{availability(500, 1):.5f}")
# 0.99800
print(f"{availability(1000, 1):.5f}")
# 0.99900
print(f"{availability(500, 0.5):.5f}")
# 0.99900
```

Halving the repair time gives the same availability as doubling the time between failures. Fast detection and rollback can be the cheaper of the two.

## 7. Latency across many calls

When one page needs replies from many services, one slow reply makes the page slow. If each call is slow 1% of the time, independently:

```python
for calls in (1, 10, 50, 100):
    print(calls, f"{1 - 0.99 ** calls:.3f}")
# 1 0.010
# 10 0.096
# 50 0.395
# 100 0.634
```

With 100 parallel calls, most page loads meet at least one "rare" slow reply. So a per-service target must be stricter than the page target.

### Choosing which scenarios to design for

You cannot design hard for every scenario. A simple technique (ATAM calls the structure a **utility tree**) is to rate each one twice: how much the business cares, and how hard it is to achieve. Those high on both deserve design time first.

```python
rated = [
    ("accepted orders are never lost",     "H", "M"),
    ("checkout answers within 800 ms",     "H", "H"),
    ("new payment provider in one week",   "M", "H"),
    ("admin report opens within 10 s",     "L", "L"),
]
ORDER = {"H": 0, "M": 1, "L": 2}

for name, value, difficulty in sorted(rated, key=lambda r: (ORDER[r[1]], ORDER[r[2]])):
    print(value, difficulty, name)
# H H checkout answers within 800 ms
# H M accepted orders are never lost
# M H new payment provider in one week
# L L admin report opens within 10 s
```

The bottom of the list still matters; it just does not get to shape the structure.

## 8. What changes in real systems

- Failures are rarely independent: shared configuration, certificates, regions and deployments couple them.
- A service can be "up" and still wrong or too slow. Count **successful, timely requests**, not only process uptime.
- Optional dependencies should not be in the series chain. Show the page without recommendations rather than failing it.
- Providers publish availability commitments; these are contractual terms, often with service credits as the remedy, not a promise about your experience.
- Retries raise load on a struggling service. See [caching and reliability](../../09-interview-playbook/system-design-basics/03-caching-failure-modes-and-reliability.md).

## Common mistakes

- Writing "highly available" with no number, window or measuring point.
- Multiplying redundant copies as if nothing is shared between them.
- Reporting the mean latency and ignoring the slowest requests.
- Counting planned maintenance out of the budget without telling users.
- Promising more availability than a hard dependency offers, with no fallback.
- Setting every attribute to the maximum, which only means nobody has chosen.

## Two real-world examples

**An online checkout (illustrative).** The team first writes "payments must never fail". After discussion this becomes: an order is either accepted or clearly refused within 2 seconds, and accepted orders are never lost. That wording allows a queue for the slow payment step, which "never fail" did not help them discover.

**A reporting dashboard (illustrative).** Staff use it in office hours. A target of 99.99% all day and night would require on-call cover. The team agrees a lower target in working hours and spends the effort on data freshness, which users actually complain about.

## Practice

1. Rewrite "the search must be quick" as a six-part scenario.
2. A request passes through three components, each 99.9% available, all required. What is the availability and the downtime per 30 days?
3. One component is 99% available. How many independent copies give at least 99.99%?
4. A service has MTBF 200 hours and MTTR 4 hours. What availability is that, and what MTTR gives 99.9%?
5. A page makes 20 independent calls, each slower than 1 s with probability 0.5%. What share of pages is slow?
6. A service must be 99.95% available but has a required dependency at 99.9%. Name two ways out.

<details><summary>Solutions</summary>

1. For example: a shopper (source) types a query (stimulus) to the search service (artefact) at normal evening load (environment); results are returned (response) with 95% of queries under 300 ms measured at the server over 7 days (measure).
2. `0.999 ** 3` is about 0.997003, roughly 99.7%: about 129 minutes per 30 days.
3. `1 - 0.01 ** n >= 0.9999` needs `n = 2` (exactly 99.99%). Independence is assumed.
4. 200 / 204 is about 98.04%. For 99.9% with MTBF 200 h, MTTR = 200 × 0.001 / 0.999, about 0.2 h (12 minutes).
5. `1 - 0.995 ** 20`, about 0.095: nearly one page in ten.
6. Remove the hard dependency from the request path (cache, queue, degraded mode), or add independent redundancy for it (a second provider or region). Lowering the target is a third, honest option.

</details>

## Check yourself

1. Which part of a quality scenario is most often missing?
2. Why is a percentile more useful than a mean for latency?
3. How much downtime does 99.9% allow in 30 days?
4. Do availabilities in series make the result better or worse than the weakest part?
5. What assumption lies under the parallel formula?
6. Name two ways to raise MTBF / (MTBF + MTTR).
7. Why must per-service latency targets be stricter than the page target?
8. What is an error budget?

<details><summary>Answers</summary>

1. The response measure.
2. A few very slow requests barely move the mean, or move it without saying how many people suffered.
3. 43.2 minutes.
4. Worse (or at best equal): every required part can only subtract.
5. The copies fail independently.
6. Fail less often (raise MTBF) or recover faster (lower MTTR).
7. With many calls, the chance that at least one is slow grows quickly.
8. The unreliability the target permits, which the team may spend on failures and change.

</details>

[Back to Software Architecture](../README.md)
