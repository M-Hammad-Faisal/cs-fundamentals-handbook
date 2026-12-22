# Spatial Data Structures: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is the shared idea? | Divide space into regions and skip those that cannot contain an answer. |
| How does a grid answer a radius query? | Open only the cells overlapping the circle's bounding box, then check exact distance. |
| Good grid cell size? | About the typical query radius. |
| How does a k-d tree find nearest neighbours? | Descend the near side first, then search the far side only if the splitting plane is closer than the best match. |
| Why do k-d trees fail in high dimensions? | Distances become similar, so little can be pruned (curse of dimensionality); approximate methods take over. |
| Quadtree versus grid? | A quadtree adapts to uneven density; a grid is simpler and cheaper to update when points are spread evenly. |
| Quadtree versus k-d tree? | The quadtree splits a square at its middle into four; the k-d tree splits at the data median on one axis. |
| What does an R-tree index? | Bounding rectangles, so shapes as well as points. |
| Why is Euclidean distance on degrees wrong? | Longitude degrees shrink towards the poles and wrap at 180. |

## Pitfalls

- **A cell size picked once and never revisited.**
- **Checking only the query's own cell.** A neighbour may sit just across a boundary.
- **Using a k-d tree on embeddings.** In 32 dimensions it already examined every point.
- **Forgetting the far side.** Checking the plane is what makes the answer correct.
- **No depth limit**, so duplicates split for ever.
- **A root square that does not cover the data.**
- **Treating latitude and longitude as flat `x, y`.**
- **Ignoring the antimeridian.**

## Self-check

- **Why can a sorted list on one coordinate not answer "points near here" efficiently?** One ordering keeps points close along one axis only; points near each other in 2-D can be far apart in the list.
- **Why compare squared distances?** The order is unchanged and the square root is saved.
- **How does a grid answer a radius query?** It opens the cells overlapping the circle's bounding box and checks the points inside exactly.
- **What happens if the cells are far too large, or far too small?** Too large: it degenerates to brute force. Too small: many nearly empty cells are opened.
- **When may the ring search stop?** When the nearest possible distance of the next ring exceeds the best found.
- **Why do grids suit moving points?** A move only changes one or two buckets; nothing is rebalanced.
- **Which axis does level 3 split on in 2-D?** Level 3 is odd, so `y`.
- **Why split at the median?** It keeps the tree balanced, with height about `log2 n`.
- **When may the far side of a splitting plane be skipped?** When the squared distance to the plane is not smaller than the best squared distance (for k-NN, the k-th best so far).
- **Why is a max-heap used for k nearest neighbours, and what is on top?** It keeps the k best candidates with the worst on top: a new point must beat it, and it is the pruning bound.
- **How does a box query decide which children to visit?** Left if the box reaches left of the node's coordinate, right if it reaches right.
- **Why does a k-d tree stop helping around 32 dimensions?** The tree splits only a few coordinates on any path, and distances become similar, so nothing gets pruned.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Brute Force and Uniform Grids](01-grids-and-brute-force.md) · [k-d Trees and the Curse of Dimensionality](02-kd-trees.md) · [Quadtrees](03-quadtrees.md) · [Indexing Places on Earth](04-geographic-coordinates.md)
