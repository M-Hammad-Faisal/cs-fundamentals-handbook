# Functions, Events, Cold Starts And Concurrency

**Prerequisites:** [processes and threads](../../06-operating-systems/processes-threads/README.md), [containers](../../06-operating-systems/containers/README.md).

"Serverless" does not mean there are no servers. It means you do not choose, patch or count them. You hand the provider a **function**; it runs that function when an **event** arrives, adds copies when many arrive and removes them when none do. This lesson builds a small simulator of such a platform, so you can watch those decisions being made.

## 1. In plain words

Think of a taxi rank compared with owning a car. A car is yours all day, moving or parked, and you pay for it either way. At a rank you pay per ride, any number of people can ride at once if there are enough taxis, but if no taxi is waiting you must wait for one to drive over. That wait is the **cold start**.

| Word | Meaning |
|------|---------|
| Function (handler) | Your code: takes one event, does one job, returns |
| Event | A small record describing what happened: a web request, a new file, a queue message, a timer |
| Instance | One running copy of your function, with its own memory |
| Cold start | The extra time to create a new instance before it can handle its first event |
| Warm instance | An instance that already exists and is waiting for work |
| Concurrency | How many events are being handled at the same moment |

## 2. A function is just a function

A handler receives an event and returns a result. Everything else (listening on a port, starting workers, restarting after a crash) belongs to the platform.

```python
def thumbnail_handler(event):
    name = event["file"]
    width = event.get("width", 200)
    stem, _, ext = name.rpartition(".")
    return {"output": f"{stem}_{width}.{ext}"}

print(thumbnail_handler({"file": "cat.jpg"}))  # {'output': 'cat_200.jpg'}
print(thumbnail_handler({"file": "dog.png", "width": 64}))  # {'output': 'dog_64.png'}
```

Because the handler is a plain function, you can test it on your laptop with a dictionary. Keep it that way: read the event, call ordinary code, return. The platform-specific wrapper should be a few lines.

One **router** can pick a handler by event type, which shows what a platform's trigger configuration does for you:

```python
def signup_handler(event):
    return f"welcome mail queued for {event['user']}"

def nightly_handler(event):
    return f"report for {event['date']}"

triggers = {
    "file.created": thumbnail_handler,
    "user.signup": signup_handler,
    "timer.daily": nightly_handler,
}

events = [
    {"type": "user.signup", "user": "u17"},
    {"type": "timer.daily", "date": "2030-01-05"},
    {"type": "file.deleted", "file": "old.jpg"},
]
for e in events:
    handler = triggers.get(e["type"])
    print(e["type"], "->", handler(e) if handler else "no trigger, ignored")
# user.signup -> welcome mail queued for u17
# timer.daily -> report for 2030-01-05
# file.deleted -> no trigger, ignored
```

## 3. A platform simulator

The platform's core decision for each arriving event is short:

1. Is there an idle warm instance? Use it.
2. If not, may I create another one (below the concurrency limit)? Create it and pay the cold start.
3. If not, **throttle**: refuse the event (the caller retries, or a queue holds it).

Time is an integer number of milliseconds that we control, so every run gives the same answer. An instance that has been idle longer than `keep_alive` is thrown away. Real platforms have their own reclaim rules, which are usually not guaranteed and can change.

```python
class Platform:
    def __init__(self, init_ms, run_ms, keep_alive_ms, limit, warm=0):
        self.init_ms, self.run_ms = init_ms, run_ms
        self.keep_alive_ms, self.limit, self.warm = keep_alive_ms, limit, warm
        # each instance is the time at which it becomes free
        self.instances = [0] * warm
        self.cold = self.throttled = 0
        self.latencies = []
        self.peak = 0

    def _reap(self, now):
        keep = sorted(self.instances, reverse=True)
        self.instances = [free for i, free in enumerate(keep)
                          if i < self.warm or free + self.keep_alive_ms >= now]

    def invoke(self, now):
        self._reap(now)
        idle = [i for i, free in enumerate(self.instances) if free <= now]
        if idle:
            i = max(idle, key=lambda k: self.instances[k])   # most recently used
            delay = 0
        elif len(self.instances) < self.limit:
            self.instances.append(now)
            i, delay = len(self.instances) - 1, self.init_ms
            self.cold += 1
        else:
            self.throttled += 1
            return None
        self.instances[i] = now + delay + self.run_ms
        self.latencies.append(delay + self.run_ms)
        busy = sum(1 for free in self.instances if free > now)
        self.peak = max(self.peak, busy)
        return delay + self.run_ms

    def report(self):
        served = len(self.latencies)
        return (f"served={served} cold={self.cold} throttled={self.throttled} "
                f"peak={self.peak}")

p = Platform(init_ms=800, run_ms=100, keep_alive_ms=5_000, limit=10)
for t in [0, 1_000, 1_100, 2_000, 30_000]:
    print(f"t={t:>6}  latency={p.invoke(t)}")
# t=     0  latency=900
# t=  1000  latency=100
# t=  1100  latency=100
# t=  2000  latency=100
# t= 30000  latency=900
print(p.report())  # served=5 cold=2 throttled=0 peak=1
```

Read it line by line. The first event finds nothing, so it is cold (800 + 100). At 1000 the instance is free and warm. At 2000 it is warm again. At 30000 it has been idle far longer than 5 seconds, so it was discarded and the event is cold again.

## 4. Where cold starts come from

A cold start is the sum of several steps. Only some are yours to change.

| Step | What happens | Your lever |
|------|--------------|-----------|
| Allocate and boot an environment | A sandbox or small virtual machine is prepared | Little |
| Fetch your code package | The bigger it is, the longer it takes | Smaller package, fewer dependencies |
| Start the language runtime | Interpreter or virtual machine starts | Choice of language |
| Run your initialisation | Imports, configuration, opening clients | Do less; load lazily |

Code at module level runs once per instance, not once per event. That is useful (reuse an expensive client) and dangerous (state left over from the previous event).

```python
class Instance:
    def __init__(self):
        self.setups = 0
        self.client = None
        self.seen = []                      # survives between warm calls

    def handle(self, user):
        if self.client is None:             # lazy: built on first use only
            self.setups += 1
            self.client = "db-client"
        self.seen.append(user)              # bug: grows and leaks across users
        return len(self.seen)

warm = Instance()
print([warm.handle(u) for u in ["ana", "ben", "cy"]], "setups:", warm.setups)  # [1, 2, 3] setups: 1
print(Instance().handle("dee"))  # 1
```

The client was built once and reused: good. The list `seen` grew across three different users: if a later call returned it, one user would see another's data. Cache **resources** (clients, configuration, compiled patterns) at module level; keep **request data** in local variables.

## 5. Traffic shape decides how often you are cold

Cold starts do not depend mainly on how much traffic you have, but on how it is **spaced** and how often it **bursts**. Here is the same platform under three patterns.

```python
import random

def run(times, **settings):
    cfg = dict(init_ms=800, run_ms=100, keep_alive_ms=5_000, limit=100)
    cfg.update(settings)
    p = Platform(**cfg)
    for t in sorted(times):
        p.invoke(t)
    return p

def percentile(values, q):
    ordered = sorted(values)
    return ordered[min(len(ordered) - 1, int(q * len(ordered)))]

steady = [i * 500 for i in range(100)]
sparse = [i * 20_000 for i in range(100)]
rng = random.Random(7)
bursty = [burst * 60_000 + rng.randrange(50) for burst in range(5) for _ in range(20)]

for name, times in [("steady", steady), ("sparse", sparse), ("bursty", bursty)]:
    p = run(times)
    print(f"{name:<7} {p.report()}  "
          f"p50={percentile(p.latencies, 0.50)} p99={percentile(p.latencies, 0.99)}")
# steady  served=100 cold=2 throttled=0 peak=2  p50=100 p99=900
# sparse  served=100 cold=100 throttled=0 peak=1  p50=900 p99=900
# bursty  served=100 cold=100 throttled=0 peak=20  p50=900 p99=900
```

Steady traffic is cold only twice, at the very start: the second event arrives while the first instance is still initialising. Sparse traffic is cold **every single time**, although it is the smallest load. Bursty traffic needs 20 instances at once, and because the bursts are a minute apart, all 20 are cold in every burst. Always look at a high percentile (p99), not only the average: a few slow requests hide inside a good mean.

Two common ways to reduce this: keep instances alive longer (the provider decides), or pay to keep some **pre-warmed** (often called provisioned or minimum instances).

```python
for warm in [0, 5, 20]:
    p = run(bursty, warm=warm)
    mean = sum(p.latencies) / len(p.latencies)
    print(f"warm={warm:>2}  cold={p.cold:>3}  mean={mean:.0f} ms")
# warm= 0  cold=100  mean=900 ms
# warm= 5  cold= 75  mean=700 ms
# warm=20  cold=  0  mean=100 ms
```

Pre-warmed instances cost money while idle, which gives back part of the saving that made serverless attractive.

## 6. Concurrency

In this model (common for function platforms, though some allow several requests per instance) **one instance handles one event at a time**. So the number of instances you need is the number of events in flight. A useful estimate is Little's law:

`concurrency = arrival rate (per second) x average duration (seconds)`

```python
def needed(rate_per_s, duration_ms):
    return rate_per_s * duration_ms / 1000

for rate, ms in [(10, 100), (200, 100), (200, 2_000)]:
    print(f"{rate:>3}/s x {ms:>4} ms = {needed(rate, ms):g} instances")
#  10/s x  100 ms = 1 instances
# 200/s x  100 ms = 20 instances
# 200/s x 2000 ms = 400 instances
```

The third line is the important one: the traffic did not change, but a slow downstream call made every invocation 20 times longer, so you need 20 times the instances. A slow database can push you into your concurrency limit.

```python
slow = [i * 5 for i in range(1_000)]          # 200 events per second for 5 s
for run_ms in [100, 2_000]:
    p = run(slow, run_ms=run_ms, limit=50)
    print(f"run_ms={run_ms:>4}  {p.report()}")
# run_ms= 100  served=870 cold=50 throttled=130 peak=50
# run_ms=2000  served=140 cold=50 throttled=860 peak=50
```

A limit is also a **protection**. If 500 instances each open a database connection, the database falls over long before the functions do. Set a concurrency limit that the thing behind you can survive, and put a [queue](02-queues-and-idempotent-handlers.md) or connection pooler in front of fragile resources.

## 7. In real systems

- Providers limit execution time, memory, payload size and concurrency per account or function. Look up the current figures; they differ and they change.
- Memory settings often also decide how much CPU you get, so a larger setting can finish sooner. Measure rather than assume.
- The local disk and memory of an instance are temporary. Keep anything that matters in a database or object store.
- Billing is commonly per invocation plus duration multiplied by memory. See [cloud cost management](../cloud-cost-management/README.md).
- An HTTP caller waits for the answer; a queue or file event does not. That changes who retries on failure (next lesson).

## 8. Common mistakes

- Keeping user data in module-level variables, where it leaks into the next request.
- Assuming an instance will still be there next time, or that a background thread keeps running after the handler returns. Many platforms freeze the instance.
- Judging latency by the mean and missing the cold-start tail.
- Forgetting that the concurrency limit may be shared with other functions, so one busy function can starve the rest.
- Scaling functions without protecting the database behind them.

## 9. Two real-world examples

**Image thumbnails.** A photo site runs a function whenever a file is uploaded. Uploads come in bursts after holidays and are rare at night. The user does not wait for the thumbnail, so cold starts hardly matter, and scaling to zero overnight costs nothing for compute. This suits serverless well.

**A login endpoint.** A small internal tool has a few logins an hour, so almost every one is cold, and a person is waiting. The team can trim dependencies so initialisation is short, keep one instance pre-warmed, or run a small always-on service instead.

## 10. Practice

1. Using `Platform`, how many cold starts do events at `0, 4000, 8000, 12000` cause with `keep_alive_ms=5000` and `run_ms=100`?
2. A function takes 300 ms and receives 40 events per second. How many concurrent instances does it need on average?
3. A producer sends one event, waits for the reply, then sends the next. Why does the platform never need a second instance?
4. Write a handler for event `{"type": "order", "items": [{"price": 5, "qty": 2}]}` that returns the total.
5. Your p50 latency is fine but p99 is 2 seconds. Name two things to check.
6. A function writes a temporary file and reads it on the next request. Why is this a bug?

<details>
<summary>Solutions</summary>

1. One. The first is cold; every later event arrives less than 5000 ms after the instance became free (3100 ms, then 3900 ms twice).
2. 40 x 0.3 = 12.
3. Each call finishes before the next starts, so there is always an idle instance. New instances appear only when events overlap.
4. `def order(e): return sum(i["price"] * i["qty"] for i in e["items"])`
5. The share of cold starts (and what initialisation does), and slow calls to a dependency, including waiting for a connection.
6. The next request may run on a different or brand-new instance with no such file. Use shared storage.

</details>

## 11. Check yourself

1. What does "serverless" take off your hands, and what remains yours?
2. What are the three outcomes when an event arrives at the platform?
3. Why can low traffic have a higher share of cold starts than high traffic?
4. What may safely be kept at module level, and what may not?
5. State the concurrency estimate and what happens to it when a dependency slows down.
6. Why can a concurrency limit be a good thing?
7. What does pre-warming buy, and what does it cost?

<details>
<summary>Answers</summary>

1. Provisioning, patching, scaling and restarting machines go to the provider. Your code, data, permissions, limits, cost and failure handling remain yours.
2. Use a warm idle instance, create a new one (cold start), or throttle.
3. Events spaced further apart than the keep-alive period each find no instance.
4. Reusable resources such as clients and configuration are safe; per-request or per-user data is not.
5. Concurrency = arrival rate x duration. Longer duration raises the instances needed in proportion.
6. It protects downstream systems such as a database, and caps runaway cost.
7. It buys fewer cold starts; you pay for instances even when idle.

</details>

[Back to Cloud And DevOps](../README.md)
