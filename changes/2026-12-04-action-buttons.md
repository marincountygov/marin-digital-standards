# 2026-12-04 — One set of action buttons on every page

Every Copy, Download, Share, Bookmark, Print, RSS and Expand button now comes from one shared component, in one order, on every page:

- Every page has a row of actions below its title: at least Share, Bookmark and Print. Lists, cards, tables, charts, images, presentations, maps and sections get smaller groups for their own part.
- The order is always Copy, Download, Share, Bookmark, Print, RSS, Expand. A button with nothing to act on is left out, not greyed out.
- Share is a menu: Copy link, "Email a link to this page", and on a phone, the phone's own share sheet. It replaces the lone Copy link button and the old rule against the word "Share".
- Bookmark gives the steps to bookmark the page in the person's own browser; the app saves nothing.
- Print is its own button, no longer the last item of the Download menu.
- Expand opens a table, chart, image, presentation, map or list at the size of the screen.
- Buttons stand apart: at least 44 by 44 pixels, 8 pixels between them. Page and list buttons show a word beside the icon on wide screens.
- Every action says what happened in a status line that stays until the next action; a failure says what to do.

Also meeting WCAG 2.2 AAA:

- The text of every tinted state (a focused or hovered menu item, a pressed button or chip, the current tab, topic or step, the status badges) is at least 7:1, from one shared tint.
- Every menu closes when focus leaves it, so it never covers what gets focus next.

Affected standards:

- `product-design/interaction-design.md` ("Action buttons", "Other buttons")
- `product-design/text-characters-copy-and-upload.md` ("Saving files")
- `accessibility/color-and-contrast.md`, `accessibility/focus.md`, `accessibility/keyboard.md`, `accessibility/standard.md` and `accessibility/wcag-2.2-mapping.md`

Implementation: Marin UI 1.54.0 and 1.54.1 (`--app-tint`, `--app-accent-on-tint`, print styles, `.menu` focus) and Marin App Shell 2.21.0 and 2.21.1 (`<marin-actions>`, `marinActions`, `audit-actions.py`).
