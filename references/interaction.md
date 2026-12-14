# Interaction, timing, feedback and motion

Read this when building anything people click, type into, wait for or watch change.

---

## 1. Response-time budgets

How long something takes changes how in control people feel. These thresholds have held since the 1960s:

| Delay | How it feels | What to show |
|---|---|---|
| **< 100ms** | Instant. Direct manipulation, like moving a physical object | Just the result |
| **100ms – 1s** | Noticeable, but the flow of thought holds | Pressed state, small inline spinner in the button |
| **1 – 10s** | Attention starts to wander | Progress indicator; skeleton of the incoming content |
| **> 10s** | The task is interrupted | Determinate progress (%, steps, time left), let them do other things, notify when done |

What's acceptable depends on the action: five seconds is fine to generate a report, terrible to open a dropdown. Measure against what people expect for *that* action.

### Make it feel fast
- **Optimistic UI:** show the result immediately (a liked heart fills, a message appears) and reconcile with the server after. Roll back clearly if it fails.
- **Skeletons** over spinners for content loads: they show the shape of what's coming and reduce perceived wait.
- **Load what's visible first**; lazy-load the rest.
- **Don't show a spinner for under ~300ms**: a flash of spinner feels slower than a short pause. Delay the indicator.
- **Once shown, keep it at least ~500ms** so it doesn't flicker.
- **Progress bars that speed up toward the end** feel faster than linear ones.

---

## 2. States: every control has more than one

Design all of these, not just the default:

| State | Notes |
|---|---|
| Default | |
| Hover | Desktop only; never the only way to discover something |
| Focus | Keyboard users; visible, high contrast, never removed |
| Active / pressed | Immediate feedback on press |
| Loading | Disable to prevent double submits; keep the label width stable |
| Success | Brief confirmation |
| Error | Clear, specific, near the control |
| Disabled | Explain why if it's not obvious |
| Selected / checked | Must differ by more than color |
| Empty | For lists, tables, search results |

For whole screens: **empty, loading, partial, error, ideal, too much** (what happens with 10,000 rows or a 200-character name?).

---

## 3. Feedback: the product talking back

Feedback is how the interface holds up its side of the conversation.

- **Confirm success, not just errors.** A quiet "Saved" or a checkmark matters.
- **Be specific.** "Card declined. Try another card or contact your bank." beats "Payment failed." beats "Error 402."
- **Say what to do next.** Every error message needs a way forward.
- **Put feedback where people are looking:** next to the field, inside the button, in the row that changed. Not in a toast in the far corner.
- **Match the weight to the event.** Saving a draft: a subtle timestamp. Deleting an account: a full confirmation.
- **Keep a consistent voice** across all messages, like a consistent palette.
- **Don't blame.** "We couldn't find that page", not "You entered an invalid URL".
- **Optional hints** can appear on hover/focus and fade if ignored; anything that needs action stays put until handled.

### Writing error messages
1. What happened (plain words)
2. Why, if useful
3. How to fix it

> "That email is already registered. [Sign in] or [reset your password]."

### Toasts
- Fine for low-stakes confirmations ("Copied", "Archived · Undo").
- Not for errors that need action: those stay visible.
- Don't stack five of them.
- Must be announced to screen readers (`role="status"` or `aria-live="polite"`).

### Undo beats confirm
"Are you sure?" dialogs become automatic clicks. For reversible actions, act immediately and offer Undo for a few seconds. Reserve confirmation dialogs for irreversible, high-cost actions, and make the confirm button say the action ("Delete 3 files"), not "OK".

---

## 4. Motion

### Motion should explain
Good reasons to animate:
- **Cause and effect:** this button opened that panel.
- **Continuity:** where did the item go? (into the cart, into the trash).
- **Spatial model:** this screen is "on top of" or "to the right of" that one.
- **Attention:** something changed that the person should notice (sparingly).
- **State change:** toggle on/off, expanded/collapsed.

Bad reasons: "it looks modern", filling time, every section fading up on scroll.

### Durations
| Change | Duration |
|---|---|
| Small: hover, color, toggle, button press | 100–150ms |
| Medium: dropdown, tooltip, small panel | 150–250ms |
| Large: modal, drawer, page transition | 250–400ms |
| Very large / spatial moves across the screen | 400–600ms max |

Shorter on exit than entrance (things should get out of the way fast). Mobile can be slightly longer than desktop because distances are physical. Never make people wait on an animation before they can act.

### Easing
- **Ease-out** (fast start, slow end) for things entering: `cubic-bezier(0.2, 0, 0, 1)`.
- **Ease-in** (slow start, fast end) for things leaving: `cubic-bezier(0.4, 0, 1, 1)`.
- **Ease-in-out** for things moving from one place to another on screen.
- **Linear** only for continuous things (progress, rotation, tickers).
- **Springs** feel physical; keep bounce subtle unless the object is playful.

### Take motion from the source object
A split-flap board flips. A receipt printer feeds. A stamp thumps. Paper slides. A dial rotates. A neon sign flickers once on. Pick the object's motion and use it for the one signature moment; keep everything else quiet.

### Performance
Animate `transform` and `opacity` only where possible. Animating `width`, `height`, `top`, `left` or `box-shadow` causes jank on cheap devices.

### Reduced motion
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```
Better still: design a reduced version (crossfade instead of slide) rather than killing all feedback.

### Things that move on their own
Avoid anything that changes while people are trying to read it: auto-rotating carousels, auto-advancing slides, marquee text, background video behind text. If something must auto-play, give a visible pause control (WCAG requires one for anything moving over 5 seconds).

---

## 5. Consistency

### External: match what people already know
Users spend most of their time on *other* products. Every convention they've learned is free usability:
- Logo goes home.
- Links look like links; blue-underlined is still the most recognizable.
- Search is a magnifying glass, top of the page.
- The cart is top-right.
- Close is an × in the top-right of a dialog.
- Primary actions don't hide behind hover.
- Swipe, pinch, pull-to-refresh behave as on the platform.

**Principle of least astonishment:** surprise in the look is welcome; surprise in how things work is not.

### Internal: the product agrees with itself
- The same action has the same name everywhere. "Review" and "Verify" are not interchangeable; neither are "Delete", "Remove" and "Archive".
- The same icon always means the same thing.
- Same kind of thing, same position (primary button always on the same side in dialogs).
- Same kind of feedback for the same kind of event.
- Custom components look and behave the same across screens.

### Over time
Don't move things people have learned without a reason. When you must, tell them.

### When to break consistency
On purpose, to make one thing stand out (the signature moment), and never for core controls. Too much consistency is boring; not enough is chaos.

---

## 6. Guiding people through tasks

- **Show progress in multi-step flows:** "Step 2 of 4" or a stepper. Seeing progress makes people more likely to finish.
- **Let people go back** without losing data.
- **Save automatically** where possible; show "Saved 2 min ago".
- **Ask for the easy things first** and the hard/sensitive things (payment, ID) last. Once people start, they want to finish.
- **Progressive disclosure:** show the common options; hide advanced ones behind "More options". Don't hide what most people need.
- **Smart defaults:** pre-fill the most likely answer (country from locale, today's date).
- **Inline help** next to the confusing field, not a link to a help center.

---

## 7. Habits and behavior

Products people return to usually follow a loop: a **trigger** (notification, need), an **action** (as easy as possible), a **reward** (the result, ideally with a bit of delight), and an **investment** (something the person puts in that makes the next time better: saved preferences, content, history).

Use this to make tools genuinely useful, not to manipulate. No fake urgency, streak guilt, or infinite feeds designed to waste time.

---

## 8. Delight, carefully

Small moments of character (a well-written empty state, a satisfying toggle, a funny 404) make a product memorable. Rules:
- Only after the basics work.
- Never in the way: delight that slows down a frequent task becomes annoying by the tenth time.
- One or two, not everywhere.
- It should come from the product's voice and the source object, not from confetti.

---

## 9. Checklist

- [ ] Every action responds within 100ms (even if just a pressed state).
- [ ] Waits over 1s show progress; over 10s let people move on.
- [ ] All states designed: hover, focus, active, loading, success, error, disabled, empty.
- [ ] Errors say what happened and how to fix it, next to where it happened.
- [ ] Reversible actions use Undo instead of confirmation.
- [ ] Motion explains something; durations under 400ms for most things.
- [ ] `prefers-reduced-motion` respected.
- [ ] Nothing moves on its own while people read.
- [ ] Same words, icons and positions for the same things everywhere.
- [ ] Platform conventions followed for core controls.
