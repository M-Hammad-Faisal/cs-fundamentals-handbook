# Rasterisation

Rasterisation turns shapes made of exact coordinates into coloured pixels. It is how most real-time graphics is drawn: project each triangle onto the screen, then decide which pixels it covers.

## Detailed lessons

- [Lines and triangles: turning shapes into pixels](01-lines-and-triangles.md): DDA, Bresenham, edge functions, the top-left rule, barycentric blending
- [Depth, clipping and aliasing](02-depth-clipping-and-aliasing.md): z-buffer, perspective-correct blending, polygon clipping, anti-aliasing

The rest of this page is the concept overview and quick reference.

## 1. The idea

A screen is a grid. A triangle is three points. Rasterisation asks, for each pixel near the triangle: **is your centre inside?**

Analogy: tiling a floor to match a chalk outline. You cannot cut tiles, so you need a rule for which whole tiles to lay.

Triangles are used because three points always lie in one flat plane, and any surface can be approximated with enough of them.

## 2. The steps for one triangle

| Step | Question | Tool |
|------|----------|------|
| transform | where are the corners on screen? | [matrices and the divide](../transforms-and-cameras/README.md) |
| clip | which part is visible at all? | polygon clipping |
| cover | which pixels are inside? | edge functions |
| interpolate | what value does each pixel get? | barycentric weights |
| depth test | is it nearer than what is there? | z-buffer |
| shade and write | what colour is it? | shading code |

## 3. Coverage with edge functions

```python
def edge(a, b, p):
    return (b[0] - a[0]) * (p[1] - a[1]) - (b[1] - a[1]) * (p[0] - a[0])

a, b, c = (0, 0), (10, 0), (0, 6)
for y in range(6):
    row = ""
    for x in range(10):
        p = (x + 0.5, y + 0.5)
        inside = edge(a, b, p) >= 0 and edge(b, c, p) >= 0 and edge(c, a, p) >= 0
        row += "#" if inside else "."
    print(row)
# #########.
# ########..
# ######....
# ####......
# ###.......
# #.........
```

Each test is independent, so hardware runs many at once.

## 4. Barycentric weights

The same three edge values, divided by twice the area, say how close a point is to each corner. They add to 1 and blend colours, depths and texture coordinates.

```python
def weights(p):
    area = edge(a, b, c)
    return [round(v / area, 3) for v in (edge(b, c, p), edge(c, a, p), edge(a, b, p))]

print(weights((0, 0)))
# [1.0, 0.0, 0.0]
print(weights((5, 3)))
# [0.0, 0.5, 0.5]
```

In 3D, blend `value / w` and `1 / w` and then divide, or textures bend.

## 5. Lines

Bresenham's algorithm draws a line using only integer additions and comparisons, tracking how far the chosen pixels have drifted from the true line. It matters on small devices and is a classic example of replacing fractions with an error counter.

## 6. Clipping

Parts of a shape outside the view are cut away before pixels are tested. Where an edge crosses a boundary, a new corner is computed by linear interpolation.

```python
def cross_at(p, q, x_limit):
    t = (x_limit - p[0]) / (q[0] - p[0])
    return (x_limit, p[1] + t * (q[1] - p[1]))

print(cross_at((6, 2), (14, 6), 10))       # the edge leaves a screen 10 wide
# (10, 4.0)
```

Cutting against the **near plane** is essential in 3D, because a point behind the camera would appear mirrored after the perspective divide.

## 7. Hidden surfaces

| Method | How | Weakness |
|--------|-----|----------|
| Painter's algorithm | draw far to near | fails for intersecting or cyclic overlaps |
| Depth buffer | keep the nearest depth per pixel | memory; z-fighting; transparency needs sorting |
| Back-face culling | skip faces turned away | only for closed solids; not a full solution |

```python
depth = float("inf")
shown = None
for name, z in [("wall", 9.0), ("chair", 4.0), ("tree", 7.0)]:
    if z < depth:
        depth, shown = z, name
print(shown, depth)
# chair 4.0
```

## 8. Aliasing

One sample per pixel is all or nothing, so edges look stepped and very thin things flicker or vanish. Taking several samples and averaging gives in-between shades. Multisampling, post-process filters, temporal methods and mipmaps are the cheaper practical versions.

## 9. Rasterisation against ray tracing

| | Rasterisation | Ray tracing |
|---|---------------|-------------|
| Main loop | for each triangle, find its pixels | for each pixel, find what its ray hits |
| Strength | very fast on GPUs | shadows, reflections, refraction follow naturally |
| Typical use | games, user interfaces | film rendering; some effects in games |

Many modern renderers combine them.

In real systems, the covering, depth testing and writing steps are done by dedicated GPU hardware, while programmers write the code that places vertices and colours pixels (**shaders**). Software rasterisers still appear in teaching, in tools that render without a GPU, and inside 2D drawing libraries.

## 10. Common mistakes

| Mistake | Fix |
|---------|-----|
| Sampling pixel corners | sample centres |
| Drawing shared edges twice or not at all | top-left rule |
| Forgetting to clear the depth buffer | clear every frame |
| Linear texture blending in perspective | correct with `1 / w` |
| Projecting before near-plane clipping | clip first |

To experiment, start with the first lesson, change one triangle vertex at a time and watch which pixels change.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Digital differential analyser](https://en.wikipedia.org/wiki/Digital_differential_analyzer_(graphics_algorithm)): DDA
- [Bresenham's line algorithm](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm): integer line drawing
- [Direct3D rasterisation rules](https://learn.microsoft.com/en-us/windows/win32/direct3d11/d3d10-graphics-programming-guide-rasterizer-stage-rules): the top-left rule
- [A trip through the graphics pipeline, part 6](https://fgiesen.wordpress.com/2011/07/06/a-trip-through-the-graphics-pipeline-2011-part-6/): fixed-point snapping, tiles, fill rules, guard band
- [A trip through the graphics pipeline, part 8](https://fgiesen.wordpress.com/2011/07/10/a-trip-through-the-graphics-pipeline-2011-part-8/): shading in quads
- [Painter's algorithm](https://en.wikipedia.org/wiki/Painter%27s_algorithm): cyclic and piercing polygons
- [Back-face culling](https://en.wikipedia.org/wiki/Back-face_culling): when culling is safe
- [GLSL 4.60 specification](https://registry.khronos.org/OpenGL/specs/gl/GLSLangSpec.4.60.html): perspective-correct interpolation by default
- [Sutherland-Hodgman algorithm](https://en.wikipedia.org/wiki/Sutherland%E2%80%93Hodgman_algorithm): polygon clipping
- [Cohen-Sutherland algorithm](https://en.wikipedia.org/wiki/Cohen%E2%80%93Sutherland_algorithm): outcodes
- [Aliasing](https://en.wikipedia.org/wiki/Aliasing): aliasing and moire patterns
- [LearnOpenGL: anti-aliasing](https://learnopengl.com/Advanced-OpenGL/Anti-Aliasing): supersampling and multisampling
- [LearnOpenGL: depth testing](https://learnopengl.com/Advanced-OpenGL/Depth-testing): early depth test, depth precision, z-fighting
- [Fast approximate anti-aliasing](https://en.wikipedia.org/wiki/Fast_approximate_anti-aliasing): FXAA and blurring
- [Temporal anti-aliasing](https://en.wikipedia.org/wiki/Temporal_anti-aliasing): jitter and ghosting

Back to the [part overview](../README.md).
