# Reference Counting and CPython

**Prerequisites:** [Memory: stack and heap](../../00-foundations/computer-basics/memory-stack-heap.md) (objects on the heap and names that refer to them) and [the Python data model and internals](../../08-modern-python/internals/01-python-data-model-and-internals.md).

## 1. In plain words

Think of a shared kitchen with a limited number of pots. Each pot has a tally of how many cooks are holding on to it. When the tally reaches zero, nobody wants the pot, so it goes straight back to the shelf. That is **reference counting**: every object counts the references pointing at it and frees itself at zero.

It is one of the two mechanisms in CPython, the standard Python. The other, a cycle collector, mops up what counting cannot.

## 2. A reference-counting heap you can watch

Taking a reference adds one; dropping one subtracts one. At zero the object is freed, and then releases whatever it pointed to, which may cascade.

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

Dropping one reference freed the whole chain, in order. Freeing a very long chain at once takes time in proportion to its length, so counting is not entirely free of pauses.

A **shared** object survives until its last owner goes:

```python
shared = RCHeap()
for n in ("list1", "list2", "item"):
    shared.new(n)
shared.link(None, "list1"); shared.link(None, "list2")
shared.link("list1", "item"); shared.link("list2", "item")
shared.unlink(None, "list1")
print(shared.freed, shared.rc["item"])
# ['list1'] 1
shared.unlink(None, "list2")
print(shared.freed)
# ['list1', 'list2', 'item']
```

## 3. The weakness: cycles

Two objects that refer to each other keep each other's counter at 1 or more, even when nothing else can reach them.

```python
cyc = RCHeap()
cyc.new("x"); cyc.new("y")
cyc.link(None, "x"); cyc.link("x", "y"); cyc.link("y", "x")    # x -> y -> x
cyc.unlink(None, "x")                                    # the program lets go of x
print(cyc.freed, cyc.rc)
# [] {'x': 1, 'y': 1}
```

Nothing was freed. That is a **leak**, and counting alone can never see it. Languages that count references add either a cycle detector (CPython) or **weak references** that do not count (Swift, and Rust's `Rc` with `Weak`).

## 4. What CPython really does

1. **Reference counting** frees most objects the moment their count reaches zero.
2. A **cyclic garbage collector** (the `gc` module) periodically looks for groups of container objects that only refer to each other. It is generational, but the details have changed between releases, so check the documentation for your version rather than relying on specific numbers.

`sys.getrefcount` shows a counter. The absolute value includes temporary references and can differ between versions, so compare differences.

```python
import sys

data = [1, 2, 3]
before = sys.getrefcount(data)
alias = data
holder = {"key": data}
print(sys.getrefcount(data) - before)
# 2
del alias, holder
print(sys.getrefcount(data) - before)
# 0
```

To watch an object die, use `weakref`: a reference that does **not** count. Automatic collection is paused here so that the output is deterministic.

```python
import gc, weakref
gc.disable()                                              # only for this demo; keep it enabled in real programs

class Node:
    def __init__(self, name):
        self.name, self.other = name, None

a = Node("a")
alive = weakref.ref(a)
print(alive() is a)
# True
del a                                                     # the only strong reference is gone: count hits zero
print(alive())
# None
```

The object died on the line `del a`, with no collector involved. `del` removes a **name**; it destroys the object only if that was the last reference. Now a cycle:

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

An object can also refer to **itself**, which is the smallest possible cycle:

```python
loop = []
loop.append(loop)
del loop
print(gc.collect() >= 1)
# True
```

### 4.1 How the cycle detector can tell

For each container it examines, the collector takes a copy of the reference count and subtracts one for every reference coming from **inside** the examined group. A copy still above zero means something outside holds the object, so it and everything it reaches are kept. The rest is unreachable.

```python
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
print(find_cyclic_garbage(rc, refs))
# ['x', 'y']
```

No list of roots is needed: the counts themselves reveal outside references.

## 5. Finalisers and `__del__`

`__del__` runs when an object is destroyed. With counting that is immediate for ordinary objects.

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

Since Python 3.4 (PEP 442) objects with `__del__` in a cycle can be collected, but the moment is unpredictable, the order is not guaranteed, and an exception raised in `__del__` is only reported, not propagated. Never rely on `__del__` for anything important.

## 6. Weak references for caches

A cache that holds ordinary references keeps its objects alive for ever, a classic leak. A `WeakValueDictionary` drops an entry when nobody else uses the value.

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

`weakref.finalize` registers clean-up to run when an object dies, without defining `__del__`.

```python
notes = []
item = Image("dog.png")
weakref.finalize(item, notes.append, "dog released")
del item
print(notes)
# ['dog released']
```

## 7. Resources are not memory

Files, sockets and locks must be released at a known point. A `with` block does that, even on an exception.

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

Other Python implementations (PyPy, for example) do not rely on reference counting, so an object may live much longer there.

## 8. What changes in real systems

- Counting costs a little on every reference change, and counters shared between threads need care. This is one reason CPython has had a global interpreter lock; builds without it use other counting techniques.
- Memory that is freed may not return to the operating system at once, because the allocator keeps it for reuse. See [memory management and virtual memory](../../06-operating-systems/memory-virtual-memory/README.md).
- Heap inspection tools such as `tracemalloc` show where live memory was allocated.

## 9. Common mistakes

- Thinking `del x` destroys the object. It removes one reference.
- Creating parent and child objects that point at each other and expecting immediate freeing.
- Relying on `__del__` to release files or connections.
- Keeping objects in global lists or caches for ever. The "leak" in a garbage-collected language is nearly always a reference you forgot you hold.
- Calling `gc.collect()` repeatedly "to be safe".

## 10. Two real-world examples

**Example 1: the plugin that would not leave.** A long-running application registered each plugin's handler in a global list of event listeners. Closing a plugin removed its window, but memory kept growing. A heap snapshot showed every closed plugin still alive: the list held a bound method, and a bound method holds its object. The fix was an explicit `unsubscribe` when the plugin closed, and `weakref.WeakMethod` as a safety net.

**Example 2: the image cache that grew all day.** A desktop viewer stored every decoded image in a dictionary "so that going back is instant". Memory rose with each picture opened. Switching to a `WeakValueDictionary`, plus a small strong-reference list of the most recent images, kept going back fast and let the rest be freed.

## 11. Practice

1. In `RCHeap`, link `None -> a`, `a -> b`, `a -> c`, `b -> c`, then unlink `None -> a`. Predict the freeing order and check it.
2. This `Document` lives on after `del doc`. Find the cause and fix it: `class Page: __init__(self, doc): self.doc = doc` and `class Document: __init__(self): self.pages = [Page(self)]`.
3. Use `find_cyclic_garbage` on `refs = {"a": ["b"], "b": ["c"], "c": ["a"]}` where `c` also has one reference from a variable. What is garbage?
4. Show with a `weakref` that an object stored in an ordinary list stays alive after its name is deleted, and dies when the list is cleared.
5. Write a `Subject` class that holds observers in a `weakref.WeakSet`, and show that a deleted observer is no longer notified.
6. Add a method to a subclass of `RCHeap` that returns the names still alive, and use it to show the leaked members of a three-object cycle.

<details>
<summary>Solutions</summary>

1. ```python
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
3. Nothing: `c` is held from outside, and `c` reaches `a`, which reaches `b`.
   ```python
   print(find_cyclic_garbage({"a": 1, "b": 1, "c": 2}, {"a": ["b"], "b": ["c"], "c": ["a"]}))
   # []
   ```
   `c` has count 2 (one from `b`, one from the variable).
4. ```python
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
5. ```python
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
6. ```python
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

## 12. Check yourself

1. What happens when an object's reference count reaches zero?
2. Why can freeing one object free many?
3. Why can counting alone not reclaim a cycle?
4. What two mechanisms does CPython combine?
5. What is a weak reference, and name one use.
6. How can the cycle detector find outside references without a list of roots?
7. Why should you use `with` and not `__del__` to close a file?

<details>
<summary>Answers</summary>

1. It is freed immediately, and its own references are dropped.
2. Dropping its references may bring other counts to zero, and so on down the chain.
3. Each member is referenced by another member, so no count reaches zero.
4. Reference counting and a generational cycle collector.
5. A reference that does not keep its target alive; useful in caches, observer lists and back-pointers.
6. It subtracts the references that come from inside the group from a copy of each count; whatever remains comes from outside.
7. `with` releases at a known point, even on errors; `__del__` runs at a time you do not control.

</details>

[Back to Languages and Compilers](../README.md)
