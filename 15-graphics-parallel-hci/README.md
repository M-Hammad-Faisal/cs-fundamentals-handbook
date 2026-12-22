# Part 15: Graphics, Parallel Computing And HCI

How pictures are made on a screen, how work is split across thousands of processors, and how software is designed so people can actually use it. The graphics and GPU ideas are built as small Python programs, so no special hardware is needed.

**Prerequisites:** Part 0 (mathematics for computer science and computer architecture) and Part 3 (algorithms).

## Topics in this part

Read the topics in this order. Each has an overview, detailed lessons, exercises with solutions and a one-page summary (the full map is in the [index](../INDEX.md)).

<!-- topics:start -->
| Topic | Lessons | Exercises | Summary |
|-------|---------|-----------|---------|
| Transforms And Cameras | [overview](transforms-and-cameras/README.md)<br>[Vectors And Transforms](transforms-and-cameras/01-transforms-and-homogeneous-coordinates.md)<br>[Cameras And Projection](transforms-and-cameras/02-cameras-projection-and-ascii-cube.md) | [ex](transforms-and-cameras/exercises.md) | [sum](transforms-and-cameras/summary.md) |
| Rasterisation | [overview](rasterization/README.md)<br>[Lines And Triangles](rasterization/01-lines-and-triangles.md)<br>[Depth, Clipping And Aliasing](rasterization/02-depth-clipping-and-aliasing.md) | [ex](rasterization/exercises.md) | [sum](rasterization/summary.md) |
| Shading And Colour | [overview](shading-and-colour/README.md)<br>[Colour, Gamma And Lighting](shading-and-colour/01-colour-and-lighting.md)<br>[Shading Interpolation, Textures And Filtering](shading-and-colour/02-interpolation-and-textures.md) | [ex](shading-and-colour/exercises.md) | [sum](shading-and-colour/summary.md) |
| Ray Tracing | [overview](ray-tracing/README.md)<br>[Ray Tracing](ray-tracing/01-intersections-shadows-and-reflections.md)<br>[Bounding Volume Hierarchies And Path Tracing](ray-tracing/02-bvh-and-path-tracing.md) | [ex](ray-tracing/exercises.md) | [sum](ray-tracing/summary.md) |
| Game Loops | [overview](game-loops/README.md)<br>[The Game Loop And Time](game-loops/01-the-loop-and-time.md)<br>[Motion, Collisions And Entities](game-loops/02-motion-collisions-and-entities.md) | [ex](game-loops/exercises.md) | [sum](game-loops/summary.md) |
| GPU Computing | [overview](gpu-computing/README.md)<br>[Threads, Blocks And Warps](gpu-computing/01-a-kernel-simulator.md)<br>[GPU Memory](gpu-computing/02-memory-coalescing-and-transfer.md) | [ex](gpu-computing/exercises.md) | [sum](gpu-computing/summary.md) |
| Parallel Algorithms | [overview](parallel-algorithms/README.md)<br>[Work, Span, Map, Reduce And Scan](parallel-algorithms/01-work-span-map-reduce-scan.md)<br>[Parallel Merge Sort, Sorting Networks And The Limits Of Speed-up](parallel-algorithms/02-parallel-sorting-and-speedup-limits.md) | [ex](parallel-algorithms/exercises.md) | [sum](parallel-algorithms/summary.md) |
| Human-Computer Interaction | [overview](human-computer-interaction/README.md)<br>[How People Perceive, Remember And Act](human-computer-interaction/01-how-people-perceive-and-act.md)<br>[Heuristics, Errors, Undo And The Design Process](human-computer-interaction/02-heuristics-errors-and-the-design-process.md) | [ex](human-computer-interaction/exercises.md) | [sum](human-computer-interaction/summary.md) |
| Accessibility | [overview](accessibility/README.md)<br>[Accessible Structure, Colour And Contrast](accessibility/01-structure-colour-and-contrast.md)<br>[Keyboard, Screen Readers, ARIA And A Tiny Checker](accessibility/02-keyboard-screen-readers-and-a-checker.md) | [ex](accessibility/exercises.md) | [sum](accessibility/summary.md) |
| Usability Evaluation | [overview](usability-evaluation/README.md)<br>[Running Usability Tests](usability-evaluation/01-running-usability-tests.md)<br>[Measuring Usability](usability-evaluation/02-measuring-usability.md) | [ex](usability-evaluation/exercises.md) | [sum](usability-evaluation/summary.md) |
<!-- topics:end -->

## How the lessons connect

Transforms and cameras place a 3D scene in front of a viewer. Rasterisation and ray tracing are the two ways of turning it into pixels, and shading and colour decide what each pixel looks like. Game loops keep it moving. GPUs do the pixel work in parallel, and parallel algorithms explain what can and cannot be split that way. The last three topics turn to the person in front of the screen: how people perceive and act, how to include everyone, and how to test whether a design works.

## Related lessons

- [Computer architecture](../00-foundations/computer-architecture/README.md)
- [Concurrency and deadlocks](../06-operating-systems/concurrency-deadlocks/README.md)

Back to the [handbook home](../README.md) · [index](../INDEX.md).
