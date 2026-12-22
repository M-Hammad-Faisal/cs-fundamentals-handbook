# Vectors And Transforms: Homogeneous Coordinates

**Prerequisites:** [linear algebra](../../00-foundations/math-for-cs/linear-algebra.md) helps, but everything needed is built here. **You will learn:** what vectors, dot and cross products mean in a 3D scene, why graphics uses 4x4 matrices for 3D, how translation, scaling and rotation work, why their order matters, and how parts attached to other parts move together.

## 1. In plain words

A 3D model is a list of corner points (**vertices**). To move a chair across a room you do not remodel it: you apply the same rule to every vertex. That rule is a **transform**.

Analogy: a stage direction such as "turn left, then take two steps" can be given to every dancer at once. Each starts somewhere different, but the instruction is the same. Graphics writes the instruction down as a small grid of numbers (a **matrix**), and applying it to a vertex is a few multiplications and additions.

## 2. Vectors: points and directions

A vector here is three numbers `(x, y, z)`. It can mean a **point** (a place) or a **direction** (an arrow with a length). Subtracting two points gives the direction from one to the other.

```python
import math

def add(a, b): return (a[0] + b[0], a[1] + b[1], a[2] + b[2])
def sub(a, b): return (a[0] - b[0], a[1] - b[1], a[2] - b[2])
def scale(a, s): return (a[0] * s, a[1] * s, a[2] * s)
def dot(a, b): return a[0] * b[0] + a[1] * b[1] + a[2] * b[2]
def length(a): return math.sqrt(dot(a, a))
def normalise(a): return scale(a, 1 / length(a))
def clean(v): return tuple(round(c, 3) + 0.0 for c in v)   # + 0.0 turns -0.0 into 0.0

lamp = (1, 5, 2)
book = (4, 1, 2)
to_book = sub(book, lamp)
print(to_book, length(to_book))
# (3, -4, 0) 5.0
print(clean(normalise(to_book)))
# (0.6, -0.8, 0.0)
```

**Normalising** keeps the direction and makes the length 1. Lighting and camera code assume unit vectors.

## 3. Dot product and cross product

The **dot product** says how much two directions agree. For unit vectors it is the cosine of the angle between them: `1` the same way, `0` at right angles, `-1` opposite.

The **cross product** gives a third vector at right angles to both inputs. Its length is the area of the parallelogram they span, and its direction follows the right-hand rule. It is how a triangle's **normal** (the direction its face points) is found.

```python
def cross(a, b):
    return (a[1] * b[2] - a[2] * b[1],
            a[2] * b[0] - a[0] * b[2],
            a[0] * b[1] - a[1] * b[0])

forward = (0, 0, -1)
for name, other in [("ahead", (0, 0, -1)), ("side", (1, 0, 0)), ("behind", (0, 0, 1))]:
    print(name, dot(forward, other))
# ahead 1
# side 0
# behind -1
a, b, c = (0, 0, 0), (2, 0, 0), (0, 3, 0)          # counter-clockwise seen from +z
normal = cross(sub(b, a), sub(c, a))
print(normal, length(normal) / 2)                  # normal, triangle area
# (0, 0, 6) 3.0
print(cross(sub(c, a), sub(b, a)))                 # swapped order flips the normal
# (0, 0, -6)
```

## 4. Why 4x4 matrices: homogeneous coordinates

A 3x3 matrix can rotate and scale, but it can never move the origin: zero times anything is zero. Translation needs an addition. The trick is to add a fourth number `w`:

| Value | Meaning |
|-------|---------|
| `(x, y, z, 1)` | a point: translation affects it |
| `(x, y, z, 0)` | a direction: translation does not affect it |

With this extra number, translation, rotation and scaling are all one kind of operation (a 4x4 matrix times a vector), so any chain of them collapses into a single matrix. These are **homogeneous coordinates**. This page uses **column vectors**: `M v` means "apply `M` to `v`".

```python
def mat_vec(m, v):
    return tuple(sum(m[r][c] * v[c] for c in range(4)) for r in range(4))

def mat_mul(a, b):
    return [[sum(a[r][k] * b[k][c] for k in range(4)) for c in range(4)] for r in range(4)]

def translate(tx, ty, tz):
    return [[1, 0, 0, tx], [0, 1, 0, ty], [0, 0, 1, tz], [0, 0, 0, 1]]

point = (2, 3, 4, 1)
direction = (2, 3, 4, 0)
move = translate(10, 0, -1)
print(mat_vec(move, point))
# (12, 3, 3, 1)
print(mat_vec(move, direction))
# (2, 3, 4, 0)
```

## 5. Scaling and rotation

```python
def scaling(sx, sy, sz):
    return [[sx, 0, 0, 0], [0, sy, 0, 0], [0, 0, sz, 0], [0, 0, 0, 1]]

def rot_x(deg):
    c, s = math.cos(math.radians(deg)), math.sin(math.radians(deg))
    return [[1, 0, 0, 0], [0, c, -s, 0], [0, s, c, 0], [0, 0, 0, 1]]

def rot_y(deg):
    c, s = math.cos(math.radians(deg)), math.sin(math.radians(deg))
    return [[c, 0, s, 0], [0, 1, 0, 0], [-s, 0, c, 0], [0, 0, 0, 1]]

def rot_z(deg):
    c, s = math.cos(math.radians(deg)), math.sin(math.radians(deg))
    return [[c, -s, 0, 0], [s, c, 0, 0], [0, 0, 1, 0], [0, 0, 0, 1]]

x_axis = (1, 0, 0, 1)
print(clean(mat_vec(rot_z(90), x_axis)))           # x turns into y
# (0.0, 1.0, 0.0, 1.0)
print(clean(mat_vec(rot_y(90), x_axis)))           # x turns into -z
# (0.0, 0.0, -1.0, 1.0)
print(clean(mat_vec(scaling(2, 3, 1), (1, 1, 1, 1))))
# (2.0, 3.0, 1.0, 1.0)
```

A positive angle turns counter-clockwise when you look from the positive end of the axis towards the origin.

## 6. Order matters

`mat_mul(A, B)` means "do `B` first, then `A`". Read a product of matrices **right to left**.

```python
p = (1, 0, 0, 1)
turn, shift = rot_z(90), translate(5, 0, 0)
print(clean(mat_vec(mat_mul(shift, turn), p)))     # rotate, then move
# (5.0, 1.0, 0.0, 1.0)
print(clean(mat_vec(mat_mul(turn, shift), p)))     # move, then rotate
# (0.0, 6.0, 0.0, 1.0)
```

Rotation is always about the origin. To spin something about another point (a door about its hinge), move the hinge to the origin, rotate, then move back:

```python
def rotate_about(pivot, deg):
    px, py, pz = pivot
    return mat_mul(translate(px, py, pz), mat_mul(rot_z(deg), translate(-px, -py, -pz)))

door = rotate_about((3, 0, 0), 90)
print(clean(mat_vec(door, (3, 0, 0, 1))))          # the hinge stays put
# (3.0, 0.0, 0.0, 1.0)
print(clean(mat_vec(door, (4, 0, 0, 1))))          # the far edge swings
# (3.0, 1.0, 0.0, 1.0)
```

## 7. Parts attached to parts

A forearm moves when the upper arm moves. Store each part's transform **relative to its parent**, and multiply down the chain to get its place in the world. This tree is called a **scene graph**.

```python
def hand_position(shoulder_deg, elbow_deg):
    upper = rot_z(shoulder_deg)                               # shoulder at the origin
    fore = mat_mul(upper, mat_mul(translate(2, 0, 0), rot_z(elbow_deg)))
    return clean(mat_vec(fore, (1, 0, 0, 1)))[:2]             # forearm is 1 unit long

for shoulder, elbow in [(0, 0), (90, 0), (90, -90), (0, 90)]:
    print(shoulder, elbow, hand_position(shoulder, elbow))
# 0 0 (3.0, 0.0)
# 90 0 (0.0, 3.0)
# 90 -90 (1.0, 2.0)
# 0 90 (2.0, 1.0)
```

## 8. Undoing a transform, and the trouble with normals

To undo a chain, undo each step in **reverse order**. A rotation is undone by its **transpose** (rows and columns swapped), a translation by the negated offset, a scale by the reciprocal factors.

```python
def transpose(m): return [list(row) for row in zip(*m)]

model = mat_mul(translate(4, 1, 0), rot_z(30))
inverse = mat_mul(transpose(rot_z(30)), translate(-4, -1, 0))
p = (2, 5, 7, 1)
print(clean(mat_vec(inverse, mat_vec(model, p))))
# (2.0, 5.0, 7.0, 1.0)
```

Normals are a special case. If a shape is stretched unevenly, applying the same matrix to its normal tilts it off the surface. Use the **inverse transpose** instead. For a pure scale that means dividing where you multiplied.

```python
tangent = (1, -1, 0, 0)            # lies along the slanted surface
normal = (1, 1, 0, 0)              # at right angles to it
stretch = scaling(4, 1, 1)
new_tangent = mat_vec(stretch, tangent)
wrong = mat_vec(stretch, normal)
right = mat_vec(scaling(1 / 4, 1, 1), normal)
print(dot(new_tangent, wrong))     # not zero: no longer a normal
# 15
print(dot(new_tangent, right))
# 0.0
```

## 9. What changes in real systems

- Libraries such as GLM, NumPy or an engine's maths module replace these loops, and the GPU runs the matrix-vector product for many vertices at once.
- Memory layout differs: some APIs store matrices row by row, others column by column. This is separate from the column-vector or row-vector **convention**, and mixing them up gives a transposed matrix.
- Engines commonly store rotations as **quaternions** (four numbers), which interpolate smoothly and avoid **gimbal lock** (losing a degree of freedom when two rotation axes line up), then convert to a matrix for drawing.
- Positions far from the origin lose precision in 32-bit floats, so large worlds often compute relative to the camera.

## 10. Common mistakes

| Mistake | Why it is wrong | Fix |
|---------|-----------------|-----|
| Reading `A B v` left to right | `B` is applied first | Read right to left |
| Giving a direction `w = 1` | Translation changes it | Use `w = 0` |
| Rotating about the origin by accident | The object orbits instead of spinning | Move the pivot to the origin first |
| Passing degrees to `math.cos` | It expects radians | `math.radians(deg)` |
| Transforming normals like points | Uneven scaling tilts them | Inverse transpose, then normalise |
| Updating a matrix by many tiny rotations | Rounding error builds up and distorts it | Store the angle and rebuild the matrix |

## 11. Two real-world examples (illustrative)

### Example 1: a design tool's "rotate selection"
A user selects three shapes and rotates them. The tool finds the centre of the selection and applies "translate to origin, rotate, translate back" to all three, so they turn as one group and keep their spacing.

### Example 2: a robot arm display
A monitoring screen draws a jointed arm. Sensors report only joint angles. The program multiplies parent transforms down the chain, so every later joint follows the earlier ones without any position being sent.

## 12. Practice

1. Find the unit vector from `(1, 1, 1)` to `(3, 4, 7)`.
2. Using a dot product, test whether `(2, 1, 0)` and `(-1, 2, 5)` are at right angles.
3. Write the normal of the triangle `(0,0,0)`, `(0,0,1)`, `(1,0,0)`. Which way does it point?
4. Rotate `(2, 0, 0)` by 90 degrees about z, then translate by `(0, 0, 3)`. Where does it end up?
5. Rotate the point `(2, 1, 0)` by 180 degrees about the pivot `(1, 1, 0)`.
6. In the two-part arm of section 7, where is the hand for shoulder 180 and elbow 0?

<details>
<summary>Solutions</summary>

1. The difference is `(2, 3, 6)` with length 7, so the unit vector is `(2/7, 3/7, 6/7)`.
2. `2*-1 + 1*2 + 0*5 = 0`, so yes.
3. `cross((0,0,1), (1,0,0)) = (0, 1, 0)`: straight up the y axis.
4. The rotation gives `(0, 2, 0)`, then the translation gives `(0, 2, 3)`.
5. Relative to the pivot the point is `(1, 0, 0)`. Turned half way it is `(-1, 0, 0)`, so the result is `(0, 1, 0)`.
6. The whole arm of length 3 points along negative x: `(-3, 0)`.

</details>

## 13. Check yourself

1. What is the difference between a point and a direction?
2. What does a dot product of zero tell you?
3. What is the cross product used for in graphics?
4. Why can a 3x3 matrix not translate?
5. What does `w = 0` achieve?
6. In `T R v`, which transform happens first?
7. How do you rotate about a point other than the origin?
8. Why do normals need the inverse transpose?

<details>
<summary>Answers</summary>

1. A point is a place; a direction is an arrow with no fixed position.
2. The two directions are at right angles (or one is the zero vector).
3. Finding a direction at right angles to two others, such as a face normal or a camera's right vector.
4. A 3x3 matrix times the zero vector is always zero, so the origin cannot move.
5. The translation column is multiplied by zero, so directions are not moved.
6. `R`, then `T`.
7. Translate the pivot to the origin, rotate, translate back.
8. Uneven scaling changes angles, so the normal transformed like a point is no longer at right angles to the surface.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
