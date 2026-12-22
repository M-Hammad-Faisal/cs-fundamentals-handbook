# Game Loops: Exercises

These problems go with the [Game Loops lesson](README.md). Try each one before opening its solution.

## Problems

### The Game Loop And Time

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python

for fps in (30, 60, 120, 144):
    print(fps, "fps ->", round(1000 / fps, 1), "ms")
# 30 fps -> 33.3 ms
# 60 fps -> 16.7 ms
# 120 fps -> 8.3 ms
# 144 fps -> 6.9 ms

times_ms = [10, 10, 10, 70]

SECOND = 1_000_000

def steady(fps, seconds=1):
    """Frame durations that add up to exactly the requested number of seconds."""
    marks = [i * SECOND // fps for i in range(fps * seconds + 1)]
    return [b - a for a, b in zip(marks, marks[1:])]

def per_frame(frames, step=5):
    x = 0
    for _ in frames:
        x += step          # "5 pixels per frame"
    return x

for fps in (30, 60, 144):
    print(fps, "fps: after one second x =", per_frame(steady(fps)))
# 30 fps: after one second x = 150
# 60 fps: after one second x = 300
# 144 fps: after one second x = 720

def variable_step(frames, speed=300):
    x = 0.0
    for us in frames:
        x += speed * us / SECOND     # pixels per second times seconds
    return x

for fps in (30, 60, 144):
    print(fps, "fps: x =", round(variable_step(steady(fps)), 6))
# 30 fps: x = 300.0
# 60 fps: x = 300.0
# 144 fps: x = 300.0

def jump_height(frames, v0=10.0, gravity=-20.0):
    y, v, top = 0.0, v0, 0.0
    for us in frames:
        dt = us / SECOND
        v += gravity * dt
        y += v * dt
        top = max(top, y)
    return round(top, 3)

for fps in (30, 60, 144):
    print(fps, "fps: jump reaches", jump_height(steady(fps)), "m")
# 30 fps: jump reaches 2.333 m
# 60 fps: jump reaches 2.417 m
# 144 fps: jump reaches 2.465 m

DT = SECOND // 100          # 10 ms: 100 updates per second

def fixed_run(frames, update, state, dt=DT):
    acc, updates = 0, 0
    for us in frames:
        acc += us
        while acc >= dt:
            state = update(state, dt / SECOND)
            acc -= dt
            updates += 1
    return state, updates, acc

def jump_step(state, dt, gravity=-20.0):
    y, v, top = state
    v += gravity * dt
    y += v * dt
    return (y, v, max(top, y))

for fps in (30, 60, 144):
    state, updates, left = fixed_run(steady(fps), jump_step, (0.0, 10.0, 0.0))
    print(fps, "fps:", updates, "updates, jump reaches", round(state[2], 3), "m, left over", left, "us")
# 30 fps: 100 updates, jump reaches 2.45 m, left over 0 us
# 60 fps: 100 updates, jump reaches 2.45 m, left over 0 us
# 144 fps: 100 updates, jump reaches 2.45 m, left over 0 us

def updates_per_frame(frames, dt=DT):
    acc, out = 0, []
    for us in frames:
        acc += us
        n, acc = divmod(acc, dt)
        out.append(n)
    return out

def spiral(update_cost_us, render_cost_us=2_000, frames=12, dt=DT, max_steps=None):
    acc, last, history = 0, dt, []
    dropped = 0
    for _ in range(frames):
        acc += last
        steps = acc // dt
        if max_steps is not None and steps > max_steps:
            dropped += (steps - max_steps) * dt
            acc -= (steps - max_steps) * dt
            steps = max_steps
        acc -= steps * dt
        last = steps * update_cost_us + render_cost_us
        history.append(steps)
    return history, dropped

def positions(frames, speed=100.0, dt=DT, interpolate=False):
    previous = current = 0.0
    acc, drawn = 0, []
    for us in frames:
        acc += us
        while acc >= dt:
            previous, current = current, current + speed * dt / SECOND
            acc -= dt
        alpha = acc / dt
        x = previous + (current - previous) * alpha if interpolate else current
        drawn.append(x)
    return drawn

def moves(xs):
    return [round(b - a, 2) for a, b in zip(xs, xs[1:])]

def replay(frames, presses, dt=DT):
    """presses: set of update numbers on which 'jump' was pressed."""
    acc, tick, x, v = 0, 0, 0.0, 0.0
    for us in frames:
        acc += us
        while acc >= dt:
            if tick in presses:
                v = 5.0
            v = max(v - 20.0 * dt / SECOND, -5.0)
            x = max(x + v * dt / SECOND, 0.0)
            acc -= dt
            tick += 1
    return tick, round(x, 6)
```

</details>

1. What is the frame budget at 90 fps, in milliseconds to one decimal?
2. Four frames take 20, 20, 20 and 60 ms. What is the true average FPS?
3. With `DT = 10 ms` and an empty accumulator, frames of 16 ms, 16 ms and 16 ms arrive. How many updates does each run, and what is left?
4. The accumulator holds 4 ms after updating, `DT` is 10 ms, `previous = 20`, `current = 30`. What is drawn?
5. An update costs 4 ms and `DT` is 10 ms, rendering costs 2 ms. Will the loop keep up? Why?
6. Write `capped(frame_us, dt, max_steps)` that returns the updates to run and the new accumulator, assuming it starts empty.

<details>
<summary>Solutions</summary>

1. `1000 / 90 = 11.1` ms.
2. 4 frames in 120 ms is `33.3` fps.
3. 16 gives 1 update, 6 left. 22 gives 2, 2 left. 18 gives 1, 8 left.
   ```python no-run
   print(updates_per_frame([16_000] * 3))  # [1, 2, 1]
   ```
4. `alpha = 0.4`, so `20 + 10 * 0.4 = 24`.
5. Yes. Simulating 10 ms costs only 4 ms, so the loop gains on real time even after paying for rendering.
6. One way:

   ```python no-run
   def capped(frame_us, dt, max_steps):
       steps, rest = divmod(frame_us, dt)
       return min(steps, max_steps), rest

   print(capped(1_000_000, DT, 5))  # (5, 0)
   ```

</details>

### Motion, Collisions And Entities

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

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

gravity = lambda x: -10.0
for name, method in METHODS:
    print(f"{name:13} {run(method, 100.0, 0.0, gravity, 0.1, 20)[0]:.3f}")
# explicit      81.000
# semi-implicit 79.000
# verlet        80.000

spring = lambda x: -x
for name, method in METHODS:
    x, v = run(method, 1.0, 0.0, spring, 0.1, 1000)
    print(f"{name:13} energy = {(v * v + x * x) / 2:.3f}")
# explicit      energy = 10479.578
# semi-implicit energy = 0.521
# verlet        energy = 0.500

for dt in (0.5, 1.9, 2.1):
    x, v = run(semi_implicit, 1.0, 0.0, spring, dt, 100)
    print(f"dt={dt}: |x| < 10 is {abs(x) < 10}")
# dt=0.5: |x| < 10 is True
# dt=1.9: |x| < 10 is True
# dt=2.1: |x| < 10 is False

def circles_hit(a, b):                       # (x, y, radius)
    dx, dy, r = b[0] - a[0], b[1] - a[1], a[2] + b[2]
    return dx * dx + dy * dy < r * r

def boxes_hit(a, b):                         # (left, top, right, bottom)
    return a[0] < b[2] and b[0] < a[2] and a[1] < b[3] and b[1] < a[3]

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

a, b = ball(0.0, 3.0), ball(1.8, 0.0, m=3.0)
resolve(a, b)
momentum = a["m"] * a["vx"] + b["m"] * b["vx"]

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
# ............
# ........o...
# ............
# ........>...
# ............
# ...........#
# path of the ball:
# oo..........
# ..o....oo...
# ..o...o.....
# ...o..o.....
# ....oo......
# ....o.......
```

</details>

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
   ```python no-run
   print(circles_hit((0, 0, 2), (3, 4, 3)))  # False
   ```
3. They swap velocities and move apart at -2 and +2.
4. It moves 0.4 m per step, so a wall at least 0.4 m thick.
5. `200 * 199 / 2 = 19900`.
6. One way:

   ```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [The Game Loop And Time](01-the-loop-and-time.md) · [Motion, Collisions And Entities](02-motion-collisions-and-entities.md)
