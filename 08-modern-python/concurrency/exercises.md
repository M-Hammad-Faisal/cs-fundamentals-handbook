# Threads, Processes and Futures: Exercises

These problems go with the [Threads, Processes and Futures lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
from concurrent.futures import ThreadPoolExecutor, as_completed


```

</details>

## Problems

1. Write `fetch_all(urls, fetch, workers=8, timeout=1.0)` that returns `{url: result_or_exception}` using futures, never raising for a single failure.
2. Re-run the counter demo with `threads=2` and `per_thread=5`. Does the unsafe version always lose updates with so little work? Why does that make races dangerous?
3. Describe the difference between ending consumers with a `STOP` sentinel and using `task_done()`/`join()`.
4. For a task of 1 ms of pure CPU, would you use a `ProcessPoolExecutor`? Estimate the break-even.
5. Give two ways to avoid a deadlock between two locks.
6. Explain why `pool.map` returns results in input order but `as_completed` does not.

<details>
<summary>Solutions</summary>

1. ```python
   def fetch_all(urls, fetch, workers=8, timeout=1.0):
       out = {}
       with ThreadPoolExecutor(max_workers=workers) as pool:
           futures = {pool.submit(fetch, u): u for u in urls}
           for fut in as_completed(futures):
               url = futures[fut]
               try:
                   out[url] = fut.result(timeout=timeout)
               except Exception as exc:
                   out[url] = exc
       return out
   res = fetch_all(["a", "b", "c"], lambda u: 1 // 0 if u == "b" else u.upper())
   print({k: (v if not isinstance(v, Exception) else type(v).__name__) for k, v in sorted(res.items())})
   # {'a': 'A', 'b': 'ZeroDivisionError', 'c': 'C'}
   ```
2. With only 10 increments the threads usually finish one after another and the result is correct; the bug appears only under real contention. That is why races survive testing and show up in production under load: you must prevent them by design (locks, queues, no sharing), not by testing alone.
3. `task_done()`/`join()` waits until all queued work has been *processed* without sentinels; a sentinel additionally tells consumers to exit. Use `join()` when you only need to wait for completion, a sentinel when workers must terminate.
4. Probably not: starting a process and sending the arguments costs on the order of milliseconds (more for the first task), so a 1 ms task is dominated by overhead. Batch many such tasks per call (`chunksize`) or use vectorised native code instead; processes pay off for tasks of tens of milliseconds and up.
5. Always acquire locks in the same global order; or use a single lock; or use `lock.acquire(timeout=...)` and back off; or avoid holding one lock while waiting for another.
6. `map` is defined to yield results in the order of the inputs (it waits for the first, then the second, and so on); `as_completed` yields each future the moment it finishes, so fast tasks appear first.

</details>

### Synchronisation, Process Pools and Sub-interpreters

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import threading
from collections import deque
import subprocess, sys, tempfile, textwrap
from pathlib import Path
import math
from concurrent.futures import InterpreterPoolExecutor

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
# balance: 10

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
# peak inside: 3 | left inside: 0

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
# ['load', 'load', 'load', 'load', 'report', 'report', 'report', 'report']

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
# [0, 1, 2, 3, 4, 5]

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
# ['ada', 'bob'] | main thread has a user: False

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
# loaded 1 time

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
# [False, False]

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
# 1100 -900 200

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

with InterpreterPoolExecutor(max_workers=2) as pool:
    print(list(pool.map(math.factorial, [3, 4, 5])))
# [6, 24, 120]
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Threads, Processes and Futures in Practice](01-threads-processes-and-futures.md) · [Synchronisation, Process Pools and Sub-interpreters](02-synchronisation-processes-and-interpreters.md)
