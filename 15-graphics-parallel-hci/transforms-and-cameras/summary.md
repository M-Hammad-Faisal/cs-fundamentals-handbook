# Transforms And Cameras: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is a transform? | A rule applied to every vertex, usually a 4x4 matrix |
| Why `w`? | It lets translation be a matrix and enables the perspective divide |
| Point or direction? | `w = 1` point, `w = 0` direction |
| Which transform acts first in `A B v`? | `B` |
| Matrix chain for drawing? | `projection * view * model * vertex` |
| What is the view matrix? | The inverse of the camera's placement |
| What makes far things small? | Dividing by `w`, the distance from the camera |
| What is NDC? | The -1 to 1 space after the divide (depth range varies by API) |
| What does the viewport do? | Maps NDC to pixel positions |
| Dot and cross products? | Agreement of directions; a perpendicular direction |

## Pitfalls

- Reading `A B v` left to right (`B` is applied first). Fix: Read right to left.
- Giving a direction `w = 1` (Translation changes it). Fix: Use `w = 0`.
- Rotating about the origin by accident (The object orbits instead of spinning). Fix: Move the pivot to the origin first.
- Multiplying `model * view * proj` with column vectors (nothing visible or wildly distorted). Fix: `proj * view * model`.
- Forgetting the divide (no perspective). Fix: divide by `w`.
- `near = 0` (all depth values collapse). Fix: use a small positive near plane.

## Self-check

- **What is the difference between a point and a direction?** A point is a place; a direction is an arrow with no fixed position.
- **What does a dot product of zero tell you?** The two directions are at right angles (or one is the zero vector).
- **What is the cross product used for in graphics?** Finding a direction at right angles to two others, such as a face normal or a camera's right vector.
- **Why can a 3x3 matrix not translate?** A 3x3 matrix times the zero vector is always zero, so the origin cannot move.
- **What does `w = 0` achieve?** The translation column is multiplied by zero, so directions are not moved.
- **In `T R v`, which transform happens first?** `R`, then `T`.
- **Name the stages from model coordinates to pixels in order.** Model, view, projection, perspective divide, viewport.
- **Why is the view matrix the inverse of the camera's placement?** Moving the camera one way looks the same as moving the world the opposite way.
- **What does the projection matrix put into `w`?** The distance in front of the camera.
- **What is NDC?** The cube from -1 to 1 on each axis that holds everything visible after the divide (depth range varies by API).
- **Why is depth precision worse far away?** NDC depth varies with the reciprocal of distance, so most values are spent near the camera.
- **How does orthographic projection differ from perspective?** Orthographic keeps size the same at every distance.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Vectors And Transforms](01-transforms-and-homogeneous-coordinates.md) · [Cameras And Projection](02-cameras-projection-and-ascii-cube.md)
