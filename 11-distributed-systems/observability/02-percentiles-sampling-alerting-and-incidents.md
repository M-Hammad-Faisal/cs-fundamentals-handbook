# Percentiles, Sampling, Burn-Rate Alerts and Debugging a Slow Request

**Prerequisites:** [Logs, metrics, traces and SLOs](01-observability-logs-metrics-traces-slos.md) (spans, percentiles, error budgets). **You will learn:** how percentile numbers go wrong, what a **bucketed histogram** really stores, how **head** and **tail sampling** differ and how sampling distorts counts, how **multi-window burn-rate alerts** behave minute by minute, how to read a trace to find the **critical path**, and how to run an **incident**.

## 1. In plain words

Lesson 01 introduced the signals. This one is about not being fooled by them. A doctor who only knows the average temperature of a ward will miss the one patient with a fever; a doctor who checks only every tenth patient must remember that each result stands for ten; and when the alarm rings, somebody has to decide who does what.

## 2. Percentiles cannot be averaged

A percentile is a property of a whole set of values. You cannot compute it from the percentiles of the parts.

```python
def percentile(values, p):
    """Nearest-rank percentile: smallest value that at least p percent of values do not exceed."""
    ordered = sorted(values)
    rank = max(1, -(-len(ordered) * p // 100))              # ceiling division
    return ordered[int(rank) - 1]

busy = [10] * 9800 + [50] * 200                             # 10,000 requests, healthy server
quiet = [10] * 90 + [2000] * 10                             # 100 requests, sick server

p99s = [percentile(busy, 99), percentile(quiet, 99)]
print("per-server p99:", p99s, "| their average:", sum(p99s) / 2)
# per-server p99: [50, 2000] | their average: 1025.0
print("true p99 of all requests:", percentile(busy + quiet, 99))
# true p99 of all requests: 50
print("true p99.95 of all requests:", percentile(busy + quiet, 99.95))
# true p99.95 of all requests: 2000
```

The average, 1025 ms, is a time that no request took and is about twenty times the true overall p99 of 50 ms. The reverse mistake also happens: the overall figure looks healthy while one server is badly broken. So keep **both** views: the aggregate for users as a whole and a per-server (or per-region) breakdown to find the sick one.

The same applies over **time**: the average of sixty one-minute p99s is not the hour's p99.

## 3. Histograms: what a metrics system actually keeps

Storing every latency is too expensive, so metrics systems keep **bucket counts**: how many observations were at or below each boundary. Bucket counts have a wonderful property: they **add**. Percentiles are then **estimated** by finding the bucket that holds the target rank and assuming values are spread evenly inside it.

```python
import bisect

class Histogram:
    def __init__(self, bounds):
        self.bounds = bounds                                  # upper edge of each bucket, ascending
        self.counts = [0] * (len(bounds) + 1)                 # the last one is "bigger than every bound"
    def observe(self, value):
        self.counts[bisect.bisect_left(self.bounds, value)] += 1
    def merge(self, other):
        assert self.bounds == other.bounds, "merging needs identical buckets"
        result = Histogram(self.bounds)
        result.counts = [a + b for a, b in zip(self.counts, other.counts)]
        return result
    def quantile(self, q):
        target = q * sum(self.counts)
        seen = 0
        for i, count in enumerate(self.counts):
            if count and seen + count >= target:
                if i == len(self.bounds):
                    return float(self.bounds[-1])             # overflow bucket: we only know "more than this"
                low = self.bounds[i - 1] if i else 0
                return low + (self.bounds[i] - low) * (target - seen) / count
            seen += count

def build(bounds, values):
    h = Histogram(bounds)
    for v in values:
        h.observe(v)
    return h

latencies = [20] * 500 + [80] * 440 + [300] * 50 + [320] * 10      # milliseconds
print("exact p50, p99:", percentile(latencies, 50), percentile(latencies, 99))
# exact p50, p99: 20 300
for bounds in ([100, 1000], [25, 50, 100, 250, 500, 1000], [25, 100, 250, 300, 325, 500]):
    h = build(bounds, latencies)
    print(f"{str(bounds):<32} p50 = {h.quantile(0.5):6.1f}  p99 = {h.quantile(0.99):6.1f}")
# [100, 1000]                      p50 =   53.2  p99 =  850.0
# [25, 50, 100, 250, 500, 1000]    p50 =   25.0  p99 =  458.3
# [25, 100, 250, 300, 325, 500]    p50 =   25.0  p99 =  300.0
```

The same data gives different answers purely because of the bucket boundaries. With only `[100, 1000]`, p99 is reported far above the true 300 ms. **Put boundaries near the values you care about**, especially your latency SLO threshold: if the SLO says "under 300 ms", a bucket edge at exactly 300 lets you count good requests exactly.

```python
merged = build([100, 1000], latencies[:500]).merge(build([100, 1000], latencies[500:]))
print(merged.counts == build([100, 1000], latencies).counts)
# True
print(build([100, 250], [5000] * 10).quantile(0.99))
# 250.0
```

The second line is a trap: every request took 5 seconds, but the histogram can only say "over 250", and reports the last boundary. A p99 that sits **exactly** on your top bucket edge means the real value is unknown and probably much worse.

Other traps:

| Trap | Why it misleads |
|------|-----------------|
| p99 from very few requests | with 20 requests, p99 is just the maximum |
| Timing only successful requests | fast failures make latency look better; timeouts vanish |
| Load generator waits for each reply before sending the next | a stall delays the requests that would have measured it (**coordinated omission**) |
| Measuring at the server only | queueing before the handler and network time are missing |

Some systems use **exponential** (log-spaced) buckets or sketches such as t-digest, which bound the error without hand-picking boundaries.

## 4. Sampling: keeping a fraction of the traces

Recording every span of every request is costly, so traces are **sampled**.

| | **Head sampling** | **Tail sampling** |
|--|------------------|------------------|
| Decided | at the start of the request | after the request has finished |
| Knows the outcome | no | yes: can keep errors and slow ones |
| Cost | cheap | must buffer all spans until the decision |
| Difficulty | every service must agree | all spans of a trace must reach the same collector |

Services must make the **same** decision for a trace, or you get fragments. Hashing the trace id does that without any coordination; in practice the decision is also passed along in the trace headers.

```python
import hashlib

def keep_by_id(trace_id, rate):
    """Deterministic: every service computes the same answer for the same trace id."""
    digest = hashlib.sha256(trace_id.encode()).digest()
    return int.from_bytes(digest[:8], "big") / 2**64 < rate

traces = []
for i in range(10_000):
    error = i % 500 == 7                                      # 20 errors
    slow = i % 1000 == 3                                      # 10 slow requests
    traces.append((f"trace-{i}", error, slow))

head = [t for t in traces if keep_by_id(t[0], 0.01)]
tail = [t for t in traces if t[1] or t[2] or keep_by_id(t[0], 0.01)]
print(f"head: kept {len(head)}, errors {sum(t[1] for t in head)}/20, slow {sum(t[2] for t in head)}/10")
# head: kept 97, errors 0/20, slow 1/10
print(f"tail: kept {len(tail)}, errors {sum(t[1] for t in tail)}/20, slow {sum(t[2] for t in tail)}/10")
# tail: kept 126, errors 20/20, slow 10/10
```

Head sampling at 1 percent loses almost every interesting trace. Tail sampling keeps them all. But now the kept traces are **not representative**: do not compute an error rate by counting them. Give each kept trace a **weight** of `1 / probability of keeping it`.

```python
naive = sum(t[1] for t in tail) / len(tail)
weights = [1 if (t[1] or t[2]) else 100 for t in tail]        # ordinary traces stand for 100 each
weighted = sum(w for t, w in zip(tail, weights) if t[1]) / sum(weights)
print(f"true error rate 0.20% | naive from sample {naive:.1%} | weighted {weighted:.2%}")
# true error rate 0.20% | naive from sample 15.9% | weighted 0.21%
```

The weighted figure is an estimate (it depends on how many ordinary traces happened to be kept), but it is the right order of magnitude. Better still, compute rates from **metrics**, which count every request, and use traces for explanation. The same rule applies to sampled logs.

## 5. Burn-rate alerts, minute by minute

Recall from lesson 01: `burn rate = error ratio / (1 - SLO)`. Alerting on a single threshold has a dilemma. A short window is quick but pages on blips; a long window is calm but slow, and keeps firing long after recovery. A **multi-window** alert requires both.

```python
def window_ratio(series, end, length):
    """Error ratio over the last `length` minutes (minutes before the start count as healthy)."""
    chunk = series[max(0, end - length + 1): end + 1]
    return sum(chunk) / length

def firing_minutes(series, windows, threshold=14.4, slo=0.999):
    return [t for t in range(len(series))
            if all(window_ratio(series, t, w) / (1 - slo) >= threshold for w in windows)]

def describe(minutes):
    return f"from minute {minutes[0]} to {minutes[-1]}" if minutes else "never"

outage = [0.0] * 60 + [0.10] * 30 + [0.0] * 90               # 10% errors for 30 minutes
blip = [0.0] * 60 + [0.50] * 1 + [0.0] * 119                 # 50% errors for one minute
for name, series in (("outage", outage), ("blip", blip)):
    for windows in ([5], [60], [60, 5]):
        print(f"{name:<6} windows {str(windows):<7} fires {describe(firing_minutes(series, windows))}")
# outage windows [5]     fires from minute 60 to 93
# outage windows [60]    fires from minute 68 to 140
# outage windows [60, 5] fires from minute 68 to 93
# blip   windows [5]     fires from minute 60 to 64
# blip   windows [60]    fires never
# blip   windows [60, 5] fires never
```

Read the results (the outage runs from minute 60 to 89):

- **5 minutes only:** fires quickly and stops quickly, but also pages for the one-minute blip.
- **60 minutes only:** ignores the blip, but goes on paging long after the errors stopped.
- **Both:** ignores the blip, fires during the real outage and stops soon after recovery.

One alert cannot cover both a fire and a slow leak, so teams use several. A commonly quoted starting point, from Google's SRE Workbook, for a 30 day window:

| Long window | Short window | Burn rate | Budget gone when it fires | Action |
|-------------|--------------|-----------|---------------------------|--------|
| 1 hour | 5 minutes | 14.4 | 2% | page |
| 6 hours | 30 minutes | 6 | 5% | page |
| 3 days | 6 hours | 1 | 10% | ticket |

```python
for long_hours, rate in ((1, 14.4), (6, 6), (72, 1)):
    spent = rate * long_hours / (30 * 24)
    print(f"burn {rate:>4} for {long_hours:>2} h spends {spent:.0%} of a 30 day budget")
# burn 14.4 for  1 h spends 2% of a 30 day budget
# burn    6 for  6 h spends 5% of a 30 day budget
# burn    1 for 72 h spends 10% of a 30 day budget
```

For a low-traffic service these ratios are noisy: one failure out of ten requests is a 10 percent error rate. Require a minimum request count, use longer windows, or add synthetic test traffic.

## 6. Debugging a slow request

Start from a symptom, pick a slow **trace**, and ask two questions of its spans. **Self time** is a span's duration minus the time covered by its children: the work it did itself. The **critical path** is the chain that decides when the request finishes: shortening anything off that path changes nothing.

```python
# span id: (parent, name, start_ms, end_ms)
SPANS = {
    "a": (None, "GET /checkout", 0, 480),
    "b": ("a", "auth.verify", 5, 25),
    "c": ("a", "cart.load", 30, 130),
    "d": ("a", "recommendations", 30, 90),
    "e": ("c", "db.query cart", 35, 125),
    "f": ("a", "price.items", 135, 455),
    "g": ("f", "db.query price", 140, 200),
    "h": ("f", "db.query price", 205, 265),
    "i": ("f", "db.query price", 270, 330),
    "j": ("f", "db.query price", 335, 395),
    "k": ("f", "db.query price", 400, 450),
}

def children(span_id):
    return [s for s, v in SPANS.items() if v[0] == span_id]

def self_time(span_id):
    _, _, start, end = SPANS[span_id]
    covered, reached = 0, start
    for child in sorted(children(span_id), key=lambda c: SPANS[c][2]):
        _, _, s, e = SPANS[child]
        if e > reached:                                       # count overlapping children only once
            covered += e - max(s, reached)
            reached = e
    return (end - start) - covered

def critical_path(span_id):
    """Walk backwards from the end, choosing the child that finished last before that point."""
    path, cursor = [span_id], SPANS[span_id][3]
    chosen = []
    for child in sorted(children(span_id), key=lambda c: SPANS[c][3], reverse=True):
        if SPANS[child][3] <= cursor:
            chosen.append(child)
            cursor = SPANS[child][2]
    for child in reversed(chosen):
        path += critical_path(child)
    return path

totals = {}
for span_id, (_, name, _, _) in SPANS.items():
    totals[name] = totals.get(name, 0) + self_time(span_id)
for name, ms in sorted(totals.items(), key=lambda kv: (-kv[1], kv[0]))[:3]:
    print(f"{name:<16} self time {ms} ms")
# db.query price   self time 290 ms
# db.query cart    self time 90 ms
# recommendations  self time 60 ms
print([SPANS[s][1] for s in critical_path("a")])
# ['GET /checkout', 'auth.verify', 'cart.load', 'db.query cart', 'price.items', 'db.query price', 'db.query price', 'db.query price', 'db.query price', 'db.query price']
```

The database price queries dominate, and the five sit one after another on the critical path: an **N+1 query** pattern (one query per item). Fetching all prices in one query is the fix. `recommendations` is not on the path because it runs in parallel with a slower `cart.load`, so making it faster would not help this request.

A checklist for "it is slow":

1. **Scope:** all requests or some? One route, region, version, customer?
2. **When** did it start, and what changed then (deploy, config, traffic, a dependency)?
3. **Latency or waiting?** Check saturation: pool exhaustion and queues make time pass before any work starts (often a gap in the trace).
4. **Trace** a slow example and a normal one and compare.
5. **Shape:** many sequential calls (N+1), one long query, retries, a timeout value showing up as a suspiciously round duration.
6. **Change one thing**, then confirm on the graphs.

## 7. Running an incident

When users are affected, the first aim is to **stop the harm**, not to understand it. Roll back, turn off a feature flag, shed load or fail over; investigate afterwards.

| Role | Job |
|------|-----|
| **Incident commander** | coordinates and decides; does not dig into code |
| **Operator(s)** | make changes, one at a time, announced |
| **Communications** | updates stakeholders and the status page on a fixed rhythm |
| **Scribe** | records times, actions and observations |

In a small team one person holds several roles; the point is that someone owns each. Afterwards write a **blameless postmortem**: timeline, impact, contributing factors, what helped, and actions with owners.

```python
timeline = {"fault starts": 0, "alert fires": 9, "acknowledged": 14, "mitigated": 41, "root cause fixed": 190}
print("time to detect  :", timeline["alert fires"] - timeline["fault starts"], "min")
# time to detect  : 9 min
print("time to mitigate:", timeline["mitigated"] - timeline["fault starts"], "min")
# time to mitigate: 41 min
print("budget used     :", f"{(41 * 0.25) / (30 * 24 * 60 * 0.001):.0%}", "(25% of requests failing, 99.9% SLO)")
# budget used     : 24% (25% of requests failing, 99.9% SLO)
```

That one incident used almost a quarter of the month's budget. Detection and response time are part of that cost, which is why alerts and runbooks are worth the effort. (The calculation assumes steady traffic.)

## 8. What changes in real systems

- **Prometheus** histograms are cumulative buckets and `histogram_quantile` interpolates inside a bucket, much like the class above; details differ.
- **OpenTelemetry** SDKs do head sampling; its Collector can do tail sampling, which needs all spans of a trace routed to one collector instance.
- **Exemplars** attach a trace id to a histogram bucket, so you can jump from a slow bucket to an example trace.
- **Alert tools** group and silence alerts so one failure does not send a hundred pages.
- **Span timestamps** come from different machines, so clock skew can make a child appear to start before its parent.

## 9. Common mistakes

- Averaging percentiles across servers or time.
- Buckets that do not include the SLO threshold, or whose top edge is too low.
- Counting sampled traces as if they were all the traffic.
- Paging on a single short window.
- Optimising a span that is not on the critical path.
- Debugging for an hour before rolling back the deploy that started the problem.
- Postmortems that name a person as the cause.

## 10. Two real-world examples

**Example 1: The flat p99** (an illustrative scenario). A latency graph sat at exactly 10 seconds for an afternoon. It looked stable; in fact 10 seconds was the highest bucket boundary and real requests were taking far longer. Adding higher buckets showed the true scale.

**Example 2: The missing errors** (an illustrative scenario). A team sampled 1 percent of traces and could not find any example of a rare payment failure. Switching to tail sampling that always kept failed requests produced examples the same day, and the trace showed a retry against a dependency that had already timed out.

## 11. Practice

1. Server A handles 990 requests in 10 ms. Server B handles 10 requests in 900 ms. Compute each p50, their average and the true p50.
2. With bounds `[25, 100, 250, 300, 325, 500]`, what fraction of `latencies` can be counted exactly as "300 ms or less"? Compute it from the bucket counts.
3. Change the tail sampler to keep 5 percent of ordinary traces. How many are kept, and what weight should an ordinary trace now have?
4. For a constant 2 percent error ratio and a 99.9 percent SLO, after how many minutes does the `[60, 5]` alert fire?
5. Remove span `k` and end `f` and `a` 50 ms earlier. What are the new total and `price.items` self time?
6. Using the incident timeline, how much of the budget would have been saved if mitigation had taken 20 minutes?

<details>
<summary>Solutions</summary>

1. ```python
   a, b = [10] * 990, [900] * 10
   print(percentile(a, 50), percentile(b, 50), (percentile(a, 50) + percentile(b, 50)) / 2, percentile(a + b, 50))
   # 10 900 455.0 10
   ```
2. ```python
   h = build([25, 100, 250, 300, 325, 500], latencies)
   print(sum(h.counts[:h.bounds.index(300) + 1]) / sum(h.counts))
   # 0.99
   ```
3. ```python
   tail5 = [t for t in traces if t[1] or t[2] or keep_by_id(t[0], 0.05)]
   print(len(tail5), 1 / 0.05)
   # 513 20.0
   ```
4. ```python
   steady = [0.0] * 60 + [0.02] * 120
   print(firing_minutes(steady, [60, 5])[0] - 60 + 1)
   # 44
   ```
   The 60 minute window is the slow one: it needs `60 * 14.4 * 0.001 / 0.02 = 43.2` minutes of errors, so it fires during the 44th.
5. ```python
   del SPANS["k"]
   SPANS["f"] = ("a", "price.items", 135, 405)
   SPANS["a"] = (None, "GET /checkout", 0, 430)
   print(SPANS["a"][3] - SPANS["a"][2], self_time("f"))
   # 430 30
   ```
6. ```python
   print(f"{(41 - 20) * 0.25 / (30 * 24 * 60 * 0.001):.0%}")
   # 12%
   ```

</details>

## 12. Check yourself

1. Why is the average of two p99 values not the p99 of the combined traffic?
2. Why can bucket counts be merged when percentiles cannot?
3. What does a percentile equal to the top bucket boundary tell you?
4. Compare head and tail sampling.
5. Why must sampled traces be weighted before counting?
6. Why does a multi-window alert use both a long and a short window?
7. What is the critical path, and why does it matter?
8. What comes first in an incident: finding the root cause or mitigating?

<details>
<summary>Answers</summary>

1. A percentile depends on the whole set of values and how many each server contributed; that information is gone.
2. Counts simply add when the boundaries match; the percentile is then estimated from the total.
3. Only that the true value is at least about that large; it fell in the overflow bucket.
4. Head decides at the start, is cheap but blind to outcomes; tail decides after completion, can keep errors and slow requests, but must buffer spans.
5. Interesting traces were kept with a higher probability, so unweighted counts over-represent them.
6. The long window shows the problem is significant; the short one shows it is still happening.
7. The chain of spans that determines the finish time; only shortening it makes the request faster.
8. Mitigating: reduce the harm to users, then investigate.

</details>

[Back to Distributed Systems](../README.md)
