# Recording Rules, Alert Rules And Alert Routing

**Prerequisites:** [Metrics, time series and a tiny database](01-metrics-time-series-and-a-tiny-tsdb.md), [burn-rate alerts and incidents](../../11-distributed-systems/observability/02-percentiles-sampling-alerting-and-incidents.md). **You will learn:** how **recording rules** precompute queries, how an **alert rule** moves from inactive to pending to firing, why `for` and missing-data rules matter, and how **routing, grouping, inhibition and silences** decide who is woken up. You will build a rule evaluator and a router.

## 1. In plain words

A smoke detector watches all the time. It should not scream at one puff from the toaster, it should scream when smoke persists, and the message should reach someone who can act. Alerting has the same three parts: a **condition**, a **patience** and a **delivery route**. Which conditions are worth paging for (symptoms, error budgets, burn rates) is covered in the [observability topic](../../11-distributed-systems/observability/README.md). This lesson is about the machinery.

## 2. A small store to evaluate against

To keep this page self-contained, series are stored by name and labels, and each holds `{time: value}`.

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
```

Now a made-up workload: two services, scraped every 30 seconds. `checkout` starts failing at minute 3, has a one-sample blip in `search`, and recovers at minute 9.

```python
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
print(len(store.series), "series,", len(store.series[next(iter(store.series))]), "samples each")
# 4 series, 25 samples each
```

## 3. Recording rules

A **recording rule** runs a query on a schedule and saves the answer as a new series. Dashboards and alerts then read one cheap series instead of recomputing a heavy query, and everyone uses the same definition. A common naming style is `level:metric:operation`.

```python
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
```

Time 0 has no result: a rate needs two samples.

## 4. Alert rules and their states

An alert rule is a query plus a threshold, evaluated repeatedly. Each matching series gets its own alert.

| State | Meaning |
|-------|---------|
| **inactive** | the condition is false |
| **pending** | true, but not yet for as long as `for` requires |
| **firing** | true for long enough: a notification is sent |
| **resolved** | was firing, condition now false |

```python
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
```

With `for=0` the one-sample blip in `search` pages somebody. With `for=90` it does not, at the price of hearing about the real failure 90 seconds later. That is the whole trade: **patience buys quiet and costs detection time.**

`for` needs the condition to be true at **every** evaluation. A value that bobs around the threshold restarts the timer each time and may never fire, or fires and resolves repeatedly (**flapping**). `keep_firing_for` (the name Prometheus uses) keeps it firing through short dips.

```python
flappy = Store()
for tick, value in enumerate([0.05, 0.05, 0.01, 0.05, 0.05, 0.01, 0.05, 0.05, 0.01, 0.01, 0.01, 0.01]):
    flappy.add(tick * 30, "ratio", value, service="cart")

for keep in (0, 90):
    rule = AlertRule("Flappy", "ratio", 0.02, 30, {}, keep_firing_for=keep)
    events = [(e[0], e[1]) for tick in range(12) for e in rule.evaluate(flappy, tick * 30)]
    print(f"keep={keep:>2}s", events)
# keep= 0s [(30, 'firing'), (60, 'resolved'), (120, 'firing'), (150, 'resolved'), (210, 'firing'), (240, 'resolved')]
# keep=90s [(30, 'firing'), (300, 'resolved')]
```

## 5. Missing data is not good news

If a service stops reporting, `error_ratio > 0.02` has nothing to compare and stays silent. Alert on absence too, using `up` from the scraper or an "expected but not present" check.

```python
def absent(store, metric, t, expected):
    seen = {labels["service"] for labels, _ in store.at(metric, t)}
    return sorted(set(expected) - seen)

print(absent(store, "service:error_ratio:rate1m", 600, ["checkout", "search", "billing"]))
# ['billing']
```

The list of what you **expect** must come from somewhere other than the metrics, or a service that never reported is invisible. Also ask what watches the watcher: a common trick is an alert that is **always firing**, sent to an outside service that complains if it stops arriving.

## 6. Routing: who gets told

An alert carries labels. A **router** (Alertmanager in the Prometheus world) walks a tree of rules to choose a **receiver**. A child route narrows its parent. In this model the first matching child wins; Alertmanager does the same by default, but a route with `continue: true` lets later siblings match too.

```python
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
```

Every tree needs a default receiver, so that nothing is dropped silently.

## 7. Grouping, inhibition, silences

One broken database can make fifty instances fire. Three tools cut the noise:

| Tool | What it does | Example |
|------|-------------|---------|
| **Grouping** | one notification for alerts sharing chosen labels | one message listing 50 instances |
| **Inhibition** | while A fires, mute B | cluster unreachable mutes its per-service alerts |
| **Silence** | a person mutes matching alerts for a set time | planned maintenance |

Repeated notifications for the same unchanged group are also suppressed until a repeat interval passes (**deduplication**).

```python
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
print("with inhibition and a silence:")
# with inhibition and a silence:
inhibit = [({"alertname": "ClusterDown"}, {"alertname": "HighLatency"})]
silence = [({"cluster": "eu"}, 50, 200)]
print(notify(alerts, t=100, silences=silence, inhibitions=inhibit))
# [('platform-pager', 'ClusterDown', 'us', ['-'])]
print(notify(alerts, t=250, silences=silence, inhibitions=inhibit)[1])
# ('platform-pager', 'HighLatency', 'eu', ['web1', 'web2', 'web3'])
```

Silences **expire**. A silence with no end is a deleted alert that nobody remembers.

## 8. What changes in real systems

Real rule files are YAML. The shape, for illustration only (not run here):

```yaml
groups:
  - name: checkout
    rules:
      - record: service:error_ratio:rate5m
        expr: sum by (service) (rate(requests_total{status="error"}[5m]))
          / sum by (service) (rate(requests_total[5m]))
      - alert: HighErrorRatio
        expr: service:error_ratio:rate5m > 0.02
        for: 5m
        labels: { severity: page }
        annotations: { runbook: "link to the runbook" }
```

Rule evaluation and notification are usually separate processes, both run in more than one copy, with the router deduplicating. Keep rule files in version control and test them with recorded sample data, as you would any code.

## 9. Common mistakes

- No `for`, so every blip pages.
- A very long `for`, so a short but serious outage never fires.
- No alert for missing data or a dead scraper.
- Labels that change while an alert is active (such as the current value), which creates a new alert each time. Put values in annotations.
- No default route.
- Grouping so wide that a new problem hides inside an old message.
- Permanent silences.
- Alerts with no runbook and no owner.

## 10. Two real-world examples

**Example 1: The quiet outage.** A service crashed at night. Its error-ratio alert never fired because there were no requests and no samples. Adding an alert on `up` and on absent data would have caught it within minutes.

**Example 2: Two hundred pages.** A network fault made every service fire at once, and the on-call engineer could not find the cause in the flood. Grouping by cluster and inhibiting service alerts while the network alert fired reduced it to a few messages.

## 11. Practice

1. Use `run` with `hold=150`. When does checkout fire, and why that time?
2. Raise the threshold to 0.2 with `for=0`. What fires?
3. Add a route sending `team="data"` alerts to `data-pager`, ahead of the other rules, and test it.
4. Group the five alerts by `("cluster",)` only. How many notifications result?
5. Write `burn_rate_alert(long_ratio, short_ratio, slo=0.999, factor=14.4)` returning True only when both burn too fast, and test it with 0.02 and 0.02, then 0.02 and 0.001.
6. Explain what happens if the alert labels include the current error ratio.

<details>
<summary>Solutions</summary>

1. ```python
   print(run(AlertRule("H", "service:error_ratio:rate1m", 0.02, 150, {})))
   # [(330, 'firing', 'checkout'), (570, 'resolved', 'checkout')]
   ```
   The condition first becomes true at 180 and must hold for 150 seconds, so it fires at 330.
2. ```python
   print(run(AlertRule("H", "service:error_ratio:rate1m", 0.2, 0, {})))
   # []
   ```
   The ratio never exceeds 0.1, so nothing fires.
3. ```python
   ROUTES["routes"].insert(0, {"match": {"team": "data"}, "receiver": "data-pager"})
   print(route({"team": "data", "service": "checkout", "severity": "page"}))
   # data-pager
   ```
4. ```python
   print(len(notify(alerts, t=300, group_by=("cluster",))))
   # 2
   ```
   Two, one per cluster.
5. ```python
   def burn_rate_alert(long_ratio, short_ratio, slo=0.999, factor=14.4):
       limit = factor * (1 - slo)
       return long_ratio > limit and short_ratio > limit
   print(burn_rate_alert(0.02, 0.02), burn_rate_alert(0.02, 0.001))
   # True False
   ```
6. Every new value makes a new label set, which is a new alert: the `for` timer restarts and notifications repeat.

</details>

## 12. Check yourself

1. What is a recording rule for?
2. Name the states of an alert.
3. What does `for` cost and what does it buy?
4. Why does a threshold alert stay silent when a service dies?
5. What is the difference between inhibition and a silence?
6. What does grouping do?
7. Why does a routing tree need a default receiver?
8. What is flapping and one way to damp it?

<details>
<summary>Answers</summary>

1. To precompute a query on a schedule and store it, so it is cheap and defined once.
2. Inactive, pending, firing and resolved.
3. It costs detection time and buys fewer false pages.
4. There are no samples, so there is nothing to compare with the threshold.
5. Inhibition mutes one alert automatically while another fires; a silence is set by a person for a time.
6. Combines alerts sharing chosen labels into one notification.
7. So that an alert matching no rule is still delivered.
8. An alert switching repeatedly between firing and resolved; keep it firing for a while, or use separate on and off thresholds.

</details>

[Back to Cloud And DevOps](../README.md)
