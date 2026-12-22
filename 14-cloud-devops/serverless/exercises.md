# Serverless: Exercises

These problems go with the [Serverless lesson](README.md). Try each one before opening its solution.

## Problems

### Functions, Events, Cold Starts And Concurrency

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

def thumbnail_handler(event):
    name = event["file"]
    width = event.get("width", 200)
    stem, _, ext = name.rpartition(".")
    return {"output": f"{stem}_{width}.{ext}"}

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

for warm in [0, 5, 20]:
    p = run(bursty, warm=warm)
    mean = sum(p.latencies) / len(p.latencies)
    print(f"warm={warm:>2}  cold={p.cold:>3}  mean={mean:.0f} ms")
# warm= 0  cold=100  mean=900 ms
# warm= 5  cold= 75  mean=700 ms
# warm=20  cold=  0  mean=100 ms

def needed(rate_per_s, duration_ms):
    return rate_per_s * duration_ms / 1000

for rate, ms in [(10, 100), (200, 100), (200, 2_000)]:
    print(f"{rate:>3}/s x {ms:>4} ms = {needed(rate, ms):g} instances")
#  10/s x  100 ms = 1 instances
# 200/s x  100 ms = 20 instances
# 200/s x 2000 ms = 400 instances

slow = [i * 5 for i in range(1_000)]          # 200 events per second for 5 s
for run_ms in [100, 2_000]:
    p = run(slow, run_ms=run_ms, limit=50)
    print(f"run_ms={run_ms:>4}  {p.report()}")
# run_ms= 100  served=870 cold=50 throttled=130 peak=50
# run_ms=2000  served=140 cold=50 throttled=860 peak=50
```

</details>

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

### Queues, Retries And Idempotent Handlers

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import sqlite3

class Queue:
    def __init__(self, visibility=30, max_receives=3):
        self.visibility, self.max_receives = visibility, max_receives
        self.items = {}          # id -> [body, visible_at, receives]
        self.dead = []
        self.next_id = 1

    def send(self, body):
        self.items[self.next_id] = [body, 0, 0]
        self.next_id += 1

    def receive(self, now):
        for mid, item in list(self.items.items()):
            body, visible_at, receives = item
            if visible_at > now:
                continue
            if receives >= self.max_receives:
                self.dead.append(self.items.pop(mid)[0])
                continue
            item[1], item[2] = now + self.visibility, receives + 1
            return mid, body, item[2]
        return None

    def delete(self, mid):
        self.items.pop(mid, None)

q = Queue(visibility=30)
q.send("resize cat.jpg")
q.delete(1)

def resize(body):
    if not body.endswith(".jpg"):
        raise ValueError(f"not a jpg: {body}")
    return "ok"

def drain(queue, handler, step=1, limit=200):
    now, log = 0, []
    for _ in range(limit):
        got = queue.receive(now)
        if got is None:
            if not queue.items:
                break
        else:
            mid, body, attempt = got
            try:
                handler(body)
                queue.delete(mid)
                log.append(f"ok   {body} (attempt {attempt})")
            except ValueError:
                log.append(f"fail {body} (attempt {attempt})")
        now += step
    return log

q = Queue()
for name in ["a.jpg", "notes.txt", "b.jpg"]:
    q.send(name)
for line in drain(q, resize):
    print(line)
# ok   a.jpg (attempt 1)
# fail notes.txt (attempt 1)
# ok   b.jpg (attempt 1)
# fail notes.txt (attempt 2)
# fail notes.txt (attempt 3)
# dead letters: ['notes.txt']

balance = {"ana": 100}

def charge_naive(event):
    balance[event["user"]] -= event["amount"]

event = {"id": "pay-1", "user": "ana", "amount": 30}
charge_naive(event)
charge_naive(event)                      # redelivery

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE account (user TEXT PRIMARY KEY, balance INTEGER)")
db.execute("CREATE TABLE processed (event_id TEXT PRIMARY KEY)")
db.execute("INSERT INTO account VALUES ('ana', 100)")
db.commit()

def charge(event, crash=False):
    try:
        with db:                                   # one transaction
            db.execute("INSERT INTO processed VALUES (?)", (event["id"],))
            db.execute("UPDATE account SET balance = balance - ? WHERE user = ?",
                       (event["amount"], event["user"]))
            if crash:
                raise RuntimeError("instance died")
        return "charged"
    except sqlite3.IntegrityError:
        return "duplicate, ignored"

def read_balance():
    return db.execute("SELECT balance FROM account").fetchone()[0]

try:
    charge(event, crash=True)
except RuntimeError as e:
    print(e, "| balance", read_balance())
# instance died | balance 100
# charged | balance 70
# duplicate, ignored | balance 70

class Mailer:
    def __init__(self):
        self.sent, self.keys = [], set()

    def send(self, to, key=None):
        if key is not None and key in self.keys:
            return
        self.keys.add(key)
        self.sent.append(to)

def make_handler(mailer, use_key, lease=60):
    state = {}                                   # event id -> (status, time)

    def handle(event, now, crash_after_send=False):
        status, at = state.get(event["id"], (None, 0))
        if status == "done":
            return "skip: done"
        if status == "claimed" and now - at < lease:
            return "busy: retry later"
        state[event["id"]] = ("claimed", now)
        mailer.send(event["to"], key=event["id"] if use_key else None)
        if crash_after_send:
            return "crashed"
        state[event["id"]] = ("done", now)
        return "sent"
    return handle

ev = {"id": "mail-9", "to": "ana@example.com"}
for use_key in [False, True]:
    m = Mailer()
    h = make_handler(m, use_key)
    steps = [h(ev, 0, crash_after_send=True), h(ev, 10), h(ev, 100), h(ev, 200)]
    print(f"use_key={use_key}: {steps} emails={len(m.sent)}")
# use_key=False: ['crashed', 'busy: retry later', 'sent', 'skip: done'] emails=2
# use_key=True: ['crashed', 'busy: retry later', 'sent', 'skip: done'] emails=1

def handle_batch(batch, report_partial):
    done, failed = [], []
    for msg in batch:
        (failed if msg.startswith("bad") else done).append(msg)
    if not failed:
        redelivered = []
    else:
        redelivered = failed if report_partial else list(batch)
    return done, redelivered

batch = ["m1", "m2", "bad3", "m4"]
for partial in [False, True]:
    done, again = handle_batch(batch, partial)
    print(f"partial={partial!s:<5} done={done} redelivered={again}")
# partial=False done=['m1', 'm2', 'm4'] redelivered=['m1', 'm2', 'bad3', 'm4']
# partial=True  done=['m1', 'm2', 'm4'] redelivered=['bad3']

def backlog(arrive_per_s, workers, each_s, seconds):
    capacity = workers / each_s
    return max(0, round((arrive_per_s - capacity) * seconds))

for workers in [10, 20, 30]:
    waiting = backlog(arrive_per_s=100, workers=workers, each_s=0.2, seconds=600)
    print(f"workers={workers}: capacity={workers / 0.2:.0f}/s backlog after 10 min={waiting}")
# workers=10: capacity=50/s backlog after 10 min=30000
# workers=20: capacity=100/s backlog after 10 min=0
# workers=30: capacity=150/s backlog after 10 min=0

def function_cost(requests, ms, gb, per_million=0.40, per_gb_s=0.00002):
    return requests / 1e6 * per_million + requests * ms / 1000 * gb * per_gb_s

SERVER = 60.0                                    # invented: one small server per month
for millions in [1, 10, 30, 100]:
    cost = function_cost(millions * 1e6, ms=100, gb=0.5)
    print(f"{millions:>3}M requests: functions={cost:7.2f}  server={SERVER:.2f}")
#   1M requests: functions=   1.40  server=60.00
#  10M requests: functions=  14.00  server=60.00
#  30M requests: functions=  42.00  server=60.00
# 100M requests: functions= 140.00  server=60.00
```

</details>

1. In `Queue`, what does `receive` return for a message received three times already, with `max_receives=3`, once it is visible again?
2. Which are idempotent: (a) `SET status='shipped'`, (b) `stock = stock - 1`, (c) deleting row 7, (d) appending a line to a log?
3. A handler can take up to 45 seconds. What is wrong with a 30 second visibility timeout?
4. Change `charge` so that reusing an id with a **different** amount raises an error instead of being ignored.
5. A queue receives 50 messages per second and each takes 0.4 s. How many concurrent workers keep up?
6. Why should a thumbnail function not write into the folder that triggers it?

<details>
<summary>Solutions</summary>

1. It moves the message to `dead` and looks for another; if none is visible it returns `None`.
2. (a) and (c) are idempotent in effect. (b) and (d) are not.
3. The message reappears while the first run is still working, so two runs overlap.
4. Store the amount beside the id (`processed(event_id TEXT PRIMARY KEY, amount INTEGER)`); on `IntegrityError`, read the stored amount and raise if it differs, otherwise ignore.
5. 50 x 0.4 = 20, plus some headroom.
6. Each thumbnail would trigger another run, without end.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Functions, Events, Cold Starts And Concurrency](01-functions-events-and-cold-starts.md) · [Queues, Retries And Idempotent Handlers](02-queues-and-idempotent-handlers.md)
