# 2026-12-17 — Every app can be added to a home screen

- Every MarinOS app can be added to a home screen and opens in its own window. The App Shell does it; apps never write their own.
- Each app picks one offline mode in its spec: `none`, `shell` or `full`.
- Some things are never saved for offline use: other sites, sign-ins, private answers, chat or AI answers, analytics. Private data is never saved, because a password screen does not protect the saved copy.
- Updates wait and offer "Update now", and never reload a page with unsaved work.

Affected standards:

- `product-design/home-screen-and-offline.md` (new)
- `product-design/README.md`
- `product-design/spec-standard.md` ("Platform and delivery")
- `security/standard.md` ("Authentication, authorization, and data")

Implementation: Marin App Shell 3.16 (`pwa:` in `marin.yml`, `audit-pwa.py`, `browser-pwa.py`), `marin-app-template`, and the `marin-new-project` and `marin-app-builder` skills.
