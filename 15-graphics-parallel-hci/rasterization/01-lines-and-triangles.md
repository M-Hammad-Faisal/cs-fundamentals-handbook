# Lines And Triangles: Turning Shapes Into Pixels

**Prerequisites:** [cameras and projection](../transforms-and-cameras/02-cameras-projection-and-ascii-cube.md) explains where the screen coordinates come from. **You will learn:** how lines are drawn with integers only, how the edge function decides whether a pixel is inside a triangle, how neighbouring triangles share an edge without gaps or double drawing, and how barycentric weights blend values across a triangle.

## 1. In plain words

A screen is a grid of squares (**pixels**). A shape is described by exact coordinates. **Rasterisation** is choosing which squares to colour so the grid looks like the shape.

Analogy: making a picture in cross-stitch. The design is a smooth outline, but you can only fill whole squares of the fabric, so you need a rule for which ones.

All grids here have `x` growing right and `y` growing **down**, as in most image formats.

## 2. A first line: step and round

Walk along the longer axis one pixel at a time and round the other coordinate. This is the **DDA** method.

```python
def canvas(w, h): return [["."] * w for _ in range(h)]
def show(grid): print("\n".join("".join(row) for row in grid))

def dda(x0, y0, x1, y1):
    n = max(abs(x1 - x0), abs(y1 - y0)) or 1
    return [(int(x0 + (x1 - x0) * i / n + 0.5), int(y0 + (y1 - y0) * i / n + 0.5))
            for i in range(n + 1)]

g = canvas(12, 5)
for x, y in dda(0, 0, 11, 4):
    g[y][x] = "#"
show(g)
# ##..........
# ..###.......
# .....##.....
# .......###..
# ..........##
```

The rounding expression `int(v + 0.5)` is correct for non-negative coordinates, which is all a screen has.

## 3. Bresenham: the same line with integers

**Bresenham's algorithm** keeps an integer **error** that says how far the chosen pixels have drifted from the true line, and nudges the other coordinate when the drift passes half a pixel. No fractions, no rounding.

```python
def bresenham(x0, y0, x1, y1):
    dx, dy = abs(x1 - x0), -abs(y1 - y0)
    sx = 1 if x0 < x1 else -1
    sy = 1 if y0 < y1 else -1
    err, points = dx + dy, []
    while True:
        points.append((x0, y0))
        if (x0, y0) == (x1, y1):
            return points
        e2 = 2 * err
        if e2 >= dy:
            err += dy
            x0 += sx
        if e2 <= dx:
            err += dx
            y0 += sy

g = canvas(13, 9)
for end in [(12, 4), (8, 8), (0, 8), (12, 0)]:
    for x, y in bresenham(0, 0, *end):
        g[y][x] = "#"
show(g)
# #############
# #####........
# #.#..###.....
# #..#....###..
# #...#......##
# #....#.......
# #.....#......
# #......#.....
# #.......#....
print(bresenham(0, 0, 4, 2))
# [(0, 0), (1, 1), (2, 1), (3, 2), (4, 2)]
print(len(bresenham(2, 7, 9, 1)), max(abs(9 - 2), abs(1 - 7)) + 1)
# 8 8
```

One function handles every direction. The line always has `max(|dx|, |dy|) + 1` pixels.

## 4. Inside or outside: the edge function

For an edge from `a` to `b` and a point `p`, this number is positive on one side of the line, negative on the other and zero on it:

`E = (bx - ax) * (py - ay) - (by - ay) * (px - ax)`

It is the z part of a cross product. A point is inside a triangle when it is on the same side of all three edges. With `y` pointing down, a triangle whose vertices go **clockwise on screen** gives positive values inside.

```python
def edge(a, b, p):
    return (b[0] - a[0]) * (p[1] - a[1]) - (b[1] - a[1]) * (p[0] - a[0])

tri = ((1, 1), (11, 2), (4, 9))
area2 = edge(tri[0], tri[1], tri[2])               # twice the signed area
print(area2)
# 77
for p in [(5, 4), (11, 8), (6, 1.5)]:
    values = [edge(tri[i], tri[(i + 1) % 3], p) for i in range(3)]
    print(p, values, all(v >= 0 for v in values))
# (5, 4) [26, 28, 23] True
# (11, 8) [60, -42, 59] False
# (6, 1.5) [0.0, 38.5, 38.5] True
```

## 5. Filling a triangle

Visit only the pixels in the triangle's **bounding box**, and test the **centre** of each, at `(x + 0.5, y + 0.5)`.

```python
def fill(grid, a, b, c, ch):
    if edge(a, b, c) < 0:                           # force one winding order
        b, c = c, b
    xs, ys = [a[0], b[0], c[0]], [a[1], b[1], c[1]]
    count = 0
    for y in range(max(min(ys), 0), min(max(ys), len(grid))):
        for x in range(max(min(xs), 0), min(max(xs), len(grid[0]))):
            p = (x + 0.5, y + 0.5)
            if edge(a, b, p) >= 0 and edge(b, c, p) >= 0 and edge(c, a, p) >= 0:
                grid[y][x] = ch
                count += 1
    return count

g = canvas(12, 9)
print(fill(g, *tri, "#"))
# 42
show(g)
# ............
# .#####......
# ..#########.
# ..########..
# ..#######...
# ...#####....
# ...####.....
# ...###......
# ....#.......
```

The pixel tests are independent of each other, which is why graphics hardware can run many at once. This is one reason graphics processors have thousands of small cores.

## 6. Shared edges and the top-left rule

Meshes are made of triangles that touch. If a pixel centre lies exactly on a shared edge, `>= 0` draws it **twice** (wrong for transparency), and `> 0` draws it **never** (a visible crack).

The usual fix is the **top-left rule**: a centre on an edge belongs to the triangle only if that edge is a *top* edge (flat, with the triangle below it) or a *left* edge. With the clockwise order used here, a top edge runs to the right and a left edge runs upwards.

```python
def covered(a, b, c, rule):
    if edge(a, b, c) < 0:
        b, c = c, b
    pixels = []
    for y in range(8):
        for x in range(8):
            p, inside = (x + 0.5, y + 0.5), True
            for u, v in ((a, b), (b, c), (c, a)):
                e = edge(u, v, p)
                top_left = (v[1] == u[1] and v[0] > u[0]) or v[1] < u[1]
                if rule == "inclusive":
                    inside = inside and e >= 0
                elif rule == "exclusive":
                    inside = inside and e > 0
                else:
                    inside = inside and (e > 0 or (e == 0 and top_left))
            if inside:
                pixels.append((x, y))
    return pixels

first = ((0, 0), (8, 0), (8, 8))
second = ((0, 0), (8, 8), (0, 8))                  # shares the diagonal
for rule in ("inclusive", "exclusive", "top-left"):
    one, two = set(covered(*first, rule)), set(covered(*second, rule))
    print(rule, len(one), len(two), "both:", len(one & two), "missed:", 64 - len(one | two))
# inclusive 36 36 both: 8 missed: 0
# exclusive 28 28 both: 0 missed: 8
# top-left 36 28 both: 0 missed: 0
```

The two triangles make an 8 by 8 square, 64 pixels. Only the top-left rule gives every pixel to exactly one of them.

## 7. Barycentric coordinates

Divide the three edge values by twice the area and you get three **weights** that add up to 1. Each weight belongs to the vertex **opposite** that edge, and says how much of that vertex the point "is".

| Point | Weights |
|-------|---------|
| at vertex A | `(1, 0, 0)` |
| middle of edge AB | `(0.5, 0.5, 0)` |
| centroid | `(1/3, 1/3, 1/3)` |
| outside | at least one is negative |

```python
def barycentric(a, b, c, p):
    area = edge(a, b, c)
    return (edge(b, c, p) / area, edge(c, a, p) / area, edge(a, b, p) / area)

a, b, c = (0, 0), (12, 0), (0, 12)
for p in [(0, 0), (6, 0), (4, 4), (10, 10)]:
    w = barycentric(a, b, c, p)
    print(p, [round(v, 3) + 0.0 for v in w], round(sum(w), 3))
# (0, 0) [1.0, 0.0, 0.0] 1.0
# (6, 0) [0.5, 0.5, 0.0] 1.0
# (4, 4) [0.333, 0.333, 0.333] 1.0
# (10, 10) [-0.667, 0.833, 0.833] 1.0
```

## 8. Blending values across a triangle

Give each vertex a value (brightness, a colour channel, a texture coordinate) and mix them with the weights. Here brightness becomes a character.

```python
RAMP = ".:-=+*#%@"

def shade_triangle(w, h, verts, values):
    grid = [[" "] * w for _ in range(h)]
    a, b, c = verts
    for y in range(h):
        for x in range(w):
            wa, wb, wc = barycentric(a, b, c, (x + 0.5, y + 0.5))
            if min(wa, wb, wc) >= 0:
                v = wa * values[0] + wb * values[1] + wc * values[2]
                grid[y][x] = RAMP[min(int(v * len(RAMP)), len(RAMP) - 1)]
    return "\n".join("".join(r).rstrip() for r in grid)

print(shade_triangle(30, 12, ((0, 0), (30, 0), (0, 12)), (0.0, 1.0, 0.5)))
# ...:::---====+++***####%%%@@@
# .::::---===++++***###%%%%@
# ::::---===++++***###%%%%
# ::----===+++****###%%
# :---====+++***####%
# ---===++++***###
# --===++++***##
# -===+++****
# ===+++***
# =++++*
# ++++
# +
```

The same three weights can blend any number of attributes. In 3D there is a catch: blending must correct for perspective, covered in the [next lesson](02-depth-clipping-and-aliasing.md).

## 9. Stepping instead of recomputing

`E` changes by a fixed amount when `x` increases by 1, so a loop can add instead of multiply.

```python
a, b = (1, 1), (11, 2)
step_x = -(b[1] - a[1])
value = edge(a, b, (0, 5))
row = []
for x in range(5):
    row.append((value, edge(a, b, (x, 5))))
    value += step_x
print(row)
# [(41, 41), (40, 40), (39, 39), (38, 38), (37, 37)]
```

The first number of each pair is stepped, the second computed directly. They agree.

## 10. What changes in real systems

- Hardware uses **fixed-point** vertex coordinates (with sub-pixel bits), so edge tests are exact integer arithmetic and shared edges behave.
- Triangles are tested in small **tiles**, and pixels are shaded in 2x2 groups so texture detail can be chosen from differences between neighbours.
- Graphics APIs specify their fill rules; Direct3D documents a top-left rule.
- 2D libraries add anti-aliasing to lines; plain Bresenham is used where hard pixels are wanted or speed on small devices matters.

## 11. Common mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Testing pixel corners, not centres | shape shifted by half a pixel | sample at `+0.5` |
| Ignoring winding order | some triangles vanish | swap two vertices when the area is negative |
| `>=` on every edge | shared pixels drawn twice | top-left rule |
| Dividing by zero area | crash on degenerate triangles | skip when the area is 0 |
| Looping over the whole screen per triangle | very slow | loop over the bounding box, clamped to the screen |
| Line code that only works going right | missing lines | use signed steps `sx`, `sy` |

## 12. Two real-world examples (illustrative)

### Example 1: a chart library
A dashboard draws thousands of line segments. For a thin, sharp grid it snaps coordinates to pixel centres so each grid line covers one pixel row instead of being smeared over two.

### Example 2: a seam in a mesh
A developer sees faint bright dots along the joins of a semi-transparent model. Pixels on shared edges are being blended twice by custom software rasterising code. Applying a top-left rule removes the dots.

## 13. Practice

1. List the pixels Bresenham gives from `(0, 0)` to `(3, 3)`.
2. How many pixels does a line from `(1, 2)` to `(4, 12)` have?
3. Compute `edge((0,0), (4,0), (2,3))`. Which side is the point on in this convention?
4. In the triangle `(0,0)`, `(8,0)`, `(0,8)`, what are the weights of `(2, 2)`?
5. Vertex brightnesses are 0, 1 and 1. What is the brightness at the centroid?
6. Is the edge from `(5, 7)` to `(5, 1)` a left edge in the clockwise order used here?

<details>
<summary>Solutions</summary>

1. `(0,0), (1,1), (2,2), (3,3)`.
2. `max(3, 10) + 1 = 11`.
3. `4 * 3 - 0 * 2 = 12`, positive: the inside side of that edge.
4. Twice the area is 64. The weights are `(0.5, 0.25, 0.25)`.
5. `(0 + 1 + 1) / 3`, about 0.667.
6. Yes, it runs upwards (`y` decreases).

</details>

## 14. Check yourself

1. What does rasterisation do?
2. What does Bresenham's error term record?
3. What does the sign of the edge function tell you?
4. Why only loop over the bounding box?
5. What goes wrong with `>=` on a shared edge?
6. State the top-left rule.
7. What do barycentric weights add up to?
8. Why can pixels be tested in parallel?

<details>
<summary>Answers</summary>

1. Chooses the pixels that represent a shape.
2. How far the chosen pixels are from the true line.
3. Which side of the edge's line the point is on.
4. No pixel outside it can be inside the triangle.
5. Both triangles draw the pixels lying on the edge.
6. A pixel centre on an edge counts only if it is a top or left edge.
7. 1.
8. Each test uses only the triangle and that pixel's position.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
