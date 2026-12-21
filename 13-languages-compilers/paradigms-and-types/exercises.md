# Paradigms and Types: Exercises

These problems go with the [Paradigms and Types lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import sqlite3
from functools import reduce, lru_cache
from dataclasses import dataclass
from typing import Protocol
import itertools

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


def add(a: int, b: int) -> int:
    return a + b

# abcd

def shout(x):
    return x.upper()

try:
    print(shout(42))                   # dynamic checking: fails only when this line runs
except AttributeError as e:
    print(e)
# 'int' object has no attribute 'upper'

try:
    print(1 + "1")
except TypeError as e:
    print(e)
# unsupported operand type(s) for +: 'int' and 'str'

class Speaker(Protocol):
    def speak(self) -> str: ...

class Dog:
    def speak(self) -> str: return "woof"

class Robot:
    def speak(self) -> str: return "beep"

def announce(s: Speaker) -> str:
    return s.speak().upper()

# ['WOOF', 'BEEP']

def first[T](items: list[T]) -> T:
    return items[0]

# 1 a

class Animal: ...
class Cat(Animal): ...
# True

def find_user(uid: int) -> str | None:
    return {1: "ada"}.get(uid)

try:
    print(find_user(2).upper())        # a checker rejects this line: the result might be None
except AttributeError as e:
    print(e)
# 'NoneType' object has no attribute 'upper'

ints, strs = [1], ["a"]
# True

try:
    isinstance(ints, list[int])
except TypeError as e:
    print(e)
# isinstance() argument 2 cannot be a parameterized generic

# {'a': <class 'int'>, 'b': <class 'int'>, 'return': <class 'int'>}


class TypeCheckError(Exception):
    pass


class TVar:
    """A type variable: unknown until `ref` is filled in by unification."""
    counter = itertools.count()
    def __init__(self):
        self.id = next(TVar.counter)
        self.ref = None


class TCon:
    """A type constructor: int, bool, or list a, pair a b (a name plus arguments)."""
    def __init__(self, name, args=()):
        self.name, self.args = name, tuple(args)


class TFun:
    """A function type: arg -> res."""
    def __init__(self, arg, res):
        self.arg, self.res = arg, res


INT, BOOL = TCon("int"), TCon("bool")


def fn(*types):
    """fn(a, b, c) builds a -> (b -> c): functions are curried."""
    *init, last = types
    for t in reversed(init):
        last = TFun(t, last)
    return last


def prune(t):
    """Follow variable links to the current representative of t."""
    while isinstance(t, TVar) and t.ref is not None:
        t = t.ref
    return t

def pretty(*types):
    """Show types, naming unresolved variables a, b, c in order of appearance (shared across the arguments)."""
    names = {}
    def name_of(v):
        if v.id not in names:
            n = len(names)
            names[v.id] = chr(97 + n % 26) + (str(n // 26) if n >= 26 else "")
        return names[v.id]
    def show(t, level=0):          # level 0: top, 1: left of an arrow, 2: argument of a constructor
        t = prune(t)
        if isinstance(t, TVar):
            return name_of(t)
        if isinstance(t, TFun):
            s = f"{show(t.arg, 1)} -> {show(t.res, 0)}"
            return f"({s})" if level >= 1 else s
        if not t.args:
            return t.name
        s = t.name + " " + " ".join(show(a, 2) for a in t.args)
        return f"({s})" if level >= 2 else s
    return [show(t) for t in types]


x, y = TVar(), TVar()
# (a -> b) -> a -> b
# list (list a) -> int

def occurs(v, t):
    t = prune(t)
    if t is v:
        return True
    if isinstance(t, TFun):
        return occurs(v, t.arg) or occurs(v, t.res)
    if isinstance(t, TCon):
        return any(occurs(v, a) for a in t.args)
    return False


def unify(a, b):
    a, b = prune(a), prune(b)
    if a is b:
        return
    if isinstance(a, TVar):
        if occurs(a, b):
            sa, sb = pretty(a, b)
            raise TypeCheckError(f"infinite type: {sa} would have to equal {sb}")
        a.ref = b
    elif isinstance(b, TVar):
        unify(b, a)
    elif isinstance(a, TFun) and isinstance(b, TFun):
        unify(a.arg, b.arg)
        unify(a.res, b.res)
    elif isinstance(a, TCon) and isinstance(b, TCon) and a.name == b.name and len(a.args) == len(b.args):
        for x, y in zip(a.args, b.args):
            unify(x, y)
    else:
        sa, sb = pretty(a, b)
        raise TypeCheckError(f"type mismatch: {sa} vs {sb}")

@dataclass
class Int:  value: int
@dataclass
class Bool: value: bool
@dataclass
class Var:  name: str
@dataclass
class Lam:  param: str; body: object
@dataclass
class App:  fn: object; arg: object
@dataclass
class If:   cond: object; then: object; other: object
@dataclass
class Let:  name: str; value: object; body: object


def lam(params, body):
    """lam("x y", e) is \\x. \\y. e"""
    for p in reversed(params.split()):
        body = Lam(p, body)
    return body

def app(f, *args):
    """app(f, a, b) is (f a) b"""
    for a in args:
        f = App(f, a)
    return f

@dataclass
class Scheme:
    vars: list      # the quantified variables ("for all a, b")
    type: object


def free_vars(t, acc=None):
    acc = {} if acc is None else acc
    t = prune(t)
    if isinstance(t, TVar):
        acc[t.id] = t
    elif isinstance(t, TFun):
        free_vars(t.arg, acc); free_vars(t.res, acc)
    else:
        for a in t.args:
            free_vars(a, acc)
    return acc


def generalise(env, t):
    """Quantify the variables of t that no entry of env mentions."""
    in_env = {}
    for s in env.values():
        for k, v in free_vars(s.type).items():
            if v not in s.vars:
                in_env[k] = v
    return Scheme([v for k, v in free_vars(t).items() if k not in in_env], t)


def instantiate(s):
    """Replace the quantified variables with fresh ones: every use gets its own copy."""
    fresh = {v.id: TVar() for v in s.vars}
    def copy(t):
        t = prune(t)
        if isinstance(t, TVar):
            return fresh.get(t.id, t)
        if isinstance(t, TFun):
            return TFun(copy(t.arg), copy(t.res))
        return TCon(t.name, [copy(a) for a in t.args])
    return copy(s.type)


def mono(t):
    """A scheme with nothing quantified: used for lambda parameters."""
    return Scheme([], t)


ident = TFun(TVar(), TVar())
unify(ident.arg, ident.res)                     # pretend we inferred \x. x
scheme = generalise({}, ident)
# 1 a -> a
# False

BUILTINS = {
    "+":  mono(fn(INT, INT, INT)),
    "==": mono(fn(INT, INT, BOOL)),
}


def infer(e, env):
    match e:
        case Int():
            return INT
        case Bool():
            return BOOL
        case Var(name):
            if name not in env:
                raise TypeCheckError(f"unbound variable {name!r}")
            return instantiate(env[name])               # a fresh copy at every use
        case Lam(param, body):
            tv = TVar()                                 # the parameter's type is unknown for now
            return TFun(tv, infer(body, {**env, param: mono(tv)}))
        case App(f, a):
            tf = prune(infer(f, env))
            ta = infer(a, env)
            if isinstance(tf, TCon):                    # a clearer message than a raw mismatch
                sf, sa = pretty(tf, ta)
                raise TypeCheckError(f"cannot call a value of type {sf} as a function (argument has type {sa})")
            tr = TVar()                                 # the result type is unknown for now
            unify(tf, TFun(ta, tr))                     # "f must be a function from ta to tr"
            return tr
        case If(c, t, o):
            tc = infer(c, env)
            try:
                unify(tc, BOOL)
            except TypeCheckError:
                raise TypeCheckError(f"if condition must be bool, found {pretty(tc)[0]}") from None
            tt, to = infer(t, env), infer(o, env)
            try:
                unify(tt, to)
            except TypeCheckError:
                st, so = pretty(tt, to)
                raise TypeCheckError(f"if branches have different types: {st} and {so}") from None
            return tt
        case Let(name, value, body):
            tv = infer(value, env)
            return infer(body, {**env, name: generalise(env, tv)})   # generalise only at let
    raise TypeCheckError(f"unknown expression {e!r}")


def type_of(e, env=BUILTINS):
    try:
        return pretty(infer(e, env))[0]
    except TypeCheckError as err:
        return f"error: {err}"

identity = lam("x", Var("x"))
# a -> a

compose = lam("f g x", app(Var("f"), app(Var("g"), Var("x"))))
# (a -> b) -> (c -> a) -> c -> b

twice = lam("f x", app(Var("f"), app(Var("f"), Var("x"))))
# (a -> a) -> a -> a

inc = lam("x", app(Var("+"), Var("x"), Int(1)))
# int -> int

id_at_two_types = Let("id", identity,
                      If(app(Var("id"), Bool(True)), app(Var("id"), Int(1)), Int(2)))
# int

bad = lam("f", If(app(Var("f"), Bool(True)), app(Var("f"), Int(1)), Int(2)))
# error: type mismatch: bool vs int

errors = {
    "apply an int":      app(Int(1), Int(2)),
    "int condition":     If(Int(1), Int(2), Int(3)),
    "branch mismatch":   If(Bool(True), Int(2), Bool(False)),
    "self-application":  lam("x", app(Var("x"), Var("x"))),
    "wrong argument":    app(Var("+"), Bool(True)),
    "unbound name":      Var("nope"),
}
for label, expr in errors.items():
    print(f"{label:17}", type_of(expr))
# apply an int      error: cannot call a value of type int as a function (argument has type int)
# int condition     error: if condition must be bool, found int
# branch mismatch   error: if branches have different types: int and bool
# self-application  error: infinite type: a would have to equal a -> b
# wrong argument    error: type mismatch: int vs bool
# unbound name      error: unbound variable 'nope'

f_type, result = TVar(), TVar()
unify(f_type, TFun(INT, result))                 # step 3 and 4
# int -> a | (int -> a) -> a

try:
    unify(TFun(INT, result), TFun(BOOL, result))  # int vs bool is a clash
except TypeCheckError as e:
    print(e)
# type mismatch: int vs bool
```

</details>

## Problems

### Programming Paradigms, Lambda Calculus and Functional Ideas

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

### Type Systems and Type Inference

1. Infer by hand the types of `\x y. x`, `\f x. f x` and `\x. x + 1`, then confirm with `type_of`.
2. Explain in your own words why `\x. x x` has no type in HM, and show what the checker reports.
3. Extend the language with pairs: add built-ins `pair : a -> b -> pair a b` and `fst : pair a b -> a` without changing `infer` or `unify`. What is the type of `pair 1 true`, and of `\p. fst p`?
4. Add lists by the same route: `nil : list a`, `cons : a -> list a -> list a`, `head : list a -> a`. Show that `cons 1 (cons 2 nil)` is `list int` and that mixing an int and a bool in one list is an error.
5. Show why generalisation happens at `let` and not at lambda parameters: write the same body twice, once with `let` and once with a lambda parameter, and compare.
6. Add a fixed-point built-in `fix : (a -> a) -> a` so a function can call itself, and type a "sum from 1 to n" function. Why is it safe to give `fix` a polymorphic type but not to type self-application directly?

<details>
<summary>Solutions</summary>

1. By hand: `\x y. x` takes something of type `a` and then something of type `b` and returns the first, so `a -> b -> a`. `\f x. f x` needs `f : a -> b` and `x : a`, so `(a -> b) -> a -> b`. `\x. x + 1` forces `x : int` because of `+`, so `int -> int`.
   ```python
   print(type_of(lam("x y", Var("x"))))
   # a -> b -> a
   print(type_of(lam("f x", app(Var("f"), Var("x")))))
   # (a -> b) -> a -> b
   print(type_of(lam("x", app(Var("+"), Var("x"), Int(1)))))
   # int -> int
   ```
2. `x` gets an unknown type `a`. The application `x x` demands `a = a -> b` for some `b`. Whatever `a` is, it would have to contain itself as its own argument type, which is an infinite type. The occurs check detects this and rejects the term. (In the untyped lambda calculus the term is fine and loops forever when applied to itself; types are what rule it out. The price is that some meaningful programs are no longer expressible without extra features such as recursive types.)
   ```python
   print(type_of(lam("x", app(Var("x"), Var("x")))))
   # error: infinite type: a would have to equal a -> b
   ```
3. Built-in schemes list their quantified variables explicitly. Because the environment is just a dictionary, the checker needs no changes, and generic constructors in `unify` already handle `pair a b`.
   ```python
   pa, pb = TVar(), TVar()
   pair_t = TCon("pair", [pa, pb])
   PAIRS = {**BUILTINS,
            "pair": Scheme([pa, pb], fn(pa, pb, pair_t)),
            "fst":  Scheme([pa, pb], fn(pair_t, pa))}
   print(type_of(app(Var("pair"), Int(1), Bool(True)), PAIRS))
   # pair int bool
   print(type_of(lam("p", app(Var("fst"), Var("p"))), PAIRS))
   # pair a b -> a
   ```
4. ```python
   la, lb = TVar(), TVar()
   list_a = TCon("list", [la])
   LISTS = {**BUILTINS,
            "nil":  Scheme([la], list_a),
            "cons": Scheme([la], fn(la, list_a, list_a)),
            "head": Scheme([la], fn(list_a, la))}
   nums = app(Var("cons"), Int(1), app(Var("cons"), Int(2), Var("nil")))
   print(type_of(nums, LISTS))
   # list int
   print(type_of(app(Var("head"), nums), LISTS))
   # int
   mixed = app(Var("cons"), Int(1), app(Var("cons"), Bool(True), Var("nil")))
   print(type_of(mixed, LISTS))
   # error: type mismatch: int vs bool
   ```
   Each use of `nil` is instantiated freshly, so one `nil` can end a list of ints and another a list of bools.
5. With `let` the name is generalised to `a -> a` and each use is a fresh copy. With a lambda parameter the name has a single monomorphic type, so the second use clashes with the first.
   ```python
   use_twice = If(app(Var("g"), Bool(True)), app(Var("g"), Int(1)), Int(2))
   print(type_of(Let("g", identity, use_twice)))
   # int
   print(type_of(lam("g", use_twice)))
   # error: type mismatch: bool vs int
   ```
   Generalising lambda parameters would be unsound: the caller of `\g. ...` decides what `g` is, and it might be a function that only works on bools.
6. `fix` unrolls a function as often as needed, with type `(a -> a) -> a`. For a recursive function `a` is `int -> int`.
   ```python
   fa = TVar()
   FIX = {**BUILTINS, "fix": Scheme([fa], fn(fn(fa, fa), fa))}
   sum_to = app(Var("fix"), lam("rec n",
       If(app(Var("=="), Var("n"), Int(0)),
          Int(0),
          app(Var("+"), Var("n"), app(Var("rec"), app(Var("+"), Var("n"), Int(-1)))))))
   print(type_of(sum_to, FIX))
   # int -> int
   ```
   Directly typing `\x. x x` would need a type equal to its own argument type, which HM forbids. `fix` is a *built-in with a stated type* that the language trusts, so recursion is allowed in a controlled way (real languages such as OCaml build `let rec` into the checker instead).

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Programming Paradigms, Lambda Calculus and Functional Ideas](01-paradigms-lambda-calculus-and-functional-ideas.md) · [Type Systems and Type Inference](02-type-systems-and-type-inference.md)
