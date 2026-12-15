# 2026-12-14 — Fewer build and test tools

Three tools are off the approved list:

- js-yaml. Marin Mentions keeps its settings in JSON files now, and the notes that were in them live in `config/README.md`.
- pyzbar and the ZBar system library it needs (libzbar0). Marin QR and Marin Links read their QR codes back with OpenCV alone. OpenCV read every test code that pyzbar did.

Adding any of them back now fails the dependency check.

Affected standards:

- `security/approved-dependencies.json`
