# Type Inference: Building Hindley-Milner

**Prerequisites:** [Type system fundamentals](01-type-system-fundamentals.md) and [lambda calculus and evaluation strategies](../programming-paradigms/02-lambda-calculus-and-evaluation.md) (lambdas, currying, `let`). No compiler background is needed.

## 1. In plain words

It is detective work. Every unknown gets a placeholder (a **type variable**, "some type, not yet known"). Every operation gives clues: "the thing you call must be a function", "an `if` condition must be a bool", "both branches must agree". **Unification** is the step that merges two clues into one fact, or declares them contradictory. If all the clues fit together, the program is well typed and the leftover placeholders are the program's *most general type*.

## 2. Building the inference engine

So far we wrote the types. Languages such as OCaml, Haskell and (with extensions) Rust *work them out* for you:

```text
let compose f g x = f (g x)        (* you write no types at all *)
val compose : ('a -> 'b) -> ('c -> 'a) -> 'c -> 'b     (* the compiler tells you *)
```

The algorithm behind this is **Hindley-Milner** (HM, also called Algorithm W in its classic form), developed in the 1960s to 1980s by Hindley, Milner and Damas. Our plan: build a tiny language and its inference engine in about 150 lines.

### 2.1 Types

Three kinds of type: a variable, a constructor (`int`, `bool`, or `list a`), and a function type `arg -> res`. A `TVar` starts empty (`ref` is `None`) and, when unification learns what it is, points at the answer.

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
```

`prune` matters: once a variable is bound, every later look at it must see what it was bound to.

A **pretty-printer** makes the results readable. It names unresolved variables `a`, `b`, `c` in order of first appearance and adds brackets only where needed (the left of an arrow, or an argument of a constructor):

```python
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
print(pretty(fn(fn(x, y), x, y))[0])
# (a -> b) -> a -> b
print(pretty(TFun(TCon("list", [TCon("list", [x])]), INT))[0])
# list (list a) -> int
```

### 2.2 Unification and the occurs check

`unify(a, b)` makes two types equal by filling in variables, or raises an error. The cases:

1. Same thing already: nothing to do.
2. One side is an unbound variable: bind it to the other side, **after the occurs check**.
3. Both are functions: unify the arguments, then the results.
4. Both are constructors with the same name and arity: unify their arguments pairwise.
5. Anything else (`int` vs `bool`, `int` vs a function): a type error.

The **occurs check** refuses to bind `a := a -> b`, because that would need a type that contains itself: `a = ((a -> b) -> b) -> b ...` forever. No finite type solves it, so the program is rejected.

```python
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
```

### 2.3 A tiny language

Seven expression forms are enough: integer and boolean literals, variables, one-argument lambdas (`\x. body`), application (`f x`), `if`, and `let`. Multi-argument functions are curried: `\x y. e` means `\x. \y. e`, and `f a b` means `(f a) b`.

```python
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
```

### 2.4 Generalisation and instantiation (let-polymorphism)

Compare two functions: `\x. x` can be used on an int *and* on a bool in the same program, but a *parameter* `f` of a function must be one fixed type inside that function. Everyday picture: a `let`-bound name is a **rubber stamp** (you may ink it onto any paper), while a lambda parameter is a **single sheet already inked** (one colour only).

HM encodes this with a **type scheme**: a type plus a list of **quantified** variables, read "for all a, b: ...". Two operations:

- **Generalisation** (at `let`): after inferring the type of the bound value, quantify every variable that does not also appear in the surrounding environment. Those variables are genuinely free to be anything.
- **Instantiation** (at each use of a variable): replace the quantified variables with *fresh* ones, so each use gets its own private copy of the type.

```python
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
print(len(scheme.vars), pretty(instantiate(scheme))[0])
# 1 a -> a
print(instantiate(scheme).arg is instantiate(scheme).arg)
# False
```

`False` is the point: each instantiation has its own variable, so one use at `int` cannot disturb another use at `bool`.

### 2.5 The inference function

`infer(expr, env)` walks the expression and returns its type, calling `unify` whenever two things must agree. The environment `env` maps names to schemes. The built-ins `+` and `==` are curried: `int -> int -> int` and `int -> int -> bool`.

```python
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
```

### 2.6 Trying it

```python
identity = lam("x", Var("x"))
print(type_of(identity))
# a -> a

compose = lam("f g x", app(Var("f"), app(Var("g"), Var("x"))))
print(type_of(compose))
# (a -> b) -> (c -> a) -> c -> b

twice = lam("f x", app(Var("f"), app(Var("f"), Var("x"))))
print(type_of(twice))
# (a -> a) -> a -> a

inc = lam("x", app(Var("+"), Var("x"), Int(1)))
print(type_of(inc))
# int -> int
```

Nobody wrote a type, yet the answers are the most general ones. `twice` applies `f` to its own result, so `f`'s input and output must be the same type `a`. The `int` in `inc` came from `+`'s type alone.

**Let-polymorphism**: a `let`-bound `id` is used at `bool` and at `int` in the same expression.

```python
id_at_two_types = Let("id", identity,
                      If(app(Var("id"), Bool(True)), app(Var("id"), Int(1)), Int(2)))
print(type_of(id_at_two_types))
# int
```

Contrast a lambda-bound `f`, which has only one type inside the body:

```python
bad = lam("f", If(app(Var("f"), Bool(True)), app(Var("f"), Int(1)), Int(2)))
print(type_of(bad))
# error: type mismatch: bool vs int
```

**Error messages.** Each of these is a mistake a runtime would find only when the line executes:

```python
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
```

### 2.7 Unification, step by step

Take `\f. f 1`. The program says: "a function that receives a function `f` and calls it on `1`".

1. `f` is a lambda parameter, so it gets a fresh unknown type: `f : a`.
2. The literal `1` has type `int`.
3. The application `f 1` needs a result type, so make another unknown `b`, and demand that `f` is a function from `int` to `b`: **unify `a` with `int -> b`**.
4. `a` is an unbound variable. Occurs check: does `a` appear inside `int -> b`? No. So bind `a := int -> b`.
5. The lambda's type is `a -> b`. Prune `a` and it reads `(int -> b) -> b`. Renaming the leftover variable gives `(int -> a) -> a`.

```python
f_type, result = TVar(), TVar()
unify(f_type, TFun(INT, result))                 # step 3 and 4
print(pretty(f_type)[0], "|", pretty(TFun(f_type, result))[0])
# int -> a | (int -> a) -> a

try:
    unify(TFun(INT, result), TFun(BOOL, result))  # int vs bool is a clash
except TypeCheckError as e:
    print(e)
# type mismatch: int vs bool
```

Now the failing case `\x. x x`: `x : a`, then `x x` needs `a` to be a function from `a` to `b`, so unify `a` with `a -> b`. The occurs check fires because `a` appears on the right-hand side. Reading it as a sentence: "x must be something you can call, and the thing you pass it is x itself, so x's type would contain itself". That is why the self-application example above reports an infinite type.

### 2.8 What this has to do with real languages

- **OCaml and Haskell** use HM (Haskell with many extensions on top). You may omit nearly every annotation, and the compiler still checks everything. Haskell programmers still write top-level signatures as documentation and to get better error messages.
- **Rust** infers local variable types with an HM-style unification engine, but requires explicit types on function signatures. That keeps errors local and keeps APIs readable.
- **TypeScript** infers from initial values and from return statements (`const n = 5` is a `number`). Its inference is mostly local and flow-based, not full HM, because it must cope with a huge dynamic language and subtyping. Subtyping makes complete inference much harder, which is why such languages ask for annotations at boundaries.
- **Python** checkers infer local variable types from assignments but expect annotations on function parameters.

The common pattern: **inference inside, annotations at the boundaries**.

Our language is deliberately small. Real inference also handles recursion (`let rec`), data types, type classes or traits, records and effects, but the core loop of "placeholder, clue, unify, generalise at let" is the same.

## 3. What changes in real systems

- **Error location.** Unification reports where two facts first clashed, which can be far from the real mistake. A signature on a function narrows where the error can be.
- **Cost.** HM is fast on programs people actually write, although specially built nested `let`s can make the inferred types grow exponentially.
- **Extensions.** Adding subtyping, overloading or higher-rank types makes complete inference much harder or impossible, so languages ask for more annotations.

## 4. Common mistakes

- **Over-trusting inference and the checker.** Types prove the *kinds* of things you check, not that the logic is right. A passing checker means no type errors, not no bugs, and an unsound system (casts, `Any`) can still fail at run time.
- **Confusing strong with static (and weak with dynamic).** Python is dynamic *and* strong; C is static *and* weak. They are separate axes.
- **Assuming a more general type is "less typed".** `a -> a` is the *most informative* type for the identity function: it says the function can do nothing with the value except return it.

- **Forgetting the occurs check**, which builds a cyclic type and sends the printer or the unifier into endless recursion.
- **Generalising variables that the environment still mentions**, which lets one unknown be used at two incompatible types.
- **Reusing a scheme without instantiating it**, so the first use fixes the type for every later use.

## 5. Two real-world examples

These are illustrative scenarios.

**Example 1: The error far from the cause.** A developer in a language with inference passes arguments to a helper in the wrong order. The helper has no signature, so the compiler happily infers an odd type for it and reports a mismatch several calls away. Adding a signature to the helper moves the error to the wrong call.

**Example 2: A config rule checker.** A team lets users write small filter expressions. Before saving a rule, the service infers its type and rejects anything that is not `bool`, such as adding a number to a flag. The user sees the message while editing, not at night when the rule first runs.

## 6. Practice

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

## 7. Check yourself

1. In HM inference, what is a type variable, and what does unification do?
2. What does the occurs check prevent, and which term in this lesson triggers it?
3. Why can `let id = \x. x in ...` use `id` at two types while a lambda parameter cannot?
4. Where do real languages place type annotations even when they have inference, and why?
5. What is the difference between generalisation and instantiation?
6. What type does the lesson's `compose` get, and where did the `int` in `inc`'s type come from?
7. Why does `prune` exist?

<details>
<summary>Answers</summary>

1. A type variable is a placeholder for a not-yet-known type. Unification makes two types equal by binding variables, or reports a clash if they cannot be made equal.
2. It prevents binding a variable to a type that contains that variable, which would be an infinite type. Self-application, `\x. x x`, triggers it.
3. `let` generalises: the bound variable's type becomes a scheme with quantified variables, and each use instantiates a fresh copy. A lambda parameter has one monomorphic type shared by every use inside its body.
4. At boundaries: function signatures (Rust), top-level definitions (Haskell, by convention) and module interfaces. Annotations there document intent, give clearer error messages and stop an inference mistake from spreading across a codebase.
5. Generalisation, at `let`, quantifies the variables the environment does not mention; instantiation, at each use, replaces them with fresh ones.
6. `(a -> b) -> (c -> a) -> c -> b`; the `int` came from the type of the built-in `+`.
7. A bound variable points at its answer, so `prune` follows those links to see what the variable currently stands for.

</details>

[Back to Languages And Compilers](../README.md)
