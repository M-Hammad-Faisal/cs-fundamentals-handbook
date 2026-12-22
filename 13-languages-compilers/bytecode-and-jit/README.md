# Bytecode and JIT Compilation

What happens between your source code and the CPU: translation to a compact instruction list, a virtual machine that runs it, and compilers that work while the program runs.

## Detailed lessons

- [Build a stack virtual machine](01-a-stack-virtual-machine.md): instructions, a small compiler, jumps, loops and function frames
- [CPython bytecode and a tiny JIT](02-cpython-bytecode-and-a-tiny-jit.md): looking inside CPython, compiling hot code and guarding assumptions

The rest of this page is the concept overview and quick reference.

## 1. Three ways to run a program

| Way | Like | Trade-off |
|-----|------|-----------|
| Interpret the source tree | Reading a recipe aloud, re-reading each time | Simple, slow |
| Compile to bytecode, then interpret | Rewriting the recipe as short numbered steps | Portable, moderate speed |
| Compile to machine code (ahead of time or JIT) | Training a cook to do it from memory | Fast, more effort to produce |

## 2. Bytecode

**Bytecode** is a list of simple instructions for a **virtual machine**, a processor written in software. It is produced once and can be run many times.

```python
unit = compile("total = price * qty", "<demo>", "exec")
space = {"price": 4, "qty": 5}
exec(unit, space)
print(space["total"])
# 20
```

## 3. Stack machines

Operands go on a stack; an operator takes the top items and pushes the result.

```python
stack = []
for token in "2 3 + 4 *".split():
    if token.isdigit():
        stack.append(int(token))
    else:
        b, a = stack.pop(), stack.pop()
        stack.append(a + b if token == "+" else a * b)
print(stack)
# [20]
```

| Instruction kind | Effect |
|------------------|--------|
| Load or push | Put a value on the stack |
| Arithmetic and compare | Replace the top two with one result |
| Store | Pop into a variable |
| Jump | Change which instruction is next |
| Call and return | Add and remove a [frame](../call-stack-and-closures/README.md) |

### 3.1 Loops are jumps

A VM has no `while` instruction. A loop is a test, a conditional jump out, the body and a jump back. The pseudo-code below counts down from 3:

```text
0  set n = 3
1  if n is not above 0, jump to 4
2  subtract 1 from n
3  jump to 1
4  stop
```

The **program counter** holds the number of the next instruction:

```python
pc, n, visited = 0, 0, []
while pc != 4:
    visited.append(pc)
    if pc == 0:
        n, pc = 3, 1
    elif pc == 1:
        pc = 2 if n > 0 else 4
    elif pc == 2:
        n, pc = n - 1, 3
    else:
        pc = 1
print(n, len(visited))
# 0 11
```

Eleven instructions ran: the set-up, three passes of three, and the final test.

## 4. CPython

CPython compiles each module and function to bytecode and runs it in a loop. You can read it with the `dis` module:

```text
import dis
dis.dis(some_function)    # the listing differs between Python versions
```

| Term | Meaning |
|------|---------|
| Code object | Bytecode plus the names and constants it uses |
| `.pyc` file | Cached compiled module; speeds up import, not execution |
| Constant folding | `60 * 60` worked out at compile time |
| Specialisation | Newer versions adapt instructions to the types they see |

## 5. JIT compilation

A **just-in-time** compiler watches the program, finds the **hot** code and compiles it while the program runs.

1. Interpret, and count how often each function or loop runs.
2. When something is hot, compile it, using the types observed.
3. Add **guards** that check those assumptions.
4. If a guard fails, **deoptimise**: go back to the general version.

The JVM, JavaScript engines such as V8 and PyPy work this way. CPython has added experimental JIT support in recent versions, so check the notes for yours.

| Ahead of time | Just in time |
|---------------|--------------|
| Compile before shipping | Compile while running |
| No warm-up | Slow at first, faster later |
| Cannot see real run-time behaviour (without profiles) | Can specialise for what actually happens |

## 6. Where you meet these ideas

| Place | What is going on |
|-------|------------------|
| Java and C# | Source to bytecode, then JIT to machine code |
| Web browsers | JavaScript is interpreted, then hot code is compiled |
| WebAssembly | A portable stack-based bytecode |
| Database engines | Some compile frequently run queries |

## 7. Common mistakes

- Treating CPython's bytecode listing as a stable interface.
- Believing bytecode is machine code.
- Timing a JIT system without letting it warm up.
- Assuming compiling always pays off: for code that runs once it usually does not.
- Running untrusted text through `eval` when a tiny VM would do.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is bytecode? | Compact instructions for a virtual machine |
| What is a stack machine? | A VM whose operands live on a stack |
| What does the program counter hold? | The position of the next instruction |
| How do loops compile? | With conditional and backward jumps |
| How can you see CPython bytecode? | `dis.dis(function)` |
| Is bytecode the same across versions? | No |
| What is a JIT? | A compiler that works while the program runs |
| What does it compile? | The hot parts |
| What is deoptimisation? | Falling back when a guard fails |
| What is the cost? | Warm-up, memory and complexity |

Back to the [part overview](../README.md).
