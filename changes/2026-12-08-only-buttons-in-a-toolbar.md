# 2026-12-08 — Only the designated buttons share a toolbar, and one Reset

- A toolbar holds Sort, a choice of layout, the action buttons and a tool's own buttons, and nothing else.
- A dropdown, checkbox, search box, count or other text goes on its own line below the buttons.
- Reset is only in the filter column, beside its title. The "Reset filters" button shown when nothing matched is gone.

Affected standards:

- `product-design/interaction-design.md` ("Action buttons", "Filtering, sorting and saying what is shown")

Implementation: Marin UI 1.58.3 and Marin App Shell 2.25.0 (`audit-actions.py`, the filter column).
