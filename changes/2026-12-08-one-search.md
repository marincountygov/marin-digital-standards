# 2026-12-08 — One search in every app

- Search looks and works the same in every app, drawn by one shared component.
- Every search has a results page with its own address.
- Results sit under the name of the app they open when a search covers more than one app.
- Every counted result can be reached, and a failed load never reads "0 results".

Affected standards:

- `product-design/interaction-design.md` ("Search", "Action buttons")

Implementation: Marin UI 1.59.0 and Marin App Shell 2.26.0 (`<marin-search>`, `audit-search.py`).
