# 2026-12-03 — Links say what they do

Every link now says what it does before anyone uses it:

- A phone, text message, email, calendar, feed or map link has an icon before its words and hidden words for screen readers ("(phone)").
- A file link has its type icon, and its type and size as visible words: "Adopted budget (PDF, 4.2 MB)". The size shows only when the data has it.
- A link to another site has the outside-site icon after its words and hidden words "(external site)".
- Outside links open in the same tab. Only feeds and maps open a new tab, and they say so.
- MarinOS apps and marincounty.gov count as this site.

Affected standards:

- `content-design/interface-writing.md` ("Links")
- `accessibility/standard.md` and `accessibility/wcag-2.2-mapping.md`
- `brand/iconography.md` ("Link icons")
- `product-design/maps.md`

Implementation: Marin UI 1.53.0 (`marinLinkContext`, `.link-context-icon`) and Marin App Shell 2.20.0 (`audit-links.py`).
