---
name: landing-page-design
description: Build a conversion-focused landing page or proposal page from a short text brief, with no visual reference. Use when asked to create a landing page, sales page, product page, offer page or proposal page for a brand or product.
---

# Landing page design (from a brief only)

You get a short brief: brand, product/offer, audience, price, goal (CTA). No mockups,
no screenshots. Your job is a finished, single-file HTML page that looks designed for
this brand, not templated.

## 1. Read the brief → write a one-paragraph creative direction

Before any code, answer in a short comment at the top of the file:
- **Who is the buyer** and what moment are they in when they land here?
- **One job of the page** (buy, book a call, join list). Only one primary CTA.
- **The brand's world**: materials, places, rituals, vocabulary of this product.
  Every visual choice below must come from this world.

If the brief is missing price, audience or CTA, ask once. Otherwise make sensible
assumptions and list them in the comment.

## 2. Design tokens first

Write a `:root` block before any component CSS:
- 4–6 colour tokens named by role (`--ground`, `--ink`, `--muted`, `--accent`, `--line`, `--surface`).
  Neutrals get a slight hue bias toward the accent. No pure #808080 greys.
- Light AND dark values (`prefers-color-scheme` + `[data-theme]` overrides).
- Two or three fonts from Google Fonts with fallbacks: a characterful display face,
  a readable body face, optional mono/utility face for data (dosages, specs, prices).
- A type scale (5–6 steps) and a spacing scale. Use only these values.

### Banned defaults (they look AI-generated)
- Purple→blue gradient hero on white.
- Cream background + serif + terracotta accent.
- Near-black with one neon accent.
- Emoji as section icons, everything centered, the same rounded shadow card everywhere.
- Fake "01 / 02 / 03" numbering when the content is not a real sequence.

## 3. Page structure (direct-response order)

1. **Hero** – headline with the outcome the buyer wants (≤ 10 words), one sub-line on
   how, primary CTA, price or risk reversal near the button. Size the hero to its content, never `100vh`.
2. **Problem** – name the buyer's situation in their own words (2–3 short points).
3. **Mechanism** – how the product works. Use the product's real units and
   conventions (mg per serving, minutes before bed, hours saved, steps of a process).
4. **Product detail** – one block that only this product could have
   (e.g. a Supplement Facts panel, a spec table, a sample deliverable).
5. **Proof** – only real proof from the brief. If none is given, leave a clearly
   marked placeholder. **Never invent reviews, ratings, customer counts or certifications.**
6. **Offer** – what they get, price, guarantee, the same CTA again.
7. **FAQ** – 4–6 real objections answered plainly.
8. **Footer** – legal line; for supplements add the standard disclaimer.

## 4. Copy rules

- Write from the buyer's side: outcomes, not features.
- Short, direct sentences. Active voice. No filler ("unlock", "elevate", "game-changer").
- Buttons say exactly what happens: "Get the 30-night pack", not "Learn more".
- Regulated categories (health, finance): no medical or income claims; use
  "supports", "helps", and add the disclaimer.

## 5. Build rules

- One `.html` file, inline CSS, no frameworks unless asked. Semantic HTML.
- Mobile first; works at 375px with no horizontal scroll. Side gutter ≥ 16px.
- Flex/grid with `gap` for spacing. Visible focus states. `prefers-reduced-motion` respected.
- At most one orchestrated animation (e.g. hero load). Content visible without JS.
- Images: if none are provided, use CSS/SVG shapes from the brand world, never stock-photo placeholders.

## 6. Self-review before delivering

Check and fix:
- [ ] Could this page belong to a different brand with only the logo swapped? If yes, push the brand world harder.
- [ ] Only one primary CTA, repeated, same wording.
- [ ] No invented proof. Disclaimers present where needed.
- [ ] Both themes readable; phone width works.
- [ ] Save what you learned: if the user corrected something, add it to this skill under "Learned rules".

## Learned rules
(Add rules here after each project so the next page starts better.)
