# Responsive and mobile

Read this for any web page (all of them are seen on phones) and for anything designed mainly for small screens.

---

## 1. Mobile first

Design the smallest screen first, then add as space allows.

- It's easier to scale up than down. Starting small forces you to decide what really matters (see the ranking in hierarchy-and-space.md).
- It pairs with **progressive enhancement**: a solid base that works everywhere, extra features where supported.
- More than half of web traffic is on phones. The phone layout is often *the* layout.

Desktop isn't "the phone layout, wider". Use the space: side-by-side content, visible navigation, more density.

---

## 2. Layout techniques

### Fluid by default
- Percentages, `fr`, `minmax()`, `clamp()` instead of fixed widths.
- Images: `max-width: 100%; height: auto;` and always set `width`/`height` attributes (or `aspect-ratio`) to prevent layout shift.

### Intrinsic layouts that need no breakpoints
```css
/* As many columns as fit, each at least 16rem */
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(16rem, 100%), 1fr)); gap: var(--gutter); }

/* Sidebar that wraps under content when too narrow */
.with-sidebar { display: flex; flex-wrap: wrap; gap: var(--gutter); }
.with-sidebar > aside { flex-basis: 18rem; flex-grow: 1; }
.with-sidebar > main  { flex-basis: 0; flex-grow: 999; min-width: 55%; }
```

### Breakpoints from content, not devices
Add a breakpoint where the layout starts to look wrong, not at "iPhone width". Typical results land around 40em, 64em, 80em, but let the content decide.

### Container queries
Components adapt to the space they're given, not the screen:
```css
.card-wrap { container-type: inline-size; }
@container (min-width: 32rem) { .card { display: grid; grid-template-columns: 1fr 2fr; } }
```

### Fluid type and space
Use `clamp()` for type (see typography.md) and section padding so things scale smoothly instead of jumping.

---

## 3. Navigation on small screens

Options, roughly best first for most sites:
1. **Show it:** if there are 3–5 items, just show them (maybe scrolling horizontally).
2. **Bottom tab bar** (apps, 3–5 top destinations): thumb-reachable, always visible.
3. **Priority+:** show what fits, put the rest in "More".
4. **Hamburger/drawer:** fine for many items, but hidden nav gets used less. Label it "Menu" for clarity.
5. **Full-screen overlay menu:** for sites where nav is secondary.

Rules:
- The current section is always clear.
- Space links far enough apart to tap accurately.
- Search is easy to reach if the site is big.
- Don't put critical actions only inside the hidden menu.

---

## 4. Thumbs and reach

On a large phone held in one hand, the bottom-middle of the screen is easy to reach; the top corners are hard.

- Primary actions near the bottom (sticky action bar, bottom sheet, bottom tabs).
- Destructive actions out of the easy zone.
- Avoid tiny targets in corners.
- Tap targets ≥ 44×44px, ≥ 8px apart.

---

## 5. Touch, not hover

- Nothing important depends on hover. Hover can enhance; it must not reveal.
- Use `@media (hover: hover)` for hover-only styles so sticky hover states don't appear on touch.
- Give immediate visual feedback on tap (`:active`).
- Respect platform gestures (swipe back, pull to refresh). Don't hijack them.
- Swipe actions need a visible alternative.

---

## 6. Forms on phones

- Single column.
- Labels above fields.
- Correct keyboards: `type="email"`, `type="tel"`, `inputmode="numeric"`, `inputmode="decimal"`.
- `autocomplete` everywhere so autofill works.
- Input font-size at least 16px (stops iOS auto-zoom).
- Keep the submit button visible when the keyboard is open, or easy to scroll to.
- Avoid dropdowns for short lists; use large radio buttons or segmented controls.
- Use native date and time pickers unless there's a strong reason not to.

---

## 7. Content on small screens

- Same content as desktop, not a cut-down version; people expect to find everything. Reorganize instead of hiding.
- Shorter headlines; 8 words of display type become a 6-line block.
- Collapse long secondary sections (accordions), not primary content.
- Tables: let them scroll horizontally inside a container with a visible hint, or restructure into stacked cards for simple tables.
- Images: crop for the small screen (art direction with `<picture>`), don't just shrink a wide image until the subject is a dot.

---

## 8. Performance is design

On phones, especially on slow networks, speed *is* the experience.

- Serve responsive images: `srcset` + `sizes`, modern formats (AVIF/WebP), lazy-load below the fold (`loading="lazy"`), but not the hero.
- Limit web fonts: 2 families, few weights, subset, `font-display: swap`, preload the main one.
- Avoid huge JS for simple pages.
- Reserve space for everything that loads late (images, embeds, ads) to avoid layout shift.
- Targets: Largest Contentful Paint < 2.5s, Interaction to Next Paint < 200ms, Cumulative Layout Shift < 0.1.

---

## 9. Viewport and safe areas

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```
- Never disable zoom (`user-scalable=no`, `maximum-scale=1`).
- Use `env(safe-area-inset-*)` for content near notches and home indicators.
- Use `100dvh` (dynamic viewport height) instead of `100vh` for full-height sections, so mobile browser bars don't cut them off.

---

## 10. Testing

- Real phones, not only the desktop emulator: one small Android, one iPhone.
- 320px width minimum.
- Landscape.
- With the keyboard open.
- On a throttled connection ("Slow 4G" in DevTools).
- Outdoors or with screen brightness low, for contrast.

---

## 11. Checklist

- [ ] Designed small-first; desktop uses the extra space.
- [ ] No horizontal scroll at 320px.
- [ ] Breakpoints set by content; components use container queries where useful.
- [ ] Navigation clear, current page visible, targets ≥ 44px.
- [ ] Primary actions in thumb reach.
- [ ] Nothing depends on hover.
- [ ] Forms use the right keyboards, autocomplete, 16px inputs.
- [ ] Images responsive, sized, lazy below the fold.
- [ ] Zoom allowed; safe areas and dynamic viewport handled.
