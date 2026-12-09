# 2026-12-09 — Copy and Download offer the same formats everywhere

- Copy offers Text, HTML and Markdown for anything with words, and JSON for anything with data (a list, a table, a chart, a map).
- Download offers Text, HTML and Markdown for a page of words, and CSV and JSON for anything with data, including a page that holds one table or chart.
- A chart copies and downloads its data, not only its picture: Markdown, CSV and JSON next to Image, PNG and SVG.
- An event and a map copy Markdown too.
- An app leaves a format out only when the thing has no such form (a code sample has no HTML).
- Share is unchanged: Copy link and "Email a link to this page".

Affected standards:

- `product-design/interaction-design.md` ("Action buttons")
- `product-design/text-characters-copy-and-upload.md` ("Saving files")

Implementation: Marin App Shell 3.5.0 (`<marin-actions>` formats, chart data, `audit-actions.py`).
