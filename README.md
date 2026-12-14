# design

A design skill for Claude Code (and other agents that read `SKILL.md`) that pushes generated interfaces away from the default AI look.

Instead of choosing from style presets, the agent names a **real object** the interface borrows from (a departure board, a seed packet, an exhibition label) and derives palette, type, layout, texture and motion from it. A list of banned defaults and a short self-check keep the usual fingerprints out.

## Install

```bash
git clone https://github.com/braydenwis05/design.git ~/.claude/skills/design
```

Then ask for any UI work, or invoke it with `/design`.

## How it works

1. **Source object**: one thing that exists, a step sideways from the obvious.
2. **Tokens**: surface, ink, type, structure, texture, motion and one signature moment, written as a comment at the top of the CSS.
3. **Banned defaults**: purple gradients, glass panels, three-icon-card rows, rounded-everything, fade-up-everything, and more.
4. **Composition and craft**: strong scale contrast, deliberate asymmetry, real copy, tuned typography.
5. **Self-check**: could you guess the object from a screenshot?

## What's inside

| File | What it covers |
|---|---|
| [`SKILL.md`](SKILL.md) | The method: source object, tokens, banned defaults, composition, final check |
| [`references/ai-slop.md`](references/ai-slop.md) | 35 overused AI-design patterns and what to do instead |
| [`references/bad-ui.md`](references/bad-ui.md) | 61 usability failures to catch before shipping |
| [`references/hierarchy-and-space.md`](references/hierarchy-and-space.md) | Ranking, scan patterns, Gestalt, spacing, grids, density |
| [`references/color.md`](references/color.md) | Palettes, roles, OKLCH tints, contrast, dark themes |
| [`references/typography.md`](references/typography.md) | Choosing, pairing, sizing and setting type |
| [`references/content-and-copy.md`](references/content-and-copy.md) | Writing interface copy, banned phrases |
| [`references/components.md`](references/components.md) | How to design buttons, forms, cards, tables, dialogs and more |
| [`references/interaction.md`](references/interaction.md) | Timing, states, feedback, motion, consistency |
| [`references/accessibility.md`](references/accessibility.md) | WCAG 2.2 AA in practice |
| [`references/responsive-and-mobile.md`](references/responsive-and-mobile.md) | Mobile first, layouts, touch, performance |
| [`references/design-systems.md`](references/design-systems.md) | Tokens, style tiles, component libraries |
| [`READING.md`](READING.md) | Where the principles came from |

See [`SKILL.md`](SKILL.md) for the full instructions.
