# Bad UI: common usability failures

Slop (ai-slop.md) is about looking generic. This page is about **not working**. A page can be original and still be broken. Check for these every time.

Each item: **the problem**, **why it hurts**, **the fix**.

---

## Navigation and wayfinding

1. **No clear "you are here".** Active nav item looks like the others. People get lost. → Show the current page in nav (weight, underline, color + `aria-current="page"`).
2. **Logo doesn't go home.** Breaks a 25-year-old convention. → Make it a link to `/`.
3. **Hamburger menu on desktop.** Hides navigation that has room to be visible; usage drops sharply. → Show top-level links when there's space.
4. **Mystery-meat navigation.** Icons without labels. People have to hover to find out. → Label icons, except universally known ones (search, close, menu), and even those need accessible names.
5. **Breadcrumbs that aren't clickable,** or whose last item is a link to the current page. → All but the current crumb are links.
6. **Too many top-level items.** More than ~7 and people stop scanning. → Group.
7. **Back button broken by single-page apps.** → Every view that feels like a page gets a URL; preserve scroll position.

## Links and buttons

8. **Links that don't look like links.** Same color as text, no underline. → Underline body links, or at least a strong color difference plus underline on hover/focus.
9. **"Click here" / "Read more" links.** Meaningless out of context and to screen readers. → Link the descriptive words.
10. **Buttons that look like labels, labels that look like buttons.** → One clear style for clickable things, never reused for non-clickable.
11. **Two equally loud buttons.** "Cancel" and "Delete" in the same style. → One primary action per view; secondary actions quieter.
12. **Primary action only visible on hover.** Invisible on touch and to people who don't know to hover. → Always visible.
13. **Disabled button with no explanation.** People can't tell what's missing. → Keep it enabled and explain on click, or show what's required next to it.
14. **Destructive action with no confirmation or undo.** → Prefer undo ("Deleted. Undo"). Confirm only for irreversible, high-cost actions, and name the thing in the dialog ("Delete 'Q3 report'?").
15. **Opening links in new tabs unasked.** Breaks back button. → Only for things that would lose work (mid-form help links) or files like PDFs; mark them.
16. **Tiny tap targets.** → 44×44px minimum hit area.

## Forms

17. **Placeholder used as label.** Disappears when typing; low contrast; people forget what the field was. → Real `<label>` above the field.
18. **Errors only after submit, at the top of the page.** → Validate on blur, show the error next to the field, say how to fix it.
19. **Error messages that blame or confuse.** "Invalid input." → "Postcode should look like SW1A 1AA."
20. **Clearing the form after an error.** → Never lose what people typed.
21. **Asking for things you don't need.** Every extra field costs completions. → Cut. Make the rest optional only if they truly are.
22. **Wrong input types.** Number keyboard missing for phone, no email keyboard. → `type="email"`, `inputmode="numeric"`, `autocomplete` attributes.
23. **Splitting things people think of as one.** Phone number in three boxes, dates in three dropdowns. → One field, accept many formats.
24. **Required fields not marked,** or marked only by color. → Mark optional fields instead if most are required, in text.
25. **Password rules shown only after failure.** → Show them up front; show which are met as people type.
26. **Dropdown for a list of 3 options or 200 countries without search.** → Radios for ≤5, searchable combobox for long lists.
27. **Forced account creation before checkout.** → Guest checkout; offer account after.

## Feedback and state

28. **Nothing happens on click.** No pressed state, no spinner. People click again. → Instant visual response, disable while processing.
29. **Spinner with no end for long tasks.** → Progress with steps or percentage; let them leave and notify.
30. **Silent success.** Did it save? → Confirm briefly in place.
31. **Toasts for important errors that vanish in 3 seconds.** → Errors stay until dismissed or fixed.
32. **Empty states that are just blank.** → Explain what goes here and how to add the first one.
33. **Loading layout shift.** Content jumps when images or ads load; people mis-click. → Reserve space (`aspect-ratio`, width/height on images, skeletons).
34. **No offline/failed state.** → Show what failed and a retry.

## Reading and content

35. **Low-contrast text.** Light grey on white, text over busy images. → 4.5:1 minimum for body; overlay or scrim for text on images.
36. **Long lines.** 150-character lines are hard to track. → `max-width: 65ch`.
37. **Centered paragraphs.** Ragged left edge is hard to read. → Left-align anything longer than two lines.
38. **Justified text on the web.** Rivers of space, no hyphenation. → Left-align, or justify only with `hyphens: auto` in narrow columns.
39. **All caps for long text.** Slower to read. → Caps only for short labels, with added letter-spacing.
40. **Walls of text.** → Headings, short paragraphs, lists, bold the key phrase.
41. **Lorem ipsum in the final design.** Hides layout problems with real content (long names, short names, missing images). → Real or realistic content.
42. **Jargon and internal names.** → Words users use.

## Interruption

43. **Popup on arrival.** Newsletter/cookie/chat stacked before the page is even read. → Nothing on arrival. Ask after people show interest.
44. **Auto-playing video with sound.** → Never.
45. **Auto-rotating carousels.** Content moves before it's read; low engagement past slide 1. → Static, or user-controlled only.
46. **Scroll hijacking.** Custom scroll speed or snap-per-section. → Native scroll.
47. **Sticky headers that eat half a phone screen.** → Small, or hide on scroll down, show on scroll up.
48. **Chat widget covering content or buttons.** → Keep it out of the way of primary actions.
49. **Confirmshaming.** "No thanks, I don't like saving money." → Neutral decline text.

## Dark patterns (never)

50. Pre-checked opt-ins, hidden costs added at the last step, fake countdown timers, fake scarcity ("Only 2 left!" that never changes), hard-to-cancel subscriptions, disguised ads, trick questions with double negatives. These harm users and often break the law.

## Mobile

51. **Desktop layout shrunk down.** → Design the small screen first.
52. **Hover-dependent features.** → Everything reachable by tap.
53. **Pinch-zoom disabled.** → Never set `user-scalable=no`.
54. **Fixed elements covering the keyboard or content.** → Test with the keyboard open.
55. **Horizontal scroll by accident.** → Nothing wider than the viewport; test at 320px.
56. **Key actions at the top of tall screens.** Hard to reach with a thumb. → Primary actions near the bottom on mobile.

## Accessibility (see accessibility.md for more)

57. **No visible focus.** `outline: none` with no replacement. → Visible, high-contrast `:focus-visible` style.
58. **Divs as buttons.** Not keyboard reachable, not announced. → `<button>` and `<a>`.
59. **Images without alt text,** or decorative images with alt text. → Meaningful alt for content images; `alt=""` for decorative.
60. **Color as the only signal.** Red/green status with no text or icon. → Add text or shape.
61. **Motion that can't be turned off.** → Respect `prefers-reduced-motion`.

---

## Using this page

When reviewing a design, go section by section and list every violation with its number. Fix all of 1–61 that apply before handing off. When something here conflicts with the source object's look, the fix wins and the look adapts.
