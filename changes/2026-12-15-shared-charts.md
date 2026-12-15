# 2026-12-15 — Every chart comes from one shared chart component

- Charts are drawn by the App Shell's own small chart file, with no outside library. Apps move to it one at a time; until an app moves, its Chart.js charts are still correct.
- Every chart has a name with its real result, a table of its numbers, values a keyboard can reach, and County palette colors that are 3:1 or more on the card in light and dark.
- Series are named directly where there is room, not by a color legend alone, and there are no texture fills.
- Marin Docs no longer carries a copy of Chart.js, and is off the Chart.js approval.

Affected standards:

- `accessibility/charts.md` (new)
- `brand/color.md` ("Charts and diagrams")
- `accessibility/standard.md`, `accessibility/testing.md`
- `security/dependencies.md` and `security/approved-dependencies.json` (Chart.js)

Implementation: Marin UI 2.5.0 (`shared/charts.js`, chart colors) and Marin App Shell (`charts.js`, `[data-chart]`, `marinChart`).
