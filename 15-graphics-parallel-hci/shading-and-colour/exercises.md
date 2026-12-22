# Shading And Colour: Exercises

These problems go with the [Shading And Colour lesson](README.md). Try each one before opening its solution.

## Problems

### Colour, Gamma And Lighting

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math

def to_hex(rgb):
    return "#" + "".join(f"{c:02x}" for c in rgb)

# 16777216
# #ffff00 #ffffff #008080

def clamp01(x):
    return max(0.0, min(1.0, x))

def to_byte(x):
    return int(clamp01(x) * 255 + 0.5)

# [0, 0, 128, 255, 255]

def srgb_to_linear(v):
    """v is an sRGB-encoded value in 0..1; returns linear light in 0..1."""
    return v / 12.92 if v <= 0.04045 else ((v + 0.055) / 1.055) ** 2.4

def linear_to_srgb(x):
    return x * 12.92 if x <= 0.0031308 else 1.055 * x ** (1 / 2.4) - 0.055

for byte in (0, 10, 64, 128, 188, 255):
    print(byte, round(srgb_to_linear(byte / 255), 3))
# 0 0.0
# 10 0.003
# 64 0.051
# 128 0.216
# 188 0.503
# 255 1.0
# 188

def blend_naive(a, b, t):
    return round(a + (b - a) * t)

def blend_linear(a, b, t):
    la, lb = srgb_to_linear(a / 255), srgb_to_linear(b / 255)
    return round(linear_to_srgb(la + (lb - la) * t) * 255)

for t in (0.25, 0.5, 0.75):
    print(t, blend_naive(0, 255, t), blend_linear(0, 255, t))
# 0.25 64 137
# 0.5 128 188
# 0.75 191 225

def add(a, b): return (a[0] + b[0], a[1] + b[1], a[2] + b[2])
def sub(a, b): return (a[0] - b[0], a[1] - b[1], a[2] - b[2])
def mul(a, s): return (a[0] * s, a[1] * s, a[2] * s)
def dot(a, b): return a[0] * b[0] + a[1] * b[1] + a[2] * b[2]
def cross(a, b):
    return (a[1] * b[2] - a[2] * b[1], a[2] * b[0] - a[0] * b[2], a[0] * b[1] - a[1] * b[0])
def normalise(a):
    length = math.sqrt(dot(a, a))
    return (a[0] / length, a[1] / length, a[2] / length)
def show(v, places=3): return tuple(round(c, places) + 0.0 for c in v)

def triangle_normal(p0, p1, p2):
    return normalise(cross(sub(p1, p0), sub(p2, p0)))

a, b, c = (0, 0, 0), (1, 0, 0), (0, 1, 0)
# (0.0, 0.0, 1.0)
# (0.0, 0.0, -1.0)

tangent, normal = (1, 1, 0), (-1, 1, 0)
S = (4, 1, 1)
def scale(v, s): return (v[0] * s[0], v[1] * s[1], v[2] * s[2])

new_tangent = scale(tangent, S)
# -15
# 0.0

def lambert(n, l):
    return max(0.0, dot(n, l))

n = (0.0, 1.0, 0.0)
for degrees in (0, 30, 60, 85, 90, 120):
    l = (math.sin(math.radians(degrees)), math.cos(math.radians(degrees)), 0.0)
    print(degrees, round(lambert(n, l), 3))
# 0 1.0
# 30 0.866
# 60 0.5
# 85 0.087
# 90 0.0
# 120 0.0

def phong_spec(n, l, v, shininess):
    r = sub(mul(n, 2 * dot(n, l)), l)
    return max(0.0, dot(r, v)) ** shininess if dot(n, l) > 0 else 0.0

def blinn_spec(n, l, v, shininess):
    h = normalise(add(l, v))
    return max(0.0, dot(n, h)) ** shininess if dot(n, l) > 0 else 0.0

n = (0.0, 1.0, 0.0)
l = normalise((-1.0, 1.0, 0.0))
for degrees in (45, 35, 25, 0):
    v = (math.sin(math.radians(degrees)), math.cos(math.radians(degrees)), 0.0)
    print(degrees, round(phong_spec(n, l, v, 20), 3), round(blinn_spec(n, l, v, 20), 3))
# 45 1.0 1.0
# 35 0.736 0.927
# 25 0.288 0.736
# 0 0.001 0.205

RAMP = " .:-=+*#%@"

def shade_point(n, l, v, albedo=0.6, ambient=0.03, ks=0.4, shininess=30):
    return ambient + albedo * lambert(n, l) + ks * blinn_spec(n, l, v, shininess)

def render_sphere(light, width=32, height=16, encode=True):
    l, v = normalise(light), (0.0, 0.0, 1.0)
    rows = []
    for j in range(height):
        y = 1 - 2 * (j + 0.5) / height
        row = ""
        for i in range(width):
            x = 2 * (i + 0.5) / width - 1
            if x * x + y * y > 1:
                row += " "
                continue
            n = (x, y, math.sqrt(1 - x * x - y * y))
            value = clamp01(shade_point(n, l, v))
            if encode:
                value = linear_to_srgb(value)
            row += RAMP[1 + int(value * (len(RAMP) - 2) + 0.5)]
        rows.append(row.rstrip())
    return "\n".join(rows)

#           ########***+
#        ############****++
#     ###%%%%#########****++=-
#    ##%%%%%%%%%#####*****+++=-
#   ###%%%%@@@%%%####*****+++=--
#  ####%%%%@@@@%%###*****+++==---
# ######%%%%%%%%###*****+++==-----
# #########%%#####*****+++===-----
# *############******++++===------
# **#######********+++++==--------
#  **************+++++==---------
#   *********++++++===----------
#    +++++++++++====-----------
#     -=========--------------
#        ------------------
#           ------------

#           ------==+++*
#        -----------==++***
#     ---------------==++****#
#    ----------------==+++***##
#   ------------------==++**####
#  --------------------==+**##%%#
# ---------------------==+**#%%%%#
# ----------------------=++*##%%%#
# ----------------------==+**#####
# ----------------------==++***###
#  ----------------------=+++***#
#   ---------------------==++***
#    --------------------==++**
#     ------------------==+++*
#        ---------------==+
#           -----------=
```

</details>

1. What byte is stored for a linear light value of 0.25? Estimate first, then compute.
2. A surface has albedo 0.8 and the light makes a 60 degree angle with the normal. With intensity 1, what is the linear diffuse value?
3. Find the unit normal of the triangle `(0,0,0)`, `(0,0,1)`, `(1,0,0)`. Which way does it face?
4. Add distance falloff: write `point_light(n, p, light_pos, power)` returning `power * lambert / d**2`. Compare distances 1 and 2.
5. Why can a Phong highlight vanish abruptly on low-shininess surfaces while Blinn-Phong does not? Consider `dot(r, v)` when it is negative.
6. A colour is `(200, 100, 50)` in sRGB. Halve its **light** and give the new bytes.

<details>
<summary>Solutions</summary>

1. Byte 137, well above the naive 64.
   ```python no-run
   print(round(linear_to_srgb(0.25) * 255))
   # 137
   ```
2. `0.8 * cos(60) = 0.4`.
3. It faces up, along +y.
   ```python no-run
   print(show(triangle_normal((0, 0, 0), (0, 0, 1), (1, 0, 0))))
   # (0.0, 1.0, 0.0)
   ```
4. Doubling the distance quarters the result.
   ```python no-run
   def point_light(n, p, light_pos, power):
       to_light = sub(light_pos, p)
       d2 = dot(to_light, to_light)
       return power * lambert(n, normalise(to_light)) / d2

   up, origin = (0, 1, 0), (0, 0, 0)
   print(point_light(up, origin, (0, 1, 0), 1.0), point_light(up, origin, (0, 2, 0), 1.0))
   # 1.0 0.25
   ```
5. When the angle between `r` and `v` exceeds 90 degrees the clamp makes the term 0, so with a broad lobe there is a visible edge. The angle between `n` and `h` stays at or below 90 degrees when both `l` and `v` are above the surface.
6. Decode, halve, encode.
   ```python no-run
   print([round(linear_to_srgb(srgb_to_linear(c / 255) / 2) * 255) for c in (200, 100, 50)])
   # [146, 71, 34]
   ```

</details>

### Shading Interpolation, Textures And Filtering

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math

def edge(a, b, p):
    return (b[0] - a[0]) * (p[1] - a[1]) - (b[1] - a[1]) * (p[0] - a[0])

def barycentric(a, b, c, p):
    area = edge(a, b, c)
    return (edge(b, c, p) / area, edge(c, a, p) / area, edge(a, b, p) / area)

def mix(weights, values):
    return sum(w * v for w, v in zip(weights, values))

A, B, C = (0, 0), (8, 0), (0, 8)
w = barycentric(A, B, C, (2, 4))
# (0.25, 0.25, 0.5)
# 95.0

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

raw = tuple(sum(n[k] for n in normals) / 3 for k in range(3))
# 0.767

def repeat(i, size): return i % size
def clamp_index(i, size): return max(0, min(size - 1, i))

# [2, 3, 0, 1, 2, 3, 0, 1, 2]
# [0, 0, 0, 1, 2, 3, 3, 3, 3]

u0, z0, u1, z1, t = 0.0, 1.0, 1.0, 4.0, 0.5
affine = u0 + (u1 - u0) * t
u_over_z = u0 / z0 + (u1 / z1 - u0 / z0) * t
one_over_z = 1 / z0 + (1 / z1 - 1 / z0) * t
# 0.5 0.2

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

def sample_grid(filt, width=24, height=8):
    rows = []
    for j in range(height):
        row = "".join(RAMP[int(filt(TEX, (i + 0.5) / width, (j + 0.5) / height) * 9 + 0.5)]
                      for i in range(width))
        rows.append("|" + row + "|")
    return "\n".join(rows)

# |            @@@@@@@@@@@@|
# |            @@@@@@@@@@@@|
# |            @@@@@@@@@@@@|
# |            @@@@@@@@@@@@|
# |@@@@@@@@@@@@            |
# |@@@@@@@@@@@@            |
# |@@@@@@@@@@@@            |
# |@@@@@@@@@@@@            |
# |       .:--=+**#%@@@@@@@|
# |       .:--=+**#%@@@@@@@|
# |.......:--==++**#%%%%%%%|
# |-------=====+++++*******|
# |*******+++++=====-------|
# |%%%%%%%#**++==--:.......|
# |@@@@@@@%#**+=--:.       |
# |@@@@@@@%#**+=--:.       |

checker = [[float((i + j) % 2) for i in range(8)] for j in range(8)]

# [0.0, 0.0]
# [0.5, 0.5]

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
# [8, 4, 2, 1]
level = int(math.log2(len(checker) / 2))
# 2 0.5
extra = sum(len(l) ** 2 for l in levels[1:]) / len(checker) ** 2
# 0.328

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

</details>

1. Find the barycentric weights of the centroid of `A, B, C`.
2. Can Gouraud shading ever show a highlight brighter than at every corner? Why?
3. With repeat wrapping, which texel column does `u = 1.3` hit in a texture 10 texels wide?
4. Compute `bilinear(TEX, 0.5, 0.5)` by hand, then check.
5. A 256 x 256 texture covers 32 x 32 screen pixels. Which mip level fits, and how large is it?
6. Change `draw` to show the interpolated `u` coordinate as brightness, using `u` values 0, 1, 0.5 at the corners.

<details>
<summary>Solutions</summary>

1. One third each.
   ```python no-run
   print([round(x, 3) for x in barycentric(A, B, C, (8 / 3, 8 / 3))])
   # [0.333, 0.333, 0.333]
   ```
2. No. It only takes weighted averages of corner colours with non-negative weights.
3. `int(1.3 * 10) = 13`, and `13 % 10 = 3`.
4. It is the average of two zeros and two ones.
   ```python no-run
   print(bilinear(TEX, 0.5, 0.5))
   # 0.5
   ```
5. 8 texels per pixel, so level `log2(8) = 3`, which is 32 x 32.
6. The shader is just the interpolation.
   ```python no-run
   print(draw(lambda w: mix(w, (0.0, 1.0, 0.5)), height=6))
   #                 +
   #              ==+++**
   #           -====+++****#
   #        ----====+++****####
   #      ::----====+++****####%%
   #   .::::----====+++****####%%%%@
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Colour, Gamma And Lighting](01-colour-and-lighting.md) · [Shading Interpolation, Textures And Filtering](02-interpolation-and-textures.md)
