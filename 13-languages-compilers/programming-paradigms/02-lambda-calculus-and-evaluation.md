# Lambda Calculus and Evaluation Strategies

**Prerequisites:** [Programming paradigms and functional ideas](01-paradigms-and-functional-programming.md) (functions as values, closures) and [modern syntax](../../08-modern-python/modern-syntax/README.md) (dataclasses, `match`).

## 1. In plain words

The **lambda calculus** is the smallest programming language there is: you can make a function, and you can call it. Everyday picture: a set of building bricks with only one kind of brick, from which you still build numbers, choices and loops. An **evaluation strategy** is the rule for *when* the work inside a program gets done: straight away, or only if somebody asks. Think of cooking every dish on the menu before the guests arrive, compared with cooking each one when it is ordered.

## 2. The lambda calculus: computation from functions alone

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

## 3. Reduction: running lambda terms by hand

Computing in the lambda calculus means **beta reduction**: to apply `λx. body` to an argument, substitute the argument for `x` in the body. A term with no application left to reduce is in **normal form**. When there is a choice of what to reduce first, the order matters:

- **Normal order:** reduce the outermost application first, passing the argument **unevaluated** (the idea behind lazy evaluation).
- **Applicative order:** reduce the argument first, then apply (the idea behind eager evaluation).

The reducer below is deliberately simple. It assumes that no substituted argument has a free variable that a binder could capture, which holds for the closed terms used here; a real implementation renames variables to avoid capture.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class V:
    name: str
@dataclass(frozen=True)
class L:
    param: str
    body: object
@dataclass(frozen=True)
class A:
    fn: object
    arg: object

def show(t):
    match t:
        case V(n):
            return n
        case L(p, b):
            return f"(λ{p}. {show(b)})"
        case A(f, a):
            return f"({show(f)} {show(a)})"

def subst(t, name, value):
    match t:
        case V(n):
            return value if n == name else t
        case L(p, b):
            return t if p == name else L(p, subst(b, name, value))   # an inner binder shadows the outer one
        case A(f, a):
            return A(subst(f, name, value), subst(a, name, value))

def step(t, order):
    """Do one beta reduction, or return None if there is nothing to do (never reduces under a lambda)."""
    if not isinstance(t, A):
        return None
    if order == "applicative":
        if (f := step(t.fn, order)) is not None:
            return A(f, t.arg)
        if (a := step(t.arg, order)) is not None:
            return A(t.fn, a)
    if isinstance(t.fn, L):
        return subst(t.fn.body, t.fn.param, t.arg)
    if (f := step(t.fn, order)) is not None:
        return A(f, t.arg)
    return None

def reduce_term(t, order, limit=20):
    for steps in range(limit):
        following = step(t, order)
        if following is None:
            return f"{show(t)} after {steps} steps"
        t = following
    return f"gave up after {limit} steps"

identity = L("x", V("x"))
first = L("a", L("b", V("a")))
self_apply = L("x", A(V("x"), V("x")))
omega = A(self_apply, self_apply)                                    # reduces to itself for ever
term = A(A(first, identity), omega)                                  # "keep the first, ignore the second"

print(show(omega))
# ((λx. (x x)) (λx. (x x)))
print(step(omega, "normal") == omega)
# True
print(reduce_term(term, "normal"))
# (λx. x) after 2 steps
print(reduce_term(term, "applicative"))
# gave up after 20 steps
```

`omega` is the smallest endless loop: one reduction gives back exactly the same term. Normal order never needs `omega`, so it finishes. Applicative order insists on evaluating it first and never gets there. A known theorem says that if a term has a normal form, normal order will find it.

The price of normal order is **repeated work**: an argument that is used twice is copied unevaluated, so it is reduced twice.

```python
slow = A(identity, identity)                                         # one step of work
twice = A(L("x", A(V("x"), V("x"))), slow)                           # uses its argument twice
print(reduce_term(twice, "applicative"))
# (λx. x) after 3 steps
print(reduce_term(twice, "normal"))
# (λx. x) after 4 steps
```

## 4. Evaluation strategies: eager and lazy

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

## 5. By value, by name, by need: and what real systems do

The three classic strategies differ in how often an argument gets evaluated:

| Strategy | Argument is evaluated | Used by |
|----------|----------------------|---------|
| **Call by value** | exactly once, before the call | Python (which passes object references), Java, C, most languages |
| **Call by name** | every time the parameter is used, possibly never | Scala's by-name parameters, macro-like expansion |
| **Call by need** | at most once, on first use, then remembered | Haskell implementations |

A thunk gives call by name. Adding a cache turns it into call by need:

```python
from functools import cache

def expensive():
    print("computing")
    return 21

def use_twice(thunk):
    return thunk() + thunk()

def ignore(thunk):
    return 0

print(use_twice(expensive))                                          # by name: the work is repeated
# computing
# computing
# 42
print(use_twice(cache(expensive)))                                   # by need: the work is remembered
# computing
# 42
print(ignore(expensive))                                             # never used, never computed
# 0
```

In real systems, laziness appears as generator pipelines over large files, database query builders that run only when you read the results, streaming APIs and `logging` calls that format a message only if it will be written. The catch is that the **time and place of work move**: an error or a side effect happens where the value is consumed, not where it was described. A Python generator can also be consumed only once:

```python
evens = (n for n in range(6) if n % 2 == 0)
print(sum(evens), sum(evens))
# 6 0
```

Recursion depth is another practical limit. CPython does not reuse the stack frame for a call in tail position, so a deep recursion fails where a loop would not:

```python
def count_down(n):
    return 0 if n == 0 else count_down(n - 1)

try:
    count_down(100_000)
except RecursionError:
    print("too deep")
# too deep
```

## 6. Common mistakes

- Writing an `if`-like helper as an ordinary function and evaluating both branches (use a thunk or the real `if`).
- Passing `expensive()` (already computed) where `expensive` or `lambda: expensive()` (computed later) was meant.
- Reading a generator twice and getting nothing the second time.
- Putting a side effect after `and` or `or` and being surprised that it sometimes does not run.
- Assuming that lazy means faster: it can repeat work or hold on to memory.
- Using the `Y` combinator in an eager language: it loops; the `Z` form delays the self-application.

## 7. Two real-world examples

These are illustrative scenarios.

**Example 1: The log line that cost too much.** A service built a large debug string before every call to `logger.debug`, although debug logging was switched off. The message was evaluated eagerly and then thrown away. Passing the values as arguments (`logger.debug("order %s", order)`) delays the formatting until the logger knows it is needed.

**Example 2: A file larger than memory.** A script read a whole log file into a list, filtered it, then took the first ten matches. Rewritten as generators, it reads one line at a time and stops after the tenth match, so memory use no longer grows with the file.

## 8. Practice

1. Write the Church numeral operation `POW` so that `POW(two)(three)` is 8, and test it.
2. Explain why `fact_eager` never terminates but `fact_lazy` does.
3. Using the Church booleans, write `AND` and `OR` and test them.
4. Reduce `(λx. λy. x) a b` by hand, then check it with `reduce_term`.
5. Write a `Lazy` class with a `get()` method that computes its value once, on first use.
6. What does `take(3, naturals())` return, and why does `list(naturals())` never finish?

<details>
<summary>Solutions</summary>

2. ```python
   two = SUCC(SUCC(ZERO))
   POW = lambda a: lambda b: b(a)                                    # applying a "b times" gives a to the power b
   print(to_int(POW(two)(three)))
   # 8
   ```
   `three` means "repeat three times"; repeating "multiply by 2" starting from the number `1` gives `2 * 2 * 2`. Each Church numeral already *is* repetition, so exponentiation is just applying one numeral to another.
2. In `fact_eager`, Python evaluates all three arguments of `my_if` before calling it, including `n * fact_eager(n - 1)`, even when `n == 0`: the recursion never reaches a base case. In `fact_lazy` each branch is wrapped in a function and only the chosen one is called, so the recursion stops at `n == 0`.
3. ```python
   AND = lambda p: lambda q: p(q)(p)                                 # if p then q else p
   OR = lambda p: lambda q: p(p)(q)                                  # if p then p else q
   to_bool = lambda c: c(True)(False)
   print([to_bool(AND(TRUE)(FALSE)), to_bool(OR(TRUE)(FALSE))])
   # [False, True]
   ```
4. `(λx. λy. x) a` gives `λy. a`, and applying that to `b` gives `a`.
   ```python
   print(reduce_term(A(A(L("x", L("y", V("x"))), V("a")), V("b")), "normal"))
   # a after 2 steps
   ```
5. ```python
   class Lazy:
       def __init__(self, thunk):
           self.thunk, self.done, self.value = thunk, False, None
       def get(self):
           if not self.done:
               self.value, self.done = self.thunk(), True
           return self.value

   value = Lazy(expensive)
   print(value.get() + value.get())
   # computing
   # 42
   ```
6. It returns `[0, 1, 2]`: `zip` asks `range` first and stops after three items. `list` asks for every item, and `naturals` never runs out.

</details>

## 9. Check yourself

1. What does the lambda calculus show about what a language needs?
2. What is the difference between eager and lazy evaluation?
3. What is short-circuit evaluation?
4. What is beta reduction, and what is a normal form?
5. Why can normal order finish when applicative order loops?
6. How does call by need differ from call by name?
7. What is a thunk?

<details>
<summary>Answers</summary>

4. That functions (with closures and application) are enough to express all computation: numbers, booleans, data structures and even recursion can be built from them.
5. Eager languages evaluate arguments before the call; lazy languages evaluate an expression only when its value is needed.
6. Evaluating the second operand of `and`/`or` only if the first does not already decide the result, so unneeded (or dangerous) work is skipped.
4. Beta reduction replaces the parameter in a function body with the argument. A term is in normal form when no such step remains.
5. Normal order passes arguments unevaluated, so an argument that is never used (even an endless one) is never reduced.
6. Call by name re-evaluates the argument at every use; call by need evaluates it at the first use and remembers the result.
7. A computation wrapped up (in Python, as a function with no arguments) so that it runs later, when called.

</details>

[Back to Languages And Compilers](../README.md)
