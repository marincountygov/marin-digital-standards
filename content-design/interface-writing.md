# Interface writing

Headings, links, buttons, and descriptions — the short strings that make up an interface rather than a document body.

## Headings

Use AP-style sentence case for every heading — page titles, section and sub-section headings, and card/document titles alike:

- Capitalize only the first word, proper nouns, and acronyms/official names.
- Don't capitalize an ordinary word just because it's in a heading.
- No ending period.

This applies to the whole heading hierarchy of a page, not just the page title — a document's `h1`, its `h2` section headings, and any `h3` step or sub-item headings all follow the same rule. Interface labels (buttons, form labels, navigation-item labels) use plain sentence case the same way — no stylized all-caps (`text-transform: uppercase`) as a default emphasis or wayfinding device.

Keep heading text in sync across views of the same content — if a document's section/step titles also drive another rendering (a Flow view, a generated PDF, a search index), update every rendering together, not just the primary one.

## Descriptions

Write every card, list, and page description — the short body text under a title, and any `<meta name="description">` — as one sentence in plain language at roughly a 9th-grade reading level: short sentence, common words, no jargon, acronyms, or internal system names the reader wouldn't already know. Don't restate the title, and don't pad it with filler like "This page describes...". A landing or index-style page gets exactly one description line — don't stack a second lede paragraph under a heading that just restates the subtitle already shown above it.

Keep descriptions short and the same length across apps:

- **A card description is a short phrase**, at most 60 characters, with no period: *County projects*, *County departments, offices and other bodies*. The lede of the page the card opens uses the same words.
- **Active voice, plain words.** Say what is there, not what the page does with it.
- **No add-on clause.** Do not tack on a second idea after a comma (*County projects, with their news and outreach*). A comma only separates the items of a list.
- **No links.** A description is plain text. Do not link a word in it (*County* to the county's page); put a link to another page in the page's tabs, cards or Source section.
- **Marin County or the County, not County of Marin.** Use *County of Marin* only as an organization's name, such as the name of its record or a link to it.

Marin UI's `home.schema.json` checks a home page card's description (length, no period at the end, no *County of Marin*).

## Links

Good link text names the destination or the action, not the mechanism of clicking: *"Apply for a building permit"* or *"Download the appeal form"*, never *"Click here"* or *"Read more"* on their own, and never a raw URL in body text unless the URL itself is what's needed. If two links on the same page have the same visible text but go to different places, add enough distinguishing text that they're not identical when read out of visual context (e.g., by a screen reader jumping link to link).

A link says what it does before anyone uses it. The App Shell adds the words and icon; the writer's part is the link text and, for a file, its size:

- **A file link names its type, and its size when the data has it:** *"Adopted budget (PDF, 4.2 MB)"*. The shell adds the type to the visible text unless the link text already names it (*"Download the CSV"*). Never guess a size.
- **A phone link shows the number as people read it** (*415-473-6528*) and dials `tel:+14154736528`. An email link shows the address or says who it reaches (*"Email the Finance team"*).
- **Outside links open in the same tab.** Only a feed or a map opens a new tab, and it says so. Do not write *"(opens in a new tab)"* or *"(external link)"* yourself: the shell adds the hidden words and the icon.
- **MarinOS apps and marincounty.gov are this site**, so their links get no outside-site icon.

A link that opens another MarinOS app on the same subject reads *"{subject} on {app name}"*: *"Community Development Agency on Marin Budget"*. A link from a Dashboard section to its tab reads the tab's name (*"Mentions"*), not *"All Community Development Agency Mentions"*.

## Browser tab titles

An app's home page title is *"{app name} | Marin County"* (*"Marin Pulse | Marin County"*), never *County of Marin*. A page below it is *"{page} | {app name}"* (*"Places | Marin Pulse"*). The App Shell's `audit-header.py` checks the home page title.

## Buttons and calls to action

Button text describes the action it performs — *"Submit application,"* not *"Submit"* alone if the page has more than one thing being submitted; *"Save draft"* vs. *"Send"* when both exist. Avoid vague action text (*Submit, OK, Click here*) when a more specific verb phrase is available.

Do not use "view" in button or link text (*View details*, *View all*, *View learning set*). Name the action or destination instead. When a card has one destination, make its title the link, as on the MarinOS home page, rather than adding a separate button.

## Related standards

- `plain-language.md` for organization, sentence structure, and the reasoning behind "answer the reader's question, don't just label the topic."
- `marin-digital-standards/accessibility/keyboard.md` and `focus.md` for the corresponding structural/operability requirements these labels attach to.
