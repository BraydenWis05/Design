# Typography

Read this when choosing fonts, setting text, or when a page feels generic. Type is most of what people see on a screen; it's the fastest way to make a page look specific or anonymous.

---

## 1. Choosing typefaces

### Start from the object and the message
Ask:
- **What would the source object use?** A train timetable uses a condensed grotesk and tabular numerals. A seed packet uses a friendly slab or a hand-drawn script. A legal notice uses a book serif. A lab label uses a monospace or DIN-like face.
- **What's the message?** An advert, an error, a contract and a children's book need different voices. Funny or serious? Luxury or budget? Old or new?
- **Who reads it, and for how long?** Long reading needs a calm, readable text face. A 4-word headline can be wild.

Place the face on a scale from **plain** (neutral, invisible, fast to read) to **expressive** (personality, slower to read). Body text sits near plain. Display can sit anywhere.

### Classifications, briefly
| Category | Feels | Good for |
|---|---|---|
| **Old-style serif** (Garamond, Caslon) | Bookish, warm, literary | Long reading, editorial, cultural |
| **Transitional / modern serif** (Baskerville, Didot) | Elegant, formal, high contrast | Fashion, luxury, display only for high-contrast ones |
| **Slab serif** (Rockwell, Clarendon) | Sturdy, mechanical, Americana | Posters, labels, signage |
| **Grotesque sans** (Akzidenz, Franklin) | Plain, slightly quirky, industrial | Signage, news, tools |
| **Neo-grotesque** (Helvetica, Inter) | Neutral, invisible | Interfaces; very common, so anonymous |
| **Geometric sans** (Futura, Avenir) | Modern, clean, a bit cold | Display, branding |
| **Humanist sans** (Gill, Frutiger, Source Sans) | Friendly, readable | Wayfinding, body text, UI |
| **Monospace** (IBM Plex Mono, JetBrains Mono) | Technical, typewritten | Code, data, receipts, "machine" voice |
| **Script / hand** | Personal, crafted | Accents only |
| **Display / decorative** | Loud, specific | Headlines, a single word, the signature |

### Pairing
- **One or two families.** Three is almost always one too many.
- **Contrast, not conflict.** Pair faces that differ clearly in one way (serif + sans, wide + condensed) but share something (similar x-height, similar era or mood).
- **Superfamilies** (a family with sans, serif and mono versions, like IBM Plex or Source) pair safely.
- **One family in many weights** can be enough and often looks more confident than two.
- **Flip the expected roles** for a fresh look: a serif UI with a sans headline; mono for body on a technical object.

### Avoid the defaults
Inter, Roboto, Arial, Helvetica, Open Sans, Montserrat, Poppins, Lato, and the "new defaults" Geist, Satoshi, Space Grotesk, Plus Jakarta Sans, DM Sans. None are bad. All are anonymous. Use them only if the object really calls for them, and say why in the token comment.

### Places to find type
- **Free:** Google Fonts, Bunny Fonts (privacy-friendly mirror), Fontshare, The League of Moveable Type, Velvetyne, Collletttivo, Use & Modify.
- Check the license allows web use.

---

## 2. Size and scale

### Body
- **16–18px** for reading on the web; 15–16px can work in dense apps.
- Never below 12px for anything, and avoid below 14px for anything people must read.
- Mobile: body at least 16px (also stops iOS zooming into inputs).

### Type scale
Pick a ratio and generate sizes. Bigger ratios = more dramatic.

| Ratio | Name | Feel |
|---|---|---|
| 1.125 | Major second | Dense apps, dashboards |
| 1.2 | Minor third | Most interfaces |
| 1.25 | Major third | Balanced websites |
| 1.333 | Perfect fourth | Editorial |
| 1.5 | Perfect fifth | Bold marketing |
| 1.618 | Golden | Dramatic, few levels |

You don't have to use every step. A strong page often uses 3–4 sizes: huge display, a heading, body, small.

### Fluid type
Scale smoothly between mobile and desktop with `clamp()`:

```css
:root {
  --text-sm:   clamp(0.83rem, 0.8rem + 0.15vw, 0.9rem);
  --text-base: clamp(1rem,    0.95rem + 0.25vw, 1.125rem);
  --text-lg:   clamp(1.25rem, 1.1rem + 0.6vw, 1.5rem);
  --text-xl:   clamp(1.6rem,  1.3rem + 1.4vw, 2.4rem);
  --text-2xl:  clamp(2.2rem,  1.5rem + 3vw, 4rem);
  --text-display: clamp(3rem, 1.5rem + 7vw, 8rem);
}
```

Use `rem` for type so it respects the user's browser font size.

### Big type as a layout tool
A few words set very large (80–200px+) can carry an entire screen without images. It works when:
- Contrast with the background is strong.
- There are few words (3–7).
- Letter-spacing and line-height are tightened for the size.
- The rest of the page is quieter.

Thin, high-contrast serifs and bold condensed sans are the classic choices; pick from the object.

---

## 3. Line height (leading)

- Body: **1.4–1.6**. Longer lines need more; narrow columns need less.
- Headings: **1.1–1.25**.
- Display: **0.9–1.05**. Large type with body line-height looks loose and amateur.
- UI labels and buttons: **1–1.25**.
- Set line-height unitless (`1.5`, not `24px`) so it scales with size.

---

## 4. Line length (measure)

- **45–75 characters** per line for reading; ~66 is ideal.
- `max-width: 65ch` on text containers.
- Very short lines (< 35) feel choppy; very long (> 90) lose the reader at the line return.
- On mobile, 35–45 characters is normal and fine.

---

## 5. Letter-spacing (tracking)

- Body text: leave at 0, the typeface designer set it.
- Large display: tighten slightly (−0.01em to −0.04em); bigger needs more.
- All caps and small caps: loosen (+0.05em to +0.12em). Caps set tight are hard to read.
- Small text (< 13px): loosen slightly (+0.01em to +0.02em).
- Never apply the same tracking to every heading regardless of face and size.

---

## 6. Weight

- Body: Regular (400). Light weights (300) on screens often fail contrast and look washed out.
- Emphasis inside text: Semibold (600) or bold (700), or italic.
- Headings: whatever the object suggests. Heavy isn't automatically better; a large regular-weight heading can be more elegant.
- Limit to 2–3 weights to keep the system clear and file sizes small.
- Variable fonts let you fine-tune (e.g. 450 for body on dark backgrounds, where text looks thinner).

---

## 7. Alignment and rag

- **Left-align** anything longer than two lines.
- **Center** only short lines: headlines, captions, single-line calls to action. Centered paragraphs are slow to read because every line starts somewhere new.
- **Right-align** numbers in tables, and occasionally captions or metadata for contrast.
- **Justified text** on the web creates rivers of space; avoid, or use only with `hyphens: auto` and narrow columns.
- Watch the rag (the ragged right edge): avoid single words on the last line (widows). `text-wrap: pretty` helps for paragraphs; `text-wrap: balance` for headings.

---

## 8. Details that separate craft from template

- **Real quotes and apostrophes:** ‘ ’ “ ” not ' ". (Prime marks ′ ″ only for feet/inches.)
- **Real dashes:** en dash – for ranges (9–5), em dash — sparingly (and not in every sentence; it's an AI tell in copy).
- **Ellipsis:** … not ...
- **Multiplication:** × not x.
- **Non-breaking spaces** between numbers and units (`10 kg`), and in short names that shouldn't split.
- **Numerals:**
  - Tabular (`font-variant-numeric: tabular-nums`) in tables, prices, timers, anything that updates or aligns.
  - Old-style (`oldstyle-nums`) blend into body text in serif faces.
  - Lining for headings and UI.
- **Small caps** (`font-variant-caps: all-small-caps`) for abbreviations in running text (NASA, PDF) so they don't shout.
- **Ligatures** on for body (`liga`); discretionary ligatures only for display.
- **Hanging punctuation** for pull quotes (`hanging-punctuation: first` in Safari, or a negative text-indent).
- **Optical sizes** (`font-optical-sizing: auto`) if the variable font supports it.
- **Font loading:** `font-display: swap`, preload the main text face, and pick fallbacks with similar metrics to reduce layout shift (`size-adjust`, `ascent-override`).

---

## 9. Hierarchy in text

Separate levels with as few changes as possible. One change (size) is cleaner than three (size + color + weight). Typical system:

| Level | Change from body |
|---|---|
| Display | Much bigger, maybe a different face |
| H1 | Bigger, heavier |
| H2 | Bigger |
| H3 | Same size, bolder, or small caps |
| Body | — |
| Small / meta | Smaller, muted color (still meets contrast) |
| Label / overline | Small, caps, tracked out |

**Space does as much as size:** more space above a heading than below attaches it to its content.

**Pull quotes and enlarged lines** break up long text for scanning; people scan before they decide to read.

**Mixing decorative and plain:** a decorative face in a heading catches the eye; a plain face in the line beneath clarifies the meaning. Swap which is colored to change which reads first.

---

## 10. Links in text

- Underline them. It's still the clearest signal. Style the underline to fit: `text-decoration-thickness`, `text-underline-offset`, color from the accent.
- Visited state where it helps (docs, search results, long lists).
- Link the meaningful words, never "click here".
- Mark external links and file downloads (↗, "PDF, 2 MB").

---

## 11. Mobile type

- Body ≥ 16px.
- Fewer levels; the screen can't show much hierarchy.
- Shorter headlines; long display lines become 6-line blocks.
- Left-align almost everything.
- No pinch-to-zoom required to read anything.
- Generous tap areas on text links in lists.

---

## 12. Checklist

- [ ] Typefaces chosen from the source object; reason written in the token comment.
- [ ] Two families max; none are the anonymous defaults (or justified).
- [ ] Body 16–18px, line-height 1.4–1.6, measure ≤ 75ch.
- [ ] Display type tightened in line-height and tracking.
- [ ] Caps are tracked out.
- [ ] Left-aligned reading text.
- [ ] Real quotes, dashes, ellipses; tabular numbers in data.
- [ ] Links underlined and descriptive.
- [ ] Fonts load with swap and sensible fallbacks.
