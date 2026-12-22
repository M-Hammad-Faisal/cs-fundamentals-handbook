# Ray Tracing

Ray tracing makes a picture by following straight lines of sight from the camera into a scene. The same idea, repeated, gives shadows, reflections and, with random sampling, soft indirect light.

## Detailed lessons

- [Intersections, shadows and reflections](01-intersections-shadows-and-reflections.md): ray against sphere, plane and triangle, then a small recursive renderer
- [Bounding volume hierarchies and path tracing](02-bvh-and-path-tracing.md): skipping work with a tree of boxes, and Monte Carlo lighting with seeded randomness

The rest of this page is the concept overview and quick reference.

## 1. The idea

For every pixel, ask "what do I see in this direction?". Draw a ray from the eye through the pixel, find the **closest** thing it meets, and compute its colour. Light physically travels the other way, but tracing from the eye spends effort only on light that reaches the camera.

| | Rasterisation | Ray tracing |
|---|---|---|
| Loop | for each triangle, find the pixels it covers | for each pixel, find the object it sees |
| Shadows and reflections | need extra techniques | follow naturally from more rays |
| Traditional strength | speed on graphics hardware | realism |

Many renderers combine them.

## 2. Rays

A ray is `o + t * d`: start `o`, direction `d`, distance `t >= 0`. Intersection means solving for `t`.

| Shape | Method | Misses when |
|---|---|---|
| Sphere | quadratic equation | discriminant is negative or roots are behind |
| Plane | one division | ray is parallel or plane is behind |
| Triangle | Möller-Trumbore | barycentric coordinates fall outside |

```python
import math

def hit_sphere(o, d, centre, radius):
    oc = [a - b for a, b in zip(o, centre)]
    b = sum(x * y for x, y in zip(oc, d))
    disc = b * b - (sum(x * x for x in oc) - radius * radius)
    return None if disc < 0 else -b - math.sqrt(disc)

print(hit_sphere((0, 0, 0), (0, 0, -1), (0, 0, -5), 1))
# 4.0
```

This short form assumes a unit direction and a start outside the sphere; the lesson handles the other cases.

## 3. Secondary rays

- **Shadow ray:** from the hit point towards the light. Blocked means in shadow.
- **Reflected ray:** direction `d - 2 * dot(d, n) * n`; trace it with the same function.
- **Refracted ray:** bends on entering glass or water (Snell's law).

This is **recursion**, so it needs a depth limit. Start secondary rays slightly off the surface, or rounding makes a surface shadow itself (**shadow acne**).

## 4. Why it is expensive

The naive cost is pixels times objects times rays per pixel.

```python
pixels = 1920 * 1080
print(pixels, pixels * 1_000_000)
# 2073600 2073600000000
```

Two trillion tests for one sample per pixel against a million triangles is why acceleration structures are essential.

## 5. Bounding volume hierarchies

Put boxes around groups of objects, and boxes around those boxes. A ray that misses a box skips everything inside. When the tree is well built, work per ray grows roughly with the logarithm of the object count; with badly overlapping boxes it can approach testing everything.

## 6. Path tracing

To include light bouncing between surfaces, bounce each ray in a random direction, continue until it finds light, and average many such paths per pixel. Few samples look grainy; noise typically falls as `1 / sqrt(samples)`.

```python
import random

def average(n, seed):
    r = random.Random(seed)
    return sum(r.random() for _ in range(n)) / n

print(round(average(10, 5), 3), round(average(10000, 5), 3))
# 0.685 0.502
```

A **seed** fixes the random sequence, so a render can be reproduced.

## 7. A worked example: by hand

The eye is at the origin looking along `-z`, and a sphere of radius 1 sits at `(0, 0, -5)`.

1. `oc = o - centre = (0, 0, 5)`.
2. `b = dot(oc, d) = -5`, and `c = dot(oc, oc) - r*r = 25 - 1 = 24`.
3. Discriminant `b*b - c = 1`, which is positive, so there are two hits.
4. `t = -b - 1 = 4` and `t = -b + 1 = 6`. Keep the nearer, 4.
5. The hit point is `(0, 0, -4)` and the normal there is `(0, 0, 1)`, facing the eye.

With a light straight behind the eye, the direction to the light is also `(0, 0, 1)`, so the diffuse factor is 1: the centre of the sphere is the brightest point.

```python
o, d, centre = (0, 0, 0), (0, 0, -1), (0, 0, -5)
t = hit_sphere(o, d, centre, 1)
point = tuple(o[i] + t * d[i] for i in range(3))
normal = tuple(point[i] - centre[i] for i in range(3))
print(t, point, normal)
# 4.0 (0.0, 0.0, -4.0) (0.0, 0.0, 1.0)
print(max(0.0, sum(n * l for n, l in zip(normal, (0, 0, 1)))))
# 1.0
```

## 8. Common mistakes

- Keeping the first hit instead of the closest.
- Accepting hits with negative `t`.
- Forgetting the small offset for secondary rays.
- No recursion limit.
- Treating a noisy image as a wrong one (or a wrong one as noise).

## 9. Choosing the settings

A renderer's cost and quality depend on a few knobs. Change one at a time and compare images.

| Setting | Raise it to get | Cost |
|---|---|---|
| Resolution | finer detail | rays grow with the pixel count |
| Samples per pixel | less noise, smoother edges | grows in proportion |
| Maximum depth | more bounces in mirrors and corners | longer paths |
| BVH leaf size | a shallower tree | more shape tests per leaf |

## 10. Where this appears

Film and animation rendering, architectural and product images, selected effects in games, mouse picking and line-of-sight tests, and, with the same mathematics, simulations in optics and collision queries.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|---|---|
| What is a ray? | `o + t * d`, `t >= 0` |
| Which hit counts? | The smallest positive `t` |
| Sphere test? | Solve a quadratic; negative discriminant is a miss |
| Triangle test? | Möller-Trumbore, check `u >= 0`, `v >= 0`, `u + v <= 1` |
| How are shadows found? | Cast a ray towards the light and look for a blocker |
| What stops mirror recursion? | A maximum depth |
| What is a BVH? | A tree of bounding boxes that skips groups of objects |
| What is path tracing? | Averaging random light paths per pixel |
| How does noise fall? | Roughly `1 / sqrt(samples)` |

## Sources

- [Ray tracing (graphics)](https://en.wikipedia.org/wiki/Ray_tracing_(graphics)): uses in film and games, shadows, reflections
- [Möller-Trumbore intersection algorithm](https://en.wikipedia.org/wiki/M%C3%B6ller%E2%80%93Trumbore_intersection_algorithm): ray and triangle test
- [Snell's law](https://en.wikipedia.org/wiki/Snell%27s_law): refraction
- [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html): shadow acne and cosine-weighted bounces
- [PBRT: bounding volume hierarchies](https://pbr-book.org/4ed/Primitives_and_Intersection_Acceleration/Bounding_Volume_Hierarchies): BVH construction and the surface area heuristic
- [PBRT: Monte Carlo basics](https://pbr-book.org/4ed/Monte_Carlo_Integration/Monte_Carlo_Basics): error falls as one over the square root of the sample count
- [PBRT: improving efficiency](https://pbr-book.org/4ed/Monte_Carlo_Integration/Improving_Efficiency): Russian roulette
- [Path tracing](https://en.wikipedia.org/wiki/Path_tracing): next event estimation and noise
- [DirectX Raytracing announcement](https://devblogs.microsoft.com/directx/announcing-microsoft-directx-raytracing/): GPU acceleration structures and mixing with rasterisation

Back to the [part overview](../README.md).
