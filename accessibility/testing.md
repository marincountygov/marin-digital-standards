# Testing

What must be verified before publication. This is the policy — the step-by-step testing workflow and checklists live in the `marin-skills/accessibility-review` Skill, not here.

## Requirements

- Automated scanning and manual review are both required before publishing anything higher-risk than a minor content edit — automated tools alone catch roughly a third of real issues and cannot reliably evaluate keyboard behavior, reading order, browser-computed accessibility semantics, or screen reader announcement quality.
- Every interactive page/component gets a keyboard-only pass: reach and operate everything using only Tab, Shift+Tab, Enter, Space, Escape, and arrow keys where applicable.
- For rendered web pages and components, inspect the browser-computed accessibility tree as part of manual review. Verify that meaningful content and controls expose the expected roles, accessible names, descriptions, states, values, relationships, and structural hierarchy.
- For interactive or dynamically updated components, verify the accessibility tree before and after interaction so changes in visible state are reflected programmatically. Do not infer the computed accessibility result solely from HTML, JavaScript, or author-supplied ARIA.
- Contrast is verified numerically wherever exact color values are available, not eyeballed.
- A MarinOS app's own check runs `vendor/marinos/audit-a11y.py` (App Shell 2.11.0 and later) for skipped heading levels, form fields with no name and pages with no `<main>`. It reads files only, so content added by script is checked in a browser.
- Speed results are read from the saved PageSpeed report (the address has a code after the app name), not from a run on a developer's own machine: PageSpeed estimates a slow phone, and a page that scores 90 locally has scored 67 there. A timing test with the connection and processor slowed is a good check of a change, and neither replaces the report.
- Before publication, and after a change to layout or loading, PageSpeed Insights is run on phone and desktop for the pages changed: layout shift meets `product-design/loading.md`, and each failing accessibility audit is fixed. A page behind a sign-in is measured after signing in, since the public tool sees only the sign-in screen.
- Zoom to 200% and narrow-viewport reflow are checked for any new page or significant layout change.
- Higher-risk workflows (see `standard.md`'s "public-service workflows" section) get a screen reader spot check, not just an automated scan.
- WAVE is Marin's standard automated-scan tool for web pages. Test against a locally served HTTP URL, not a raw `file://` path — the extension frequently can't evaluate local files without explicit permission, and a gray/unscored result usually means that, not that the page is clean.
- Lighthouse accessibility testing through the PageSpeed Insights API runs weekly for every MarinOS app (published by marin-data at https://marincountygov.github.io/marin-data/data/lighthouse/lighthouse.json, shown on each app's Accessibility section) and can be re-run on demand. It supplements WAVE and manual review; it doesn't replace them. It tests the live production site in light mode only, so dark mode, keyboard behavior, and anything behind interaction still need manual checks.
- Fix automated findings by cause, not by silencing the rule: a control that needs a label gets a label, not an `aria-hidden`.
- A result from any single tool is never reported as a conformance claim on its own — see `standard.md`'s conformance language policy.
- A chart gets the additional checks in `charts.md`: keyboard readout, both screen readers, a phone, 320 pixels with 200% text, and high contrast mode.
- A map gets the additional checks in `maps.md`: keyboard-only workflow, accessibility tree, screen reader activation of a marker, and touch.
- External font/CSS/JavaScript dependencies are checked as part of prepublication review for MarinOS apps; core interface assets should not depend on third-party CDNs to render. See `marin-digital-standards/product-design/runtime-dependencies.md`.

## WCAG mapping

Testing verifies conformance with the criteria listed throughout `wcag-2.2-mapping.md`; it isn't itself a distinct success criterion.