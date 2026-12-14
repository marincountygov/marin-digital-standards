# 2026-12-14 — Weekly dependency check

Added so a flaw published after a library was approved, or outside code that got past a repository's own checks, still turns up:

- Every week, marin-os copies every repository and runs the outside-code check on each.
- The same job looks up every approved package, GitHub Action and library file in GitHub's advisory database, and lists each published flaw with the version that fixes it.
- A failed run is the alert.
- A library file names its package in `advisories`, so it can be looked up.
- A flaw that does not affect us can be accepted until a set date, with a reason.

Affected standards:

- `security/dependencies.md`
- `security/approved-dependencies.json`
