# Scope, Environments and Closures

**Prerequisites:** [The call stack and recursion](01-call-stack-and-recursion.md) and [Memory: stack and heap](../../00-foundations/computer-basics/memory-stack-heap.md) (which introduces Python's local, enclosing, global, built-in lookup order).

## 1. In plain words

When code says `x`, the runtime must decide **which** `x`. Picture a phone book with a page for each team and a company-wide page behind it. You look at your team's page first, then the next page up. The real question is **whose pages do you start from**:

- **Lexical (static) scope:** the pages of the place where the function was *written*. You can answer by reading the source. Almost every modern language works this way.
- **Dynamic scope:** the pages of whoever *called* the function. The answer depends on the chain of calls at run time. Old Lisps worked this way, and shell variables and Perl's `local` still resemble it.

A **closure** is what makes lexical scope work for functions that outlive the place they were written: a function bundled with the **environment** (the chain of pages) it was created in. Formally it is `(params, body, environment)`.

## 2. A tiny interpreter with both rules

An **environment** is a table of names to values plus a link to a parent environment. Lookup walks the chain outwards. The language below has numbers, variables, one-argument functions, calls, addition, `let`, assignment and sequencing. Programs are written as tuples so that no parser is needed.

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
```

The whole difference between the two rules is the line choosing `parent`: the closure's saved environment, or the caller's.

## 3. Closures at work: `make_counter`

`make_counter(start)` creates a private variable `n` and returns a function that adds one to `n` on each call. Each call to `make_counter` makes a new `n`.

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

`c1` counts 1, 2, 3 and `c2` counts from 11 on its own. Each returned function still holds the environment containing its own `n`, although the call that created `n` has finished. So a captured variable cannot live only in a stack frame: it must survive the frame, so it lives on the **heap** and is reclaimed when nothing refers to the closure any more (see [garbage collection](../garbage-collection/README.md)).

Under dynamic scope the body of `c1` is evaluated in the *caller's* environment, where `n` does not exist:

```python
try:
    g = fresh_globals(dynamic=True)
    evaluate(app(var("c1"), num(0)), g, dynamic=True)
except NameError as err:
    print("dynamic scope:", err)
# dynamic scope: unbound variable n
```

## 4. A program that means two things

```python
def run_scope_demo(dynamic):
    g = Env()
    g.define("x", 1)
    g.define("f", evaluate(lam("_", var("x")), g))             # f ignores its argument and returns x
    g.define("g", evaluate(lam("x", app(var("f"), num(0))), g))  # g has a parameter named x, then calls f
    return evaluate(app(var("g"), num(2)), g, dynamic)

print(run_scope_demo(False), run_scope_demo(True))
# 1 2
```

Lexically, `f` was written where `x` is `1`, so the answer is `1` whoever calls it. Dynamically, `f` finds the `x` of `g`'s call, which is `2`. Under dynamic scope renaming a variable in a distant caller can silently change behaviour, which is why lexical scope won.

## 5. Closures in Python

Python is lexically scoped. You can look inside a real closure: `co_freevars` names the captured variables and `__closure__` holds one **cell** for each.

```python
def make_adder(k):
    def add_k(n):
        return n + k
    return add_k

add5 = make_adder(5)
print(add5(10), add5.__code__.co_freevars, add5.__closure__[0].cell_contents)
# 15 ('k',) 5
```

A **free variable** is one used in a function but not defined in it. A function with none needs no closure.

### 5.1 Capture is by variable, not by value

```python
printers = [lambda: i for i in range(3)]
print([p() for p in printers])
# [2, 2, 2]
fixed = [lambda i=i: i for i in range(3)]
print([p() for p in fixed])
# [0, 1, 2]
```

All three lambdas in the first list share one variable `i` and read it when **called**, after the loop has finished. A default argument is evaluated when the function is **created**, so it freezes the current value. A factory function works too, because each call has its own environment.

### 5.2 Shared state between closures

Two functions created in the same call share the same cell:

```python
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
print(read(), deposit.__closure__[0] is read.__closure__[0])
# 42 True
```

### 5.3 Assignment makes a name local

Python decides at compile time whether a name is local: if the function assigns to it anywhere, it is local everywhere in that function.

```python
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
```

Add `nonlocal n` inside `step` to rebind the outer variable (`global` for a module-level one).

### 5.4 Closure or object?

| Question | Closure | Class instance |
|----------|---------|----------------|
| Where is the state? | Captured variables | Attributes |
| How many operations? | One function (or a few returned together) | Any number of methods |
| Can outsiders see the state? | Only through `__closure__` (not meant for normal use) | Yes, attributes are visible |
| Typical use | Callbacks, decorators, small factories | Richer state with several behaviours |

A decorator is a closure that captures the function it wraps:

```python
def counted(fn):
    calls = 0
    def wrapper(*args):
        nonlocal calls
        calls += 1
        return fn(*args), calls
    return wrapper

double = counted(lambda x: x * 2)
print(double(4), double(5))
# (8, 1) (10, 2)
```

## 6. What changes in real systems

- Compilers work out each function's free variables ahead of time and store only those, often as fixed slot numbers instead of a chain of dictionaries.
- A variable that is captured is moved to a heap cell; other locals can stay in the frame or in registers. Some compilers call the analysis that decides this **escape analysis**.
- JavaScript closures are lexical too. Declaring a loop variable with `let` gives each iteration a fresh binding, unlike the older `var`.
- Rust checks at compile time whether a closure borrows or takes ownership of what it captures.

## 7. Common mistakes

- Believing closures copy values. They keep the variable.
- Creating callbacks in a loop that all read the final loop value.
- Forgetting `nonlocal` and getting `UnboundLocalError`.
- Keeping a long-lived closure that captured a large object, so it cannot be freed.
- Confusing scope (where a name is visible) with lifetime (how long the value exists).

## 8. Two real-world examples

**Example 1: every button deletes the last row.** A desktop tool built one delete button per row in a loop, each with a callback that used the loop variable. Every button deleted the last row, because all callbacks read the same variable after the loop ended. Passing the row identifier through a factory function gave each button its own binding.

**Example 2: the memory that a callback kept.** A service registered a small progress callback for each uploaded file. The callback used only the file name, but it referred to it through the whole upload object, which also held the file's bytes. Each registered callback kept a full upload alive. Capturing just the name (`name = upload.name` before defining the function) let the bytes be freed.

## 9. Practice

1. Write a program in the tiny language that returns `6` under lexical scope but `101` under dynamic scope, and confirm both with `evaluate`.
2. Write `free_vars(expr)` for the tiny language, returning the sorted names used but not bound inside the expression.
3. Write `make_averager()` in Python: each call adds a number and returns the average so far.
4. Predict the output, then run it: `x = 1`; `def f(): return x`; `def g(): x = 2; return f()`; `print(g())`.
5. Write `once(fn)`, a decorator that calls `fn` the first time only and returns the stored result afterwards.
6. Build three functions in a loop that each remember their own index, using a factory function rather than a default argument.

<details>
<summary>Solutions</summary>

1. ```python
   prog = let("y", num(5),
              let("add_y", lam("v", add(var("v"), var("y"))),
                  let("wrapper", lam("y", app(var("add_y"), num(1))),
                      app(var("wrapper"), num(100)))))
   print(evaluate(prog, Env()), evaluate(prog, Env(), dynamic=True))
   # 6 101
   ```
   Lexically `add_y(1)` is `1 + 5`. Dynamically it runs inside `wrapper`'s call, where `y` is `100`.
2. ```python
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
3. ```python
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
4. ```python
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
5. ```python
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
6. ```python
   def make(i):
       return lambda: i

   print([h() for h in [make(i) for i in range(3)]])
   # [0, 1, 2]
   ```

</details>

## 10. Check yourself

1. What is the difference between lexical and dynamic scope?
2. What three things make up a closure?
3. Which one line of the interpreter decides the scoping rule?
4. Why must a captured variable outlive the stack frame that created it?
5. Why do lambdas made in a loop often all return the last value?
6. Why does `n += 1` inside a nested function raise `UnboundLocalError`?
7. What is a free variable?

<details>
<summary>Answers</summary>

1. Lexical scope looks names up where the function was written; dynamic scope looks them up where it was called.
2. Parameters, body and the environment of the place of creation.
3. The choice of the new environment's parent: `fn.env` or the caller's `env`.
4. The closure can be called after the creating function has returned.
5. They capture the variable, not its value, and read it when called.
6. The assignment makes `n` local to the nested function, so it is read before it has a value.
7. A name used in a function but not defined in it.

</details>

[Back to Languages and Compilers](../README.md)
