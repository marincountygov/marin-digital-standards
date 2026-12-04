# 2026-12-04 — One set of Sort buttons in every app

Every list's Sort buttons now come from one shared component, as the action buttons do:

- Sort is a group of icon buttons, first in the toolbar above a list. The choices are name (A to Z, Z to A), amount (high to low, low to high), date (newest, oldest), or an order of the app's own, such as Book order.
- The chosen order is kept in the page's address, so a shared link or a bookmark opens on the same order.
- When the order changes, screen readers hear it ("Sorted by name, A to Z."). The list itself shows the change, so nothing new is written on screen.
- Every action button is now an icon only. The page and list buttons no longer show a word beside the icon on wide screens; each keeps its name for screen readers and as a tooltip.
- Sortable table headers do the same: one press sorts one way, the next the other way, and screen readers hear the new order.

Affected standards:

- `product-design/interaction-design.md` ("Action buttons", "Other buttons", "Filtering, sorting and saying what is shown")

Implementation: Marin UI 1.55.0 (the sort icons) and Marin App Shell 2.22.0 (`<marin-sort>`, `marinSort`, `marinSortTable`, `audit-actions.py`).
