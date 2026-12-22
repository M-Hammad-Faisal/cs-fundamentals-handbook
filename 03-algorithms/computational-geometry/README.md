# Computational Geometry

Algorithms on points, segments and polygons: which way a path turns, what lies inside what, what crosses what, and what is nearest or farthest.

## Detailed lessons

- [Orientation, polygons and segment intersection](01-orientation-and-polygons.md): cross product, exact arithmetic, area, point in polygon, crossings
- [Convex hulls, farthest pairs and closest pairs](02-convex-hulls-and-closest-pairs.md): monotone chain, gift wrapping, rotating calipers, divide and conquer
- [Sweep lines](03-sweep-lines.md): meeting rooms, covered length, union area, segment crossings

The rest of this page is the concept overview and quick reference.

## 1. The idea

A person with a drawing sees at once whether two roads cross. A computer has only coordinates, so every question must be turned into arithmetic that cannot be fooled. Most of it rests on one small test and two strategies.

| Question | Tool | Cost |
|----------|------|------|
| Left turn, right turn or straight? | cross product | `O(1)` |
| Area of a polygon | shoelace formula | `O(n)` |
| Is a point inside a polygon? | ray casting | `O(n)` |
| Do two segments touch? | four orientation tests | `O(1)` |
| Outline of a point cloud | convex hull | `O(n log n)` |
| Farthest two points | hull and rotating calipers | `O(n log n)` |
| Nearest two points | divide and conquer | `O(n log n)` |
| Most overlap, covered area | sweep line | `O(n log n)` and up |

## 2. The one test to remember

Stand at `o`, look at `a`. Is `b` to your left or right? The cross product of the two arrows answers: positive is left (with y pointing up), negative is right, zero is on the same line.

```python
def cross(o, a, b):
    return (a[0] - o[0]) * (b[1] - o[1]) - (a[1] - o[1]) * (b[0] - o[0])

print(cross((0, 0), (4, 0), (4, 3)), cross((0, 0), (4, 0), (4, -3)), cross((0, 0), (4, 0), (9, 0)))
# 12 -12 0
```

No division, square roots or angles are needed.

## 3. Exactness first

Rounding can change the sign of a number that should be zero, and a geometry algorithm then takes the wrong branch.

```python
print(cross((0.1, 0.3), (0.2, 0.6), (0.4, 1.2)))
# -1.3877787807814457e-17
print(cross((1, 3), (2, 6), (4, 12)))
# 0
```

Use integers (scale your units) or `fractions.Fraction`. If floats are unavoidable, choose a tolerance deliberately.

## 4. Two big strategies

- **Sort, then use a stack or a pointer:** convex hulls and rotating calipers.
- **Sweep a line** across the plane and process events in order: overlaps, areas, crossings.

Divide and conquer adds a third, used for the closest pair.

## 5. Degenerate cases

Test these on purpose: duplicate points, all points on one line, fewer than three points, vertical and horizontal edges, a ray through a vertex, and segments that only touch.

## 6. Where it appears

- Maps: which district a point is in, land area, snapping a position to a road.
- Games and physics: collision detection.
- Graphics: deciding which pixels a triangle covers.
- Robotics: paths around obstacles.
- Data analysis: nearest neighbours and cluster outlines.

## 7. Real-world cautions

Latitude and longitude are not flat coordinates. Screen coordinates usually point y downwards. For production work use a well-tested library and a spatial index.

## 8. Worked example: area of an L-shape

Take the corners `(0,0), (4,0), (4,2), (2,2), (2,4), (0,4)` in order. The shoelace formula adds `x1*y2 - x2*y1` for each edge and halves the total.

| Edge | Term |
|------|------|
| (0,0) to (4,0) | 0 |
| (4,0) to (4,2) | 8 |
| (4,2) to (2,2) | 4 |
| (2,2) to (2,4) | 4 |
| (2,4) to (0,4) | 8 |
| (0,4) to (0,0) | 0 |

The sum is 24, so the area is 12: a 4 by 4 square without its 2 by 2 notch. A positive total means the corners run counter-clockwise.

## 9. Which tool when

| You need | Use |
|----------|-----|
| Which side of the line AB is C? | cross product |
| Outline of points | monotone chain (gift wrapping if the hull is tiny) |
| Farthest pair | hull, then rotating calipers |
| Nearest pair, one-off | divide and conquer, or a grid for evenly spread points |
| Nearest to a query point, many queries | k-d tree or grid |
| Do these two segments touch? | four orientation tests |
| Any crossing among many segments | sweep line (Shamos-Hoey or Bentley-Ottmann) |
| Overlap counts or covered area | sweep line over sorted events |
| Point in polygon, many queries | spatial index plus ray casting |

## 10. Fields that rely on it

| Field | Geometry used |
|-------|---------------|
| Games and physics engines | shape intersection, bounding boxes, sweep and prune |
| Mapping systems | point in polygon, polygon area, R-trees and quadtrees |
| Map drawing | clipping lines to the screen, simplifying outlines |
| Navigation | distance on a sphere, snapping a position to a road |
| Computer graphics | triangle filling with orientation tests, visibility |
| Machine learning | nearest neighbours, outlines of clusters |
| Robotics | collision-free paths around obstacles |

## 11. Words to know

| Word | Meaning |
|------|---------|
| Vector | An arrow from one point to another. |
| Collinear | Lying on one straight line. |
| Simple polygon | A polygon whose edges do not cross each other. |
| Convex | Having no dents: the segment between any two inside points stays inside. |
| Convex hull | The smallest convex polygon around a set of points. |
| Antipodal pair | Two hull corners that parallel lines can touch from opposite sides. |
| Predicate | A yes-or-no geometric test such as orientation. |
| Event point | A position where the state seen by a sweep line changes. |

## 12. Common mistakes

- Comparing floating-point results with `==`.
- Mixing clockwise and counter-clockwise vertex order.
- Taking square roots when squared distances would do.
- Overflowing fixed-width integers in other languages.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does the cross product tell you? | The orientation of three points: left turn, right turn or collinear. |
| Why is floating point risky? | Nearly collinear points can give the wrong sign; use integers or exact fractions. |
| How do you find a polygon's area? | The shoelace formula; the sign gives the vertex order. |
| How do you test point in polygon? | Cast a ray and count edge crossings; odd means inside. |
| How is a convex hull built? | Sort, then build lower and upper chains with a stack, `O(n log n)`. |
| How is the farthest pair found? | Rotating calipers around the hull. |
| How is the closest pair found? | Divide and conquer with a narrow strip check, `O(n log n)`. |
| What is a sweep line? | Processing sorted events while keeping the state of a moving line. |

Back to the [part overview](../README.md).
