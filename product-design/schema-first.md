# Schema-first

The words, parts and content of a MarinOS app come from checked data files, not from hand-typed pages. MarinOS is a product built from data.

## The rule

A word a person sees lives in a schema-checked file, never in page markup, a script or a build script, unless it is exempt (below).

- Words every app shares live in the App Shell's word list (`marin-app-shell/src/text.json`).
- One app's words live in its `text.json`, next to its page.
- Parts the shell draws have their own schema file: `home.json`, `filters.json`, `search-sources.json`, `tabs.json`, `form.json`.
- Facts about things live in the app's data or in marin-data.
- The app's name, description and owner live in `marin.yml`.

Where each kind of text goes, with examples, is in `content-design/interface-writing.md` ("Where words live"). The schemas are in Marin UI's `schemas/`; how to use them is "Text" and "Tabs" in the App Shell's `docs/components.md`.

## Why it matters

- **One place to change wording.** A word changes in one file, and every page that shows it follows.
- **Review in one file.** A writer or reviewer reads `text.json`, not every page and script.
- **No drift.** The same line is not spelled two ways in two places ("Could not load" and "Couldn't load").
- **Checked rules.** The schema and `build-text.py` check what they can: no period on a label or button, sentence case, "Marin County" not "County of Marin", no "view".
- **Ready for other languages.** A translation is a second file with the same keys (`text.es.json`), checked against the English one. Spanish comes first.

## How it is checked

- `build-text.py --check` fails when a page does not match its word lists, a list breaks a rule, or a translation has other keys or slots.
- `audit-text.py --fail` fails on words typed into a page, a script or a build script. An app that has typed words starts from a baseline file that only goes down; at zero the file is deleted and the audit is strict.

## Exempt

These stay as written text:

- Documentation: README, `docs/`, plans, CHANGELOG, standards and skills.
- Content that is itself the product (Docs guides, SOPs, PMRs, Learn course pages, Marin UI's component samples). It is outside the audit for now, but follows the direction below.
- Messages only a developer sees: thrown errors that never reach the screen, console lines.
- Text inside a file format the app produces (a CSV header the person typed, a QR code's contents).
- One line marked `text-audit: allow` with the reason, like the other audits.

## Direction for content

Content that is itself the product is schema-first wherever it is practical. This is a direction, not a rule the audit checks yet.

- Many content types already work this way: Docs guides (`guide.schema.json`), Learn courses (`marin-learn-v1.schema.json`), SOPs (JSON-LD), PMRs (the Policy Knowledge Model), Pulse's pages (marin-data).
- A new content type starts from a schema and a generator, not from hand-written pages.
- When content changes, move a repeated part (a step, a role, a decision, a contact) into structured data rather than editing the same prose in many places.
- The code work for each content type gets a plan of its own.
