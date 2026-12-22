# Instruction Selection for a Register Machine

**Prerequisites:** [Intermediate code and control-flow graphs](../ir-and-optimisation/01-three-address-code-and-control-flow.md), [a tiny CPU, assembly and pipelining](../../00-foundations/computer-architecture/02-a-tiny-cpu-assembly-and-pipelining.md). Next: [Register allocation](02-register-allocation.md).

## 1. In plain words

The **back end** turns IR into instructions for one particular machine. **Instruction selection** decides *which instructions* express each IR step, like choosing which tools in a particular workshop will do each job in a plan. A CPU does arithmetic in **registers**, a few very fast slots; everything else is in **memory**.

## 2. The front end and the IR

The MiniLang parser, reference interpreter, lowering to three-address code and basic blocks, repeated so this page runs on its own. See [intermediate code](../ir-and-optimisation/01-three-address-code-and-control-flow.md) for the explanation.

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

def observable_pair(run):
    return (run.out, run.error)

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

## 3. From TAC to virtual-register code

The toy machine's arithmetic works on registers only: `ADD rd, ra, rb`. Constants are brought in with `LI` (load immediate); variables live in memory, fetched with `LOAD` and written back with `STORE`. For now we pretend there are **unlimited virtual registers** `v1, v2, ...`; allocation comes later. Temporaries never live beyond their basic block, so each block is handled on its own.

```python
class Asm(NamedTuple):
    op: str
    d: object = None      # destination register
    a: object = None      # first source (register), or an immediate / variable / label
    b: object = None      # second source (register), or a label

MNEMONIC = {"+": "ADD", "-": "SUB", "*": "MUL", "/": "DIV", "%": "MOD",
            "==": "EQ", "!=": "NE", "<": "LT", ">": "GT", "<=": "LE", ">=": "GE"}
BIN_ASM = set(MNEMONIC.values())

def asm_uses(i):
    if i.op in BIN_ASM: return [i.a, i.b]
    if i.op in ("MOV", "PRINT", "JZ"): return [i.a]
    if i.op == "STORE": return [i.b]
    return []

def asm_defs(i):
    return [i.d] if i.op in BIN_ASM or i.op in ("LI", "LOAD", "MOV") else []

def map_regs(i, use, define):
    if i.op in BIN_ASM: return i._replace(d=define(i.d), a=use(i.a), b=use(i.b))
    if i.op == "MOV": return i._replace(d=define(i.d), a=use(i.a))
    if i.op in ("LI", "LOAD"): return i._replace(d=define(i.d))
    if i.op in ("PRINT", "JZ"): return i._replace(a=use(i.a))
    if i.op == "STORE": return i._replace(b=use(i.b))
    return i

def fmt_asm(i):
    match i.op:
        case "LABEL": return f"{i.a}:"
        case "JMP":   return f"    JMP   {i.a}"
        case "JZ":    return f"    JZ    {i.a}, {i.b}"
        case "LI":    return f"    LI    {i.d}, {i.a}"
        case "LOAD":  return f"    LOAD  {i.d}, [{i.a}]"
        case "STORE": return f"    STORE [{i.a}], {i.b}"
        case "MOV":   return f"    MOV   {i.d}, {i.a}"
        case "PRINT": return f"    PRINT {i.a}"
        case _:       return f"    {i.op:<5} {i.d}, {i.a}, {i.b}"

def show_asm(code):
    print("\n".join(fmt_asm(i) for i in code))

def asize(code):
    return sum(1 for i in code if i.op != "LABEL")

class Selector:
    """Instruction selection for one block, using virtual registers."""
    def __init__(self):
        self.n, self.regs, self.out = 0, {}, []

    def fresh(self):
        self.n += 1
        return f"v{self.n}"

    def vreg(self, temp):
        if temp not in self.regs:
            self.regs[temp] = self.fresh()
        return self.regs[temp]

    def operand(self, x):
        """A register holding the value of the TAC operand x."""
        if is_temp(x):
            return self.vreg(x)
        r = self.fresh()
        self.out.append(Asm("LI", r, x) if isinstance(x, int) else Asm("LOAD", r, x))
        return r

    def select(self, ins):
        if ins.op == "label":
            self.out.append(Asm("LABEL", None, ins.dst))
        elif ins.op == "jmp":
            self.out.append(Asm("JMP", None, ins.dst))
        elif ins.op == "jz":
            self.out.append(Asm("JZ", None, self.operand(ins.a), ins.dst))
        elif ins.op == "print":
            self.out.append(Asm("PRINT", None, self.operand(ins.a)))
        elif ins.op == "mov":
            if is_temp(ins.dst):
                d = self.vreg(ins.dst)
                if is_temp(ins.a):
                    self.out.append(Asm("MOV", d, self.vreg(ins.a)))
                else:
                    self.out.append(Asm("LI", d, ins.a) if isinstance(ins.a, int) else Asm("LOAD", d, ins.a))
            else:
                self.out.append(Asm("STORE", None, ins.dst, self.operand(ins.a)))
        else:
            ra, rb = self.operand(ins.a), self.operand(ins.b)
            d = self.vreg(ins.dst) if is_temp(ins.dst) else self.fresh()
            self.out.append(Asm(MNEMONIC[ins.op], d, ra, rb))
            if not is_temp(ins.dst):
                self.out.append(Asm("STORE", None, ins.dst, d))

def select_block(code):
    sel = Selector()
    for ins in code:
        sel.select(ins)
    return sel.out
```

```python
show_asm(select_block(lower(parse("print (a + b) * (c + d);"))))
#     LOAD  v1, [a]
#     LOAD  v2, [b]
#     ADD   v3, v1, v2
#     LOAD  v4, [c]
#     LOAD  v5, [d]
#     ADD   v6, v4, v5
#     MUL   v7, v3, v6
#     PRINT v7
```

## 4. The machine and its interpreter

The target has `k` registers `r0 ... r{k-1}` and named memory cells. The interpreter rejects any other register name, a useful guard against allocator bugs.

```python
MNEMONIC_OP = {name: op for op, name in MNEMONIC.items()}

def run_asm(code, k, mem=None, max_steps=1_000_000):
    allowed = {f"r{i}" for i in range(k)}
    for ins in code:
        for r in asm_uses(ins) + asm_defs(ins):
            assert r in allowed, f"{r} is not one of the {k} registers"
    labels = {ins.a: pc for pc, ins in enumerate(code) if ins.op == "LABEL"}
    mem = dict(mem or {})
    regs, out, pc, steps, error = {}, [], 0, 0, None
    try:
        while pc < len(code):
            ins = code[pc]
            pc += 1
            if ins.op == "LABEL":
                continue
            steps += 1
            if steps > max_steps:
                raise RuntimeError("step limit exceeded")
            if ins.op == "LI":
                regs[ins.d] = ins.a
            elif ins.op == "LOAD":
                if ins.a not in mem:
                    raise NameError(f"{ins.a} used before assignment")
                regs[ins.d] = mem[ins.a]
            elif ins.op == "STORE":
                mem[ins.a] = regs[ins.b]
            elif ins.op == "MOV":
                regs[ins.d] = regs[ins.a]
            elif ins.op == "PRINT":
                out.append(regs[ins.a])
            elif ins.op == "JMP":
                pc = labels[ins.a]
            elif ins.op == "JZ":
                if regs[ins.a] == 0:
                    pc = labels[ins.b]
            else:
                regs[ins.d] = OPS[MNEMONIC_OP[ins.op]](regs[ins.a], regs[ins.b])
    except ZeroDivisionError:
        error = "ZeroDivisionError"
    return Run(out, error, steps)
```

To run selected code before writing an allocator, give every virtual register its own real register:

```python
def naive(prog):
    asm, k = [], 2
    for block in build_blocks(lower(prog)):
        sel = select_block(block.code)
        names = sorted({r for i in sel for r in asm_uses(i) + asm_defs(i)}, key=lambda r: int(r[1:]))
        rename = {v: f"r{n}" for n, v in enumerate(names)}
        asm += [map_regs(i, rename.get, rename.get) for i in sel]
        k = max(k, len(names))
    return asm, k

for name, prog in PARSED.items():
    asm, k = naive(prog)
    result = run_asm(asm, k)
    print(f"{name:16} registers={k:2} agrees={observable_pair(result) == observable_pair(run_ast(prog))}")
# sum of squares   registers= 8 agrees=True
# collatz          registers= 5 agrees=True
# gcd              registers= 5 agrees=True
# nested if        registers= 3 agrees=True
# waste in a loop  registers=24 agrees=True
```

It works, but real machines do not have unlimited registers. The [next lesson](02-register-allocation.md) fits the values into `k`.

## 5. Choosing better instructions

Selection has choices. A machine with an add-immediate instruction needs no separate `LI` for a constant. Recognising that pattern is a small **tree or peephole pattern match**:

```python
def use_addi(code):
    used = Counter(r for i in code for r in asm_uses(i))
    out = []
    for ins in code:
        if (ins.op == "ADD" and out and out[-1].op == "LI" and out[-1].d == ins.b
                and used[ins.b] == 1 and ins.a != ins.b):
            imm = out.pop().a
            out.append(Asm("ADDI", ins.d, ins.a, imm))
        else:
            out.append(ins)
    return out

before = select_block(lower(parse("print x + 1;")))
show_asm(before)
#     LOAD  v1, [x]
#     LI    v2, 1
#     ADD   v3, v1, v2
#     PRINT v3
show_asm(use_addi(before))
#     LOAD  v1, [x]
#     ADDI  v3, v1, 1
#     PRINT v3
```

`ADDI` is not implemented in `run_asm`; adding it is practice 3. The rewrite is valid only because the constant register has no other reader.

## 6. A different target: a stack machine

Not every target has registers. A **stack machine** (as in CPython's bytecode, the JVM and WebAssembly) pushes operands and pops results, so it needs no register allocation in the IR:

```python
def to_stack(e):
    match e:
        case Num(v):
            return [("push", v)]
        case Var(n):
            return [("load", n)]
        case BinOp(op, a, b):
            return to_stack(a) + to_stack(b) + [("op", op)]

def run_stack(code, env):
    stack = []
    for kind, x in code:
        if kind == "push":
            stack.append(x)
        elif kind == "load":
            stack.append(env[x])
        else:
            b, a = stack.pop(), stack.pop()
            stack.append(OPS[x](a, b))
    return stack[-1]

code = to_stack(parse("y = (x + 1) * 3;").body[0].value)
print(code)
# [('load', 'x'), ('push', 1), ('op', '+'), ('push', 3), ('op', '*')]
print(run_stack(code, {"x": 4}))
# 15
```

The tree's postorder *is* the program. Stack code is compact and simple to generate; register code usually needs fewer instructions.

## 7. What changes in real systems

- Real instruction sets have **addressing modes** and combined instructions (a load inside an add); selectors match tree patterns and choose by cost.
- **Calling conventions** fix which registers carry arguments and results.
- **Instruction scheduling** reorders instructions to keep the CPU pipeline busy.
- The output is assembled into an **object file** and **linked** with libraries.

## 8. Common mistakes

- Keeping a value in a register across a jump without knowing the successor expects it there.
- Forgetting that a variable stored in memory must be written back before a block ends.
- Fusing two instructions when the intermediate value has another reader.
- Assuming the target's division rounds like the host's.
- Testing generated code only by reading it.

## 9. Two real-world examples

**Example 1: A faster inner loop from one instruction.** A numeric routine used a multiply followed by an add. A back end that knew the target's fused multiply-add emitted one instruction instead of two; the rounding also differed slightly, which is why compilers have flags controlling it.

**Example 2: A port to a new chip.** A team moved their small language to a different processor. The front end and optimiser were unchanged; only instruction selection and the register description were new.

## 10. Practice

1. Select code for `print (a - b) * a;` and count the `LOAD`s. Why is `a` loaded twice?
2. Write `count_memory(code)` returning the number of `LOAD` and `STORE` instructions in the naive build of "sum of squares".
3. Add `ADDI` to a copy of the machine by expanding it back to `LI` plus `ADD`, and check the result is unchanged.
4. Remove the second `LOAD` of a variable within a block when nothing stores to it in between.
5. Generate stack code for `a * b + c * d` and run it with values of your choice.
6. What happens if `run_asm` is given code that uses `r5` with `k = 4`?

<details>
<summary>Solutions</summary>

1. ```python
   sel = select_block(lower(parse("print (a - b) * a;")))
   show_asm(sel)
   #     LOAD  v1, [a]
   #     LOAD  v2, [b]
   #     SUB   v3, v1, v2
   #     LOAD  v4, [a]
   #     MUL   v5, v3, v4
   #     PRINT v5
   print(sum(i.op == "LOAD" for i in sel))
   # 3
   ```

   Selection treats every use of a variable as a fresh read from memory.

2. ```python
   def count_memory(code):
       return sum(i.op in ("LOAD", "STORE") for i in code)

   print(count_memory(naive(PARSED["sum of squares"])[0]))
   # 10
   ```

3. ```python
   def expand_addi(code):
       out = []
       for i in code:
           if i.op == "ADDI":
               tmp = f"{i.d}_imm"
               out += [Asm("LI", tmp, i.b), Asm("ADD", i.d, i.a, tmp)]
           else:
               out.append(i)
       return out

   show_asm(expand_addi(use_addi(before)))
   #     LOAD  v1, [x]
   #     LI    v3_imm, 1
   #     ADD   v3, v1, v3_imm
   #     PRINT v3
   ```

4. ```python
   def reuse_loads(code):
       seen, rename, out = {}, {}, []
       for i in code:
           i = map_regs(i, lambda r: rename.get(r, r), lambda r: r)
           if i.op == "LOAD":
               if i.a in seen:
                   rename[i.d] = seen[i.a]
                   continue
               seen[i.a] = i.d
           elif i.op == "STORE":
               seen.pop(i.a, None)
           out.append(i)
       return out

   show_asm(reuse_loads(select_block(lower(parse("print (a - b) * a;")))))
   #     LOAD  v1, [a]
   #     LOAD  v2, [b]
   #     SUB   v3, v1, v2
   #     MUL   v5, v3, v1
   #     PRINT v5
   ```

   This relies on virtual registers being written once, which holds for this code. It makes values live longer, so it raises register pressure.

5. ```python
   print(run_stack(to_stack(parse("y = a * b + c * d;").body[0].value), {"a": 2, "b": 3, "c": 4, "d": 5}))
   # 26
   ```

6. ```python
   try:
       run_asm([Asm("LI", "r5", 1)], 4)
   except AssertionError as err:
       print(err)
   # r5 is not one of the 4 registers
   ```

</details>

## 11. Check yourself

1. What is instruction selection?
2. What is the difference between `LI` and `LOAD`?
3. Why use virtual registers at first?
4. Why can each block be selected on its own?
5. When is it safe to fuse a constant load into an add?
6. How does a stack machine differ from a register machine?
7. What does `run_asm` check, and why is that useful?

<details>
<summary>Answers</summary>

1. Choosing machine instructions that carry out each IR instruction.
2. `LI` puts a constant in a register; `LOAD` reads a named memory cell.
3. It separates choosing instructions from fitting values into the real registers.
4. Temporaries never live beyond their block, and variables live in memory.
5. When the constant's register has no other reader.
6. Operands are pushed and popped implicitly instead of being named in registers.
7. That only registers `r0` to `r{k-1}` are used, which catches allocator bugs.

</details>

[Back to Languages and Compilers](../README.md)
