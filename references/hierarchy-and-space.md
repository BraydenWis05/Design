# Hierarchy and space

Read this when laying out any screen, or when a design "feels off" but nothing is obviously wrong. Nine times out of ten the problem is hierarchy or spacing.

---

## 1. Hierarchy is a ranking, so rank first

Before styling anything, write down every element on the screen and number them by importance. Not "important / less important": a strict order, 1, 2, 3, 4... Then choose tools to make the visual order match that list.

**Example: a product page**

1. Product photo
2. Product name
3. Price
4. Add to cart
5. Short description
6. Reviews summary
7. Shipping details
8. Related products
9. Footer

If the "Add to cart" button is visually louder than the product name, the page is telling a different story than the list. Fix the page, or change the list on purpose.

**Test:** squint at the screen (or blur a screenshot by ~8px). The order you see things in should match the list. If two things are fighting for first, the page has no first.

---

## 2. The tools of hierarchy, strongest first

### Size
The biggest thing gets seen first. But "big" only means something next to "small", so you have two levers:

- Make the important thing bigger, or
- Make everything else smaller. This is often better: it saves space and looks more confident.

The range from smallest to largest element sets the "volume" of the page. A page where display type is 96px and body is 16px (6x) feels bold and editorial. A page where headings are 24px and body is 16px (1.5x) feels like a form, which is right for forms and wrong for landing pages.

### Contrast and color
One high-contrast or saturated element in a quiet field wins, even if it's small. A small red dot beats a big grey box. This is why accent colors must be rare: each extra use dilutes them.

Contrast isn't only color. It's also:
- Light vs dark
- Dense vs sparse
- Sharp vs soft
- Static vs moving
- Serif vs sans, regular vs bold, upper vs lower case

### Isolation (space)
Empty space around an element pulls the eye to it. The more space, the stronger the pull. A headline with 200px of space above it reads as more important than the same headline crammed between paragraphs.

### Position
In left-to-right languages, people start top-left. Content near the top is seen more. But size and contrast override position easily: a huge image at the bottom right will still be seen first.

### Weight and style
Bold, caps, italics, a different typeface. Weakest on their own. Best for separating rank 2 from rank 3, not rank 1 from everything.

### Direction
Lines, arrows, a person's gaze in a photo, the angle of a diagonal. People follow where things point. A photo of someone looking toward the headline sends the reader to the headline; looking off-page sends them away.

---

## 3. How people actually scan

People rarely read web pages. They scan, and the shape of the scan depends on the content.

### F-pattern (text-heavy pages)
On articles, search results and docs, people read the first line or two across, then drop down the left edge, glancing right less and less. Implications:
- The first two lines and first words of each line matter most.
- Start headings, list items and links with the information-carrying word ("Pricing for teams", not "Click here to learn about our pricing for teams").
- Left-aligned text is scanned faster than centered text.

### Z-pattern (sparse pages, landing pages)
On pages with little text, the eye goes top-left to top-right, diagonally down to bottom-left, then across to bottom-right. Implications:
- Top-left: identity (logo, name).
- Top-right: navigation or a secondary action.
- Bottom-right: the end of the path, a good place for the main action.
- What sits on the diagonal should push the eye along, not stop it.

### Layer-cake (well-structured pages)
When headings are clear and distinct, people jump from heading to heading and only read sections that look relevant. This is the best case. Get there with strong, descriptive headings and consistent section structure.

### Don't fight the pattern for the sake of it
The source object may call for an unusual layout. That's fine, but the most important content should still land where the eye goes first.

---

## 4. Fitts's law: make targets easy to hit

The time to hit a target depends on its size and distance. Bigger and closer is faster.

- Make whole cards, rows and list items clickable, not just the text inside them.
- Minimum touch target: 44×44px (Apple) or 48×48px (Material). The visible button can be smaller if the hit area is padded.
- Put frequent actions near where the pointer or thumb already is.
- Screen edges and corners are "infinitely large" targets on desktop (the cursor stops there). Menus at the edge are fast.
- Leave space between adjacent targets so people don't hit the wrong one. At least 8px between tap targets on touch.
- Destructive actions (Delete) should be harder to hit by accident: further away, smaller, or behind a confirmation.

---

## 5. Gestalt: how the eye groups things

People see groups before they see items. These rules decide which groups they see:

| Principle | What it means | How to use it |
|---|---|---|
| **Proximity** | Things close together belong together | Label closer to its field than to the previous field |
| **Similarity** | Things that look alike are related | All clickable things share one style |
| **Enclosure** | Things inside a boundary are a group | Use a box or background only when proximity isn't enough |
| **Continuity** | The eye follows lines and curves | Align items on a shared edge to connect them |
| **Closure** | The mind fills in gaps | Partial borders, cropped images can imply a whole |
| **Figure/ground** | One thing reads as in front | Modals, popovers, cards on a surface |
| **Common fate** | Things that move together belong together | Animate a group as one |

**The most common mistake:** equal spacing everywhere. If the gap between a heading and its paragraph is the same as the gap between that paragraph and the next heading, the heading floats between two sections and belongs to neither. Space *inside* a group must be smaller than space *between* groups.

---

## 6. Two scales of space

### Macro space
Between sections, columns, major blocks, and the page margins. It controls how the eye moves around the page and how calm or busy the page feels.

### Micro space
Between letters, lines, paragraphs, list items, icons and labels, buttons in a group. It controls legibility and tells people what belongs together.

**Rule of thumb:** make macro space deliberately uneven (a tight cluster beside a wide gap reads as intentional), and make micro space boringly consistent (the same gap between the same kinds of things everywhere, so it becomes a readable pattern).

---

## 7. Passive vs active space

- **Passive space** is the minimum needed so nothing touches or feels cramped. It's not designed; it's just there.
- **Active space** is space added on purpose to steer attention, create a pause, or set a mood.

Every large gap on the page should be active: you should be able to say what it's pointing at. A big gap that points at nothing is a template leftover.

Generous space reads as premium and calm (luxury brands, galleries). Tight space reads as efficient and information-rich (dashboards, newspapers, trading tools). Neither is better; pick based on the source object and the user's task.

---

## 8. A spacing system

Pick one base unit and use multiples of it. Common choices:

- **4px base**: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128
- **8px base**: 8, 16, 24, 32, 48, 64, 96, 128, 192

Write them as tokens:

```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-7: 48px;
  --space-8: 64px;
  --space-9: 96px;
  --space-10: 128px;
}
```

Steps should get bigger as values grow. You need to tell 8 from 12, but nobody can tell 88 from 96.

Use `clamp()` so macro space shrinks on small screens:

```css
section { padding-block: clamp(var(--space-7), 10vw, var(--space-10)); }
```

---

## 9. Grids

A grid isn't a cage; it's a set of agreements about where things line up.

- **Columns**: 12 is flexible (divides into 2, 3, 4, 6). 4 or 6 is enough for most marketing pages. Dashboards may want 12 or 24.
- **Gutters**: the gap between columns. Usually one spacing token (16–32px).
- **Margins**: the outer edge. Bigger on desktop, smaller on mobile.
- **Baseline**: optionally, a vertical rhythm where line-heights and spacing are multiples of the base unit.

Break the grid on purpose, once or twice per page, for emphasis: an image that bleeds to the edge, a quote that hangs into the margin. Breaking it everywhere means there's no grid.

**Take the grid from the source object.** A newspaper has narrow columns and hairline rules. A ticket has a stub. A spec sheet has a label column and a value column. Copy those proportions.

---

## 10. Alignment

- Every element should line up with something else. Random positions read as mistakes.
- Prefer few alignment lines. A page with three strong left edges looks organized; one with eleven looks messy.
- Left-align text that people read. Center only short lines (headlines, single-line captions, buttons).
- Align numbers to the right (or the decimal point) in tables so digits line up.
- Optical alignment beats mathematical: round shapes, quote marks and letters like "T" or "A" may need nudging past the edge to *look* aligned.

---

## 11. Density

Decide density per screen, based on the task:

| Task | Density | Example |
|---|---|---|
| Persuade, introduce, set a mood | Low | Landing page, portfolio |
| Read and understand | Medium | Article, docs |
| Compare, scan, monitor | High | Table, dashboard, inbox |
| Act quickly and repeatedly | High, but with big targets | POS, admin tools |

Power users want density. First-time users want guidance. If you're designing for both, start sparse and let people opt into compact modes.

---

## 12. Quick numbers

- Body text: 16–18px on the web; never below 14px for anything people need to read.
- Body line-height: 1.4–1.6. Headings: 1.0–1.2. Very large display: 0.9–1.05.
- Line length: 45–75 characters (about `max-width: 65ch`).
- Paragraph spacing: about 0.75–1× the line-height.
- Space above a heading should be noticeably larger than below it (about 2:1), so it attaches to what follows.
- Scale contrast between display and body: 4× or more for drama; 2× or less reads as hesitant.

---

## 13. Checklist

- [ ] I can list the elements in order of importance, and the page shows that order when blurred.
- [ ] Only one thing is clearly first.
- [ ] Space inside groups is smaller than space between groups.
- [ ] Every big gap is pointing at something.
- [ ] All spacing comes from the scale.
- [ ] Elements share a few strong alignment lines.
- [ ] Click and tap targets are at least 44px and not crowded.
- [ ] Density fits the task.
