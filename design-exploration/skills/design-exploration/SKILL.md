---
name: design-exploration
description: Create distinct visual variants of an existing page when the user explicitly asks to compare design directions.
argument-hint: <source-page> [count]
disable-model-invocation: true
---

# Explore design directions

Read the source page, existing design system, and requested references. Preserve the source copy, behavior, accessibility, and navigation unless the user asks to change them. Reuse the project's framework, components, fonts, and dependencies where they fit; do not force a new framework, dark theme, font, or UI library.

Use the supplied directions and count. When no count is supplied, create two meaningfully different directions as a modest default and state that choice. Ask only when the visual or product choice materially changes the request and cannot be inferred. Do not turn an ordinary page fix into variant generation.

Make directions different in composition, emphasis, spacing, or another relevant axis. They need not differ in every visual property. Match motion to the design and support reduced motion.

Place variants in the requested preview surface or a clearly scoped development area. Do not replace the production route as a side effect of exploration. Reuse shared components for shared behavior; a single self-contained file is useful only when portability is the intended output.

Use independent agents with non-overlapping variant ownership when available and useful. Keep the configured model and supported tool interfaces. Implement locally when delegation is unavailable.

Provide a simple way to compare the variants using the project's existing preview or navigation mechanism. If adding keyboard navigation, ignore text inputs, editable elements, and modified shortcuts; do not capture the user's normal typing.

Verify the relevant build/type checks and inspect the rendered variants at appropriate sizes. Fix defects in requested variants before delivering them. A failed whole-project build does not establish that particular variants passed. Report links, meaningful differences, and actual verification limits.
