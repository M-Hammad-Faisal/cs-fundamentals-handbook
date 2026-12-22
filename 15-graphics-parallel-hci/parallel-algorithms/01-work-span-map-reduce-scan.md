# Work, Span, Map, Reduce And Scan

**Prerequisites:** [divide and conquer](../../03-algorithms/divide-and-conquer/01-divide-and-conquer.md), [computer architecture: pipelining and parallelism](../../00-foundations/computer-architecture/02-a-tiny-cpu-assembly-and-pipelining.md). **You will learn:** how to measure a parallel algorithm with **work** and **span**, and how the three basic patterns **map**, **reduce** and **scan** work.

## 1. In plain words

Imagine a teacher who must add up the marks on 1,024 exam sheets. Alone, she does 1,023 additions, one after another. With many helpers, everyone pairs up sheets and adds them at the same moment. Then the pairs of results are added, and so on. The number of additions is the same, but the number of *steps you have to wait for* drops from 1,023 to 10.

Those two numbers are the heart of this lesson:

| Measure | Meaning | Analogy |
|---------|---------|---------|
| **Work** (W) | total operations, added over all processors | total minutes of effort |
| **Span** (S) | longest chain of operations that must happen one after another | how long you wait with unlimited helpers |
| **Parallelism** (W / S) | roughly how many processors can be kept busy | how many helpers are useful |

Span is also called **depth** or **critical path length**.

We do not time anything here. Instead we **simulate rounds**: in one round, every operation whose inputs are ready runs at once. Counting rounds gives the span, and counting operations gives the work. The answers are exact and the same on every machine.

## 2. A round simulator

Each round below builds the next list completely from the old one. That is the rule of a synchronous parallel step: nobody sees a value written in the same round.

```python
def reduce_rounds(values, op):
    work = span = 0
    level = list(values)
    while len(level) > 1:
        nxt = [op(level[i], level[i + 1]) for i in range(0, len(level) - 1, 2)]
        work += len(nxt)
        if len(level) % 2:
            nxt.append(level[-1])
        span += 1
        level = nxt
        print("round", span, level)
    return level[0], work, span

print(reduce_rounds([3, 1, 7, 0, 4, 1, 6, 3], lambda a, b: a + b))
# round 1 [4, 7, 5, 9]
# round 2 [11, 14]
# round 3 [25]
# (25, 7, 3)
```

Eight numbers need 7 additions (work) but only 3 rounds (span). An odd element is carried over to the next round unchanged.

```python
import operator

def measure(n):
    values = list(range(n))
    work = span = 0
    while len(values) > 1:
        pairs = len(values) // 2
        values = [values[2 * i] + values[2 * i + 1] for i in range(pairs)] + values[2 * pairs:]
        work += pairs
        span += 1
    return work, span

for n in (8, 1000, 1024, 10**6):
    w, s = measure(n)
    print(n, w, s, round(w / s, 1))
# 8 7 3 2.3
# 1000 999 10 99.9
# 1024 1023 10 102.3
# 1000000 999999 20 49999.9
```

Work is always `n - 1`, the same as a plain loop, and span is `log2(n)` rounded up. An algorithm whose work matches the best sequential one is called **work-efficient**.

## 3. How many rounds with p processors?

Real machines have a limited number of processors `p`. If a round has `k` operations, it takes `ceil(k / p)` time steps. The **work law** says time cannot be below `W / p`, the **span law** says it cannot be below `S`, and a simple greedy schedule never needs more than `W / p + S` (this is **Brent's bound**).

```python
def steps_with_p(n, p):
    total, size = 0, n
    while size > 1:
        ops = size // 2
        total += -(-ops // p)
        size -= ops
    return total

W, S = 1023, 10
for p in (1, 2, 4, 16, 512, 4096):
    t = steps_with_p(1024, p)
    print(p, t, "lower", max(-(-W // p), S), "upper", round(W / p + S, 1), "speedup", round(W / t, 1))
# 1 1023 lower 1023 upper 1033.0 speedup 1.0
# 2 512 lower 512 upper 521.5 speedup 2.0
# 4 257 lower 256 upper 265.8 speedup 4.0
# 16 67 lower 64 upper 73.9 speedup 15.3
# 512 10 lower 10 upper 12.0 speedup 102.3
# 4096 10 lower 10 upper 10.2 speedup 102.3
```

Past 512 processors nothing improves: the span of 10 rounds is a wall. Doubling `p` helps a lot while `p` is far below `W / S`, and very little near it.

## 4. Map

**Map** applies the same function to every element, and no element depends on another. Work is `n` (times the cost of the function) and span is 1 round. It is the easiest pattern, often called **embarrassingly parallel**.

```python
def parallel_map(f, values, p):
    rounds = []
    for start in range(0, len(values), p):
        rounds.append([f(v) for v in values[start:start + p]])
    return [x for r in rounds for x in r], len(rounds)

print(parallel_map(lambda x: x * x, [1, 2, 3, 4, 5, 6, 7], 3))
# ([1, 4, 9, 16, 25, 36, 49], 3)
print(parallel_map(lambda x: x * x, [1, 2, 3, 4, 5, 6, 7], 7))
# ([1, 4, 9, 16, 25, 36, 49], 1)
```

A map is only safe if `f` has no shared side effects. If `f` appends to a shared list or updates a counter, the elements are no longer independent.

## 5. Reduce and the associativity rule

**Reduce** combines many values into one with a two-argument operator. A tree of pairs is valid only if the operator is **associative**: `(a op b) op c == a op (b op c)`. Sum, product, min, max and string joining are associative. Subtraction is not.

```python
def tree_reduce(values, op):
    level = list(values)
    while len(level) > 1:
        level = [op(level[i], level[i + 1]) if i + 1 < len(level) else level[i]
                 for i in range(0, len(level), 2)]
    return level[0]

def left_reduce(values, op):
    acc = values[0]
    for v in values[1:]:
        acc = op(acc, v)
    return acc

nums = [10, 3, 2, 1]
print(left_reduce(nums, operator.sub), tree_reduce(nums, operator.sub))
# 4 6
words = ["par", "all", "el", "ism"]
print(left_reduce(words, operator.add), tree_reduce(words, operator.add))
# parallelism parallelism
```

String joining is not **commutative** (`ab` differs from `ba`), yet the tree gets it right, because the tree never swaps the order. Associativity is required; commutativity is only needed if results may be combined in any order.

Floating point addition is **not exactly associative**, so a parallel sum can differ in the last digits from a sequential one:

```python
floats = [1e16, 1.0, -1e16, 1.0]
print(left_reduce(floats, operator.add), tree_reduce(floats, operator.add))
# 1.0 0.0
```

The true answer is 2. Both orders are wrong, in different ways. If results must be reproducible, fix the shape of the tree.

Some operations are not associative until you carry more information. The mean is not, but the pair `(sum, count)` is:

```python
def add_pair(a, b):
    return (a[0] + b[0], a[1] + b[1])

marks = [70, 80, 90, 60, 100]
total, count = tree_reduce([(m, 1) for m in marks], add_pair)
print(total, count, total / count)
# 400 5 80.0
```

## 6. Scan (prefix sum)

A **scan** returns every running total, not only the last one.

- **Inclusive** scan of `[3, 1, 7, 0]` is `[3, 4, 11, 11]`.
- **Exclusive** scan is `[0, 3, 4, 11]`: the total *before* each position.

It looks sequential, since each output seems to need the previous one. It is not. The **Hillis-Steele** method adds the value `1, 2, 4, ...` places to the left in each round:

```python
def scan_doubling(values):
    cur, d, work, span = list(values), 1, 0, 0
    while d < len(cur):
        cur = [cur[i] + cur[i - d] if i >= d else cur[i] for i in range(len(cur))]
        work += len(cur) - d
        span += 1
        print("offset", d, cur)
        d *= 2
    return cur, work, span

print(scan_doubling([3, 1, 7, 0, 4, 1, 6, 3]))
# offset 1 [3, 4, 8, 7, 4, 5, 7, 9]
# offset 2 [3, 4, 11, 11, 12, 12, 11, 14]
# offset 4 [3, 4, 11, 11, 15, 16, 22, 25]
# ([3, 4, 11, 11, 15, 16, 22, 25], 17, 3)
```

It takes only 3 rounds but 17 additions, where a loop takes 7. The work grows like `n log n`, so it is **not work-efficient**. **Blelloch's** method uses two passes over a balanced tree: an **up sweep** that builds partial sums (a reduce), then a **down sweep** that hands each position the total to its left.

```python
def blelloch_scan(values):
    a, n = list(values), len(values)
    assert n & (n - 1) == 0, "length must be a power of two"
    work = span = 0
    d = 1
    while d < n:                                  # up sweep
        for i in range(0, n, 2 * d):
            a[i + 2 * d - 1] += a[i + d - 1]
            work += 1
        span, d = span + 1, d * 2
    print("after up sweep  ", a)
    a[n - 1] = 0
    d = n // 2
    while d >= 1:                                 # down sweep
        for i in range(0, n, 2 * d):
            left = a[i + d - 1]
            a[i + d - 1] = a[i + 2 * d - 1]
            a[i + 2 * d - 1] += left
            work += 1
        span, d = span + 1, d // 2
    return a, work, span

print(blelloch_scan([3, 1, 7, 0, 4, 1, 6, 3]))
# after up sweep   [3, 4, 7, 11, 4, 5, 6, 25]
# ([0, 3, 4, 11, 11, 15, 16, 22], 14, 6)
```

The loops inside one level touch different cells, so each level is one parallel round. Compare the two on larger inputs (the counts follow directly from the loops):

```python
for n in (8, 1024, 2**20):
    k = n.bit_length() - 1
    print(n, "loop", (n - 1, n - 1), "doubling", (n * k - n + 1, k), "blelloch", (2 * (n - 1), 2 * k))
# 8 loop (7, 7) doubling (17, 3) blelloch (14, 6)
# 1024 loop (1023, 1023) doubling (9217, 10) blelloch (2046, 20)
# 1048576 loop (1048575, 1048575) doubling (19922945, 20) blelloch (2097150, 40)
```

Each pair is `(work, span)`. Doubling wins on rounds; Blelloch wins on total work. On a machine with few processors, work usually matters more.

## 7. What scan is for: filtering in parallel

To keep only some elements in parallel, each element must know *where to write*. That position is the exclusive scan of the keep flags.

```python
def parallel_filter(values, keep):
    flags = [1 if keep(v) else 0 for v in values]       # map
    positions, running = [], 0
    for f in flags:                                     # stands in for an exclusive scan
        positions.append(running)
        running += f
    out = [None] * running
    for v, f, pos in zip(values, flags, positions):     # map: independent writes
        if f:
            out[pos] = v
    return flags, positions, out

for row in parallel_filter([5, 12, 7, 20, 3, 18], lambda v: v % 2 == 0):
    print(row)
# [0, 1, 0, 1, 0, 1]
# [0, 0, 1, 1, 2, 2]
# [12, 20, 18]
```

The same idea underlies radix sort on graphics processors, building compact lists and allocating variable-sized output.

## 8. Data parallelism and task parallelism

| | Data parallelism | Task parallelism |
|--|-----------------|------------------|
| What differs between workers | the data | the job |
| Example | brighten every pixel | decode audio while drawing the screen |
| Scales with | size of the data | number of distinct tasks |
| Typical tools | GPUs, vector instructions, map and reduce frameworks | threads, task queues, pipelines |

Task parallelism is usually limited by how many different jobs exist. A program with three jobs cannot use 100 processors, however long it runs. Real systems often mix both: several tasks, each data parallel inside.

```python
def finish_times(tasks, deps):
    done = {}
    for name in tasks:                                  # listed in dependency order
        start = max((done[d] for d in deps.get(name, [])), default=0)
        done[name] = start + tasks[name]
    return done

tasks = {"load": 2, "audio": 3, "physics": 5, "draw": 4}
deps = {"audio": ["load"], "physics": ["load"], "draw": ["physics"]}
done = finish_times(tasks, deps)
print("work", sum(tasks.values()), "span", max(done.values()), done)
# work 14 span 11 {'load': 2, 'audio': 5, 'physics': 7, 'draw': 11}
```

The span is the longest path: load, physics, draw. Making `audio` faster would not shorten it.

## 9. What changes in real systems

- **Spawning costs something.** Libraries switch to a plain loop below a **grain size**, so tiny pieces are not sent to other processors.
- **Memory bandwidth** often limits data parallel code before the processors do.
- **False sharing:** two cores writing neighbouring values in one cache line slow each other down.
- **Python:** in the standard build of CPython, the global interpreter lock stops threads from running Python code in parallel. Processes, or the optional free-threaded build, avoid this, with their own costs.
- **Distributed map and reduce** frameworks use the same two patterns across machines, where moving data between them is usually the expensive part.

## 10. Common mistakes

- Reducing with a non-associative operator, such as subtraction or a plain average of averages.
- Expecting parallel floating point results to match sequential ones bit for bit.
- Judging an algorithm by span alone and ignoring that it does much more work.
- Letting a map write to shared state.
- Reading and writing the same array in one round, so some workers see new values and some see old ones.

## 11. Two real-world examples (illustrative)

- **Image editing (illustrative).** Raising brightness is a map over pixels. Finding the brightest pixel is a reduce with `max`. Building a table of running sums for a fast blur uses scans along rows, then columns.
- **Log analysis (illustrative).** Each machine maps its log lines to `(page, 1)` pairs, then pairs with the same page are reduced by addition. Because addition is associative, partial totals can be combined early on each machine, which cuts network traffic.

## 12. Practice

1. An algorithm has work 4,000 and span 20. What is its parallelism, and what are the lower and upper bounds on time with 50 processors?
2. Draw the reduce rounds for `[2, 9, 4, 7, 5]` with `max`.
3. Is `op(a, b) = (a + b) / 2` associative? Show with one example.
4. Compute by hand the inclusive and exclusive scans of `[5, 2, 8, 1]`.
5. Which pair would you carry to reduce a list to its largest and second largest values? Write the combine function.
6. A program has tasks `A` (4), `B` (6), `C` (3), `D` (2), where `C` needs `A`, and `D` needs both `B` and `C`. Find work and span.

<details>
<summary>Solutions</summary>

1. Parallelism `4000 / 20 = 200`. Lower bound `max(4000 / 50, 20) = 80`. Upper bound `4000 / 50 + 20 = 100`.
2. Round 1: `[9, 7, 5]` (the 5 is carried). Round 2: `[9, 5]`. Round 3: `[9]`.
3. No. With 0, 0, 4: `((0+0)/2 + 4)/2 = 2`, but `(0 + (0+4)/2)/2 = 1`.
4. Inclusive `[5, 7, 15, 16]`; exclusive `[0, 5, 7, 15]`.
5. Carry the two largest seen so far:
   ```python
   def top_two(a, b):
       return tuple(sorted(a + b, reverse=True)[:2])

   print(tree_reduce([(v,) for v in [4, 9, 1, 7, 3]], top_two))
   # (9, 7)
   ```
6. Work `4 + 6 + 3 + 2 = 15`. `C` finishes at 7, `B` at 6, so `D` starts at 7 and finishes at 9. Span 9.

</details>

## 13. Check yourself

1. What do work and span count?
2. What does it mean for a parallel algorithm to be work-efficient?
3. Why must a reduce operator be associative?
4. Why is commutativity not needed for the tree reduce shown here?
5. What is the difference between an inclusive and an exclusive scan?
6. Why does Blelloch's scan do less work than the doubling method?
7. How does a scan help a parallel filter?
8. How does task parallelism differ from data parallelism?

<details>
<summary>Answers</summary>

1. Work counts all operations; span counts the longest chain of dependent ones.
2. Its total work grows at the same rate as the best sequential algorithm's.
3. The tree groups values differently from a left-to-right loop.
4. The tree only regroups; it never swaps the left and right operands.
5. Inclusive includes the current element in its total; exclusive stops just before it.
6. It reuses partial sums stored in a tree instead of adding at almost every position in every round.
7. The exclusive scan of the keep flags gives each kept element its own output position.
8. Data parallelism does the same operation on different data; task parallelism runs different jobs.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
