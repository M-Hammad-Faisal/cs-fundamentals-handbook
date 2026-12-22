# Synchronisation, Process Pools and Sub-interpreters

**Prerequisites:** [threads, processes and futures in practice](01-threads-processes-and-futures.md), [race conditions and synchronization](../../06-operating-systems/concurrency-deadlocks/01-race-conditions-and-synchronization.md), [deadlock](../../06-operating-systems/concurrency-deadlocks/02-deadlock.md). **You will learn:** the other tools in `threading` (`RLock`, `Semaphore`, `Condition`, `Barrier`, `local`), how to avoid and detect **deadlock**, how to run your own functions in a **process pool** (start methods, pickling, initialisers, batching, shared memory), and what **sub-interpreters** and **free-threaded Python** change.

## 1. In plain words

A `Lock` is one key to one room. Real programs need other arrangements:

| Everyday picture | Tool | Use it when |
|------------------|------|-------------|
| A key you may use again while you already hold it | `RLock` | a locked method calls another locked method |
| A car park with 3 spaces | `Semaphore(3)` | at most N threads may use something at once |
| A waiting room with a "now serving" bell | `Condition` | sleep until some state becomes true |
| Friends waiting at the door until everyone arrives | `Barrier(n)` | all n workers must finish a phase before any starts the next |
| A private locker for each worker | `threading.local` | each thread needs its own connection or buffer |

For processes the picture changes: each worker lives in a **separate house**. You cannot hand it an object, only post it a copy.

## 2. `Lock` versus `RLock`

A plain `Lock` does not remember who holds it. If the holder asks for it again, it waits for itself for ever. A **re-entrant lock** (`RLock`) counts how many times its owner has taken it.

```python
import threading

plain = threading.Lock()
with plain:
    print("second acquire of Lock:", plain.acquire(blocking=False))
# second acquire of Lock: False

class Account:
    def __init__(self):
        self.lock = threading.RLock()
        self.balance = 0

    def deposit(self, amount):
        with self.lock:
            self.balance += amount

    def deposit_twice(self, amount):
        with self.lock:              # held once
            self.deposit(amount)     # taken again by the same thread: fine with RLock
            self.deposit(amount)

acct = Account()
acct.deposit_twice(5)
print("balance:", acct.balance)
# balance: 10
```

## 3. Limiting and coordinating: `Semaphore` and `Barrier`

A **semaphore** holds a number of permits. `with` takes one and gives it back.

```python
import threading

permits = threading.Semaphore(3)
state_lock = threading.Lock()
active = 0
peak = 0
all_in = threading.Barrier(3)         # releases threads in groups of 3

def use_connection():
    global active, peak
    with permits:                     # at most 3 threads inside
        with state_lock:
            active += 1
            peak = max(peak, active)
        all_in.wait(timeout=5)        # proves 3 really are inside together
        with state_lock:
            active -= 1

workers = [threading.Thread(target=use_connection) for _ in range(9)]
for w in workers:
    w.start()
for w in workers:
    w.join()
print("peak inside:", peak, "| left inside:", active)
# peak inside: 3 | left inside: 0
```

Nine threads went through in three groups of three. A `BoundedSemaphore` also raises `ValueError` if you release more often than you acquired, which catches bugs.

A **barrier** separates phases. Here no thread starts "report" until every thread has finished "load":

```python
import threading

log = []
barrier = threading.Barrier(4)

def phased(i):
    log.append(("load", i))
    barrier.wait(timeout=5)
    log.append(("report", i))

ts = [threading.Thread(target=phased, args=(i,)) for i in range(4)]
for t in ts:
    t.start()
for t in ts:
    t.join()
print([kind for kind, _ in log])
# ['load', 'load', 'load', 'load', 'report', 'report', 'report', 'report']
```

## 4. Waiting for a condition

Sometimes a thread must wait until some **state** is true ("the buffer has room"). A loop with `sleep` wastes time and reacts late. A **`Condition`** is a lock plus a waiting room: `wait_for` releases the lock, sleeps, and takes it back when the predicate becomes true.

```python
import threading
from collections import deque

class BoundedBuffer:
    def __init__(self, size):
        self.items = deque()
        self.size = size
        self.changed = threading.Condition()

    def put(self, item):
        with self.changed:
            self.changed.wait_for(lambda: len(self.items) < self.size)
            self.items.append(item)
            self.changed.notify_all()      # wake anyone waiting for data

    def get(self):
        with self.changed:
            self.changed.wait_for(lambda: self.items)
            item = self.items.popleft()
            self.changed.notify_all()      # wake anyone waiting for room
            return item

buffer = BoundedBuffer(2)
got = []
consumer = threading.Thread(target=lambda: got.extend(buffer.get() for _ in range(6)))
consumer.start()
for n in range(6):
    buffer.put(n)
consumer.join()
print(got)
# [0, 1, 2, 3, 4, 5]
```

In real code use `queue.Queue`, which is exactly this, already written and tested. Reach for `Condition` when the thing you wait for is not "an item in a queue".

## 5. Thread-local data and one-time setup

`threading.local()` is an object whose attributes are **separate in each thread**. It suits things that must not be shared, such as a `sqlite3` connection.

```python
import threading

local = threading.local()
seen = []

def handle(name):
    local.user = name              # visible only to this thread
    seen.append(local.user)

ts = [threading.Thread(target=handle, args=(n,)) for n in ("ada", "bob")]
for t in ts:
    t.start()
for t in ts:
    t.join()
print(sorted(seen), "| main thread has a user:", hasattr(local, "user"))
# ['ada', 'bob'] | main thread has a user: False
```

Thread-local values live as long as the thread. In a pool, threads are reused, so a value set for one task is still there for the next. Clear it, or use `contextvars` for per-request data.

"Create it once, on first use" is a classic race: two threads both see `None` and both create. Check, lock, check again:

```python
import threading

_config = None
_config_lock = threading.Lock()
loads = []

def get_config():
    global _config
    if _config is None:                  # fast path, no lock
        with _config_lock:
            if _config is None:          # check again: someone may have won
                loads.append("load")
                _config = {"debug": False}
    return _config

ts = [threading.Thread(target=get_config) for _ in range(20)]
for t in ts:
    t.start()
for t in ts:
    t.join()
print("loaded", len(loads), "time")
# loaded 1 time
```

## 6. Deadlock: provoke it safely, then fix it

Two locks taken in opposite orders can leave two threads each holding one and wanting the other. This demo uses a barrier to force the unlucky timing, and a `timeout` so the program survives:

```python
import threading

a, b = threading.Lock(), threading.Lock()
both_hold_one = threading.Barrier(2)
both_tried = threading.Barrier(2)
outcome = []

def grab(first, second):
    with first:
        both_hold_one.wait(timeout=5)
        ok = second.acquire(timeout=0.2)     # without a timeout this waits for ever
        outcome.append(ok)
        both_tried.wait(timeout=5)           # keep the first lock until both have tried
        if ok:
            second.release()

t1 = threading.Thread(target=grab, args=(a, b))
t2 = threading.Thread(target=grab, args=(b, a))
t1.start(); t2.start(); t1.join(); t2.join()
print(outcome)
# [False, False]
```

The fix is a **single global order**. Sort the locks by something stable before taking them:

```python
import threading

class Wallet:
    def __init__(self, number, balance):
        self.number, self.balance = number, balance
        self.lock = threading.Lock()

def transfer(src, dst, amount):
    first, second = sorted((src, dst), key=lambda w: w.number)
    with first.lock, second.lock:
        src.balance -= amount
        dst.balance += amount

x, y = Wallet(1, 100), Wallet(2, 100)

def many(src, dst, amount):
    for _ in range(1000):
        transfer(src, dst, amount)

ts = [threading.Thread(target=many, args=(x, y, 1)), threading.Thread(target=many, args=(y, x, 2))]
for t in ts:
    t.start()
for t in ts:
    t.join()
print(x.balance, y.balance, x.balance + y.balance)
# 1100 -900 200
```

The total is conserved and nothing hangs. Balances can go negative because this example has no overdraft check; add one inside the `with`.

## 7. Process pools with your own functions

A child process must be able to **find** your function, so it is pickled by name (`module.function`) and imported in the child. How the child starts is the **start method**:

| Start method | How the child begins | Notes |
|--------------|----------------------|-------|
| `spawn` | a fresh interpreter that re-imports your main module | default on Windows and macOS |
| `forkserver` | forked from a clean helper process, then imports | default on other POSIX systems, including Linux, since Python 3.14 |
| `fork` | a copy of the parent's memory | fast, but unsafe if the parent has threads; now opt-in |

With `spawn` and `forkserver`, functions typed into an interactive session cannot be found, and the `if __name__ == "__main__":` guard is essential. So the honest way to show it is a real file. This block writes one and runs it:

```python
import subprocess, sys, tempfile, textwrap
from pathlib import Path

def run_script(source):
    with tempfile.TemporaryDirectory() as folder:
        path = Path(folder) / "demo.py"
        path.write_text(textwrap.dedent(source))
        done = subprocess.run([sys.executable, str(path)], capture_output=True, text=True, timeout=60)
    print(done.stdout or done.stderr, end="")

run_script('''
    from concurrent.futures import ProcessPoolExecutor

    PREFIX = None

    def setup(prefix):                 # runs once in each worker
        global PREFIX
        PREFIX = prefix

    def label(n):
        return f"{PREFIX}{n}"

    if __name__ == "__main__":
        PREFIX = "set-in-parent"
        with ProcessPoolExecutor(2, initializer=setup, initargs=("job-",)) as pool:
            print(list(pool.map(label, range(5), chunksize=2)))
        print("parent still has:", PREFIX)
        with ProcessPoolExecutor(1) as pool:
            try:
                pool.submit(lambda: 1).result()
            except Exception as exc:
                print("lambda failed:", "pickle" in str(exc).lower())
''')
# ['job-0', 'job-1', 'job-2', 'job-3', 'job-4']
# parent still has: set-in-parent
# lambda failed: True
```

Three lessons in one run:

- **`initializer`** is where a worker loads a model or opens a connection once, instead of once per task.
- Changing a global in a worker **does not change the parent's**. Results must come back as return values.
- **Lambdas cannot be pickled**, so use module-level functions.

`chunksize` sends inputs in batches. With 10,000 tiny tasks and `chunksize=1` there are 10,000 round trips; with `chunksize=500` there are 20.

## 8. Shared memory

Copying a large block of data to each worker costs time and memory. `multiprocessing.shared_memory` gives several processes a view of the **same bytes**.

This reuses `run_script` from section 7.

```python
run_script('''
    from multiprocessing import Process, shared_memory

    def double(name, count):
        block = shared_memory.SharedMemory(name=name)
        for i in range(count):
            block.buf[i] *= 2
        block.close()

    if __name__ == "__main__":
        block = shared_memory.SharedMemory(create=True, size=5)
        block.buf[:5] = bytes([1, 2, 3, 4, 5])
        child = Process(target=double, args=(block.name, 5))
        child.start()
        child.join()
        print(list(block.buf[:5]), child.exitcode)
        block.close()
        block.unlink()                # free it: exactly once, by the owner
''')
# [2, 4, 6, 8, 10] 0
```

Shared memory is shared state again, so two writers need a `multiprocessing.Lock`.

## 9. Sub-interpreters and free-threaded Python

Python 3.14 added `InterpreterPoolExecutor`. Each worker thread runs its own **interpreter** inside one process, each with its own GIL, so CPU work can run in parallel. Objects are still not shared: arguments and results are copied, as with processes.

```python
import math
from concurrent.futures import InterpreterPoolExecutor

with InterpreterPoolExecutor(max_workers=2) as pool:
    print(list(pool.map(math.factorial, [3, 4, 5])))
# [6, 24, 120]
```

| | Threads | Interpreters | Processes |
|--|---------|--------------|-----------|
| Processes used | one | one | one per worker |
| GIL | shared (classic build) | one per interpreter | one per process |
| Sharing objects | direct | copied | copied |
| A hard crash | takes down the program | takes down the program | breaks the pool, parent survives |
| Extension module support | all | only modules that opt in | all |

A **free-threaded** build of CPython (officially supported from 3.14, installed separately, often as `python3.14t`) removes the GIL so that ordinary threads run in parallel. Locks then matter even more: the GIL never made your multi-step updates safe, but without it races show up sooner. An extension module that does not declare itself safe can switch the GIL back on. Check at run time with `sys._is_gil_enabled()`.

## 10. What changes in real systems

- Web servers usually run several **worker processes**, so an in-memory lock protects only one of them. Cross-process or cross-machine exclusion needs the database or a lock service (see [fencing tokens](../../11-distributed-systems/leader-election-and-leases/02-fencing-tokens-and-distributed-locks.md)).
- Containers may limit CPUs. `os.process_cpu_count()` (3.13+) respects CPU affinity, though not every kind of container quota, so make pool sizes configurable.
- A worker killed by the operating system (often out of memory) breaks the whole `ProcessPoolExecutor`, which then raises `BrokenProcessPool`. Create a new pool and retry only work that is safe to repeat.
- Set timeouts on lock waits and results in services, and log when they fire.

## 11. Common mistakes

- Using `Lock` where a method calls another method that takes the same lock (use `RLock`, or split out an unlocked helper).
- Calling `Condition.wait()` without a loop or `wait_for`, so a wake-up with a false predicate is treated as true.
- Taking two locks in different orders in different places.
- Expecting a global changed in a worker process to be visible in the parent.
- Forgetting `unlink()` on shared memory, or calling it from every worker.
- Starting a process pool per request: create it once and reuse it.
- Assuming the GIL made code thread-safe.

## 12. Two real-world examples

**Example 1: The rate-limited API.** A batch job used 40 threads, but the supplier allowed 5 calls at once. One `Semaphore(5)` around the call kept the other 35 threads free to parse responses, and the supplier stopped returning errors.

**Example 2: The nightly hang.** A stock system locked "source shelf then destination shelf". Two moves in opposite directions occasionally froze both. Sorting the two shelf ids before locking removed the hang, and a lock timeout with a log message would have found it sooner.

## 13. Practice

1. Write a `once(func)` decorator that runs `func` only once even if many threads call it, returning the same result to all.
2. Change `BoundedBuffer` to `notify()` instead of `notify_all()`. With one condition shared by producers and consumers, why is that risky?
3. Three threads must each take locks from `{A, B, C}`. State a rule that makes deadlock impossible and explain why it works.
4. Write a semaphore-based function `run_limited(func, items, limit)` that uses one thread per item but runs at most `limit` calls at once, returning results in input order.
5. A worker appends to a module-level list and the parent finds it empty. Why, and what are two fixes?
6. When would you choose an interpreter pool over a process pool, and when not?

<details>
<summary>Solutions</summary>

1. ```python
   import threading
   from functools import wraps
   def once(func):
       lock, box = threading.Lock(), []
       @wraps(func)
       def wrapper():
           with lock:
               if not box:
                   box.append(func())
           return box[0]
       return wrapper
   calls = []
   @once
   def build():
       calls.append(1)
       return "built"
   ts = [threading.Thread(target=build) for _ in range(10)]
   for t in ts:
       t.start()
   for t in ts:
       t.join()
   print(build(), len(calls))
   # built 1
   ```
2. `notify()` wakes one waiter, chosen by the implementation. It may wake a producer when a consumer was needed; that producer goes back to sleep and nobody who could make progress is awake. Use two conditions on one lock ("not full" and "not empty"), or `notify_all()`.
3. Always take locks in alphabetical order. A cycle of waiting would need someone holding a later lock while waiting for an earlier one, which the rule forbids.
4. ```python
   import threading
   def run_limited(func, items, limit):
       gate = threading.Semaphore(limit)
       out = [None] * len(items)
       def work(i, item):
           with gate:
               out[i] = func(item)
       ts = [threading.Thread(target=work, args=(i, x)) for i, x in enumerate(items)]
       for t in ts:
           t.start()
       for t in ts:
           t.join()
       return out
   print(run_limited(str.upper, ["a", "b", "c"], 2))
   # ['A', 'B', 'C']
   ```
   Exceptions are lost here (their slot stays `None`); `ThreadPoolExecutor(max_workers=limit)` is the better real tool.
5. The worker has its own copy of the module. Return the data from the function, or use a `multiprocessing.Queue` or manager object.
6. Choose interpreters for CPU-bound pure-Python work where lower start-up and memory cost matter and every extension you import supports them. Choose processes for crash isolation or when a library does not support sub-interpreters.

</details>

## 14. Check yourself

1. Why does a plain `Lock` deadlock when its holder acquires it again?
2. What does `Semaphore(3)` guarantee?
3. What does `Condition.wait_for` do with the lock while it waits?
4. What is `threading.local` for, and what is the trap with pools?
5. Name two ways to prevent or escape a deadlock.
6. Why must a function sent to a process pool be defined at module level?
7. What is the default start method on Linux from Python 3.14, and on macOS?
8. Do sub-interpreters share objects?

<details>
<summary>Answers</summary>

1. It does not record an owner, so the second acquire waits for a release that can only come from the same, now blocked, thread.
2. At most three holders of a permit at any moment.
3. It releases the lock while sleeping and reacquires it before returning.
4. Separate data per thread (for example one connection each); pool threads are reused, so old values remain for the next task.
5. Take locks in one global order; use acquire timeouts and back off.
6. It is pickled by its module and name, and the child imports it; lambdas and local functions have no importable name.
7. `forkserver` on Linux; `spawn` on macOS.
8. No. Values passed between them are copied.

</details>

[Back to Modern Python](../README.md)
