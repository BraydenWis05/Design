# Design systems and style guides

Read this when the work is bigger than one page: a product, an app, a multi-page site, or anything other people will extend.

A single page can live on one token comment at the top of its CSS. A product needs a written system, or each new screen drifts a little from the last until the whole thing looks like five products.

---

## 1. Why bother

- **Visual consistency:** colors, type, spacing, motion and load behavior add up to one product.
- **Context:** a good guide explains *when* to use something, not only what it looks like (tabs vs. a scrolling page, a modal vs. inline editing).
- **Shared vocabulary:** the team agrees what a "card", "panel", "sheet" and "drawer" are. Shared words prevent drift.
- **Faster work:** new screens are assembled, not re-invented.
- **Code standards:** developers can see if new code deviates from existing patterns.
- **Onboarding:** new people learn the rules from one place.

---

## 2. Four kinds, from loose to strict

Build them in this order. Each one feeds the next.

### Mood board
A loose collection: the source object, photos, textures, type specimens, other designs (not to copy, to point at qualities). For agreeing on direction quickly, before anyone draws a screen.

### Style tile
One sheet showing: the palette, type at a few sizes, a button, a link, a form field, a card, an icon or two, a texture sample. Not a page layout. For agreeing on details before full pages exist. Cheap to make 2–3 variations and compare.

### Brand guide
Logo usage, voice and tone, photography and illustration style, color and type at a brand level. Often already exists; the product system should respect it.

### Front-end style guide / component library
Real components in code with real tokens. The source of truth for the product.

---

## 3. What goes in a front-end system

### Foundations (tokens)
Tokens are named values. Name them by **role**, not by value, so they survive changes.

```css
:root {
  /* Source: hardware store paint-chip card
     ...rest of the token comment... */

  /* Color */
  --surface: ...;
  --surface-2: ...;
  --ink: ...;
  --ink-muted: ...;
  --rule: ...;
  --accent: ...;
  --accent-ink: ...;
  --success: ...; --warning: ...; --danger: ...;

  /* Type */
  --font-display: ...;
  --font-text: ...;
  --font-mono: ...;
  --text-sm: ...; --text-base: ...; --text-lg: ...; --text-xl: ...; --text-display: ...;
  --leading-tight: 1.1; --leading-body: 1.55;

  /* Space */
  --space-1: 4px; /* ... */ --space-10: 128px;

  /* Shape */
  --radius-sm: ...; --radius-md: ...;
  --border: 1px solid var(--rule);

  /* Depth (if the object has any) */
  --shadow-float: ...;

  /* Motion */
  --dur-fast: 120ms; --dur-med: 200ms; --dur-slow: 350ms;
  --ease-out: cubic-bezier(0.2, 0, 0, 1);
  --ease-in: cubic-bezier(0.4, 0, 1, 1);

  /* Layout */
  --measure: 65ch;
  --container: 1200px;
  --gutter: var(--space-5);
}
```

Two layers is a good pattern:
- **Primitive tokens:** the raw palette (`--tomato-600`, `--paper-100`).
- **Semantic tokens:** roles that point to primitives (`--accent: var(--tomato-600)`).
Components use only semantic tokens. Themes swap the mapping.

### Components
For each component, document:
- **What it's for** and when *not* to use it.
- **Anatomy:** its parts.
- **Variants:** primary/secondary, sizes.
- **States:** default, hover, focus, active, disabled, loading, error, selected, empty.
- **Content rules:** label length, capitalization, icon use.
- **Accessibility:** keyboard behavior, roles, labels.
- **Do / don't** examples.

Typical inventory: button, link, input, textarea, select, checkbox, radio, switch, form field (label + input + help + error), card, list, table, tabs, navigation, breadcrumb, pagination, modal/dialog, drawer, popover/menu, tooltip, toast, alert/banner, badge/tag, avatar, progress, skeleton, empty state, icons.

### Patterns
Combinations of components that solve a recurring problem: sign-in, search with filters, a settings page, a data table with bulk actions, a checkout, an onboarding flow, error pages.

### Content
Voice and tone, capitalization (sentence case is easier to read and more modern than Title Case), how to write buttons, errors, empty states, dates, numbers and units.

---

## 4. Keeping it alive

- **One source of truth** in code; design files mirror it, not the other way around.
- **Use the system to build the system's own docs** so they can't drift.
- **Version it** and keep a changelog.
- **Contribution rules:** how someone proposes a new component, and the bar for adding one (used in 3+ places).
- **Audit periodically:** screenshot every screen, put them side by side, find the drift.
- **Don't let it become a cage.** The system serves the product; the signature moments can break it on purpose and are documented as exceptions.

---

## 5. Keeping the source object alive in a system

Systems tend to flatten everything back toward generic. To stop that:
- Keep the source-object sentence and token comment at the top of the token file.
- Name a few tokens after the object where it helps memory (`--ticket-notch`, `--flap-seam`).
- Document the signature moment as a named pattern, so it's used deliberately and not copied everywhere.
- When adding a component, ask "how would the object do this?" before reaching for a library default.

---

## 6. Checklist

- [ ] Tokens exist for color, type, space, shape, motion and layout, named by role.
- [ ] Components use semantic tokens only; no hard-coded values.
- [ ] Every component documents states, content rules and accessibility.
- [ ] Shared vocabulary written down.
- [ ] The source object and its signature are documented at the top.
