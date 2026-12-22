# Brute Force and Uniform Grids

**Prerequisites:** [hash tables](../hash-tables/README.md), [Big-O](../../01-complexity/big-o/README.md), [linear algebra](../../00-foundations/math-for-cs/linear-algebra.md) (distance between points).

## 1. In plain words

Two questions come up constantly once data has coordinates:

- **Range search:** "which restaurants are within 1 km of me?", "which sprites overlap this rectangle?"
- **Nearest-neighbour search** (NN, and k-NN for the k closest): "which taxi is closest?"

A normal index (a sorted list, a B-tree, a hash table) orders data along **one** axis. A spatial question constrains **several axes at once**. The idea behind spatial structures is to **cut space into regions and skip whole regions that cannot contain an answer**. A **uniform grid** does this with equal squares, like a chessboard laid over a map.

We measure speed by **counting operations** (distance calculations, cells opened), never by timing, so the numbers are the same on every machine.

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

Two details. We compare **squared** distances: `sqrt` is increasing, so the ordering is the same and we save the square root. And answering "13 points within 0.02" still cost 10,000 distance calculations: the work does not depend on the answer size. The goal of a spatial index is to make cost depend on the **answer and its neighbourhood**, not on `n`.

## 3. The uniform grid (spatial hashing)

Put each point in the cell that contains it: a dictionary from cell coordinates to a list of points. A range query only opens the cells that overlap the query region; a nearest-neighbour query opens the cell of the query point, then rings of cells around it until no unopened cell can hold something closer.

Worked example: the point `(0.37, 0.81)` with cell size `0.1` lands in cell `(3, 8)`, because `int(0.37 // 0.1) = 3` and `int(0.81 // 0.1) = 8`. Finding it again is one dictionary lookup.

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

**The stopping rule.** A cell in ring `k` is at least `(k - 1) * cell` away from the query. Once that lower bound exceeds the best distance, no further ring can help.

## 4. The cell-size trade-off

From the table above (10,000 uniform points, a radius 0.02 query):

| Cell size | What happens | Cost |
|-----------|--------------|------|
| Too small (0.005) | most cells hold about one point; a query opens many cells and memory goes to dictionary overhead | 100 cells opened |
| About right (0.02, near the query radius) | a handful of cells, a few points each | 16 cells, 61 points |
| Too large (0.1) | each cell is crowded, so opening one means scanning irrelevant points | 383 points |
| Far too large (0.5) | degenerates to brute force | 10,000 points |

A rule of thumb: pick the cell size near the typical query radius, so a 2-D query touches a handful of cells.

The grid's weakness is **uneven data**. If most points sit in a few dense blobs, those cells hold thousands of points while the rest are empty, and no single cell size is right everywhere:

```python
def clustered(n, seed):
    r = random.Random(seed)
    return [(r.gauss(0.3, 0.01), r.gauss(0.6, 0.01)) if r.random() < 0.9
            else (r.random(), r.random()) for _ in range(n)]

for name, data in (("uniform", pts), ("clustered", clustered(10_000, 4))):
    grid = Grid(data, 0.02)
    print(f"{name:<10} non-empty cells {len(grid.cells):>5}   fullest cell {max(map(len, grid.cells.values())):>5}")
# uniform    non-empty cells  2452   fullest cell    13
# clustered  non-empty cells   844   fullest cell  2095
```

## 5. Moving points

A grid's great strength is cheap change: moving a point means removing it from one bucket and adding it to another, and nothing needs rebalancing.

```python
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
print(changed, "of", len(position), "changed cell")
# 54 of 1000 changed cell
```

Most small moves stay inside a cell and cost only one dictionary write.

## 6. What changes in real systems

- **Games** often rebuild or update a grid every frame: it is cheap, whereas rebuilding a balanced tree is not.
- **Negative coordinates** work with `//`, which rounds down. Do not use `int(x / cell)`, which rounds towards zero and merges two cells around zero.
- **Memory.** A dictionary stores only non-empty cells; a fixed array is faster but pays for empty ones.
- **Distributed systems** use the cell id as a key for sharding and caching.

## 7. Common mistakes

1. **A cell size picked once and never revisited.**
2. **Checking only the query's own cell.** A neighbour may sit just across a boundary.
3. **Skipping the exact distance test.** Cells are a coarse filter, and a square is bigger than a circle.
4. **`int(x / cell)` with negative values.**
5. **Stopping the ring search at the first point found.** A point in the next ring can be closer.
6. **Assuming the data lies in the unit square.** `Grid.nn` above limits its rings to that case.
7. **Not testing against brute force.**

## 8. Two real-world examples

*Both are illustrative scenarios, not accounts of specific companies.*

**A delivery app finds nearby couriers.** Couriers move every few seconds, so the service keeps a grid with cells about the size of a typical search radius. "Couriers within 2 km" becomes "read this cell and its neighbours, then filter by exact distance".

**Collisions in a game.** Instead of testing every pair of objects, each object is tested only against those in its own and neighbouring cells.

## 9. Practice

1. **Cell size.** For 10,000 uniform points in the unit square, what cell size gives about 4 points per cell? Derive it and check.
2. **Which cell?** Which cell holds `(-0.05, 0.25)` with cell size 0.1?
3. **Count only.** Write `count_within(points, q, r)` using a grid.
4. **Close pairs.** Count all pairs closer than `d` without comparing every pair.
5. **Nearest k.** How would you change `Grid.nn` to return the k closest?
6. **Pairs cost.** How many pairs would brute force test for 2,000 points?

<details>
<summary>Solutions</summary>

1. There are `1 / cell^2` cells, so points per cell is `n * cell^2`; setting that to 4 gives `cell = sqrt(4 / n) = 0.02`.

```python
cell = math.sqrt(4 / len(pts))
g2 = Grid(pts, cell)
print(round(cell, 4), round(len(pts) / len(g2.cells), 2))
# 0.02 4.08
```

The measured value is slightly above 4 because a few cells are empty and not counted.

2. Floor division rounds down.

```python
print((int(-0.05 // 0.1), int(0.25 // 0.1)), int(-0.05 / 0.1))
# (-1, 2) 0
```

The cell is `(-1, 2)`; `int(x / cell)` would have said column 0.

3. Reuse the radius query.

```python
def count_within(grid, q, r):
    return len(grid.radius(q, r))

print(count_within(g, q, 0.05))
# 69
```

4. With cell size `d`, a partner can only be in the same or an adjacent cell.

```python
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

```python
print(2000 * 1999 // 2)
# 1999000
```

</details>

## 10. Check yourself

1. Why can a sorted list on one coordinate not answer "points near here" efficiently?
2. Why compare squared distances?
3. How does a grid answer a radius query?
4. What happens if the cells are far too large, or far too small?
5. When may the ring search stop?
6. Why do grids suit moving points?
7. Which kind of data defeats a uniform grid?

<details>
<summary>Answers</summary>

1. One ordering keeps points close along one axis only; points near each other in 2-D can be far apart in the list.
2. The order is unchanged and the square root is saved.
3. It opens the cells overlapping the circle's bounding box and checks the points inside exactly.
4. Too large: it degenerates to brute force. Too small: many nearly empty cells are opened.
5. When the nearest possible distance of the next ring exceeds the best found.
6. A move only changes one or two buckets; nothing is rebalanced.
7. Clustered data, where a few cells hold most points.

</details>

[Back to Data Structures](../README.md)
