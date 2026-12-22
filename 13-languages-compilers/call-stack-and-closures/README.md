# The Call Stack and Closures

How a running program remembers where it is, and which variable each name means. These two ideas explain recursion limits, tracebacks, callbacks and decorators.

## Detailed lessons

- [The call stack and recursion](01-call-stack-and-recursion.md): frames, your own call stack, depth limits, explicit stacks and trampolines
- [Scope, environments and closures](02-scope-environments-and-closures.md): lexical and dynamic scope in a tiny interpreter, then closures in Python

The rest of this page is the concept overview and quick reference.

## 1. The runtime in one picture

The **runtime** is everything that happens while a program runs, on top of the code you wrote. Think of a restaurant: the recipe says what to cook, but somebody must keep track of which order each cook is on and where each ingredient is. Two of those jobs are covered here.

| Job | Question | Structure used |
|-----|----------|----------------|
| Calls | Where do I return to, and what are this call's locals? | The call stack |
| Names | When code says `x`, which `x`? | Environments (scopes) |

The other big jobs have their own topics: [garbage collection](../garbage-collection/README.md) (reclaiming memory) and [bytecode and JIT](../bytecode-and-jit/README.md) (how instructions are run).

## 2. The call stack

Each call pushes a **frame** (arguments, locals, return point); each return pops it. The newest frame is always the first to leave, like a pile of plates.

```python
def inner():
    return "inner done"

def outer():
    result = inner()           # outer's frame waits here
    return f"outer got: {result}"

print(outer())
# outer got: inner done
```

While `inner` runs, the pile looks like this (newest on top):

```text
| inner()  |  running now
| outer()  |  waiting for inner
| <module> |  waiting for outer
```

| A frame holds | Example in `outer` |
|---------------|--------------------|
| Arguments and locals | `result` |
| Where to carry on | The line after the call to `inner` |
| Link to the caller | The module-level frame |

A **traceback** is simply this pile printed out when something goes wrong. Read it from the bottom.

## 3. Depth limits

A recursion `n` levels deep needs `n` frames at once. CPython stops at a limit (1,000 by default) with `RecursionError`.

```python
def count(n):
    return 0 if n == 0 else 1 + count(n - 1)

print(count(100))
# 100
try:
    count(10**6)
except RecursionError:
    print("too deep")
# too deep
```

The cure is a loop or your own stack (a list on the heap), not a bigger limit. CPython does not remove tail calls either.

## 4. Scope and environments

An **environment** maps names to values and has a parent. Lookup walks outwards until the name is found. Python's order is local, enclosing, global, built-in.

| | Lexical scope | Dynamic scope |
|---|---------------|---------------|
| Parent of a call's environment | Where the function was written | Where it was called |
| Can you tell by reading the code? | Yes | No |
| Who uses it | Almost all modern languages | Old Lisps, shell-like features |

Assigning inside a function creates a **new local** name unless you say otherwise:

```python
colour = "blue"

def paint():
    colour = "red"             # a new local; the module-level name is untouched
    return colour

print(paint(), colour)
# red blue
```

Use `nonlocal` to rebind a variable of an enclosing function and `global` for a module-level one.

## 5. Closures

A **closure** is a function plus the environment it was born in. It is like a note that says "use the ingredients in my kitchen", carried to another kitchen.

```python
def make_greeter(greeting):
    def greet(name):
        return f"{greeting}, {name}"
    return greet

hello = make_greeter("Hello")
salam = make_greeter("Salam")
print(hello("Ada"), "|", salam("Ada"))
# Hello, Ada | Salam, Ada
```

`make_greeter` has returned, yet each `greet` still knows its own `greeting`. Captured variables therefore live on the heap, not only in a stack frame.

## 6. Where you meet these ideas

| You see | Underneath |
|---------|------------|
| Decorators | A closure holding the wrapped function |
| Event handlers and callbacks | Closures holding the data they need |
| `key=lambda item: item[field]` | A closure over `field` |
| "Maximum recursion depth exceeded" | The call stack limit |
| Debugger "step into" and "step out" | Pushing and popping frames |

## 7. Common mistakes

- Raising the recursion limit instead of changing the algorithm.
- Assuming tail calls are free in Python.
- Expecting a closure to copy a value: it keeps the variable.
- Assigning to an outer variable without `nonlocal` or `global`.
- Keeping a long-lived closure that holds a large object alive.

## 8. Next steps

Read the call stack lesson first; the closure lesson builds on the idea that a frame disappears when its function returns. For the background on names and objects, see [Memory: stack and heap](../../00-foundations/computer-basics/memory-stack-heap.md) and [the Python data model](../../08-modern-python/internals/01-python-data-model-and-internals.md).

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is a stack frame? | The record of one active call: arguments, locals, return point |
| What order do calls finish in? | Last in, first out |
| What causes `RecursionError`? | Too many unfinished calls at once |
| How to handle very deep data? | A loop with an explicit stack on the heap |
| Does CPython eliminate tail calls? | No |
| What is lexical scope? | Names are resolved where the function was written |
| What is a closure? | Parameters, body and the defining environment |
| Do closures capture values or variables? | Variables, read when the function runs |
| What is `nonlocal` for? | Rebinding a variable of an enclosing function |
| How to freeze a loop value? | A factory function or a default argument |

Back to the [part overview](../README.md).
