# Monitoring And Alerting

How a running system is measured and how the right person is told when it goes wrong: the pull model, time series, rates, histograms, rules and routing.

## Detailed lessons

- [Metrics, time series and a tiny database](01-metrics-time-series-and-a-tiny-tsdb.md): scraping, labels, counters and rate, histogram quantiles, a small time-series database
- [Recording rules, alert rules and routing](02-rules-and-alert-routing.md): a rule evaluator with `for`, missing data, routing trees, grouping, inhibition and silences

The rest of this page is the concept overview and quick reference.

## 1. The idea

A hospital monitor records your pulse all night, draws it as a line and beeps only when something needs a nurse. Server monitoring is the same loop: **collect** numbers, **store** them with timestamps, **evaluate** rules, **notify** a person.

| Step | Job |
|------|-----|
| Expose | each program publishes its current numbers |
| Scrape | the monitoring server fetches them on an interval |
| Store | a time-series database keeps `(time, value)` points |
| Evaluate | recording and alert rules run on a schedule |
| Route | alerts are grouped and sent to a receiver |

What to measure, service level objectives, burn rates and how to handle an incident are taught in [observability](../../11-distributed-systems/observability/README.md). This topic is about the machinery that does the measuring and the telling.

## 2. Pull and push

In the **pull** model (used by Prometheus) the server knows its targets and fetches from them. A failed fetch is itself information, recorded as `up = 0`. In the **push** model programs send their numbers, which suits short-lived jobs that may finish before anyone visits.

## 3. Series, labels and cardinality

A **time series** is a metric name plus a full set of **labels**, such as `requests_total{service="cart",status="500"}`. Each different label combination is another series, so the count multiplies.

```python
routes, statuses, instances = 30, 5, 10
print(routes * statuses * instances, "series")
# 1500 series
print(routes * statuses * instances * 50_000, "series if a user id with 50,000 values is added")
# 75000000 series if a user id with 50,000 values is added
```

Keep label values bounded.

## 4. Counters, gauges and rate

A **counter** only increases until the process restarts. Read its **rate**, not its value, and treat a drop as a restart. A **gauge** moves both ways and is read directly.

```python
samples = [100, 160, 220, 30, 90]                          # one every 15 s, restart after 220
grown = sum(b - a if b >= a else b for a, b in zip(samples, samples[1:]))
print(grown, grown / 60, "per second")
# 210 3.5 per second
```

Rate each series first and add afterwards.

## 5. Histograms

A histogram is a set of counters, one per **bucket**, each counting observations at or below its bound `le`. Because counts add, you can combine servers and then estimate a percentile. You cannot average percentiles.

```python
buckets = [(0.1, 70), (0.3, 90), (1.0, 99), (float("inf"), 100)]     # cumulative counts
slow = 1 - buckets[1][1] / buckets[-1][1]
print(f"{slow:.0%} of requests took longer than 0.3 s")
# 10% of requests took longer than 0.3 s
```

A bucket edge at your latency target makes this figure exact.

## 6. Rules

A **recording rule** stores the result of a query as a new series. An **alert rule** adds a threshold and a patience, `for`:

| State | Meaning |
|-------|---------|
| inactive | condition false |
| pending | true, waiting out `for` |
| firing | true long enough, notify |
| resolved | no longer true |

```python
readings = [0, 1, 0, 1, 1, 1, 1]                           # is the condition true at each evaluation?
def first_firing(readings, needed):
    run = 0
    for i, true in enumerate(readings):
        run = run + 1 if true else 0
        if run >= needed:
            return i

print(first_firing(readings, 1), first_firing(readings, 3))
# 1 5
```

Also alert on **absence**: a dead service sends no bad numbers at all.

## 7. Routing

| Feature | Purpose |
|---------|---------|
| Routing tree | pick a receiver from the alert's labels |
| Grouping | one message for related alerts |
| Deduplication | do not repeat an unchanged message too often |
| Inhibition | a bigger alert mutes the smaller ones it explains |
| Silence | a person mutes alerts for a limited time |

Send pages only for things a human must act on now; send the rest to a ticket or a dashboard.

## 8. Where it appears in real systems

| Tool | Role |
|------|------|
| Prometheus | scrapes, stores and evaluates rules |
| Alertmanager | routes, groups and silences |
| Grafana | dashboards |
| OpenTelemetry | a common way to produce telemetry |
| Cloud provider monitoring services | the same ideas, managed for you |

Scaling decisions read the same metrics: see [autoscaling and disaster recovery](../autoscaling-and-disaster-recovery/README.md).

## 9. One failure, end to end

A new version of a shop's checkout service starts rejecting some payments. This is how the pieces above work together.

| Time | What happens |
|------|--------------|
| 0 s | the error counter starts rising faster; nothing is visible to people yet |
| next scrape | the server stores the new counter value |
| next rule run | the recorded error ratio goes above the threshold: **pending** |
| after `for` | the alert is **firing** and reaches the router |
| routing | labels `service=checkout, severity=page` select the pager; related alerts are grouped |
| response | the person rolls back, the ratio falls, the alert **resolves** |

Detection time is roughly the sum of the scrape interval, the rate window, the evaluation interval and `for`. Shortening any of them means faster notice and more noise. The worst case is what you should quote, not the lucky one.

## 10. Common mistakes

- Graphing raw counters.
- Unbounded label values such as user ids.
- Alerting on causes (CPU) instead of symptoms (failed requests).
- No alert when data disappears or a scrape fails.
- Pages with no action, owner or runbook.
- A monitoring system that shares every failure with the thing it watches.
- Changing rules by hand without version control or tests.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is the pull model? | The monitoring server fetches metrics from targets on a schedule; a failed fetch shows as `up = 0`. |
| What identifies a time series? | The metric name plus all its label values. |
| Why is high cardinality dangerous? | Series counts multiply across labels and each series costs memory. |
| How do you read a counter? | As a rate over a window, treating any drop as a restart. |
| What does a histogram bucket `le="0.3"` hold? | The cumulative count of observations at or below 0.3. |
| What is a recording rule? | A query run on a schedule and saved as a new series. |
| What does `for` do in an alert rule? | Requires the condition to stay true that long before firing. |
| How do you catch a dead service? | Alert on `up = 0` or on expected series being absent. |
| Grouping, inhibition or silence? | Combine related alerts; mute alerts explained by another; mute by hand for a set time. |

## Sources

- [Prometheus: overview](https://prometheus.io/docs/introduction/overview/): pull model and push gateway
- [Prometheus: jobs and instances](https://prometheus.io/docs/concepts/jobs_instances/): the up series
- [Prometheus: when to use the Pushgateway](https://prometheus.io/docs/practices/pushing/): batch jobs
- [Prometheus: metric and label naming](https://prometheus.io/docs/practices/naming/): label cardinality
- [Prometheus: query functions](https://prometheus.io/docs/prometheus/latest/querying/functions/): counter resets, extrapolation, histogram_quantile
- [Prometheus: recording rules](https://prometheus.io/docs/practices/rules/): naming style
- [Prometheus: alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/): for, pending, keep_firing_for
- [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/): grouping, inhibition, silences
- [Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/): routing and continue
- [OpenTelemetry: overview](https://opentelemetry.io/docs/what-is-opentelemetry/): producing telemetry
- [Grafana: fundamentals](https://grafana.com/docs/grafana/latest/fundamentals/): dashboards
- [Google SRE: monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/): symptoms versus causes
- [Google SRE Workbook: alerting on SLOs](https://sre.google/workbook/alerting-on-slos/): the 14.4 burn-rate factor

Back to the [part overview](../README.md).
