# Monitoring And Alerting: Exercises

These problems go with the [Monitoring And Alerting lesson](README.md). Try each one before opening its solution.

## Problems

### Metrics, Time Series And A Tiny Time-Series Database

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import bisect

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
# http_requests_total{method="GET",status="200"} 2
# http_requests_total{method="POST",status="500"} 1
# queue_length 7

def series_count(**values_per_label):
    total = 1
    for n in values_per_label.values():
        total *= n
    return total

# 6000
# 600000000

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

# 5 series
for labels, value in db.latest("up", at=120):
    print(labels["instance"], value)
# web1 1
# web2 0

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
# naive : -0.16666666666666666
# rate  : 3.5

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
# error ratio 1.4%

for window in (10, 30, 90):
    r = rate_by(db, "http_requests_total", at=90, window=window)
    print(window, "->", "no data" if not r else round(r[()], 2))
# 10 -> no data
# 30 -> 14.2
# 90 -> 14.2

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

</details>

1. Print the exposition of `web1` from section 4.
2. Write `avg_over_time(points)` for a gauge and test it on `[(0, 2), (15, 4), (30, 9)]`.
3. Compute `increase` for `[(0, 5), (15, 9), (30, 2), (45, 2), (60, 1)]` and explain each step.
4. Using `db`, find which instances are down at time 120.
5. A service has 3 methods, 6 status codes, 50 routes and 20 instances, and a histogram with 12 buckets per combination. How many bucket series can it create?
6. Using `quantile`, find p99 for `[(1.0, 50), (2.0, 100), (float("inf"), 100)]` and check it by hand.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(web1.exposition())
   # http_requests_total{status="200"} 1350
   ```
2. ```python no-run
   def avg_over_time(points):
       return sum(v for _, v in points) / len(points)
   print(avg_over_time([(0, 2), (15, 4), (30, 9)]))
   # 5.0
   ```
3. Steps: 5 to 9 adds 4; 9 to 2 is a reset and adds 2; 2 to 2 adds 0; 2 to 1 is another reset and adds 1.
   ```python no-run
   print(increase([(0, 5), (15, 9), (30, 2), (45, 2), (60, 1)]))
   # 7
   ```
4. ```python no-run
   print([labels["instance"] for labels, v in db.latest("up", at=120) if v == 0])
   # ['web2']
   ```
5. ```python no-run
   print(series_count(method=3, status=6, route=50, instance=20, bucket=12))
   # 216000
   ```
6. The target is rank 99 of 100. It falls in the second bucket, which holds ranks 51 to 100 between 1.0 and 2.0: `1.0 + 1.0 * 49 / 50`.
   ```python no-run
   print(quantile(0.99, [(1.0, 50), (2.0, 100), (float("inf"), 100)]))
   # 1.98
   ```

</details>

### Recording Rules, Alert Rules And Alert Routing

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python

class Store:
    def __init__(self):
        self.series = {}                                   # (name, labels) -> {t: value}

    def add(self, t, name, value, **labels):
        key = (name, tuple(sorted(labels.items())))
        self.series.setdefault(key, {})[t] = value

    def at(self, name, t):
        """Instant query: every series of this name that has a sample at time t."""
        return [(dict(labels), points[t]) for (n, labels), points in sorted(self.series.items())
                if n == name and t in points]

    def rate(self, name, t, window):
        out = []
        for (n, labels), points in sorted(self.series.items()):
            inside = [(ts, v) for ts, v in sorted(points.items()) if t - window <= ts <= t]
            if n == name and len(inside) >= 2:
                grown = sum(b - a if b >= a else b for (_, a), (_, b) in zip(inside, inside[1:]))
                out.append((dict(labels), grown / (inside[-1][0] - inside[0][0])))
        return out

store = Store()
totals = {}
for tick in range(25):
    t = tick * 30
    for service in ("checkout", "search"):
        bad = 0
        if service == "checkout" and 180 <= t < 540:
            bad = 30
        if service == "search" and t == 120:
            bad = 30
        for status, amount in (("ok", 300 - bad), ("error", bad)):
            totals[service, status] = totals.get((service, status), 0) + amount
            store.add(t, "requests_total", totals[service, status], service=service, status=status)
# 4 series, 25 samples each

def record_error_ratio(store, t, window=60):
    errors, everything = {}, {}
    for labels, r in store.rate("requests_total", t, window):
        everything[labels["service"]] = everything.get(labels["service"], 0) + r
        if labels["status"] == "error":
            errors[labels["service"]] = errors.get(labels["service"], 0) + r
    for service, total in sorted(everything.items()):
        if total:
            store.add(t, "service:error_ratio:rate1m", errors.get(service, 0) / total, service=service)

for tick in range(25):
    record_error_ratio(store, tick * 30)
for t in (90, 120, 180, 240, 600):
    print(t, [(l["service"], round(v, 3)) for l, v in store.at("service:error_ratio:rate1m", t)])
# 90 [('checkout', 0.0), ('search', 0.0)]
# 120 [('checkout', 0.0), ('search', 0.05)]
# 180 [('checkout', 0.05), ('search', 0.0)]
# 240 [('checkout', 0.1), ('search', 0.0)]
# 600 [('checkout', 0.0), ('search', 0.0)]

class AlertRule:
    def __init__(self, name, metric, threshold, hold, labels, keep_firing_for=0):
        self.name, self.metric, self.threshold = name, metric, threshold
        self.hold, self.labels, self.keep = hold, labels, keep_firing_for
        self.active = {}                                   # series labels -> state record

    def evaluate(self, store, t):
        events = []
        true_now = {tuple(sorted(l.items())): v for l, v in store.at(self.metric, t) if v > self.threshold}
        for key in sorted(true_now):
            record = self.active.setdefault(key, {"since": t, "state": "pending", "last": t})
            record["last"] = t
            if record["state"] == "pending" and t - record["since"] >= self.hold:
                record["state"] = "firing"
                events.append((t, "firing", self.name, {**self.labels, **dict(key)}))
        for key in sorted(set(self.active) - set(true_now)):
            record = self.active[key]
            if record["state"] == "firing" and t - record["last"] < self.keep:
                continue                                   # hold on through a short dip
            if record["state"] == "firing":
                events.append((t, "resolved", self.name, {**self.labels, **dict(key)}))
            del self.active[key]
        return events

def run(rule):
    events = []
    for tick in range(25):
        events += rule.evaluate(store, tick * 30)
    return [(t, state, labels["service"]) for t, state, _, labels in events]

for hold in (0, 90):
    rule = AlertRule("HighErrorRatio", "service:error_ratio:rate1m", 0.02, hold, {"severity": "page"})
    print(f"for={hold:>2}s", run(rule))
# for= 0s [(120, 'firing', 'search'), (180, 'firing', 'checkout'), (180, 'resolved', 'search'), (570, 'resolved', 'checkout')]
# for=90s [(270, 'firing', 'checkout'), (570, 'resolved', 'checkout')]

flappy = Store()
for tick, value in enumerate([0.05, 0.05, 0.01, 0.05, 0.05, 0.01, 0.05, 0.05, 0.01, 0.01, 0.01, 0.01]):
    flappy.add(tick * 30, "ratio", value, service="cart")

for keep in (0, 90):
    rule = AlertRule("Flappy", "ratio", 0.02, 30, {}, keep_firing_for=keep)
    events = [(e[0], e[1]) for tick in range(12) for e in rule.evaluate(flappy, tick * 30)]
    print(f"keep={keep:>2}s", events)
# keep= 0s [(30, 'firing'), (60, 'resolved'), (120, 'firing'), (150, 'resolved'), (210, 'firing'), (240, 'resolved')]
# keep=90s [(30, 'firing'), (300, 'resolved')]

def absent(store, metric, t, expected):
    seen = {labels["service"] for labels, _ in store.at(metric, t)}
    return sorted(set(expected) - seen)

# ['billing']

ROUTES = {
    "receiver": "team-default", "match": {},
    "routes": [
        {"match": {"service": "checkout"}, "receiver": "payments-ticket", "routes": [
            {"match": {"severity": "page"}, "receiver": "payments-pager"}]},
        {"match": {"severity": "page"}, "receiver": "platform-pager"},
    ],
}

def route(labels, node=ROUTES):
    for child in node.get("routes", []):
        if all(labels.get(k) == v for k, v in child["match"].items()):
            return route(labels, child)
    return node["receiver"]

for labels in ({"service": "checkout", "severity": "page"}, {"service": "checkout", "severity": "ticket"},
               {"service": "search", "severity": "page"}, {"service": "search", "severity": "ticket"}):
    print(labels["service"], labels["severity"], "->", route(labels))
# checkout page -> payments-pager
# checkout ticket -> payments-ticket
# search page -> platform-pager
# search ticket -> team-default

def matches(labels, wanted):
    return all(labels.get(k) == v for k, v in wanted.items())

def notify(alerts, t, silences=(), inhibitions=(), group_by=("alertname", "cluster")):
    live = []
    for a in alerts:
        if any(start <= t < end and matches(a, m) for m, start, end in silences):
            continue
        if any(matches(a, target) and any(matches(b, source) and b.get("cluster") == a.get("cluster")
                                          for b in alerts) for source, target in inhibitions):
            continue
        live.append(a)
    groups = {}
    for a in live:
        key = (route(a),) + tuple(a.get(k, "") for k in group_by)
        groups.setdefault(key, []).append(a.get("instance", "-"))
    return [(*k, sorted(v)) for k, v in sorted(groups.items())]

alerts = [{"alertname": "HighLatency", "cluster": "eu", "instance": f"web{i}", "severity": "page"} for i in (1, 2, 3)]
alerts.append({"alertname": "ClusterDown", "cluster": "us", "severity": "page"})
alerts.append({"alertname": "HighLatency", "cluster": "us", "instance": "web9", "severity": "page"})

for line in notify(alerts, t=100):
    print(line)
# ('platform-pager', 'ClusterDown', 'us', ['-'])
# ('platform-pager', 'HighLatency', 'eu', ['web1', 'web2', 'web3'])
# ('platform-pager', 'HighLatency', 'us', ['web9'])
# with inhibition and a silence:
inhibit = [({"alertname": "ClusterDown"}, {"alertname": "HighLatency"})]
silence = [({"cluster": "eu"}, 50, 200)]
# [('platform-pager', 'ClusterDown', 'us', ['-'])]
# ('platform-pager', 'HighLatency', 'eu', ['web1', 'web2', 'web3'])
```

</details>

1. Use `run` with `hold=150`. When does checkout fire, and why that time?
2. Raise the threshold to 0.2 with `for=0`. What fires?
3. Add a route sending `team="data"` alerts to `data-pager`, ahead of the other rules, and test it.
4. Group the five alerts by `("cluster",)` only. How many notifications result?
5. Write `burn_rate_alert(long_ratio, short_ratio, slo=0.999, factor=14.4)` returning True only when both burn too fast, and test it with 0.02 and 0.02, then 0.02 and 0.001.
6. Explain what happens if the alert labels include the current error ratio.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(run(AlertRule("H", "service:error_ratio:rate1m", 0.02, 150, {})))
   # [(330, 'firing', 'checkout'), (570, 'resolved', 'checkout')]
   ```
   The condition first becomes true at 180 and must hold for 150 seconds, so it fires at 330.
2. ```python no-run
   print(run(AlertRule("H", "service:error_ratio:rate1m", 0.2, 0, {})))
   # []
   ```
   The ratio never exceeds 0.1, so nothing fires.
3. ```python no-run
   ROUTES["routes"].insert(0, {"match": {"team": "data"}, "receiver": "data-pager"})
   print(route({"team": "data", "service": "checkout", "severity": "page"}))
   # data-pager
   ```
4. ```python no-run
   print(len(notify(alerts, t=300, group_by=("cluster",))))
   # 2
   ```
   Two, one per cluster.
5. ```python no-run
   def burn_rate_alert(long_ratio, short_ratio, slo=0.999, factor=14.4):
       limit = factor * (1 - slo)
       return long_ratio > limit and short_ratio > limit
   print(burn_rate_alert(0.02, 0.02), burn_rate_alert(0.02, 0.001))
   # True False
   ```
6. Every new value makes a new label set, which is a new alert: the `for` timer restarts and notifications repeat.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Metrics, Time Series And A Tiny Time-Series Database](01-metrics-time-series-and-a-tiny-tsdb.md) · [Recording Rules, Alert Rules And Alert Routing](02-rules-and-alert-routing.md)
