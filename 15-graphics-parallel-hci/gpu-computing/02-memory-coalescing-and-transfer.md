# GPU Memory: Coalescing, Shared Memory And Transfer Cost

**Prerequisites:** [threads, blocks and warps](01-a-kernel-simulator.md), [computer architecture](../../00-foundations/computer-architecture/README.md). **You will learn:** the GPU memory levels, why the layout of data matters (coalescing), structure of arrays against array of structures, reuse through shared memory, the cost of moving data between CPU and GPU, and how to estimate whether a task is worth sending to a GPU. All counts come from simple models; all speed figures are **made-up round numbers** chosen to show the reasoning.

## 1. In plain words

Computing is like cooking and memory is like fetching ingredients. A GPU has enormous numbers of cooks, so the usual problem is not chopping but **fetching**. Good GPU code fetches in bulk, keeps what it needs close by and avoids carrying food between buildings.

| Level | Who can see it | Relative speed | Typical use |
|-------|----------------|----------------|-------------|
| Registers | one thread | fastest | working values |
| Shared (local) memory | one block | very fast, small | data reused within a block |
| Caches | varies by level | fast | automatic reuse |
| Global memory (device) | all threads | high bandwidth, long delay | the main arrays |
| Host (CPU) memory | the CPU | across a slower link | inputs and results |

Sizes and speeds differ a great deal between GPUs, so look them up for the one you use. Some systems give CPU and GPU one shared physical memory, which changes the transfer story.

## 2. Coalescing

Global memory is read in **blocks of bytes**, not one value at a time. When the 32 threads of a warp read neighbouring addresses, one or two transactions serve them all. That is **coalescing**. Scattered addresses need one transaction each.

Our model: a transaction moves an aligned segment of 64 bytes. Real sizes vary by hardware.

```python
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
```

With stride 1 everything fetched is used. From stride 16 on, each thread drags in a whole segment to use 4 bytes. Random access behaves about as badly:

```python
import random

rng = random.Random(7)
scattered = [rng.randrange(0, 1_000_000) * 4 for _ in range(WARP)]
print(transactions(scattered))  # 32
```

Alignment matters too: starting an array 4 bytes off makes one run of 32 floats straddle three segments instead of two.

```python
print(transactions(read_stride(1)), transactions([a + 4 for a in read_stride(1)]))  # 2 3
```

## 3. Structure of arrays

Suppose a particle has `x, y, z, mass`, and a kernel updates only `x`.

```text
array of structures (AoS):  x y z m | x y z m | x y z m | ...
structure of arrays (SoA):  x x x x ... | y y y y ... | z z z z ... | m m m m ...
```

```python
N = 1024
aos_x = [i * 16 for i in range(N)]        # each particle is 16 bytes
soa_x = [i * 4 for i in range(N)]

def warp_total(addresses):
    return sum(transactions(addresses[i:i + WARP]) for i in range(0, len(addresses), WARP))

print("AoS:", warp_total(aos_x), " SoA:", warp_total(soa_x))  # AoS: 256  SoA: 64
```

SoA uses a quarter of the transactions. If the kernel used all four fields, AoS would be fine, because nothing fetched would be wasted. Choose the layout from the access pattern.

## 4. Row order in a matrix

A matrix stored row by row puts neighbours in a row next to each other. A warp walking **along a row** coalesces; walking **down a column** does not.

```python
ROWS = COLS = 256

def address(r, c):
    return (r * COLS + c) * 4

along_row = [address(0, lane) for lane in range(WARP)]
down_column = [address(lane, 0) for lane in range(WARP)]
print(transactions(along_row), transactions(down_column))  # 2 32
```

So map the fastest-changing thread index to the fastest-changing array index.

## 5. Reusing data in shared memory

A 3-point average reads each value's two neighbours. Done directly, most values are fetched three times. If a block first copies its slice (plus one "halo" value on each side) into shared memory, each value is read from global memory about once.

```python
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
```

(The direct count ignores the two edge elements and any hardware cache.) Small blocks pay more halo per useful element. The kernel is not run here:

```cpp
__shared__ float s[BLOCK + 2];
int i = blockIdx.x * BLOCK + threadIdx.x;
s[threadIdx.x + 1] = in[i];
if (threadIdx.x == 0)         s[0] = in[i > 0 ? i - 1 : i];
if (threadIdx.x == BLOCK - 1) s[BLOCK + 1] = in[i + 1 < n ? i + 1 : i];
__syncthreads();              // wait until the slice is loaded
out[i] = (s[threadIdx.x] + s[threadIdx.x + 1] + s[threadIdx.x + 2]) / 3.0f;
```

(Assumes `n` is a multiple of `BLOCK`.)

## 6. The transfer cost

With a separate graphics card, data goes across a link (such as PCI Express) before and after computing. A simple model:

```text
time = fixed latency + bytes / bandwidth
```

The figures below are **invented for illustration**: a 10 microsecond latency, 10 GB per second link, a CPU doing 2 billion simple operations per second and a GPU doing 100 billion.

```python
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
```

Two lessons. **Small jobs stay on the CPU**, because the fixed costs dominate. **Cheap work per item may never pay off**: if the CPU handles an item faster than the link can carry it, no GPU speed helps.

```python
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
```

So keep data on the device across several steps instead of copying back and forth.

```python
def pipeline(n, steps, keep_on_device):
    one_copy = LATENCY + n * 4 / LINK
    copies = 2 if keep_on_device else 2 * steps
    return copies * one_copy + steps * n * 10 / GPU_RATE

for keep in (False, True):
    print(keep, round(pipeline(1_000_000, 20, keep) * 1000, 2), "ms")
# False 18.4 ms
# True 2.82 ms
```

## 7. Compute-bound or memory-bound?

**Arithmetic intensity** is operations per byte read or written. The attainable rate is capped both by the arithmetic units and by memory (this idea is known as the roofline model):

```python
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

Adding two float arrays does 1 operation per 12 bytes (two reads and a write), so memory limits it to under 1% of this imaginary peak. Buying more arithmetic would not help; touching fewer bytes would.

## 8. What changes in real systems

- Caches and the memory controller blur the simple transaction counts. Profile with the vendor's tools.
- Copies can overlap with computation if the program uses asynchronous transfers and streams.
- Unified memory hides copies from the source code; the data still has to move on separate-memory systems.
- Half-precision and other compact types cut bytes, at the price of accuracy.

## 9. Common mistakes

- Timing only the kernel and not the copies.
- Copying results back after every step of a loop.
- Using an array of structures when a kernel needs one field.
- Walking down columns of a row-major matrix.
- Assuming that more threads fix a memory-bound kernel.
- Comparing an optimised GPU program against an unoptimised single-threaded CPU one.

## 10. Two real-world examples (illustrative)

### Example 1: A slower "accelerated" filter
A developer moves a tiny per-row adjustment to the GPU and makes it slower: each row is copied separately, so latency dominates. Sending the whole image once, doing several filters there, and copying back once reverses the result.

### Example 2: A particle simulation
Particles are stored as objects with a dozen fields, while the hottest kernel uses position only. Splitting positions into their own arrays reduces wasted traffic without changing the physics.

## 11. Practice

1. How many 64-byte transactions do 32 threads need to read consecutive 8-byte doubles, aligned?
2. A particle is 32 bytes and a kernel reads one 4-byte field per particle. For one warp, how many transactions under AoS and SoA?
3. With `shared_reads`, how many global reads for `n = 100`, `block = 50`?
4. Using section 6's rates, how long does copying 40 MB one way take?
5. A kernel does 4 operations per 16 bytes. With section 7's numbers, what rate is attainable?
6. Why can coalescing not help a kernel that reads one value per thread at random positions?

<details>
<summary>Solutions</summary>

1. `32 * 8 = 256` bytes, 4 transactions.
   ```python
   print(transactions([i * 8 for i in range(WARP)]))  # 4
   ```
2. AoS: 16; SoA: 2.
   ```python
   print(transactions([i * 32 for i in range(WARP)]), transactions([i * 4 for i in range(WARP)]))  # 16 2
   ```
3. 102: each block reads 50 values plus one halo value.
   ```python
   print(shared_reads(100, 50))  # 102
   ```
4. `10 us + 40e6 / 10e9 s`, about 4.01 ms.
5. Intensity 0.25, so `100e9 * 0.25 = 25` billion operations per second.
6. Neighbouring threads want unrelated segments, so nearly every read is its own transaction. Reordering the data or the work is needed.

</details>

## 12. Check yourself

1. Which memory can all threads of a block share quickly?
2. What is coalescing?
3. When is SoA better than AoS?
4. How should thread index relate to a row-major matrix?
5. Why does latency punish many small copies?
6. What is arithmetic intensity?
7. Why might a fast GPU not help an array addition?
8. What is a halo?

<details>
<summary>Answers</summary>

1. Shared (local) memory.
2. Serving neighbouring addresses from one warp with few memory transactions.
3. When a kernel uses only some fields of each record.
4. Consecutive thread indices should read consecutive elements, along a row.
5. The fixed cost is paid each time, whatever the size.
6. Operations done per byte moved to or from memory.
7. It is limited by memory bandwidth and by the transfer, not by arithmetic.
8. Extra neighbouring values loaded so the edges of a block can be computed.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
