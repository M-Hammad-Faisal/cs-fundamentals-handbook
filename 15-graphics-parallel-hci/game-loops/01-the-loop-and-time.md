# The Game Loop And Time: A Simulated Clock

**Prerequisites:** [what is an OS](../../06-operating-systems/00-what-is-an-operating-system.md), [computer architecture](../../00-foundations/computer-architecture/README.md). **You will learn:** the input, update, render cycle; frame time and frame budgets; why movement "per frame" is wrong; variable and fixed timesteps; the accumulator; the spiral of death; interpolation; and determinism. Every experiment uses a **simulated clock**, so it runs the same on every computer and needs no window.

## 1. In plain words

A game is a program that never waits politely for you. It repeats three jobs many times a second:

1. **Input:** what has the player done since last time?
2. **Update:** move the world forward a little.
3. **Render:** draw the world as it is now.

One trip round is a **frame**. It works like a flip book: each page is a still picture, and flipping quickly looks like motion.

| Target rate | Time budget per frame |
|-------------|-----------------------|
| 30 frames per second | 33.3 ms |
| 60 frames per second | 16.7 ms |
| 120 frames per second | 8.3 ms |
| 144 frames per second | 6.9 ms |

**Frame time** is how long one frame actually took. It is more useful than "frames per second" (FPS) because times add up and rates do not.

```python
for fps in (30, 60, 120, 144):
    print(fps, "fps ->", round(1000 / fps, 1), "ms")
# 30 fps -> 33.3 ms
# 60 fps -> 16.7 ms
# 120 fps -> 8.3 ms
# 144 fps -> 6.9 ms

times_ms = [10, 10, 10, 70]
print("average frame time:", sum(times_ms) / len(times_ms), "ms")  # average frame time: 25.0 ms
print("true fps:", 1000 * len(times_ms) / sum(times_ms))  # true fps: 40.0
print("mean of per-frame fps:", round(sum(1000 / t for t in times_ms) / len(times_ms), 1))  # mean of per-frame fps: 78.6
```

Averaging the FPS of each frame hides the 70 ms stall. Look at frame times, and at the worst ones.

## 2. A clock you control

Real code asks the operating system for the time (in Python, `time.perf_counter()`). That makes experiments unrepeatable. So we pretend: a list says how long each frame took. Times are whole **microseconds** (millionths of a second), so sums are exact and no rounding error creeps in.

```python
SECOND = 1_000_000

def steady(fps, seconds=1):
    """Frame durations that add up to exactly the requested number of seconds."""
    marks = [i * SECOND // fps for i in range(fps * seconds + 1)]
    return [b - a for a, b in zip(marks, marks[1:])]

print(len(steady(30)), sum(steady(30)), steady(30)[:4])  # 30 1000000 [33333, 33333, 33334, 33333]
print(len(steady(144)), sum(steady(144)))  # 144 1000000
```

## 3. The mistake: moving a fixed amount per frame

```python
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
```

The same game runs almost five times faster on the quicker machine. Speed must be stated **per second**, then multiplied by the time that passed, called **delta time** (`dt`):

```python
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
```

This is a **variable timestep**. It is fine for constant speed. It stops being fine as soon as the speed changes, because a simulation advances in little straight-line hops, and the size of the hop changes the path.

```python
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
print("exact answer:", 10.0 ** 2 / (2 * 20.0), "m")  # exact answer: 2.5 m
```

A player on a fast machine jumps higher than one on a slow machine. A gap that can only just be crossed becomes a hardware test.

## 4. The fix: a fixed timestep with an accumulator

Keep two clocks apart:

- the **simulation** always advances by the same `DT`;
- the **display** draws whenever it can.

The **accumulator** is a jar. Each frame you pour in the real time that passed. While the jar holds at least one `DT`, you scoop one out and run one update.

```text
accumulator += frame_time
while accumulator >= DT:
    update(DT)
    accumulator -= DT
render()
```

```python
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
```

Every machine now computes exactly the same hops, so the same jump. The height is still not the exact 2.5 m: that is the error of the integration method, covered in [the next lesson](02-motion-collisions-and-entities.md). The point here is that the error no longer depends on the computer.

How many updates happen in each frame varies:

```python
def updates_per_frame(frames, dt=DT):
    acc, out = 0, []
    for us in frames:
        acc += us
        n, acc = divmod(acc, dt)
        out.append(n)
    return out

print("60 fps :", updates_per_frame(steady(60))[:10])  # 60 fps : [1, 2, 2, 1, 2, 2, 1, 2, 2, 1]
print("144 fps:", updates_per_frame(steady(144))[:10])  # 144 fps: [0, 1, 1, 0, 1, 1, 0, 1, 1, 0]
```

At 144 fps some frames run no update at all. Hold on to that: section 6 deals with it.

## 5. The spiral of death

Suppose one update costs more real time than the `DT` it simulates. Each frame then owes more updates than the last, which makes the next frame even longer.

```python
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

print("cheap update :", spiral(3_000)[0])  # cheap update : [1, 0, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1]
print("costly update:", spiral(12_000)[0])  # costly update: [1, 1, 1, 2, 2, 3, 4, 5, 6, 7, 9, 11]
print("with a cap   :", spiral(12_000, max_steps=5))  # with a cap   : ([1, 1, 1, 2, 2, 3, 4, 5, 5, 5, 5, 5], 50000)
```

The cap stops the runaway. The price: the dropped time never happens, so the game runs in **slow motion**. That is better than freezing. A cap also protects you after a long pause, for example when a laptop wakes or a debugger stops at a breakpoint.

## 6. Interpolation: smooth pictures from steady updates

After the update loop, the jar still holds a fraction of a step. The screen is showing "now", but the newest simulation state is slightly in the past. Without help, movement **judders**: some frames move by one step, some by two, some not at all.

Keep the previous state as well as the current one and draw a blend:

```text
alpha = accumulator / DT                      (0 <= alpha < 1)
drawn = previous + (current - previous) * alpha
```

```python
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

print("raw         :", moves(positions(steady(144)))[1:9])  # raw         : [1.0, 0.0, 1.0, 1.0, 0.0, 1.0, 1.0, 0.0]
print("interpolated:", moves(positions(steady(144), interpolate=True))[1:9])  # interpolated: [0.69, 0.69, 0.69, 0.69, 0.69, 0.69, 0.69, 0.69]
```

At 100 pixels per second and 144 fps, each frame should move about 0.69 pixels. Raw drawing alternates between 0 and 1. Interpolated drawing is even.

The trade-off: interpolation draws a state that is up to one `DT` old, so it adds a little delay. **Extrapolation** (guessing ahead) avoids the delay but can show things inside walls and then snap back.

## 7. Determinism, input and order

A **deterministic** simulation gives the same result from the same starting state and the same inputs. Replays and lockstep multiplayer depend on it. A fixed timestep is necessary but not sufficient: random numbers need a fixed seed, updates need a fixed order, and floating-point results can differ between compilers and processors.

Inputs must be tied to **update numbers**, not to frames:

```python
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

print(replay(steady(30), {10, 60}))  # (100, 0.36)
print(replay(steady(144), {10, 60}))  # (100, 0.36)
```

One subtlety: with a fast display, a frame may run no update. If you read "was the button pressed this frame?" and nothing updates, the press is lost. Store presses until an update consumes them.

## 8. What changes in real systems

- **Vertical sync (vsync)** makes the display wait for the screen's refresh, so frame times tend to snap to multiples of the refresh interval.
- **Engines** often offer both loops: a fixed-rate one for physics and a per-frame one for animation and cameras. Check your engine's documentation for which is which.
- **Browsers** call a function once per refresh through `requestAnimationFrame`. The sketch below is not run here:

```javascript
let last = 0, acc = 0;
const DT = 10;                       // milliseconds
function frame(now) {
  acc += Math.min(now - last, 250);  // cap long pauses
  last = now;
  while (acc >= DT) { update(DT / 1000); acc -= DT; }
  render(acc / DT);                  // alpha for interpolation
  requestAnimationFrame(frame);
}
requestAnimationFrame((t) => { last = t; requestAnimationFrame(frame); });
```

- **Turn-based games and tools** can sleep until an event arrives, which saves power. A loop that spins flat out drains a battery.

## 9. Common mistakes

- Writing speeds per frame instead of per second.
- Passing the raw frame time into physics, so results depend on the machine.
- Forgetting the cap, so one long pause makes objects teleport or the loop spiral.
- Interpolating across a teleport: set `previous = current` when something jumps on purpose.
- Changing the game state inside `render`, which makes behaviour depend on frame rate again.
- Using a wall clock that can jump (date and time) instead of a monotonic one.

## 10. Two real-world examples (illustrative)

### Example 1: A platform game that is harder on new hardware
A small game moves everything per frame and was tested on a 60 Hz screen. On a 120 Hz screen it runs at double speed. Switching to a fixed timestep with interpolation makes it play the same on both.

### Example 2: A robot simulator replaying a bug
A team records the sensor inputs with their tick numbers. Because the simulation uses a fixed step and a fixed random seed, replaying the log reproduces the crash, and the same log becomes a regression test.

## 11. Practice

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
   ```python
   print(updates_per_frame([16_000] * 3))  # [1, 2, 1]
   ```
4. `alpha = 0.4`, so `20 + 10 * 0.4 = 24`.
5. Yes. Simulating 10 ms costs only 4 ms, so the loop gains on real time even after paying for rendering.
6. One way:

   ```python
   def capped(frame_us, dt, max_steps):
       steps, rest = divmod(frame_us, dt)
       return min(steps, max_steps), rest

   print(capped(1_000_000, DT, 5))  # (5, 0)
   ```

</details>

## 12. Check yourself

1. What are the three stages of a game loop?
2. Why prefer frame time to FPS when measuring?
3. What goes wrong with "move 5 pixels per frame"?
4. Why is a variable timestep risky for physics?
5. What does the accumulator hold?
6. What causes the spiral of death and what limits it?
7. What does interpolation cost?
8. Name one thing besides a fixed timestep that determinism needs.

<details>
<summary>Answers</summary>

1. Input, update, render.
2. Times add and average correctly; a long stall is visible.
3. Game speed follows the frame rate of the machine.
4. The size of each step changes the computed path, so different machines get different results.
5. Real time that has passed but has not yet been simulated.
6. Updates that cost more time than they simulate; a cap on updates per frame (and cheaper updates).
7. Up to about one step of extra delay between the simulation and the picture.
8. Any of: seeded randomness, fixed update order, inputs recorded per tick, consistent floating-point behaviour.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
