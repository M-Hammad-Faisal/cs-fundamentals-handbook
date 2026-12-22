# Ray Tracing: Intersections, Shadows And Reflections

**Prerequisites:** [Part 15 overview](../README.md), [recursion](../../03-algorithms/recursion-backtracking/README.md) (helpful), [colour and lighting](../shading-and-colour/01-colour-and-lighting.md) (helpful; the little needed is repeated here). **You will learn:** how to intersect a ray with a sphere, a plane and a triangle, and how to build a small renderer with shadows and recursive reflections.

## 1. In plain words

A camera collects light that arrives at its lens. Ray tracing runs that backwards: for each pixel, shoot a **ray** from the eye through the pixel into the scene, find the first thing it hits, and work out what colour that point is.

Analogy: looking through a fly screen and, for each little square, pointing a long straight stick through it until it touches something.

## 2. Rays and vectors

A ray is a start point `o` and a direction `d`. Its points are `o + t * d` for `t >= 0`. With `d` of length 1, `t` is the distance travelled.

```python
import math

def add(a, b): return (a[0] + b[0], a[1] + b[1], a[2] + b[2])
def sub(a, b): return (a[0] - b[0], a[1] - b[1], a[2] - b[2])
def mul(a, s): return (a[0] * s, a[1] * s, a[2] * s)
def dot(a, b): return a[0] * b[0] + a[1] * b[1] + a[2] * b[2]
def cross(a, b):
    return (a[1] * b[2] - a[2] * b[1], a[2] * b[0] - a[0] * b[2], a[0] * b[1] - a[1] * b[0])
def normalise(a): return mul(a, 1 / math.sqrt(dot(a, a)))
def show(v): return tuple(round(c, 3) + 0.0 for c in v)

def point_at(o, d, t): return add(o, mul(d, t))

print(point_at((0, 0, 0), (0, 0, -1), 4))
# (0, 0, -4)
```

## 3. Ray and sphere

A point is on a sphere when its distance from the centre `c` equals the radius `r`: `dot(p - c, p - c) = r*r`. Substitute `p = o + t*d`, with `oc = o - c`, and a quadratic in `t` appears:

`t*t + 2*t*dot(oc, d) + dot(oc, oc) - r*r = 0` (when `d` has length 1)

With `b = dot(oc, d)` and `c = dot(oc, oc) - r*r`, the roots are `-b ± sqrt(b*b - c)`. The value under the root, the **discriminant**, tells the story: negative means a miss, zero a graze, positive two crossings.

```python
EPS = 1e-6

def hit_sphere(o, d, centre, radius):
    oc = sub(o, centre)
    b = dot(oc, d)
    c = dot(oc, oc) - radius * radius
    disc = b * b - c
    if disc < 0:
        return None
    root = math.sqrt(disc)
    for t in (-b - root, -b + root):
        if t > EPS:
            return t
    return None

o, d = (0, 0, 0), (0, 0, -1)
print(hit_sphere(o, d, (0, 0, -5), 1))
# 4.0
print(hit_sphere(o, d, (0, 1, -5), 1))
# 5.0
print(hit_sphere(o, d, (0, 2, -5), 1))
# None
print(hit_sphere((0, 0, -5), d, (0, 0, -5), 1))
# 1.0
print(hit_sphere(o, d, (0, 0, 5), 1))
# None
```

In order: a hit on the front, a graze, a miss, a ray starting inside (the far wall is hit) and a sphere behind the eye.

## 4. Ray and plane

A plane is a point `q` on it and its normal `n`. Points satisfy `dot(p - q, n) = 0`, so `t = dot(q - o, n) / dot(d, n)`. If `dot(d, n)` is zero the ray runs parallel.

```python
def hit_plane(o, d, q, n):
    denom = dot(d, n)
    if abs(denom) < EPS:
        return None
    t = dot(sub(q, o), n) / denom
    return t if t > EPS else None

floor_q, up = (0, -1, 0), (0, 1, 0)
print(hit_plane((0, 0, 0), normalise((0, -1, -1)), floor_q, up))
# 1.4142135623730951
print(hit_plane((0, 0, 0), (0, 0, -1), floor_q, up))
# None
```

The first answer is the square root of 2.

## 5. Ray and triangle

Meshes are triangles. The **Möller-Trumbore** method solves for `t` and two barycentric coordinates `u`, `v` at once. A point is inside the triangle when `u >= 0`, `v >= 0` and `u + v <= 1`.

```python
def hit_triangle(o, d, v0, v1, v2):
    e1, e2 = sub(v1, v0), sub(v2, v0)
    p = cross(d, e2)
    det = dot(e1, p)
    if abs(det) < EPS:
        return None                      # parallel to the triangle
    s = sub(o, v0)
    u = dot(s, p) / det
    if u < 0 or u > 1:
        return None
    q = cross(s, e1)
    v = dot(d, q) / det
    if v < 0 or u + v > 1:
        return None
    t = dot(e2, q) / det
    return (t, u, v) if t > EPS else None

tri = ((-1, -1, -3), (1, -1, -3), (0, 1, -3))
print(hit_triangle((0, 0, 0), (0, 0, -1), *tri))
# (3.0, 0.25, 0.5)
print(hit_triangle((0, 0, 0), normalise((1, 1, -3)), *tri))
# None
```

The `u` and `v` values are the weights of `v1` and `v2`, ready for interpolating normals or texture coordinates.

## 6. A scene and the closest hit

A ray may cross many objects; we want the smallest positive `t`. Each object supplies its hit distance and, for the hit point, its normal.

```python
SPHERES = [  # centre, radius, brightness, mirror fraction
    ((-0.9, 0.0, -4.0), 1.0, 1.0, 0.0),
    ((1.2, -0.4, -3.5), 0.6, 0.3, 0.8),
]
FLOOR = ((0, -1, 0), (0, 1, 0))
LIGHT = normalise((0.6, 1.0, 0.5))       # direction towards a distant light

def closest_hit(o, d):
    best = None
    for centre, radius, bright, mirror in SPHERES:
        t = hit_sphere(o, d, centre, radius)
        if t and (best is None or t < best[0]):
            normal = mul(sub(point_at(o, d, t), centre), 1 / radius)
            best = (t, normal, bright, mirror)
    t = hit_plane(o, d, *FLOOR)
    if t and (best is None or t < best[0]):
        p = point_at(o, d, t)
        tile = 0.6 if (math.floor(p[0]) + math.floor(p[2])) % 2 == 0 else 0.08
        best = (t, FLOOR[1], tile, 0.0)
    return best

hit = closest_hit((0, 0, 0), normalise((-0.9, 0, -4)))
print(round(hit[0], 3), show(hit[1]), hit[2])
# 3.1 (0.22, 0.0, 0.976) 1.0
```

## 7. Shadows

From the hit point, send a second **shadow ray** towards the light. If anything blocks it, only ambient light reaches the point.

The new ray starts on a surface, and rounding can place the start a hair **below** it, so the ray hits its own surface. The symptom is speckled **shadow acne**. The fix is to nudge the start along the normal by a small amount.

```python
NUDGE = 1e-4

def in_shadow(p, normal):
    start = add(p, mul(normal, NUDGE))
    return closest_hit(start, LIGHT) is not None

print(in_shadow((-1.8, -1.0, -4.6), up))
# True
print(in_shadow((3.0, -1.0, -3.0), up))
# False
```

The first floor point lies behind the big sphere as seen from the light; the second is in the open. To see rounding at work, count how many points computed "on" a sphere land very slightly inside it:

```python
inside = 0
for k in range(1000):
    direction = normalise((0.6 * k / 1000 - 0.3, 0.1, -1.0))
    t = hit_sphere((0, 0, 0), direction, (0, 0, -3), 1.3)
    p = point_at((0, 0, 0), direction, t)
    offset = sub(p, (0, 0, -3))
    inside += dot(offset, offset) < 1.3 * 1.3
print(inside > 0, inside < 1000)
# True True
```

Some land inside and some do not, purely from floating point rounding.

## 8. Reflections and recursion

A mirror direction is `r = d - 2 * dot(d, n) * n`. To find what a mirror shows, call the same function again with the reflected ray. Recursion needs a **base case**: a maximum depth, otherwise two facing mirrors never finish.

```python
def reflect(d, n):
    return sub(d, mul(n, 2 * dot(d, n)))

def trace(o, d, depth=3):
    hit = closest_hit(o, d)
    if hit is None:
        return 0.0                                   # black sky
    t, normal, bright, mirror = hit
    p = point_at(o, d, t)
    diffuse = 0.0 if in_shadow(p, normal) else max(0.0, dot(normal, LIGHT))
    colour = bright * (0.15 + 0.85 * diffuse)
    if mirror > 0 and depth > 0:
        start = add(p, mul(normal, NUDGE))
        colour = (1 - mirror) * colour + mirror * trace(start, reflect(d, normal), depth - 1)
    return colour

print(show(reflect((1, -1, 0), (0, 1, 0))))
# (1.0, 1.0, 0.0)
```

## 9. Render it

The camera sits at the origin looking down `-z`. Each pixel maps to a point on a window 1 unit in front. Brightness becomes a character after a simple gamma correction.

```python
RAMP = " .:-=+*#%@"

def render(width=64, height=24, depth=3):
    rows = []
    for j in range(height):
        row = ""
        for i in range(width):
            x = (2 * (i + 0.5) / width - 1) * 0.8
            y = (1 - 2 * (j + 0.5) / height) * 0.6
            value = min(1.0, trace((0, 0, 0), normalise((x, y, -1.0)), depth))
            row += RAMP[int(value ** (1 / 2.2) * (len(RAMP) - 1) + 0.5)]
        rows.append(row.rstrip())
    return "\n".join(rows)

print(render())
#
#
#
#
#
#
#
#                  %%%%@@@@@@@
#                ##%%%%%%%@@@@@@
#              **####%%%%%%%%@@@@@
#             ++**######%%%%%%%%%%%
#             =++****#######%%%%%%%         ::::::::
# #-#-#-#-#-#-===++*****###########-#-#-#-.:::::::::::#-#-#-#-#-#-
# --###---###-=====++++************##---#+##.::::::::::---###---##
# ##-----#####-========++++++**+++-----##==-*---*::-***----#####--
# ----#######----===============--#######-**-----***--*-------####
# -----###------...===========-###----.....--*--****---------#####
# ---------------------.....------##----------...-------##########
# ------#############-------------#############-------------######
# ##---------------###############---------------###############--
# ---------------#################-----------------###############
# -------------###################-------------------#############
# ###########---------------------#####################-----------
# #########-----------------------#######################---------
```

The checkerboard floor shrinks into the distance, the spheres cast shadows on it, and the small sphere mirrors its surroundings. How much does recursion matter? Compare one pixel on the mirror sphere at different depths:

```python
ray = normalise((1.2, -0.4, -3.5))
print([round(trace((0, 0, 0), ray, depth), 3) for depth in (0, 1, 2, 3)])
# [0.122, 0.024, 0.024, 0.024]
```

Depth 0 ignores the mirror; this ray's reflection escapes or lands on a matte surface quickly, so further depth changes nothing.

## 10. What changes in real systems

Real renderers use meshes with millions of triangles and an acceleration structure (see the [next lesson](02-bvh-and-path-tracing.md)), several samples per pixel for smooth edges, refraction for glass, and GPU or CPU vector hardware. Many games mix methods: rasterisation for most of the picture and rays for selected effects. In a compute shader the per-pixel loop becomes one thread per pixel (illustrative, not run here):

```c
void trace_pixel(int x, int y) {
    Ray ray = camera_ray(x, y);
    Colour c = trace(ray, MAX_DEPTH);
    framebuffer[y * width + x] = c;
}
```

## 11. Common mistakes

- Taking the first object found instead of the **closest**.
- Accepting negative `t`, which draws things behind the camera.
- Forgetting the nudge on shadow and reflected rays.
- Using an unnormalised direction with formulas that assume length 1.
- Leaving out the recursion limit.
- Letting objects beyond a point light cast shadows: check that the blocker's `t` is less than the distance to the light.

## 12. Two real-world examples (illustrative)

**Example 1: An architect's still image.** A studio renders a room for a client. Accurate shadows and reflections matter more than speed, so each picture may take a long time with many samples.

**Example 2: Mouse picking in a 3D editor.** When a user clicks, the program casts one ray through the clicked pixel and selects the object with the smallest `t`. No image is rendered; only the intersection code is reused.

## 13. Practice

1. Where does the ray from `(0,0,0)` towards `(0,0,-1)` first hit a sphere of radius 2 centred at `(0,0,-10)`?
2. Why are there up to two sphere roots, and which do we want?
3. Intersect a ray from `(0,5,0)` pointing straight down with the floor plane `y = -1`.
4. Write `in_shadow_point(p, normal, light_pos)` for a point light so that only blockers between the point and the light count.
5. A triangle test returns `u = 0.7`, `v = 0.6`. Hit or miss?
6. Reflect `(0.6, -0.8, 0)` about the normal `(0, 1, 0)`.

<details>
<summary>Solutions</summary>

1. `t = 8`.
   ```python
   print(hit_sphere((0, 0, 0), (0, 0, -1), (0, 0, -10), 2))
   # 8.0
   ```
2. A line enters and leaves the ball. We want the smallest positive root.
3. The distance is 6.
   ```python
   print(hit_plane((0, 5, 0), (0, -1, 0), floor_q, up))
   # 6.0
   ```
4. Compare the blocker distance with the light distance.
   ```python
   def in_shadow_point(p, normal, light_pos):
       start = add(p, mul(normal, NUDGE))
       to_light = sub(light_pos, start)
       distance = math.sqrt(dot(to_light, to_light))
       hit = closest_hit(start, mul(to_light, 1 / distance))
       return hit is not None and hit[0] < distance

   print(in_shadow_point((3, -1, -3), up, (3, 4, -3)))
   # False
   ```
5. Miss, because `u + v = 1.3` is greater than 1.
6. `(0.6, 0.8, 0)`.
   ```python
   print(show(reflect((0.6, -0.8, 0), (0, 1, 0))))
   # (0.6, 0.8, 0.0)
   ```

</details>

## 14. Check yourself

1. What is a ray, as a formula?
2. What does a negative discriminant mean?
3. When does a ray miss a plane entirely?
4. What makes a point inside a triangle in barycentric terms?
5. How is a shadow decided?
6. What causes shadow acne?
7. Why must recursion be limited?
8. Why trace from the eye rather than from the lights?

<details>
<summary>Answers</summary>

1. `o + t * d` with `t >= 0`.
2. No real intersection.
3. When it is parallel (and not in the plane), or the plane is behind it.
4. `u >= 0`, `v >= 0`, `u + v <= 1`.
5. A ray towards the light hits something first.
6. Rounding places the new ray's start below the surface, so it hits itself.
7. Mirrors can bounce between each other without end.
8. Most light from a lamp never reaches the camera; tracing from the eye spends work only on what is visible.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
