# Build a Stack Virtual Machine

**Prerequisites:** [The call stack and recursion](../call-stack-and-closures/01-call-stack-and-recursion.md).

## 1. In plain words

A CPU understands only its own machine code. A **virtual machine** (VM) is a pretend CPU written in software, with a small instruction set of its own. A compiler translates your source into those instructions, called **bytecode**, and the VM runs them in a loop.

A **stack machine** keeps its working values on a stack, like a cook with a single pile of bowls. To add two numbers: put one bowl on the pile, put another on top, then "add" takes the top two and puts back the result. Instructions need not say where their inputs are: they are always on top.

```text
source      (2 + 3) * 4
bytecode    PUSH 2    PUSH 3    ADD    PUSH 4    MUL
stack       [2]       [2, 3]    [5]    [5, 4]    [20]
```

## 2. A first VM

Each instruction is a pair `(operation, argument)`.

```python
def run(code, trace=False):
    stack = []
    for op, arg in code:
        if op == "PUSH":
            stack.append(arg)
        elif op == "ADD":
            b, a = stack.pop(), stack.pop()
            stack.append(a + b)
        elif op == "MUL":
            b, a = stack.pop(), stack.pop()
            stack.append(a * b)
        else:
            raise ValueError(f"unknown instruction {op}")
        if trace:
            print(f"{op:5} {'' if arg is None else arg:3} {stack}")
    return stack.pop()

code = [("PUSH", 2), ("PUSH", 3), ("ADD", None), ("PUSH", 4), ("MUL", None)]
print(run(code, trace=True))
# PUSH    2 [2]
# PUSH    3 [2, 3]
# ADD       [5]
# PUSH    4 [5, 4]
# MUL       [20]
# 20
```

The pop order matters: `b` comes off first because it was pushed last. This is harmless for `+` but essential for `-` and `/`.

## 3. A compiler for expressions

Writing bytecode by hand is tedious. Python's `ast` module parses source into a tree, and a **post-order** walk of the tree (children first, then the operator) emits stack code directly.

```python
import ast

OPS = {ast.Add: "ADD", ast.Sub: "SUB", ast.Mult: "MUL"}

def compile_expr(node, out):
    if isinstance(node, ast.Constant):
        out.append(("PUSH", node.value))
    elif isinstance(node, ast.Name):
        out.append(("LOAD", node.id))
    elif isinstance(node, ast.BinOp):
        compile_expr(node.left, out)
        compile_expr(node.right, out)
        out.append((OPS[type(node.op)], None))
    else:
        raise SyntaxError(f"unsupported: {type(node).__name__}")
    return out

def compile_source(text):
    return compile_expr(ast.parse(text, mode="eval").body, [])

for instruction in compile_source("(price - discount) * qty"):
    print(*[part for part in instruction if part is not None])
# LOAD price
# LOAD discount
# SUB
# LOAD qty
# MUL
```

Brackets and precedence have disappeared: the **order** of instructions carries them.

## 4. Variables, comparisons and jumps

Loops and `if` need **jumps**: an instruction that sets which instruction comes next. The VM keeps a **program counter** `pc` (the index of the next instruction).

```python
import operator

BINARY = {"ADD": operator.add, "SUB": operator.sub, "MUL": operator.mul, "LT": operator.lt}

def execute(code, env, limit=10_000):
    stack, pc, steps = [], 0, 0
    while pc < len(code):
        op, arg = code[pc]
        pc += 1
        steps += 1
        if steps > limit:
            raise RuntimeError("step limit reached")
        if op == "PUSH":
            stack.append(arg)
        elif op == "LOAD":
            stack.append(env[arg])
        elif op == "STORE":
            env[arg] = stack.pop()
        elif op in BINARY:
            b, a = stack.pop(), stack.pop()
            stack.append(BINARY[op](a, b))
        elif op == "JUMP":
            pc = arg
        elif op == "JUMP_IF_FALSE":
            if not stack.pop():
                pc = arg
        else:
            raise ValueError(f"unknown instruction {op}")
    return env, steps

# total = 0; i = 1; while i < 5: total += i; i += 1
loop = [("PUSH", 0), ("STORE", "total"), ("PUSH", 1), ("STORE", "i"),
        ("LOAD", "i"), ("PUSH", 5), ("LT", None), ("JUMP_IF_FALSE", 17),
        ("LOAD", "total"), ("LOAD", "i"), ("ADD", None), ("STORE", "total"),
        ("LOAD", "i"), ("PUSH", 1), ("ADD", None), ("STORE", "i"),
        ("JUMP", 4)]

env, steps = execute(loop, {})
print(env["total"], env["i"], steps)
# 10 5 60
```

The step count is 4 setup instructions, 4 passes of 13 and a final test of 4: `4 + 52 + 4 = 60`. A step limit is how a VM protects itself from a program that never ends:

```python
try:
    execute([("JUMP", 0)], {}, limit=100)
except RuntimeError as err:
    print(err)
# step limit reached
```

## 5. Compiling statements

Jump targets are not known until the body has been compiled, so emit a placeholder and **patch** it afterwards.

```python
OPS[ast.Lt] = "LT"

def compile_stmt(node, out):
    if isinstance(node, ast.Assign):
        compile_value(node.value, out)
        out.append(("STORE", node.targets[0].id))
    elif isinstance(node, ast.While):
        top = len(out)
        compile_value(node.test, out)
        patch = len(out)
        out.append(("JUMP_IF_FALSE", None))           # target filled in below
        for child in node.body:
            compile_stmt(child, out)
        out.append(("JUMP", top))
        out[patch] = ("JUMP_IF_FALSE", len(out))
    else:
        raise SyntaxError(f"unsupported: {type(node).__name__}")

def compile_value(node, out):
    if isinstance(node, ast.Compare):
        compile_expr(node.left, out)
        compile_expr(node.comparators[0], out)
        out.append((OPS[type(node.ops[0])], None))
    else:
        compile_expr(node, out)

def compile_program(text):
    out = []
    for stmt in ast.parse(text).body:
        compile_stmt(stmt, out)
    return out

program = """
total = 0
i = 1
while i < 5:
    total = total + i
    i = i + 1
"""
compiled = compile_program(program)
print(compiled == loop, execute(compiled, {})[0]["total"])
# True 10
```

The compiler produced exactly the hand-written listing.

## 6. Function calls and frames

A call needs a **frame**: its own stack, variables and program counter. The VM below runs a function by calling itself, so the host language's stack serves as the call stack.

```python
def call(functions, name, args, depth=1, log=None):
    params, code = functions[name]
    local, stack, pc = dict(zip(params, args)), [], 0
    if log is not None:
        log.append(f"{'  ' * (depth - 1)}{name}{tuple(args)}")
    while pc < len(code):
        op, arg = code[pc]
        pc += 1
        if op == "PUSH":
            stack.append(arg)
        elif op == "LOAD":
            stack.append(local[arg])
        elif op in BINARY:
            b, a = stack.pop(), stack.pop()
            stack.append(BINARY[op](a, b))
        elif op == "JUMP_IF_FALSE":
            if not stack.pop():
                pc = arg
        elif op == "CALL":
            target, count = arg
            values = [stack.pop() for _ in range(count)][::-1]
            stack.append(call(functions, target, values, depth + 1, log))
        elif op == "RETURN":
            return stack.pop()

# def fact(n): return n * fact(n - 1) if 1 < n else 1
functions = {"fact": (["n"], [
    ("PUSH", 1), ("LOAD", "n"), ("LT", None), ("JUMP_IF_FALSE", 11),
    ("LOAD", "n"), ("LOAD", "n"), ("PUSH", 1), ("SUB", None), ("CALL", ("fact", 1)),
    ("MUL", None), ("RETURN", None),
    ("PUSH", 1), ("RETURN", None)])}

log = []
print(call(functions, "fact", [4], log=log))
# 24
for line in log:
    print(line)
# fact(4,)
#   fact(3,)
#     fact(2,)
#       fact(1,)
```

## 7. Stack machines and register machines

| | Stack machine | Register machine |
|---|---------------|------------------|
| Where operands live | On a stack | In numbered registers |
| Instruction | `ADD` | `ADD r1, r2, r3` |
| Code size | Short instructions, more of them | Longer instructions, fewer of them |
| Compiler effort | Very easy to generate | Must choose registers |
| Examples | JVM, CPython, WebAssembly | Lua's VM, real CPUs |

Because a stack program has no branches inside an expression, you can work out the deepest the stack will get before running it:

```python
EFFECT = {"PUSH": 1, "LOAD": 1, "ADD": -1, "SUB": -1, "MUL": -1}

def max_depth(code):
    depth = best = 0
    for op, _ in code:
        depth += EFFECT[op]
        best = max(best, depth)
    return best

print(max_depth(compile_source("a + b + c + d")), max_depth(compile_source("a + (b + (c + d))")))
# 2 4
```

Both expressions have the same value, but the second needs a deeper stack.

## 8. What changes in real systems

- Real bytecode is packed bytes with numbered operands, not Python tuples.
- The dispatch loop is the heart of performance; implementations use techniques such as computed jumps and specialised instructions to shorten it.
- A **verifier** (as in the JVM) checks bytecode before running it, including stack depth and types.
- Real VMs manage their own frames and memory, with a [garbage collector](../garbage-collection/README.md).

## 9. Common mistakes

- Popping operands in the wrong order, which breaks subtraction.
- Jump targets that are off by one.
- Forgetting to patch a placeholder jump.
- No step or depth limit on untrusted programs.
- Assuming bytecode is portable between versions of the same VM; often it is not.

## 10. Two real-world examples

**Example 1: rules that users write.** A shop lets staff enter pricing rules such as "quantity times unit price minus discount". Running them with `eval` would let a rule execute any code. Compiling to a tiny VM with only arithmetic instructions means a rule can do nothing but arithmetic.

**Example 2: a game's scripting layer.** A game compiles level scripts to bytecode once and runs them each frame with a step budget, so a script with an endless loop cannot freeze the game.

## 11. Practice

1. Write by hand the bytecode for `10 - 2 * 3` and check it with `compile_source`.
2. Add a `DIV` instruction to `run`, and show `8 / 2`.
3. Write bytecode for a countdown loop that leaves `n = 0`, starting at 3.
4. Extend `compile_expr` to support unary minus by compiling it as `0 - x`.
5. What is `max_depth` for `(a + b) * (c + d)`?
6. Compile `x = 1` then `while x < 100: x = x * 3` and report the final `x`.

<details>
<summary>Solutions</summary>

1. ```python
   print(compile_source("10 - 2 * 3"))
   # [('PUSH', 10), ('PUSH', 2), ('PUSH', 3), ('MUL', None), ('SUB', None)]
   ```
2. ```python
   def run_div(code):
       stack = []
       for op, arg in code:
           if op == "PUSH":
               stack.append(arg)
           elif op == "DIV":
               b, a = stack.pop(), stack.pop()
               stack.append(a / b)
       return stack.pop()

   print(run_div([("PUSH", 8), ("PUSH", 2), ("DIV", None)]))
   # 4.0
   ```
3. ```python
   down = [("PUSH", 3), ("STORE", "n"),
           ("PUSH", 0), ("LOAD", "n"), ("LT", None), ("JUMP_IF_FALSE", 11),
           ("LOAD", "n"), ("PUSH", 1), ("SUB", None), ("STORE", "n"), ("JUMP", 2)]
   print(execute(down, {})[0])
   # {'n': 0}
   ```
4. ```python
   def compile_with_minus(node, out):
       if isinstance(node, ast.UnaryOp) and isinstance(node.op, ast.USub):
           out.append(("PUSH", 0))
           compile_with_minus(node.operand, out)
           out.append(("SUB", None))
       elif isinstance(node, ast.BinOp):
           compile_with_minus(node.left, out)
           compile_with_minus(node.right, out)
           out.append((OPS[type(node.op)], None))
       else:
           compile_expr(node, out)
       return out

   negated = compile_with_minus(ast.parse("-(2 + 3)", mode="eval").body, [])
   print(execute(negated + [("STORE", "r")], {})[0]["r"])
   # -5
   ```
5. ```python
   print(max_depth(compile_source("(a + b) * (c + d)")))
   # 3
   ```
6. ```python
   print(execute(compile_program("x = 1\nwhile x < 100:\n    x = x * 3\n"), {})[0]["x"])
   # 243
   ```

</details>

## 12. Check yourself

1. What is a virtual machine?
2. Why does a stack instruction such as `ADD` need no operands?
3. Which tree traversal produces stack code?
4. What is the program counter?
5. Why are jump targets patched afterwards?
6. What does a call need that a jump does not?
7. Name one difference between stack and register machines.

<details>
<summary>Answers</summary>

1. A software machine with its own instruction set.
2. It takes its inputs from the top of the stack.
3. Post-order: children before the operator.
4. The index of the next instruction to run.
5. The target is not known until the code being skipped has been emitted.
6. A new frame and somewhere to return to.
7. Stack code is easier to generate; register code uses fewer but longer instructions.

</details>

[Back to Languages and Compilers](../README.md)
