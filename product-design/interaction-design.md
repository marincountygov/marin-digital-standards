# Interaction design

Turning a service into a concrete sequence of resident actions.

## Core rules

- Write steps in the order residents actually perform them, not the order the department processes them internally.
- Start each step with a verb.
- Keep each step to one action where possible.
- Separate required steps from optional, conditional, or follow-up ones.
- State what the resident needs *before* each step and what they receive *after* it.
- Never present a County back-office step as a resident step unless the resident must act on it.

## Buttons

- **Quiet by default.** A button that does something other than submit a form (Copy, Download, Share, Reset, Next) uses one shared quiet design: no fill, a border on hover. Only the button for the main result of a screen is solid blue or dark: the one that submits a form or finishes the task ("Anonymize and download," "Create encrypted ZIP"). A screen has at most one solid button. Choosing a file, clearing, resetting and the like are quiet. A call to action that opens a form is also solid.

## Action buttons

Compare, Copy, Download, Share, Bookmark, Print, RSS and Expand are the action buttons. One shared component draws them in every app (`<marin-actions>`, Marin App Shell 2.21.0 and later), so they look, read and behave the same everywhere. An app says which ones it wants and what they act on; it never builds them by hand. The shell's `audit-actions.py` lists any that are.

- **One order, always:** Compare, Copy, Download, Share, Bookmark, Print, RSS, Expand. Sort is its own group before them and Reset sits apart.
- **Only the designated buttons share the row.** A toolbar holds Sort, a choice of layout, the action buttons and a tool's own buttons, and nothing else: no dropdown, checkbox, search box, count, label or other text. Anything else goes on its own line below the buttons.
- **Every page has one group of page actions:** at least Share, Bookmark and Print, and Copy, Download, RSS and Expand where the page has something for them. The one exception is a home page with a search box, which has no action buttons. A search results page has Share, Bookmark and Print below its count.
- **On a results page** (filters beside a list or table with a count), the page actions sit with Sort in one toolbar above the results. There is no separate line of buttons at the top of the page. Share, Bookmark and Print stay when another view replaces the list (charts, a report builder, one record shown in place), either in the same toolbar or in the view's own. On any other page they are in one row directly below its H1.
- **Smaller groups for parts of a page,** each acting only on its part:
  - a list on a page that is not a results page: in its toolbar, after Sort (Copy, Download, Share, Bookmark, RSS, Expand)
  - a card: at its bottom right (Compare, Copy, Download, Share, each only when it has something to act on)
  - a table: directly above it, never below (Copy, Download, Expand)
  - a chart or an image: at its top right (Copy, Download, Expand)
  - a presentation: in its toolbar (Copy, Download, Print, Expand)
  - a map: above it (Copy, Download, Expand)
  - a section people quote: beside its heading or at its end (Copy, Share)
- **Show only what works.** A button that has nothing to act on is left out, never greyed out: no feed, no RSS; nothing to save, no Download.
- **Copy and Download offer the formats of what they act on,** in a fixed order. Copy offers Text, HTML and Markdown for anything with words, and JSON last for data: Text (tab-separated), HTML, Markdown, JSON for a table or list; Image, Text, Markdown, JSON for a chart; Text, Markdown, JSON for a map; Text, Markdown for an event; Image for an image. Download offers Text, HTML and Markdown for a page of words, and CSV and JSON for anything with data: CSV, JSON for a table or list, and for a page that holds one table or chart; PNG, SVG, CSV, JSON for a chart; CSV, GeoJSON for a map; the original file for an image; a calendar file for an event. A chart's CSV, JSON and Markdown hold its data. An app may add formats but leaves one out only when the thing has no such form (a code sample has no HTML). Several formats are one button with a menu ("Copy, choose a format"); one format is a plain button named for it ("Download PNG"). Text copies rich text for pasting into a visual editor; HTML and Markdown copy the source. A new function (Citation) is a new item in the menu it belongs to, never a separate button.
- **Share is a menu:** Copy link (the address, which holds the filters, sort and layout), "Email a link to this page" (worded so the link makes sense on its own), and on a phone, the phone's own share sheet. There is no separate Copy link button.
- **Bookmark helps the person bookmark the page in their own browser.** No browser lets a page add a bookmark itself, so the button gives the steps for the device ("Press Command and D to bookmark this page."). The app saves nothing. A bookmark is named by the page's title, so the title names the page first.
- **Print is its own button** (Print or save as PDF), never an item in the Download menu. Every page prints as its content alone.
- **Expand opens a table, chart, image, presentation, map, list or tool at the size of the screen,** with its own buttons still above it. It is named "Fullscreen" and "Exit fullscreen"; Escape closes it and focus returns to the button.
- **Icons only.** Every action button is an icon with no visible word, in every group and at every width. Each is named with `aria-label` and `title`, so screen readers say the name and a pointer shows it.
- **Space every button.** Each action button stands on its own with its own border, at least 44 by 44 pixels, at least 8 pixels from the next one (side to side and between rows), with 16 pixels between groups. Buttons are never joined edge to edge. An app does not change these sizes.
- **Every action says what happened.** Each group has a status line beside it that everyone sees and screen readers hear. A success is short ("Link copied.", "CSV file downloaded."). A failure is read at once, shows an alert icon with its words, and says what to do ("Couldn't copy. Select the text below and copy it yourself."); when a copy fails, the text appears in a box, selected, with focus on it. A message stays until the next action; it is never cleared on a timer. A card's messages are on the card, below its buttons, so they are in sight in a long list, and name the item. The words are the shell's, the same in every app.
- **Every icon button has an `aria-label` and a `title`, and a menu button reports `aria-expanded`.**

## Other buttons

- **Previous and Next carry an arrow on the outside:** a left arrow to the left of Previous and a right arrow to the right of Next. The arrows are decoration and hidden from assistive technology (`aria-hidden`).
- **Next is solid and Previous is quiet in a step-by-step flow.** In a report builder, wizard or guided workflow, the button that moves to the next step is the main action. It is the one solid button, keeps its words ("Next: coverage", with the next step's name in lowercase) and ends with a right arrow, drawn with `data-icon-end="arrow-right"`. Previous sits to its left as a quiet, icon-only button with a left arrow (`data-icon="arrow-left"`), 44 by 44 pixels, named by `aria-label` and `title` ("Previous: details"). The first step has no Previous and the last has no Next. The arrows are decoration.
- **Icon-only for repeated utility actions.** Reset, Undo and Redo, Add, Delete, Previous, and Show password show an icon and no text (action buttons follow "Words beside the icons" above). The name is set with `aria-label` and the same words appear as a hover tooltip (`title`).
- **Keep the words** on the one main action of a screen, on dialog buttons (Cancel, Close, Save, Discard changes), and on anything without a clear, familiar icon (Choose file, Generate password). A word button is still quiet unless it is the main action, and an icon may follow the word ("Learn more" with an arrow).
- **Danger is quiet until pointed at.** A button that deletes or discards turns red on hover and focus, and its name says what it removes. A confirmation dialog names the thing and uses words.
- **Cluster related buttons.** Buttons for related actions sit together in one labeled group, not scattered.
- **Space every button in a group.** Every group of buttons (action buttons, Sort, a choice of layout, Previous and Next) is separate buttons, each at least 44 by 44 pixels, at least 8 pixels apart. Do not join them edge to edge: people with limited fine motor control, a tremor, a stylus or wide fingers press the wrong one.
- **Tabs, filter chips and sort headers are not action buttons.** Tabs switch the view and show the chosen tab with `aria-selected`. Filter chips are toggles with `aria-pressed`. A sortable column header is a button that reads as the header text, with `aria-sort` on the header cell; the shell sorts the rows, sets `aria-sort` and says the new order ("Sorted by amount, high to low."), so an app writes none of it.
- **A button that opens a menu** (Copy, Download or Share) is an icon button with a caret, `aria-expanded` and `aria-controls`. A single action does not need a menu. A menu closes when focus leaves it, so it never covers what gets focus next.
- **A tinted state is 7:1.** The text of a focused or hovered menu item, a pressed button or chip, a current tab or step, and a status badge is at least 7:1 on its tint, using `marin-ui`'s `--app-tint` and `--app-accent-on-tint` (see `accessibility/color-and-contrast.md`).
- **A form does only form functions.** No decorative icons or other embellishments (see `forms.md`).

## Filtering, sorting and saying what is shown

Every page with a filter column beside a list of results looks and works the same, so people who learn one know the next. `marin-mentions` and `marin-reach` are the references.

- **Only a page with a list to search or filter has a filter column.** A page with nothing to filter has none, and a page opened from a catalog (a course, a note, a detail page) has none. Do not add one to match another app.
- **The filter column is drawn from one file, not written by hand.** Each app lists its filters in a `filters.json` that follows Marin UI's `filter-panel.schema.json`, and the shared App Shell draws the column: the title, search, Reset, the filter groups, the spacing, the scrolling and the keyboard and focus behavior are the same in every app because one component owns them. An app does not copy sidebar markup, and a check fails if it does.
- **The words come from that file.** Every group shows its name as a plural noun ("Departments", "Monitors", "Sources"). A group with nothing chosen reads "All" and the plural noun ("All departments"), never "Any status". Choices are read from the app's own data. No filter has a hidden name.
- **Filters are multi-select unless the choices exclude each other.** A filter lets people combine choices (checkboxes): an item shows when it has any chosen value in a filter, and it must match every filter that has a choice. A choice of one (a drop-down or radio buttons) is only for choices that cannot be combined because something confines them: a time range, a year, a version, a budget book. Themes, departments, categories and statuses are never a drop-down.
- **No placeholder text.** Search, and every other field, is named by its visible label, not by text inside the box.
- **The filter column is titled "Filter".** Just that word, with the Reset icon button beside it. Not "Filter Mentions", "Filter software" or "Filter vendors".
- **Search is the first field** in the filter column, labelled "Search". It never goes in the toolbar. It has no placeholder.
- **Sort is a group of icon buttons in the toolbar,** not a dropdown in the filter column, drawn by the shell's `<marin-sort>`; an app never writes Sort buttons. Each button is an icon only, named by `aria-label` and `title` ("Value, high to low", "Name, A to Z"), shows the chosen order with `aria-pressed`, and sits in a group labelled "Sort". The group comes first in the toolbar, before the action buttons. Offer a sort for each thing people compare: name (A to Z, Z to A), amount or size (high to low, low to high), date (newest, oldest), or an order of the app's own (Book order). A results list offers Sort whenever a person would want another order; leave it out only when the order is the content (a printed book, numbered steps) or the list is always short. When the order changes, screen readers hear it ("Sorted by name, A to Z."); the list itself shows it, so nothing is written on screen. Hide the group on a view with nothing to sort, such as charts.
- **Reset is only in the filter column,** beside its title. No Reset button, link or text goes in the results, the toolbar or a "no results" message.
- **Reset returns to the starting view.** The Reset icon in the filter column deselects every filter, clears the search, restores a choice of one to its default (the latest, even if that means opening another page), collapses every filter group and goes back to the first tab. It does not change sort or view.
- **One results line says what is on screen.** It sits under the tabs and above the toolbar and reads `24 results / District 1 / Past week`: "Last updated" on the line above it when the data has a time, then the count, then only the choices that narrow the list beyond how the page opens, in the filter column's order, the search words last in quotes. It always says "results", whatever the list holds. A choice that is on when the page opens, and "All …", are left out. A group with more than three values reads `a, b, c, +2 more`. Regular weight, nothing bold or italic; no Clear or Reset; no breakdown or totals (that is the Stats tab). It is the only count: no "N of M results", filter chips or buttons for it. A screen reader hears "24 results, filtered by Places: District 1, Time: Past week." once after a change, without the slashes. Copy of a list starts with the same line. The shell draws it (`<marin-results>`); an app writes none of its words.
- **The sort, the filters and the view are in the address,** so Share's Copy link and a bookmark bring back exactly what is on screen.
- **The column keeps accessibility so the app does not have to.** A field tabbed into view is never hidden under the pinned title; a long list scrolls inside the column; the count of results is announced once, after the person stops typing; a choice that cannot be used (a date range that ends before it starts) says why; no option is ever disabled, so every option stays reachable by keyboard; the column works at 320 px and with forced colors.
- **Service areas, departments and agencies run A to Z.** Wherever a list, table, card grid, chart or filter group names service areas, departments, divisions, agencies or other County bodies, they are in alphabetical order by name, and a list of them opens sorted by name ("Name, A to Z" is the pressed sort). Other sorts stay available. A chart titled as a ranking ("Largest departments") may order by amount. A page that reproduces a printed book (a schedule) keeps the book's order.
- **Stats shows only what is relevant to the filter.** A summary of the whole (such as the County overview) appears under Stats only while nothing narrows the selection (no search and no filter choice; the year is not a filter). Once a filter is chosen, Stats shows the figures for that selection alone.

## Search

Search finds things and opens them. (Narrowing a list already on the page is filtering, above.) It looks and works the same in every app, because one shared component draws it (`<marin-search>`, Marin App Shell 2.26.0). An app writes no search of its own.

- **The box is labelled "Search",** with no placeholder and no help text. On a home page it comes before the cards.
- **Every search has a results page** with its own address, so a search can be shared, bookmarked and gone back to. Pressing Enter on a home page opens it. Typing shows the best few results first.
- **Headings say which app the results open,** by the app's name, when a search covers more than one app. A search of one app groups results by kind.
- **An app's own results come first.** In MarinOS, the group with the best match comes first. Inside a group, the best match does.
- **A result says what it is:** its name, then its kind or what it is part of, then a line of text with the words marked. Two results never look the same.
- **Every result that is counted can be reached.** A long group ends with a button that shows the rest.
- **A failure never looks like no match.** "0 results" means nothing matched. When search could not load, it says so and offers to try again.
- **It works without a mouse, and is announced once.** Arrow keys move through results, Escape clears the box, and a screen reader hears the count after the person stops typing.
- **A search of one set of documents** shows its results in place, with no page of its own.

## Steps layout

A workflow of several steps, where the whole app is the sequence (a guided process, a wizard), shows the steps in a list, shows one step at a time, and says where the person is.

- **List the steps in a collapsible vertical column** beside the step. Number them in the words ("1. Prepare"), never in a circle or other shape. No icons or images in the list.
- **Say the state in words.** Each step reads "Completed", "Current" or "Up next". Color, bold weight and a bar on the edge may reinforce the words but never carry the meaning alone (WCAG 1.4.1). Every color pair, including the bar of a step that is up next, meets the contrast minimum in light and dark mode.
- **Completed means earlier, unless a step needs real input.** In a guided process the steps before the current one read as completed. In a tool where a step needs something real, such as a file, the app marks a step completed only when that input is there, and clears it when the person removes it; looking ahead completes nothing. Either way the app does not save progress.
- **Let people go anywhere.** Any step can be opened at any time, to go back or to skip ahead. Nothing is disabled.
- **Say what a step is waiting for.** A step that needs input from an earlier step that is not completed shows a short message in place of its content: what to do first, with a link to the step that gives it ("Upload a file first"). Each app writes its own message. The step keeps its heading, Previous and Next. On a narrow screen, where the open list sits above the step, choosing a step closes the list so the step is what shows.
- **Show a step's text in full.** A long prompt or passage is part of the page, not a scroll box inside it: a scroll box is hard to use with a keyboard and at 400% zoom.
- **End every step with Previous and Next,** made by the shared layout, not written by each app. They follow the button rules above, and in a steps layout they also meet these accessibility rules: Next shows its words, so its accessible name is its visible label (WCAG 2.5.3); Previous is icon-only and named "Previous: prepare" by `aria-label` and `title`; the arrows are decoration hidden from assistive technology; each target is at least 44 by 44 pixels with a gap between (2.5.8); both are real buttons in the tab order, in a navigation named "Previous and next step", after the step's content; a visible focus ring of at least 2 pixels, in forced colors too (2.4.7, 2.4.11); both keep a border in forced colors; the first step has no Previous and the last has no Next, and neither is ever disabled; no keyboard shortcut is added (2.1.4).
- **Show where the person is** with a line such as "Step 2 of 6: Analyze" and a progress bar. Announce a change of step once: move focus to the step heading and describe the heading by its position ("Step 2 of 6"), rather than also making the line a live region.
- **Give each step the same parts:** a heading, a one-line intro, then bordered sections for what to do, any fields or actions, and what comes next. Fields follow `forms.md`.
- **Add "On this page"** for the current step: links to its sections, in words that still make sense read alone. A link takes the person to its section: it scrolls there and moves focus to the section heading (WCAG 2.4.3).
- **Work without script and in print.** Without JavaScript every step shows and the list links jump down the page. Print shows every step.
- **Move focus to the step heading** when the person changes step, including with the browser's Back and Forward, and keep the step in the address so Back and shared links work.
- **Name the step in the page title,** such as "Marin Chat: Project spec: Resolve (step 3 of 6)", and restore the page's own title on any other tab (WCAG 2.4.2).

## Cards

- **One card.** Every card is the same surface in every app: a border, a soft shadow, and the same padding and corners. An app does not redraw a card's surface. A card whose colors change with a state (for example one that fades its edge while idle) changes them through the card's three color properties, not by restyling it. A card that holds one main thing may have more padding.
- **A card is for a thing a person picks.** Text a person reads (a document, an "On this page" list, a step's part) goes in a plain bordered box with no shadow, so a page of items and a page of reading look different at a glance.
- **Three sizes on a card, the same everywhere:** the name 1.25rem and bold, the text 1rem, a small line 0.875rem and regular weight.
- **The name opens the page of the thing.** A card has no badges except a status, shown with the shared status badge. A kind, category, type or department is text or a filter, not a badge.
- **A card shows a name, then a description or one or two figures.** One small line shows only when the name cannot tell two cards apart. Everything else is on the thing's own page.
- **The name and any checkbox are targets of at least 44 by 44 pixels.**
- **A card never opens in place.** It has no accordion and no form controls. The one exception is Marin Mentions, where a person clips stories.
- **An icon shows only when it tells cards apart:** when a list mixes kinds of things, or the cards are ways into a section. Every card in the list has one, or none does.
- **One function draws every card** (`marinCard`, Marin App Shell 3.0.0 and later). An app passes the data and never builds a card by hand. The shell's `audit-cards.py` lists any that are.
- **A list of cards** is one column with 1rem between cards, or two or three columns that become one on a narrow screen. Names on cards are written as a department's are, not in the capitals the data has.

## Pages opened from cards

- **One layout:** the name as the page's one main heading, with any status; one row of action buttons; facts; a section for each topic; related things as cards; the source last.
- **Nothing in the way:** no filter column, breadcrumbs, accordions, or text that explains the page.
- **One permanent address for each thing,** from its source's own id. The tab's title names the thing first.
- **Opening moves focus to the name. Back returns to the same card,** with the same filters, sort and scroll.

## Compare

- **Where a list has numbers worth comparing,** people can pick two or three things from their cards and see them in one table. It is off unless an app needs it.
- **A pick shows where it was made.** The card says what happened, with a link to the comparison once two are picked, and its button shows a check, not color alone.
- **The address holds the comparison,** so it can be shared and bookmarked.
- **Compare has one fixed set of fields.** Choosing measures and building a document belongs in Reports.

## Flow types

- **Linear flow** — every resident follows the same path. Example: check eligibility → gather documents → complete application → pay → submit → save confirmation → wait for review.
- **Branching flow** — the next step depends on eligibility, location, service type, fee status, prior approval, account status, or documentation. Write branches as explicit conditionals: "If [condition], [action]." Always include a "not sure" path to help.
- **Channel-choice flow** — the resident can complete the task online, by phone, by mail, by email, or in person. For each channel state who should use it, what they need, how long it takes, whether the result is the same, and what confirmation they receive.

## What makes a flow ready

A resident can complete it without needing to infer a missing prerequisite, internal process detail, timing, or recovery option. Concretely: can they tell what to do first · are steps ordered by resident action rather than department process · are hidden prerequisites surfaced · are required documents introduced before the form begins · is payment placed at the right point · does the flow explain what happens after submission · are exceptions and recovery paths visible · is every step actually necessary (no duplicate steps or repeated data entry).

## Related standards

- `service-design.md` — the journey a flow is drawn from.
- `forms.md` — the specific case of a transactional flow (form, payment, upload).
- `marin-digital-standards/accessibility/keyboard.md` and `focus.md` — the corresponding operability requirements once a flow becomes an actual interface.
