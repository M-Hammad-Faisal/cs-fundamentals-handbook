# The Call Stack and Recursion

**Prerequisites:** [Memory: stack and heap](../../00-foundations/computer-basics/memory-stack-heap.md) (names, objects and a first look at frames).

## 1. In plain words

Imagine a stack of sticky notes on a desk. When you start a job you put a note on top with the details of that job. If a sub-job comes up, you put another note on top and work on that. When it is finished you throw its note away and carry on with the one underneath. That pile is the **call stack**, and each note is a **frame**.

A frame holds what one active call needs:

| Part of a frame | What it is for |
|-----------------|----------------|
| Arguments and local variables | This call's private data |
| Return address | Where to carry on in the caller |
| Link to the caller's frame | So the frame below can become the current one again |
| Temporary values | Half-finished sums such as the `n` in `n + f(n - 1)` |

Calling **pushes** a frame; returning **pops** it. The last call made is the first to finish (last in, first out).

## 2. Looking at real frames

Python lets you walk the live stack. `f_back` is the link to the caller.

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

Each call has its **own** copy of the locals, even when it is the same function:

```python
def show(n):
    mine = n * 10
    if n > 1:
        show(n - 1)
    print("frame n =", n, "mine =", mine)

show(3)
# frame n = 1 mine = 10
# frame n = 2 mine = 20
# frame n = 3 mine = 30
```

The deepest call prints first, and every frame still has its own `mine` when control comes back to it.

## 3. Building a call stack yourself

The best way to see that recursion is nothing magical is to run it with a list as the stack. Each entry is a frame: the argument, and a **stage** that says where to resume (the role of the return address).

```python
def factorial_frames(n):
    stack, result, trace = [[n, "start"]], None, []
    while stack:
        frame = stack[-1]
        value, stage = frame
        if stage == "start":
            trace.append(f"push {value}")
            if value <= 1:
                result = 1
                stack.pop()
            else:
                frame[1] = "resume"                  # remember where to carry on
                stack.append([value - 1, "start"])   # the "call"
        else:
            result = value * result                  # the child has returned
            trace.append(f"pop {value} -> {result}")
            stack.pop()
    return result, trace

value, trace = factorial_frames(4)
print(value)
# 24
for line in trace:
    print(line)
# push 4
# push 3
# push 2
# push 1
# pop 2 -> 2
# pop 3 -> 6
# pop 4 -> 24
```

(The base case `1` returns at once, so it has no "pop" line.) Notice the two halves of a recursive call: work on the way **down** (pushing) and work on the way **up** (combining results).

## 4. Why recursion depth is limited

The stack lives in a region of memory whose maximum size is fixed, so it cannot grow for ever. A function that calls itself `n` deep needs `n` frames at once. When the space runs out you get a **stack overflow**. CPython counts the depth itself and raises `RecursionError` once a limit (1,000 by default, adjustable with `sys.setrecursionlimit`) is passed.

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

Raising the limit is a trap: with a very large limit the real machine stack can run out first, and then the interpreter may die instead of raising a clean exception. Do not use `setrecursionlimit` as a fix for deep data.

After a `RecursionError` the stack has unwound, so the program carries on normally:

```python
print(depth_sum(10))
# 55
```

## 5. Replacing deep recursion with an explicit stack

Recursion means "let the runtime keep my to-do list". You can keep the list yourself in a Python list, which lives on the **heap** and can be as large as memory allows. Example: how deeply is a list nested?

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

This is the standard technique for depth-first search on large graphs, parsers and tree walks over untrusted input. Tracing garbage collectors use it too.

### 5.1 When order matters: post-order

If you need the children's answers before the parent's (a "way up" computation), push the parent back with a marker. Here is the size of a tree of nested lists, where a leaf is a number.

```python
def total(tree):
    stack, values = [(tree, False)], []
    while stack:
        node, expanded = stack.pop()
        if not isinstance(node, list):
            values.append(node)
        elif not expanded:
            stack.append((node, True))           # come back after the children
            stack.extend((child, False) for child in reversed(node))
        else:
            parts = [values.pop() for _ in node]
            values.append(sum(parts))
    return values[0]

print(total([1, [2, 3], [[4], 5]]))
# 15
```

## 6. Tail calls and the trampoline

A **tail call** is a call that is the very last thing a function does, so nothing is left to do afterwards: `return f(x)`. A runtime can reuse the current frame for it (**tail-call elimination**), so tail-recursive loops run in constant stack space. Scheme requires this, and several compilers for other languages do it as an optimisation.

**CPython does not eliminate tail calls**, by design (tracebacks stay complete):

```python
def sum_to(n, acc=0):
    return acc if n == 0 else sum_to(n - 1, acc + n)     # a tail call, but Python still pushes a frame

try:
    sum_to(100_000)
except RecursionError:
    print("tail call still overflows")
# tail call still overflows
```

A **trampoline** imitates the optimisation. Instead of calling itself, the function returns a note saying "call me next with these arguments". A small loop reads the note, makes the call and repeats. Each call returns before the next begins, so the stack does not grow.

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

In everyday Python you would write a `for` loop. The trampoline matters because it shows exactly what tail-call elimination does.

| Technique | Stack use | Heap use | Use when |
|-----------|-----------|----------|----------|
| Plain recursion | One frame per level | Little | Depth is small and bounded (balanced trees) |
| Explicit stack | One frame | The to-do list | Depth depends on the input |
| Loop with accumulator | One frame | None | The recursion is a straight line |
| Trampoline | A few frames | One note at a time | You want recursive shape, especially mutual recursion |

## 7. What changes in real systems

- **Each thread has its own stack**, while all threads share one heap. A deep recursion in one thread overflows that thread's stack. Thread stacks are often smaller than the main one.
- A compiled function's frame is laid out by the compiler; some variables live only in CPU registers and never touch the stack.
- Operating systems usually place a **guard page** beyond the end of a stack, so overflow causes a fault instead of silently overwriting other data. See [memory management and virtual memory](../../06-operating-systems/memory-virtual-memory/README.md).
- Generators and `async` functions keep their frame alive when they pause, so it cannot be simply popped like an ordinary one.
- A C program that writes past the end of a local array can overwrite the saved return address. This is the classic **stack buffer overflow** attack, and why compilers add protective checks.

## 8. Common mistakes

- Forgetting the base case, or writing one that some inputs skip (`n == 0` when `n` may be negative).
- Raising `sys.setrecursionlimit` to "fix" deep recursion.
- Assuming Python removes tail calls.
- Using recursion for linked lists or other structures whose depth equals the input size.
- Reading a traceback from the top. The error is at the bottom; the lines above show the route.
- Putting a list in a default argument to act as "the stack"; it persists between calls.

## 9. Two real-world examples

**Example 1: the parser that crashed on brackets.** A service parsed user-supplied nested data with a recursive function. Ordinary documents were a few levels deep. A request made of many thousands of opening brackets pushed one frame per bracket and ended the request with a recursion error. The fix was an explicit stack together with a sensible maximum depth that rejects the input early.

**Example 2: the cleanup that only failed in production.** A recursive routine walked a folder tree of replies to delete old comments. Test data had short threads. One real thread was a very long chain of replies, so the recursion depth equalled the chain length. Rewriting the walk with a to-do list removed the limit.

## 10. Practice

1. Write `depth_of_stack()` that returns how many frames are currently below and including the caller, using `f_back`. Show that calling it through one extra function increases the answer by 1.
2. Trace by hand the pushes and pops of `factorial_frames(3)`, then check with code.
3. Rewrite `def length(xs): return 0 if not xs else 1 + length(xs[1:])` with a loop, and run it on a list of 10,000 items.
4. Write `flatten` for arbitrarily nested lists without recursion, keeping the left-to-right order.
5. `is_even` and `is_odd` call each other. Make `is_even(100_001)` work without `RecursionError`, using the trampoline.
6. Turn the recursive Fibonacci `fib(n) = fib(n-1) + fib(n-2)` into a version that counts how many calls it makes for `n = 10`. What is the deepest the stack gets?

<details>
<summary>Solutions</summary>

1. ```python
   def depth_of_stack():
       frame, n = sys._getframe().f_back, 0
       while frame is not None:
           frame, n = frame.f_back, n + 1
       return n

   def through():
       return depth_of_stack()

   def compare():
       return through() - depth_of_stack()

   print(compare())
   # 1
   ```
   The absolute number depends on how the script was started, so compare two values.
2. Pushes 3, 2, 1; the base case returns 1; then pop 2 gives 2 and pop 3 gives 6.
   ```python
   print(factorial_frames(3)[1])
   # ['push 3', 'push 2', 'push 1', 'pop 2 -> 2', 'pop 3 -> 6']
   ```
3. ```python
   def length(xs):
       count = 0
       for _ in xs:
           count += 1
       return count

   print(length(list(range(10_000))))
   # 10000
   ```
4. ```python
   def flatten(x):
       out, stack = [], [x]
       while stack:
           item = stack.pop()
           if isinstance(item, list):
               stack.extend(reversed(item))      # reversed, so the first child is popped first
           else:
               out.append(item)
       return out

   print(flatten([1, [2, [3, 4]], 5]))
   # [1, 2, 3, 4, 5]
   ```
5. ```python
   def is_even(n):
       return True if n == 0 else Bounce(is_odd, n - 1)

   def is_odd(n):
       return False if n == 0 else Bounce(is_even, n - 1)

   print(trampoline(is_even, 100_001))
   # False
   ```
6. ```python
   calls, deepest = 0, 0

   def fib(n, depth=1):
       global calls, deepest
       calls, deepest = calls + 1, max(deepest, depth)
       return n if n < 2 else fib(n - 1, depth + 1) + fib(n - 2, depth + 1)

   print(fib(10), calls, deepest)
   # 55 177 10
   ```
   The number of calls grows exponentially but the depth only linearly: the stack holds one path from the first call to the current one, never the whole tree.

</details>

## 11. Check yourself

1. What does a stack frame hold?
2. Why is the order of returns the reverse of the order of calls?
3. What is a stack overflow, and what does CPython do before it happens?
4. Why can an explicit stack handle deeper structures than recursion?
5. What is a tail call, and does CPython eliminate it?
6. How does a trampoline keep the stack small?
7. A recursive function makes millions of calls but never raises `RecursionError`. How is that possible?

<details>
<summary>Answers</summary>

1. The call's arguments and locals, temporary values, where to return to, and a link to the caller's frame.
2. A caller cannot finish until the call it is waiting for has finished, so the newest frame is always removed first (last in, first out).
3. The stack region running out of room. CPython counts the depth and raises `RecursionError` at its limit.
4. The to-do list lives on the heap, which is limited by available memory and not by the stack size.
5. A call that is the last action of a function. CPython does not eliminate it.
6. The function returns a description of the next call instead of making it, so its frame is popped before the next one is pushed.
7. The total number of calls and the depth differ. Calls that return free their frames; only the longest chain of unfinished calls counts.

</details>

[Back to Languages and Compilers](../README.md)
