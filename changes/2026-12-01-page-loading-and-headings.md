# 2026-12-01 — Page loading, heading levels and the main landmark

Added rules after PageSpeed found pages that moved as they loaded, skipped heading levels, a field with no name and a screen with no main landmark:

- Layout shift stays below 0.1, and content that arrives later has its place kept.
- A heading's level follows the page, not the component, and every screen has a visible `main`.
- PageSpeed is run on phone and desktop before publication.

Affected standards:

- `product-design/loading.md` (new)
- `accessibility/standard.md`
- `accessibility/testing.md`
