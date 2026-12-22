# Type Systems: Exercises

These problems go with the [Type Systems lesson](README.md). Try each one before opening its solution.

## Problems

### Type System Fundamentals

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from typing import Protocol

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

class Animal:
    def noise(self) -> str: return "..."

class Cat(Animal):
    def noise(self) -> str: return "miaow"

class Kitten(Cat):
    def noise(self) -> str: return "mew"

def loudest[T: Animal](pets: list[T]) -> T:
    return max(pets, key=lambda p: len(p.noise()))

# miaow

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

class Dog(Animal):
    def noise(self) -> str: return "woof"
    def fetch(self) -> str: return "stick"

def adopt(animals: list[Animal]) -> None:
    animals.append(Dog())                        # perfectly fine for a list of animals

cats: list[Cat] = [Cat()]
adopt(cats)                                      # a checker rejects this: list is invariant
# ['Cat', 'Dog']

PARENT = {"Cat": "Animal", "Dog": "Animal", "Animal": "object"}

def is_subtype(a, b):
    match a, b:
        case str(), str():                               # nominal: follow the declared parents
            return a == b or (a in PARENT and is_subtype(PARENT[a], b))
        case ("tuple", x), ("tuple", y):                 # read-only: covariant
            return is_subtype(x, y)
        case ("list", x), ("list", y):                   # mutable: invariant
            return is_subtype(x, y) and is_subtype(y, x)
        case ("fn", a1, r1), ("fn", a2, r2):             # argument flips, result does not
            return is_subtype(a2, a1) and is_subtype(r1, r2)
        case _:
            return a == b

checks = {
    "Cat <: Animal":                   ("Cat", "Animal"),
    "Animal <: Cat":                   ("Animal", "Cat"),
    "tuple[Cat] <: tuple[Animal]":     (("tuple", "Cat"), ("tuple", "Animal")),
    "list[Cat] <: list[Animal]":       (("list", "Cat"), ("list", "Animal")),
    "(Animal->Cat) <: (Cat->Animal)":  (("fn", "Animal", "Cat"), ("fn", "Cat", "Animal")),
    "(Cat->Cat) <: (Animal->Animal)":  (("fn", "Cat", "Cat"), ("fn", "Animal", "Animal")),
}
for label, (a, b) in checks.items():
    print(f"{label:32}", is_subtype(a, b))
# Cat <: Animal                    True
# Animal <: Cat                    False
# tuple[Cat] <: tuple[Animal]      True
# list[Cat] <: list[Animal]        False
# (Animal->Cat) <: (Cat->Animal)   True
# (Cat->Cat) <: (Animal->Animal)   False

def satisfies(have, need):                               # each is a set of method names
    return need <= have

# True False
```

</details>

1. Classify each as accepted or rejected at run time by plain Python, and say which axis it shows: `"3" * 2`, `"3" + 2`, `True + 1`.
2. Write a `Protocol` called `Closer` with a `close` method and a function that closes everything in a list. Pass it a class that does not inherit from `Closer`.
3. Write a generic `last` function and say what a checker infers for `last([1.5])`.
4. A function is declared `def total(prices: list[float])` and only reads. A caller has a `list[MyPrice]`, where `MyPrice` subclasses `float`. Why is it rejected, and what should the signature be?
5. Use `is_subtype` to decide whether `(Cat -> Cat) <: (Cat -> Animal)`, and explain.
6. Data arrives as JSON with a field annotated `age: int`. Write a run-time check for it, and explain why the annotation alone is not enough.

<details>
<summary>Solutions</summary>

1. `"3" * 2` is accepted (repetition is a defined operation), `"3" + 2` is rejected (strong typing), and `True + 1` is accepted because `bool` is a subclass of `int` (subtyping, not weak typing). All three are judged at run time (dynamic checking).
   ```python no-run
   print("3" * 2, True + 1, issubclass(bool, int))
   # 33 2 True
   try:
       "3" + 2
   except TypeError as e:
       print(e)
   # can only concatenate str (not "int") to str
   ```
2. ```python no-run
   class Closer(Protocol):
       def close(self) -> str: ...

   class Door:
       def close(self) -> str: return "door shut"

   def close_all(items: list[Closer]) -> list[str]:
       return [item.close() for item in items]

   print(close_all([Door()]))
   # ['door shut']
   ```
   `Door` fits by shape alone (structural typing).
3. A checker infers `float`, because `T` is solved from the argument.
   ```python no-run
   def last[T](items: list[T]) -> T:
       return items[-1]

   print(last([1.5]))
   # 1.5
   ```
4. `list` is invariant: the function could legally append a plain `float` into the caller's `list[MyPrice]`. Since it only reads, declare `prices: Sequence[float]`, which is covariant.
5. ```python no-run
   print(is_subtype(("fn", "Cat", "Cat"), ("fn", "Cat", "Animal")))
   # True
   ```
   The arguments are the same, and returning a `Cat` where an `Animal` was promised is safe (results are covariant).
6. ```python no-run
   def parse_age(data: dict) -> int:
       age = data.get("age")
       if type(age) is not int:                      # isinstance would also let True through
           raise ValueError(f"age must be an int, got {age!r}")
       return age

   print(parse_age({"age": 20}))
   # 20
   try:
       parse_age({"age": "20"})
   except ValueError as e:
       print(e)
   # age must be an int, got '20'
   ```
   The interpreter ignores annotations, and a static checker never sees data that arrives at run time.

</details>

### Type Inference

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import itertools
from dataclasses import dataclass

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

1. Infer by hand the types of `\x y. x`, `\f x. f x` and `\x. x + 1`, then confirm with `type_of`.
2. Explain in your own words why `\x. x x` has no type in HM, and show what the checker reports.
3. Extend the language with pairs: add built-ins `pair : a -> b -> pair a b` and `fst : pair a b -> a` without changing `infer` or `unify`. What is the type of `pair 1 true`, and of `\p. fst p`?
4. Add lists by the same route: `nil : list a`, `cons : a -> list a -> list a`, `head : list a -> a`. Show that `cons 1 (cons 2 nil)` is `list int` and that mixing an int and a bool in one list is an error.
5. Show why generalisation happens at `let` and not at lambda parameters: write the same body twice, once with `let` and once with a lambda parameter, and compare.
6. Add a fixed-point built-in `fix : (a -> a) -> a` so a function can call itself, and type a "sum from 1 to n" function. Why is it safe to give `fix` a polymorphic type but not to type self-application directly?

<details>
<summary>Solutions</summary>

1. By hand: `\x y. x` takes something of type `a` and then something of type `b` and returns the first, so `a -> b -> a`. `\f x. f x` needs `f : a -> b` and `x : a`, so `(a -> b) -> a -> b`. `\x. x + 1` forces `x : int` because of `+`, so `int -> int`.
   ```python no-run
   print(type_of(lam("x y", Var("x"))))
   # a -> b -> a
   print(type_of(lam("f x", app(Var("f"), Var("x")))))
   # (a -> b) -> a -> b
   print(type_of(lam("x", app(Var("+"), Var("x"), Int(1)))))
   # int -> int
   ```
2. `x` gets an unknown type `a`. The application `x x` demands `a = a -> b` for some `b`. Whatever `a` is, it would have to contain itself as its own argument type, which is an infinite type. The occurs check detects this and rejects the term. (In the untyped lambda calculus the term is fine and loops forever when applied to itself; types are what rule it out. The price is that some meaningful programs are no longer expressible without extra features such as recursive types.)
   ```python no-run
   print(type_of(lam("x", app(Var("x"), Var("x")))))
   # error: infinite type: a would have to equal a -> b
   ```
3. Built-in schemes list their quantified variables explicitly. Because the environment is just a dictionary, the checker needs no changes, and generic constructors in `unify` already handle `pair a b`.
   ```python no-run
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
4. ```python no-run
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
   ```python no-run
   use_twice = If(app(Var("g"), Bool(True)), app(Var("g"), Int(1)), Int(2))
   print(type_of(Let("g", identity, use_twice)))
   # int
   print(type_of(lam("g", use_twice)))
   # error: type mismatch: bool vs int
   ```
   Generalising lambda parameters would be unsound: the caller of `\g. ...` decides what `g` is, and it might be a function that only works on bools.
6. `fix` unrolls a function as often as needed, with type `(a -> a) -> a`. For a recursive function `a` is `int -> int`.
   ```python no-run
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
**Go deeper (detailed step-by-step lessons):** [Type System Fundamentals](01-type-system-fundamentals.md) · [Type Inference](02-type-inference-hindley-milner.md)
