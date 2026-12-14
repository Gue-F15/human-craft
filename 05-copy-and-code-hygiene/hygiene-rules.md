# 05 — Lexical & AST Hygiene Specification

Visual craft is compromised when paired with synthetic marketing copy or redundant LLM-generated code comments. This specification defines lexical directness and source-code signal-to-noise invariants.

---

## 1. Promotional Filler Exclusions (English)

Exclude abstract, non-specific marketing tropes from UI copy, headings, and documentation:
- *"Elevate your workflow" / "Unlock the power of..." / "Supercharge your..."*
- *"Seamless experience" / "Next-generation" / "Cutting-edge" / "Revolutionize"*
- *"Delve into" / "In today's fast-paced digital landscape" / "Game-changer"*
- Unmotivated exclamation marks and emoji-prefixed headings.

**Replacement Standard:** State the concrete functional capability in plain, direct language.

---

## 2. Promotional Filler Exclusions (Arabic / العربية)

استبعاد العبارات الإنشائية والترجمات الحرفية المتكررة في نصوص الواجهات:
- *"ارتقِ بتجربتك" / "اكتشف قوة..." / "تجربة سلسة لا مثيل لها" / "حلول مبتكرة من الجيل القادم"*
- *"في عالم اليوم سريع التطور..." / "تُعد هذه الأداة ثورة في..." / "انطلق نحو المستقبل"*
- الإيموجي الزخرفية في بدايات العناوين والأزرار.

**معيار الصياغة البديل:** التعبير المباشر والواضح عن الوظيفة الفعلية بلغة مهنية دقيقة.

---

## 3. Source-Code Signal-to-Noise & Invariants

- **Comment Signal Ratio:** Eliminate redundant narrative comments that restate self-evident syntax (`// Initialize state`, `// Helper function to handle submit`, `// Render container`). Retain comments exclusively to document **non-obvious constraints, invariants, or architectural rationale ("why", not "what")**.
- **Realistic Fixture Data:** Replace overused synthetic fixtures (`"John Doe"`, `"Acme Corp"`, `"test@example.com"`) with domain-authentic sample data.
- **Structural Preservation:** Hygiene passes must preserve 100% of existing business logic, TypeScript types, state hooks, validation schemas, and API contracts.
