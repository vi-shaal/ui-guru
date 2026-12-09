# Icons

One icon style per site, chosen for this project, drawn at one stroke weight that matches the type.
There is no house library: pick the set (or draw a custom set) from the voice and the type, the
same way fonts are picked (`typography.md` section 1). Icons support words, and replace them only
for controls with a conventional icon whose subject the context names (previous / next, close,
more, add, refresh, view modes...). The decision rule for each button, icon only, icon + label or
words: `components.md` section 2.

## 1. What a good icon set is made of

Read off strong commercial and open sets. Use these to judge a library before picking it, and to
draw any icon the chosen set lacks so it cannot be told apart.

| Property | The standard |
|---|---|
| **Grid** | 24 × 24 with a 2px live-area padding (icons draw inside 20 × 20). Dense UI sets: 16 or 20. |
| **Keylines** | shared shapes so icons weigh the same: a 20px circle, an 18px square, a 20 × 16 landscape and a 16 × 20 portrait rectangle. A circle icon looks as big as a square icon only because it is drawn slightly larger. |
| **Stroke** | one width for the whole set: 1.5px is the modern default at 24 (light, precise), 2px for bold or playful voices, 1 to 1.25px for luxury and editorial. Never mixed. |
| **Caps and joins** | round caps and round joins for friendly, modern sets; square caps and miter joins for technical or brutal sets. Never mixed in one set. |
| **Corner radius** | one radius on every rectangle (2 to 4px at 24), concentric where shapes nest. |
| **Knockouts** | where a badge or a second shape overlaps (a plus on a calendar, a clock on a window), the shape behind is cut with a gap equal to the stroke (1.5px). Shapes never touch or cross. |
| **Modifier badges** | plus, minus, check, cross, clock, lock sit in the bottom-right corner at about 9 to 10px, always the same place and size across the set. |
| **Detail budget** | 2 to 4 strokes inside the outline at 24. Details smaller than 2px vanish at 16px. |
| **Optical centring** | play and arrow icons shift towards their point; a triangle is centred by its mass, not its box. |
| **Pixel snapping** | strokes of odd widths sit on half pixels, even widths on whole pixels, so 1x screens stay crisp. |

### The styles of one set
A complete set ships one drawing in several styles. Use them for meaning, not decoration:

| Style | What it is | Use for |
|---|---|---|
| **Line** (linear) | outline at the set's stroke | default everywhere |
| **Solid** (bold, fill) | filled silhouette, inner details cut out as negative space | the selected or active state (tab bar, nav, toggles), and small sizes on busy grounds |
| **Duotone** (duo colour, bulk) | one shape at full ink, a second at 20 to 40% opacity or a second colour | feature tiles, empty states, onboarding; never inline in text |
| **Two-colour solid** | solid shapes in one dark ink on a saturated field | posters, marketing bands, stickers |
| 3D, clay, glass, skeuomorphic, illustrated | rendered objects | illustration, not interface icons; one per section at most |

Line for rest, solid for selected is the pattern most mobile tab bars and sidebars follow.

## 2. Where to get them (free; check each licence)

| Source | Licence | Character |
|---|---|---|
| Phosphor | MIT | 6 weights (thin to bold, fill, duotone) of one drawing; very versatile |
| Iconoir | MIT | 1.5px, slightly rounded, elegant |
| Hugeicons (free set) | MIT | large stroke-rounded set for product UI |
| Tabler | MIT | 2px technical, huge range for dashboards |
| Material Symbols | Apache 2.0 | variable font (fill, weight, grade, optical size); rounded, outlined, sharp |
| Remix Icon | Apache 2.0 | neutral line and fill pairs |
| Radix Icons | MIT | crisp 15 × 15 for dense apps |
| Mingcute, Solar, Majesticons, Akar, Basil, Pixelarticons | open licences (check each) | distinct voices: soft, duotone-first, pixel |
| Iconify / icones.js.org | index of 200,000+ open icons | search across sets; still use one set per site |
| Simple Icons | CC0 paths (trademarks apply) | brand logos only |

Paid sets are fine when the client licenses them. A custom set drawn to the rules in section 1 is
the strongest choice for a brand with a clear idea (a few product-specific glyphs, arrows that
match the logo's angle).

## 3. Choosing the set for this project

1. **Match the type.** Stroke weight follows the text weight at the size icons appear (text 400 →
   1.5px; text 500 to 600 → 1.75 to 2px; light display serif → 1 to 1.25px). Rounded terminals in
   the font → round caps; sharp grotesk or mono → square caps are allowed.
2. **Match the voice.** Exact and technical → precise 1.5px line, square-ish corners. Warm →
   rounded caps, soft corners, duotone tiles. Playful → 2px rounded or solid two-colour. Luxury →
   almost none, hairline 1px. Developer → line icons at 16px next to mono labels.
3. **Check coverage.** List every icon the screens need first; pick a set that has them all, or
   plan to draw the gaps to section 1.
4. **Decide the state rule.** Line at rest, solid when selected (or fill axis on a variable set).
5. Name the set, weight and reason in the report ("1.5px round line: matches the soft grotesk").

## 4. Not allowed

- **react-icons** (a grab-bag of mixed sets that leads to mixed styles and big bundles).
- Mixing two libraries on one page (brand logos excepted). `ui_lint.py`: `icon-mix`.
- Mixing stroke widths across icons on one page. `ui_lint.py`: `icon-stroke-mix` (inline 24-grid
  SVGs).
- Emoji as icons or bullets, and 3D emoji or 3D icon packs as interface icons.
- Font Awesome free as the main set, Ionicons, Feather (dated or unmaintained).
- Lucide by default: it is the template default seen everywhere. Keep it only when the project
  already uses it throughout (say so in the report).
- Apple SF Symbols on the web (Apple's licence forbids it outside Apple platforms).
- Icons in coloured circles above every card title.

## 5. Size and stroke in use

- Size to the text it sits with: icon ≈ 1.15 to 1.25 × the font size (16px text → 18 to 20px icon;
  13px nav → 16px icon). Standalone UI icons: 16 (dense), 20 (default), 24 (touch, mobile nav).
- One weight across the page. Fill or duotone only for selected/active states or feature tiles.
- Colour: `currentColor`, usually ink-2, ink on hover/active, accent only for the one highlighted
  state. Never multi-colour icons unless the set is duotone by design.
- Use icons at their design sizes (16, 20, 24, 32) or let the library scale strokes; avoid 17px or
  22px with 1px strokes on 1x screens. With `vector-effect: non-scaling-stroke` a custom set keeps
  its stroke at any size.

## 6. Alignment

- Next to text, align the icon to the first line (the `1lh` box method in layout.md section 6),
  never to the middle of a multi-line block.
- Gap icon → label: 6px at 13 to 14px text, 8px at 16px, 10px at 18px+.
- Leading icon in a button: padding on the icon side 2 to 4px smaller than the text side.
- Arrows that suggest movement ("→" on links) get a 2px nudge on hover, transform only.
- Chevrons in selects and accordions: 12 to 16px, ink-2, rotate on open (180deg, 200ms).

## 7. Install and use

Prefer inline SVG copied from the chosen set (no runtime, inherits `currentColor`, no font flash).
In frameworks, use the set's own package and set the size and weight once, for example:

```tsx
// React, any set with a component package
<ArrowRightIcon size={16} strokeWidth={1.5} aria-hidden />   // name and props per the set's docs
```

```html
<!-- Plain HTML: inline the SVG; the stroke is set once on the svg -->
<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor"
     stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
  <path d="M5 12h14M13 6l6 6-6 6"/>
</svg>
```

Variable icon fonts (Material Symbols): load only the axes and icon names used
(`&icon_names=home,search&display=block`); selected state `font-variation-settings: "FILL" 1`.

## 8. Accessibility

- Decorative icons (next to a label): `aria-hidden="true"`.
- Icon-only buttons: `aria-label` on the button naming the action ("Previous month", not "caret
  left"), tooltip for sighted pointer users (`components.md` section 2).
- Status icons pair with text ("Paid", "Failed"), never colour or icon alone.
- Icons inside links underline-free; the link text carries meaning.

## 9. Brand and social logos

Use official press-kit SVGs or Simple Icons (brand trademarks still apply: use logos only to link to
the brand or show real integrations or customers). Monochrome in ink-2 for logo strips; full colour
only in integration grids.
