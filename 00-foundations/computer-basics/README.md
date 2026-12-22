# Computer Basics

What happens underneath your code: the parts of a computer, how everything is stored as numbers, how a program uses memory, and why some memory is far faster than other memory. Later parts of the handbook build on these ideas.

## Detailed lessons

- [How a computer runs your program](how-computers-work.md): CPU, RAM, storage, the fetch-decode-execute cycle (with a toy CPU you run), memory layers, the OS, bytecode
- [Binary, hex and data representation](binary-and-data-representation.md): bits and bytes, number bases, two's complement, floating point, Unicode and UTF-8, bitwise operators
- [Memory, the stack and the heap](memory-stack-heap.md): variables as references, mutable and immutable, the call stack, recursion limits, garbage collection, scope
- [CPU caches and the memory hierarchy](cpu-caches-and-memory-hierarchy.md): latency, locality, cache lines, a cache simulator you run, row-major and column-major order, arrays and linked lists

Read them in this order: each one uses ideas from the ones before.

The rest of this page is the concept overview and quick reference.

## 1. In plain words

Picture a cook in a kitchen.

| Kitchen | Computer | Job |
|---------|----------|-----|
| The cook | **CPU** (processor) | Follows instructions, one small step at a time |
| The worktop | **RAM** (memory) | Holds what is in use now; fast, cleared at power-off |
| The pantry | **Storage** (SSD or disk) | Keeps everything, even without power; slower |
| The recipe | **Program** | The list of instructions |
| The kitchen manager | **Operating system** | Decides who uses what, and when |

When you open a program it is copied from storage into RAM, and the CPU then runs it from there.

## 2. The CPU's loop

The CPU repeats three steps: **fetch** the next instruction from memory, **decode** what it means, **execute** it. An instruction is very small, such as "add these two numbers" or "jump to step 3". Speed comes from doing billions of them per second.

Here is a toy machine with four instructions:

```python
program = [("set", 3), ("add", -1), ("jump_if_positive", 1), ("stop", None)]
total, pc, steps = 0, 0, 0      # pc: the position of the next instruction
while True:
    operation, value = program[pc]      # fetch and decode
    pc += 1
    steps += 1
    if operation == "set":              # execute
        total = value
    elif operation == "add":
        total += value
    elif operation == "jump_if_positive":
        if total > 0:
            pc = value
    else:
        break
print(total, steps)  # 0 8
```

Four lines of program took eight steps, because the jump made a loop.

## 3. Everything is a number

The hardware stores **bits**: each is 0 or 1. Eight bits make a **byte**, which has 256 possible values. A number, a letter, a colour and an instruction are all bit patterns, and the program decides how to read them.

```python
n = 65
print(bin(n), hex(n), chr(n))       # 0b1000001 0x41 A
print("é".encode("utf-8"))          # b'\xc3\xa9'
print(len("é"), len("é".encode()))  # 1 2
```

**Hexadecimal** (base 16) is a short way of writing bits: one hex digit is four bits, so one byte is two hex digits. **Unicode** gives each character a number; **UTF-8** turns that number into one to four bytes.

Decimals are usually stored as **floating point**, which is binary scientific notation with limited digits. Some decimal fractions have no exact binary form:

```python
import math

print(0.1 + 0.2)                     # 0.30000000000000004
print(math.isclose(0.1 + 0.2, 0.3))  # True
```

## 4. Names and objects

In Python a variable is a **name tag** tied to an object, not a box containing it. Two names can be tied to the same object.

```python
a = [1, 2]
b = a
b.append(3)
print(a, a is b)  # [1, 2, 3] True

c = a.copy()
c.append(4)
print(a, c)       # [1, 2, 3] [1, 2, 3, 4]
```

Lists, dictionaries and sets are **mutable** (can be changed in place). Integers, strings and tuples are **immutable** (an operation makes a new object).

## 5. Stack and heap

| | Call stack | Heap |
|--|-----------|------|
| Holds | One frame per running function call: its local names and where to return | Objects |
| Order | Last in, first out, like a stack of plates | No fixed order |
| Freed | When the function returns | When no longer referenced (garbage collection) |
| Typical failure | Too-deep recursion | Running out of memory, or keeping references you no longer need |

```python
def depth(n):
    return 0 if n == 0 else 1 + depth(n - 1)

print(depth(100))  # 100
try:
    depth(10**6)
except RecursionError:
    print("too deep")  # too deep
```

## 6. The memory hierarchy

Fast memory is small and expensive, so computers use layers, like keeping today's books on your desk and the rest in a library.

| Layer | Rough size | Rough speed |
|-------|-----------|-------------|
| Registers | Bytes to kilobytes | Under a nanosecond |
| CPU caches (L1, L2, L3) | Kilobytes to many megabytes | About 1 to tens of nanoseconds |
| RAM | Gigabytes | Around 100 nanoseconds |
| SSD | Hundreds of gigabytes and up | Tens of microseconds or more |

These are orders of magnitude only; real hardware varies. Data moves into a cache in blocks called **cache lines** (often 64 bytes), so reading neighbouring items is cheap. This is **locality**.

## 7. From your source code to running

In CPython, the usual Python, your source is first compiled to **bytecode**, a set of simple instructions for an imaginary machine. The Python virtual machine, itself a program running on your CPU, executes them. The operating system runs all of this as a **process** with its own memory, and shares the CPU between processes so quickly that they seem to run at once.

## 8. Common mistakes

| Mistake | Correct idea |
|---------|--------------|
| "Memory" and "storage" are the same | RAM is temporary; storage is permanent |
| `b = a` copies a list | It gives the same list a second name |
| Comparing floats with `==` | Use `math.isclose`, or whole units such as pence for money |
| One character is one byte | Not in UTF-8 |
| Only the number of steps decides speed | The order of memory access matters too |

## 9. Where it appears in real systems

- Databases and caching services keep frequently used data in RAM.
- Text that shows odd symbols was usually decoded with the wrong encoding.
- A service whose memory keeps growing is often holding references it forgot about.
- Numerical libraries keep numbers side by side in memory to use the cache well.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What are the fetch, decode and execute steps? | Fetch the next instruction from memory, decode what it means, execute it (and store the result). |
| Why does a computer have several memory layers? | Fast memory is small and expensive; large memory is slow and cheap; layers let most accesses hit the fast ones. |
| What is the difference between RAM and an SSD? | RAM is fast and temporary (cleared at power-off); an SSD is slower but permanent. |
| What does the OS do for programs? | It runs programs as processes, shares CPU and memory between them, manages files and devices, and enforces security. |
| What is bytecode and who runs it in Python? | Bytecode is the intermediate instruction set Python compiles your source to; the Python virtual machine executes it. |
| What are a bit and a byte? | A bit is 0 or 1; a byte is 8 bits, giving 256 values. |
| Why is `0.1 + 0.2` not exactly `0.3`? | Those decimals have no exact binary floating-point form, so tiny rounding errors appear. |
| What is the difference between the stack and the heap? | The stack holds frames for active function calls; the heap holds objects. |
| What does `b = a` do in Python? | It makes `b` refer to the same object as `a`; nothing is copied. |
| What is locality? | Programs that reuse recent or neighbouring data get more cache hits and run faster. |

Back to the [part overview](../README.md).
