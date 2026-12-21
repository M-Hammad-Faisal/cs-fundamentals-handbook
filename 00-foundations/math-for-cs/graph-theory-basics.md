# Graph Theory Basics: Degrees, Trees, Bipartite Graphs, Euler Paths and Colouring

**Prerequisites:** [Logic, sets and proofs](logic-sets-proofs.md), [counting](counting-and-probability.md) and [graphs as a data structure](../../02-data-structures/graphs/README.md). The algorithms (BFS, Dijkstra) are in [graph algorithms](../../03-algorithms/graph-algorithms/README.md); this lesson is about the **mathematics** that tells you what to expect from a graph before you run anything.

## 1. In plain words

A **graph** is a set of **vertices** (dots) joined by **edges** (lines). That is all, yet it models almost everything in computing: roads and flights, friendships, web links, dependencies between packages, circuits, states of a game, tasks and their prerequisites, conflicts between exam slots. Graph theory collects the **facts that are always true** of such structures, so that you can answer questions without searching: "can this layout ever work?", "how many colours are needed at least?", "is there a route that crosses every bridge once?".

Vocabulary used throughout:

| Term | Meaning |
|------|---------|
| **Degree** of a vertex | the number of edges at it (in a directed graph: in-degree and out-degree) |
| **Path** | a sequence of vertices with an edge between each consecutive pair, no repeats |
| **Cycle** | a path that returns to its start |
| **Connected** | every vertex can reach every other; otherwise the graph splits into **components** |
| **Tree** | a connected graph with no cycles |
| **DAG** | a directed graph with no directed cycles (prerequisites, build systems) |
| **Complete graph** `K_n` | every pair of the `n` vertices is joined: `n(n-1)/2` edges |
| **Bipartite** | the vertices split into two groups with every edge going between the groups |

## 2. The handshake lemma

Each edge has two ends, so **the sum of all degrees is exactly twice the number of edges**. Consequently the number of vertices with odd degree is always **even**. The lesson in code: build a random graph and count.

```python
import itertools
import random
from collections import deque
import numpy as np

def adjacency(n, edges):
    adj = {i: set() for i in range(n)}
    for a, b in edges:
        adj[a].add(b)
        adj[b].add(a)
    return adj

def components(adj):
    seen, count = set(), 0
    for start in adj:
        if start in seen:
            continue
        count += 1                                                    # found a new component: explore all of it
        queue = deque([start])
        seen.add(start)
        while queue:
            v = queue.popleft()
            for w in adj[v]:
                if w not in seen:
                    seen.add(w)
                    queue.append(w)
    return count

rng = random.Random(3)
n = 8
edges = [(a, b) for a, b in itertools.combinations(range(n), 2) if rng.random() < 0.4]
adj = adjacency(n, edges)
degrees = [len(adj[v]) for v in range(n)]
print(len(edges), degrees, sum(degrees), 2 * len(edges))
# 10 [4, 3, 1, 3, 2, 2, 2, 3] 20 20
```

Ten edges, degrees summing to 20, exactly `2 * 10`. Practical use: in a party of 7 people nobody can shake hands with exactly three others (the degrees would sum to 21, which is odd). The same counting argument proves impossibility results in network design.

## 3. Trees

A **tree** has a remarkable property: a connected graph on `n` vertices is a tree **exactly when it has `n - 1` edges** (any connected graph with fewer cannot exist, and with more it has a cycle). Equivalently, there is exactly one path between any two vertices. File systems, HTML documents, organisation charts, parse trees and the shortest-path tree of a network are all trees. A **spanning tree** of a connected graph keeps all vertices and just enough edges to stay connected (`n - 1` of them); minimum spanning tree algorithms (Kruskal, Prim) find the cheapest one, for example the cheapest cabling that connects every office.

```python
def is_tree(n, edges):
    return len(edges) == n - 1 and components(adjacency(n, edges)) == 1

print(is_tree(4, [(0, 1), (1, 2), (1, 3)]), is_tree(4, [(0, 1), (1, 2), (2, 0)]), is_tree(4, [(0, 1), (2, 3)]))
# True False False
```

The first graph is a tree (three edges, connected). The second has the right number of edges for 3 vertices but vertex 3 is isolated (not connected, plus a cycle). The third has two edges for four vertices, so it cannot be connected.

## 4. Matrices count walks

The **adjacency matrix** `A` has `A[i][j] = 1` when `i` and `j` are joined. Its powers have a lovely meaning: **entry `(i, j)` of `A^k` counts the walks of length `k` from `i` to `j`**. So `A²` counts two-step connections (friends-of-friends), and the diagonal of `A³` counts closed three-step walks, which is `6` times the number of **triangles** (each triangle is counted from each of its 3 corners in 2 directions). This is how graph analysis and social-network libraries compute clustering, using the [matrix multiplication](linear-algebra.md) that GPUs make fast.

```python
A = np.zeros((n, n), dtype=int)
for a, b in edges:
    A[a, b] = A[b, a] = 1
A3 = np.linalg.matrix_power(A, 3)
triangles_matrix = int(np.trace(A3)) // 6
triangles_brute = sum(1 for a, b, c in itertools.combinations(range(n), 3) if b in adj[a] and c in adj[a] and c in adj[b])
print(triangles_matrix, triangles_brute, int(np.linalg.matrix_power(A, 2)[0, 1]))
# 2 2 1
```

Both methods find 2 triangles, and there is exactly one two-step walk from vertex 0 to vertex 1 (through a common neighbour).

## 5. Bipartite graphs and odd cycles

A graph is **bipartite** if its vertices can be split into two teams so that every edge joins different teams. Examples: students and the courses they take, jobs and workers, users and the items they bought. Test it by **two-colouring**: colour a start vertex 0, give its neighbours colour 1, their neighbours colour 0, and so on. A conflict means failure. The theorem behind it: **a graph is bipartite exactly when it has no cycle of odd length.**

```python
def two_colour(n, edges):
    adj = adjacency(n, edges)
    colour = {}
    for start in range(n):
        if start in colour:
            continue
        colour[start] = 0
        queue = deque([start])
        while queue:
            v = queue.popleft()
            for w in adj[v]:
                if w not in colour:
                    colour[w] = 1 - colour[v]
                    queue.append(w)
                elif colour[w] == colour[v]:                          # two neighbours with the same colour: an odd cycle
                    return None
    return colour

print(two_colour(4, [(0, 1), (1, 2), (2, 3), (3, 0)]), two_colour(3, [(0, 1), (1, 2), (2, 0)]))
# {0: 0, 1: 1, 3: 1, 2: 0} None
```

A square (4-cycle) splits into `{0, 2}` and `{1, 3}`; a triangle (3-cycle) cannot be split, so the function returns `None`. Bipartite structure matters in algorithms: **matching** problems (assign workers to jobs) are easy on bipartite graphs and harder otherwise.

## 6. Euler paths: crossing every edge once

In 1736 Euler asked whether one could walk through Königsberg crossing each of its seven bridges exactly once. He proved a clean rule: a connected graph has a walk using **every edge exactly once** if and only if it has **0 or 2 vertices of odd degree** (0 means the walk can be a closed loop; 2 means it starts at one odd vertex and ends at the other). The map of Königsberg has four land masses with degrees 3, 3, 3 and 5, so all four are odd and the walk is impossible.

```python
def has_euler_path(n, edges):
    adj = adjacency(n, edges)
    non_isolated = [v for v in adj if adj[v]]
    connected = components({v: adj[v] for v in non_isolated}) == 1
    odd = sum(1 for v in adj if len(adj[v]) % 2)
    return connected and odd in (0, 2)

konigsberg_degrees = [3, 3, 3, 5]
print(sum(1 for d in konigsberg_degrees if d % 2), has_euler_path(5, [(0, 1), (1, 2), (2, 3), (3, 4), (4, 0)]), has_euler_path(4, [(0, 1), (0, 2), (0, 3)]))
# 4 True False
```

Königsberg has 4 odd-degree vertices, so the walk does not exist. A 5-cycle (every degree 2) has an Euler circuit, and a star with three leaves has 4 odd-degree vertices, so it has none. The practical versions: route planning for snow ploughs, mail delivery and DNA fragment assembly (de Bruijn graphs) all ask for Euler paths, and the answer comes in linear time (Hierholzer's algorithm). Contrast this with the **Hamiltonian path** (visit every *vertex* once), which looks nearly identical but is [NP-complete](../../01-complexity/theory-of-computation/02-turing-machines-decidability-and-np.md).

## 7. Colouring and scheduling

A **proper colouring** gives each vertex a colour so that adjacent vertices differ. The smallest number of colours needed is the **chromatic number**. It models **conflict problems**: exams that share a student cannot share a time slot (vertices = exams, edges = conflicts, colours = slots), radio towers that interfere cannot share a frequency, and compilers colour variables to assign them to a limited set of CPU registers.

Finding the chromatic number is NP-hard, but a **greedy** colouring is simple: visit the vertices in some order and give each the smallest colour not used by its neighbours. It never needs more than **max degree + 1** colours, but the order can make it much worse than the best answer:

```python
def greedy_colour(adj, order):
    colour = {}
    for v in order:
        used = {colour[w] for w in adj[v] if w in colour}
        colour[v] = next(c for c in itertools.count() if c not in used)       # the smallest colour not used by a neighbour
    return colour

crown = [(i, 3 + j) for i in range(3) for j in range(3) if i != j]            # 3+3 vertices, bipartite
adjc = adjacency(6, crown)
print(max(greedy_colour(adjc, [0, 3, 1, 4, 2, 5]).values()) + 1, max(greedy_colour(adjc, [0, 1, 2, 3, 4, 5]).values()) + 1, two_colour(6, crown) is not None)
# 3 2 True
order_by_degree = sorted(adj, key=lambda v: -len(adj[v]))                     # colour the busiest vertices first
print(max(greedy_colour(adj, order_by_degree).values()) + 1, max(degrees) + 1)
# 3 5
```

The "crown" graph is bipartite, so two colours suffice. Greedy colouring in the order `0, 3, 1, 4, 2, 5` uses **3**, and in the order `0, 1, 2, 3, 4, 5` uses 2. Order matters. For the random graph from section 2, colouring the highest-degree vertices first (the **Welsh-Powell** heuristic) used 3 colours although the safe bound is `max degree + 1 = 5`. The famous **four colour theorem** says that any map (a planar graph) can be coloured with 4 colours.

## 8. Planar graphs

A graph is **planar** if it can be drawn on paper with no edges crossing. **Euler's formula** for connected planar graphs, `V - E + F = 2` (F counts faces including the outside), implies that a planar graph with `V >= 3` has at most `3V - 6` edges. The complete graph `K5` has 10 edges but `3*5 - 6 = 9`, so it can never be drawn without a crossing:

```python
k5 = list(itertools.combinations(range(5), 2))
print(len(k5), 3 * 5 - 6)
# 10 9
```

Planarity matters for chip and circuit-board layout (wires must not cross on one layer) and map drawing.

## 9. Where this shows up

| Fact | Used for |
|------|----------|
| Handshake lemma and degree counting | sanity-checking network designs, memory estimates for adjacency structures |
| Tree = connected with `n - 1` edges | spanning trees, detecting cycles in union-find, validating configuration hierarchies |
| `A^k` counts walks | social-network analysis, reachability within `k` hops |
| Bipartite iff no odd cycle | matching problems, two-sided markets, detecting impossible assignments |
| Euler path rule | routing, genome assembly |
| Colouring | scheduling, register allocation, frequency assignment |
| Planarity | circuit layout, map drawing |
| DAGs | build systems, package managers, task schedulers (topological order) |

## 10. Common mistakes

- Confusing a **path** (visits vertices once) with a **walk** (may repeat) and a **trail** (no repeated edges).
- Forgetting that "connected" and "has a cycle" are independent: a graph can be disconnected and still contain a cycle.
- Applying the Euler rule (edges) to a problem that really asks for a Hamiltonian path (vertices), which is NP-complete.
- Assuming greedy colouring is optimal: it only guarantees `max degree + 1`.
- Mixing up directed and undirected versions of a definition (degree, connectivity, cycles).
- Using an adjacency matrix for a sparse graph with millions of vertices (it needs `n²` space; use adjacency lists).
- Treating a dependency graph as a tree: shared dependencies make it a DAG, and a cycle makes the build impossible.

## 11. Two real-world examples

**Example 1: The exam timetable.** A university modelled its 120 exams as vertices, joined two exams by an edge when some student sat both, and coloured the graph: each colour was a time slot. A greedy colouring ordered by number of conflicts needed 14 slots; a local-search improvement brought it to 12, close to a lower bound from the largest set of mutually conflicting exams (a clique of 11). Knowing that the exact answer is NP-hard let the team stop at "good enough" and spend its time on the constraints that mattered to students (no three exams in one day).

**Example 2: The package that depends on itself.** A build tool refused to start with the error "dependency cycle detected". Models of dependencies are directed graphs; a build order exists only when the graph is a DAG. The tool ran a depth-first search, found the cycle `A -> B -> C -> A` and printed it, which turned a puzzling failure into a ten-second fix (remove one edge). The same graph theory powers topological sorting in package managers, spreadsheets (a formula that refers to itself) and task schedulers.

## 12. Practice

1. Can 7 people each shake hands with exactly 3 others? Use the handshake lemma.
2. How many edges does the complete graph `K_10` have?
3. The graph with edges `(0,1), (1,2), (2,3), (3,4), (1,4)` has 5 vertices and 5 edges. Is it a tree?
4. In the path graph `0-1-2-3`, how many walks of length 3 go from vertex 0 to vertex 3, and how many of length 2?
5. Could someone walk over every bridge of Königsberg exactly once? Why or why not?
6. You must schedule classes into time slots so that classes sharing a student never overlap. How do you model it, and what does the answer represent?

<details>
<summary>Solutions</summary>

1. ```python
   print(7 * 3, (7 * 3) % 2)
   # 21 1
   ```
   Seven people with degree 3 would give a degree sum of 21, which is odd, but the sum must equal twice the number of handshakes, which is even. Impossible.
2. ```python
   print(10 * 9 // 2, len(list(itertools.combinations(range(10), 2))))
   # 45 45
   ```
   Each of the 10 vertices connects to 9 others, and each edge is counted twice: `10 * 9 / 2`.
3. ```python
   print(is_tree(5, [(0, 1), (1, 2), (2, 3), (3, 4), (1, 4)]))
   # False
   ```
   A tree on 5 vertices has exactly 4 edges. This graph has 5, so it contains a cycle (`1-2-3-4-1`).
4. ```python
   P = np.zeros((4, 4), dtype=int)
   for a, b in [(0, 1), (1, 2), (2, 3)]:
       P[a, b] = P[b, a] = 1
   print(int(np.linalg.matrix_power(P, 3)[0, 3]), int(np.linalg.matrix_power(P, 2)[0, 3]))
   # 1 0
   ```
   There is exactly one walk of length 3 (`0-1-2-3`) and none of length 2 (the vertices are three steps apart).
5. No. Königsberg has four land masses, all with an odd number of bridges (3, 3, 3 and 5). A walk over every edge once needs 0 or 2 odd-degree vertices; here there are 4.
6. Make each class a vertex and join two classes when they share a student. A proper colouring assigns slots (colours) with no clash; the chromatic number is the minimum number of slots, which is NP-hard to find exactly, so use greedy or a solver for a good answer.

</details>

## 13. Check yourself

1. What does the handshake lemma say?
2. How many edges does a tree on `n` vertices have, and why is there exactly one path between two vertices?
3. What does entry `(i, j)` of the matrix `A^k` count?
4. When is a graph bipartite, and how do you test it?
5. State Euler's condition for walking every edge exactly once.
6. What is graph colouring used for?
7. How many colours does greedy colouring need at most?
8. Why is the complete graph `K5` not planar?

<details>
<summary>Answers</summary>

1. The sum of the degrees equals twice the number of edges, so the number of odd-degree vertices is even.
2. `n - 1`; it is connected (so at least one path exists) and has no cycle (so a second path would create one).
3. The number of walks of length `k` from vertex `i` to vertex `j`.
4. When its vertices split into two groups with every edge between the groups, equivalently when it has no odd cycle; test it by two-colouring with BFS and checking for a conflict.
5. The graph must be connected (apart from isolated vertices) and have 0 or 2 vertices of odd degree.
6. Scheduling and conflict problems (exam slots, frequency assignment, register allocation): vertices are items, edges are conflicts, colours are slots.
7. At most max degree + 1, whatever the order, though a bad order can use more than the optimum.
8. A planar graph with `V >= 3` has at most `3V - 6` edges; `K5` has 10 edges but the limit is 9.

</details>

[Back to Foundations](../README.md)
