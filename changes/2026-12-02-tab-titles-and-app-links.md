# 2026-12-02 — Browser tab titles and links to other apps

Added after the apps' home page titles said "County of Marin" and Marin Pulse's links to other apps were worded in different ways:

- An app's home page title is "{app name} | Marin County"; a page below it is "{page} | {app name}". The App Shell's `audit-header.py` checks the home page title.
- A link that opens another MarinOS app on the same subject reads "{subject} on {app name}".
- A link from a Dashboard section to its tab reads the tab's name.

Affected standards:

- `content-design/interface-writing.md`
