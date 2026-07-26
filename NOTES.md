# Notes — Ten Website Languages

Ten self-contained pages, one fictional subject, the same eleven content sections in every one. The only variable is the design language.

**The subject.** *Halden* — founded March 2019, Oslo and Lisbon, eleven people, revenue-funded. It makes "instruments for careful work": an append-only record system built on the premise that *the record is the product*. Eight named modules (Ledger, Atlas, Signal, Draft, Vault, Relay, Cadence, Prospect), three tiers (Solo €19 / Studio €58 per seat / Institution by contract), and four named customers drawn from deliberately unlike sectors — a Norwegian municipality, a restaurant group, a museum, an estates company — chosen so that no design can lean on a single industry's visual clichés.

The subject is a placeholder that argues with itself: it has enough opinion to give copy something to be *about*, and enough abstraction that a law firm, a hardware startup, a museum, or a personal portfolio could inhabit any of these ten with a copy and palette swap.

**Shared quality floor across all ten.** Correct at 380 / 768 / 1280 / 1920 with no horizontal overflow; keyboard navigable with visible styled focus; semantic HTML with `aria-hidden` or `alt` on decorative graphics; body text at WCAG AA; `prefers-reduced-motion` honoured; no console errors; all theme decisions in `:root` custom properties at the top of each file.

---

## 01 — Swiss Ledger
**File:** `designs/01-swiss-ledger.html`

**Thesis.** A website is a printed document that happens to be lit from behind. It should behave like a well-set page: fixed grid, hairline rules, tabular numerals, and no movement it did not earn.

**Reference points.** Swiss typographic style via Müller-Brockmann's grid systems; the annual-report tradition; Edward Tufte's small-multiple density; the *Financial Times* pink-paper stats table; a bank statement.

**Axis positions.**
- *Layout* — symmetric twelve-column grid, and the grid is made visible on request
- *Type* — deliberately flat scale (1.20 ratio), one grotesque, one monospace for figures, tight tracking, tabular numerals throughout
- *Colour* — near-monochrome: ink on warm paper, plus a single vermilion that appears perhaps thirty times on the whole page
- *Density* — the densest of the ten; a twelve-row specification table, an eight-row register, six figure cells
- *Texture* — print: hairlines, rules, no shadow anywhere, `--radius: 0`
- *Motion* — **none, deliberately.** `--dur: 0ms`. The only movement is a focus ring and the masthead clock ticking every thirty seconds
- *Navigation* — sticky rule bar with numbered anchors

**Technique.** CSS Grid named areas and explicit column spans driven by a `--span` custom property; `position: sticky` on both the register header and the specification table's `thead`, tuned to sit exactly under the masthead; CSS counters numbering the register and the FAQ. The visible move is a **CSS-only grid overlay** — a checkbox before the overlay in source order toggles a twelve-column and 24px-baseline diagram over the whole viewport with no JavaScript. It serves the design because this language's argument *is* the grid, and the page can prove it on demand.

**Best suited for.** Financial and legal practices, archives and records offices, research institutions, hardware specification pages, anything with a lot of true numbers. It flatters subjects that gain credibility from restraint.

**The risk.** Read as boring by anyone who is not already sympathetic. Zero motion reads as "unfinished" to some stakeholders. The flat type scale means a weak headline has nowhere to hide — the copy has to be genuinely good. And Swiss revival has been the safe prestige choice for long enough that it can read as a lack of a point of view rather than a strong one.

---

## 02 — Nocturne Terminal
**File:** `designs/02-nocturne-terminal.html`

**Thesis.** The interface should admit that it is a machine, and be better company for the admission. Give the reader the keyboard and get out of the way.

**Reference points.** VT220 amber phosphor; `man` pages; `git log`; Berkeley Mono and the developer-tool aesthetic of Linear and Warp; the sober end of cyberpunk, before it becomes neon.

**Axis positions.**
- *Layout* — list-dense: a log stream. Rows, not cards; no sidebar
- *Type* — one monospace family for absolutely everything, flat scale, lowercase running text with uppercase small labels
- *Colour* — dark-first: warm off-white body on carbon, amber accent, one lime and one rose for state
- *Density* — dense; a `ls -lh` listing, an eleven-row matrix, an inline sparkline
- *Texture* — terminal: scanlines in `multiply`, an amber bloom in `screen`, `feTurbulence` grain in `overlay`, and a vignette
- *Motion* — hover-reactive plus one continuous ambient element: the blinking caret
- *Navigation* — **command palette**, ⌘K / Ctrl+K, with `/` as a secondary trigger

**Technique.** A command palette with hand-written **fuzzy subsequence matching** — contiguity and word-boundary bonuses, length penalty, per-character match highlighting — plus roving `aria-selected` listbox semantics, a focus trap, and focus restoration on close. Underneath it, the CRT is a three-layer `mix-blend-mode` composite over an `feTurbulence` grain. It serves the design because a terminal that cannot be driven from the keyboard is a costume, not a language.

**Best suited for.** Developer tools, infrastructure, security, data platforms, anything sold to people who live in a shell. Also works surprisingly well for a personal portfolio if the person is technical.

**The risk.** Monospace at length is genuinely harder to read, and the `man` page section pushes that limit. The CRT layers are a taste that curdles fast — one notch more and it is a Halloween costume. And every second infrastructure startup has now shipped some version of this, so the freshness has a short half-life.

---

## 03 — Atelier Papier
**File:** `designs/03-atelier-papier.html`

**Thesis.** Reading is the primary act. Everything else on the page is an interruption that has to justify itself before it is allowed to exist.

**Reference points.** Letterpress and the deckled edge; French fashion-house editorial; *The Gentlewoman* and *Apartamento*; Robert Bringhurst on the well-set page; the small-caps standfirst of a printed quarterly.

**Axis positions.**
- *Layout* — editorial multi-column, with real `columns` typesetting in the plates, the essay and the correspondence
- *Type* — the widest scale contrast of the ten (a 10× spread from label to cover line), an old-style serif for text and display, a humanist sans for the small matter, small caps, drop caps, oldstyle numerals
- *Colour* — paper-light: warm bone stock, near-black ink, one oxblood, and a rose that only appears inside the black overlay
- *Density* — airy but text-rich; the space is between blocks, not inside paragraphs
- *Texture* — letterpress: `feTurbulence` paper grain in `multiply`, a subtle deboss on the display type, and torn deckle dividers
- *Motion* — entrance-choreographed; blocks stage in on `IntersectionObserver` with a stagger derived from document order
- *Navigation* — full-screen **overlay index**, with focus trap, Escape, and focus restoration

**Technique.** An SVG filter pairing **`feTurbulence` with `feDisplacementMap`** to chew a straight rectangle into a ragged, plausibly torn paper edge — the same filter reused for every divider on the page, at zero additional cost. Combined with genuine CSS multi-column typesetting (`break-inside`, `column-rule`, `orphans`/`widows`, justified and hyphenated). It serves the design because paper is the whole claim, and a straight edge would give the lie away.

**Best suited for.** Publishers, galleries, restaurants, fashion, architecture practices, essayists, anyone whose product is judged partly on taste. Excellent for a portfolio with real writing in it.

**The risk.** Justified text plus hyphenation goes wrong quickly in narrow columns on a phone. The letterpress deboss depends on a light background and collapses if anyone later asks for a dark mode. And this language reads as *expensive*, which is wrong for a subject that wants to seem accessible or cheap.

---

## 04 — Rebar
**File:** `designs/04-rebar.html`

**Thesis.** Confidence is a layout decision. Say one thing enormously, put it slightly in the wrong place, and stop apologising for taking up room.

**Reference points.** Wolfgang Weingart and the post-Swiss break; Barbara Kruger's caption bars; safety and wayfinding signage; construction-site hoardings; the honest end of neo-brutalist web, before it became a Figma template.

**Axis positions.**
- *Layout* — broken and asymmetric with **genuine overlap**: the claim blocks share grid columns, the hero stamp is pulled up out of its row, the argument's ghost numeral sits underneath its own text
- *Type* — extreme contrast, condensed heavy display in all caps with negative tracking, treated as an object rather than a sentence; tiny monospace for everything factual
- *Colour* — high-chroma: safety orange, near-black, bone. Three colours, no tints, no gradients
- *Density* — medium; it needs air around the shouting to work
- *Texture* — flat with hard engraved shadow — 8px offset, zero blur
- *Motion* — instant. `--dur: 0ms`, `--ease: steps(1,end)`. Buttons jump into their own shadow. One continuous marquee
- *Navigation* — **inline anchors in the flow**: a bordered strip of numbered links, part of the composition, not stuck to anything

**Technique.** `mix-blend-mode: difference` on the marquee track, so white type inverts against the orange band into a hard electric cyan that no colour value in the file actually specifies — plus CSS Grid overlap through named areas and shared column spans. The outline hero word is wrapped in `@supports (-webkit-text-stroke)` so it never renders as invisible transparent text where the stroke would not paint.

**Best suited for.** Agencies, music and events, sportswear, activist organisations, anything that benefits from seeming certain. Also good for a technical product that wants to read as blunt rather than corporate.

**The risk.** The most datable of the ten — neo-brutalism has a visible timestamp on it, and 2021–2024 is stamped fairly deep. Overlap plus condensed caps can slide from confident to shouty with one bad copy edit. And the zero-duration transitions read as broken to people who expect easing.

---

## 05 — Vitrine
**File:** `designs/05-vitrine.html`

**Thesis.** Depth is information. If the reader can see which layer a thing belongs to, they do not have to be told.

**Reference points.** Braun and Dieter Rams' display cases; Apple's visionOS material language; the good version of glassmorphism where the blur is doing real compositing work; laboratory instruments under vitrines.

**Axis positions.**
- *Layout* — modular bento on a six-column grid, with tiles at 2, 3, 4 and 6 columns
- *Type* — flat-ish scale, geometric sans, light weights (300 for display), wide `0.16em` tracking on labels
- *Colour* — dark-first and cool: near-black with a jade accent and a brass second, both mixed through `oklab` via `color-mix`. Deliberately *not* the banned purple-blue mesh
- *Density* — spacious; the tiles have room and the page breathes between sections
- *Texture* — glass: `backdrop-filter: blur(20px) saturate(150%)`, an inset top highlight, an inset bottom shadow, and a specular sweep across each pane
- *Motion* — continuous ambient — a canvas lattice turning slowly behind everything — plus pointer-driven tilt
- *Navigation* — floating glass **dock**, pinned bottom-centre, marking the section you are actually looking at

**Technique.** Three combined. A hand-rolled **perspective projection on canvas** — a 3×3×3 lattice with 54 edges, precessing on two axes, depth-shaded per segment, capped at 2× DPR, stopped on hidden tab and reduced motion. Real **`perspective: 1400px`** with `transform-style: preserve-3d` and `translateZ` layering on the hero pane, driven by pointer position, gated to fine-pointer devices. And **container queries** on each tile, so a wide tile lays its mark beside the text while a narrow one stacks — the same component, reflowed by its own width rather than the viewport's.

**Best suited for.** Hardware, instruments, audio, finance dashboards, AI infrastructure, anything premium and technical. The bento grid is also unusually good at accommodating content of wildly different lengths.

**The risk.** `backdrop-filter` is expensive; ten panes on a weak laptop will show. Glass has a hard dependency on there being something interesting behind it — swap the canvas for a flat colour and the whole material stops meaning anything. And it is the single most 2023-coded language here.

---

## 06 — Horizon Rail
**File:** `designs/06-horizon-rail.html`

**Thesis.** A site is a walk past a wall. You should always know how far along it you are, and be able to stop in front of one thing.

**Reference points.** Museum hanging and the exhibition wall text; Fondazione Prada's caption typography; horizontal-scroll gallery sites of the 2010s, done with actual scroll-snap instead of hijacked wheel maths; a printed exhibition guide.

**Axis positions.**
- *Layout* — **horizontal scroll**: nine rooms and an end wall on one lateral scroller, each room sized to its content
- *Type* — high contrast: a Didone display against tiny monospace captions, with an old-style serif for reading
- *Colour* — paper-light: warm gallery grey, deep green as the second surface, no third
- *Density* — spacious; each room is mostly wall
- *Texture* — flat, gallery-clean. Almost no ornament
- *Motion* — **scroll-driven**: nothing has its own clock
- *Navigation* — a fixed **progress rail** at the foot, combining a scroll-linked fill with room labels that mark themselves current

**Technique.** Genuine CSS scroll-driven animation. `scroll-timeline-name: --exhibit` on the wall, `timeline-scope: --exhibit` on `<body>` to hoist it out to the fixed progress bar, and `animation-timeline: view(inline)` on each room's contents for entrance. Where the browser lacks it, a `CSS.supports()` check enables a rAF-throttled JS fallback that writes `--p` — which the stylesheet already reads as the default. Below 900px the whole wall unrolls into an ordinary vertical page and the same timeline re-points at `scroll(root block)`.

**Best suited for.** Galleries and museums, architecture and interiors, photographers, product launches with a linear story, timelines and company histories.

**The risk.** Horizontal scroll fights every instinct people have; discoverability rests on the progress rail doing its job. Deep-linking and browser-back are subtler than in a normal page. The wheel-to-lateral translation is a hijack, however carefully fenced (it defers to a room's own vertical overflow, and only runs on fine pointers). And a room whose content grows will eventually need its own vertical scroll, which is the awkward moment in every design like this.

---

## 07 — Field Manual
**File:** `designs/07-field-manual.html`

**Thesis.** Trust is earned by showing the mechanism, numbering every part of it, and letting the reader cite you back.

**Reference points.** Military and aviation technical manuals; IKEA assembly line-art; blueprint and drafting stock; the Whole Earth Catalog's information density; Stripe's and Twilio's documentation IA.

**Axis positions.**
- *Layout* — **sidebar-anchored**: a persistent numbered table of contents on the left, a third margin-notes column on the right above 1360px
- *Type* — condensed grotesque headings against monospace labels and figures; small sizes, numbered sections (§1.1, Fig. 2.1, Table 4.1, Note 3.2, Caution 3.3)
- *Colour* — drafting white with graph-paper rules, one cyan line colour, one caution amber
- *Density* — dense and diagrammatic: a twelve-row spec table, an eight-row parts list, a block schematic, a sparkline, four field reports
- *Texture* — drawn and engraved: squared-paper background built from four layered `repeating-linear-gradient`s, hairline borders, no shadows
- *Motion* — one event, once: the schematic inks itself in when you reach it
- *Navigation* — persistent sidebar TOC with a scroll spy, collapsing to a disclosure below 980px

**Technique.** **SVG path-drawing animation** where the lengths are honest — `getTotalLength()` is measured at runtime for every stroked element, written into a `--len` custom property, and released through `stroke-dashoffset` with a staggered delay, so the schematic assembles centre-outwards in the order a person would actually draw it. There is a `getBBox()` fallback for engines that will not measure a `<rect>`, and an `is-static` class for reduced motion. Alongside it, **text on a path** (`<textPath>`) sets the certification stamp around a circle.

**Best suited for.** Developer documentation, industrial and scientific products, standards bodies, insurance, compliance, medical devices — anything where the buyer's real question is "will this survive an audit".

**The risk.** Density is a commitment; thin content looks starved in this frame. Three columns need a wide screen to justify themselves. And the drafting-blueprint look has an engineering-nostalgia flavour that can read as costume rather than clarity if the underlying content is not actually technical.

---

## 08 — Riso Bloom
**File:** `designs/08-riso-bloom.html`

**Thesis.** Imprecision is warmth. A page that admits it was printed — badly, by a machine with a mind of its own — feels like it was made by a person.

**Reference points.** Risograph duplication and its fluorescent inks; two-colour zine printing; mid-century Polish and Czech poster art; Grafik/It's Nice That's playful end; the specific pleasure of a page where the drums did not line up.

**Axis positions.**
- *Layout* — full-bleed poster panels stacked vertically, each panel a different stock
- *Type* — extreme contrast between a chunky grotesque display and an American Typewriter body; mixed case, playful
- *Colour* — **high-chroma duotone**: fluorescent pink and teal on newsprint, with a fifth colour that exists only where the two overprint
- *Density* — medium; poster rhythm, not editorial
- *Texture* — riso ink: `feTurbulence` newsprint grain in `multiply`, CSS dot-screen halftones at three densities, misregistration
- *Motion* — a continuous ticker, plus the drums slipping further out of register on hover
- *Navigation* — **sticky marquee ticker** that is also the nav, pausing on `:hover` and `:focus-within`, going static under reduced motion

**Technique.** **Two-drum misregistration in `mix-blend-mode: multiply`.** Each headline carries two absolutely-positioned ghost layers, one per ink, offset in opposite directions by a single `--slip` token; the real text sits on top in ink so it stays crisp and accessible while the colour fringes do the printing. The blocks are deliberately *not* isolated, so the drums multiply against the panel stock and against each other. Halftones are CSS `radial-gradient` dot screens, which stay crisp at any zoom, and `@supports not (mix-blend-mode)` drops the drums entirely rather than leaving flat colour slabs over the type.

**Best suited for.** Cultural institutions, festivals, independent publishers, coffee and food brands, education, charities, anything that wants to feel handmade rather than manufactured.

**The risk.** The most polarising language here. Fluorescent pink is a commitment your legal department will have opinions about. The ticker-as-navigation is a genuine usability bet — it is mitigated (pause on hover and focus, static under reduced motion, every destination also reachable from the footer) but it is still a bet. And "riso" has been the default indie-tasteful move for long enough to be a look rather than a decision.

---

## 09 — Cabinet
**File:** `designs/09-cabinet.html`

**Thesis.** Things should occupy a place you can return to, not a feed that forgets them. Position is a form of memory.

**Reference points.** The *Wunderkammer* and the specimen drawer; Sir John Soane's Museum; a curator's baize-lined case with brass fittings; infinite-canvas tools — Figma, Miro, tldraw — borrowed for reading rather than making.

**Axis positions.**
- *Layout* — **canvas / spatial**: a 4180 × 2320 plane holding ten cases, panned and zoomed rather than scrolled
- *Type* — small monospace specimen labels against serif plates; moderate scale contrast
- *Colour* — the only mid-tone of the ten: aged limestone room, baize-green case interiors, brass fittings. Neither paper-light nor dark-first
- *Density* — spacious and spatial; emptiness between cases is load-bearing
- *Texture* — vitrine: chamfered `clip-path` corners, inset brass frames, felt panels, a faint ruled floor
- *Motion* — pointer-driven travel; the plane eases between cases, nothing animates on its own
- *Navigation* — **minimap plus a case list**, with keyboard panning and zoom

**Technique.** The entire spatial system is **one CSS transform driven by three custom properties** (`--tx`, `--ty`, `--s`) written from JavaScript — no per-element positioning maths at runtime, so the browser composites a single layer. Around it: a live SVG minimap whose viewport rectangle tracks the transform and whose case rectangles are click targets; chamfered `clip-path` vitrine masks with an inset brass frame inheriting the same path; and pointer-capture dragging with wheel-pan, modifier-zoom, and arrow-key travel.

The accessibility answer is the important part. All ten cases are in ordinary DOM order, so a screen reader gets a linear page. `focusin` on the plane flies the focused case into view, so tabbing works spatially without the reader having to steer. Below 980px, and behind a **List view** toggle at any width, the same DOM lays out as a normal vertical page with the transform removed entirely.

**Best suited for.** Museums and collections, archives, portfolios where the work is objects, product families you want seen as a set rather than a list, anything with a spatial or geographic logic already in it.

**The risk.** The highest-risk design in the set. Spatial navigation asks the reader to learn something before they can read anything, and some will simply leave. Deep-linking, browser-back and print all need deliberate handling. The list-view escape hatch is not decoration — it is the thing that keeps this shippable — and any team adopting this language has to commit to maintaining *two* layouts forever.

---

## 10 — Loudhailer
**File:** `designs/10-loudhailer.html`

**Thesis.** Say one thing at a time, enormously — and then let the reader choose the volume you say it at.

**Reference points.** Manifesto and protest typography; Jan Tschichold's *New Typography* before he recanted; the Pentagram poster wall; the single-column, no-images, type-only site; variable-font specimen pages.

**Axis positions.**
- *Layout* — single-column scroll, one idea per screen, no cards anywhere on the page
- *Type* — the whole design. Extreme scale (a `clamp()` topping out at 9rem), an animated weight axis, and case/tracking/line-height all under live control
- *Colour* — off-white with a single acid chartreuse, plus a darker acid for anything at text size so contrast holds
- *Density* — spacious; `--breath` runs to 220px between blocks
- *Texture* — flat. No grain, no shadow, no border radius
- *Motion* — scroll-driven type: the weight axis swells as each line enters
- *Navigation* — **progressive reveal**: the bar is absent until you scroll back up, and appears immediately when a keyboard user tabs into it

**Technique.** Three, all pointed at the same idea. **`@property`-registered `--wght` and `--wdth`** as `<number>` types, animated by `animation-timeline: view()` — a registered custom property is what makes the axis interpolate smoothly rather than jumping, and `font-variation-settings` and `font-weight` are both left in place so a static system font degrades in steps instead of not at all. A **register dial** (Shout / Speak / Murmur) that rewrites five display tokens on `<body>`; every rule downstream re-reads them, so the same page changes voice without a single rule being edited. And the switch runs inside **`document.startViewTransition()`**, so the whole page cross-fades between registers where the browser has it, and simply swaps where it does not.

**Best suited for.** Campaigns, manifestos, launch pages, agencies, conferences, opinionated products, personal sites with something to say. It needs copy that can carry a page alone.

**The risk.** Nowhere to hide. With no imagery and no cards, mediocre copy is fatally exposed. Variable-font behaviour depends on what the reader's OS actually ships — the design is at its best on a system with a genuine variable UI face and merely fine elsewhere. And giant type plus a lot of white space is the current agency default, which means it will look like 2025 for exactly as long as 2025 is recent.

---

## Collision check

No two designs share more than two axis positions.

| | Layout | Type | Colour | Density | Texture | Motion | Nav |
|---|---|---|---|---|---|---|---|
| 01 Swiss Ledger | symmetric grid | flat grotesque | near-mono | very dense | print | none | sticky bar |
| 02 Nocturne Terminal | list-dense | mono flat | dark-first | dense | terminal | hover + ambient | command palette |
| 03 Atelier Papier | editorial columns | extreme serif | paper-light | airy | letterpress | entrance | overlay |
| 04 Rebar | broken/overlap | extreme condensed caps | high-chroma | medium | engraved | instant | inline anchors |
| 05 Vitrine | modular bento | flat geometric | dark-first | spacious | glass | continuous | floating dock |
| 06 Horizon Rail | horizontal scroll | high-contrast didone | paper-light | spacious | flat gallery | scroll-driven | progress rail |
| 07 Field Manual | sidebar-anchored | condensed + mono | drafting | dense | drawn | draw-once | sidebar TOC |
| 08 Riso Bloom | full-bleed panels | chunky + typewriter | high-chroma | medium | riso print | ticker + slip | sticky marquee |
| 09 Cabinet | spatial canvas | mono + serif | mid-tone | spacious | vitrine | pointer travel | minimap |
| 10 Loudhailer | single column | variable axis, extreme | off-white + acid | spacious | flat | scroll-driven type | progressive reveal |

Requirements met: at least one near-monochrome (01), at least one high-chroma (04, 08), at least one dark-first (02, 05), at least one paper-light (03, 06); at least one genuinely dense (01, 02, 07) and at least one genuinely spacious (05, 06, 09, 10).

**Ten distinct non-trivial techniques** (the brief asked for eight): CSS-only grid overlay with sticky table choreography and counters · fuzzy-matching command palette over a blend-mode CRT composite · `feTurbulence` + `feDisplacementMap` deckle edges with real multi-column typesetting · `mix-blend-mode: difference` over grid overlap · canvas perspective projection with `backdrop-filter` glass, real 3D transforms and container queries · `scroll-timeline-name` / `timeline-scope` / `view()` scroll-driven animation · runtime-measured SVG path drawing plus `textPath` · two-drum `multiply` misregistration with CSS halftones · custom-property-driven spatial pan-zoom with `clip-path` masking and a live minimap · `@property` variable-font axis animation with a live token system and View Transitions.

Every one of them is wrapped in a support check, a `prefers-reduced-motion` branch, or a fallback path. Nothing on any of these ten pages breaks if the effect does not run.
