# Queues, Retries And Idempotent Handlers

**Prerequisites:** [functions, events, cold starts and concurrency](01-functions-events-and-cold-starts.md), [idempotency, retries and sagas](../../11-distributed-systems/transactions/01-idempotency-retries-and-sagas.md).

Functions fail halfway, networks drop replies and queues deliver the same message twice. This lesson shows the machinery that keeps work from being lost (queues, redelivery, dead-letter queues) and the discipline that keeps it from being done twice (idempotent handlers). It ends with when not to use serverless at all.

## 1. In plain words

A queue is the ticket rail in a restaurant kitchen. Waiters clip orders on; cooks take them when free. If a cook is called away without finishing, the ticket goes back on the rail for someone else. Nothing is lost, but a dish may be started twice, so the kitchen must check before serving a second plate.

| Word | Meaning |
|------|---------|
| Visibility timeout | How long a received message is hidden from others while you work on it |
| Acknowledge (delete) | Tell the queue the work is done |
| Redelivery | The message comes back because it was never acknowledged |
| Dead-letter queue (DLQ) | Where messages go after too many failed attempts |
| At-least-once delivery | Every message arrives, possibly more than once |
| Idempotent handler | Running it twice with the same event has the same effect as running it once |

For how log-based and queue-based brokers differ, see [logs, queues and LSM trees](../../11-distributed-systems/messaging-storage/01-logs-queues-and-lsm-trees.md).

## 2. A queue with a visibility timeout

Time is a number we pass in, so the behaviour is repeatable.

```python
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
print(q.receive(now=0))  # (1, 'resize cat.jpg', 1)
print(q.receive(now=10))  # None
print(q.receive(now=31))  # (1, 'resize cat.jpg', 2)
q.delete(1)
print(q.receive(now=99))  # None
```

At `now=10` the message was hidden. At `now=31` the first worker had not deleted it, so the queue assumed it failed and handed it out again, with the receive count at 2. The queue cannot tell "crashed" from "slow". So set the visibility timeout **longer than the handler can possibly run**, or a slow handler and its replacement work at the same time.

## 3. Poison messages and the dead-letter queue

A message the handler can never process (bad data, a bug) would be retried for ever. After `max_receives` attempts, set it aside.

```python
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
print("dead letters:", q.dead)
# ok   a.jpg (attempt 1)
# fail notes.txt (attempt 1)
# ok   b.jpg (attempt 1)
# fail notes.txt (attempt 2)
# fail notes.txt (attempt 3)
# dead letters: ['notes.txt']
```

The good messages were not blocked by the bad one. A DLQ is only useful if somebody **watches it**: alert when it is not empty, fix the cause, then replay.

## 4. Why duplicates happen

The dangerous moment is between doing the work and acknowledging it.

```text
receive  ->  charge the card  ->  [crash here]  ->  delete message (never happens)
                                                    message is redelivered
```

Delete first and a crash **loses** the work (at-most-once). Delete last and a crash **repeats** it (at-least-once). Queues and most event sources choose the second, and leave duplicate protection to you.

```python
balance = {"ana": 100}

def charge_naive(event):
    balance[event["user"]] -= event["amount"]

event = {"id": "pay-1", "user": "ana", "amount": 30}
charge_naive(event)
charge_naive(event)                      # redelivery
print(balance["ana"])  # 40
```

Ana paid twice. Some operations are naturally idempotent (`set status = paid`); others (`subtract 30`, `send email`) are not.

## 5. Idempotency with a database

Give every event a unique id, set by the **producer** so that a retry carries the same id. Record processed ids in the database, **in the same transaction** as the effect. A primary key makes the check and the claim one atomic step.

```python
import sqlite3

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
print(charge(event), "| balance", read_balance())
print(charge(event), "| balance", read_balance())
# instance died | balance 100
# charged | balance 70
# duplicate, ignored | balance 70
```

The crash rolled back **both** the id and the charge, so the retry worked. The later redelivery was rejected. Had we recorded the id in a separate transaction first, the crash would have left an id with no charge, and the payment would be lost.

Do not use a "check then act" pair (`SELECT`, and if missing, charge). Two instances can both pass the check. Let the database constraint decide.

## 6. Effects outside your database

A transaction cannot cover an email or another company's API. Two tools help:

1. **Pass an idempotency key** to the other service, if it supports one, so it removes duplicates itself.
2. Record a **status with a lease**: claim the event, do the call, mark it done. A claim older than the lease is assumed abandoned and may be taken over.

```python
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
```

Both runs survive the crash. Without a key at the other end, the email goes out twice: your own bookkeeping cannot know whether the send happened before the crash. (The `state` dictionary stands in for a table with an atomic conditional write; a real dictionary would not be shared between instances.)

## 7. Batches and partial failure

Queue triggers often hand a function several messages at once. If the handler raises, the whole batch may return, including the messages that succeeded. Many platforms let you report **only the failures**; check how yours expects it.

```python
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
```

Without partial reporting, three finished messages run again. Idempotency makes that harmless, but it still wastes money, and one poison message can drag its neighbours to the dead-letter queue.

## 8. Retry politely, and do not loop

- Retry with **exponential backoff and jitter** (a random spread) so failed calls do not return all together. See [the retry lesson](../../11-distributed-systems/transactions/01-idempotency-retries-and-sagas.md).
- A function that writes to the place that triggers it (a thumbnail saved into the upload folder) can loop for ever and run up a large bill. Write to a different place and filter the trigger.
- When producers outrun consumers, a queue hides the problem as growing delay. Watch the **age of the oldest message**, not only the count.

```python
def backlog(arrive_per_s, workers, each_s, seconds):
    capacity = workers / each_s
    return max(0, round((arrive_per_s - capacity) * seconds))

for workers in [10, 20, 30]:
    waiting = backlog(arrive_per_s=100, workers=workers, each_s=0.2, seconds=600)
    print(f"workers={workers}: capacity={workers / 0.2:.0f}/s backlog after 10 min={waiting}")
# workers=10: capacity=50/s backlog after 10 min=30000
# workers=20: capacity=100/s backlog after 10 min=0
# workers=30: capacity=150/s backlog after 10 min=0
```

## 9. When not to use serverless

| Situation | Why it fits badly | Consider instead |
|-----------|------------------|------------------|
| Steady, high traffic all day | Per-use price can exceed a rented machine kept busy | Containers or virtual machines |
| Strict low latency | Cold starts in the tail | Always-on service, or pre-warmed instances |
| Long jobs | Execution time limits | Batch jobs, or split into steps |
| Long-lived connections | Instances are short-lived and frozen between events | A service that holds connections |
| Heavy local state or special hardware | Instances are small and temporary | Dedicated machines |
| Many chatty steps between functions | Network latency, cost and hard debugging | One service with ordinary function calls |

A break-even estimate with **invented** prices (not any provider's):

```python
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

With these made-up numbers functions are cheaper at low volume and more expensive at high volume. The real comparison also needs spare servers for failure, and the hours someone spends running them.

## 10. Common mistakes

- Assuming exactly-once delivery.
- Generating the idempotency key inside the handler, so every retry gets a new one.
- Checking for duplicates and writing the effect in two separate steps.
- A visibility timeout shorter than the handler's run time.
- A dead-letter queue nobody watches.
- Writing output back to the event source and creating a loop.

## 11. Two real-world examples

**Order confirmation.** A shop puts each paid order on a queue; a function sends the confirmation. The mail service is briefly down. Messages wait and are retried, and the order page stays fast because it never waited for the email. The order id is the idempotency key.

**Nightly import.** A function reads a file of 50,000 rows and runs out of time partway. The fix is to split the file into chunks, queue one message per chunk and make each chunk's write an "insert or update" keyed on the row id, so repeating a chunk is harmless.

## 12. Practice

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

## 13. Check yourself

1. What is a visibility timeout for?
2. Why does deleting after the work give at-least-once delivery?
3. What is a dead-letter queue and what must go with it?
4. Why must the processed id and the effect share a transaction?
5. Why is check-then-act unsafe with many instances?
6. What can you do when the effect is in another company's system?
7. Name three situations where serverless is a poor fit.
8. What does a growing oldest-message age tell you?

<details>
<summary>Answers</summary>

1. It hides a message while one worker handles it, and returns it if that worker never acknowledges.
2. A crash before the delete causes redelivery, so work is never lost but may repeat.
3. A holding place for messages that keep failing; it needs alerting and a way to replay.
4. Otherwise a crash between the two either loses the effect or repeats it.
5. Two instances can both see "not processed" before either writes.
6. Send an idempotency key if supported; otherwise keep a status record and accept a small risk of duplicates, or reconcile later.
7. Any three of: steady heavy load, strict latency, long jobs, long-lived connections, heavy local state.
8. Consumers are not keeping up, and users are waiting longer and longer.

</details>

[Back to Cloud And DevOps](../README.md)
