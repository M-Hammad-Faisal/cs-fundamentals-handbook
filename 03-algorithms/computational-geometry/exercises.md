# Computational Geometry: Exercises

These problems go with the [Computational Geometry lesson](README.md). Try each one before opening its solution.

## Problems

### Orientation, Polygons and Segment Intersection

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from fractions import Fraction
import random, math

def cross(o, a, b):
    """Twice the signed area of triangle o, a, b."""
    return (a[0] - o[0]) * (b[1] - o[1]) - (a[1] - o[1]) * (b[0] - o[0])

def orient(o, a, b):
    c = cross(o, a, b)
    return (c > 0) - (c < 0)          # +1 left turn, -1 right turn, 0 collinear

# 12
# 1 -1 0

# decimals that are collinear on paper (all three lie on y = 3x)
p, q, r = (0.1, 0.3), (0.2, 0.6), (0.4, 1.2)
# -1.3877787807814457e-17
P, Q, R = [(Fraction(str(x)), Fraction(str(y))) for x, y in (p, q, r)]
# 0

# the stored floats are NOT exactly on a line; floats lose even the sign
o = (0.762280082457942, 0.0021060533511106927)
a = (1.2076672765127434, 0.7236460856918933)
b = (1.653054470567545, 1.4451861180326757)
# 0.0
exact = cross(*[tuple(map(Fraction, pt)) for pt in (o, a, b)])
# -1.29554947480635e-16 -1

def area2(poly):
    """Twice the signed area (positive when vertices run counter-clockwise)."""
    n = len(poly)
    return sum(poly[i][0] * poly[(i + 1) % n][1] - poly[(i + 1) % n][0] * poly[i][1] for i in range(n))

square = [(0, 0), (4, 0), (4, 4), (0, 4)]
lshape = [(0, 0), (4, 0), (4, 2), (2, 2), (2, 4), (0, 4)]
# 16.0 12.0 -16.0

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

# ['inside', 'outside', 'boundary', 'boundary', 'boundary', 'boundary', 'outside', 'outside', 'inside', 'inside']

def segments_intersect(p1, p2, p3, p4):
    d1, d2 = orient(p3, p4, p1), orient(p3, p4, p2)
    d3, d4 = orient(p1, p2, p3), orient(p1, p2, p4)
    if d1 != d2 and d3 != d4:
        return True                                   # proper crossing (or a T-touch)
    return (d1 == 0 and on_segment(p1, p3, p4)) or (d2 == 0 and on_segment(p2, p3, p4)) \
        or (d3 == 0 and on_segment(p3, p1, p2)) or (d4 == 0 and on_segment(p4, p1, p2))

# True
# True
# True
# False
# True
# False

def seg_brute(p1, p2, p3, p4):
    """Reference: exact test using Fractions and parameters (independent of orient)."""
    (x1, y1), (x2, y2), (x3, y3), (x4, y4) = p1, p2, p3, p4
    dx1, dy1, dx2, dy2 = x2 - x1, y2 - y1, x4 - x3, y4 - y3
    den = dx1 * dy2 - dy1 * dx2
    if den != 0:
        t = Fraction((x3 - x1) * dy2 - (y3 - y1) * dx2, den)
        u = Fraction((x3 - x1) * dy1 - (y3 - y1) * dx1, den)
        return 0 <= t <= 1 and 0 <= u <= 1
    if (x3 - x1) * dy1 - (y3 - y1) * dx1 != 0:
        return False                                   # parallel, different lines
    def key(p): return (p[0], p[1])
    a, b = sorted([p1, p2], key=key); c, d = sorted([p3, p4], key=key)
    return max(key(a), key(c)) <= min(key(b), key(d))

random.seed(7)
bad = 0
for _ in range(20000):
    pts = [(random.randint(0, 4), random.randint(0, 4)) for _ in range(4)]
    if pts[0] == pts[1] or pts[2] == pts[3]:
        continue
    bad += segments_intersect(*pts) != seg_brute(*pts)
# 0

def boundary_points(poly):
    return sum(math.gcd(poly[(i + 1) % len(poly)][0] - a[0], poly[(i + 1) % len(poly)][1] - a[1]) for i, a in enumerate(poly))

def interior_points(poly):
    xs, ys = [p[0] for p in poly], [p[1] for p in poly]
    return sum(locate((x, y), poly) == "inside" for x in range(min(xs), max(xs) + 1) for y in range(min(ys), max(ys) + 1))

for poly in (square, lshape, [(0, 0), (7, 1), (3, 6)]):
    b, i = boundary_points(poly), interior_points(poly)
    print("B", b, "I", i, "| Pick", i + b / 2 - 1, "| shoelace", abs(area2(poly)) / 2)
# B 16 I 9 | Pick 16.0 | shoelace 16.0
# B 16 I 5 | Pick 12.0 | shoelace 12.0
# B 5 I 18 | Pick 19.5 | shoelace 19.5
```

</details>

1. Write `tri_area2(a, b, c)` returning twice the triangle area as an integer, and use it on `(0,0), (5,1), (2,6)`.
2. Write `is_convex(poly)` for a simple polygon given in order, tolerating collinear consecutive vertices.
3. Decide in `O(n^2)` whether any three of `n` integer points are collinear, and check against brute force.
4. Write `point_line_side(p, a, b)` returning `"left"`, `"right"` or `"on"`.
5. Compute the perimeter of the L-shape and the number of boundary lattice points. Why are they equal here?
6. Decide whether the closed path `(0,0), (4,4), (4,0), (0,4)` is simple by testing non-adjacent edges.

<details>
<summary>Solutions</summary>

1. The cross product is twice the signed area; take its absolute value.

```python no-run
def tri_area2(a, b, c): return abs(cross(a, b, c))
print(tri_area2((0, 0), (5, 1), (2, 6)))
# 28
```

So the area is 14.

2. All turns must go the same way.

```python no-run
def is_convex(poly):
    n = len(poly)
    signs = {orient(poly[i], poly[(i + 1) % n], poly[(i + 2) % n]) for i in range(n)}
    signs.discard(0)
    return len(signs) <= 1
print(is_convex(square), is_convex(lshape))
# True False
```

The L-shape has a reflex corner at `(2,2)`.

3. From each point, reduce the direction to every later point by the gcd and give it a canonical sign; a repeat means three collinear points.

```python no-run
def has_three_collinear(points):
    pts = list(set(points))
    for i, p in enumerate(pts):
        seen = set()
        for q in pts[i + 1:]:
            dx, dy = q[0] - p[0], q[1] - p[1]
            g = math.gcd(dx, dy)
            dx, dy = dx // g, dy // g
            if dx < 0 or (dx == 0 and dy < 0):
                dx, dy = -dx, -dy
            if (dx, dy) in seen:
                return True
            seen.add((dx, dy))
    return False

def collinear_brute(points):
    pts = list(set(points))
    return any(cross(a, b, c) == 0 for i, a in enumerate(pts) for j, b in enumerate(pts[i + 1:], i + 1) for c in pts[j + 1:])

random.seed(4)
print(all(has_three_collinear(ps) == collinear_brute(ps) for ps in ([(random.randint(0, 6), random.randint(0, 6)) for _ in range(random.randint(1, 8))] for _ in range(300))))
# True
print(has_three_collinear([(0, 0), (1, 1), (5, 2), (2, 2)]))
# True
```

```

4. Map the orientation to a word.

```python no-run
def point_line_side(p, a, b):
    return {1: "left", -1: "right", 0: "on"}[orient(a, b, p)]
print(point_line_side((1, 3), (0, 0), (4, 4)), point_line_side((3, 1), (0, 0), (4, 4)), point_line_side((9, 9), (0, 0), (4, 4)))
# left right on
```

5. Every edge is horizontal or vertical, so its length equals the number of unit lattice steps.

```python no-run
perimeter = sum(math.dist(lshape[i], lshape[(i + 1) % 6]) for i in range(6))
print(perimeter, boundary_points(lshape))
# 16.0 16
```

6. Test each pair of edges that do not share an endpoint.

```python no-run
def is_simple(poly):
    n = len(poly)
    return not any(segments_intersect(poly[i], poly[(i + 1) % n], poly[j], poly[(j + 1) % n])
                   for i in range(n) for j in range(i + 2, n) if not (i == 0 and j == n - 1))

bowtie = [(0, 0), (4, 4), (4, 0), (0, 4)]
print(is_simple(bowtie), is_simple(square), area2(bowtie))
# False True 0
```

It is not simple, and its signed area cancels to zero.

</details>

### Convex Hulls, Farthest Pairs and Closest Pairs

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# [(0, 0), (4, 0), (4, 4), (0, 4)]
# 2 [(0, 0), (2, 2)]
# [(5, 5)] []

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
# 0

def inside_convex(p, h):
    return all(cross(h[i], h[(i + 1) % len(h)], p) >= 0 for i in range(len(h)))

random.seed(21)
agree = True
for _ in range(300):
    h = hull([(random.randint(0, 9), random.randint(0, 9)) for _ in range(8)])
    if len(h) < 3: continue
    p = (random.randint(-2, 11), random.randint(-2, 11))
    agree &= inside_convex(p, h) == (locate(p, h) != "outside")
# True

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
# 300 of 300 identical to monotone chain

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
# 0 32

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
# 300 of 300 agree with brute force
```

</details>

1. Write `hull_perimeter_area(points)` returning the hull's perimeter (rounded to 4 places) and area. Test on `demo` and on `[(0,0), (3,0), (3,4), (1,1)]`.
2. Show that for a convex polygon, "all cross products non-negative" agrees with ray casting.
3. Write a hull that **keeps** collinear boundary points.
4. Count the hull corners of 1,000 seeded random points in a square. What does this say about gift wrapping?
5. Find the closest pair itself (the two points), not just the distance, by brute force, and confirm its distance matches `closest_pair`.
6. Use the hull to find the point of a set that is farthest from the line through `(0,0)` and `(10,0)` above it.

<details>
<summary>Solutions</summary>

1. Hull, then edge lengths and the shoelace formula.

```python no-run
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

```python no-run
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

```python no-run
random.seed(14)
cloud = [(random.randint(0, 10**6), random.randint(0, 10**6)) for _ in range(1000)]
print(len(hull(cloud)))
# 18
```

5. Take the minimum over all pairs by squared distance.

```python no-run
def closest_two(points):
    pairs = ((p, q) for i, p in enumerate(points) for q in points[i + 1:])
    return min(pairs, key=lambda pq: (pq[0][0] - pq[1][0]) ** 2 + (pq[0][1] - pq[1][1]) ** 2)

sample = [(0, 0), (9, 9), (3, 4), (8, 7), (1, 6)]
p, q = closest_two(sample)
print(p, q, (p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2 == closest_pair(sample))
# (9, 9) (8, 7) True
```

6. An extreme point in any direction is a hull corner, so only corners need checking.

```python no-run
h = hull([(1, 1), (4, 6), (7, 3), (9, 2), (5, 5)])
print(max(h, key=lambda p: cross((0, 0), (10, 0), p)))
# (4, 6)
```

</details>

### Sweep Lines

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random
from bisect import bisect_left, bisect_right, insort

def max_overlap(intervals):
    """Most intervals [start, end) active at once (minimum meeting rooms). Sweep over sorted events."""
    events = []
    for s, e in intervals:
        events.append((s, 1))
        events.append((e, -1))          # at equal times -1 sorts first, so back-to-back meetings share a room
    events.sort()
    cur = best = 0
    for _, d in events:
        cur += d
        best = max(best, cur)
    return best

# 2 1 0

def overlap_brute(intervals):
    times = {t for iv in intervals for t in iv}
    return max((sum(s <= t < e for s, e in intervals) for t in times), default=0)

random.seed(2)
ok = True
for _ in range(500):
    iv = []
    for _ in range(random.randint(0, 12)):
        s = random.randint(0, 20); iv.append((s, s + random.randint(1, 8)))
    ok &= max_overlap(iv) == overlap_brute(iv)
# True

def covered_length(intervals):
    total, end = 0, None
    for s, e in sorted(intervals):
        if end is None or s > end:
            total += e - s
            end = e
        elif e > end:
            total += e - end
            end = e
    return total

# 6
random.seed(6)
ok = True
for _ in range(500):
    iv = [(s, s + random.randint(1, 8)) for s in (random.randint(0, 20) for _ in range(random.randint(0, 10)))]
    ok &= covered_length(iv) == len({x for s, e in iv for x in range(s, e)})
# True

def union_area(rects):
    """Area covered by axis-aligned rectangles (x1, y1, x2, y2): sweep along x, merge the active y-intervals."""
    events = []
    for x1, y1, x2, y2 in rects:
        events.append((x1, 1, y1, y2))
        events.append((x2, -1, y1, y2))
    events.sort()
    active, area, prev_x = [], 0, None
    for x, kind, y1, y2 in events:
        if prev_x is not None and active:
            covered, end = 0, None
            for a, b in sorted(active):                      # length of the union of active y-intervals
                if end is None or a > end:
                    covered += b - a; end = b
                elif b > end:
                    covered += b - end; end = b
            area += covered * (x - prev_x)
        if kind == 1:
            active.append((y1, y2))
        else:
            active.remove((y1, y2))
        prev_x = x
    return area

# 28

def union_brute(rects):
    cells = set()
    for x1, y1, x2, y2 in rects:
        cells |= {(x, y) for x in range(x1, x2) for y in range(y1, y2)}
    return len(cells)

random.seed(9)
ok = True
for _ in range(300):
    rs = []
    for _ in range(random.randint(0, 8)):
        x = random.randint(0, 10); y = random.randint(0, 10)
        rs.append((x, y, x + random.randint(1, 6), y + random.randint(1, 6)))
    ok &= union_area(rs) == union_brute(rs)
# True

def count_crossings(horizontal, vertical):
    """horizontal: (x1, x2, y); vertical: (x, y1, y2). Closed segments."""
    events = []
    for x1, x2, y in horizontal:
        events.append((x1, 0, y, y))
        events.append((x2, 2, y, y))
    for x, y1, y2 in vertical:
        events.append((x, 1, y1, y2))
    events.sort()
    active, total = [], 0
    for _, kind, lo, hi in events:
        if kind == 0:
            insort(active, lo)
        elif kind == 2:
            del active[bisect_left(active, lo)]
        else:
            total += bisect_right(active, hi) - bisect_left(active, lo)
    return total

# 3

random.seed(8)
bad = 0
for _ in range(300):
    hs = [(x, x + random.randint(1, 8), random.randint(0, 10)) for x in (random.randint(0, 10) for _ in range(6))]
    vs = [(random.randint(0, 18), y, y + random.randint(1, 8)) for y in (random.randint(0, 10) for _ in range(6))]
    brute = sum(x1 <= x <= x2 and y1 <= y <= y2 for x1, x2, y in hs for x, y1, y2 in vs)
    bad += count_crossings(hs, vs) != brute
# 0
```

</details>

1. Write `max_overlap_closed(intervals)` for closed intervals, where meetings that touch at one instant overlap.
2. Return the **time** at which the maximum overlap first occurs.
3. Find the area where at least two of the rectangles overlap, using a brute force on grid cells.
4. Given intervals, decide whether any two overlap (half-open), in `O(n log n)`.
5. Compute the length of the gaps between the first start and the last end.
6. For each point on a line, count the intervals containing it, using two sorted lists.

<details>
<summary>Solutions</summary>

1. Process starts before ends at equal times.

```python no-run
def max_overlap_closed(intervals):
    events = sorted([(s, 0) for s, e in intervals] + [(e, 1) for s, e in intervals])
    cur = best = 0
    for _, kind in events:
        cur += 1 if kind == 0 else -1
        best = max(best, cur)
    return best
print(max_overlap_closed([(1, 2), (2, 3), (3, 4)]), max_overlap([(1, 2), (2, 3), (3, 4)]))
# 2 1
```

2. Remember the time whenever the best improves.

```python no-run
def busiest_time(intervals):
    events = sorted([(s, 1) for s, e in intervals] + [(e, -1) for s, e in intervals])
    cur = best = 0
    when = None
    for t, d in events:
        cur += d
        if cur > best:
            best, when = cur, t
    return when, best
print(busiest_time([(0, 30), (5, 10), (15, 20)]))
# (5, 2)
```

3. Count cells covered at least twice.

```python no-run
from collections import Counter
def doubly_covered(rects):
    cells = Counter((x, y) for x1, y1, x2, y2 in rects for x in range(x1, x2) for y in range(y1, y2))
    return sum(c >= 2 for c in cells.values())
print(doubly_covered([(0, 0, 4, 4), (2, 2, 6, 6)]))
# 4
```

4. After sorting by start, any overlap shows up between neighbours.

```python no-run
def any_overlap(intervals):
    ordered = sorted(intervals)
    return any(b[0] < a[1] for a, b in zip(ordered, ordered[1:]))
print(any_overlap([(1, 3), (3, 5)]), any_overlap([(1, 4), (3, 5)]))
# False True
```

5. Total span minus covered length.

```python no-run
def gap_length(intervals):
    span = max(e for _, e in intervals) - min(s for s, _ in intervals)
    return span - covered_length(intervals)
print(gap_length([(1, 4), (2, 6), (8, 9)]))
# 2
```

6. Intervals that have started minus intervals that have ended.

```python no-run
def count_containing(intervals, points):
    starts = sorted(s for s, _ in intervals)
    ends = sorted(e for _, e in intervals)
    return [bisect_right(starts, p) - bisect_right(ends, p) for p in points]
print(count_containing([(0, 30), (5, 10), (15, 20)], [0, 7, 10, 17, 40]))
# [1, 2, 1, 2, 0]
```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Orientation, Polygons and Segment Intersection](01-orientation-and-polygons.md) · [Convex Hulls, Farthest Pairs and Closest Pairs](02-convex-hulls-and-closest-pairs.md) · [Sweep Lines](03-sweep-lines.md)
