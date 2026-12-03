# 2026-12-02 — Short, plain descriptions

Added after Marin Pulse's home page cards carried long descriptions with an extra clause:

- A card description is a short phrase, at most 60 characters, with no period at the end. The page the card opens uses the same words as its lede.
- No add-on clause after a comma. A comma only separates the items of a list.
- Write Marin County or the County, not County of Marin, except as an organization's name.
- Marin UI's `home.schema.json` checks a home page card's description.
- A description is plain text, with no link in it. The App Shell's `sweep-apps.py` lists a page description (`.lede`) that has a link.

Affected standards:

- `content-design/interface-writing.md`
