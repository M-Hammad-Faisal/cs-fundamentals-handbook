# Orientation, Polygons and Segment Intersection

**Prerequisites:** [Linear algebra](../../00-foundations/math-for-cs/linear-algebra.md) (vectors). No geometry beyond "a point has an x and a y" is assumed.

## 1. In plain words

**Computational geometry** is the study of algorithms on points, lines, segments and polygons. The questions sound easy to a human with a drawing: which points form the outline of a cloud? Do these two roads cross? Is this house inside that flood zone? Which two shops are nearest to each other? A computer has no drawing, only numbers, so every question must be reduced to arithmetic that cannot be fooled.

The whole subject rests on one tiny tool: **the cross product**, which tells you which way you turn when you walk from point A to point B to point C. Imagine standing at A, looking at B. Is C on your left, on your right, or straight ahead (or behind)? Almost every algorithm below is that one question asked many times in a clever order.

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

Why one primitive is enough: orientation needs no division, no square roots, no angles and no `atan2`. With integer inputs it is exact and fast. The geometric decisions that follow rest on `cross`, comparisons and sorting.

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

- **Use integers when you can.** Scale decimals (coordinates in micrometres or in cents) so everything is an integer. Python integers never overflow, so `cross` is exact. In C, C++, Java or Go a 32-bit cross product can overflow once coordinate differences reach a few tens of thousands, and a 64-bit one once they reach a few billion; use `long long`, 128-bit integers or `BigInteger`.
- **Otherwise use `fractions.Fraction`** (exact, slower) for the decisions.
- **If you must use floats**, compare with a tolerance (`abs(c) < eps`) chosen from the scale of your data, and accept that the answer is approximate. Robust libraries use *adaptive* arithmetic: a fast float test, falling back to exact arithmetic only when the float result is too close to zero to trust.

## 4. Polygon area: the shoelace formula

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

On the L-shape: `(1,1)` and `(3,1)` are in the bottom arm, `(3,3)` is in the missing notch (outside), `(2,3)` sits on the notch wall, `(2,2)` is the inner corner vertex, `(3,2)` is on the horizontal edge from `(4,2)` to `(2,2)`, and `(1,2)` has a ray that runs through both ends of that horizontal edge yet is still counted correctly. The cost is `O(n)` per query. For many queries on one polygon, practical systems precompute a spatial index (see section 8).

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


## 7. Counting lattice points: Pick's theorem

For a simple polygon whose corners have integer coordinates, **Pick's theorem** says `area = I + B/2 - 1`, where `I` counts integer points strictly inside and `B` counts integer points on the boundary. An edge from `a` to `b` passes through `gcd(|dx|, |dy|)` lattice steps. It links the shoelace formula and ray casting, so it makes a good cross-check of both.

```python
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

## 8. What changes in real systems

- **Geography is not a flat plane.** Latitude and longitude are angles on a sphere; treating them as x and y distorts distances and breaks near the poles and the date line. Use a projection or great-circle formulas for large areas.
- **Screen coordinates point y downwards**, which mirrors the picture: a positive cross product appears as a clockwise turn on screen.
- **Libraries.** GEOS (which underlies Shapely) and CGAL are well known; robust handling of degenerate input is hard.
- **Many queries** on the same polygons call for a spatial index (an R-tree or grid) before the exact test.

## 9. Common mistakes

- **Comparing floats with `==`.** Use integers, `Fraction`, or a deliberate tolerance.
- **Ignoring degenerate cases:** a ray through a vertex, collinear overlapping segments, zero-length segments.
- **Integer overflow in other languages.** A cross product multiplies two coordinate differences; a port from Python must use wide enough types.
- **Mixing winding orders.** The shoelace sign and "all left" tests assume a consistent order.
- Using the shoelace formula on a self-crossing polygon, where parts cancel.

## 10. Two real-world examples

*Which postal district is this address in?* Districts are polygons with many vertices. A service uses a bounding-box index to find a few candidates, runs the exact point-in-polygon test on those, and has a separate rule for addresses exactly on a border so each lands in one district.

*A drawing program snapping lines.* When a user drags a wall across another, the program tests the two segments with orientation signs. Using whole-number drawing units keeps "touching" and "crossing" reliably distinct.

## 11. Practice

1. Write `tri_area2(a, b, c)` returning twice the triangle area as an integer, and use it on `(0,0), (5,1), (2,6)`.
2. Write `is_convex(poly)` for a simple polygon given in order, tolerating collinear consecutive vertices.
3. Decide in `O(n^2)` whether any three of `n` integer points are collinear, and check against brute force.
4. Write `point_line_side(p, a, b)` returning `"left"`, `"right"` or `"on"`.
5. Compute the perimeter of the L-shape and the number of boundary lattice points. Why are they equal here?
6. Decide whether the closed path `(0,0), (4,4), (4,0), (0,4)` is simple by testing non-adjacent edges.

<details>
<summary>Solutions</summary>

1. The cross product is twice the signed area; take its absolute value.

```python
def tri_area2(a, b, c): return abs(cross(a, b, c))
print(tri_area2((0, 0), (5, 1), (2, 6)))
# 28
```

So the area is 14.

2. All turns must go the same way.

```python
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

```

4. Map the orientation to a word.

```python
def point_line_side(p, a, b):
    return {1: "left", -1: "right", 0: "on"}[orient(a, b, p)]
print(point_line_side((1, 3), (0, 0), (4, 4)), point_line_side((3, 1), (0, 0), (4, 4)), point_line_side((9, 9), (0, 0), (4, 4)))
# left right on
```

5. Every edge is horizontal or vertical, so its length equals the number of unit lattice steps.

```python
perimeter = sum(math.dist(lshape[i], lshape[(i + 1) % 6]) for i in range(6))
print(perimeter, boundary_points(lshape))
# 16.0 16
```

6. Test each pair of edges that do not share an endpoint.

```python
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

## 12. Check yourself

1. What does the sign of `cross(o, a, b)` tell you?
2. Why can floating point give a wrong answer for an orientation test, and what are two remedies?
3. What does the shoelace formula compute, and what does a negative result mean?
4. In ray casting, why is a half-open rule used?
5. Why are horizontal edges safe under that rule?
6. When do two segments intersect, in terms of orientations?
7. Why does the segment test need the on-segment checks?

<details>
<summary>Answers</summary>

1. Whether `b` is left of the directed line from `o` through `a` (positive), right (negative) or on it (zero). Its absolute value is twice the triangle's area.
2. Rounding can turn an exact zero into a non-zero value, or a tiny true value into zero. Use integers, `Fraction`, or adaptive exact arithmetic.
3. Twice the signed area is the sum of `x_i * y_(i+1) - x_(i+1) * y_i`; negative means clockwise order when y points up.
4. So that a ray through a vertex is not counted twice or zero times.
5. Both endpoints are at the same height, so they are never counted, which is correct.
6. When each segment's endpoints lie on different sides of the other's line, or an endpoint lies on the other segment.
7. With collinear segments all orientations are zero, and only a range check tells overlap from separation.

</details>

[Back to Algorithms](../README.md)
