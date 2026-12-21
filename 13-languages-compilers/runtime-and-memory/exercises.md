# Runtime and Memory: Exercises

These problems go with the [Runtime and Memory lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import sys
import random
import gc, weakref
from contextlib import contextmanager

def level_c():
    frame, names = sys._getframe(), []
    while frame is not None and len(names) < 3:
        names.append(frame.f_code.co_name)       # the function this frame belongs to
        frame = frame.f_back                     # the frame below it (the caller)
    return names

def level_b():
    return level_c()

def level_a():
    return level_b()

# ['level_c', 'level_b', 'level_a']

def depth_sum(n):
    return 0 if n == 0 else n + depth_sum(n - 1)

# 5050
try:
    depth_sum(1_000_000)
except RecursionError as err:
    print(type(err).__name__)
# RecursionError

def nesting_depth(x):
    return 1 + max((nesting_depth(i) for i in x), default=0)

def nesting_depth_stack(x):
    best, stack = 0, [(x, 1)]                    # to-do list of (list, depth) pairs
    while stack:
        item, depth = stack.pop()
        best = max(best, depth)
        stack.extend((child, depth + 1) for child in item)
    return best

deep = []
for _ in range(50_000):
    deep = [deep]                                # a list inside a list inside a list ...

# 50001
try:
    nesting_depth(deep)
except RecursionError:
    print("recursive version: RecursionError")
# recursive version: RecursionError

def sum_to(n, acc=0):
    return acc if n == 0 else sum_to(n - 1, acc + n)     # a tail call, but Python still pushes a frame

try:
    sum_to(100_000)
except RecursionError:
    print("tail call still overflows")
# tail call still overflows

class Bounce:
    def __init__(self, fn, *args):
        self.fn, self.args = fn, args

def trampoline(fn, *args):
    result = fn(*args)
    while isinstance(result, Bounce):                    # keep bouncing until a real value appears
        result = result.fn(*result.args)
    return result

def sum_to_t(n, acc=0):
    return acc if n == 0 else Bounce(sum_to_t, n - 1, acc + n)

# 5000050000

class Env:
    def __init__(self, parent=None):
        self.vars, self.parent = {}, parent

    def find(self, name):                                # walk outwards until some table has the name
        env = self
        while env is not None:
            if name in env.vars:
                return env
            env = env.parent
        raise NameError(f"unbound variable {name}")

    def get(self, name):
        return self.find(name).vars[name]

    def set(self, name, value):                          # assignment changes the nearest existing binding
        self.find(name).vars[name] = value

    def define(self, name, value):
        self.vars[name] = value

class Closure:                                           # (params, body, environment)
    def __init__(self, param, body, env):
        self.param, self.body, self.env = param, body, env

def num(n): return ("num", n)
def var(x): return ("var", x)
def lam(p, body): return ("lam", p, body)
def app(f, a): return ("app", f, a)
def add(a, b): return ("add", a, b)
def let(name, value, body): return ("let", name, value, body)
def setv(name, value): return ("set", name, value)
def seq(a, b): return ("seq", a, b)

def evaluate(e, env, dynamic=False):
    kind = e[0]
    if kind == "num":
        return e[1]
    if kind == "var":
        return env.get(e[1])
    if kind == "lam":
        return Closure(e[1], e[2], env)                  # capture the environment where the lambda is written
    if kind == "add":
        return evaluate(e[1], env, dynamic) + evaluate(e[2], env, dynamic)
    if kind == "set":
        value = evaluate(e[2], env, dynamic)
        env.set(e[1], value)
        return value
    if kind == "seq":
        evaluate(e[1], env, dynamic)
        return evaluate(e[2], env, dynamic)
    if kind == "let":
        inner = Env(env)
        inner.define(e[1], evaluate(e[2], env, dynamic))
        return evaluate(e[3], inner, dynamic)
    if kind == "app":
        fn = evaluate(e[1], env, dynamic)
        arg = evaluate(e[2], env, dynamic)
        parent = env if dynamic else fn.env              # THE one line that differs between the two scoping rules
        call_env = Env(parent)
        call_env.define(fn.param, arg)
        return evaluate(fn.body, call_env, dynamic)
    raise ValueError(kind)

make_counter = lam("start", let("n", var("start"),
                 lam("_", seq(setv("n", add(var("n"), num(1))), var("n")))))

def fresh_globals(dynamic):
    g = Env()
    g.define("make_counter", evaluate(make_counter, g, dynamic))
    g.define("c1", evaluate(app(var("make_counter"), num(0)), g, dynamic))
    return g

g = fresh_globals(dynamic=False)
g.define("c2", evaluate(app(var("make_counter"), num(10)), g))
calls = [app(var("c1"), num(0)), app(var("c1"), num(0)), app(var("c2"), num(0)), app(var("c1"), num(0))]
# [1, 2, 11, 3]

try:
    g = fresh_globals(dynamic=True)
    evaluate(app(var("c1"), num(0)), g, dynamic=True)
except NameError as err:
    print("dynamic scope:", err)
# dynamic scope: unbound variable n

def run_scope_demo(dynamic):
    g = Env()
    g.define("x", 1)
    g.define("f", evaluate(lam("_", var("x")), g))             # f ignores its argument and returns x
    g.define("g", evaluate(lam("x", app(var("f"), num(0))), g))  # g has its own parameter named x, then calls f
    return evaluate(app(var("g"), num(2)), g, dynamic)

# 1 2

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

cyc = RCHeap()
cyc.new("x"); cyc.new("y")
cyc.link(None, "x"); cyc.link("x", "y"); cyc.link("y", "x")    # x -> y -> x
cyc.unlink(None, "x")                                    # the program lets go of x
# [] {'x': 1, 'y': 1}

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

gc.disable()                                              # only for this demo; keep it enabled in real programs

class Node:
    def __init__(self, name):
        self.name, self.other = name, None

a = Node("a")
alive = weakref.ref(a)                                    # a weak reference: does not keep the object alive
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

class Arena:
    def __init__(self, size):
        self.cells, self.top, self.epoch = [None] * size, 0, 0

    def alloc(self, value):
        if self.top == len(self.cells):
            raise MemoryError("arena full")
        self.cells[self.top] = value
        self.top += 1
        return (self.epoch, self.top - 1)                # a handle remembers which epoch it belongs to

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
```

</details>

## Problems

### Runtime Systems

1. Given the graph `{"R": ["A", "B"], "A": ["C"], "B": [], "C": ["A"], "D": ["R"], "E": ["F"], "F": []}` with roots `["R"]`, which objects survive a mark-and-sweep, and which are swept? Note that `D` points at a live object.
2. Run Cheney's algorithm by hand, then check with code, on the from-space `[("P", [1, 2]), ("Q", []), ("R", [0]), ("S", [1]), ("T", [3])]` (address is the list index) with roots at addresses 2 and 4. State the final layout.
3. This code is meant to free a `Document` when the last outside reference goes away, but the document lives on after `del doc`. Find the cause and fix it.
   ```python
   class Page:
       def __init__(self, doc):
           self.doc = doc

   class Document:
       def __init__(self):
           self.pages = [Page(self)]
   ```
4. A service shows a latency spike every few minutes that matches garbage-collection log lines. After a change that doubled the amount of short-lived garbage per request the spikes did not get worse, but after a change that doubled the size of the long-lived in-memory cache they did. Explain why, and use the `mark` function to show that tracing work follows live size.
5. `is_even` and `is_odd` call each other (mutual recursion). Make `is_even(100_001)` work without raising `RecursionError`, using the trampoline.
6. Write a program in the Section 3 language that returns `6` under lexical scope but `101` under dynamic scope, and confirm both results with `evaluate`.

<details>
<summary>Solutions</summary>

1. ```python
   g2 = {"R": ["A", "B"], "A": ["C"], "B": [], "C": ["A"], "D": ["R"], "E": ["F"], "F": []}
   m = mark(g2, ["R"])
   print(sorted(m), sweep(g2, m))
   # ['A', 'B', 'C', 'R'] ['D', 'E', 'F']
   ```
   `R`, `A`, `B` and `C` survive (`A` and `C` form a cycle but are reachable). `D`, `E` and `F` are swept. `D` points at `R`, but being pointed *at* is what matters, not pointing: nothing reaches `D`, so it is garbage even though it refers to a live object.
2. ```python
   sp = [("P", [1, 2]), ("Q", []), ("R", [0]), ("S", [1]), ("T", [3])]
   out, rts = cheney(sp, [2, 4])
   print(rts, [(n, k) for n, k in out])
   # [0, 1] [('R', [2]), ('T', [3]), ('P', [4, 0]), ('S', [4]), ('Q', [])]
   ```
   By hand: copy the roots first: `R` goes to 0 and `T` to 1. Scan 0 (`R`, points to `P`): `P` goes to 2. Scan 1 (`T`, points to `S`): `S` goes to 3. Scan 2 (`P`, points to `Q` and `R`): `Q` goes to 4 and `R` is already at 0. Scan 3 (`S`, points to `Q`): already at 4. Scan 4: `Q` has no references. Final layout: `R` at 0, `T` at 1, `P` at 2, `S` at 3, `Q` at 4, with all references pointing at those new addresses. The order is breadth-first from the roots.
3. A `Document` owns a `Page`, and the `Page` points back at the `Document`: a reference cycle. After `del doc`, each still has a count of at least 1, so reference counting cannot free them; only the cycle collector can, at an unspecified later time. Make the back-reference weak:
   ```python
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
   Now the document dies at the `del`, with no collector involved.
4. Tracing work follows what is **live**, because the mark phase only visits reachable objects and never looks at garbage. More short-lived garbage is cheap to discard (a generational collector throws it away in the nursery), while a bigger long-lived cache means more objects to trace at every full collection, so the pause grows. The `mark` function shows it directly:
   ```python
   for live_n, garbage_n in ((1000, 50_000), (50_000, 1000)):
       heap = {f"l{i}": [f"l{i+1}"] if i + 1 < live_n else [] for i in range(live_n)}
       heap.update({f"g{i}": [] for i in range(garbage_n)})
       print(live_n, garbage_n, len(mark(heap, ["l0"])))
   # 1000 50000 1000
   # 50000 1000 50000
   ```
   With 50,000 garbage objects and 1,000 live ones, marking visits 1,000; with the numbers reversed it visits 50,000. (A sweep or a non-moving collector still pays something for the whole heap, which is one reason copying collectors and generations help.)
5. ```python
   def is_even(n):
       return True if n == 0 else Bounce(is_odd, n - 1)

   def is_odd(n):
       return False if n == 0 else Bounce(is_even, n - 1)

   print(trampoline(is_even, 100_001), trampoline(is_odd, 100_001))
   # False True
   ```
   Each function returns a `Bounce` instead of calling the other, so the trampoline loop makes the calls one after the other and the stack never grows.
6. ```python
   prog = let("y", num(5),
              let("add_y", lam("v", add(var("v"), var("y"))),
                  let("wrapper", lam("y", app(var("add_y"), num(1))),
                      app(var("wrapper"), num(100)))))
   print(evaluate(prog, Env()), evaluate(prog, Env(), dynamic=True))
   # 6 101
   ```
   `add_y` was written where `y` is 5, so lexically `add_y(1)` is `1 + 5 = 6`. Dynamically `add_y` runs inside `wrapper`'s call, where `y` is its parameter `100`, giving `1 + 100 = 101`.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Runtime Systems](01-call-stack-closures-and-garbage-collection.md)
