# 2026-12-15 — No chart library

- Chart.js is off the approved list. Every app draws its charts with the App Shell's own chart file, and Marin UI no longer keeps a copy.
- The App Shell's `audit-charts.py` fails when an app carries, loads or imports a chart library, or lists one in `package.json` or `THIRD_PARTY_NOTICES.md`. Each app runs it in its checks.
- Marin Budget is on hold. It keeps its older App Shell and its own copy of Chart.js until it moves to the shared charts.

Affected standards:

- `security/approved-dependencies.json` (Chart.js removed)
- `security/dependencies.md` (examples)

Implementation: Marin App Shell (`audit-charts.py`, `[data-chart]` without Chart.js) and Marin UI (copy of Chart.js removed).
