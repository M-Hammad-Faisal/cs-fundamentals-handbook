# Bounding Volume Hierarchies And Path Tracing

**Prerequisites:** [intersections, shadows and reflections](01-intersections-shadows-and-reflections.md), [trees](../../02-data-structures/trees/README.md) (helpful). **You will learn:** how a tree of boxes avoids testing every object, and how random sampling (path tracing) estimates indirect light, with repeatable seeded randomness.

## 1. In plain words

Testing every ray against every object is like searching for a book by opening every book in a library. A **bounding volume hierarchy** (BVH) is the shelf signs: if a ray misses the box around a whole group, everything inside is skipped.

**Path tracing** asks a different question: how much light reaches a point from all directions? Checking every direction is impossible, so it tries random ones and averages, like estimating the average height in a school by measuring a random sample.

## 2. Ray and box: the slab test

An **axis-aligned bounding box** is given by two corners. Between each pair of parallel faces (a **slab**) the ray is inside for an interval of `t`. The ray hits the box when the three intervals overlap.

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
print(hit_box((0, 0, 0), (0, 0, -1), lo, hi))
# True
print(hit_box((0, 0, 0), (0, 1, 0), lo, hi))
# False
print(hit_box((0, 0, 0), (0, 0, -1), lo, hi, t_max=3))
# False
```

The last call shows a useful trick: once something has been hit at distance 3, any box starting farther away can be skipped.

## 3. Building the tree

Split the objects into two halves along the axis where their centres spread most, box each half, and repeat until a few remain.

```python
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
print(len(scene), depth_of(tree))
# 256 8
```

## 4. Traversal and proof that it is correct

A faster method is only useful if it gives **the same answers**. So we count intersection tests for both and compare results.

```python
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
print(same)
# True
print(slow["sphere"] // len(rays), fast["sphere"] // len(rays), fast["box"] // len(rays))
# 256 4 31
```

Brute force does 256 sphere tests per ray; the tree does a few dozen cheaper tests in total. See how the work grows with scene size:

```python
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
```

The object count grows 16 times, the work per ray by far less. With overlapping or badly split boxes a BVH can still degrade towards testing everything. Production builders often choose splits using the **surface area heuristic**, and visit the nearer child first so that `best` shrinks early.

## 5. From one light to all directions

The renderer in the previous lesson used one light direction plus a constant ambient term. In a real room light also arrives after bouncing off walls. The amount reaching a point is an **integral** over the hemisphere of directions, and **Monte Carlo** estimation approximates an integral by averaging random samples.

A warm-up with a known answer: the average of `cos(angle)` over directions spread uniformly on a hemisphere is exactly 0.5.

```python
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
print(estimate(100, 1) == estimate(100, 1), estimate(100, 1) == estimate(100, 2))
# True False
```

The same seed gives the same numbers, which makes a renderer debuggable. The error typically shrinks like `1 / sqrt(n)`: to halve the noise you need about four times the samples.

```python
def rms_error(n, trials=200):
    return math.sqrt(sum((estimate(n, seed) - 0.5) ** 2 for seed in range(trials)) / trials)

for n in (16, 64, 256):
    print(n, round(rms_error(n), 4))
# 16 0.0758
# 64 0.0371
# 256 0.0178
```

## 6. A tiny path tracer

For a matte surface, pick a random bounce direction weighted towards the normal (**cosine-weighted sampling**: `normalise(normal + random point on the unit sphere)`). With that weighting the estimate for each bounce is simply `albedo * colour_seen_along_the_bounce`. The path ends when it escapes to the glowing sky or reaches the depth limit.

The scene: a ball resting on a huge sphere that acts as the floor. The only light is the sky, much brighter overhead. The ball is dark (reflects 25% of light) and the floor pale (80%).

```python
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
print(ascii_art(noisy))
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
print(ascii_art(clean))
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
```

With one sample the ball is speckled. With 64 the soft shading appears, including the darkening where ball meets floor. Nobody wrote code for that shadow: fewer bounce directions from there can reach the sky.

Sampling a random position inside each pixel also smooths jagged edges (**antialiasing**) for free.

```python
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

## 7. What changes in real systems

| Toy | Real path tracers |
|---|---|
| Spheres | Triangle meshes with a BVH, often traversed by dedicated GPU hardware |
| One matte material | Many materials with probability-weighted bounce directions |
| Sky only | Rays also sampled directly towards lights (**next event estimation**) |
| Fixed depth | **Russian roulette**: end paths at random and re-weight the survivors, which keeps the average correct |
| Raw output | A **denoiser** cleans up a low sample count |

A fixed depth limit throws away some light (a small **bias**); more depth costs more time. Parallel renderers give every pixel or thread its own random stream so results stay reproducible regardless of scheduling.

## 8. Common mistakes

- Sharing one random generator across threads and expecting repeatable images.
- Reusing the same seed for every pixel, which creates visible patterns.
- Judging a path tracer's correctness from one noisy image.
- Building a BVH and never comparing it with brute force.
- Not skipping boxes farther than the current closest hit.
- Forgetting to rebuild or refit the BVH after objects move.

## 9. Two real-world examples (illustrative)

**Example 1: A film frame.** An artist previews a shot with a handful of samples to check composition, then renders the final frame with far more. The preview is noisy but unbiased enough to judge lighting.

**Example 2: A game with many objects.** Line-of-sight checks ("can this guard see the player?") cast rays through a BVH, so only nearby geometry is tested. Moving characters need their boxes updated each frame.

## 10. Practice

1. A box spans `(0,0,0)` to `(1,1,1)`. Does the ray from `(-1,0.5,0.5)` along `+x` hit it?
2. Why can a ray that hits a parent box miss both children?
3. Change `build` to use `leaf_size=8` and compare tests per ray.
4. How many samples are needed to reduce noise to a quarter?
5. What does `radiance` return for a ray pointing straight up from above the scene?
6. Why is a seeded generator passed as an argument instead of calling `random.random()`?

<details>
<summary>Solutions</summary>

1. Yes.
   ```python
   print(hit_box((-1, 0.5, 0.5), (1, 0, 0), (0, 0, 0), (1, 1, 1)))
   # True
   ```
2. The parent box contains empty space between the children.
3. Fewer box tests, more sphere tests.
   ```python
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
   ```python
   print(radiance((0, 5, -3), (0, 1, 0), random.Random(0)))
   # 1.0
   ```
6. So the caller controls the sequence and results are repeatable and independent of other code that uses the global generator.

</details>

## 11. Check yourself

1. What is a BVH?
2. How does the slab test decide a hit?
3. Does a BVH change the picture?
4. What does Monte Carlo estimation do?
5. How does noise fall with sample count?
6. Why use a seed?
7. Where does the soft contact shadow in the path tracer come from?
8. What does next event estimation add?

<details>
<summary>Answers</summary>

1. A tree of boxes, each enclosing the objects below it.
2. The `t` intervals for the three axes must overlap.
3. No, it only skips work that cannot matter.
4. Averages random samples to approximate an integral.
5. Roughly as `1 / sqrt(n)`.
6. Repeatable results for debugging and testing.
7. Bounce rays near the contact point are blocked more often, so less sky light arrives.
8. A direct sample towards a light at each bounce, which reduces noise from small lights.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
