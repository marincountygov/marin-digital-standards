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

Write every description — an app's, a card's, a page's lede and any `<meta name="description">` — in plain language at an 8th-grade reading level, in active voice, with common words. No jargon, acronyms or system names a member of the public would not know. Don't restate the title, and don't pad it with filler like "This page…" or "A tool that…". A landing or index-style page gets exactly one description line — don't stack a second lede paragraph under a heading that just restates the subtitle already shown above it.

| Kind | Where it shows | Starts with | Length | Ends with a period |
| --- | --- | --- | --- | --- |
| App description | Marin OS catalog card, app header, the app's home page meta, GitHub About, README first line | a verb | 60 characters or less | no |
| Section card | home page card, and the lede and meta of the page it opens | a noun | 60 characters or less | no |
| Record page meta (a department, a job, a project) | meta only | as the data has it | 160 characters or less | yes |
| Record card text | lists of results | as the data has it | about two lines, cut by the shell | as the data has it |

- **An app description starts with a verb.** An app is a tool, so say what you can do with it: *Make a QR code for a County website*, *Search County job classes and pay rates*. Verbs to use: Find, Search, Browse, Explore, Read, Learn, Watch, Make, Turn, Hide, Zip, Open, Estimate, Use (and Ask, Build, Check, Compare, Get, Plan, Track, Write).
- **An app description is written once**, as `project.description` in the app's `marin.yml`. The meta, the header, the catalog, the GitHub About text and the README's first line use the same words.
- **A section card is a short noun phrase** with no period: *County projects*, *County departments, offices and other bodies*. A row of cards that each start with *Browse* reads badly. The page the card opens uses the same words as its lede and meta.
- **A record page's meta comes from its data**, never made up: the whole sentences that fit in 160 characters. When the first sentence alone is longer, use a built line: *Probation, a Marin County department.* Record text keeps the data's own words, including an organization's name.
- **No add-on clause.** Do not tack on a second idea after a comma (*County projects, with their news and outreach*). A comma only separates the items of a list.
- **No links.** A description is plain text. Do not link a word in it (*County* to the county's page); put a link to another page in the page's tabs, cards or Source section.
- **Marin County or the County, not County of Marin.** Use *County of Marin* only as an organization's name, such as the name of its record or a link to it.
- **Words to leave out:** CMS, SB272, AES, runtime, vendored, configured, delimited, leverage, utilize, and *view* (say what the person does: open, read, see).

The App Shell's `audit-descriptions.py` checks these in every app (length, period, first verb, County of Marin, blocked words, the meta and header against `marin.yml`, each home card against the page it opens) and notes text that reads above grade 8. Marin UI's `home.schema.json` checks a home page card's description.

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

## Where words live

Words are written in word lists, not in pages or scripts (`product-design/schema-first.md`). Write and review them there.

| Kind of text | Where it lives | Example |
|---|---|---|
| Same in every app | the App Shell's word list (`marin-app-shell/src/text.json`) | "Filters reset.", "Loading {app}…", the no-JavaScript line, the Share menu words |
| One app's screens | the app's word list (`text.json` next to the page) | "Upload", "Browse files", "Total staff attendees" |
| Parts the shell draws | the part's own schema file | `home.json`, `filters.json`, `search-sources.json`, `tabs.json`, `form.json` |
| Facts about things | the app's data or marin-data | department names, aliases, notes the owner asked for |
| App name, description, owner | `marin.yml` | as today |

- **Every app has the same no-JavaScript line and loading line:** "Turn on JavaScript to use {app}." and "Loading {app}…". When an app's people need more (what the tool needs, how long a large file takes), it adds one line under the standard line. It never replaces it.
- **One line, one spelling.** A line that means the same thing reads the same everywhere: "Couldn't …" for anything that failed ("Couldn't load …", "Couldn't create the ZIP"), "Try again" for a retry, "canceled" with one l, and an ellipsis as one character ("Preparing…"). A field's label and the help text that names it match ("Last name", not "Last Name").
- **Labels, tabs and buttons** have no period, are in sentence case and never say "view". The word list's schema checks this.
- **Exempt:** documentation, content that is itself the product (guides, SOPs, PMRs, course pages), messages only a developer sees, text inside a file the app produces, and one line marked `text-audit: allow` with a reason.

## Related standards

- `product-design/schema-first.md` for why words live in word lists and how that is checked.
- `plain-language.md` for organization, sentence structure, and the reasoning behind "answer the reader's question, don't just label the topic."
- `marin-digital-standards/accessibility/keyboard.md` and `focus.md` for the corresponding structural/operability requirements these labels attach to.
