# Computer Architecture

Computer architecture is how hardware turns electricity into computation: switches become gates, gates become arithmetic, and arithmetic plus memory becomes a processor that follows instructions.

## Detailed lessons

- [From Logic Gates to an ALU: How Hardware Adds Numbers](01-logic-gates-to-an-alu.md): gates from NAND, adders, ALU flags, registers, floating point and byte order.
- [A Tiny CPU: Machine Code, Assembly, Pipelining and Branch Prediction](02-a-tiny-cpu-assembly-and-pipelining.md): an assembler and CPU simulator, pipeline hazards, branch predictors and Amdahl's law.

The rest of this page is the concept overview and quick reference.

## 1. The big idea: layers

Think of a building. You can live in a flat without knowing how bricks are fired, but when a wall cracks it helps to know what is underneath. A computer is built the same way: each layer uses the one below and hides its details.

| Layer | What it offers to the layer above | Everyday picture |
|-------|-----------------------------------|------------------|
| Transistor | an electrically controlled switch | a light switch |
| Logic gate | a rule from input bits to an output bit | a door that opens only with two keys |
| Adder and ALU | arithmetic and comparisons | a pocket calculator |
| Registers and memory | a place to keep values | a desk and a filing cabinet |
| CPU | "do the next instruction", forever | a cook following a recipe |
| Operating system and programs | files, processes, objects, functions | the meals the cook serves |

**Architecture** usually means the contract that software can see (the **instruction set**: which operations and registers exist). **Microarchitecture** means how a particular chip carries it out (pipelines, caches, predictors). Two chips can share an instruction set and differ greatly inside.

## 2. Bits mean whatever the circuit and program agree

Hardware stores patterns of bits. The same pattern can be an unsigned number, a signed number, a character or part of an instruction. Nothing in the pattern says which.

```python
pattern = 0b11111011
unsigned = pattern
signed = pattern - 256 if pattern & 0b10000000 else pattern
print(unsigned, signed, format(pattern, "08b"), hex(pattern))
# 251 -5 11111011 0xfb
```

The signed reading is **two's complement**: the top bit counts as -128 instead of +128. It is used because one adder then serves both signed and unsigned numbers.

## 3. Gates: tiny rules that compose

A gate takes one or two bits and gives one bit. Python's bit operators do the same thing on many bits at once, one independent gate per column.

```python
a, b = 0b1100, 0b1010
for name, result in (("AND", a & b), ("OR", a | b), ("XOR", a ^ b), ("NAND", ~(a & b) & 0b1111)):
    print(name, format(result, "04b"))
# AND 1000
# OR 1110
# XOR 0110
# NAND 0111
```

**NAND** is **universal**: every other gate can be built from it. Adding uses two of these rules: XOR gives the sum bit and AND gives the carry. Repeat until no carry remains and you have added two numbers without `+`:

```python
def add_with_gates(x, y, width=8):
    mask = (1 << width) - 1
    rounds = 0
    while y:
        x, y = (x ^ y) & mask, ((x & y) << 1) & mask                 # sum without carries, then the carries
        rounds += 1
    return x, rounds

print(add_with_gates(5, 9), add_with_gates(127, 1), add_with_gates(255, 1))
# (14, 2) (128, 8) (0, 8)
```

The round count shows the real problem of adder design: a carry may have to travel through every column (`127 + 1`), which takes time. And `255 + 1` gives `0` in 8 bits, because the last carry has nowhere to go.

## 4. Two kinds of circuit

| | Combinational | Sequential |
|--|---------------|------------|
| Output depends on | current inputs only | inputs and stored state |
| Examples | gates, adders, the ALU, multiplexers | latches, flip-flops, registers, counters, the CPU |
| Needs a clock? | no | usually yes: state changes on a tick |

The **clock** is a metronome. It gives signals time to settle, then every register captures its new value together. A higher clock rate means more ticks per second, not automatically more work per second.

## 5. The processor and its instruction cycle

A CPU repeats three steps: **fetch** the instruction at the address in the **program counter**, **decode** it, **execute** it. Instructions and data live in the same memory (the **stored-program** design), so a program is only numbers. Here is a machine with a single register and two operations:

```python
memory = [("add", 7), ("add", 5), ("double", 0), ("halt", 0)]
pc, acc = 0, 0
while True:
    op, value = memory[pc]                                           # fetch and decode
    pc += 1
    if op == "halt":
        break
    acc = acc + value if op == "add" else acc * 2                    # execute
    print(pc, op, acc)
# 1 add 7
# 2 add 12
# 3 double 24
```

Changing `pc` to another number is all that a jump does, and loops and `if` statements are built from conditional jumps.

## 6. Making it faster

| Technique | Idea | What can spoil it |
|-----------|------|-------------------|
| **Caches** | keep recently used data close to the CPU | scattered memory access ([memory hierarchy](../computer-basics/cpu-caches-and-memory-hierarchy.md)) |
| **Pipelining** | start the next instruction before the last finishes, like a laundry line | hazards: waiting for data, a branch or a shared unit |
| **Branch prediction** | guess which way an `if` goes and carry on | unpredictable, data-dependent branches |
| **Superscalar and out-of-order** | run several independent instructions at once | long chains where each step needs the last |
| **SIMD** | one instruction on a whole vector of values | irregular data and branching |
| **More cores** | several CPUs on one chip | the serial part of the program and communication |

**Latency** is how long one thing takes; **throughput** is how many finish per unit of time. Pipelining mainly improves throughput: each instruction still passes through every stage.

**Amdahl's law** puts a ceiling on parallelism: with a fraction `p` that can be shared among `n` workers, speed-up is at most `1 / ((1 - p) + p / n)`.

```python
for p in (0.5, 0.99):
    print(p, round(1 / ((1 - p) + p / 16), 2))
# 0.5 1.88
# 0.99 13.91
```

Sixteen cores give less than double when half the work is serial.

## 7. Where you meet this in real systems

- **Fixed widths:** an integer column or counter that overflows. Python's own `int` grows, but C, Java and most storage formats do not.
- **Floating point:** `0.1 + 0.2 != 0.3` comes from the binary format, not from the language.
- **Byte order:** file formats and network protocols must say which byte comes first.
- **Instruction sets:** a binary built for x86-64 will not run natively on ARM, which is why builds and container images are labelled by architecture.
- **Performance:** two loops with the same [Big-O](../../01-complexity/big-o/README.md) can differ a lot because of caches and branches.

## 8. Common mistakes

- Treating hardware as magic instead of layers.
- Thinking a higher clock rate alone makes a faster computer.
- Mixing up **carry** (unsigned result did not fit) with **overflow** (signed result did not fit).
- Expecting `n` cores to give an `n`-times speed-up.
- Tuning instructions before checking the algorithm and measuring.
- Confusing the instruction set (what software sees) with the chip's internal design.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is a universal gate? | NAND: every other gate, and so every digital circuit, can be built from it. |
| How does hardware add? | A half adder is XOR (sum) plus AND (carry); full adders chain through the carry to add `n` bits. |
| How is subtraction done? | `a - b = a + NOT b + 1`, using the same adder. |
| What are the ALU flags? | Zero, negative, carry (unsigned overflow) and overflow (signed overflow). |
| Combinational or sequential? | Combinational outputs depend only on current inputs; sequential circuits also store state (registers, clocked). |
| What is the instruction cycle? | Fetch the instruction at the program counter, decode, execute, repeat. |
| What does pipelining do? | Overlaps the stages of consecutive instructions so about one finishes per tick; hazards (data, control, structural) cause stalls. |
| What does branch prediction do? | Guesses a branch's direction so the pipeline keeps fetching; a wrong guess flushes and costs about a pipeline's depth in ticks. |
| What does Amdahl's law say? | The serial fraction limits speed-up: `1 / ((1 - p) + p / n)`. |
| Instruction set or microarchitecture? | The instruction set is the contract software sees; the microarchitecture is how one chip implements it. |

Back to the [part overview](../README.md).
