# 04 — Optical Image Synthesis Specification

Synthetic image generation defaults toward glossy, hyper-symmetrical CGI artifacts ("plastic skin", artificial bokeh, teal-orange saturation) when prompted with generic quality descriptors. This specification enforces physical optical and environmental anchoring.

---

## 1. Excluded Quality-Spam Tokens

The following tokens bias diffusion and autoregressive image models toward synthetic CGI defaults and are excluded from prompt construction:
- `photorealistic`, `hyperrealistic`, `ultra realistic`, `8k`, `4k`, `UHD`
- `masterpiece`, `best quality`, `trending on artstation`, `unreal engine 5`, `octane render`
- `cinematic lighting`, `flawless`, `perfect symmetry`

---

## 2. Four-Anchor Prompt Architecture

Prompts must define **capture physics and medium characteristics** rather than abstract quality adjectives:

1. **Capture Medium / Optical Hardware:**
   - *Photography:* Specific sensor, focal length, aperture, and film emulsion (e.g., `Shot on Leica M11-P, 35mm Summilux f/1.4`, `Kodak Portra 400 35mm film scan`, `Ilford HP5 Plus 400`, `Fujifilm X-Pro3, 23mm f/2`).
   - *Illustration / Print:* Physical substrate and ink process (e.g., `Risograph print on uncoated paper`, `Technical ink illustration on drafting vellum`).
2. **Environmental Illumination Physics:**
   - Replace generic `"studio lighting"` with directional, mixed, or imperfect light sources (e.g., `Mixed overcast window light and warm indoor tungsten bulb`, `Harsh midday sun casting hard shadows`, `Direct on-camera flash`).
3. **Micro-Surface Entropy (Anti-Plastic Anchor):**
   - *Subjects:* `Natural skin texture with visible pores, fine lines, minor blemishes, stray hairs, unretouched`.
   - *Scenes:* `Subtle organic film grain, slight motion blur on moving subjects, minor lens chromatic aberration, lived-in environmental clutter`.
4. **Framing & Composition:**
   - `Documentary-style candid frame`, `Slightly off-center composition`, `Eye-level handheld perspective`, `Unposed natural expression`.

---

## 3. Standard Negative Prompt Exclusion Set

```text
3d render, CGI, digital painting, airbrushed skin, plastic skin, porcelain skin, uncanny valley, flawless symmetry, stock photo, neon teal and orange, oversaturated HDR, unreal engine, octane render, overly smooth gradients, artificial bokeh, watermark, signature
```
