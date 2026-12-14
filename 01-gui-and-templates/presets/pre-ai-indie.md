# Preset: `pre-ai-indie` — Classic SaaS & Product Architecture

**Target Domain:** Web applications, developer-facing SaaS products, and documentation portals modeled after 2018–2021 independent software engineering.

---

## Design Token Specification

```css
:root {
  --bg-base: #fafaf9;
  --bg-surface: #ffffff;
  --bg-subtle: #f3f2ef;

  --border-hairline: #e4e2dd;
  --border-strong: #c8c4bc;

  --text-primary: #18181b;
  --text-secondary: #52525b;
  --accent: #1d4ed8;       /* Alternative: #0f766e */

  --radius-sm: 4px;
  --radius-md: 6px;
  --font-ui: "Plus Jakarta Sans", "IBM Plex Sans Arabic", sans-serif;
  --font-mono: "IBM Plex Mono", monospace;
}
```

## Structural Invariants
- **Elevation Model:** Achieved via tonal surface stepping (`#fafaf9` canvas vs. `#ffffff` surface) and `1px solid var(--border-hairline)`.
- **Typographic Scale:** High-weight headings (`600`–`700`, tracking `-0.02em`) with solid ink fills; gradient text clipping excluded.
- **Section Composition:** Two-column asymmetric splits, structured comparison tables, and authentic product previews replacing 3-card Bento grids.
- **Action Controls:** Solid single-hue primary actions (`4px`–`6px` radius) with deterministic darken-on-hover transitions.
