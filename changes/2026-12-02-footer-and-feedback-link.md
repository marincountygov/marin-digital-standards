# 2026-12-02 — One footer on every page, and a plain feedback link

Added after the shared footer replaced each app's own footer and the floating Feedback button:

- Every page of an app, including pages below the home page and generated pages, shows the same footer: the MarinOS links and the app's own links, each group a named navigation list.
- The feedback link is a bordered box with the `message-square` icon and the text "Share your {app name} feedback", in the page flow above the footer. It is not fixed or sticky, and an app may use its own form.
- No control is fixed or sticky where it can cover the last links of a page or a focused control. Footer links are at least 44 by 44 CSS pixels where possible.

- When a shared component is replaced, the old markup, converters, styles, tests and docs are removed in the same piece of work, and a check keeps it from returning.

Affected standards:

- `brand/identity.md`
- `accessibility/standard.md`
- `product-design/replacing-a-component.md`
