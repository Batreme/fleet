---
title: "UI Prompt Blueprint: lofliballs-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "lofliballs-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 6
subpages_crawled: 3
http_status: 200
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#fafeff` / `#1990c6`)"
---

# UI Design System & Master Generation Blueprint: lofliballs-com

> **LoFli Balls—Innovative Training Tools for Youth Athletes – Lofli** (http://lofliballs.com) — LoFli Balls are weighted training tools with emulated stitching to mimic the feel of a real ball. Flying about half the distance of a sta...

![Desktop Journey Filmstrip (1280x4968)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **LoFli Balls—Innovative Training Tools for Youth Athletes – Lofli** (`http://lofliballs.com`). LoFli Balls are weighted training tools with emulated stitching to mimic the feel of a real ball. Flying about half the distance of a sta...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#fafeff` / `#1990c6`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#fafeff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#1990c6` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Alumni Sans` for display copy (`SWING HARD FLY LOW`) with `Assistant`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 64px`, padding `48px`) with `cubic-bezier(.34,1.56,.64,1)` easing and Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×4968px` (`assets/desktop-journey.webp`, `6` keyframes up to `y=4250px` / doc `7969px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `48px` lateral canvas padding with `64px` grid gap.
- **Border Radius Scale**: `4px`, `999px`, `2px`, `24px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 64px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `48px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (max-width:749px)`, `@media (max-width: 749px)`, `@media (min-width: 750px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#fafeff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffffff` | `var(--jdgm-snippet-card-color)` in `:root` |
| **Interactive Accent / Highlight** | `#1990c6` | `.shopify-payment-button__button... { background-color: #1990c6 }` |
| **Secondary / Muted Copy** | `#7b7b7b` | `var(--jdgm-snippet-lighter-text-color)` in `:root` |
| **Structural Hairline Border** | `#108474` | `.jdgm-btn--dark { border: #108474 }` |
| **Variable Token (`--color-yellow-5`)** | `#fdfbee` | `var(--color-yellow-5)` in `:root` |
| **Variable Token (`--color-yellow-50`)** | `#f8f4d9` | `var(--color-yellow-50)` in `:root` |
| **Variable Token (`--color-yellow-100`)** | `#f6eec2` | `var(--color-yellow-100)` in `:root` |
| **Variable Token (`--color-yellow-200`)** | `#f5e9a9` | `var(--color-yellow-200)` in `:root` |
| **Variable Token (`--color-yellow-300`)** | `#f4e48d` | `var(--color-yellow-300)` in `:root` |
| **Variable Token (`--color-yellow-400`)** | `#f4df6c` | `var(--color-yellow-400)` in `:root` |
| **Variable Token (`--color-yellow-500`)** | `#f4da40` | `var(--color-yellow-500)` in `:root` |
| **Variable Token (`--color-yellow-600`)** | `#c9940d` | `var(--color-yellow-600)` in `:root` |
| **Variable Token (`--color-yellow-700`)** | `#8e5a0b` | `var(--color-yellow-700)` in `:root` |
| **Variable Token (`--color-yellow-800`)** | `#5d3309` | `var(--color-yellow-800)` in `:root` |
| **Variable Token (`--color-yellow-900`)** | `#361c08` | `var(--color-yellow-900)` in `:root` |
| **Variable Token (`--color-cyan-5`)** | `#f1fdff` | `var(--color-cyan-5)` in `:root` |
| **Variable Token (`--color-cyan-50`)** | `#d4edf5` | `var(--color-cyan-50)` in `:root` |
| **Variable Token (`--color-cyan-100`)** | `#b8e2ef` | `var(--color-cyan-100)` in `:root` |
| **Variable Token (`--color-cyan-200`)** | `#9bd8ea` | `var(--color-cyan-200)` in `:root` |
| **Variable Token (`--color-cyan-300`)** | `#7bcee7` | `var(--color-cyan-300)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--color-yellow-5` | `#FDFBEE` | Brand / Palette Token |
| `--color-yellow-50` | `#F8F4D9` | Brand / Palette Token |
| `--color-yellow-100` | `#F6EEC2` | Brand / Palette Token |
| `--color-yellow-200` | `#F5E9A9` | Brand / Palette Token |
| `--color-yellow-300` | `#F4E48D` | Brand / Palette Token |
| `--color-yellow-400` | `#F4DF6C` | Brand / Palette Token |
| `--color-yellow-500` | `#F4DA40` | Brand / Palette Token |
| `--color-yellow-600` | `#C9940D` | Brand / Palette Token |
| `--color-yellow-700` | `#8E5A0B` | Brand / Palette Token |
| `--color-yellow-800` | `#5D3309` | Brand / Palette Token |
| `--color-yellow-900` | `#361C08` | Brand / Palette Token |
| `--color-cyan-5` | `#F1FDFF` | Brand / Palette Token |
| `--color-cyan-50` | `#D4EDF5` | Brand / Palette Token |
| `--color-cyan-100` | `#B8E2EF` | Brand / Palette Token |
| `--color-cyan-200` | `#9BD8EA` | Brand / Palette Token |
| `--color-cyan-300` | `#7BCEE7` | Brand / Palette Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Alumni Sans`.
- **Primary Body Stack**: `Assistant`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 259.2px`, `line-height: 168.48px`, `font-weight: 700`, `letter-spacing: -7.776px`); rule `)h1` (`font-size: calc(1rem * var(--type-scale)...`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 47.52px`, `line-height: 41.3424px`, `font-weight: 900`, `letter-spacing: -1.9008px`); rule `)h2` (`font-size: calc(1rem * var(--type-scale)...`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); CSS variables `--gw-ball-body: var(--bg-brand)`, `--font-body: Assistant, sans-serif`, `--jm-body-lg-size: var(--jm-font-size-450)`; rule `p` (`font-size: medium`, `line-height: normal`, `letter-spacing: normal`, `font-weight: normal`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `small` (`font-size: calc(var(--kl-reviews-reviews...`, `font-weight: var(--kl-revi...`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.34,1.56,.64,1)`, `cubic-bezier(.22,1,.36,1)`, `cubic-bezier(.55,0,.68,.3)`.

### Per-Element Transition & Choreography Rules
- **Selector `.gw-model__poster`**: `transition: opacity .3s` extracted from `lofliballs-com` stylesheet.
- **Selector `.gw-showcase-card__img`**: `transition: transform .4s ease` extracted from `lofliballs-com` stylesheet.
- **Selector `.gw-header__link:has(.gw-header__ball)`**: `transition: padding .22s cubic-bezier(.34,1.56,.64,1)` extracted from `lofliballs-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.34,1.56,.64,1)`)**: Governs interactive state transitions across `<header.gw-header>` and `<section.gw-hero>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger, Three.js / WebGL Canvas Pipeline, Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `7969px`, deepest scrollY reached `4250px` across `6` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`, `GSAP/ScrollTrigger`, `WebGL/Canvas`.
- **Hover Physics (`primary_cta` · `Play Ball`)**: Computed transition `0.18s, 0.18s, 0.18s` / `ease, ease, ease` (no static color/transform shift captured at rest).
- **Route Transition Architecture**: First internal navigation (`/collections/all`) measured as `direct` in `1013ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — LoFli Balls—Innovative Training Tools for  │
│ ====================================================================== │
│ [ <header.gw-header> (1440x65px)      | Shop · Shop All · LoFli Base ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.shopify-section> (w=1440px)                   | │
│ | H1: SWING HARD FLY LOW                                             | │
│ | Substrate: #fafeff | Ink: #000000 | Accent: #1990c6                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.gw-hero>) max-w: 1440px                    | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Swing hard Fly low           |  | Less Chasing. More Hitting.  | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.shopify-section:n) — Made For The Whole Ga | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.gw-footer>  ) | http://lofliballs.com                │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 64px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.gw-header>      ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.shopify-section) — 390px Vertical Lead        | │
│ | H1: SWING HARD FLY LOW                                             | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.gw-hero>) — 1-Col Stack                   | │
│ | [ Item 1: Swing hard Fly low                                     ] | │
│ | [ Item 2: Less Chasing. More Hitting.                            ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.shopify-section) — 1-Col (Made For The Whole) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.gw-footer>  ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.gw-header> — `lofliballs-com`)**:
   - Landmark `<header class="gw-header gw-header--dark">` (`1440x65px`) hosting `LoFli Balls—Innovative Training Tool` navigation (`Shop · Shop All · LoFli Baseball · LoFli Softball · About`), DOM attributes (`data-gw-smooth-scroll`, `data-gw-nav`, `data-gw-cart-section="sections--24228952539..."`, `data-gw-nav-hover`), and stylesheet rule `.gw-type-h1 { font-size:calc(1rem * var(--type-scale) * var(--type-scale) * var(--type... }`.
2. **Hero Stage & Focal Lead (<section.shopify-section> — `SWING HARD FLY LOW`)**:
   - Landmark `<section class="shopify-section">` presenting display lead `SWING HARD FLY LOW` and copy excerpt *"HITS LIKE A REAL BALL, BUT TRAVELS ABOUT HALF AS FAR."* over `#fafeff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.gw-hero> — `Swing hard Fly low`)**:
   - Landmark `<section class="gw-hero color-scheme-1">` rendering section `Swing hard Fly low` with copy *"Hits like a real ball, but travels about half as far."*, asset references (`shop.app`, `accelerated-checkout-backwards-co...`, `albert-sans-var.woff2`, `alumni-sans-var.woff2`), and grid rule `.gw-type-h3 { font-size:calc(1rem * var(--type-scale)) }`.
4. **Interactive Detail & Feature Matrix (<section.shopify-section:nth(2)> — `Less Chasing. More Hitting.`)**:
   - Landmark `<section class="shopify-section">` framing `Less Chasing. More Hitting.` and `Made For The Whole Game.` (*"We built the LoFli ball to fly like a real baseball when thrown a"*) with `#ffffff` surface cards, `#1990c6` accents, and `.gw-container { max-width:var(--page-width);margin-inline:auto;padding-inline:calc(var(-... }`.
5. **Colophon & Global Directory Footer (<footer.gw-footer> — `http://lofliballs.com`)**:
   - Landmark `<footer class="gw-footer gw-footer--black">` anchoring `LoFli Balls—Innovative Training ` footer links (`Shop · Shop All · LoFli Baseball · LoFli Softball · About`), copy *"Not just for hitting. LoFli has the weight of a real ball, w"*, and `#108474` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `SWING HARD FLY LOW` · sticky/fixed elements: `2`
- **Step 02** (`y=850px`, `12%`): Active landmark `Less Chasing. More Hitting.` · sticky/fixed elements: `3`
- **Step 03** (`y=1700px`, `24%`): Active landmark `#shopify-section-template--24228952932438__banner` · sticky/fixed elements: `3`
- **Step 04** (`y=2550px`, `36%`): Active landmark `LoFli Baseball` · sticky/fixed elements: `3`
- **Step 05** (`y=3400px`, `48%`): Active landmark `THE INSIDE STORY.` · sticky/fixed elements: `3`
- **Step 06** (`y=4250px`, `60%`): Active landmark `Play Anywhere` · sticky/fixed elements: `4`

### Multi-Page Internal Route Map
- **Detail Route (`/collections/all`)**: `https://lofliballs.com/collections/all` — H1: `Products`, scrollHeight `2071px`, transition `direct` (`1013ms`)
- **Detail Route (`/products/lofli-baseball`)**: `https://lofliballs.com/products/lofli-baseball` — H1: `LoFli Baseball`, scrollHeight `6606px`, transition `direct` (`1045ms`)
- **Detail Route (`/products/lofli-softball`)**: `https://lofliballs.com/products/lofli-softball` — H1: `LoFli Softball`, scrollHeight `5552px`, transition `direct` (`842ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: lofliballs-com (LoFli Balls—Innovative Training Tools for Youth Athletes – Lofli)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `lofliballs-com` (**LoFli Balls—Innovative Training Tools for Youth Athletes – Lofli** — `http://lofliballs.com`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#fafeff` / `#1990c6`).
- **Identity & Domain Context**: LoFli Balls are weighted training tools with emulated stitching to mimic the feel of a real ball. Flying about half the distance of a sta...
- **Primary Substrate**: `#fafeff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#1990c6`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#fafeff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#1990c6` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Alumni Sans` for display copy (`SWING HARD FLY LOW`) with `Assistant`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 64px`, padding `48px`) with `cubic-bezier(.34,1.56,.64,1)` easing and Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `lofliballs-com` in your global stylesheet:

:root {
  /* LoFli Balls—Innovative Training Tools for Youth Athletes – Lofli (lofliballs-com) — Live-Grounded CSS Variables */
  --color-yellow-5: #FDFBEE; /* Brand / Palette Token (lofliballs-com) */
  --color-yellow-50: #F8F4D9; /* Brand / Palette Token (lofliballs-com) */
  --color-yellow-100: #F6EEC2; /* Brand / Palette Token (lofliballs-com) */
  --color-yellow-200: #F5E9A9; /* Brand / Palette Token (lofliballs-com) */
  --color-yellow-300: #F4E48D; /* Brand / Palette Token (lofliballs-com) */
  --color-yellow-400: #F4DF6C; /* Brand / Palette Token (lofliballs-com) */
  --color-yellow-500: #F4DA40; /* Brand / Palette Token (lofliballs-com) */
  --color-yellow-600: #C9940D; /* Brand / Palette Token (lofliballs-com) */
  --color-yellow-700: #8E5A0B; /* Brand / Palette Token (lofliballs-com) */
  --color-yellow-800: #5D3309; /* Brand / Palette Token (lofliballs-com) */
  --color-yellow-900: #361C08; /* Brand / Palette Token (lofliballs-com) */
  --color-cyan-5: #F1FDFF; /* Brand / Palette Token (lofliballs-com) */
  --color-cyan-50: #D4EDF5; /* Brand / Palette Token (lofliballs-com) */
  --color-cyan-100: #B8E2EF; /* Brand / Palette Token (lofliballs-com) */
  --color-cyan-200: #9BD8EA; /* Brand / Palette Token (lofliballs-com) */
  --color-cyan-300: #7BCEE7; /* Brand / Palette Token (lofliballs-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#fafeff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#ffffff` — grounded in `var(--jdgm-snippet-card-color)` in `:root`
- **Interactive Accent / Highlight**: `#1990c6` — grounded in `.shopify-payment-button__button... { background-color: #1990c6 }`
- **Secondary / Muted Copy**: `#7b7b7b` — grounded in `var(--jdgm-snippet-lighter-text-color)` in `:root`
- **Structural Hairline Border**: `#108474` — grounded in `.jdgm-btn--dark { border: #108474 }`
- **Variable Token (`--color-yellow-5`)**: `#fdfbee` — grounded in `var(--color-yellow-5)` in `:root`
- **Variable Token (`--color-yellow-50`)**: `#f8f4d9` — grounded in `var(--color-yellow-50)` in `:root`
- **Variable Token (`--color-yellow-100`)**: `#f6eec2` — grounded in `var(--color-yellow-100)` in `:root`
- **Variable Token (`--color-yellow-200`)**: `#f5e9a9` — grounded in `var(--color-yellow-200)` in `:root`
- **Variable Token (`--color-yellow-300`)**: `#f4e48d` — grounded in `var(--color-yellow-300)` in `:root`
- **Variable Token (`--color-yellow-400`)**: `#f4df6c` — grounded in `var(--color-yellow-400)` in `:root`
- **Variable Token (`--color-yellow-500`)**: `#f4da40` — grounded in `var(--color-yellow-500)` in `:root`
- **Variable Token (`--color-yellow-600`)**: `#c9940d` — grounded in `var(--color-yellow-600)` in `:root`
- **Variable Token (`--color-yellow-700`)**: `#8e5a0b` — grounded in `var(--color-yellow-700)` in `:root`
- **Variable Token (`--color-yellow-800`)**: `#5d3309` — grounded in `var(--color-yellow-800)` in `:root`
- **Variable Token (`--color-yellow-900`)**: `#361c08` — grounded in `var(--color-yellow-900)` in `:root`
- **Variable Token (`--color-cyan-5`)**: `#f1fdff` — grounded in `var(--color-cyan-5)` in `:root`
- **Variable Token (`--color-cyan-50`)**: `#d4edf5` — grounded in `var(--color-cyan-50)` in `:root`
- **Variable Token (`--color-cyan-100`)**: `#b8e2ef` — grounded in `var(--color-cyan-100)` in `:root`
- **Variable Token (`--color-cyan-200`)**: `#9bd8ea` — grounded in `var(--color-cyan-200)` in `:root`
- **Variable Token (`--color-cyan-300`)**: `#7bcee7` — grounded in `var(--color-cyan-300)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×4968px` (multi-frame vertical journey filmstrip (4968px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `48px` lateral canvas padding with `64px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 64px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `48px` horizontal padding
- **Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (max-width:749px)`, `@media (max-width: 749px)`, `@media (min-width: 750px)`
- **Corner Radii**: `4px`, `999px`, `2px`, `24px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Alumni Sans`
- **Body Font Stack**: `Assistant`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 259.2px`, `line-height: 168.48px`, `font-weight: 700`, `letter-spacing: -7.776px`); rule `)h1` (`font-size: calc(1rem * var(--type-scale)...`)
- **H2 Section Rule**: live computed `h2` (`font-size: 47.52px`, `line-height: 41.3424px`, `font-weight: 900`, `letter-spacing: -1.9008px`); rule `)h2` (`font-size: calc(1rem * var(--type-scale)...`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); CSS variables `--gw-ball-body: var(--bg-brand)`, `--font-body: Assistant, sans-serif`, `--jm-body-lg-size: var(--jm-font-size-450)`; rule `p` (`font-size: medium`, `line-height: normal`, `letter-spacing: normal`, `font-weight: normal`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `small` (`font-size: calc(var(--kl-reviews-reviews...`, `font-weight: var(--kl-revi...`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `lofliballs-com` (`LoFli Balls—Innovative Training Tools for Youth Athletes – Lofli`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.gw-header> — `lofliballs-com`)**:
   - DOM & Selectors: Landmark `<header class="gw-header gw-header--dark">` (`1440x65px`) hosting `LoFli Balls—Innovative Training Tool` navigation (`Shop · Shop All · LoFli Baseball · LoFli Softball · About`), DOM attributes (`data-gw-smooth-scroll`, `data-gw-nav`, `data-gw-cart-section="sections--24228952539..."`, `data-gw-nav-hover`), and stylesheet rule `.gw-type-h1 { font-size:calc(1rem * var(--type-scale) * var(--type-scale) * var(--type... }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.gw-header> — lofliballs-com)** (`lofliballs-com`) adapts across `@media (prefers-reduced-motion:reduce)`, `@media (max-width:749px)`, `@media (max-width: 749px)`, `@media (min-width: 750px)` with `cubic-bezier(.34,1.56,.64,1)`, `cubic-bezier(.22,1,.36,1)`, `cubic-bezier(.55,0,.68,.3)` transitions and links `Shop · Shop All · LoFli Baseball · LoFli Softball · About`.
2. **Hero Stage & Focal Lead (<section.shopify-section> — `SWING HARD FLY LOW`)**:
   - DOM & Selectors: Landmark `<section class="shopify-section">` presenting display lead `SWING HARD FLY LOW` and copy excerpt *"HITS LIKE A REAL BALL, BUT TRAVELS ABOUT HALF AS FAR."* over `#fafeff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×4968px` desktop / `390×2616px` mobile) sets `#fafeff` background with `#000000` headline `SWING HARD FLY LOW`.
3. **Primary Showcase & Content Grid (<section.gw-hero> — `Swing hard Fly low`)**:
   - DOM & Selectors: Landmark `<section class="gw-hero color-scheme-1">` rendering section `Swing hard Fly low` with copy *"Hits like a real ball, but travels about half as far."*, asset references (`shop.app`, `accelerated-checkout-backwards-co...`, `albert-sans-var.woff2`, `alumni-sans-var.woff2`), and grid rule `.gw-type-h3 { font-size:calc(1rem * var(--type-scale)) }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.gw-hero> — Swing hard Fly low)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 64px`) on desktop and Single-column vertical stack at `390px` viewport width with `48px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.shopify-section:nth(2)> — `Less Chasing. More Hitting.`)**:
   - DOM & Selectors: Landmark `<section class="shopify-section">` framing `Less Chasing. More Hitting.` and `Made For The Whole Game.` (*"We built the LoFli ball to fly like a real baseball when thrown a"*) with `#ffffff` surface cards, `#1990c6` accents, and `.gw-container { max-width:var(--page-width);margin-inline:auto;padding-inline:calc(var(-... }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.shopify-section:nth(2)> — Less Chasing. More Hitting.)** uses `4px`, `999px`, `2px`, `24px` radii, `#1990c6` highlights, and assets (shop.app, accelerated-checkout-backwards-co..., albert-sans-var.woff2).
5. **Colophon & Global Directory Footer (<footer.gw-footer> — `http://lofliballs.com`)**:
   - DOM & Selectors: Landmark `<footer class="gw-footer gw-footer--black">` anchoring `LoFli Balls—Innovative Training ` footer links (`Shop · Shop All · LoFli Baseball · LoFli Softball · About`), copy *"Not just for hitting. LoFli has the weight of a real ball, w"*, and `#108474` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.gw-footer> — http://lofliballs.com)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `48px` lateral canvas padding with `64px` grid gap and attributes (data-gw-smooth-scroll, data-gw-nav, data-gw-cart-section="sections--24228952539...").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"HITS LIKE A REAL BALL, BUT TRAVELS ABOUT HALF AS FAR."*
- Copy Excerpt 2: *"Hits like a real ball, but travels about half as far."*
- Copy Excerpt 3: *"We built the LoFli ball to fly like a real baseball when thrown and to reward soli..."*
- Copy Excerpt 4: *"Not just for hitting. LoFli has the weight of a real ball, with a softer, durable..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.34,1.56,.64,1)`, `cubic-bezier(.22,1,.36,1)`, `cubic-bezier(.55,0,.68,.3)`
- **Extracted Stylesheet Rules (`lofliballs-com`)**:
- `.gw-type-h1 { font-size:calc(1rem * var(--type-scale) * var(--type-scale) * var(--type... }`
- `.gw-type-h3 { font-size:calc(1rem * var(--type-scale)) }`
- `.gw-container { max-width:var(--page-width);margin-inline:auto;padding-inline:calc(var(-... }`
- `.gw-word { display:inline-block }`
- `.gw-marquee__track { display:flex;width:max-content }`
- **Per-Selector Transition Rules**:
- **Selector `.gw-model__poster`**: `transition: opacity .3s` extracted from `lofliballs-com` stylesheet.
- **Selector `.gw-showcase-card__img`**: `transition: transform .4s ease` extracted from `lofliballs-com` stylesheet.
- **Selector `.gw-header__link:has(.gw-header__ball)`**: `transition: padding .22s cubic-bezier(.34,1.56,.64,1)` extracted from `lofliballs-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.34,1.56,.64,1)`)**: Governs interactive state transitions across `<header.gw-header>` and `<section.gw-hero>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger, Three.js / WebGL Canvas Pipeline, Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`lofliballs-com`)**: Orchestrate `<section.shopify-section>` (`SWING HARD FLY LOW`, `259.2px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.34,1.56,.64,1)` and spring `{ stiffness: 300, damping: 32, mass: 0.9 }`.
- **Scroll & Motion Runtime (`lofliballs-com`)**: Implement `native` progression up to `7969px` across `6` chapters via Three.js / WebGL stage + Framer Motion (`motion/react`) HUD + Lenis (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`lofliballs-com`)**: SWING HARD FLY LOW (0%) -> Less Chasing. More Hitting. (12%) -> #shopify-section-template--... (24%) -> LoFli Baseball (36%) -> THE INSIDE STORY. (48%) -> Play Anywhere (60%).
- **Hover & State Micro-Physics (`lofliballs-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.shopify-section>` and `<section.gw-hero>` with `cubic-bezier(.34,1.56,.64,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`lofliballs-com`)**: Scaffold internal routes `/collections/all` (detail, direct), `/products/lofli-baseball` (detail, direct), `/products/lofli-softball` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `lofliballs-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | SWING HARD FLY LOW | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `12%` | Less Chasing. More Hitting. | `3` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `24%` | #shopify-section-template--24228952932438__ba... | `3` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2550px` | `36%` | LoFli Baseball | `3` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `3400px` | `48%` | THE INSIDE STORY. | `3` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `4250px` | `60%` | Play Anywhere | `4` | [desktop-step-06.webp](assets/desktop-step-06.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | SWING HARD FLY LOW | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `2992px` | `50%` | #shopify-section-template--24228952932438... | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `5984px` | `100%` | LEARN | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://lofliballs.com/collections/all` | Products | `2071px` | `direct` (`1013ms`) | [subpage-01-collections-all.webp](assets/subpage-01-collections-all.webp) |
| `2` | `detail` | `https://lofliballs.com/products/lofli-baseball` | LoFli Baseball | `6606px` | `direct` (`1045ms`) | [subpage-02-products-lofli-baseball.webp](assets/subpage-02-products-lofli-baseball.webp) |
| `3` | `detail` | `https://lofliballs.com/products/lofli-softball` | LoFli Softball | `5552px` | `direct` (`842ms`) | [subpage-03-products-lofli-softball.webp](assets/subpage-03-products-lofli-softball.webp) |

