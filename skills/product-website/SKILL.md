---
name: product-website
description: >-
  End-to-end playbook for designing, building, animating, and verifying public
  product websites, marketing portals, and landing pages. Covers scope and
  section-blueprint alignment, anti-filler copywriting, cohesive color and
  surface tokens, bespoke SVG visual metaphors, aspect-ratio scaling,
  breakpoint-specific responsive re-composition, purposeful Anime.js and CSS
  motion with physics guardrails, and dual-viewport Chromium verification. Use
  whenever the user asks to create, plan, redesign, animate, or polish a
  product homepage, official website, marketing site, or showcase landing page.
  Do NOT use for internal admin panels, operational consoles, or backend work.
---

# Product Website Playbook

Build public product websites that read like flagship software sites rather than
generic marketing templates or interactive component demos. Follow the seven
stages in order so content, visual direction, responsive framing, and motion
reinforce one another on the first pass.

## Stage 1: Scope & Section Blueprint (Before Coding)

Align on four facts before writing markup or styles:

1. **Site type vs. internal app:** confirm this is a public product website, not
   an operational console. Product websites earn clarity through generous
   imagery, breathing room, visual drama, and restrained motion — do not carry
   over flat, high-density dashboard constraints.
2. **Audience and primary conversion:** identify the visitor (developer,
   consumer, team buyer) and lock at most **one primary CTA** (e.g. Download /
   Get Started) plus **one secondary CTA** (e.g. Docs / Architecture).
3. **Real vs. preview scope:** verify which features actually ship today so
   headlines, badges, and mockups never imply unshipped capabilities.
4. **Section blueprint (5–7 sections total):** enforce **one screen = one core
   idea** (Hero → 4–5 capability sections → FAQ / trust → Closing CTA → Footer).
   Before implementing, write a one-line contract per section:

   ```text
   Section -> Core user outcome | Visual metaphor | Desktop vs. Mobile framing
   ```

## Stage 2: Copy & Anti-Slop Discipline

Let large product visuals carry the story; text only frames and names the value.

- **Cut filler subtitles:** if the heading and visual already explain the
  section, drop redundant wrap-up lines ("Everything you need, out of the box").
- **Never instruct users how to operate a graphic:** omit helper captions under
  interactive visuals ("Click any card to bring it forward", "Hover a node to
  highlight"). Affordance, hover lift, and spring feedback must make interaction
  self-evident; instructional captions make a homepage feel like a demo widget.
- **Translate internals into outcomes:** keep internal module names, protocol
  acronyms, cipher names, and low-level retry strategies in technical
  documentation. Headlines speak in user-perceived results ("Discover nearby
  devices automatically", "Fast links that stay up on weak networks").
- **Use neutral, timeless examples:** inside mockups, use generic labels (e.g.
  `Photos`, `Design`, `Workspace`, `Projects`) rather than third-party product
  brands.
- **Externalize copy:** store marketing strings and sample datasets in a
  dedicated data file (e.g. JSON) separate from UI components so wording edits
  and localization never churn layout code.

## Stage 3: Color, Surface & Typography System

Lock one disciplined visual system across the entire page.

### Canvas & Depth

- **Single seamless canvas:** choose one continuous background (e.g. deep
  obsidian `#09090b` for technical/developer tools, warm off-white for editorial
  or consumer products) instead of alternating hard-edged striped bands.
- **Ambient light & soft framing:** place low-opacity radial glows behind hero
  and focal graphics, separate surfaces with `1px` translucent hairlines
  (`rgba(255,255,255,0.08–0.13)` on dark), and use subtle bottom/gallery fade
  masks so tall visuals melt naturally into the canvas.

### Four-Role Color Budget

| Role             | Rule                                                                        |
| ---------------- | --------------------------------------------------------------------------- |
| Neutral surfaces | 3 steps max: canvas, surface card, elevated highlight + 3 text muted tiers. |
| Brand accent     | 1 primary accent reserved for primary CTAs, active switches, focus rings.   |
| Semantic status  | Used only where state carries real meaning (online/direct, relay/warning).  |
| Decorative hues  | Avoid rainbow badges, random per-card gradients, or multi-color headings.   |

### Typography Rhythm

- Pair one clean geometric/grotesque UI font with one monospace font using
  `font-variant-numeric: tabular-nums` for latencies, addresses, throughput, and
  counters so live numbers never jitter horizontally.
- Create clear scale contrast: large tight-tracked display headlines
  (`clamp(...)`, negative letter-spacing), muted body copy with constrained
  measure (`~45–60ch`), and small uppercase monospace section eyebrows.

## Stage 4: Visual Metaphors & Aspect-Ratio Scaling

Never default to identical 3-column equal card grids across consecutive
sections. Match each product concept to a concrete visual metaphor:

| Concept                    | Preferred Visual Pattern                                                               |
| -------------------------- | -------------------------------------------------------------------------------------- |
| Multi-device product hero  | Single unified SVG (primary laptop/desktop + overlapping bottom-right phone).          |
| Discovery / proximity      | Live radar canvas with discovered device avatars around a central self node.           |
| 3 parallel daily workflows | Fanned overlapping cards (poker-card cascade, ~1/3 overlap, click to lift to the top). |
| Many-to-one aggregation    | Hub-and-spoke unified SVG (surrounding devices feeding a unified central view).        |
| Web or service access      | Minimal browser frame showing one clean view (no fake search bars or noisy chrome).    |
| Performance / mode tuning  | Interactive telemetry chart with mode switcher embedded **inside** the card header.    |

### Keep Mockups Cohesive

- **Unify spatial relationships in SVG:** when devices or nodes must stay
  spatially aligned (laptop + corner phone, surrounding nodes + central hub),
  draw them in one SVG `viewBox` rather than loose HTML blocks that wrap into
  broken rows on narrow viewports.
- **Embed controls inside the artwork:** place mode switchers and filters inside
  the product card header instead of floating detached tab bars above the
  visual.

### The Aspect-Ratio Scaling Rule (Making Visuals Truly Big)

Widening an overly wide, flat graphic (`2.4:1+`) still leaves internal text and
widgets tiny — especially on phones.

- **Offload secondary panels across devices:** if a desktop frame holds both a
  primary dashboard and a secondary list while a phone sits beside it, move the
  secondary list onto the phone so the desktop window narrows dramatically.
- **Tighten the `viewBox` ratio (`~1.6:1–1.8:1`):** a narrower combined canvas
  scales every internal font, card, and icon up by 30–50% at the same viewport
  width.
- **Frame the hero above the fold:** tighten top padding and heading/CTA spacing
  so the hero graphic enters decisively on both `1440×900` and `390×844`.
  Tasteful edge-bleed (`110%–130%` centered within an `overflow-x-clip` wrapper)
  adds flagship scale as long as core text stays unclipped.

## Stage 5: Responsive Re-Composition

Treat mobile and tablet as distinct compositions, not shrunken desktop pages.

- **Swap device framing by viewport:** show a computer frame on desktop/tablet
  (`>= 768px`) and a phone frame on small screens (`< 768px`) when illustrating
  cross-device features.
- **Swap diagram orientation:** provide a dedicated vertical SVG for mobile when
  a horizontal desktop topology SVG would become unreadable at `390px`.
- **Tune scale per breakpoint:** keep stacked/fanned cards compact on mobile,
  then enlarge card dimensions, internal typography, and horizontal spread
  substantially on `lg` and `xl`.
- **Footer grid discipline:** never collapse a 4-column footer into one towering
  vertical stack on mobile. Place the brand summary on top and arrange link
  groups in a compact `2×2` grid on mobile (`grid-cols-2`), `4` horizontal
  columns from `sm`/`md`, and brand + `4` columns side-by-side on `lg+`. Keep
  link labels concise enough to sit on a single line in 2-column mobile mode.

## Stage 6: Purposeful Motion System

Use motion to convey spatial hierarchy and cause-and-effect — never scatter
unrelated animations across every element. Limit each section to **one primary
kinetic moment**.

### Engine Split

- **CSS keyframes** for subtle ambient loops (status beacons, progress shimmer,
  blinking terminal cursor).
- **Lightweight JS motion library** (e.g. Anime.js v5: `createTimeline`,
  `spring`, `svg.createDrawable`, `stagger`, `createScope`) for orchestrated
  entrances, physics interactions, and SVG morphing.

### High-Value Motion Patterns

- **Hero entrance timeline:** primary device settles → corner device springs in
  → live waveform draws left-to-right → device rows stagger in + headline
  metrics roll up.
- **Scroll-triggered fan deal:** cards start stacked like a closed deck and deal
  out into a fan via `spring()` when scrolled into view; clicking or hovering
  lifts cards with natural damping.
- **Synchronized curve morphing:** switching modes interpolates SVG path points,
  area fill, and numeric readouts in lockstep via a single tweened state object
  while a tracer dot rides the live `getPointAtLength()` curve.
- **Cause-and-effect radar / hub sync:** drive the radar sweep angle in JS and
  trigger a node's elastic pulse and ring expansion at the exact instant the
  beam crosses that node's bearing; draw converging topology cables sequentially
  on reveal.

### Motion Engineering Guardrails

1. **SSR & reduced motion first:** render complete, visible markup on the server
   so nothing is stuck invisible before hydration. Guard every JS animation with
   `prefers-reduced-motion: reduce` and fall back to crisp static state updates.
2. **Lifecycle hygiene:** wrap component animations in `createScope({ root })`
   and call `scope.revert()` **only on unmount**. Never call `scope.revert()`
   between interactive state transitions (hover, active card, tab switch), or
   elements will snap back to `0` for a frame before animating.
3. **Avoid CSS vs. JS `transform` fights:** remove `transform` from CSS
   `transition-property` on any element whose `x`/`y`/`rotate`/`scale` is driven
   by JS physics.
4. **Never chain relative offsets after a `spring()`:** a spring's settling tail
   is much longer than its perceived duration; place subsequent timeline steps
   at explicit **absolute timestamps** (`0`, `120`, `180`, `260`) instead of
   relative `'-=...'` offsets.
5. **Clean up `createDrawable` attributes on complete:** remove
   `stroke-dasharray`, `stroke-dashoffset`, and `pathLength` inside `onComplete`
   so subsequent path morphs or state toggles never leave dashed artifacts.
6. **Accessible SVG interaction:** do not attach `onClick` handlers or
   `role="button"` directly onto SVG `<g>` elements; render native
   percentage-positioned `<button type="button">` overlays inside a `relative`
   wrapper so keyboard navigation, focus rings, and screen readers work cleanly.

## Stage 7: Closed-Loop Verification

Never hand off a website after checking code alone. Pass all three gates:

1. **Static gate:** formatting, linting, typecheck, and production build pass
   with zero errors.
2. **Dual-viewport visual gate:** capture real headless Chromium screenshots at
   both **1440px desktop** and **390px mobile** (full page and per-section
   tiles). Visually inspect:
   - Hero framing above the fold on both viewports.
   - Zero clipped labels or awkward orphan wraps at viewport edges.
   - Readable mobile diagrams (no microscopic desktop SVGs).
   - Compact multi-column mobile footer and balanced desktop columns.
3. **Interactive smoke gate:** in headless Chromium, scroll through lazy
   sections and programmatically click every interactive control (toggles,
   fanned cards, tabs, mode switchers). Verify **zero console or uncaught
   runtime errors** and confirm final DOM transforms, SVG path updates, and
   numeric readouts match the expected state.
