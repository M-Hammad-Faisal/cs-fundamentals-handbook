# Stream Processing: Event Time, Windows, Watermarks, Backpressure and Dead-Letter Queues

**Prerequisites:** [Logs, queues and LSM trees](01-logs-queues-and-lsm-trees.md) (logs, offsets, partitions), [idempotency, retries and the outbox](../transactions/01-idempotency-retries-and-sagas.md). **You will learn:** how to compute answers over data that **never ends**, why the time an event **happened** differs from the time you **see** it, how **windows** and **watermarks** decide when a result is ready, how a slow consumer pushes back (**backpressure**), and what to do with a message that always fails (**dead-letter queue**).

## 1. In plain words

A batch job reads a finished file and prints a total. A **stream processor** reads a log that keeps growing, so it can never wait for "the end". Think of counting votes that arrive by post: letters are stamped on the day they are sent but arrive days later, in any order. To publish "Monday's total" you must decide how long to wait for stragglers, and what to do with a letter that turns up after you announced the result.

| Word | Meaning |
|------|---------|
| **Event time** | when the thing happened (stamped by the producer) |
| **Processing time** | when your program handles it |
| **Window** | a finite slice of the stream that you aggregate |
| **Watermark** | the processor's claim: "I do not expect events older than this any more" |
| **Late event** | one that arrives behind the watermark |

## 2. Event time versus processing time

A phone records a click at second 8, loses its signal, and uploads it at second 31. Which window does the click belong to? Counting by arrival is easy but answers the wrong question.

```python
from collections import Counter

# (event_time, arrival_time, user), listed in arrival order; times are in seconds
EVENTS = [(1, 2, "ada"), (4, 5, "bob"), (11, 12, "ada"), (7, 13, "cy"), (14, 15, "bob"),
          (21, 22, "ada"), (19, 23, "cy"), (8, 31, "ada"), (33, 34, "bob"), (41, 42, "cy")]

def count_by(position, size=10):
    """Count events per 10 second bucket; position 0 = event time, 1 = arrival time."""
    buckets = Counter(e[position] // size * size for e in EVENTS)
    return sorted(buckets.items())

print("by event time     :", count_by(0))
# by event time     : [(0, 4), (10, 3), (20, 1), (30, 1), (40, 1)]
print("by processing time:", count_by(1))
# by processing time: [(0, 2), (10, 3), (20, 2), (30, 2), (40, 1)]
```

Both add up to 10 events, but only the first says what users did and when. The second changes if the network is slow or if you **replay** the log tomorrow: every event would then land in "tomorrow". Event-time results are **reproducible**; processing-time results are not.

## 3. Windows: tumbling, sliding and session

An endless stream has no total, so you aggregate over **windows**.

| Window | Shape | Typical question |
|--------|-------|------------------|
| **Tumbling** | fixed size, no overlap; each event in exactly one | orders per minute |
| **Sliding** (hopping) | fixed size, starts every `slide`; an event is in several | requests in the last 60 s, updated every 10 s |
| **Session** | per key, closes after a gap of silence; size varies | how long was each visit? |

```python
def tumbling(t, size):
    start = t // size * size
    return [(start, start + size)]

def sliding(t, size, slide):
    first = (t - size) // slide * slide + slide        # earliest window that still contains t
    return [(s, s + size) for s in range(max(first, 0), t + 1, slide)]

def sessions(times, gap):
    """Group one user's event times into sessions separated by at least `gap` of silence."""
    result = []
    for t in sorted(times):
        if result and t - result[-1][-1] < gap:
            result[-1].append(t)
        else:
            result.append([t])
    return result

print("tumbling, t=14:", tumbling(14, 10))
# tumbling, t=14: [(10, 20)]
print("sliding,  t=14:", sliding(14, size=10, slide=5))
# sliding,  t=14: [(5, 15), (10, 20)]
ada_times = [e[0] for e in EVENTS if e[2] == "ada"]
print("ada sessions  :", sessions(ada_times, gap=5))
# ada sessions  : [[1], [8, 11], [21]]
```

Ranges are **half-open**: `(10, 20)` includes 10 and excludes 20, so a boundary event is never counted twice by a tumbling window. A sliding window of size 10 with slide 5 counts each event `10 / 5 = 2` times, so memory and work grow as the slide shrinks. Session windows can **merge**: a late event at second 6 could join two sessions into one, which is why they are the hardest to implement.

## 4. Watermarks: deciding when a window is finished

With event time, the window `[0, 10)` cannot be emitted at second 10, because an event stamped 8 may still be on its way. A **watermark** is a moving line in event time: "everything before this has probably arrived". A simple rule is `watermark = largest event time seen - allowed delay`. When the watermark passes the end of a window, the window **closes** and its result is emitted. Anything arriving for a closed window is **late**.

```python
def run(events, size=10, delay=0):
    open_windows, emitted, late = {}, [], []
    watermark = -10**9
    for event_time, arrival, user in events:
        start = event_time // size * size
        if start + size <= watermark:
            late.append((event_time, user))             # its window has already been emitted
        else:
            open_windows[start] = open_windows.get(start, 0) + 1
        watermark = max(watermark, event_time - delay)
        for s in sorted(w for w in open_windows if w + size <= watermark):
            emitted.append((s, open_windows.pop(s), arrival))   # (window start, count, emitted at)
    return emitted, late, open_windows

for delay in (0, 5, 30):
    emitted, late, still_open = run(EVENTS, delay=delay)
    print(f"delay {delay:>2}: emitted={emitted} late={late} open={sorted(still_open.items())}")
# delay  0: emitted=[(0, 2, 12), (10, 2, 22), (20, 1, 34), (30, 1, 42)] late=[(7, 'cy'), (19, 'cy'), (8, 'ada')] open=[(40, 1)]
# delay  5: emitted=[(0, 3, 22), (10, 3, 34), (20, 1, 42)] late=[(8, 'ada')] open=[(30, 1), (40, 1)]
# delay 30: emitted=[(0, 4, 42)] late=[] open=[(10, 3), (20, 1), (30, 1), (40, 1)]
```

This is the central trade-off of stream processing:

| Allowed delay | Results appear | Completeness |
|---------------|----------------|--------------|
| small | quickly | some events are late and missing |
| large | slowly; more windows held in memory | few or none missing |

With delay 0 the click at second 8 misses its window, and so do the events at 7 and 19. With delay 30 nothing is late, but only the first window has been emitted by the end of the data. No delay is "correct": you choose it from how late your producers really are.

A watermark also **stalls** when one input goes quiet. A processor reading several partitions takes the **minimum** of their watermarks, so one idle partition can hold back every result. Engines such as Apache Flink let you mark a source as idle for this reason.

## 5. What to do with late events

Three usual policies, often combined:

1. **Drop** them, and count how many you dropped (a metric you should alert on).
2. **Side output:** send them to a separate stream for a nightly correction job.
3. **Update:** keep the window's state for an extra **allowed lateness** period and emit a **corrected** result. The consumer of your results must then accept updates (an upsert keyed by window), not treat each output as final.

```python
def run_with_updates(events, size=10, delay=0, lateness=20):
    state, output, dropped = {}, {}, []
    watermark = -10**9
    log = []
    for event_time, _, user in events:
        start = event_time // size * size
        end = start + size
        if end + lateness <= watermark:
            dropped.append((event_time, user))
        else:
            state[start] = state.get(start, 0) + 1
            if end <= watermark:                          # already emitted once: send a correction
                log.append(("update", start, state[start]))
                output[start] = state[start]
        watermark = max(watermark, event_time - delay)
        for s in sorted(state):
            if s + size <= watermark and s not in output:
                log.append(("first", s, state[s]))
                output[s] = state[s]
    return log, dropped

log, dropped = run_with_updates(EVENTS)
for entry in log:
    print(entry)
print("dropped:", dropped)
# ('first', 0, 2)
# ('update', 0, 3)
# ('first', 10, 2)
# ('update', 10, 3)
# ('update', 0, 4)
# ('first', 20, 1)
# ('first', 30, 1)
# dropped: []
```

The consumer sees the value for window 0 change from 2 to 3 and then 4. Storing results keyed by `(window start, key)` makes the correction a simple overwrite, and also makes replays safe.

## 6. State, checkpoints and exactly-once results

A windowed count is **state** held between events. If the worker crashes, the state is gone but the log is not. A **checkpoint** saves the state **together with the input offset** it reflects. Recovery restores both and replays from that offset.

```python
records = [5, 3, 8, 1, 9, 2]

def process(checkpoint_every, crash_at, save_offset_with_state=True):
    saved_total, saved_offset = 0, 0
    total, offset, crashed = 0, 0, False
    while offset < len(records):
        if offset == crash_at and not crashed:
            crashed = True
            total = saved_total
            offset = saved_offset if save_offset_with_state else crash_at
            continue
        total += records[offset]
        offset += 1
        if offset % checkpoint_every == 0:
            saved_total, saved_offset = total, offset
    return total

print("true sum:", sum(records))
# true sum: 28
print("state and offset saved together:", process(checkpoint_every=3, crash_at=5))
# state and offset saved together: 28
print("state saved, offset kept elsewhere:", process(checkpoint_every=3, crash_at=5, save_offset_with_state=False))
# state saved, offset kept elsewhere: 18
```

Saving them together gives the right total even though some records were read twice. Saving them apart lost records. This is the [at-least-once plus atomic commit](01-logs-queues-and-lsm-trees.md) idea again. It covers state inside the processor only: an email already sent is not un-sent by restoring a checkpoint, so external effects still need **idempotency**.

## 7. Backpressure: when the consumer is slower

If a producer makes 5 items per tick and the consumer handles 3, the difference has to go somewhere: an ever-growing queue (until memory runs out), a **bounded** queue that drops, or a bounded queue that **makes the producer wait**. The last is **backpressure**: slowness travels upstream, like a full car park holding traffic at the entrance.

```python
def simulate(ticks, produce, consume, capacity=None, policy="block"):
    queue = accepted = dropped = waiting = peak = 0
    for _ in range(ticks):
        offered = produce + waiting
        waiting = 0
        room = offered if capacity is None else min(offered, capacity - queue)
        queue += room
        accepted += room
        if offered > room:
            if policy == "block":
                waiting = offered - room                # the producer must keep these and wait
            else:
                dropped += offered - room
        peak = max(peak, queue)
        queue -= min(queue, consume)
    return {"peak": peak, "accepted": accepted, "dropped": dropped, "producer_backlog": waiting}

print("unbounded    :", simulate(100, 5, 3))
# unbounded    : {'peak': 203, 'accepted': 500, 'dropped': 0, 'producer_backlog': 0}
print("bounded, block:", simulate(100, 5, 3, capacity=20))
# bounded, block: {'peak': 20, 'accepted': 317, 'dropped': 0, 'producer_backlog': 183}
print("bounded, drop :", simulate(100, 5, 3, capacity=20, policy="drop"))
# bounded, drop : {'peak': 20, 'accepted': 317, 'dropped': 183, 'producer_backlog': 0}
```

Backpressure does not create capacity: the blocked producer still has a backlog. It moves the problem to a place that can decide what to do (slow down, shed load, scale out). In a **log-based** system such as Kafka, consumers **pull** at their own speed, so the backlog sits on disk as **consumer lag** (newest offset minus committed offset). Lag is the number to watch; if it exceeds the retention period, data is deleted unread. In Python, `queue.Queue(maxsize=n)` and `asyncio.Queue(maxsize=n)` give blocking backpressure directly.

## 8. Retries and dead-letter queues

One malformed record (a **poison message**) can stall a partition forever: it fails, is retried, fails again, and everything behind it waits. After a limited number of attempts, move it to a **dead-letter queue** (DLQ) with the reason, and carry on.

```python
class Transient(Exception):
    pass

def make_handler():
    seen = Counter()
    def handle(msg):
        seen[msg] += 1
        if msg == "bad-json":
            raise ValueError("cannot parse")             # permanent: retrying cannot help
        if msg == "slow-db" and seen[msg] < 3:
            raise Transient("timeout")                   # succeeds on the third attempt
    return handle, seen

def consume(messages, max_attempts=3):
    handle, seen = make_handler()
    done, dlq = [], []
    for offset, msg in enumerate(messages):
        for attempt in range(1, max_attempts + 1):
            try:
                handle(msg)
                done.append(msg)
                break
            except Transient as e:
                if attempt == max_attempts:
                    dlq.append((offset, msg, str(e), attempt))
            except ValueError as e:
                dlq.append((offset, msg, str(e), attempt))
                break
    return done, dlq, dict(seen)

done, dlq, attempts = consume(["ok-1", "bad-json", "slow-db", "ok-2"])
print("done    :", done)
# done    : ['ok-1', 'slow-db', 'ok-2']
print("DLQ     :", dlq)
# DLQ     : [(1, 'bad-json', 'cannot parse', 1)]
print("attempts:", attempts)
# attempts: {'ok-1': 1, 'bad-json': 1, 'slow-db': 3, 'ok-2': 1}
```

A real consumer also waits between retries, with **exponential backoff and jitter** (see [retries](../transactions/01-idempotency-retries-and-sagas.md)). A DLQ is not a bin: alert when it receives anything, keep the original payload and error, fix the cause, then **redrive** the messages back. Redriving puts old messages after newer ones, so per-key ordering is broken; if order matters (account events), stop that key, or make the handler compare version numbers.

## 9. What changes in real systems

- **Engines:** Apache Flink and Spark Structured Streaming provide windows, watermarks, state and checkpoints; Apache Beam has windows and watermarks; Kafka Streams has windows and state but uses stream time and a grace period instead of watermarks. Their defaults and names differ; read the documentation of the one you use.
- **State size:** state per key and window can outgrow memory, so engines keep it in an embedded store (often an [LSM tree](01-logs-queues-and-lsm-trees.md)) and expire it.
- **Watermarks** are generated per source partition and combined by taking the minimum.
- **Managed queues** often build in dead-lettering: you configure a maximum receive count and a target queue.
- **Skew:** one very popular key lands on one worker; splitting the key and merging partial counts is the usual remedy.
- **Clocks:** event time comes from producers whose clocks may be wrong (see [time and clocks](../foundations/01-failures-time-and-clocks.md)); guard against timestamps far in the future, which would push the watermark ahead and make everything else late.

## 10. Common mistakes

- Aggregating by processing time when the question is about when things happened.
- Assuming events arrive in order.
- Treating a window result as final while allowing late updates.
- Never expiring window state, so memory grows without limit.
- Using an unbounded in-memory queue between stages.
- Retrying a permanent error for ever, or dead-lettering a brief outage after one attempt.
- Having a DLQ that nobody monitors.

## 11. Two real-world examples

**Example 1: The quiet-night dip** (an illustrative scenario). A dashboard of orders per minute showed a dip followed by a spike whenever a mobile network had trouble. Nothing had happened to sales: the chart was bucketed by arrival time. Bucketing by event time with a watermark, and updating recent buckets, removed the false alarm.

**Example 2: The stuck partition** (an illustrative scenario). A service stopped updating some customers while others were fine. One partition's lag was rising: a record with an unexpected field crashed the handler, which restarted and read the same offset again. Adding bounded retries and a dead-letter queue released the partition, and the parked record showed exactly which producer to fix.

## 12. Practice

1. Using `EVENTS`, count events per user in tumbling 20 second windows by event time.
2. In how many sliding windows of size 30 and slide 10 does an event at `t = 47` fall? List them.
3. Run `sessions` for `bob`'s event times with gaps of 5, 15 and 25. What changes?
4. Find the smallest whole-number delay for which `run` reports no late events.
5. An event stamped `10_000` arrives by mistake. Show what `run` with delay 5 does to the following events, and suggest a guard.
6. A producer sends 8 items per tick, the consumer handles 6, and the queue holds 50. After how many ticks does the producer first have to wait?

<details>
<summary>Solutions</summary>

1. ```python
   per_user = Counter((t // 20 * 20, u) for t, _, u in EVENTS)
   print(sorted(per_user.items()))
   # [((0, 'ada'), 3), ((0, 'bob'), 2), ((0, 'cy'), 2), ((20, 'ada'), 1), ((20, 'bob'), 1), ((40, 'cy'), 1)]
   ```
2. ```python
   print(sliding(47, size=30, slide=10))
   # [(20, 50), (30, 60), (40, 70)]
   ```
   Three windows, which is `size / slide`.
3. ```python
   bob = [t for t, _, u in EVENTS if u == "bob"]
   for gap in (5, 15, 25):
       print(gap, sessions(bob, gap))
   # 5 [[4], [14], [33]]
   # 15 [[4, 14], [33]]
   # 25 [[4, 14, 33]]
   ```
   A larger gap merges more events into fewer sessions.
4. ```python
   print(next(d for d in range(100) if not run(EVENTS, delay=d)[1]))
   # 12
   ```
   The straggler stamped 8 arrives after an event stamped 21, so the watermark must still be below 10 at that point.
5. ```python
   bad = [(1, 1, "ada"), (10_000, 2, "bob"), (12, 3, "cy"), (25, 4, "ada")]
   print(run(bad, delay=5)[1])
   # [(12, 'cy'), (25, 'ada')]
   ```
   Every later real event is late. Reject or quarantine timestamps more than a small margin ahead of the server's clock before they can move the watermark.
6. ```python
   def first_wait(produce, consume, capacity):
       queue = tick = 0
       while True:
           tick += 1
           if queue + produce > capacity:
               return tick
           queue += produce - consume
   print(first_wait(8, 6, 50))
   # 23
   ```

</details>

## 13. Check yourself

1. What is the difference between event time and processing time?
2. Why are processing-time results not reproducible on replay?
3. How do tumbling, sliding and session windows differ?
4. What does a watermark claim, and what happens when it passes a window's end?
5. What do you gain and lose by increasing the allowed delay?
6. Why must a checkpoint hold the offset as well as the state?
7. What is backpressure, and why is it not extra capacity?
8. When should a message go to a dead-letter queue?

<details>
<summary>Answers</summary>

1. Event time is when it happened; processing time is when the program handles it.
2. Replaying runs at a different time and speed, so events fall into different buckets.
3. Tumbling: fixed and non-overlapping; sliding: fixed and overlapping; session: per key, ended by a gap of inactivity.
4. That events older than it are not expected; the window is closed and its result emitted.
5. Fewer late events, at the cost of later results and more state held.
6. So that recovery replays exactly the input not yet reflected in the state, without skipping or double counting.
7. A slow consumer making the producer slow down; the unprocessed work still has to be handled or shed.
8. When it fails permanently, or still fails after a limited number of retries.

</details>

[Back to Distributed Systems](../README.md)
