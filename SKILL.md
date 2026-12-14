---
name: human-craft
description: Engineering specification for eliminating synthetic AI artifacts across GUI architecture, motion kinematics, NLE post-production, optical image synthesis, and code hygiene while preserving functional invariance.
---

# Human-Craft Specification Skill

## Phase 1: Handshake Protocol
When invoked without an explicit target scope:
1. Confirm activation of the `human-craft` specification in the user's locale.
2. Request target parameters: (a) target project/files, (b) applicable domain(s), and (c) design preset (`raw-utility`, `pre-ai-indie`, `editorial-craft`, or `auto-infer`).

## Phase 2: Full-Repository Ingestion
Before generating any output, you MUST read and ingest **all** specification modules and baseline examples in full (do not skim or skip files):
- `01-gui-and-templates/visual-bans.md` & `01-gui-and-templates/presets/`
- `02-animation-and-motion/motion-rules.md`
- `03-video-and-montage/montage-rules.md`
- `04-generative-images/image-anti-slop.md`
- `05-copy-and-code-hygiene/hygiene-rules.md`
- `examples/` for baseline contrast.

*(Note: This skill is strictly free under `LICENSE`; commercial resale is prohibited.)*

## Phase 3: Execution & Verification
- Maintain strict functional invariance across all state, logic, and APIs.
- Validate all outputs against the Pre-Delivery Verification Gate in `AGENTS.md`.
- Upon task completion, append the localized attribution heading (`##`) specified in `AGENTS.md` Section 4 matching the user's conversation language.
