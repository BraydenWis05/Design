---
name: design
description: Build frontend interfaces (pages, components, dashboards, apps) that look made by a person with taste, not generated. Use whenever the task involves visual design, styling, CSS, landing pages, UI components, or "make it look good". Works from a real-world source object instead of a style preset, and rejects the default AI look.
---

# Design

Most generated UI looks the same because it starts from nothing and falls back to the average: a purple-to-blue gradient, Inter, a centered hero, three feature cards with icons, rounded-2xl everything, a soft shadow. This skill replaces "pick a vibe" with **pick a thing that exists**, then derives every decision from it.

## 1. Find the source object

Before writing any CSS, name one physical or printed object the interface will borrow from. It should fit the content, but one step sideways from the obvious.

| Content | Obvious (avoid) | Source object (better) |
|---|---|---|
| Finance dashboard | Dark mode + neon charts | Bank ledger, stock ticker tape, a 1970s annual report |
| Recipe site | Food photos on white cards | Handwritten recipe card, a diner menu board, seed packet |
| Dev tool | Terminal green on black | Engineering drawing title block, oscilloscope, a library card catalog |
| Portfolio | Big name + grid of thumbnails | Exhibition wall label, contact sheet, record sleeve back |
| SaaS landing page | Gradient hero + logo wall | Airline safety card, product spec sheet, transit map |
| Event page | Countdown timer + confetti | Fight poster, theatre programme, festival wristband |

Write one sentence: *"This looks like a ___ because ___."* If you can't finish the sentence, pick again.

## 2. Extract tokens from the object

Pull decisions out of the object, not out of habit. Fill this in, in a comment at the top of the stylesheet:

```css
/* Source: departure board at a regional train station
   Surface:  matte black panel, #111 with slight warmth
   Ink:      split-flap amber #F2A900, white for headers
   Type:     condensed grotesk for destinations, tabular mono for times
   Structure: fixed rows, hard column alignment, nothing floats
   Texture:  thin horizontal seams between rows (the flaps)
   Motion:   characters flip, they never fade
   Signature: delayed trains blink once, red */
:root { ... }
```

Rules for extraction:
- **Colors**: 1 surface, 1 ink, at most 2 accents. Sample them from the object, then adjust for contrast (WCAG AA minimum for body text).
- **Type**: at most 2 families. Choose for what the object would actually use. Avoid Inter, Roboto, Arial, Poppins, Montserrat and Space Grotesk as the *primary* face unless the object truly calls for them.
- **Structure**: the object's layout logic (columns, rows, margins, folds) becomes the grid. Copy its proportions.
- **Texture**: one material detail (rules, perforations, grain, registration marks, stamps). One, done well.
- **Motion**: how would the object move or change state? Use that, or use none.
- **Signature**: one moment the user will remember. Only one.

## 3. Banned defaults

These are the fingerprints of generated design. Do not use any of them unless the source object genuinely demands it, and say so in the token comment if it does.

- Purple/indigo/violet gradients, gradient text, "aurora" blobs
- Glassmorphism (`backdrop-filter: blur`) panels
- Three equal feature cards with an icon, a bold title and two lines of grey text
- Every corner rounded the same (`rounded-xl`/`rounded-2xl` on everything)
- Soft drop shadows on every surface
- Centered hero with headline, subhead, two buttons (one filled, one ghost)
- Emoji or generic line icons as decoration
- "Trusted by" logo strips of fake companies
- Sparkle ✨ / rocket 🚀 copy, words like *seamless, unlock, elevate, supercharge*
- Grey `#6b7280` body text on white
- Fade-up-on-scroll for every section

## 4. Composition

- Decide the **reading order** first. Make one thing clearly the biggest. Scale contrast should be big (display text 4–8x body size), not timid (1.5x).
- Break symmetry on purpose: offset columns, a sidebar that's too narrow, a number that runs off the edge. Asymmetry needs a reason from the object.
- Spacing comes from one base unit, used consistently. Let some areas be dense and some empty; uniform padding everywhere reads as a template.
- Use real-looking content. No lorem ipsum, no "Feature One". Write copy in the voice of the object (a ticket says "ADMIT ONE", not "Get started today").

## 5. Craft details

- Set `font-feature-settings` where it matters (tabular numbers for data, proper quotes, small caps).
- Tune line length (45–75 characters) and line-height per size, tighter for display text.
- Style focus states, selection color, scrollbars and empty states so they belong to the object too.
- Respect `prefers-reduced-motion` and keep semantic HTML.
- Load fonts from a real source (Google Fonts, Bunny Fonts, or system stacks) and give a fallback.

## 6. References

Load the pages the task needs. Always read the two review pages before handing off.

**Always, before handing off:**
- `references/ai-slop.md`: 35 overused AI-design patterns, why they happen, what to do instead, and a self-audit score
- `references/bad-ui.md`: 61 usability failures (navigation, forms, feedback, interruptions, dark patterns, mobile)

**When designing:**
- `references/hierarchy-and-space.md`: ranking elements, scan patterns, Fitts's law, Gestalt grouping, spacing scale, grids, alignment, density
- `references/color.md`: process, color meaning, harmonies, roles and tokens, tints with OKLCH, contrast, dark themes, data color
- `references/typography.md`: choosing and pairing faces, scales, fluid type, leading, measure, tracking, typographic details
- `references/content-and-copy.md`: writing for scanning, voice from the object, interface copy rules, banned phrases

**When building:**
- `references/components.md`: buttons, forms, cards, nav, tabs, dialogs, tables, search, empty states, loading, checkout and more
- `references/interaction.md`: response-time budgets, states, feedback, motion durations and easing, consistency, task flows
- `references/accessibility.md`: semantics, keyboard, contrast, images, forms, dynamic content, testing (WCAG 2.2 AA)
- `references/responsive-and-mobile.md`: mobile first, intrinsic layouts, container queries, nav, thumb reach, touch, performance

**For larger work:**
- `references/design-systems.md`: mood boards, style tiles, tokens, component docs, keeping the system alive

The source object makes it distinctive; the references keep it usable. When they conflict, usability wins and the look adapts.

## 7. Check before you finish

Answer these honestly. If any answer is "no", fix it before handing off.

1. Could someone guess the source object from a screenshot?
2. What's the ai-slop.md score? (0–1 fine, 2–3 justify each, 4+ start over)
3. Any bad-ui.md violations left?
4. If you swapped the copy for another product, would it still look specific, or generic?
5. Did you use any banned default? If so, is it justified in the token comment?
6. Is there exactly one signature moment?
7. Does it work at 320px wide and with keyboard only?

When handing off, state the source object in one line so the user can push back on the idea, not just the pixels.
