# Ray Tracing: Exercises

These problems go with the [Ray Tracing lesson](README.md). Try each one before opening its solution.

## Problems

### Ray Tracing

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

# (0, 0, -4)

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
# 4.0
# 5.0
# None
# 1.0
# None

def hit_plane(o, d, q, n):
    denom = dot(d, n)
    if abs(denom) < EPS:
        return None
    t = dot(sub(q, o), n) / denom
    return t if t > EPS else None

floor_q, up = (0, -1, 0), (0, 1, 0)
# 1.4142135623730951
# None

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
# (3.0, 0.25, 0.5)
# None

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
# 3.1 (0.22, 0.0, 0.976) 1.0

NUDGE = 1e-4

def in_shadow(p, normal):
    start = add(p, mul(normal, NUDGE))
    return closest_hit(start, LIGHT) is not None

# True
# False

inside = 0
for k in range(1000):
    direction = normalise((0.6 * k / 1000 - 0.3, 0.1, -1.0))
    t = hit_sphere((0, 0, 0), direction, (0, 0, -3), 1.3)
    p = point_at((0, 0, 0), direction, t)
    offset = sub(p, (0, 0, -3))
    inside += dot(offset, offset) < 1.3 * 1.3
# True True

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

# (1.0, 1.0, 0.0)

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

ray = normalise((1.2, -0.4, -3.5))
# [0.122, 0.024, 0.024, 0.024]
```

</details>

1. Where does the ray from `(0,0,0)` towards `(0,0,-1)` first hit a sphere of radius 2 centred at `(0,0,-10)`?
2. Why are there up to two sphere roots, and which do we want?
3. Intersect a ray from `(0,5,0)` pointing straight down with the floor plane `y = -1`.
4. Write `in_shadow_point(p, normal, light_pos)` for a point light so that only blockers between the point and the light count.
5. A triangle test returns `u = 0.7`, `v = 0.6`. Hit or miss?
6. Reflect `(0.6, -0.8, 0)` about the normal `(0, 1, 0)`.

<details>
<summary>Solutions</summary>

1. `t = 8`.
   ```python no-run
   print(hit_sphere((0, 0, 0), (0, 0, -1), (0, 0, -10), 2))
   # 8.0
   ```
2. A line enters and leaves the ball. We want the smallest positive root.
3. The distance is 6.
   ```python no-run
   print(hit_plane((0, 5, 0), (0, -1, 0), floor_q, up))
   # 6.0
   ```
4. Compare the blocker distance with the light distance.
   ```python no-run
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
   ```python no-run
   print(show(reflect((0.6, -0.8, 0), (0, 1, 0))))
   # (0.6, 0.8, 0.0)
   ```

</details>

### Bounding Volume Hierarchies And Path Tracing

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math
import random

def hit_box(o, d, lo, hi, t_max=math.inf):
    t_near, t_far = 0.0, t_max
    for axis in range(3):
        if d[axis] == 0:
            if not lo[axis] <= o[axis] <= hi[axis]:
                return False
            continue
        t0 = (lo[axis] - o[axis]) / d[axis]
        t1 = (hi[axis] - o[axis]) / d[axis]
        t_near = max(t_near, min(t0, t1))
        t_far = min(t_far, max(t0, t1))
        if t_near > t_far:
            return False
    return True

lo, hi = (-1, -1, -6), (1, 1, -4)
# True
# False
# False

def bounds(spheres):
    lo = tuple(min(c[a] - r for c, r in spheres) for a in range(3))
    hi = tuple(max(c[a] + r for c, r in spheres) for a in range(3))
    return lo, hi

def build(spheres, leaf_size=2):
    lo, hi = bounds(spheres)
    if len(spheres) <= leaf_size:
        return (lo, hi, spheres, None, None)
    def spread(a):
        values = [c[a] for c, r in spheres]
        return max(values) - min(values)
    axis = max(range(3), key=spread)
    ordered = sorted(spheres, key=lambda s: s[0][axis])
    mid = len(ordered) // 2
    return (lo, hi, None, build(ordered[:mid], leaf_size), build(ordered[mid:], leaf_size))

rng = random.Random(7)
scene = [((rng.uniform(-10, 10), rng.uniform(-10, 10), rng.uniform(-30, -10)), 0.5)
         for _ in range(256)]

def depth_of(node):
    return 1 if node[2] is not None else 1 + max(depth_of(node[3]), depth_of(node[4]))

tree = build(scene)
# 256 8

def hit_sphere(o, d, centre, radius):
    oc = (o[0] - centre[0], o[1] - centre[1], o[2] - centre[2])
    b = sum(x * y for x, y in zip(oc, d))
    disc = b * b - (sum(x * x for x in oc) - radius * radius)
    if disc < 0:
        return None
    root = math.sqrt(disc)
    for t in (-b - root, -b + root):
        if t > 1e-6:
            return t
    return None

def brute(o, d, spheres, count):
    best = math.inf
    for centre, radius in spheres:
        count["sphere"] += 1
        t = hit_sphere(o, d, centre, radius)
        if t is not None:
            best = min(best, t)
    return best

def traverse(node, o, d, count, best=math.inf):
    lo, hi, leaf, left, right = node
    count["box"] += 1
    if not hit_box(o, d, lo, hi, best):
        return best
    if leaf is not None:
        return min(best, brute(o, d, leaf, count))
    best = traverse(left, o, d, count, best)
    return traverse(right, o, d, count, best)

def unit(v):
    length = math.sqrt(sum(x * x for x in v))
    return tuple(x / length for x in v)

rays = [unit((rng.uniform(-0.5, 0.5), rng.uniform(-0.5, 0.5), -1)) for _ in range(200)]
slow, fast = {"sphere": 0}, {"sphere": 0, "box": 0}
same = all(brute((0, 0, 0), d, scene, slow) == traverse(tree, (0, 0, 0), d, fast) for d in rays)
# True
# 256 4 31

for n in (64, 256, 1024):
    r = random.Random(7)
    s = [((r.uniform(-10, 10), r.uniform(-10, 10), r.uniform(-30, -10)), 0.5) for _ in range(n)]
    t = build(s)
    count = {"sphere": 0, "box": 0}
    for d in rays:
        traverse(t, (0, 0, 0), d, count)
    print(n, (count["sphere"] + count["box"]) // len(rays))
# 64 19
# 256 36
# 1024 78

def random_on_sphere(rng):
    z = rng.uniform(-1, 1)
    phi = rng.uniform(0, 2 * math.pi)
    r = math.sqrt(1 - z * z)
    return (r * math.cos(phi), r * math.sin(phi), z)

def estimate(n, seed):
    r = random.Random(seed)
    return sum(abs(random_on_sphere(r)[2]) for _ in range(n)) / n

for n in (10, 100, 1000, 100000):
    print(n, round(estimate(n, 1), 3))
# 10 0.503
# 100 0.513
# 1000 0.511
# 100000 0.5
# True False

def rms_error(n, trials=200):
    return math.sqrt(sum((estimate(n, seed) - 0.5) ** 2 for seed in range(trials)) / trials)

for n in (16, 64, 256):
    print(n, round(rms_error(n), 4))
# 16 0.0758
# 64 0.0371
# 256 0.0178

WORLD = [  # centre, radius, albedo
    ((0.0, 0.0, -3.0), 1.0, 0.25),
    ((0.0, -101.0, -3.0), 100.0, 0.8),
]

def nearest(o, d):
    best, found = math.inf, None
    for centre, radius, albedo in WORLD:
        t = hit_sphere(o, d, centre, radius)
        if t is not None and t < best:
            best, found = t, (centre, radius, albedo)
    return best, found

def radiance(o, d, rng, depth=4):
    t, obj = nearest(o, d)
    if obj is None:
        return 0.05 + 0.95 * max(0.0, d[1]) ** 0.5        # sky
    if depth == 0:
        return 0.0
    centre, radius, albedo = obj
    p = tuple(o[k] + t * d[k] for k in range(3))
    n = tuple((p[k] - centre[k]) / radius for k in range(3))
    start = tuple(p[k] + 1e-4 * n[k] for k in range(3))
    s = random_on_sphere(rng)
    bounce = unit(tuple(n[k] + s[k] for k in range(3)))
    return albedo * radiance(start, bounce, rng, depth - 1)

def render(samples, seed=3, width=48, height=18):
    r = random.Random(seed)
    image = []
    for j in range(height):
        row = []
        for i in range(width):
            total = 0.0
            for _ in range(samples):
                x = (2 * (i + r.random()) / width - 1) * 0.8
                y = (1 - 2 * (j + r.random()) / height) * 0.6
                total += radiance((0, 0, 0), unit((x, y, -1.0)), r)
            row.append(total / samples)
        image.append(row)
    return image

def ascii_art(image):
    ramp = " .:-=+*#%@"
    return "\n".join("".join(ramp[int(min(1.0, v) ** (1 / 2.2) * 9 + 0.5)] for v in row)
                     for row in image)

noisy, clean = render(1), render(64)
# ##%#%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%##%%%%##
# ########%##%#%#%#%%%%%%%%%%%%%%%%%%#%###########
# ################################################
# ################################################
# ##################+=+==--++-####################
# ******#****##**#===+-=.-=+-=-==#####*#*#**#*****
# ***************==-++====+===.=====**************
# +++++++**++*+*+-+.=+-+.====-=-=-==*++*+*++++**++
# -++-++==+-+++--=-=+=-====+-..=:=.:.=+==-+==+=+=+
# ::::::::::::::=-=-========---===:==:::::::::::::
# ::::::::::::::==-=.== -==:-.=-===.::::::::::::::
# %#%%%%#%###%%%%===+=:-+.--===.==-:%#%#*%%:%%=%%%
# %+#%#%*#%%%*.%*-%-====-.= ======%#=#=#%%%###%*%#
# %%#%+=%%=##=%%-#--:  =:==-- =*-=#=.%*=#%#%%*%%%%
# *##-%#-%%%===%# *    -   =:.=# =%  ==%#*%%#%%%+%
# %#*##%%#%=#%#%=#-%%%-## #*= ==-##=#%%%##%*%%%%*%
# -%*%%%%%%=#==#.#%#%##=%=%%%%#*-#%-*%%%%#%#*-%%#%
# %%#%:%%=%%%%%##+ %#=#-#%##+%*=%#%*:%%#%%-*#%%#%*
# ####%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%####
# ##############%%%%%%%%%%%%%%%%%%%%##############
# ################################################
# ################################################
# #################*++========+**#################
# *************##*+==============+*###************
# ***************==================***************
# ++++++++++++++====================++++++++++++++
# ======+=============================+===========
# :::::::::::::-=========-==========-:::::::::::::
# :::::::::--========================---:-::::::::
# *#*###########*-========-=-======############***
# ###############*=--=--=-=-----=+################
# ##############***+==---------=+**#**############
# ###########**#***+===----====+++****############
# ############*******+++++++++*+******##*#########
# ##########**###*******#*******#***##############
# ######################*##*#*####################

def noise(image, reference):
    errors = [(a - b) ** 2 for ra, rb in zip(image, reference) for a, b in zip(ra, rb)]
    return math.sqrt(sum(errors) / len(errors))

reference = render(256, seed=99)
for samples in (1, 4, 16):
    print(samples, round(noise(render(samples), reference), 3))
# 1 0.144
# 4 0.07
# 16 0.036
```

</details>

1. A box spans `(0,0,0)` to `(1,1,1)`. Does the ray from `(-1,0.5,0.5)` along `+x` hit it?
2. Why can a ray that hits a parent box miss both children?
3. Change `build` to use `leaf_size=8` and compare tests per ray.
4. How many samples are needed to reduce noise to a quarter?
5. What does `radiance` return for a ray pointing straight up from above the scene?
6. Why is a seeded generator passed as an argument instead of calling `random.random()`?

<details>
<summary>Solutions</summary>

1. Yes.
   ```python no-run
   print(hit_box((-1, 0.5, 0.5), (1, 0, 0), (0, 0, 0), (1, 1, 1)))
   # True
   ```
2. The parent box contains empty space between the children.
3. Fewer box tests, more sphere tests.
   ```python no-run
   for leaf_size in (2, 8):
       count = {"sphere": 0, "box": 0}
       t = build(scene, leaf_size)
       for d in rays:
           traverse(t, (0, 0, 0), d, count)
       print(leaf_size, count["box"] // len(rays), count["sphere"] // len(rays))
   # 2 31 4
   # 8 18 27
   ```
4. About 16 times as many.
5. The sky straight up, `0.05 + 0.95 = 1.0`.
   ```python no-run
   print(radiance((0, 5, -3), (0, 1, 0), random.Random(0)))
   # 1.0
   ```
6. So the caller controls the sequence and results are repeatable and independent of other code that uses the global generator.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Ray Tracing](01-intersections-shadows-and-reflections.md) · [Bounding Volume Hierarchies And Path Tracing](02-bvh-and-path-tracing.md)
