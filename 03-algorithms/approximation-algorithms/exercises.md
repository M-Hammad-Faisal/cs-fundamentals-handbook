# Approximation and Clever Exact Algorithms: Exercises

These problems go with the [Approximation and Clever Exact Algorithms lesson](README.md). Try each one before opening its solution.

## Problems

### Approximation Algorithms

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random
import math
from itertools import combinations
import heapq
from itertools import product

def vertex_cover_2approx(edges):
    covered, cover = set(), set()
    for u, v in edges:
        if u not in covered and v not in covered:                    # an edge of the matching: take both ends
            cover |= {u, v}
            covered |= {u, v}
    return cover

def brute_force_vertex_cover(n, edges):
    for size in range(n + 1):
        for subset in combinations(range(n), size):
            chosen = set(subset)
            if all(u in chosen or v in chosen for u, v in edges):
                return size

def greedy_set_cover(universe, sets):
    uncovered, chosen = set(universe), []
    while uncovered:
        best = max(range(len(sets)), key=lambda i: len(sets[i] & uncovered))
        chosen.append(best)
        uncovered -= sets[best]
    return chosen

def brute_force_set_cover(universe, sets):
    for size in range(1, len(sets) + 1):
        for subset in combinations(range(len(sets)), size):
            if set().union(*(sets[i] for i in subset)) >= set(universe):
                return size

rng = random.Random(31)
worst_vc = 0.0
for _ in range(200):
    n = 8
    edges = [e for e in combinations(range(n), 2) if rng.random() < 0.3]
    if not edges:
        continue
    cover = vertex_cover_2approx(edges)
    assert all(u in cover or v in cover for u, v in edges)           # it really is a cover
    worst_vc = max(worst_vc, len(cover) / brute_force_vertex_cover(n, edges))
# vertex cover: worst ratio over 200 random graphs = 2.0

worst_sc, universe = 0.0, range(12)
for _ in range(300):
    sets = [set(rng.sample(universe, rng.randint(2, 6))) for _ in range(8)]
    leftover = set(universe) - set().union(*sets)
    sets += [{x} for x in leftover]                                  # make sure a cover exists
    greedy = greedy_set_cover(universe, sets)
    assert set().union(*(sets[i] for i in greedy)) == set(universe)
    worst_sc = max(worst_sc, len(greedy) / brute_force_set_cover(universe, sets))
# set cover: worst ratio over 300 random instances = 1.333 | harmonic bound H(6) = 2.45

def euclid(p, q):
    return math.dist(p, q)

def mst_preorder_tour(points):
    n = len(points)
    in_tree, parent = {0}, {}
    best = {i: (euclid(points[0], points[i]), 0) for i in range(1, n)}
    children = {i: [] for i in range(n)}
    while len(in_tree) < n:                                          # Prim's algorithm
        v = min(best, key=lambda i: best[i][0])
        children[best[v][1]].append(v)
        in_tree.add(v)
        del best[v]
        for i in best:
            d = euclid(points[v], points[i])
            if d < best[i][0]:
                best[i] = (d, v)
    tour, stack = [], [0]
    while stack:                                                     # preorder walk of the tree
        v = stack.pop()
        tour.append(v)
        stack.extend(reversed(children[v]))
    return tour

def tour_length(points, tour):
    return sum(euclid(points[tour[i]], points[tour[(i + 1) % len(tour)]]) for i in range(len(tour)))

def brute_force_tsp(points):
    from itertools import permutations
    n = len(points)
    return min(tour_length(points, (0,) + p) for p in permutations(range(1, n)))

worst_tsp = 0.0
for _ in range(40):
    pts = [(rng.random(), rng.random()) for _ in range(8)]
    approx = tour_length(pts, mst_preorder_tour(pts))
    worst_tsp = max(worst_tsp, approx / brute_force_tsp(pts))
# metric TSP: worst ratio over 40 random instances = 1.397

def list_schedule(jobs, m):
    loads = [0] * m                                                  # a heap of machine loads
    for job in jobs:
        heapq.heappush(loads, heapq.heappop(loads) + job)
    return max(loads)

def lpt(jobs, m):
    return list_schedule(sorted(jobs, reverse=True), m)

def best_makespan(jobs, m):
    best = sum(jobs)
    for assignment in product(range(m), repeat=len(jobs)):
        loads = [0] * m
        for job, machine in zip(jobs, assignment):
            loads[machine] += job
        best = min(best, max(loads))
    return best

for m in (2, 3, 4):
    bad = [1] * (m * (m - 1)) + [m]                                  # many small jobs, then one long one
    print(m, "machines: list", list_schedule(bad, m), "| LPT", lpt(bad, m), "| optimal", m)
# 2 machines: list 3 | LPT 2 | optimal 2
# 3 machines: list 5 | LPT 3 | optimal 3
# 4 machines: list 7 | LPT 4 | optimal 4

rng = random.Random(32)
worst_list = worst_lpt = 0.0
for _ in range(200):
    jobs = [rng.randint(1, 20) for _ in range(8)]
    opt = best_makespan(jobs, 3)
    worst_list = max(worst_list, list_schedule(jobs, 3) / opt)
    worst_lpt = max(worst_lpt, lpt(jobs, 3) / opt)
# worst observed: list 1.435 bound 1.667 | LPT 1.143 bound 1.222

def knapsack_by_value(values, weights, capacity):
    """Exact: lightest weight for each total value. Returns the chosen item indices."""
    best = {0: (0, ())}
    for i, (v, w) in enumerate(zip(values, weights)):
        for total, (weight, chosen) in list(best.items()):
            new = (weight + w, chosen + (i,))
            if new[0] <= capacity and (total + v not in best or new[0] < best[total + v][0]):
                best[total + v] = new
    return best[max(best)][1]

def knapsack_fptas(values, weights, capacity, epsilon):
    step = epsilon * max(values) / len(values)
    chosen = knapsack_by_value([int(v / step) for v in values], weights, capacity)
    return sum(values[i] for i in chosen)

rng = random.Random(33)
weights = [rng.randrange(1_000, 2_000) for _ in range(16)]
values = [10 * w + rng.randrange(1_000) for w in weights]            # value roughly follows weight: a harder case
capacity = sum(weights) // 2
optimum = sum(values[i] for i in knapsack_by_value(values, weights, capacity))
# optimum 133262
for epsilon in (0.9, 0.5, 0.1, 0.01):
    got = knapsack_fptas(values, weights, capacity, epsilon)
    print(epsilon, got, round(got / optimum, 4), got >= (1 - epsilon) * optimum)
# 0.9 132546 0.9946 True
# 0.5 133232 0.9998 True
# 0.1 133232 0.9998 True
# 0.01 133262 1.0 True
```

</details>

1. Build a path graph `0-1-2-3` and show that the vertex-cover 2-approximation can return exactly twice the optimum.
2. Show a set cover instance where greedy picks 3 sets although 2 suffice.
3. On a star graph with centre 0 and 6 leaves, what do the matching algorithm and the optimum return?
4. Find the makespan from list scheduling and LPT for jobs `[3, 3, 2, 2, 2]` on 2 machines, and the optimum.
5. Show that the MST weight is a lower bound on the optimal tour for one random set of 8 points.
6. Add a 2-opt improvement to the tree tour and measure the average ratio before and after on 20 random instances.

<details>
<summary>Solutions</summary>

1. The algorithm takes edge `(0, 1)`, skips `(1, 2)`, then takes `(2, 3)`. The optimum is `{1, 2}`.

```python no-run
path = [(0, 1), (1, 2), (2, 3)]
print(len(vertex_cover_2approx(path)), brute_force_vertex_cover(4, path))
# 4 2
```

2. Offer two halves and one tempting larger set.

```python no-run
trap = [{1, 2, 3, 4}, {1, 2, 5}, {3, 4, 6}]
universe6 = {1, 2, 3, 4, 5, 6}
print(len(greedy_set_cover(universe6, trap)), brute_force_set_cover(universe6, trap))
# 3 2
```

3. One matching edge gives 2 vertices; the centre alone covers everything.

```python no-run
star = [(0, leaf) for leaf in range(1, 7)]
print(len(vertex_cover_2approx(star)), brute_force_vertex_cover(7, star))
# 2 1
```

4. LPT puts the two 3s on different machines and then spreads the 2s.

```python no-run
jobs = [3, 3, 2, 2, 2]
print(list_schedule(jobs, 2), lpt(jobs, 2), best_makespan(jobs, 2))
# 7 7 6
```

Here both greedy methods give 7 while 6 is possible: `{3, 3}` and `{2, 2, 2}`.

5. Sum the tree edges and compare with brute force.

```python no-run
def mst_weight(points):
    reached, total = {0}, 0.0
    while len(reached) < len(points):
        d, v = min((euclid(points[u], points[v]), v) for u in reached for v in range(len(points)) if v not in reached)
        reached.add(v)
        total += d
    return total

rng = random.Random(34)
pts = [(rng.random(), rng.random()) for _ in range(8)]
print(mst_weight(pts) <= brute_force_tsp(pts))
# True
```

6. Reverse a segment of the tour whenever that shortens it.

```python no-run
def two_opt(points, tour):
    improved = True
    while improved:
        improved = False
        for i in range(1, len(tour) - 1):
            for j in range(i + 1, len(tour)):
                candidate = tour[:i] + tour[i:j + 1][::-1] + tour[j + 1:]
                if tour_length(points, candidate) < tour_length(points, tour) - 1e-12:
                    tour, improved = candidate, True
    return tour

before, after = [], []
rng = random.Random(35)
for _ in range(20):
    pts = [(rng.random(), rng.random()) for _ in range(8)]
    best = brute_force_tsp(pts)
    tour = mst_preorder_tour(pts)
    before.append(tour_length(pts, tour) / best)
    after.append(tour_length(pts, two_opt(pts, tour)) / best)
print(round(sum(before) / 20, 3), round(sum(after) / 20, 3))
# 1.066 1.0
```

</details>

### Exact but Clever Search

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random
import math
from itertools import permutations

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
# meet in the middle agrees with brute force on 6 checks

n = 36
nums = [rng.randrange(10 ** 6, 10 ** 7) for _ in range(n)]
target = sum(nums[1::3])                                             # a subset that definitely exists
found, ops = meet_in_the_middle(nums, target)
# n = 36 | found a valid subset: True | operations: 524449 | brute force would try: 68719476736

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
# 291 291
for n in (10, 15, 20):
    print(n, "cities: subsets x n^2 =", 2 ** n * n * n, "| orders =", math.factorial(n - 1))
# 10 cities: subsets x n^2 = 102400 | orders = 362880
# 15 cities: subsets x n^2 = 7372800 | orders = 87178291200
# 20 cities: subsets x n^2 = 419430400 | orders = 121645100408832000
```

</details>

1. Count the subsets of `[3, 1, 4, 1, 5, 9, 2, 6]` summing to 10 with meet in the middle and check by brute force.
2. Find the subset sum closest to, but not above, a target using two sorted halves and binary search.
3. Explore the knapsack of values `[60, 100, 120]`, weights `[10, 20, 30]`, capacity 50. What is the best value and how many nodes are visited?
4. Show that `cover_at_most` returns `None` for a triangle with `k = 1` and a cover with `k = 2`.
5. Remove pruning from the knapsack search and count nodes for 15 items, to measure what the bound saves.
6. Use a bit mask dynamic programme to assign 4 workers to 4 jobs at minimum total cost.

<details>
<summary>Solutions</summary>

1. Count sums on each side and pair them.

```python no-run
from collections import Counter

nums = [3, 1, 4, 1, 5, 9, 2, 6]
left = Counter(s for s, _ in subset_sums(nums[:4]))
right = Counter(s for s, _ in subset_sums(nums[4:]))
print(sum(c * right[10 - s] for s, c in left.items()), sum(s == 10 for s, _ in subset_sums(nums)))
# 12 12
```

2. For each left sum, search the largest right sum that still fits.

```python no-run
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

```python no-run
print(knapsack_branch_and_bound([60, 100, 120], [10, 20, 30], 50))
# (220, 12)
```

4. A triangle needs two vertices.

```python no-run
triangle = [(0, 1), (1, 2), (0, 2)]
print(cover_at_most(triangle, 1, [0]), cover_at_most(triangle, 2, [0]))
# None [0, 1]
```

5. Without a bound every feasible decision is explored.

```python no-run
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

```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Approximation Algorithms](01-approximation-algorithms.md) · [Exact but Clever Search](02-exact-but-clever-search.md)
