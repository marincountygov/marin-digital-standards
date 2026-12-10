# Release notes

Every MarinOS app has an Updates page. It lists the app's merged pull requests, newest first: the title links to the pull request, and a short list says what changed. People who use the app read it, not only the people who build it. So the title and the list are written for them.

The App Shell's `audit-pr-text.py` checks these rules on every pull request.

## Title

- One plain sentence in active voice that starts with a verb: *Show more updates at a time*, *Search courses, software and jobs*.
- 72 characters or less. GitHub cuts longer titles with "…".
- No period at the end.
- No prefix like `fix:` or `feat(search):`.

## Body

The body is a `## Updates` heading and a list of 1 to 5 points. Nothing else goes in the body.

```markdown
## Updates

- Search now finds courses, software and jobs.
- Each result says what it is, so two results with the same name are easy to tell apart.
```

- Each point is one short sentence that says what a person using the app will notice.
- Write about the reader's task, not how the code changed: *The list loads faster on a phone*, not *Lazy-load the tab panels*.
- A change nobody sees still gets one point that says what got better for the reader: *Pages fit narrow screens with large text*.
- About an 8th-grade reading level (see `plain-language.md`).

## Words to leave out

Leave out words only the people who build the app know. Say what changed for the reader instead.

- File names and paths: `marin.yml`, `check.sh`, `index.html`.
- Version numbers: *App Shell 3.5.0*.
- Build words: refactor, commit, repo, branch, merge, schema, CSS, API, lint, CI, workflow, vendor, dependency, script, the shell.
- Code in backticks.
- Mentions of AI tools, and attribution lines such as "Generated with" or "Co-Authored-By".

The names of formats a reader picks in a menu (CSV, JSON, Markdown) are fine, because the reader sees them in the app.

## How the text gets there

- Write the commit message the same way: the title as the first line, then the same points. A pull request with one commit then starts with the right text.
- The compare link that opens a pull request carries the title and body (`?expand=1&title=…&body=…`).
- Each app's pull request template holds only the `## Updates` heading and an empty point.
- A pull request whose text fails the check shows a failure. It does not block the merge.
