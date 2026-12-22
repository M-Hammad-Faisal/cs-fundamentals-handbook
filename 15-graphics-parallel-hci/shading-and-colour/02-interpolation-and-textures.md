# Shading Interpolation, Textures And Filtering

**Prerequisites:** [colour, gamma and lighting](01-colour-and-lighting.md). **You will learn:** flat, Gouraud and Phong shading, how barycentric weights spread values across a triangle, how textures are addressed, and why nearest, bilinear and mipmapped filtering look different.

## 1. In plain words

Models are made of triangles. We know things at the three corners (normals, colours, picture coordinates) but must colour every pixel inside. **Interpolation** fills in the middle. A **texture** is a picture wrapped onto the surface, and **filtering** decides what to do when its pixels (**texels**) do not line up with screen pixels.

Analogy: you know the temperature at three corners of a triangular room. A point near one corner should be mostly that corner's temperature.

## 2. Barycentric weights

Any point in a triangle is a weighted mix of its corners, with weights `w0 + w1 + w2 = 1`, none negative. Each weight is the area of the small triangle opposite that corner divided by the whole area.

```python
def edge(a, b, p):
    return (b[0] - a[0]) * (p[1] - a[1]) - (b[1] - a[1]) * (p[0] - a[0])

def barycentric(a, b, c, p):
    area = edge(a, b, c)
    return (edge(b, c, p) / area, edge(c, a, p) / area, edge(a, b, p) / area)

def mix(weights, values):
    return sum(w * v for w, v in zip(weights, values))

A, B, C = (0, 0), (8, 0), (0, 8)
w = barycentric(A, B, C, (2, 4))
print(w)
# (0.25, 0.25, 0.5)
print(mix(w, (100, 200, 40)))
# 95.0
```

A negative weight means the point is outside the triangle, which is also how a rasteriser tests coverage.

## 3. Flat, Gouraud and Phong shading

Three choices of **what to interpolate**:

| Method | Lighting computed | Interpolated | Look |
|---|---|---|---|
| Flat | once per triangle | nothing | faceted |
| Gouraud | at the 3 vertices | resulting colour | smooth, can miss or smear highlights |
| Phong interpolation | at every pixel | the normal | smooth, highlights kept, costs more |

Note the name clash: the **Phong reflection model** (the formula for highlights) and **Phong interpolation** (interpolating normals) are different ideas by the same author, and either can be used without the other.

A test case: a highlight that falls in the middle of a triangle. The three corner normals tilt outwards, as on a curved surface.

```python
import math

def dot(a, b): return sum(x * y for x, y in zip(a, b))
def normalise(a):
    length = math.sqrt(dot(a, a))
    return tuple(x / length for x in a)

LIGHT = (0.0, 0.0, 1.0)
normals = [normalise(n) for n in ((-0.7, -0.5, 1.0), (0.7, -0.5, 1.0), (0.0, 0.8, 1.0))]

def lit(n, shininess=40):
    d = max(0.0, dot(n, LIGHT))
    return 0.5 * d + 0.5 * d ** shininess

def flat():
    face = normalise(tuple(sum(n[k] for n in normals) / 3 for k in range(3)))
    return lambda w: lit(face)

def gouraud():
    corner = [lit(n) for n in normals]
    return lambda w: mix(w, corner)

def phong():
    def at(w):
        n = tuple(mix(w, [n[k] for n in normals]) for k in range(3))
        return lit(normalise(n))
    return at

centre = (1 / 3, 1 / 3, 1 / 3)
for name, method in (("flat", flat), ("gouraud", gouraud), ("phong", phong)):
    f = method()
    print(f"{name:8} corner={f((1, 0, 0)):.3f} centre={f(centre):.3f}")
# flat     corner=0.967 centre=0.967
# gouraud  corner=0.379 centre=0.383
# phong    corner=0.379 centre=0.967
```

Gouraud cannot produce a centre brighter than its brightest corner, so it loses the highlight completely. Draw all three:

```python
RAMP = " .:-=+*#%@"

def draw(shader, width=33, height=12):
    a, b, c = (1, height - 0.2), (width - 1, height - 0.2), (width / 2, 0.2)
    rows = []
    for j in range(height):
        row = ""
        for i in range(width):
            w = barycentric(a, b, c, (i + 0.5, j + 0.5))
            if min(w) < 0:
                row += " "
            else:
                v = min(1.0, shader(w))
                row += RAMP[1 + int(v * (len(RAMP) - 2) + 0.5)]
        rows.append(row.rstrip())
    return "\n".join(rows)

for name, method in (("flat", flat), ("gouraud", gouraud), ("phong", phong)):
    print(name)
    print(draw(method()))
# flat
#                 @
#                @@@
#              @@@@@@@
#             @@@@@@@@@
#            @@@@@@@@@@@
#          @@@@@@@@@@@@@@@
#         @@@@@@@@@@@@@@@@@
#        @@@@@@@@@@@@@@@@@@@
#      @@@@@@@@@@@@@@@@@@@@@@@
#     @@@@@@@@@@@@@@@@@@@@@@@@@
#    @@@@@@@@@@@@@@@@@@@@@@@@@@@
#  @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
# gouraud
#                 =
#                ===
#              =======
#             =========
#            ===========
#          ===============
#         =================
#        ===================
#      =======================
#     =========================
#    ===========================
#  ===============================
# phong
#                 =
#                ===
#              =+++++=
#             +++++++++
#            +++++++++++
#          +++****#****+++
#         ++**##%%%%%##**++
#        +++**#%%@@@%%#**+++
#      +++++**###%%%###**+++++
#     =+++++++*********+++++++=
#    ====+++++++++++++++++++====
#  ========+++++++++++++++========
```

Note that `normalise` after interpolating matters: the average of unit vectors is shorter than 1, which would darken the middle.

```python
raw = tuple(sum(n[k] for n in normals) / 3 for k in range(3))
print(round(math.sqrt(dot(raw, raw)), 3))
# 0.767
```

## 4. Texture coordinates

Each vertex carries `(u, v)` coordinates in the range 0 to 1, a position on the picture. They are interpolated like anything else, then used to look up a texel. Outside 0..1 a **wrap mode** applies: **repeat** (tile) or **clamp** (stick to the edge).

```python
def repeat(i, size): return i % size
def clamp_index(i, size): return max(0, min(size - 1, i))

print([repeat(i, 4) for i in range(-2, 7)])
# [2, 3, 0, 1, 2, 3, 0, 1, 2]
print([clamp_index(i, 4) for i in range(-2, 7)])
# [0, 0, 0, 1, 2, 3, 3, 3, 3]
```

**Perspective warning.** Interpolating `u` linearly in screen space is wrong under perspective, because equal screen steps are not equal steps on a surface receding from you. The fix is to interpolate `u/z` and `1/z`, then divide. Halfway across the screen on an edge running from depth 1 to depth 4:

```python
u0, z0, u1, z1, t = 0.0, 1.0, 1.0, 4.0, 0.5
affine = u0 + (u1 - u0) * t
u_over_z = u0 / z0 + (u1 / z1 - u0 / z0) * t
one_over_z = 1 / z0 + (1 / z1 - 1 / z0) * t
print(affine, round(u_over_z / one_over_z, 3))
# 0.5 0.2
```

The screen midpoint shows the texture at 0.2, not 0.5: the far part is squeezed.

## 5. Nearest and bilinear filtering

Texels are samples at the centres of little squares. **Nearest** takes the texel containing the point. **Bilinear** blends the four nearest texel centres. The values below are grey levels in **linear** light; with sRGB textures decode before blending.

```python
TEX = [[0.0, 1.0],
       [1.0, 0.0]]

def nearest(tex, u, v):
    h, w = len(tex), len(tex[0])
    return tex[clamp_index(int(v * h), h)][clamp_index(int(u * w), w)]

def bilinear(tex, u, v):
    h, w = len(tex), len(tex[0])
    x, y = u * w - 0.5, v * h - 0.5
    x0, y0 = math.floor(x), math.floor(y)
    fx, fy = x - x0, y - y0
    def at(i, j): return tex[clamp_index(j, h)][clamp_index(i, w)]
    top = at(x0, y0) * (1 - fx) + at(x0 + 1, y0) * fx
    bottom = at(x0, y0 + 1) * (1 - fx) + at(x0 + 1, y0 + 1) * fx
    return top * (1 - fy) + bottom * fy

for u in (0.25, 0.375, 0.5, 0.625, 0.75):
    print(u, nearest(TEX, u, 0.25), bilinear(TEX, u, 0.25))
# 0.25 0.0 0.0
# 0.375 0.0 0.25
# 0.5 1.0 0.5
# 0.625 1.0 0.75
# 0.75 1.0 1.0
```

Magnified, nearest gives hard blocks; bilinear gives a ramp:

```python
def sample_grid(filt, width=24, height=8):
    rows = []
    for j in range(height):
        row = "".join(RAMP[int(filt(TEX, (i + 0.5) / width, (j + 0.5) / height) * 9 + 0.5)]
                      for i in range(width))
        rows.append("|" + row + "|")
    return "\n".join(rows)

print(sample_grid(nearest))
# |            @@@@@@@@@@@@|
# |            @@@@@@@@@@@@|
# |            @@@@@@@@@@@@|
# |            @@@@@@@@@@@@|
# |@@@@@@@@@@@@            |
# |@@@@@@@@@@@@            |
# |@@@@@@@@@@@@            |
# |@@@@@@@@@@@@            |
print(sample_grid(bilinear))
# |       .:--=+**#%@@@@@@@|
# |       .:--=+**#%@@@@@@@|
# |.......:--==++**#%%%%%%%|
# |-------=====+++++*******|
# |*******+++++=====-------|
# |%%%%%%%#**++==--:.......|
# |@@@@@@@%#**+=--:.       |
# |@@@@@@@%#**+=--:.       |
```

## 6. Minification, aliasing and mipmaps

When a texture is far away, one screen pixel covers many texels. Sampling just one of them (or four) picks an almost arbitrary value, causing shimmering and false patterns (**aliasing**). Here is an 8 x 8 checkerboard sampled at only two positions per row:

```python
checker = [[float((i + j) % 2) for i in range(8)] for j in range(8)]

print([nearest(checker, (i + 0.5) / 2, 0.1) for i in range(2)])
# [0.0, 0.0]
print([bilinear(checker, (i + 0.5) / 2, 0.1) for i in range(2)])
# [0.5, 0.5]
```

Nearest reports pure black where the true average is grey. Bilinear happens to give grey here only because both samples fall exactly between texels; elsewhere it too can give misleading values. A **mipmap** precomputes smaller copies, each half the width and height, by averaging 2 x 2 blocks. At draw time choose the level whose texels are about one pixel in size: `level = log2(texels per pixel)`.

```python
def halve(tex):
    n = len(tex) // 2
    return [[(tex[2*j][2*i] + tex[2*j][2*i+1] + tex[2*j+1][2*i] + tex[2*j+1][2*i+1]) / 4
             for i in range(n)] for j in range(n)]

def mipmaps(tex):
    levels = [tex]
    while len(levels[-1]) > 1:
        levels.append(halve(levels[-1]))
    return levels

levels = mipmaps(checker)
print([len(level) for level in levels])
# [8, 4, 2, 1]
level = int(math.log2(len(checker) / 2))
print(level, nearest(levels[level], 0.25, 0.1))
# 2 0.5
extra = sum(len(l) ** 2 for l in levels[1:]) / len(checker) ** 2
print(round(extra, 3))
# 0.328
```

The whole chain costs about one third more memory. **Trilinear** filtering samples two neighbouring levels bilinearly and blends them, removing the visible jump between levels. **Anisotropic** filtering takes several samples along the long direction of a slanted footprint, such as a road seen at a low angle.

```python
def trilinear(levels, u, v, lod):
    lod = max(0.0, min(len(levels) - 1, lod))
    lo = int(lod)
    hi = min(lo + 1, len(levels) - 1)
    t = lod - lo
    return bilinear(levels[lo], u, v) * (1 - t) + bilinear(levels[hi], u, v) * t

for lod in (0.0, 0.5, 1.0):
    print(lod, trilinear(levels, 0.0625, 0.0625, lod))
# 0.0 0.0
# 0.5 0.25
# 1.0 0.5
```

## 7. What changes in real systems

On a GPU, interpolation and filtering are done by dedicated hardware. A **vertex shader** outputs values per corner and the **fragment shader** receives them interpolated, with perspective correction by default. Choosing where to compute lighting is the Gouraud or Phong choice. A sampler setting picks the filter (illustrative, not run here):

```glsl
in vec3 vNormal;
in vec2 vUV;
uniform sampler2D albedoMap;
out vec4 colour;
void main() {
    vec3 n = normalize(vNormal);
    colour = texture(albedoMap, vUV) * max(dot(n, lightDir), 0.0);
}
```

**Normal maps** are textures whose texels store small changes to the normal, adding surface detail without more triangles.

## 8. Common mistakes

- Forgetting to renormalise the interpolated normal.
- Smoothing normals across a hard edge (a cube becomes a soft blob). Duplicate the vertices with separate normals.
- Treating a normal map or other data texture as sRGB colour.
- Turning mipmaps off and then blaming shimmering on the model.
- Ignoring the half-texel offset in bilinear filtering, which shifts the image.
- Packing an atlas with no padding, so neighbouring images bleed into each other.

## 9. Two real-world examples (illustrative)

**Example 1: A pixel-art game.** The artist wants crisp square pixels, so sprites use nearest filtering at whole-number scales. Bilinear filtering would blur them.

**Example 2: A driving simulator's road.** Lane markings stretch towards the horizon. Without mipmaps they sparkle as the car moves; with mipmaps only they blur too early; anisotropic filtering keeps them sharper.

## 10. Practice

1. Find the barycentric weights of the centroid of `A, B, C`.
2. Can Gouraud shading ever show a highlight brighter than at every corner? Why?
3. With repeat wrapping, which texel column does `u = 1.3` hit in a texture 10 texels wide?
4. Compute `bilinear(TEX, 0.5, 0.5)` by hand, then check.
5. A 256 x 256 texture covers 32 x 32 screen pixels. Which mip level fits, and how large is it?
6. Change `draw` to show the interpolated `u` coordinate as brightness, using `u` values 0, 1, 0.5 at the corners.

<details>
<summary>Solutions</summary>

1. One third each.
   ```python
   print([round(x, 3) for x in barycentric(A, B, C, (8 / 3, 8 / 3))])
   # [0.333, 0.333, 0.333]
   ```
2. No. It only takes weighted averages of corner colours with non-negative weights.
3. `int(1.3 * 10) = 13`, and `13 % 10 = 3`.
4. It is the average of two zeros and two ones.
   ```python
   print(bilinear(TEX, 0.5, 0.5))
   # 0.5
   ```
5. 8 texels per pixel, so level `log2(8) = 3`, which is 32 x 32.
6. The shader is just the interpolation.
   ```python
   print(draw(lambda w: mix(w, (0.0, 1.0, 0.5)), height=6))
   #                 +
   #              ==+++**
   #           -====+++****#
   #        ----====+++****####
   #      ::----====+++****####%%
   #   .::::----====+++****####%%%%@
   ```

</details>

## 11. Check yourself

1. What do barycentric weights add up to?
2. What is interpolated in Gouraud shading, and in Phong interpolation?
3. Why does flat shading look faceted?
4. Why is perspective correction needed?
5. What does bilinear filtering blend?
6. What problem do mipmaps solve?
7. Roughly how much extra memory does a mipmap chain use?
8. What does trilinear filtering add?

<details>
<summary>Answers</summary>

1. One.
2. Colours; normals.
3. Every pixel of a triangle gets the same value, so edges between triangles show.
4. Equal steps on screen are not equal steps in depth.
5. The four nearest texel centres.
6. Aliasing when many texels fall in one pixel.
7. About one third.
8. A blend between two mip levels.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
