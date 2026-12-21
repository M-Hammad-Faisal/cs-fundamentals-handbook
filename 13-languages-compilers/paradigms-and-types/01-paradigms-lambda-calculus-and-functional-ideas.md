# Programming Paradigms, Lambda Calculus and Functional Ideas

**Prerequisites:** [Python fundamentals](../../00-foundations/python-fundamentals/README.md) (functions, lists), [generators and functional tools](../../08-modern-python/generators-functional/README.md) and [modern syntax](../../08-modern-python/modern-syntax/README.md) (dataclasses, `match`). No language-theory background is needed.

## 1. In plain words

A **programming paradigm** is a *style of thinking* about programs. Every language lets you write some styles easily and others awkwardly, and most modern languages (Python included) mix several. Knowing the paradigms lets you pick the clearest way to solve a problem, read code in unfamiliar languages (Haskell, Rust, SQL, Prolog), and understand why language features such as closures, immutability and pattern matching exist.

| Paradigm | You describe | Typical tools | Example languages |
|----------|--------------|---------------|-------------------|
| **Imperative** | *how*: a sequence of steps that change variables | loops, assignment, `if` | C, Go, early BASIC |
| **Object-oriented** | objects that bundle data with the methods that act on it | classes, inheritance, polymorphism | Java, Python, C#, Smalltalk |
| **Functional** | *what*: expressions built from functions, avoiding changing state | immutability, `map`/`filter`/`fold`, recursion | Haskell, OCaml, Clojure, Elixir |
| **Declarative** | the result you want; the system decides how | queries, rules, configuration | SQL, regular expressions, HTML, Terraform |
| **Logic** | facts and rules; the system searches for answers | unification, backtracking | Prolog, Datalog |

## 2. One task, four styles

The task: *sum the squares of the even numbers in a list*.

```python
import sqlite3
from functools import reduce, lru_cache
from dataclasses import dataclass

numbers = [1, 2, 3, 4, 5, 6]

def imperative(nums):                                                # steps and a changing variable
    total = 0
    for n in nums:
        if n % 2 == 0:
            total += n * n
    return total

def functional(nums):                                                # one expression, nothing is changed
    return sum(n * n for n in nums if n % 2 == 0)

class SquareSummer:                                                  # an object owns its state and exposes behaviour
    def __init__(self):
        self.total = 0
    def add(self, n):
        if n % 2 == 0:
            self.total += n * n
        return self

def object_oriented(nums):
    summer = SquareSummer()
    for n in nums:
        summer.add(n)
    return summer.total

def declarative(nums):                                               # say what you want; the database decides how
    db = sqlite3.connect(":memory:")
    db.execute("CREATE TABLE n (v INTEGER)")
    db.executemany("INSERT INTO n VALUES (?)", [(n,) for n in nums])
    return db.execute("SELECT COALESCE(SUM(v * v), 0) FROM n WHERE v % 2 = 0").fetchone()[0]

print([f(numbers) for f in (imperative, functional, object_oriented, declarative)])
# [56, 56, 56, 56]
```

All four give `4 + 16 + 36 = 56`. The imperative version tells the computer *how*; the functional one *describes the result*; the object version packages state and behaviour; the SQL version describes the rows wanted and leaves the loop to the database (which may use an index, parallelism, anything). No style is "best": use the one in which the problem is shortest to state and easiest to check.

## 3. Pure functions and immutability

A **pure function** returns a result that depends **only on its arguments** and does nothing else (no printing, no changing outside data). Pure functions are **referentially transparent**: you can replace a call by its value without changing the program. That gives powerful guarantees: they are easy to test, safe to run in parallel, and safe to **cache** (**memoise**). The same caching is *wrong* for impure functions:

```python
calls = []
def impure_double(x):
    calls.append(x)                                                  # a side effect
    return x * 2

cached = lru_cache(maxsize=None)(impure_double)
print(cached(2), cached(2), calls)
# 4 4 [2]
counter = {"n": 0}
def next_id():
    counter["n"] += 1                                                # the result depends on hidden state
    return counter["n"]

cached_id = lru_cache(maxsize=None)(next_id)
print(next_id(), next_id(), cached_id(), cached_id())
# 1 2 3 3
```

The first cache silently **skips the side effect**: the second call never appended to `calls`. The second shows the worse case: `next_id` is supposed to return a new number each time, but the cached version returns the same `3` forever. Before memoising, check that the function really is pure.

**Immutability** (never changing data after creating it) removes a whole class of bugs, such as one part of a program changing a list another part is reading:

```python
orders = [10, 20]

def add_tax_in_place(values):                                        # changes the caller's list
    for i in range(len(values)):
        values[i] = round(values[i] * 1.2, 2)
    return values

def add_tax(values):                                                 # builds a new value, leaves the input alone
    return tuple(round(v * 1.2, 2) for v in values)

print(add_tax(orders), orders)
# (12.0, 24.0) [10, 20]
add_tax_in_place(orders)
print(orders)
# [12.0, 24.0]
```

`add_tax` leaves `orders` as `[10, 20]`. `add_tax_in_place` rewrites the caller's data, so anyone else holding that list sees the tax added a second time if the function is called again. Languages like Haskell make this the default; Python offers `tuple`, `frozenset` and frozen dataclasses.

## 4. The lambda calculus: computation from functions alone

In the 1930s Alonzo Church showed that **functions alone** are enough to compute anything a computer can (the lambda calculus, equivalent in power to the Turing machine of the [theory of computation](../../01-complexity/theory-of-computation/02-turing-machines-decidability-and-np.md)). Its whole grammar is: a variable, a function `λx. body`, and applying a function to an argument. Python's `lambda` is the same idea. Numbers, booleans, pairs and even loops can be *encoded* as functions.

A **Church numeral** represents the number `n` as "apply a function `f` `n` times". Addition and multiplication are then just ways of combining those repetitions:

```python
ZERO = lambda f: lambda x: x
SUCC = lambda n: lambda f: lambda x: f(n(f)(x))                      # one more application of f
ADD = lambda a: lambda b: lambda f: lambda x: a(f)(b(f)(x))
MUL = lambda a: lambda b: lambda f: a(b(f))
to_int = lambda n: n(lambda k: k + 1)(0)                             # convert back: count the applications

three = SUCC(SUCC(SUCC(ZERO)))
four = SUCC(three)
print(to_int(ZERO), to_int(three), to_int(ADD(three)(four)), to_int(MUL(three)(four)))
# 0 3 7 12
```

Booleans become functions that **choose** one of two arguments, which is exactly what `if` does:

```python
TRUE = lambda a: lambda b: a
FALSE = lambda a: lambda b: b
IF = lambda c: lambda a: lambda b: c(a)(b)
NOT = lambda c: c(FALSE)(TRUE)
print(IF(TRUE)("yes")("no"), IF(NOT(TRUE))("yes")("no"))
# yes no
PAIR = lambda a: lambda b: lambda sel: sel(a)(b)                     # a pair is a function waiting to be asked
FIRST = lambda p: p(TRUE)
SECOND = lambda p: p(FALSE)
p = PAIR(1)(2)
print(FIRST(p), SECOND(p))
# 1 2
```

And even **recursion** needs no named function. The **fixed-point combinator** (here the `Z` variant suited to eager languages) lets a function call itself without being defined in terms of its own name:

```python
Z = lambda f: (lambda x: f(lambda v: x(x)(v)))(lambda x: f(lambda v: x(x)(v)))
factorial = Z(lambda rec: lambda n: 1 if n == 0 else n * rec(n - 1))
print(factorial(5), factorial(10))
# 120 3628800
```

Nobody writes programs this way, but the exercise shows what a language *really* needs: functions as values, closures and application. Everything else (numbers, loops, objects) is a convenience, and many "features" are special cases of a more general idea.

## 5. Functions as values: fold, compose, currying and closures

When functions are values you can pass them, return them and store them. The most important pattern is **fold** (also called reduce): combine a list into one value by repeatedly applying a function. `sum`, `max`, `any`, string joining and many loops are folds. **Composition** chains functions; **currying** turns a many-argument function into a chain of one-argument functions, so you can fix some arguments early (**partial application**).

```python
def fold(f, acc, items):
    for item in items:
        acc = f(acc, item)
    return acc

def compose(*fs):                                                    # compose(f, g)(x) means f(g(x))
    return lambda x: reduce(lambda acc, f: f(acc), reversed(fs), x)

inc = lambda x: x + 1
dbl = lambda x: x * 2
print(fold(lambda a, b: a + b, 0, [1, 2, 3, 4]), compose(inc, dbl)(5), compose(dbl, inc)(5))
# 10 11 12
def curry_add(a):
    return lambda b: lambda c: a + b + c

add5 = curry_add(2)(3)                                               # fix the first two arguments early
print(add5(10), curry_add(1)(2)(3))
# 15 6
```

A **closure** is a function together with the variables it captured from where it was defined. It is how a function can remember state *without* being an object:

```python
def make_counter():
    count = 0
    def tick():
        nonlocal count                                               # tick keeps its own private `count`
        count += 1
        return count
    return tick

c1, c2 = make_counter(), make_counter()
print(c1(), c1(), c2())
# 1 2 1
late = [lambda: i for i in range(3)]                                 # all three share one variable i
fixed = [lambda i=i: i for i in range(3)]                            # each captures its own value of i
print([f() for f in late], [f() for f in fixed])
# [2, 2, 2] [0, 1, 2]
```

Each counter has separate private state (`c2` starts again at 1). The last two lines are the classic **late-binding trap**: closures capture the *variable*, not its value at that moment, so all three `late` functions see the final `i = 2`. The default argument `i=i` copies the current value. (A class with an attribute does the same job as a closure; "a closure is a poor man's object, and an object is a poor man's closure".) Closures are also how [decorators](../../08-modern-python/generators-functional/README.md) work.

## 6. Evaluation strategies: eager and lazy

Python is **eager** (strict): it evaluates every argument *before* calling a function. A **lazy** language (Haskell) evaluates an expression only when its value is needed. Eagerness means a function version of `if` cannot work:

```python
def my_if(cond, then_value, else_value):
    return then_value if cond else else_value

def fact_eager(n):
    return my_if(n == 0, 1, n * fact_eager(n - 1))                   # both branches are computed first

try:
    fact_eager(3)
except RecursionError:
    print("eager my_if never stops")
# eager my_if never stops
def lazy_if(cond, then_thunk, else_thunk):
    return then_thunk() if cond else else_thunk()                    # only the chosen branch is ever run

def fact_lazy(n):
    return lazy_if(n == 0, lambda: 1, lambda: n * fact_lazy(n - 1))

print(fact_lazy(5))
# 120
```

Because `n * fact_eager(n - 1)` is computed as an argument, even the "base case" evaluates the recursive branch first and recursion never ends. Wrapping each branch in a function (a **thunk**: a delayed computation) fixes it. This is why `if`, `and` and `or` are special forms and not ordinary functions in eager languages, and why `False and expensive()` never calls `expensive`:

```python
def trace(label, value):
    print("evaluating", label)
    return value

print(trace("a", False) and trace("b", True), trace("c", True) or trace("d", False))
# evaluating a
# evaluating c
# False True
```

Only `a` and `c` were evaluated: **short-circuit** evaluation is laziness for `and` and `or`. Python **generators** are lazy sequences: they produce a value only when asked, so you can describe an infinite sequence and take just what you need:

```python
def naturals():
    n = 0
    while True:
        yield n
        n += 1

def take(n, it):
    return [x for _, x in zip(range(n), it)]

squares = (x * x for x in naturals())                                # infinite, but nothing is computed yet
print(take(5, (x for x in squares if x % 2 == 1)))
# [1, 9, 25, 49, 81]
```

## 7. Algebraic data types and pattern matching

Functional languages model data as **algebraic data types**: a value is one of several shapes (**sum type**), each made of fields (**product type**). Code then **pattern matches** on the shape, and the compiler can warn if you forget a case. In Python, frozen dataclasses plus `match` give the same style: here, simplifying arithmetic expressions as a tiny **term-rewriting** system.

```python
@dataclass(frozen=True)
class Num:
    value: float

@dataclass(frozen=True)
class Add:
    left: object
    right: object

@dataclass(frozen=True)
class Mul:
    left: object
    right: object

def evaluate(e):
    match e:
        case Num(v):
            return v
        case Add(l, r):
            return evaluate(l) + evaluate(r)
        case Mul(l, r):
            return evaluate(l) * evaluate(r)

def simplify(e):
    match e:
        case Add(l, r):
            l, r = simplify(l), simplify(r)                          # simplify the children first, then the node
            match (l, r):
                case (Num(0), x) | (x, Num(0)):                      # 0 + x = x
                    return x
                case _:
                    return Add(l, r)
        case Mul(l, r):
            l, r = simplify(l), simplify(r)
            match (l, r):
                case (Num(1), x) | (x, Num(1)):                      # 1 * x = x
                    return x
                case (Num(0), _) | (_, Num(0)):                      # 0 * x = 0
                    return Num(0)
                case _:
                    return Mul(l, r)
        case _:
            return e

expr = Add(Mul(Num(1), Num(7)), Mul(Num(0), Num(99)))
print(evaluate(expr), simplify(expr))
# 7 Num(value=7)
```

The expression `1*7 + 0*99` evaluates to 7, and the simplifier reduces the **tree** itself to just `Num(7)` without evaluating anything. The same data-plus-rules structure is the core of compilers' optimisers ([next topic](../compilers/01-from-source-to-ast.md)), symbolic algebra systems and rule engines.

## 8. Choosing among paradigms

- **Mix them.** Typical good Python: functional style for data transformation, objects for entities with identity and lifecycle, imperative code for I/O and control, declarative SQL for data access.
- **Prefer pure functions and immutable data** in the logic core, and keep side effects (files, network, time) at the edges ("functional core, imperative shell"). It makes tests trivial and concurrency safer.
- **Use objects when the data has state and rules** that must be kept consistent together (a bank account, a connection); **use functions when you transform data from one form to another**.
- **Use declarative tools** (SQL, regex, configuration) when the problem is a well-understood shape: the engine can optimise better than you can.
- **Learn a language from another paradigm** (Haskell or OCaml for functional, Prolog for logic, SQL for declarative, Rust for ownership): it changes how you write Python.

## 9. Common mistakes

- Memoising a function that has side effects or depends on hidden state.
- Mutating arguments (lists, dicts) in place and surprising the caller.
- The late-binding trap: closures in a loop all seeing the last loop value.
- Writing an `if`-like helper as an ordinary function and evaluating both branches (use a thunk or the real `if`).
- Using recursion for long loops in a language without tail-call optimisation (Python limits depth to about 1,000).
- Believing functional means "no loops": it means no *hidden mutation*; list comprehensions and `fold` still loop.
- Over-clever one-line chains of `map`/`filter`/`lambda` that a loop would explain better.

## 10. Two real-world examples

**Example 1: The report that changed itself.** A data pipeline passed one list of orders through several functions, and one of them quietly applied a discount **in place**. Reports run in a different order showed different totals, and a bug only appeared when two reports ran in the same process. The team made the data frozen (tuples and frozen dataclasses), turned the discount into a function returning new values, and the heisenbug disappeared. Referential transparency made each step testable alone.

**Example 2: Retries as higher-order functions.** An engineer had the same try-three-times logic copied around a codebase. Because functions are values, she wrote one `retry(times, delay)(function)` decorator (a closure that remembers `times` and `delay`) and applied it to the dozen network calls. The behaviour (what to retry, how long to wait) lived in one place, and tests could pass a fake function that failed twice and then succeeded.

## 11. Practice

1. Use `fold` to compute the product of `[1, 2, 3, 4, 5]`.
2. Write the Church numeral operation `POW` so that `POW(two)(three)` is 8, and test it.
3. Why is it dangerous to put `lru_cache` on a function that reads the current time or writes to a database?
4. Explain why `fact_eager` never terminates but `fact_lazy` does.
5. Extend `simplify` so that it also **folds constants**: `Add(Num(2), Mul(Num(3), Num(4)))` becomes `Num(14)`.
6. Explain why `[lambda: i for i in range(3)]` gives three functions that all return 2, and give two ways to fix it.

<details>
<summary>Solutions</summary>

1. ```python
   print(fold(lambda a, b: a * b, 1, [1, 2, 3, 4, 5]))
   # 120
   ```
   Start with the identity of multiplication (1) and combine each item into the running result.
2. ```python
   two = SUCC(SUCC(ZERO))
   POW = lambda a: lambda b: b(a)                                    # applying a "b times" gives a to the power b
   print(to_int(POW(two)(three)))
   # 8
   ```
   `three` means "repeat three times"; repeating "multiply by 2" starting from the number `1` gives `2 * 2 * 2`. Each Church numeral already *is* repetition, so exponentiation is just applying one numeral to another.
3. A cache returns an earlier result instead of calling the function. If the answer depends on **when** it is called or has a **side effect** (a write), the cached version returns a stale value and skips the effect. Only pure functions are safe to cache.
4. In `fact_eager`, Python evaluates all three arguments of `my_if` before calling it, including `n * fact_eager(n - 1)`, even when `n == 0`: the recursion never reaches a base case. In `fact_lazy` each branch is wrapped in a function and only the chosen one is called, so the recursion stops at `n == 0`.
5. ```python
   def simplify(e):
       match e:
           case Add(l, r):
               l, r = simplify(l), simplify(r)
               match (l, r):
                   case (Num(a), Num(b)):
                       return Num(a + b)                            # fold two constants
                   case (Num(0), x) | (x, Num(0)):
                       return x
                   case _:
                       return Add(l, r)
           case Mul(l, r):
               l, r = simplify(l), simplify(r)
               match (l, r):
                   case (Num(a), Num(b)):
                       return Num(a * b)
                   case (Num(1), x) | (x, Num(1)):
                       return x
                   case (Num(0), _) | (_, Num(0)):
                       return Num(0)
                   case _:
                       return Mul(l, r)
           case _:
               return e

   print(simplify(Add(Num(2), Mul(Num(3), Num(4)))))
   # Num(value=14)
   ```
   Folding is just one more rewrite rule, applied bottom-up so that `Mul(3, 4)` becomes `Num(12)` before the addition is examined.
6. All three lambdas refer to the same variable `i`, which ends the loop with the value 2; they read it later, when called. Fix by capturing the current value in a default argument (`lambda i=i: i`) or by building each closure inside a helper function that takes `i` as a parameter.

</details>

## 12. Check yourself

1. Name four programming paradigms and what each emphasises.
2. What is a pure function and why is it useful?
3. What is a closure?
4. What does the lambda calculus show about what a language needs?
5. What is the difference between eager and lazy evaluation?
6. What is short-circuit evaluation?
7. What is an algebraic data type, and what does pattern matching add?
8. Why is the late-binding closure behaviour surprising?

<details>
<summary>Answers</summary>

1. Imperative (steps that change state), object-oriented (objects bundling data and behaviour), functional (expressions and functions, avoiding mutation), declarative (describe the result, not the steps); also logic (facts and rules).
2. A function whose result depends only on its arguments and which has no side effects; it is easy to test, safe to run in parallel and safe to cache.
3. A function together with the variables of the scope where it was defined, which it can still use after that scope has ended.
4. That functions (with closures and application) are enough to express all computation: numbers, booleans, data structures and even recursion can be built from them.
5. Eager languages evaluate arguments before the call; lazy languages evaluate an expression only when its value is needed.
6. Evaluating the second operand of `and`/`or` only if the first does not already decide the result, so unneeded (or dangerous) work is skipped.
7. A type that is one of several shapes, each with fields; pattern matching takes values apart by shape, and a compiler can check that every case is handled.
8. Because the closure captures the variable and not its value at the time of creation, so every closure in a loop sees the variable's final value.

</details>

[Back to Languages and Compilers](../README.md)
