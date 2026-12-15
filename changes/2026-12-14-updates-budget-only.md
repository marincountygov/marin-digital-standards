# 2026-12-14 — Only Marin Budget may call GitHub for updates

Every app but Marin Budget now has the shell that reads its updates from the file marin-data saves every day. So:

- The approved entry for GitHub's API in visitors' browsers now covers Marin Budget only.
- It has no end date. It goes in the pull request that moves Marin Budget onto the current shell, when Budget comes off hold.
- Any other repo that names `api.github.com` in a page or its security file now fails its dependency check.

Affected standards:

- `security/approved-dependencies.json`
