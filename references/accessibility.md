# Accessibility

Read this on every build. Accessible design is not a separate style; it's part of whether the design works. Around 1 in 6 people have a disability, and everyone is temporarily impaired sometimes (bright sun, a broken arm, a loud room, a slow connection).

Target: **WCAG 2.2 level AA**.

---

## 1. Structure and semantics

- Use real elements: `<button>` for actions, `<a href>` for navigation, `<nav>`, `<main>`, `<header>`, `<footer>`, `<section>` with headings, `<ul>`/`<ol>` for lists, `<table>` for tabular data.
- **One `<h1>` per page**, headings in order (don't skip from h2 to h4 for styling; style with classes instead).
- Set `<html lang="en">` (or the right language).
- Every page has a unique, descriptive `<title>`.
- Provide a "Skip to content" link as the first focusable element.
- Landmarks let screen reader users jump around; use them.
- ARIA is a last resort: "no ARIA is better than bad ARIA". Native elements already have the right roles and keyboard behavior.

## 2. Keyboard

- Everything clickable is reachable with Tab and operable with Enter/Space.
- Tab order follows visual order. Avoid positive `tabindex`.
- **Visible focus** on everything focusable. Never `outline: none` without a replacement:
  ```css
  :focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }
  ```
  The focus indicator needs 3:1 contrast with its surroundings. Make it fit the object (a stamp-like ring, a thick underline), but keep it obvious.
- Dialogs trap focus while open, return focus to the trigger on close, and close on Escape. The native `<dialog>` element with `showModal()` handles most of this.
- Menus, tabs, comboboxes follow the ARIA Authoring Practices keyboard patterns (arrow keys inside, Tab to leave).
- No keyboard traps.
- Focused elements aren't hidden behind sticky headers (`scroll-padding-top`).

## 3. Text and color

- Contrast: 4.5:1 for body text, 3:1 for large text (≥ 24px, or ≥ 18.66px bold), 3:1 for UI component boundaries and meaningful graphics.
- Never rely on color alone: add text, icons, underlines or patterns.
- Text can be resized to 200% without breaking layout; use `rem`, avoid fixed heights on text containers.
- Content reflows at 320px wide without horizontal scrolling (except tables, maps, code).
- Line height and spacing can be increased by users without content being clipped.
- Don't put text in images.

## 4. Images and media

- **Informative images:** `alt` describes what matters in context, not "image of".
- **Decorative images:** `alt=""` (empty, not missing), or CSS backgrounds.
- **Functional images** (an icon in a button): `alt` or `aria-label` says the action ("Search", not "magnifying glass").
- **Complex images** (charts, diagrams): short alt plus a longer description or the data as a table nearby.
- **Icons with visible text:** hide the icon from screen readers (`aria-hidden="true"`).
- **SVG icons alone in buttons:** label the button.
- **Video:** captions; transcripts for audio; audio description where visuals carry meaning.
- **No autoplay with sound.** Anything that moves for more than 5 seconds has a pause.
- **No flashing** more than 3 times a second.

## 5. Forms

- Every input has a visible `<label>` connected with `for`/`id` (or wrapping).
- Placeholders are not labels.
- Group related controls with `<fieldset>` and `<legend>` (radio groups, address blocks).
- Help text and errors linked with `aria-describedby`.
- Errors: identified in text, placed next to the field, focus moved to the first error (or an error summary) on submit, `aria-invalid="true"` on the field.
- Use `autocomplete` attributes (`name`, `email`, `street-address`, `cc-number`, `one-time-code`...) so people can autofill.
- Don't time out forms without warning and a way to extend.
- Don't require people to re-enter information they already gave in the same session.
- Authentication: allow paste into password fields, support password managers, don't make CAPTCHAs the only option.

## 6. Interaction and targets

- Target size at least 24×24px (WCAG 2.2 minimum); aim for 44×44px.
- Anything that works with a complex gesture (swipe, pinch, drag) also works with a simple tap or click.
- Dragging has a non-drag alternative (buttons to reorder).
- Actions fire on release (pointer up), so people can slide off to cancel.
- Hover/focus content (tooltips, popovers) can be dismissed with Escape, stays while hovered, and doesn't vanish on its own.

## 7. Dynamic content

- Announce updates that happen without a page load: `aria-live="polite"` (or `role="status"`) for confirmations and result counts, `role="alert"` only for urgent errors.
- Loading states are announced ("Loading results…").
- Single-page app route changes move focus to the new page heading and update the `<title>`.
- Don't move focus unexpectedly while people are typing.

## 8. Motion and preferences

Respect user settings:
```css
@media (prefers-reduced-motion: reduce) { /* calmer motion */ }
@media (prefers-color-scheme: dark)     { /* if you offer a dark theme */ }
@media (prefers-contrast: more)         { /* stronger borders, no subtle greys */ }
@media (forced-colors: active)          { /* Windows high contrast: use system colors, keep borders */ }
```

## 9. Content and language

- Plain language: short sentences, common words, active voice.
- Explain abbreviations on first use.
- Link text makes sense on its own.
- Instructions don't rely only on shape, size, position or sound ("click the round button on the right").
- Consistent navigation and naming across pages.

## 10. Testing (quick and real)

1. **Keyboard only:** unplug the mouse and do the main task.
2. **Zoom to 200%** and to 400% (mobile-width reflow).
3. **Screen reader pass:** VoiceOver (Mac/iOS: Cmd+F5), NVDA (Windows, free), TalkBack (Android). Listen to the headings list and the form labels.
4. **Automated scan:** axe DevTools, Lighthouse, WAVE. These catch about a third of issues; they don't replace the manual checks.
5. **Contrast check** on every text/background pair.
6. **Grayscale + color-blindness simulation.**
7. **Reduced motion on.**

## 11. Checklist

- [ ] Semantic HTML; one h1; headings in order; landmarks; lang set.
- [ ] Skip link; logical tab order; visible focus everywhere.
- [ ] Contrast passes; no color-only meaning.
- [ ] Alt text right for each image type.
- [ ] Labels on every input; errors in text, linked and announced.
- [ ] Targets ≥ 24px (aim 44px); gestures have simple alternatives.
- [ ] Dynamic updates announced; focus managed in dialogs and route changes.
- [ ] Reduced motion, zoom, reflow, forced colors all work.
