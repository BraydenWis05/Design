# Components: how to design the common pieces

Read this when building a specific UI element. Each section covers what good looks like, common mistakes, and how to make it belong to the source object instead of a component library.

---

## Buttons

**Good:**
- Label says the action: "Save changes", "Book table", "Send invoice". Not "Submit", "OK", "Click here".
- Sentence case, 1–3 words.
- One primary button per view or section. Secondary actions are visibly quieter (outline, text-only, muted).
- Clear states: hover, focus, active (pressed), loading, disabled.
- Height 40–48px on desktop, 44–52px on touch. Horizontal padding about 1–1.5× the height.
- Icon + label is clearer than icon alone. Icon goes before the label for most actions, after for "next"/"external" (→, ↗).
- In dialogs, keep the primary action in a consistent position across the whole product.

**Mistakes:** two primaries fighting; ghost buttons for the main action; disabled with no explanation; label changes width while loading (fix with a min-width or keep the label and add a spinner); "Cancel" styled the same as "Delete".

**Make it the object's:** a ticket-stub button with a perforated edge; a rubber-stamp press (scale down on active); a keycap with a bottom border that compresses; a pill only if the object has pills.

---

## Links

- Underlined in body text. Elsewhere (nav, cards) the context must make it clearly clickable.
- Descriptive text; never "here".
- External and download links marked.
- Visited state for content-heavy sites.
- Hover/focus changes something visible (underline thickness, color, background).

---

## Forms and inputs

**Field anatomy:** label (above) → optional hint → input → error message (below, replacing or adding to the hint).

- Label above the input for scanning and for mobile. Left-aligned labels only for dense desktop forms that people fill often.
- Input width hints at the expected length: postcode short, address long.
- Visible boundary on inputs (3:1 contrast). A bottom-line-only input can work if the object calls for it (a form on a paper ledger), but must stay obviously editable.
- Mark optional fields "(optional)" when most are required; avoid asterisk-only marking.
- One column. Group related fields with headings or fieldsets.
- Validate on blur, not on every keystroke (except things like password rules, shown positively as they're met).
- Error text says how to fix: "Enter a date like 14/12/2026".
- Never clear what was typed.

**Selection controls:**
| Choice | Use |
|---|---|
| One of 2–5 options | Radio buttons (all visible) or segmented control |
| One of many | Select, or searchable combobox for 15+ |
| Many of a few | Checkboxes |
| On/off with immediate effect | Switch |
| On/off that applies on save | Checkbox |
| A number in a small range | Stepper or slider (slider only when precision doesn't matter) |

---

## Cards

- Use cards when items are **peers** that are browsed and compared (products, articles, people). Not as a container for every section of a page.
- Make the whole card clickable when it leads one place (one link with a stretched pseudo-element, not nested links).
- Consistent internal order: media → title → meta → description → action.
- Plan for variable content: long titles, missing images, no description.
- Distinguish cards from the background by a border, a background shift or space, not automatically by a shadow.

**Make it the object's:** a library catalog card with a punched hole; a seed packet with a flap; a polaroid with a thick bottom edge; a specimen label with a pinned corner.

---

## Navigation

- **Top bar** for sites with few sections; **side nav** for apps with many sections or deep hierarchy; **bottom tabs** for mobile apps.
- 5–7 top-level items max.
- Current location always visible (and `aria-current="page"`).
- Labels are nouns people would use, not internal team names.
- Logo top-left links home.
- Search prominent on content-heavy sites.
- Breadcrumbs for deep hierarchies (all crumbs except the current one are links).
- Sticky headers: keep them short, or hide on scroll down and reveal on scroll up.

---

## Tabs

- For switching between views of the same thing, at the same level. Not for sequential steps (use a stepper) or for navigation between unrelated pages.
- Active tab clearly marked by more than color.
- Short labels; don't wrap tabs onto two lines. On mobile, scroll them horizontally.
- Keyboard: arrows move between tabs.

---

## Modals and dialogs

- Use sparingly: they interrupt. Good for confirmation of destructive actions, short focused tasks, and things that must be answered before continuing.
- Not for: long forms, content people need to compare with the page behind, marketing popups.
- Title says what it's about; primary button says the action.
- Close with ×, Escape, and (for non-critical ones) clicking the backdrop.
- Focus moves into the dialog and returns to the trigger on close. Use `<dialog>`.
- On mobile, consider a bottom sheet instead.

---

## Tooltips and popovers

- Tooltips: short, supplementary text. Never the only place for important information (not visible on touch).
- Appear on hover **and** focus, with a short delay (~300ms), dismiss with Escape.
- Popovers for richer content or actions; open on click.

---

## Tables

- Use for data people compare across rows and columns.
- Left-align text, right-align numbers, use tabular numerals.
- Header row stays visible when scrolling long tables (`position: sticky`).
- Zebra stripes or hairline rules, not both, and only if they help.
- Row hover highlight for wide tables.
- Sortable columns show their sort state.
- Don't wrap short values; truncate long text with a way to see it all.
- Mobile: horizontal scroll inside a container, freeze the first column, or restructure.
- Empty, loading and error states.
- Bulk actions appear when rows are selected.

**Make it the object's:** a ledger with ruled lines and a red margin; a train timetable with bold times and condensed destinations; a lab results sheet with reference ranges.

---

## Lists

- Consistent row height and structure.
- Most important info first, on the left.
- Secondary info muted or right-aligned.
- Actions on the row: visible for primary, in a menu for the rest. Not hover-only on touch.
- Long lists: search, filters, pagination or virtual scrolling.

---

## Search

- A visible input on content-heavy sites, not just an icon.
- Wide enough for a typical query (27+ characters).
- Suggestions as you type for large catalogs.
- Results page repeats the query, shows the count, highlights matches.
- **No results:** suggest corrections, broader terms, or popular items; never a dead end.

---

## Empty states

Three kinds:
1. **First use:** explain what will appear here and give one clear action to add the first item.
2. **User cleared it:** a quiet confirmation ("Inbox zero") can be a small reward.
3. **No results:** say why and how to broaden.

A good empty state is one of the best places for the product's voice and the source object's personality.

---

## Loading

- Skeletons for content with known shape.
- Inline spinners in buttons for actions.
- Progress bars with real progress for long tasks.
- Don't show indicators for very short waits (< 300ms).
- Never block the whole screen for a partial update.

---

## Notifications and alerts

| Type | Use | Persistence |
|---|---|---|
| Inline message | Feedback about a specific field or section | Until resolved |
| Banner | Page- or app-level info (outage, trial ending) | Until dismissed or resolved |
| Toast | Brief confirmation of an action | Auto-dismiss 4–6s, with Undo if relevant |
| Dialog | Must be answered now | Until answered |

Status colors always paired with an icon and text.

---

## Badges and tags

- Badges: counts or status ("3", "Draft", "Overdue"). Small, few.
- Tags: categories people can filter by; can be removable.
- Not as decoration above headlines.

---

## Pagination and infinite scroll

- **Pagination** for goal-oriented browsing (search results, catalogs): people can return to a position and reach the footer.
- **"Load more"** button as a middle ground.
- **Infinite scroll** only for feeds with no end goal, and keep the footer reachable some other way.

---

## Error pages (404, 500)

- Say plainly what happened.
- Offer a way forward: search, home, popular links.
- Keep the site's navigation.
- A bit of personality is welcome here, in the object's voice.

---

## Onboarding

- Let people do the real thing as soon as possible.
- Teach in context (empty states, a hint the first time a feature appears), not in a 5-screen carousel people skip.
- Ask only what you need to personalize; let people skip.
- Show progress if there are multiple steps.

---

## Checkout and payment

- Guest checkout. Offer an account after purchase.
- Clear "added to cart" feedback; the cart stays visible with a checkout button.
- Cart summary: items, quantities, images, editable, **full price including shipping and tax** as early as possible. Surprise costs are the top reason people abandon.
- Progress indicator through the steps.
- Ask for payment details last.
- Show security signals near the payment fields (familiar payment logos, a short reassurance), not as clutter everywhere.
- Support autofill and wallet payments.
- Clear confirmation page and email with order number and next steps.
