# Messaging and Storage: Exercises

These problems go with the [Messaging and Storage lesson](README.md). Try each one before opening its solution.

## Problems

### Logs, Queues and LSM Trees

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib
import bisect
import hashlib, math

class Log:
    """An append-only log. Each record gets the next offset; records are never changed."""
    def __init__(self):
        self.records = []
    def append(self, record) -> int:
        self.records.append(record)
        return len(self.records) - 1                 # the offset of the new record
    def read(self, offset: int, max_records: int = 10):
        return list(enumerate(self.records[offset:offset + max_records], start=offset))

log = Log()
for event in ["signup:ada", "order:1", "order:2", "signup:bob", "order:3"]:
    log.append(event)

# two independent consumers, each remembers its own offset
analytics_offset, email_offset = 0, 3
# ['signup:ada', 'order:1', 'order:2', 'signup:bob', 'order:3']
# ['signup:bob', 'order:3']

class Consumer:
    def __init__(self, log):
        self.log, self.committed, self.processed = log, 0, []

    def run(self, mode, crash_at=None):
        """mode: 'commit-first' = at-most-once, 'process-first' = at-least-once."""
        offset = self.committed
        for off, record in self.log.read(offset):
            if mode == "commit-first":
                self.committed = off + 1                 # commit...
                if off == crash_at:
                    return "crashed"                      # ...crash before processing: the record is LOST
                self.processed.append(record)
            else:
                self.processed.append(record)             # process...
                if off == crash_at:
                    return "crashed"                      # ...crash before commit: the record is processed AGAIN later
                self.committed = off + 1
        return "done"

def demo(mode):
    log = Log()
    for r in ["a", "b", "c", "d"]:
        log.append(r)
    c = Consumer(log)
    c.run(mode, crash_at=2)                               # crash while handling record 'c'
    c.run(mode)                                           # restart from the committed offset
    return c.processed

# at-most-once : ['a', 'b', 'd']
# at-least-once: ['a', 'b', 'c', 'c', 'd']

def partition_for(key: str, n_partitions: int) -> int:
    return int(hashlib.md5(key.encode()).hexdigest(), 16) % n_partitions

class Topic:
    def __init__(self, n_partitions):
        self.partitions = [Log() for _ in range(n_partitions)]
    def publish(self, key, value):
        p = partition_for(key, len(self.partitions))
        offset = self.partitions[p].append((key, value))
        return p, offset

def assign(partitions: int, consumers: list[str]) -> dict:
    """Round-robin partition assignment inside a consumer group."""
    plan = {c: [] for c in consumers}
    for p in range(partitions):
        plan[consumers[p % len(consumers)]].append(p)
    return plan

topic = Topic(4)
for i in range(8):
    topic.publish(["ada", "bob", "cy"][i % 3], f"event{i}")
for p, part in enumerate(topic.partitions):
    print(f"partition {p}: {[v for _, v in (r for _, r in part.read(0))]}")
# partition 0: ['event1', 'event4', 'event7']
# partition 1: ['event0', 'event3', 'event6']
# partition 2: ['event2', 'event5']
# partition 3: []
# 2 consumers: {'c1': [0, 2], 'c2': [1, 3]}
# rebalance after c2 leaves: {'c1': [0, 1, 2, 3]}
# 5 consumers on 4 partitions: {'c1': [0], 'c2': [1], 'c3': [2], 'c4': [3], 'c5': []}

TOMBSTONE = object()                                   # marks "this key was deleted"

class SSTable:
    """An immutable sorted run of (key, value) pairs."""
    def __init__(self, items):
        self.keys = [k for k, _ in items]
        self.values = [v for _, v in items]
    def get(self, key):
        i = bisect.bisect_left(self.keys, key)         # binary search: O(log n)
        if i < len(self.keys) and self.keys[i] == key:
            return True, self.values[i]
        return False, None

class LSM:
    def __init__(self, memtable_limit=3):
        self.wal, self.memtable, self.sstables = [], {}, []       # sstables: newest last
        self.limit = memtable_limit
        self.table_reads = 0                                       # how many SSTables a read had to search

    def put(self, key, value):
        self.wal.append((key, value))                  # 1. durable sequential write (a real WAL is on disk)
        self.memtable[key] = value                     # 2. in-memory update
        if len(self.memtable) >= self.limit:
            self.flush()

    def delete(self, key):
        self.put(key, TOMBSTONE)

    def flush(self):
        self.sstables.append(SSTable(sorted(self.memtable.items())))
        self.memtable, self.wal = {}, []               # the WAL can be discarded once the data is in an SSTable

    def get(self, key):
        if key in self.memtable:
            v = self.memtable[key]
            return None if v is TOMBSTONE else v
        for table in reversed(self.sstables):          # newest first: the first hit is the latest version
            self.table_reads += 1
            found, v = table.get(key)
            if found:
                return None if v is TOMBSTONE else v
        return None

    def compact(self):
        """Merge all SSTables into one; newer values win and tombstones disappear."""
        merged = {}
        for table in self.sstables:                    # oldest to newest, so newer overwrites older
            merged.update(zip(table.keys, table.values))
        live = sorted((k, v) for k, v in merged.items() if v is not TOMBSTONE)
        self.sstables = [SSTable(live)]

db = LSM(memtable_limit=3)
for k, v in [("a", 1), ("b", 2), ("c", 3), ("a", 10), ("d", 4), ("e", 5)]:
    db.put(k, v)
db.delete("b")
# tables on disk: 2 | memtable: {} | memtable has tombstone: True
# a -> 10 | b -> None | c -> 3 | z -> None
db.flush()
db.compact()
# after compaction: tables = 1 keys = ['a', 'c', 'd', 'e']

class BloomFilter:
    def __init__(self, expected_items, bits_per_item=10):
        self.m = expected_items * bits_per_item                   # number of bits
        self.k = max(1, round(bits_per_item * math.log(2)))       # optimal number of hash functions
        self.bits = bytearray(self.m)                              # one byte per bit, for clarity

    def _positions(self, key):
        return [int(hashlib.md5(f"{i}|{key}".encode()).hexdigest(), 16) % self.m for i in range(self.k)]   # k different hash functions

    def add(self, key):
        for p in self._positions(key):
            self.bits[p] = 1

    def might_contain(self, key):
        return all(self.bits[p] for p in self._positions(key))

bf = BloomFilter(expected_items=1000, bits_per_item=10)
for i in range(1000):
    bf.add(f"user:{i}")

# no false negatives: True
false_positives = sum(bf.might_contain(f"other:{i}") for i in range(10_000))
# false positive rate: 0.7% (theory for 10 bits/item: about 0.8%)

class LSMWithBloom(LSM):
    def __init__(self, memtable_limit=3):
        super().__init__(memtable_limit)
        self.blooms = []
    def flush(self):
        super().flush()
        bf = BloomFilter(expected_items=max(1, len(self.sstables[-1].keys)))
        for k in self.sstables[-1].keys:
            bf.add(k)
        self.blooms.append(bf)
    def get(self, key):
        if key in self.memtable:
            v = self.memtable[key]
            return None if v is TOMBSTONE else v
        for table, bf in zip(reversed(self.sstables), reversed(self.blooms)):
            if not bf.might_contain(key):
                continue                                           # definitely not in this file: skip the disk read
            self.table_reads += 1
            found, v = table.get(key)
            if found:
                return None if v is TOMBSTONE else v
        return None

plain, bloomed = LSM(3), LSMWithBloom(3)
for db_ in (plain, bloomed):
    for i in range(300):
        db_.put(f"key{i:04d}", i)
for i in range(1000):                                              # look up keys that do not exist
    plain.get(f"missing{i}"); bloomed.get(f"missing{i}")
# SSTables searched for 1000 missing keys: plain = 100000 | with Bloom filters = 1120
```

</details>

1. Add `Log.read_from_key(key)` that returns all records for a key. How would you make it efficient at scale?
2. In `demo("process-first")`, make the handler idempotent so the final processed list has no duplicates (use a set of seen offsets).
3. Show with `assign` how many consumers beyond the partition count are useful (compute for 8 partitions and 8, 12 consumers).
4. Why is a tombstone needed instead of just removing the key from the memtable?
5. Compute the Bloom filter bit-array size for 1,000,000 keys at 10 bits per key, in megabytes.
6. Why does LSM compaction temporarily need extra disk space?

<details>
<summary>Solutions</summary>

1. ```python no-run
   def read_from_key(log, key):
       return [(off, rec) for off, rec in log.read(0, len(log.records)) if rec[0] == key]
   t = Topic(4)
   for i in range(6):
       t.publish("u1", f"e{i}")
   p, _ = t.publish("u1", "e6")
   print(len(read_from_key(t.partitions[p], "u1")))
   # 7
   ```
   Scanning is O(n); at scale keep a key-to-offsets index per partition (or key your partitions so one consumer owns the key and builds its own state).
2. ```python no-run
   def idempotent_demo():
       log = Log()
       for r in ["a", "b", "c", "d"]:
           log.append(r)
       seen, out, committed = set(), [], 0
       for attempt in range(2):                            # the first attempt "crashes" at offset 2 before committing
           for off, rec in log.read(committed):
               if off not in seen:
                   seen.add(off); out.append(rec)
               if attempt == 0 and off == 2:
                   break
               committed = off + 1
       return out
   print(idempotent_demo())
   # ['a', 'b', 'c', 'd']
   ```
3. ```python no-run
   print(assign(8, [f"c{i}" for i in range(8)]) == {f"c{i}": [i] for i in range(8)}, [len(v) for v in assign(8, [f"c{i}" for i in range(12)]).values()])
   # True [1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0]
   ```
   Beyond one consumer per partition, extra consumers are idle (useful only as hot standbys).
4. Older SSTables may still contain the key; removing it from the memtable would make the old value reappear. The tombstone shadows older versions until compaction drops both.
5. `1,000,000 * 10 bits = 10,000,000 bits = 1,250,000 bytes`, about 1.25 MB.
6. Compaction writes the merged output before deleting the inputs, so for a while both exist (worst case roughly double the data being merged).

</details>

### Stream Processing

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from collections import Counter

# (event_time, arrival_time, user), listed in arrival order; times are in seconds
EVENTS = [(1, 2, "ada"), (4, 5, "bob"), (11, 12, "ada"), (7, 13, "cy"), (14, 15, "bob"),
          (21, 22, "ada"), (19, 23, "cy"), (8, 31, "ada"), (33, 34, "bob"), (41, 42, "cy")]

def count_by(position, size=10):
    """Count events per 10 second bucket; position 0 = event time, 1 = arrival time."""
    buckets = Counter(e[position] // size * size for e in EVENTS)
    return sorted(buckets.items())

# by event time     : [(0, 4), (10, 3), (20, 1), (30, 1), (40, 1)]
# by processing time: [(0, 2), (10, 3), (20, 2), (30, 2), (40, 1)]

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

# tumbling, t=14: [(10, 20)]
# sliding,  t=14: [(5, 15), (10, 20)]
ada_times = [e[0] for e in EVENTS if e[2] == "ada"]
# ada sessions  : [[1], [8, 11], [21]]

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
# ('first', 0, 2)
# ('update', 0, 3)
# ('first', 10, 2)
# ('update', 10, 3)
# ('update', 0, 4)
# ('first', 20, 1)
# ('first', 30, 1)
# dropped: []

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

# true sum: 28
# state and offset saved together: 28
# state saved, offset kept elsewhere: 18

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

# unbounded    : {'peak': 203, 'accepted': 500, 'dropped': 0, 'producer_backlog': 0}
# bounded, block: {'peak': 20, 'accepted': 317, 'dropped': 0, 'producer_backlog': 183}
# bounded, drop : {'peak': 20, 'accepted': 317, 'dropped': 183, 'producer_backlog': 0}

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
# done    : ['ok-1', 'slow-db', 'ok-2']
# DLQ     : [(1, 'bad-json', 'cannot parse', 1)]
# attempts: {'ok-1': 1, 'bad-json': 1, 'slow-db': 3, 'ok-2': 1}
```

</details>

1. Using `EVENTS`, count events per user in tumbling 20 second windows by event time.
2. In how many sliding windows of size 30 and slide 10 does an event at `t = 47` fall? List them.
3. Run `sessions` for `bob`'s event times with gaps of 5, 15 and 25. What changes?
4. Find the smallest whole-number delay for which `run` reports no late events.
5. An event stamped `10_000` arrives by mistake. Show what `run` with delay 5 does to the following events, and suggest a guard.
6. A producer sends 8 items per tick, the consumer handles 6, and the queue holds 50. After how many ticks does the producer first have to wait?

<details>
<summary>Solutions</summary>

1. ```python no-run
   per_user = Counter((t // 20 * 20, u) for t, _, u in EVENTS)
   print(sorted(per_user.items()))
   # [((0, 'ada'), 3), ((0, 'bob'), 2), ((0, 'cy'), 2), ((20, 'ada'), 1), ((20, 'bob'), 1), ((40, 'cy'), 1)]
   ```
2. ```python no-run
   print(sliding(47, size=30, slide=10))
   # [(20, 50), (30, 60), (40, 70)]
   ```
   Three windows, which is `size / slide`.
3. ```python no-run
   bob = [t for t, _, u in EVENTS if u == "bob"]
   for gap in (5, 15, 25):
       print(gap, sessions(bob, gap))
   # 5 [[4], [14], [33]]
   # 15 [[4, 14], [33]]
   # 25 [[4, 14, 33]]
   ```
   A larger gap merges more events into fewer sessions.
4. ```python no-run
   print(next(d for d in range(100) if not run(EVENTS, delay=d)[1]))
   # 12
   ```
   The straggler stamped 8 arrives after an event stamped 21, so the watermark must still be below 10 at that point.
5. ```python no-run
   bad = [(1, 1, "ada"), (10_000, 2, "bob"), (12, 3, "cy"), (25, 4, "ada")]
   print(run(bad, delay=5)[1])
   # [(12, 'cy'), (25, 'ada')]
   ```
   Every later real event is late. Reject or quarantine timestamps more than a small margin ahead of the server's clock before they can move the watermark.
6. ```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Logs, Queues and LSM Trees](01-logs-queues-and-lsm-trees.md) · [Stream Processing](02-stream-processing-windows-watermarks-and-backpressure.md)
