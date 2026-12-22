# GPU Computing: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is a GPU good at? | The same operation over lots of data |
| What is a kernel? | A function run by many threads, each with its own index |
| Thread, block, grid? | One instance; a cooperating group; the whole launch |
| What is a warp? | Threads issued instructions together (32 on NVIDIA) |
| What is divergence? | A warp running several branch paths in turn |
| What is coalescing? | Neighbouring accesses served by few memory transactions |
| AoS or SoA? | SoA when a kernel needs only some fields |
| How to sum safely? | Atomics or, better, a reduction |
| When is the GPU not worth it? | Small data, little work per byte, heavy branching or serial code |
| What often limits speed? | Memory bandwidth and CPU-GPU transfer |

## Pitfalls

- Assuming blocks run in order, or that one block can wait for another within a launch.
- Calling a barrier inside an `if` that only some threads take: others never arrive and the kernel hangs or misbehaves.
- Updating a shared total without atomics or a reduction.
- Timing only the kernel and not the copies.
- Copying results back after every step of a loop.
- Using an array of structures when a kernel needs one field.

## Self-check

- **What is a kernel?** A function launched across many threads, each with its own index.
- **Which threads can share memory and synchronise with a barrier?** Threads of the same block.
- **What does a barrier guarantee?** No thread of the block passes it until all have reached it.
- **Why is one shared counter a poor design even when atomic?** Every thread must take turns on it, so they are serialised.
- **What does SIMT stand for and what is a warp?** Single instruction, multiple threads; a warp is a group that is issued instructions together.
- **What is divergence?** Threads of one warp taking different paths, so the paths run one after another.
- **Which memory can all threads of a block share quickly?** Shared (local) memory.
- **What is coalescing?** Serving neighbouring addresses from one warp with few memory transactions.
- **When is SoA better than AoS?** When a kernel uses only some fields of each record.
- **How should thread index relate to a row-major matrix?** Consecutive thread indices should read consecutive elements, along a row.
- **Why does latency punish many small copies?** The fixed cost is paid each time, whatever the size.
- **What is arithmetic intensity?** Operations done per byte moved to or from memory.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Threads, Blocks And Warps](01-a-kernel-simulator.md) · [GPU Memory](02-memory-coalescing-and-transfer.md)
