# 02 — Motion & Kinematics Specification

Synthetic UI motion exhibits uniform `300ms ease-in-out` transitions, unmotivated scroll-triggered fades, and excessive spring overshoot. This specification defines physically grounded, GPU-composited motion invariants.

---

## 1. Excluded Kinematic Patterns

- **Broad Property Transitions:** `transition: all ...` is excluded due to unintended layout-property interpolation and sluggish response curves.
- **Perpetual Idle Loops:** `animate-bounce`, `animate-pulse` on non-skeleton interactive elements, and continuous sinusoidal floating loops.
- **Uniform Scroll Reveals:** Identical `opacity: 0 -> 1` + `translateY(20px+)` entrances applied indiscriminately across body paragraphs and grid items.
- **Underdamped Overshoot:** Low-damping spring physics (`damping < 14`) on functional controls, navigation menus, or utility panels.

## 2. Deterministic Timing & Easing Curves

- **Micro-Interactions (Hover, Toggle, Tab Switch):** `100ms`–`180ms` using an asymmetric deceleration curve: `cubic-bezier(0.2, 0.8, 0.2, 1)`.
- **Overlay & Panel Transitions (Modals, Drawers):** `180ms`–`240ms` with constrained spatial displacement (`6px`–`12px` maximum).
- **Property Scoping:** Transitions must explicitly target compositor-friendly properties (`transform`, `opacity`) or discrete state colors (`border-color`, `background-color`).

## 3. Orchestration & Accessibility

- **Stagger Ceilings:** Sequential stagger intervals are bounded to `30ms`–`50ms` per item, capped at `6` items (`<= 450ms` total sequence duration).
- **Mechanical Press Feedback:** Interactive triggers implement subtle tactile depression (`active:translate-y-[1px]` or `scale(0.985)`).
- **High-Throughput Utility Mode (`raw-utility`):** State transitions prioritize zero-latency feedback (`0ms`–`100ms` snap), excluding blur transitions and 3D perspective transforms.
- **Reduced Motion Compliance:** All motion sequences must honor `@media (prefers-reduced-motion: reduce)`.
