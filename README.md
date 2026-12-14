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

Principles on hierarchy, space, color, interaction and type live in [`references/`](references), summarized from the books listed in [`READING.md`](READING.md).

See [`SKILL.md`](SKILL.md) for the full instructions.

## License

MIT
