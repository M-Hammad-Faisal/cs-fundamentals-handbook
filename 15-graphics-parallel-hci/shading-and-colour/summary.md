# Shading And Colour: One-Page Summary

## Key facts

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

## Pitfalls

- Doing lighting arithmetic on sRGB bytes, which gives harsh, muddy results.
- Encoding twice (washed out) or not at all (too dark).
- Forgetting to normalise a normal after interpolating or transforming it.
- Forgetting to renormalise the interpolated normal.
- Smoothing normals across a hard edge (a cube becomes a soft blob). Duplicate the vertices with separate normals.
- Treating a normal map or other data texture as sRGB colour.

## Self-check

- **Why does sRGB give more codes to dark shades?** Human vision notices small differences in dark shades more than in bright ones, so the codes are better spent there.
- **In which space should colours be added?** Linear light.
- **What does the dot product of two unit vectors tell you?** The cosine of the angle between them.
- **Why does a cross product give a triangle's normal, and what decides its direction?** The result is at right angles to both edges, hence to the triangle; the order of the corners decides which of the two sides it points to.
- **Does Lambert brightness change when the camera moves?** No. Only the normal and light direction matter (specular does change).
- **What does a larger shininess exponent do?** Makes the highlight smaller and sharper.
- **What do barycentric weights add up to?** One.
- **What is interpolated in Gouraud shading, and in Phong interpolation?** Colours; normals.
- **Why does flat shading look faceted?** Every pixel of a triangle gets the same value, so edges between triangles show.
- **Why is perspective correction needed?** Equal steps on screen are not equal steps in depth.
- **What does bilinear filtering blend?** The four nearest texel centres.
- **What problem do mipmaps solve?** Aliasing when many texels fall in one pixel.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Colour, Gamma And Lighting](01-colour-and-lighting.md) · [Shading Interpolation, Textures And Filtering](02-interpolation-and-textures.md)
