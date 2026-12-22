# Manual Memory, Arenas and Ownership

**Prerequisites:** [Reference counting and CPython](01-reference-counting-and-cpython.md) and [Memory: stack and heap](../../00-foundations/computer-basics/memory-stack-heap.md).

## 1. In plain words

A garbage collector is one answer to "who returns the memory?". There are others:

| Answer | Who decides when memory is free |
|--------|---------------------------------|
| **Manual** (C) | You, by calling `free` |
| **Arena or region** | You, once, for a whole group |
| **Scope-based ownership** (C++, Rust) | The end of the owner's scope |
| **Garbage collection** | The runtime |

## 2. Manual management

In C you call `malloc` to get a block and `free` to return it. It is fast and predictable, but nothing checks you. The classic bugs:

- **Leak:** you never free. The program slowly eats memory.
- **Use after free:** you free a block, keep the pointer and use it. The memory may now belong to something else. The behaviour is undefined.
- **Double free:** freeing twice can corrupt the allocator's records and is a known source of security holes.
- **Invalid free:** freeing something that never came from `malloc`.

A simulated heap can report what a real one may silently allow:

```python
class SimHeap:
    def __init__(self):
        self.live, self.freed, self.log, self.next_addr = {}, set(), [], 1000

    def malloc(self, value):
        addr = self.next_addr
        self.next_addr += 1
        self.live[addr] = value
        return addr

    def free(self, addr):
        if addr in self.freed:
            self.log.append(f"double free of {addr}")
        elif addr not in self.live:
            self.log.append(f"invalid free of {addr}")
        else:
            del self.live[addr]
            self.freed.add(addr)

    def read(self, addr):
        if addr in self.freed:
            self.log.append(f"use after free of {addr}")
            return None
        return self.live[addr]

    def leaks(self):
        return sorted(self.live)                          # still allocated when the program ends

h = SimHeap()
a, b, c = h.malloc("user"), h.malloc("session"), h.malloc("cache")
h.free(a)
h.read(a)                                                 # bug 1: use after free
h.free(a)                                                 # bug 2: double free
h.free(c)                                                 # fine
print(h.log)
# ['use after free of 1000', 'double free of 1000']
print("leaked:", h.leaks())                               # bug 3: nobody freed the "session" block
# leaked: [1001]
```

Tools such as Valgrind and AddressSanitizer look for these errors at run time in C and C++ programs.

## 3. How an allocator finds space

`malloc` must choose a free block. A simple **first fit** allocator walks a list of holes and takes the first that is big enough, splitting off the rest. On `free`, neighbouring holes are merged (**coalescing**).

```python
class FirstFit:
    def __init__(self, size):
        self.holes = [(0, size)]                         # (start, length), sorted by start

    def alloc(self, n):
        for i, (start, length) in enumerate(self.holes):
            if length >= n:
                if length == n:
                    del self.holes[i]
                else:
                    self.holes[i] = (start + n, length - n)
                return start
        return None

    def free(self, start, n):
        merged = []
        for s, length in sorted(self.holes + [(start, n)]):
            if merged and merged[-1][0] + merged[-1][1] == s:
                merged[-1] = (merged[-1][0], merged[-1][1] + length)
            else:
                merged.append((s, length))
        self.holes = merged

mem = FirstFit(100)
p, q, r = mem.alloc(30), mem.alloc(30), mem.alloc(30)
mem.free(p, 30)
mem.free(r, 30)
print(mem.holes)
# [(0, 30), (60, 40)]
print(mem.alloc(50))
# None
mem.free(q, 30)
print(mem.holes)
# [(0, 100)]
print(mem.alloc(50))
# 0
```

With 70 units free in two holes a request for 50 failed: **external fragmentation**. Once the middle block was freed the holes merged. Operating systems handle the same problem at a larger scale with paging, described in [memory management and virtual memory](../../06-operating-systems/memory-virtual-memory/README.md).

## 4. Arenas (regions)

If many objects are born together and die together (one web request, one compiler pass, one game frame), do not track them one by one. An **arena** hands out space by bumping an index and frees **everything** in one reset. The risk is a **stale handle** that outlives the reset; the version below detects it with an epoch number.

```python
class Arena:
    def __init__(self, size):
        self.cells, self.top, self.epoch = [None] * size, 0, 0

    def alloc(self, value):
        if self.top == len(self.cells):
            raise MemoryError("arena full")
        self.cells[self.top] = value
        self.top += 1
        return (self.epoch, self.top - 1)                # a handle remembers its epoch

    def get(self, handle):
        epoch, index = handle
        if epoch != self.epoch:
            raise RuntimeError("stale handle: arena was reset")
        return self.cells[index]

    def reset(self):                                      # frees every allocation at once
        self.cells = [None] * len(self.cells)
        self.top, self.epoch = 0, self.epoch + 1

arena = Arena(8)
handles = [arena.alloc(f"tmp{i}") for i in range(5)]
print(arena.get(handles[2]), arena.top)
# tmp2 5
arena.reset()
print(arena.top)
# 0
try:
    arena.get(handles[2])
except RuntimeError as err:
    print(err)
# stale handle: arena was reset
```

(Python still manages the underlying objects here; the class models the idea.) Arenas are common in compilers, game engines and request-handling servers.

## 5. Scope-based release

C++ runs an object's **destructor** when it goes out of scope. The idiom is called RAII (resource acquisition is initialisation) and covers files and locks as well as memory. Rust's `drop` works the same way, and Python's `with` gives the same guarantee for resources.

## 6. Ownership and borrowing (Rust)

Rust frees memory with no collector, using rules the compiler checks:

- Every value has one **owner**. When the owner goes out of scope the value is dropped.
- Ownership can be **moved**. The old name can no longer be used, so there is no double free.
- Code can **borrow** by reference: either many read-only borrows or one mutable borrow at a time, and a borrow cannot outlive the owner.

A small run-time imitation shows the rules. Rust enforces them **before** the program runs; Python can only raise when a rule is broken.

```python
class Owned:
    def __init__(self, value, log):
        self.value, self.log, self.alive = value, log, True

    def move(self):
        self._check()
        self.alive = False                               # the old name gives up ownership
        return Owned(self.value, self.log)

    def read(self):
        self._check()
        return self.value

    def drop(self):
        self._check()
        self.alive = False
        self.log.append(f"dropped {self.value}")

    def _check(self):
        if not self.alive:
            raise RuntimeError("value used after move or drop")

log = []
first = Owned("buffer", log)
second = first.move()
try:
    first.read()
except RuntimeError as err:
    print(err)
# value used after move or drop
second.drop()
print(log)
# ['dropped buffer']
```

The borrow rule can be modelled too:

```python
class Borrowable:
    def __init__(self):
        self.readers, self.writer = 0, False

    def borrow(self):
        if self.writer:
            return "refused: being written"
        self.readers += 1
        return "ok"

    def borrow_mut(self):
        if self.writer or self.readers:
            return "refused: already borrowed"
        self.writer = True
        return "ok"

cell = Borrowable()
print(cell.borrow(), "|", cell.borrow(), "|", cell.borrow_mut())
# ok | ok | refused: already borrowed
```

The price of ownership is that you must structure code so that ownership is clear, which is harder for graphs. For shared ownership Rust offers reference-counted `Rc` and `Arc`, with `Weak` to break cycles. Cycles of `Rc` can still leak.

## 7. Comparing the strategies

| Strategy | Run-time cost | Pauses | Cycles | When freed | Main risk |
|----------|---------------|--------|--------|------------|-----------|
| Manual | Only the calls | None from a collector | You decide | When you say | Leaks, use after free, double free |
| Reference counting | Updates on reference changes | Small; long chains can stall | Not alone | Immediately | Leaked cycles |
| Tracing | Proportional to live data (plus sweep) | Yes, unless concurrent | Handled | At a later collection | Latency, extra memory |
| Arena | Very cheap | None | Freed together | On reset | Stale handles |
| Ownership | Checked at compile time | None | `Rc` can leak | A known point | Harder design |

## 8. What changes in real systems

- Real allocators keep separate lists for common sizes, so most requests need no search.
- Programs often mix strategies: an arena inside a garbage-collected language, or reference counting inside C.
- Languages with a collector still meet manual management at the edges, for example C extensions and memory-mapped files.

## 9. Common mistakes

- Using a pointer after `free` because "it seemed to work".
- Forgetting the error path: an early `return` that skips the `free`.
- Keeping a pointer to a local variable after its function has returned.
- Resetting an arena while something still holds a handle into it.
- Believing ownership or collection rules out every leak.

## 10. Two real-world examples

**Example 1: the crash that moved around.** A C program crashed in a different place each run. The cause was one use after free: a freed record was reused for something else, and the old pointer overwrote it. A run under AddressSanitizer reported the line of the bad write and the line of the earlier `free`.

**Example 2: per-request arenas.** A server built many small strings and records while answering each request. Giving each request an arena and resetting it after the reply removed the individual frees and with them a class of leaks on error paths.

## 11. Practice

1. With `SimHeap`, free an address that was never allocated, and check the log.
2. Change `FirstFit` into a best-fit allocator: choose the smallest hole that fits.
3. Show with `Arena` that allocating more than its size raises `MemoryError`.
4. Write a context manager that resets an arena at the end of a `with` block.
5. Show that moving an `Owned` value twice from the same name fails.
6. Add `release` and `release_mut` to `Borrowable`, and show a mutable borrow succeeding after the readers leave.

<details>
<summary>Solutions</summary>

1. ```python
   s = SimHeap()
   s.free(5)
   print(s.log)
   # ['invalid free of 5']
   ```
2. ```python
   class BestFit(FirstFit):
       def alloc(self, n):
           fits = [(length, start) for start, length in self.holes if length >= n]
           if not fits:
               return None
           length, start = min(fits)
           i = self.holes.index((start, length))
           if length == n:
               del self.holes[i]
           else:
               self.holes[i] = (start + n, length - n)
           return start

   m = BestFit(100)
   x, gap, z, tail = m.alloc(40), m.alloc(10), m.alloc(25), m.alloc(25)
   m.free(x, 40); m.free(z, 25)
   print(m.holes)
   # [(0, 40), (50, 25)]
   print(m.alloc(20))
   # 50
   ```
   First fit would have returned 0. Best fit picks the 25-unit hole and keeps the 40-unit one whole.
3. ```python
   tiny = Arena(1)
   tiny.alloc("one")
   try:
       tiny.alloc("two")
   except MemoryError as err:
       print(err)
   # arena full
   ```
4. ```python
   from contextlib import contextmanager

   @contextmanager
   def scope(arena):
       try:
           yield arena
       finally:
           arena.reset()

   pool = Arena(4)
   with scope(pool) as s:
       s.alloc("x")
   print(pool.top)
   # 0
   ```
5. ```python
   one = Owned("v", [])
   one.move()
   try:
       one.move()
   except RuntimeError as err:
       print(err)
   # value used after move or drop
   ```
6. ```python
   class Releasable(Borrowable):
       def release(self):
           self.readers -= 1
       def release_mut(self):
           self.writer = False

   box = Releasable()
   box.borrow()
   box.release()
   print(box.borrow_mut())
   # ok
   ```

</details>

## 12. Check yourself

1. Name three bugs of manual memory management.
2. What is external fragmentation?
3. What does coalescing do?
4. When is an arena a good choice, and what is its risk?
5. What does ownership in Rust guarantee?
6. How does a move prevent double free?
7. What is RAII?

<details>
<summary>Answers</summary>

1. Leak, use after free, double free (also invalid free).
2. Enough total free space, but split into pieces too small for a request.
3. It merges neighbouring free blocks into one.
4. When many objects die together; a handle that outlives the reset.
5. Each value has one owner and is dropped when it goes out of scope; borrows cannot outlive it.
6. The old name can no longer be used, so only the new owner drops the value.
7. Tying the release of a resource to the end of an object's scope.

</details>

[Back to Languages and Compilers](../README.md)
