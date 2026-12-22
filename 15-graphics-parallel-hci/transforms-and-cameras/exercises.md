# Transforms And Cameras: Exercises

These problems go with the [Transforms And Cameras lesson](README.md). Try each one before opening its solution.

## Problems

### Vectors And Transforms

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math

def add(a, b): return (a[0] + b[0], a[1] + b[1], a[2] + b[2])
def sub(a, b): return (a[0] - b[0], a[1] - b[1], a[2] - b[2])
def scale(a, s): return (a[0] * s, a[1] * s, a[2] * s)
def dot(a, b): return a[0] * b[0] + a[1] * b[1] + a[2] * b[2]
def length(a): return math.sqrt(dot(a, a))
def normalise(a): return scale(a, 1 / length(a))
def clean(v): return tuple(round(c, 3) + 0.0 for c in v)   # + 0.0 turns -0.0 into 0.0

lamp = (1, 5, 2)
book = (4, 1, 2)
to_book = sub(book, lamp)
# (3, -4, 0) 5.0
# (0.6, -0.8, 0.0)

def cross(a, b):
    return (a[1] * b[2] - a[2] * b[1],
            a[2] * b[0] - a[0] * b[2],
            a[0] * b[1] - a[1] * b[0])

forward = (0, 0, -1)
for name, other in [("ahead", (0, 0, -1)), ("side", (1, 0, 0)), ("behind", (0, 0, 1))]:
    print(name, dot(forward, other))
# ahead 1
# side 0
# behind -1
a, b, c = (0, 0, 0), (2, 0, 0), (0, 3, 0)          # counter-clockwise seen from +z
normal = cross(sub(b, a), sub(c, a))
# (0, 0, 6) 3.0
# (0, 0, -6)

def mat_vec(m, v):
    return tuple(sum(m[r][c] * v[c] for c in range(4)) for r in range(4))

def mat_mul(a, b):
    return [[sum(a[r][k] * b[k][c] for k in range(4)) for c in range(4)] for r in range(4)]

def translate(tx, ty, tz):
    return [[1, 0, 0, tx], [0, 1, 0, ty], [0, 0, 1, tz], [0, 0, 0, 1]]

point = (2, 3, 4, 1)
direction = (2, 3, 4, 0)
move = translate(10, 0, -1)
# (12, 3, 3, 1)
# (2, 3, 4, 0)

def scaling(sx, sy, sz):
    return [[sx, 0, 0, 0], [0, sy, 0, 0], [0, 0, sz, 0], [0, 0, 0, 1]]

def rot_x(deg):
    c, s = math.cos(math.radians(deg)), math.sin(math.radians(deg))
    return [[1, 0, 0, 0], [0, c, -s, 0], [0, s, c, 0], [0, 0, 0, 1]]

def rot_y(deg):
    c, s = math.cos(math.radians(deg)), math.sin(math.radians(deg))
    return [[c, 0, s, 0], [0, 1, 0, 0], [-s, 0, c, 0], [0, 0, 0, 1]]

def rot_z(deg):
    c, s = math.cos(math.radians(deg)), math.sin(math.radians(deg))
    return [[c, -s, 0, 0], [s, c, 0, 0], [0, 0, 1, 0], [0, 0, 0, 1]]

x_axis = (1, 0, 0, 1)
# (0.0, 1.0, 0.0, 1.0)
# (0.0, 0.0, -1.0, 1.0)
# (2.0, 3.0, 1.0, 1.0)

p = (1, 0, 0, 1)
turn, shift = rot_z(90), translate(5, 0, 0)
# (5.0, 1.0, 0.0, 1.0)
# (0.0, 6.0, 0.0, 1.0)

def rotate_about(pivot, deg):
    px, py, pz = pivot
    return mat_mul(translate(px, py, pz), mat_mul(rot_z(deg), translate(-px, -py, -pz)))

door = rotate_about((3, 0, 0), 90)
# (3.0, 0.0, 0.0, 1.0)
# (3.0, 1.0, 0.0, 1.0)

def hand_position(shoulder_deg, elbow_deg):
    upper = rot_z(shoulder_deg)                               # shoulder at the origin
    fore = mat_mul(upper, mat_mul(translate(2, 0, 0), rot_z(elbow_deg)))
    return clean(mat_vec(fore, (1, 0, 0, 1)))[:2]             # forearm is 1 unit long

for shoulder, elbow in [(0, 0), (90, 0), (90, -90), (0, 90)]:
    print(shoulder, elbow, hand_position(shoulder, elbow))
# 0 0 (3.0, 0.0)
# 90 0 (0.0, 3.0)
# 90 -90 (1.0, 2.0)
# 0 90 (2.0, 1.0)

def transpose(m): return [list(row) for row in zip(*m)]

model = mat_mul(translate(4, 1, 0), rot_z(30))
inverse = mat_mul(transpose(rot_z(30)), translate(-4, -1, 0))
p = (2, 5, 7, 1)
# (2.0, 5.0, 7.0, 1.0)

tangent = (1, -1, 0, 0)            # lies along the slanted surface
normal = (1, 1, 0, 0)              # at right angles to it
stretch = scaling(4, 1, 1)
new_tangent = mat_vec(stretch, tangent)
wrong = mat_vec(stretch, normal)
right = mat_vec(scaling(1 / 4, 1, 1), normal)
# 15
# 0.0
```

</details>

1. Find the unit vector from `(1, 1, 1)` to `(3, 4, 7)`.
2. Using a dot product, test whether `(2, 1, 0)` and `(-1, 2, 5)` are at right angles.
3. Write the normal of the triangle `(0,0,0)`, `(0,0,1)`, `(1,0,0)`. Which way does it point?
4. Rotate `(2, 0, 0)` by 90 degrees about z, then translate by `(0, 0, 3)`. Where does it end up?
5. Rotate the point `(2, 1, 0)` by 180 degrees about the pivot `(1, 1, 0)`.
6. In the two-part arm of section 7, where is the hand for shoulder 180 and elbow 0?

<details>
<summary>Solutions</summary>

1. The difference is `(2, 3, 6)` with length 7, so the unit vector is `(2/7, 3/7, 6/7)`.
2. `2*-1 + 1*2 + 0*5 = 0`, so yes.
3. `cross((0,0,1), (1,0,0)) = (0, 1, 0)`: straight up the y axis.
4. The rotation gives `(0, 2, 0)`, then the translation gives `(0, 2, 3)`.
5. Relative to the pivot the point is `(1, 0, 0)`. Turned half way it is `(-1, 0, 0)`, so the result is `(0, 1, 0)`.
6. The whole arm of length 3 points along negative x: `(-3, 0)`.

</details>

### Cameras And Projection

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math

def sub(a, b): return (a[0] - b[0], a[1] - b[1], a[2] - b[2])
def dot(a, b): return a[0] * b[0] + a[1] * b[1] + a[2] * b[2]
def cross(a, b):
    return (a[1] * b[2] - a[2] * b[1], a[2] * b[0] - a[0] * b[2], a[0] * b[1] - a[1] * b[0])
def normalise(a):
    n = math.sqrt(dot(a, a))
    return (a[0] / n, a[1] / n, a[2] / n)
def clean(v): return tuple(round(c, 3) + 0.0 for c in v)

def mat_vec(m, v):
    return tuple(sum(m[r][c] * v[c] for c in range(4)) for r in range(4))
def mat_mul(a, b):
    return [[sum(a[r][k] * b[k][c] for k in range(4)) for c in range(4)] for r in range(4)]
def translate(x, y, z):
    return [[1, 0, 0, x], [0, 1, 0, y], [0, 0, 1, z], [0, 0, 0, 1]]
def rot_x(deg):
    c, s = math.cos(math.radians(deg)), math.sin(math.radians(deg))
    return [[1, 0, 0, 0], [0, c, -s, 0], [0, s, c, 0], [0, 0, 0, 1]]
def rot_y(deg):
    c, s = math.cos(math.radians(deg)), math.sin(math.radians(deg))
    return [[c, 0, s, 0], [0, 1, 0, 0], [-s, 0, c, 0], [0, 0, 0, 1]]

def look_at(eye, target, up=(0, 1, 0)):
    f = normalise(sub(target, eye))        # forward
    r = normalise(cross(f, up))            # right
    u = cross(r, f)                        # true up
    return [[r[0], r[1], r[2], -dot(r, eye)],
            [u[0], u[1], u[2], -dot(u, eye)],
            [-f[0], -f[1], -f[2], dot(f, eye)],
            [0, 0, 0, 1]]

view = look_at((0, 0, 5), (0, 0, 0))
# (0.0, 0.0, -5.0, 1.0)
side = look_at((5, 0, 0), (0, 0, 0))               # camera moved to the +x side
# (1.0, 0.0, -5.0, 1.0)

def perspective(fov_y_deg, aspect, near, far):
    t = 1 / math.tan(math.radians(fov_y_deg) / 2)
    return [[t / aspect, 0, 0, 0],
            [0, t, 0, 0],
            [0, 0, (far + near) / (near - far), 2 * far * near / (near - far)],
            [0, 0, -1, 0]]

def divide(clip):
    x, y, z, w = clip
    return (x / w, y / w, z / w)

proj = perspective(90, 1.0, 1, 100)
for distance in (2, 4, 8):
    clip = mat_vec(proj, (1, 1, -distance, 1))
    print(distance, clean(clip), clean(divide(clip)))
# 2 (1.0, 1.0, 0.02, 2.0) (0.5, 0.5, 0.01)
# 4 (1.0, 1.0, 2.061, 4.0) (0.25, 0.25, 0.515)
# 8 (1.0, 1.0, 6.141, 8.0) (0.125, 0.125, 0.768)

for distance in (1, 2, 10, 50, 100):
    z = divide(mat_vec(proj, (0, 0, -distance, 1)))[2]
    print(f"distance {distance:>3}  ndc z {z + 0.0:.4f}")
# distance   1  ndc z -1.0000
# distance   2  ndc z 0.0101
# distance  10  ndc z 0.8182
# distance  50  ndc z 0.9798
# distance 100  ndc z 1.0000

def orthographic(half_w, half_h, near, far):
    return [[1 / half_w, 0, 0, 0],
            [0, 1 / half_h, 0, 0],
            [0, 0, -2 / (far - near), -(far + near) / (far - near)],
            [0, 0, 0, 1]]

flat = orthographic(4, 4, 1, 100)
for distance in (2, 8):
    print(distance, clean(divide(mat_vec(flat, (1, 1, -distance, 1))))[:2])
# 2 (0.25, 0.25)
# 8 (0.25, 0.25)

def viewport(ndc, width, height):
    x, y = ndc[0], ndc[1]
    return ((x + 1) / 2 * (width - 1), (1 - y) / 2 * (height - 1))

for corner in [(-1, 1), (1, 1), (0, 0), (1, -1)]:
    print(corner, viewport(corner, 41, 21))
# (-1, 1) (0.0, 0.0)
# (1, 1) (40.0, 0.0)
# (0, 0) (20.0, 10.0)
# (1, -1) (40.0, 20.0)

VERTS = [(x, y, z) for x in (-1, 1) for y in (-1, 1) for z in (-1, 1)]
EDGES = [(i, j) for i in range(8) for j in range(i + 1, 8)
         if sum(a != b for a, b in zip(VERTS[i], VERTS[j])) == 1]

def draw_line(grid, p, q, ch):
    steps = max(1, int(max(abs(q[0] - p[0]), abs(q[1] - p[1]))) * 2)
    for i in range(steps + 1):
        x = int(p[0] + (q[0] - p[0]) * i / steps + 0.5)
        y = int(p[1] + (q[1] - p[1]) * i / steps + 0.5)
        if 0 <= y < len(grid) and 0 <= x < len(grid[0]):
            grid[y][x] = ch

def render_cube(yaw, pitch, fov=50, eye=(0, 0, 5), width=41, height=21):
    model = mat_mul(rot_x(pitch), rot_y(yaw))
    view = look_at(eye, (0, 0, 0))
    proj = perspective(fov, width / (height * 2), 1, 100)
    mvp = mat_mul(proj, mat_mul(view, model))
    pts = [viewport(divide(mat_vec(mvp, (*v, 1))), width, height) for v in VERTS]
    grid = [[" "] * width for _ in range(height)]
    for i, j in EDGES:
        draw_line(grid, pts[i], pts[j], "#")
    return "\n".join("".join(row).rstrip() for row in grid)

# 8 12
#
#
#
#
#
#          #######################
#          # ################### #
#          #   #             #   #
#          #   #             #   #
#          #   #             #   #
#          #   #             #   #
#          #   #             #   #
#          #   #             #   #
#          #   #             #   #
#          # ################### #
#          #######################

#
#
#
#
#
#         ######################
#         ####           #     ######
#         #  ####     ###########   #
#         #     ######   #          #
#          #     #       #         #
#          #     #      #          #
#          #     ##  #####         #
#          #  ########    ###     ##
#           ###   #          ###  #
#            ##   #            ####
#             ##  #          #####
#              ####     ######
#                #######
#                 #

#
#
#
#
#
#           #####################
#           ###               ###
#           #  ##           ##  #
#           #    ###########    #
#           #    #         #    #
#           #    #         #    #
#           #    #         #    #
#           #    #         #    #
#           #  ###############  #
#           ####             ####
#           #####################
#
#
#
#
#         #########################
#         #########################
#         # #                   # #
#         # #                   # #
#         # #                   # #
#         # #                   # #
#         # #                   # #
#         # #                   # #
#         # #                   # #
#         # #                   # #
#         # #                   # #
#         #########################
#         #########################

behind = mat_vec(proj, (1, 1, 2, 1))          # 2 units behind the camera
# (1.0, 1.0, -4.061, -2.0) (-0.5, -0.5, 2.03)
```

</details>

1. A point is 3 units right and 6 units ahead, with a 90 degree field of view and aspect 1. What is its NDC x?
2. Where does NDC `(0.5, 0.5)` land in an 81 by 41 grid using the `viewport` function above?
3. Which matrix changes when the camera moves, and which when an object moves?
4. Why does a ball at distance 20 look half the size of the same ball at distance 10?
5. You want a picture twice as wide as it is tall, in square pixels. What aspect do you pass?
6. A point has clip coordinates `(2, -1, 3, 4)`. Give its NDC.

<details>
<summary>Solutions</summary>

1. With 90 degrees the scale factor is 1, so `x = 3 / 6 = 0.5`.
2. x is `(0.5 + 1) / 2 * 80 = 60`, y is `(1 - 0.5) / 2 * 40 = 10`.
3. The view matrix for the camera; that object's model matrix for the object.
4. The perspective divide divides by distance, so doubling the distance halves the size.
5. `2.0`.
6. `(0.5, -0.25, 0.75)`.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Vectors And Transforms](01-transforms-and-homogeneous-coordinates.md) · [Cameras And Projection](02-cameras-projection-and-ascii-cube.md)
