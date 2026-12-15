# Accessibility standard

## Default standard

Marin digital products target **WCAG 2.2 Level AA** by default. Where a stricter or more specific requirement applies — Section 508, ADA Title II rules, or another governing policy — apply that requirement instead. When the governing standard is unclear, state the assumption explicitly rather than silently picking one.

## Core principles

Use WCAG's POUR model as the foundation. Content and interfaces must be:

- **Perceivable** — text alternatives for non-text content, sufficient contrast, information never conveyed by color alone, adaptable and readable structure.
- **Operable** — full keyboard access, visible focus, no keyboard traps, adequate target size, no seizure-inducing motion, clear and predictable navigation.
- **Understandable** — plain language, clear headings and labels, predictable interaction, understandable errors, consistent terminology.
- **Robust** — valid semantic structure with correct programmatic names, roles, states, and values, so content works with current and future assistive technology.

WCAG is the baseline, not the full definition of accessibility. Cognitive load, mobile usability, low-bandwidth conditions, and multilingual content all affect whether something is genuinely accessible, even when it passes a technical check.

## Build order

Build accessible interfaces from the foundation up, in this order:

1. Correct native HTML.
2. Clear content and labels.
3. CSS that doesn't destroy semantics or operability.
4. JavaScript used progressively, not as a requirement for basic access.
5. ARIA only when native semantics are insufficient — never to compensate for an avoidable HTML problem.

If a native element already provides the required semantics and behavior (`<button>`, `<a href>`, `<label>`, `<fieldset>`/`<legend>`, `<details>`/`<summary>`), use it instead of a custom element with ARIA bolted on. A custom control built anyway must independently provide semantic role, accessible name, full keyboard operation, visible focus, correct state, and expected keyboard interaction — all four, not some.

## Structure and semantics

- Each page or route has a unique, meaningful `<title>`, updated on route change in single-page applications.
- Page language is set (`<html lang="en">`), with in-content language changes marked where feasible.
- One clear `<h1>` per page; headings represent document structure, never visual size, and never skip levels for visual reasons.
- A heading's level follows the page, not the component it sits in: a card title directly under the `<h1>` is an `<h2>`, and the same card under a section's `<h2>` is an `<h3>`. Where the page has no visible heading to carry a level, add a visually hidden one rather than skipping it. A visually hidden heading holds nothing that takes keyboard focus.
- Every screen has a `<main>` that is visible, including a sign-in or other screen that stands in for the page.
- Landmarks (`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`) are used intentionally; when more than one of the same landmark type exists, each gets an accessible name (`aria-label`).
- A skip link to main content is provided whenever repeated navigation precedes it, and it's visible when focused.
- The footer is the same on every page, including pages below the home page and generated pages: one `<footer>` with one `<nav>` of the app's links, named by the app name people see and holding a list of links (About first, Data last, only the sections the app has), and one `MarinOS` link to the MarinOS homepage on the row below. Footer links are underlined at all times, and the link for the open section is marked. Footer links, and a feedback or contact link, are at least 44 by 44 CSS pixels where possible and never below the WCAG 2.2 minimum of 24 by 24.
- No control is fixed or sticky over page content where it can cover the last links of a page or a focused control (WCAG 2.2 Focus Not Obscured). A feedback or help link sits in the page flow, above the footer.
- A link says what it does before it is used: a phone, email, file, map, feed or outside-site link carries an icon and words (WCAG 2.4.4 Link Purpose). A file's type and size are visible text; phone, email and outside-site words are visually hidden inside the link; the icon is hidden from screen readers and uses the link's color. Outside links open in the same tab; a feed or map that opens a new tab says so (3.2.5 Change on Request) and has `rel="noopener noreferrer"`. The App Shell does this for every link; see `marin-ui` `docs/components.md` ("Link context").
- Lists use list markup; tables are used for data, never for visual layout, and data tables have a caption and header cells with `scope`.
- Accessibility affordances are never removed without an accessible replacement — a focus outline can be restyled, never deleted outright.

## Components and interaction patterns

Common components (accordions, modal dialogs, tabs, menus, alerts, toasts) each carry their own baseline requirements — see `keyboard.md` and `focus.md` for the cross-cutting operability rules that apply to all of them. In general:

- Don't reach for an ARIA widget pattern (tabs, menu) when the content doesn't need that interaction model — headings, links, or a simple accordion are often the more accessible and more honest choice.
- Action buttons (Copy, Download, Share, Bookmark, Print, RSS, Expand) come from the App Shell's `<marin-actions>` and meet WCAG 2.2 AAA where it applies to them: 7:1 text, 44 by 44 pixel targets 8 pixels apart, focus never obscured, an enhanced focus ring, link words that stand alone, and messages with no timer. See `product-design/interaction-design.md` ("Action buttons").
- A modal dialog must trap focus while open, return focus to its trigger on close, have an accessible name, and make background content inert to assistive technology.
- A toast or transient status message is never the only place critical information appears — persistent alternatives exist for anything the user must not miss.
- A control that sits visually among ARIA-pattern elements without sharing their behavior (e.g., a view-toggle button placed beside a tab row for layout reasons — outside the `role="tablist"` element, since a tablist may only contain tabs) uses ARIA matching what it actually does — `aria-pressed` for a toggle button — not the surrounding group's role or state attributes. Claiming a pattern (`role="tab"`, `aria-selected`) the control doesn't fully implement is worse than a plain, correctly-labeled control.
- Canvas-rendered and other dynamically-drawn graphics (charts, generated diagrams, custom visualizations) have zero inherent accessible content — a screen reader sees an empty image. Give them `role="img"` and a text alternative stating what the data actually shows, not a generic caption; regenerate it from the data by code whenever the data changes, since a label set once at creation goes stale the first time the content updates. Never write it by hand or with AI. Charts have their own requirements in `charts.md`.

## Public-service workflows are high-risk

For government, benefits, housing, permits, tax, legal, or emergency content, an accessibility barrier can block someone from participating in civic life or accessing a service they're entitled to — not just a bad experience. Treat applying for services, submitting forms, paying fees, scheduling appointments, filing complaints, requesting accommodations, and accessing emergency or public-meeting information as high-risk by default, warranting extra scrutiny before publication.

## Conformance language policy

Marin does not overclaim accessibility status. Don't say "this is WCAG compliant," "this is fully accessible," or "no accessibility issues exist" — these are absolute claims a partial review can't support and create real legal and reputational risk if wrong.

Prefer calibrated language: "this appears aligned with WCAG 2.2 AA based on the reviewed material," "this is a potential WCAG issue," "this requires validation with assistive technology." Any review that didn't include full manual testing says so. Any newly generated content carries the expectation that it's validated before publication, especially for reading order, assistive technology behavior, contrast, and structure.

## Related standards

- `wcag-2.2-mapping.md` — Marin requirements mapped to specific WCAG 2.2 success criteria.
- `keyboard.md`, `focus.md`, `forms.md`, `color-and-contrast.md` — requirement detail for each area.
- `documents.md` — requirements for downloadable/exported files (PDF, Word, PowerPoint, email).
- `testing.md` — what must be verified before publication.

Implementation of these requirements (the actual CSS/JS) lives in `marin-ui`. Auditing existing work against them is a `marin-skills/accessibility-review` workflow, not something this document does.
