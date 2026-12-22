# k-d Trees and the Curse of Dimensionality

**Prerequisites:** [trees](../trees/README.md) (binary trees, recursion), [brute force and grids](01-grids-and-brute-force.md), [heaps](../heaps/README.md). Related: [retrieval-augmented generation](../../12-ai-ml/llms-and-retrieval/02-retrieval-augmented-generation.md).

## 1. In plain words

A **k-d tree** (k-dimensional tree) is a binary tree where each level splits the points by **one coordinate**, cycling through the axes: level 0 splits on `x`, level 1 on `y`, level 2 on `x` again. At each node the splitting point is the **median** along that axis, so about half the points go left and half go right, and the height is about `log2 n`.

It is like twenty questions. "Is it east of this line?" then "Is it north of that line?" Each answer halves the remaining candidates.

**Worked example, by hand.** Points `(2,3) (5,4) (9,6) (4,7) (8,1) (7,2)`. Their `x` values sorted are 2, 4, 5, 7, 8, 9. The median (index 3) is `(7,2)`, the root, splitting on `x = 7`. Left of it: `(2,3) (5,4) (4,7)`; right: `(9,6) (8,1)`. The next level splits on `y`: the left group's `y` values are 3, 4, 7, so `(5,4)` is its median.

## 2. Nearest neighbour with pruning

Go down the side of the splitting plane that contains the query first (the **near** side), because that is likely to hold the best point. On the way back up ask: *is the splitting plane closer to the query than the best point found so far?* If not, **everything on the far side is at least as far away**, so the whole subtree is skipped. Otherwise the far side might hide a better point and must be searched.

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
print(kd_height(tree))
# 14
reset()
print(kd_nn(tree, q), ops["nodes"], ops["dist"])
# (6855, 1.001325378259836e-05) 27 27
print(kd_knn(tree, q, 3))
# [(1.001325378259836e-05, 6855), (5.487448907828436e-05, 1215), (8.798070315068562e-05, 7770)]
print(brute_knn(pts, q, 3))
# [(1.001325378259836e-05, 6855), (5.487448907828436e-05, 1215), (8.798070315068562e-05, 7770)]
reset()
print(len(kd_box(tree, (0.4, 0.4), (0.45, 0.6))), ops["nodes"])
# 103 168
```

The k-d tree found the same nearest neighbour as brute force after visiting **27 nodes instead of 10,000**. The k-nearest version keeps a **max-heap of size k**: its top is the worst of the current best k, so it is the distance a new candidate must beat, and the same value controls pruning. The box query prunes differently: it visits the left child only if the box reaches left of the plane, and the right child only if it reaches right.

## 3. Differential test and scaling

Before trusting a structure, compare it with brute force on many seeded random queries in several dimensions. Then count how many points are examined as `n` grows.

```python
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

(Random floats have essentially no ties, so exact index equality with brute force is a fair test. With duplicate points the "nearest" index is ambiguous and you would compare distances.)

The brute-force cost grows 100-fold from 1,000 to 100,000 points; the k-d tree cost grows from about 15 to about 24, roughly `O(log n)` per query. In 2-D with well spread data this is the best case. Building costs `O(n log^2 n)` here because we re-sort at every level (linear-time median selection brings it to `O(n log n)`).

## 4. The curse of dimensionality

Embeddings have hundreds or thousands of dimensions. Does the k-d tree still help? Run the same code on 2, 8 and 32 dimensions with 10,000 uniform random points:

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

In 2-D the tree looks at 0.2 percent of the data; in 8-D about 7 percent; in 32-D it examines **every point**, so it does as much distance work as brute force, plus tree overhead.

Why: a tree of height 14 can split on at most 14 of the coordinates along any path, so with 32 dimensions most axes are **never split** on the way down. And distances **concentrate**: the last column shows the nearest point is not much closer than the farthest (ratio 0.005 in 2-D, 0.448 in 32-D). When everything is nearly equally far away, the splitting plane is nearly always closer than the best point, so the pruning test never says "skip".

This is the **curse of dimensionality**. Exact tree indexes are used for low-dimensional data, and **approximate nearest-neighbour** methods take over for embeddings, as in the [retrieval lesson](../../12-ai-ml/llms-and-retrieval/02-retrieval-augmented-generation.md): IVF (cluster the vectors, search only the nearest clusters) and HNSW (a layered graph you walk towards the query) accept an occasional miss in exchange for examining a small fraction of the data.

## 5. What changes in real systems

- **Libraries** such as scikit-learn and SciPy offer k-d trees; they store several points per leaf and keep nodes in arrays.
- **Static data suits them best.** Inserting one at a time can unbalance the tree, so systems rebuild periodically.
- **Other distances.** The pruning test relies on the plane distance being a lower bound on the true distance. It holds for Euclidean and Manhattan distance, but not for every similarity measure.
- **Ball trees** split into nested balls instead of boxes and can cope somewhat better with more dimensions.

## 6. Common mistakes

1. **Using a k-d tree on embeddings.** In 32 dimensions it already examined every point.
2. **Forgetting the far side.** Checking the plane is what makes the answer correct.
3. **Mixing distance and squared distance** in the plane test.
4. **Inserting sorted data one point at a time.** The tree gets very tall.
5. **Mishandling equal coordinates.** Points equal to the splitting value can be on either side after a median build, so a box query must test both with `<=` and `>=`.
6. **Not testing against brute force.**

## 7. Two real-world examples

*Both are illustrative scenarios, not accounts of specific companies.*

**A map editor** snaps a click to the nearest of many fixed survey points. The points change rarely, so a k-d tree built at load time answers each click after looking at a few dozen of them.

**A photo search** first tries a k-d tree on 512-dimensional embeddings, finds that queries examine almost every vector, and switches to an approximate index. The team measures **recall** against exact brute force on a sample of queries.

## 8. Practice

1. **Radius query.** Write `kd_radius(root, q, r)` returning every point within distance `r`, pruning with the splitting plane. Test it on 100 seeded queries.
2. **Heights.** Build trees from 1, 3, 7 and 1,000 points and print their heights. What formula do they follow?
3. **Sorted insertion.** Insert 500 sorted points one by one. Compare the height with the median build.
4. **Node budget.** Stop the nearest-neighbour search after `budget` nodes and measure on 32-D data how often the answer is exact.
5. **By hand.** In the six point example, which point is the root's right child?
6. **Farthest.** Can the splitting plane prune a *farthest* point search in the same way?

<details>
<summary>Solutions</summary>

1. The far side is searched only when the circle crosses the splitting plane.

```python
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

```python
print([kd_height(build_kd(random_points(n, 2, seed=n))) for n in (1, 3, 7, 1000)])
# [1, 2, 3, 10]
```

3. Plain insertion keeps whatever order it is given.

```python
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

```python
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

## 9. Check yourself

1. Which axis does level 3 split on in 2-D?
2. Why split at the median?
3. When may the far side of a splitting plane be skipped?
4. Why is a max-heap used for k nearest neighbours, and what is on top?
5. How does a box query decide which children to visit?
6. Why does a k-d tree stop helping around 32 dimensions?
7. What do IVF and HNSW give up, and what do they gain?

<details>
<summary>Answers</summary>

1. Level 3 is odd, so `y`.
2. It keeps the tree balanced, with height about `log2 n`.
3. When the squared distance to the plane is not smaller than the best squared distance (for k-NN, the k-th best so far).
4. It keeps the k best candidates with the worst on top: a new point must beat it, and it is the pruning bound.
5. Left if the box reaches left of the node's coordinate, right if it reaches right.
6. The tree splits only a few coordinates on any path, and distances become similar, so nothing gets pruned.
7. They give up exactness (some true neighbours are missed) to examine far fewer vectors.

</details>

[Back to Data Structures](../README.md)
