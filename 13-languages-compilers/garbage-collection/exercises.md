# Garbage Collection: Exercises

These problems go with the [Garbage Collection lesson](README.md). Try each one before opening its solution.

## Problems

### Reference Counting and CPython

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import sys
import gc, weakref
from contextlib import contextmanager

class RCHeap:
    def __init__(self):
        self.refs, self.rc, self.freed = {}, {}, []       # outgoing references, counters, order of freeing

    def new(self, name):
        self.refs[name], self.rc[name] = [], 0

    def link(self, src, dst):                             # src=None means "a variable in the program"
        if src is not None:
            self.refs[src].append(dst)
        self.rc[dst] += 1

    def unlink(self, src, dst):
        if src is not None:
            self.refs[src].remove(dst)
        self._decrement(dst)

    def _decrement(self, name):
        self.rc[name] -= 1
        if self.rc[name] == 0:
            self.freed.append(name)
            del self.rc[name]
            for child in self.refs.pop(name):             # freeing an object releases its references
                self._decrement(child)

chain = RCHeap()
for n in "abc":
    chain.new(n)
chain.link(None, "a"); chain.link("a", "b"); chain.link("b", "c")
chain.unlink(None, "a")                                   # the program drops its only reference to a
# ['a', 'b', 'c']

shared = RCHeap()
for n in ("list1", "list2", "item"):
    shared.new(n)
shared.link(None, "list1"); shared.link(None, "list2")
shared.link("list1", "item"); shared.link("list2", "item")
shared.unlink(None, "list1")
# ['list1'] 1
shared.unlink(None, "list2")
# ['list1', 'list2', 'item']

cyc = RCHeap()
cyc.new("x"); cyc.new("y")
cyc.link(None, "x"); cyc.link("x", "y"); cyc.link("y", "x")    # x -> y -> x
cyc.unlink(None, "x")                                    # the program lets go of x
# [] {'x': 1, 'y': 1}

data = [1, 2, 3]
before = sys.getrefcount(data)
alias = data
holder = {"key": data}
# 2
del alias, holder
# 0

gc.disable()                                              # only for this demo; keep it enabled in real programs

class Node:
    def __init__(self, name):
        self.name, self.other = name, None

a = Node("a")
alive = weakref.ref(a)
# True
del a                                                     # the only strong reference is gone: count hits zero
# None

x, y = Node("x"), Node("y")
x.other, y.other = y, x                                   # x <-> y
probe = weakref.ref(x)
del x, y                                                  # no outside names left, but each still holds the other
# False
found = gc.collect()                                      # the cycle collector finds the unreachable group
# True True

loop = []
loop.append(loop)
del loop
# True

def find_cyclic_garbage(rc, refs):
    outside = dict(rc)
    for src in refs:
        for dst in refs[src]:
            outside[dst] -= 1                            # discount references from inside the group
    keep = [n for n, count in outside.items() if count > 0]
    reached = set()
    while keep:
        n = keep.pop()
        if n not in reached:
            reached.add(n)
            keep.extend(refs[n])
    return sorted(set(rc) - reached)

refs = {"x": ["y"], "y": ["x"], "p": ["q"], "q": ["p"]}
rc = {"x": 1, "y": 1, "p": 2, "q": 1}                    # p has one extra reference from a variable
# ['x', 'y']

log = []

class Resource:
    def __init__(self, name):
        self.name = name
    def __del__(self):
        log.append(f"finalised {self.name}")

r = Resource("r1")
del r
# ['finalised r1']
p, q = Resource("p"), Resource("q")
p.peer, q.peer = q, p                                     # a cycle of two objects that have __del__
del p, q
# ['finalised r1']
gc.collect()
# ['finalised p', 'finalised q']

cache = weakref.WeakValueDictionary()

class Image:
    def __init__(self, path):
        self.path = path

img = Image("cat.png")
cache["cat"] = img
# True
del img                                                   # the cache's weak reference does not keep it alive
# False 0

notes = []
item = Image("dog.png")
weakref.finalize(item, notes.append, "dog released")
del item
# ['dog released']

events = []

@contextmanager
def opened(name):
    events.append(f"open {name}")
    try:
        yield name
    finally:
        events.append(f"close {name}")                   # runs even if the body raises

try:
    with opened("file1"):
        raise ValueError("boom")
except ValueError:
    pass
# ['open file1', 'close file1']
gc.enable()
```

</details>

1. In `RCHeap`, link `None -> a`, `a -> b`, `a -> c`, `b -> c`, then unlink `None -> a`. Predict the freeing order and check it.
2. This `Document` lives on after `del doc`. Find the cause and fix it: `class Page: __init__(self, doc): self.doc = doc` and `class Document: __init__(self): self.pages = [Page(self)]`.
3. Use `find_cyclic_garbage` on `refs = {"a": ["b"], "b": ["c"], "c": ["a"]}` where `c` also has one reference from a variable. What is garbage?
4. Show with a `weakref` that an object stored in an ordinary list stays alive after its name is deleted, and dies when the list is cleared.
5. Write a `Subject` class that holds observers in a `weakref.WeakSet`, and show that a deleted observer is no longer notified.
6. Add a method to a subclass of `RCHeap` that returns the names still alive, and use it to show the leaked members of a three-object cycle.

<details>
<summary>Solutions</summary>

1. ```python no-run
   h = RCHeap()
   for n in "abc":
       h.new(n)
   h.link(None, "a"); h.link("a", "b"); h.link("a", "c"); h.link("b", "c")
   h.unlink(None, "a")
   print(h.freed)
   # ['a', 'b', 'c']
   ```
   `a` releases `b` first. Freeing `b` drops one of `c`'s two references; then `a` releases its own reference to `c`, which reaches zero.
2. Each page points back to its document: a cycle. Make the back-reference weak.
   ```python no-run
   class Page:
       def __init__(self, doc):
           self._doc = weakref.ref(doc)
       @property
       def doc(self):
           return self._doc()                            # None if the document has gone

   class Document:
       def __init__(self):
           self.pages = [Page(self)]

   doc = Document()
   gone = weakref.ref(doc)
   del doc
   print(gone())
   # None
   ```
3. Nothing: `c` is held from outside, and `c` reaches `a`, which reaches `b`.
   ```python no-run
   print(find_cyclic_garbage({"a": 1, "b": 1, "c": 2}, {"a": ["b"], "b": ["c"], "c": ["a"]}))
   # []
   ```
   `c` has count 2 (one from `b`, one from the variable).
4. ```python no-run
   thing = Node("t")
   watch = weakref.ref(thing)
   keeper = [thing]
   del thing
   print(watch() is not None)
   # True
   keeper.clear()
   print(watch())
   # None
   ```
5. ```python no-run
   class Subject:
       def __init__(self):
           self.observers = weakref.WeakSet()
       def notify(self):
           return sorted(o.name for o in self.observers)

   s = Subject()
   first, second = Node("first"), Node("second")
   s.observers.add(first); s.observers.add(second)
   print(s.notify())
   # ['first', 'second']
   del first
   print(s.notify())
   # ['second']
   ```
6. ```python no-run
   class Inspectable(RCHeap):
       def alive(self):
           return sorted(self.rc)

   h = Inspectable()
   for n in "abc":
       h.new(n)
   h.link(None, "a"); h.link("a", "b"); h.link("b", "c"); h.link("c", "a")
   h.unlink(None, "a")
   print(h.alive())
   # ['a', 'b', 'c']
   ```

</details>

### Tracing Collectors

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

def mark(heap, roots):
    marked, stack = set(), list(roots)
    while stack:
        name = stack.pop()
        if name not in marked:
            marked.add(name)
            stack.extend(heap[name])                     # follow every outgoing reference
    return marked

def sweep(heap, marked):
    garbage = sorted(set(heap) - marked)
    for name in garbage:
        del heap[name]
    return garbage

graph = {"A": ["B"], "B": ["C"], "C": ["B"],             # B and C form a cycle, reachable from A
         "D": ["E"], "E": ["D"],                         # D and E form a cycle nobody can reach
         "F": ["C"], "G": []}
roots = ["A", "F"]
marked = mark(graph, roots)
# ['A', 'B', 'C', 'F']
# ['D', 'E', 'G']
# ['A', 'B', 'C', 'F']

def largest_hole(cells):
    best = run = 0
    for c in cells:
        run = run + 1 if c is None else 0
        best = max(best, run)
    return best

cells = ["a", None, "b", None, "c", None, "d", None]
# 4 1
compacted = [c for c in cells if c is not None]
compacted += [None] * (len(cells) - len(compacted))
# 4

def cheney(from_space, roots):
    to_space = []

    def copy(addr):
        obj = from_space[addr]
        if obj[0] == "FWD":                              # already moved: follow the forwarding pointer
            return obj[1]
        new_addr = len(to_space)
        to_space.append([obj[0], list(obj[1])])          # references still hold OLD addresses for now
        from_space[addr] = ("FWD", new_addr)             # leave a forwarding pointer behind
        return new_addr

    new_roots = [copy(r) for r in roots]
    scan = 0
    while scan < len(to_space):
        obj = to_space[scan]
        obj[1] = [copy(k) for k in obj[1]]               # fix each reference to the new address
        scan += 1
    return to_space, new_roots

old_heap = [("A", [1, 2]), ("B", [3]), ("C", [3]), ("D", []),
            ("E", [5]), ("F", [4]), ("G", [0]), ("H", [])]    # address = list index
space = list(old_heap)
new_heap, new_roots = cheney(space, [6, 2])               # roots point at G (6) and C (2)
# [0, 1]
for addr, (name, kids) in enumerate(new_heap):
    print(addr, name, kids)
# 0 G [2]
# 1 C [3]
# 2 A [4, 1]
# 3 D []
# 4 B [3]
# [0, 1, 2, 3, 6]
# ['E', 'F', 'H']

def make_objects(n, seed=7):
    rng = random.Random(seed)
    objs = []
    for t in range(n):
        life = rng.randint(1, 20) if rng.random() < 0.95 else rng.randint(2000, 6000)
        objs.append((t, t + life))                       # (born, dies)
    return objs

def simulate(objs, total_ticks, interval=100, major_every=20):
    flat = gen = 0
    for step, now in enumerate(range(interval, total_ticks + 1, interval), start=1):
        alive = [o for o in objs if o[0] <= now < o[1]]
        flat += len(alive)                               # flat collector copies all live objects
        young = [o for o in alive if o[0] > now - interval]
        gen += len(young)                                # minor collection: only the nursery
        if step % major_every == 0:
            gen += len(alive) - len(young)               # major collection also copies the old generation
    return flat, gen

objs = make_objects(10_000)
flat, gen = simulate(objs, 10_000)
# 15880 2265 7.0

def minor_mark(heap, old, roots, remembered):
    stack = [r for r in roots if r not in old]
    for parent in remembered:                            # old objects that point at young ones
        stack.extend(k for k in heap[parent] if k not in old)
    live = set()
    while stack:
        n = stack.pop()
        if n not in live:
            live.add(n)
            stack.extend(k for k in heap[n] if k not in old)
    return sorted(live)

heap = {"cache": ["entry"], "entry": [], "temp": []}
old = {"cache"}
# []
# ['entry']
```

</details>

1. In the graph `{"R": ["A", "B"], "A": ["C"], "B": [], "C": ["A"], "D": ["R"], "E": ["F"], "F": []}` with roots `["R"]`, which objects survive and which are swept?
2. Run Cheney by hand on `[("P", [1, 2]), ("Q", []), ("R", [0]), ("S", [1]), ("T", [3])]` with roots `[2, 4]`, then check with code.
3. Show with `mark` that marking work follows live size, not garbage size.
4. Write `compact(cells, roots_index)` that moves non-`None` cells to the front and returns the new list and the new positions of the given indices.
5. Run `simulate` with `major_every=1` and explain the result.
6. Implement a remembered-set barrier `write(parent, child)` for `heap` and `old`.

<details>
<summary>Solutions</summary>

1. ```python no-run
   g2 = {"R": ["A", "B"], "A": ["C"], "B": [], "C": ["A"], "D": ["R"], "E": ["F"], "F": []}
   m = mark(g2, ["R"])
   print(sorted(m), sweep(g2, m))
   # ['A', 'B', 'C', 'R'] ['D', 'E', 'F']
   ```
   `D` points at a live object but nothing points at `D`.
2. ```python no-run
   sp = [("P", [1, 2]), ("Q", []), ("R", [0]), ("S", [1]), ("T", [3])]
   out, rts = cheney(sp, [2, 4])
   print(rts, [(n, k) for n, k in out])
   # [0, 1] [('R', [2]), ('T', [3]), ('P', [4, 0]), ('S', [4]), ('Q', [])]
   ```
   Roots first (`R` to 0, `T` to 1), then scanning brings in `P`, `S` and `Q` in breadth-first order.
3. ```python no-run
   for live_n, garbage_n in ((1000, 50_000), (50_000, 1000)):
       h = {f"l{i}": [f"l{i+1}"] if i + 1 < live_n else [] for i in range(live_n)}
       h.update({f"g{i}": [] for i in range(garbage_n)})
       print(live_n, garbage_n, len(mark(h, ["l0"])))
   # 1000 50000 1000
   # 50000 1000 50000
   ```
4. ```python no-run
   def compact(cells, indices):
       new, moved = [], {}
       for i, c in enumerate(cells):
           if c is not None:
               moved[i] = len(new)
               new.append(c)
       return new + [None] * (len(cells) - len(new)), [moved[i] for i in indices]

   print(compact(["a", None, "b", None, "c"], [2, 4]))
   # (['a', 'b', 'c', None, None], [1, 2])
   ```
5. ```python no-run
   print(simulate(objs, 10_000, major_every=1))
   # (15880, 15880)
   ```
   Every collection is major, so the generational advantage disappears.
6. ```python no-run
   def write(heap, old, remembered, parent, child):
       heap[parent].append(child)
       if parent in old and child not in old:
           remembered.add(parent)

   h, seen = {"cache": [], "new": []}, set()
   write(h, {"cache"}, seen, "cache", "new")
   print(seen)
   # {'cache'}
   ```

</details>

### Manual Memory, Arenas and Ownership

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# ['use after free of 1000', 'double free of 1000']
# leaked: [1001]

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
# [(0, 30), (60, 40)]
# None
mem.free(q, 30)
# [(0, 100)]
# 0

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
# tmp2 5
arena.reset()
# 0
try:
    arena.get(handles[2])
except RuntimeError as err:
    print(err)
# stale handle: arena was reset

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
# ['dropped buffer']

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
# ok | ok | refused: already borrowed
```

</details>

1. With `SimHeap`, free an address that was never allocated, and check the log.
2. Change `FirstFit` into a best-fit allocator: choose the smallest hole that fits.
3. Show with `Arena` that allocating more than its size raises `MemoryError`.
4. Write a context manager that resets an arena at the end of a `with` block.
5. Show that moving an `Owned` value twice from the same name fails.
6. Add `release` and `release_mut` to `Borrowable`, and show a mutable borrow succeeding after the readers leave.

<details>
<summary>Solutions</summary>

1. ```python no-run
   s = SimHeap()
   s.free(5)
   print(s.log)
   # ['invalid free of 5']
   ```
2. ```python no-run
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
3. ```python no-run
   tiny = Arena(1)
   tiny.alloc("one")
   try:
       tiny.alloc("two")
   except MemoryError as err:
       print(err)
   # arena full
   ```
4. ```python no-run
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
5. ```python no-run
   one = Owned("v", [])
   one.move()
   try:
       one.move()
   except RuntimeError as err:
       print(err)
   # value used after move or drop
   ```
6. ```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Reference Counting and CPython](01-reference-counting-and-cpython.md) · [Tracing Collectors](02-tracing-collectors.md) · [Manual Memory, Arenas and Ownership](03-manual-arenas-and-ownership.md)
