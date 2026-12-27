---
title: "UI Prompt Blueprint: therechabite-com-au"
date: 2026-12-27
captured_at: 2026-12-27
target: "therechabite-com-au"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 2
subpages_crawled: 3
http_status: 200
archetype: "High-Contrast Obsidian / Atmospheric Design System (`#0f0f0f` canvas, `#ffffff` ink, `#808080` accent)"
---

# UI Design System & Master Generation Blueprint: therechabite-com-au

> **The Rechabite • Multi-level Palace of Surprise and Delight** (https://therechabite.com.au/) — M e e t M e A t T h e R e c h a b i t e

![Desktop Journey Filmstrip (1280x1656)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **The Rechabite • Multi-level Palace of Surprise and Delight** (`https://therechabite.com.au/`). M e e t M e A t T h e R e c h a b i t e
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **High-Contrast Obsidian / Atmospheric Design System (`#0f0f0f` canvas, `#ffffff` ink, `#808080` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#0f0f0f` (live computed `section` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#808080` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Founders Grotesk Condensed` for display copy (`MEET ME AT THE RECH A BITE`) with `Founders Grotesk` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `105.625rem` container bounds (`gap: var(--spacing)`, padding `var(--spacing)`) with `cubic-bezier(0,0,.2,1)` easing and Lenis Smooth Scroll (`data-lenis`).

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×1656px` (`assets/desktop-journey.webp`, `2` keyframes up to `y=850px` / doc `16727px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `105.625rem` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `var(--spacing)` lateral canvas padding with `var(--spacing)` grid gap.
- **Border Radius Scale**: `0.312rem`, `0.375rem`, `0.25rem`, `1rem`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 105.625rem`, `gap: var(--spacing)`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `var(--spacing)` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-width:40rem)`, `@media (min-width:48rem)`, `@media (min-width:64rem)`, `@media (min-width:80rem)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#0f0f0f` | live computed `section` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#000000` | `.bg-black { background-color: black }` (`#000000`) |
| **Interactive Accent / Highlight** | `#808080` | `textarea::placeholder { color: gray }` (`#808080`) |
| **Secondary / Muted Copy** | `#ff5598` | `var(--color-hot-pink)` in `:root` |
| **Structural Hairline Border** | `#008000` | `.has-vivid-green-cyan-border-color { border-color: #008000 }` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |
| **Variable Token (`--wp-editor-canvas-background`)** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--color-gray-200` | `oklch(92.8% .006 264.531)` | Brand / Palette Token |
| `--color-gray-400` | `oklch(70.7% .022 261.325)` | Brand / Palette Token |
| `--color-black` | `#000` | Canvas / Surface Token |
| `--color-white` | `#fff` | Canvas / Surface Token |
| `--spacing` | `.25em` | Layout / Spatial Grid Token |
| `--text-base` | `1rem` | Typography Ink Token |
| `--text-base--line-height` | `calc(1.5 / 1)` | Typography Ink Token |
| `--font-weight-normal` | `400` | Typography / Scale Token |
| `--font-weight-bold` | `700` | Typography / Scale Token |
| `--tracking-tighter` | `-.05em` | Typography / Scale Token |
| `--tracking-normal` | `0em` | Typography / Scale Token |
| `--leading-snug` | `1.375` | Typography / Scale Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Founders Grotesk Condensed`.
- **Primary Body Stack**: `Founders Grotesk`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 201.6px`, `line-height: 141.12px`, `font-weight: 400`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 40px`, `line-height: 30px`, `font-weight: 400`, `letter-spacing: 0.72px`); rule `h2` (`font-size: max(18px,1.1vw)`, `line-height: 1`, `font-weight: var(--font-we...`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 20.8px`, `font-weight: 400`, `letter-spacing: -0.8px`); CSS variables `--text-base: 1rem`, `--text-base--line-height: calc(1.5 / 1)`, `--font-body: "Founders Grotesk", sans-serif`.
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 20.8px`, `font-weight: 400`, `letter-spacing: -0.8px`); CSS variables `--default-mono-font-family: var(--font-mono)`; rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.87,0,.13,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.accordion-content`**: `transition: max-height .4s var(--ease-fancy)` extracted from `therechabite-com-au` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0,0,.2,1)`)**: Governs interactive state transitions across `<header.pointer-events-none>` and `<section.bg-light-black>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`) with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `16727px`, deepest scrollY reached `850px` across `2` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`.
- **Hover Physics (`primary_cta` · `WHAT’S ON WHAT’S ON`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Interactive Control Probe (`tab` · `ALWAYS ON`)**: Triggered visual diff `29.358` (attr `false -> true`, captured in `assets/state-interactive.webp`).
- **Route Transition Architecture**: First internal navigation (`/about/your-visit/`) measured as `direct` in `1127ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — The Rechabite • Multi-level Palace of Surp │
│ ====================================================================== │
│ [ <header.pointer-events (1430x119px) | What’s On What’s On · Rechab ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.min-h-lvh> (w=1430px)                         | │
│ | H1: MEET ME AT THE RECH A BITE                                     | │
│ | Substrate: #0f0f0f | Ink: #ffffff | Accent: #808080                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.bg-light-black>) max-w: 105.625rem         | │
│ | +------------------------------+  +------------------------------+ | │
│ | | M e e t M e A t T h e R e c  |  | Buckshot with Sidney Phillip | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.overflow-hidden>) — Barefaced Stories · N  | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.bg-light-bla) | https://therechabite.com.au/         │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: var(--sp)   │
│ ====================================================================== │
│ [ HEADER BAR (<header.pointer-events-n) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.min-h-lvh>) — 390px Vertical Lead             | │
│ | H1: MEET ME AT THE RECH A BITE                                     | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.bg-light-blac) — 1-Col Stack              | │
│ | [ Item 1: M e e t M e A t T h e R e c h a b i t e                ] | │
│ | [ Item 2: Buckshot with Sidney Phillips, Oscar18                 ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.overflow-hidden) — 1-Col (Barefaced Stories ) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.bg-light-bla) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.pointer-events-none> — `therechabite-com-au`)**:
   - Landmark `<header class="pointer-events-none top-0">` (`1430x119px`) hosting `The Rechabite • Multi-level Palace o` navigation (`What’s On What’s On · Rechabite Hall · Hello Rooftop · Double Rainbow · Goodwill Club`), DOM attributes (`data-template="base.twig"`, `data-navigation`, `data-toggle-menu`, `data-menu-bar`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<section.min-h-lvh> — `MEET ME AT THE RECH A BITE`)**:
   - Landmark `<section class="min-h-lvh bg-light-black">` presenting display lead `MEET ME AT THE RECH A BITE` and copy excerpt *"From scorching cabaret and red-hot comedy to live music that’ll m"* over `#0f0f0f` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.bg-light-black> — `M e e t M e A t T h e R e c h a b `)**:
   - Landmark `<section class="bg-light-black relative">` rendering section `M e e t M e A t T h e R e c h a b i t e` with copy *"What's on What's on"*, asset references (`humans.txt`, `embed`, `8e6ca139d2f46ab40fdbeebd912024fe.css`, `rechabite-website.mp4`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<section.overflow-hidden> — `Buckshot with Sidney Phillips, Osc`)**:
   - Landmark `<section class="overflow-hidden text-white">` framing `Buckshot with Sidney Phillips, Oscar18` and `Barefaced Stories · Nov 26 · Alive, Somehow` (*"All Events All Events"*) with `#000000` surface cards, `#808080` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
5. **Colophon & Global Directory Footer (<footer.bg-light-black> — `https://therechabite.com.au/`)**:
   - Landmark `<footer class="bg-light-black text-white">` anchoring `The Rechabite • Multi-level Pala` footer links (`What’s On What’s On · Rechabite Hall · Hello Rooftop · Double Rainbow · Goodwill Club`), copy *"Tickets Here Tickets Here"*, and `#008000` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `MEET ME AT THE RECH A BITE` · sticky/fixed elements: `1`
- **Step 02** (`y=850px`, `5%`): Active landmark `Section @ 5%` · sticky/fixed elements: `1`

### Multi-Page Internal Route Map
- **About Route (`/about/your-visit/`)**: `https://therechabite.com.au/about/your-visit/` — H1: `YOUR VISIT`, scrollHeight `4355px`, transition `direct` (`1127ms`)
- **About Route (`/about/who-we-are/`)**: `https://therechabite.com.au/about/who-we-are/` — H1: `WHO WE ARE`, scrollHeight `5824px`, transition `direct` (`1211ms`)
- **About Route (`/contact/`)**: `https://therechabite.com.au/contact/` — H1: `CONTACT`, scrollHeight `5220px`, transition `direct` (`1874ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: therechabite-com-au (The Rechabite • Multi-level Palace of Surprise and Delight)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `therechabite-com-au` (**The Rechabite • Multi-level Palace of Surprise and Delight** — `https://therechabite.com.au/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#0f0f0f` canvas, `#ffffff` ink, `#808080` accent).
- **Identity & Domain Context**: M e e t M e A t T h e R e c h a b i t e
- **Primary Substrate**: `#0f0f0f` (live computed `section` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#808080`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#0f0f0f` (live computed `section` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#808080` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Founders Grotesk Condensed` for display copy (`MEET ME AT THE RECH A BITE`) with `Founders Grotesk` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `105.625rem` container bounds (`gap: var(--spacing)`, padding `var(--spacing)`) with `cubic-bezier(0,0,.2,1)` easing and Lenis Smooth Scroll (`data-lenis`).

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `therechabite-com-au` in your global stylesheet:

:root {
  /* The Rechabite • Multi-level Palace of Surprise and Delight (therechabite-com-au) — Live-Grounded CSS Variables */
  --wp-block-synced-color: #7a00df; /* Brand / Palette Token (therechabite-com-au) */
  --wp-block-synced-color--rgb: 122,0,223; /* Brand / Palette Token (therechabite-com-au) */
  --wp-bound-block-color: var(--wp-block-synced-color); /* Brand / Palette Token (therechabite-com-au) */
  --wp-editor-canvas-background: #ddd; /* Canvas / Surface Token (therechabite-com-au) */
  --color-gray-200: oklch(92.8% .006 264.531); /* Brand / Palette Token (therechabite-com-au) */
  --color-gray-400: oklch(70.7% .022 261.325); /* Brand / Palette Token (therechabite-com-au) */
  --color-black: #000; /* Canvas / Surface Token (therechabite-com-au) */
  --color-white: #fff; /* Canvas / Surface Token (therechabite-com-au) */
  --spacing: .25em; /* Layout / Spatial Grid Token (therechabite-com-au) */
  --text-base: 1rem; /* Typography Ink Token (therechabite-com-au) */
  --text-base--line-height: calc(1.5 / 1); /* Typography Ink Token (therechabite-com-au) */
  --font-weight-normal: 400; /* Typography / Scale Token (therechabite-com-au) */
  --font-weight-bold: 700; /* Typography / Scale Token (therechabite-com-au) */
  --tracking-tighter: -.05em; /* Typography / Scale Token (therechabite-com-au) */
  --tracking-normal: 0em; /* Typography / Scale Token (therechabite-com-au) */
  --leading-snug: 1.375; /* Typography / Scale Token (therechabite-com-au) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#0f0f0f` — grounded in live computed `section` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#000000` — grounded in `.bg-black { background-color: black }` (`#000000`)
- **Interactive Accent / Highlight**: `#808080` — grounded in `textarea::placeholder { color: gray }` (`#808080`)
- **Secondary / Muted Copy**: `#ff5598` — grounded in `var(--color-hot-pink)` in `:root`
- **Structural Hairline Border**: `#008000` — grounded in `.has-vivid-green-cyan-border-color { border-color: #008000 }`
- **Variable Token (`--wp-block-synced-color`)**: `#7a00df` — grounded in `var(--wp-block-synced-color)` in `:root`
- **Variable Token (`--wp-editor-canvas-background`)**: `#dddddd` — grounded in `var(--wp-editor-canvas-background)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×1656px` (full-page live capture (1656px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `105.625rem` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `var(--spacing)` lateral canvas padding with `var(--spacing)` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 105.625rem`, `gap: var(--spacing)`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `var(--spacing)` horizontal padding
- **Media Queries**: `@media (min-width:40rem)`, `@media (min-width:48rem)`, `@media (min-width:64rem)`, `@media (min-width:80rem)`
- **Corner Radii**: `0.312rem`, `0.375rem`, `0.25rem`, `1rem`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Founders Grotesk Condensed`
- **Body Font Stack**: `Founders Grotesk`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1` (`font-size: 201.6px`, `line-height: 141.12px`, `font-weight: 400`)
- **H2 Section Rule**: live computed `h2` (`font-size: 40px`, `line-height: 30px`, `font-weight: 400`, `letter-spacing: 0.72px`); rule `h2` (`font-size: max(18px,1.1vw)`, `line-height: 1`, `font-weight: var(--font-we...`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 20.8px`, `font-weight: 400`, `letter-spacing: -0.8px`); CSS variables `--text-base: 1rem`, `--text-base--line-height: calc(1.5 / 1)`, `--font-body: "Founders Grotesk", sans-serif`
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 20.8px`, `font-weight: 400`, `letter-spacing: -0.8px`); CSS variables `--default-mono-font-family: var(--font-mono)`; rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `therechabite-com-au` (`The Rechabite • Multi-level Palace of Surprise and Delight`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.pointer-events-none> — `therechabite-com-au`)**:
   - DOM & Selectors: Landmark `<header class="pointer-events-none top-0">` (`1430x119px`) hosting `The Rechabite • Multi-level Palace o` navigation (`What’s On What’s On · Rechabite Hall · Hello Rooftop · Double Rainbow · Goodwill Club`), DOM attributes (`data-template="base.twig"`, `data-navigation`, `data-toggle-menu`, `data-menu-bar`), and stylesheet rule `small { font-size:80% }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.pointer-events-none> — therechabite-com-au)** (`therechabite-com-au`) adapts across `@media (min-width:40rem)`, `@media (min-width:48rem)`, `@media (min-width:64rem)`, `@media (min-width:80rem)` with `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.87,0,.13,1)` transitions and links `What’s On What’s On · Rechabite Hall · Hello Rooftop · Double Rainbow · Goodwill Club`.
2. **Hero Stage & Focal Lead (<section.min-h-lvh> — `MEET ME AT THE RECH A BITE`)**:
   - DOM & Selectors: Landmark `<section class="min-h-lvh bg-light-black">` presenting display lead `MEET ME AT THE RECH A BITE` and copy excerpt *"From scorching cabaret and red-hot comedy to live music that’ll m"* over `#0f0f0f` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×1656px` desktop / `390×2616px` mobile) sets `#0f0f0f` background with `#ffffff` headline `MEET ME AT THE RECH A BITE`.
3. **Primary Showcase & Content Grid (<section.bg-light-black> — `M e e t M e A t T h e R e c h a b `)**:
   - DOM & Selectors: Landmark `<section class="bg-light-black relative">` rendering section `M e e t M e A t T h e R e c h a b i t e` with copy *"What's on What's on"*, asset references (`humans.txt`, `embed`, `8e6ca139d2f46ab40fdbeebd912024fe.css`, `rechabite-website.mp4`), and grid rule `sub { bottom:-.25em }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.bg-light-black> — M e e t M e A t T h e R e c h a b )** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 105.625rem`, `gap: var(--spacing)`) on desktop and Single-column vertical stack at `390px` viewport width with `var(--spacing)` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.overflow-hidden> — `Buckshot with Sidney Phillips, Osc`)**:
   - DOM & Selectors: Landmark `<section class="overflow-hidden text-white">` framing `Buckshot with Sidney Phillips, Oscar18` and `Barefaced Stories · Nov 26 · Alive, Somehow` (*"All Events All Events"*) with `#000000` surface cards, `#808080` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.overflow-hidden> — Buckshot with Sidney Phillips, Osc)** uses `0.312rem`, `0.375rem`, `0.25rem`, `1rem` radii, `#808080` highlights, and assets (humans.txt, embed, 8e6ca139d2f46ab40fdbeebd912024fe.css).
5. **Colophon & Global Directory Footer (<footer.bg-light-black> — `https://therechabite.com.au/`)**:
   - DOM & Selectors: Landmark `<footer class="bg-light-black text-white">` anchoring `The Rechabite • Multi-level Pala` footer links (`What’s On What’s On · Rechabite Hall · Hello Rooftop · Double Rainbow · Goodwill Club`), copy *"Tickets Here Tickets Here"*, and `#008000` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.bg-light-black> — https://therechabite.com.au/)** aligns to `105.625rem` (non-`@media` desktop container stylesheet rule) with `var(--spacing)` lateral canvas padding with `var(--spacing)` grid gap and attributes (data-template="base.twig", data-navigation, data-toggle-menu).

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"From scorching cabaret and red-hot comedy to live music that’ll melt your thongs o..."*
- Copy Excerpt 2: *"What's on What's on"*
- Copy Excerpt 3: *"All Events All Events"*
- Copy Excerpt 4: *"Tickets Here Tickets Here"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.87,0,.13,1)`
- **Extracted Stylesheet Rules (`therechabite-com-au`)**:
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `table { text-indent:0;border-color:inherit;border-collapse:collapse }`
- `progress { vertical-align:baseline }`
- `textarea { resize:vertical }`
- **Per-Selector Transition Rules**:
- **Selector `.accordion-content`**: `transition: max-height .4s var(--ease-fancy)` extracted from `therechabite-com-au` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0,0,.2,1)`)**: Governs interactive state transitions across `<header.pointer-events-none>` and `<section.bg-light-black>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`) with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`therechabite-com-au`)**: Orchestrate `<section.min-h-lvh>` (`MEET ME AT THE RECH A BITE`, `201.6px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0,0,.2,1)` and spring `{ stiffness: 210, damping: 28, mass: 0.95 }`.
- **Scroll & Motion Runtime (`therechabite-com-au`)**: Implement `native` progression up to `16727px` across `2` chapters via Framer Motion (`motion/react`) + Lenis smooth inertia (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`therechabite-com-au`)**: MEET ME AT THE RECH A BITE (0%) -> Section @ 5% (5%).
- **Hover & State Micro-Physics (`therechabite-com-au`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.min-h-lvh>` and `<section.bg-light-black>` with `cubic-bezier(0,0,.2,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`therechabite-com-au`)**: Scaffold internal routes `/about/your-visit/` (about, direct), `/about/who-we-are/` (about, direct), `/contact/` (about, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `therechabite-com-au`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | MEET ME AT THE RECH A BITE | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `5%` | Section @ 5% | `1` | [desktop-step-02.webp](assets/desktop-step-02.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | MEET ME AT THE RECH A BITE | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `7200px` | `50%` | Section @ 49% | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `14400px` | `100%` | Footer | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Interactive UI State Captures (`1440×900` WebP)
| State Type | Trigger / Observation | Visual Asset |
| :--- | :--- | :--- |
| `interactive_control` | Control `tab` (`ALWAYS ON`, diff `29.358`) | [state-interactive.webp](assets/state-interactive.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `about` | `https://therechabite.com.au/about/your-visit/` | YOUR VISIT | `4355px` | `direct` (`1127ms`) | [subpage-01-about-your-visit.webp](assets/subpage-01-about-your-visit.webp) |
| `2` | `about` | `https://therechabite.com.au/about/who-we-are/` | WHO WE ARE | `5824px` | `direct` (`1211ms`) | [subpage-02-about-who-we-are.webp](assets/subpage-02-about-who-we-are.webp) |
| `3` | `about` | `https://therechabite.com.au/contact/` | CONTACT | `5220px` | `direct` (`1874ms`) | [subpage-03-contact.webp](assets/subpage-03-contact.webp) |

