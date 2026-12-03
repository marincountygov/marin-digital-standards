# 2026-12-03 — Steps that need input

Changed in the interaction design page, "Steps layout", so tool apps such as Marin Magic and Marin Anonymizer can use it:

- In a tool where a step needs real input, such as a file, the app marks a step completed only when that input is there. Looking ahead completes nothing. A guided process (Marin Spec) still counts the steps before the current one as completed.
- A step that needs input it does not have shows a short message that says what to do first and links to the step that gives it. Each app writes its own message.
- Any step can still be opened at any time, and nothing is disabled.

Affected standards:

- `product-design/interaction-design.md`

Implementation: Marin UI 1.52.0 (`data-steps-complete="app"`, `data-step-needs`, `.step-empty`) and the Marin App Shell.
