# Game Loops: One-Page Summary

## Key facts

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

## Pitfalls

- Writing speeds per frame instead of per second.
- Passing the raw frame time into physics, so results depend on the machine.
- Forgetting the cap, so one long pause makes objects teleport or the loop spiral.
- Using explicit Euler for springs and then blaming the constants.
- Changing velocity without separating the shapes, so they stick and buzz.
- Applying an impulse to objects already moving apart.

## Self-check

- **What are the three stages of a game loop?** Input, update, render.
- **Why prefer frame time to FPS when measuring?** Times add and average correctly; a long stall is visible.
- **What goes wrong with "move 5 pixels per frame"?** Game speed follows the frame rate of the machine.
- **Why is a variable timestep risky for physics?** The size of each step changes the computed path, so different machines get different results.
- **What does the accumulator hold?** Real time that has passed but has not yet been simulated.
- **What causes the spiral of death and what limits it?** Updates that cost more time than they simulate; a cap on updates per frame (and cheaper updates).
- **What is the only difference between explicit and semi-implicit Euler?** Semi-implicit updates velocity first and uses the new velocity for position.
- **Why can a spring simulation gain energy?** Explicit Euler overshoots on every step of an oscillation, and the errors add up.
- **When do two AABBs overlap?** When their ranges overlap on both the x and y axes.
- **What is the collision normal used for?** It is the direction along which to separate the objects and apply the impulse.
- **What is tunnelling and one fix?** A fast object passing through a thin one between two steps; use swept tests or sub-steps.
- **What is the difference between broad phase and narrow phase?** The broad phase cheaply picks candidate pairs; the narrow phase tests them exactly.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [The Game Loop And Time](01-the-loop-and-time.md) · [Motion, Collisions And Entities](02-motion-collisions-and-entities.md)
