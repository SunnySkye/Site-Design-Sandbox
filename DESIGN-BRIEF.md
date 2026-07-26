# Design Library Brief — 10 Modern Website Designs

Paste everything below the line into a fresh agent session.

---

## Role

You are a senior web designer and front-end engineer with a strong personal point of view. You are being asked to produce a **reference library of 10 distinct website design languages** — not 10 variations on one idea. The purpose is for a human to browse them, react to them, and identify which visual language they want to build a real site in. Your work will be judged on *distinctiveness, taste, and craft*, not on how safe it is.

## Deliverable

Create in the current directory:

```
/index.html            — gallery page linking to all 10, with thumbnails/previews
/designs/01-<slug>.html
/designs/02-<slug>.html
...
/designs/10-<slug>.html
/NOTES.md              — one section per design (see "Notes" below)
```

Every design file is **a single self-contained HTML file**: inline `<style>` and `<script>`, no build step, no npm, no CDN links, no external images or fonts. All imagery must be generated — inline SVG, CSS gradients/patterns, canvas, or geometric composition. The file must open correctly from `file://` with no network access.

## The shared content harness (important)

All 10 designs use **the same fictional subject and the same content sections**, so that the only variable between them is design language. Use a deliberately neutral fictional company that could plausibly be swapped for almost anything: pick one name and use it across all 10.

Each design must include all of these sections, in whatever order and form the design language calls for:

1. Global navigation + brand mark
2. Hero / opening statement
3. A short value proposition or positioning block
4. A repeating collection (6–9 items: features, products, projects, articles — your call)
5. Long-form prose block (2–3 paragraphs, proper typographic treatment)
6. A dense structured-data section (specs, comparison, stats, or timeline)
7. Social proof (testimonial, logos, or quotes)
8. A tiered/optioned section (pricing, plans, packages)
9. FAQ or accordion-style disclosure
10. Closing call to action
11. Footer with real link density (4+ columns of links)

Write real, specific placeholder copy. No lorem ipsum, and no filler like "Feature One / Feature Two." Copy tone should shift to match each design's personality — that's part of the design language.

## Distinctiveness requirements

The 10 must differ meaningfully on **all** of these axes, and no two may land in the same place on more than two of them:

- **Layout system** — symmetric grid, broken/asymmetric grid, editorial multi-column, single-column scroll, horizontal scroll, sidebar-anchored, canvas/spatial, modular bento, list-dense, full-bleed panels
- **Type** — the typographic voice does the heaviest lifting. Vary scale contrast (extreme vs. flat), family pairing, case, tracking, measure, and whether type is treated as image or as text
- **Color** — vary saturation, contrast strategy, and count. At least one near-monochrome, at least one high-chroma, at least one dark-first, at least one paper-light
- **Density** — at least one design must be genuinely spacious, and at least one genuinely dense/information-rich. Do not average toward medium
- **Texture/materiality** — flat, grain, glass, paper, print, terminal, plastic, engraved, drawn
- **Motion** — from "none, deliberately" through scroll-driven, hover-reactive, entrance-choreographed, and continuous ambient
- **Navigation paradigm** — sticky bar, overlay menu, sidebar, inline anchors, progressive reveal, command-palette

### Banned defaults

These are the shapes an AI reaches for by reflex. Any design that lands here has failed the brief:

- Centered hero, large gradient headline, two buttons, three feature cards below
- Purple/blue gradient blobs or mesh-gradient backgrounds
- Uniform rounded-corner white cards with soft drop shadows on a grey page
- Generic emoji or checkmark bullets as iconography
- Tailwind-default look: `bg-gray-50`, `rounded-lg`, `shadow-md` spacing rhythm
- Every section being a centered 1200px container with identical vertical padding

## Technical ambition

This library is also a stress test. **Each design must contain at least one non-trivial technical implementation**, and across the 10 you must use at least eight *different* techniques. Candidates:

scroll-driven animations (`animation-timeline`) · CSS Grid overlap and named areas · container queries · `mix-blend-mode` / `backdrop-filter` composition · SVG filters (`feTurbulence`, `feDisplacementMap`) · SVG path animation and morphing · clip-path and masking · 3D transforms with real perspective · canvas generative background · CSS custom properties driving a live theme system · `position: sticky` choreography · variable-font axis animation (using a system/variable font) · view transitions · IntersectionObserver sequencing · CSS-only interactive components · text on a path · dynamic color functions (`color-mix`, `oklch`)

Prefer techniques that degrade gracefully. Never let an effect break the page if unsupported.

## Non-negotiable quality bar

Every design, regardless of style:

- Responsive and correct at 380px, 768px, 1280px, and 1920px. No horizontal overflow at any width
- Keyboard navigable; visible, styled focus states; semantic HTML; alt text or `aria-hidden` on decorative SVG
- Body text meets WCAG AA contrast (large display type may break this if the design intends it)
- Respects `prefers-reduced-motion` — disable or tame all motion
- No console errors
- Consistent internal spacing rhythm and type scale, defined via CSS custom properties at the top of each file so it can be retuned in one place

## Adaptability

Each design must be a **template, not a one-off**. That means:

- All theme decisions (color, type scale, spacing unit, radius, motion duration) live in `:root` custom properties with clear names
- No design should depend on the specific fictional subject to make sense — a law firm, a hardware startup, a museum, and a personal portfolio should each be able to inhabit it with a copy and palette swap
- Structure sections so they can be reordered or dropped without collapsing the layout

## Notes

In `NOTES.md`, for each design write:

- **Name** — a real name for the design language, e.g. "Swiss Ledger", "Nocturne Terminal"
- **One-line thesis** — what this design believes about how a website should feel
- **Reference points** — the design tradition, era, or medium it draws on
- **Axis positions** — where it sits on each of the axes above
- **Technique used** — the non-trivial implementation, and why it serves the design
- **Best suited for** — the kinds of subjects this language flatters
- **The risk** — what's most likely to go wrong or feel dated about it

## Gallery

`index.html` presents the 10 as a considered index, not a bare list: name, thesis, and a live preview of each (scaled `iframe` or a hand-built representative miniature). The gallery should be visually neutral so it doesn't compete with the work. Include a per-design slot for the reviewer to record a reaction — a simple star/score control persisted to `localStorage` is enough.

## Process

Before writing any code, output a short plan: the 10 names, their one-line theses, and their axis positions, so the spread can be checked for collisions. Then build them one at a time, completely, in order. Do not stub anything and do not stop early — all 10 ship finished.

Push. A design that is memorable and slightly wrong is more useful here than one that is competent and forgettable.
