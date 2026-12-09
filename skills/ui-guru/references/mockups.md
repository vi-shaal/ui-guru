# Mockups: generate them from scratch, every time

The skill ships no device kit. When a page shows a product, or the user asks for a mockup, build the
frame and the screen inside it fresh for this project in CSS and HTML (or SVG), following the
proportions and the checklist below. A mockup should pass as a product photograph at a glance and
survive a close look: wrong proportions, a misplaced camera, blurry text or UI that doesn't match
the brand are the mistakes people spot at once.

No device photos, no copyrighted device renders, no manufacturer marketing frames, no logos on the
hardware. The frames are original drawings with real-world proportions.

## 1. When to make one

- The page sells software or an app: the product UI is the proof (`taste.md` section 5).
- The user asks for a mockup, a device shot, a hero with the app, App Store screenshots, a case
  study image.
- Not when there is no product to show yet and the UI would be invented filler: use type, a
  photograph or a diagram instead.

## 2. The method

1. **Pick the device the user's customers actually use** for this product: phone for consumer
   apps, laptop or browser window for SaaS, desktop monitor for pro tools, tablet for reading and
   drawing. One device per shot unless the story is "works everywhere".
2. **Build the screen first, at the device's real CSS resolution** (section 3), with the site's own
   fonts, colours, icon set and real-looking data from the customer's world. Then scale the whole
   frame down with `transform: scale()` or container units, so text and spacing shrink together
   like a real screenshot. Never lay out the UI at the shrunken size.
   **Mind the scale factor** (displayed width ÷ real width). Text that must be read needs a real
   size of at least 11 ÷ factor: a phone shown 300px wide is scaled by about 0.76, so readable text
   is 15px or more in the real layout. Marketing shots therefore set the screen as a *poster*: one
   big moment, fewer elements, type 1.3 to 1.6× the app's usual size. Below that, text is
   deliberately skeletal (bars), never tiny real words.
3. **Draw the frame around it** from the proportions in section 3: outer radius, bezel, inner
   radius = outer − bezel (concentric), camera or island, side keys on the correct sides.
4. **Light it:** one light source for the whole section. A soft contact shadow under the device and
   a wider ambient shadow, both falling the same way as every other floating element on the page.
   An edge highlight (a 1px lighter line on the lit side, or a metal gradient on the rim) makes it
   read as an object.
5. **Place it in a scene** (section 4) and crop with intent.
6. **Run the checklist** (section 6) in the browser at 1440 and 390 wide. Fix, then look again.

## 3. Real proportions (CSS pixels)

Use these numbers. They match current hardware closely enough to read as real without copying any
one model.

| Device | Screen (CSS px) | Body aspect | Outer radius | Bezel | Details |
|---|---|---|---|---|---|
| Phone, island | 393 × 852 | 9 : 19.5 | 13 to 15% of width (about 46 at 300 wide) | 3 to 3.5% of width (about 10) | pill island 30% of width, 26 tall at 300 wide, 11px from the top, centred; side keys: action + 2 volume on the left, 1 long power on the right |
| Phone, punch-hole | 384 × 832 | 9 : 19.5 | 17% of width (about 52) | 3% (about 9) | 11px round camera centred, 11px from top; power + volume on the right |
| Tablet | 1024 × 1366 (portrait) or 1180 × 820 | 4 : 3 or 1.52 : 1 slim | 30 to 40 | 14 to 16 | front camera centred on the long top edge in landscape, keys on the top edge |
| Laptop | 1512 × 982 | lid 16 : 10 | lid 18, screen 6 | 12 sides, 20 bottom | camera notch or dot centred top; base 116% of lid width, 16 tall, finger notch 16% wide in the middle |
| Desktop display | 1920 × 1080 or 2560 × 1440 | 16 : 9 | 10 to 14 | 10 to 14, uniform | neck and foot centred; foot 30% of screen width |
| Browser window | page at 1440 × 900 | 16 : 10 | 12 | none | 40px bar: three neutral 10px dots (colour only in playful styles), an address pill 24 tall up to 360 wide, a 1px hairline under the bar |
| App window | 1280 × 800 | 16 : 10 | 12 | none | 36px title bar, centred title, sidebar slot |
| Watch | 205 × 251 | 0.82 : 1 | 34% of width | 6% | crown on the right, upper third |

- The status bar on a phone screen is 54px tall (island phones) with the time on the left and
  signal, wi-fi and battery on the right; the home indicator is a 134 × 5 pill, 8px above the
  bottom edge.
- A phone's content respects the safe areas: nothing important under the island or the indicator.
- Text inside the screen reads at 11px or more *at the displayed size*; smaller text must be clearly
  secondary or replaced by skeleton bars.

## 4. Scenes and compositions

A frame on a blank page reads as a diagram; a frame in a scene reads as a product.

| Scene | Build | Pairs with |
|---|---|---|
| Soft studio | flat neutral grey field, soft shadow | phones and tablets with bright screens |
| White sweep | white to light grey gradient floor, a faint reflection under stands | displays, phones |
| Plinth | the device on a stone or concrete block, raking light, a hard cast shadow and a contact shadow | laptops, objects with a flat base |
| Desk | wall, then desk top from a set height down, a plain keyboard | desktop displays |
| Brand field | a saturated brand-colour section, the device floating, a 2 to 4 word headline above | App Store screenshots, marketing bands |
| In the hand / on location | a licensed photograph with the screen composited in perspective | consumer apps; only with a real photo the client has rights to |

| Composition | How |
|---|---|
| Single framed screen | browser frame, full container width, slight perspective that settles flat on scroll |
| Laptop + phone | phone overlapping the laptop's lower right edge at 30 to 35% of the laptop width |
| Phone row | 3 to 5 phones showing a flow left to right, the middle one raised 24px |
| Floating fragments | main screen plus 2 to 3 cards (a notification, a chart, a comment) outside its edges |
| Cascade | 3 screens offset 24 to 48px diagonally, back ones at 70% |
| Large crop | one part of the UI at 150 to 200%, bleeding off the edge |
| Isometric stack | UI layers separated in 3D for architecture stories |

Scene rules: one device per scene, filling 60 to 80% of the scene's limiting dimension (height for
a portrait phone, width for a laptop or display); size in container units
(`container-type: inline-size` on the scene, widths in `cqw`) so the shot keeps its proportions at
every width; perspective 1,600 to 2,400px with rotations under 12deg; decorative parts
`aria-hidden`, the scene labelled with what the screen shows.

## 5. What goes on the screen

- **One moment, not a UI dump:** the dashboard with one row highlighted, the editor mid-edit, the
  chart with its tooltip open, the order confirmed. A cursor or a tap ring can point at the action.
- **Real-looking data from the customer's world:** names, amounts, dates and statuses that fit the
  market and the language. Placeholder people get local generated avatars (`placeholders.md`).
- **The site's own system:** same fonts, colours, radius and icon set as the page around it.
- Crop with intent: let the rest fall off the frame edge or fade to the ground rather than
  shrinking everything to fit.
- Dark UI on a light page (or the reverse) gives contrast; the accent stays the same.
- Mark sample data as illustrative in the report.

## 6. Zero-mistake checklist (check every item in the browser)

Frame
- [ ] Aspect ratio and radius match section 3; inner radius = outer − bezel (no thick corners).
- [ ] Camera, island or notch is centred and the right size; side keys are on the correct sides
      and do not overlap the screen.
- [ ] The rim has one edge highlight on the lit side; no hard black outline around the device.
- [ ] No brand logo, no real model name on the hardware.

Screen
- [ ] The UI was laid out at the real resolution and scaled down; nothing is squashed or
      stretched (check `aspect-ratio` of images inside).
- [ ] Status bar, safe areas and home indicator are in place on phones; time reads a believable
      value (09:41 is the convention).
- [ ] All text is legible at the displayed size, or deliberately skeletal; no lorem ipsum, no
      "John Doe", no broken characters.
- [ ] Fonts, colours and icons match the page; one accent.
- [ ] Content fits the screen with no overflow, no cut-off words, no scrollbar.

Light and placement
- [ ] Every shadow in the section falls the same way; a contact shadow sits under the device.
- [ ] Readable text is at least 11px at the displayed size (real size ≥ 11 ÷ scale factor).
- [ ] The device fills 60 to 80% of the scene's limiting dimension and never touches the section edge unless it
      bleeds on purpose.
- [ ] At 390 wide the shot is replaced by the phone alone or a crop; a desktop screenshot is never
      shrunk to phone width.

Motion (if any)
- [ ] Entrance: rise 24px and fade, 700ms ease-out; fragments follow with an 80ms stagger.
- [ ] Living UI changes one thing every 3 to 5s, pauses off screen and under reduced motion.
- [ ] Pointer tilt at most 6deg, hero mockups only.

## 7. Starting markup (adapt the numbers, never paste unchanged)

```html
<figure class="shot" aria-label="The booking screen with tomorrow's slots">
  <div class="phone">
    <div class="screen"><!-- the real UI, laid out at 393 × 852 then scaled --></div>
  </div>
</figure>
```

```css
.shot   { container-type: inline-size; aspect-ratio: 4 / 3; display: grid; place-items: center; }
.phone  { --w: 26cqw;   /* 26cqw wide → about 75% of a 4:3 scene's height */ --r: calc(var(--w) * .15); --b: calc(var(--w) * .033);
          width: var(--w); aspect-ratio: 9 / 19.5; padding: var(--b); border-radius: var(--r);
          background: oklch(0.16 0.004 260);
          box-shadow: 0 1px 0 1px oklch(1 0 0 / .08) inset,           /* lit rim */
                      0 2px 4px oklch(0 0 0 / .18),                    /* contact */
                      0 30px 60px -20px oklch(0 0 0 / .35); }          /* ambient */
.screen { height: 100%; border-radius: calc(var(--r) - var(--b)); overflow: hidden; position: relative; }
```
