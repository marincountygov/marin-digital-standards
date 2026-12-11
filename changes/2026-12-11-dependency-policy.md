# 2026-12-11 — Dependency policy and approved list

Added after two apps were found opening people's Excel files with an old library that had two known flaws. Nothing had reported it, because GitHub's alerts do not see library files copied into a repository:

- No outside code goes into a repository until it is on the approved list. This covers libraries, fonts, packages, GitHub Actions, containers, outside services and copied code.
- The policy says what to try first, what is an automatic no, what a request must answer and who decides.
- The list names each item's version, license, owner, reason, checksum and review date. A temporary approval has an end date, and the check fails after it.
- Every repository is checked against the list on each pull request.
- Workflows use Node 24, and GitHub Actions are pinned to exact commits.

Affected standards:

- `security/dependencies.md` (new)
- `security/approved-dependencies.json` (new)
- `security/standard.md`
- `product-design/runtime-dependencies.md`
