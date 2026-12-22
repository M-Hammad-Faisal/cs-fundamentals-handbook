# Threads, Processes and Futures

Choosing and using concurrency in Python: which tool fits I/O-bound and CPU-bound work, how to use `concurrent.futures`, and how to avoid races.

## Detailed lessons

- [Threads, processes and futures in practice](01-threads-processes-and-futures.md): measured speed-ups, futures and errors, a race condition and its fix, producer-consumer queues, clean shutdown
- [Synchronisation, process pools and sub-interpreters](02-synchronisation-processes-and-interpreters.md): `RLock`, `Semaphore`, `Condition`, `Barrier`, deadlock, start methods, shared memory, free-threaded Python

The rest of this page is the concept overview and quick reference.

## 1. The one question to ask

Picture a kitchen. One cook waiting for water to boil can chop onions meanwhile: the waiting overlaps. But if every job is chopping, one cook with one knife is the limit, and you need more cooks with their own boards.

So ask: **is my program waiting, or computing?**

| Kind of work | Examples | Reach for |
|--------------|----------|-----------|
| **I/O-bound** (waiting) | web requests, database queries, file downloads | threads, or `asyncio` |
| **CPU-bound** (computing) | parsing, image resizing in Python, simulations | processes (or native code that releases the GIL) |

**Concurrency** means several tasks are in progress over the same period. **Parallelism** means they execute at the same instant on different cores. This topic covers threads, processes and futures; `asyncio` has its own page, [concurrency in Python](../async-concurrency/README.md).

## 2. The GIL in one paragraph

In the standard build of CPython, a **Global Interpreter Lock** lets one thread at a time run Python code in an interpreter. A thread gives it up while it waits for I/O, so waiting threads overlap. Computing threads only take turns. Python 3.14 also supports a separate **free-threaded** build without the GIL. The [internals lesson](../internals/01-python-data-model-and-internals.md) explains more.

## 3. Pools and futures

A **pool** is a fixed team of workers. You hand it jobs; it hands back **futures**, which are receipts for results that are not ready yet.

```python
from concurrent.futures import ThreadPoolExecutor

def double(n):
    return n * 2

with ThreadPoolExecutor(max_workers=4) as pool:
    print(list(pool.map(double, [1, 2, 3])))
    ticket = pool.submit(double, 21)
    print(ticket.result())
# [2, 4, 6]
# 42
```

`map` returns results in input order. `submit` gives you one future at a time. The `with` block waits for running work before it exits.

## 4. Errors travel inside the future

An exception in a worker is stored, then raised again where you ask for the result. If you never ask, you never hear about it.

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor() as pool:
    future = pool.submit(int, "not a number")

print(type(future.exception()).__name__)
# ValueError
```

## 5. Shared memory needs care

Threads see the same variables. An update such as `total += 1` reads, adds and writes, and another thread can slip in between. Three defences, best first:

1. **Do not share**: give each task its input and take back its return value.
2. **Pass messages** through a `queue.Queue`.
3. **Lock** the shared data.

```python
import threading

total = 0
lock = threading.Lock()

def add_many():
    global total
    for _ in range(10_000):
        with lock:
            total += 1

threads = [threading.Thread(target=add_many) for _ in range(4)]
for t in threads:
    t.start()
for t in threads:
    t.join()
print(total)
# 40000
```

| Primitive | In one line |
|-----------|-------------|
| `Lock` / `RLock` | one at a time (`RLock` may be re-taken by its owner) |
| `Semaphore(n)` | at most n at a time |
| `Event` | a flag others can wait for |
| `Condition` | wait until some state becomes true |
| `Barrier(n)` | wait until n threads arrive |
| `queue.Queue` | hand items over safely, with backpressure |

## 6. Processes and interpreters

A process has its own memory and its own interpreter, so it runs in parallel but cannot see your variables. Arguments and results are **pickled** (turned into bytes) and copied across. That is why functions must be defined at module level, why a script needs `if __name__ == "__main__":`, and why very small jobs can be slower in processes than in a plain loop. Python 3.14 also offers `InterpreterPoolExecutor`: several interpreters inside one process, each with its own GIL.

## 7. Where this appears in real systems

- Web servers run several worker processes, and each may run threads or an event loop.
- A script that checks many URLs uses a thread pool with a limit.
- A video or image pipeline uses a process pool for the heavy step and queues between stages.
- Services shut down by setting an event, finishing current work and joining threads.

## 8. Common mistakes

- Using threads to speed up pure-Python computation on the standard build.
- Never calling `.result()`, so failures vanish.
- Believing the GIL makes `+=` or "check then act" safe.
- Starting a thread per item instead of using a bounded pool.
- Taking two locks in different orders (deadlock).
- Passing lambdas or open connections to a process pool.

## 9. Choosing quickly

```text
Waiting on the network or disk?
  yes: libraries are async and there are very many connections -> asyncio
       otherwise                                                -> ThreadPoolExecutor
  no, computing:
       in a native library that releases the GIL                -> threads may be enough
       in pure Python                                           -> ProcessPoolExecutor
Is each job tiny?  batch the jobs, or stay sequential.
```

Then measure. A plain loop that is fast enough beats a pool you have to debug.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Which tool for I/O-bound work and which for CPU-bound work, and why? | Threads or asyncio for I/O-bound work (waiting overlaps, the GIL is released while waiting); processes for CPU-bound work (each has its own interpreter and GIL). |
| What is a future, and what happens to an exception raised in a worker? | A placeholder for a result that will arrive; the exception is stored and re-raised when you call `.result()` (so you must call it). |
| Why are process pools slower to start, and what must be true of their arguments? | Each worker is a new interpreter and arguments and results are serialised; so arguments must be picklable (no lambdas, open files, connections). |
| How does a lock fix `counter += 1`? | It makes the read-modify-write sequence atomic: only one thread can be inside the critical section at a time. |
| What does a bounded queue give you? | Backpressure: producers block when consumers fall behind, bounding memory and latency. |
| How do you stop a thread? | You cannot kill it; set an `Event` that it checks between units of work, then `join()` it. |
| How do you avoid deadlock with two locks? | Always take them in one global order; acquire timeouts help you escape and notice. |
| What limits how many threads use something at once? | A `Semaphore(n)`, or a pool with `max_workers=n`. |
| What are sub-interpreters and free-threaded Python? | Two newer routes to parallelism: isolated interpreters in one process, and a CPython build without the GIL. |

Related: [asyncio and the concurrency overview](../async-concurrency/README.md), [processes and threads (OS)](../../06-operating-systems/processes-threads/README.md), [the GIL](../internals/01-python-data-model-and-internals.md).

Back to the [part overview](../README.md).
