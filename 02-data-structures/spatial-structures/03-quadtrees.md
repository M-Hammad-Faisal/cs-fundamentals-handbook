# Quadtrees: Subdivide Only Where It Is Crowded

**Prerequisites:** [trees](../trees/README.md), [brute force and grids](01-grids-and-brute-force.md), [heaps](../heaps/README.md). Related: [k-d trees](02-kd-trees.md).

## 1. In plain words

A **point-region quadtree** splits a square into **four equal quadrants** (south-west, south-east, north-west, north-east) whenever it holds more than a chosen **capacity** of points. Crowded areas get subdivided deeply; empty areas stay as one big leaf. It is like a city map with insets: the centre gets a zoomed-in panel, the countryside does not.

A k-d tree splits at the **median of the data**; a quadtree splits at the **middle of the square**. So the quadtree's shape depends on where the points are, not on the order they were inserted. In 3-D the same idea gives an **octree** with eight children.

## 2. The code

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
```

Read it as directions: the root split; its south-west quadrant held five points so it split again, and that quadrant's own south-west split once more. The empty areas stay as single leaves. Points 5 and 6 share the north-east quadrant, which holds exactly the capacity of 2, so it stays a leaf.

**A range query** skips every square that does not touch the query box. That one test is the whole speed-up.

## 3. Clustered data

A stress test on data where 90 percent of 5,000 points sit in two tight blobs:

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
```

The window over the dense blob returns 2,241 points and opens 897 nodes. The window over the nearly empty area returns 7 points and opens only 41 nodes, examining 20 points, because the tree is shallow there.

A uniform grid on the same data has one cell holding hundreds of points:

```python
cells = defaultdict(int)
for x, y in cdata:
    cells[(int(x // 0.05), int(y // 0.05))] += 1
print(max(cells.values()), len(cells))
# 600 308
```

## 4. Choosing the capacity

A small capacity gives a deep tree with many nodes to visit; a large one gives crowded leaves to scan.

```python
print("capacity   leaves   depth   nodes opened   points examined")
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
```

## 5. Duplicates and the depth cap

Identical points can never be separated by splitting. Without a maximum depth the tree would split for ever.

```python
dup = QuadTree(0.0, 0.0, 1.0, capacity=2)
for i in range(10):
    dup.insert(i, (0.3, 0.3))
print(dup.stats(), len(dup.box((0.29, 0.29), (0.31, 0.31))))
# (37, 12) 10
```

It stops at depth 12 and keeps the duplicates together in one leaf.

**Points outside the root square** are another edge case. `insert` still files them into the nearest quadrant, but queries prune by the square's edges, so they can be missed:

```python
edge = QuadTree(0.0, 0.0, 1.0, capacity=1)
for i, p in enumerate([(0.2, 0.2), (0.8, 0.8), (1.5, 1.5)]):
    edge.insert(i, p)
print(edge.box((1.4, 1.4), (1.6, 1.6)))
# []
```

The point is stored but not found. Choose a root square that covers all data, or reject points outside it.

## 6. Nearest neighbour: best square first

Keep a priority queue of squares ordered by their **smallest possible distance** to the query. Always open the closest square next. As soon as that distance is not smaller than the best point found, nothing left can win.

```python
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
print(qt_nn(qt, (0.5, 0.5))[0], ops["nodes"], ops["pts"])
# 915 14 20
```

It matched brute force on 200 queries. The same **best-first** pattern works for k-d trees and R-trees.

## 7. What changes in real systems

- **R-trees** are the database and GIS relative: balanced trees whose nodes store **bounding rectangles** of their children, so they index rectangles and polygons and handle inserts and deletes. PostGIS typically indexes geometry with a **GiST** index, which is R-tree-like; SQLite has an R*Tree module.
- **Graphics and games** use **bounding volume hierarchies** (trees of boxes around objects) for ray tracing and collision detection, and **octrees** for 3-D scenes and voxels.
- **Images** can be compressed by splitting a square until each piece is nearly one colour.
- **Moving objects** must be removed and reinserted, and empty branches merged; a grid is often simpler.

## 8. Common mistakes

1. **No depth limit**, so duplicates split for ever.
2. **A root square that does not cover the data.**
3. **Inconsistent boundary rules.** A point on the midline must go to exactly one child (here the upper one, using `>=`).
4. **Testing children before testing the square** against the query, which loses the pruning.
5. **A capacity of 1 on clustered data**, which creates many tiny nodes.
6. **Stopping a nearest-neighbour search at the first leaf.** A neighbouring square may hold a closer point.

## 9. Two real-world examples

*Both are illustrative scenarios, not accounts of specific companies.*

**A map with thousands of pins** shows one marker per crowded square when zoomed out. The quadtree level matches the zoom level.

**A 2-D shooter** finds which bullets might hit which enemies by asking the tree for objects in the box around each bullet.

## 10. Practice

1. **Count.** Write `count_points(node)` returning the number of stored points.
2. **Radius.** Use `box` and an exact distance test to answer a radius query.
3. **Depth.** Two points are 0.001 apart. Roughly how deep must a capacity 1 quadtree go to separate them?
4. **Contained squares.** If a square lies entirely inside the query box, what work can be saved?
5. **Octree.** How many children does a node have in 3-D and in `d` dimensions?
6. **Leaf list.** Write `leaf_sizes(node)` and report the largest leaf of `qt`.

<details>
<summary>Solutions</summary>

1. Sum over the children, or take the leaf's length.

```python
def count_points(node):
    if node.children is None:
        return len(node.items)
    return sum(count_points(c) for c in node.children)

print(count_points(qt), count_points(qt_demo))
# 5000 7
```

2. The box is a coarse filter; the distance is exact.

```python
def radius_query(tree, points, q, r):
    cand = tree.box((q[0] - r, q[1] - r), (q[0] + r, q[1] + r))
    return sorted(i for i in cand if math.dist(points[i], q) <= r)

print(len(radius_query(qt, cdata, (0.75, 0.7), 0.01)))
# 290
```

3. The side at depth `k` is `2^-k`. Points 0.001 apart certainly separate once the square's diagonal is below 0.001, which needs `k = 11`; depending on where the midlines fall, they may separate much earlier.

```python
print(next(k for k in range(30) if math.sqrt(2) * 2 ** -k < 0.001))
# 11
```

4. All its points qualify, so they can be collected with no per-point test (and if each node stores a count, counting needs no descent at all).
5. Eight in 3-D, `2^d` in `d` dimensions, which is why the idea does not scale to many dimensions.
6. Recurse and collect.

```python
def leaf_sizes(node):
    if node.children is None:
        return [len(node.items)]
    return [s for c in node.children for s in leaf_sizes(c)]

print(max(leaf_sizes(qt)), sum(leaf_sizes(qt)))
# 8 5000
```

</details>

## 11. Check yourself

1. When does a quadtree node split?
2. How does a quadtree differ from a k-d tree in where it splits?
3. Why does it need a maximum depth?
4. What test lets a range query skip a whole subtree?
5. What order does best-first nearest-neighbour search open squares in, and when does it stop?
6. What happens to a point outside the root square?
7. What does an R-tree index that a point quadtree does not?

<details>
<summary>Answers</summary>

1. When a leaf holds more than its capacity and is not at the maximum depth.
2. At the geometric middle into four quadrants, not at the median of the data on one axis.
3. Identical or extremely close points can never, or only very deeply, be separated.
4. The square does not overlap the query box.
5. By smallest possible distance; it stops when that is not smaller than the best found.
6. It is filed into a quadrant, but queries may prune that square and miss it.
7. Extents such as rectangles and polygons.

</details>

[Back to Data Structures](../README.md)
