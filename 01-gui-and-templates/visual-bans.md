# 01 — Visual Architecture & Anti-Entropy Specification

Synthetic UI generation exhibits high statistical convergence toward predictable chromatic, spatial, and typographic defaults. This specification defines the structural constraints required to eliminate those defaults.

---

## 1. Chromatic & Surface Constraints

- **Excluded Patterns:**
  - Unmotivated indigo/violet/cyan linear gradients (`from-indigo-500 to-purple-600`).
  - Ambient radial blur layers ("aurora blobs") positioned behind primary viewports or containers.
  - Default dark-slate neon pairings (`#0f172a` paired with high-saturation `#8b5cf6` / `#06b6d4` accents).
- **Required Architecture:**
  - Grounded neutral surfaces (`#0a0b0d`, `#121417`, `#fafaf9`, `#ffffff`) delineated by **1px solid structural hairlines** (`#2b3038` or `#e4e2dd`).
  - Single disciplined semantic accent token reserved strictly for primary state indicators and focal actions.

## 2. Spatial & Grid Topology

- **Excluded Patterns:**
  - Homogeneous 3-column feature grids (`rounded-2xl` containers with top-left icon badges).
  - Recursive container nesting (card-within-card with compounded `shadow-xl` layers).
  - Unrequested social-proof metrics or synthetic KPI pills (`+142%`, `99.9% uptime`).
- **Required Architecture:**
  - Asymmetric grid proportions, hairline-divided lists (`divide-y`), high information density where appropriate, and deliberate negative space.
  - Elevation expressed through **surface luminance contrast and 1px borders** rather than diffused Gaussian shadows.

## 3. Typographic Hierarchy & Iconography

- **Excluded Patterns:**
  - Unconditional fallback to `Inter` or `Roboto` across all display and body roles.
  - Decorative Unicode emoji prefixes or repetitive 16px icon crutches on every heading, button, and list item.
- **Required Architecture:**
  - Deliberate font pairing per domain:
    - *Technical / Systems:* `JetBrains Mono` or `IBM Plex Mono` paired with `IBM Plex Sans` / `Geist`.
    - *Editorial / Studio:* `Instrument Serif` or `Newsreader` paired with `Plus Jakarta Sans`.
    - *Arabic (RTL):* `IBM Plex Sans Arabic`, `Readex Pro`, or `Cairo` with matched line-height (`1.55`–`1.7` for body copy).
  - Numerical alignment enforced via `font-variant-numeric: tabular-nums`.

## 4. Geometry & Interactive States

- **Corner Radii:** Constrained to `0px`–`6px` depending on preset; `16px+` radii excluded from structural panels.
- **Tactile Feedback:** Every interactive control requires explicit `:hover`, `:active`, and `:focus-visible` state definitions.
