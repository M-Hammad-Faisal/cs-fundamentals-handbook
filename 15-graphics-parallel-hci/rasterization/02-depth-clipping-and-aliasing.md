# Depth, Clipping And Aliasing

**Prerequisites:** [lines and triangles](01-lines-and-triangles.md) and [cameras and projection](../transforms-and-cameras/02-cameras-projection-and-ascii-cube.md). **You will learn:** how a depth buffer hides surfaces correctly, why 3D values need perspective-correct blending, how shapes are cut to the screen, and why edges look jagged and what reduces it.

## 1. In plain words

Three problems appear once there is more than one triangle: which one is **in front**, what to do with parts **off the screen**, and why slanted edges look like **staircases**.

## 2. The shared triangle code

```python
def edge(a, b, p):
    return (b[0] - a[0]) * (p[1] - a[1]) - (b[1] - a[1]) * (p[0] - a[0])

def samples(tri, w, h, ox=0.5, oy=0.5):
    """Yield (x, y, weights) for pixels whose sample point is inside."""
    a, b, c = tri
    area = edge(a, b, c)
    if area == 0:
        return
    for y in range(h):
        for x in range(w):
            p = (x + ox, y + oy)
            wts = (edge(b, c, p) / area, edge(c, a, p) / area, edge(a, b, p) / area)
            if min(wts) >= 0:
                yield x, y, wts

def text(grid): return "\n".join("".join(r) for r in grid)
```

Dividing by the signed area makes this work for either winding order.

## 3. The painter's algorithm and where it fails

Drawing far things first and near things over them works for separate layers. Sorting whole triangles fails when they **intersect** or overlap in a cycle: neither is entirely in front.

## 4. The depth buffer

Keep, for every pixel, the depth of the nearest thing drawn so far. A new pixel is written only if it is nearer. This is the **z-buffer**. Here smaller `z` means nearer, and each vertex is `(x, y, z)`.

```python
def draw(triangles, w=16, h=8):
    colour = [["."] * w for _ in range(h)]
    depth = [[float("inf")] * w for _ in range(h)]
    for ch, verts in triangles:
        xy = [v[:2] for v in verts]
        for x, y, wts in samples(xy, w, h):
            z = sum(k * v[2] for k, v in zip(wts, verts))
            if z < depth[y][x]:
                depth[y][x] = z
                colour[y][x] = ch
    return text(colour)

A = ("A", [(0, 0, 1), (16, 4, 9), (0, 8, 1)])     # near on the left
B = ("B", [(16, 0, 1), (16, 8, 1), (0, 4, 9)])    # near on the right
print(draw([A, B]))
# AA............BB
# AAAAAA....BBBBBB
# AAAAAAAABBBBBBBB
# AAAAAAAABBBBBBBB
# AAAAAAAABBBBBBBB
# AAAAAAAABBBBBBBB
# AAAAAA....BBBBBB
# AA............BB
print(draw([A, B]) == draw([B, A]))
# True
```

The two triangles pass through each other and each wins on its own side. Drawing order made no difference. (Exactly equal depths are the exception: then the first one drawn stays.)

The cost is memory for one depth value per pixel, and one comparison per candidate pixel. Transparent surfaces are still a problem: they are normally drawn after all opaque ones, sorted back to front, with depth writing switched off.

## 5. Perspective-correct blending

On screen, equal steps are **not** equal steps in the 3D world: far parts are compressed. Blending a value straight across the screen is therefore wrong. The fix: blend `value / w` and `1 / w` (both are linear on screen), then divide. `w` is the distance from the camera.

```python
def screen_linear(t, u0, u1):
    return (1 - t) * u0 + t * u1

def perspective_correct(t, u0, w0, u1, w1):
    top = (1 - t) * u0 / w0 + t * u1 / w1
    bottom = (1 - t) / w0 + t / w1
    return top / bottom

# a floor edge: texture coordinate 0 at distance 1, coordinate 1 at distance 5
for t in (0.0, 0.25, 0.5, 0.75, 1.0):
    print(t, screen_linear(t, 0, 1), round(perspective_correct(t, 0, 1, 1, 5), 3))
# 0.0 0.0 0.0
# 0.25 0.25 0.062
# 0.5 0.5 0.167
# 0.75 0.75 0.375
# 1.0 1.0 1.0
```

Half way across the screen we are only one sixth of the way along the surface. A chequered floor drawn with plain blending looks bent. GPUs apply the correction automatically unless told otherwise.

## 6. Clipping

Geometry partly outside the view must be **cut**, keeping the inside part. The **Sutherland-Hodgman** algorithm cuts a polygon against one boundary at a time.

```python
def clip_polygon(points, inside, crossing):
    out = []
    for i, cur in enumerate(points):
        prev = points[i - 1]
        if inside(cur):
            if not inside(prev):
                out.append(crossing(prev, cur))
            out.append(cur)
        elif inside(prev):
            out.append(crossing(prev, cur))
    return out

def cut(axis, limit, keep_greater):
    def inside(p):
        return p[axis] >= limit if keep_greater else p[axis] <= limit
    def crossing(p, q):
        t = (limit - p[axis]) / (q[axis] - p[axis])
        return tuple(round(p[i] + t * (q[i] - p[i]), 3) + 0.0 for i in range(len(p)))
    return inside, crossing

def clip_to_screen(poly, w, h):
    for rule in (cut(0, 0, True), cut(0, w, False), cut(1, 0, True), cut(1, h, False)):
        poly = clip_polygon(poly, *rule)
    return poly

result = clip_to_screen([(-4, 2), (12, -2), (8, 10)], 10, 8)
print(len(result))
# 7
for p in result:
    print(p)
# (5.0, 8.0)
# (0.0, 4.667)
# (0.0, 1.0)
# (4.0, 0.0)
# (10.0, 0.0)
# (10.0, 4.0)
# (8.667, 8.0)
```

A triangle can turn into a polygon with more corners, which is then split into triangles (a fan from the first corner).

**Near-plane clipping** is the one that cannot be skipped: a point behind the camera would be mirrored by the perspective divide. The same function does it in 3D.

```python
tri3 = [(-1.0, 0.0, -4.0), (1.0, 0.0, -4.0), (0.0, 0.0, 2.0)]    # third corner is behind
near = cut(2, -1.0, False)                      # keep z <= -1 (camera looks down -z)
for p in clip_polygon(tri3, *near):
    print(p)
# (-0.5, 0.0, -1.0)
# (-1.0, 0.0, -4.0)
# (1.0, 0.0, -4.0)
# (0.5, 0.0, -1.0)
```

For plain lines, the **Cohen-Sutherland** algorithm gives each end point a 4-bit code of the sides it is outside of, so whole lines can be accepted or rejected quickly.

```python
def outcode(p, w, h):
    x, y = p
    return (x < 0) | (x > w) << 1 | (y < 0) << 2 | (y > h) << 3

def quick_test(p, q):
    a, b = outcode(p, 10, 8), outcode(q, 10, 8)
    if a == 0 and b == 0: return "accept"
    if a & b: return "reject"
    return "needs clipping"

for p, q in [((1, 1), (9, 7)), ((-5, 1), (-1, 7)), ((-5, 1), (5, 5))]:
    print(p, q, quick_test(p, q))
# (1, 1) (9, 7) accept
# (-5, 1) (-1, 7) reject
# (-5, 1) (5, 5) needs clipping
```

## 7. Aliasing

A pixel gets **one** sample at its centre: in or out. So a slanted edge becomes a staircase, very thin shapes can disappear between samples, and fine patterns turn into false shapes (**moiré**). This is **aliasing**: detail finer than the sampling grid shows up as something else.

```python
RAMP = " .:-=+*#%@"

def coverage(tri, w, h, n):
    total = [[0] * w for _ in range(h)]
    for j in range(n):
        for i in range(n):
            for x, y, _ in samples(tri, w, h, (i + 0.5) / n, (j + 0.5) / n):
                total[y][x] += 1
    return [[t / (n * n) for t in row] for row in total]

def picture(cov):
    return "\n".join("".join(RAMP[round(c * (len(RAMP) - 1))] for c in row).rstrip() for row in cov)

tri = [(0, 7), (20, 0), (20, 7)]
print(picture(coverage(tri, 20, 7, 1)))
#                    @
#                 @@@@
#              @@@@@@@
#           @@@@@@@@@@
#        @@@@@@@@@@@@@
#     @@@@@@@@@@@@@@@@
#  @@@@@@@@@@@@@@@@@@@
print(picture(coverage(tri, 20, 7, 4)))
#                  .=#
#               .=#@@@
#            .-*@@@@@@
#          -*@@@@@@@@@
#       -*%@@@@@@@@@@@
#    :+%@@@@@@@@@@@@@@
# :+%@@@@@@@@@@@@@@@@@
```

The second picture uses 16 samples per pixel and averages them (**supersampling**), giving part-covered pixels an in-between shade.

A thin sliver shows the other failure:

```python
sliver = [(0, 0.6), (20, 2.6), (0, 0.9)]
for n in (1, 4):
    cov = coverage(sliver, 20, 3, n)
    print(n, sum(c > 0 for row in cov for c in row), "pixels touched")
# 1 2 pixels touched
# 4 17 pixels touched
```

With one sample the sliver only shows up where it happens to cross a centre.

## 8. Ways to reduce aliasing

| Method | Idea | Cost and limits |
|--------|------|-----------------|
| Supersampling (SSAA) | render bigger, average down | shades every sample, expensive |
| Multisampling (MSAA) | several coverage and depth samples, usually one shading per pixel per triangle | cheaper; smooths geometry edges, not detail inside a surface |
| Post-process (for example FXAA) | find jagged edges in the finished image and blur them | cheap; can soften text and detail |
| Temporal (TAA) | jitter the sample point each frame and blend frames | good quality; can ghost on motion |
| Mipmaps | use smaller, pre-averaged textures for distant surfaces | fixes shimmering textures |

How error shrinks with more samples, for one pixel cut by an edge:

```python
half = [(0, 0), (1, 0), (0, 0.7)]          # exact covered fraction is 0.35
for n in (1, 2, 4, 8, 16):
    print(n * n, coverage(half, 1, 1, n)[0][0])
# 1 0.0
# 4 0.25
# 16 0.3125
# 64 0.34375
# 256 0.34765625
```

## 9. What changes in real systems

- The depth test often runs **before** shading (early depth test), so hidden pixels cost little.
- Depth is stored with 24 or 32 bits and unevenly spread, which causes **z-fighting** on nearly coincident surfaces.
- Hardware clips against the near plane in clip space, and may use a **guard band** to avoid cutting triangles that only slightly leave the screen.
- A related API setting, shown in OpenGL-style C (not run):

```c
glEnable(GL_DEPTH_TEST);
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);   /* reset every frame */
```

## 10. Common mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Not clearing the depth buffer each frame | new objects invisible | clear it with the picture |
| Comparing the wrong way | far objects cover near ones | match the comparison to what "near" means |
| Blending textures linearly on screen | warped floors and walls | perspective-correct interpolation |
| Skipping near-plane clipping | huge triangles flash across the screen | clip before the divide |
| Coplanar decals | flickering | offset the depth slightly |
| Expecting MSAA to fix texture shimmer | shimmer remains | use mipmaps and filtering |

## 11. Two real-world examples (illustrative)

### Example 1: a road marking that flickers
A driving game draws a painted line as a separate flat shape on the road. At a distance the two flicker. The team gives the marking a small depth offset so it consistently wins.

### Example 2: a thin cable
A cable in a building viewer breaks into dashes when seen from far away. Each pixel samples only once and the cable is thinner than a pixel. Enabling multisampling, or drawing the cable at least one pixel wide with partial transparency, keeps it continuous.

## 12. Practice

1. A pixel's stored depth is 0.4. A fragment with depth 0.6 arrives (smaller is nearer). What happens?
2. Why can the painter's algorithm not order three strips that each overlap the next in a circle?
3. With `u0 = 0` at `w = 1` and `u1 = 1` at `w = 3`, what is the correct `u` half way across the screen?
4. Clip the segment from `(-2, 0)` to `(6, 4)` to `x >= 0`. Where does it cross?
5. How many coverage samples does 4x supersampling take for a 100 by 50 image?
6. Two end points have outcodes `0b0100` and `0b0101`. Can the line be rejected?

<details>
<summary>Solutions</summary>

1. It is rejected: 0.6 is farther than 0.4.
2. There is no first strip: each must be drawn before the next, all the way round.
3. `(0 + 0.5 * 1/3) / (0.5 + 0.5/3) = 0.25`.
4. At `t = 2/8 = 0.25`, so `(0, 1)`.
5. `100 * 50 * 4 = 20000`.
6. Yes: they share the bit for `0b0100`, so both ends are outside the same side.

</details>

## 13. Check yourself

1. What does a depth buffer store?
2. Why does drawing order stop mattering for opaque surfaces?
3. Which quantities are linear across the screen under perspective?
4. What does Sutherland-Hodgman produce?
5. Why is near-plane clipping necessary?
6. What causes aliasing?
7. How does MSAA differ from supersampling?
8. Why are transparent surfaces still sorted?

<details>
<summary>Answers</summary>

1. For each pixel, the depth of the nearest surface drawn so far.
2. Every candidate is compared with the stored depth, so the nearest wins whenever it arrives.
3. `1/w` and `value/w`.
4. The part of a polygon inside the boundaries, as a new list of corners.
5. Points behind the camera are mirrored by dividing by a negative `w`.
6. Sampling too coarsely for the detail in the shape or pattern.
7. It takes several coverage samples but usually shades once per pixel per triangle.
8. Blending depends on what is already behind, so order changes the result.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
