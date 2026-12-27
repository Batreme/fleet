---
title: "UI Prompt Blueprint: www-quintadamalia-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "www-quintadamalia-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 8
subpages_crawled: 0
http_status: 200
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#007fff`)"
---

# UI Design System & Master Generation Blueprint: www-quintadamalia-com

> **Quinta D. Amália - Redefining Luxury Living in Portugal** (https://www.quintadamalia.com/) — Set in the heart of Vila Nova de Gaia, Quinta D. Amália is more than a residence - it’s a lifestyle defined by exclusivity, wellness & na...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Quinta D. Amália - Redefining Luxury Living in Portugal** (`https://www.quintadamalia.com/`). Set in the heart of Vila Nova de Gaia, Quinta D. Amália is more than a residence - it’s a lifestyle defined by exclusivity, wellness & na...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#007fff`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#007fff` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Marcellus` for display copy (`Where luxury meets serenity`) with `Syne`.
  - **Calibrated Spatial Grid & Motion**: Combines `1870px` container bounds (`gap: 1rem`, padding `57.6px`) with `cubic-bezier(.28,.84,.42,1)` easing and GSAP Timeline & ScrollTrigger, Three.js / WebGL Canvas Pipeline.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=14400px` / doc `17067px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1870px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `57.6px` lateral canvas padding with `1rem` grid gap.
- **Border Radius Scale**: `999px`, `100px`, `50%`, `10px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1870px`, `gap: 1rem`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `57.6px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (prefers-reduced-motion:no-preference)`, `@media (min-width:1200px)`, `@media (min-width:576px)`, `@media (min-width:768px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f5f7f5` | live computed `button` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#007fff` | `a.ui-button:active { background: #007fff }` |
| **Secondary / Muted Copy** | `#5d5d63` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#eaeaeb` | `var(--tp-border-1)` in `:root` |
| **Variable Token (`--tp-common-black`)** | `#1e1e1e` | `var(--tp-common-black)` in `:root` |
| **Variable Token (`--tp-common-black-3`)** | `#141414` | `var(--tp-common-black-3)` in `:root` |
| **Variable Token (`--tp-common-dark`)** | `#121212` | `var(--tp-common-dark)` in `:root` |
| **Variable Token (`--tp-common-orange`)** | `#eb5939` | `var(--tp-common-orange)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--tp-ff-body` | `'Syne', sans-serif` | Design System Custom Token |
| `--tp-ff-heading` | `'Syne', sans-serif` | Typography Ink Token |
| `--tp-ff-p` | `'Syne', sans-serif` | Design System Custom Token |
| `--tp-ff-syne` | `'Syne', sans-serif` | Design System Custom Token |
| `--tp-ff-gallery` | `'gallery_modernregular', sans-serif` | Design System Custom Token |
| `--tp-ff-shoulders` | `'Big Shoulders Display', cursive` | Design System Custom Token |
| `--tp-ff-marcellus` | `'Marcellus', sans-serif` | Design System Custom Token |
| `--tp-ff-aladin` | `'Aladin', system-ui` | Dimension / Scale Token |
| `--tp-ff-fontawesome` | `"Font Awesome 6 Pro"` | Typography / Scale Token |
| `--tp-common-white` | `#F5F7F5` | Canvas / Surface Token |
| `--tp-common-white-solid` | `#fff` | Canvas / Surface Token |
| `--tp-common-black` | `#1E1E1E` | Canvas / Surface Token |
| `--tp-common-black-2` | `#1E1E1E` | Canvas / Surface Token |
| `--tp-common-black-3` | `#141414` | Canvas / Surface Token |
| `--tp-common-dark` | `#121212` | Canvas / Surface Token |
| `--tp-common-orange` | `#EB5939` | Color / Atmospheric Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Marcellus`.
- **Primary Body Stack**: `Syne`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 140px`, `line-height: 140px`, `font-weight: 400`, `letter-spacing: -5.6px`); CSS variables `--page-title-display: block`, `--display: flex`; rule `h1` (`font-size: calc(1.375rem + 1.5vw)`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 200px`, `line-height: 200px`, `font-weight: 400`, `letter-spacing: -4px`); rule `h2` (`font-size: calc(1.325rem + .9vw)`).
- **Body Copy**: live computed `body` (`font-size: 14px`, `line-height: 26px`, `font-weight: 400`); CSS variables `--tp-ff-body: 'Syne', sans-serif`; rule `)body` (`font-size: var(--bs-body-font-size)`, `line-height: var(--bs-body-line-he...`, `font-weight: var(--bs-body...`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 14px`, `line-height: 26px`, `font-weight: 400`); rule `small` (`font-size: .875em`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.28,.84,.42,1)`, `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(0.4,0,0.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.swiper-pagination`**: `transition: .3s opacity` extracted from `www-quintadamalia-com` stylesheet.
- **Selector `.form-floating>label`**: `transition: opacity .1s ease-in-out,transform .1s ease-in-out` extracted from `www-quintadamalia-com` stylesheet.
- **Selector `.fade`**: `transition: opacity .15s linear` extracted from `www-quintadamalia-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.28,.84,.42,1)`)**: Governs interactive state transitions across `<header.qda-header>` and `<div.elementor-385>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger, Three.js / WebGL Canvas Pipeline, Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `17067px`, deepest scrollY reached `14400px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `GSAP/ScrollTrigger`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Quinta D. Amália - Redefining Luxury Livin │
│ ====================================================================== │
│ [ <header.qda-header> (1440x78px)     | Home · About · Apartments ·  ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <div.elementor> (w=1440px)                             | │
│ | H1: Where luxury meets serenity                                    | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #007fff                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<div.elementor-385>) max-w: 1870px                  | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Contact us today to clear an |  | Quinta D. Amália is more tha | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<div.elementor:nth(2)>) — Every residence is a      | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.wp-singular>) | https://www.quintadamalia.com/       │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 1rem)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.qda-header>     ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<div.elementor>) — 390px Vertical Lead                 | │
│ | H1: Where luxury meets serenity                                    | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<div.elementor-385>) — 1-Col Stack                 | │
│ | [ Item 1: Contact us today to clear any questions, get mor       ] | │
│ | [ Item 2: Quinta D. Amália is more than a residence - it’s       ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<div.elementor:nth(2)>) — 1-Col (Every residence is) | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.wp-singular>) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.qda-header> — `www-quintadamalia-com`)**:
   - Landmark `<header class="qda-header">` (`1440x78px`) hosting `Quinta D. Amália - Redefining Luxury` navigation (`Home · About · Apartments · Lifestyle · Contact`), DOM attributes (`data-elementor-device-mode="desktop"`, `data-elementor-type="wp-post"`, `data-elementor-id="385"`, `data-qda-orphan`), and stylesheet rule `.themepure-theme-btn:hover { background-color:var(--tp-common-white);border-color:var(--tp-common-bla... }`.
2. **Hero Stage & Focal Lead (<div.elementor> — `Where luxury meets serenity`)**:
   - Landmark `<div class="elementor elementor-385">` presenting display lead `Where luxury meets serenity` and copy excerpt *"Contact us today to clear any questions, get more information and"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<div.elementor-385> — `Contact us today to clear any ques`)**:
   - Landmark `<div class="elementor elementor-385">` rendering section `Contact us today to clear any questions, get mor` with copy *"Quinta D. Amália is more than a residence - it’s a lifestyle defi"*, asset references (`ff19e2716e4af741afc51614093bc.css`, `8vIH7w4qzmVxm2BL9A.woff2`, `marcellus-weo_ebrok8hqldviaf81vvo...`, `css2`), and grid rule `.themepure-theme-btn img { object-fit:cover }`.
4. **Interactive Detail & Feature Matrix (<div.elementor:nth(2)> — `Quinta D. Amália is more than a re`)**:
   - Landmark `<div class="elementor elementor-385">` framing `Quinta D. Amália is more than a residence - it’s` and `Every residence is a masterpiece of craftsmanshi` (*"Every residence is a masterpiece of craftsmanship, featuring prem"*) with `#f5f7f5` surface cards, `#007fff` accents, and `.themepure-theme-btn-line-effect:... { background-color:fff;color:var(--tp-common-black) }`.
5. **Colophon & Global Directory Footer (<footer.wp-singular> — `https://www.quintadamalia.com/`)**:
   - Landmark `<footer class="wp-singular">` anchoring `Quinta D. Amália - Redefining Lu` footer links (`Home · About · Apartments · Lifestyle · Contact`), copy *"With construction beginning in Q4 2026, Quinta D. Amália is "*, and `#eaeaeb` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Where luxury meets serenity` · sticky/fixed elements: `1`
- **Step 02** (`y=850px`, `5%`): Active landmark `Section @ 5%` · sticky/fixed elements: `1`
- **Step 03** (`y=3400px`, `21%`): Active landmark `Section @ 21%` · sticky/fixed elements: `1`
- **Step 04** (`y=5950px`, `37%`): Active landmark `One-Bedroom` · sticky/fixed elements: `1`
- **Step 05** (`y=8500px`, `53%`): Active landmark `Three-Bedroom` · sticky/fixed elements: `1`
- **Step 06** (`y=11050px`, `68%`): Active landmark `& More` · sticky/fixed elements: `1`
- **Step 07** (`y=13600px`, `84%`): Active landmark `Section @ 84%` · sticky/fixed elements: `1`
- **Step 08** (`y=14400px`, `89%`): Active landmark `Section @ 89%` · sticky/fixed elements: `1`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-quintadamalia-com (Quinta D. Amália - Redefining Luxury Living in Portugal)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-quintadamalia-com` (**Quinta D. Amália - Redefining Luxury Living in Portugal** — `https://www.quintadamalia.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#007fff`).
- **Identity & Domain Context**: Set in the heart of Vila Nova de Gaia, Quinta D. Amália is more than a residence - it’s a lifestyle defined by exclusivity, wellness & na...
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#007fff`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#007fff` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Marcellus` for display copy (`Where luxury meets serenity`) with `Syne`.
  - **Calibrated Spatial Grid & Motion**: Combines `1870px` container bounds (`gap: 1rem`, padding `57.6px`) with `cubic-bezier(.28,.84,.42,1)` easing and GSAP Timeline & ScrollTrigger, Three.js / WebGL Canvas Pipeline.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-quintadamalia-com` in your global stylesheet:

:root {
  /* Quinta D. Amália - Redefining Luxury Living in Portugal (www-quintadamalia-com) — Live-Grounded CSS Variables */
  --tp-ff-body: 'Syne', sans-serif; /* Design System Custom Token (www-quintadamalia-com) */
  --tp-ff-heading: 'Syne', sans-serif; /* Typography Ink Token (www-quintadamalia-com) */
  --tp-ff-p: 'Syne', sans-serif; /* Design System Custom Token (www-quintadamalia-com) */
  --tp-ff-syne: 'Syne', sans-serif; /* Design System Custom Token (www-quintadamalia-com) */
  --tp-ff-gallery: 'gallery_modernregular', sans-serif; /* Design System Custom Token (www-quintadamalia-com) */
  --tp-ff-shoulders: 'Big Shoulders Display', cursive; /* Design System Custom Token (www-quintadamalia-com) */
  --tp-ff-marcellus: 'Marcellus', sans-serif; /* Design System Custom Token (www-quintadamalia-com) */
  --tp-ff-aladin: 'Aladin', system-ui; /* Dimension / Scale Token (www-quintadamalia-com) */
  --tp-ff-fontawesome: "Font Awesome 6 Pro"; /* Typography / Scale Token (www-quintadamalia-com) */
  --tp-common-white: #F5F7F5; /* Canvas / Surface Token (www-quintadamalia-com) */
  --tp-common-white-solid: #fff; /* Canvas / Surface Token (www-quintadamalia-com) */
  --tp-common-black: #1E1E1E; /* Canvas / Surface Token (www-quintadamalia-com) */
  --tp-common-black-2: #1E1E1E; /* Canvas / Surface Token (www-quintadamalia-com) */
  --tp-common-black-3: #141414; /* Canvas / Surface Token (www-quintadamalia-com) */
  --tp-common-dark: #121212; /* Canvas / Surface Token (www-quintadamalia-com) */
  --tp-common-orange: #EB5939; /* Color / Atmospheric Token (www-quintadamalia-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#f5f7f5` — grounded in live computed `button` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#007fff` — grounded in `a.ui-button:active { background: #007fff }`
- **Secondary / Muted Copy**: `#5d5d63` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#eaeaeb` — grounded in `var(--tp-border-1)` in `:root`
- **Variable Token (`--tp-common-black`)**: `#1e1e1e` — grounded in `var(--tp-common-black)` in `:root`
- **Variable Token (`--tp-common-black-3`)**: `#141414` — grounded in `var(--tp-common-black-3)` in `:root`
- **Variable Token (`--tp-common-dark`)**: `#121212` — grounded in `var(--tp-common-dark)` in `:root`
- **Variable Token (`--tp-common-orange`)**: `#eb5939` — grounded in `var(--tp-common-orange)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1870px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `57.6px` lateral canvas padding with `1rem` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1870px`, `gap: 1rem`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `57.6px` horizontal padding
- **Media Queries**: `@media (prefers-reduced-motion:no-preference)`, `@media (min-width:1200px)`, `@media (min-width:576px)`, `@media (min-width:768px)`
- **Corner Radii**: `999px`, `100px`, `50%`, `10px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Marcellus`
- **Body Font Stack**: `Syne`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 140px`, `line-height: 140px`, `font-weight: 400`, `letter-spacing: -5.6px`); CSS variables `--page-title-display: block`, `--display: flex`; rule `h1` (`font-size: calc(1.375rem + 1.5vw)`)
- **H2 Section Rule**: live computed `h2` (`font-size: 200px`, `line-height: 200px`, `font-weight: 400`, `letter-spacing: -4px`); rule `h2` (`font-size: calc(1.325rem + .9vw)`)
- **Body Copy Rule**: live computed `body` (`font-size: 14px`, `line-height: 26px`, `font-weight: 400`); CSS variables `--tp-ff-body: 'Syne', sans-serif`; rule `)body` (`font-size: var(--bs-body-font-size)`, `line-height: var(--bs-body-line-he...`, `font-weight: var(--bs-body...`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 14px`, `line-height: 26px`, `font-weight: 400`); rule `small` (`font-size: .875em`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-quintadamalia-com` (`Quinta D. Amália - Redefining Luxury Living in Portugal`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.qda-header> — `www-quintadamalia-com`)**:
   - DOM & Selectors: Landmark `<header class="qda-header">` (`1440x78px`) hosting `Quinta D. Amália - Redefining Luxury` navigation (`Home · About · Apartments · Lifestyle · Contact`), DOM attributes (`data-elementor-device-mode="desktop"`, `data-elementor-type="wp-post"`, `data-elementor-id="385"`, `data-qda-orphan`), and stylesheet rule `.themepure-theme-btn:hover { background-color:var(--tp-common-white);border-color:var(--tp-common-bla... }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.qda-header> — www-quintadamalia-com)** (`www-quintadamalia-com`) adapts across `@media (prefers-reduced-motion:no-preference)`, `@media (min-width:1200px)`, `@media (min-width:576px)`, `@media (min-width:768px)` with `cubic-bezier(.28,.84,.42,1)`, `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(0.4,0,0.2,1)` transitions and links `Home · About · Apartments · Lifestyle · Contact`.
2. **Hero Stage & Focal Lead (<div.elementor> — `Where luxury meets serenity`)**:
   - DOM & Selectors: Landmark `<div class="elementor elementor-385">` presenting display lead `Where luxury meets serenity` and copy excerpt *"Contact us today to clear any questions, get more information and"* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#ffffff` background with `#000000` headline `Where luxury meets serenity`.
3. **Primary Showcase & Content Grid (<div.elementor-385> — `Contact us today to clear any ques`)**:
   - DOM & Selectors: Landmark `<div class="elementor elementor-385">` rendering section `Contact us today to clear any questions, get mor` with copy *"Quinta D. Amália is more than a residence - it’s a lifestyle defi"*, asset references (`ff19e2716e4af741afc51614093bc.css`, `8vIH7w4qzmVxm2BL9A.woff2`, `marcellus-weo_ebrok8hqldviaf81vvo...`, `css2`), and grid rule `.themepure-theme-btn img { object-fit:cover }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<div.elementor-385> — Contact us today to clear any ques)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1870px`, `gap: 1rem`) on desktop and Single-column vertical stack at `390px` viewport width with `57.6px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<div.elementor:nth(2)> — `Quinta D. Amália is more than a re`)**:
   - DOM & Selectors: Landmark `<div class="elementor elementor-385">` framing `Quinta D. Amália is more than a residence - it’s` and `Every residence is a masterpiece of craftsmanshi` (*"Every residence is a masterpiece of craftsmanship, featuring prem"*) with `#f5f7f5` surface cards, `#007fff` accents, and `.themepure-theme-btn-line-effect:... { background-color:fff;color:var(--tp-common-black) }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<div.elementor:nth(2)> — Quinta D. Amália is more than a re)** uses `999px`, `100px`, `50%`, `10px` radii, `#007fff` highlights, and assets (ff19e2716e4af741afc51614093bc.css, 8vIH7w4qzmVxm2BL9A.woff2, marcellus-weo_ebrok8hqldviaf81vvo...).
5. **Colophon & Global Directory Footer (<footer.wp-singular> — `https://www.quintadamalia.com/`)**:
   - DOM & Selectors: Landmark `<footer class="wp-singular">` anchoring `Quinta D. Amália - Redefining Lu` footer links (`Home · About · Apartments · Lifestyle · Contact`), copy *"With construction beginning in Q4 2026, Quinta D. Amália is "*, and `#eaeaeb` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.wp-singular> — https://www.quintadamalia.com/)** aligns to `1870px` (non-`@media` desktop container stylesheet rule) with `57.6px` lateral canvas padding with `1rem` grid gap and attributes (data-elementor-device-mode="desktop", data-elementor-type="wp-post", data-elementor-id="385").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Contact us today to clear any questions, get more information and to pre-order you..."*
- Copy Excerpt 2: *"Quinta D. Amália is more than a residence - it’s a lifestyle defined by exclusivit..."*
- Copy Excerpt 3: *"Every residence is a masterpiece of craftsmanship, featuring premium materials lik..."*
- Copy Excerpt 4: *"With construction beginning in Q4 2026, Quinta D. Amália is poised to become the r..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.28,.84,.42,1)`, `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(0.4,0,0.2,1)`
- **Extracted Stylesheet Rules (`www-quintadamalia-com`)**:
- `.themepure-theme-btn:hover { background-color:var(--tp-common-white);border-color:var(--tp-common-bla... }`
- `.themepure-theme-btn img { object-fit:cover }`
- `.themepure-theme-btn-line-effect:... { background-color:fff;color:var(--tp-common-black) }`
- `.tp-section-title-span-padding span { padding-left:175px;display:block }`
- `.liko-dark-active .comment-reply-... { color:var(--tp-common-white) }`
- **Per-Selector Transition Rules**:
- **Selector `.swiper-pagination`**: `transition: .3s opacity` extracted from `www-quintadamalia-com` stylesheet.
- **Selector `.form-floating>label`**: `transition: opacity .1s ease-in-out,transform .1s ease-in-out` extracted from `www-quintadamalia-com` stylesheet.
- **Selector `.fade`**: `transition: opacity .15s linear` extracted from `www-quintadamalia-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.28,.84,.42,1)`)**: Governs interactive state transitions across `<header.qda-header>` and `<div.elementor-385>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger, Three.js / WebGL Canvas Pipeline, Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-quintadamalia-com`)**: Orchestrate `<div.elementor>` (`Where luxury meets serenity`, `140.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.28,.84,.42,1)` and spring `{ stiffness: 300, damping: 32, mass: 0.9 }`.
- **Scroll & Motion Runtime (`www-quintadamalia-com`)**: Implement `native` progression up to `17067px` across `8` chapters via Three.js / WebGL stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-quintadamalia-com`)**: Where luxury meets serenity (0%) -> Section @ 5% (5%) -> Section @ 21% (21%) -> One-Bedroom (37%) -> Three-Bedroom (53%) -> & More (68%) -> Section @ 84% (84%) -> Section @ 89% (89%).
- **Hover & State Micro-Physics (`www-quintadamalia-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<div.elementor>` and `<div.elementor-385>` with `cubic-bezier(.28,.84,.42,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-quintadamalia-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Where luxury meets serenity | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `5%` | Section @ 5% | `1` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `3400px` | `21%` | Section @ 21% | `1` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `5950px` | `37%` | One-Bedroom | `1` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `8500px` | `53%` | Three-Bedroom | `1` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `11050px` | `68%` | & More | `1` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `13600px` | `84%` | Section @ 84% | `1` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `14400px` | `89%` | Section @ 89% | `1` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Where luxury meets serenity | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `7200px` | `50%` | Three-Bedroom | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `14400px` | `100%` | SEND A MESSAGE | [mobile-step-03.webp](assets/mobile-step-03.webp) |

