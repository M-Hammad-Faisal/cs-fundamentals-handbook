# Observability

How to see what a running system is doing: logs, metrics, traces, reliability targets, alerts and the habits for finding and fixing problems.

## Detailed lessons

- [Logs, metrics, traces and SLOs](01-observability-logs-metrics-traces-slos.md): structured logs, metric types, span trees, error budgets
- [Percentiles, sampling, alerts and incidents](02-percentiles-sampling-alerting-and-incidents.md): histogram pitfalls, head and tail sampling, burn-rate alerts, critical paths, incident response

The rest of this page is the concept overview and quick reference.

## 1. The idea

A car's driver cannot watch the engine, so there is a dashboard, warning lights and, at the garage, a diagnostic record. A distributed system is the same: you cannot attach a debugger to a hundred machines, so each program must **emit** enough to explain itself. **Monitoring** tells you that something is wrong; **observability** lets you ask why, including questions you did not plan for.

## 2. The three signals

| Signal | Is | Answers | Weakness |
|--------|----|---------|----------|
| **Log** | a record of one event | what happened to this request? | large and costly in volume |
| **Metric** | a number over time | how is the system doing overall? | no individual detail |
| **Trace** | a tree of timed steps for one request | where did the time go? | usually only a sample is kept |

They work best when linked: a **trace id** written into every log line lets you jump from a slow trace to its logs.

```python
import json

lines = [
    '{"trace": "t1", "service": "gateway", "msg": "start"}',
    '{"trace": "t2", "service": "gateway", "msg": "start"}',
    '{"trace": "t1", "service": "payments", "msg": "card declined"}',
]
for entry in map(json.loads, lines):
    if entry["trace"] == "t1":
        print(entry["service"], "|", entry["msg"])
# gateway | start
# payments | card declined
```

### Traces and context propagation

A **span** is one timed step; spans sharing a trace id form a tree. For that to work across services, each call must pass the ids on (usually in a request header, such as W3C `traceparent`). This is **context propagation**.

```python
def call_service(name, headers):
    return f"{name} saw trace {headers['trace_id']} (parent {headers['parent']})"

headers = {"trace_id": "t1", "parent": "gateway"}
print(call_service("orders", headers))
# orders saw trace t1 (parent gateway)
```

If one service forgets to forward the headers, everything after it starts a new, unconnected trace.

## 3. Metric types and percentiles

| Type | Behaviour | Example |
|------|-----------|---------|
| **Counter** | only increases (resets on restart) | requests served |
| **Gauge** | goes up and down | queue length |
| **Histogram** | counts values per bucket | request duration |

The **p99** is the value that 99 percent of observations do not exceed. Averages hide the slow ones:

```python
latencies = [20] * 98 + [2000] * 2
print(sum(latencies) / len(latencies), sorted(latencies)[49], sorted(latencies)[98])
# 59.6 20 2000
```

The mean is 59.6 ms, the median 20 ms and the p99 2000 ms. No request took anything like 59.6 ms. Percentiles from different servers cannot be averaged; merge histogram bucket counts instead.

Two common checklists for what to measure: **RED** for services (rate, errors, duration) and **USE** for resources (utilisation, saturation, errors).

## 4. SLI, SLO and error budget

| Term | Meaning | Example |
|------|---------|---------|
| **SLI** | what you measure | fraction of requests that succeed quickly |
| **SLO** | your target | 99.9% over 30 days |
| **SLA** | a promise to a customer with consequences | a refund below the agreed level |
| **Error budget** | failure you may spend, `1 - SLO` | 0.1% of requests |

```python
requests, slo, failed = 2_000_000, 0.999, 500
allowed = round(requests * (1 - slo))
print(allowed, f"{failed / allowed:.0%} of the budget used")
# 2000 25% of the budget used
```

The budget turns an argument ("is it reliable enough to ship?") into a number. 100 percent is not a sensible target: it leaves no room for change.

## 5. Alerting

Alert on **symptoms** users feel (errors, slowness), not on every possible cause. The **burn rate** says how fast the budget is going: `error ratio / (1 - SLO)`. Page when it is high over **both** a long window (it matters) and a short window (it is still happening). Every page should need a human to act now; the rest can be a ticket or a dashboard.

A good alert message says:

- what users are experiencing and how badly,
- since when,
- which dashboard and runbook to open first.

## 6. Sampling

Keeping every trace is expensive. **Head sampling** decides when a request starts: cheap, but it cannot know the request will fail. **Tail sampling** decides when it ends: it can keep errors and slow requests, but must buffer spans first. Sampled data needs weighting before you count anything from it.

## 7. From alert to fix

1. **Notice:** an alert or a report.
2. **Mitigate:** roll back, disable the feature, shed load. Stop the harm first.
3. **Narrow:** which route, region or version, and since when?
4. **Trace:** find the slow or failing step.
5. **Logs:** read why.
6. **Learn:** a blameless postmortem with actions and owners.

## 8. Where it appears in real systems

| Tool or standard | Role |
|------------------|------|
| OpenTelemetry | common way to produce traces, metrics and logs |
| Prometheus | collects and queries metrics |
| Grafana | dashboards |
| Jaeger, Tempo, Zipkin | store and show traces |
| Log stores such as Elasticsearch or Loki | search logs |

The same thinking applies inside one program: [exceptions, logging and testing](../../08-modern-python/exceptions-logging-testing/README.md). Clocks on different machines disagree, so be careful comparing timestamps ([failures and clocks](../foundations/README.md)).

## 9. Common mistakes

- Reporting only averages.
- Putting user ids or full URLs in metric labels, which creates a huge number of time series.
- Free-text logs with no request or trace id.
- Logging passwords, tokens or personal data.
- Forgetting to pass the trace context on an outgoing call or a queued message.
- Paging on CPU usage that users never notice.
- Investigating at length before rolling back the obvious change.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Which question does each pillar (logs, metrics, traces) answer best? | Logs: what happened in detail; metrics: how the system behaves in aggregate; traces: where a request spent time across services. |
| Why are averages misleading for latency? | They hide the slow tail; most users can be fast while a few suffer, and at scale each request touches many components so tail latency affects many users. |
| What is context propagation, and what breaks without it? | Passing the trace id and parent span id along with each call so every service attaches its spans to the same trace; without it, a trace breaks into unconnected fragments. |
| Define SLI, SLO, SLA and error budget. | SLI: a measured quality indicator; SLO: the target for it over a window; SLA: a contract with penalties; error budget: the allowed failure, `1 - SLO`. |
| What does a burn rate of 1 mean? Of 14.4? | Consuming the budget at exactly the rate that would use it up at the end of the window; 14.4 drains a 30-day budget in about two days. |
| Can you average p99 values? | No. Merge the histogram bucket counts and compute the percentile from the total. |
| Head versus tail sampling? | Head decides at the start and is cheap; tail decides at the end and can keep errors and slow requests, but must buffer spans. |
| Why use two windows in a burn-rate alert? | The long window shows the problem is significant; the short one shows it is still happening. |
| What is the first aim in an incident? | Reduce the harm to users (roll back, disable, shed load), then find the cause. |

## Sources

- [Google SRE book: monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/): the four golden signals
- [Google SRE book: service level objectives](https://sre.google/sre-book/service-level-objectives/): SLI, SLO and SLA
- [Google SRE Workbook: alerting on SLOs](https://sre.google/workbook/alerting-on-slos/): burn rates and alert windows
- [W3C Trace Context](https://www.w3.org/TR/trace-context/): the `traceparent` header
- [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/): signals, OTLP and backends
- [OpenTelemetry: sampling](https://opentelemetry.io/docs/concepts/sampling/): head and tail sampling
- [Tail sampling processor](https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/main/processor/tailsamplingprocessor/README.md?plain=1): all spans of a trace must reach one collector
- [Prometheus: histograms](https://prometheus.io/docs/practices/histograms/): cumulative buckets and interpolation
- [Prometheus: query functions](https://prometheus.io/docs/prometheus/latest/querying/functions/): quantiles in the highest bucket

Back to the [part overview](../README.md).
