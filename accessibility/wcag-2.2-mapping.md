# WCAG 2.2 mapping

Marin requirements mapped to the WCAG 2.2 success criteria they satisfy. WCAG itself stays authoritative and external — this table exists so a requirement is actionable without anyone having to cross-reference the spec themselves for common cases. Not exhaustive; add a row when a new requirement needs one.

| Marin requirement | WCAG 2.2 criteria |
| --- | --- |
| Visible focus indicator on every interactive element | 2.4.7 Focus Visible, 2.4.11 Focus Not Obscured (Minimum) |
| Full keyboard operability, no traps | 2.1.1 Keyboard, 2.1.2 No Keyboard Trap |
| Logical, predictable focus order | 2.4.3 Focus Order |
| One `<h1>`, headings represent structure without skipping levels | 1.3.1 Info and Relationships, 2.4.6 Headings and Labels |
| Named landmarks when more than one of the same type exists | 1.3.1 Info and Relationships, 2.4.1 Bypass Blocks |
| Skip link to main content | 2.4.1 Bypass Blocks |
| Unique, meaningful page title | 2.4.2 Page Titled |
| Page language set, in-content language changes marked | 3.1.1 Language of Page, 3.1.2 Language of Parts |
| Text/icon/focus-indicator contrast meets minimums | 1.4.3 Contrast (Minimum), 1.4.11 Non-text Contrast |
| Information never conveyed by color alone | 1.4.1 Use of Color |
| Content reflows without loss at narrow viewport/zoom | 1.4.10 Reflow, 1.4.4 Resize Text |
| Target size and spacing for interactive controls | 2.5.8 Target Size (Minimum) |
| Visible label for every form field, not placeholder-only | 1.3.1 Info and Relationships, 3.3.2 Labels or Instructions |
| Required fields identified in text, not color alone | 1.4.1 Use of Color, 3.3.2 Labels or Instructions |
| Errors identified, specific, and associated with the field | 3.3.1 Error Identification, 4.1.2 Name, Role, Value |
| Error suggestions provided where known | 3.3.3 Error Suggestion |
| Entered data preserved after a validation error | 3.3.7 Redundant Entry |
| Confirmation step before critical/legal/financial submission | 3.3.4 Error Prevention (Legal, Financial, Data) |
| Dynamic updates communicated (status/alert regions) | 4.1.3 Status Messages |
| Focus managed on modal open/close and route change | 2.4.3 Focus Order, 4.1.2 Name, Role, Value |
| No auto-advancing carousels/content without user control | 2.2.2 Pause, Stop, Hide |
| Motion respects `prefers-reduced-motion` | 2.3.3 Animation from Interactions |
| Captions and transcripts for video/audio | 1.2.2 Captions (Prerecorded), 1.2.1 Audio-only and Video-only (Prerecorded) |
| Iframes/embeds have a meaningful `title` | 4.1.2 Name, Role, Value |
| A link says what it does: phone, email, file type and size, map, feed, outside site | 2.4.4 Link Purpose (In Context), 1.1.1 Non-text Content |
| A link that opens a new tab says so; outside links open in the same tab | 3.2.5 Change on Request, 3.2.2 On Input |
| Link icons are decoration and use the link's color | 1.1.1 Non-text Content, 1.4.11 Non-text Contrast |
| Map records are also available as a text list, with named, keyboard-operable markers | 1.1.1 Non-text Content, 1.3.1 Info and Relationships, 2.1.1 Keyboard, 4.1.2 Name, Role, Value |
| A map cluster is a named button operated with Enter and Space, and focus is not lost when it splits | 2.1.1 Keyboard, 4.1.2 Name, Role, Value, 2.4.3 Focus Order |
| A full-window map is a named modal dialog that Escape closes and returns focus from | 2.4.3 Focus Order, 4.1.2 Name, Role, Value, 2.1.2 No Keyboard Trap |
| Map pan and zoom do not need a drag or pinch alone, and do not trap page scrolling | 2.5.1 Pointer Gestures, 2.1.2 No Keyboard Trap |
| Accessible alternative to CAPTCHA | 1.1.1 Non-text Content |
| Documents (PDF/Office) have a tagged reading order and real structure | 1.3.1 Info and Relationships, 1.3.2 Meaningful Sequence |
| Canvas/dynamically-rendered graphics (charts, generated diagrams) have a text alternative reflecting actual content, kept current as data changes | 1.1.1 Non-text Content |
| Repeated per-item controls (one per list row/card) have distinguishing accessible names, not identical generic labels | 2.4.6 Headings and Labels, 4.1.2 Name, Role, Value |
| ARIA role/state matches the control's actually-implemented behavior, not a claimed pattern | 4.1.2 Name, Role, Value |
| Text of a tinted state (focused or hovered menu item, pressed button or chip, current tab or step, status badge) is at least 7:1 on its tint | 1.4.6 Contrast (Enhanced) |
| A link's words are at least 7:1 | 1.4.6 Contrast (Enhanced) |
| A card's name and checkbox are targets of at least 44 by 44 pixels | 2.5.5 Target Size (Enhanced) |
| Action buttons are separate, at least 44 by 44 pixels, at least 8 pixels apart | 2.5.5 Target Size (Enhanced), 2.5.8 Target Size (Minimum) |
| A menu closes when focus leaves it; nothing covers a focused control | 2.4.12 Focus Not Obscured (Enhanced), 2.4.11 Focus Not Obscured (Minimum) |
| An action button's focus ring is 2 pixels, outside the button, 3:1 | 2.4.13 Focus Appearance, 2.4.7 Focus Visible |
| Share's email link says what it does in its own words ("Email a link to this page") | 2.4.9 Link Purpose (Link Only) |
| Every action reports success or failure in a status line that stays until the next action; a failure says what to do | 4.1.3 Status Messages, 2.2.3 No Timing, 3.3.1 Error Identification, 3.3.3 Error Suggestion |
| A visible word on an action button starts its accessible name | 2.5.3 Label in Name |
| Expand is a named modal dialog that keeps focus inside and returns it on close | 2.4.3 Focus Order, 2.1.2 No Keyboard Trap, 4.1.2 Name, Role, Value |

See `standard.md` for the underlying principle each row supports, and `keyboard.md`/`focus.md`/`forms.md`/`color-and-contrast.md`/`documents.md` for the full requirement text.
