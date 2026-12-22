# Spatial Data Structures: Exercises

These problems go with the [Spatial Data Structures lesson](README.md). Try each one before opening its solution.

## Problems

### Brute Force and Uniform Grids

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random, math, heapq
from collections import defaultdict

ops = {"dist": 0, "nodes": 0, "pts": 0}   # operation counters, reset before each experiment

def reset():
    ops["dist"] = 0
    ops["nodes"] = 0
    ops["pts"] = 0

def dist2(a, b):
    """Squared Euclidean distance; every call is counted."""
    ops["dist"] += 1
    return sum((x - y) ** 2 for x, y in zip(a, b))

def brute_nn(points, q):
    best_i, best_d = -1, math.inf
    for i, p in enumerate(points):
        d = dist2(p, q)
        if d < best_d:
            best_i, best_d = i, d
    return best_i, best_d

def brute_knn(points, q, k):
    return sorted((dist2(p, q), i) for i, p in enumerate(points))[:k]

def brute_box(points, lo, hi):
    ops["dist"] += len(points)             # one box test per point
    return sorted(i for i, p in enumerate(points)
                  if all(l <= x <= h for x, l, h in zip(p, lo, hi)))

def brute_radius(points, q, r):
    return sorted(i for i, p in enumerate(points) if dist2(p, q) <= r * r)

rng = random.Random(42)
pts = [(rng.random(), rng.random()) for _ in range(10_000)]
q = (0.5, 0.5)
reset()
# (6855, 1.001325378259836e-05) 10000
reset()
# 13 10000

class Grid:
    def __init__(self, points, cell):
        self.points, self.cell = points, cell
        self.cells = defaultdict(list)
        for i, (x, y) in enumerate(points):
            self.cells[(int(x // cell), int(y // cell))].append(i)

    def box(self, lo, hi):
        """Indices of points inside the box lo..hi; counts cells and points looked at."""
        c = self.cell
        out = []
        for cx in range(int(lo[0] // c), int(hi[0] // c) + 1):
            for cy in range(int(lo[1] // c), int(hi[1] // c) + 1):
                ops["nodes"] += 1
                for i in self.cells.get((cx, cy), ()):
                    ops["pts"] += 1
                    x, y = self.points[i]
                    if lo[0] <= x <= hi[0] and lo[1] <= y <= hi[1]:
                        out.append(i)
        return sorted(out)

    def radius(self, q, r):
        cand = self.box((q[0] - r, q[1] - r), (q[0] + r, q[1] + r))
        return sorted(i for i in cand if dist2(self.points[i], q) <= r * r)

    def nn(self, q):
        """Search square rings of cells around q until no unseen cell can beat the best."""
        c = self.cell
        cx, cy = int(q[0] // c), int(q[1] // c)
        best_i, best_d, ring = -1, math.inf, 0
        max_ring = int(1 / c) + 2
        while ring <= max_ring:
            if best_i >= 0 and (max(ring - 1, 0) * c) ** 2 > best_d:
                break                       # every cell in this ring is farther than the best point
            for gx in range(cx - ring, cx + ring + 1):
                for gy in range(cy - ring, cy + ring + 1):
                    if max(abs(gx - cx), abs(gy - cy)) != ring:
                        continue
                    ops["nodes"] += 1
                    for i in self.cells.get((gx, gy), ()):
                        d = dist2(self.points[i], q)
                        if d < best_d:
                            best_i, best_d = i, d
            ring += 1
        return best_i, best_d

r = 0.02
for cell in (0.005, 0.02, 0.1, 0.5):
    g = Grid(pts, cell)
    expected = brute_radius(pts, q, r)
    reset()
    hits = g.radius(q, r)
    assert hits == expected
    print(f"{cell:<10}  {len(g.cells):>15}  {len(pts) / len(g.cells):>12.1f}  {ops['nodes']:>13}  {ops['pts']:>15}  {len(hits):>9}")
# cell size  non-empty cells  avg pts/cell  cells visited  points examined  true hits
# 0.005                  8811           1.1            100               23         13
# 0.02                   2452           4.1             16               61         13
# 0.1                     100         100.0              4              383         13
# 0.5                       4        2500.0              4            10000         13

g = Grid(pts, 0.02)
rng2 = random.Random(7)
total, bad = 0, 0
for _ in range(200):
    qq = (rng2.random(), rng2.random())
    reset(); a = g.nn(qq); total += ops["dist"]
    b = brute_nn(pts, qq)
    bad += a != b
# 0 35.4

def clustered(n, seed):
    r = random.Random(seed)
    return [(r.gauss(0.3, 0.01), r.gauss(0.6, 0.01)) if r.random() < 0.9
            else (r.random(), r.random()) for _ in range(n)]

for name, data in (("uniform", pts), ("clustered", clustered(10_000, 4))):
    grid = Grid(data, 0.02)
    print(f"{name:<10} non-empty cells {len(grid.cells):>5}   fullest cell {max(map(len, grid.cells.values())):>5}")
# uniform    non-empty cells  2452   fullest cell    13
# clustered  non-empty cells   844   fullest cell  2095

class MovingGrid:
    def __init__(self, cell):
        self.cell, self.cells, self.where = cell, defaultdict(set), {}
    def _key(self, p):
        return (int(p[0] // self.cell), int(p[1] // self.cell))
    def place(self, ident, p):
        """Insert or move; returns True when the point changed cell."""
        new, old = self._key(p), self.where.get(ident)
        old_key = None if old is None else self._key(old)
        self.where[ident] = p
        if new == old_key:
            return False
        if old_key is not None:
            self.cells[old_key].discard(ident)
            if not self.cells[old_key]:
                del self.cells[old_key]
        self.cells[new].add(ident)
        return True

mg = MovingGrid(0.1)
r = random.Random(3)
position = {i: (r.random(), r.random()) for i in range(1000)}
for i, p in position.items():
    mg.place(i, p)
changed = 0
for i, (x, y) in position.items():                 # everyone takes a small step
    position[i] = (x + r.uniform(-0.005, 0.005), y + r.uniform(-0.005, 0.005))
    changed += mg.place(i, position[i])
# 54 of 1000 changed cell
```

</details>

1. **Cell size.** For 10,000 uniform points in the unit square, what cell size gives about 4 points per cell? Derive it and check.
2. **Which cell?** Which cell holds `(-0.05, 0.25)` with cell size 0.1?
3. **Count only.** Write `count_within(points, q, r)` using a grid.
4. **Close pairs.** Count all pairs closer than `d` without comparing every pair.
5. **Nearest k.** How would you change `Grid.nn` to return the k closest?
6. **Pairs cost.** How many pairs would brute force test for 2,000 points?

<details>
<summary>Solutions</summary>

1. There are `1 / cell^2` cells, so points per cell is `n * cell^2`; setting that to 4 gives `cell = sqrt(4 / n) = 0.02`.

```python no-run
cell = math.sqrt(4 / len(pts))
g2 = Grid(pts, cell)
print(round(cell, 4), round(len(pts) / len(g2.cells), 2))
# 0.02 4.08
```

The measured value is slightly above 4 because a few cells are empty and not counted.

2. Floor division rounds down.

```python no-run
print((int(-0.05 // 0.1), int(0.25 // 0.1)), int(-0.05 / 0.1))
# (-1, 2) 0
```

The cell is `(-1, 2)`; `int(x / cell)` would have said column 0.

3. Reuse the radius query.

```python no-run
def count_within(grid, q, r):
    return len(grid.radius(q, r))

print(count_within(g, q, 0.05))
# 69
```

4. With cell size `d`, a partner can only be in the same or an adjacent cell.

```python no-run
def close_pairs(points, d):
    grid, count = Grid(points, d), 0
    for i, p in enumerate(points):
        cx, cy = int(p[0] // d), int(p[1] // d)
        for gx in (cx - 1, cx, cx + 1):
            for gy in (cy - 1, cy, cy + 1):
                for j in grid.cells.get((gx, gy), ()):
                    if j > i and dist2(p, points[j]) <= d * d:
                        count += 1
    return count

sample = pts[:2000]
brute = sum(dist2(sample[i], sample[j]) <= 0.0004 for i in range(2000) for j in range(i + 1, 2000))
print(close_pairs(sample, 0.02), brute)
# 2534 2534
```

5. Keep a max-heap of the k best, and stop when the ring's lower bound exceeds the k-th best distance (and k points have been found).

6. `n (n - 1) / 2`.

```python no-run
print(2000 * 1999 // 2)
# 1999000
```

</details>

### k-d Trees and the Curse of Dimensionality

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import heapq
import math
import random

ops = {"dist": 0, "nodes": 0, "pts": 0}   # operation counters, reset before each experiment

def reset():
    ops["dist"] = 0
    ops["nodes"] = 0
    ops["pts"] = 0

def dist2(a, b):
    """Squared Euclidean distance; every call is counted."""
    ops["dist"] += 1
    return sum((x - y) ** 2 for x, y in zip(a, b))

def brute_nn(points, q):
    best_i, best_d = -1, math.inf
    for i, p in enumerate(points):
        d = dist2(p, q)
        if d < best_d:
            best_i, best_d = i, d
    return best_i, best_d

def brute_knn(points, q, k):
    return sorted((dist2(p, q), i) for i, p in enumerate(points))[:k]

def brute_box(points, lo, hi):
    ops["dist"] += len(points)             # one box test per point
    return sorted(i for i, p in enumerate(points)
                  if all(l <= x <= h for x, l, h in zip(p, lo, hi)))

def brute_radius(points, q, r):
    return sorted(i for i, p in enumerate(points) if dist2(p, q) <= r * r)

class KDNode:
    __slots__ = ("idx", "point", "axis", "left", "right")
    def __init__(self, idx, point, axis, left, right):
        self.idx, self.point, self.axis, self.left, self.right = idx, point, axis, left, right

def build_kd(points):
    dims = len(points[0])
    def build(items, depth):
        if not items:
            return None
        axis = depth % dims                                   # cycle through the axes
        items = sorted(items, key=lambda t: t[1][axis])
        mid = len(items) // 2                                 # the median point becomes this node
        return KDNode(items[mid][0], items[mid][1], axis,
                      build(items[:mid], depth + 1), build(items[mid + 1:], depth + 1))
    return build(list(enumerate(points)), 0)

def kd_height(node):
    return 0 if node is None else 1 + max(kd_height(node.left), kd_height(node.right))

def kd_nn(root, q):
    best = [-1, math.inf]
    def visit(node):
        if node is None:
            return
        ops["nodes"] += 1
        d = dist2(node.point, q)
        if d < best[1]:
            best[0], best[1] = node.idx, d
        diff = q[node.axis] - node.point[node.axis]            # signed distance to the splitting plane
        near, far = (node.left, node.right) if diff < 0 else (node.right, node.left)
        visit(near)
        if diff * diff < best[1]:                              # the plane is closer than our best: far side may hide a better point
            visit(far)
    visit(root)
    return best[0], best[1]

def kd_knn(root, q, k):
    heap = []                                                 # max-heap by distance: store (-d, -idx)
    def visit(node):
        if node is None:
            return
        ops["nodes"] += 1
        d = dist2(node.point, q)
        if len(heap) < k:
            heapq.heappush(heap, (-d, -node.idx))
        elif (d, node.idx) < (-heap[0][0], -heap[0][1]):
            heapq.heapreplace(heap, (-d, -node.idx))
        diff = q[node.axis] - node.point[node.axis]
        near, far = (node.left, node.right) if diff < 0 else (node.right, node.left)
        visit(near)
        if len(heap) < k or diff * diff < -heap[0][0]:
            visit(far)
    visit(root)
    return sorted((-nd, -ni) for nd, ni in heap)

def kd_box(root, lo, hi):
    out = []
    def visit(node):
        if node is None:
            return
        ops["nodes"] += 1
        p, a = node.point, node.axis
        if all(l <= x <= h for x, l, h in zip(p, lo, hi)):
            out.append(node.idx)
        if lo[a] <= p[a]:                                      # box reaches the left side of the plane
            visit(node.left)
        if hi[a] >= p[a]:                                      # box reaches the right side
            visit(node.right)
    visit(root)
    return sorted(out)

def random_points(n, dims, seed):
    r = random.Random(seed)
    return [tuple(r.random() for _ in range(dims)) for _ in range(n)]

rng = random.Random(42)
pts = [(rng.random(), rng.random()) for _ in range(10_000)]
q = (0.5, 0.5)

tree = build_kd(pts)
# 14
reset()
# (6855, 1.001325378259836e-05) 27 27
# [(1.001325378259836e-05, 6855), (5.487448907828436e-05, 1215), (8.798070315068562e-05, 7770)]
# [(1.001325378259836e-05, 6855), (5.487448907828436e-05, 1215), (8.798070315068562e-05, 7770)]
reset()
# 103 168

# differential test: k-d tree against brute force, several dimensions, 3 query types
checked = 0
for dims in (1, 2, 3, 5):
    data = random_points(500, dims, seed=dims)
    root = build_kd(data)
    r = random.Random(100 + dims)
    for _ in range(100):
        qq = tuple(r.random() for _ in range(dims))
        assert kd_nn(root, qq) == brute_nn(data, qq)
        assert kd_knn(root, qq, 5) == brute_knn(data, qq, 5)
        lo = tuple(r.random() * 0.7 for _ in range(dims))
        hi = tuple(l + 0.3 for l in lo)
        assert kd_box(root, lo, hi) == brute_box(data, lo, hi)
        checked += 3
# queries checked against brute force: 1200

for n in (1_000, 10_000, 100_000):
    data = random_points(n, 2, seed=n)
    root = build_kd(data)
    r = random.Random(n + 1)
    qs = [(r.random(), r.random()) for _ in range(200)]
    reset()
    for qq in qs:
        a = kd_nn(root, qq)
    print(f"{n:>7}   {n:>16}   {ops['dist'] / 200:>14.1f}   {ops['nodes'] / 200:>9.1f}   {ops['dist'] / 200 / n:>17.4f}")
#       n   brute dist calcs   k-d dist calcs   k-d nodes   fraction examined
#    1000               1000             15.3        15.3              0.0153
#   10000              10000             19.4        19.4              0.0019
#  100000             100000             23.7        23.7              0.0002

for dims in (2, 8, 32):
    data = random_points(10_000, dims, seed=dims)
    root = build_kd(data)
    r = random.Random(5)
    qs = [tuple(r.random() for _ in range(dims)) for _ in range(50)]
    reset()
    answers = [kd_nn(root, qq) for qq in qs]
    examined = ops["dist"] / len(qs)
    assert answers == [brute_nn(data, qq) for qq in qs]          # still exact, just not faster
    ratios = []
    for qq in qs:
        all_d = [math.sqrt(sum((x - y) ** 2 for x, y in zip(p, qq))) for p in data]
        ratios.append(min(all_d) / max(all_d))
    print(f"{dims:>4}   {examined:>29.1f}   {examined / 10_000:>8.3f}   {sum(ratios) / len(ratios):>25.3f}")
# dims   avg points examined (of 10000)   fraction   nearest/farthest distance
#    2                            19.5      0.002                       0.005
#    8                           665.8      0.067                       0.146
#   32                         10000.0      1.000                       0.448
```

</details>

1. **Radius query.** Write `kd_radius(root, q, r)` returning every point within distance `r`, pruning with the splitting plane. Test it on 100 seeded queries.
2. **Heights.** Build trees from 1, 3, 7 and 1,000 points and print their heights. What formula do they follow?
3. **Sorted insertion.** Insert 500 sorted points one by one. Compare the height with the median build.
4. **Node budget.** Stop the nearest-neighbour search after `budget` nodes and measure on 32-D data how often the answer is exact.
5. **By hand.** In the six point example, which point is the root's right child?
6. **Farthest.** Can the splitting plane prune a *farthest* point search in the same way?

<details>
<summary>Solutions</summary>

1. The far side is searched only when the circle crosses the splitting plane.

```python no-run
def kd_radius(root, q, r):
    out = []
    def visit(node):
        if node is None:
            return
        ops["nodes"] += 1
        if dist2(node.point, q) <= r * r:
            out.append(node.idx)
        diff = q[node.axis] - node.point[node.axis]
        near, far = (node.left, node.right) if diff < 0 else (node.right, node.left)
        visit(near)
        if diff * diff <= r * r:
            visit(far)
    visit(root)
    return sorted(out)

root2 = build_kd(pts)
r = random.Random(9)
for _ in range(100):
    qq = (r.random(), r.random())
    assert kd_radius(root2, qq, 0.05) == brute_radius(pts, qq, 0.05)
reset(); res = kd_radius(root2, q, 0.05)
print(len(res), ops["nodes"])
# 69 150
```

2. The height is `floor(log2 n) + 1`: choosing the median each time halves the problem.

```python no-run
print([kd_height(build_kd(random_points(n, 2, seed=n))) for n in (1, 3, 7, 1000)])
# [1, 2, 3, 10]
```

3. Plain insertion keeps whatever order it is given.

```python no-run
def kd_insert(root, idx, p, dims=2):
    if root is None:
        return KDNode(idx, p, 0, None, None)
    node = root
    while True:
        side = "left" if p[node.axis] < node.point[node.axis] else "right"
        nxt = getattr(node, side)
        if nxt is None:
            setattr(node, side, KDNode(idx, p, (node.axis + 1) % dims, None, None))
            return root
        node = nxt

sorted_pts = sorted(random_points(500, 2, seed=1))
bad = None
for i, p in enumerate(sorted_pts):
    bad = kd_insert(bad, i, p)
print(kd_height(bad), kd_height(build_kd(sorted_pts)))
# 34 9
```

The sorted input produces a tree of height 34 against 9 for the median build (it is not 500 because the other axis still splits the points on alternate levels).

4. Examining 100 of 10,000 nodes finds the true neighbour 10 percent of the time, 1,000 nodes 48 percent, 5,000 nodes 80 percent.

```python no-run
def kd_nn_budget(root, q, budget):
    best, used = [-1, math.inf], [0]
    def visit(node):
        if node is None or used[0] >= budget:
            return
        used[0] += 1
        d = dist2(node.point, q)
        if d < best[1]:
            best[0], best[1] = node.idx, d
        diff = q[node.axis] - node.point[node.axis]
        near, far = (node.left, node.right) if diff < 0 else (node.right, node.left)
        visit(near)
        if diff * diff < best[1]:
            visit(far)
    visit(root)
    return best[0]

data32 = random_points(10_000, 32, seed=32)
root32 = build_kd(data32)
r = random.Random(5)
qs32 = [tuple(r.random() for _ in range(32)) for _ in range(50)]
exact = [brute_nn(data32, qq)[0] for qq in qs32]
for budget in (100, 1000, 5000):
    hit = sum(kd_nn_budget(root32, qq, budget) == e for qq, e in zip(qs32, exact))
    print(budget, hit / 50)
# 100 0.1
# 1000 0.48
# 5000 0.8
```

This is **recall against work**, the central trade-off of approximate search. A budget-limited tree is a poor way to do it in 32-D, but the shape of the trade-off is the same.

5. The right group is `(9,6) (8,1)`, split on `y`. Sorted by `y`: `(8,1)`, `(9,6)`; the median index is 1, so `(9,6)`.
6. Not with the same test. A plane gives a lower bound on distance, and a farthest search needs an **upper** bound, which requires the bounding box of each subtree.

</details>

### Quadtrees

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import heapq
import math
import random
from collections import defaultdict

ops = {"nodes": 0, "pts": 0}                 # operation counters

def reset():
    ops["nodes"] = 0
    ops["pts"] = 0

def brute_box(points, lo, hi):
    return sorted(i for i, p in enumerate(points)
                  if all(l <= x <= h for x, l, h in zip(p, lo, hi)))

class QuadTree:
    """Point-region quadtree: a square splits into four equal quadrants once it holds more than `capacity` points."""
    def __init__(self, x, y, size, capacity=4, depth=0, max_depth=12):
        self.x, self.y, self.size = x, y, size              # lower-left corner and side length
        self.capacity, self.depth, self.max_depth = capacity, depth, max_depth
        self.items = []                                     # (idx, (px, py)) while this is a leaf
        self.children = None                                # [SW, SE, NW, NE] after splitting

    def _child_for(self, p):
        half = self.size / 2
        return self.children[(p[0] >= self.x + half) + 2 * (p[1] >= self.y + half)]

    def insert(self, idx, p):
        if self.children is not None:
            return self._child_for(p).insert(idx, p)
        self.items.append((idx, p))
        if len(self.items) > self.capacity and self.depth < self.max_depth:   # depth cap stops endless splits of duplicates
            self._split()

    def _split(self):
        half = self.size / 2
        self.children = [QuadTree(self.x + dx * half, self.y + dy * half, half, self.capacity,
                                  self.depth + 1, self.max_depth)
                         for dy in (0, 1) for dx in (0, 1)]
        old, self.items = self.items, []
        for idx, p in old:
            self._child_for(p).insert(idx, p)

    def box(self, lo, hi, out=None):
        out = [] if out is None else out
        ops["nodes"] += 1
        if lo[0] > self.x + self.size or hi[0] < self.x or lo[1] > self.y + self.size or hi[1] < self.y:
            return out                                      # this square does not touch the query box: skip the whole subtree
        if self.children is not None:
            for c in self.children:
                c.box(lo, hi, out)
        else:
            for idx, p in self.items:
                ops["pts"] += 1
                if lo[0] <= p[0] <= hi[0] and lo[1] <= p[1] <= hi[1]:
                    out.append(idx)
        return out

    def stats(self):
        """(leaves, max depth)"""
        if self.children is None:
            return 1, self.depth
        s = [c.stats() for c in self.children]
        return sum(a for a, _ in s), max(b for _, b in s)

    def show(self, indent=0):
        pad = "  " * indent
        if self.children is None:
            pts_txt = ", ".join(f"{i}" for i, _ in self.items)
            return f"{pad}leaf [{pts_txt}]\n"
        names = ("SW", "SE", "NW", "NE")
        return f"{pad}split\n" + "".join(f"{pad}{n}:\n" + c.show(indent + 1) for n, c in zip(names, self.children))

demo = [(0.1, 0.1), (0.2, 0.15), (0.12, 0.3), (0.3, 0.2), (0.15, 0.22), (0.8, 0.85), (0.7, 0.6)]
qt_demo = QuadTree(0.0, 0.0, 1.0, capacity=2)
for i, p in enumerate(demo):
    qt_demo.insert(i, p)
# split
# SW:
#   split
#   SW:
#     split
#     SW:
#       leaf [0]
#     SE:
#       leaf []
#     NW:
#       leaf []
#     NE:
#       leaf [1, 4]
#   SE:
#     leaf [3]
#   NW:
#     leaf [2]
#   NE:
#     leaf []
# SE:
#   leaf []
# NW:
#   leaf []
# NE:
#   leaf [5, 6]

def clustered(n, seed):
    """Seeded data: 90 percent in two tight blobs, 10 percent spread everywhere."""
    r = random.Random(seed)
    out = []
    for _ in range(n):
        u = r.random()
        if u < 0.45:   c = (0.2, 0.2)
        elif u < 0.9:  c = (0.75, 0.7)
        else:          c = None
        if c is None:
            out.append((r.random(), r.random()))
        else:
            out.append((min(max(r.gauss(c[0], 0.02), 0), 0.999999), min(max(r.gauss(c[1], 0.02), 0), 0.999999)))
    return out

cdata = clustered(5_000, seed=3)
qt = QuadTree(0.0, 0.0, 1.0, capacity=8)
for i, p in enumerate(cdata):
    qt.insert(i, p)
leaves, depth = qt.stats()
# 1426 10

r = random.Random(11)
checked = 0
for _ in range(200):
    lo = (r.random() * 0.9, r.random() * 0.9)
    hi = (lo[0] + r.random() * 0.1, lo[1] + r.random() * 0.1)
    assert sorted(qt.box(lo, hi)) == brute_box(cdata, lo, hi)
    checked += 1
# box queries checked against brute force: 200

lo, hi = (0.70, 0.65), (0.80, 0.75)                # a window over the dense blob
reset(); hits = qt.box(lo, hi); print(len(hits), ops["nodes"], ops["pts"])
# 2241 897 2288
sparse_lo, sparse_hi = (0.40, 0.45), (0.50, 0.55)  # a window over an almost empty area
reset(); hits = qt.box(sparse_lo, sparse_hi); print(len(hits), ops["nodes"], ops["pts"])
# 7 41 20

cells = defaultdict(int)
for x, y in cdata:
    cells[(int(x // 0.05), int(y // 0.05))] += 1
# 600 308

for cap in (1, 4, 16, 64):
    t = QuadTree(0.0, 0.0, 1.0, capacity=cap)
    for i, p in enumerate(cdata):
        t.insert(i, p)
    reset()
    t.box((0.70, 0.65), (0.80, 0.75))
    print(f"{cap:>8}   {t.stats()[0]:>6}   {t.stats()[1]:>5}   {ops['nodes']:>12}   {ops['pts']:>15}")
#        1    10531      12           6409              2257
#        4     2734      11           1721              2275
#       16      670       9            445              2302
#       64      184       7            121              2358

dup = QuadTree(0.0, 0.0, 1.0, capacity=2)
for i in range(10):
    dup.insert(i, (0.3, 0.3))
# (37, 12) 10

edge = QuadTree(0.0, 0.0, 1.0, capacity=1)
for i, p in enumerate([(0.2, 0.2), (0.8, 0.8), (1.5, 1.5)]):
    edge.insert(i, p)
# []

def square_dist2(node, q):
    """Squared distance from q to the nearest point of the node's square (0 if inside)."""
    dx = max(node.x - q[0], 0, q[0] - (node.x + node.size))
    dy = max(node.y - q[1], 0, q[1] - (node.y + node.size))
    return dx * dx + dy * dy

def qt_nn(root, q):
    best_i, best_d = -1, math.inf
    queue, tick = [(0.0, 0, root)], 1           # tick breaks ties so nodes are never compared
    while queue:
        d, _, node = heapq.heappop(queue)
        if d >= best_d:
            break
        ops["nodes"] += 1
        if node.children is None:
            for idx, p in node.items:
                ops["pts"] += 1
                dp = (p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2
                if dp < best_d:
                    best_i, best_d = idx, dp
        else:
            for child in node.children:
                heapq.heappush(queue, (square_dist2(child, q), tick, child))
                tick += 1
    return best_i, best_d

r = random.Random(21)
for _ in range(200):
    qq = (r.random(), r.random())
    want = min(range(len(cdata)), key=lambda i: (cdata[i][0] - qq[0]) ** 2 + (cdata[i][1] - qq[1]) ** 2)
    assert qt_nn(qt, qq)[0] == want
reset()
# 915 14 20
```

</details>

1. **Count.** Write `count_points(node)` returning the number of stored points.
2. **Radius.** Use `box` and an exact distance test to answer a radius query.
3. **Depth.** Two points are 0.001 apart. Roughly how deep must a capacity 1 quadtree go to separate them?
4. **Contained squares.** If a square lies entirely inside the query box, what work can be saved?
5. **Octree.** How many children does a node have in 3-D and in `d` dimensions?
6. **Leaf list.** Write `leaf_sizes(node)` and report the largest leaf of `qt`.

<details>
<summary>Solutions</summary>

1. Sum over the children, or take the leaf's length.

```python no-run
def count_points(node):
    if node.children is None:
        return len(node.items)
    return sum(count_points(c) for c in node.children)

print(count_points(qt), count_points(qt_demo))
# 5000 7
```

2. The box is a coarse filter; the distance is exact.

```python no-run
def radius_query(tree, points, q, r):
    cand = tree.box((q[0] - r, q[1] - r), (q[0] + r, q[1] + r))
    return sorted(i for i in cand if math.dist(points[i], q) <= r)

print(len(radius_query(qt, cdata, (0.75, 0.7), 0.01)))
# 290
```

3. The side at depth `k` is `2^-k`. Points 0.001 apart certainly separate once the square's diagonal is below 0.001, which needs `k = 11`; depending on where the midlines fall, they may separate much earlier.

```python no-run
print(next(k for k in range(30) if math.sqrt(2) * 2 ** -k < 0.001))
# 11
```

4. All its points qualify, so they can be collected with no per-point test (and if each node stores a count, counting needs no descent at all).
5. Eight in 3-D, `2^d` in `d` dimensions, which is why the idea does not scale to many dimensions.
6. Recurse and collect.

```python no-run
def leaf_sizes(node):
    if node.children is None:
        return [len(node.items)]
    return [s for c in node.children for s in leaf_sizes(c)]

print(max(leaf_sizes(qt)), sum(leaf_sizes(qt)))
# 8 5000
```

</details>

### Indexing Places on Earth

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math
import random

def dist2(a, b):
    """Squared Euclidean distance."""
    return sum((x - y) ** 2 for x, y in zip(a, b))

R_EARTH_KM = 6371.0088

def haversine_km(a, b):
    """Great-circle distance between (lat, lon) points in degrees on a sphere of mean Earth radius."""
    la1, lo1, la2, lo2 = map(math.radians, (a[0], a[1], b[0], b[1]))
    h = math.sin((la2 - la1) / 2) ** 2 + math.cos(la1) * math.cos(la2) * math.sin((lo2 - lo1) / 2) ** 2
    return 2 * R_EARTH_KM * math.asin(math.sqrt(h))

london, paris = (51.5074, -0.1278), (48.8566, 2.3522)
# 343.6

def euclid_deg(a, b):
    return math.hypot(a[0] - b[0], a[1] - b[1])

# one degree of longitude is shorter the further you are from the equator
for lat in (0, 45, 60, 80):
    print(lat, round(haversine_km((lat, 0), (lat, 1)), 1), round(haversine_km((lat, 0), (lat + 1, 0)), 1))
# 0 111.2 111.2
# 45 78.6 111.2
# 60 55.6 111.2
# 80 19.3 111.2

# antimeridian: 0.2 degrees apart on the globe, 359.8 apart on paper
a, b = (0.0, 179.9), (0.0, -179.9)
# 359.8 22.2

def to_xyz(p):
    la, lo = math.radians(p[0]), math.radians(p[1])
    return (math.cos(la) * math.cos(lo), math.cos(la) * math.sin(lo), math.sin(la))

def chord_to_km(chord):
    return 2 * R_EARTH_KM * math.asin(min(1.0, chord / 2))

# 22.2

# how often does "nearest by Euclidean distance on degrees" disagree with the true nearest?
r = random.Random(2024)
places = [(r.uniform(55, 80), r.uniform(-180, 180)) for _ in range(2_000)]   # high latitudes, all longitudes
queries = [(r.uniform(55, 80), r.uniform(-180, 180)) for _ in range(300)]
wrong_deg = 0
for qq in queries:
    best_true = min(range(len(places)), key=lambda i: haversine_km(places[i], qq))
    best_deg = min(range(len(places)), key=lambda i: euclid_deg(places[i], qq))
    wrong_deg += best_true != best_deg
# 110 of 300

def build_kd(items, depth=0):
    """items: list of (index, point). Returns (index, point, axis, left, right)."""
    if not items:
        return None
    axis = depth % len(items[0][1])
    items = sorted(items, key=lambda t: t[1][axis])
    mid = len(items) // 2
    return (*items[mid], axis, build_kd(items[:mid], depth + 1), build_kd(items[mid + 1:], depth + 1))

def kd_nn(root, q):
    best = [-1, math.inf]
    def visit(node):
        if node is None:
            return
        idx, point, axis, left, right = node
        d = sum((a - b) ** 2 for a, b in zip(point, q))
        if d < best[1]:
            best[0], best[1] = idx, d
        diff = q[axis] - point[axis]
        near, far = (left, right) if diff < 0 else (right, left)
        visit(near)
        if diff * diff < best[1]:
            visit(far)
    visit(root)
    return best[0]

tree3 = build_kd(list(enumerate(map(to_xyz, places))))
wrong_xyz = 0
for qq in queries:
    best_true = min(range(len(places)), key=lambda i: haversine_km(places[i], qq))
    wrong_xyz += kd_nn(tree3, to_xyz(qq)) != best_true
# 0 of 300

BASE32 = "0123456789bcdefghjkmnpqrstuvwxyz"       # the geohash alphabet (no a, i, l, o)

def geohash(lat, lon, length=7):
    ranges = [[-180.0, 180.0], [-90.0, 90.0]]     # longitude first
    values = (lon, lat)
    bits, code, turn = 0, "", 0
    for step in range(length * 5):
        lo, hi = ranges[turn]
        mid = (lo + hi) / 2
        upper = values[turn] >= mid
        ranges[turn] = [mid, hi] if upper else [lo, mid]
        bits = bits * 2 + upper
        turn ^= 1
        if step % 5 == 4:
            code += BASE32[bits]
            bits = 0
    return code

# u4pruydqqvj
for name, place in (("London", (51.5074, -0.1278)), ("nearby", (51.5080, -0.1270)), ("Paris", (48.8566, 2.3522))):
    print(f"{name:<7} {geohash(*place)}")
# London  gcpvj0d
# nearby  gcpvj0e
# Paris   u09tvw0

west, east = (51.5, -0.0001), (51.5, 0.0001)
# gcpuzzr u10hbp2 13.8
```

</details>

1. **Windows.** A window of `+-1` degree around longitude `179.5` must also find points near `-179.5`. Write `lon_windows(lon, delta)` returning one or two intervals.
2. **Width.** How wide in kilometres is one degree of longitude at latitude 60, using `cos`?
3. **Common prefix.** Write `shared_prefix(a, b)` for two geohashes.
4. **Cell size.** How many degrees of longitude and latitude does a 5 character geohash cell span?
5. **Chord.** What is the chord length between antipodal unit vectors, and what distance does it give?
6. **Local approximation.** Compare a `cos`-scaled flat distance with haversine for two points near latitude 60.

<details>
<summary>Solutions</summary>

1. Split the window when it crosses either end, then run one query per interval.

```python no-run
def lon_windows(lon, delta):
    lo, hi = lon - delta, lon + delta
    if lo < -180:
        return [(lo + 360, 180.0), (-180.0, hi)]
    if hi > 180:
        return [(lo, 180.0), (-180.0, hi - 360)]
    return [(lo, hi)]

print(lon_windows(179.5, 1.0), lon_windows(10.0, 1.0))
# [(178.5, 180.0), (-180.0, -179.5)] [(9.0, 11.0)]
```

2. About half the equator value.

```python no-run
print(round(111.2 * math.cos(math.radians(60)), 1))
# 55.6
```

3. Count leading matches.

```python no-run
def shared_prefix(a, b):
    n = 0
    while n < min(len(a), len(b)) and a[n] == b[n]:
        n += 1
    return a[:n]

print(repr(shared_prefix(geohash(51.5074, -0.1278), geohash(51.5080, -0.1270))))
# 'gcpvj0'
```

4. Five characters are 25 bits: 13 for longitude and 12 for latitude.

```python no-run
print(360 / 2 ** 13, 180 / 2 ** 12)
# 0.0439453125 0.0439453125
```

5. The chord is 2 (the diameter), giving half the circumference.

```python no-run
print(round(chord_to_km(2.0), 1))
# 20015.1
```

6. Over a short distance the two agree closely.

```python no-run
p1, p2 = (60.0, 10.0), (60.05, 10.1)
x = math.radians(p2[1] - p1[1]) * math.cos(math.radians((p1[0] + p2[0]) / 2))
y = math.radians(p2[0] - p1[0])
print(round(R_EARTH_KM * math.hypot(x, y), 3), round(haversine_km(p1, p2), 3))
# 7.86 7.86
```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Brute Force and Uniform Grids](01-grids-and-brute-force.md) · [k-d Trees and the Curse of Dimensionality](02-kd-trees.md) · [Quadtrees](03-quadtrees.md) · [Indexing Places on Earth](04-geographic-coordinates.md)
