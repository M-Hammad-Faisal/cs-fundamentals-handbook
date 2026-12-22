# Python Fundamentals

A seven-lesson crash course in the Python you need for the rest of the handbook. It starts from the beginning; if you already write Python comfortably, skim the "Check yourself" sections and move on.

## Detailed lessons

- [Variables, types and operators](01-variables-types-operators.md): names and values, `int`, `float`, `str`, `bool`, arithmetic, comparison, input and output, f-strings
- [Control flow](02-control-flow.md): `if`, `elif`, `else`, `for`, `while`, `break`, `continue`, nested loops, counting and searching patterns
- [Functions](03-functions.md): parameters, return values, defaults, scope, docstrings, recursion, functions as values
- [Strings, lists, tuples, dicts, sets](04-strings-lists-dicts-sets.md): slicing, methods, comprehensions, counting and grouping, choosing a collection
- [Files, modules and errors](05-files-modules-errors.md): reading and writing files, CSV and JSON, `pathlib`, imports, `try` and `except`
- [Debugging and testing](06-debugging-and-testing.md): reading tracebacks, a debugging method, `assert`, `unittest`, `pytest`, regression tests
- [Classes: a first look](07-classes-first-look.md): objects, attributes, methods, `__init__`, `__str__`, a bank account

**How to study:** type every example (do not copy and paste), change it, break it on purpose, then do the practice questions before opening the solutions. Run code in the REPL (the interactive prompt) or save it in a `.py` file ([setup](../setup/README.md)).

After this, continue with [command line and Git](../command-line-and-git/README.md), then the main parts of the handbook ([index](../../INDEX.md)). The [modern Python part](../../08-modern-python/README.md) is the advanced sequel.

The rest of this page is the concept overview and quick reference.

## 1. In plain words

A program is a recipe: a list of steps followed exactly, in order. The computer does not guess what you meant. Almost every program is built from a few ideas: store a value, choose, repeat, group steps under a name, keep many values together and cope with problems.

## 2. Values and names

A **variable** is a name tag attached to a value. Every value has a **type**, which decides what you can do with it.

```python
age = 20
price = 9.5
name = "Sara"
is_member = True
print(type(age).__name__, type(price).__name__, type(name).__name__, type(is_member).__name__)
# int float str bool
print(f"{name} is {age}")             # Sara is 20
print(7 / 2, 7 // 2, 7 % 2, 2 ** 5)   # 3.5 3 1 32
print("7" + "2", int("7") + int("2")) # 72 9
```

`=` gives a name to a value; `==` asks whether two values are equal. `input()` always gives back text, so convert it before doing arithmetic.

## 3. Choosing and repeating

Indentation (four spaces) shows which lines belong to an `if` or a loop.

```python
for score in [35, 72, 90]:
    if score >= 80:
        grade = "great"
    elif score >= 50:
        grade = "pass"
    else:
        grade = "retry"
    print(score, grade)
# 35 retry
# 72 pass
# 90 great

n, steps = 40, 0
while n > 1:
    n //= 2
    steps += 1
print(steps)  # 5
```

Use `for` to visit each item of something, and `while` to repeat until a condition changes.

## 4. Functions

A function is a named mini-recipe: it takes inputs (**parameters**), does work and gives back a result with `return`.

```python
def total(prices, discount=0.0):
    """Return the sum of prices after a fractional discount."""
    return sum(prices) * (1 - discount)

print(total([10, 20]))                # 30.0
print(total([10, 20], discount=0.5))  # 15.0
```

`print` shows a value to a person; `return` hands it back to the code. A function with no `return` gives `None`.

## 5. Collections

| Type | Written | Ordered | Can change | Use it for |
|------|---------|---------|-----------|------------|
| `str` | `"abc"` | Yes | No | Text |
| `list` | `[1, 2]` | Yes | Yes | A sequence that grows or changes |
| `tuple` | `(1, 2)` | Yes | No | A fixed record |
| `dict` | `{"a": 1}` | Keeps insertion order | Yes | Looking up a value by key |
| `set` | `{1, 2}` | No | Yes | Unique items and fast membership tests |

```python
words = "to be or not to be".split()
counts = {}
for word in words:
    counts[word] = counts.get(word, 0) + 1
print(counts)              # {'to': 2, 'be': 2, 'or': 1, 'not': 1}
print(sorted(set(words)))  # ['be', 'not', 'or', 'to']
print(words[0], words[-1], words[:3])  # to be ['to', 'be', 'or']
```

Positions start at 0, and a slice stops before its end position.

## 6. When things go wrong

An **exception** is Python saying it cannot carry on. Catch the ones you expect and can handle; let the others show.

```python
def parse_age(text):
    try:
        return int(text)
    except ValueError:
        return None

print(parse_age("41"), parse_age("forty"))  # 41 None
```

When a program crashes, Python prints a **traceback**. Read the last line first: it names the error. The lines above show how the program got there.

```python
assert total([1, 2, 3]) == 6
assert total([]) == 0
print("tests passed")  # tests passed
```

A small test like this catches a mistake the next time you change the code.

## 7. Objects and modules

A **class** is a template for objects that keep data together with the functions that use it. A **module** is a file of code you can `import`; many useful ones come with Python.

```python
import json

class Counter:
    def __init__(self):
        self.value = 0

    def click(self):
        self.value += 1

clicker = Counter()
clicker.click()
print(json.dumps({"clicks": clicker.value}))  # {"clicks": 1}
```

## 8. Common mistakes

| Mistake | Fix |
|---------|-----|
| `if x = 5` | Use `==` to compare |
| Adding a number to the text from `input()` | Convert with `int()` or `float()` |
| Forgetting that `range(5)` stops at 4 | The end is not included |
| A mutable default such as `def f(items=[])` | Default to `None` and create the list inside |
| `except:` that hides every error | Name the exception you expect |
| Naming your file `random.py` or `json.py` | It can hide the standard module |

## 9. Where it appears in real work

- Scripts that rename files, clean spreadsheets or call web services.
- Web back ends, data analysis and machine learning.
- Automated tests, including tests of software written in other languages.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is a variable in Python? | A name that refers to a value (object) in memory. |
| Name five basic types. | `int`, `float`, `str`, `bool`, `NoneType` (plus `list`, `dict`, `tuple`, `set`). |
| Difference between `/`, `//` and `%`? | `/` true division (float), `//` floor division, `%` remainder. |
| What does `input()` return? | A string, always. |
| What is the difference between `=` and `==`? | `=` assigns a value to a name; `==` compares two values for equality. |
| `for` or `while`? | `for` visits each item; `while` repeats as long as a condition holds. |
| `return` or `print`? | `return` gives a value back to the caller; `print` only displays it. |
| List, dict or set? | List for an ordered sequence, dict for lookup by key, set for unique items. |
| How do you handle an expected error? | Put the risky line in `try` and catch that specific exception with `except`. |
| How do you read a traceback? | Start at the last line for the error type and message, then follow the lines above to the cause. |

Back to the [part overview](../README.md).
