# Exact but Clever Search: Meet in the Middle, Branch and Bound and More

**Prerequisites:** [Backtracking](../recursion-backtracking/02-backtracking.md), [binary search](../searching/01-linear-and-binary-search.md) and [dynamic programming](../dynamic-programming/01-dp-thinking-and-1d-problems.md).

## 1. In plain words

Not every hard problem needs an approximation. Sometimes you can keep the exact answer and cut the work by a huge factor. It is like looking for a matching pair of socks: you do not try every pair, you sort into two piles and match them. The catch is that the worst case stays exponential; these methods move the point where a problem becomes too big.

## 2. Meet in the middle for subset sum

**Subset sum** asks whether some subset of `n` numbers adds up to a target `T`. Brute force tries `2^n` subsets. **Meet in the middle** splits the numbers into two halves, lists all `2^(n/2)` subset sums of each half, sorts one list, and looks for a pair `(x, y)` with `x + y = T`. Instead of searching a giant haystack, you build two small ones and match them: the work drops from `2^n` to about `2^(n/2)` (times a small factor for sorting). For `n = 40`, that is about a million instead of a trillion.

```python
import random

def subset_sums(nums):
    sums = [(0, ())]
    for x in nums:
        sums += [(s + x, chosen + (x,)) for s, chosen in sums]
    return sums

def meet_in_the_middle(nums, target):
    half = len(nums) // 2
    left, right = subset_sums(nums[:half]), subset_sums(nums[half:])
    ops = len(left) + len(right)                                     # the work of building both lists
    right_by_sum = {}
    for s, chosen in right:
        right_by_sum.setdefault(s, chosen)
    for s, chosen in left:
        ops += 1                                                     # one lookup per left sum
        if target - s in right_by_sum:
            return chosen + right_by_sum[target - s], ops
    return None, ops

rng = random.Random(41)
for n in (10, 14, 16):                                               # small enough to verify by brute force
    nums = [rng.randrange(1, 1000) for _ in range(n)]
    for target in (sum(nums[::2]), sum(nums) + 1):                   # one reachable target, one impossible one
        found, ops = meet_in_the_middle(nums, target)
        brute = any(s == target for s, _ in subset_sums(nums))
        assert (found is not None) == brute
        assert found is None or sum(found) == target
print("meet in the middle agrees with brute force on 6 checks")
# meet in the middle agrees with brute force on 6 checks

n = 36
nums = [rng.randrange(10 ** 6, 10 ** 7) for _ in range(n)]
target = sum(nums[1::3])                                             # a subset that definitely exists
found, ops = meet_in_the_middle(nums, target)
print("n =", n, "| found a valid subset:", sum(found) == target, "| operations:", ops, "| brute force would try:", 2 ** n)
# n = 36 | found a valid subset: True | operations: 524449 | brute force would try: 68719476736
```

The price is memory: both lists of `2^(n/2)` sums are held at once.

## 3. Branch and bound for 0/1 knapsack

In the **0/1 knapsack** you pick items (each has a value and a weight) to maximise total value within a weight limit. Branch and bound explores the binary tree of take-it-or-leave-it decisions but **prunes** any branch that provably cannot beat the best solution found so far. The proof of "cannot beat" is a **bound**: the **fractional relaxation** lets you take part of an item, which is solvable greedily (best value per kilogram first) and always at least as good as any real 0/1 choice. If even that optimistic value cannot beat the current best, the whole subtree is skipped.

```python
def knapsack_branch_and_bound(values, weights, capacity):
    items = sorted(range(len(values)), key=lambda i: values[i] / weights[i], reverse=True)
    v = [values[i] for i in items]
    w = [weights[i] for i in items]
    n = len(items)
    best = 0
    nodes = 0

    def bound(i, value, room):                                       # optimistic value of the remaining items, fractions allowed
        for j in range(i, n):
            if w[j] <= room:
                room -= w[j]
                value += v[j]
            else:
                return value + v[j] * room / w[j]
        return value

    def explore(i, value, room):
        nonlocal best, nodes
        nodes += 1
        best = max(best, value)
        if i == n or bound(i, value, room) <= best:
            return                                                   # prune: cannot beat the best so far
        if w[i] <= room:
            explore(i + 1, value + v[i], room - w[i])                # take item i
        explore(i + 1, value, room)                                  # leave item i

    explore(0, 0, capacity)
    return best, nodes

def knapsack_dp(values, weights, capacity):
    table = [0] * (capacity + 1)
    for val, wt in zip(values, weights):
        for c in range(capacity, wt - 1, -1):
            table[c] = max(table[c], table[c - wt] + val)
    return table[capacity]

rng = random.Random(51)
for n in (15, 20, 25):
    weights = [rng.randrange(5, 40) for _ in range(n)]
    values = [w + rng.randrange(0, 15) for w in weights]             # values correlated with weights: a harder case
    capacity = sum(weights) // 2
    best, nodes = knapsack_branch_and_bound(values, weights, capacity)
    assert best == knapsack_dp(values, weights, capacity)
    print("n =", n, "| best value:", best, "| nodes explored:", nodes, "| full tree:", 2 ** (n + 1) - 1)
# n = 15 | best value: 255 | nodes explored: 27 | full tree: 65535
# n = 20 | best value: 320 | nodes explored: 92 | full tree: 2097151
# n = 25 | best value: 481 | nodes explored: 72 | full tree: 67108863
```

The answer always matches the dynamic programming result, but the search touches only a sliver of the full tree on these instances. Branch and bound has **no worst-case guarantee** (a nasty instance can force exponential work), so it is a practical tool, not a theorem. Industrial integer-programming solvers are, at heart, very sophisticated branch and bound.

## 4. Parameterised search: vertex cover of size at most k

If you only care about **small** covers, search on the cover size `k`, not on the graph size. Pick any uncovered edge `(u, v)`: every cover contains `u` or `v`. Branch on those two choices, each using up one unit of `k`. The tree has depth at most `k`, so at most `2^k` leaves, whatever the size of the graph. Algorithms of this shape are called **fixed-parameter tractable**.

```python
def cover_at_most(edges, k, counter):
    """A vertex cover with at most k vertices, or None. At most 2^k leaves."""
    counter[0] += 1
    if not edges:
        return []
    if k == 0:
        return None
    for chosen in edges[0]:
        rest = [e for e in edges if chosen not in e]
        found = cover_at_most(rest, k - 1, counter)
        if found is not None:
            return [chosen] + found
    return None

rng = random.Random(52)
hubs = list(range(6))
for n in (50, 200, 800):
    edges = [(rng.randrange(6, n), rng.choice(hubs)) for _ in range(2 * n)]   # every edge touches one of 6 hubs; the leaf is tried first
    counter = [0]
    cover = cover_at_most(edges, 6, counter)
    print("vertices", n, "| cover size", len(cover), "| search nodes", counter[0], "| limit", 2 ** 7 - 1)
# vertices 50 | cover size 6 | search nodes 127 | limit 127
# vertices 200 | cover size 6 | search nodes 127 | limit 127
# vertices 800 | cover size 6 | search nodes 127 | limit 127
```

The graph grows sixteenfold and the number of search nodes does not move. This ordering of the edges is the unlucky one (the leaf is always tried first), so the search reaches the worst case of `2^7 - 1` nodes and no more. Each node still scans the edge list, so the total time is about `2^k` times the number of edges.

## 5. Dynamic programming over subsets: Held-Karp

Brute-force TSP tries `(n-1)!` orders. But the best way to finish a tour depends only on **which cities are visited** and **where you are now**, not on the order so far. Storing one value per (set, last city) gives `O(2^n n^2)`: still exponential, but far smaller than factorial. A set is a bit mask.

```python
import math
from itertools import permutations

def held_karp(dist):
    n = len(dist)
    best = {(1, 0): 0}                                               # (visited mask, last city) -> shortest length
    for mask in range(1, 1 << n, 2):                                 # city 0 is always visited
        for last in range(n):
            if (mask, last) not in best:
                continue
            for nxt in range(n):
                if mask >> nxt & 1:
                    continue
                key = (mask | 1 << nxt, nxt)
                length = best[(mask, last)] + dist[last][nxt]
                if length < best.get(key, math.inf):
                    best[key] = length
    full = (1 << n) - 1
    return min(best[(full, last)] + dist[last][0] for last in range(1, n))

def tour_brute(dist):
    n = len(dist)
    return min(sum(dist[a][b] for a, b in zip((0,) + p, p + (0,))) for p in permutations(range(1, n)))

rng = random.Random(53)
points = [(rng.randrange(100), rng.randrange(100)) for _ in range(8)]
dist = [[round(math.dist(p, q)) for q in points] for p in points]
print(held_karp(dist), tour_brute(dist))
# 291 291
for n in (10, 15, 20):
    print(n, "cities: subsets x n^2 =", 2 ** n * n * n, "| orders =", math.factorial(n - 1))
# 10 cities: subsets x n^2 = 102400 | orders = 362880
# 15 cities: subsets x n^2 = 7372800 | orders = 87178291200
# 20 cities: subsets x n^2 = 419430400 | orders = 121645100408832000
```

## 6. Which exact method?

| Method | Helps when | Cost | Memory |
|--------|------------|------|--------|
| Meet in the middle | a choice splits into two independent halves | about `2^(n/2)` | about `2^(n/2)` |
| Branch and bound | a good optimistic bound exists | exponential in the worst case, often tiny | small |
| Parameterised search | the answer is small | about `2^k` times input size | small |
| Subset dynamic programming | the future depends only on the set used | about `2^n n^2` | about `2^n n` |
| Pseudo-polynomial DP | the numbers are small | `n` times capacity | capacity |

## 7. What changes in real systems

- Industrial integer-programming solvers are, at heart, very sophisticated branch and bound.
- Set a **time limit** and return the best solution so far together with the bound; the gap tells you how far from optimal you could be.
- A good starting solution from a heuristic makes pruning far more effective.
- Meet-in-the-middle also appears in cryptanalysis, which is why encrypting twice with two keys adds much less strength than it seems to.

## 8. Common mistakes

- Forgetting that branch and bound has no worst-case guarantee.
- Using a bound that is not truly optimistic: it prunes the optimum away and the answer is silently wrong.
- Forgetting that meet in the middle needs memory of order `2^(n/2)`.
- Calling the knapsack table "polynomial": it depends on the size of the numbers, not on how many digits they have.
- Applying subset dynamic programming to 40 items, where `2^40` states do not fit.

## 9. Two real-world examples

*Packing a small high-value shipment.* With about 30 packages and a few constraints, a planner runs an exact branch-and-bound search and stops when the proof of optimality completes, because a slightly worse load would cost real money.

*Matching a bank total.* A clerk has 36 invoices and one payment and needs the subset that adds up to it. Enumerating all subsets is hopeless, but meet in the middle handles it in a fraction of the work. More than one subset may match, so a person still confirms it.

## 10. Practice

1. Count the subsets of `[3, 1, 4, 1, 5, 9, 2, 6]` summing to 10 with meet in the middle and check by brute force.
2. Find the subset sum closest to, but not above, a target using two sorted halves and binary search.
3. Explore the knapsack of values `[60, 100, 120]`, weights `[10, 20, 30]`, capacity 50. What is the best value and how many nodes are visited?
4. Show that `cover_at_most` returns `None` for a triangle with `k = 1` and a cover with `k = 2`.
5. Remove pruning from the knapsack search and count nodes for 15 items, to measure what the bound saves.
6. Use a bit mask dynamic programme to assign 4 workers to 4 jobs at minimum total cost.

<details>
<summary>Solutions</summary>

1. Count sums on each side and pair them.

```python
from collections import Counter

nums = [3, 1, 4, 1, 5, 9, 2, 6]
left = Counter(s for s, _ in subset_sums(nums[:4]))
right = Counter(s for s, _ in subset_sums(nums[4:]))
print(sum(c * right[10 - s] for s, c in left.items()), sum(s == 10 for s, _ in subset_sums(nums)))
# 12 12
```

2. For each left sum, search the largest right sum that still fits.

```python
from bisect import bisect_right

def closest_not_above(nums, target):
    half = len(nums) // 2
    right = sorted(s for s, _ in subset_sums(nums[half:]))
    best = 0
    for s, _ in subset_sums(nums[:half]):
        i = bisect_right(right, target - s)
        if i:
            best = max(best, s + right[i - 1])
    return best

print(closest_not_above([23, 31, 29, 44, 53, 38], 100))
# 98
```

3. Call the function from section 3.

```python
print(knapsack_branch_and_bound([60, 100, 120], [10, 20, 30], 50))
# (220, 12)
```

4. A triangle needs two vertices.

```python
triangle = [(0, 1), (1, 2), (0, 2)]
print(cover_at_most(triangle, 1, [0]), cover_at_most(triangle, 2, [0]))
# None [0, 1]
```

5. Without a bound every feasible decision is explored.

```python
def nodes_without_pruning(weights, i, room):
    if i == len(weights):
        return 1
    total = 1 + nodes_without_pruning(weights, i + 1, room)
    if weights[i] <= room:
        total += nodes_without_pruning(weights, i + 1, room - weights[i])
    return total

rng = random.Random(54)
weights = [rng.randrange(5, 40) for _ in range(15)]
values = [w + rng.randrange(0, 15) for w in weights]
capacity = sum(weights) // 2
print(nodes_without_pruning(weights, 0, capacity), knapsack_branch_and_bound(values, weights, capacity)[1])
# 39746 97
```

6. The number of set bits says which worker is next.

```python
def assign(cost):
    n = len(cost)
    best = [math.inf] * (1 << n)
    best[0] = 0
    for mask in range(1 << n):
        worker = mask.bit_count()
        for job in range(n):
            if worker < n and not mask >> job & 1:
                new = mask | 1 << job
                best[new] = min(best[new], best[mask] + cost[worker][job])
    return best[-1]

print(assign([[9, 2, 7, 8], [6, 4, 3, 7], [5, 8, 1, 8], [7, 6, 9, 4]]))
# 13
```

</details>

## 11. Check yourself

1. How much work does meet in the middle do for `n` numbers?
2. What does it cost in memory?
3. What must be true of a bound for pruning to be safe?
4. Why is the fractional knapsack a valid bound?
5. Why does `cover_at_most` have at most `2^k` leaves?
6. What two things does the Held-Karp state record?
7. When is a pseudo-polynomial table a poor choice?

<details>
<summary>Answers</summary>

1. About `2^(n/2)` sums per half, plus matching, instead of `2^n` subsets.
2. The lists of half sums, about `2^(n/2)` entries.
3. It must never be worse than the true best achievable in that branch.
4. Allowing fractions only adds options, so its value is at least that of any 0/1 choice.
5. Each level branches two ways and reduces `k` by one.
6. The set of visited cities and the current city.
7. When the capacity or values are very large numbers.

</details>

[Back to Algorithms](../README.md)
