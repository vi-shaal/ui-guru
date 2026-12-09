# Taste: how studios decide, and the numbers behind the look

Read this before `direction.md`. It explains how strong studios and product teams think, then gives
the values measured on award-level studio and product sites in late 2026, so a page lands in the
same league. Nothing here is a default. Every choice (font, icon set, colour, section) is made for
this project, from the user's audience and offer, and the report says why.

## 1. How a studio thinks (the order matters)

1. **Who is on the other side?** Name the visitor in one line: role, what they already believe,
   what they fear, what they came to check. A clinic owner checking whether software will cost her
   staff time is a different page from a developer checking an API's latency.
2. **What one thing must they leave believing?** One sentence. Every section either proves it or
   is cut. Studios cut more than they add.
3. **What is the proof?** The real thing beats a claim: the product UI doing its job, the work
   itself full-bleed, a number with a source, a customer's own words. Decide the proof before the
   layout, because the proof sets the layout.
4. **What should it feel like?** Three adjectives the client would sign (calm, exact, warm; loud,
   quick, cheeky). Each adjective becomes a measurable choice: calm means larger spacing and slower
   motion; exact means a grotesk, hairlines and a mono; warm means a serif or humanist sans and real
   photography of people.
5. **One idea to own.** A single memorable device carried through the page: a giant word, an
   italic turn in each headline, a live product list, a hand-drawn character, a colour band. One,
   not five.
6. **System, then screens.** Type scale, colour roles, spacing, radius, one icon style, one motion
   curve. Then build. Then cut again.
7. **Check with the user's eyes.** Squint test (does the one idea still read?), five-second test
   (can a stranger say what it is and who it is for?), phone test (is the hero still the hero at
   390px?).

### What end users actually like (and what they ignore)
- They like being understood in the first line: their situation in their words, not the company's
  mission.
- They like seeing the real thing early: product UI, the work, the people. Abstract blobs and stock
  smiles read as "nothing to show".
- They trust plain specifics: prices, numbers with units, named customers, fees shown up front.
- They like one clear next step, repeated at the end. Two equal buttons split attention.
- They notice craft without naming it: aligned edges, consistent icons, text that never touches an
  edge, motion that is quick and quiet.
- They ignore: badges above every heading, icon-in-a-circle feature grids, carousels of logos they
  don't know, and anything that moves without reason.

## 2. Type, as measured

Two systems cover almost every strong site:

| System | Families | Seen on |
|---|---|---|
| **Product** | one grotesk for display and text + one mono for labels, data and code (+ one accent face used once or twice: a serif italic, a pixel or hand face) | software, AI tools, developer products, fintech |
| **Studio** | one expressive display face (huge grotesk, wide, condensed or a light serif) + one quiet text sans | agencies, portfolios, brand studios |

Measured display settings (desktop, 1440px):

| Size | Weight | Tracking | Line height | Character |
|---|---|---|---|---|
| 48 to 56px | 400 to 500 | -0.01 to -0.05em | 1.0 to 1.1 | product hero, quiet confidence |
| 64 to 88px | 400 (serif) or 500 to 600 (sans) | -0.025 to -0.04em | 1.0 | centred serif statements, product launches |
| 96 to 160px | 300 to 600 | -0.02 to -0.09em | 0.85 to 1.05 | stacked words, studio claims |
| 200px and up | bold display | -0.015em | 0.75 | a studio wordmark as the hero |

- **Light and regular weights dominate at large sizes.** 300 to 500 is the norm above 64px. Bold
  everything is the template look. 600 to 700 appears only in grotesks that stay open at weight.
- **Tracking is always negative on display type**, and tighter as size grows; light weights take
  the tightest values (a 130px light can sit at -0.09em, a 52px medium at -0.01em). Body is 0.
- **Body text** is 16 to 20px, weight 400 (sometimes 500 for small UI), line height 1.4 to 1.5,
  colour at 60 to 70% of the ink (still 4.5:1).
- **Mono labels** are 11 to 12px, used for stats, data, code, captions, table headers and labels
  inside product UI. Many measured sites also put a tracked mono label above each heading; this
  skill does not (house rule 1, no eyebrows): the heading itself names the chapter.
- **The italic turn:** a light serif headline whose second line is the italic of the same face
  ("You plan the trip. *We carry the bags.*"). It reads human and premium in one move.
- **Uppercase display** belongs to studios and posters only, with tracking near -0.06em at 100px+.

Fonts that produce these looks for free are in `typography.md` section 4. Pick by the voice, not by
habit, and pick again for the next project.

## 3. Colour, as measured

- **Grounds:** pure white, a neutral near-white (lightness 0.97 to 0.985, chroma under 0.005), or
  a near-black (#0A0A0A to #111). Section bands step one notch (white to 0.97, or black to 0.16).
  Warm beige and cream bands are a common habit; this skill does not use them (house rule 14), and
  `ui_lint.py` flags them.
- **Ink:** near-black (#111 to #161618), never pure #000 on white for long text; muted text by
  opacity (60 to 70%) of the same ink.
- **One saturated accent**, used for the primary action and one or two highlights: tomato
  (oklch 0.65 0.2 35), signal orange (0.68 0.2 45), violet (0.5 0.2 290), electric blue (0.55 0.22
  260), lime (0.88 0.2 130) or forest green. Everything else is neutral. Two accents only when one
  is the product's own data colour.
- **The default primary button is ink, not colour:** a near-black pill with white text, the
  secondary an 8% ink tint. The accent then marks the one moment that matters.
- **Saturated fields** (a whole section in the accent, text in ink or white) are used once per page
  as a beat, often for the closing call or one feature.
- **Wide-gamut colour** (`color(display-p3 …)` or high-chroma OKLCH) makes the accent glow on
  modern screens; give an sRGB fallback.
- **Dark pages** use near-black, not navy, with one luminous accent and product UI as the light
  source.

## 4. Section flows, as measured

### Product page (10,000 to 19,000px tall)
1. Optional: a one-line announcement, only when there is real news to link to (`hero.md`).
2. Nav: logo left, 4 to 6 links centred or left, sign-in + primary pill right.
3. **Hero:** headline (often two short lines with a turn), one-line sub, one primary action or an
   email field with an inline button, sometimes a rating row. Then the product itself, large.
4. Logo strip of real customers in ink at 50 to 60% opacity (none if there are none yet).
5. **The problem**, stated plainly in one big sentence.
6. **3 to 5 feature chapters.** Each: an h2 that names the chapter and its benefit, one paragraph,
   real product UI. Alternate sides or stack; some pin while the UI changes on scroll.
7. **Proof:** numbers with units, quotes with names and roles, a case-study card.
8. **Fits your stack:** integrations grid.
9. **Trust:** security, compliance, uptime, for buyers who need it.
10. **FAQ** (5 to 8 real questions).
11. **Closing call:** a big line and the same primary action, often on a saturated or dark field.
12. Dense footer: 4 to 6 link columns, small legal line, a large wordmark optional.

### Studio site (4,000 to 13,000px)
1. **A giant claim or wordmark**, or full-bleed showreel video (poster frame first, so the page
   reads at once; no preloader for show, house rule 13).
2. **Selected work:** one project per full-height band, media first, title and sector small.
3. Services as a short list, not cards.
4. Clients and awards, quiet.
5. Contact: "Let's talk" as a pill with a live dot, or a huge mailto line.
6. Footer with the archive, socials, local time.

### Consumer product (phone plans, money, health, learning)
Hero with a centred statement and the product on a phone, then plan or price in one card, "how it
works" in three steps, stories from real customers, a playful "why we exist" section, FAQ,
closing call. Warmer type (a serif or rounded sans), witty sentence-case headings.

## 5. Imagery, as measured

| Kind | When | How |
|---|---|---|
| **Real product UI** in a frame | software of any kind | built in HTML with real-looking data, cropped to the part that matters (`mockups.md`) |
| **Full-bleed video of a real person** | healthcare, services, anything about people | muted, looped, 6 to 12s, a dark gradient under the text, poster image first |
| **The work, full-bleed** | studios | one piece per band, no borders, captions small |
| **Line or isometric diagram** | infrastructure, data, AI systems | 1px to 1.5px strokes in ink at 40 to 60%, one accent node |
| **Hand-drawn character or doodle** | to warm up a serious product | one per page or one per section, black line, flat fill |
| **Texture: dots, ASCII, dithering, grain** | developer tools, AI | behind the hero, low contrast, never behind body text |
| **Illustrated creatures, plants, shapes** | playful B2B | bright flat colour against a calm ground |

Never: generic stock photography, 3D blobs as filler, gradient meshes with no meaning, AI images
with garbled text or hands. Sources and placeholders: `placeholders.md`.

## 6. Motion, as measured

- **Studios and editorial sites:** smooth scroll (`smooth-scroll.md`), large reveals (text by word
  or line, media by clip-path), cursor followers on work. A loading moment only covers a real
  wait (house rule 13).
- **Product sites:** CSS keyframes (10 to 60 per page), sticky feature chapters, a canvas or
  shader texture in the hero at most, numbers that count up once, media that rises or unclips
  into place (no blur-in on type, except the blur-dissolve hero of fluid styles, `hero.md`). Heavy
  WebGL is rare; the product UI is the show.
- **Living product UI:** one thing changes inside a frame every 3 to 5s (a row arrives, a status
  flips). It proves the product works.
- Durations 200 to 600ms for UI, up to 1,200ms for hero reveals; ease-out to enter
  (`motion.md`).

## 7. Copy, as measured

- Headlines: 3 to 9 words, sentence case, often two short sentences where the second turns the
  first ("You write the brief. We ship the site.").
- h2s are claims or questions with a wink ("The best part? There's no setup."), not labels
  ("Features").
- No eyebrow labels above headings (house rule 1); the h2 carries the chapter name.
- Buttons say the action and the object ("Book a demo", "Start free trial", "See the work").

## 8. Taste checklist (run before showing anything)

- [ ] The visitor and the one belief are written in the plan, and every section serves them.
- [ ] Fonts, icon set and colours were chosen for this project, with a one-line reason each.
- [ ] Display type is light to medium weight with negative tracking; body is 16 to 20px.
- [ ] One accent, used for the primary action and at most two highlights; ground is white,
      neutral near-white or near-black (no cream).
- [ ] The real thing (product, work, people) appears in the first screen.
- [ ] One idea is carried through the page, and nothing competes with it.
- [ ] One icon style at one stroke weight (`icons.md`).
- [ ] Motion has a reason and stops under reduced motion.
- [ ] The phone version keeps the hero, the proof and the call in that order.
