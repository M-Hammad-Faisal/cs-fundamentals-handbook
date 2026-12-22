# Motion, Collisions And Entities

**Prerequisites:** [the game loop and time](01-the-loop-and-time.md), [linear algebra](../../00-foundations/math-for-cs/linear-algebra.md), [calculus and gradients](../../00-foundations/math-for-cs/calculus-and-gradients.md) (helpful). **You will learn:** three ways to integrate motion and how their errors differ, how to detect and resolve collisions, why fast objects tunnel through walls, how a grid avoids testing every pair, and the entity component idea.

## 1. In plain words

The update step answers two questions: **where is everything now?** (integration) and **is anything touching?** (collision detection). Integration is like driving by looking only at the speedometer: you assume the speed holds for a short while, move, then look again. Short looks give a good route; long looks miss the bends.

## 2. Three integrators

Position `x`, velocity `v`, acceleration `a`, step `dt`.

| Method | Update rule | Notes |
|--------|-------------|-------|
| Explicit Euler | `x += v*dt`, then `v += a*dt` (using old values) | simplest; a spring gains energy |
| Semi-implicit (symplectic) Euler | `v += a*dt`, then `x += v*dt` | same cost; stays bounded on springs if `dt` is small enough |
| Velocity Verlet | `x += v*dt + a*dt*dt/2`, then `v += (a + a_new)*dt/2` | more accurate; exact for constant acceleration |

```python
def explicit_euler(x, v, acc, dt):
    return x + v * dt, v + acc(x) * dt

def semi_implicit(x, v, acc, dt):
    v = v + acc(x) * dt
    return x + v * dt, v

def verlet(x, v, acc, dt):
    a = acc(x)
    x = x + v * dt + 0.5 * a * dt * dt
    return x, v + 0.5 * (a + acc(x)) * dt

METHODS = (("explicit", explicit_euler), ("semi-implicit", semi_implicit), ("verlet", verlet))

def run(method, x, v, acc, dt, steps):
    for _ in range(steps):
        x, v = method(x, v, acc, dt)
    return x, v
```

### Falling: compare with the exact answer

A ball starts at height 100 m at rest. After 2 s with gravity -10, the exact height is `100 - 0.5*10*4 = 80`.

```python
gravity = lambda x: -10.0
for name, method in METHODS:
    print(f"{name:13} {run(method, 100.0, 0.0, gravity, 0.1, 20)[0]:.3f}")
# explicit      81.000
# semi-implicit 79.000
# verlet        80.000
```

Explicit Euler is one step behind and ends too high; semi-implicit is one step ahead and ends too low; Verlet is exact here.

### A spring: watch the energy

A spring pulls back with `a = -x`. Energy `(v*v + x*x) / 2` should stay 0.5 for ever.

```python
spring = lambda x: -x
for name, method in METHODS:
    x, v = run(method, 1.0, 0.0, spring, 0.1, 1000)
    print(f"{name:13} energy = {(v * v + x * x) / 2:.3f}")
# explicit      energy = 10479.578
# semi-implicit energy = 0.521
# verlet        energy = 0.500
```

Explicit Euler has multiplied the energy by thousands: the spring explodes. The other two keep it close to 0.5. Too big a step breaks even them:

```python
for dt in (0.5, 1.9, 2.1):
    x, v = run(semi_implicit, 1.0, 0.0, spring, dt, 100)
    print(f"dt={dt}: |x| < 10 is {abs(x) < 10}")
# dt=0.5: |x| < 10 is True
# dt=1.9: |x| < 10 is True
# dt=2.1: |x| < 10 is False
```

Stiff springs and small masses force small steps. That is one more reason to fix `dt`: a value that is stable in testing stays stable for players.

## 3. Detecting a collision

Cheap shapes stand in for detailed art.

- **Circle against circle:** they overlap if the distance between centres is less than the sum of radii. Compare squares to skip the square root.
- **AABB** (axis-aligned bounding box, a rectangle that does not rotate): two boxes overlap if they overlap on **both** axes.

```python
def circles_hit(a, b):                       # (x, y, radius)
    dx, dy, r = b[0] - a[0], b[1] - a[1], a[2] + b[2]
    return dx * dx + dy * dy < r * r

def boxes_hit(a, b):                         # (left, top, right, bottom)
    return a[0] < b[2] and b[0] < a[2] and a[1] < b[3] and b[1] < a[3]

print(circles_hit((0, 0, 1), (1.5, 0, 1)), circles_hit((0, 0, 1), (2, 0, 1)))  # True False
print(boxes_hit((0, 0, 4, 4), (3, 3, 6, 6)), boxes_hit((0, 0, 4, 4), (4, 0, 8, 4)))  # True False
```

With `<`, shapes that only touch do not count. Choose a rule and use it everywhere.

## 4. Responding to a collision

Detection says "yes"; the response must (a) push the objects apart and (b) change velocities. For two circles, work along the **normal**, the unit vector from one centre to the other.

```python
def resolve(a, b, restitution=1.0):
    """a, b are dicts with x, y, vx, vy, r, m. Returns True if they collided."""
    dx, dy = b["x"] - a["x"], b["y"] - a["y"]
    dist = (dx * dx + dy * dy) ** 0.5
    overlap = a["r"] + b["r"] - dist
    if overlap <= 0 or dist == 0:
        return False
    nx, ny = dx / dist, dy / dist
    ia, ib = 1 / a["m"], 1 / b["m"]
    for body, sign, inv in ((a, -1, ia), (b, 1, ib)):      # separate, lighter moves more
        body["x"] += sign * nx * overlap * inv / (ia + ib)
        body["y"] += sign * ny * overlap * inv / (ia + ib)
    closing = (b["vx"] - a["vx"]) * nx + (b["vy"] - a["vy"]) * ny
    if closing < 0:                                        # only if approaching
        j = -(1 + restitution) * closing / (ia + ib)       # impulse size
        a["vx"] -= j * nx * ia; a["vy"] -= j * ny * ia
        b["vx"] += j * nx * ib; b["vy"] += j * ny * ib
    return True

def ball(x, vx, m=1.0):
    return {"x": x, "y": 0.0, "vx": vx, "vy": 0.0, "r": 1.0, "m": m}

a, b = ball(0.0, 3.0), ball(1.8, 0.0)
resolve(a, b)
print(round(a["x"], 2), round(b["x"], 2), a["vx"], b["vx"])  # -0.1 1.9 0.0 3.0

a, b = ball(0.0, 3.0), ball(1.8, 0.0, m=3.0)
resolve(a, b)
momentum = a["m"] * a["vx"] + b["m"] * b["vx"]
print(a["vx"], b["vx"], momentum)  # -1.5 1.5 3.0
```

Equal masses swap velocities in a head-on elastic hit. In the second case the light ball bounces back, and total momentum stays 3.0. **Restitution** is bounciness: 1 is perfectly elastic, 0 means they do not separate.

## 5. Tunnelling

Collision tests only look at positions after each step. A fast object can be before a thin wall in one step and past it in the next.

```python
def naive_hit(x, speed, dt, wall=(10.0, 10.5), steps=10):
    for _ in range(steps):
        x += speed * dt
        if wall[0] <= x <= wall[1]:
            return True
    return False

def swept_hit(x, speed, dt, wall=(10.0, 10.5), steps=10):
    for _ in range(steps):
        new_x = x + speed * dt
        if min(x, new_x) <= wall[1] and max(x, new_x) >= wall[0]:
            return True            # the path between the two positions crosses the wall
        x = new_x
    return False

for speed in (13.0, 70.0):
    print(speed, naive_hit(0.0, speed, 0.1), swept_hit(0.0, speed, 0.1))
# 13.0 True True
# 70.0 False True
```

At speed 70 each step covers 7 units, more than the wall is thick. Fixes: **swept tests** (test the whole path), smaller sub-steps for fast objects, thicker walls, or a speed limit.

## 6. Broad phase: do not test everything against everything

`n` objects have `n(n-1)/2` pairs: 1,000 objects give 499,500. A **broad phase** cheaply picks likely pairs, then a **narrow phase** tests them exactly. A uniform grid is the simplest broad phase: put each object in a cell and compare only neighbours.

```python
import random

def brute(points, r):
    hits, tests = [], 0
    for i in range(len(points)):
        for j in range(i + 1, len(points)):
            tests += 1
            if circles_hit((*points[i], r), (*points[j], r)):
                hits.append((i, j))
    return hits, tests

def gridded(points, r):
    cell, grid, hits, tests = 2 * r, {}, [], 0      # cell side = one diameter
    for i, (x, y) in enumerate(points):
        cx, cy = int(x // cell), int(y // cell)
        for gx in (cx - 1, cx, cx + 1):
            for gy in (cy - 1, cy, cy + 1):
                for j in grid.get((gx, gy), []):
                    tests += 1
                    if circles_hit((*points[j], r), (x, y, r)):
                        hits.append((j, i))
        grid.setdefault((cx, cy), []).append(i)
    return sorted(hits), tests

rng = random.Random(4)
pts = [(rng.uniform(0, 200), rng.uniform(0, 200)) for _ in range(500)]
h1, t1 = brute(pts, 2.0)
h2, t2 = gridded(pts, 2.0)
print(h1 == h2, len(h1), t1, t2)  # True 159 124750 463
```

Same answers with a small fraction of the tests. The grid works badly when object sizes differ greatly or everything crowds into one cell; trees (quadtree, bounding volume hierarchy) and sort-and-sweep handle those cases. The grid is a [hash table](../../02-data-structures/hash-tables/README.md) keyed by cell.

## 7. Entities and components

A first design is a class tree: `Enemy`, `FlyingEnemy`, `FlyingShootingEnemy`... and it soon tangles. The **entity component** idea uses composition:

- an **entity** is just an id;
- a **component** is plain data (position, velocity, health);
- a **system** is a function that processes every entity having the components it needs.

The full pattern is usually called ECS (entity component system).

```python
world = {"pos": {}, "vel": {}, "gravity": set(), "glyph": {}}

def spawn(eid, pos, glyph, vel=None, gravity=False):
    world["pos"][eid] = list(pos)
    world["glyph"][eid] = glyph
    if vel:
        world["vel"][eid] = list(vel)
    if gravity:
        world["gravity"].add(eid)

def gravity_system(dt):
    for eid in sorted(world["gravity"]):
        world["vel"][eid][1] += 8.0 * dt            # y grows downwards on a screen

def movement_system(dt, width=12, height=6):
    for eid, v in world["vel"].items():
        p = world["pos"][eid]
        for axis, limit in ((0, width - 1), (1, height - 1)):
            p[axis] += v[axis] * dt
            if not 0 <= p[axis] <= limit:           # bounce off the edge
                p[axis] = min(max(p[axis], 0), limit)
                v[axis] = -v[axis]

def render_system(width=12, height=6):
    screen = [["."] * width for _ in range(height)]
    for eid, (x, y) in world["pos"].items():
        screen[round(y)][round(x)] = world["glyph"][eid]
    return "\n".join("".join(row) for row in screen)

spawn(1, (0, 0), "o", vel=(4, 0), gravity=True)      # a ball
spawn(2, (11, 5), "#")                               # a rock: no velocity, never moves
spawn(3, (2, 3), ">", vel=(3, 0))                    # a drifting ship

trail = [["."] * 12 for _ in range(6)]
for tick in range(16):
    gravity_system(0.125)
    movement_system(0.125)
    x, y = world["pos"][1]
    trail[round(y)][round(x)] = "o"
print(render_system())
# ............
# ........o...
# ............
# ........>...
# ............
# ...........#
print("path of the ball:")
# path of the ball:
print("\n".join("".join(row) for row in trail))
# oo..........
# ..o....oo...
# ..o...o.....
# ...o..o.....
# ....oo......
# ....o.......
```

Adding a floating, falling rock is one line that gives it two components; no new class. Many entity component systems store components of one kind together in arrays so that a system reads memory in order, which is friendly to the CPU cache. The dictionaries here show the idea, not that performance.

## 8. What changes in real systems

- Rotating shapes need more than AABBs: the separating axis theorem and other algorithms handle convex polygons.
- Stacks of boxes need the solver to iterate several times per step, or they jitter and sink.
- Physics libraries add friction, joints, sleeping of still objects and continuous collision detection. Use one before writing your own.
- Very large worlds lose floating-point precision far from the origin; games may move the origin with the player.

## 9. Common mistakes

- Using explicit Euler for springs and then blaming the constants.
- Changing velocity without separating the shapes, so they stick and buzz.
- Applying an impulse to objects already moving apart.
- Forgetting tunnelling for bullets.
- Comparing a distance with a squared radius (or the reverse).
- Updating objects in an unordered collection and expecting replays to match.

## 10. Two real-world examples (illustrative)

### Example 1: A physics puzzle that explodes
A rope is modelled as springs and integrated with explicit Euler. It shakes harder and harder. Switching the two lines to semi-implicit order and using a smaller fixed step keeps it calm.

### Example 2: A crowd in a delivery-robot simulation
Testing every pair of robots becomes the slowest part. A grid with cells the size of a robot's safety distance cuts the tests to nearby pairs.

## 11. Practice

1. One step of semi-implicit Euler from `x = 0, v = 4`, `a = -2`, `dt = 0.5`. What are `x` and `v`?
2. Do circles `(0,0,2)` and `(3,4,3)` overlap under the `<` rule?
3. Two equal balls move towards each other at +2 and -2 and collide elastically. What happens?
4. A bullet moves 40 m/s with `dt = 0.01`. What is the thinnest wall it cannot skip with a point test?
5. How many pairs are there among 200 objects?
6. Add a `health` component and a system that removes entities with health 0.

<details>
<summary>Solutions</summary>

1. `v = 4 - 2*0.5 = 3`, then `x = 0 + 3*0.5 = 1.5`.
2. The distance is 5 and the radii sum to 5, so they only touch: no.
   ```python
   print(circles_hit((0, 0, 2), (3, 4, 3)))  # False
   ```
3. They swap velocities and move apart at -2 and +2.
4. It moves 0.4 m per step, so a wall at least 0.4 m thick.
5. `200 * 199 / 2 = 19900`.
6. One way:

   ```python
   health = {1: 3, 2: 0, 3: 1}

   def death_system():
       for eid in sorted(e for e, hp in health.items() if hp <= 0):
           del health[eid]
           for store in world.values():
               if isinstance(store, set):
                   store.discard(eid)
               else:
                   store.pop(eid, None)

   death_system()
   print(sorted(health), sorted(world["pos"]))  # [1, 3] [1, 3]
   ```

</details>

## 12. Check yourself

1. What is the only difference between explicit and semi-implicit Euler?
2. Why can a spring simulation gain energy?
3. When do two AABBs overlap?
4. What is the collision normal used for?
5. What is tunnelling and one fix?
6. What is the difference between broad phase and narrow phase?
7. What are entities, components and systems?

<details>
<summary>Answers</summary>

1. Semi-implicit updates velocity first and uses the new velocity for position.
2. Explicit Euler overshoots on every step of an oscillation, and the errors add up.
3. When their ranges overlap on both the x and y axes.
4. It is the direction along which to separate the objects and apply the impulse.
5. A fast object passing through a thin one between two steps; use swept tests or sub-steps.
6. The broad phase cheaply picks candidate pairs; the narrow phase tests them exactly.
7. Ids, plain data attached to ids, and functions that process ids having the required data.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
