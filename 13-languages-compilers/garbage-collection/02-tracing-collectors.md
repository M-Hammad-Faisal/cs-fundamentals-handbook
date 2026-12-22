# Tracing Collectors: Mark-Sweep, Copying and Generations

**Prerequisites:** [Reference counting and CPython](01-reference-counting-and-cpython.md) (why cycles defeat counting).

## 1. In plain words

A tracing collector does not count anything. It asks the question the other way round: **what can the program still reach?** It starts from the things the program is certainly using, the **roots** (global variables, local variables on the stack, CPU registers), and follows every reference. Whatever it visits is **live**. Everything else is garbage, cycles included.

A janitor analogy: tie a string from every item in use to everything it needs, pull the strings from your desk, and throw out whatever does not move.

## 2. Mark and sweep

- **Mark:** walk from the roots and flag each reachable object, using an explicit stack to avoid deep recursion.
- **Sweep:** scan the whole heap and free every unflagged object.

Here the heap is a dictionary from object name to the names it refers to.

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

The unreachable cycle `D`, `E` is reclaimed, which reference counting could not do. The mark work grows with the number of **live** objects; the sweep touches the whole heap.

### 2.1 Fragmentation

Sweeping leaves **holes** between survivors. A large request can fail although the total free space is enough.

```python
def largest_hole(cells):
    best = run = 0
    for c in cells:
        run = run + 1 if c is None else 0
        best = max(best, run)
    return best

cells = ["a", None, "b", None, "c", None, "d", None]
print(cells.count(None), largest_hole(cells))
# 4 1
compacted = [c for c in cells if c is not None]
compacted += [None] * (len(cells) - len(compacted))
print(largest_hole(compacted))
# 4
```

Four cells are free but no two are adjacent. Moving the survivors together (**compaction**) fixes it, at the price of updating every reference to a moved object. A **mark-compact** collector marks first and then slides live objects together within one heap.

## 3. Copying collection: Cheney's algorithm

A copying collector never sweeps. It splits memory into **from-space** (where objects live) and **to-space** (empty). It copies every live object into to-space, packed together, and then the two swap roles. What is left behind is garbage and is never even looked at.

Cheney's algorithm (1970) does this without recursion or a separate stack:

1. Copy the objects the roots point at. In each old copy leave a **forwarding pointer** ("I moved to address N").
2. Keep a **scan** pointer at the start of to-space. For the object at `scan`, copy any referenced object not yet moved to the end of to-space, or follow its forwarding pointer if it already moved.
3. Advance `scan`. When it catches up with the end of to-space, everything reachable has been copied.

To-space itself is the queue, so the traversal is breadth-first.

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

The five live objects are now contiguous with every reference updated. The garbage `E`, `F` (a cycle) and `H` was never visited, so the cost is proportional to live data, not heap size. Trade-offs: you need a spare region, and objects **move**, so every reference to them must be findable and updatable.

After copying, allocation is just advancing a pointer (**bump allocation**), with no search for a suitable hole.

## 4. Generational collection

The **generational hypothesis**, observed in many real programs, is that **most objects die young**: temporary strings, loop variables, per-request objects. So split the heap into a small **nursery** and an **old generation**. Collect the nursery often and cheaply, and the old generation rarely.

The model below allocates one object per tick. 95% live 1 to 20 ticks and 5% live 2,000 to 6,000. A collection runs every 100 ticks. The **flat** collector copies every live object each time. The **generational** one copies only the live young objects, and everything only on every 20th collection.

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

In this toy model the generational collector copies about seven times fewer objects.

### 4.1 The write barrier

A minor collection must not miss a young object that is referenced only by an **old** one. Scanning the whole old generation would defeat the purpose, so the runtime runs a small piece of code, a **write barrier**, on reference writes and records such old objects in a **remembered set**.

```python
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
print(minor_mark(heap, old, ["cache"], remembered=set()))
# []
print(minor_mark(heap, old, ["cache"], remembered={"cache"}))
# ['entry']
```

Without the barrier, `entry` would be freed while the cache still pointed at it.

## 5. Pauses

A simple collector is **stop-the-world**: all program threads stop, because the object graph must not change under its feet. Tracing time grows with live data.

- **Incremental:** collect in small slices between pieces of the program.
- **Concurrent:** do most marking on other threads while the program runs, with brief stops to start and finish. Recent JVM collectors such as G1, ZGC and Shenandoah, and Go's collector, work along these lines; their behaviour differs by version and settings, so measure.
- **Generational:** keep most collections small.

Incremental and concurrent marking also need barriers. A common way to describe it is **tri-colour marking**: white (not seen), grey (seen, references not yet scanned), black (done). The danger is a black object gaining a reference to a white one that nothing grey still leads to; the barrier prevents it.

## 6. Comparing the tracing collectors

| Collector | Work depends on | Extra space | Moves objects | Fragmentation |
|-----------|-----------------|-------------|---------------|---------------|
| Mark-sweep | Live objects (mark) and heap size (sweep) | Mark bits | No | Yes |
| Mark-compact | Live objects and heap size | Little | Yes | No |
| Copying | Live objects | A spare region | Yes | No |
| Generational | Mostly young live objects | Remembered set, nursery | Often in the nursery | Depends on the old generation |

## 7. What changes in real systems

- Runtimes usually combine these, for example copying for the young generation and marking for the old.
- Finding the roots is hard: the collector must know which stack slots and registers hold references. A **conservative** collector treats anything that looks like an address as one.
- Paging interacts badly with collectors that touch the whole heap: see [memory management and virtual memory](../../06-operating-systems/memory-virtual-memory/README.md).

## 8. Common mistakes

- Thinking pause length depends on how much garbage there is. It depends mostly on how much is **live**.
- Assuming "garbage collected" means "cannot leak". Reachable but unwanted objects are never collected.
- Believing an object is live because it points at live objects. What matters is being reachable **from** a root.
- Forgetting that copying collectors move objects, so raw addresses cannot be kept.
- Tuning collector settings before measuring.

## 9. Two real-world examples

**Example 1: the periodic latency spike.** A service held a very large lookup table in memory. Most requests were quick, but now and then the slowest ones were many times slower, in step with the collector's log. Every full collection had to trace the whole table. Storing it as a few large arrays instead of millions of small objects gave the collector far less to trace.

**Example 2: a game that stuttered.** A game created many small temporary objects every frame and now and then missed a frame. The developers reused a fixed pool of objects and ran a collection during loading screens, so there was less to do during play.

## 10. Practice

1. In the graph `{"R": ["A", "B"], "A": ["C"], "B": [], "C": ["A"], "D": ["R"], "E": ["F"], "F": []}` with roots `["R"]`, which objects survive and which are swept?
2. Run Cheney by hand on `[("P", [1, 2]), ("Q", []), ("R", [0]), ("S", [1]), ("T", [3])]` with roots `[2, 4]`, then check with code.
3. Show with `mark` that marking work follows live size, not garbage size.
4. Write `compact(cells, roots_index)` that moves non-`None` cells to the front and returns the new list and the new positions of the given indices.
5. Run `simulate` with `major_every=1` and explain the result.
6. Implement a remembered-set barrier `write(parent, child)` for `heap` and `old`.

<details>
<summary>Solutions</summary>

1. ```python
   g2 = {"R": ["A", "B"], "A": ["C"], "B": [], "C": ["A"], "D": ["R"], "E": ["F"], "F": []}
   m = mark(g2, ["R"])
   print(sorted(m), sweep(g2, m))
   # ['A', 'B', 'C', 'R'] ['D', 'E', 'F']
   ```
   `D` points at a live object but nothing points at `D`.
2. ```python
   sp = [("P", [1, 2]), ("Q", []), ("R", [0]), ("S", [1]), ("T", [3])]
   out, rts = cheney(sp, [2, 4])
   print(rts, [(n, k) for n, k in out])
   # [0, 1] [('R', [2]), ('T', [3]), ('P', [4, 0]), ('S', [4]), ('Q', [])]
   ```
   Roots first (`R` to 0, `T` to 1), then scanning brings in `P`, `S` and `Q` in breadth-first order.
3. ```python
   for live_n, garbage_n in ((1000, 50_000), (50_000, 1000)):
       h = {f"l{i}": [f"l{i+1}"] if i + 1 < live_n else [] for i in range(live_n)}
       h.update({f"g{i}": [] for i in range(garbage_n)})
       print(live_n, garbage_n, len(mark(h, ["l0"])))
   # 1000 50000 1000
   # 50000 1000 50000
   ```
4. ```python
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
5. ```python
   print(simulate(objs, 10_000, major_every=1))
   # (15880, 15880)
   ```
   Every collection is major, so the generational advantage disappears.
6. ```python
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

## 11. Check yourself

1. What are the roots?
2. What do the mark and sweep phases do?
3. What is fragmentation and which collectors avoid it?
4. What is a forwarding pointer for?
5. Why does Cheney never touch garbage?
6. What is the generational hypothesis?
7. Why does a generational collector need a write barrier?
8. Why does a large live set lead to long pauses?

<details>
<summary>Answers</summary>

1. The starting points of the program's references: globals, stack locals and registers.
2. Mark flags everything reachable from the roots; sweep frees what was not flagged.
3. Free space split into small holes. Compacting and copying collectors avoid it.
4. It records where a moved object went, so later references are redirected rather than copied again.
5. It only follows references from the roots.
6. Most objects die young.
7. To record old-to-young references, so a minor collection does not free a young object that is still in use.
8. Tracing must visit every live object.

</details>

[Back to Languages and Compilers](../README.md)
