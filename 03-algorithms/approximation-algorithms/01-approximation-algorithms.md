# Approximation Algorithms: Vertex Cover, Set Cover, TSP and Friends

**Prerequisites:** [Turing machines, decidability and NP](../../01-complexity/theory-of-computation/02-turing-machines-decidability-and-np.md) (why some problems are believed to have no fast exact algorithm) and [greedy algorithms](../greedy/01-greedy-algorithms.md).

## 1. In plain words

A delivery driver visiting 40 houses does not need the provably shortest route; a route at most 10% longer, found in a second, is worth far more than the perfect one found next year. An **approximation algorithm** runs in polynomial time and comes with a **guarantee**: its answer is never worse than a known factor times the best possible.

## 2. Ratios and lower bounds

Many important optimisation problems are **NP-hard**: no polynomial-time exact algorithm is known, and one would prove `P = NP`. An **approximation algorithm** runs in polynomial time and returns a solution whose value is within a provable factor of the optimum.

The **approximation ratio** of a minimisation algorithm is `ALG / OPT`, the worst case over all inputs: a **2-approximation** never returns more than twice the optimum. (For maximisation problems the ratio is `OPT / ALG`, so ratios are always `>= 1`.) Two details matter: the guarantee holds for **every** input, and it is relative to the unknown optimum, so proofs compare against a **lower bound** on `OPT` that is easy to compute. All three algorithms below follow that pattern.

The practical recipe for proving a ratio: find something **cheap to compute that no solution can beat** (a lower bound `L <= OPT`), then show that your answer is at most `c * L`. Then `ALG <= c * L <= c * OPT`, and you never needed to know `OPT`.

## 3. Vertex cover: a 2-approximation

A **vertex cover** is a set of vertices touching every edge (guards in a corridor network, where each guard watches all edges at their node). Finding the smallest one is NP-hard.

Algorithm: repeatedly take any uncovered edge `(u, v)`, add **both** endpoints to the cover, and delete all edges touching them. The chosen edges share no endpoints (a **maximal matching**), and any cover, including the optimal one, must contain at least one endpoint of each matching edge, so `OPT >= |matching|`. The algorithm returns `2 * |matching|` vertices, hence at most `2 * OPT`.

## 4. Set cover: the greedy approximation

Given a universe of elements and a family of sets, pick the fewest sets whose union is the whole universe (shifts that must cover every hour of a week). **Greedy**: repeatedly choose the set that covers the most still-uncovered elements. It is a `H(s)`-approximation, where `s` is the size of the largest set and `H(s) = 1 + 1/2 + ... + 1/s` is about `ln s + 0.58`, so about `ln n` in the worst case, and under standard complexity assumptions that is about the best any polynomial algorithm can do.

## 5. Metric TSP: a 2-approximation through a spanning tree

The **travelling salesman problem** asks for the shortest round trip through all cities. For **metric** distances (they obey the triangle inequality: a direct road is never longer than a detour, as for straight-line distances), build a **minimum spanning tree** (MST), then walk it in **preorder** (visit a vertex the first time you reach it, skipping repeats). Why it is within a factor of 2: the MST weighs no more than the optimal tour (delete one edge of the tour and you have a spanning tree), a full walk around the MST traverses each edge twice (`2 * MST <= 2 * OPT`), and skipping already-visited vertices is a shortcut that the triangle inequality guarantees cannot lengthen the walk. Without the triangle inequality, no constant-factor approximation is possible unless `P = NP`.

**Christofides' algorithm** improves the factor to 1.5 by adding a minimum matching on the odd-degree vertices of the tree instead of doubling every edge. It is more work to implement.

## 6. All three, tested against brute force

```python
import random
import math
from itertools import combinations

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
print("vertex cover: worst ratio over 200 random graphs =", worst_vc)
# vertex cover: worst ratio over 200 random graphs = 2.0

worst_sc, universe = 0.0, range(12)
for _ in range(300):
    sets = [set(rng.sample(universe, rng.randint(2, 6))) for _ in range(8)]
    leftover = set(universe) - set().union(*sets)
    sets += [{x} for x in leftover]                                  # make sure a cover exists
    greedy = greedy_set_cover(universe, sets)
    assert set().union(*(sets[i] for i in greedy)) == set(universe)
    worst_sc = max(worst_sc, len(greedy) / brute_force_set_cover(universe, sets))
print("set cover: worst ratio over 300 random instances =", round(worst_sc, 3), "| harmonic bound H(6) =", round(sum(1 / i for i in range(1, 7)), 3))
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
print("metric TSP: worst ratio over 40 random instances =", round(worst_tsp, 3))
# metric TSP: worst ratio over 40 random instances = 1.397
```

All three stay at or below their guarantees. The measured ratios on random instances are well below the worst case, which is typical: the guarantee is about the **worst** input, and random inputs are rarely that unkind. Practical solvers for these problems use heuristics and local search that do much better on real data but come with no proof.

## 7. Load balancing: greedy and sorted greedy

Give jobs of different lengths to `m` identical machines so that the last machine finishes as early as possible (the **makespan**). **List scheduling** puts each job, in the order given, on the currently least loaded machine. Two lower bounds make the proof: `OPT >= total / m` and `OPT >= longest job`. The machine that finishes last received its final job when it was the least loaded, so it started that job no later than `total / m`; adding a job no longer than `OPT` gives at most about `2 * OPT` (precisely `2 - 1/m`).

Sorting the jobs longest first (**LPT**) stops a big job from arriving late, and improves the bound to `4/3 - 1/(3m)`.

```python
import heapq
from itertools import product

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
print("worst observed: list", round(worst_list, 3), "bound", round(2 - 1 / 3, 3), "| LPT", round(worst_lpt, 3), "bound", round(4 / 3 - 1 / 9, 3))
# worst observed: list 1.435 bound 1.667 | LPT 1.143 bound 1.222
```

The first three lines are the **tight example**: list scheduling gets `2m - 1` where `m` is possible. One line of sorting removes the trap.

## 8. A tunable guarantee: knapsack with rounding

Some problems allow you to choose the accuracy. In the 0/1 knapsack, the exact table indexed by **value** costs time proportional to the total value. If values are huge, divide them all by a step `K`, round down, and solve the smaller table. With `K = epsilon * max_value / n`, each item loses less than `K`, so the whole solution loses less than `n * K = epsilon * max_value <= epsilon * OPT` (when every item fits on its own). The result is at least `(1 - epsilon) * OPT`, and the running time is polynomial in both `n` and `1/epsilon`. Such a family is called an **FPTAS** (fully polynomial-time approximation scheme).

```python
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
print("optimum", optimum)
# optimum 133262
for epsilon in (0.9, 0.5, 0.1, 0.01):
    got = knapsack_fptas(values, weights, capacity, epsilon)
    print(epsilon, got, round(got / optimum, 4), got >= (1 - epsilon) * optimum)
# 0.9 132546 0.9946 True
# 0.5 133232 0.9998 True
# 0.1 133232 0.9998 True
# 0.01 133262 1.0 True
```

## 9. How hard can approximation be?

| Problem | Best simple guarantee here | Note |
|---------|----------------------------|------|
| 0/1 knapsack | `1 - epsilon` for any `epsilon` | has an FPTAS |
| Load balancing | `4/3` with LPT | better schemes exist, at more cost |
| Metric TSP | 2 (tree), 1.5 (Christofides) | needs the triangle inequality |
| Vertex cover | 2 | doing substantially better is a long-standing open problem |
| Set cover | about `ln n` | essentially the best possible unless `P = NP` |
| General TSP | none | no constant factor unless `P = NP` |

## 10. What changes in real systems

- Practical solvers often take a fast approximation as a **starting answer** and improve it by local search (for TSP, swapping pairs of edges, known as 2-opt).
- A computed **lower bound** is useful on its own: if your answer is within 3% of it, you can stop looking whatever the theory says.
- Real constraints (time windows, capacities, one-way streets) often break the assumptions behind a proof. Then the algorithm is a heuristic and should be described as one.

## 11. Common mistakes

- Treating the ratio as the typical error. It is a **worst-case** guarantee; typical results are usually much better.
- Quoting a ratio without checking its assumptions, such as the triangle inequality for TSP.
- Using the "pick the highest degree vertex" rule for vertex cover and calling it a 2-approximation: it is not.
- Taking only one endpoint of each matching edge, which may not give a cover.
- Comparing measured results with the guarantee on random inputs and concluding the bound is loose everywhere.

## 12. Two real-world examples

*Planning courier round trips.* A planner must produce routes through dozens of stops before drivers leave. It builds a tour from a minimum spanning tree, then improves it with local swaps for as long as the morning allows.

*Choosing monitoring probes.* An operations team wants the fewest probe locations that together observe every service. This is set cover; repeatedly adding the location that observes the most unwatched services gives a good answer with a known worst case.

## 13. Practice

1. Build a path graph `0-1-2-3` and show that the vertex-cover 2-approximation can return exactly twice the optimum.
2. Show a set cover instance where greedy picks 3 sets although 2 suffice.
3. On a star graph with centre 0 and 6 leaves, what do the matching algorithm and the optimum return?
4. Find the makespan from list scheduling and LPT for jobs `[3, 3, 2, 2, 2]` on 2 machines, and the optimum.
5. Show that the MST weight is a lower bound on the optimal tour for one random set of 8 points.
6. Add a 2-opt improvement to the tree tour and measure the average ratio before and after on 20 random instances.

<details>
<summary>Solutions</summary>

1. The algorithm takes edge `(0, 1)`, skips `(1, 2)`, then takes `(2, 3)`. The optimum is `{1, 2}`.

```python
path = [(0, 1), (1, 2), (2, 3)]
print(len(vertex_cover_2approx(path)), brute_force_vertex_cover(4, path))
# 4 2
```

2. Offer two halves and one tempting larger set.

```python
trap = [{1, 2, 3, 4}, {1, 2, 5}, {3, 4, 6}]
universe6 = {1, 2, 3, 4, 5, 6}
print(len(greedy_set_cover(universe6, trap)), brute_force_set_cover(universe6, trap))
# 3 2
```

3. One matching edge gives 2 vertices; the centre alone covers everything.

```python
star = [(0, leaf) for leaf in range(1, 7)]
print(len(vertex_cover_2approx(star)), brute_force_vertex_cover(7, star))
# 2 1
```

4. LPT puts the two 3s on different machines and then spreads the 2s.

```python
jobs = [3, 3, 2, 2, 2]
print(list_schedule(jobs, 2), lpt(jobs, 2), best_makespan(jobs, 2))
# 7 7 6
```

Here both greedy methods give 7 while 6 is possible: `{3, 3}` and `{2, 2, 2}`.

5. Sum the tree edges and compare with brute force.

```python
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

```python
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

## 14. Check yourself

1. What is an approximation ratio?
2. How can you prove a ratio without knowing the optimum?
3. Why does the vertex-cover matching algorithm have ratio 2?
4. What does greedy set cover do at each step?
5. Where does the triangle inequality enter the TSP argument?
6. Why does sorting jobs longest first help load balancing?
7. What is an FPTAS?

<details>
<summary>Answers</summary>

1. The worst case, over all inputs, of the algorithm's value divided by the optimum (the other way round for maximisation).
2. Compare with an easy lower bound on the optimum (upper bound for maximisation).
3. The matching edges share no endpoints, so any cover needs at least one vertex per edge; the algorithm takes two.
4. It takes the set covering the most still-uncovered elements.
5. In shortcutting: skipping already visited vertices must not make the walk longer.
6. A long job placed last can sit on top of an already full machine; placing long jobs first leaves only small ones to even things out.
7. A scheme reaching `1 - epsilon` (or `1 + epsilon`) of the optimum in time polynomial in both the input size and `1/epsilon`.

</details>

[Back to Algorithms](../README.md)
