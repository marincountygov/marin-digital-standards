# Color and contrast

## Requirements

- Text and meaningful graphics meet contrast minimums: normal text, large text, icons/graphical controls, and focus indicators are each checked — a control that "looks" active but reads as disabled-contrast is a real failure, not a style choice.
- Text over images is checked the same way as text on a solid background; a background photo is not an exemption from contrast requirements.
- Never communicate status, meaning, or required state through color alone. A red dot next to "Required" needs the word "Required" too, not just the color.
- Charts and data visualizations use text labels, patterns, direct labeling, or shape — not color-coded legends alone — to distinguish series.
- **A tinted state meets 7:1 (WCAG 2.2 AAA, 1.4.6 Contrast (Enhanced)).** The text of a focused or hovered menu item, a pressed button or chip, a current tab, topic or step, and a status badge is checked against its *tint*, not the page background, in both themes, and is at least 7:1. Every tinted state uses `marin-ui`'s `--app-tint` (or `--app-tint-soft` on hover) behind `--app-accent-on-tint`: 7.6:1 or more in light and dark mode. Never mix an accent tint of your own or put the raw accent on a tint (about 3.8:1 in light mode); `scripts/check-contrast.js` and the App Shell's tests fail a rule that does.
- A link's words are at least 7:1 on the page and on a card, in both themes (`marin-ui`'s `--app-link`, which every plain link has).
- A pressed button shows that it is pressed with more than color, in forced-colors mode too.
- Action button text and status messages are at least 7:1 on their background.
- Check every color pair in both light and dark mode. A pair that passes in one theme can fail in the other (white text on the dark-mode accent, a light blue, is 1.7:1). Automated scanners such as Lighthouse test light mode only, so dark mode needs its own numeric check.
- `marin-ui`'s `scripts/check-contrast.js` checks the real color-token pairs in both themes (and runs in the App Shell's checks); add a pair to it when a new component puts one token color on another.
- Support forced-colors / high-contrast modes: graphics that rely on color (a gauge ring, a status dot) must still show their text and number there.
- When exact color values aren't available for review (e.g. reviewing a mockup or screenshot), flag contrast as needing validation rather than assuming it passes.

## WCAG mapping

1.4.3 Contrast (Minimum), 1.4.6 Contrast (Enhanced) for tinted states, links, action buttons and their messages, 1.4.11 Non-text Contrast, 1.4.1 Use of Color. See `wcag-2.2-mapping.md` for the full table.
