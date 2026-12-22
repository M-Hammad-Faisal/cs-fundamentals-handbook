# Messaging and Storage: One-Page Summary

## Key facts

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

## Pitfalls

- Expecting global ordering across partitions.
- More consumers than partitions (the extras sit idle).
- Committing offsets before the work is durable.
- Forgetting that a Bloom filter cannot delete items and can say "maybe" for absent keys.
- Ignoring compaction cost and write amplification.
- Aggregating by processing time when the question is about when things happened.
- Assuming events arrive in order.
- Treating a window result as final while allowing late updates.

## Self-check

- **What makes an append-only log useful, and how does it differ from a queue?** It is ordered, fast to write, replicable and replayable because records are retained; a classic queue deletes a message once consumed.
- **How do you get at-most-once and at-least-once delivery from the same consumer loop?** Commit the offset before processing for at-most-once (a crash loses the record); process first and commit after for at-least-once (a crash reprocesses it).
- **What does a partition key guarantee, and what does it not?** All records with the same key go to the same partition and stay in order there; there is no ordering across partitions.
- **How many consumers in a group can usefully read a topic with 6 partitions?** Six: each partition is read by one consumer of the group, so extra consumers are idle.
- **Outline the LSM write and read paths.** Write: append to the WAL and update the memtable, flush to an SSTable when full. Read: memtable, then SSTables newest to oldest; background compaction merges files.
- **What is a tombstone and why is it needed?** A deletion marker that shadows older versions in earlier files; without it a deleted key would reappear.
- **What is the difference between event time and processing time?** Event time is when it happened; processing time is when the program handles it.
- **Why are processing-time results not reproducible on replay?** Replaying runs at a different time and speed, so events fall into different buckets.
- **How do tumbling, sliding and session windows differ?** Tumbling: fixed and non-overlapping; sliding: fixed and overlapping; session: per key, ended by a gap of inactivity.
- **What does a watermark claim, and what happens when it passes a window's end?** That events older than it are not expected; the window is closed and its result emitted.
- **What do you gain and lose by increasing the allowed delay?** Fewer late events, at the cost of later results and more state held.
- **Why must a checkpoint hold the offset as well as the state?** So that recovery replays exactly the input not yet reflected in the state, without skipping or double counting.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Logs, Queues and LSM Trees](01-logs-queues-and-lsm-trees.md) · [Stream Processing](02-stream-processing-windows-watermarks-and-backpressure.md)
