# Color

Read this when choosing, adjusting or reviewing a palette.

---

## 1. Process

1. **Sample from the source object.** Photograph it or picture it. Pull 4–6 candidate colors: the surface, the ink, and anything that stands out.
2. **Assign roles** (section 4). Every color gets a job.
3. **Build tints and shades** for each role that needs states (hover, pressed, disabled, subtle background).
4. **Check contrast** for every text/background pair actually used.
5. **Check in grayscale.** Hierarchy must survive without hue.
6. **Check meaning.** Does any color accidentally signal error, success or warning?
7. **Write tokens** with role names, not color names.

---

## 2. What colors tend to signal

These are tendencies, shaped by culture and context, not laws. Use them to avoid accidents, not to pick a palette by mood.

| Color | Common associations | Watch out for |
|---|---|---|
| **Red** | Urgency, alarm, error, energy, appetite, love | Using it as a decorative accent in an app that also shows errors. In some East Asian contexts, red means luck/celebration and finance uses red for gains. |
| **Orange** | Friendly, playful, affordable, warning | Can read cheap if overused. |
| **Yellow** | Attention, optimism, caution | Poor contrast as text on white. Dark yellows/ochres read antique and warm. |
| **Green** | Success, go, growth, money, nature | Collides with "success" states. Red/green together fails for color-blind users. |
| **Light blue** | Friendly, safe, open | Very common in social and SaaS. |
| **Dark blue** | Trust, stability, professional | The most overused "corporate" color. Blends in. |
| **Purple** | Luxury, creativity, mystery | Currently signals "AI startup" (see ai-slop.md). |
| **Pink** | Playful, warm, young; or bold and punk at high saturation | |
| **Brown / earth** | Warmth, craft, natural, reliable | Can look muddy on screens; push saturation slightly. |
| **Black** | Power, elegance, seriousness | Pure `#000` on pure `#fff` can feel harsh for long reading; try `#111`–`#1a1a1a`. |
| **White** | Clean, open, neutral | Pure white surfaces glare; tint slightly toward the object's paper. |
| **Grey** | Neutral, secondary, receding | Cool grey reads technical; warm grey reads soft. Pick on purpose. |

**Warm vs cool:** warm colors (red, orange, yellow) advance and stimulate; cool colors (blue, green, purple) recede and calm. Put warm on what should come forward.

---

## 3. Combining colors

### Harmonies on the wheel

- **Monochromatic:** one hue, many lightnesses. Calm and coherent. Needs strong value contrast to avoid flatness.
- **Analogous:** neighbors on the wheel (e.g. ochre, orange, rust). Unified and natural. Good for surfaces and large areas.
- **Complementary:** opposites (blue/orange, red/green, purple/yellow). Maximum tension. Use one as the main color and the other in very small amounts.
- **Split-complementary:** a color plus the two neighbors of its opposite. Contrast with less clash.
- **Triadic:** three evenly spaced hues. Lively and hard to control; let one dominate.

### Proportion: 60 / 30 / 10
- ~60% dominant (usually a neutral surface)
- ~30% secondary (ink, secondary surfaces, large type)
- ~10% accent (actions, highlights, the signature moment)

The accent only works because it's rare. Every extra use weakens it.

### Value before hue
Lightness contrast (light vs dark) does more for hierarchy and legibility than hue contrast. Two colors with different hues but equal lightness will vibrate and blur together (red text on a green background of the same lightness is the classic failure).

### Saturation
- Large areas: lower saturation. Bright colors in big fields are tiring.
- Small areas: higher saturation is fine and helps them stand out.
- In dark themes, desaturate accents; full-saturation colors glow uncomfortably on dark backgrounds.

---

## 4. Roles

Give each color one job and keep it. Typical roles:

| Role | Used for |
|---|---|
| `--surface` | Page background |
| `--surface-2` | Raised or inset areas (cards, sidebars, code blocks) |
| `--ink` | Main text |
| `--ink-muted` | Secondary text (must still meet contrast) |
| `--rule` | Borders, dividers |
| `--accent` | Primary action, links, focus, the signature |
| `--accent-ink` | Text on top of the accent |
| `--success`, `--warning`, `--danger`, `--info` | Status only |

```css
:root {
  --surface: #f4efe6;   /* seed-packet paper */
  --surface-2: #ebe3d4;
  --ink: #1d1a16;
  --ink-muted: #5a5248;
  --rule: #cfc4b2;
  --accent: #b5401f;    /* printed tomato red */
  --accent-ink: #fff8ef;
  --success: #3d6b35;
  --warning: #a86b00;
  --danger: #9e2a1e;
}
```

**Rules:**
- Name tokens by role, never by color (`--accent`, not `--red`). Then a theme change doesn't make the names lie.
- If the accent is red-ish, make `--danger` clearly different (darker, paired with an icon and text), or pick a different accent.
- Links and primary buttons usually share the accent. Decoration should not.

---

## 5. Building tints and shades

Mixing with white and black in RGB gives greyish, dull results. Better:

- Use **OKLCH** to change lightness while keeping hue and chroma stable:
  ```css
  --accent: oklch(55% 0.16 35);
  --accent-hover: oklch(48% 0.16 35);
  --accent-subtle: oklch(94% 0.03 35);
  ```
- Or use `color-mix()`:
  ```css
  --accent-hover: color-mix(in oklch, var(--accent), black 12%);
  --accent-subtle: color-mix(in oklch, var(--accent), var(--surface) 88%);
  ```
- Shift hue slightly as you go darker or lighter (real pigments do): shades of yellow drift toward orange, shades of blue toward purple. It looks more natural.

---

## 6. Contrast and accessibility

### WCAG 2 minimums (AA)
| What | Ratio |
|---|---|
| Body text (< 24px, or < 18.66px bold) | **4.5 : 1** |
| Large text (≥ 24px, or ≥ 18.66px bold) | **3 : 1** |
| UI components and graphics (borders of inputs, icons, focus rings, chart lines) | **3 : 1** against neighbors |
| Disabled controls, decoration, logos | No requirement |

AAA (7:1 body) is worth hitting for long-reading text.

### Color blindness
About 1 in 12 men and 1 in 200 women have some color vision deficiency, most often red/green.
- Never use color as the only signal. Add text, icons, patterns or position.
- Avoid red/green as the only distinction in charts and statuses. Blue/orange is safer.
- Test with a simulator (Chrome DevTools → Rendering → Emulate vision deficiencies).

### Text on images
- Add a scrim (a gradient or solid overlay) behind text.
- Or place text on a solid band, not directly on the photo.
- Check contrast at the worst point of the image, not the average.

---

## 7. Dark themes

Not just inverted colors.
- Surface: dark grey or a tinted near-black (`#121212`–`#1c1b19`), not pure black, unless the object is pure black (OLED-style, a theatre).
- Text: off-white (`#e8e6e1`), not pure white, to reduce glare.
- Elevation: lighter surfaces come forward (the opposite of shadows on light themes).
- Desaturate and lighten accents so they don't vibrate.
- Re-check every contrast pair; they all change.
- Images may need slightly reduced brightness.

Offer a dark theme only if you'll design it properly. A bad automatic dark mode is worse than none.

---

## 8. Color in data

- **Categorical** (unrelated groups): distinct hues of similar lightness. Max ~6–8 before people can't tell them apart; beyond that, label directly.
- **Sequential** (low → high): one hue from light to dark.
- **Diverging** (below/above a midpoint): two hues meeting at a neutral.
- Highlight one series by coloring it and greying the rest.
- Label lines directly instead of relying on a legend.

---

## 9. Common mistakes

- Too many accent colors, so nothing stands out.
- Using brand color for status, so "error" looks like "click me".
- Grey text that fails contrast because "it looks cleaner".
- A palette that only works on the designer's calibrated screen; check on a cheap laptop and a phone in sunlight.
- Pure `#000` and `#fff` everywhere, which reads harsh and generic.
- Choosing colors by mood words ("trustworthy blue") instead of from the object.

---

## 10. Checklist

- [ ] Colors come from the source object, written in the token comment.
- [ ] Every color has one role; tokens are named by role.
- [ ] One accent, used rarely.
- [ ] Status colors don't collide with the accent.
- [ ] All text pairs pass 4.5:1 (or 3:1 if large); UI edges pass 3:1.
- [ ] Nothing relies on color alone.
- [ ] Hierarchy survives a grayscale screenshot.
- [ ] Dark theme (if any) is designed, not inverted.
