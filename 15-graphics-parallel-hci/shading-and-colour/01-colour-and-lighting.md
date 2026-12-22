# Colour, Gamma And Lighting

**Prerequisites:** [Part 15 overview](../README.md), [computer architecture](../../00-foundations/computer-architecture/README.md) (helpful). You need basic vector arithmetic; this lesson defines every operation it uses. **You will learn:** how a pixel stores colour, why the stored numbers are not light amounts, what a surface normal is, and how the Lambert, Phong and Blinn-Phong models decide how bright a point looks.

## 1. In plain words

A screen is a grid of tiny lamps. Each pixel has three of them: red, green and blue. A program chooses how strongly each lamp glows. **Shading** is the calculation that chooses those strengths for a point on a surface, from three things: the colour of the surface, where the light is, and where the viewer is.

Analogy: shine a torch on a table. Held straight above, it makes a small bright circle. Tilted, the same light is smeared over a longer oval, so each part of the table receives less. That one observation is most of diffuse lighting.

## 2. RGB colour

A common format stores each channel in one byte, an integer from 0 to 255. Three bytes give 256 x 256 x 256 combinations. Mixing is **additive**: red plus green light looks yellow, all three at full strength look white.

```python
def to_hex(rgb):
    return "#" + "".join(f"{c:02x}" for c in rgb)

print(256 ** 3)
# 16777216
print(to_hex((255, 255, 0)), to_hex((255, 255, 255)), to_hex((0, 128, 128)))
# #ffff00 #ffffff #008080
```

Maths is easier with floats from 0.0 to 1.0, so renderers convert bytes to floats on input and back to bytes on output. A value above 1.0 cannot be shown, so it must be **clamped** (cut off) or compressed (**tone mapping**).

```python
def clamp01(x):
    return max(0.0, min(1.0, x))

def to_byte(x):
    return int(clamp01(x) * 255 + 0.5)

print([to_byte(x) for x in (-0.2, 0.0, 0.5, 1.0, 1.7)])
# [0, 0, 128, 255, 255]
```

## 3. Gamma and sRGB

The byte 128 is **not** half the light of byte 255. Common image files and screens use the **sRGB** encoding, in which stored values are spread out so that more of the 256 codes go to dark shades, where human vision notices small differences most. The word **linear** means "proportional to the physical amount of light". The encoding curve is often loosely called **gamma**, after the exponent in `light = value ** gamma` (about 2.2).

The sRGB curve has a short straight part near black and a power curve above it:

```python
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
print(round(linear_to_srgb(0.5) * 255))
# 188
```

So byte 128 emits only about 22% of the light of white, and half the light is stored as byte 188.

**The rule:** decode to linear, do all arithmetic (lighting, blending, averaging, filtering), then encode once at the end. Averaging black and white shows why:

```python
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
```

The naive mix of black and white gives byte 128, which is too dark: a screen showing alternating black and white pixels emits half the light of white, and that matches byte 188, not 128.

## 4. Vectors and surface normals

A vector is three numbers `(x, y, z)`. Lighting needs only a few operations.

```python
import math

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
```

The **dot product** of two unit vectors (length 1) is the cosine of the angle between them: 1 when they point the same way, 0 at right angles, negative when more than 90 degrees apart.

The **normal** is the unit vector pointing straight out of a surface. For a triangle, take the cross product of two edges and normalise it. The order of the corners (the **winding**) decides which side is "out": here counter-clockwise, seen from the front, faces the viewer.

```python
def triangle_normal(p0, p1, p2):
    return normalise(cross(sub(p1, p0), sub(p2, p0)))

a, b, c = (0, 0, 0), (1, 0, 0), (0, 1, 0)
print(show(triangle_normal(a, b, c)))
# (0.0, 0.0, 1.0)
print(show(triangle_normal(a, c, b)))
# (0.0, 0.0, -1.0)
```

For a sphere no edges are needed: the normal at point `p` is `normalise(p - centre)`.

**Scaling trap.** If a model is stretched unevenly, its normals must not be stretched the same way; they need the inverse scale (in general the inverse transpose of the matrix). Take a 45 degree slope and stretch it 4 times along x:

```python
tangent, normal = (1, 1, 0), (-1, 1, 0)
S = (4, 1, 1)
def scale(v, s): return (v[0] * s[0], v[1] * s[1], v[2] * s[2])

new_tangent = scale(tangent, S)
print(dot(new_tangent, scale(normal, S)))
# -15
print(dot(new_tangent, scale(normal, (1 / 4, 1, 1))))
# 0.0
```

A normal must stay at right angles to the surface (dot product 0). Only the inverse scale keeps it so.

## 5. Lambert: diffuse light

A matte surface (chalk, unglazed clay) scatters light in all directions, so its brightness does not depend on where you stand. It depends on the angle between the normal `n` and the direction to the light `l`:

`diffuse = albedo * light_intensity * max(0, dot(n, l))`

**Albedo** is the fraction of light the surface reflects, per colour channel. `max(0, ...)` stops a light behind the surface from giving negative brightness.

```python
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
```

## 6. Phong and Blinn-Phong: highlights

Shiny surfaces also show a **specular** highlight, a bright spot where the light mirrors towards the eye. Let `v` be the direction from the surface point to the viewer.

- **Phong reflection model:** reflect `l` about `n` to get `r = 2 * dot(n, l) * n - l`, then use `max(0, dot(r, v)) ** shininess`.
- **Blinn-Phong:** take the **half vector** `h = normalise(l + v)` and use `max(0, dot(n, h)) ** shininess`.

A larger `shininess` gives a smaller, sharper highlight. These are cheap approximations, not physical laws. The two models need different exponents to look alike.

```python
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
```

With the light 45 degrees to one side, both peak when the viewer is 45 degrees to the other side. For the same exponent Blinn-Phong falls off more slowly.

## 7. Putting it together: a shaded sphere

A full local model adds three parts: **ambient** (a small constant standing in for all the bounced light we do not simulate), diffuse and specular. The program below looks straight at a unit sphere, computes each pixel in linear light, encodes to sRGB and picks a character by brightness. Characters are roughly twice as tall as wide, so the grid has twice as many columns as rows.

```python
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

print(render_sphere((-1, 1, 1)))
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
```

The bright spot is up and to the left, where the light is, and the lower right fades to the ambient level. Now move the light behind and to the right:

```python
print(render_sphere((1, 0.2, -0.3)))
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

Only a thin crescent is lit. Each pixel here was computed independently of the others, which is why this work suits a GPU. In a shader language the diffuse line looks like this (illustrative, not run here):

```glsl
float diffuse = max(dot(normalize(vNormal), lightDir), 0.0);
vec3 colour = albedo * (ambient + diffuse) + specularColour * spec;
```

## 8. What changes in real systems

| Toy version | Real renderers |
|---|---|
| One white light | Many lights, each with colour and distance falloff (about `1 / d**2` for a point light) |
| Blinn-Phong | Often "physically based" models with roughness and metalness, which try to conserve energy |
| Constant ambient | Environment maps, ambient occlusion, or global illumination |
| Clamp at 1.0 | Render in high dynamic range, then tone map, then encode |
| Manual sRGB conversion | GPU sRGB texture and framebuffer formats convert in hardware when you ask for them |

## 9. Common mistakes

- Doing lighting arithmetic on sRGB bytes, which gives harsh, muddy results.
- Encoding twice (washed out) or not at all (too dark).
- Forgetting to normalise a normal after interpolating or transforming it.
- Leaving out `max(0, ...)`, so back-facing lights subtract brightness.
- Using the direction *from* the light where the formula wants the direction *to* the light.
- Treating albedo as light: an albedo above 1 reflects more than arrives.

## 10. Two real-world examples (illustrative)

**Example 1: A product viewer in an online shop.** A customer rotates a 3D model of a mug. The glaze gets a sharp highlight (high shininess), the unglazed base gets almost none. If the textures are read as linear when they are really sRGB, the colours no longer match the product photograph.

**Example 2: Thumbnail generation.** A service shrinks photographs by averaging blocks of pixels. Averaging the stored bytes darkens fine light-and-dark detail, such as a starry sky or thin white lines. Converting to linear before averaging keeps the brightness right.

## 11. Practice

1. What byte is stored for a linear light value of 0.25? Estimate first, then compute.
2. A surface has albedo 0.8 and the light makes a 60 degree angle with the normal. With intensity 1, what is the linear diffuse value?
3. Find the unit normal of the triangle `(0,0,0)`, `(0,0,1)`, `(1,0,0)`. Which way does it face?
4. Add distance falloff: write `point_light(n, p, light_pos, power)` returning `power * lambert / d**2`. Compare distances 1 and 2.
5. Why can a Phong highlight vanish abruptly on low-shininess surfaces while Blinn-Phong does not? Consider `dot(r, v)` when it is negative.
6. A colour is `(200, 100, 50)` in sRGB. Halve its **light** and give the new bytes.

<details>
<summary>Solutions</summary>

1. Byte 137, well above the naive 64.
   ```python
   print(round(linear_to_srgb(0.25) * 255))
   # 137
   ```
2. `0.8 * cos(60) = 0.4`.
3. It faces up, along +y.
   ```python
   print(show(triangle_normal((0, 0, 0), (0, 0, 1), (1, 0, 0))))
   # (0.0, 1.0, 0.0)
   ```
4. Doubling the distance quarters the result.
   ```python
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
   ```python
   print([round(linear_to_srgb(srgb_to_linear(c / 255) / 2) * 255) for c in (200, 100, 50)])
   # [146, 71, 34]
   ```

</details>

## 12. Check yourself

1. Why does sRGB give more codes to dark shades?
2. In which space should colours be added?
3. What does the dot product of two unit vectors tell you?
4. Why does a cross product give a triangle's normal, and what decides its direction?
5. Does Lambert brightness change when the camera moves?
6. What does a larger shininess exponent do?
7. What is the half vector?
8. What is the ambient term standing in for?

<details>
<summary>Answers</summary>

1. Human vision notices small differences in dark shades more than in bright ones, so the codes are better spent there.
2. Linear light.
3. The cosine of the angle between them.
4. The result is at right angles to both edges, hence to the triangle; the order of the corners decides which of the two sides it points to.
5. No. Only the normal and light direction matter (specular does change).
6. Makes the highlight smaller and sharper.
7. The unit vector halfway between the light and view directions.
8. Indirect light that has bounced off other surfaces.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
