# Shading And Colour

Geometry decides **which** surface a pixel sees; shading decides **what colour** that pixel gets. This topic covers how colour is stored, how light on a surface is estimated, and how pictures are wrapped onto models.

## Detailed lessons

- [Colour, gamma and lighting](01-colour-and-lighting.md): RGB, sRGB, normals, Lambert, Phong and Blinn-Phong, with a shaded sphere in text
- [Shading interpolation, textures and filtering](02-interpolation-and-textures.md): flat, Gouraud and Phong shading, barycentric weights, bilinear filtering and mipmaps

The rest of this page is the concept overview and quick reference.

## 1. The idea

Imagine painting a model house. For every small patch you ask: what colour is the paint, how directly does the lamp hit it, and does it glint from where I am standing? A renderer asks the same three questions for millions of pixels, many times a second.

| Question | Input | Typical name |
|---|---|---|
| What colour is the surface? | a constant or a texture | albedo (base colour) |
| How directly does light hit it? | normal and light direction | diffuse |
| Does it glint towards me? | normal, light and view directions | specular |
| What about bounced light? | a constant in simple models | ambient |

Each pixel can be worked out independently of the others, which is why graphics processors have so many parallel units.

## 2. Colour is three numbers

A colour is usually an amount of red, green and blue, mixed additively. Files often use one byte per channel (0 to 255); calculations use floats (0.0 to 1.0).

| Colour | Bytes |
|---|---|
| black | (0, 0, 0) |
| white | (255, 255, 255) |
| yellow | (255, 255, 0) |

## 3. Stored values are not light amounts

The **sRGB** encoding spends more codes on dark shades because eyes notice small differences there. So byte 128 is about 22% of the light of white, not 50%.

```python
def srgb_to_linear(v):
    return v / 12.92 if v <= 0.04045 else ((v + 0.055) / 1.055) ** 2.4

def linear_to_srgb(x):
    return x * 12.92 if x <= 0.0031308 else 1.055 * x ** (1 / 2.4) - 0.055

print(round(srgb_to_linear(128 / 255), 3), round(linear_to_srgb(0.5) * 255))
# 0.216 188
```

Rule: **decode, calculate in linear light, encode once.**

## 4. Normals and the diffuse term

The **normal** is a unit vector pointing straight out of the surface. The **dot product** of the normal and the direction to the light is the cosine of the angle between them, which is exactly how much the light is spread out over the surface (**Lambert's cosine law**).

```python
import math

def lambert(angle_degrees):
    return max(0.0, math.cos(math.radians(angle_degrees)))

print([round(lambert(a), 2) for a in (0, 45, 60, 90, 135)])
# [1.0, 0.71, 0.5, 0.0, 0.0]
```

## 5. Highlights

| Model | Formula for the highlight | Note |
|---|---|---|
| Phong | `max(0, dot(r, v)) ** s`, with `r` the mirrored light direction | the classic version |
| Blinn-Phong | `max(0, dot(n, h)) ** s`, with `h` halfway between `l` and `v` | broader for the same `s` |

A bigger exponent `s` means a tighter, sharper spot. Both are approximations; physically based models are the usual choice where realism matters.

## 6. Where to calculate

| Method | Light computed | Result |
|---|---|---|
| Flat | per triangle | facets visible |
| Gouraud | per vertex, then colours blended | smooth, can lose highlights |
| Phong interpolation | per pixel, from blended normals | best of the three, most work |

The blending uses **barycentric weights**: three non-negative numbers adding to 1 that say how close a pixel is to each corner.

## 7. Textures and filtering

A **texture** is an image addressed by coordinates `(u, v)` from 0 to 1.

| Filter | What it does | Weakness |
|---|---|---|
| Nearest | takes one texel | blocky, shimmers |
| Bilinear | blends 4 texels | blurry when magnified, still aliases when far |
| Mipmap | pre-shrunk copies, pick by distance | can blur slanted surfaces |
| Trilinear | blends two mip levels | same blur, no visible level jumps |
| Anisotropic | several samples along the slant | more work |

## 8. A worked example: one pixel

A surface has linear albedo `(0.8, 0.2, 0.2)`, a reddish paint. A white light arrives at 60 degrees to the normal, and a small ambient value of 0.05 stands in for bounced light. Ignore highlights.

1. Lambert factor: `cos(60) = 0.5`.
2. Linear colour per channel: `albedo * (0.05 + 0.5)`.
3. Encode each channel to sRGB and scale to a byte.

```python
albedo = (0.8, 0.2, 0.2)
linear = [a * (0.05 + 0.5) for a in albedo]
print([round(x, 3) for x in linear])
# [0.44, 0.11, 0.11]
print([round(linear_to_srgb(x) * 255) for x in linear])
# [177, 93, 93]
print([round(x * 255) for x in linear])
# [112, 28, 28]
```

The last line shows what you get if you forget to encode: a much darker colour.

## 9. Transparency in one line

A fourth number, **alpha**, says how much of a new colour covers what is already there: `result = alpha * front + (1 - alpha) * back`, again computed in linear light. Alpha itself is a coverage fraction, not a colour, so it is not sRGB encoded.

```python
front, back, alpha = 1.0, 0.0, 0.25
mixed = alpha * front + (1 - alpha) * back
print(mixed, round(linear_to_srgb(mixed) * 255))
# 0.25 137
```

## 10. Common mistakes

- Adding or averaging sRGB bytes directly.
- Not renormalising a normal after blending or transforming it.
- Forgetting `max(0, ...)`, so lights behind a surface subtract colour.
- Reading a normal map as if it were a colour image.
- Confusing the Phong **reflection model** with Phong **interpolation**.

## 11. Where this appears

Games and film renderers, product viewers on the web, map and CAD programs, photo editing (resizing and blending should respect linear light), and font and icon rendering, where blending edges in the wrong space changes how thick text looks.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|---|---|
| How is a pixel colour stored? | Commonly red, green and blue, one byte each |
| Is byte 128 half brightness? | No: about 22% of the light of white in sRGB |
| Where should lighting maths happen? | In linear light; encode to sRGB at the end |
| What is a surface normal? | Unit vector at right angles to the surface |
| Lambert diffuse formula? | `albedo * light * max(0, dot(n, l))` |
| Phong versus Blinn-Phong? | Mirrored ray `r` with `v`, versus half vector `h` with `n` |
| Flat, Gouraud, Phong shading? | Light per triangle, per vertex, per pixel |
| What is bilinear filtering? | Weighted blend of the four nearest texels |
| Why mipmaps? | Reduce aliasing for distant textures, about one third more memory |

## Sources

- [sRGB](https://en.wikipedia.org/wiki/SRGB): the transfer function and its constants
- [Lambert's cosine law](https://en.wikipedia.org/wiki/Lambert%27s_cosine_law): diffuse surfaces
- [Phong reflection model](https://en.wikipedia.org/wiki/Phong_reflection_model): an empirical highlight model
- [Blinn-Phong reflection model](https://en.wikipedia.org/wiki/Blinn%E2%80%93Phong_reflection_model): the half vector
- [Gouraud shading](https://en.wikipedia.org/wiki/Gouraud_shading): per-vertex lighting and lost highlights
- [Phong shading](https://en.wikipedia.org/wiki/Phong_shading): interpolating normals
- [Normal (geometry)](https://en.wikipedia.org/wiki/Normal_(geometry)): the inverse transpose rule
- [Inverse-square law](https://en.wikipedia.org/wiki/Inverse-square_law): distance falloff
- [Tone mapping](https://en.wikipedia.org/wiki/Tone_mapping): fitting high dynamic range into a display
- [Mipmap](https://en.wikipedia.org/wiki/Mipmap): mip chains and one third extra memory
- [Trilinear filtering](https://en.wikipedia.org/wiki/Trilinear_filtering): blending two mip levels
- [Anisotropic filtering](https://en.wikipedia.org/wiki/Anisotropic_filtering): several samples for slanted surfaces
- [Normal mapping](https://en.wikipedia.org/wiki/Normal_mapping): normal maps
- [LearnOpenGL: gamma correction](https://learnopengl.com/Advanced-Lighting/Gamma-Correction): lighting in linear space

Back to the [part overview](../README.md).
