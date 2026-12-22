# Metrics, Time Series And A Tiny Time-Series Database

**Prerequisites:** [Logs, metrics, traces and SLOs](../../11-distributed-systems/observability/01-observability-logs-metrics-traces-slos.md) (metric types, percentiles), [percentiles, sampling and alerting](../../11-distributed-systems/observability/02-percentiles-sampling-alerting-and-incidents.md) (histogram traps), [dictionaries](../../02-data-structures/hash-tables/README.md). **You will learn:** how a Prometheus-style **pull model** collects numbers, what a **time series** and its **labels** are, why **counters** need `rate`, how **histograms** become percentiles, and you will build a small time-series database that does all of it.

## 1. In plain words

A nurse walks round the ward every hour, reads each patient's thermometer and writes `(time, value)` on a chart. The patients do not phone in. That is the **pull model**: a monitoring server visits each program on a fixed interval (the **scrape interval**), reads its current numbers and stores them. One chart is one **time series**: a list of timestamped values with a name and some labels.

| | Pull (server fetches) | Push (program sends) |
|--|----------------------|----------------------|
| Who knows the targets | the server, from a list or service discovery | each program knows the server |
| A dead program | the scrape fails, which is itself a signal | silence, which looks like "nothing to report" |
| Short-lived jobs | may end before a scrape | natural fit |
| Overload protection | the server sets the pace | many senders can flood it |

Prometheus is a well-known pull-based system. It also offers a gateway for short batch jobs, and many other systems push. Neither is "correct"; know the trade-off.

## 2. What a target exposes

A program keeps current totals in memory and serves them as plain text, usually on a path such as `/metrics`. Each line is a metric name, labels in braces and a number.

```python
class Registry:
    def __init__(self):
        self.values = {}                                  # (name, labels) -> current number

    def inc(self, name, amount=1, **labels):
        key = (name, tuple(sorted(labels.items())))
        self.values[key] = self.values.get(key, 0) + amount

    def set(self, name, value, **labels):
        self.values[(name, tuple(sorted(labels.items())))] = value

    def exposition(self):
        out = []
        for (name, labels), value in sorted(self.values.items()):
            inside = ",".join(f'{k}="{v}"' for k, v in labels)
            out.append(f"{name}{{{inside}}} {value}" if inside else f"{name} {value}")
        return "\n".join(out)

app = Registry()
app.inc("http_requests_total", method="GET", status="200")
app.inc("http_requests_total", method="GET", status="200")
app.inc("http_requests_total", method="POST", status="500")
app.set("queue_length", 7)
print(app.exposition())
# http_requests_total{method="GET",status="200"} 2
# http_requests_total{method="POST",status="500"} 1
# queue_length 7
```

The program never stores history. History is the server's job.

## 3. Time series and labels

A series is identified by its **name plus the full set of labels**. Change any label value and you have a different series.

| Sample | Series it belongs to |
|--------|---------------------|
| `http_requests_total{method="GET",status="200"}` | one |
| `http_requests_total{method="GET",status="500"}` | a second |
| `http_requests_total{method="POST",status="200"}` | a third |

So the number of series is the **product** of the number of values of each label. This is called **cardinality**.

```python
def series_count(**values_per_label):
    total = 1
    for n in values_per_label.values():
        total *= n
    return total

print(series_count(method=4, status=5, route=30, instance=10))
# 6000
print(series_count(method=4, status=5, route=30, instance=10, user_id=100_000))
# 600000000
```

Adding one `user_id` label turns six thousand series into six hundred million. Each series costs memory. Put unbounded values (user ids, request ids, full URLs, error messages) in logs or traces, not in labels.

## 4. A tiny time-series database

Storage is a dictionary from series key to a list of `(time, value)` pairs, appended in time order. A **selector** picks series whose labels match.

```python
import bisect

class TSDB:
    def __init__(self):
        self.series = {}                                  # (name, labels) -> [(t, value), ...]

    def add(self, t, name, labels, value):
        key = (name, tuple(sorted(labels.items())))
        self.series.setdefault(key, []).append((t, value))

    def select(self, name, **match):
        for (n, labels), points in sorted(self.series.items()):
            if n == name and all(dict(labels).get(k) == v for k, v in match.items()):
                yield dict(labels), points

    def window(self, points, start, end):
        lo = bisect.bisect_left(points, start, key=lambda p: p[0])
        hi = bisect.bisect_right(points, end, key=lambda p: p[0])
        return points[lo:hi]

    def latest(self, name, at, lookback=60, **match):
        result = []
        for labels, points in self.select(name, **match):
            recent = self.window(points, at - lookback, at)
            if recent:
                result.append((labels, recent[-1][1]))
        return result
```

`latest` only looks back a limited time. Without that limit a program that died an hour ago would still appear to have a healthy last value.

### The scraper

The server adds an `instance` label to everything it reads, and records its own series `up`: 1 if the scrape worked, 0 if not.

```python
def scrape(db, t, targets):
    for instance, registry in sorted(targets.items()):
        if registry is None:                              # connection refused or timed out
            db.add(t, "up", {"instance": instance}, 0)
            continue
        db.add(t, "up", {"instance": instance}, 1)
        for (name, labels), value in registry.values.items():
            db.add(t, name, {**dict(labels), "instance": instance}, value)

db = TSDB()
web1, web2 = Registry(), Registry()
for tick in range(9):                                     # one scrape every 15 seconds
    t = tick * 15
    web1.inc("http_requests_total", 150, status="200")
    web2.inc("http_requests_total", 60, status="200")
    web2.inc("http_requests_total", 3, status="500")
    scrape(db, t, {"web1": web1, "web2": web2 if tick < 7 else None})

print(len(db.series), "series")
# 5 series
for labels, value in db.latest("up", at=120):
    print(labels["instance"], value)
# web1 1
# web2 0
```

`web2` stopped answering at tick 7. The `up` series says so, and the alerting lesson uses it.

## 5. Counters and rate

A **counter** only goes up, so its raw value (1350 requests since start) tells you little. What you want is how fast it is going up. A **gauge** (queue length, memory in use) goes up and down and is read directly.

A counter returns to zero when the program restarts. A naive "last minus first" then gives a negative rate. The fix: if a value drops, assume a restart and count the new value as the increase.

```python
def increase(points):
    total = 0
    for (_, before), (_, after) in zip(points, points[1:]):
        total += after - before if after >= before else after
    return total

def rate(points):
    if len(points) < 2:
        return None                                       # one sample cannot show a change
    return increase(points) / (points[-1][0] - points[0][0])

restarted = [(0, 100), (15, 160), (30, 220), (45, 30), (60, 90)]
print("naive :", (restarted[-1][1] - restarted[0][1]) / 60)
# naive : -0.16666666666666666
print("rate  :", rate(restarted))
# rate  : 3.5
```

The result is per second. Real Prometheus also extrapolates towards the edges of the window, so its figures differ slightly from this simple version. The idea is the same. Notice the loss: any requests counted between the last scrape before the restart and the restart itself are gone for ever.

### Querying several series

Rate each series first, **then** add. Adding raw counters first hides restarts: one instance resetting looks like a drop in the total.

```python
def rate_by(db, name, at, window, by=(), **match):
    totals = {}
    for labels, points in db.select(name, **match):
        r = rate(db.window(points, at - window, at))
        if r is not None:
            key = tuple(labels.get(k) for k in by)
            totals[key] = totals.get(key, 0) + r
    return totals

for key, value in rate_by(db, "http_requests_total", at=90, window=60, by=("instance",)).items():
    print(key[0], round(value, 2), "req/s")
# web1 10.0 req/s
# web2 4.2 req/s
errors = rate_by(db, "http_requests_total", at=90, window=60, status="500")[()]
every = rate_by(db, "http_requests_total", at=90, window=60)[()]
print(f"error ratio {errors / every:.1%}")
# error ratio 1.4%
```

### Choosing the window

| Window | Effect |
|--------|--------|
| shorter than two scrape intervals | often fewer than two samples: no answer |
| a few scrape intervals | responsive, a little noisy |
| long | smooth, but slow to show a change |

```python
for window in (10, 30, 90):
    r = rate_by(db, "http_requests_total", at=90, window=window)
    print(window, "->", "no data" if not r else round(r[()], 2))
# 10 -> no data
# 30 -> 14.2
# 90 -> 14.2
```

## 6. Histograms and quantiles

A Prometheus-style **histogram** is a set of counters named `..._bucket`, each with a label `le` ("less than or equal to"), and the buckets are **cumulative**: the `le="0.5"` count includes everything in `le="0.1"`. The bucket `le="+Inf"` counts everything.

```python
BOUNDS = [0.1, 0.3, 1.0, float("inf")]

def observe(registry, name, seconds):
    for bound in BOUNDS:
        label = "+Inf" if bound == float("inf") else str(bound)
        registry.inc(name + "_bucket", 1 if seconds <= bound else 0, le=label)

def quantile(q, buckets):
    """buckets: [(upper_bound, cumulative_value)], ascending, ending in infinity."""
    total = buckets[-1][1]
    if total == 0:
        return None
    target = q * total
    lower, seen = 0.0, 0
    for bound, cumulative in buckets:
        if cumulative >= target:
            if bound == float("inf"):
                return lower                              # we only know it is above this
            return lower + (bound - lower) * (target - seen) / (cumulative - seen)
        lower, seen = bound, cumulative

api = Registry()
hist = TSDB()
for tick in range(5):
    for seconds in [0.05] * 70 + [0.2] * 20 + [0.7] * 9 + [4.0]:
        observe(api, "latency_seconds", seconds)
    scrape(hist, tick * 15, {"api": api})

def bucket_rates(db, name, at, window):
    rates = rate_by(db, name + "_bucket", at, window, by=("le",))
    return sorted((float(le), value) for (le,), value in rates.items())

buckets = bucket_rates(hist, "latency_seconds", at=60, window=60)
for bound, value in buckets:
    print(f"le={bound:<4} {value:.2f} per second")
# le=0.1  4.67 per second
# le=0.3  6.00 per second
# le=1.0  6.60 per second
# le=inf  6.67 per second
for q in (0.5, 0.95, 0.995):
    print(f"p{q * 100:g} = {quantile(q, buckets):.3f} s")
# p50 = 0.071 s
# p95 = 0.689 s
# p99.5 = 1.000 s
```

Two things to read carefully. First, the quantile is computed from **rates of buckets**, so it describes the last window, not all history. Second, it is an **estimate**: values are assumed evenly spread inside a bucket, and p99.5 here reports the last finite bound, 1.0, although the slow request took 4 seconds. The [observability lesson](../../11-distributed-systems/observability/02-percentiles-sampling-alerting-and-incidents.md) covers bucket choice in depth.

Because cumulative buckets from many servers can simply be added, you can compute a fleet-wide percentile. You cannot do that from per-server percentiles.

## 7. What changes in real systems

- Storage is compressed: neighbouring timestamps and values are similar, so deltas are tiny.
- Data is kept for a limited **retention** period; long-term storage is usually a separate, downsampled store.
- Targets come from **service discovery**, not a hand-written list.
- One server has limits, so large setups split targets across several and query them together.
- Queries are written in a language (PromQL in Prometheus) instead of Python methods, roughly `sum by (instance) (rate(http_requests_total[1m]))` (not run here).

## 8. Common mistakes

- Graphing a raw counter instead of its rate.
- Using `rate` on a gauge: every dip is read as a restart.
- Summing before rating.
- A window shorter than two scrape intervals.
- Unbounded label values.
- Ignoring `up`, so a dead target looks like zero errors.
- Treating a histogram quantile as exact.

## 9. Two real-world examples

**Example 1: The graph that went negative.** A dashboard subtracted counter values by hand and showed large negative traffic after every deploy. Switching to a rate function that handles resets removed the spikes, which had never been traffic at all.

**Example 2: The label that filled the disk.** A developer added the full request path, including order numbers, as a label. The number of series climbed with every order until the monitoring server ran short of memory. Replacing the path with the route template fixed it.

## 10. Practice

1. Print the exposition of `web1` from section 4.
2. Write `avg_over_time(points)` for a gauge and test it on `[(0, 2), (15, 4), (30, 9)]`.
3. Compute `increase` for `[(0, 5), (15, 9), (30, 2), (45, 2), (60, 1)]` and explain each step.
4. Using `db`, find which instances are down at time 120.
5. A service has 3 methods, 6 status codes, 50 routes and 20 instances, and a histogram with 12 buckets per combination. How many bucket series can it create?
6. Using `quantile`, find p99 for `[(1.0, 50), (2.0, 100), (float("inf"), 100)]` and check it by hand.

<details>
<summary>Solutions</summary>

1. ```python
   print(web1.exposition())
   # http_requests_total{status="200"} 1350
   ```
2. ```python
   def avg_over_time(points):
       return sum(v for _, v in points) / len(points)
   print(avg_over_time([(0, 2), (15, 4), (30, 9)]))
   # 5.0
   ```
3. Steps: 5 to 9 adds 4; 9 to 2 is a reset and adds 2; 2 to 2 adds 0; 2 to 1 is another reset and adds 1.
   ```python
   print(increase([(0, 5), (15, 9), (30, 2), (45, 2), (60, 1)]))
   # 7
   ```
4. ```python
   print([labels["instance"] for labels, v in db.latest("up", at=120) if v == 0])
   # ['web2']
   ```
5. ```python
   print(series_count(method=3, status=6, route=50, instance=20, bucket=12))
   # 216000
   ```
6. The target is rank 99 of 100. It falls in the second bucket, which holds ranks 51 to 100 between 1.0 and 2.0: `1.0 + 1.0 * 49 / 50`.
   ```python
   print(quantile(0.99, [(1.0, 50), (2.0, 100), (float("inf"), 100)]))
   # 1.98
   ```

</details>

## 11. Check yourself

1. What is the difference between pull and push collection?
2. What identifies a time series?
3. Why does a counter need `rate`?
4. How is a counter reset detected, and what is lost?
5. Why rate before summing?
6. What does `le="0.3"` count?
7. Why can a quantile from buckets be wrong?

<details>
<summary>Answers</summary>

1. In pull, the server fetches from targets on a schedule; in push, programs send to the server.
2. The metric name plus the whole set of label values.
3. Its raw value is a running total; the useful figure is how fast it grows.
4. A value lower than the one before it; increments between the last scrape and the restart are lost.
5. Otherwise one instance restarting looks like a fall in the total and the reset handling is wrong.
6. All observations of 0.3 or less, including those in smaller buckets.
7. It assumes an even spread inside a bucket and knows nothing above the last finite bound.

</details>

[Back to Cloud And DevOps](../README.md)
