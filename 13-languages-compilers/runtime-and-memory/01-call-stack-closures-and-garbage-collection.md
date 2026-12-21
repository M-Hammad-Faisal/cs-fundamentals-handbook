# Runtime Systems: The Call Stack, Closures and Garbage Collection

**Prerequisites:** [Memory: stack and heap](../../00-foundations/computer-basics/memory-stack-heap.md), [paradigms, lambda calculus and functional ideas](../paradigms-and-types/01-paradigms-lambda-calculus-and-functional-ideas.md) (closures and recursion) and [the Python data model and internals](../../08-modern-python/internals/01-python-data-model-and-internals.md) (objects and references).

## 1. In plain words

A compiler or interpreter reads your program. The **runtime** is everything that is still happening *while the program runs*. Think of a restaurant: the recipe (your code) says what to cook, but somebody must also hand out tables, keep track of which waiter is serving which order, clear the plates, and cope when a dish burns. That somebody is the runtime.

| Runtime job | The question it answers | Where this lesson covers it |
|-------------|------------------------|-----------------------------|
| **Calls** | Where do I return to, and what are this call's local variables? | Section 2 (the call stack) |
| **Scope** | When code mentions `x`, which `x` is meant? | Section 3 (environments and closures) |
| **Memory** | Who hands out memory, and who takes it back? | Sections 4 to 6 (manual, counting, tracing, arenas, ownership) |
| **Errors** | What happens when something goes wrong mid-run? | Section 2 (stack overflow) and Section 5 (finalisers) |
| **Speed** | Can the code be made faster while it runs? | Section 7 (bytecode and JIT) |

Almost every language has a runtime. C has a tiny one (a stack and `malloc`). Python, Java, JavaScript and Go have large ones that include a garbage collector. Knowing what it does explains puzzling behaviour: why deep recursion crashes, why a closure remembers a variable, why memory use grows when "nothing is held", and why a service freezes for a moment.

## 2. The call stack

### 2.1 Frames

Imagine a stack of sticky notes on a desk. When you start a job you put a new note on top with the details of that job. If a sub-job comes up, you put another note on top and work on that. When it is finished you throw its note away and carry on with the one underneath. That pile is the **call stack**, and each note is a **frame**.

A frame holds the function's local variables, its arguments, and the place to return to. Calling pushes a frame; returning pops it. Python lets you look at the real frames:

```python
import sys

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

print(level_a())
# ['level_c', 'level_b', 'level_a']
```

The top of the stack is `level_c`, the function running now; below it sits its caller, and so on.

### 2.2 Why recursion depth is limited

The stack lives in a fixed-size region of memory, so it cannot grow forever. Every active call costs one frame, and a function that calls itself `n` times deep needs `n` frames at once. When the space runs out you get a **stack overflow**. Python is gentler than C: it counts depth itself and raises `RecursionError` once a limit (1,000 by default, adjustable with `sys.setrecursionlimit`) is passed, rather than crashing the process.

```python
def depth_sum(n):
    return 0 if n == 0 else n + depth_sum(n - 1)

print(depth_sum(100))
# 5050
try:
    depth_sum(1_000_000)
except RecursionError as err:
    print(type(err).__name__)
# RecursionError
```

Raising the limit is a trap: with a very large limit the real machine stack can run out first, and then the whole interpreter dies instead of raising a clean exception. Do not use `setrecursionlimit` as a fix for deep data.

### 2.3 Replace deep recursion with an explicit stack

Recursion is just "let the runtime keep my to-do list". You can keep the to-do list yourself in a Python list, which lives on the **heap** and can be as big as memory allows. Example: find how deeply a list is nested.

```python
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

print(nesting_depth_stack(deep))
# 50001
try:
    nesting_depth(deep)
except RecursionError:
    print("recursive version: RecursionError")
# recursive version: RecursionError
```

The explicit-stack version works at any depth. This is the standard trick for depth-first search on huge graphs, parsers, and tree walks over untrusted input. You will use it again for the mark phase of garbage collection in Section 4.

### 2.4 Tail calls and the trampoline

A **tail call** is a call that is the very last thing a function does, so nothing is left to do afterwards: `return f(x)`. A smart runtime can reuse the current frame instead of adding one (**tail-call elimination**), which makes tail-recursive loops run in constant stack space. Scheme guarantees this, and several compilers for other languages do it as an optimisation.

**CPython does not eliminate tail calls**, by design (tracebacks stay complete and simple). A tail-recursive function still overflows:

```python
def sum_to(n, acc=0):
    return acc if n == 0 else sum_to(n - 1, acc + n)     # a tail call, but Python still pushes a frame

try:
    sum_to(100_000)
except RecursionError:
    print("tail call still overflows")
# tail call still overflows
```

A **trampoline** fakes the optimisation. Instead of calling itself, the function *returns a note* saying "please call me next with these arguments". A small loop (the trampoline) reads the note, makes that call, and repeats. The stack never grows beyond one frame because each call returns before the next begins.

```python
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

print(trampoline(sum_to_t, 100_000))
# 5000050000
```

In Python you would normally just write a `for` loop. The trampoline matters because it shows exactly what tail-call elimination does, and it is the pattern behind some interpreters and `async` schedulers.

## 3. Scope, environments and closures

### 3.1 In plain words

When code says `x`, the runtime must decide which `x`. Picture a company phone book with a local page for each team and a company-wide page behind it. You look in your team's page first, then the next page up. The only real question is **whose pages do you start from**:

- **Lexical (static) scope:** the pages of the place where the function was *written*. You can answer by reading the source code. Almost every modern language works this way.
- **Dynamic scope:** the pages of whoever *called* the function. The answer depends on the run-time call chain. Old Lisps worked this way, and a few features (shell variables, Perl's `local`, some environment-variable-like designs) still resemble it.

A **closure** is what makes lexical scope work for functions that outlive the place they were written: a function bundled with the **environment** (the chain of pages) it was created in. Formally, a closure is `(params, body, environment)`.

### 3.2 A tiny interpreter that implements both

An **environment** is a table of names to values plus a link to a parent environment. Looking up a name walks the chain outwards. The language below has numbers, variables, one-argument functions, calls, addition, `let`, assignment and sequencing.

```python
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
```

The whole difference between lexical and dynamic scope is the single line choosing `parent`: the closure's saved environment, or the caller's.

### 3.3 Closures at work: `make_counter`

`make_counter(start)` creates a private variable `n` and returns a function that adds one to `n` each time it is called. Each call to `make_counter` makes a new `n`, so counters do not interfere.

```python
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
print([evaluate(c, g) for c in calls])
# [1, 2, 11, 3]
```

`c1` counts 1, 2, 3 and `c2` counts independently from 11. Each returned function still holds the environment containing its own `n`, even though the call to `make_counter` that created `n` has long finished. This is why a closure's variables cannot simply live on the call stack: they must survive after the frame is gone, so they live on the **heap** and are reclaimed only when nothing refers to the closure any more. That connects scope directly to memory management (next section).

Now run the same program under dynamic scope. There, the body of `c1` is evaluated in the *caller's* environment, where `n` does not exist:

```python
try:
    g = fresh_globals(dynamic=True)
    evaluate(app(var("c1"), num(0)), g, dynamic=True)
except NameError as err:
    print("dynamic scope:", err)
# dynamic scope: unbound variable n
```

With dynamic scope you cannot build a private counter this way at all.

### 3.4 A program that means different things

```python
def run_scope_demo(dynamic):
    g = Env()
    g.define("x", 1)
    g.define("f", evaluate(lam("_", var("x")), g))             # f ignores its argument and returns x
    g.define("g", evaluate(lam("x", app(var("f"), num(0))), g))  # g has its own parameter named x, then calls f
    return evaluate(app(var("g"), num(2)), g, dynamic)

print(run_scope_demo(False), run_scope_demo(True))
# 1 2
```

Lexically, `f` was written where `x` is `1`, so `g(2)` gives `1` no matter who calls `f`. Dynamically, `f` looks up `x` in whatever environment called it, which is `g`'s call with `x = 2`, so the answer is `2`. Dynamic scope makes a function's meaning depend on the names its callers happen to use, so renaming a variable in a distant caller can silently change behaviour. That is why lexical scope won.

## 4. Memory management strategies

### 4.1 In plain words

Every program creates objects: lists, strings, nodes. They need space, and when they are no longer needed that space must be recycled. Think of a shared kitchen with a limited number of pots. Somebody has to decide when a pot is dirty and free to reuse. There are four basic answers:

1. **You decide** (manual: `malloc` and `free`).
2. **Each object counts who is holding it** and frees itself at zero (reference counting).
3. **A janitor periodically finds everything still reachable** from what is in use and throws away the rest (tracing garbage collection).
4. **You never free individually**: you free a whole group at once, or the compiler proves when each thing dies (arenas and ownership; Section 6).

### 4.2 Manual management

In C you call `malloc` to get a block and `free` to return it. It is fast and predictable, but the compiler cannot check you. The classic bugs:

- **Memory leak:** you forget to `free`. The program slowly eats memory.
- **Use after free:** you free a block, keep the pointer, and read or write it later. The memory may now belong to something else. Behaviour is undefined: it may work for months, then corrupt data.
- **Double free:** you free the same block twice, which can corrupt the allocator's own bookkeeping and is a known source of security holes.
- **Invalid free / dangling pointer:** freeing something that never came from `malloc`, or keeping a pointer to a stack frame that has returned.

Real C often does not tell you about any of these, which is what makes them nasty. A simulated heap can catch what the real one silently allows:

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

Tools such as Valgrind and the AddressSanitizer exist to find these at run time in C and C++ programs.

### 4.3 Reference counting

Each object stores a counter of how many references point at it. Taking a reference adds one, dropping one subtracts one, and at zero the object frees itself, then releases whatever it pointed to (which may cascade). It is simple, frees memory immediately and predictably, and spreads the work evenly. This is CPython's main mechanism (Section 5).

```python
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
print(chain.freed)
# ['a', 'b', 'c']
```

Dropping one reference freed the whole chain, in order. The weakness is the **cycle**: two objects that refer to each other each keep the other's counter at least 1, even when the rest of the program cannot reach either.

```python
cyc = RCHeap()
cyc.new("x"); cyc.new("y")
cyc.link(None, "x"); cyc.link("x", "y"); cyc.link("y", "x")    # x -> y -> x
cyc.unlink(None, "x")                                    # the program lets go of x
print(cyc.freed, cyc.rc)
# [] {'x': 1, 'y': 1}
```

Nothing was freed: `x` and `y` each hold a count of 1 from the other. That is a **leak**, and counting alone can never see it. Other costs: every reference assignment updates a counter (extra work, and extra care with threads), and a long chain being freed at once can itself cause a pause. Languages that count references usually add either a cycle detector (CPython) or **weak references** that do not count (Swift, Rust's `Rc`/`Weak`).

### 4.4 Tracing collectors: mark and sweep

A tracing collector does not count anything. It asks the question the right way round: *what can the program still reach?* Start from the **roots** (global variables, local variables on the stack, CPU registers) and follow every reference. Everything visited is live; everything else is garbage by definition, cycles included.

- **Mark:** walk from the roots and flag every reachable object (using an explicit stack, as in Section 2.3, to avoid recursion).
- **Sweep:** scan the whole heap and free every unflagged object.

```python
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
print(sorted(marked))
# ['A', 'B', 'C', 'F']
print(sweep(graph, marked))
# ['D', 'E', 'G']
print(sorted(graph))
# ['A', 'B', 'C', 'F']
```

The unreachable cycle `D`, `E` is reclaimed, which reference counting could not do. Costs: the work of the mark phase grows with the number of **live** objects, and the sweep touches the whole heap. The program usually must be paused while this runs (Section 4.7). Mark-sweep also leaves **holes**: freed blocks scattered between live ones (fragmentation), so a big request may fail even when total free space is plentiful.

### 4.5 Compacting: Cheney's copying collector

A copying collector fixes fragmentation by never sweeping. It divides memory into two halves, **from-space** (where objects live now) and **to-space** (empty). Collection copies every live object into to-space, packed together, and then the roles of the two halves swap. Whatever was left behind is garbage and is simply forgotten: the collector never even looks at it.

**Cheney's algorithm** (1970) does this without recursion or a stack:

1. Copy the objects the roots point at into to-space. In the old copy of each, leave a **forwarding pointer** ("I moved to address N").
2. Keep a **scan** pointer starting at the beginning of to-space. For the object at `scan`, look at each reference inside it. If it points to an object not yet copied, copy it to the end of to-space (leaving a forwarding pointer). If it was already copied, use the forwarding pointer to update the reference.
3. Advance `scan`. When `scan` catches up with the end of to-space, everything reachable has been copied.

To-space itself acts as the queue (it is a breadth-first search).

```python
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
print(new_roots)
# [0, 1]
for addr, (name, kids) in enumerate(new_heap):
    print(addr, name, kids)
# 0 G [2]
# 1 C [3]
# 2 A [4, 1]
# 3 D []
# 4 B [3]
print([addr for addr, obj in enumerate(space) if obj[0] == "FWD"])
# [0, 1, 2, 3, 6]
print([space[a][0] for a in (4, 5, 7)])
# ['E', 'F', 'H']
```

Read the result. The five live objects (`G`, `C`, `A`, `D`, `B`) are now contiguous at addresses 0 to 4, with every reference updated to the new addresses: **no holes**. Only the five live slots in the old space received forwarding pointers; the garbage objects `E`, `F` (a cycle) and `H` (addresses 4, 5 and 7) are still exactly as they were, never visited, so the cost is proportional to **live data only**, not to heap size. Trade-offs: you need twice the memory (or at least a spare region), and objects **move**, so every reference must be updatable (which is why raw pointers into a moving heap are forbidden in such languages). A **mark-compact** collector reaches a similar packed result in a single heap by sliding live objects together rather than copying to a second half.

### 4.6 Generational collection

Study of real programs (the **generational hypothesis**) found that **most objects die young**: temporary strings, loop variables, request objects. A few live for a long time. So a collector can split the heap into a small **nursery** for new objects and an **old generation** for survivors. It collects the nursery often and cheaply, which finds almost all the garbage, and collects the old generation rarely.

The simulation below allocates one object per tick for 10,000 ticks. Each object gets a lifetime: 95% live 1 to 20 ticks, 5% live 2,000 to 6,000. A collection runs every 100 ticks. The **flat** collector copies every live object each time. The **generational** collector copies only the live young objects at each collection (promoting them to the old generation) and copies everything only on every 20th collection.

```python
import random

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
print(flat, gen, round(flat / gen, 1))
# 15880 2265 7.0
```

In this toy model the generational collector copies about seven times fewer objects. Real collectors need extra machinery that the model skips: a **remembered set** or **write barrier** records old objects that point to young ones, so a minor collection does not miss those references. Generational collectors are used widely (the JVM's and .NET's collectors are well-known examples) and CPython's cycle collector is generational too.

### 4.7 Pauses, incremental and concurrent collectors

A simple collector is **stop-the-world**: every program thread stops while the collector runs, because the object graph must not change under its feet. A pause is short when the live set is small and long when it is large, because tracing work grows with live data. For a batch job that is harmless; for a web service or a game it shows up as a latency spike or a dropped frame.

Collectors reduce pauses in three ways:

- **Incremental:** do the work in small slices interleaved with the program, using a write barrier to notice changes made in between.
- **Concurrent:** do most of the marking on separate threads while the program keeps running, with only brief stop-the-world moments to start and finish. Examples include recent JVM collectors such as G1, ZGC and Shenandoah, and Go's collector; their exact pause behaviour differs by version and settings, so measure before trusting any figure.
- **Generational:** keep most collections small (Section 4.6).

### 4.8 Comparing the strategies

| Strategy | Cost model | Pauses | Handles cycles | When memory is freed | Other notes |
|----------|-----------|--------|----------------|----------------------|-------------|
| **Manual** (`malloc`/`free`) | You pay exactly when you call it | None added by a collector | Yes (you decide) | When you say | Leaks, use-after-free, double free are your problem |
| **Reference counting** | Counter update on every reference change | Small and steady (long chains can still stall) | No, needs a cycle detector or weak references | Immediately, deterministic | Easy to reason about; extra work per assignment |
| **Mark and sweep** | Mark: live objects. Sweep: whole heap | Typically stop-the-world | Yes | At the next collection | Fragmentation |
| **Copying / Cheney** | Live objects only | Stop-the-world unless made concurrent | Yes | At the next collection | Needs spare space; objects move; allocation is a pointer bump |
| **Generational** | Mostly small nursery collections | Short for minor, longer for major | Yes | At the next collection of that generation | Needs write barriers; fast in practice |
| **Arena / region** | One reset frees a whole group | None | Not applicable (freed together) | When the arena is released | Needs a clear group lifetime |
| **Ownership** (Rust) | Zero run-time cost, checked at compile time | None | Cycles still possible via `Rc` | At a statically known point | Steeper learning curve |

"Deterministic" here means you can say exactly when an object will be freed, which matters for closing files and sockets.

## 5. What CPython really does

CPython combines two mechanisms:

1. **Reference counting** frees most objects the moment their count reaches zero.
2. A **cyclic garbage collector** (the `gc` module) periodically looks for groups of objects that only refer to each other. It is generational, though the details have changed between releases, so check the documentation for your version rather than relying on specific numbers.

All the demonstrations below use `weakref`, a reference that does **not** count, so you can observe an object's death without keeping it alive. Automatic collection is paused so the output is deterministic; explicit `gc.collect()` calls do the work.

```python
import gc, weakref
gc.disable()                                              # only for this demo; keep it enabled in real programs

class Node:
    def __init__(self, name):
        self.name, self.other = name, None

a = Node("a")
alive = weakref.ref(a)                                    # a weak reference: does not keep the object alive
print(alive() is a)
# True
del a                                                     # the only strong reference is gone: count hits zero
print(alive())
# None
```

The object died on the very line of `del a`, with no collector involved. Now a cycle:

```python
x, y = Node("x"), Node("y")
x.other, y.other = y, x                                   # x <-> y
probe = weakref.ref(x)
del x, y                                                  # no outside names left, but each still holds the other
print(probe() is None)
# False
found = gc.collect()                                      # the cycle collector finds the unreachable group
print(probe() is None, found >= 2)
# True True
```

The cycle survived until `gc.collect()` ran. (Without `gc.disable()`, the automatic collector would have collected it at some unpredictable later moment, which is exactly why you should not rely on timing.)

**Finalisers and `__del__`.** `__del__` runs when an object is destroyed. With reference counting that is immediate for ordinary objects:

```python
log = []

class Resource:
    def __init__(self, name):
        self.name = name
    def __del__(self):
        log.append(f"finalised {self.name}")

r = Resource("r1")
del r
print(log)
# ['finalised r1']
p, q = Resource("p"), Resource("q")
p.peer, q.peer = q, p                                     # a cycle of two objects that have __del__
del p, q
print(log)
# ['finalised r1']
gc.collect()
print(sorted(log[1:]))
# ['finalised p', 'finalised q']
```

Since Python 3.4 (PEP 442) objects with `__del__` in a cycle can be collected and finalised, but the moment is unpredictable, the order is not guaranteed, and exceptions in `__del__` are ignored (only printed to standard error). Never rely on `__del__` for anything important.

**Weak references for caches.** A cache that holds ordinary references keeps objects alive forever, a classic leak. A `WeakValueDictionary` drops an entry when nobody else uses the value:

```python
cache = weakref.WeakValueDictionary()

class Image:
    def __init__(self, path):
        self.path = path

img = Image("cat.png")
cache["cat"] = img
print("cat" in cache)
# True
del img                                                   # the cache's weak reference does not keep it alive
print("cat" in cache, len(cache))
# False 0
```

**Context managers for resources.** Memory is only one resource; files, sockets and locks must also be released, and garbage collection timing is the wrong tool for that. A `with` block closes the resource at a known point, even on an exception:

```python
from contextlib import contextmanager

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
print(events)
# ['open file1', 'close file1']
gc.enable()
```

Practical advice:

- **Close resources with `with`**, never by relying on `__del__` or on a variable going out of scope. Other Python implementations (PyPy, for example) do not use reference counting, so an object may live much longer there.
- **Avoid cycles, especially cycles of objects that have `__del__`.** Parent and child objects pointing at each other are the usual source; make the back-reference a `weakref.ref`.
- **Use `weakref` for caches and observer lists** that should not keep their targets alive. `weakref.finalize` is a safer way than `__del__` to run clean-up code when an object dies.
- **Do not call `gc.collect()` as a habit.** Use it to confirm a leak in a test, or to control timing at a known quiet moment.
- **Remember memory may not return to the operating system** even after objects are freed; the allocator often keeps freed space for reuse.

## 6. Alternatives to garbage collection

### 6.1 Arenas (regions)

If many objects are created together and die together (everything for one web request, one compiler pass, one frame of a game), why track them one at a time? An **arena** hands out space by bumping a pointer and frees *everything* in a single reset. Allocation is almost free, there is no per-object bookkeeping, and no leaks within the group. The risk is a **stale handle** that outlives the reset, which is use-after-free again; the simulation below catches it with an epoch number.

```python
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

Arenas are used in compilers, game engines and request-scoped servers. C and C++ programmers use them directly; some languages (Rust, Zig) have libraries or standard-library support.

### 6.2 Ownership and borrowing (Rust)

Rust frees memory without a collector and without trusting the programmer, using rules the compiler checks:

- Every value has exactly one **owner**. When the owner goes out of scope, the value is dropped (freed) at that exact point.
- Ownership can be **moved** to another variable; the old variable can no longer be used, so there is no double free.
- Code can **borrow** a value by reference. Either many read-only borrows or exactly one mutable borrow may exist at a time, and a borrow can never outlive the owner, so there is no use-after-free and no data race on that value.

The compiler rejects programs that break these rules, so the safety costs nothing at run time. The price is that you must structure code so ownership is clear, which is harder for graphs and cycles; for shared ownership Rust offers reference-counted types (`Rc`, `Arc`) with `Weak` references to break cycles. It also shows the connection to Section 3: a closure that borrows or takes ownership of the variables it captures is the same `(params, body, environment)` idea, with the environment's lifetime checked by the compiler.

## 7. Bytecode and JIT compilation

Between "interpret the source text" and "compile it all ahead of time to machine code" lie two practical middle paths:

- **Bytecode:** the compiler translates source into a compact instruction list for a **virtual machine**. CPython compiles each function to bytecode and runs it in an interpreter loop. You can inspect it with the standard `dis` module (`import dis; dis.dis(some_function)`): each line shows an instruction such as loading a variable or calling a function. Bytecode is portable and faster to run than walking the source tree, and it is where the stack-based frames of Section 2 become concrete.
- **JIT (just-in-time) compilation:** the runtime watches which code runs often (the "hot" code) and compiles it to machine code *while the program runs*, using what it observed (such as which types actually appear) to make the code faster. Examples are the Java virtual machine, JavaScript engines such as V8, and PyPy. Recent CPython versions have added experimental JIT support, so check your version's notes before assuming anything. The costs are warm-up time (the program is slower at first), more memory, and more complex debugging.

## 8. Common mistakes

- Raising `sys.setrecursionlimit` to "fix" deep recursion; you can crash the whole interpreter. Use an explicit stack or a loop.
- Assuming Python removes tail calls. It does not, and `return f(x)` still adds a frame.
- Believing closures copy values. They keep the **variable** (so the late-binding surprise from the previous lesson), and that variable stays alive as long as the closure does.
- Relying on `__del__` to release files, locks or connections; use `with` or `try/finally`.
- Creating reference cycles between objects (parent and child, observer and subject) and expecting memory to be freed at once. Use `weakref` for the back-reference.
- Caches and global lists that hold strong references forever: the "leak" in a garbage-collected language is almost always a reference you forgot you still hold.
- Calling `gc.collect()` repeatedly "to be safe" and then wondering why the program is slow.
- Treating "garbage-collected" as meaning "no resource management needed". Files, sockets and locks are not memory.
- Thinking GC pause length depends on how much garbage there is. For tracing collectors it depends mainly on how much is **live**.
- In C or C++, freeing memory and then continuing to use the pointer (or freeing twice) because "it seemed to work".

## 9. Two real-world examples

**Example 1: The server that froze once a minute.** A latency-sensitive service held a very large in-memory lookup table that was rebuilt and replaced regularly. Most requests were fast, but every so often the slowest requests were many times slower, and the spikes lined up with the garbage collector's logs. The collector had to trace the huge live table each time it did a full collection, and for that moment every request thread stopped. The team switched to a collector designed for short pauses, stored the table in a more compact form with far fewer objects to trace, and watched the pause log instead of guessing. The lesson: pause cost follows the size of the **live** object graph, not the amount of garbage, so reducing the number of live objects is often the best fix.

**Example 2: The "leak" in a plugin system.** A long-running Python application loaded user plugins and registered each one in a global list of event listeners. When a user closed a plugin, the interface removed its window, yet memory kept growing. A heap snapshot showed every closed plugin still alive: the global listener list held a strong reference to a method of each plugin object, a bound method that keeps its object, and the object's own attributes held a reference back to the application, creating cycles that delayed collection even after the list was cleared. The fix was to register listeners through `weakref.WeakMethod` (or an explicit `unsubscribe` called from a `with` block when the plugin closed) and to make the plugin's back-reference to the application a weak one.

## 10. Practice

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

## 11. Check yourself

1. What is a runtime, and what jobs does it do while a program runs?
2. What is a stack frame, and why does deep recursion eventually fail?
3. What is a tail call, and does CPython eliminate it?
4. What is a closure, and why must its variables live on the heap rather than the stack?
5. What is the difference between lexical and dynamic scope?
6. Why does reference counting fail on cycles, and how do tracing collectors avoid the problem?
7. What do Cheney's forwarding pointers do, and why does the algorithm never touch garbage?
8. What is the generational hypothesis, and why does it make collection cheaper? Why should you still close files with `with`?

<details>
<summary>Answers</summary>

1. The runtime is the machinery that supports a program while it runs: managing calls and local variables, resolving names (scope), allocating and reclaiming memory, handling errors such as stack overflow, and sometimes optimising code on the fly (JIT).
2. A frame is one function call's record: its locals, arguments and return address. The stack is a fixed-size area, one frame per active call, so a recursion that goes too deep runs out of room (Python raises `RecursionError` at its limit before the real stack is exhausted). An explicit stack on the heap removes the limit.
3. A call that is the last action of a function, so the caller's frame is no longer needed and could be reused. CPython does **not** eliminate tail calls; use a loop or a trampoline.
4. A closure is a function bundled with the environment of the place where it was created, `(params, body, environment)`. It can be called after the function that created that environment has returned, so those variables must survive the frame being popped and live on the heap until the closure itself is unreachable.
5. Lexical scope looks names up in the environment where the function was written (decidable by reading the code); dynamic scope looks them up in the environment of the caller at run time. Lexical scope makes code predictable and enables private state in closures.
6. In a cycle each object holds a reference to the next, so every counter stays above zero even when nothing outside can reach the group. Tracing collectors start from the roots and keep only what is reachable, so an unreachable cycle is simply never marked and is reclaimed.
7. When an object is copied, a forwarding pointer is left in its old location giving the new address, so later references to it are redirected instead of copying it twice. The algorithm only follows references from the roots, so unreachable objects are never visited or copied; the cost is proportional to the live data.
8. Most objects die young, so a small nursery collected often finds most of the garbage while copying very little, and the large old generation is collected rarely. You still use `with` because garbage collection is about memory and its timing is unpredictable, while files, sockets and locks must be released at a known point (and on other Python implementations an object can outlive its last reference).

</details>

[Back to Languages and Compilers](../README.md)
