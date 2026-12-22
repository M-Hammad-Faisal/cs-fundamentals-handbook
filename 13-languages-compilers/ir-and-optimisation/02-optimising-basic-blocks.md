# Optimising Basic Blocks

**Prerequisites:** [Intermediate code and control-flow graphs](01-three-address-code-and-control-flow.md), [graph theory basics](../../00-foundations/math-for-cs/graph-theory-basics.md).

## 1. In plain words

An **optimisation** replaces code with other code that does the same thing faster or smaller. The golden rule: it must never change what can be observed (what is printed, which traps happen). Think of editing a recipe: you may remove a step nobody uses, but not one that could set off the smoke alarm.

## 2. The front end, IR and blocks

The pieces from the previous lesson, repeated so this page runs on its own: parser, reference interpreter, lowering, IR interpreter, random program generator and basic blocks.

```python
import pprint
import re
import random
from collections import Counter
from dataclasses import dataclass
from typing import NamedTuple

@dataclass(frozen=True)
class Num:
    value: int

@dataclass(frozen=True)
class Var:
    name: str

@dataclass(frozen=True)
class BinOp:
    op: str
    left: object
    right: object

@dataclass(frozen=True)
class Assign:
    name: str
    value: object

@dataclass(frozen=True)
class Print:
    value: object

@dataclass(frozen=True)
class While:
    cond: object
    body: tuple

@dataclass(frozen=True)
class If:
    cond: object
    then: tuple
    orelse: tuple

@dataclass(frozen=True)
class Program:
    body: tuple

TOKEN = re.compile(r"\s*(?:(?P<num>\d+)|(?P<name>[A-Za-z_]\w*)|(?P<op>==|!=|<=|>=|[-+*/%<>(){};=])|(?P<comment>#[^\n]*))")

def lex(src):
    tokens, pos, src = [], 0, src.rstrip()
    while pos < len(src):
        m = TOKEN.match(src, pos)
        if not m:
            raise SyntaxError(f"bad character {src[pos:].lstrip()[:1]!r}")
        pos = m.end()
        if m.lastgroup != "comment":
            tokens.append((m.lastgroup, m.group(m.lastgroup)))
    return tokens

LEVELS = (("==", "!=", "<", ">", "<=", ">="), ("+", "-"), ("*", "/", "%"))

class Parser:
    def __init__(self, tokens):
        self.toks, self.i = tokens, 0

    def peek(self):
        return self.toks[self.i][1] if self.i < len(self.toks) else None

    def take(self, expected=None):
        if self.i >= len(self.toks):
            raise SyntaxError("unexpected end of input")
        kind, text = self.toks[self.i]
        if expected is not None and text != expected:
            raise SyntaxError(f"expected {expected!r}, found {text!r}")
        self.i += 1
        return kind, text

    def program(self):
        body = []
        while self.peek() is not None:
            body.append(self.statement())
        return Program(tuple(body))

    def block(self):
        self.take("{")
        body = []
        while self.peek() != "}":
            body.append(self.statement())
        self.take("}")
        return tuple(body)

    def statement(self):
        word = self.peek()
        if word == "print":
            self.take()
            value = self.expr()
            self.take(";")
            return Print(value)
        if word == "while":
            self.take()
            cond = self.expr()
            return While(cond, self.block())
        if word == "if":
            self.take()
            cond = self.expr()
            then, orelse = self.block(), ()
            if self.peek() == "else":
                self.take()
                orelse = self.block()
            return If(cond, then, orelse)
        kind, name = self.take()
        if kind != "name":
            raise SyntaxError(f"unexpected {name!r}")
        self.take("=")
        value = self.expr()
        self.take(";")
        return Assign(name, value)

    def expr(self, level=0):
        if level == len(LEVELS):
            return self.unary()
        left = self.expr(level + 1)
        while self.peek() in LEVELS[level]:
            op = self.take()[1]
            left = BinOp(op, left, self.expr(level + 1))
        return left

    def unary(self):
        if self.peek() == "-":
            self.take()
            return BinOp("-", Num(0), self.unary())
        kind, text = self.take()
        if kind == "num":
            return Num(int(text))
        if kind == "name":
            return Var(text)
        if text == "(":
            inner = self.expr()
            self.take(")")
            return inner
        raise SyntaxError(f"unexpected {text!r}")

def parse(src):
    return Parser(lex(src)).program()

class Run(NamedTuple):
    out: list
    error: object = None          # None, or "ZeroDivisionError"
    steps: int = 0

OPS = {
    "+": lambda a, b: a + b, "-": lambda a, b: a - b, "*": lambda a, b: a * b,
    "/": lambda a, b: a // b, "%": lambda a, b: a % b,
    "==": lambda a, b: int(a == b), "!=": lambda a, b: int(a != b),
    "<": lambda a, b: int(a < b), ">": lambda a, b: int(a > b),
    "<=": lambda a, b: int(a <= b), ">=": lambda a, b: int(a >= b),
}
BINOPS = set(OPS)

def eval_expr(e, env):
    match e:
        case Num(value):
            return value
        case Var(name):
            if name not in env:
                raise NameError(f"{name} used before assignment")
            return env[name]
        case BinOp(op, left, right):
            return OPS[op](eval_expr(left, env), eval_expr(right, env))

def run_ast(prog):
    env, out = {}, []
    def block(stmts):
        for s in stmts:
            match s:
                case Assign(name, value):
                    env[name] = eval_expr(value, env)
                case Print(value):
                    out.append(eval_expr(value, env))
                case While(cond, body):
                    while eval_expr(cond, env) != 0:
                        block(body)
                case If(cond, then, orelse):
                    block(then if eval_expr(cond, env) != 0 else orelse)
    try:
        block(prog.body)
    except ZeroDivisionError:
        return Run(out, "ZeroDivisionError")
    return Run(out)

PROGRAMS = {
    "sum of squares": """
        # 1*1 + 2*2 + ... + 5*5
        i = 1;
        total = 0;
        while i <= 5 {
            total = total + i * i;
            i = i + 1;
        }
        print total;
    """,
    "collatz": """
        n = 27; steps = 0;
        while n != 1 {
            if n % 2 == 0 { n = n / 2; } else { n = 3 * n + 1; }
            steps = steps + 1;
        }
        print steps;
    """,
    "gcd": """
        a = 1071; b = 462;
        while b != 0 { t = a % b; a = b; b = t; }
        print a;
    """,
    "nested if": """
        score = 0;
        while score <= 100 {
            if score >= 90 { print 4; } else { if score >= 50 { print 2; } else { print 0; } }
            score = score + 25;
        }
    """,
    "waste in a loop": """
        n = 10; i = 0; acc = 0;
        while i < n {
            k = 2 * 3;
            m = n * 4;
            acc = acc + i * 2 + i * 2 + k + m * 0;
            i = i + 1;
        }
        print acc;
    """,
}
PARSED = {name: parse(src) for name, src in PROGRAMS.items()}

class Ins(NamedTuple):
    op: str              # "mov", an operator, "print", "label", "jmp" or "jz"
    dst: object = None   # destination name, or the label for label/jmp/jz
    a: object = None     # first operand: an int or a name
    b: object = None     # second operand

def is_temp(x):
    return isinstance(x, str) and re.fullmatch(r"t\d+", x) is not None

def fmt(ins):
    match ins.op:
        case "label": return f"{ins.dst}:"
        case "jmp":   return f"    jmp {ins.dst}"
        case "jz":    return f"    jz {ins.a}, {ins.dst}"
        case "print": return f"    print {ins.a}"
        case "mov":   return f"    {ins.dst} = {ins.a}"
        case _:       return f"    {ins.dst} = {ins.a} {ins.op} {ins.b}"

def show(code):
    print("\n".join(fmt(ins) for ins in code))

def size(code):
    return sum(1 for ins in code if ins.op != "label")      # labels are names, not instructions

class Lowerer:
    def __init__(self):
        self.code, self.ntemp, self.nlabel = [], 0, 0

    def temp(self):
        self.ntemp += 1
        return f"t{self.ntemp}"

    def label(self):
        self.nlabel += 1
        return f"L{self.nlabel}"

    def emit(self, *fields):
        self.code.append(Ins(*fields))

    def name(self, n):
        if is_temp(n):
            raise ValueError(f"{n} looks like a compiler temporary; pick another name")
        return n

    def expr(self, e):
        """Emit code for e and return the operand (an int, a variable or a temporary) holding its value."""
        match e:
            case Num(value):
                return value
            case Var(name):
                return self.name(name)
            case BinOp(op, left, right):
                a = self.expr(left)
                b = self.expr(right)
                t = self.temp()
                self.emit(op, t, a, b)
                return t

    def stmt(self, s):
        match s:
            case Assign(name, value):
                self.emit("mov", self.name(name), self.expr(value))
            case Print(value):
                self.emit("print", None, self.expr(value))
            case While(cond, body):
                top, end = self.label(), self.label()
                self.emit("label", top)
                self.emit("jz", end, self.expr(cond))
                for inner in body:
                    self.stmt(inner)
                self.emit("jmp", top)
                self.emit("label", end)
            case If(cond, then, orelse):
                other, end = self.label(), self.label()
                self.emit("jz", other if orelse else end, self.expr(cond))
                for inner in then:
                    self.stmt(inner)
                if orelse:
                    self.emit("jmp", end)
                    self.emit("label", other)
                    for inner in orelse:
                        self.stmt(inner)
                self.emit("label", end)

def lower(prog):
    low = Lowerer()
    for s in prog.body:
        low.stmt(s)
    return low.code

def run_tac(code, max_steps=1_000_000):
    labels = {ins.dst: pc for pc, ins in enumerate(code) if ins.op == "label"}
    env, out, pc, steps, error = {}, [], 0, 0, None

    def val(x):
        if isinstance(x, int):
            return x
        if x not in env:
            raise NameError(f"{x} used before assignment")
        return env[x]

    try:
        while pc < len(code):
            ins = code[pc]
            pc += 1
            if ins.op == "label":
                continue
            steps += 1
            if steps > max_steps:
                raise RuntimeError("step limit exceeded")
            if ins.op == "jmp":
                pc = labels[ins.dst]
            elif ins.op == "jz":
                if val(ins.a) == 0:
                    pc = labels[ins.dst]
            elif ins.op == "print":
                out.append(val(ins.a))
            elif ins.op == "mov":
                env[ins.dst] = val(ins.a)
            else:
                env[ins.dst] = OPS[ins.op](val(ins.a), val(ins.b))
    except ZeroDivisionError:
        error = "ZeroDivisionError"
    return Run(out, error, steps)

def observable(run):
    return (run.out, run.error)       # what a user can see; the step count is not part of the meaning

def unparse(node, indent=0):
    pad = "    " * indent
    match node:
        case Num(value): return str(value)
        case Var(name): return name
        case BinOp(op, left, right): return f"({unparse(left)} {op} {unparse(right)})"
        case Assign(name, value): return f"{pad}{name} = {unparse(value)};"
        case Print(value): return f"{pad}print {unparse(value)};"
        case While(cond, body):
            inner = "\n".join(unparse(s, indent + 1) for s in body)
            return f"{pad}while {unparse(cond)} {{\n{inner}\n{pad}}}"
        case If(cond, then, orelse):
            text = f"{pad}if {unparse(cond)} {{\n" + "\n".join(unparse(s, indent + 1) for s in then) + f"\n{pad}}}"
            if orelse:
                text += " else {\n" + "\n".join(unparse(s, indent + 1) for s in orelse) + f"\n{pad}}}"
            return text
        case Program(body): return "\n".join(unparse(s) for s in body)

OP_LIST = ["+", "-", "*", "/", "%", "==", "!=", "<", ">", "<=", ">="]

def random_expr(rng, depth):
    if depth == 0 or rng.random() < 0.3:
        return Num(rng.randint(0, 4)) if rng.random() < 0.5 else Var(rng.choice("xyz"))
    op = rng.choices(OP_LIST, weights=[4, 3, 4, 1, 1, 1, 1, 1, 1, 1, 1])[0]
    return BinOp(op, random_expr(rng, depth - 1), random_expr(rng, depth - 1))

def random_stmts(rng, count, depth, in_loop=False):
    stmts = []
    for _ in range(count):
        kind = rng.choice(["assign", "assign", "print", "if", "while"] if depth else ["assign", "print"])
        if kind == "while" and in_loop:
            kind = "assign"
        if kind == "assign":
            stmts.append(Assign(rng.choice("xyz"), random_expr(rng, 3)))
        elif kind == "print":
            stmts.append(Print(random_expr(rng, 3)))
        elif kind == "if":
            then = random_stmts(rng, 2, depth - 1, in_loop)
            orelse = random_stmts(rng, rng.randint(0, 2), depth - 1, in_loop)
            stmts.append(If(random_expr(rng, 2), then, orelse))
        else:                                              # a loop that runs 1 to 3 times
            body = random_stmts(rng, 2, depth - 1, True) + (Assign("i", BinOp("+", Var("i"), Num(1))),)
            stmts.append(Assign("i", Num(0)))
            stmts.append(While(BinOp("<", Var("i"), Num(rng.randint(1, 3))), body))
    return tuple(stmts)

def random_program(rng):
    start = tuple(Assign(n, Num(rng.randint(0, 4))) for n in "xyz")
    end = tuple(Print(Var(n)) for n in "xyz")
    return Program(start + random_stmts(rng, rng.randint(4, 7), 2) + end)

rng = random.Random(2024)
tests = [random_program(rng) for _ in range(300)]

@dataclass
class Block:
    name: str
    code: list
    succ: list

def build_blocks(code):
    leaders = {0}
    for i, ins in enumerate(code):
        if ins.op == "label" and not (i > 0 and code[i - 1].op == "label"):
            leaders.add(i)
        if ins.op in ("jmp", "jz") and i + 1 < len(code):
            leaders.add(i + 1)
    starts = sorted(leaders)
    blocks = [Block(f"B{n}", code[s:e], []) for n, (s, e) in enumerate(zip(starts, starts[1:] + [len(code)]))]
    where = {ins.dst: b.name for b in blocks for ins in b.code if ins.op == "label"}
    for n, b in enumerate(blocks):
        last = b.code[-1]
        following = [blocks[n + 1].name] if n + 1 < len(blocks) else []
        if last.op == "jmp":
            b.succ = [where[last.dst]]
        elif last.op == "jz":
            b.succ = [where[last.dst]] + following
        else:
            b.succ = following
    return blocks

def flatten(blocks):
    return [ins for b in blocks for ins in b.code]
```

## 3. The forward pass: fold, propagate, simplify, reuse

Our test case gives every optimisation something to do:

```
n = 10; i = 0; acc = 0;
while i < n {
    k = 2 * 3;                                  # a constant expression
    m = n * 4;                                  # computed, then never used
    acc = acc + i * 2 + i * 2 + k + m * 0;      # repeated work, multiplication by 0
    i = i + 1;
}
print acc;
```

Walk a block from top to bottom, remembering what is known:

- **Constant folding**: `t1 = 2 * 3` becomes `t1 = 6`.
- **Constant and copy propagation**: after `k = 6`, later uses of `k` become `6`.
- **Algebraic simplification**: `x + 0 = x`, `x * 1 = x`, `x * 0 = 0`, `x - x = 0`, `x / 1 = x`, `x % 1 = 0`.
- **Strength reduction**: `x * 2` becomes `x + x`.
- **Common-subexpression elimination** (CSE, by **value numbering**): if `i + i` is already in `t4` and `i` has not changed, reuse it.

The bookkeeping is two dictionaries: copies and **available expressions**. Whenever a variable is **reassigned**, every fact mentioning it is forgotten (`kill`).

```python
COMMUTATIVE = {"+", "*", "==", "!="}

def simplify(op, a, b):
    """Return an operand (int or name) if `a op b` needs no instruction at all, else None."""
    if isinstance(a, int) and isinstance(b, int):
        if op in ("/", "%") and b == 0:
            return None                          # never fold a trap away: leave it for run time
        return OPS[op](a, b)
    if op == "+":
        if a == 0: return b
        if b == 0: return a
    if op == "-":
        if b == 0: return a
        if a == b: return 0
    if op == "*":
        if a == 1: return b
        if b == 1: return a
        if a == 0 or b == 0: return 0
    if op == "/" and b == 1: return a
    if op == "%" and b == 1: return 0
    if a == b and op in ("==", "<=", ">="): return 1
    if a == b and op in ("!=", "<", ">"): return 0
    return None

def forward(code):
    """Folding, propagation, algebra, strength reduction and CSE inside ONE basic block."""
    copies, avail, out = {}, {}, []

    def sub(x):                                   # replace a name by what it is known to equal
        return copies.get(x, x) if isinstance(x, str) else x

    def kill(name):                               # `name` is about to change: forget every fact about it
        copies.pop(name, None)
        for key in [k for k, v in copies.items() if v == name]:
            del copies[key]
        for key in [k for k, v in avail.items() if v == name or name in k[1:]]:
            del avail[key]

    def move(dst, src):
        if src == dst:
            return
        kill(dst)
        if not (is_temp(src) and not is_temp(dst)):   # do not make a variable depend on a temporary
            copies[dst] = src
        out.append(Ins("mov", dst, src))

    for ins in code:
        if ins.op == "mov":
            move(ins.dst, sub(ins.a))
        elif ins.op in BINOPS:
            op, a, b = ins.op, sub(ins.a), sub(ins.b)
            result = simplify(op, a, b)
            if result is not None:
                move(ins.dst, result)
                continue
            if op == "*" and 2 in (a, b):             # strength reduction: x * 2 -> x + x
                a = b = (b if a == 2 else a)
                op = "+"
            key = (op,) + (tuple(sorted((a, b), key=str)) if op in COMMUTATIVE else (a, b))
            if key in avail:                          # value numbering: already computed
                move(ins.dst, avail[key])
                continue
            kill(ins.dst)
            out.append(Ins(op, ins.dst, a, b))
            if ins.dst not in (a, b):
                avail[key] = ins.dst
        elif ins.op in ("print", "jz"):
            out.append(ins._replace(a=sub(ins.a)))
        else:
            out.append(ins)
    return out
```

```python
blocks = build_blocks(lower(PARSED["waste in a loop"]))
body = blocks[2]
print(body.name, "before:", size(body.code), "instructions")
# B2 before: 15 instructions
show(body.code)
#     t2 = 2 * 3
#     k = t2
#     t3 = n * 4
#     m = t3
#     t4 = i * 2
#     t5 = acc + t4
#     t6 = i * 2
#     t7 = t5 + t6
#     t8 = t7 + k
#     t9 = m * 0
#     t10 = t8 + t9
#     acc = t10
#     t11 = i + 1
#     i = t11
#     jmp L1
after_forward = forward(body.code)
print("after the forward pass:", size(after_forward), "instructions")
# after the forward pass: 15 instructions
show(after_forward)
#     t2 = 6
#     k = 6
#     t3 = n * 4
#     m = t3
#     t4 = i + i
#     t5 = acc + t4
#     t6 = t4
#     t7 = t5 + t4
#     t8 = t7 + 6
#     t9 = 0
#     t10 = t8
#     acc = t8
#     t11 = i + 1
#     i = t11
#     jmp L1
```

`2 * 3` and `k` folded to `6`, `i * 2` became `i + i`, the second one was recognised as the first (`t6 = t4`), and `m * 0` collapsed to `0`. The pass left debris (copies nobody reads). It used no knowledge that `n` is 10, because `n` is set in another block; facts are kept inside one block, which is always safe.

## 4. Dead-code elimination with liveness

An instruction is **dead** if what it writes is never read and it does nothing else observable. A variable is **live** at a point if some path from there reads it before writing it. Liveness flows **backwards**: a block's live-out set is the union of what its successors need.

```python
def tac_uses(ins):
    return [x for x in (ins.a, ins.b) if isinstance(x, str)]

def tac_def(ins):
    return ins.dst if ins.op == "mov" or ins.op in BINOPS else None

def liveness(blocks):
    live_in = {b.name: set() for b in blocks}
    live_out = {b.name: set() for b in blocks}
    changed = True
    while changed:                                    # repeat until nothing changes (a fixed point)
        changed = False
        for b in reversed(blocks):
            out = set().union(*(live_in[s] for s in b.succ))
            live = set(out)
            for ins in reversed(b.code):
                if tac_def(ins) is not None:
                    live.discard(tac_def(ins))
                live.update(tac_uses(ins))
            if out != live_out[b.name] or live != live_in[b.name]:
                live_out[b.name], live_in[b.name] = out, live
                changed = True
    return live_in, live_out

def removable(ins):
    """May we delete this instruction if its result is unused?"""
    if ins.op == "mov":
        return True
    if ins.op in ("/", "%"):
        return isinstance(ins.b, int) and ins.b != 0     # a division by a maybe-zero value can trap: keep it
    return ins.op in BINOPS

def eliminate_dead(blocks):
    _, live_out = liveness(blocks)
    for b in blocks:
        live, kept = set(live_out[b.name]), []
        for ins in reversed(b.code):
            d = tac_def(ins)
            if d is not None and d not in live and removable(ins):
                continue                                  # nobody reads it: drop it
            if d is not None:
                live.discard(d)
            live.update(tac_uses(ins))
            kept.append(ins)
        b.code = kept[::-1]
```

```python
body.code = after_forward
eliminate_dead(blocks)
print("after dead-code elimination:", size(body.code), "instructions")
# after dead-code elimination: 8 instructions
show(body.code)
#     t4 = i + i
#     t5 = acc + t4
#     t7 = t5 + t4
#     t8 = t7 + 6
#     acc = t8
#     t11 = i + 1
#     i = t11
#     jmp L1
```

Even `m = n * 4` vanished, because `m * 0` was simplified away. Note `removable`: a division whose divisor might be zero is **kept** even if its result is unused, because deleting it would delete the crash.

## 5. Merging temporaries, and the whole optimiser

A **peephole** rule turns `t9 = t8 + 6` followed by `acc = t9` (with `t9` used nowhere else) into `acc = t8 + 6`.

```python
def coalesce(block, live_out):
    code, out, i = block.code, [], 0
    uses = Counter(u for ins in code for u in tac_uses(ins))
    while i < len(code):
        ins = code[i]
        nxt = code[i + 1] if i + 1 < len(code) else None
        if (ins.op in BINOPS and is_temp(ins.dst) and nxt is not None and nxt.op == "mov"
                and nxt.a == ins.dst and uses[ins.dst] == 1 and ins.dst not in live_out):
            out.append(Ins(ins.op, nxt.dst, ins.a, ins.b))
            i += 2
        else:
            out.append(ins)
            i += 1
    block.code = out

def optimise(code):
    blocks = build_blocks(code)
    for b in blocks:
        b.code = forward(b.code)
    while True:                                           # removing code can make more code dead
        before = sum(len(b.code) for b in blocks)
        eliminate_dead(blocks)
        if sum(len(b.code) for b in blocks) == before:
            break
    _, live_out = liveness(blocks)
    for b in blocks:
        coalesce(b, live_out[b.name])
    return flatten(blocks)
```

```python
original = lower(PARSED["waste in a loop"])
better = optimise(original)
show(better)
#     n = 10
#     i = 0
#     acc = 0
# L1:
#     t1 = i < n
#     jz t1, L2
#     t4 = i + i
#     t5 = acc + t4
#     t7 = t5 + t4
#     acc = t7 + 6
#     i = i + 1
#     jmp L1
# L2:
#     print acc
print(size(original), "->", size(better), "instructions")
# 21 -> 12 instructions
```

The loop body went from 15 instructions to 6, and a trap in the source stays a trap:

```python
trap = lower(parse("x = 1 / 0; print 5;"))
show(optimise(trap))
#     t1 = 1 / 0
#     print 5
print(run_tac(trap).error, run_tac(optimise(trap)).error)
# ZeroDivisionError ZeroDivisionError
```

## 6. Did the optimiser change any behaviour?

Re-run the differential tests against the tree walker, and compare the work done:

```python
def via_opt(prog):
    return run_tac(optimise(lower(prog)))

bad = [p for p in tests if observable(run_ast(p)) != observable(via_opt(p))]
print(len(tests), len(bad))
# 300 0
for name, prog in PARSED.items():
    plain, tuned = run_tac(lower(prog)), via_opt(prog)
    print(f"{name:16} same={observable(plain) == observable(tuned)}  "
          f"static {size(lower(prog)):>2} -> {size(optimise(lower(prog))):>2}   executed {plain.steps:>4} -> {tuned.steps:>4}")
# sum of squares   same=True  static 11 ->  9   executed   45 ->   35
# collatz          same=True  static 17 -> 14   executed 1226 -> 1004
# gcd              same=True  static 10 ->  9   executed   26 ->   23
# nested if        same=True  static 15 -> 14   executed   54 ->   49
# waste in a loop  same=True  static 21 -> 12   executed  176 ->   86
```

All 300 random programs and all five named programs behave identically. **Static** count is the size of the code, **dynamic** count is how much work happens at run time; a saving inside a loop is multiplied by the number of iterations.

## 7. Experiment: what each phase contributes

Switch phases on one at a time and count instructions executed over the named programs.

```python
def run_phases(code, use_forward, use_dead, use_merge):
    blocks = build_blocks(code)
    if use_forward:
        for b in blocks:
            b.code = forward(b.code)
    if use_dead:
        while True:
            before = sum(len(b.code) for b in blocks)
            eliminate_dead(blocks)
            if sum(len(b.code) for b in blocks) == before:
                break
    if use_merge:
        _, live_out = liveness(blocks)
        for b in blocks:
            coalesce(b, live_out[b.name])
    return flatten(blocks)

for label, flags in (("none", (0, 0, 0)), ("forward", (1, 0, 0)), ("+ dead code", (1, 1, 0)), ("+ merge", (1, 1, 1))):
    total = sum(run_tac(run_phases(lower(p), *flags)).steps for p in PARSED.values())
    print(f"{label:12}{total}")
# none        1527
# forward     1527
# + dead code 1457
# + merge     1197
```

The forward pass alone removes nothing that runs; it creates the opportunities that dead-code elimination then cashes in. Phases work together.

## 8. Beyond a single block (not implemented here)

- **Loop-invariant code motion**: `m = n * 4` gives the same value on every iteration, so it can be **hoisted** above the loop (practice 5).
- **Loop unrolling**: copy the body several times so the test and jump happen less often.
- **Static single assignment (SSA)**: give every assignment a new version number, so each name has one definition; where paths merge a **phi** function picks the version that arrived (`x3 = phi(x1, x2)`). Most modern compilers use SSA as their central form.
- **JIT compilers** optimise on observed behaviour, insert a guard, and **deoptimise** if the guess fails.
- **Optimisation is never perfect**: whether code is dead or two programs are equivalent is undecidable in general (see [decidability](../../01-complexity/theory-of-computation/02-turing-machines-decidability-and-np.md)), so optimisers transform only when they can prove safety.

## 9. Common mistakes

- **Folding what should trap.** Evaluating `1 / 0` at compile time crashes the compiler or deletes the program's crash.
- **Using the host's arithmetic for the target's rules.** Python's `//` rounds down; C rounds towards zero, and overflow wraps or is undefined.
- **Signed overflow.** A language that makes overflow undefined lets the compiler assume it never happens, which can remove a check like `if (x + 1 < x)`.
- **Deleting code with side effects.** "The result is unused" is not enough.
- **Forgetting to invalidate facts** when a variable is reassigned.
- **Carrying facts across a join or loop edge.**
- **Trusting a few examples** instead of large-scale differential tests.

## 10. Two real-world examples

**Example 1: The check that disappeared.** A programmer guarded a counter with `if (n + 1 < n) handle_overflow();` in a language where signed overflow is undefined. The optimiser reasoned that `n + 1` is always greater than `n` and deleted the branch. Tests with small numbers passed; a huge input failed in production. The fix was to test *before* the addition.

**Example 2: Bugs found by comparing two builds.** A team ran thousands of small random programs every night with optimisations off and on. One printed different numbers. A reducer shrank it to four lines: a value was reassigned between two identical subexpressions and value numbering had reused the first result. The bug was one missing "forget facts about this variable" step.

## 11. Practice

1. By hand, write the optimised TAC for `x = a * b + a * b; print x;` (a and b unknown), then check with `lower` and `optimise`.
2. After `optimise`, `if 2 < 3 { print 1; } else { print 2; }` still contains `jz 1, L1`. Write `fold_branches(code)` that removes it (or turns `jz 0` into `jmp`) without changing behaviour.
3. **Mutation test.** Break `simplify` so it claims `x - 0` is `0`, show the random tests catch it, then restore it.
4. Explain why `y = a + b; a = a + 1; z = a + b;` must not reuse the first sum, and prove the optimiser handles it inside a loop.
5. Loop-invariant code motion by hand: change `m * 0` to `m` in the "waste in a loop" body, hoist `m = n * 4;` above the loop, and compare instructions executed.
6. Which of `x = y / z;` and `x = y / 2;` may be deleted when `x` is unused? Check with `removable`.

<details>
<summary>Solutions</summary>

1. ```python
   src = "x = a * b + a * b; print x;"
   show(lower(parse(src)))
   #     t1 = a * b
   #     t2 = a * b
   #     t3 = t1 + t2
   #     x = t3
   #     print x
   show(optimise(lower(parse(src))))
   #     t1 = a * b
   #     x = t1 + t1
   #     print x
   ```

   Common-subexpression elimination removes the second multiplication and the temporary is merged: five instructions become three.

2. ```python
   def fold_branches(code):
       out = []
       for ins in code:
           if ins.op == "jz" and isinstance(ins.a, int):
               if ins.a == 0:
                   out.append(Ins("jmp", ins.dst))               # the condition is always false: always jump
               # a non-zero constant never jumps: drop the instruction
           else:
               out.append(ins)
       return out

   prog = parse("if 2 < 3 { print 1; } else { print 2; }")
   tuned = optimise(lower(prog))
   show(tuned)
   #     jz 1, L1
   #     print 1
   #     jmp L2
   # L1:
   #     print 2
   # L2:
   folded = fold_branches(tuned)
   show(folded)
   #     print 1
   #     jmp L2
   # L1:
   #     print 2
   # L2:
   print(run_tac(folded).out, run_tac(tuned).out == run_tac(folded).out)
   # [1] True
   ```

   After folding, `print 2` is unreachable; removing blocks that no path reaches would be the next pass.

3. ```python
   good_simplify = simplify

   def buggy_simplify(op, a, b):
       if op == "-" and b == 0:
           return 0                                          # wrong: x - 0 is x
       return good_simplify(op, a, b)

   simplify = buggy_simplify
   try:
       caught = [p for p in tests if observable(run_ast(p)) != observable(via_opt(p))]
   finally:
       simplify = good_simplify                              # always restore
   print(len(caught) > 0, len(caught))
   # True 32
   print(len([p for p in tests if observable(run_ast(p)) != observable(via_opt(p))]))
   # 0
   ```

   The broken rule is caught by programs that happen to compute `something - 0`; nobody had to write that test.

4. ```python
   src = """
       a = 1; b = 2; i = 0;
       while i < 2 {
           y = a + b;
           a = a + 1;
           z = a + b;
           print y; print z;
           i = i + 1;
       }
   """
   prog = parse(src)
   show(optimise(lower(prog)))
   #     a = 1
   #     b = 2
   #     i = 0
   # L1:
   #     t1 = i < 2
   #     jz t1, L2
   #     y = a + b
   #     a = a + 1
   #     z = a + b
   #     print y
   #     print z
   #     i = i + 1
   #     jmp L1
   # L2:
   print(run_ast(prog).out, run_tac(optimise(lower(prog))).out)
   # [3, 4, 4, 5] [3, 4, 4, 5]
   ```

   `kill("a")` removes every available expression mentioning `a`, so `z` is computed afresh. Without it `z` would equal `y`.

5. ```python
   inside = """
       n = 10; i = 0; acc = 0;
       while i < n { m = n * 4; acc = acc + m + i; i = i + 1; }
       print acc;
   """
   hoisted = """
       n = 10; i = 0; acc = 0;
       m = n * 4;
       while i < n { acc = acc + m + i; i = i + 1; }
       print acc;
   """
   for label, text in (("inside", inside), ("hoisted", hoisted)):
       prog = parse(text)
       run = run_tac(optimise(lower(prog)))
       print(label, run.out, "executed:", run.steps, "static:", size(optimise(lower(prog))))
   # inside [445] executed: 76 static: 11
   # hoisted [445] executed: 67 static: 11
   ```

   The multiplication now runs once instead of ten times. The block-local optimiser cannot do this itself.

6. ```python
   print(removable(Ins("/", "t1", "y", "z")), removable(Ins("/", "t1", "y", 2)))
   # False True
   ```

   Only the division by the constant 2 is safe to delete.

</details>

## 12. Check yourself

1. What is the golden rule of optimisation?
2. Name five optimisations that work inside a basic block, with an example of each.
3. What does it mean for a variable to be live, and why is liveness computed backwards?
4. Why must a division with a possibly-zero divisor not be removed as dead code, and why is `1 / 0` not folded?
5. Why does the forward pass start every block with no knowledge?
6. Why can static and dynamic instruction counts differ?
7. What is SSA and why does it help?
8. How does differential testing show the optimiser kept behaviour?

<details>
<summary>Answers</summary>

1. Never change observable behaviour: output and traps.
2. Constant folding (`2 * 3` becomes `6`), propagation (use `6` for `k`), algebraic simplification (`x + 0` becomes `x`), strength reduction (`x * 2` becomes `x + x`), CSE (the second `i + i` reuses the first); also dead-code elimination.
3. Some path from that point reads it before writing it. Whether a value is needed depends on the future, so the analysis walks from successors towards the start.
4. The trap is observable. Folding would crash the compiler or hide the program's crash.
5. Control can arrive from several places (including a loop's back edge), where the facts may not hold.
6. A loop body counts once statically and once per iteration dynamically.
7. Every name is assigned exactly once, so "what does this name equal?" has one answer.
8. Optimised and reference runs agree on hundreds of generated programs; strong, though not total, evidence.

</details>

[Back to Languages and Compilers](../README.md)
