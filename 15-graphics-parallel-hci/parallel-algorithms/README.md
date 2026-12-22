# Parallel Algorithms

A parallel algorithm splits a job so that many processors can work on it at once. This page shows how to measure that, which patterns recur, and where the limits are.

## Detailed lessons

- [Work, span, map, reduce and scan](01-work-span-map-reduce-scan.md): measuring parallel algorithms with simulated rounds, and the three basic patterns
- [Parallel sorting and speed-up limits](02-parallel-sorting-and-speedup-limits.md): parallel merge sort, sorting networks, Amdahl and Gustafson

The rest of this page is the concept overview and quick reference.

## 1. The idea

One cook makes 100 sandwiches one at a time. Ten cooks can each make ten, if nobody needs the same knife. But 100 cooks cannot bake one loaf any faster. Parallel algorithms are about telling these two kinds of work apart.

The key question is: **which steps depend on the result of which others?** Steps with no dependency between them can run at the same moment.

## 2. Work and span

| Measure | Meaning |
|---------|---------|
| **Work** `W` | total number of operations |
| **Span** `S` | longest chain of dependent operations |
| **Parallelism** `W / S` | roughly the most processors that help |

With `p` processors, the time is at least `max(W / p, S)`, and a greedy schedule needs at most `W / p + S`.

```python
def sum_rounds(values):
    work = span = 0
    while len(values) > 1:
        pairs = len(values) // 2
        values = [values[2 * i] + values[2 * i + 1] for i in range(pairs)] + values[2 * pairs:]
        work, span = work + pairs, span + 1
    return values[0], work, span

print(sum_rounds(list(range(1, 17))))
# (136, 15, 4)
```

Fifteen additions, but only four rounds.

## 3. Three patterns

| Pattern | What it does | Work | Span |
|---------|--------------|------|------|
| **Map** | apply a function to each element | `n` | 1 |
| **Reduce** | combine all elements into one | `n` | `log n` |
| **Scan** | every running total | `n` | `log n` |

(These assume each function call or combine costs one step.)

```python
from itertools import accumulate

prices = [3, 1, 4, 1, 5]
print([p * 2 for p in prices])
# [6, 2, 8, 2, 10]
print(sum(prices), list(accumulate(prices)))
# 14 [3, 4, 8, 9, 14]
```

These built-ins run sequentially in Python. The point is the shape of the computation, which a parallel runtime can rearrange.

A reduce or scan may only be rearranged if the operator is **associative**, meaning the grouping does not matter.

```python
print((10 - 4) - 3, 10 - (4 - 3))
# 3 9
print((0.1 + 0.2) + 0.3 == 0.1 + (0.2 + 0.3))
# False
```

Subtraction is not associative at all, and floating point addition is only approximately so.

## 4. Data parallelism and task parallelism

- **Data parallelism:** the same operation on many pieces of data, such as every pixel of an image. It grows with the data.
- **Task parallelism:** different jobs at once, such as decoding sound while drawing. It is limited by how many jobs there are.

Graphics processors are built mainly for data parallelism. Operating system threads are often used for task parallelism.

## 5. Sorting in parallel

Merge sort's two halves can be sorted at once. If the merge stays sequential, the span is about `n` and the gain is small. Splitting the merge too, with a binary search, brings the span down to about `log^3 n`.

A **sorting network** is a fixed sequence of compare-and-swap steps that does not depend on the data.

```python
def network_sort(a, rounds):
    a = list(a)
    for r in rounds:
        for i, j in r:
            if a[i] > a[j]:
                a[i], a[j] = a[j], a[i]
    return a

print(network_sort([4, 1, 3, 2], [[(0, 1), (2, 3)], [(0, 2), (1, 3)], [(1, 2)]]))
# [1, 2, 3, 4]
```

## 6. Limits

**Amdahl's law:** for a fixed job with parallel fraction `p` on `n` processors, speed-up is `1 / ((1 - p) + p / n)`. See the [computer architecture lesson](../../00-foundations/computer-architecture/02-a-tiny-cpu-assembly-and-pipelining.md).

**Gustafson's law:** if the job grows with the machine and `p` is measured on the parallel run, the scaled speed-up is `(1 - p) + p * n`.

```python
print(round(1 / (0.1 + 0.9 / 10), 2), round(0.1 + 0.9 * 10, 2))
# 5.26 9.1
```

Other limits are communication, memory bandwidth, uneven work and the cost of creating tasks.

## 7. Common mistakes

- Assuming `p` processors give a `p`-fold speed-up.
- Using a non-associative operator in a reduce.
- Sharing a variable between workers without protection (see [concurrency and deadlocks](../../06-operating-systems/concurrency-deadlocks/README.md)).
- Splitting work into pieces so small that the overhead costs more than the work.
- Looking only at span, and not noticing the extra work.

## 8. Where you meet it

- Image and video processing, where most filters are maps.
- Database engines, which partition scans, joins and sorts across cores.
- Machine learning, where large matrix multiplications are split across many processors.
- Cluster processing frameworks built around map and reduce.

## 9. Questions to ask before parallelising

1. How much of the running time is in the part you can split?
2. Which steps need the result of an earlier step?
3. Is each piece large enough to repay the cost of handing it out?

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is work? | The total number of operations |
| What is span? | The longest chain of dependent operations |
| What bounds the time on `p` processors? | At least `max(W/p, S)`, at most `W/p + S` with greedy scheduling |
| What does map need? | Independent elements with no shared side effects |
| What does reduce need? | An associative operator |
| What is a scan? | All running totals, inclusive or exclusive |
| Why parallelise the merge in merge sort? | A sequential merge keeps the span around `n` |
| What is a sorting network? | A fixed, data-independent sequence of compare-exchanges |
| Amdahl or Gustafson? | Fixed job size, or job that grows with the machine |
| Data or task parallelism? | Same operation on many data, or different jobs at once |

## Sources

- [Analysis of parallel algorithms](https://en.wikipedia.org/wiki/Analysis_of_parallel_algorithms): work law, span law and Brent's bound
- [GPU Gems 3, chapter 39: parallel prefix sum](https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda): Hillis-Steele and Blelloch scans, compaction, radix sort
- [Associative property](https://en.wikipedia.org/wiki/Associative_property): floating point addition is not associative
- [Merge sort: parallel merge sort](https://en.wikipedia.org/wiki/Merge_sort): spans with sequential and parallel merging
- [Sorting network](https://en.wikipedia.org/wiki/Sorting_network): zero-one principle and hardware use
- [Odd-even sort](https://en.wikipedia.org/wiki/Odd%E2%80%93even_sort): relation to bubble sort and number of passes
- [Bitonic sorter](https://en.wikipedia.org/wiki/Bitonic_sorter): comparator count and depth
- [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law): fixed workload speed-up
- [Gustafson: Reevaluating Amdahl's law](http://www.johngustafson.net/pubs/pub13/amdahl.htm): scaled speed-up
- [Satish, Harris and Garland: sorting for manycore GPUs](https://doi.org/10.1109/ipdps.2009.5161005): radix and merge sort on GPUs
- [Dean and Ghemawat: MapReduce](https://www.usenix.org/legacy/event/osdi04/tech/full_papers/dean/dean_html/): map, reduce, combiners and network cost
- [False sharing](https://en.wikipedia.org/wiki/False_sharing): cache line contention
- [Python free-threading guide](https://docs.python.org/3/howto/free-threading-python.html): the global interpreter lock and free-threaded builds

Back to the [part overview](../README.md).
