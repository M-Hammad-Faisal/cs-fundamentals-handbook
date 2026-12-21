# A Tiny CPU: Machine Code, Assembly, Pipelining and Branch Prediction

**Prerequisites:** [From logic gates to an ALU](01-logic-gates-to-an-alu.md), [how computers work](../computer-basics/how-computers-work.md) and [CPU caches and the memory hierarchy](../computer-basics/cpu-caches-and-memory-hierarchy.md).

## 1. In plain words

A CPU does one simple thing, forever: **fetch** the next instruction from memory, **decode** what it asks for, **execute** it, and move on. The instructions it understands (its **instruction set architecture, ISA**) are simple: add two registers, load a number from memory, jump to another place if a value is not zero. A program in a language like Python is eventually turned into a very long list of such instructions.

In this lesson we build the complete picture in about a hundred lines:

1. an **instruction set** with a handful of operations,
2. an **assembler** that turns readable text into numbers (machine code),
3. a **CPU simulator** that fetches, decodes and executes those numbers,
4. a model of how real CPUs go faster: **pipelining**, **hazards** and **branch prediction**, and why more cores do not help every program (**Amdahl's law**).

## 2. The instruction set

Our toy machine has four registers (`r0` to `r3`, fast storage inside the CPU), a small memory and nine instructions:

| Instruction | Meaning |
|-------------|---------|
| `LDI r, n` | put the constant `n` in register `r` |
| `ADD r, s` / `SUB r, s` | `r = r + s` / `r = r - s` |
| `MOV r, s` | copy register `s` into `r` |
| `LD r, addr` / `ST r, addr` | load from / store to memory address `addr` |
| `JNZ r, target` | jump to `target` if register `r` is not zero |
| `JMP target` | jump to `target` |
| `HALT` | stop |

Each instruction is packed into a 16-bit **machine word**: 4 bits for the operation, 4 bits for the first operand, 8 bits for the second. That is machine code: just numbers, which is why a program and its data live in the same memory (the **stored-program** or von Neumann design).

## 3. The assembler and the CPU

An **assembler** is a small translator from text to machine code. It removes comments, replaces **labels** (names for positions) by instruction numbers, and encodes each instruction. A **compiler** does the same kind of job from a much higher-level language.

```python
import itertools

OPS = ["HALT", "LDI", "ADD", "SUB", "JNZ", "MOV", "LD", "ST", "JMP"]
OPCODE = {name: i for i, name in enumerate(OPS)}

def assemble(source):
    lines, labels = [], {}
    for raw in source.splitlines():
        line = raw.split(";")[0].strip()                             # drop comments
        if not line:
            continue
        if line.endswith(":"):
            labels[line[:-1]] = len(lines)                           # a label names the next instruction's position
            continue
        lines.append(line)
    program = []
    for line in lines:
        op, _, rest = line.partition(" ")
        args = [a.strip() for a in rest.split(",")] if rest else []
        values = []
        for a in args:
            if a.startswith("r"):
                values.append(int(a[1:]))                            # register number
            elif a in labels:
                values.append(labels[a])                             # jump target
            else:
                values.append(int(a))                                # constant or address
        values += [0] * (2 - len(values))
        program.append((op, values[0], values[1]))
    return program

def encode(instr):
    op, a, b = instr
    return (OPCODE[op] << 12) | (a << 8) | b                         # pack into one 16-bit word

def decode(word):
    return OPS[word >> 12], (word >> 8) & 0xF, word & 0xFF

class CPU:
    def __init__(self, words, memory_size=16):
        self.words = words
        self.registers = [0, 0, 0, 0]
        self.memory = [0] * memory_size
        self.pc = 0                                                  # program counter: which instruction is next
        self.executed = 0
        self.trace = []                                              # outcome of every conditional branch

    def run(self, max_steps=100_000):
        while self.executed < max_steps:
            op, a, b = decode(self.words[self.pc])                   # fetch and decode
            self.executed += 1
            next_pc = self.pc + 1
            if op == "HALT":                                         # execute
                break
            elif op == "LDI":
                self.registers[a] = b
            elif op == "ADD":
                self.registers[a] += self.registers[b]
            elif op == "SUB":
                self.registers[a] -= self.registers[b]
            elif op == "MOV":
                self.registers[a] = self.registers[b]
            elif op == "LD":
                self.registers[a] = self.memory[b]
            elif op == "ST":
                self.memory[b] = self.registers[a]
            elif op == "JNZ":
                taken = self.registers[a] != 0
                self.trace.append(taken)
                if taken:
                    next_pc = b
            elif op == "JMP":
                next_pc = b
            self.pc = next_pc
        return self
```

Now a program that adds the numbers 10 down to 1. Assembly text on the left of the semicolons, comments to the right:

```python
source = """
    LDI r0, 0        ; sum = 0
    LDI r1, 10       ; counter = 10
    LDI r2, 1        ; the constant 1
loop:
    ADD r0, r1       ; sum += counter
    SUB r1, r2       ; counter -= 1
    JNZ r1, loop     ; repeat while counter != 0
    ST r0, 5         ; memory[5] = sum
    HALT
"""
program = assemble(source)
print(program[:4])
# [('LDI', 0, 0), ('LDI', 1, 10), ('LDI', 2, 1), ('ADD', 0, 1)]
words = [encode(i) for i in program]
print([hex(w) for w in words])
# ['0x1000', '0x110a', '0x1201', '0x2001', '0x3102', '0x4103', '0x7005', '0x0']
print(decode(words[3]))
# ('ADD', 0, 1)
cpu = CPU(words).run()
print(cpu.registers, cpu.memory[5], cpu.executed, sum(cpu.trace), len(cpu.trace))
# [55, 0, 1, 0] 55 35 9 10
```

Read the machine code: `0x110a` is the word for `LDI r1, 10` (operation 1, register 1, constant `0x0a` = 10). The CPU finished with 55 in `r0` (and in memory address 5), having executed **35 instructions**: three set-up instructions, three per loop iteration times 10, plus the store and the halt. The last two numbers describe the branch: `JNZ` ran 10 times and was **taken** 9 times (it jumped back nine times and fell through once), a fact that matters in section 5.

A real CPU does exactly this with more registers, hundreds of instructions, memory addressing modes, and circuits (the ALU of the previous lesson) to carry it out. The instruction set of a family of CPUs (x86-64 for most PCs and servers, ARM for phones and recent Macs, RISC-V as an open design) is the contract between software and hardware.

## 4. Pipelining: starting the next instruction early

Executing one instruction takes several steps: **fetch** it, **decode** it and read registers, **execute** in the ALU, access **memory**, **write back** the result (the classic five-stage pipeline). If the CPU finished all five stages for one instruction before starting the next, an instruction would complete every 5 clock ticks. But the stages use different hardware, so while instruction 1 is executing, instruction 2 can be decoding and instruction 3 fetching, like an assembly line or a laundry with a washer and a dryer. In the ideal case one instruction **finishes every tick** once the pipeline is full.

```python
def pipeline_cycles(n, stages=5, stalls=0):
    return stages + n - 1 + stalls                                   # fill the pipeline once, then one per tick

print(5 * cpu.executed, pipeline_cycles(cpu.executed))
# 175 39
```

For our 35 instructions: 175 ticks without pipelining, 39 with it, about 4.5 times faster, approaching the ideal 5 for long programs. The catch is that instructions are not independent. The pipeline loses time to **hazards**:

- **Data hazard:** an instruction needs a result that the previous instruction has not produced yet (`ADD r2, r1` right after something that writes `r1`). Without help the pipeline must **stall** (insert empty cycles). Hardware **forwarding** (also called bypassing) sends a result directly from one stage to the next, removing most stalls. The unavoidable case is **load-use**: a value loaded from memory is only available after the memory stage, so the very next instruction that needs it waits one tick.
- **Control hazard:** after a conditional branch the CPU does not yet know which instruction comes next, but the pipeline already fetched the following ones. If it guessed wrong, those instructions are thrown away (a **flush**) and several ticks are lost.
- **Structural hazard:** two instructions need the same hardware in the same tick.

Counting stalls on four dependent instructions with and without forwarding:

```python
def stall_cycles(sequence, forwarding):
    total = 0
    for i, (op, dest, srcs) in enumerate(sequence):
        need = 0
        for distance in (1, 2):                                      # look at the two previous instructions
            if i >= distance:
                prev_op, prev_dest = sequence[i - distance][0], sequence[i - distance][1]
                if prev_dest in srcs:                                # we read what it writes
                    if forwarding:
                        need = max(need, 1 if (distance == 1 and prev_op == "LD") else 0)
                    else:
                        need = max(need, 3 - distance)               # must wait for the write-back stage
        total += need
    return total

code = [("LD", "r1", ["r0"]), ("ADD", "r2", ["r1", "r3"]), ("ADD", "r4", ["r2", "r1"]), ("SUB", "r5", ["r4", "r2"])]
print(stall_cycles(code, forwarding=False), stall_cycles(code, forwarding=True))
# 6 1
```

Without forwarding the four instructions lose 6 ticks; with forwarding only the load-use pair loses 1. Compilers and CPUs also **reorder** independent instructions to fill the gaps (**instruction scheduling**, **out-of-order execution**).

## 5. Branch prediction

Programs are full of branches (`if`, loops), so a flush on every wrong guess would be crippling. Modern CPUs **predict** each branch's direction and start fetching down that path (**speculative execution**), flushing only when wrong. Simple predictors:

- **Static:** always guess "taken" or always "not taken".
- **1-bit:** guess whatever the branch did last time.
- **2-bit saturating counter:** a counter from 0 to 3 that moves up on "taken" and down on "not taken"; guess "taken" when it is 2 or 3. It takes two surprises in a row to change its mind (**hysteresis**).

```python
def mispredicts(outcomes, predictor):
    wrong, state = 0, {"one": 1, "two": 2}.get(predictor, 0)
    for taken in outcomes:
        if predictor == "taken":
            guess = True
        elif predictor == "not_taken":
            guess = False
        elif predictor == "one":
            guess = bool(state)
        else:
            guess = state >= 2
        wrong += guess != taken
        if predictor == "one":
            state = int(taken)
        elif predictor == "two":
            state = min(3, state + 1) if taken else max(0, state - 1)
    return wrong

loop_branch = ([True] * 9 + [False]) * 50                            # a 10-iteration loop run 50 times
nested_inner = ([True] * 3 + [False]) * 100                          # an inner loop of 4, run 100 times
print({p: mispredicts(cpu.trace, p) for p in ("not_taken", "taken", "one", "two")})
# {'not_taken': 9, 'taken': 1, 'one': 1, 'two': 1}
print({p: mispredicts(loop_branch, p) for p in ("not_taken", "taken", "one", "two")})
# {'not_taken': 450, 'taken': 50, 'one': 99, 'two': 50}
print({p: mispredicts(nested_inner, p) for p in ("not_taken", "taken", "one", "two")})
# {'not_taken': 300, 'taken': 100, 'one': 199, 'two': 100}
penalty = 2
n_instr = cpu.executed
print(pipeline_cycles(n_instr, stalls=penalty * mispredicts(cpu.trace, "not_taken")), pipeline_cycles(n_instr, stalls=penalty * mispredicts(cpu.trace, "two")))
# 57 41
```

For loops, "taken" is right most of the time, so always-not-taken is the worst (450 wrong out of 500 loop branches). The 1-bit predictor is wrong twice per loop exit (at the exit, then again at the first iteration of the next run: 99 of 500 here and 199 of 400 in the short inner loop), while the 2-bit counter is wrong only once per loop exit (50 and 100). Charging 2 ticks per misprediction, our program takes 57 cycles with the worst predictor and 41 with the 2-bit one (the ideal was 39). Real predictors use long histories and neural-network-like tables and reach 95 to 99 percent accuracy, but a branch that is **unpredictable** (depends on random data) costs 10 to 20 ticks each time it is wrong. That is why a famous experiment shows the same loop running several times faster on **sorted** data than on shuffled data: with sorted data the `if (x > threshold)` branch becomes predictable.

(Security footnote: speculative execution leaves traces in the caches, which attackers exploited in the Spectre and Meltdown vulnerabilities of 2018. Performance tricks inside the CPU can become security problems.)

## 6. Beyond one core: parallelism and its limits

Clock speeds stopped rising quickly around 2005 because of heat, so manufacturers add **cores** instead (several CPUs on one chip), plus **SIMD** instructions that apply one operation to a whole vector of numbers at once (this is what NumPy uses under the hood), and specialised hardware: GPUs for graphics and machine learning, other accelerators for video, encryption and AI.

More cores only help the part of a program that can run in parallel. **Amdahl's law**: if a fraction `p` of the work can be parallelised across `n` workers, the best speed-up is `1 / ((1 - p) + p / n)`.

```python
def amdahl(parallel_fraction, workers):
    return 1 / ((1 - parallel_fraction) + parallel_fraction / workers)

print([round(amdahl(0.9, n), 2) for n in (2, 8, 64, 10**9)])
# [1.82, 4.71, 8.77, 10.0]
```

Even a program that is 90 percent parallel can never go more than 10 times faster, however many cores you add, because the serial 10 percent remains. The sequential part (and communication between cores, which must keep their caches consistent, called **cache coherence**) limits scaling; this ties directly to [concurrency and locks](../../06-operating-systems/concurrency-deadlocks/README.md) and to [the GIL](../../08-modern-python/internals/01-python-data-model-and-internals.md) in Python.

## 7. What this means for the code you write

- **Memory is the bottleneck, not arithmetic.** A cache miss costs hundreds of ticks, about as many as hundreds of additions: see [CPU caches](../computer-basics/cpu-caches-and-memory-hierarchy.md).
- **Predictable code is fast code.** Branches that follow a pattern, and loops over contiguous arrays, let the pipeline and the prefetcher work. Random, data-dependent branches and pointer chasing do not.
- **Do less work before optimising the instruction level.** Algorithms ([Big-O](../../01-complexity/big-o/README.md)) beat micro-tuning; measure with a profiler first.
- **Use vectorised libraries** (NumPy, database engines) so a whole array is processed by SIMD loops in compiled code instead of one Python bytecode at a time.
- **Understand the layers when something is strange:** an integer overflow, an endianness bug, a benchmark that changes with the data, a program that does not scale with cores.

## 8. Common mistakes

- Assuming every instruction takes the same time: a cache miss or a mispredicted branch can cost a hundred times more than an addition.
- Optimising the wrong thing: a micro-benchmark that fits in the cache and uses predictable branches says little about the real program.
- Expecting `n` cores to give an `n`-fold speed-up (Amdahl's law, memory bandwidth and synchronisation get in the way).
- Believing that "assembly is always faster": modern compilers generally produce better machine code than hand-written assembly except in narrow, carefully measured cases.
- Forgetting that the ISA differs between machines: a program built for x86 does not run on ARM without translation or recompilation.
- Treating timing measurements from one machine as universal: results depend on the CPU model, clock speed and what else is running.

## 9. Two real-world examples

**Example 1: The sorted-array mystery.** An engineer benchmarked a loop that summed only the elements above a threshold. On random data it took about 11.5 seconds; after sorting the array it took about 1.9 seconds, even though the sort itself is extra work that was not counted. The loop's `if` was unpredictable on random data (the predictor guessed wrong about half the time) and perfectly predictable on sorted data (a long run of "no", then a long run of "yes"). Rewriting the condition so the compiler used a conditional-move instruction instead of a branch removed the difference. The lesson: data order can change performance through the branch predictor.

**Example 2: Phones moving from x86 to ARM.** Apple's switch of its Macs from Intel (x86-64) to its own ARM chips in 2020 meant that every program had to run on a different instruction set. Developers recompiled their code for ARM; for programs not yet updated, a translation layer converted x86 instructions into ARM instructions on the fly. Software compiled to bytecode or run by an interpreter (Python, Java, JavaScript) needed little change because the interpreter was the only part to port. This is the practical meaning of "the ISA is the contract between software and hardware".

## 10. Practice

1. Write a program in the toy assembly that computes **6 x 7 by repeated addition** (add 6 seven times). Run it and report the result and the number of instructions executed.
2. For a program of 1,000 instructions, how many cycles does a 5-stage CPU need without pipelining and with ideal pipelining? What is the speed-up?
3. Which predictor (static not-taken, static taken, 1-bit, 2-bit) does best on a branch that alternates `taken, not taken, taken, not taken, ...`? What does that tell you about predictors?
4. What is a load-use hazard, and why does forwarding not remove it completely?
5. A program is 95 percent parallelisable. What is the speed-up on 8 cores and what is the limit with unlimited cores?
6. What is the difference between an assembler and a compiler?

<details>
<summary>Solutions</summary>

1. ```python
   mul_cpu = CPU([encode(i) for i in assemble("""
       LDI r0, 0        ; product
       LDI r1, 7        ; how many times to add
       LDI r2, 1
       LDI r3, 6        ; the number to add
   loop:
       ADD r0, r3
       SUB r1, r2
       JNZ r1, loop
       HALT
   """)]).run()
   print(mul_cpu.registers, mul_cpu.executed)
   # [42, 0, 1, 6] 26
   ```
   The product is 42 in `r0`, after 26 instructions: 4 set-up, 3 per iteration times 7, and the final `HALT`.
2. ```python
   print(5 * 1000, pipeline_cycles(1000), round(5000 / pipeline_cycles(1000), 2))
   # 5000 1004 4.98
   ```
   The longer the program, the closer the speed-up gets to the number of stages (5).
3. ```python
   alternating = [True, False] * 50
   print({p: mispredicts(alternating, p) for p in ("not_taken", "taken", "one", "two")})
   # {'not_taken': 50, 'taken': 50, 'one': 99, 'two': 50}
   ```
   The 1-bit predictor is worst: it always guesses what happened last time, which is the opposite of what happens next. No simple predictor beats 50 percent here; real CPUs keep longer histories so they can learn "the pattern is T, N, T, N". The lesson is that every predictor has patterns it cannot handle.
4. When an instruction needs a value that the immediately preceding `LD` is still fetching from memory. Forwarding can only pass a result on when it exists, and a loaded value does not exist until the memory stage finishes, which is a stage later than an ALU result, so the pipeline must insert one bubble.
5. ```python
   print(round(amdahl(0.95, 8), 2), round(amdahl(0.95, 10**9), 1))
   # 5.93 20.0
   ```
   About 5.9 times on 8 cores; the limit is `1 / 0.05 = 20` times however many cores are added.
6. An assembler translates one line of readable assembly into one machine instruction (a nearly one-to-one mapping, plus labels). A compiler translates a high-level language into machine code (or bytecode), deciding what instructions to generate, which registers to use and how to optimise.

</details>

## 11. Check yourself

1. What are the steps of the fetch-decode-execute cycle?
2. What is machine code, and how does it differ from assembly?
3. What is the program counter?
4. How does pipelining speed up a CPU, and what is the ideal speed-up?
5. Name the three kinds of pipeline hazard.
6. Why do CPUs predict branches, and what does a misprediction cost?
7. What does Amdahl's law say?
8. Why can sorted data make a loop with an `if` run faster?

<details>
<summary>Answers</summary>

1. Fetch the instruction at the program counter, decode it (work out the operation and operands), execute it, then update the program counter and repeat.
2. Machine code is the numeric form of instructions the CPU runs; assembly is the human-readable text for the same instructions, turned into machine code by an assembler.
3. A register holding the address of the next instruction to fetch; it normally increases by one and is overwritten by a jump.
4. It overlaps the stages of consecutive instructions so that, once full, one instruction completes per tick; with `k` stages the ideal speed-up is about `k`.
5. Data hazards (an instruction needs a result not yet produced), control hazards (the next instruction depends on a branch not yet resolved) and structural hazards (two instructions need the same hardware at once).
6. Waiting for the branch result would leave the pipeline idle, so the CPU guesses and continues speculatively; a wrong guess flushes the speculative work and wastes roughly the pipeline depth in ticks (10 to 20 on modern CPUs).
7. If a fraction `p` of the work can be parallelised across `n` workers, the speed-up is at most `1 / ((1 - p) + p / n)`, so the serial part limits the benefit of adding cores.
8. With sorted data the branch outcome comes in long runs, so the predictor is nearly always right; with random data it is wrong about half the time and each mistake costs a pipeline flush.

</details>

[Back to Foundations](../README.md)
