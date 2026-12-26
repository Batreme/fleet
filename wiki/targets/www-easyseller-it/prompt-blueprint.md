---
title: "UI Prompt Blueprint: www-easyseller-it"
date: 2026-12-23
captured_at: 2026-12-23
target: "www-easyseller-it"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 5
subpages_crawled: 3
http_status: 200
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#1811ff`)"
---

# UI Design System & Master Generation Blueprint: www-easyseller-it

> **EASYSELLER · Sales Digital Agency** (https://www.easyseller.it/) — Aiutiamo i brand e retail multibrand a crescere online attraverso percorsi completi di consulenza · digitalizzazione · gestione · promozi...

![Desktop Journey Filmstrip (1280x4140)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **EASYSELLER · Sales Digital Agency** (`https://www.easyseller.it/`). Aiutiamo i brand e retail multibrand a crescere online attraverso percorsi completi di consulenza · digitalizzazione · gestione · promozi...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-23`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#1811ff`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#1811ff` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Font2` for display copy (`Elevate Your Sales`) with `Font1`.
  - **Calibrated Spatial Grid & Motion**: Combines `97vw` container bounds (`gap: 12px`, padding `1px`) with `cubic-bezier(.6,0,.2,1)` easing and Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×4140px` (`assets/desktop-journey.webp`, `5` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `97vw` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `1px` lateral canvas padding with `12px` grid gap.
- **Border Radius Scale**: `100%`, `50%`, `10px`, `1.5rem`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 97vw`, `gap: 12px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `1px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (prefers-reduced-motion: reduce)`, `@media (min-width:576px)`, `@media (min-width:768px)`, `@media (min-width:992px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `main` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Interactive Accent / Highlight** | `#1811ff` | `a:hover { color: #1811ff }` |
| **Secondary / Muted Copy** | `#1811ff` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#86b7fe` | `.form-control:focus { border-color: #86b7fe }` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--border-radius` | `1.5rem` | Elevation / Border Token |
| `--h1-val` | `14rem` | Typography / Scale Token |
| `--h2-val` | `10rem` | Typography / Scale Token |
| `--h3-val` | `7.5rem` | Typography / Scale Token |
| `--h4-val` | `6rem` | Dimension / Scale Token |
| `--h5-val` | `3rem` | Dimension / Scale Token |
| `--p-val` | `1.25rem` | Dimension / Scale Token |
| `--p-small-val` | `1rem` | Dimension / Scale Token |
| `--h1-font-size` | `calc(var(--h1-val) + 0.2 * ((100vw - 1440px) / 200))` | Typography / Scale Token |
| `--h2-font-size` | `calc(var(--h2-val) + 0.2 * ((100vw - 1440px) / 200))` | Typography / Scale Token |
| `--h3-font-size` | `calc(var(--h3-val) + 0.2 * ((100vw - 1440px) / 200))` | Typography / Scale Token |
| `--h4-font-size` | `calc(var(--h4-val) + 0.2 * ((100vw - 1440px) / 200))` | Typography / Scale Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Font2`.
- **Primary Body Stack**: `Font1`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 172.8px`, `line-height: 207.36px`, `font-weight: 400`); CSS variables `--h1-val: 14rem`, `--h1-font-size: calc(var(--h1-val) + 0.2 * ((100vw - 1440px) / 200))`; rule `)h1` (`font-size: var(--h1-font-size)`, `line-height: 1`, `letter-spacing: 0`, `font-weight: 400`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 96px`, `line-height: 105.6px`, `font-weight: 400`); CSS variables `--h2-val: 10rem`, `--h2-font-size: calc(var(--h2-val) + 0.2 * ((100vw - 1440px) / 200))`; rule `)h2` (`font-size: var(--h2-font-size)`, `line-height: 1.1`, `letter-spacing: 0`, `font-weight: 400`).
- **Body Copy**: live computed `body` (`font-size: 20px`, `line-height: 28px`, `font-weight: 400`); rule `)body` (`font-size: var(--p-font-size)`, `line-height: 140%`, `letter-spacing: 0`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 20px`, `line-height: 28px`, `font-weight: 400`); CSS variables `--p-small-val: 1rem`, `--p-small-font-size: calc(var(--p-small-val) + 0.2 * ((100vw - 1440px) / 200))`; rule `small` (`font-size: .875em`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.6,0,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.swiper-pagination`**: `transition: .3s opacity` extracted from `www-easyseller-it` stylesheet.
- **Selector `a:visited`**: `transition: all .7s` extracted from `www-easyseller-it` stylesheet.
- **Selector `a img`**: `transition: all .7s` extracted from `www-easyseller-it` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.6,0,.2,1)`)**: Governs interactive state transitions across `<header.py-4>` and `<section.py-5>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger, Three.js / WebGL Canvas Pipeline, Swiper Touch Carousel Engine, Barba.js Page Transition Router with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `5` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`, `GSAP/ScrollTrigger`, `WebGL/Canvas`.
- **Hover Physics (`primary_cta` · `MENU CHIUDI`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Route Transition Architecture**: First internal navigation (`/servizi/e-commerce-by-shopify/`) measured as `direct` in `5223ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — EASYSELLER · Sales Digital Agency          │
│ ====================================================================== │
│ [ <header.py-4> (1440x76px)           | Instagram · LinkedIn · Faceb ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.hero_section> (w=1440px)                      | │
│ | H1: Elevate Your Sales                                             | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #1811ff                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.py-5>) max-w: 97vw                         | │
│ | +------------------------------+  +------------------------------+ | │
│ | | E l e v a t e Y o u r S a l  |  | Aiutiamo i brand e retail mu | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.py-5:nth(2)>) — Operatività concreta.      | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.py-5>       ) | https://www.easyseller.it/           │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 12px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.py-4>           ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.hero_section>) — 390px Vertical Lead          | │
│ | H1: Elevate Your Sales                                             | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.py-5>) — 1-Col Stack                      | │
│ | [ Item 1: E l e v a t e Y o u r S a l e s                        ] | │
│ | [ Item 2: Aiutiamo i brand e retail multibrand a crescere o...   ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.py-5:nth(2)>) — 1-Col (Operatività concre)  | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.py-5>       ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.py-4> — `www-easyseller-it`)**:
   - Landmark `<header class="py-4 ready">` (`1440x76px`) hosting `EASYSELLER · Sales Digital Agency` navigation (`Instagram · LinkedIn · Facebook · Youtube · Servizi`), DOM attributes (`data-barba="wrapper"`, `data-barba="container"`, `data-barba-namespace="home"`, `data-bs-toggle="collapse"`), and stylesheet rule `.wpcf7 form.sent .wpcf7-response-... { border-color: 46b450; }`.
2. **Hero Stage & Focal Lead (<section.hero_section> — `Elevate Your Sales`)**:
   - Landmark `<section class="hero_section">` presenting display lead `Elevate Your Sales` and copy excerpt *"Dal 2013 il nostro obiettivo è aiutarti a vendere di più, acquisi"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.py-5> — `E l e v a t e Y o u r S a l e s`)**:
   - Landmark `<section class="py-5">` rendering section `E l e v a t e Y o u r S a l e s` with copy *"Alcuni dei brand che abbiamo supportato nel raggiungere nuovi ris"*, asset references (`embed`, `styles.css`, `bootstrap.min.css`, `icomoon.css`), and grid rule `.wpcf7 form.spam .wpcf7-response-... { border-color: f56e28; }`.
4. **Interactive Detail & Feature Matrix (<section.py-5:nth(2)> — `Aiutiamo i brand e retail multibra`)**:
   - Landmark `<section class="py-5">` framing `Aiutiamo i brand e retail multibrand a crescere o...` and `Operatività concreta.` (*"Woman · Man · Kids Beachwear"*) with `#dddddd` surface cards, `#1811ff` accents, and `.wpcf7-list-item { display: inline-block; margin: 0 0 0 1em; }`.
5. **Colophon & Global Directory Footer (<footer.py-5> — `https://www.easyseller.it/`)**:
   - Landmark `<footer class="py-5">` anchoring `EASYSELLER · Sales Digital Agenc` footer links (`Instagram · LinkedIn · Facebook · Youtube · Servizi`), copy *"Woman · Man Beachwear"*, and `#86b7fe` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Elevate Your Sales` · sticky/fixed elements: `2`
- **Step 02** (`y=0px`, `8%`): Active landmark `Elevate Your Sales` · sticky/fixed elements: `2`
- **Step 03** (`y=0px`, `17%`): Active landmark `Elevate Your Sales` · sticky/fixed elements: `2`
- **Step 04** (`y=0px`, `25%`): Active landmark `Elevate Your Sales` · sticky/fixed elements: `2`
- **Step 05** (`y=0px`, `33%`): Active landmark `Elevate Your Sales` · sticky/fixed elements: `2`

### Multi-Page Internal Route Map
- **Detail Route (`/servizi/e-commerce-by-shopify/`)**: `https://www.easyseller.it/servizi/e-commerce-by-shopify/` — H1: `E-COMMERCE BY SHOPIFY`, scrollHeight `900px`, transition `direct` (`5223ms`)
- **About Route (`/about/`)**: `https://www.easyseller.it/about/` — H1: `Results`, scrollHeight `900px`, transition `direct` (`1542ms`)
- **Detail Route (`/servizi/digital-advertising-meta-google/`)**: `https://www.easyseller.it/servizi/digital-advertising-meta-google/` — H1: `DIGITAL ADVERTISING META & GOOGLE`, scrollHeight `900px`, transition `direct` (`9759ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-easyseller-it (EASYSELLER · Sales Digital Agency)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-easyseller-it` (**EASYSELLER · Sales Digital Agency** — `https://www.easyseller.it/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#1811ff`).
- **Identity & Domain Context**: Aiutiamo i brand e retail multibrand a crescere online attraverso percorsi completi di consulenza · digitalizzazione · gestione · promozi...
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#1811ff`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#1811ff` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Font2` for display copy (`Elevate Your Sales`) with `Font1`.
  - **Calibrated Spatial Grid & Motion**: Combines `97vw` container bounds (`gap: 12px`, padding `1px`) with `cubic-bezier(.6,0,.2,1)` easing and Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-easyseller-it` in your global stylesheet:

:root {
  /* EASYSELLER · Sales Digital Agency (www-easyseller-it) — Live-Grounded CSS Variables */
  --wp-block-synced-color: #7a00df; /* Brand / Palette Token (www-easyseller-it) */
  --wp-block-synced-color--rgb: 122,0,223; /* Brand / Palette Token (www-easyseller-it) */
  --wp-bound-block-color: var(--wp-block-synced-color); /* Brand / Palette Token (www-easyseller-it) */
  --wp-editor-canvas-background: #ddd; /* Canvas / Surface Token (www-easyseller-it) */
  --border-radius: 1.5rem; /* Elevation / Border Token (www-easyseller-it) */
  --h1-val: 14rem; /* Typography / Scale Token (www-easyseller-it) */
  --h2-val: 10rem; /* Typography / Scale Token (www-easyseller-it) */
  --h3-val: 7.5rem; /* Typography / Scale Token (www-easyseller-it) */
  --h4-val: 6rem; /* Dimension / Scale Token (www-easyseller-it) */
  --h5-val: 3rem; /* Dimension / Scale Token (www-easyseller-it) */
  --p-val: 1.25rem; /* Dimension / Scale Token (www-easyseller-it) */
  --p-small-val: 1rem; /* Dimension / Scale Token (www-easyseller-it) */
  --h1-font-size: calc(var(--h1-val) + 0.2 * ((100vw - 1440px) / 200)); /* Typography / Scale Token (www-easyseller-it) */
  --h2-font-size: calc(var(--h2-val) + 0.2 * ((100vw - 1440px) / 200)); /* Typography / Scale Token (www-easyseller-it) */
  --h3-font-size: calc(var(--h3-val) + 0.2 * ((100vw - 1440px) / 200)); /* Typography / Scale Token (www-easyseller-it) */
  --h4-font-size: calc(var(--h4-val) + 0.2 * ((100vw - 1440px) / 200)); /* Typography / Scale Token (www-easyseller-it) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `main` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#dddddd` — grounded in `var(--wp-editor-canvas-background)` in `:root`
- **Interactive Accent / Highlight**: `#1811ff` — grounded in `a:hover { color: #1811ff }`
- **Secondary / Muted Copy**: `#1811ff` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#86b7fe` — grounded in `.form-control:focus { border-color: #86b7fe }`
- **Variable Token (`--wp-block-synced-color`)**: `#7a00df` — grounded in `var(--wp-block-synced-color)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×4140px` (multi-frame vertical journey filmstrip (4140px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `97vw` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `1px` lateral canvas padding with `12px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 97vw`, `gap: 12px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `1px` horizontal padding
- **Media Queries**: `@media (prefers-reduced-motion: reduce)`, `@media (min-width:576px)`, `@media (min-width:768px)`, `@media (min-width:992px)`
- **Corner Radii**: `100%`, `50%`, `10px`, `1.5rem`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Font2`
- **Body Font Stack**: `Font1`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 172.8px`, `line-height: 207.36px`, `font-weight: 400`); CSS variables `--h1-val: 14rem`, `--h1-font-size: calc(var(--h1-val) + 0.2 * ((100vw - 1440px) / 200))`; rule `)h1` (`font-size: var(--h1-font-size)`, `line-height: 1`, `letter-spacing: 0`, `font-weight: 400`)
- **H2 Section Rule**: live computed `h2` (`font-size: 96px`, `line-height: 105.6px`, `font-weight: 400`); CSS variables `--h2-val: 10rem`, `--h2-font-size: calc(var(--h2-val) + 0.2 * ((100vw - 1440px) / 200))`; rule `)h2` (`font-size: var(--h2-font-size)`, `line-height: 1.1`, `letter-spacing: 0`, `font-weight: 400`)
- **Body Copy Rule**: live computed `body` (`font-size: 20px`, `line-height: 28px`, `font-weight: 400`); rule `)body` (`font-size: var(--p-font-size)`, `line-height: 140%`, `letter-spacing: 0`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 20px`, `line-height: 28px`, `font-weight: 400`); CSS variables `--p-small-val: 1rem`, `--p-small-font-size: calc(var(--p-small-val) + 0.2 * ((100vw - 1440px) / 200))`; rule `small` (`font-size: .875em`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-easyseller-it` (`EASYSELLER · Sales Digital Agency`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.py-4> — `www-easyseller-it`)**:
   - DOM & Selectors: Landmark `<header class="py-4 ready">` (`1440x76px`) hosting `EASYSELLER · Sales Digital Agency` navigation (`Instagram · LinkedIn · Facebook · Youtube · Servizi`), DOM attributes (`data-barba="wrapper"`, `data-barba="container"`, `data-barba-namespace="home"`, `data-bs-toggle="collapse"`), and stylesheet rule `.wpcf7 form.sent .wpcf7-response-... { border-color: 46b450; }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.py-4> — www-easyseller-it)** (`www-easyseller-it`) adapts across `@media (prefers-reduced-motion: reduce)`, `@media (min-width:576px)`, `@media (min-width:768px)`, `@media (min-width:992px)` with `cubic-bezier(.6,0,.2,1)` transitions and links `Instagram · LinkedIn · Facebook · Youtube · Servizi`.
2. **Hero Stage & Focal Lead (<section.hero_section> — `Elevate Your Sales`)**:
   - DOM & Selectors: Landmark `<section class="hero_section">` presenting display lead `Elevate Your Sales` and copy excerpt *"Dal 2013 il nostro obiettivo è aiutarti a vendere di più, acquisi"* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×4140px` desktop / `390×872px` mobile) sets `#ffffff` background with `#000000` headline `Elevate Your Sales`.
3. **Primary Showcase & Content Grid (<section.py-5> — `E l e v a t e Y o u r S a l e s`)**:
   - DOM & Selectors: Landmark `<section class="py-5">` rendering section `E l e v a t e Y o u r S a l e s` with copy *"Alcuni dei brand che abbiamo supportato nel raggiungere nuovi ris"*, asset references (`embed`, `styles.css`, `bootstrap.min.css`, `icomoon.css`), and grid rule `.wpcf7 form.spam .wpcf7-response-... { border-color: f56e28; }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.py-5> — E l e v a t e Y o u r S a l e s)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 97vw`, `gap: 12px`) on desktop and Single-column vertical stack at `390px` viewport width with `1px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.py-5:nth(2)> — `Aiutiamo i brand e retail multibra`)**:
   - DOM & Selectors: Landmark `<section class="py-5">` framing `Aiutiamo i brand e retail multibrand a crescere o...` and `Operatività concreta.` (*"Woman · Man · Kids Beachwear"*) with `#dddddd` surface cards, `#1811ff` accents, and `.wpcf7-list-item { display: inline-block; margin: 0 0 0 1em; }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.py-5:nth(2)> — Aiutiamo i brand e retail multibra)** uses `100%`, `50%`, `10px`, `1.5rem` radii, `#1811ff` highlights, and assets (embed, styles.css, bootstrap.min.css).
5. **Colophon & Global Directory Footer (<footer.py-5> — `https://www.easyseller.it/`)**:
   - DOM & Selectors: Landmark `<footer class="py-5">` anchoring `EASYSELLER · Sales Digital Agenc` footer links (`Instagram · LinkedIn · Facebook · Youtube · Servizi`), copy *"Woman · Man Beachwear"*, and `#86b7fe` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.py-5> — https://www.easyseller.it/)** aligns to `97vw` (non-`@media` desktop container stylesheet rule) with `1px` lateral canvas padding with `12px` grid gap and attributes (data-barba="wrapper", data-barba="container", data-barba-namespace="home").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Dal 2013 il nostro obiettivo è aiutarti a vendere di più, acquisire più clienti e..."*
- Copy Excerpt 2: *"Alcuni dei brand che abbiamo supportato nel raggiungere nuovi risultati."*
- Copy Excerpt 3: *"Woman · Man · Kids Beachwear"*
- Copy Excerpt 4: *"Woman · Man Beachwear"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.6,0,.2,1)`
- **Extracted Stylesheet Rules (`www-easyseller-it`)**:
- `.wpcf7 form.sent .wpcf7-response-... { border-color: 46b450; }`
- `.wpcf7 form.spam .wpcf7-response-... { border-color: f56e28; }`
- `.wpcf7-list-item { display: inline-block; margin: 0 0 0 1em; }`
- `form.submitting .wpcf7-spinner { visibility: visible; }`
- `.wpcf7 .wpcf7-submit:disabled { cursor: not-allowed; }`
- **Per-Selector Transition Rules**:
- **Selector `.swiper-pagination`**: `transition: .3s opacity` extracted from `www-easyseller-it` stylesheet.
- **Selector `a:visited`**: `transition: all .7s` extracted from `www-easyseller-it` stylesheet.
- **Selector `a img`**: `transition: all .7s` extracted from `www-easyseller-it` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.6,0,.2,1)`)**: Governs interactive state transitions across `<header.py-4>` and `<section.py-5>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger, Three.js / WebGL Canvas Pipeline, Swiper Touch Carousel Engine, Barba.js Page Transition Router with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-easyseller-it`)**: Orchestrate `<section.hero_section>` (`Elevate Your Sales`, `172.8px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.6,0,.2,1)` and spring `{ stiffness: 300, damping: 32, mass: 0.9 }`.
- **Scroll & Motion Runtime (`www-easyseller-it`)**: Implement `wheel` progression up to `900px` across `5` chapters via Three.js / WebGL stage + Framer Motion (`motion/react`) HUD + Lenis (`useScroll`+`useTransform` / `whileInView` `viewport={ once: true, amount: 0.2 }`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-easyseller-it`)**: Elevate Your Sales (0%) -> Elevate Your Sales (8%) -> Elevate Your Sales (17%) -> Elevate Your Sales (25%) -> Elevate Your Sales (33%).
- **Hover & State Micro-Physics (`www-easyseller-it`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.hero_section>` and `<section.py-5>` with `cubic-bezier(.6,0,.2,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`www-easyseller-it`)**: Scaffold internal routes `/servizi/e-commerce-by-shopify/` (detail, direct), `/about/` (about, direct), `/servizi/digital-advertising-meta-google/` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-easyseller-it`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Elevate Your Sales | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `0px` | `8%` | Elevate Your Sales | `2` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `0px` | `17%` | Elevate Your Sales | `2` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `0px` | `25%` | Elevate Your Sales | `2` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `0px` | `33%` | Elevate Your Sales | `2` | [desktop-step-05.webp](assets/desktop-step-05.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Elevate Your Sales | [mobile-step-01.webp](assets/mobile-step-01.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://www.easyseller.it/servizi/e-commerce-by-shopify/` | E-COMMERCE BY SHOPIFY | `900px` | `direct` (`5223ms`) | [subpage-01-servizi-e-commerce-by-shopify.webp](assets/subpage-01-servizi-e-commerce-by-shopify.webp) |
| `2` | `about` | `https://www.easyseller.it/about/` | Results | `900px` | `direct` (`1542ms`) | [subpage-02-about.webp](assets/subpage-02-about.webp) |
| `3` | `detail` | `https://www.easyseller.it/servizi/digital-advertising-meta-google/` | DIGITAL ADVERTISING META & GOOGLE | `900px` | `direct` (`9759ms`) | [subpage-03-servizi-digital-advertising-meta-goo.webp](assets/subpage-03-servizi-digital-advertising-meta-goo.webp) |

