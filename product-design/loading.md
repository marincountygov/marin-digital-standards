# Page loading

A page stays still while it loads. A person who starts to read or reaches for a control does not have it move.

## Requirements

- **Layout shift is below 0.1** (Cumulative Layout Shift), on phone and desktop.
- **Nothing is painted in one place and then pushed down.** What a script draws above other content is in place before that content shows, or has its space kept.
- **Content that arrives later has its place kept.** While data loads, the footer and later sections are not on screen in a position they will lose.
- **Controls do not wait for slow data.** A page whose data can take seconds shows its controls at once. Anything that needs the data shows a dash or "Loading {app name}…" where the answer will appear, never a zero that looks like an answer, and keeps a person's place when the data arrives. A failure still has its own message and a retry.
- **A long list is drawn a batch at a time.** A list that can run past about 100 items shows the first batch and a Show more button that says how many are left. The count, Select all, Copy and Download are of every match. Detail that only some people open (a menu, a table, a source record) is written when it is opened, not for every item. A page with tens of thousands of elements freezes phones for seconds and may not be scored at all. The first batch is drawn once on load, not drawn and then drawn again.
- **Large data does not hold up the first content.** When the data is large (a list of thousands), the first items are in the page itself, written in when the page is built, so the first screen needs no script and no data. The full data replaces them, and anything that needs all of it (filters, counts, selecting, copying, charts) is held and says so until it is in. A small first file fetched before the full one is not enough: a speed test counts the first content as waiting for the large file.
- **A library loads when its feature is used.** A reader for Excel files, a map, a sample-data generator or a zip tool is fetched when someone picks that kind of file or opens that view, not with the page. A script that is needed for the first screen is deferred. A script in the page head with no `defer` stops the page from showing until it has downloaded and run.
- **A page that depends on a script still shows if the script fails,** and shows without waiting when scripting is off.
- **Status messages do not move the page.** A message only screen readers need is visually hidden. A message people must read has its own place near the control it is about.
- **Style sheets are linked from the page,** not pulled in by another style sheet with `@import`, which delays each one until the sheet before it has arrived.

Loading, empty and failure wording and recovery are in `errors-and-recovery.md`.

## How MarinOS meets this

The Show more pattern is in `marin-ui/docs/components.md`, "Long lists: Show more". The first items in the page: `marin-ui/docs/components.md`, "Large data: the first items in the page". Marin App Shell 2.12.3 and later notes scripts in the page head that block the page (`vendor/marinos/audit-a11y.py`). Marin App Shell 2.12.0 and later holds the page until its header is drawn, keeps `main` at least a screen tall, and holds a screen for a block marked `data-loading` until the app removes the attribute. See the shell's `docs/components.md`. A web font that replaces a fallback font can still move text; this is not yet solved.
