# Cameras And Projection: Drawing A Cube In Text

**Prerequisites:** [vectors and transforms](01-transforms-and-homogeneous-coordinates.md). **You will learn:** the model, view and projection matrices, why distant things look smaller, the perspective divide, the viewport transform, and how to draw a rotating cube as text.

## 1. In plain words

A camera turns a 3D world into a flat picture. Graphics does it as a short assembly line, and each station changes the coordinate system:

| Stage | Question it answers | Result is called |
|-------|---------------------|------------------|
| **Model** | where is this object in the world? | world space |
| **View** | where is it as seen from the camera? | view (camera) space |
| **Projection** | how does the lens squash it? | clip space |
| **Perspective divide** | make far things small | normalised device coordinates (NDC) |
| **Viewport** | which pixel is that? | screen space |

Analogy: you arrange objects on a table (model), walk to where you want to stand (view), choose a wide or zoom lens (projection), and print the photo at a chosen size (viewport).

## 2. The small maths kit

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
```

## 3. The view matrix

Moving a camera right looks exactly like moving the whole world left. So the view matrix is the **inverse** of the camera's own placement. `look_at` builds it from where the camera is (`eye`), what it looks at (`target`) and which way is up.

Convention used here (the classic OpenGL one): the camera looks along **negative z**, x is right, y is up.

```python
def look_at(eye, target, up=(0, 1, 0)):
    f = normalise(sub(target, eye))        # forward
    r = normalise(cross(f, up))            # right
    u = cross(r, f)                        # true up
    return [[r[0], r[1], r[2], -dot(r, eye)],
            [u[0], u[1], u[2], -dot(u, eye)],
            [-f[0], -f[1], -f[2], dot(f, eye)],
            [0, 0, 0, 1]]

view = look_at((0, 0, 5), (0, 0, 0))
print(clean(mat_vec(view, (0, 0, 0, 1))))          # the target is 5 units ahead
# (0.0, 0.0, -5.0, 1.0)
side = look_at((5, 0, 0), (0, 0, 0))               # camera moved to the +x side
print(clean(mat_vec(side, (0, 0, -1, 1))))         # this point now appears to the right
# (1.0, 0.0, -5.0, 1.0)
```

## 4. Perspective projection and the divide

With a pinhole camera, a point's position on the picture is its sideways offset **divided by its distance**. Twice as far means half as big.

A matrix can only multiply and add, so it cannot divide. The projection matrix instead copies the distance into `w`, and the hardware divides `x`, `y` and `z` by `w` afterwards. That step is the **perspective divide**.

```python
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
```

Read the output: `w` equals the distance, and the on-screen `x` and `y` halve each time the distance doubles.

The settings:

| Setting | Meaning |
|---------|---------|
| field of view | vertical opening angle; wide shows more and shrinks things |
| aspect | width divided by height of the picture |
| near, far | only depths between these two planes are drawn |

After the divide, everything visible lies between -1 and 1 on every axis: a cube called **NDC**. Its corners map to the screen's corners whatever the resolution.

## 5. Depth is not spread evenly

The `z` that survives the divide is not proportional to distance. Most of the range is used up close to the near plane.

```python
for distance in (1, 2, 10, 50, 100):
    z = divide(mat_vec(proj, (0, 0, -distance, 1)))[2]
    print(f"distance {distance:>3}  ndc z {z + 0.0:.4f}")
# distance   1  ndc z -1.0000
# distance   2  ndc z 0.0101
# distance  10  ndc z 0.8182
# distance  50  ndc z 0.9798
# distance 100  ndc z 1.0000
```

By distance 2 the value has already covered about half of the range from -1 to 1. Two surfaces far away can therefore end up with nearly the same depth and flicker (**z-fighting**). Pushing the near plane further out helps much more than pulling the far plane in.

## 6. Orthographic projection

An **orthographic** projection has no divide effect: size does not depend on distance. It is used for technical drawings, 2D games and user interfaces.

```python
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
```

## 7. The viewport transform

NDC has y pointing up; images usually count rows downwards. The viewport transform scales to the picture size and flips y.

```python
def viewport(ndc, width, height):
    x, y = ndc[0], ndc[1]
    return ((x + 1) / 2 * (width - 1), (1 - y) / 2 * (height - 1))

for corner in [(-1, 1), (1, 1), (0, 0), (1, -1)]:
    print(corner, viewport(corner, 41, 21))
# (-1, 1) (0.0, 0.0)
# (1, 1) (40.0, 0.0)
# (0, 0) (20.0, 10.0)
# (1, -1) (40.0, 20.0)
```

This version maps -1 and 1 onto the centres of the first and last pixels, which suits a text grid. GPU APIs map onto pixel **edges** (multiply by `width`) and sample at pixel centres.

## 8. The whole pipeline: a cube in ASCII

A cube has 8 vertices and 12 edges. Two vertices share an edge when they differ in exactly one coordinate. Terminal characters are about twice as tall as they are wide, so the aspect ratio is set from the picture's **physical** shape.

```python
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

print(len(VERTS), len(EDGES))
# 8 12
print(render_cube(0, 0))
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
```

Seen head on, the near face is the large square and the far face the small one inside it: that is perspective at work. Now turn the cube:

```python
print(render_cube(30, 25))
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
```

The product `proj * view * model` is computed once per object and reused for every vertex. It is often called the **MVP** matrix.

## 9. Experiment: lens against distance

A narrow field of view from far away and a wide one from close up can give a similar-sized near face with very different distortion.

```python
print(render_cube(0, 0, fov=90, eye=(0, 0, 3)))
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
print(render_cube(0, 0, fov=22, eye=(0, 0, 10)))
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
```

From close up with a wide lens the back face looks much smaller than the front. From far away with a narrow lens the two are nearly the same size. Film-makers combine the two changes to produce the "dolly zoom" effect.

## 10. Points behind the camera

The divide goes wrong when `w` is zero or negative.

```python
behind = mat_vec(proj, (1, 1, 2, 1))          # 2 units behind the camera
print(clean(behind), clean(divide(behind)))
# (1.0, 1.0, -4.061, -2.0) (-0.5, -0.5, 2.03)
```

The point is up and to the right, yet after dividing by a negative `w` it lands down and to the left. Real pipelines therefore **clip** geometry against the near plane **before** dividing. See [rasterisation: depth, clipping and aliasing](../rasterization/02-depth-clipping-and-aliasing.md).

## 11. What changes in real systems

- The vertex shader performs the matrix multiply; the divide and viewport step are done by fixed hardware.
- Conventions differ between APIs. OpenGL's default NDC depth runs from -1 to 1, while Direct3D and Vulkan use 0 to 1, and Vulkan's NDC y points down. A projection matrix must match its API.
- A common technique is **reversed z** (near is 1, far is 0) with floating-point depth, which spreads precision better.

A vertex shader, shown for comparison (GLSL, not run here):

```glsl
#version 330 core
layout(location = 0) in vec3 position;
uniform mat4 mvp;
void main() { gl_Position = mvp * vec4(position, 1.0); }
```

## 12. Common mistakes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Multiplying `model * view * proj` with column vectors | nothing visible or wildly distorted | `proj * view * model` |
| Forgetting the divide | no perspective | divide by `w` |
| `near = 0` | all depth values collapse | use a small positive near plane |
| Wrong aspect ratio | squashed picture | width over height of the real output |
| `up` parallel to the view direction | division by zero in `look_at` | choose another `up` when looking straight down |

## 13. Two real-world examples (illustrative)

### Example 1: a map that tilts
A map application shows a flat view with an orthographic projection. When the user tilts it, the app switches to perspective, so distant streets shrink towards the horizon while the map data stays the same.

### Example 2: a name label over a character
A game wants text above a character's head. It multiplies the head position by the view and projection matrices, divides, applies the viewport, and draws the label at that pixel. It first checks that `w` is positive, otherwise a character behind the player would get a label on screen.

## 14. Practice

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

## 15. Check yourself

1. Name the stages from model coordinates to pixels in order.
2. Why is the view matrix the inverse of the camera's placement?
3. What does the projection matrix put into `w`?
4. What is NDC?
5. Why is depth precision worse far away?
6. How does orthographic projection differ from perspective?
7. Why does the viewport transform flip y?
8. Why must clipping happen before the divide?

<details>
<summary>Answers</summary>

1. Model, view, projection, perspective divide, viewport.
2. Moving the camera one way looks the same as moving the world the opposite way.
3. The distance in front of the camera.
4. The cube from -1 to 1 on each axis that holds everything visible after the divide (depth range varies by API).
5. NDC depth varies with the reciprocal of distance, so most values are spent near the camera.
6. Orthographic keeps size the same at every distance.
7. NDC y points up, while image rows are numbered downwards.
8. Dividing by a zero or negative `w` produces infinite or mirrored positions.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
