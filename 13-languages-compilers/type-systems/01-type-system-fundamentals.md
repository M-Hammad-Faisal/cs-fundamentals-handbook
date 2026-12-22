# Type System Fundamentals

**Prerequisites:** [Type hints and static typing](../../08-modern-python/typing-hints/README.md) (annotations, `Protocol`, generics) and [classes and inheritance](../../04-oop/polymorphism-dunder/README.md). No compiler background is needed.

## 1. In plain words

A **type** is a label that says *what kind of thing a value is, and therefore what you may do with it*. Think of the labels on kitchen containers: "salt" and "sugar" look alike, and the label stops you putting salt in the tea. A **type system** is a set of rules that checks the labels for you. It rejects nonsense such as "multiply a string by a function" and can do so **before the program ever runs**, so the mistake costs a red underline instead of a production incident.

What a type system buys you:

- **Early errors:** a whole class of mistakes (wrong argument, missing field, forgotten `None` case) is found by a tool, not by a customer.
- **Documentation that cannot go stale:** the signature `(a -> b) -> list a -> list b` tells you a lot, and the checker keeps it true.
- **Safe refactoring:** rename a field or change a return type and the checker lists every place that breaks.
- **Speed:** when types are known in advance a compiler can skip run-time checks and pick faster machine code.

What it does not buy you: correct logic. A function typed `int -> int` can still return the wrong integer.

### The vocabulary

| Term | Plain meaning | Example |
|------|---------------|---------|
| **Static checking** | types are checked before running (at compile time or by a separate checker) | Java, Rust, Go, TypeScript, Python plus mypy/pyright |
| **Dynamic checking** | types are checked while running, at the moment of use | plain Python, JavaScript, Ruby |
| **Strong typing** | the language refuses to silently mix unrelated types | Python: `1 + "1"` is an error |
| **Weak typing** | the language quietly converts between types, sometimes surprisingly | JavaScript: `1 + "1"` is the string `"11"` |
| **Nominal typing** | two types are compatible because of their declared **names** and inheritance | Java classes, Python subclasses |
| **Structural typing** | two types are compatible if they have the **same shape** (the right methods) | Python `Protocol`, TypeScript, Go interfaces |
| **Parametric polymorphism (generics)** | one definition works for *every* type, with the type as a parameter | `first: list a -> a` |
| **Subtyping** | a `Cat` can be used wherever an `Animal` is expected | classes, interfaces |
| **Null safety / Option** | "might be missing" is part of the type, so you must handle it | Rust `Option<T>`, Kotlin `String?`, Python `str \| None` |
| **Soundness** | if the checker accepts the program, the checked kind of error cannot happen at run time | Rust and Haskell aim for it; TypeScript and Python checkers deliberately do not |
| **Type erasure** | the types are checked, then thrown away: they do not exist at run time | Java generics, TypeScript, Python hints |
| **Gradual typing** | you may annotate some code and leave the rest untyped, and the two mix | Python hints, TypeScript |

Two of these pairs are independent, which is the most common confusion. **Static vs dynamic** is about *when* checking happens. **Strong vs weak** is about *how strictly* types are enforced. Python is dynamic and strong; C is static and weak (it lets you treat memory as another type); JavaScript is dynamic and weak.

## 2. The vocabulary in running Python

Python checks types only at run time, and the hints are ignored by the interpreter:

```python
from typing import Protocol

def add(a: int, b: int) -> int:
    return a + b

print(add("ab", "cd"))                 # the hints say int, the interpreter does not care
# abcd

def shout(x):
    return x.upper()

try:
    print(shout(42))                   # dynamic checking: fails only when this line runs
except AttributeError as e:
    print(e)
# 'int' object has no attribute 'upper'
```

A static checker (mypy, pyright) would have flagged `add("ab", "cd")` and, given `def shout(x: str)`, also `shout(42)`, without running anything. That is **gradual typing**: the hints are optional, the checker is a separate tool, and the interpreter stays dynamic.

Python is **strong**: it will not guess what `1 + "1"` means.

```python
try:
    print(1 + "1")
except TypeError as e:
    print(e)
# unsupported operand type(s) for +: 'int' and 'str'
```

JavaScript is **weak** in this sense. It converts operands silently, so `1 + "1"` gives the string `"11"`, `"5" - 1` gives the number `4`, and `[] + {}` gives a string. Some of this is useful and much of it hides bugs, which is partly why TypeScript was invented on top of it.

**Structural typing** with a `Protocol`: any class with a matching `speak` method fits, with no inheritance needed.

```python
class Speaker(Protocol):
    def speak(self) -> str: ...

class Dog:
    def speak(self) -> str: return "woof"

class Robot:
    def speak(self) -> str: return "beep"

def announce(s: Speaker) -> str:
    return s.speak().upper()

print([announce(x) for x in (Dog(), Robot())])
# ['WOOF', 'BEEP']
```

Neither `Dog` nor `Robot` mentions `Speaker`. A **nominal** system would demand `class Dog(Speaker)`.

**Parametric polymorphism**: one function, every element type, and the checker tracks the relationship between input and output.

```python
def first[T](items: list[T]) -> T:
    return items[0]

print(first([1, 2]), first(["a"]))
# 1 a
```

A checker infers `int` for the first call and `str` for the second. The `T` is a variable that stands for "whatever the caller picks", which is the seed of [type inference](02-type-inference-hindley-milner.md).

A generic can also demand something of `T`. A **bound** says "any type, as long as it is at least this":

```python
class Animal:
    def noise(self) -> str: return "..."

class Cat(Animal):
    def noise(self) -> str: return "miaow"

class Kitten(Cat):
    def noise(self) -> str: return "mew"

def loudest[T: Animal](pets: list[T]) -> T:
    return max(pets, key=lambda p: len(p.noise()))

print(loudest([Cat(), Kitten()]).noise())
# miaow
```

`T: Animal` lets the body call `noise`, and the return type stays as precise as the input: give it cats and you get a `Cat`, not just an `Animal`.

**Subtyping and null safety.** `Cat` is a subtype of `Animal`, so a `Cat` works where an `Animal` is expected. A function that may return nothing should say so in its type, and then a checker forces the caller to handle it:

```python
print(issubclass(Cat, Animal))
# True

def find_user(uid: int) -> str | None:
    return {1: "ada"}.get(uid)

try:
    print(find_user(2).upper())        # a checker rejects this line: the result might be None
except AttributeError as e:
    print(e)
# 'NoneType' object has no attribute 'upper'
```

Tony Hoare called the null reference his "billion dollar mistake" because it lets any value secretly be missing. Option types move that possibility into the type, so forgetting the check becomes a compile-time error.

**Type erasure.** The hints vanish at run time: both lists below are plain `list`s, and you cannot ask "is this a `list[int]`?".

```python
ints, strs = [1], ["a"]
print(type(ints) is type(strs))
# True

try:
    isinstance(ints, list[int])
except TypeError as e:
    print(e)
# isinstance() argument 2 cannot be a parameterized generic

print(add.__annotations__)
# {'a': <class 'int'>, 'b': <class 'int'>, 'return': <class 'int'>}
```

Annotations are stored as data, not enforced. Libraries such as Pydantic read that data and *build* run-time checks from it, but that is the library's work, not the language's.

**Soundness** is a promise: "if you pass the checker, this kind of error cannot happen". Python checkers and TypeScript do not make that promise on purpose. They allow an escape hatch (`Any`, casts, untyped libraries) so that adding types to an old codebase is practical. A sound system like Rust's trades that convenience for stronger guarantees.

## 3. Subtyping and variance

"`Cat` is a subtype of `Animal`" is easy. The harder question is about types **built from** them: is a list of cats a list of animals? A function that accepts cats, is it a function that accepts animals? The answer is called **variance**.

Everyday picture: a box you only **take from** that holds cats is fine as a box of animals, because whatever comes out is an animal. A box you also **put into** is not: someone who believes it holds any animal may put a dog in the cat box.

| Variance | If `Cat <: Animal` then | Where it is safe | Python examples |
|----------|-------------------------|------------------|-----------------|
| **Covariant** | `F[Cat] <: F[Animal]` | values only come out | `tuple`, `Sequence`, `frozenset`, function results |
| **Contravariant** | `F[Animal] <: F[Cat]` | values only go in | function parameters |
| **Invariant** | neither | values go in and out | `list`, `dict` values, `set` |

(`A <: B` reads "A is a subtype of B".)

Here is what goes wrong if a mutable list were covariant. Python runs it, because Python does not check types; a static checker rejects the marked line:

```python
class Dog(Animal):
    def noise(self) -> str: return "woof"
    def fetch(self) -> str: return "stick"

def adopt(animals: list[Animal]) -> None:
    animals.append(Dog())                        # perfectly fine for a list of animals

cats: list[Cat] = [Cat()]
adopt(cats)                                      # a checker rejects this: list is invariant
print([type(c).__name__ for c in cats])
# ['Cat', 'Dog']
```

The "list of cats" now contains a dog. With `Sequence[Animal]`, which has no `append`, passing the cats would be safe.

For functions the direction **flips** on the input side. A handler that accepts *any* animal can stand in wherever a cat handler is wanted. A handler that accepts only cats cannot stand in for an animal handler. So `Callable[[Animal], str] <: Callable[[Cat], str]`.

### A tiny subtype checker

The rules fit in a few lines. A type is a class name, `("list", T)`, `("tuple", T)` (read-only) or `("fn", argument, result)`:

```python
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
```

Read the function rule as "accept **at least** as much, promise **at least** as precisely". Structural typing uses the same idea on shapes: a type with *more* methods is a subtype of a protocol that asks for fewer.

```python
def satisfies(have, need):                               # each is a set of method names
    return need <= have

print(satisfies({"speak", "fetch"}, {"speak"}), satisfies({"speak"}, {"speak", "fetch"}))
# True False
```

Languages differ here. Java arrays are covariant, so the dog-in-the-cat-array mistake compiles and fails at run time with `ArrayStoreException`. TypeScript treats arrays as covariant for convenience, one of its deliberate gaps in soundness.

## 4. Where types matter in real systems

- **APIs and service boundaries:** a typed contract (OpenAPI, protobuf, GraphQL schema, a typed client) makes the shape of a request a checked fact on both sides. Changing a field then breaks the build, not a customer.
- **Refactoring:** in a typed codebase "rename this and fix everything the checker lists" is a reliable workflow. In an untyped one you rely on test coverage to find the callers.
- **Documentation and tooling:** autocomplete, go-to-definition and hover documentation are driven by types. New team members read signatures before they read bodies.
- **Performance:** knowing a value is a 64-bit integer lets a compiler use one machine instruction and no boxing or tag checks. This is a large part of why statically typed compiled languages are usually faster than dynamic ones, and why JIT compilers work hard to *guess* types at run time.
- **Design:** making illegal states unrepresentable (an `Option` instead of a magic `-1`, an enum instead of a string) moves rules from comments into the type.

## 5. Common mistakes

- **Treating hints as run-time checks.** Python ignores annotations when running (see `add("ab", "cd")`). If data comes from outside (JSON, a form), validate it at run time with a library, and use hints for the code you control.
- **`Any` leaks.** One `Any` (or an untyped import) silently turns checking off for everything it touches. Use it sparingly and convert at the boundary into a real type.
- **Confusing strong with static (and weak with dynamic).** Python is dynamic *and* strong; C is static *and* weak. They are separate axes.
- **Fighting the checker with casts.** A cast is a promise you make to the tool; if it is wrong, the tool will not warn you later.
- **Expecting generics to exist at run time.** With erasure, `list[int]` and `list[str]` are the same class when the program runs.
- **Expecting `list[Cat]` to be accepted as `list[Animal]`.** Mutable containers are invariant; ask for `Sequence[Animal]` if the function only reads.

## 6. Two real-world examples

These are illustrative scenarios.

**Example 1: A renamed field across a service.** A team changes the `customer_id` field of an order from a number to a string (to support a new ID format). In a typed codebase the checker immediately lists every function that does arithmetic or comparisons with the old type: a handful in the billing module, two in a report generator, one in a test helper. Fixing them is a morning's work. In the untyped version the same change slips through, and the first symptom is a customer-facing report that fails only for orders created after the change. The type system did not make the change smaller; it made the *discovery* instant.

**Example 2: The missing-user crash.** A checkout service looks up a user by ID, and the function returns `None` for unknown IDs. The caller reads `.email` on the result. With a plain return type this works in every test (the test users exist) and crashes in production when a deleted account hits the endpoint. When the return type is declared as `User | None`, a checker marks the `.email` access as an error until the caller handles the missing case. The bug is the same; the difference is *when* a person finds out.

## 7. Practice

1. Classify each as accepted or rejected at run time by plain Python, and say which axis it shows: `"3" * 2`, `"3" + 2`, `True + 1`.
2. Write a `Protocol` called `Closer` with a `close` method and a function that closes everything in a list. Pass it a class that does not inherit from `Closer`.
3. Write a generic `last` function and say what a checker infers for `last([1.5])`.
4. A function is declared `def total(prices: list[float])` and only reads. A caller has a `list[MyPrice]`, where `MyPrice` subclasses `float`. Why is it rejected, and what should the signature be?
5. Use `is_subtype` to decide whether `(Cat -> Cat) <: (Cat -> Animal)`, and explain.
6. Data arrives as JSON with a field annotated `age: int`. Write a run-time check for it, and explain why the annotation alone is not enough.

<details>
<summary>Solutions</summary>

1. `"3" * 2` is accepted (repetition is a defined operation), `"3" + 2` is rejected (strong typing), and `True + 1` is accepted because `bool` is a subclass of `int` (subtyping, not weak typing). All three are judged at run time (dynamic checking).
   ```python
   print("3" * 2, True + 1, issubclass(bool, int))
   # 33 2 True
   try:
       "3" + 2
   except TypeError as e:
       print(e)
   # can only concatenate str (not "int") to str
   ```
2. ```python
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
   ```python
   def last[T](items: list[T]) -> T:
       return items[-1]

   print(last([1.5]))
   # 1.5
   ```
4. `list` is invariant: the function could legally append a plain `float` into the caller's `list[MyPrice]`. Since it only reads, declare `prices: Sequence[float]`, which is covariant.
5. ```python
   print(is_subtype(("fn", "Cat", "Cat"), ("fn", "Cat", "Animal")))
   # True
   ```
   The arguments are the same, and returning a `Cat` where an `Animal` was promised is safe (results are covariant).
6. ```python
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

## 8. Check yourself

1. What is the difference between static and dynamic checking, and between strong and weak typing?
2. What is the difference between nominal and structural typing? Which one is Python's `Protocol`?
3. What does "type erasure" mean, and what follows for `isinstance(x, list[int])`?
4. Why does an Option type (such as `str | None`) help avoid null errors?
5. What is the difference between covariant, contravariant and invariant?
6. Why is a mutable list invariant?
7. What does soundness promise, and why do some checkers give it up?

<details>
<summary>Answers</summary>

1. Static checking happens before the program runs; dynamic checking happens as each operation executes. Strong typing means the language refuses to mix unrelated types silently; weak typing converts between them implicitly. They are independent: Python is dynamic and strong, C is static and weak.
2. Nominal: types are compatible when declared so (by name or inheritance). Structural: compatible when they have the required shape. A `Protocol` is structural.
3. The types are checked and then discarded, so at run time `list[int]` and `list[str]` are both just `list`. That is why `isinstance(x, list[int])` is not allowed (it raises `TypeError` in Python).
4. It writes "may be missing" into the type, so a checker makes the caller handle the missing case before the value can be used.
5. Covariant keeps the subtype direction (`tuple[Cat]` is a `tuple[Animal]`), contravariant reverses it (function parameters), invariant allows neither (`list`).
6. Code holding it as `list[Animal]` could put a `Dog` into what the owner believes is a list of cats.
7. That a program the checker accepts cannot hit the checked kind of error at run time. Checkers give it up to allow escape hatches that make typing existing code practical.

</details>

[Back to Languages And Compilers](../README.md)
