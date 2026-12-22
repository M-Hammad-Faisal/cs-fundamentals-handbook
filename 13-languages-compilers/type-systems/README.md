# Type Systems

A type system checks that values are used in ways that make sense, often before the program runs. This topic explains the vocabulary (including variance) and then builds a working type-inference engine.

## Detailed lessons

- [Type system fundamentals](01-type-system-fundamentals.md): static and dynamic, strong and weak, structural and nominal, generics, subtyping and variance
- [Type inference: building Hindley-Milner](02-type-inference-hindley-milner.md): type variables, unification, the occurs check and let-polymorphism

The rest of this page is the concept overview and quick reference.

## 1. The idea

A **type** says what kind of thing a value is, and so what you may do with it. It is like the shape of a plug: it will not fit the wrong socket, and you find that out before any current flows. A **type system** is the set of rules that does the checking. It prevents some kinds of mistake; it does not prove that your logic is right.

## 2. Two separate questions

| | Question | One end | Other end |
|-|----------|---------|-----------|
| **Static or dynamic** | *When* are types checked? | before running (Java, Rust, Go) | while running (Python, JavaScript) |
| **Strong or weak** | *How freely* are values converted? | refuses to mix (Python) | converts silently (JavaScript, C in places) |

"Strong" and "weak" are informal labels and people draw the line differently, so it helps to name the actual conversion you mean.

```python
def label(n):
    return "item " + n              # wrong for an int, but nothing complains yet

try:
    label(3)
except TypeError as e:
    print(e)
# can only concatenate str (not "int") to str
```

Python noticed only when the line ran (dynamic), and refused to guess (strong). A static checker given `def label(n: int)` reports the line without running it.

## 3. What makes two types compatible

- **Nominal:** by declared name or inheritance. `class Cat(Animal)`.
- **Structural:** by shape. Anything with the right methods fits, as with `typing.Protocol`.

```python
class Duck:
    def __len__(self): return 2

from collections.abc import Sized
print(isinstance(Duck(), Sized))    # no inheritance: the shape is enough
# True
```

## 4. Generics

**Parametric polymorphism** means one definition for every type, with the type as a parameter. It keeps the link between input and output, which `Any` throws away.

```python
def pair[T](x: T) -> tuple[T, T]:
    return (x, x)

print(pair(1), pair("a"))
# (1, 1) ('a', 'a')
```

## 5. Subtyping and variance

A **subtype** can be used where its parent type is expected. Variance says what that means for containers and functions.

| Kind | Rule | Example |
|------|------|---------|
| Covariant | same direction | a tuple of cats is a tuple of animals |
| Contravariant | reversed | a handler of any animal serves as a cat handler |
| Invariant | neither | a list of cats is not a list of animals |

The short version: read-only is covariant, write-only is contravariant, read and write is invariant.

## 6. Missing values

In many languages any reference may secretly be "nothing". An **optional** type (`str | None` in Python, `Option<T>` in Rust) writes that possibility down, and a checker then insists you handle it.

```python
def nickname(user: str) -> str | None:
    return {"ada": "countess"}.get(user)

name = nickname("bob")
print(name.upper() if name is not None else "no nickname")
# no nickname
```

## 7. Erasure and soundness

Many checkers look at types and then throw them away (**type erasure**), so a hint does not protect data arriving from outside.

```python
def double(n: int) -> int:
    return n * 2

print(double("ha"))                 # the hint is not enforced
# haha
```

A type system is **sound** if a program it accepts cannot hit the checked kind of error. Some choose not to be: TypeScript and Python checkers allow escape hatches so existing code can be typed gradually. Validate external input at the boundary.

## 8. Type inference

Languages such as OCaml and Haskell work types out from the code. Each unknown gets a placeholder, each operation adds a constraint ("this must be a function"), and **unification** solves the constraints, like filling in a sudoku. If two clues contradict each other, that is a type error. **Hindley-Milner** is the classic algorithm; most mainstream languages infer locally and ask for annotations at function boundaries.

### A worked example

Infer the type of `lambda f: f(1) + 1` by hand:

| Step | Clue | Conclusion |
|------|------|------------|
| 1 | `f` is a parameter | `f : a` (unknown) |
| 2 | `f` is called with `1` | `a = int -> b` |
| 3 | the result is added to `1` | `b = int` |
| 4 | put it together | `f : int -> int`, the whole term `(int -> int) -> int` |

Nobody wrote a type, yet calling it with something that is not a function, such as `3`, can be rejected before the program runs.

## 9. Common mistakes

- Believing Python type hints are enforced at run time. They are not.
- Mixing up static/dynamic with strong/weak.
- Using `Any` or casts until the checker no longer checks anything.
- Expecting `list[Cat]` to be accepted where `list[Animal]` is required.
- Treating "it type-checks" as "it is correct".

## 10. Where it appears in real systems

- **API contracts** (OpenAPI, protobuf, GraphQL) type the messages between services.
- **Large refactors** follow the checker's list of broken places.
- **Editors** use types for completion and navigation.
- **Compilers and JITs** use known types to choose faster machine code.
- **Input validation** libraries turn annotations into run-time checks at the boundary.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Static or dynamic? | Static checks types before running; dynamic checks them while running. |
| Strong or weak? | A separate, informal axis: how freely values are silently converted. |
| Nominal or structural? | Compatible by declared name, or by having the required shape. |
| What are generics? | One definition that works for any type, keeping the relationship between input and output. |
| What is variance? | How subtyping of parts carries over: covariant (read), contravariant (write), invariant (both). |
| What is type erasure? | Types are checked, then not kept at run time, so `list[int]` is just `list`. |
| What does type inference do? | Works out unwritten types by generating constraints and solving them by unification. |
| What is let-polymorphism? | A let-bound function such as the identity can be used at several different types. |

Back to the [part overview](../README.md).
