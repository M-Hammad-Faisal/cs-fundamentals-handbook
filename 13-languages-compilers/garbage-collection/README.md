# Garbage Collection

How a program gets memory back once it has finished with it, by hand or automatically. This explains leaks, pauses and why closing files is a separate job.

## Detailed lessons

- [Reference counting and CPython](01-reference-counting-and-cpython.md): counters, cycles, the `gc` module, finalisers and weak references
- [Tracing collectors](02-tracing-collectors.md): mark and sweep, compaction, Cheney's copying collector, generations and pauses
- [Manual memory, arenas and ownership](03-manual-arenas-and-ownership.md): `malloc` bugs, allocators, arenas and Rust's rules

The rest of this page is the concept overview and quick reference.

## 1. In plain words

Programs keep creating objects. Memory is limited, so finished objects must be recycled. Think of a shared kitchen with a limited number of pots. Somebody must decide when a pot is free again. There are four basic answers:

1. **You decide** (manual: `malloc` and `free`).
2. **Each pot counts its users** and returns itself at zero (reference counting).
3. **A janitor finds everything still in use** and clears the rest (tracing).
4. **You clear a whole table at once**, or the compiler works out when each pot is finished with (arenas and ownership).

For where objects live, see [Memory: stack and heap](../../00-foundations/computer-basics/memory-stack-heap.md). For how the operating system supplies the memory underneath, see [memory management and virtual memory](../../06-operating-systems/memory-virtual-memory/README.md).

## 2. Live and garbage

An object is **reachable** if a chain of references leads to it from a **root** (a global, a local on the stack). A program can never use an unreachable object again, so it is safe to free.

```python
def reachable(heap, roots):
    seen, stack = set(), list(roots)
    while stack:
        name = stack.pop()
        if name not in seen:
            seen.add(name)
            stack.extend(heap[name])
    return sorted(seen)

heap = {"app": ["config"], "config": [], "old": ["older"], "older": ["old"]}
print(reachable(heap, ["app"]))
# ['app', 'config']
```

`old` and `older` refer to each other but nothing else refers to them, so they are garbage.

## 3. Reference counting

Each object stores how many references point at it. At zero it is freed immediately.

| Good | Bad |
|------|-----|
| Frees at once, predictably | Cannot free cycles on its own |
| Work spread through the run | Extra work on every reference change |
| Simple idea | A long chain freed at once takes a while |

## 4. Tracing

| Collector | Idea | Trade-off |
|-----------|------|-----------|
| Mark and sweep | Flag what is reachable, free the rest | Leaves holes |
| Mark-compact | Also slide survivors together | Must update references |
| Copying | Copy survivors to empty space | Needs spare space |
| Generational | Collect new objects more often | Needs a write barrier |

The work of marking grows with **live** data, so large live sets are what make pauses long.

## 5. What CPython does

Reference counting does most of the work; a generational cycle collector (the `gc` module) handles the rest.

```python
import gc, weakref
gc.disable()                      # only so that the demonstration is deterministic

class Box:
    pass

one = Box()
watch = weakref.ref(one)          # watches without keeping it alive
del one
print(watch() is None)
# True
two, three = Box(), Box()
two.peer, three.peer = three, two
watch = weakref.ref(two)
del two, three
print(watch() is None)
# False
gc.collect()
print(watch() is None)
# True
gc.enable()
```

## 6. Without a collector

| Approach | Where | Main risk |
|----------|-------|-----------|
| `malloc` and `free` | C | Use after free, double free, leaks |
| Arena: free a group together | Compilers, servers, games | Stale handles |
| Destructors at end of scope | C++, Rust | Unclear ownership in graphs |
| Ownership checked by the compiler | Rust | Harder to design some structures |

## 7. Leaks still happen

A collector frees only what is **unreachable**. An object you still refer to by accident stays for ever.

```python
history = []

def handle(request):
    history.append(request)          # never trimmed: a leak with a collector running
    return "ok"

for i in range(1000):
    handle(f"request {i}")
print(len(history))
# 1000
```

Typical causes are unbounded caches, listener lists that are never unsubscribed and long-lived closures.

### 7.1 Comparing the choices

| Strategy | When memory is freed | Pauses | Handles cycles |
|----------|----------------------|--------|----------------|
| Manual | When you say | None from a collector | You decide |
| Reference counting | At once | Usually small | Not alone |
| Tracing | At a later collection | Grows with live data | Yes |
| Arena | When the arena is reset | None | Freed together |
| Ownership | End of the owner's scope | None | Shared counted pointers can leak |

### 7.2 Where you meet them

| Setting | Usual approach |
|---------|----------------|
| CPython | Reference counting plus a cycle collector |
| Java, Go, JavaScript | Tracing collectors |
| C | Manual |
| Rust, C++ | Ownership and destructors |
| Request servers, game frames | Often arenas as well |

## 8. Common mistakes

- Treating garbage collection as resource management. Close files with `with`.
- Relying on `__del__` for important clean-up.
- Expecting `del x` to destroy an object that something else still refers to.
- Guessing that pauses come from the amount of garbage.
- Calling `gc.collect()` as a habit.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What makes an object garbage? | Nothing reachable from the roots refers to it |
| How does reference counting free? | At once, when the count reaches zero |
| What can counting alone not free? | Cycles |
| What does CPython use? | Reference counting plus a generational cycle collector |
| Mark and sweep in one line? | Flag what is reachable, then free the rest |
| Why copy live objects? | To remove fragmentation; cost follows live data |
| Why generations? | Most objects die young |
| What makes pauses long? | A large live set |
| What is an arena? | A region whose objects are all freed together |
| Can a collected program leak? | Yes, through references you still hold |

Back to the [part overview](../README.md).
