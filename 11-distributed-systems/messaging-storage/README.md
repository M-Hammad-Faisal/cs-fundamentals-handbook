# Messaging and Storage

How distributed systems keep data and move it between programs: append-only logs, queues, partitions, stream processing, and the storage engines underneath.

## Detailed lessons

- [Logs, queues and LSM trees](01-logs-queues-and-lsm-trees.md): offsets, delivery guarantees, partitions, consumer groups, LSM trees and Bloom filters
- [Stream processing](02-stream-processing-windows-watermarks-and-backpressure.md): event time, windows, watermarks, checkpoints, backpressure and dead-letter queues

The rest of this page is the concept overview and quick reference.

## 1. Why put something between two programs?

If service A calls service B directly, A is only as fast and as available as B. Put a **broker** between them and A writes a message and moves on; B reads it when it can. It works like a letterbox: the sender does not wait at the door.

| Direct call | Through a broker |
|-------------|------------------|
| caller waits for the answer | producer does not wait for processing |
| receiver down means failure now | messages wait until the receiver is back |
| a burst hits the receiver at once | the burst is buffered |
| simple to follow | needs monitoring, and results arrive later |

Use a direct call when the user needs the answer now; use messaging when the work can happen shortly afterwards.

## 2. Queue, log and publish/subscribe

| Model | What happens to a message | Good for |
|-------|---------------------------|----------|
| **Work queue** | one worker takes it; deleted once acknowledged | background jobs |
| **Publish/subscribe** | every subscriber gets a copy | notifying several services |
| **Log** | appended and kept; readers track their position | event streams, replay, rebuilding data |

A **log** is a list you only add to. Each record has a number, its **offset**. A reader is just a saved number.

```python
log = ["signup", "order", "payment"]
offsets = {"billing": 0, "search": 2}
for reader, position in offsets.items():
    print(reader, "still has to read", log[position:])
# billing still has to read ['signup', 'order', 'payment']
# search still has to read ['payment']
```

Reading changes nothing in the log, so a new reader can start from offset 0 long after the events happened (as long as retention has not removed them). The distance between the newest offset and a reader's offset is its **lag**.

## 3. Delivery: what a crash costs

A consumer must both **do the work** and **record that it did**. A crash can fall between the two.

| Order | A crash in between | Guarantee |
|-------|--------------------|-----------|
| record first, then work | the message is skipped | at-most-once |
| work first, then record | the message is done again | at-least-once |

At-least-once is the usual choice, so handlers should be **idempotent**: doing them twice has the same effect as once.

```python
processed, balance = set(), 0
for message_id, amount in [("m1", 50), ("m2", 20), ("m1", 50)]:     # m1 is delivered twice
    if message_id in processed:
        continue
    processed.add(message_id)
    balance += amount
print(balance)
# 70
```

In a real system the set of processed ids and the balance are saved in **one transaction**. The [transactions topic](../transactions/README.md) covers idempotency and the outbox.

## 4. Partitions and ordering

A topic is split into **partitions** to spread the load. A **key** chooses the partition, so all messages for one key stay in order. There is no order **between** partitions. Within a consumer group each partition has one reader, so the partition count caps the useful parallelism.

```python
import zlib

for key in ["user-1", "user-2", "user-1", "user-3"]:
    print(key, "-> partition", zlib.crc32(key.encode()) % 3)
# user-1 -> partition 2
# user-2 -> partition 1
# user-1 -> partition 2
# user-3 -> partition 0
```

Both messages for `user-1` go to partition 2, so they are read in order. Use a stable hash (Python's built-in `hash` of a string differs between runs), and pick a key with many different values. Changing the partition count moves keys to different partitions, so plan for growth.

### Worked example: what order do readers see?

An account sends `deposit 50` and then `withdraw 30`.

| Partition key | Where the two messages go | Effect |
|---------------|---------------------------|--------|
| account id | same partition | the deposit is always handled first |
| random message id | possibly different partitions | the withdrawal may be handled first and rejected |

Ask "which things must stay in order?" and make that the key.

## 5. Processing a stream

A stream never ends, so totals are computed over **windows** of time. The catch is that an event's **event time** (when it happened) differs from its **processing time** (when you saw it). A **watermark** says how far event time has probably progressed, and so when a window can be closed. Waiting longer catches more stragglers but delays the answer.

Two safety mechanisms keep a pipeline healthy:

- **Backpressure:** a slow consumer makes the producer slow down, or the backlog is held somewhere bounded and visible.
- **Dead-letter queue:** a message that keeps failing is set aside with its error, so it does not block everything behind it.

A tumbling window simply rounds each event time down:

```python
events = [(3, 5), (12, 1), (8, 4), (17, 2)]          # (event time in seconds, amount), in arrival order
totals = {}
for t, amount in events:
    totals[t // 10 * 10] = totals.get(t // 10 * 10, 0) + amount
print(sorted(totals.items()))
# [(0, 9), (10, 3)]
```

The event at second 8 arrived after the one at second 12 but still counts in the first window.

## 6. Storing it: B-trees and LSM trees

A **B-tree** updates pages in place. A **log-structured merge (LSM) tree** buffers writes in memory, flushes them as sorted immutable files and merges those files later. It trades extra work on reads and in the background for fast sequential writes. **Bloom filters** let a read skip files that cannot contain the key.

| | LSM tree | B-tree |
|--|----------|--------|
| Writes | sequential, fast | in place, more random I/O |
| Reads | may check several files | one path down the tree |
| Background work | compaction | little by comparison |

For B-trees see [indexes and query plans](../../05-databases/indexes-query-plans/README.md); for row and column layouts see [database internals](../../05-databases/storage-layouts-and-olap/README.md).

## 7. Where it appears in real systems

| Thing | Idea underneath |
|-------|-----------------|
| Apache Kafka and similar | partitioned, retained log |
| RabbitMQ, Amazon SQS | work queues with acknowledgements and dead-lettering |
| Database write-ahead log and replication | append-only log |
| Cassandra, RocksDB | LSM trees |
| Apache Flink | windows, watermarks, checkpoints |
| Kafka Streams | windows with a grace period, local state |

## 8. Common mistakes

- Assuming each message arrives exactly once.
- Expecting order across partitions.
- Choosing a key where one value gets most of the traffic.
- Not watching consumer lag until retention has already deleted unread data.
- Using an unbounded in-memory queue.
- Retrying a broken message for ever, or never looking at the dead-letter queue.
- Bucketing events by arrival time when the question is about when they happened.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What makes an append-only log useful, and how does it differ from a queue? | It is ordered, fast to write, replicable and replayable because records are retained; a classic queue deletes a message once consumed. |
| How do you get at-most-once and at-least-once delivery from the same consumer loop? | Commit the offset before processing for at-most-once (a crash loses the record); process first and commit after for at-least-once (a crash reprocesses it). |
| What does a partition key guarantee, and what does it not? | All records with the same key go to the same partition and stay in order there; there is no ordering across partitions. |
| How many consumers in a group can usefully read a topic with 6 partitions? | Six: each partition is read by one consumer of the group, so extra consumers are idle. |
| Outline the LSM write and read paths. | Write: append to the WAL and update the memtable, flush to an SSTable when full. Read: memtable, then SSTables newest to oldest; background compaction merges files. |
| Event time versus processing time? | Event time is when it happened; processing time is when it is handled. Only event-time results stay the same on replay. |
| What is a watermark? | An estimate that events older than a given time are no longer expected, so windows ending before it can be emitted. |
| What is backpressure? | A slow consumer limiting the producer, so that backlog does not grow without bound in memory. |
| What is a dead-letter queue for? | Setting aside messages that keep failing, with the reason, so they can be inspected and redriven without blocking others. |

## Sources

- [Apache Kafka design](https://kafka.apache.org/43/design/design/): logs, consumer groups, delivery guarantees and pull
- [RabbitMQ: dead letter exchanges](https://www.rabbitmq.com/docs/dlx): dead-lettering
- [Amazon SQS: dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html): maximum receive count and redrive
- [RocksDB overview](https://github.com/facebook/rocksdb/wiki/RocksDB-Overview): LSM structure, compaction and Bloom filters
- [LevelDB implementation notes](https://github.com/google/leveldb/blob/main/doc/impl.md?plain=1): memtable, sorted tables and compaction
- [Cassandra storage engine](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html): LSM trees
- [PostgreSQL: B-tree indexes](https://www.postgresql.org/docs/current/btree.html): B-trees
- [MySQL: InnoDB index structure](https://dev.mysql.com/doc/refman/8.4/en/innodb-physical-structure.html): B-trees
- [SQLite file format](https://sqlite.org/fileformat2.html): B-trees
- [Flink: generating watermarks](https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/event-time/generating_watermarks/): idle sources
- [Flink: stateful stream processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/): state and checkpoints
- [Spark Structured Streaming](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html): windows, watermarks and checkpoints
- [Apache Beam programming guide](https://beam.apache.org/documentation/programming-guide/): windowing
- [Kafka Streams core concepts](https://kafka.apache.org/43/streams/core-concepts/): stream time, grace period and state
- [Apache Pulsar: messaging concepts](https://pulsar.apache.org/docs/next/concepts-messaging/): retention of acknowledged messages depends on policy

Back to the [part overview](../README.md).
