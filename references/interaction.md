# Interaction, timing and feedback

Read this when building anything people click, type into or wait for.

## Response time budgets

How long something takes changes how in control people feel:

| Delay | How it feels | What to do |
|---|---|---|
| under ~0.1s | Direct manipulation, like a physical tool | Nothing extra; just show the result |
| ~0.1–1s | Noticeable, still in control | A state change (pressed, spinner in the button) |
| ~1–10s | Attention starts to drift | Progress indicator, ideally with real progress |
| over ~10s | Workflow broken | Progress with an estimate, let them leave and come back, notify when done |

What's acceptable depends on the action: five seconds is fine for building a report, not for opening a menu.

## Feedback is the product talking back

- Confirm success, not just errors. A quiet "Saved" matters.
- Say what happened and what to do next, in plain words. "Card declined, try another card" beats "Error 402".
- Put feedback where the person is looking: next to the field, in the button, not in a toast across the screen.
- Keep a consistent voice across all messages, the same way you keep a consistent palette.
- Optional hints can live on hover or focus and disappear when ignored; anything that needs action stays put.

## Motion with a purpose

Animate to show **cause and effect** (where did that item go? where did this panel come from?), not to decorate. Short for small things (about 150–250ms), longer for big spatial changes (about 300–500ms). Don't make people wait on an animation to do the next thing, and respect `prefers-reduced-motion`.

Avoid anything that moves on its own while people are trying to read it. Auto-rotating carousels are the classic case: the content changes before it's been read.

## Show progress through multi-step tasks

For forms and setup flows, show the steps and where the person is. Seeing progress makes people more likely to finish.

## Consistency: internal and external

- **External**: match conventions people already learned elsewhere. Logo goes home. Links look like links. Primary actions don't hide behind hover. Surprise in the look is fine; surprise in how things work is not.
- **Internal**: the same thing looks and behaves the same everywhere in the product. Same word for the same action ("Review" and "Verify" are not interchangeable). Same icon, same meaning.

The source-object idea is how this skill stays distinctive. This page is how it stays usable. When they conflict, usability wins, and the look adapts.
