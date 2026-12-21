# Computational Geometry: Cross Products, Convex Hulls, Sweep Lines and Closest Pairs

**Prerequisites:** [Linear algebra](../../00-foundations/math-for-cs/linear-algebra.md) (vectors and dot products), [sorting](../sorting/README.md) (the algorithms here start by sorting) and [divide and conquer](../divide-and-conquer/README.md) (the closest-pair algorithm). No geometry beyond "a point has an x and a y" is assumed.

## 1. In plain words

**Computational geometry** is the study of algorithms on points, lines, segments and polygons. The questions sound easy to a human with a drawing: which points form the outline of a cloud? Do these two roads cross? Is this house inside that flood zone? Which two shops are nearest to each other? A computer has no drawing, only numbers, so every question must be reduced to arithmetic that cannot be fooled.

The whole subject rests on one tiny tool: **the cross product**, which tells you which way you turn when you walk from point A to point B to point C. Imagine standing at A, looking at B. Is C on your left, on your right, or straight ahead (or behind)? Almost every algorithm below is that one question asked many times in a clever order.

The second big idea is the **sweep line**: slide an imaginary vertical line across the plane from left to right and only think about what is happening *on the line* at each moment. It turns a two-dimensional problem into a sorted list of events, like reading a timeline.

| Question | Tool | Cost |
|----------|------|------|
| Left turn, right turn or straight? | cross product | `O(1)` |
| Area of a polygon | shoelace formula | `O(n)` |
| Is a point inside a polygon? | ray casting | `O(n)` |
| Do two segments touch? | four orientation tests | `O(1)` |
| Outline of a point cloud | convex hull (monotone chain) | `O(n log n)` |
| Farthest two points | hull + rotating calipers | `O(n log n)` |
| Nearest two points | divide and conquer | `O(n log n)` |
| Most overlap / union area | sweep line | `O(n log n)` and up |

## 2. Points, vectors and the cross product

A **point** is a pair `(x, y)`. A **vector** is an arrow from one point to another: `b - a` means "the arrow from `a` to `b`". The **cross product** (in 2D, a single number) of vectors `u = (ux, uy)` and `v = (vx, vy)` is

`u x v = ux * vy - uy * vx`

Its size is the area of the parallelogram the two arrows span, and its **sign** says which way you must turn to go from `u` to `v`: positive means counter-clockwise (a left turn, when y points up), negative means clockwise (a right turn), zero means the arrows lie on one line.

For three points we use the vectors `a - o` and `b - o`, so `cross(o, a, b)` answers: standing at `o`, looking at `a`, is `b` on the left?

```python
from fractions import Fraction
import random, math

def cross(o, a, b):
    """Twice the signed area of triangle o, a, b."""
    return (a[0] - o[0]) * (b[1] - o[1]) - (a[1] - o[1]) * (b[0] - o[0])

def orient(o, a, b):
    c = cross(o, a, b)
    return (c > 0) - (c < 0)          # +1 left turn, -1 right turn, 0 collinear

print(cross((0, 0), (4, 0), (4, 3)))   # worked example
# 12
print(orient((0, 0), (4, 0), (4, 3)), orient((0, 0), (4, 0), (4, -3)), orient((0, 0), (4, 0), (9, 0)))
# 1 -1 0
```

Worked example by hand: `o = (0,0)`, `a = (4,0)`, `b = (4,3)`. The vectors are `(4,0)` and `(4,3)`, so the cross product is `4*3 - 0*4 = 12`. Positive: walking east then looking at `(4,3)` you must turn left (north). The triangle has area `12 / 2 = 6`, which is the base 4 times height 3 over 2. Flip `b` to `(4,-3)` and you get `-12`, a right turn. Put `b` at `(9,0)` and you get `0`: it is straight ahead on the same line.

Why one primitive is enough: orientation needs no division, no square roots, no angles and no `atan2`. With integer inputs it is exact and fast. Every algorithm in this lesson uses only `cross`, comparisons and sorting.

## 3. Why floating point is dangerous here

Geometry algorithms make *decisions* ("pop this point", "these segments cross"), and a decision based on the sign of a number that is "almost zero" can be wrong. Two points that are collinear on paper may produce a tiny non-zero cross product in floating point, and the algorithm then treats a straight line as a bend, which can make a hull routine loop forever or return nonsense.

```python
# decimals that are collinear on paper (all three lie on y = 3x)
p, q, r = (0.1, 0.3), (0.2, 0.6), (0.4, 1.2)
print(cross(p, q, r))
# -1.3877787807814457e-17
P, Q, R = [(Fraction(str(x)), Fraction(str(y))) for x, y in (p, q, r)]
print(cross(P, Q, R))
# 0

# the stored floats are NOT exactly on a line; floats lose even the sign
o = (0.762280082457942, 0.0021060533511106927)
a = (1.2076672765127434, 0.7236460856918933)
b = (1.653054470567545, 1.4451861180326757)
print(cross(o, a, b))
# 0.0
exact = cross(*[tuple(map(Fraction, pt)) for pt in (o, a, b)])
print(float(exact), orient(*[tuple(map(Fraction, pt)) for pt in (o, a, b)]))
# -1.29554947480635e-16 -1
```

The first case: the decimals `0.1`, `0.3` and so on cannot be stored exactly in binary, so the float cross product is a tiny negative number although the points are collinear in decimal. Building the points from the *strings* with `Fraction(str(x))` recovers exact decimals and gives exactly 0. The second case: the floats really are slightly off a line (a right turn), but the float arithmetic rounds the answer to `0.0`, so a float implementation says "collinear" while exact arithmetic says "right turn". Exact arithmetic on the actual stored values (`Fraction(float)` is exact) gives the true sign `-1`.

Practical rules:

- **Use integers when you can.** Scale decimals (coordinates in micrometres or in cents) so everything is an integer. Python integers never overflow, so `cross` is exact. In C, C++, Java or Go a 32-bit cross product overflows around coordinates of 46 000, and 64-bit around 3 billion; use `long long`, 128-bit integers or `BigInteger`.
- **Otherwise use `fractions.Fraction`** (exact, slower) for the decisions.
- **If you must use floats**, compare with a tolerance (`abs(c) < eps`) chosen from the scale of your data, and accept that the answer is approximate. Robust libraries use *adaptive* arithmetic: a fast float test, falling back to exact arithmetic only when the float result is too close to zero to trust.

## 4. Polygon area: the shoelace formula

A polygon's vertices listed in order give its area as half the sum of `x_i * y_(i+1) - x_(i+1) * y_i`. The picture: each edge together with the origin forms a triangle with signed area, and the signed areas of all triangles add up to the polygon (the parts outside cancel). The sign tells you the direction: positive when the vertices run counter-clockwise.

```python
def area2(poly):
    """Twice the signed area (positive when vertices run counter-clockwise)."""
    n = len(poly)
    return sum(poly[i][0] * poly[(i + 1) % n][1] - poly[(i + 1) % n][0] * poly[i][1] for i in range(n))

square = [(0, 0), (4, 0), (4, 4), (0, 4)]
lshape = [(0, 0), (4, 0), (4, 2), (2, 2), (2, 4), (0, 4)]
print(area2(square) / 2, area2(lshape) / 2, area2(square[::-1]) / 2)
# 16.0 12.0 -16.0
```

The square has area 16. The L-shape is the 4 by 4 square minus the 2 by 2 notch, so `16 - 4 = 12`. Reversing the vertices flips the sign, which is a handy way to test the orientation of a polygon. Keeping `area2` (twice the area) avoids a fraction and stays an exact integer for integer coordinates. The formula assumes a simple polygon (edges do not cross each other).

## 5. Point in polygon: ray casting

Everyday picture: stand at the point and shoot a ray to the right to infinity. Each time it crosses an edge you switch between outside and inside. An odd number of crossings means inside.

The care is in the edge cases:

- **The point is on the boundary.** Decide first, with an exact test, and report it separately (below, `"boundary"`), because the ray rule is ambiguous there.
- **The ray passes exactly through a vertex.** Counting both edges that meet at the vertex would count twice. The standard fix is a **half-open rule**: an edge counts only if one endpoint is strictly above the ray's height and the other is not (`(a.y > p.y) != (b.y > p.y)`). A vertex is then treated as if it were infinitesimally above the ray.
- **Horizontal edges.** They have both endpoints at the same height, so the rule never counts them, which is correct.

```python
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

print([locate(p, lshape) for p in [(1, 1), (3, 3), (2, 3), (4, 1), (2, 2), (3, 2), (-1, 2), (5, 5), (1, 2), (3, 1)]])
# ['inside', 'outside', 'boundary', 'boundary', 'boundary', 'boundary', 'outside', 'outside', 'inside', 'inside']
```

On the L-shape: `(1,1)` and `(3,1)` are in the bottom arm, `(3,3)` is in the missing notch (outside), `(2,3)` sits on the notch wall, `(2,2)` is the inner corner vertex, `(3,2)` is on the horizontal edge from `(4,2)` to `(2,2)`, and `(1,2)` has a ray that runs through both ends of that horizontal edge yet is still counted correctly. The cost is `O(n)` per query. For many queries on one polygon, practical systems precompute a spatial index (below).

## 6. Segment intersection

Two segments `p1p2` and `p3p4` cross if and only if the endpoints of each segment lie on opposite sides of the other segment's line. In orientation terms: `p3` and `p4` give different signs relative to `p1p2`, and `p1` and `p2` give different signs relative to `p3p4`. The trouble is again the degenerate cases: if an orientation is 0, a point lies on the other line, and we must check whether it also lies *within* the other segment. Collinear overlapping segments give all four orientations 0.

```python
def segments_intersect(p1, p2, p3, p4):
    d1, d2 = orient(p3, p4, p1), orient(p3, p4, p2)
    d3, d4 = orient(p1, p2, p3), orient(p1, p2, p4)
    if d1 != d2 and d3 != d4:
        return True                                   # proper crossing (or a T-touch)
    return (d1 == 0 and on_segment(p1, p3, p4)) or (d2 == 0 and on_segment(p2, p3, p4)) \
        or (d3 == 0 and on_segment(p3, p1, p2)) or (d4 == 0 and on_segment(p4, p1, p2))

print(segments_intersect((0, 0), (4, 4), (0, 4), (4, 0)))   # X crossing
# True
print(segments_intersect((0, 0), (2, 2), (2, 2), (5, 0)))   # share an endpoint
# True
print(segments_intersect((0, 0), (4, 0), (2, 0), (6, 0)))   # collinear, overlapping
# True
print(segments_intersect((0, 0), (1, 0), (2, 0), (3, 0)))   # collinear, disjoint
# False
print(segments_intersect((0, 0), (4, 0), (2, 0), (2, 3)))   # T shape
# True
print(segments_intersect((0, 0), (1, 1), (2, 0), (3, 1)))   # parallel apart
# False
```

The collinear-disjoint case is why the `on_segment` checks exist: all four orientations are 0, `d1 != d2` is false, and without the range check the function would wrongly return `True`.

To trust this, test it against an independent method. The reference below solves the two line equations with exact fractions (a different route to the answer) and treats parallel segments separately. Over 20 000 seeded random pairs on a tiny 5 by 5 grid (which produces many touching and collinear cases) the two never disagree:

```python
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
print(bad)
# 0
```

## 7. Convex hull: Andrew's monotone chain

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
        return set(h) == (set(pts) if len(pts) <= 2 else set(h))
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

## 8. Rotating calipers: the farthest pair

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

## 9. Closest pair of points: divide and conquer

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

## 10. Sweep lines

**The idea.** Slide a vertical line from left to right. Only certain **event points** change what the line sees (a segment starts, a segment ends, two segments cross). Sort the events, keep a data structure describing the current state of the line, and update it at each event. Between events nothing changes, so you can ignore everything else. It is the same trick as reading a calendar: you do not look at every minute, only at the moments when a meeting starts or ends.

**Bentley-Ottmann (in prose).** To report all `k` crossings among `n` segments, sweep a line left to right and keep the segments currently crossing it, ordered by height, in a balanced search tree. Events: a segment's left end (insert it, and test it against its two neighbours), its right end (remove it, and test its former neighbours against each other), and a crossing (swap the two segments in the order, then test the new neighbours). The key fact is that two segments can only cross after becoming neighbours in the order, so only adjacent pairs ever need testing. The running time is `O((n + k) log n)`, which beats the `O(n^2)` of testing every pair when crossings are few. Implementing it robustly needs exact arithmetic and careful handling of vertical segments and several segments meeting at one point, so it is rarely written from scratch; this lesson implements two simpler sweeps instead.

### Maximum overlap of intervals (meeting rooms)

Given meetings `[start, end)`, how many rooms are needed? Turn each meeting into two events (+1 at the start, -1 at the end), sort, and keep a running count. The answer is the largest count. At equal times we put `-1` before `+1`, so a meeting that ends at 10 and another that starts at 10 can share a room.

```python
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

print(max_overlap([(0, 30), (5, 10), (15, 20)]), max_overlap([(1, 2), (2, 3), (3, 4)]), max_overlap([]))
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
print(ok)
# True
```

In the first example the long meeting `(0, 30)` overlaps both short ones, but those two do not overlap each other, so two rooms suffice. The cost is `O(n log n)` for the sort. The brute force checks every event time against every interval.

### Union area of rectangles

How much floor is covered by a set of axis-aligned rectangles that may overlap? Sweep along x. Between two consecutive x-events, the set of rectangles crossing the sweep line is fixed, so the covered area of that vertical slab is *(the length of the union of the active y-intervals) times (the slab width)*. Add the slabs up. This simple version recomputes the union length at every event (`O(n^2 log n)` overall); a segment tree storing "covered length" brings it to `O(n log n)`.

```python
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

print(union_area([(0, 0, 4, 4), (2, 2, 6, 6)]))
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
print(ok)
# True
```

Two 4 by 4 squares overlapping in a 2 by 2 corner cover `16 + 16 - 4 = 28`. The brute force counts unit grid cells, which works because all coordinates are integers; 300 seeded random sets (including empty ones) agree.

## 11. Where it shows up, and what changes in real systems

| Area | Geometry used |
|------|---------------|
| Games and physics engines (collision detection) | segment and shape intersection, bounding boxes, sweep and prune over sorted extents |
| GIS and mapping | point in polygon (which district?), polygon area, spatial indexes such as R-trees and quadtrees |
| Map rendering | clipping lines to the screen, simplifying polylines |
| GPS and routing | distance on a sphere, snapping a position to the nearest road segment |
| Computer graphics | triangle rasterisation uses orientation tests; visibility; mesh processing |
| Clustering and machine learning | nearest neighbours (k-d trees), convex hulls of classes, diameter of a cluster |
| Robotics | collision-free paths, obstacle polygons, visibility graphs |

What changes in production:

- **Spatial indexes beat scanning.** To answer "which polygon contains this point" for millions of points, build an R-tree or grid so each query tests only a few candidate polygons, then run ray casting on those.
- **Geography is not a flat plane.** Latitude and longitude are angles on a sphere; treating them as x and y distorts distances and breaks near the poles and the date line. Use a projection or great-circle formulas for large areas.
- **Libraries.** Use a vetted library (GEOS, which underlies Shapely, and CGAL are well known) for anything beyond a toy, since robust handling of degenerate and near-degenerate input is hard.
- **Exactness.** Libraries combine fast float tests with exact fallbacks, as described in section 3.

Decision table:

| You need | Use |
|----------|-----|
| Which side is C of the line AB | `cross` / `orient` |
| Outline of points | monotone chain (or gift wrapping if the hull is tiny) |
| Farthest pair | hull, then rotating calipers |
| Nearest pair, one-off | divide and conquer (or a grid hash for evenly spread points) |
| Nearest to a query point, many queries | k-d tree or grid |
| Do these two segments touch | four orientation tests |
| Any crossing among many segments | sweep line (Bentley-Ottmann or Shamos-Hoey) |
| Overlap counts or union measures | sweep line over sorted events |
| Point in polygon, many queries | spatial index plus ray casting |

## 12. Common mistakes

1. **Comparing floats with `==`.** `cross(...) == 0` on floats is almost never true when it should be. Use integers, `Fraction`, or a deliberate tolerance.
2. **Ignoring degenerate cases.** Duplicate points, all points collinear, a single point, vertical segments, a ray through a vertex, collinear overlapping segments. Test each on purpose.
3. **Integer overflow in other languages.** A cross product multiplies two coordinate differences; with 32-bit integers this overflows quickly. Python hides the problem, but a port to C++, Java or Go must use wider types.
4. **Screen coordinates, where y points down.** In most graphics systems y grows downward, which mirrors the picture: a "left turn" (positive cross product) appears as a clockwise turn on screen, and "counter-clockwise" hulls look clockwise. Decide your convention once and say so.
5. **Wrong pop condition in the hull.** Popping on `< 0` instead of `<= 0` keeps collinear points on the hull; mixing the two between the lower and upper chains gives duplicates.
6. **Square roots too early.** Compare squared distances and take the root only at the end; it keeps integers exact and is faster.
7. **Mixing winding orders.** The shoelace sign and the "all left" tests assume a consistent counter-clockwise order. Check `area2` and reverse if needed.
8. **Strip sorted by x, not y, in closest pair.** The 7-neighbours argument needs the strip ordered by y.

## 13. Two real-world examples

*A map service deciding which postal district a delivery address lies in.* Districts are polygons with thousands of vertices and there are millions of addresses. Testing every address against every district with ray casting is far too slow, so the service first uses a bounding-box index (an R-tree or a grid) to find the few candidate districts, then runs the exact point-in-polygon test on those, with a separate rule for addresses exactly on a border so each lands in one district.

*A game engine finding which objects collide.* Each frame, thousands of objects move. Testing every pair is `O(n^2)`. The engine sorts each object's bounding box by its left edge and sweeps along x, keeping only objects whose x-ranges overlap; only those candidate pairs go through the precise (orientation-based) shape test. This "sweep and prune" idea is the interval-overlap sweep from section 10 applied to boxes.

## 14. Practice

1. Write `tri_area2(a, b, c)` returning twice the triangle area as an integer, and use it on `(0,0), (5,1), (2,6)`.
2. Write `hull_perimeter_area(points)` returning the hull's perimeter (rounded to 4 places) and area. Test on `demo` and on `[(0,0), (3,0), (3,4), (1,1)]`.
3. Write `is_convex(poly)` for a simple polygon given in order, tolerating collinear consecutive vertices.
4. Show that for a convex polygon, "all cross products non-negative" agrees with ray casting (treating the boundary as inside), on seeded random inputs.
5. Write `max_overlap_closed(intervals)` for *closed* intervals `[s, e]`, where two meetings that touch at one instant do overlap.
6. Decide in `O(n^2)` whether any three of `n` integer points are collinear, using normalised directions instead of testing all `O(n^3)` triples, and check it against brute force.

<details>
<summary>Solutions</summary>

1. The cross product is twice the signed area; take its absolute value.

```python
def tri_area2(a, b, c): return abs(cross(a, b, c))
print(tri_area2((0, 0), (5, 1), (2, 6)))
# 28
```

So the area is 14.

2. Hull, then sum the edge lengths and use the shoelace formula (guarding degenerate hulls).

```python
def hull_perimeter_area(points):
    h = hull(points)
    per = sum(math.dist(h[i], h[(i + 1) % len(h)]) for i in range(len(h)))
    return round(per, 4), area2(h) / 2 if len(h) > 2 else 0
print(hull_perimeter_area(demo))
# (16.0, 16.0)
print(hull_perimeter_area([(0, 0), (3, 0), (3, 4), (1, 1)]))
# (12.0, 6.0)
```

The second hull is the 3-4-5 right triangle: perimeter 12, area 6.

3. A polygon is convex when all turns go the same way. Collect the non-zero orientations; at most one distinct sign may appear.

```python
def is_convex(poly):
    n = len(poly)
    signs = {orient(poly[i], poly[(i + 1) % n], poly[(i + 2) % n]) for i in range(n)}
    signs.discard(0)
    return len(signs) <= 1
print(is_convex(square), is_convex(lshape))
# True False
```

The L-shape has a reflex corner at `(2,2)`, a turn the other way.

4. This is the check shown at the end of section 7: 300 seeded random hulls and query points, and `inside_convex` agreed with `locate` every time (it printed `True`). The convex test is `O(h)` and needs no ray.

5. For closed intervals, starts must be processed before ends at equal times, so sort `(time, 0)` for a start and `(time, 1)` for an end.

```python
def max_overlap_closed(intervals):
    events = sorted([(s, 0) for s, e in intervals] + [(e, 1) for s, e in intervals])   # starts before ends at equal times
    cur = best = 0
    for _, kind in events:
        cur += 1 if kind == 0 else -1
        best = max(best, cur)
    return best
print(max_overlap_closed([(1, 2), (2, 3), (3, 4)]), max_overlap([(1, 2), (2, 3), (3, 4)]))
# 2 1
```

The same three meetings need 2 rooms when touching counts as overlap and 1 when it does not.

6. For each point `p`, compute the direction to every later point, reduced by the gcd and given a canonical sign. Two later points with the same direction from `p` are collinear with `p`. That is `O(n^2)` with hashing.

```python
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

The sign normalisation matters: without it the directions `(1,1)` and `(-1,-1)` would be seen as different even though the points lie on the same line through `p`. Here `(0,0)`, `(1,1)` and `(2,2)` are collinear.

</details>

## 15. Check yourself

1. What does the sign of `cross(o, a, b)` tell you?
2. Why can floating point give a wrong answer for an orientation test, and what are two remedies?
3. What does the shoelace formula compute, and what does a negative result mean?
4. In ray casting, why is a half-open rule used for edges, and why are horizontal edges safe?
5. Why does monotone chain pop on `cross <= 0` rather than `< 0`, and what is its running time?
6. Why must the farthest pair of a point set be hull vertices, and what do rotating calipers save?
7. In closest pair, why does each strip point need to be compared with only a constant number of neighbours?
8. What does a sweep line replace the 2D problem with, and how does Bentley-Ottmann avoid testing every pair?

<details>
<summary>Answers</summary>

1. Whether `b` is to the left of the directed line from `o` through `a` (positive, counter-clockwise turn), to the right (negative, clockwise) or on the line (zero). Its absolute value is twice the triangle's area.
2. Rounding errors can turn an exact zero into a tiny non-zero value or round a tiny true value to zero, flipping the decision. Use integers (scaled coordinates, no overflow in Python), exact `Fraction`s, or adaptive exact arithmetic; if floats are unavoidable, use a deliberate tolerance.
3. Twice the signed area is the sum of `x_i * y_(i+1) - x_(i+1) * y_i` over the edges; half of it is the area. Negative means the vertices are listed clockwise (when y points up).
4. So that a ray passing exactly through a vertex is not counted twice or zero times; the vertex is treated as slightly above the ray. A horizontal edge has both endpoints at the same height, so it is never counted, which is correct.
5. Popping on `<= 0` removes both right turns and collinear points, so only true corners remain. The sort dominates, so it runs in `O(n log n)`; the scans are linear.
6. Moving a point outward increases distance, so the extreme points are corners of the hull. Rotating calipers walk two pointers around the hull once, checking only antipodal pairs in `O(h)` instead of all `h^2` pairs.
7. A better partner must lie within `delta` vertically, so it is in a `delta` by `2*delta` rectangle; since each half has no pair closer than `delta`, that rectangle holds at most 8 points, so at most 7 other points need checking.
8. It reduces the plane to a sorted list of events and a structure describing the line's current state. Bentley-Ottmann relies on the fact that two segments can only cross after becoming neighbours in the vertical order, so it tests only neighbouring pairs at each event, giving `O((n + k) log n)` for `k` crossings.

</details>

[Back to Algorithms](../README.md)
