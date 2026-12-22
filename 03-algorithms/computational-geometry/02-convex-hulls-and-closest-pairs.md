# Convex Hulls, Farthest Pairs and Closest Pairs

**Prerequisites:** [Orientation and polygons](01-orientation-and-polygons.md), [sorting](../sorting/README.md) and [divide and conquer](../divide-and-conquer/README.md).

## 1. In plain words

Hammer a nail at every point on a board and stretch a rubber band around them all: the band's outline is the **convex hull**. Once you have it, many questions about the cloud of points become easy, such as which two points are farthest apart. The opposite question, which two are **nearest**, needs a different idea: cut the plane in half and solve each side.

This lesson needs the cross product and the point-in-polygon test from the previous one, repeated here so that the code runs on its own.

```python
import random
import math

def cross(o, a, b):
    """Twice the signed area of triangle o, a, b."""
    return (a[0] - o[0]) * (b[1] - o[1]) - (a[1] - o[1]) * (b[0] - o[0])

def orient(o, a, b):
    c = cross(o, a, b)
    return (c > 0) - (c < 0)          # +1 left turn, -1 right turn, 0 collinear

def on_segment(p, a, b):
    return cross(a, b, p) == 0 and min(a[0], b[0]) <= p[0] <= max(a[0], b[0]) and min(a[1], b[1]) <= p[1] <= max(a[1], b[1])

def locate(p, poly):
    """'inside', 'boundary' or 'outside' for a simple polygon; exact for integer coordinates."""
    n, inside = len(poly), False
    for i in range(n):
        a, b = poly[i], poly[(i + 1) % n]
        if on_segment(p, a, b):
            return "boundary"
        if (a[1] > p[1]) != (b[1] > p[1]):           # half-open rule: edge crosses the horizontal line through p
            if cross(a, b, p) * (b[1] - a[1]) > 0:    # p lies to the left of the edge's crossing point
                inside = not inside
    return inside and "inside" or "outside"
```

## 2. Convex hull: Andrew's monotone chain

The **convex hull** of a set of points is the smallest convex polygon containing all of them. Picture hammering a nail at every point on a board and stretching a rubber band around them all: the band's shape is the hull. Its corners are some of the points.

**Andrew's monotone chain** builds it in `O(n log n)`:

1. Sort the points by x (then y).
2. Build the **lower hull** by scanning left to right, keeping a stack. For each new point, while the last two stack points and the new point do not make a left turn (`cross <= 0`), pop the top. Then push the new point.
3. Build the **upper hull** the same way scanning right to left.
4. Join the two chains, dropping the duplicated end points.

Why it works: a left-turn-only chain is exactly a convex chain. Popping on `<= 0` removes right turns (the point was inside) and also collinear points (so the hull has only true corners). The sort costs `O(n log n)`; the scans are `O(n)` because each point is pushed and popped at most once.

```python
def hull(points):
    """Andrew's monotone chain. Returns the hull counter-clockwise, collinear points dropped."""
    pts = sorted(set(points))
    if len(pts) <= 2:
        return pts
    def half(seq):
        h = []
        for p in seq:
            while len(h) >= 2 and cross(h[-2], h[-1], p) <= 0:    # pop on right turn or collinear
                h.pop()
            h.append(p)
        return h
    lower, upper = half(pts), half(reversed(pts))
    return lower[:-1] + upper[:-1]

demo = [(0, 0), (2, 0), (4, 0), (4, 4), (2, 2), (1, 3), (0, 4), (3, 1)]
print(hull(demo))
# [(0, 0), (4, 0), (4, 4), (0, 4)]
print(len(hull([(0, 0), (1, 1), (2, 2)])), hull([(0, 0), (1, 1), (2, 2)]))
# 2 [(0, 0), (2, 2)]
print(hull([(5, 5)]), hull([]))
# [(5, 5)] []
```

In `demo`, the point `(2,0)` lies on the bottom edge (collinear, dropped), and `(2,2)`, `(1,3)`, `(3,1)` are inside. Three collinear points give a degenerate two-point hull (the two extremes).

**Testing against a brute-force hull.** The brute force is `O(n^3)`: a pair `a, b` is on an edge line if every other point lies on its left or on it; keep the extreme points on each such line. A second checker verifies the two properties from the definition: every hull edge has all points on one side, and every hull vertex is a strict corner. On 300 seeded random sets of 1 to 25 integer points on a small grid (many duplicates and collinear points) the monotone chain agrees with both:

```python
def brute_hull_ok(points, h):
    pts = set(points)
    n = len(h)
    if n <= 2:
        return True                                      # degenerate hulls are compared with the reference set below
    for i in range(n):                                   # every hull edge has all points on its left or on it
        a, b = h[i], h[(i + 1) % n]
        if any(cross(a, b, p) < 0 for p in pts):
            return False
    corners = all(cross(h[i - 1], h[i], h[(i + 1) % n]) > 0 for i in range(n))
    return corners and set(h) <= pts

def true_hull_brute(points):
    """O(n^3) reference: a pair is an edge line if all other points are on one side."""
    pts = sorted(set(points))
    if len(pts) <= 2:
        return set(pts)
    verts = set()
    for a in pts:
        for b in pts:
            if a == b:
                continue
            side = [cross(a, b, p) for p in pts if p != a and p != b]
            if all(s >= 0 for s in side):
                line = [p for p in pts if cross(a, b, p) == 0]
                verts.add(min(line)); verts.add(max(line))
    return verts

random.seed(11)
fails = 0
for trial in range(300):
    n = random.randint(1, 25)
    pts = [(random.randint(0, 8), random.randint(0, 8)) for _ in range(n)]
    h = hull(pts)
    ref = true_hull_brute(pts)
    fails += (set(h) != ref) or (len(set(pts)) > 2 and not brute_hull_ok(pts, h))
print(fails)
# 0
```

**Graham scan** (the idea) is the older relative: pick the lowest point, sort the others by the *angle* around it, then scan with the same stack and the same pop-on-non-left-turn rule. It is also `O(n log n)`, but sorting by angle needs care with ties (several points at the same angle) and is easy to get wrong, which is why monotone chain, which sorts by plain coordinates, is the usual choice. A third family, **Jarvis march** (gift wrapping), repeatedly finds the next hull point and costs `O(n h)` for `h` hull points, which is better than sorting when the hull is tiny.

The 3D, higher-dimensional and output-sensitive versions exist (for example Chan's algorithm at `O(n log h)`), and the lower bound for the 2D hull is `Omega(n log n)` in general because it can sort.

Reusing `cross` and `hull`, we can test point in polygon against a simpler rule for convex shapes (all cross products non-negative):

```python
def inside_convex(p, h):
    return all(cross(h[i], h[(i + 1) % len(h)], p) >= 0 for i in range(len(h)))

random.seed(21)
agree = True
for _ in range(300):
    h = hull([(random.randint(0, 9), random.randint(0, 9)) for _ in range(8)])
    if len(h) < 3: continue
    p = (random.randint(-2, 11), random.randint(-2, 11))
    agree &= inside_convex(p, h) == (locate(p, h) != "outside")
print(agree)
# True
```

## 3. Gift wrapping (Jarvis march)

Start at the leftmost point (the lowest one if several tie), which is certainly on the hull. From the current hull point, find the point that has **every other point to its left**; that is the next corner. Repeat until you return to the start. Each step scans all `n` points, so the cost is `O(n h)` for `h` corners: excellent when the hull is tiny, quadratic when every point is a corner.

```python
def gift_wrap(points):
    pts = sorted(set(points))
    if len(pts) <= 2:
        return pts
    start = pts[0]
    h, current = [], start
    while True:
        h.append(current)
        nxt = pts[0] if pts[0] != current else pts[1]
        for p in pts:
            turn = cross(current, nxt, p)
            farther = math.dist(current, p) > math.dist(current, nxt)
            if turn < 0 or (turn == 0 and farther):           # p is to the right, or farther along the same line
                nxt = p
        current = nxt
        if current == start:
            return h

random.seed(12)
same = 0
for _ in range(300):
    pts = [(random.randint(0, 8), random.randint(0, 8)) for _ in range(random.randint(1, 20))]
    same += gift_wrap(pts) == hull(pts)
print(same, "of 300 identical to monotone chain")
# 300 of 300 identical to monotone chain
```

## 4. Rotating calipers: the farthest pair

The **diameter** of a point set is the largest distance between two of its points. The farthest pair must be two hull vertices (moving a point outward only increases distance). Everyday picture: clamp a pair of parallel callipers around the hull and rotate them around it. At each moment the two jaws touch an **antipodal pair** of vertices. As the jaws turn a full circle, only `O(h)` pairs are antipodal, so checking them all costs `O(h)` after the hull is built.

Implementation: for each hull edge `i`, the vertex farthest from that edge's line is the antipodal candidate `j`. As `i` moves counter-clockwise, `j` only moves forward, so a single pointer advances while the area (the absolute cross product, i.e. the distance from the edge line) keeps growing.

```python
def diameter_sq(points):
    """Largest squared distance between two points, by rotating calipers on the hull."""
    h = hull(points)
    n = len(h)
    if n == 1:
        return 0
    d2 = lambda p, q: (p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2
    if n == 2:
        return d2(h[0], h[1])
    best, j = 0, 1
    for i in range(n):
        a, b = h[i], h[(i + 1) % n]
        while abs(cross(a, b, h[(j + 1) % n])) > abs(cross(a, b, h[j])):   # the far side keeps rotating
            j = (j + 1) % n
        best = max(best, d2(a, h[j]), d2(b, h[j]))
    return best

def diameter_brute(points):
    pts = list(set(points))
    return max((p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2 for p in pts for q in pts)

random.seed(5)
mismatch = 0
for _ in range(500):
    pts = [(random.randint(-20, 20), random.randint(-20, 20)) for _ in range(random.randint(1, 40))]
    mismatch += diameter_sq(pts) != diameter_brute(pts)
print(mismatch, diameter_sq(demo))
# 0 32
```

We return the *squared* distance so everything stays an exact integer. For `demo` the farthest pair is `(0,0)` and `(4,4)` at squared distance 32. Checked against the all-pairs brute force on 500 seeded random sets, with no mismatches. The same sweep gives the minimum-width strip and the smallest bounding rectangle with small changes.

## 5. Closest pair of points: divide and conquer

Given `n` points, find the two nearest to each other. Brute force checks all `n(n-1)/2` pairs: `O(n^2)`. Everyday picture: split a city down the middle. The closest pair is either in the left half, in the right half, or **straddles** the dividing line. Solve the halves recursively; let `delta` be the smaller of the two answers. A straddling pair only matters if it is closer than `delta`, so both points must lie within `delta` of the dividing line: a **strip** of width `2 * delta`.

Inside the strip, sort the points by y and compare each with the ones above it. The key packing argument: for a point `p` in the strip, any better partner `q` must have a y that is less than `delta` above `p`, so `q` lies in a `delta`-tall, `2*delta`-wide rectangle. Cut it into eight `delta/2 x delta/2` cells. Each cell holds at most one point (two points in one cell would be closer than `delta`, but each half already has no pair closer than `delta`). So the rectangle holds at most 8 points, including `p`: **at most 7 neighbours** to check, not `n`. The strip pass is therefore `O(n)`.

To keep every level linear, the recursion returns its points already **sorted by y** (a merge, as in merge sort), instead of re-sorting. The recurrence is `T(n) = 2T(n/2) + O(n)`, which the [Master theorem](../divide-and-conquer/01-divide-and-conquer.md) solves to `O(n log n)` (the simpler version that re-sorts the strip at every level costs `O(n log^2 n)`).

```python
ops = 0

def closest_pair(points):
    """Squared distance of the closest pair, divide and conquer, O(n log n). Counts distance evaluations."""
    global ops
    ops = 0
    pts = sorted(points)
    def d2(p, q):
        global ops
        ops += 1
        return (p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2
    def solve(lo, hi):                       # works on pts[lo:hi]; returns (best, points sorted by y)
        global ops
        if hi - lo <= 3:
            seg = pts[lo:hi]
            best = min((d2(seg[i], seg[j]) for i in range(len(seg)) for j in range(i + 1, len(seg))), default=float("inf"))
            return best, sorted(seg, key=lambda p: p[1])
        mid = (lo + hi) // 2
        midx = pts[mid][0]
        bl, yl = solve(lo, mid)
        br, yr = solve(mid, hi)
        best = min(bl, br)
        merged, i, j = [], 0, 0              # merge by y, as in merge sort
        while i < len(yl) and j < len(yr):
            ops += 1
            if yl[i][1] <= yr[j][1]:
                merged.append(yl[i]); i += 1
            else:
                merged.append(yr[j]); j += 1
        merged += yl[i:] + yr[j:]
        strip = [p for p in merged if (p[0] - midx) ** 2 < best]       # within delta of the dividing line
        for i, p in enumerate(strip):
            for q in strip[i + 1:]:
                if (q[1] - p[1]) ** 2 >= best:                          # farther than delta in y: stop (at most ~7 survive)
                    break
                best = min(best, d2(p, q))
        return best, merged
    return solve(0, len(pts))[0]

def closest_brute(points):
    return min((p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2 for i, p in enumerate(points) for q in points[i + 1:])

random.seed(3)
bad = 0
for _ in range(400):
    pts = [(random.randint(0, 30), random.randint(0, 30)) for _ in range(random.randint(2, 60))]   # duplicates allowed
    bad += closest_pair(pts) != closest_brute(pts)
print(bad)
# 0

for n in (1000, 2000, 4000, 8000, 16000):
    pts = [(random.randint(0, 10**6), random.randint(0, 10**6)) for _ in range(n)]
    closest_pair(pts)
    print(n, ops, round(ops / (n * math.log2(n)), 2))
# 1000 9319 0.94
# 2000 20704 0.94
# 4000 45336 0.95
# 8000 98927 0.95
# 16000 213497 0.96
```

The 400 seeded random sets (small coordinate range, so duplicate points and ties occur) match the brute force. The counter counts distance evaluations plus merge steps, not time. Doubling `n` slightly more than doubles the count, and `ops / (n log2 n)` stays near 0.95: the growth is `n log n`, not `n^2` (which would multiply the count by four per doubling). Brute force at `n = 16000` would need about 128 million distance evaluations; the divide-and-conquer count is about 213 000.

### 5.1 A grid for evenly spread points

If points are spread evenly, a **grid** is a simple alternative. Insert points one at a time into square cells whose side is about the typical spacing, and compare each new point only with points in nearby cells. When the current best distance is `d`, anything closer lies within `ceil(d / cell)` cells. Clustered data, where most points share one cell, makes it quadratic.

```python
def closest_grid(points, cell):
    grid, best = {}, float("inf")
    for p in points:
        cx, cy = p[0] // cell, p[1] // cell
        reach = None if best == float("inf") else math.isqrt(best) // cell + 1
        if reach is None or (2 * reach + 1) ** 2 > len(grid):
            nearby = grid.values()                                  # cheaper to look at every occupied cell
        else:
            nearby = (grid.get((x, y), []) for x in range(cx - reach, cx + reach + 1) for y in range(cy - reach, cy + reach + 1))
        for bucket in nearby:
            for q in bucket:
                best = min(best, (p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2)
        grid.setdefault((cx, cy), []).append(p)
    return best

random.seed(13)
agree = 0
for _ in range(300):
    pts = [(random.randint(0, 200), random.randint(0, 200)) for _ in range(random.randint(2, 60))]
    agree += closest_grid(pts, 20) == closest_brute(pts)
print(agree, "of 300 agree with brute force")
# 300 of 300 agree with brute force
```

## 6. What changes in real systems

- Nearest-neighbour **queries** against a fixed set use a k-d tree, ball tree or spatial database index rather than recomputing.
- Outlines that may bend inwards need a concave hull, which has no single definition.
- Libraries handle precision for you; prefer them for floating-point data.

## 7. Common mistakes

- **Wrong pop condition:** popping on `< 0` instead of `<= 0` keeps collinear points on the hull; mixing the two between the chains gives duplicates.
- **Forgetting degenerate inputs:** empty, one point, all collinear, duplicates.
- **Square roots too early.** Compare squared distances.
- **Strip sorted by x, not y**, in closest pair: the constant-neighbours argument needs y order.
- Assuming the farthest pair and the closest pair both lie on the hull. Only the farthest pair does.

## 8. Two real-world examples

*Outlining a delivery area.* A shop plots recent delivery addresses and draws their convex hull to sketch the region it serves. The sketch overstates the area wherever the addresses curve around a lake or park, which the planner should remember.

*Flagging aircraft that are too near.* A simulation checks each time step for the closest pair of aircraft positions. Sorting and dividing avoids comparing every aircraft with every other (real air traffic systems work in three dimensions and use more elaborate methods).

## 9. Practice

1. Write `hull_perimeter_area(points)` returning the hull's perimeter (rounded to 4 places) and area. Test on `demo` and on `[(0,0), (3,0), (3,4), (1,1)]`.
2. Show that for a convex polygon, "all cross products non-negative" agrees with ray casting.
3. Write a hull that **keeps** collinear boundary points.
4. Count the hull corners of 1,000 seeded random points in a square. What does this say about gift wrapping?
5. Find the closest pair itself (the two points), not just the distance, by brute force, and confirm its distance matches `closest_pair`.
6. Use the hull to find the point of a set that is farthest from the line through `(0,0)` and `(10,0)` above it.

<details>
<summary>Solutions</summary>

1. Hull, then edge lengths and the shoelace formula.

```python
def hull_perimeter_area(points):
    h = hull(points)
    n = len(h)
    per = sum(math.dist(h[i], h[(i + 1) % n]) for i in range(n))
    area = sum(h[i][0] * h[(i + 1) % n][1] - h[(i + 1) % n][0] * h[i][1] for i in range(n)) / 2
    return round(per, 4), area
print(hull_perimeter_area(demo))
# (16.0, 16.0)
print(hull_perimeter_area([(0, 0), (3, 0), (3, 4), (1, 1)]))
# (12.0, 6.0)
```

The second hull is the 3-4-5 right triangle.

2. This is the check at the end of section 2: `inside_convex` agreed with `locate` on seeded random hulls. The convex test is `O(h)` and needs no ray.

3. Pop only on a strict right turn. (All-collinear input needs a special case, since both chains would walk the same line.)

```python
def hull_keep_collinear(points):
    pts = sorted(set(points))
    if all(cross(pts[0], pts[-1], p) == 0 for p in pts):
        return pts
    def half(seq):
        h = []
        for p in seq:
            while len(h) >= 2 and cross(h[-2], h[-1], p) < 0:
                h.pop()
            h.append(p)
        return h
    return half(pts)[:-1] + half(reversed(pts))[:-1]
print(hull_keep_collinear(demo))
# [(0, 0), (2, 0), (4, 0), (4, 4), (0, 4)]
```

4. Random points in a square have very few hull corners, so `n h` is close to linear here.

```python
random.seed(14)
cloud = [(random.randint(0, 10**6), random.randint(0, 10**6)) for _ in range(1000)]
print(len(hull(cloud)))
# 18
```

5. Take the minimum over all pairs by squared distance.

```python
def closest_two(points):
    pairs = ((p, q) for i, p in enumerate(points) for q in points[i + 1:])
    return min(pairs, key=lambda pq: (pq[0][0] - pq[1][0]) ** 2 + (pq[0][1] - pq[1][1]) ** 2)

sample = [(0, 0), (9, 9), (3, 4), (8, 7), (1, 6)]
p, q = closest_two(sample)
print(p, q, (p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2 == closest_pair(sample))
# (9, 9) (8, 7) True
```

6. An extreme point in any direction is a hull corner, so only corners need checking.

```python
h = hull([(1, 1), (4, 6), (7, 3), (9, 2), (5, 5)])
print(max(h, key=lambda p: cross((0, 0), (10, 0), p)))
# (4, 6)
```

</details>

## 10. Check yourself

1. What is a convex hull?
2. Why does monotone chain pop on `cross <= 0`, and what is its running time?
3. How do you test a hull routine against its definition?
4. When is gift wrapping better than sorting?
5. Why must the farthest pair be hull vertices?
6. What do rotating calipers save?
7. In closest pair, why is each strip point compared with only a constant number of neighbours?

<details>
<summary>Answers</summary>

1. The smallest convex polygon containing all the points.
2. It removes right turns and collinear points, leaving only true corners. The sort dominates: `O(n log n)`.
3. Every edge has all points on one side, every vertex is a strict corner, and the vertices are input points.
4. When the number of corners is very small, since it costs `O(n h)`.
5. The distance from a fixed point is maximised at a corner of the hull.
6. They check only antipodal pairs, in `O(h)` rather than all `h^2` pairs.
7. A better partner lies in a `delta` by `2*delta` rectangle, which can hold only a few points because each half has none closer than `delta`.

</details>

[Back to Algorithms](../README.md)
