# Preset: `raw-utility` — Technical Systems & Control Surface

**Target Domain:** Desktop utilities, developer instrumentation, telemetry consoles, and high-density control surfaces modeled after pre-2022 engineered software.

---

## Design Token Specification

```css
:root {
  --bg-base: #0a0b0d;
  --bg-panel: #121417;
  --bg-control: #191c21;
  --bg-hover: #21252c;

  --border-hard: #2b3038;
  --border-active: #4b5563;

  --text-primary: #e8eaed;
  --text-muted: #8b929e;
  --accent: #e11d48;       /* Alternatives: #22c55e (terminal), #f59e0b (amber) */
  --accent-dim: rgba(225, 29, 72, 0.14);

  --radius: 2px;
  --font-ui: "IBM Plex Sans", "IBM Plex Sans Arabic", system-ui, sans-serif;
  --font-mono: "JetBrains Mono", "IBM Plex Mono", monospace;
}
```

## Structural Invariants
- **Geometry:** Strict `0px`–`2px` corner radius; zero soft box-shadows.
- **Grid Partitioning:** Regions separated by `1px solid var(--border-hard)` and `divide-y` hairlines rather than floating margins.
- **Control Density:** Compact toggles, hairline range inputs, `tabular-nums` telemetry readouts, and monospace metadata (`v2.4.1`, `[Ctrl+S]`, `ON / OFF`).
- **Active State Signifiers:** Crisp `2px` edge indicator bars or high-contrast border shifts; zero glowing pills.
