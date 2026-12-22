# The Call Stack and Closures: Exercises

These problems go with the [The Call Stack and Closures lesson](README.md). Try each one before opening its solution.

## Problems

### The Call Stack and Recursion

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

# ['level_c', 'level_b', 'level_a']

def show(n):
    mine = n * 10
    if n > 1:
        show(n - 1)
    print("frame n =", n, "mine =", mine)

show(3)
# frame n = 1 mine = 10
# frame n = 2 mine = 20
# frame n = 3 mine = 30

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

def depth_sum(n):
    return 0 if n == 0 else n + depth_sum(n - 1)

# 5050
try:
    depth_sum(1_000_000)
except RecursionError as err:
    print(type(err).__name__)
# RecursionError

# 55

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

# 15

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
```

</details>

1. Write `depth_of_stack()` that returns how many frames are currently below and including the caller, using `f_back`. Show that calling it through one extra function increases the answer by 1.
2. Trace by hand the pushes and pops of `factorial_frames(3)`, then check with code.
3. Rewrite `def length(xs): return 0 if not xs else 1 + length(xs[1:])` with a loop, and run it on a list of 10,000 items.
4. Write `flatten` for arbitrarily nested lists without recursion, keeping the left-to-right order.
5. `is_even` and `is_odd` call each other. Make `is_even(100_001)` work without `RecursionError`, using the trampoline.
6. Turn the recursive Fibonacci `fib(n) = fib(n-1) + fib(n-2)` into a version that counts how many calls it makes for `n = 10`. What is the deepest the stack gets?

<details>
<summary>Solutions</summary>

1. ```python no-run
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
   ```python no-run
   print(factorial_frames(3)[1])
   # ['push 3', 'push 2', 'push 1', 'pop 2 -> 2', 'pop 3 -> 6']
   ```
3. ```python no-run
   def length(xs):
       count = 0
       for _ in xs:
           count += 1
       return count

   print(length(list(range(10_000))))
   # 10000
   ```
4. ```python no-run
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
5. ```python no-run
   def is_even(n):
       return True if n == 0 else Bounce(is_odd, n - 1)

   def is_odd(n):
       return False if n == 0 else Bounce(is_even, n - 1)

   print(trampoline(is_even, 100_001))
   # False
   ```
6. ```python no-run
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

### Scope, Environments and Closures

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
        parent = env if dynamic else fn.env              # THE one line that differs between the two rules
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
    g.define("g", evaluate(lam("x", app(var("f"), num(0))), g))  # g has a parameter named x, then calls f
    return evaluate(app(var("g"), num(2)), g, dynamic)

# 1 2

def make_adder(k):
    def add_k(n):
        return n + k
    return add_k

add5 = make_adder(5)
# 15 ('k',) 5

printers = [lambda: i for i in range(3)]
# [2, 2, 2]
fixed = [lambda i=i: i for i in range(3)]
# [0, 1, 2]

def make_account():
    balance = 0
    def deposit(amount):
        nonlocal balance
        balance += amount
    def read():
        return balance
    return deposit, read

deposit, read = make_account()
deposit(30)
deposit(12)
# 42 True

def broken_counter():
    n = 0
    def step():
        n += 1
        return n
    return step

try:
    broken_counter()()
except UnboundLocalError as err:
    print(type(err).__name__)
# UnboundLocalError

def counted(fn):
    calls = 0
    def wrapper(*args):
        nonlocal calls
        calls += 1
        return fn(*args), calls
    return wrapper

double = counted(lambda x: x * 2)
# (8, 1) (10, 2)
```

</details>

1. Write a program in the tiny language that returns `6` under lexical scope but `101` under dynamic scope, and confirm both with `evaluate`.
2. Write `free_vars(expr)` for the tiny language, returning the sorted names used but not bound inside the expression.
3. Write `make_averager()` in Python: each call adds a number and returns the average so far.
4. Predict the output, then run it: `x = 1`; `def f(): return x`; `def g(): x = 2; return f()`; `print(g())`.
5. Write `once(fn)`, a decorator that calls `fn` the first time only and returns the stored result afterwards.
6. Build three functions in a loop that each remember their own index, using a factory function rather than a default argument.

<details>
<summary>Solutions</summary>

1. ```python no-run
   prog = let("y", num(5),
              let("add_y", lam("v", add(var("v"), var("y"))),
                  let("wrapper", lam("y", app(var("add_y"), num(1))),
                      app(var("wrapper"), num(100)))))
   print(evaluate(prog, Env()), evaluate(prog, Env(), dynamic=True))
   # 6 101
   ```
   Lexically `add_y(1)` is `1 + 5`. Dynamically it runs inside `wrapper`'s call, where `y` is `100`.
2. ```python no-run
   def free_vars(e, bound=frozenset()):
       kind = e[0]
       if kind == "num":
           return []
       if kind == "var":
           return [] if e[1] in bound else [e[1]]
       if kind == "lam":
           return free_vars(e[2], bound | {e[1]})
       if kind == "let":
           return sorted(set(free_vars(e[2], bound) + free_vars(e[3], bound | {e[1]})))
       if kind == "set":
           own = [] if e[1] in bound else [e[1]]
           return sorted(set(own + free_vars(e[2], bound)))
       return sorted(set(free_vars(e[1], bound) + free_vars(e[2], bound)))

   print(free_vars(make_counter), free_vars(lam("v", add(var("v"), var("y")))))
   # [] ['y']
   ```
3. ```python no-run
   def make_averager():
       total, count = 0, 0
       def add_value(v):
           nonlocal total, count
           total, count = total + v, count + 1
           return total / count
       return add_value

   avg = make_averager()
   print(avg(10), avg(20), avg(60))
   # 10.0 15.0 30.0
   ```
4. ```python no-run
   x = 1
   def f():
       return x
   def g():
       x = 2
       return f()
   print(g())
   # 1
   ```
   `f` looks up `x` where it was written (the module), not where it was called.
5. ```python no-run
   def once(fn):
       done, result = False, None
       def wrapper():
           nonlocal done, result
           if not done:
               done, result = True, fn()
           return result
       return wrapper

   ran = []
   setup = once(lambda: ran.append("x") or "ready")
   print(setup(), setup(), len(ran))
   # ready ready 1
   ```
6. ```python no-run
   def make(i):
       return lambda: i

   print([h() for h in [make(i) for i in range(3)]])
   # [0, 1, 2]
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [The Call Stack and Recursion](01-call-stack-and-recursion.md) · [Scope, Environments and Closures](02-scope-environments-and-closures.md)
