# CPython Bytecode and a Tiny JIT

**Prerequisites:** [Build a stack virtual machine](01-a-stack-virtual-machine.md) and [the Python data model and internals](../../08-modern-python/internals/01-python-data-model-and-internals.md).

## 1. In plain words

CPython does what the previous lesson did: it compiles your source to bytecode, then runs that bytecode in a loop. A **JIT** (just-in-time) compiler goes one step further. It notices which code runs often and translates that code into something faster **while the program is running**.

Think of a translator at a meeting. Interpreting means translating each sentence every time it is said. A JIT notices that one speech is repeated all day, writes out a translation once, and reads from that.

## 2. Looking at CPython bytecode

Every function has a **code object**. The standard `dis` module prints its instructions:

```text
import dis

def add_tax(price, rate):
    return price + price * rate

dis.dis(add_tax)      # one line per instruction: load, load, load, multiply, add, return
```

The exact instruction names and numbers **change between Python versions**, so run it yourself and do not depend on the listing. Some facts are stable enough to check in code:

```python
import dis

def add_tax(price, rate):
    return price + price * rate

code = add_tax.__code__
print(code.co_varnames, code.co_argcount)
# ('price', 'rate') 2
names = [i.opname for i in dis.get_instructions(add_tax)]
print(any(n.startswith("LOAD") for n in names), any(n.startswith("RETURN") for n in names))
# True True
print(len(code.co_code) > 0, type(code.co_code).__name__)
# True bytes
```

Local variables are reached by **position** in `co_varnames`, which is faster than looking a name up in a dictionary. Module-level names are listed separately:

```python
RATE = 0.5

def with_global(price):
    return round(price * RATE, 2)

print(with_global.__code__.co_varnames, sorted(with_global.__code__.co_names))
# ('price',) ['RATE', 'round']
```

### 2.1 Compile and run are separate steps

```python
unit = compile("result = n * n", "<demo>", "exec")     # compile once
for n in (3, 4):
    space = {"n": n}
    exec(unit, space)                                  # run many times
    print(space["result"])
# 9
# 16
```

CPython stores compiled modules in `__pycache__` as `.pyc` files, so importing them again skips compilation. It does not make the code itself run faster.

### 2.2 The compiler already simplifies a little

An expression made only of constants can be computed at compile time (**constant folding**):

```python
def has_arithmetic(text):
    return any(i.opname.startswith("BINARY") for i in dis.get_instructions(compile(text, "<demo>", "eval")))

print(has_arithmetic("60 * 60 * 24"), has_arithmetic("x * 60"))
# False True
```

## 3. Why an interpreter is slow

For each instruction the interpreter fetches it, decides which operation it is, finds the operand objects, checks their **types** and only then does the work. In `a + b`, `+` may mean integer addition, string joining or a user's `__add__`, so it must be decided every time.

A JIT removes those costs for hot code: the decoding is done once, and if the types have been stable it can produce code specialised to them.

| Approach | Translation happens | Start-up | Speed of hot code | Example |
|----------|---------------------|----------|-------------------|---------|
| Tree-walking interpreter | Never | Fast | Slowest | Teaching interpreters |
| Bytecode interpreter | Source to bytecode, once | Fast | Moderate | CPython |
| Ahead-of-time compiler | Before running | None at run time | Fast | C, Rust |
| JIT | While running, for hot code | Warm-up | Fast after warm-up | JVM, V8, PyPy |

Recent CPython versions specialise instructions according to the types seen, and have added experimental JIT support. Check your version's notes before assuming anything.

## 4. A tiny JIT

We compile our own stack bytecode into a **Python function**, and let CPython run that. This is not machine code, but the structure is the same: interpret, count, translate, reuse.

### 4.1 The interpreter

```python
def interpret(code, args, counter):
    stack = []
    for op, arg in code:
        counter["dispatched"] += 1
        if op == "PUSH":
            stack.append(arg)
        elif op == "ARG":
            stack.append(args[arg])
        elif op == "ADD":
            b, a = stack.pop(), stack.pop()
            stack.append(a + b)
        elif op == "MUL":
            b, a = stack.pop(), stack.pop()
            stack.append(a * b)
    return stack.pop()

# x * x + 3
poly = [("ARG", 0), ("ARG", 0), ("MUL", None), ("PUSH", 3), ("ADD", None)]
counter = {"dispatched": 0}
print([interpret(poly, [x], counter) for x in range(4)], counter["dispatched"])
# [3, 4, 7, 12] 20
```

Four calls of five instructions: 20 dispatches.

### 4.2 The translator

Run the program **symbolically**: the stack holds pieces of source text instead of values.

```python
SYMBOL = {"ADD": "+", "MUL": "*"}

def translate(code, arity):
    stack = []
    for op, arg in code:
        if op == "PUSH":
            stack.append(repr(arg))
        elif op == "ARG":
            stack.append(f"a{arg}")
        else:
            b, a = stack.pop(), stack.pop()
            stack.append(f"({a} {SYMBOL[op]} {b})")
    params = ", ".join(f"a{i}" for i in range(arity))
    return f"def native({params}):\n    return {stack.pop()}\n"

print(translate(poly, 1), end="")
# def native(a0):
#     return ((a0 * a0) + 3)
```

The stack has vanished: all the pushing and popping was bookkeeping that could be done once.

### 4.3 Compile when hot

```python
class TinyJIT:
    def __init__(self, code, arity, threshold=3):
        self.code, self.arity, self.threshold = code, arity, threshold
        self.calls, self.native, self.counter = 0, None, {"dispatched": 0}

    def __call__(self, *args):
        if self.native is not None:
            return self.native(*args)
        self.calls += 1
        if self.calls >= self.threshold:                 # hot: compile for next time
            space = {}
            exec(translate(self.code, self.arity), space)
            self.native = space["native"]
        return interpret(self.code, args, self.counter)

f = TinyJIT(poly, 1)
print([f(x) for x in range(6)])
# [3, 4, 7, 12, 19, 28]
print(f.counter["dispatched"], f.native is not None)
# 15 True
```

Only the first three calls were interpreted (15 dispatches); the rest ran the compiled function. `exec` is safe here only because the source is generated by our own translator from a fixed set of operations.

## 5. Guards and deoptimisation

The strongest speed-ups come from **assuming** things, such as "both arguments are integers". The compiled code must check the assumption (a **guard**) and, if it fails, go back to the interpreter (**deoptimisation**).

```python
class GuardedJIT(TinyJIT):
    def __init__(self, code, arity, threshold=3):
        super().__init__(code, arity, threshold)
        self.seen, self.bailouts = set(), 0

    def __call__(self, *args):
        kinds = tuple(type(a).__name__ for a in args)
        if self.native is not None:
            if kinds == self.expected:                   # the guard
                return self.native(*args)
            self.bailouts += 1                           # assumption broken: fall back
            return interpret(self.code, args, self.counter)
        self.seen.add(kinds)
        result = super().__call__(*args)
        if self.native is not None:
            if len(self.seen) == 1:
                self.expected = kinds                    # specialise for the only types seen
            else:
                self.native = None                       # too many shapes: stay interpreted
        return result

g = GuardedJIT([("ARG", 0), ("ARG", 1), ("ADD", None)], 2)
print([g(i, i) for i in range(4)], g.expected, g.bailouts)
# [0, 2, 4, 6] ('int', 'int') 0
print(g("ab", "cd"), g.bailouts)
# abcd 1
```

The string call still gave the right answer. A JIT may only make a program faster; it must never change what it means. Code that keeps changing types (often called **megamorphic**) gets little benefit:

```python
mixed = GuardedJIT([("ARG", 0), ("ARG", 1), ("ADD", None)], 2)
mixed(1, 2); mixed("a", "b"); mixed(1.0, 2.0)
print(mixed.native, len(mixed.seen))
# None 3
```

## 6. What a real JIT adds

- It emits **machine code** into memory and jumps to it.
- It compiles hot **loops** as well as hot functions, and can switch to the compiled version in the middle of a loop.
- It inlines small functions, removes repeated type checks and allocates registers.
- It may have several tiers: a quick compiler first, then a slower optimising one for the hottest code.
- It costs memory, warm-up time and harder debugging.

## 7. Common mistakes

- Relying on specific bytecode names in a program. They change between versions.
- Thinking `.pyc` files make code run faster; they only shorten start-up.
- Benchmarking a JIT without warm-up, or measuring only the warm-up.
- Assuming a JIT helps everything: short scripts and code with very varied types may gain little.
- Using `eval` or `exec` on text from users.

## 8. Two real-world examples

**Example 1: the benchmark that lied.** A team compared two implementations by timing a single short run of each. One used a JIT and looked slower. Timed again over a long run, after warm-up, the order reversed.

**Example 2: the hot loop with mixed types.** A numeric loop ran well below expectations because one input source sometimes supplied integers and sometimes strings of digits. Converting the data once at the boundary kept the types stable inside the loop.

## 9. Practice

1. Print the local variable names of a function with two parameters and one other local.
2. Show with `has_arithmetic` whether `"2 ** 10"` is folded.
3. Add `SUB` to `translate` and print the source for `ARG 0, ARG 1, SUB`.
4. Set `threshold=1` in `TinyJIT`. How many instructions are dispatched for five calls of `poly`?
5. How many bailouts does a `GuardedJIT` specialised to integers record after two float calls?
6. Write `constant_fold(code)` that replaces `PUSH a, PUSH b, ADD` with a single `PUSH`.

<details>
<summary>Solutions</summary>

1. ```python
   def area(w, h):
       result = w * h
       return result

   print(area.__code__.co_varnames)
   # ('w', 'h', 'result')
   ```
2. ```python
   print(has_arithmetic("2 ** 10"))
   # False
   ```
3. ```python
   SYMBOL["SUB"] = "-"
   print(translate([("ARG", 0), ("ARG", 1), ("SUB", None)], 2), end="")
   # def native(a0, a1):
   #     return (a0 - a1)
   ```
4. ```python
   eager = TinyJIT(poly, 1, threshold=1)
   for x in range(5):
       eager(x)
   print(eager.counter["dispatched"])
   # 5
   ```
5. ```python
   h = GuardedJIT([("ARG", 0), ("ARG", 1), ("ADD", None)], 2)
   for i in range(3):
       h(i, i)
   h(1.5, 2.0); h(0.5, 0.5)
   print(h.bailouts)
   # 2
   ```
6. ```python
   def constant_fold(code):
       out = []
       for op, arg in code:
           if op == "ADD" and len(out) >= 2 and out[-1][0] == out[-2][0] == "PUSH":
               b, a = out.pop()[1], out.pop()[1]
               out.append(("PUSH", a + b))
           else:
               out.append((op, arg))
       return out

   print(constant_fold([("PUSH", 1), ("PUSH", 2), ("ADD", None), ("PUSH", 3), ("ADD", None)]))
   # [('PUSH', 6)]
   ```

</details>

## 10. Check yourself

1. What is a code object?
2. Why should you not depend on particular bytecode instructions?
3. What is constant folding?
4. Why is interpreting `a + b` more work than it looks?
5. How does a JIT decide what to compile?
6. What are a guard and deoptimisation?
7. What is the cost of using a JIT?

<details>
<summary>Answers</summary>

1. The compiled form of a function or module: bytecode plus names and constants.
2. They are an implementation detail that changes between versions.
3. Computing constant expressions at compile time.
4. The instruction must be decoded and the operand types checked every time.
5. It counts how often code runs and compiles what is hot.
6. A check that an assumption still holds, and falling back to the general path when it does not.
7. Warm-up time, extra memory and more complex debugging.

</details>

[Back to Languages and Compilers](../README.md)
