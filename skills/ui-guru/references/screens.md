# Screens and flows

Plan every screen before building one. A site is a set of screens that share one system and tell one
story.

## 1. Screen sets by site kind (start here, cut what the brief does not need)

| Site kind | Screens |
|---|---|
| SaaS / AI product | Home, Product or Features (1 to 3 deep pages), Pricing, Customers (index + story), Changelog, Docs entry, Sign in, Sign up, 404 |
| Developer tool / library | Home (install command in hero), Docs (sidebar + content + on-this-page), Examples gallery, Changelog, Pricing/Sponsor |
| Agency / studio / portfolio | Home (work-led), Work index (filterable), Case study, About, Contact, 404 |
| Store / e-commerce | Home, Collection (filters, sort, grid), Product (gallery, variants, add to cart, details), Cart drawer, Checkout (steps), Order confirmation, Account |
| Restaurant / hospitality | Home, Menu, Booking (date, time, party size → details → confirmation), Location & hours, Private events |
| Local service / clinic | Home, Services (index + detail), Booking, About/team, Reviews (real only), Contact & map |
| Editorial / report / blog | Home or cover, Article (reading column, figures, footnotes), Index/archive, Author, Newsletter signup |
| Dashboard / web app | Overview, List/table view, Detail view, Create/edit form, Settings (tabs), Empty states, Loading (skeletons), Error, Onboarding (first run), Command menu |
| Event / launch | Home with countdown or date, Schedule/agenda, Speakers, Tickets, Venue, FAQ |
| Non-profit | Home, Mission/impact (real figures only), Programs, Stories, Donate (amount presets, recurring toggle), Get involved |

Single landing page: hero → product/offer shown → how it works → proof → pricing or booking → FAQ →
final CTA → footer. Five to eight sections; each one earns its place.

## 2. Section plan format (write this before building)

```
Screen: Home
1. Header (sticky, blur after scroll) - logo, 4 links, Sign in, primary CTA
2. Hero (composition C) - "headline" / sub / install cmd + button / isometric figure, dot-field effect
3. Product (stacked) - title + subtitle, wide product UI with tab row (3 views)
4. Features (bento, 5 tiles) - title + subtitle, each tile a real visual
5. Proof (list) - 6 real customer logos in ink-2, one quote from the brief
6. Pricing (3 plans) - toggle monthly/yearly
7. FAQ (list) - 7 questions from real objections
8. Final CTA (single statement) - one sentence + button
9. Footer - 4 columns, legal row, theme toggle
```
Check the plan: no two neighbouring sections share a shape; every section has a visual; no eyebrow
anywhere; the main action appears in the hero, mid-page and at the end.

## 3. Cross-screen consistency (one system per product)

Every page and screen of one product is built from **one** tokens file and one stylesheet: the same
style file, trend accent and motion temperament (`interaction-patterns.md` section 0). Variety
lives between products, never between pages of the same product. If a page seems to need a
different look, change its composition (section shapes, visual kind), not its system. Before
adding a screen, check that it introduces no new colour, radius, font size, shadow or easing; if
it needs one, add it to the shared tokens and use it everywhere it applies.


- One header and one footer component for all marketing screens; the app shell is separate.
- Same container, gutter, type scale, radius family, button family and icon library everywhere.
- Page titles sit at the same position and size on every inner page.
- Active nav state shows where you are; breadcrumbs on deep pages (3+ levels).
- Transitions between screens: a cross-fade (View Transitions), shared elements for list → detail.
- Every screen has a `<title>` ("Page — Brand"), meta description, and its own Open Graph image if
  shared publicly.

## 4. App screens (dashboards, tools)

- Shell: sidebar 240 to 264px (collapsible to 56 to 64px icons) or a top bar for simple apps; content
  max width 1200 to 1440 or full width for tables; page header with title, description and the
  primary action at the right.
- Density: 14px base text, 32 to 40px rows, 16 to 24px section gaps. Offer a compact mode for tables.
- Every view has its loading (skeleton), empty, error and populated state designed; show at least
  the empty and loading states in the build.
- Forms in settings: label left and field right at ≥1024px (two-column settings layout), stacked below.
- Keyboard: ⌘K command menu, shortcuts shown in menus, focus states everywhere.
- Boards, calendars and planners: run the drag test (`interaction-patterns.md` section 12); items
  laid out by a status, date or order the user changes move by drag, with keyboard and menu paths.
- Toolbars, steppers and row actions: icon buttons where the icon is conventional, icon + label for
  the page's own actions (`components.md` section 2). No boxed "Prev" / "Next" words.
- No Lenis, no scroll reveals, motion intensity at most 2 inside the app.

## 5. Multi-screen deliverables (when the user asks for "multiple screens" or "mockups of the flow")

- Build each screen as a real route or a separate HTML file, plus an overview page that shows all
  screens as framed thumbnails in a grid (browser frames for desktop, phone frames for mobile),
  in flow order, with a hairline connector or step numbers under each frame and the screen name.
- Desktop and mobile versions side by side when responsive behaviour matters.
- Use the same sample data across screens (the same user, the same project names) so the flow reads
  as one story.
- Frames and composition: `mockups.md`.

## 6. Utility screens (do not forget)

- **404:** on-brand, one sentence, a search field or links to the main sections, the header and footer.
- **Sign in / sign up:** centred card or split with a product visual; social sign-in buttons only for
  providers the product supports; password rules shown before the error.
- **Legal (privacy, terms):** reading column, table of contents, last-updated date. Content comes
  from the client; use clear placeholders.
- **Cookie notice:** a small bottom-left card with Accept and Settings, never a full-screen wall
  (unless law requires consent before any tracking, then equal-weight Accept/Reject).
- **Maintenance / offline:** one screen with status and expected time.

## 7. Mobile app screens (patterns from category leaders)

Measured on leading learning, money, food, AI-chat and health apps. Use as the starting structure
for mobile screens; the style comes from the project.

- **One job per screen.** The primary object is the biggest thing on it: the balance, the amount
  being sent, the score, the book cover, the question. Everything else is smaller and quieter.
- **Primary action:** a full-width button pinned above the home indicator, 52 to 56px tall, radius
  14 to 28 (or a pill), in the brand colour or ink. One per screen; the secondary is a text button.
- **Root screens** get a large title (28 to 34px, bold); detail screens a small centred title with
  a back chevron. Tab bar of 3 to 5 labelled items, line icons at rest and solid when selected.
- **Lists:** 56 to 72px rows with a leading icon, avatar or thumbnail, a title and one meta line, and
  a trailing value or chevron. Money values right-aligned with tabular figures, change in green or
  red with a sign and a percentage.
- **Cards:** 16 to 24px radius on 16 to 20px screen margins, 8pt rhythm, flat with a hairline or
  a ground step; shadows only on sheets and floating bars.
- **Horizontal carousels** for browse-heavy content (food, books, courses), each with a section
  title and a "See all"; vertical lists for anything the user must compare.
- **Input-first money screens:** the amount field is huge (40 to 56px), currency as a flag chip,
  fees and arrival time listed line by line under it, a guarantee pill. Trust comes from plain
  numbers, not decoration.
- **Learning screens:** one card per question, a big interactive figure, a feedback bar that slides
  up ("Correct" + points), streaks and progress dots; a mascot or character is welcome here.
- **Chat screens:** user messages in a tinted bubble on the right, replies as plain text on the
  left at full width, a pill composer at the bottom with attach, voice and send; minimal chrome.
- **Health and media screens** go dark: near-black ground, a ring or dial for the headline score,
  2-up metric tiles, cinematic thumbnails.
- **Store screenshots:** a 2 to 4 word headline above the device on a brand-colour field, real UI
  inside (`mockups.md`), one benefit per screenshot.
