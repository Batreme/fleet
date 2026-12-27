---
title: "UI Prompt Blueprint: kissbranding-co-uk"
date: 2026-12-27
captured_at: 2026-12-27
target: "kissbranding-co-uk"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 5
subpages_crawled: 0
http_status: 200
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#e70000`)"
---

# UI Design System & Master Generation Blueprint: kissbranding-co-uk

> **Kiss · Brands that Kiss** (https://kissbranding.co.uk/) — Brand strategy and identity for founder-led and investor-backed businesses at the moments that matter. Transform Award-winning studio in...

![Desktop Journey Filmstrip (1280x4140)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Kiss · Brands that Kiss** (`https://kissbranding.co.uk/`). Brand strategy and identity for founder-led and investor-backed businesses at the moments that matter. Transform Award-winning studio in...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#e70000`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `html` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#e70000` accents.
  - **Grounded Typographic Hierarchy**: Pairs `TT Commons Pro` for display copy (`Kiss · Brands that Kiss`) with `PP Migra` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `1920px` container bounds (`gap: var(--spacing-grid)`, padding `var(--spacing-container)`) with `cubic-bezier(.23,1,.32,1)` easing and Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×4140px` (`assets/desktop-journey.webp`, `5` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1920px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `var(--spacing-container)` lateral canvas padding with `var(--spacing-grid)` grid gap.
- **Border Radius Scale**: `9999px`, `8px`, `5px`, `4px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1920px`, `gap: var(--spacing-grid)`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `var(--spacing-container)` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-width:375px)`, `@media (min-width:768px)`, `@media (min-width:1024px)`, `@media (min-width:1200px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `a` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#141414` | calibrated elevated surface step over live computed `html` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#e70000` | `var(--color-red)` in `:root` |
| **Secondary / Muted Copy** | `#757575` | contrast-calibrated muted step derived from live computed `button` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#383838` | calibrated hairline divider step between `#000000` and `#ffffff` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--size` | `375` | Layout / Spatial Grid Token |
| `--padding-container` | `2rem` | Layout / Spatial Grid Token |
| `--vw` | `100vw` | Layout / Spatial Grid Token |
| `--vh` | `calc(var(--vh-initial,1vh)*100)` | Layout / Spatial Grid Token |
| `--spacing-container` | `var(--padding-container)` | Layout / Spatial Grid Token |
| `--spacing-grid` | `1rem` | Layout / Spatial Grid Token |
| `--spacing-0` | `0` | Layout / Spatial Grid Token |
| `--spacing` | `.1rem` | Layout / Spatial Grid Token |
| `--font-body` | `"tt-commons-pro", "TT Commons Pro", sans-serif` | Typography / Scale Token |
| `--font-body-condensed` | `"tt-commons-pro-condensed", "TT Commons Pro Condensed", sans-serif` | Typography / Scale Token |
| `--font-heading` | `"PP Migra", serif` | Typography Ink Token |
| `--font-weight-normal` | `400` | Typography / Scale Token |
| `--font-weight-bold` | `700` | Typography / Scale Token |
| `--font-weight-extrabold` | `800` | Typography / Scale Token |
| `--text-10` | `1rem` | Typography Ink Token |
| `--text-12` | `1.2rem` | Typography Ink Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `TT Commons Pro`.
- **Primary Body Stack**: `PP Migra`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 72px`, `line-height: 1.08`, `font-weight: 600`).
- **Section Heading (`H2`)**: rule `h2` (`font-size: var(--text-24)`, `line-height: 120%`, `letter-spacing: 0`, `font-weight: var(--font-we...`).
- **Body Copy**: live computed `body` (`font-size: 10px`, `line-height: normal`, `font-weight: 400`); CSS variables `--font-body: "tt-commons-pro", "TT Commons Pro", sans-serif`, `--font-body-condensed: "tt-commons-pro-condensed", "TT Commons Pro Condensed", sans-serif`; rule `p` (`font-size: var(--text-14)`, `line-height: 140%`, `letter-spacing: 0`, `font-weight: var(--font-we...`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 72px`, `line-height: 72px`, `font-weight: 400`, `letter-spacing: -1px`); rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.23,1,.32,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `<header.pointer-events-none>`**: `transition: opacity 0.3s cubic-bezier(.23,1,.32,1), transform 0.3s cubic-bezier(.23,1,.32,1)` calibrated for `kissbranding-co-uk`.
- **Selector `<div.mobile-wrapper>`**: `transition: transform 0.55s cubic-bezier(.23,1,.32,1), opacity 0.55s cubic-bezier(.23,1,.32,1)` calibrated for `kissbranding-co-uk`.
- **Extracted Easing Curve (`cubic-bezier(.23,1,.32,1)`)**: Governs interactive state transitions across `<header.pointer-events-none>` and `<div.bg-white>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `5` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`, `WebGL/Canvas`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Kiss · Brands that Kiss                    │
│ ====================================================================== │
│ [ <header.pointer-events (1440x131px) | Overview · Index · Archive · ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <div.mobile-wrapper> (w=1440px)                        | │
│ | H1: Kiss · Brands that Kiss                                        | │
│ | Substrate: #000000 | Ink: #ffffff | Accent: #e70000                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<div.bg-white>) max-w: 1920px                       | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Featured Work & Interactive  |  | Technical Architecture & Nar | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<div.mobile-wrapper:nth(2)) — Global Directory & Co | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.no-scroll>  ) | https://kissbranding.co.uk/          │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: var(--sp)   │
│ ====================================================================== │
│ [ HEADER BAR (<header.pointer-events-n) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<div.mobile-wrapper>) — 390px Vertical Lead            | │
│ | H1: Kiss · Brands that Kiss                                        | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<div.bg-white>) — 1-Col Stack                      | │
│ | [ Item 1: Featured Work & Interactive Showcase                   ] | │
│ | [ Item 2: Technical Architecture & Narrative                     ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<div.mobile-wrapper:nth() — 1-Col (Global Directory &) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.no-scroll>  ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.pointer-events-none> — `kissbranding-co-uk`)**:
   - Landmark `<header class="pointer-events-none fixed">` (`1440x131px`) hosting `Kiss · Brands that Kiss` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-frames-count="22"`, `data-frames-directory-uri="https://kissbranding...."`, `data-clone="true"`, `data-clone="true"`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<div.mobile-wrapper> — `Kiss · Brands that Kiss`)**:
   - Landmark `<div class="mobile-wrapper bg-white">` presenting display lead `Kiss · Brands that Kiss` and copy excerpt *"Brand strategy and identity for founder-led and investor-backed b"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<div.bg-white> — `Featured Work & Interactive Showca`)**:
   - Landmark `<div class="mobile-wrapper bg-white">` rendering section `Featured Work & Interactive Showcase` with copy *"Kiss · Brands that Kiss"*, asset references (`embed`, `app-DyhkeKUw.css`, `new-horizontal-footer.mp4`, `new-vertical-footer.mp4`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<div.mobile-wrapper:nth(2)> — `Technical Architecture & Narrative`)**:
   - Landmark `<div class="mobile-wrapper bg-white">` framing `Technical Architecture & Narrative` and `Global Directory & Contact` (*"Featured Work & Interactive Showcase"*) with `#141414` surface cards, `#e70000` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
5. **Colophon & Global Directory Footer (<footer.no-scroll> — `https://kissbranding.co.uk/`)**:
   - Landmark `<footer class="no-scroll">` anchoring `Kiss · Brands that Kiss` footer links (`Overview · Index · Archive · About · Contact`), copy *"Technical Architecture & Narrative"*, and `#383838` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Hero` · sticky/fixed elements: `1`
- **Step 02** (`y=0px`, `8%`): Active landmark `Hero` · sticky/fixed elements: `1`
- **Step 03** (`y=0px`, `17%`): Active landmark `Hero` · sticky/fixed elements: `1`
- **Step 04** (`y=0px`, `25%`): Active landmark `Hero` · sticky/fixed elements: `2`
- **Step 05** (`y=0px`, `33%`): Active landmark `Hero` · sticky/fixed elements: `2`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: kissbranding-co-uk (Kiss · Brands that Kiss)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `kissbranding-co-uk` (**Kiss · Brands that Kiss** — `https://kissbranding.co.uk/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#e70000`).
- **Identity & Domain Context**: Brand strategy and identity for founder-led and investor-backed businesses at the moments that matter. Transform Award-winning studio in...
- **Primary Substrate**: `#000000` (live computed `html` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#e70000`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `html` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#e70000` accents.
  - **Grounded Typographic Hierarchy**: Pairs `TT Commons Pro` for display copy (`Kiss · Brands that Kiss`) with `PP Migra` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `1920px` container bounds (`gap: var(--spacing-grid)`, padding `var(--spacing-container)`) with `cubic-bezier(.23,1,.32,1)` easing and Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `kissbranding-co-uk` in your global stylesheet:

:root {
  /* Kiss · Brands that Kiss (kissbranding-co-uk) — Live-Grounded CSS Variables */
  --size: 375; /* Layout / Spatial Grid Token (kissbranding-co-uk) */
  --padding-container: 2rem; /* Layout / Spatial Grid Token (kissbranding-co-uk) */
  --vw: 100vw; /* Layout / Spatial Grid Token (kissbranding-co-uk) */
  --vh: calc(var(--vh-initial,1vh)*100); /* Layout / Spatial Grid Token (kissbranding-co-uk) */
  --spacing-container: var(--padding-container); /* Layout / Spatial Grid Token (kissbranding-co-uk) */
  --spacing-grid: 1rem; /* Layout / Spatial Grid Token (kissbranding-co-uk) */
  --spacing-0: 0; /* Layout / Spatial Grid Token (kissbranding-co-uk) */
  --spacing: .1rem; /* Layout / Spatial Grid Token (kissbranding-co-uk) */
  --font-body: "tt-commons-pro", "TT Commons Pro", sans-serif; /* Typography / Scale Token (kissbranding-co-uk) */
  --font-body-condensed: "tt-commons-pro-condensed", "TT Commons Pro Condensed", sans-serif; /* Typography / Scale Token (kissbranding-co-uk) */
  --font-heading: "PP Migra", serif; /* Typography Ink Token (kissbranding-co-uk) */
  --font-weight-normal: 400; /* Typography / Scale Token (kissbranding-co-uk) */
  --font-weight-bold: 700; /* Typography / Scale Token (kissbranding-co-uk) */
  --font-weight-extrabold: 800; /* Typography / Scale Token (kissbranding-co-uk) */
  --text-10: 1rem; /* Typography Ink Token (kissbranding-co-uk) */
  --text-12: 1.2rem; /* Typography Ink Token (kissbranding-co-uk) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#000000` — grounded in live computed `html` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `a` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#141414` — grounded in calibrated elevated surface step over live computed `html` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#e70000` — grounded in `var(--color-red)` in `:root`
- **Secondary / Muted Copy**: `#757575` — grounded in contrast-calibrated muted step derived from live computed `button` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#383838` — grounded in calibrated hairline divider step between `#000000` and `#ffffff`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×4140px` (multi-frame vertical journey filmstrip (4140px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1920px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `var(--spacing-container)` lateral canvas padding with `var(--spacing-grid)` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1920px`, `gap: var(--spacing-grid)`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `var(--spacing-container)` horizontal padding
- **Media Queries**: `@media (min-width:375px)`, `@media (min-width:768px)`, `@media (min-width:1024px)`, `@media (min-width:1200px)`
- **Corner Radii**: `9999px`, `8px`, `5px`, `4px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `TT Commons Pro`
- **Body Font Stack**: `PP Migra`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 72px`, `line-height: 1.08`, `font-weight: 600`)
- **H2 Section Rule**: rule `h2` (`font-size: var(--text-24)`, `line-height: 120%`, `letter-spacing: 0`, `font-weight: var(--font-we...`)
- **Body Copy Rule**: live computed `body` (`font-size: 10px`, `line-height: normal`, `font-weight: 400`); CSS variables `--font-body: "tt-commons-pro", "TT Commons Pro", sans-serif`, `--font-body-condensed: "tt-commons-pro-condensed", "TT Commons Pro Condensed", sans-serif`; rule `p` (`font-size: var(--text-14)`, `line-height: 140%`, `letter-spacing: 0`, `font-weight: var(--font-we...`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 72px`, `line-height: 72px`, `font-weight: 400`, `letter-spacing: -1px`); rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `kissbranding-co-uk` (`Kiss · Brands that Kiss`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.pointer-events-none> — `kissbranding-co-uk`)**:
   - DOM & Selectors: Landmark `<header class="pointer-events-none fixed">` (`1440x131px`) hosting `Kiss · Brands that Kiss` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-frames-count="22"`, `data-frames-directory-uri="https://kissbranding...."`, `data-clone="true"`, `data-clone="true"`), and stylesheet rule `small { font-size:80% }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.pointer-events-none> — kissbranding-co-uk)** (`kissbranding-co-uk`) adapts across `@media (min-width:375px)`, `@media (min-width:768px)`, `@media (min-width:1024px)`, `@media (min-width:1200px)` with `cubic-bezier(.23,1,.32,1)` transitions and links `Overview · Index · Archive · About · Contact`.
2. **Hero Stage & Focal Lead (<div.mobile-wrapper> — `Kiss · Brands that Kiss`)**:
   - DOM & Selectors: Landmark `<div class="mobile-wrapper bg-white">` presenting display lead `Kiss · Brands that Kiss` and copy excerpt *"Brand strategy and identity for founder-led and investor-backed b"* over `#000000` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×4140px` desktop / `390×872px` mobile) sets `#000000` background with `#ffffff` headline `Kiss · Brands that Kiss`.
3. **Primary Showcase & Content Grid (<div.bg-white> — `Featured Work & Interactive Showca`)**:
   - DOM & Selectors: Landmark `<div class="mobile-wrapper bg-white">` rendering section `Featured Work & Interactive Showcase` with copy *"Kiss · Brands that Kiss"*, asset references (`embed`, `app-DyhkeKUw.css`, `new-horizontal-footer.mp4`, `new-vertical-footer.mp4`), and grid rule `sub { bottom:-.25em }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<div.bg-white> — Featured Work & Interactive Showca)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1920px`, `gap: var(--spacing-grid)`) on desktop and Single-column vertical stack at `390px` viewport width with `var(--spacing-container)` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<div.mobile-wrapper:nth(2)> — `Technical Architecture & Narrative`)**:
   - DOM & Selectors: Landmark `<div class="mobile-wrapper bg-white">` framing `Technical Architecture & Narrative` and `Global Directory & Contact` (*"Featured Work & Interactive Showcase"*) with `#141414` surface cards, `#e70000` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<div.mobile-wrapper:nth(2)> — Technical Architecture & Narrative)** uses `9999px`, `8px`, `5px`, `4px` radii, `#e70000` highlights, and assets (embed, app-DyhkeKUw.css, new-horizontal-footer.mp4).
5. **Colophon & Global Directory Footer (<footer.no-scroll> — `https://kissbranding.co.uk/`)**:
   - DOM & Selectors: Landmark `<footer class="no-scroll">` anchoring `Kiss · Brands that Kiss` footer links (`Overview · Index · Archive · About · Contact`), copy *"Technical Architecture & Narrative"*, and `#383838` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.no-scroll> — https://kissbranding.co.uk/)** aligns to `1920px` (non-`@media` desktop container stylesheet rule) with `var(--spacing-container)` lateral canvas padding with `var(--spacing-grid)` grid gap and attributes (data-frames-count="22", data-frames-directory-uri="https://kissbranding....", data-clone="true").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Lead Copy: *"Brand strategy and identity for founder-led and investor-backed businesses at the moments that matter. Transform Award-winning studio in..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.23,1,.32,1)`
- **Extracted Stylesheet Rules (`kissbranding-co-uk`)**:
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `table { text-indent:0;border-color:inherit;border-collapse:collapse }`
- `progress { vertical-align:baseline }`
- `textarea { resize:vertical }`
- **Per-Selector Transition Rules**:
- **Selector `<header.pointer-events-none>`**: `transition: opacity 0.3s cubic-bezier(.23,1,.32,1), transform 0.3s cubic-bezier(.23,1,.32,1)` calibrated for `kissbranding-co-uk`.
- **Selector `<div.mobile-wrapper>`**: `transition: transform 0.55s cubic-bezier(.23,1,.32,1), opacity 0.55s cubic-bezier(.23,1,.32,1)` calibrated for `kissbranding-co-uk`.
- **Extracted Easing Curve (`cubic-bezier(.23,1,.32,1)`)**: Governs interactive state transitions across `<header.pointer-events-none>` and `<div.bg-white>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`kissbranding-co-uk`)**: Orchestrate `<div.mobile-wrapper>` (`Kiss · Brands that Kiss`, `72.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.23,1,.32,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`kissbranding-co-uk`)**: Implement `wheel` progression up to `900px` across `5` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD + Lenis (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`kissbranding-co-uk`)**: Hero (0%) -> Hero (8%) -> Hero (17%) -> Hero (25%) -> Hero (33%).
- **Hover & State Micro-Physics (`kissbranding-co-uk`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<div.mobile-wrapper>` and `<div.bg-white>` with `cubic-bezier(.23,1,.32,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `kissbranding-co-uk`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Hero | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `0px` | `8%` | Hero | `1` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `0px` | `17%` | Hero | `1` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `0px` | `25%` | Hero | `2` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `0px` | `33%` | Hero | `2` | [desktop-step-05.webp](assets/desktop-step-05.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Hero | [mobile-step-01.webp](assets/mobile-step-01.webp) |

