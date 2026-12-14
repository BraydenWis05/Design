# Overused AI design: the "slop" catalogue

Read this before finishing any page. Each item below is a fingerprint of generated or template design. One on its own isn't a crime. Three or more together and people will recognize the page as "made by AI" in under a second, and trust it less.

For each one: **what it looks like**, **why it happens**, and **what to do instead**.

---

## Color

### 1. The purple-to-blue gradient
**Looks like:** `linear-gradient(135deg, #667eea 0%, #764ba2 100%)` or indigo → violet → pink on the hero, the button, the text.
**Why:** it was the default in thousands of 2018–2023 templates and in Tailwind examples, so models learned it as "modern".
**Instead:** take colors from the source object. If a gradient is genuinely right, make it come from something real (a sky at a specific time, a metal finish, a printed duotone) and say so in the token comment.

### 2. Gradient text
**Looks like:** `background-clip: text` on the headline, usually purple/pink/blue.
**Why:** cheap way to look "premium".
**Instead:** solid ink. Make the headline important through size, weight and space.

### 3. Aurora blobs / mesh gradients behind everything
**Looks like:** soft blurred colored circles drifting behind the hero.
**Why:** fills empty space without deciding anything.
**Instead:** use the space actively (see hierarchy-and-space.md) or use a real texture from the source object.

### 4. Dark mode with neon accents as the default
**Looks like:** `#0a0a0a` background, cyan/green/purple glows, everything "techy".
**Why:** reads as "developer tool" with zero effort.
**Instead:** only if the source object is genuinely dark (a cockpit, a darkroom, a night bus timetable). Otherwise, light surfaces are often more distinctive now.

### 5. Grey body text on white
**Looks like:** `#6b7280` paragraphs everywhere.
**Why:** Tailwind's `text-gray-500` default.
**Instead:** near-black ink for reading text (contrast 7:1+). Use grey only for genuinely secondary info.

### 6. One "brand" blue/indigo for everything
**Looks like:** `#4f46e5` / `#6366f1` on every button, link, badge, icon.
**Instead:** a palette with roles (see color.md), sampled from the object.

---

## Layout

### 7. The centered hero
**Looks like:** small pill badge ("✨ Now with AI") → huge centered headline → grey subheading → two buttons side by side (filled + outline) → screenshot in a browser frame with a glow below it.
**Why:** it's the single most common landing page layout on the internet.
**Instead:** start from the source object's layout. Left-aligned, asymmetric, type-only, image-only, a table, a list, a form. Let the first screen *do* something.

### 8. The three feature cards
**Looks like:** three equal cards in a row, each with an icon in a rounded colored square, a bold title, and two lines of grey text.
**Why:** a safe way to list features without writing much.
**Instead:** unequal emphasis. One feature large with a real example, the others smaller. Or a list. Or a comparison table. Or show the feature working instead of describing it.

### 9. Bento grid for everything
**Looks like:** a grid of rounded tiles of different sizes, each with a heading and a tiny illustration.
**Why:** popular in 2023–2024 launch pages.
**Instead:** fine for genuinely tile-shaped content (a dashboard, a gallery). Not as decoration for a feature list.

### 10. Section after section with the same rhythm
**Looks like:** heading centered → subtext centered → grid of cards. Repeat 6 times.
**Instead:** vary the rhythm. A dense section, then an empty one. A full-bleed image, then a narrow column of text.

### 11. The fake logo wall
**Looks like:** "Trusted by teams at" + six grey logos of made-up or random companies.
**Why:** social proof filler.
**Instead:** real proof or nothing. One real quote with a name beats ten logos.

### 12. The pricing table with "Most popular" ribbon
**Looks like:** three columns, the middle one raised, bordered in the brand color, with a pill saying "Most popular".
**Instead:** if there's pricing, design it from the content. Maybe it's one price. Maybe it's a calculator. Maybe it's a table.

### 13. Testimonial carousel with circular avatars and 5 stars
**Instead:** a few real quotes, laid out like the object would show them (a letter, a review card, a guestbook page).

### 14. FAQ accordion at the bottom of every page
**Instead:** only if there really are frequent questions. Otherwise answer them in the page.

### 15. Footer with four columns of links nobody needs
**Instead:** a footer with what's actually there. Often that's three links and a line of text.

---

## Surfaces and shapes

### 16. Rounded-2xl on everything
**Looks like:** every card, button, image and input has the same large radius (16–24px).
**Instead:** decide radius from the object. A ticket has small radii and a notch. A tile has none. Buttons, cards and images can have different radii.

### 17. Soft shadow on every card
**Looks like:** `shadow-lg` / `0 10px 15px -3px rgba(0,0,0,0.1)` on every surface.
**Instead:** use borders, background shifts or rules. Save shadows for things that actually float (menus, modals, dragged items).

### 18. Glassmorphism
**Looks like:** `backdrop-filter: blur(20px)` + translucent white + thin white border.
**Instead:** solid surfaces. Glass is hard to read and hard to make accessible.

### 19. Icon in a rounded tinted square
**Looks like:** a 48px square with 10% brand color fill and a 24px line icon centered.
**Instead:** no icon, or an icon that carries meaning, or a real illustration/photo/number.

### 20. Pill badges everywhere
**Looks like:** "New", "Beta", "✨ AI-powered" in small rounded chips above headings.
**Instead:** only for real status.

---

## Typography

### 21. Inter for everything
**Why:** it's the default for half the web. Not bad, just anonymous.
**Instead:** choose for the object. Also avoid swapping to the *next* default (Geist, Space Grotesk, Satoshi, Plus Jakarta Sans, DM Sans). They're the new Inter.

### 22. Headlines with every word capitalized, ending in a period
**Looks like:** "Build Faster. Ship Smarter. Scale Effortlessly."
**Instead:** write a sentence a person would say.

### 23. Tight negative letter-spacing on every heading
**Looks like:** `tracking-tight` on all headings regardless of size or typeface.
**Instead:** adjust per face and size. Large sizes often need tightening; small caps and small text need loosening.

---

## Copy

### 24. Slop vocabulary
Words that signal nobody thought about the sentence: *seamless, effortless, unlock, unleash, elevate, empower, supercharge, revolutionize, next-generation, cutting-edge, game-changing, robust, leverage, streamline, harness, delve, journey, in today's fast-paced world, take X to the next level.*
**Instead:** say the specific thing. "Exports to CSV in one click" beats "Seamlessly unlock your data's potential".

### 25. Three-part slogans
"Fast. Simple. Powerful." / "Design, build, and ship."
**Instead:** one concrete claim.

### 26. Emoji as bullet points and decoration
✨🚀⚡🔥💡 in headings and lists.
**Instead:** none, unless the product's own voice uses them.

### 27. Generic placeholder names and numbers
"Acme Inc", "John Doe", "10,000+ users", "99.9% uptime", "$1M saved".
**Instead:** realistic, specific content, or clearly marked placeholders.

### 28. Get Started / Learn More buttons
**Instead:** say what happens: "Start a free trial", "See the pricing", "Book a table".

---

## Motion

### 29. Fade-up on scroll for every section
**Instead:** most content should just be there. Animate to explain change, not to decorate (see interaction.md).

### 30. Floating/bobbing hero illustrations
**Instead:** still. Or motion that comes from the object (a ticker scrolls, a flap flips).

### 31. Hover that lifts the card with a bigger shadow
`hover:-translate-y-1 hover:shadow-xl` on every card.
**Instead:** a hover state that fits the object: underline, color change, a reveal.

### 32. Number counters that count up
**Instead:** just show the number.

---

## Imagery

### 33. 3D blob/abstract renders, isometric illustrations, "corporate memphis" people
**Instead:** real photos, real screenshots, diagrams of the actual thing, or type-only.

### 34. Browser-frame screenshot with a glow
**Instead:** crop the screenshot to the interesting part and show it at a readable size.

### 35. Stock photos of people pointing at laptops
**Instead:** no people, or real people.

---

## How to self-audit

Count how many of the 35 the page has.

| Count | Verdict |
|---|---|
| 0–1 | Fine |
| 2–3 | Justify each one in the token comment or remove it |
| 4+ | Start over from the source object |

Then ask: *"If I removed the logo and copy, could this be any startup's site?"* If yes, it's slop.
