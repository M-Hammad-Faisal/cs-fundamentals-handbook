# Programming Paradigms: Exercises

These problems go with the [Programming Paradigms lesson](README.md). Try each one before opening its solution.

## Problems

### Programming Paradigms and Functional Ideas

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import sqlite3
from functools import reduce, lru_cache
from dataclasses import dataclass
from functools import partial
from itertools import product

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

# [56, 56, 56, 56]

facts = {("parent", "ada", "ben"), ("parent", "ben", "cal"), ("parent", "cal", "dee")}

def derive(known):
    parents = [(a, b) for kind, a, b in known if kind == "parent"]
    ancestors = [(a, b) for kind, a, b in known if kind == "ancestor"]
    new = {("ancestor", a, b) for a, b in parents}                                   # rule 1: a parent is an ancestor
    new |= {("ancestor", a, c) for a, b in parents for x, c in ancestors if x == b}  # rule 2: parent of an ancestor
    return known | new

known, rounds = facts, 0
while (bigger := derive(known)) != known:                            # stop at the fixed point
    known, rounds = bigger, rounds + 1

# 3 ['ben', 'cal', 'dee']
# ['ada', 'ben', 'cal']

calls = []
def impure_double(x):
    calls.append(x)                                                  # a side effect
    return x * 2

cached = lru_cache(maxsize=None)(impure_double)
# 4 4 [2]
counter = {"n": 0}
def next_id():
    counter["n"] += 1                                                # the result depends on hidden state
    return counter["n"]

cached_id = lru_cache(maxsize=None)(next_id)
# 1 2 3 3

orders = [10, 20]

def add_tax_in_place(values):                                        # changes the caller's list
    for i in range(len(values)):
        values[i] = round(values[i] * 1.2, 2)
    return values

def add_tax(values):                                                 # builds a new value, leaves the input alone
    return tuple(round(v * 1.2, 2) for v in values)

# (12.0, 24.0) [10, 20]
add_tax_in_place(orders)
# [12.0, 24.0]

def fold(f, acc, items):
    for item in items:
        acc = f(acc, item)
    return acc

def compose(*fs):                                                    # compose(f, g)(x) means f(g(x))
    return lambda x: reduce(lambda acc, f: f(acc), reversed(fs), x)

inc = lambda x: x + 1
dbl = lambda x: x * 2
# 10 11 12
def curry_add(a):
    return lambda b: lambda c: a + b + c

add5 = curry_add(2)(3)                                               # fix the first two arguments early
# 15 6

def make_counter():
    count = 0
    def tick():
        nonlocal count                                               # tick keeps its own private `count`
        count += 1
        return count
    return tick

c1, c2 = make_counter(), make_counter()
# 1 2 1
late = [lambda: i for i in range(3)]                                 # all three share one variable i
fixed = [lambda i=i: i for i in range(3)]                            # each captures its own value of i
# [2, 2, 2] [0, 1, 2]

def my_map(f, items):
    return fold(lambda acc, x: acc + [f(x)], [], items)

def my_filter(keep, items):
    return fold(lambda acc, x: acc + [x] if keep(x) else acc, [], items)

# [2, 4, 6] [0, 2, 4, 6]
# [3, 2, 1]

parse_binary = partial(int, base=2)
# 10 3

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
# 7 Num(value=7)

flags = list(product([False, True], repeat=3))           # is_loading, has_data, has_error
# 8

@dataclass(frozen=True)
class Loading: pass
@dataclass(frozen=True)
class Loaded:
    data: str
@dataclass(frozen=True)
class Failed:
    reason: str

def render(state):
    match state:
        case Loading():
            return "spinner"
        case Loaded(data):
            return f"show {data}"
        case Failed(reason):
            return f"error: {reason}"
        case _:
            raise TypeError(f"unhandled state: {state!r}")

# ['spinner', 'show 3 orders', 'error: timeout']
```

</details>

1. Use `fold` to compute the product of `[1, 2, 3, 4, 5]`.
2. Why is it dangerous to put `lru_cache` on a function that reads the current time or writes to a database?
3. Extend `simplify` so that it also **folds constants**: `Add(Num(2), Mul(Num(3), Num(4)))` becomes `Num(14)`.
4. Explain why `[lambda: i for i in range(3)]` gives three functions that all return 2, and give two ways to fix it.
5. Using only `fold`, write `count_if(keep, items)`, which counts the items that satisfy `keep`.
6. Add a rule to the logic engine that derives `("grandparent", a, c)`, and list the grandparent pairs.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(fold(lambda a, b: a * b, 1, [1, 2, 3, 4, 5]))
   # 120
   ```
   Start with the identity of multiplication (1) and combine each item into the running result.
2. A cache returns an earlier result instead of calling the function. If the answer depends on **when** it is called or has a **side effect** (a write), the cached version returns a stale value and skips the effect. Only pure functions are safe to cache.
3. ```python no-run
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
4. All three lambdas refer to the same variable `i`, which ends the loop with the value 2; they read it later, when called. Fix by capturing the current value in a default argument (`lambda i=i: i`) or by building each closure inside a helper function that takes `i` as a parameter.
5. ```python no-run
   def count_if(keep, items):
       return fold(lambda n, x: n + 1 if keep(x) else n, 0, items)

   print(count_if(lambda x: x > 2, [1, 2, 3, 4]))
   # 2
   ```
   The accumulator does not have to be the same type as the items: here it is a count.
6. ```python no-run
   def grandparents(known):
       parents = [(a, b) for kind, a, b in known if kind == "parent"]
       return sorted((a, c) for a, b in parents for x, c in parents if x == b)

   print(grandparents(facts))
   # [('ada', 'cal'), ('ben', 'dee')]
   ```
   The rule joins two `parent` facts on the shared middle person, the same operation as a SQL self-join.

</details>

### Lambda Calculus and Evaluation Strategies

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from dataclasses import dataclass
from functools import cache

ZERO = lambda f: lambda x: x
SUCC = lambda n: lambda f: lambda x: f(n(f)(x))                      # one more application of f
ADD = lambda a: lambda b: lambda f: lambda x: a(f)(b(f)(x))
MUL = lambda a: lambda b: lambda f: a(b(f))
to_int = lambda n: n(lambda k: k + 1)(0)                             # convert back: count the applications

three = SUCC(SUCC(SUCC(ZERO)))
four = SUCC(three)
# 0 3 7 12

TRUE = lambda a: lambda b: a
FALSE = lambda a: lambda b: b
IF = lambda c: lambda a: lambda b: c(a)(b)
NOT = lambda c: c(FALSE)(TRUE)
# yes no
PAIR = lambda a: lambda b: lambda sel: sel(a)(b)                     # a pair is a function waiting to be asked
FIRST = lambda p: p(TRUE)
SECOND = lambda p: p(FALSE)
p = PAIR(1)(2)
# 1 2

Z = lambda f: (lambda x: f(lambda v: x(x)(v)))(lambda x: f(lambda v: x(x)(v)))
factorial = Z(lambda rec: lambda n: 1 if n == 0 else n * rec(n - 1))
# 120 3628800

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

# ((λx. (x x)) (λx. (x x)))
# True
# (λx. x) after 2 steps
# gave up after 20 steps

slow = A(identity, identity)                                         # one step of work
twice = A(L("x", A(V("x"), V("x"))), slow)                           # uses its argument twice
# (λx. x) after 3 steps
# (λx. x) after 4 steps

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

# 120

def trace(label, value):
    print("evaluating", label)
    return value

# evaluating a
# evaluating c
# False True

def naturals():
    n = 0
    while True:
        yield n
        n += 1

def take(n, it):
    return [x for _, x in zip(range(n), it)]

squares = (x * x for x in naturals())                                # infinite, but nothing is computed yet
# [1, 9, 25, 49, 81]

def expensive():
    print("computing")
    return 21

def use_twice(thunk):
    return thunk() + thunk()

def ignore(thunk):
    return 0

# computing
# computing
# 42
# computing
# 42
# 0

evens = (n for n in range(6) if n % 2 == 0)
# 6 0

def count_down(n):
    return 0 if n == 0 else count_down(n - 1)

try:
    count_down(100_000)
except RecursionError:
    print("too deep")
# too deep
```

</details>

1. Write the Church numeral operation `POW` so that `POW(two)(three)` is 8, and test it.
2. Explain why `fact_eager` never terminates but `fact_lazy` does.
3. Using the Church booleans, write `AND` and `OR` and test them.
4. Reduce `(λx. λy. x) a b` by hand, then check it with `reduce_term`.
5. Write a `Lazy` class with a `get()` method that computes its value once, on first use.
6. What does `take(3, naturals())` return, and why does `list(naturals())` never finish?

<details>
<summary>Solutions</summary>

2. ```python no-run
   two = SUCC(SUCC(ZERO))
   POW = lambda a: lambda b: b(a)                                    # applying a "b times" gives a to the power b
   print(to_int(POW(two)(three)))
   # 8
   ```
   `three` means "repeat three times"; repeating "multiply by 2" starting from the number `1` gives `2 * 2 * 2`. Each Church numeral already *is* repetition, so exponentiation is just applying one numeral to another.
2. In `fact_eager`, Python evaluates all three arguments of `my_if` before calling it, including `n * fact_eager(n - 1)`, even when `n == 0`: the recursion never reaches a base case. In `fact_lazy` each branch is wrapped in a function and only the chosen one is called, so the recursion stops at `n == 0`.
3. ```python no-run
   AND = lambda p: lambda q: p(q)(p)                                 # if p then q else p
   OR = lambda p: lambda q: p(p)(q)                                  # if p then p else q
   to_bool = lambda c: c(True)(False)
   print([to_bool(AND(TRUE)(FALSE)), to_bool(OR(TRUE)(FALSE))])
   # [False, True]
   ```
4. `(λx. λy. x) a` gives `λy. a`, and applying that to `b` gives `a`.
   ```python no-run
   print(reduce_term(A(A(L("x", L("y", V("x"))), V("a")), V("b")), "normal"))
   # a after 2 steps
   ```
5. ```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Programming Paradigms and Functional Ideas](01-paradigms-and-functional-programming.md) · [Lambda Calculus and Evaluation Strategies](02-lambda-calculus-and-evaluation.md)
