# Observability: One-Page Summary

## Key facts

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

## Pitfalls

- Alerting on averages or on every error instead of on SLO burn.
- Logs without a correlation id, so one request cannot be followed.
- High-cardinality metric labels (user id, URL with ids) that explode storage.
- Logging secrets, tokens or personal data.
- Dashboards nobody looks at and alerts nobody acts on.
- Averaging percentiles across servers or time.
- Buckets that do not include the SLO threshold, or whose top edge is too low.
- Counting sampled traces as if they were all the traffic.

## Self-check

- **Which question does each pillar (logs, metrics, traces) answer best?** Logs: what happened in detail; metrics: how the system behaves in aggregate; traces: where a request spent time across services.
- **Why are averages misleading for latency?** They hide the slow tail; most users can be fast while a few suffer, and at scale each request touches many components so tail latency affects many users.
- **What is context propagation, and what breaks without it?** Passing the trace id and parent span id along with each call so every service attaches its spans to the same trace; without it, a trace breaks into unconnected fragments.
- **Define SLI, SLO, SLA and error budget.** SLI: a measured quality indicator; SLO: the target for it over a window; SLA: a contract with penalties; error budget: the allowed failure, `1 - SLO`.
- **What does a burn rate of 1 mean? Of 14.4?** Consuming the budget at exactly the rate that would use it up at the end of the window; 14.4 drains a 30-day budget in about two days.
- **Why alert on symptoms rather than causes?** Symptoms are what users feel and need action; many causes (high CPU) are harmless on their own and generate noisy pages.
- **Why is the average of two p99 values not the p99 of the combined traffic?** A percentile depends on the whole set of values and how many each server contributed; that information is gone.
- **Why can bucket counts be merged when percentiles cannot?** Counts simply add when the boundaries match; the percentile is then estimated from the total.
- **What does a percentile equal to the top bucket boundary tell you?** Only that the true value is at least about that large; it fell in the overflow bucket.
- **Compare head and tail sampling.** Head decides at the start, is cheap but blind to outcomes; tail decides after completion, can keep errors and slow requests, but must buffer spans.
- **Why must sampled traces be weighted before counting?** Interesting traces were kept with a higher probability, so unweighted counts over-represent them.
- **Why does a multi-window alert use both a long and a short window?** The long window shows the problem is significant; the short one shows it is still happening.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Observability](01-observability-logs-metrics-traces-slos.md) · [Percentiles, Sampling, Burn-Rate Alerts and Debugging a Slow Request](02-percentiles-sampling-alerting-and-incidents.md)
