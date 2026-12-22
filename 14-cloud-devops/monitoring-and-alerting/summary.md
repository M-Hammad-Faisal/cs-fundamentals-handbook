# Monitoring And Alerting: One-Page Summary

## Key facts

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

## Pitfalls

- Graphing a raw counter instead of its rate.
- Using `rate` on a gauge: every dip is read as a restart.
- Summing before rating.
- No `for`, so every blip pages.
- A very long `for`, so a short but serious outage never fires.
- No alert for missing data or a dead scraper.

## Self-check

- **What is the difference between pull and push collection?** In pull, the server fetches from targets on a schedule; in push, programs send to the server.
- **What identifies a time series?** The metric name plus the whole set of label values.
- **Why does a counter need `rate`?** Its raw value is a running total; the useful figure is how fast it grows.
- **How is a counter reset detected, and what is lost?** A value lower than the one before it; increments between the last scrape and the restart are lost.
- **Why rate before summing?** Otherwise one instance restarting looks like a fall in the total and the reset handling is wrong.
- **What does `le="0.3"` count?** All observations of 0.3 or less, including those in smaller buckets.
- **What is a recording rule for?** To precompute a query on a schedule and store it, so it is cheap and defined once.
- **Name the states of an alert.** Inactive, pending, firing and resolved.
- **What does `for` cost and what does it buy?** It costs detection time and buys fewer false pages.
- **Why does a threshold alert stay silent when a service dies?** There are no samples, so there is nothing to compare with the threshold.
- **What is the difference between inhibition and a silence?** Inhibition mutes one alert automatically while another fires; a silence is set by a person for a time.
- **What does grouping do?** Combines alerts sharing chosen labels into one notification.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Metrics, Time Series And A Tiny Time-Series Database](01-metrics-time-series-and-a-tiny-tsdb.md) · [Recording Rules, Alert Rules And Alert Routing](02-rules-and-alert-routing.md)
