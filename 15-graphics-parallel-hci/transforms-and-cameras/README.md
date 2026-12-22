# Transforms And Cameras

Every 3D program has to answer one question millions of times: where on the screen does this point of the world appear? The answer is a few small matrices and one division.

## Detailed lessons

- [Vectors and transforms: homogeneous coordinates](01-transforms-and-homogeneous-coordinates.md): dot and cross products, 4x4 matrices, order of transforms, parent and child parts, normals
- [Cameras and projection: drawing a cube in text](02-cameras-projection-and-ascii-cube.md): view and projection matrices, the perspective divide, the viewport, a cube rendered as ASCII

The rest of this page is the concept overview and quick reference.

## 1. The idea

A model is a list of **vertices** (corner points). Nothing about it says where it is or who is looking. A **transform** is a rule applied to every vertex: move, turn, resize, or view from somewhere.

Analogy: taking a photograph. You place the subject, choose where to stand, choose a lens, and print at some size.

| Step | Analogy | Matrix or operation |
|------|---------|---------------------|
| model | place the subject | model matrix |
| view | choose where to stand | view matrix |
| projection | choose a lens | projection matrix |
| perspective divide | far things shrink | divide by `w` |
| viewport | print at a size | scale and flip to pixels |

## 2. Vectors in one minute

| Operation | Gives | Used for |
|-----------|-------|----------|
| `b - a` | direction from `a` to `b` | aiming, edges |
| length, normalise | distance; unit direction | lighting, cameras |
| dot product | how much two directions agree | angles, facing tests |
| cross product | a direction at right angles to both | face normals, camera axes |

```python
def sub(a, b): return tuple(x - y for x, y in zip(a, b))
def dot(a, b): return sum(x * y for x, y in zip(a, b))
def cross(a, b):
    return (a[1] * b[2] - a[2] * b[1], a[2] * b[0] - a[0] * b[2], a[0] * b[1] - a[1] * b[0])

a, b, c = (0, 0, 0), (1, 0, 0), (0, 1, 0)
normal = cross(sub(b, a), sub(c, a))
camera = (0, 0, 5)
print(normal, dot(normal, sub(camera, a)) > 0)     # face normal, is it facing the camera?
# (0, 0, 1) True
```

That last test is **back-face culling**: a closed solid's faces that point away from the camera can be skipped.

## 3. Homogeneous coordinates

Add a fourth number `w` to each position. A point has `w = 1`; a direction has `w = 0`. Now a translation can be written as a matrix, so all transforms combine by multiplication.

```python
def mat_vec(m, v): return tuple(dot(row, v) for row in m)

move = [[1, 0, 0, 5], [0, 1, 0, 0], [0, 0, 1, 0], [0, 0, 0, 1]]
print(mat_vec(move, (1, 2, 3, 1)))     # point: moved
# (6, 2, 3, 1)
print(mat_vec(move, (1, 2, 3, 0)))     # direction: unchanged
# (1, 2, 3, 0)
```

## 4. Order matters

With column vectors, `T R v` rotates first and translates second. Turning then walking does not end where walking then turning does.

```python
def mat_mul(a, b):
    return [[dot(row, col) for col in zip(*b)] for row in a]

quarter_turn = [[0, -1, 0, 0], [1, 0, 0, 0], [0, 0, 1, 0], [0, 0, 0, 1]]   # 90 degrees about z
p = (1, 0, 0, 1)
print(mat_vec(mat_mul(move, quarter_turn), p))
# (5, 1, 0, 1)
print(mat_vec(mat_mul(quarter_turn, move), p))
# (0, 6, 0, 1)
```

## 5. Perspective

The projection matrix copies the distance into `w`, and dividing by `w` makes far things small. With a 90 degree field of view and a square picture it is simply:

```python
def project(x, y, z):          # z is negative in front of the camera
    w = -z
    return (x / w, y / w)

for z in (-2, -4, -8):
    print(z, project(1, 1, z))
# -2 (0.5, 0.5)
# -4 (0.25, 0.25)
# -8 (0.125, 0.125)
```

An **orthographic** projection skips this: size does not change with distance.

## 6. The viewport

After the divide, visible points lie between -1 and 1. The viewport stretches that square to the picture and flips y, because rows are counted downwards.

```python
def to_pixel(x, y, width, height):
    return (round((x + 1) / 2 * (width - 1)), round((1 - y) / 2 * (height - 1)))

print(to_pixel(*project(1, 1, -2), 41, 21))
# (30, 5)
```

## 7. Common mistakes

| Mistake | Fix |
|---------|-----|
| Reading a matrix chain left to right | with column vectors, read right to left |
| Spinning an object around the world origin | move its pivot to the origin first |
| Treating normals like points | use the inverse transpose |
| Projecting points behind the camera | clip against the near plane first |
| Near plane set extremely close | move it out to keep depth precision |
| Mixing conventions from two APIs | check handedness, depth range and y direction |

## 8. Where it appears

- Games and simulators: every object, camera and joint.
- Design and map software: pan, zoom and rotate are 2D versions of the same matrices (3x3 with a `w`).
- CSS and SVG `transform` properties.
- Augmented reality and robotics: placing things relative to a camera or a gripper.

A CSS example, not run here:

```css
.card { transform: translate(40px, 0) rotate(15deg); }
```

CSS applies the functions right to left in the same sense as the matrix product: the element is rotated in its own coordinates, then moved.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Homogeneous coordinates](https://en.wikipedia.org/wiki/Homogeneous_coordinates): translation and projection as matrices
- [Normal (geometry)](https://en.wikipedia.org/wiki/Normal_(geometry)): the inverse transpose rule
- [Quaternions and spatial rotation](https://en.wikipedia.org/wiki/Quaternions_and_spatial_rotation): interpolation and gimbal lock
- [Gimbal lock](https://en.wikipedia.org/wiki/Gimbal_lock): loss of a degree of freedom
- [glDepthRange](https://docs.gl/gl4/glDepthRange): OpenGL's -1 to 1 depth range
- [Vulkan Guide: depth](https://docs.vulkan.org/guide/latest/depth.html): Vulkan's 0 to 1 depth range
- [Vulkan Tutorial: uniform buffers](https://docs.vulkan.org/tutorial/latest/05_Uniform_buffers/00_Descriptor_set_layout_and_buffer.html): the flipped y axis compared with OpenGL
- [Depth Precision Visualized](https://developer.nvidia.com/content/depth-precision-visualized): Direct3D's depth range, precision and reversed z
- [MDN: CSS transform](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transform): order of CSS transform functions
- [Dolly zoom](https://en.wikipedia.org/wiki/Dolly_zoom): the dolly zoom effect

Back to the [part overview](../README.md).
