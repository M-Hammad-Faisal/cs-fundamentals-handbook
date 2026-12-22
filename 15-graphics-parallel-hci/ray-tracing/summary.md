# Ray Tracing: One-Page Summary

## Key facts

| Question | Answer |
|---|---|
| What is a ray? | `o + t * d`, `t >= 0` |
| Which hit counts? | The smallest positive `t` |
| Sphere test? | Solve a quadratic; negative discriminant is a miss |
| Triangle test? | Möller-Trumbore, check `u >= 0`, `v >= 0`, `u + v <= 1` |
| How are shadows found? | Cast a ray towards the light and look for a blocker |
| What stops mirror recursion? | A maximum depth |
| What is a BVH? | A tree of bounding boxes that skips groups of objects |
| What is path tracing? | Averaging random light paths per pixel |
| How does noise fall? | Roughly `1 / sqrt(samples)` |

## Pitfalls

- Taking the first object found instead of the **closest**.
- Accepting negative `t`, which draws things behind the camera.
- Forgetting the nudge on shadow and reflected rays.
- Sharing one random generator across threads and expecting repeatable images.
- Reusing the same seed for every pixel, which creates visible patterns.
- Judging a path tracer's correctness from one noisy image.

## Self-check

- **What is a ray, as a formula?** `o + t * d` with `t >= 0`.
- **What does a negative discriminant mean?** No real intersection.
- **When does a ray miss a plane entirely?** When it is parallel (and not in the plane), or the plane is behind it.
- **What makes a point inside a triangle in barycentric terms?** `u >= 0`, `v >= 0`, `u + v <= 1`.
- **How is a shadow decided?** A ray towards the light hits something first.
- **What causes shadow acne?** Rounding places the new ray's start below the surface, so it hits itself.
- **What is a BVH?** A tree of boxes, each enclosing the objects below it.
- **How does the slab test decide a hit?** The `t` intervals for the three axes must overlap.
- **Does a BVH change the picture?** No, it only skips work that cannot matter.
- **What does Monte Carlo estimation do?** Averages random samples to approximate an integral.
- **How does noise fall with sample count?** Roughly as `1 / sqrt(n)`.
- **Why use a seed?** Repeatable results for debugging and testing.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Ray Tracing](01-intersections-shadows-and-reflections.md) · [Bounding Volume Hierarchies And Path Tracing](02-bvh-and-path-tracing.md)
