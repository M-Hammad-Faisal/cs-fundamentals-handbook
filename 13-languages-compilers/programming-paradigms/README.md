# Programming Paradigms

A paradigm is a style of thinking about programs. This topic compares the main styles, then goes down to the lambda calculus underneath functional programming and the question of when expressions get evaluated.

## Detailed lessons

- [Programming paradigms and functional ideas](01-paradigms-and-functional-programming.md): four styles and logic programming, pure functions, fold, closures, algebraic data types
- [Lambda calculus and evaluation strategies](02-lambda-calculus-and-evaluation.md): Church numerals, a small beta reducer, eager and lazy evaluation

The rest of this page is the concept overview and quick reference.

## 1. The idea

Think of giving directions. You can list every turn ("left, then second right"), or just name the destination and let the driver choose the route. Both get you there. Programming paradigms differ in the same way: in what you spell out and what you leave to the language.

| Paradigm | You write | Everyday picture | Strong at |
|----------|-----------|------------------|-----------|
| Imperative | steps that change variables | a recipe | I/O, tight loops, low-level control |
| Object-oriented | objects holding data plus methods | staff who each look after their own records | state with rules that must stay consistent |
| Functional | expressions built from functions | an assembly line that never alters its input | transforming data, testing, concurrency |
| Declarative | the result you want | ordering a meal | queries, configuration, patterns |
| Logic | facts and rules | a puzzle solver | search and relationships |

Most languages mix them. Python is comfortable with the first three and uses SQL or regular expressions for the declarative parts.

## 2. The same job in three styles

```python
words = ["to", "be", "or", "not", "to", "be"]

counts = {}                                              # imperative: update state step by step
for w in words:
    counts[w] = counts.get(w, 0) + 1
print(counts)
# {'to': 2, 'be': 2, 'or': 1, 'not': 1}

from collections import Counter
print(dict(Counter(words)) == counts)                    # an object that knows how to count
# True

print({w: words.count(w) for w in sorted(set(words))})   # functional style: describe each entry
# {'be': 2, 'not': 1, 'or': 1, 'to': 2}
```

The third is short but rescans the list once per distinct word. Clarity and cost are separate questions.

## 3. Pure functions and side effects

A **pure function** depends only on its arguments and changes nothing else. A **side effect** is anything more: printing, writing a file, changing a list you were given.

```python
def total(prices):                                       # pure
    return sum(prices)

basket = [5, 7]
def add_fee(prices):                                     # impure: changes the caller's list
    prices.append(2)
    return sum(prices)

print(total(basket), add_fee(basket), total(basket))
# 12 14 14
```

The same call, `total(basket)`, gave two different answers because something else changed the list. A common design keeps the logic pure and pushes effects to the edges.

## 4. Functions as values

When a function is an ordinary value you can pass it in, return it and store it. A **closure** is a function that keeps the variables from where it was made.

```python
def make_discount(rate):
    return lambda price: price - price * rate // 100

student = make_discount(10)
print([student(p) for p in [100, 250]])
# [90, 225]
```

`map`, `filter`, sorting keys, callbacks and decorators all rest on this.

## 5. The lambda calculus in one paragraph

Take away everything except "make a function" and "call a function". What is left, the **lambda calculus**, can still express any computation. Numbers become "apply this n times" and `true`/`false` become "pick the first or the second". It is the theoretical core of functional languages.

## 6. When is work done?

| Strategy | Meaning | Python example |
|----------|---------|----------------|
| Eager | evaluate arguments before the call | ordinary function calls |
| Short-circuit | skip the right side if the left decides | `and`, `or` |
| Lazy | evaluate only when asked | generators, `lambda:` thunks |

```python
def noisy(n):
    print("working on", n)
    return n * n

lazy = (noisy(n) for n in [1, 2, 3])
print("nothing has run yet")
# nothing has run yet
print(next(lazy))
# working on 1
# 1
```

## 7. Algebraic data types

Functional languages describe data as "one of these shapes" (a **sum type**), where each shape has some fields (a **product type**). Code then takes the value apart with **pattern matching**. It is like a parcel desk that handles letters, boxes and tubes: one rule per shape, and nothing else gets through.

```python
from dataclasses import dataclass

@dataclass
class Circle:
    radius: int

@dataclass
class Rect:
    width: int
    height: int

def area(shape):
    match shape:
        case Circle(r):
            return 3 * r * r          # rough value of pi, to keep whole numbers
        case Rect(w, h):
            return w * h

print([area(s) for s in (Circle(2), Rect(3, 4))])
# [12, 12]
```

## 8. Choosing a style

| Situation | A good first choice |
|-----------|---------------------|
| Turning one collection into another | functional: comprehensions, `map`, `filter` |
| State with rules (an account, a connection) | object-oriented |
| Reading files, talking to a network | imperative |
| Questions over tables | declarative (SQL) |
| Chains of relationships (ancestors, dependencies) | logic rules |

A widely used mix is a "functional core, imperative shell": pure calculations inside, effects at the edges.

## 9. Common mistakes

- Treating a paradigm as a language: a language supports styles, often several.
- Thinking "functional" means no loops; it means no hidden mutation.
- Caching a function that is not pure.
- Forgetting that closures in a loop share the loop variable.
- Expecting a generator to run before anything reads it, or to be readable twice.

## 10. Where it appears in real systems

- **SQL** and infrastructure-as-code tools are declarative: you state the end result.
- **UI libraries** often ask for a pure function from state to screen.
- **Data pipelines** use map, filter and reduce because pure steps can run on many machines.
- **Rules engines and dependency solvers** borrow from logic programming.
- **Compilers** represent programs as algebraic data types and rewrite them with pattern matching.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is a paradigm? | A style of programming: imperative, object-oriented, functional, declarative or logic. |
| What is a pure function? | One whose result depends only on its arguments and which has no side effects. |
| What is immutability? | Never changing data after creating it; you build new values instead. |
| What is a closure? | A function plus the variables it captured from where it was defined. |
| What is a fold? | Combining a sequence into one value by applying a function to an accumulator. |
| What is an algebraic data type? | A type made of alternative cases (sum), each with fields (product), taken apart by pattern matching. |
| What does the lambda calculus show? | Functions and application alone can express all computation, including numbers and recursion. |
| Eager or lazy? | Eager evaluates arguments before the call; lazy only when needed; `and`, `or` and `if` skip work even in eager languages. |

Back to the [part overview](../README.md).
