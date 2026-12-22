# GPU Computing: Exercises

These problems go with the [GPU Computing lesson](README.md). Try each one before opening its solution.

## Problems

### Threads, Blocks And Warps

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from types import SimpleNamespace
import random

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
# [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]

def blocks_for(n, threads):
    return (n + threads - 1) // threads

y2 = [1] * 10
launch(saxpy, 3, 4, 10, 2, x, y2, order=[2, 0, 1])

def racy_sum(ctx, shared, data, total):
    seen = total[0]
    yield
    total[0] = seen + data[ctx.gid]

data = list(range(1, 9))
total = [0]
launch(racy_sum, 1, 8, data, total)

def atomic_sum(ctx, shared, data, total):
    total[0] += data[ctx.gid]       # stands for atomicAdd: indivisible
    return
    yield

total = [0]
launch(atomic_sum, 1, 8, data, total)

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

def loop_stats(trips, width=8):
    spent = sum(max(trips[i:i + width]) * len(trips[i:i + width])
                for i in range(0, len(trips), width))
    return spent, round(sum(trips) / spent, 2)      # lane-slots used, useful fraction

rng = random.Random(1)
trips = [rng.randint(1, 100) for _ in range(256)]
```

</details>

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
   ```python no-run
   print(warp_cost([True] + [False] * 7, 100, 5))  # 105
   ```
6. One way:

   ```python no-run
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

### GPU Memory

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

def transactions(addresses, segment=64):
    return len({a // segment for a in addresses})

WARP = 32

def read_stride(stride, size=4):
    return [lane * stride * size for lane in range(WARP)]     # thread `lane` reads element lane*stride

for stride in (1, 2, 4, 16, 64):
    t = transactions(read_stride(stride))
    used = WARP * 4 / (t * 64)
    print(f"stride {stride:2}: {t:2} transactions, {used:.0%} of bytes used")
# stride  1:  2 transactions, 100% of bytes used
# stride  2:  4 transactions, 50% of bytes used
# stride  4:  8 transactions, 25% of bytes used
# stride 16: 32 transactions, 6% of bytes used
# stride 64: 32 transactions, 6% of bytes used

rng = random.Random(7)
scattered = [rng.randrange(0, 1_000_000) * 4 for _ in range(WARP)]

N = 1024
aos_x = [i * 16 for i in range(N)]        # each particle is 16 bytes
soa_x = [i * 4 for i in range(N)]

def warp_total(addresses):
    return sum(transactions(addresses[i:i + WARP]) for i in range(0, len(addresses), WARP))

ROWS = COLS = 256

def address(r, c):
    return (r * COLS + c) * 4

along_row = [address(0, lane) for lane in range(WARP)]
down_column = [address(lane, 0) for lane in range(WARP)]

def direct_reads(n, block):
    return 3 * n

def shared_reads(n, block):
    reads = 0
    for start in range(0, n, block):
        end = min(start + block, n)
        reads += (end - start) + (1 if start > 0 else 0) + (1 if end < n else 0)
    return reads

for block in (4, 64, 256):
    print(f"block {block:3}: direct {direct_reads(4096, block)}, shared {shared_reads(4096, block)}")
# block   4: direct 12288, shared 6142
# block  64: direct 12288, shared 4222
# block 256: direct 12288, shared 4126

LATENCY, LINK = 10e-6, 10e9          # seconds, bytes per second
CPU_RATE, GPU_RATE = 2e9, 100e9      # operations per second

def cpu_time(n, ops_per_item):
    return n * ops_per_item / CPU_RATE

def gpu_time(n, ops_per_item, bytes_per_item=8):
    copy = 2 * LATENCY + n * bytes_per_item / LINK      # there and back: 4 bytes each way
    return copy + n * ops_per_item / GPU_RATE

for ops in (1, 100):
    for n in (1_000, 1_000_000):
        c, g = cpu_time(n, ops), gpu_time(n, ops)
        print(f"ops={ops:3} n={n:>9,}: cpu {c * 1000:9.4f} ms  gpu {g * 1000:8.4f} ms  ->",
              "GPU" if g < c else "CPU")
# ops=  1 n=    1,000: cpu    0.0005 ms  gpu   0.0208 ms  -> CPU
# ops=  1 n=1,000,000: cpu    0.5000 ms  gpu   0.8300 ms  -> CPU
# ops=100 n=    1,000: cpu    0.0500 ms  gpu   0.0218 ms  -> GPU
# ops=100 n=1,000,000: cpu   50.0000 ms  gpu   1.8200 ms  -> GPU

def break_even(ops_per_item, bytes_per_item=8):
    saved_per_item = ops_per_item / CPU_RATE - ops_per_item / GPU_RATE - bytes_per_item / LINK
    if saved_per_item <= 0:
        return None
    return round(2 * LATENCY / saved_per_item)

for ops in (1, 10, 100):
    print(ops, "ops per item -> break-even n:", break_even(ops))
# 1 ops per item -> break-even n: None
# 10 ops per item -> break-even n: 4878
# 100 ops per item -> break-even n: 415

def pipeline(n, steps, keep_on_device):
    one_copy = LATENCY + n * 4 / LINK
    copies = 2 if keep_on_device else 2 * steps
    return copies * one_copy + steps * n * 10 / GPU_RATE

for keep in (False, True):
    print(keep, round(pipeline(1_000_000, 20, keep) * 1000, 2), "ms")
# False 18.4 ms
# True 2.82 ms

PEAK = 1000e9        # operations per second (made up)
BANDWIDTH = 100e9    # bytes per second (made up)

def attainable(intensity):
    return min(PEAK, BANDWIDTH * intensity) / 1e9

for name, intensity in (("add two arrays", 1 / 12), ("polynomial, degree 100", 200 / 8), ("boundary", PEAK / BANDWIDTH)):
    print(f"{name:24} {attainable(intensity):7.1f} billion ops/s")
# add two arrays               8.3 billion ops/s
# polynomial, degree 100    1000.0 billion ops/s
# boundary                  1000.0 billion ops/s
```

</details>

1. How many 64-byte transactions do 32 threads need to read consecutive 8-byte doubles, aligned?
2. A particle is 32 bytes and a kernel reads one 4-byte field per particle. For one warp, how many transactions under AoS and SoA?
3. With `shared_reads`, how many global reads for `n = 100`, `block = 50`?
4. Using section 6's rates, how long does copying 40 MB one way take?
5. A kernel does 4 operations per 16 bytes. With section 7's numbers, what rate is attainable?
6. Why can coalescing not help a kernel that reads one value per thread at random positions?

<details>
<summary>Solutions</summary>

1. `32 * 8 = 256` bytes, 4 transactions.
   ```python no-run
   print(transactions([i * 8 for i in range(WARP)]))  # 4
   ```
2. AoS: 16; SoA: 2.
   ```python no-run
   print(transactions([i * 32 for i in range(WARP)]), transactions([i * 4 for i in range(WARP)]))  # 16 2
   ```
3. 102: each block reads 50 values plus one halo value.
   ```python no-run
   print(shared_reads(100, 50))  # 102
   ```
4. `10 us + 40e6 / 10e9 s`, about 4.01 ms.
5. Intensity 0.25, so `100e9 * 0.25 = 25` billion operations per second.
6. Neighbouring threads want unrelated segments, so nearly every read is its own transaction. Reordering the data or the work is needed.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Threads, Blocks And Warps](01-a-kernel-simulator.md) · [GPU Memory](02-memory-coalescing-and-transfer.md)
