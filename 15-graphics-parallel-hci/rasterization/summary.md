# Rasterisation: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is rasterisation? | Choosing the pixels that represent a shape |
| Inside test? | Same side of all three edge functions |
| Bresenham? | Integer line drawing with an error term |
| Shared edges? | Top-left rule: each pixel belongs to one triangle |
| Barycentric weights? | Three numbers adding to 1, used to blend corner values |
| Visibility? | Depth buffer: keep the nearest per pixel |
| Perspective and blending? | Blend `value/w` and `1/w`, then divide |
| Clipping? | Cut geometry to the view; always at the near plane |
| Aliasing? | Too few samples for the detail; average more samples or prefilter |

## Pitfalls

- Testing pixel corners, not centres (shape shifted by half a pixel). Fix: sample at `+0.5`.
- Ignoring winding order (some triangles vanish). Fix: swap two vertices when the area is negative.
- `>=` on every edge (shared pixels drawn twice). Fix: top-left rule.
- Not clearing the depth buffer each frame (new objects invisible). Fix: clear it with the picture.
- Comparing the wrong way (far objects cover near ones). Fix: match the comparison to what "near" means.
- Blending textures linearly on screen (warped floors and walls). Fix: perspective-correct interpolation.

## Self-check

- **What does rasterisation do?** Chooses the pixels that represent a shape.
- **What does Bresenham's error term record?** How far the chosen pixels are from the true line.
- **What does the sign of the edge function tell you?** Which side of the edge's line the point is on.
- **Why only loop over the bounding box?** No pixel outside it can be inside the triangle.
- **What goes wrong with `>=` on a shared edge?** Both triangles draw the pixels lying on the edge.
- **State the top-left rule.** A pixel centre on an edge counts only if it is a top or left edge.
- **What does a depth buffer store?** For each pixel, the depth of the nearest surface drawn so far.
- **Why does drawing order stop mattering for opaque surfaces?** Every candidate is compared with the stored depth, so the nearest wins whenever it arrives.
- **Which quantities are linear across the screen under perspective?** `1/w` and `value/w`.
- **What does Sutherland-Hodgman produce?** The part of a polygon inside the boundaries, as a new list of corners.
- **Why is near-plane clipping necessary?** Points behind the camera are mirrored by dividing by a negative `w`.
- **What causes aliasing?** Sampling too coarsely for the detail in the shape or pattern.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Lines And Triangles](01-lines-and-triangles.md) · [Depth, Clipping And Aliasing](02-depth-clipping-and-aliasing.md)
