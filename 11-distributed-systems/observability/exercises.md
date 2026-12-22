# Observability: Exercises

These problems go with the [Observability lesson](README.md). Try each one before opening its solution.

## Problems

### Observability

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import contextvars, io, itertools, json, logging
import bisect
from collections import defaultdict
import contextvars

request_id = contextvars.ContextVar("request_id", default="-")
request_counter = itertools.count(1)

class JsonFormatter(logging.Formatter):
    def format(self, record):
        entry = {"level": record.levelname, "msg": record.getMessage(), "request_id": request_id.get(), **getattr(record, "fields", {})}
        return json.dumps(entry, sort_keys=True)

stream = io.StringIO()
handler = logging.StreamHandler(stream)
handler.setFormatter(JsonFormatter())
log = logging.getLogger("checkout")
log.handlers, log.propagate = [handler], False
log.setLevel(logging.INFO)

def handle_request(user, amount):
    request_id.set(f"req-{next(request_counter)}")                    # a fresh id per request (real systems use a random id or accept one from the caller)
    log.info("payment started", extra={"fields": {"user": user, "amount": amount}})
    if amount > 100:
        log.error("payment rejected", extra={"fields": {"user": user, "reason": "limit"}})
    else:
        log.info("payment ok", extra={"fields": {"user": user}})

handle_request("ada", 40)
handle_request("bob", 500)
lines = [json.loads(l) for l in stream.getvalue().splitlines()]
# 4 log lines; 2 different request ids
# ['payment rejected'] {True}

class Metrics:
    def __init__(self):
        self.counters = defaultdict(int)
        self.gauges = {}
        self.histograms = defaultdict(list)
    def inc(self, name, by=1, **labels):
        self.counters[(name, tuple(sorted(labels.items())))] += by
    def set_gauge(self, name, value):
        self.gauges[name] = value
    def observe(self, name, value):
        self.histograms[name].append(value)

def percentile(values, p):
    """Nearest-rank percentile: the smallest value that at least p percent of observations do not exceed."""
    ordered = sorted(values)
    rank = max(1, -(-len(ordered) * p // 100))              # ceiling division
    return ordered[int(rank) - 1]

m = Metrics()
for ms in [20] * 90 + [25] * 6 + [900, 1000, 1100, 1200]:    # 100 requests: mostly fast, a slow tail of four
    m.observe("latency_ms", ms)
    m.inc("requests_total", status="200")
m.inc("requests_total", by=3, status="500")
m.set_gauge("queue_length", 12)

lat = m.histograms["latency_ms"]
# mean = 62 ms | p50 = 20 | p95 = 25 | p99 = 1100 | max = 1200
# requests: {('requests_total', (('status', '200'),)): 100, ('requests_total', (('status', '500'),)): 3}

current_span = contextvars.ContextVar("current_span", default=None)
clock = [0.0]                                              # a fake clock so the demo is deterministic
spans = []

class Span:
    def __init__(self, name, trace_id=None):
        parent = current_span.get()
        self.name = name
        self.trace_id = trace_id or (parent.trace_id if parent else "trace-1")
        self.parent = parent
        self.depth = parent.depth + 1 if parent else 0
    def __enter__(self):
        self.start, self.token = clock[0], current_span.set(self)
        return self
    def __exit__(self, *exc):
        self.end = clock[0]
        current_span.reset(self.token)
        spans.append(self)

def work(ms):
    clock[0] += ms

def database():
    with Span("db.query"):
        work(30)

def inventory_service(headers):
    with Span("inventory.check", trace_id=headers["trace_id"]):   # continues the caller's trace via the header
        work(5)
        database()

def order_service():
    with Span("order.create"):
        work(10)
        inventory_service({"trace_id": current_span.get().trace_id})   # propagate the context on the "network" call
        work(5)

with Span("gateway.request"):
    work(2)
    order_service()
    work(3)

for s in sorted(spans, key=lambda s: s.start):
    print(f"{'  ' * s.depth}{s.name:<{22 - 2 * s.depth}} {s.end - s.start:>5.0f} ms   (starts at {s.start:.0f})")
# gateway.request           55 ms   (starts at 0)
#   order.create            50 ms   (starts at 2)
#     inventory.check       35 ms   (starts at 12)
#       db.query            30 ms   (starts at 17)
# all spans share one trace: {'trace-1'}

def error_budget(slo: float, window_days: int, requests_per_day: int):
    budget_fraction = 1 - slo
    minutes = window_days * 24 * 60 * budget_fraction
    bad_requests = window_days * requests_per_day * budget_fraction
    return round(minutes, 1), round(bad_requests)

for slo in (0.99, 0.999, 0.9999):
    minutes, bad = error_budget(slo, 30, 1_000_000)
    print(f"SLO {slo:.2%}: {minutes:>6} minutes of full outage per 30 days, or {bad:>6} failed requests out of 30,000,000")
# SLO 99.00%:  432.0 minutes of full outage per 30 days, or 300000 failed requests out of 30,000,000
# SLO 99.90%:   43.2 minutes of full outage per 30 days, or  30000 failed requests out of 30,000,000
# SLO 99.99%:    4.3 minutes of full outage per 30 days, or   3000 failed requests out of 30,000,000

def burn_rate(error_ratio: float, slo: float) -> float:
    return error_ratio / (1 - slo)

def should_page(short_window_errors: float, long_window_errors: float, slo=0.999, threshold=14.4) -> bool:
    """Page only if BOTH a short window (still happening) and a long window (significant) burn fast."""
    return burn_rate(short_window_errors, slo) >= threshold and burn_rate(long_window_errors, slo) >= threshold

# 14.4
# True False False
```

</details>

1. Add a `p90` line to the latency output. Which of mean, p50, p90, p95 and p99 would you alert on, and why?
2. Compute the chance that a request making 20 independent backend calls hits at least one p99 slow call.
3. Extend `Span` to record an `error` flag when the `with` block raises, and show it in the printout.
4. A service handles 5 million requests a month with a 99.95 percent SLO. How many failed requests may it have? How many minutes of total outage?
5. Make `handle_request` log the amount only when it is under 100 and redact it otherwise. Why?
6. Explain why you cannot average the p99 latencies of three servers to get the overall p99.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(percentile(lat, 90))
   # 20
   ```
   Alert on a high percentile of a user-facing SLI (for example p99 or the SLO burn rate); the mean hides the tail and the median hides it too.
2. ```python no-run
   print(round(1 - 0.99 ** 20, 3))
   # 0.182
   ```
3. ```python no-run
   class Span2(Span):
       def __exit__(self, exc_type, exc, tb):
           self.error = exc_type is not None
           super().__exit__(exc_type, exc, tb)
   try:
       with Span2("flaky.call") as sp:
           raise ValueError("boom")
   except ValueError:
       print(sp.error)
   # True
   ```
4. ```python no-run
   print(round(5_000_000 * (1 - 0.9995)), round(30 * 24 * 60 * (1 - 0.9995), 1))
   # 2500 21.6
   ```
   2,500 failed requests, or about 21.6 minutes of full outage in a 30-day month.
5. Logging a sensitive or high-cardinality value everywhere is a privacy and cost risk; redacting at the logging call keeps useful fields while preventing leaks. (Apply the rule at the source rather than trusting a downstream filter.)
6. A percentile depends on the whole distribution and on how many requests each server handled; the 99th percentile of the combined data can be very different from the average of the individual p99s, even one weighted by request count. Merge the histograms (bucket counts) and compute the percentile from the merged histogram.

</details>

### Percentiles, Sampling, Burn-Rate Alerts and Debugging a Slow Request

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import bisect
import hashlib

def percentile(values, p):
    """Nearest-rank percentile: smallest value that at least p percent of values do not exceed."""
    ordered = sorted(values)
    rank = max(1, -(-len(ordered) * p // 100))              # ceiling division
    return ordered[int(rank) - 1]

busy = [10] * 9800 + [50] * 200                             # 10,000 requests, healthy server
quiet = [10] * 90 + [2000] * 10                             # 100 requests, sick server

p99s = [percentile(busy, 99), percentile(quiet, 99)]
# per-server p99: [50, 2000] | their average: 1025.0
# true p99 of all requests: 50
# true p99.95 of all requests: 2000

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
# exact p50, p99: 20 300
for bounds in ([100, 1000], [25, 50, 100, 250, 500, 1000], [25, 100, 250, 300, 325, 500]):
    h = build(bounds, latencies)
    print(f"{str(bounds):<32} p50 = {h.quantile(0.5):6.1f}  p99 = {h.quantile(0.99):6.1f}")
# [100, 1000]                      p50 =   53.2  p99 =  850.0
# [25, 50, 100, 250, 500, 1000]    p50 =   25.0  p99 =  458.3
# [25, 100, 250, 300, 325, 500]    p50 =   25.0  p99 =  300.0

merged = build([100, 1000], latencies[:500]).merge(build([100, 1000], latencies[500:]))
# True
# 250.0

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
# head: kept 97, errors 0/20, slow 1/10
# tail: kept 126, errors 20/20, slow 10/10

naive = sum(t[1] for t in tail) / len(tail)
weights = [1 if (t[1] or t[2]) else 100 for t in tail]        # ordinary traces stand for 100 each
weighted = sum(w for t, w in zip(tail, weights) if t[1]) / sum(weights)
# true error rate 0.20% | naive from sample 15.9% | weighted 0.21%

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

for long_hours, rate in ((1, 14.4), (6, 6), (72, 1)):
    spent = rate * long_hours / (30 * 24)
    print(f"burn {rate:>4} for {long_hours:>2} h spends {spent:.0%} of a 30 day budget")
# burn 14.4 for  1 h spends 2% of a 30 day budget
# burn    6 for  6 h spends 5% of a 30 day budget
# burn    1 for 72 h spends 10% of a 30 day budget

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
# ['GET /checkout', 'auth.verify', 'cart.load', 'db.query cart', 'price.items', 'db.query price', 'db.query price', 'db.query price', 'db.query price', 'db.query price']

timeline = {"fault starts": 0, "alert fires": 9, "acknowledged": 14, "mitigated": 41, "root cause fixed": 190}
# time to detect  : 9 min
# time to mitigate: 41 min
# budget used     : 24% (25% of requests failing, 99.9% SLO)
```

</details>

1. Server A handles 990 requests in 10 ms. Server B handles 10 requests in 900 ms. Compute each p50, their average and the true p50.
2. With bounds `[25, 100, 250, 300, 325, 500]`, what fraction of `latencies` can be counted exactly as "300 ms or less"? Compute it from the bucket counts.
3. Change the tail sampler to keep 5 percent of ordinary traces. How many are kept, and what weight should an ordinary trace now have?
4. For a constant 2 percent error ratio and a 99.9 percent SLO, after how many minutes does the `[60, 5]` alert fire?
5. Remove span `k` and end `f` and `a` 50 ms earlier. What are the new total and `price.items` self time?
6. Using the incident timeline, how much of the budget would have been saved if mitigation had taken 20 minutes?

<details>
<summary>Solutions</summary>

1. ```python no-run
   a, b = [10] * 990, [900] * 10
   print(percentile(a, 50), percentile(b, 50), (percentile(a, 50) + percentile(b, 50)) / 2, percentile(a + b, 50))
   # 10 900 455.0 10
   ```
2. ```python no-run
   h = build([25, 100, 250, 300, 325, 500], latencies)
   print(sum(h.counts[:h.bounds.index(300) + 1]) / sum(h.counts))
   # 0.99
   ```
3. ```python no-run
   tail5 = [t for t in traces if t[1] or t[2] or keep_by_id(t[0], 0.05)]
   print(len(tail5), 1 / 0.05)
   # 513 20.0
   ```
4. ```python no-run
   steady = [0.0] * 60 + [0.02] * 120
   print(firing_minutes(steady, [60, 5])[0] - 60 + 1)
   # 44
   ```
   The 60 minute window is the slow one: it needs `60 * 14.4 * 0.001 / 0.02 = 43.2` minutes of errors, so it fires during the 44th.
5. ```python no-run
   del SPANS["k"]
   SPANS["f"] = ("a", "price.items", 135, 405)
   SPANS["a"] = (None, "GET /checkout", 0, 430)
   print(SPANS["a"][3] - SPANS["a"][2], self_time("f"))
   # 430 30
   ```
6. ```python no-run
   print(f"{(41 - 20) * 0.25 / (30 * 24 * 60 * 0.001):.0%}")
   # 12%
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Observability](01-observability-logs-metrics-traces-slos.md) · [Percentiles, Sampling, Burn-Rate Alerts and Debugging a Slow Request](02-percentiles-sampling-alerting-and-incidents.md)
