# 2026-12-10 — Release notes on the Updates page

Added after the Updates pages were found listing commits with no details, robot commits, titles cut off with "…", file names and version numbers, and the unfilled pull request checklist:

- The Updates page lists merged pull requests, not commits. Each title links to its pull request.
- A pull request title is one plain sentence that starts with a verb, 72 characters or less, with no period and no `fix:` prefix.
- The body is only a `## Updates` heading and 1 to 5 points, each saying what a person using the app will notice.
- A short list of words to leave out: file names, version numbers, build words and code.
- The reading level is 8th grade.
- The App Shell's `audit-pr-text.py` checks every pull request. A failure shows on the pull request but does not block the merge.

Affected standards:

- `content-design/release-notes.md` (new)
- `content-design/plain-language.md`
