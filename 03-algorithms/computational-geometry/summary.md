# Computational Geometry: One-Page Summary

## Key facts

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

## Pitfalls

- **Comparing floats with `==`.** Use integers, `Fraction`, or a deliberate tolerance.
- **Ignoring degenerate cases:** a ray through a vertex, collinear overlapping segments, zero-length segments.
- **Wrong pop condition:** popping on `< 0` instead of `<= 0` keeps collinear points on the hull; mixing the two between the chains gives duplicates.
- **Forgetting degenerate inputs:** empty, one point, all collinear, duplicates.
- **Tie order at equal coordinates.** Decide whether touching counts, then order the event types to match.
- Forgetting that the area of a slab uses the state **before** the current event is applied.

## Self-check

- **What does the sign of `cross(o, a, b)` tell you?** Whether `b` is left of the directed line from `o` through `a` (positive), right (negative) or on it (zero). Its absolute value is twice the triangle's area.
- **Why can floating point give a wrong answer for an orientation test, and what are two remedies?** Rounding can turn an exact zero into a non-zero value, or a tiny true value into zero. Use integers, `Fraction`, or adaptive exact arithmetic.
- **What does the shoelace formula compute, and what does a negative result mean?** Twice the signed area is the sum of `x_i * y_(i+1) - x_(i+1) * y_i`; negative means clockwise order when y points up.
- **In ray casting, why is a half-open rule used?** So that a ray through a vertex is not counted twice or zero times.
- **Why are horizontal edges safe under that rule?** Both endpoints are at the same height, so they are never counted, which is correct.
- **When do two segments intersect, in terms of orientations?** When each segment's endpoints lie on different sides of the other's line, or an endpoint lies on the other segment.
- **What is a convex hull?** The smallest convex polygon containing all the points.
- **Why does monotone chain pop on `cross <= 0`, and what is its running time?** It removes right turns and collinear points, leaving only true corners. The sort dominates: `O(n log n)`.
- **How do you test a hull routine against its definition?** Every edge has all points on one side, every vertex is a strict corner, and the vertices are input points.
- **When is gift wrapping better than sorting?** When the number of corners is very small, since it costs `O(n h)`.
- **Why must the farthest pair be hull vertices?** The distance from a fixed point is maximised at a corner of the hull.
- **What do rotating calipers save?** They check only antipodal pairs, in `O(h)` rather than all `h^2` pairs.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Orientation, Polygons and Segment Intersection](01-orientation-and-polygons.md) · [Convex Hulls, Farthest Pairs and Closest Pairs](02-convex-hulls-and-closest-pairs.md) · [Sweep Lines](03-sweep-lines.md)
