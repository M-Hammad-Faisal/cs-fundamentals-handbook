# Bytecode and JIT Compilation: Exercises

These problems go with the [Bytecode and JIT Compilation lesson](README.md). Try each one before opening its solution.

## Problems

### Build a Stack Virtual Machine

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import ast
import operator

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
# PUSH    2 [2]
# PUSH    3 [2, 3]
# ADD       [5]
# PUSH    4 [5, 4]
# MUL       [20]
# 20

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
# 10 5 60

try:
    execute([("JUMP", 0)], {}, limit=100)
except RuntimeError as err:
    print(err)
# step limit reached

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
# True 10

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
# 24
for line in log:
    print(line)
# fact(4,)
#   fact(3,)
#     fact(2,)
#       fact(1,)

EFFECT = {"PUSH": 1, "LOAD": 1, "ADD": -1, "SUB": -1, "MUL": -1}

def max_depth(code):
    depth = best = 0
    for op, _ in code:
        depth += EFFECT[op]
        best = max(best, depth)
    return best

# 2 4
```

</details>

1. Write by hand the bytecode for `10 - 2 * 3` and check it with `compile_source`.
2. Add a `DIV` instruction to `run`, and show `8 / 2`.
3. Write bytecode for a countdown loop that leaves `n = 0`, starting at 3.
4. Extend `compile_expr` to support unary minus by compiling it as `0 - x`.
5. What is `max_depth` for `(a + b) * (c + d)`?
6. Compile `x = 1` then `while x < 100: x = x * 3` and report the final `x`.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(compile_source("10 - 2 * 3"))
   # [('PUSH', 10), ('PUSH', 2), ('PUSH', 3), ('MUL', None), ('SUB', None)]
   ```
2. ```python no-run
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
3. ```python no-run
   down = [("PUSH", 3), ("STORE", "n"),
           ("PUSH", 0), ("LOAD", "n"), ("LT", None), ("JUMP_IF_FALSE", 11),
           ("LOAD", "n"), ("PUSH", 1), ("SUB", None), ("STORE", "n"), ("JUMP", 2)]
   print(execute(down, {})[0])
   # {'n': 0}
   ```
4. ```python no-run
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
5. ```python no-run
   print(max_depth(compile_source("(a + b) * (c + d)")))
   # 3
   ```
6. ```python no-run
   print(execute(compile_program("x = 1\nwhile x < 100:\n    x = x * 3\n"), {})[0]["x"])
   # 243
   ```

</details>

### CPython Bytecode and a Tiny JIT

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import dis

def add_tax(price, rate):
    return price + price * rate

code = add_tax.__code__
# ('price', 'rate') 2
names = [i.opname for i in dis.get_instructions(add_tax)]
# True True
# True bytes

RATE = 0.5

def with_global(price):
    return round(price * RATE, 2)

# ('price',) ['RATE', 'round']

unit = compile("result = n * n", "<demo>", "exec")     # compile once
for n in (3, 4):
    space = {"n": n}
    exec(unit, space)                                  # run many times
    print(space["result"])
# 9
# 16

def has_arithmetic(text):
    return any(i.opname.startswith("BINARY") for i in dis.get_instructions(compile(text, "<demo>", "eval")))

# False True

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
# [3, 4, 7, 12] 20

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

# def native(a0):
#     return ((a0 * a0) + 3)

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
# [3, 4, 7, 12, 19, 28]
# 15 True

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
# [0, 2, 4, 6] ('int', 'int') 0
# abcd 1

mixed = GuardedJIT([("ARG", 0), ("ARG", 1), ("ADD", None)], 2)
mixed(1, 2); mixed("a", "b"); mixed(1.0, 2.0)
# None 3
```

</details>

1. Print the local variable names of a function with two parameters and one other local.
2. Show with `has_arithmetic` whether `"2 ** 10"` is folded.
3. Add `SUB` to `translate` and print the source for `ARG 0, ARG 1, SUB`.
4. Set `threshold=1` in `TinyJIT`. How many instructions are dispatched for five calls of `poly`?
5. How many bailouts does a `GuardedJIT` specialised to integers record after two float calls?
6. Write `constant_fold(code)` that replaces `PUSH a, PUSH b, ADD` with a single `PUSH`.

<details>
<summary>Solutions</summary>

1. ```python no-run
   def area(w, h):
       result = w * h
       return result

   print(area.__code__.co_varnames)
   # ('w', 'h', 'result')
   ```
2. ```python no-run
   print(has_arithmetic("2 ** 10"))
   # False
   ```
3. ```python no-run
   SYMBOL["SUB"] = "-"
   print(translate([("ARG", 0), ("ARG", 1), ("SUB", None)], 2), end="")
   # def native(a0, a1):
   #     return (a0 - a1)
   ```
4. ```python no-run
   eager = TinyJIT(poly, 1, threshold=1)
   for x in range(5):
       eager(x)
   print(eager.counter["dispatched"])
   # 5
   ```
5. ```python no-run
   h = GuardedJIT([("ARG", 0), ("ARG", 1), ("ADD", None)], 2)
   for i in range(3):
       h(i, i)
   h(1.5, 2.0); h(0.5, 0.5)
   print(h.bailouts)
   # 2
   ```
6. ```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Build a Stack Virtual Machine](01-a-stack-virtual-machine.md) · [CPython Bytecode and a Tiny JIT](02-cpython-bytecode-and-a-tiny-jit.md)
