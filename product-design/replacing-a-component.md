# Replacing a shared component

When a shared component, markup shape, class, attribute or behavior is replaced, the old one is removed everywhere in the same piece of work. Nothing is left behind because it is "internal", "harmless" or "renders nothing": left-over code is drift, and it comes back when the next person copies it.

## Before calling a replacement done

- Before the first change, list everything at once: run the shared sweep (`marin-app-shell/scripts/sweep-apps.py`) and search every repo for the old names (tags, classes, attributes, selectors, strings and wording in docs). Fix the whole list in one pass, one pull request per repo.
- Check each layer: page generators and their templates, hand-written pages, tests (including browser tests that run in CI), style sheets and compatibility layers, READMEs and agent instructions, the app template, the design system, skills and standards.
- Delete the old code and any converter or shim that kept it working. Keep a compatibility path only when the owner asks for one, and then record its removal as a dated follow-up.
- Add or extend a check so the old shape cannot return, and update the tests that named it.
- Run the affected tests, including browser tests for a changed selector, before pushing.
- Run the sweep and the search again at the end. The replacement is done only when both find nothing; until then, say how many items are left.
- In the report, list what was removed as well as what was added.

## Example

The shared footer replaced each app's own footer. The check that came with it (`audit-footer.py`) lists a page with no shared footer, a hand-built footer or feedback link, and a generator script that still writes the old footer markup.
