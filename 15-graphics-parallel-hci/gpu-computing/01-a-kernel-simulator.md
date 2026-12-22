# Threads, Blocks And Warps: A Kernel Simulator In Python

**Prerequisites:** [computer architecture](../../00-foundations/computer-architecture/README.md), [race conditions and synchronisation](../../06-operating-systems/concurrency-deadlocks/01-race-conditions-and-synchronization.md). **You will learn:** how a CPU and a GPU differ, what a kernel is, how threads are grouped into blocks and grids, barriers and shared memory, race conditions and reductions, and how SIMT execution handles `if` and loops. No GPU is needed: we simulate the model in plain Python. The simulator shows **behaviour**, not speed.

## 1. In plain words

A CPU is like a few expert cooks: each can handle any recipe, jump between tasks and make quick decisions. A GPU is like a huge school canteen line: thousands of helpers doing the **same simple step** on different plates at once. The line wins when there are many plates and the steps match. It loses when each plate needs its own unusual recipe.

| | CPU | GPU |
|--|-----|-----|
| Cores | a few to a few hundred, powerful | thousands of simple arithmetic units |
| Goal | finish **one** task quickly (low latency) | finish **very many** tasks per second (throughput) |
| Chip area spent on | caches, branch prediction, out-of-order logic | arithmetic units and memory bandwidth |
| Good at | branching logic, serial code | the same operation over large data |
| Waiting for memory | hidden by caches and prediction | hidden by switching to other groups of threads |

## 2. Kernels, threads, blocks, grids

A **kernel** is a function that many threads run, each with its own index. You launch a **grid** made of **blocks**, each made of **threads**. A thread finds its data using its position:

```text
global index = block index * threads per block + thread index
```

| NVIDIA CUDA name | OpenCL name | Meaning |
|------------------|-------------|---------|
| thread | work-item | one instance of the kernel |
| block | work-group | threads that can share memory and synchronise |
| grid | NDRange | all blocks of one launch |
| warp | sub-group (wavefront on AMD) | threads that execute together |

In real CUDA (C++, not run here):

```cpp
__global__ void saxpy(int n, float a, const float* x, float* y) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) y[i] = a * x[i] + y[i];
}
// launch: saxpy<<<blocks, 256>>>(n, 2.0f, x, y);
```

Blocks run in **no guaranteed order**, so they must be independent.

## 3. A simulator

A kernel is written as a Python **generator**. A `yield` is a **barrier**: every thread in the block must reach it before any continues. Each block has its own `shared` list.

```python
from types import SimpleNamespace

def launch(kernel, blocks, threads, *args, shared_size=0, order=None):
    """Run a generator kernel. Returns the number of barrier phases used."""
    phases = 0
    for b in (order if order is not None else range(blocks)):
        shared = [0] * shared_size
        live = [kernel(SimpleNamespace(block=b, thread=t, size=threads,
                                       gid=b * threads + t), shared, *args)
                for t in range(threads)]
        while live:
            phases += 1
            still = []
            for g in live:
                try:
                    next(g)
                    still.append(g)
                except StopIteration:
                    pass
            live = still
    return phases

def saxpy(ctx, shared, n, a, x, y):
    if ctx.gid < n:
        y[ctx.gid] = a * x[ctx.gid] + y[ctx.gid]
    return
    yield            # never reached: makes this function a generator

x = list(range(10))
y = [1] * 10
launch(saxpy, 3, 4, 10, 2, x, y)
print(y)
# [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
```

Three blocks of four threads give 12 threads for 10 items; the `if` stops the last two. The number of blocks is the ceiling of `n / threads`:

```python
def blocks_for(n, threads):
    return (n + threads - 1) // threads

print(blocks_for(10, 4), blocks_for(1_000_000, 256))  # 3 3907
```

Because blocks are independent, any order gives the same answer:

```python
y2 = [1] * 10
launch(saxpy, 3, 4, 10, 2, x, y2, order=[2, 0, 1])
print(y2 == y)  # True
```

## 4. Races, atomics and barriers

Let every thread add its number to one total. Reading and writing are two steps, and other threads can slip in between. Here a `yield` stands for "something else happens now".

```python
def racy_sum(ctx, shared, data, total):
    seen = total[0]
    yield
    total[0] = seen + data[ctx.gid]

data = list(range(1, 9))
total = [0]
launch(racy_sum, 1, 8, data, total)
print("racy:", total[0], "expected:", sum(data))  # racy: 8 expected: 36
```

All eight threads read 0, then each overwrote the others; the last write wins. On real hardware the wrong answer is not even repeatable.

An **atomic** operation does the read, add and write as one step:

```python
def atomic_sum(ctx, shared, data, total):
    total[0] += data[ctx.gid]       # stands for atomicAdd: indivisible
    return
    yield

total = [0]
launch(atomic_sum, 1, 8, data, total)
print(total[0])  # 36
```

Correct, but all threads queue for one location. A faster shape is a **tree reduction** in shared memory: pairs add, then pairs of pairs, with a barrier between rounds.

```python
def block_reduce(ctx, shared, data, out):
    shared[ctx.thread] = data[ctx.gid] if ctx.gid < len(data) else 0
    yield                                   # everyone has loaded
    step = ctx.size // 2
    while step:
        if ctx.thread < step:
            shared[ctx.thread] += shared[ctx.thread + step]
        yield                               # round finished
        step //= 2
    if ctx.thread == 0:
        out[ctx.block] = shared[0]

data = list(range(1, 33))
partial = [0] * 4
phases = launch(block_reduce, 4, 8, data, partial, shared_size=8)
print(partial, sum(partial), "phases:", phases)  # [36, 100, 164, 228] 528 phases: 20
```

Each block of 8 needs 3 rounds instead of 7 additions in a chain. The block size here must be a power of two. The partial sums are then added in a second, smaller launch (or on the CPU). See what happens without the barriers:

```python
def no_barrier(ctx, shared, data, out):
    step = ctx.size // 2
    shared[ctx.thread] = data[ctx.gid]
    while step:
        if ctx.thread < step:
            shared[ctx.thread] += shared[ctx.thread + step]
        step //= 2
    if ctx.thread == 0:
        out[0] = shared[0]
    return
    yield

out = [0]
launch(no_barrier, 1, 8, list(range(1, 9)), out, shared_size=8)
print(out[0])  # 1
```

Thread 0 ran all its rounds before the other threads had even loaded their values. Barriers are not decoration.

## 5. SIMT: one instruction, many threads

A GPU issues one instruction for a whole **warp** (32 threads on NVIDIA hardware; AMD uses wavefronts of 32 or 64). This is **SIMT**, single instruction, multiple threads. When threads in a warp disagree at an `if`, the warp runs **both paths one after the other**, switching off the threads that did not take the current one. This is **divergence**.

```python
def warp_cost(takes_if, if_cost, else_cost):
    cost = 0
    if any(takes_if):
        cost += if_cost
    if not all(takes_if):
        cost += else_cost
    return cost

def total_cost(flags, width=8, if_cost=10, else_cost=4):
    return sum(warp_cost(flags[i:i + width], if_cost, else_cost)
               for i in range(0, len(flags), width))

def lane_picture(flags):
    return "".join("I" if f else "." for f in flags)

mixed = [i % 2 == 0 for i in range(32)]
grouped = sorted(mixed, reverse=True)
for name, flags in (("mixed", mixed), ("grouped", grouped)):
    print(f"{name:8}", lane_picture(flags), total_cost(flags))
# mixed    I.I.I.I.I.I.I.I.I.I.I.I.I.I.I.I. 56
# grouped  IIIIIIIIIIIIIIII................ 28
```

The warp width is 8 here to keep the picture small. Both rows contain the same work, 16 threads taking each path. Grouped data lets every warp follow one path, so the cost halves. Divergence never changes the answer, only the time.

**Loops** diverge too: the warp keeps going until its slowest thread finishes.

```python
import random

def loop_stats(trips, width=8):
    spent = sum(max(trips[i:i + width]) * len(trips[i:i + width])
                for i in range(0, len(trips), width))
    return spent, round(sum(trips) / spent, 2)      # lane-slots used, useful fraction

rng = random.Random(1)
trips = [rng.randint(1, 100) for _ in range(256)]
print("random order:", loop_stats(trips))  # random order: (23232, 0.58)
print("sorted      :", loop_stats(sorted(trips)))  # sorted      : (13760, 0.97)
```

Sorting work by length is a common trick (ray tracing renderers, for example, regroup rays). Sorting itself costs time, so it must pay for itself.

## 6. Choosing block size

- Often a multiple of the warp width, such as 64, 128 or 256, to avoid part-filled warps.
- Shared memory and registers per block are limited; bigger blocks may mean fewer resident blocks.
- Threads that do nothing (the `if (i < n)` guard) are cheap but not free.

## 7. What changes in real systems

- The hardware runs many warps per core and switches away from one that is waiting for memory, so launching far more threads than arithmetic units is normal and useful.
- Modern GPUs can schedule diverged threads more flexibly than this model, but divergent code still costs efficiency. Check the vendor's current programming guide.
- Floating-point sums depend on the order of addition, so a parallel reduction can differ slightly from a serial loop.
- Libraries (for linear algebra and reductions) are usually better tuned than hand-written kernels.

## 8. Common mistakes

- Assuming blocks run in order, or that one block can wait for another within a launch.
- Calling a barrier inside an `if` that only some threads take: others never arrive and the kernel hangs or misbehaves.
- Updating a shared total without atomics or a reduction.
- Forgetting the bounds guard when `n` is not a multiple of the block size.
- Judging speed from a simulator like this one.

## 9. Two real-world examples (illustrative)

### Example 1: Brightening a photo
Each pixel is independent, needs the same arithmetic and reads neighbouring memory in order. One thread per pixel is a near-ideal GPU job, if the image is large enough to repay the copying ([next lesson](02-memory-coalescing-and-transfer.md)).

### Example 2: A histogram of exam marks
Many threads want to increment the same ten counters. Plain increments lose counts; one atomic per item is correct but contended. The usual answer is a private histogram per block, merged at the end.

## 10. Practice

1. What is the global index of thread 5 in block 3 with 64 threads per block?
2. How many blocks of 128 are needed for 1,000 items, and how many threads are idle?
3. Why can the racy sum end with the value 8?
4. How many barrier-separated addition rounds does a block of 64 need for a tree reduction?
5. A warp of 8 has one thread taking a 100-cycle path and seven taking a 5-cycle path. What does the warp cost?
6. Write a kernel `count_even` that counts even numbers with an atomic-style update.

<details>
<summary>Solutions</summary>

1. `3 * 64 + 5 = 197`.
2. `ceil(1000 / 128) = 8` blocks, 1024 threads, 24 idle.
3. All threads read 0 before any wrote; the last writer stored `0 + 8`.
4. 6, because 64 is 2 to the power 6.
5. `100 + 5 = 105` cycles: both paths run.
   ```python
   print(warp_cost([True] + [False] * 7, 100, 5))  # 105
   ```
6. One way:

   ```python
   def count_even(ctx, shared, data, count):
       if ctx.gid < len(data) and data[ctx.gid] % 2 == 0:
           count[0] += 1
       return
       yield

   count = [0]
   launch(count_even, 4, 8, list(range(30)), count)
   print(count[0])  # 15
   ```

</details>

## 11. Check yourself

1. What is a kernel?
2. Which threads can share memory and synchronise with a barrier?
3. What does a barrier guarantee?
4. Why is one shared counter a poor design even when atomic?
5. What does SIMT stand for and what is a warp?
6. What is divergence?
7. Why does a loop with uneven trip counts waste time?

<details>
<summary>Answers</summary>

1. A function launched across many threads, each with its own index.
2. Threads of the same block.
3. No thread of the block passes it until all have reached it.
4. Every thread must take turns on it, so they are serialised.
5. Single instruction, multiple threads; a warp is a group that is issued instructions together.
6. Threads of one warp taking different paths, so the paths run one after another.
7. Finished threads stay idle until the slowest one in the warp is done.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
