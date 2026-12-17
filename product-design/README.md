# Product design

Standards for how Marin digital products are designed and structured — not their visual implementation (that's `marin-ui`) and not content/writing rules (that's `content-design/`).

## Scope

- Product design principles
- Service design guidance
- Interaction design guidance
- Forms
- Errors and recovery
- Navigation
- Replacing a shared component (remove the old one everywhere)
- Responsive design
- Runtime dependency rules for application assets
- Maps
- Page loading
- Home screen and offline use
- Project specifications
- Text, characters, copy and upload
- Schema-first: words and content from checked data files

## Files

- [`principles.md`](principles.md) — the five-question service model, operating principles, default page structure.
- [`service-design.md`](service-design.md) — the ten-stage resident journey, eligibility vs. requirements.
- [`interaction-design.md`](interaction-design.md) — task-flow rules and flow types (linear/branching/channel-choice).
- [`forms.md`](forms.md) — the service-design layer of forms/payments/uploads (see `content-design/forms-and-errors.md` for wording, `accessibility/forms.md` for structure).
- [`errors-and-recovery.md`](errors-and-recovery.md) — confirmation/status messages and failure states.
- [`navigation.md`](navigation.md) — findability, labels, placement, cross-linking, duplication/canonical pages.
- [`responsive-design.md`](responsive-design.md) — intentionally thin; the mechanics are accessibility requirements, not a separate standard yet.
- [`runtime-dependencies.md`](runtime-dependencies.md) — local-first rules for fonts, CSS, JavaScript libraries, and other static application assets.
- [`text-characters-copy-and-upload.md`](text-characters-copy-and-upload.md) — clean HTML on the clipboard, reading and saving files, plain characters for a CMS, and the one upload pattern.
- [`loading.md`](loading.md) — a page stays still while it loads: layout shift, kept space, status messages, style sheets.
- [`home-screen-and-offline.md`](home-screen-and-offline.md) — every app can be added to a home screen; the three offline modes and what is never saved.
- [`maps.md`](maps.md) — when to use a map, location data rules, basemap choice, markers, counts, scrolling, and privacy.
- [`spec-standard.md`](spec-standard.md) — what a project specification and brief contain, evidence rules, and review criteria.
- [`plans.md`](plans.md) — where plans for unbuilt work live, and when to delete them.
- [`schema-first.md`](schema-first.md) — every word a person sees comes from a schema-checked file; why, how it is checked, what is exempt, and the direction for content.

Distilled from `marinskills/digital-service-design` (in full) and the core principles/decision-rules of `marinskills/information-architecture-skill` (its subskill-level workflow detail hasn't had its own migration pass yet — flagged for later, similar to how `content-strategy` was handled).
