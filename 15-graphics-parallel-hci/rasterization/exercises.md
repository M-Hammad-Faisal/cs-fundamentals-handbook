# Rasterisation: Exercises

These problems go with the [Rasterisation lesson](README.md). Try each one before opening its solution.

## Problems

### Lines And Triangles

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# [(0, 0), (1, 1), (2, 1), (3, 2), (4, 2)]
# 8 8

def edge(a, b, p):
    return (b[0] - a[0]) * (p[1] - a[1]) - (b[1] - a[1]) * (p[0] - a[0])

tri = ((1, 1), (11, 2), (4, 9))
area2 = edge(tri[0], tri[1], tri[2])               # twice the signed area
# 77
for p in [(5, 4), (11, 8), (6, 1.5)]:
    values = [edge(tri[i], tri[(i + 1) % 3], p) for i in range(3)]
    print(p, values, all(v >= 0 for v in values))
# (5, 4) [26, 28, 23] True
# (11, 8) [60, -42, 59] False
# (6, 1.5) [0.0, 38.5, 38.5] True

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

a, b = (1, 1), (11, 2)
step_x = -(b[1] - a[1])
value = edge(a, b, (0, 5))
row = []
for x in range(5):
    row.append((value, edge(a, b, (x, 5))))
    value += step_x
# [(41, 41), (40, 40), (39, 39), (38, 38), (37, 37)]
```

</details>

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

### Depth, Clipping And Aliasing

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# AA............BB
# AAAAAA....BBBBBB
# AAAAAAAABBBBBBBB
# AAAAAAAABBBBBBBB
# AAAAAAAABBBBBBBB
# AAAAAAAABBBBBBBB
# AAAAAA....BBBBBB
# AA............BB
# True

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

tri3 = [(-1.0, 0.0, -4.0), (1.0, 0.0, -4.0), (0.0, 0.0, 2.0)]    # third corner is behind
near = cut(2, -1.0, False)                      # keep z <= -1 (camera looks down -z)
for p in clip_polygon(tri3, *near):
    print(p)
# (-0.5, 0.0, -1.0)
# (-1.0, 0.0, -4.0)
# (1.0, 0.0, -4.0)
# (0.5, 0.0, -1.0)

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
#                    @
#                 @@@@
#              @@@@@@@
#           @@@@@@@@@@
#        @@@@@@@@@@@@@
#     @@@@@@@@@@@@@@@@
#  @@@@@@@@@@@@@@@@@@@
#                  .=#
#               .=#@@@
#            .-*@@@@@@
#          -*@@@@@@@@@
#       -*%@@@@@@@@@@@
#    :+%@@@@@@@@@@@@@@
# :+%@@@@@@@@@@@@@@@@@

sliver = [(0, 0.6), (20, 2.6), (0, 0.9)]
for n in (1, 4):
    cov = coverage(sliver, 20, 3, n)
    print(n, sum(c > 0 for row in cov for c in row), "pixels touched")
# 1 2 pixels touched
# 4 17 pixels touched

half = [(0, 0), (1, 0), (0, 0.7)]          # exact covered fraction is 0.35
for n in (1, 2, 4, 8, 16):
    print(n * n, coverage(half, 1, 1, n)[0][0])
# 1 0.0
# 4 0.25
# 16 0.3125
# 64 0.34375
# 256 0.34765625
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Lines And Triangles](01-lines-and-triangles.md) · [Depth, Clipping And Aliasing](02-depth-clipping-and-aliasing.md)
