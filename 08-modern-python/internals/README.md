# Python Internals

How Python really works underneath: objects and names, the data model, attribute lookup, memory, bytecode, imports and the interpreter lock.

## Detailed lessons

- [The Python data model and CPython internals](01-python-data-model-and-internals.md): names, reference counting, descriptors, metaclasses, `__slots__`, bytecode, imports and the GIL
- [Build a tiny interpreter](02-build-a-tiny-interpreter.md): a lexer, parser and evaluator for a small language, so you can see what "running code" means

The rest of this page is the concept overview and quick reference.

## 1. The idea in plain words

Python looks friendly on top, but underneath is a small machine with a few rules used everywhere. Think of a car: you can drive without opening the bonnet, but when something behaves strangely, knowing the engine lets you predict it instead of guessing.

"Python" is the language. **CPython** is the standard program that runs it. Some behaviour below is promised by the language (names, attribute lookup); some is only how CPython does it today (reference counting, bytecode, the GIL).

| Surprise you may meet | Rule that explains it |
|-----------------------|-----------------------|
| Changing one list changed "another" | two names, one object |
| `obj.x = -1` raised an error | a descriptor handled the assignment |
| A file stayed open in another interpreter | when objects die is not guaranteed |
| A module's `print` ran only once | imports are cached |
| Four threads were not four times faster | the interpreter lock |

## 2. Objects and names

Everything is an **object** with an identity, a type and a value. A variable is a **name tag** tied to an object. Assignment ties on another tag; it never copies.

```python
first = [1, 2]
second = first
second.append(3)
print(first, first is second)
# [1, 2, 3] True

third = first.copy()
print(third == first, third is first)
# True False
```

`==` asks "same value?" and `is` asks "same object?". Use `is` for `None`, not for numbers or strings. Function arguments follow the same rule: the parameter is one more name for the caller's object.

## 3. The data model: operators are method calls

Operators and built-ins are **protocols**. Python calls a special method, looked up on the **type** of the object, not on the object itself.

| You write | Python roughly calls |
|-----------|----------------------|
| `len(x)` | `type(x).__len__(x)` |
| `x[i]` | `type(x).__getitem__(x, i)` |
| `a + b` | `type(a).__add__(a, b)`, then possibly `b`'s reflected method |
| `for v in x` | `type(x).__iter__(x)`, then `__next__` repeatedly |
| `with x:` | `__enter__` and `__exit__` |

The "looked up on the type" detail is easy to check:

```python
class Box:
    def __len__(self):
        return 3

box = Box()
box.__len__ = lambda: 99
print(len(box), box.__len__())
# 3 99
```

How to write these methods well is taught in [polymorphism and dunder methods](../../04-oop/polymorphism-dunder/README.md).

## 4. Attribute lookup and descriptors

`obj.name` is a search with a fixed order:

1. a **data descriptor** on the class (defines `__set__` or `__delete__`), such as a `property`
2. the instance's own `__dict__`
3. anything else on the class, including plain methods
4. `__getattr__`, if defined

A **descriptor** is a class attribute that takes over when accessed. Methods work this way: a function on a class hands back a **bound method** that already knows `self`.

```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius

    @property
    def fahrenheit(self):
        return self.celsius * 9 / 5 + 32

t = Temperature(100)
print(t.fahrenheit, vars(t))
# 212.0 {'celsius': 100}
```

`fahrenheit` is not stored in the object; it is computed by the class on each read. Which class is searched first under inheritance is the [method resolution order](../../04-oop/inheritance-mro/README.md).

Classes are objects too, made by a **metaclass** (`type` by default). For most customisation, a class decorator or `__init_subclass__` is simpler than writing a metaclass.

## 5. Memory

CPython keeps a **reference count** on each object and frees it when the count reaches zero. Objects that refer to each other in a circle never reach zero, so a **cycle collector** finds them. A **weak reference** points at an object without keeping it alive.

```python
import weakref

class Node:
    pass

node = Node()
watcher = weakref.ref(node)
other = node
del node
print(watcher() is other)
# True
del other
print(watcher())
# None
```

The object outlived the first `del` because another name still held it. Full treatment: [garbage collection](../../13-languages-compilers/garbage-collection/README.md). For cleanup of files and locks, use `with`; do not wait for the collector.

`__slots__` replaces the per-object dictionary with fixed fields, which saves memory when there are very many small objects.

## 6. From source code to running

```text
source text -> tokens -> syntax tree -> bytecode -> interpreter loop
```

You can watch these stages from Python itself:

```python
import ast

tree = ast.parse("total = price * 2")
node = tree.body[0]
print(type(node).__name__, type(node.value).__name__, type(node.value.op).__name__)
# Assign BinOp Mult

code = compile(tree, "<demo>", "exec")
print(code.co_names)
# ('price', 'total')
```

**Bytecode** is a list of simple instructions for a stack machine; `dis.dis` prints it, and the exact instructions change between releases. See [bytecode and JIT compilation](../../13-languages-compilers/bytecode-and-jit/README.md), and build your own version of the front half in [the tiny interpreter](02-build-a-tiny-interpreter.md).

One practical result: whether a name inside a function is local is decided at compile time, which gives a classic error.

```python
count = 0

def broken():
    count += 1

try:
    broken()
except UnboundLocalError as error:
    print(type(error).__name__)
# UnboundLocalError
```

The assignment makes `count` local for the whole function, so it is read before it has a value. See [scope and closures](../../13-languages-compilers/call-stack-and-closures/README.md).

## 7. Imports

The first `import` of a module finds it, runs its code and stores the module object in `sys.modules`. Later imports return the stored object.

```python
import sys
import math
import math as again

print(again is math, sys.modules["math"] is math)
# True True
```

So module-level code runs once, a slow module slows start-up, and two modules that import each other can see one another half-built.

## 8. The interpreter lock

The **global interpreter lock** (GIL) lets one thread at a time run Python bytecode in the usual build of CPython.

| Workload | Threads help? | Use instead or as well |
|----------|---------------|------------------------|
| Waiting on network or disk | yes | `asyncio` |
| Pure Python calculation | no | processes |
| Calculation inside a library that releases the lock | often | the library's own parallelism |

A separate **free-threaded** build removes the lock. The GIL does **not** make your code thread-safe: `counter += 1` is several steps, so shared data still needs a `threading.Lock`. See [concurrency](../concurrency/README.md).

## 9. Common mistakes

- Thinking `b = a` copies.
- Using `is` to compare numbers or strings.
- Using `[]` or `{}` as a default argument: it is created once and shared by every call.
- Relying on `__del__` for cleanup.
- Naming your file `random.py` or `json.py`, which can shadow the standard library module.
- Optimising from folklore about bytecode instead of measuring ([profiling](../performance-profiling/README.md)).
- Writing a metaclass where a decorator would do.

```python
def add(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add(1))
# [1]
print(add(2))
# [1, 2]
```

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does it mean that variables are names bound to objects? | Assignment attaches a label to an object without copying; several names can refer to the same object, so mutation through one is visible through the others. |
| `==` or `is`? | `==` compares values; `is` compares identity. Use `is` for `None`. |
| Where are special methods looked up for operators and built-ins? | On the object's type, not in the instance's `__dict__`. |
| State the attribute lookup order and say where data descriptors fit. | Class data descriptor, then instance `__dict__`, then class non-data descriptor or plain class attribute, then `__getattr__`. |
| How do bound methods work? | A function in a class is a non-data descriptor; its `__get__` returns a method object that stores the instance and passes it as the first argument. |
| When does CPython free an object, and what does the cycle collector add? | Immediately when its reference count reaches zero; the cycle collector finds groups of objects that only reference each other and frees them. |
| When would you use `__init_subclass__` versus a metaclass? | `__init_subclass__` for hooks that run when subclasses are created (registries, validation); a metaclass only when you must change how the class object itself is constructed or behaves. |
| What happens on a second `import`? | The module object cached in `sys.modules` is returned; its code does not run again. |
| What does the GIL limit? | CPU-bound pure-Python threads; I/O-bound threads still benefit, and shared data still needs locks. |

Back to the [part overview](../README.md).
