# 2026-12-14 — Updates come from a saved file

Changed so a visitor's browser no longer calls GitHub:

- Every day, marin-data saves each app's merged pull requests to its published data.
- The Updates section in each app reads that file. A new update shows within a day.
- The approved entry for GitHub's API in visitors' browsers ends once every app has the new shell. Its end date stays 2027-03-31.
- The entry for GitHub's API in marin-data's jobs now covers the daily job too.

Affected standards:

- `security/approved-dependencies.json`
