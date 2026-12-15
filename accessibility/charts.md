# Charts

A chart shows numbers as shapes. Everything it shows must also be reachable as words and numbers, with a keyboard, without vision, and without color. Every MarinOS chart comes from the App Shell's shared chart component (`marincharts.js`, see `marin-ui/docs/components.md`, "Charts"), which meets these requirements; no app draws its own.

Charts meet WCAG 2.2 AA, and the AAA rules that apply to them.

## Requirements

- **Text alternative (1.1.1).** A chart has a name (its title) and a sentence with the real result ("Largest: Marin IJ at 120, of 5 shown"), never a generic caption. The sentence is shown under the title for everyone, not hidden for screen readers alone.
- **Made from the data, by code.** The sentence and the readout's words are worked out from the numbers on every redraw. They are never written by hand or by AI, and an app cannot pass its own: a written sentence goes stale when the data changes, and a sentence the data does not prove is not allowed.
- **Data table.** Under every chart is a closed "Data table" (a native `details`) with the same numbers in a table that sorts by any column (1.3.1). It opens for printing. It is left out only when the same table is right beside the chart.
- **Where you are (1.3.1).** The readout says where the point is ("3 of 30") and, on a line, the change from the point before ("up 4 from Nov 2").
- **Units (3.3.2, 1.3.1).** When the title does not say what the numbers count, the chart names its unit on the value axis ("Mentions per day").
- **Not color alone (1.4.1).** Series are named directly where there is room (at a line's end, on the first group of bars or columns), or in a legend in the same order as the bars, and each line has its own dash. No texture fills (`brand/color.md`).
- **Brand colors.** Series use County palette colors only, the fewest the question needs (`brand/color.md`, "Charts and diagrams").
- **Contrast.** Words in a chart are 7:1 on the card (1.4.6). Bars and lines are 3:1 against the card, in light and dark (1.4.11).
- **Values without hover.** Exact values are on the chart where they fit (at the end of a bar), and every chart has a readout that works with a mouse, a tap and the arrow keys, so each value, its margin of error and its place can be read the same way on every chart. The chart is one tab stop, not one per point (2.1.3).
- **Hover content (1.4.13).** The readout can be closed with Escape and stays until the person moves on.
- **Focus (2.4.13).** The chart's focus outline is thick and clear.
- **Zoom and reflow (1.4.4, 1.4.10).** Nothing is lost or cut off at 320 CSS pixels wide or with 200% text. Long names wrap; they are never cut.
- **Motion (2.3.3).** No animation.
- **High contrast.** In Windows high contrast mode, marks and words take the system colors.
- **Print.** A printed chart shows its Data table, open, and no readout.
- **Copy and Download.** A chart copies and downloads its data (CSV, JSON, Markdown), not only its picture. The picture carries the title and the card's background, so it explains itself when pasted.

## Testing

Run the automated checks (axe-core in light and dark), then by hand: keyboard only, VoiceOver with Safari, NVDA with Firefox or Chrome, a phone, 320 pixels wide with 200% text, and high contrast mode. Do not say a chart meets AAA until it has been tested by hand with both screen readers.
