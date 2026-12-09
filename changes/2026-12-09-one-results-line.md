# 2026-12-09 — One results line above every list

- Every list of results has the same line above it: "Last updated" when the data has a time, then `24 results / District 1`.
- The count always says "results", in every app.
- Only the choices that narrow the list are shown, with the filter column's own names. Nothing is bold or italic, and there is no Clear or Reset in the line.
- A screen reader hears "24 results, filtered by Places: District 1." once after a change.
- Copy of a list starts with the same line, so a pasted list says what it holds. Download is unchanged.
- This replaces the "Showing:" line.

Affected standards:

- `product-design/interaction-design.md` ("Filtering, sorting and saying what is shown")

Implementation: Marin App Shell 3.6.0 (`<marin-results>`, `audit-results.py`).
