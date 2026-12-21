# Spatial Data Structures: Grids, k-d Trees and Quadtrees

**Prerequisites:** [Trees](../trees/README.md) (binary trees, recursion), the nearest-neighbour search section of [Retrieval-augmented generation](../../12-ai-ml/llms-and-retrieval/02-retrieval-augmented-generation.md), and [linear algebra](../../00-foundations/math-for-cs/linear-algebra.md) (distance between vectors, dot product).

## 1. In plain words

Two questions come up constantly once data has coordinates:

- **Range search:** "which restaurants are within 1 km of me?", "which sprites overlap this rectangle?"
- **Nearest-neighbour search (NN, and k-NN for the k closest):** "which taxi is closest?", "which stored embedding is most similar to this one?"

A normal index (a sorted list, a B-tree, a hash table) orders data along **one** axis. A spatial question constrains **several axes at once**, and no single ordering keeps points that are close in 2-D close in the list. Analogy: a library shelved alphabetically is perfect for "find the book called X" but useless for "find all books physically on the third floor near the window".

The idea behind every structure in this lesson is the same: **cut space into regions and skip whole regions that cannot contain an answer**. Think of looking for the nearest coffee shop on a city map: you do not measure the distance to every shop in the country, you look only at your neighbourhood and the ones next to it.

| Structure | How it cuts space | Best for |
|-----------|-------------------|----------|
| Brute force | does not cut | small data, high dimensions, a correct baseline |
| Uniform grid (spatial hash) | equal square cells | evenly spread points, fixed-size queries, games |
| k-d tree | alternating median splits, one axis at a time | static points in low dimensions (about 2 to 10) |
| Quadtree (octree in 3-D) | a square into four equal quadrants when it is crowded | clustered 2-D data, images, collision detection |

All code blocks run top to bottom in one namespace (Python 3.14, standard library only). Every structure is checked against brute force on seeded random data, and speed is measured by **counting operations** (distance calculations, nodes visited), never by timing, so the numbers are the same on every machine.

## 2. The brute-force baseline

Compute the distance to every point and keep the best. It costs `O(n)` per query, but it is simple, always correct, and the **reference** every other structure is tested against.

```python
import random, math, heapq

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
print(brute_nn(pts, q), ops["dist"])
# (6855, 1.001325378259836e-05) 10000
reset()
print(len(brute_radius(pts, q, 0.02)), ops["dist"])
# 13 10000
```

Two details worth noticing. We compare **squared** distances: `sqrt` is monotonic, so the ordering is the same and we save the square root. And answering "13 points within 0.02" still cost 10,000 distance calculations: the work does not depend on the answer size. The goal of everything below is to make cost depend on the **answer and its neighbourhood**, not on `n`.

## 3. The uniform grid (spatial hashing)

Lay a chessboard over the space. Put each point in the cell that contains it (a dictionary from cell coordinates to a list of points). A range query only opens the cells that overlap the query region; a nearest-neighbour query opens the cell of the query point, then rings of cells around it until no unopened cell can hold something closer.

Worked example: a 2-D point `(0.37, 0.81)` with cell size `0.1` lands in cell `(3, 8)`, because `int(0.37 // 0.1) = 3` and `int(0.81 // 0.1) = 8`. Finding it again is one dictionary lookup.

```python
from collections import defaultdict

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
print("cell size  non-empty cells  avg pts/cell  cells visited  points examined  true hits")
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
print(bad, total / 200)
# 0 35.4
```

The grid agreed with brute force on all 200 nearest-neighbour queries (`bad` is 0) while computing about 35 distances per query instead of 10,000.

**The cell-size trade-off** (the table above, 10,000 uniform points, a radius-0.02 query):

| Cell size | What goes wrong | Cost |
|-----------|-----------------|------|
| Too small (0.005) | most cells are empty or hold one point; a query must open many cells and memory goes to dictionary overhead | 100 cells opened |
| About right (0.02, roughly the query radius, a few points per cell) | a handful of cells, a handful of points each | 16 cells, 61 points |
| Too large (0.1) | each cell is crowded, so opening a cell means scanning many irrelevant points | 383 points |
| Far too large (0.5) | degenerates to brute force | 10,000 points |

A good rule of thumb: pick the cell size near the typical query radius, so a query touches about 4 to 9 cells (2-D). The grid's weakness is **non-uniform data**: if 90 percent of the points sit in a few dense blobs, those cells hold thousands of points while most cells are empty, and no single cell size is right everywhere. Trees adapt to density; grids do not.

## 4. The k-d tree

A **k-d tree** (k-dimensional tree) is a binary tree where each level splits the points by **one coordinate**, cycling through the axes: level 0 splits on `x`, level 1 on `y`, level 2 on `x` again, and so on. At each node the splitting point is the **median** along that axis, so half the points go left and half go right and the tree stays balanced (height about `log2 n`).

Analogy: twenty questions. "Is it east of this line?" then "Is it north of that line?" Each answer halves the remaining candidates.

**Worked example, by hand.** Points `(2,3) (5,4) (9,6) (4,7) (8,1) (7,2)`. Sort by `x`: 2, 4, 5, 7, 8, 9. The median (index 3) is `(7,2)`, the root, splitting on `x = 7`. Left of it: `(2,3) (5,4) (4,7)`; right: `(9,6) (8,1)`. Next level splits on `y`: the left group sorted by `y` is 3, 4, 7, so `(5,4)` is its median, and so on.

**Nearest-neighbour search with pruning.** Go down the side of the splitting plane that contains the query first (the "near" side), because that is likely to hold the best point. On the way back up, ask: *is the splitting plane closer to the query than the best point found so far?* If the best distance is smaller than the distance to the plane, **everything on the far side is farther away**, so the whole far subtree is skipped. Otherwise the far side might hide a better point and must be searched too.

```python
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

tree = build_kd(pts)
print(kd_height(tree))
# 14
reset()
print(kd_nn(tree, q), ops["nodes"], ops["dist"])
# (6855, 1.001325378259836e-05) 27 27
reset()
print(kd_knn(tree, q, 3))
# [(1.001325378259836e-05, 6855), (5.487448907828436e-05, 1215), (8.798070315068562e-05, 7770)]
print(brute_knn(pts, q, 3))
# [(1.001325378259836e-05, 6855), (5.487448907828436e-05, 1215), (8.798070315068562e-05, 7770)]
reset()
print(len(kd_box(tree, (0.4, 0.4), (0.45, 0.6))), ops["nodes"])
# 103 168
```

The k-d tree found the same nearest neighbour as brute force after visiting **27 nodes instead of 10,000**. The k-nearest version keeps a **max-heap of size k**: the root of the heap is the worst of the current best k, so it is the distance a new candidate must beat, and the same value controls pruning (`diff * diff < -heap[0][0]`). The box (range) query prunes on the other side: it visits the left child only if the box reaches left of the plane, and the right child only if it reaches right.

**Differential test and scaling.** Before trusting a structure, compare it with brute force on many seeded random queries, in several dimensions. Then count how many points are examined as `n` grows.

```python
def random_points(n, dims, seed):
    r = random.Random(seed)
    return [tuple(r.random() for _ in range(dims)) for _ in range(n)]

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
print("queries checked against brute force:", checked)
# queries checked against brute force: 1200

print("      n   brute dist calcs   k-d dist calcs   k-d nodes   fraction examined")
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
```

(The random floats have no ties, so exact index equality with brute force is a fair test. With duplicate points the "nearest" index is ambiguous and you would compare distances instead.)

The brute-force cost grows 100-fold from 1,000 to 100,000 points; the k-d tree cost grows from about 15 to about 24, roughly `O(log n)` per query. In 2-D with well-spread data, this is the dream case. Building costs `O(n log^2 n)` here because we re-sort at every level (a linear-time median selection brings it to `O(n log n)`).

## 5. The curse of dimensionality

Embeddings have hundreds or thousands of dimensions, not 2. Does the k-d tree still help? Run the same code on 2, 8 and 32 dimensions with 10,000 uniform random points and count how many points the tree examines (the result is still exact, checked against brute force):

```python
print("dims   avg points examined (of 10000)   fraction   nearest/farthest distance")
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

In 2-D the tree looks at 0.2 percent of the data; in 8-D about 7 percent; in 32-D it examines **every point**, so it is as slow as brute force (plus tree overhead).

Why: with `d` coordinates and only `n` points, a tree of depth `log2 n` can split on only `log2 n` of the coordinates, so with 10,000 points (about 13 levels) in 32 dimensions most axes are **never split at all**. And distances **concentrate**: the last column shows the nearest point is not much closer than the farthest (ratio 0.005 in 2-D, 0.45 in 32-D). When everything is nearly equally far away, the splitting plane is nearly always closer than the best point, so the pruning test never says "skip".

This is the **curse of dimensionality**, and it is why exact tree indexes are used for low-dimensional data (geometry, 2-D and 3-D positions, a few features) and **approximate nearest-neighbour** methods take over for embeddings, as described in the [retrieval lesson](../../12-ai-ml/llms-and-retrieval/02-retrieval-augmented-generation.md): IVF (cluster the vectors, search only the few nearest clusters) and HNSW (a layered graph you walk towards the query) accept that the answer may occasionally miss the true neighbour in exchange for examining a tiny fraction of the data. Practice problem 6 builds a tiny version of this trade by capping the number of nodes a k-d tree may visit.

## 6. The quadtree

A **point-region quadtree** splits a square into **four equal quadrants** (south-west, south-east, north-west, north-east) whenever it holds more than a chosen **capacity** of points. Crowded areas get subdivided deeply; empty areas stay as one big leaf. Unlike the k-d tree (which splits at the median of the data), the quadtree splits at the geometric **middle of the square**, so its shape depends on where space is crowded, not on the insertion order. In 3-D the same idea gives an **octree** with eight children.

```text
+-------------+-------------+      The unit square after inserting 7 points with capacity 2:
|             |             |      the south-west quadrant held 5 points, so it split again,
|     NW      |      NE     |      and its own south-west and north-east sub-quadrants split
|             |   * *       |      once more. The empty areas stay as single leaves.
+------+------+-------------+
| NW'  | NE'  |             |
+--+---+------+     SE      |
|SW|NE|  SE'  |             |
+--+--+-------+-------------+
```

The code below prints the real tree for those 7 points, then tests it on larger data.

```python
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
print(qt_demo.show())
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
#
```

(The ASCII square above is a sketch of the idea; the printed tree is the exact structure. Points 5 and 6 share the north-east quadrant, which holds exactly the capacity of 2, so it stays a leaf.)

Now a stress test on **clustered** data (90 percent of 5,000 points in two tight blobs), compared with brute force and with a grid:

```python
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
print(leaves, depth)
# 1426 10

r = random.Random(11)
checked = 0
for _ in range(200):
    lo = (r.random() * 0.9, r.random() * 0.9)
    hi = (lo[0] + r.random() * 0.1, lo[1] + r.random() * 0.1)
    assert sorted(qt.box(lo, hi)) == brute_box(cdata, lo, hi)
    checked += 1
print("box queries checked against brute force:", checked)
# box queries checked against brute force: 200

lo, hi = (0.70, 0.65), (0.80, 0.75)                # a window over the dense blob
reset(); hits = qt.box(lo, hi); print(len(hits), ops["nodes"], ops["pts"])
# 2241 897 2288
sparse_lo, sparse_hi = (0.40, 0.45), (0.50, 0.55)  # a window over an almost empty area
reset(); hits = qt.box(sparse_lo, sparse_hi); print(len(hits), ops["nodes"], ops["pts"])
# 7 41 20

# the same 5000 points in a uniform grid: cell size 0.05 is fine for the sparse area but overloaded in the blobs
gc = Grid(cdata, 0.05)
print(max(len(v) for v in gc.cells.values()), len(gc.cells))
# 600 308

# duplicates: max_depth stops the endless split
dup = QuadTree(0.0, 0.0, 1.0, capacity=2)
for i in range(10):
    dup.insert(i, (0.3, 0.3))
print(dup.stats(), len(dup.box((0.29, 0.29), (0.31, 0.31))))
# (37, 12) 10
```

Reading the numbers: the window over the dense blob returns 2,241 points and opens 897 nodes; the window over the empty area returns 7 points and opens only 41 nodes, examining 20 points, because the tree is shallow there. The grid, in contrast, has a single cell holding 600 points. The last test shows why `max_depth` is essential: 10 identical points can never be separated by splitting, so without the cap the tree would split forever (here it stops at depth 12 and keeps the duplicates together in one leaf).

## 7. Where it shows up in real systems

- **R-trees** are the database and GIS cousin: a balanced tree (like a B-tree) whose nodes store **bounding rectangles** of their children, so it indexes rectangles and polygons, not only points, and handles inserts and deletes while staying balanced. PostGIS (PostgreSQL's geographic extension) typically indexes geometry with a **GiST** index, which is an R-tree-style structure; SQLite has an R*Tree module too. A k-d tree is simpler and faster to build but is mostly for static points.
- **Geohash, S2 and H3** turn a location into a short cell identifier (a string or integer) so an ordinary B-tree or key-value store can index it: nearby places share a **prefix** or neighbouring ids. They are effectively a grid or quadtree whose cells are named, so a "within 1 km" query becomes "look up this cell and its neighbours". Geohash uses rectangular cells on a lat/lon grid; S2 (a project from Google) and H3 (from Uber) use cells on a sphere-based decomposition (squares from a cube and hexagons respectively). Check each library's documentation for precise cell sizes and edge behaviour.
- **Graphics and games:** **BVHs** (bounding volume hierarchies, trees of boxes around objects) accelerate ray tracing and collision detection; **octrees** divide 3-D scenes and voxel data; quadtrees handle 2-D collision broad phases and image regions. A game with thousands of moving objects often uses a plain grid for exactly the reason in section 3: rebuilding a grid every frame is cheap, rebuilding a balanced tree is not.
- **Machine learning:** libraries such as scikit-learn offer k-d tree and ball-tree neighbour searches for low-dimensional features; for high-dimensional embeddings, vector databases use IVF, HNSW and quantisation (section 5).

## 8. The latitude and longitude pitfall

Coordinates on Earth are angles, not metres on a flat sheet, and three things break a naive implementation:

1. **A degree of longitude shrinks towards the poles.** One degree of latitude is always about 111 km, but one degree of longitude is about 111 km only at the equator and shrinks with `cos(latitude)`.
2. **Distance on a sphere is not Euclidean on degrees.** The **haversine formula** gives the great-circle distance between two points.
3. **Longitude wraps around.** `179.9` and `-179.9` are 0.2 degrees apart, but numerically 359.8 apart.

```python
R_EARTH_KM = 6371.0088

def haversine_km(a, b):
    """Great-circle distance between (lat, lon) points in degrees on a sphere of mean Earth radius."""
    la1, lo1, la2, lo2 = map(math.radians, (a[0], a[1], b[0], b[1]))
    h = math.sin((la2 - la1) / 2) ** 2 + math.cos(la1) * math.cos(la2) * math.sin((lo2 - lo1) / 2) ** 2
    return 2 * R_EARTH_KM * math.asin(math.sqrt(h))

london, paris = (51.5074, -0.1278), (48.8566, 2.3522)
print(round(haversine_km(london, paris), 1))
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
print(round(euclid_deg(a, b), 1), round(haversine_km(a, b), 1))
# 359.8 22.2
```

The table shows the problem: at latitude 80 a degree of longitude is only 19.3 km but a degree of latitude is still 111.2 km, so "Euclidean distance on degrees" treats a 19 km east-west gap as if it were 111 km. How often does that change the **answer**? Count disagreements on seeded high-latitude data, then see a standard fix: convert each point to a 3-D unit vector, where straight-line (chord) distance is monotonic in great-circle distance, and index those vectors in the k-d tree from section 4. There is no antimeridian problem in 3-D, because `179.9` and `-179.9` map to nearby vectors.

```python
def to_xyz(p):
    la, lo = math.radians(p[0]), math.radians(p[1])
    return (math.cos(la) * math.cos(lo), math.cos(la) * math.sin(lo), math.sin(la))

def chord_to_km(chord):
    return 2 * R_EARTH_KM * math.asin(min(1.0, chord / 2))

print(round(chord_to_km(math.sqrt(dist2(to_xyz(a), to_xyz(b)))), 1))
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
print(wrong_deg, "of", len(queries))
# 110 of 300

# fix: index 3-D unit vectors in a k-d tree; chord distance is monotonic in great-circle distance
xyz = [to_xyz(p) for p in places]
tree3 = build_kd(xyz)
wrong_xyz = 0
for qq in queries:
    i_tree, _ = kd_nn(tree3, to_xyz(qq))
    best_true = min(range(len(places)), key=lambda i: haversine_km(places[i], qq))
    wrong_xyz += i_tree != best_true
print(wrong_xyz, "of", len(queries))
# 0 of 300
```

On this seeded data the naive degree-based search picked the wrong nearest place for 110 of 300 queries (the exact count depends on the data, and the gap is smaller near the equator), while the 3-D k-d tree matched the haversine brute force every time. Other common fixes: a bounding-box prefilter on latitude and longitude (with the wrap-around handled, see practice problem 5), then an exact haversine check; or a geohash/S2/H3 cell lookup.

## 9. Decision table

| Situation | Reach for | Why |
|-----------|-----------|-----|
| Fewer than a few thousand points, or one-off queries | brute force | simplest, correct, building an index costs more than it saves |
| Evenly spread 2-D/3-D points, queries of one typical radius, points move every frame | uniform grid | `O(1)` insert and move, trivial to write |
| Static low-dimensional points (2 to about 10 dims), nearest neighbour or k-NN | k-d tree | adapts to density, `O(log n)` in practice |
| Clustered 2-D/3-D data, collision broad phase, image regions | quadtree / octree | subdivides only where crowded |
| Rectangles or polygons, on-disk, inserts and deletes | R-tree (PostGIS GiST) | balanced, page-friendly, indexes extents |
| Latitude/longitude in a key-value store or SQL | geohash / S2 / H3 cell ids, or 3-D unit vectors | avoids degree distortion and wrap-around |
| Hundreds of dimensions (embeddings) | IVF, HNSW, or exact brute force on a small set | trees stop pruning (section 5) |

## 10. Common mistakes

- **Using a k-d tree on embeddings.** In 32 dimensions it already examined every point (section 5); it only adds overhead.
- **Treating latitude/longitude as flat x/y.** A degree of longitude is not a fixed distance, and longitude wraps at the antimeridian.
- **Forgetting the far side.** A nearest-neighbour search that only descends the near side and never checks the splitting plane returns wrong answers; the plane check is the correctness condition, not an optimisation.
- **Comparing against the plane with a real distance but the best with a squared distance** (or the reverse). Compare squared with squared, as the code does.
- **A grid cell size picked once and never revisited.** Too small wastes cells; too large degenerates to brute force; clustered data breaks any single size.
- **No depth limit in a quadtree.** Many identical points make it split forever.
- **Building a k-d tree by inserting sorted data one point at a time.** The tree becomes a linked list (practice problem 4). Build from the median instead, or rebuild periodically.
- **Not testing against brute force.** Spatial code has many off-by-one and `<` versus `<=` boundary cases; a few hundred seeded random queries compared with brute force catch nearly all of them.

## 11. Two real-world examples

These are illustrative scenarios, not accounts of specific companies.

1. **A food-delivery app finds nearby couriers.** Couriers move every few seconds, so the structure must absorb constant updates. A balanced tree would need rebalancing on each move; instead the service keeps a grid or a cell-id index (geohash, S2 or H3 style), with cells about the size of a typical search radius. "Couriers within 2 km" becomes "read this cell and its neighbours, then filter by exact haversine distance". The exact distance step matters because cells are only a coarse filter, and the longitude wrap-around is handled by the library.
2. **A photo-search feature ranks similar images.** Each image is a 512-dimensional embedding. The team first tries a k-d tree because "nearest neighbour" is its textbook use, then finds that queries examine almost every vector, just as in section 5. They switch to an approximate index (IVF to narrow down to a few clusters, or an HNSW graph) and measure **recall** against exact brute force on a sample of queries, accepting a small recall loss for a large reduction in vectors compared.

## 12. Practice

1. Write `kd_radius(root, q, r)` returning every point within distance `r` of `q`, pruning with the splitting plane. Test it against `brute_radius` on 100 seeded queries and print the number of nodes it visits for one query.
2. For 10,000 uniform points in the unit square, what cell size gives about 4 points per cell? Derive it, build the grid, and check the average points per non-empty cell.
3. Build k-d trees from 1, 3, 7 and 1,000 points and print their heights. What formula do the heights follow?
4. Insert 500 points **already sorted** into a k-d tree one by one (plain insertion, no rebalancing). Compare the height with the median-built tree. Why is the median build better?
5. A search window of `+-1` degree of longitude around `179.5` must also find points near `-179.5`. Write `lon_windows(lon, delta)` that returns one or two longitude intervals, and test it on `179.5` and `10.0`.
6. Add a **node budget** to the nearest-neighbour search: stop after visiting `budget` nodes and return the best point so far. On the 32-dimensional data from section 5, measure how often the answer equals the exact nearest neighbour for budgets 100, 1000 and 5000. What does this show about approximate search?

<details>
<summary>Solutions</summary>

1. ```python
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
   The far side is searched only when the circle crosses the splitting plane (`diff^2 <= r^2`). It matched brute force on all 100 queries and visited 150 of 10,000 nodes for the example.
2. ```python
   cell = math.sqrt(4 / len(pts))
   g2 = Grid(pts, cell)
   print(round(cell, 4), round(len(pts) / len(g2.cells), 2))
   # 0.02 4.08
   ```
   There are `1 / cell^2` cells, so points per cell is `n * cell^2`; setting that to 4 gives `cell = sqrt(4 / n) = 0.02`. The measured 4.08 is slightly above 4 because a few cells are empty and are not counted.
3. ```python
   print([kd_height(build_kd(random_points(n, 2, seed=n))) for n in (1, 3, 7, 1000)])
   # [1, 2, 3, 10]
   ```
   The height is `floor(log2 n) + 1`: choosing the median every time halves the problem, so the tree is as balanced as possible.
4. ```python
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
   Insertion order matters: the sorted input produces a tree of height 34 against 9 for the median build (it is not 500 because the second axis still splits points on alternate levels). A tall tree makes every query visit many more nodes. Median building (or periodic rebuilding) keeps the height near `log2 n`.
5. ```python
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
   Run the box query once per window and merge the results (then filter with the exact haversine distance).
6. ```python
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
   Examining 1 percent of the nodes finds the true neighbour 10 percent of the time, 10 percent of the nodes 48 percent, half of them 80 percent. This is **recall versus work**, the central trade-off of approximate search. A plain budget-limited tree is a poor way to do it in 32-D (IVF and HNSW reach high recall with far less work because they are built for it), but the shape of the trade-off is the same.

</details>

## 13. Check yourself

1. Why can a sorted list or a B-tree on one coordinate not answer "points near here" efficiently?
2. What is the one idea shared by grids, k-d trees and quadtrees?
3. How does a grid answer a radius query, and what happens if the cells are far too large?
4. In k-d tree nearest-neighbour search, when may the far side of a splitting plane be skipped?
5. Why is a max-heap used for k nearest neighbours, and what does its top element represent?
6. Why does a k-d tree stop helping around 32 dimensions?
7. How does a quadtree differ from a k-d tree in where it splits, and why does it need a maximum depth?
8. Why is Euclidean distance on latitude/longitude degrees wrong, and name two fixes?

<details>
<summary>Answers</summary>

1. One ordering keeps points close along one axis only; points that are close in 2-D can be far apart in the list, so a query would still have to scan almost everything.
2. Divide space into regions and skip every region that cannot contain an answer, instead of measuring the distance to every point.
3. It opens only the cells overlapping the query region (the circle's bounding box) and checks the points inside. With cells far too large each cell holds most of the data, so the query degenerates to brute force.
4. When the distance from the query to the splitting plane is larger than the distance to the best point found so far (for k-NN, the k-th best so far): every point on the far side is at least as far as the plane.
5. The heap keeps the k best candidates, with the worst of them on top. A new point only matters if it beats the top, and the top's distance is also the pruning bound for the far side.
6. With about `log2 n` levels the tree can split on only that many coordinates, and distances concentrate (nearest and farthest become similar), so the splitting plane is nearly always closer than the best point and nothing is pruned.
7. A k-d tree splits at the median of the points on one axis at a time; a quadtree splits a square at its geometric middle into four quadrants, and only when crowded. Identical (or extremely close) points can never be separated by splitting, so without a depth cap it would split forever.
8. A degree of longitude covers less ground away from the equator, so degrees do not map to constant distances, and longitude wraps at 180 degrees. Fixes: use the haversine formula for exact distance, index 3-D unit vectors (chord distance), or use geohash/S2/H3 cells with a final exact check.

</details>

[Back to Data Structures](../README.md)
