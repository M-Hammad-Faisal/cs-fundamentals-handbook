# GPU Computing

A graphics processor does the same kind of work on enormous amounts of data at once. This topic explains how its threads are organised, why memory usually decides the speed, and when using one is worth it.

## Detailed lessons

- [Threads, blocks and warps](01-a-kernel-simulator.md): a kernel simulator in Python, barriers, races, reductions, divergence
- [Memory, coalescing and transfer cost](02-memory-coalescing-and-transfer.md): memory levels, data layout, shared memory, copy costs, compute against memory limits

The rest of this page is the concept overview and quick reference.

## 1. CPU and GPU

A CPU is a few skilled chefs; a GPU is a huge line of helpers doing the same step on different plates. A CPU is built to finish one job soon (**latency**). A GPU is built to finish very many per second (**throughput**). It suits **data parallel** work: pixels, matrix arithmetic, many simulations of the same rule. It suits tangled, branching or step-by-step work badly.

## 2. The programming model

You write a **kernel** and launch it over a **grid** of **blocks** of **threads**.

```python
def kernel(i, a, x, y):
    y[i] = a * x[i] + y[i]

n, block_size = 10, 4
x, y = list(range(n)), [1] * n
blocks = (n + block_size - 1) // block_size
for b in range(blocks):                      # blocks: independent, any order
    for t in range(block_size):              # threads of a block
        i = b * block_size + t
        if i < n:
            kernel(i, 2, x, y)
print(blocks, y)
# 3 [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
```

A real GPU runs these loops' bodies in parallel. Threads in a block can share fast memory and wait for each other at a **barrier**. Blocks cannot.

## 3. SIMT and divergence

Hardware issues one instruction to a **warp** of threads (32 on NVIDIA; other vendors differ). If they disagree at an `if`, both paths run one after the other. This **divergence** costs time, not correctness.

```python
def cycles(flags, then_cost, else_cost):
    return then_cost * any(flags) + else_cost * (not all(flags))

print(cycles([True] * 8, 10, 4), cycles([True, False] * 4, 10, 4))  # 10 14
```

## 4. Shared results need care

Many threads adding to one total is a [race](../../06-operating-systems/concurrency-deadlocks/README.md). Use an **atomic** operation (correct, but threads queue) or a **reduction**: combine pairs, then pairs of pairs, so 1,024 values need 10 rounds.

```python
values = list(range(1, 17))
rounds = 0
while len(values) > 1:
    values = [values[i] + values[i + 1] for i in range(0, len(values), 2)]
    rounds += 1
print(values[0], rounds)  # 136 4
```

## 5. Memory decides

| Memory | Shared by | Character |
|--------|-----------|-----------|
| Registers | one thread | fastest |
| Shared (local) | one block | very fast, small |
| Global | all threads | large, high bandwidth, long delay |
| Host (CPU) | the CPU | reached over a comparatively slow link on separate cards |

Threads of a warp reading neighbouring addresses can be served together (**coalescing**). Stride and random access waste bandwidth. A **structure of arrays** often coalesces better than an array of structures.

### Seeing coalescing

Count how many 64-byte segments a group of 32 threads touches. The segment size is a model value; hardware differs.

```python
def segments(stride):
    return len({lane * stride * 4 // 64 for lane in range(32)})

for stride in (1, 4, 16):
    print(stride, segments(stride))
# 1 2
# 4 8
# 16 32
```

The same 32 values cost 2, 8 or 32 transactions, depending only on where they sit.

### A histogram, the shape to remember

Give each block its own counters, then merge. Little is shared while counting, so little has to queue.

```python
marks = [3, 1, 4, 1, 5, 2, 3, 3]
private = []
for start in range(0, len(marks), 4):        # one "block" per 4 marks
    counts = [0] * 6
    for m in marks[start:start + 4]:
        counts[m] += 1
    private.append(counts)
print([sum(col) for col in zip(*private)])
# [0, 2, 1, 3, 1, 1]
```

## 6. Is it worth it?

Total time is copy in, compute, copy out. Small or cheap jobs lose to the CPU. Large jobs with much arithmetic per byte, kept on the device over many steps, win. The ratio of operations to bytes (**arithmetic intensity**) tells whether the arithmetic units or memory will be the limit. The serial part of a program still caps the total speed-up (Amdahl's law).

```python
def amdahl(parallel_fraction, speedup):
    return round(1 / ((1 - parallel_fraction) + parallel_fraction / speedup), 1)

print(amdahl(0.9, 100), amdahl(0.99, 100))  # 9.2 50.3
```

## 7. Common mistakes

- Sending tiny jobs to the GPU.
- Ignoring copy time when measuring.
- Updating shared data without atomics, barriers or a reduction.
- Assuming blocks run in a particular order.
- Layouts that scatter a warp's accesses.

## 8. Where it appears

- Graphics: the shading of millions of pixels.
- Training and running neural networks, which is mostly matrix arithmetic.
- Scientific simulation, image and video processing.
- Interfaces: CUDA (NVIDIA), and OpenCL, SYCL, HIP, Metal and WebGPU among others.

## 9. Deciding, step by step

1. Is the work the same operation on many independent items? If not, stay on the CPU.
2. Is there enough work to repay starting up and copying?
3. How many operations are there per byte? Few means memory will limit you.
4. Can the data stay on the device between steps?
5. Is there a tuned library that already does it?
6. Measure the whole job, copies included, against a well-written CPU version.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [CUDA Programming Guide: programming model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html): threads, blocks, grids, 32-thread warps, SIMT
- [CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html): memory levels, coalescing, transfers and block sizes
- [CUDA Programming Guide: unified memory](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/unified-memory.html): unified memory
- [CUDA Programming Guide: floating point](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/mathematical-functions.html): floating point addition is not associative
- [HIP hardware implementation](https://rocm.docs.amd.com/projects/HIP/en/latest/understand/hardware_implementation.html): 32 or 64 thread wavefronts and latency hiding
- [HIP programming model](https://rocm.docs.amd.com/projects/HIP/en/latest/understand/programming_model.html): block and work-group terms
- [OpenCL API specification](https://registry.khronos.org/OpenCL/specs/3.0-unified/html/OpenCL_API.html): work-item, work-group, sub-group, NDRange
- [NVIDIA: Shader Execution Reordering](https://developer.nvidia.com/blog/improve-shader-performance-and-in-game-frame-rates-with-shader-execution-reordering/): regrouping ray tracing threads to reduce divergence
- [Roofline model](https://en.wikipedia.org/wiki/Roofline_model): arithmetic intensity and the two performance ceilings

Back to the [part overview](../README.md).
