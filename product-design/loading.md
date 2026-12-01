# Page loading

A page stays still while it loads. A person who starts to read or reaches for a control does not have it move.

## Requirements

- **Layout shift is below 0.1** (Cumulative Layout Shift), on phone and desktop.
- **Nothing is painted in one place and then pushed down.** What a script draws above other content is in place before that content shows, or has its space kept.
- **Content that arrives later has its place kept.** While data loads, the footer and later sections are not on screen in a position they will lose.
- **A page that depends on a script still shows if the script fails,** and shows without waiting when scripting is off.
- **Status messages do not move the page.** A message only screen readers need is visually hidden. A message people must read has its own place near the control it is about.
- **Style sheets are linked from the page,** not pulled in by another style sheet with `@import`, which delays each one until the sheet before it has arrived.

Loading, empty and failure wording and recovery are in `errors-and-recovery.md`.

## How MarinOS meets this

Marin App Shell 2.12.0 and later holds the page until its header is drawn, keeps `main` at least a screen tall, and holds a screen for a block marked `data-loading` until the app removes the attribute. See the shell's `docs/components.md`. A web font that replaces a fallback font can still move text; this is not yet solved.
