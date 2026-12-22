# Code Generation: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is instruction selection? | Choosing machine instructions for IR steps |
| What is a register? | A small, very fast storage slot in the CPU |
| What is register allocation? | Mapping many values onto few registers |
| When do two values interfere? | When both are live at the same time |
| How is allocation modelled? | As colouring the interference graph |
| What is spilling? | Keeping a value in memory for lack of registers |
| What is linear scan? | A fast allocator that sweeps live intervals once |
| What is a stack machine? | A target that works on a value stack, not named registers |

## Pitfalls

- Keeping a value in a register across a jump without knowing the successor expects it there.
- Forgetting that a variable stored in memory must be written back before a block ends.
- Fusing two instructions when the intermediate value has another reader.
- Counting variables instead of overlap: 100 variables used one after another may need 3 registers.
- Treating a definition at the last use of another value as interference, which wastes registers.
- Spilling a freshly created reload register again, so the allocator never finishes (`protected` prevents it).

## Self-check

- **What is instruction selection?** Choosing machine instructions that carry out each IR instruction.
- **What is the difference between `LI` and `LOAD`?** `LI` puts a constant in a register; `LOAD` reads a named memory cell.
- **Why use virtual registers at first?** It separates choosing instructions from fitting values into the real registers.
- **Why can each block be selected on its own?** Temporaries never live beyond their block, and variables live in memory.
- **When is it safe to fuse a constant load into an add?** When the constant's register has no other reader.
- **How does a stack machine differ from a register machine?** Operands are pushed and popped implicitly instead of being named in registers.
- **What is register allocation?** Deciding which values live in which of the CPU's registers, and which go to memory.
- **What is a live interval?** The span between a value's definition and its last use.
- **What is an interference graph?** Values as nodes, with an edge between values alive at the same time.
- **Why does a clique of size 4 mean 4 registers are needed?** All four interfere pairwise, so they need four different colours.
- **What is spilling?** Storing a value in memory and reloading it when needed, because registers ran out.
- **Which value does this allocator spill, and why?** The interfering value whose last use is furthest away, since it would hold a register longest.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Instruction Selection for a Register Machine](01-instruction-selection-and-the-machine.md) · [Register Allocation and the Finished Compiler](02-register-allocation.md)
