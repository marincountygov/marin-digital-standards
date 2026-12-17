# 2026-12-17 — Words come from word lists

- Every word a person sees in an app comes from a schema-checked file: the App Shell's word list, the app's `text.json`, the app's data, or a schema file the shell draws from. Page markup and scripts hold keys, not sentences.
- Every app has the same no-JavaScript line and loading line. An app may add one line under each; it never replaces them.
- Word lists are ready for other languages: a translation is a second file with the same keys, Spanish first.
- Content that is itself the product (guides, SOPs, PMRs, courses) is schema-first wherever practical, as a direction.

Affected standards:

- `product-design/schema-first.md` (new)
- `product-design/README.md`
- `content-design/interface-writing.md` ("Where words live")

Implementation: Marin UI 2.7.0 (`text`, `tabs` and draft `form` schemas), Marin App Shell 3.18.0 (`marinText`, `build-text.py`, `audit-text.py`, tabs from `tabs.json`), `marin-app-template`, and the `marin-app-builder`, `app-maintainer`, `marin-new-project`, `marin-spec`, content and QA skills. Plan: `marin-app-shell/plans/TEXT-SCHEMA-PLAN.md`.
