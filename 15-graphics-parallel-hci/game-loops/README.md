# Game Loops

A game loop is the heartbeat of every interactive simulation: read input, move the world, draw it, repeat. This topic shows how to keep that heartbeat steady on any computer, and how motion and collisions are computed inside it.

## Detailed lessons

- [The game loop and time](01-the-loop-and-time.md): frame time, fixed timestep, accumulator, interpolation, determinism, on a simulated clock
- [Motion, collisions and entities](02-motion-collisions-and-entities.md): integration methods, collision detection and response, tunnelling, spatial grids, entity components

The rest of this page is the concept overview and quick reference.

## 1. The loop

Think of a puppet show: the puppeteer looks at what the audience shouts (input), moves the puppets (update), and the audience sees the result (render). Then again, many times a second.

```text
while running:
    read_input()
    update(world, time_step)
    render(world)
```

Unlike a form or a web page that waits for a click, the world keeps moving when you do nothing.

## 2. Time

One pass is a **frame**. At 60 frames per second there are about 16.7 ms to do everything. Frames take different lengths, so speeds must be **per second**, not per frame.

```python
speed = 120                                   # pixels per second
for fps in (30, 60):
    per_frame_wrong = 2 * fps                 # "2 pixels per frame"
    x = 0.0
    for _ in range(fps):
        x += speed / fps                      # per second, scaled by dt
    print(fps, per_frame_wrong, round(x, 6))
# 30 60 120.0
# 60 120 120.0
```

The first column of results doubles with the frame rate; the second does not.

## 3. Fixed timestep

Using the measured frame time directly still gives slightly different physics on every machine. The standard answer is to simulate in equal steps and let an **accumulator** track the time still owed.

```python
def steps_for(frame_times_ms, dt=10):
    acc, out = 0, []
    for ms in frame_times_ms:
        acc += ms
        n, acc = divmod(acc, dt)
        out.append(n)
    return out, acc

print(steps_for([16, 17, 16, 40]))  # ([1, 2, 1, 4], 9)
```

The four frames ran 1, 2, 1 and 4 steps, leaving 9 ms in the jar. Two safety measures belong with it: **cap** the steps per frame (or a slow update snowballs), and **interpolate** between the last two states when drawing (or motion judders).

| Approach | Good | Bad |
|----------|------|-----|
| Per-frame movement | trivial | speed depends on the machine |
| Variable timestep | simple, correct for constant speed | physics differs between machines, big steps break it |
| Fixed timestep | repeatable, stable | needs an accumulator, a cap and interpolation |

## 4. Integration

Integration turns acceleration into velocity and velocity into position, one small step at a time. **Semi-implicit Euler** (update velocity, then position) is a sensible default. **Explicit Euler** (the other order, with old values) can make springs gain energy. **Verlet** is more accurate for a little more work.

## 5. Collisions

Use simple shapes: circles and unrotated boxes (AABBs). With many objects, a **broad phase** such as a grid finds likely pairs before the exact test. Fast objects can jump over thin ones (**tunnelling**), so test the path, not only the end point.

```python
def hit(a, b):                                # (x, y, radius)
    return (a[0] - b[0]) ** 2 + (a[1] - b[1]) ** 2 < (a[2] + b[2]) ** 2

print(hit((0, 0, 2), (3, 0, 2)), hit((0, 0, 2), (9, 0, 2)))  # True False
print("pairs among 1000 objects:", 1000 * 999 // 2)  # pairs among 1000 objects: 499500
```

## 6. Entity component idea

Instead of deep class trees, an **entity** is an id, **components** are data attached to it, and **systems** are functions that act on every entity with the right data. New kinds of object are new combinations, not new classes. See also [object-oriented design in Part 4](../../04-oop/README.md).

### A worked frame

Suppose the update step is 10 ms, the jar already holds 4 ms and the last frame took 17 ms.

| Step | Jar | What happens |
|------|-----|--------------|
| Pour in the frame time | 21 ms | nothing yet |
| First update | 11 ms | the world moves on 10 ms |
| Second update | 1 ms | the world moves on another 10 ms |
| Draw | 1 ms | blend with `alpha = 1 / 10 = 0.1` |

```python
acc, dt = 4 + 17, 10
updates, acc = divmod(acc, dt)
print(updates, acc, acc / dt)
# 2 1 0.1
```

### Where the time goes

Everything in one frame shares the budget: input, game logic, physics, building the picture and waiting for the display. If the total is 20 ms against a 16.7 ms budget, shaving 1 ms from the smallest part will not help. Measure first, then work on the largest part.

```python
budget = 1000 / 60
parts = {"input": 0.5, "logic": 4.0, "physics": 9.0, "drawing": 6.5}
total = sum(parts.values())
print(total, round(total - budget, 1), max(parts, key=parts.get))
# 20.0 3.3 physics
```

## 7. Common mistakes

- Speeds in units per frame.
- No upper limit on the frame time after a pause or breakpoint.
- Game logic hidden inside the drawing code.
- Reading "pressed this frame" when a frame may run zero updates.
- Separating shapes without fixing velocities, or the other way round.

## 8. Where it appears

- Game engines and physics libraries, which usually offer a fixed-rate update for physics.
- Browser animation through `requestAnimationFrame`.
- Robotics and vehicle simulators, where repeatable runs matter for testing.
- Graphical interfaces, which run an event loop: a relative that sleeps until something happens.

## 9. Which loop do I need?

| Program | Sensible loop |
|---------|---------------|
| Turn-based puzzle | wait for input, then update and draw |
| Animated interface | redraw while something is moving, sleep otherwise |
| Action game or physics | fixed-step updates, drawing once per refresh, interpolation |
| Headless simulation | fixed steps as fast as possible, no drawing |

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What are the three stages? | Input, update, render |
| What is the frame budget at 60 fps? | About 16.7 ms |
| Why multiply by delta time? | So speed is the same at any frame rate |
| Why a fixed timestep? | Same results and stability on every machine |
| What is the accumulator? | Real time passed but not yet simulated |
| What stops the spiral of death? | A cap on updates per frame |
| Why interpolate? | Smooth motion when display and update rates differ |
| Which simple integrator is a good default? | Semi-implicit Euler |
| What is tunnelling? | A fast object skipping past a thin one between steps |
| What is ECS? | Entities are ids, components are data, systems are behaviour |

## Sources

- [Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/): accumulator, spiral of death, interpolation
- [Integration Basics](https://gafferongames.com/post/integration_basics/): explicit and semi-implicit Euler
- [Semi-implicit Euler method](https://en.wikipedia.org/wiki/Semi-implicit_Euler_method): energy behaviour on oscillators
- [Verlet integration](https://en.wikipedia.org/wiki/Verlet_integration): velocity Verlet
- [Floating Point Determinism](https://gafferongames.com/post/floating_point_determinism/): results can differ between compilers and processors
- [Deterministic Lockstep](https://gafferongames.com/post/deterministic_lockstep/): lockstep networking relies on determinism
- [Python time module](https://docs.python.org/3/library/time.html): perf_counter and monotonic clocks
- [MDN: requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame): browser frame callbacks
- [Screen tearing](https://en.wikipedia.org/wiki/Screen_tearing): vertical synchronisation
- [Unity: MonoBehaviour.FixedUpdate](https://docs.unity3d.com/ScriptReference/MonoBehaviour.FixedUpdate.html): a fixed-rate physics loop in an engine
- [Entity component system](https://en.wikipedia.org/wiki/Entity_component_system): entities, components, systems and contiguous storage

Back to the [part overview](../README.md).
