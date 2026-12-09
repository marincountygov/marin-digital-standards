# 2026-12-09 — One standard for descriptions

Added after apps were found with two or three different descriptions each, typed by hand in different places:

- One table sets the shape of every description: an app's, a section card's, a record page's meta and a record card's text.
- An app description starts with a verb, is at most 60 characters and has no period. It is written once, as `project.description` in `marin.yml`, and used everywhere else.
- A section card stays a noun phrase. The page it opens uses the same words as its lede and meta.
- A page's meta description is at most 160 characters. A record page uses the whole sentences of its data that fit, or a built line such as *Probation, a Marin County department.*
- The reading level is 8th grade (was 9th).
- A short list of words to leave out (CMS, SB272, view and others).
- The App Shell's `audit-descriptions.py` checks it in every app.

Affected standards:

- `content-design/interface-writing.md`
