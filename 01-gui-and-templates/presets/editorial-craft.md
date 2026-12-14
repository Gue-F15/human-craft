# Preset: `editorial-craft` — Typographic & Studio Architecture

**Target Domain:** Design studios, long-form publications, portfolios, and brand showcases governed by print-derived grid discipline.

---

## Design Token Specification

```css
:root {
  --bg-base: #f4f1ea;
  --bg-ink: #141413;
  --border-rule: #d6d0c4;

  --text-primary: #141413;
  --text-muted: #5c5852;
  --accent: #b91c1c;

  --radius: 0px;
  --font-display: "Instrument Serif", "Amiri", Georgia, serif;
  --font-body: "IBM Plex Sans", "IBM Plex Sans Arabic", sans-serif;
}
```

## Structural Invariants
- **Grid Rules:** Full-bleed `1px` horizontal and vertical hairline rules (`border-top`, `border-bottom`) partitioning content sections.
- **Asymmetric Proportions:** Offset column ratios (`4:8` or `3:9`) replacing globally centered layouts.
- **Surface Continuity:** Content sits directly on the primary canvas; boxed card containers are excluded.
- **Scale Contrast:** High-contrast serif display typography paired with uppercase monospace index metadata (`01 / INDEX`).
