# Spatial Data Structures

How to answer "what is near here?" without measuring the distance to everything.

## Detailed lessons

- [Brute force and uniform grids](01-grids-and-brute-force.md): the baseline, spatial hashing, cell size, moving points
- [k-d trees and the curse of dimensionality](02-kd-trees.md): median splits, pruning, k nearest neighbours
- [Quadtrees](03-quadtrees.md): adaptive subdivision, clustered data, best-first search
- [Places on Earth](04-geographic-coordinates.md): haversine distance, the antimeridian, geohash

The rest of this page is the concept overview and quick reference.

## 1. The problem

- **Range search:** which points are inside this box or circle?
- **Nearest neighbour:** which point is closest (or which k)?

A sorted list, B-tree or hash table orders data along **one** axis. A spatial question constrains several at once. It is like a library shelved by title: perfect for finding a book by name, useless for "all books near the window".

## 2. The one idea

**Cut space into regions and skip every region that cannot contain an answer.** To find the nearest coffee shop you look at your own neighbourhood and the ones next to it, not at every shop in the country.

| Structure | How it cuts space | Best for |
|-----------|-------------------|----------|
| Brute force | does not cut | small data, high dimensions, a correct baseline |
| Uniform grid (spatial hash) | equal square cells | evenly spread or fast-moving points |
| k-d tree | alternating median splits, one axis at a time | static points in few dimensions |
| Quadtree (octree in 3-D) | a crowded square into four quadrants | clustered 2-D data |
| R-tree | nested bounding rectangles | rectangles and polygons in databases |

## 3. Start with brute force

```python
import math

points = [(2, 3), (5, 4), (9, 6), (4, 7), (8, 1), (7, 2)]
q = (9, 2)
print(min(points, key=lambda p: math.dist(p, q)))
# (8, 1)
print([p for p in points if math.dist(p, q) <= 4])
# [(9, 6), (8, 1), (7, 2)]
```

It is `O(n)` per query, always right, and the reference to test everything else against.

## 4. Grids: bucket by cell

```python
from collections import defaultdict

cells = defaultdict(list)
for x, y in points:
    cells[(x // 4, y // 4)].append((x, y))

def nearby(p):
    cx, cy = p[0] // 4, p[1] // 4
    return sorted(pt for gx in (cx - 1, cx, cx + 1) for gy in (cy - 1, cy, cy + 1)
                  for pt in cells.get((gx, gy), []))

print(nearby(q))
# [(4, 7), (5, 4), (7, 2), (8, 1), (9, 6)]
```

Only the query's cell and its eight neighbours are read. The cell size should be near the typical search radius.

## 5. Trees: split where the data is

A **k-d tree** splits on `x`, then `y`, then `x`, always at the median. It prunes a side when the splitting line is farther than the best point found. A **quadtree** splits a square into four at its middle, only when crowded.

```text
k-d tree for the six points        quadtree: split only where crowded

          (7,2)  split x           +-----------+-----+-----+
         /      \                  |           |  .  |  .  |
    (5,4) y    (9,6) y             |     .     +-----+-----+
    /    \      /                  |           |  .  |  .  |
 (2,3)  (4,7) (8,1)                +-----------+-----+-----+
                                   |           |           |
                                   |           |     .     |
                                   +-----------+-----------+
```

## 6. Many dimensions

Trees rely on being able to skip regions. With dozens of dimensions, the nearest and farthest points are at similar distances and almost nothing can be skipped. This is the **curse of dimensionality**, and it is why embedding search uses **approximate** methods (IVF, HNSW).

```python
import random

r = random.Random(0)
for d in (2, 32, 512):
    data = [[r.random() for _ in range(d)] for _ in range(500)]
    query = [r.random() for _ in range(d)]
    dist = [math.dist(p, query) for p in data]
    print(d, round(min(dist) / max(dist), 2))
# 2 0.03
# 32 0.53
# 512 0.86
```

The ratio of nearest to farthest rises towards 1 as the dimension grows.

## 7. Choosing

| Situation | Reach for |
|-----------|-----------|
| A few thousand points or one-off queries | brute force |
| Evenly spread or moving points, one typical radius | uniform grid |
| Static points, about 2 to 10 dimensions | k-d tree |
| Clustered 2-D or 3-D data | quadtree or octree |
| Rectangles or polygons, on disk, with updates | R-tree |
| Latitude and longitude | cell codes, or 3-D unit vectors |
| Hundreds of dimensions | IVF, HNSW, or brute force on a small set |

## 8. Where they appear

Maps and ride services (cell indexes), PostGIS and SQLite (R-tree style indexes), games and ray tracing (grids, octrees, bounding volume hierarchies), machine learning libraries (k-d and ball trees) and vector databases (approximate search).

## 9. Common mistakes

1. Using a k-d tree on embeddings.
2. Treating latitude and longitude as flat coordinates.
3. Searching only the query's own cell or side.
4. Comparing a squared distance with a plain one.
5. Building a clever index without testing it against brute force.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is the shared idea? | Divide space into regions and skip those that cannot contain an answer. |
| How does a grid answer a radius query? | Open only the cells overlapping the circle's bounding box, then check exact distance. |
| Good grid cell size? | About the typical query radius. |
| How does a k-d tree find nearest neighbours? | Descend the near side first, then search the far side only if the splitting plane is closer than the best match. |
| Why do k-d trees fail in high dimensions? | Distances become similar, so little can be pruned (curse of dimensionality); approximate methods take over. |
| Quadtree versus grid? | A quadtree adapts to uneven density; a grid is simpler and cheaper to update when points are spread evenly. |
| Quadtree versus k-d tree? | The quadtree splits a square at its middle into four; the k-d tree splits at the data median on one axis. |
| What does an R-tree index? | Bounding rectangles, so shapes as well as points. |
| Why is Euclidean distance on degrees wrong? | Longitude degrees shrink towards the poles and wrap at 180. |

Back to the [part overview](../README.md).
