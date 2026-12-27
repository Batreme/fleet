---
title: "UI Prompt Blueprint: myfrida-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "myfrida-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 8
subpages_crawled: 3
http_status: 200
archetype: "Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#3d8bfd` accent)"
---

# UI Design System & Master Generation Blueprint: myfrida-com

> **My Frida · Chocolate-Covered Fruit, Smoothies & Cake Bars** (https://myfrida.com/) — Discover My Frida: real fruit wrapped in chocolate, fruity Choco Smoothies, frozen treats and layered Fridika Cake Bars. Find your favour...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **My Frida · Chocolate-Covered Fruit, Smoothies & Cake Bars** (`https://myfrida.com/`). Discover My Frida: real fruit wrapped in chocolate, fruity Choco Smoothies, frozen treats and layered Fridika Cake Bars. Find your favour...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#3d8bfd` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#3d8bfd` accents.
  - **Grounded Typographic Hierarchy**: Uses `Source Sans Pro` across display (`My Frida my moment`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1320px` container bounds (`gap: 48px`, padding `2rem`) with `cubic-bezier(0.22,1,0.36,1)` easing and Lenis Smooth Scroll (`data-lenis`).

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=6218px` / doc `8501px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1320px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `2rem` lateral canvas padding with `48px` grid gap.
- **Border Radius Scale**: `0.375rem`, `0.25rem`, `0.25em`, `50%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1320px`, `gap: 48px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `2rem` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-width:1200px)`, `@media (min-width:576px)`, `@media (min-width:768px)`, `@media (min-width:992px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#b6d4fe` | `.form-range::-webkit-slider-thu... { background-color: #b6d4fe }` |
| **Interactive Accent / Highlight** | `#3d8bfd` | `.text-bg-primary-400 { background-color: #3d8bfd }` |
| **Secondary / Muted Copy** | `#020a0a` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#e7b806` | `var(--tf-divider-next)` in `:root` |
| **Variable Token (`--tf-roza`)** | `#f062a4` | `var(--tf-roza)` in `:root` |
| **Variable Token (`--tf-vijolicna`)** | `#8f5ba7` | `var(--tf-vijolicna)` in `:root` |
| **Variable Token (`--tf-zelena`)** | `#a8c03c` | `var(--tf-zelena)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--header-height` | `56px` | Layout / Spatial Grid Token |
| `--wp-adminbar-height` | `32px` | Layout / Spatial Grid Token |
| `--tf-temna` | `#020a0a` | Color / Atmospheric Token |
| `--tf-roza` | `#f062a4` | Color / Atmospheric Token |
| `--tf-rumena` | `#e7b806` | Color / Atmospheric Token |
| `--tf-vijolicna` | `#8f5ba7` | Color / Atmospheric Token |
| `--tf-zelena` | `#a8c03c` | Color / Atmospheric Token |
| `--tf-bela` | `#ffffff` | Color / Atmospheric Token |
| `--tf-pisava-osnovna` | `"Source Sans Pro", Arial, sans-serif` | Design System Custom Token |
| `--tf-pisava-rocna` | `"Glamour Palace", cursive` | Design System Custom Token |
| `--tf-pisava-navigacija` | `"Josefin Sans", Arial, sans-serif` | Layout / Spatial Grid Token |
| `--tf-okvir` | `1532px` | Dimension / Scale Token |
| `--tf-odmik-stran` | `clamp(24px, 4vw, 64px)` | Dimension / Scale Token |
| `--tf-odmik-sekcije` | `clamp(88px, 7vw, 148px)` | Dimension / Scale Token |
| `--tf-odmik-sekcije-mali` | `clamp(56px, 5vw, 96px)` | Dimension / Scale Token |
| `--tf-rob-okrogel` | `9999px` | Dimension / Scale Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Source Sans Pro`.
- **Primary Body Stack**: `Source Sans Pro`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 40px`, `line-height: 48px`, `font-weight: 900`); rule `.h1` (`line-height: 1.2`, `font-weight: 500`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 110.16px`, `line-height: 92.8649px`, `font-weight: 900`); rule `.h2` (`font-size: calc(1.325rem + 0.9vw)`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`font-size: var(--bs-body-font-size)`, `line-height: var(--bs-body-line-he...`, `font-weight: var(--bs-body...`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.22,1,0.36,1)`, `cubic-bezier(.22,1,.36,1)`, `cubic-bezier(0,0,0.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.widget_archive select`**: `transition: border-color .15s ease-in-out,box-shadow .15s ease-in-out` extracted from `myfrida-com` stylesheet.
- **Selector `.select2-selection`**: `transition: border-color .15s ease-in-out,box-shadow .15s ease-in-out` extracted from `myfrida-com` stylesheet.
- **Selector `.form-floating>label`**: `transition: opacity .1s ease-in-out,transform .1s ease-in-out` extracted from `myfrida-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.22,1,0.36,1)`)**: Governs interactive state transitions across `<header.webp>` and `<section.tf-uvod>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`) with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `8501px`, deepest scrollY reached `6218px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`.
- **Nav / Drawer Probe (`PRODUCTS`)**: Triggered visual change (pixel diff `143.727`, captured in `assets/state-nav.webp`); revealed links: Choco Fruits, Choco Smoothies, Choco Fruits Frozen, Fridika Cake Bar.
- **Hover Physics (`primary_cta` · `Choco Fruits Frozen ›`)**: `transform`: `none` -> `matrix(1, 0, 0, 1, 0, -...` (`transition-duration: 0.18s`, `timing: ease`).
- **Hover Physics (`first_card` · `Choco Fruits`)**: `opacity`: `1` -> `0` (`transition-duration: 0.25s`, `timing: ease`).
- **Interactive Control Probe (`tab` · `Mango — Milk Chocolate`)**: Triggered visual diff `5.288` (attr `false -> true`, captured in `assets/state-interactive.webp`).
- **Theme Toggle Probe**: Detected `Raspberry — Dark Chocolate` (no body background diff).
- **Route Transition Architecture**: First internal navigation (`/contact/`) measured as `MPA` in `1523ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — My Frida · Chocolate-Covered Fruit, Smooth │
│ ====================================================================== │
│ [ <header.webp> (1440x114px)          | Meet Frida · Contact us      ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.tf-hero> (w=1440px)                           | │
│ | H1: My Frida my moment                                             | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #3d8bfd                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.tf-uvod>) max-w: 1320px                    | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Whatever you call her,       |  | Choco Fruits                 | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.tf-marquee>) — Choco Smoothies             | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.wp-singular>) | https://myfrida.com/                 │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 48px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.webp>           ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.tf-hero>) — 390px Vertical Lead               | │
│ | H1: My Frida my moment                                             | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.tf-uvod>) — 1-Col Stack                   | │
│ | [ Item 1: Whatever you call her,                                 ] | │
│ | [ Item 2: Choco Fruits                                           ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.tf-marquee>) — 1-Col (Choco Smoothies)      | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.wp-singular>) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.webp> — `myfrida-com`)**:
   - Landmark `<header class="webp">` (`1440x114px`) hosting `My Frida · Chocolate-Covered Fruit, ` navigation (`Meet Frida · Contact us`), DOM attributes (`data-clou-region="header"`, `data-clou-region-label="HEADER"`, `data-clou-post-id="13"`, `data-clou-editor-url="https://myfrida.com/w..."`), and stylesheet rule `address { margin-bottom:1rem;font-style:normal;line-height:inherit }`.
2. **Hero Stage & Focal Lead (<section.tf-hero> — `My Frida my moment`)**:
   - Landmark `<section class="tf-hero">` presenting display lead `My Frida my moment` and copy excerpt *"Frida always had a way of making moments a little sweeter."* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.tf-uvod> — `Whatever you call her,`)**:
   - Landmark `<section class="tf-uvod container-fluid">` rendering section `Whatever you call her,` with copy *"Choco Fruits Frozen ›"*, asset references (`myfrida-hero-frozen-1200.webp`, `b4751355.assetcdn.net`, `www.googletagmanager.com`, `myfrida-source-sans-pro-400-latin...`), and grid rule `blockquote { margin:0 0 1rem }`.
4. **Interactive Detail & Feature Matrix (<section.tf-marquee> — `Choco Fruits`)**:
   - Landmark `<section class="tf-marquee container-fluid">` framing `Choco Fruits` and `Choco Smoothies` (*"Frida always had a way of"*) with `#b6d4fe` surface cards, `#3d8bfd` accents, and `sub { bottom:-.25em }`.
5. **Colophon & Global Directory Footer (<footer.wp-singular> — `https://myfrida.com/`)**:
   - Landmark `<footer class="wp-singular">` anchoring `My Frida · Chocolate-Covered Fru` footer links (`Meet Frida · Contact us`), copy *"making moments a little sweeter."*, and `#e7b806` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `My Frida my moment` · sticky/fixed elements: `0`
- **Step 02** (`y=850px`, `14%`): Active landmark `Whatever you call her,` · sticky/fixed elements: `0`
- **Step 03** (`y=1700px`, `27%`): Active landmark `Choco Fruits` · sticky/fixed elements: `2`
- **Step 04** (`y=2550px`, `41%`): Active landmark `Choco Fruits` · sticky/fixed elements: `3`
- **Step 05** (`y=4250px`, `68%`): Active landmark `Choco Fruits` · sticky/fixed elements: `5`
- **Step 06** (`y=5100px`, `67%`): Active landmark `Choco Fruits` · sticky/fixed elements: `5`
- **Step 07** (`y=5950px`, `78%`): Active landmark `Let nature speak for itself` · sticky/fixed elements: `0`
- **Step 08** (`y=6218px`, `82%`): Active landmark `Let nature speak for itself` · sticky/fixed elements: `0`

### Multi-Page Internal Route Map
- **About Route (`/contact/`)**: `https://myfrida.com/contact/` — H1: `Got chocolate thoughts?`, scrollHeight `3063px`, transition `MPA` (`1523ms`)
- **Other Route (`/meet-frida/`)**: `https://myfrida.com/meet-frida/` — H1: `Who is Tante Frida?`, scrollHeight `6791px`, transition `direct` (`2581ms`)
- **Other Route (`/choco-fruits/`)**: `https://myfrida.com/choco-fruits/` — H1: `Choco Fruits`, scrollHeight `7174px`, transition `direct` (`7575ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: myfrida-com (My Frida · Chocolate-Covered Fruit, Smoothies & Cake Bars)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `myfrida-com` (**My Frida · Chocolate-Covered Fruit, Smoothies & Cake Bars** — `https://myfrida.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#3d8bfd` accent).
- **Identity & Domain Context**: Discover My Frida: real fruit wrapped in chocolate, fruity Choco Smoothies, frozen treats and layered Fridika Cake Bars. Find your favour...
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#3d8bfd`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#3d8bfd` accents.
  - **Grounded Typographic Hierarchy**: Uses `Source Sans Pro` across display (`My Frida my moment`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1320px` container bounds (`gap: 48px`, padding `2rem`) with `cubic-bezier(0.22,1,0.36,1)` easing and Lenis Smooth Scroll (`data-lenis`).

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `myfrida-com` in your global stylesheet:

:root {
  /* My Frida · Chocolate-Covered Fruit, Smoothies & Cake Bars (myfrida-com) — Live-Grounded CSS Variables */
  --header-height: 56px; /* Layout / Spatial Grid Token (myfrida-com) */
  --wp-adminbar-height: 32px; /* Layout / Spatial Grid Token (myfrida-com) */
  --tf-temna: #020a0a; /* Color / Atmospheric Token (myfrida-com) */
  --tf-roza: #f062a4; /* Color / Atmospheric Token (myfrida-com) */
  --tf-rumena: #e7b806; /* Color / Atmospheric Token (myfrida-com) */
  --tf-vijolicna: #8f5ba7; /* Color / Atmospheric Token (myfrida-com) */
  --tf-zelena: #a8c03c; /* Color / Atmospheric Token (myfrida-com) */
  --tf-bela: #ffffff; /* Color / Atmospheric Token (myfrida-com) */
  --tf-pisava-osnovna: "Source Sans Pro", Arial, sans-serif; /* Design System Custom Token (myfrida-com) */
  --tf-pisava-rocna: "Glamour Palace", cursive; /* Design System Custom Token (myfrida-com) */
  --tf-pisava-navigacija: "Josefin Sans", Arial, sans-serif; /* Layout / Spatial Grid Token (myfrida-com) */
  --tf-okvir: 1532px; /* Dimension / Scale Token (myfrida-com) */
  --tf-odmik-stran: clamp(24px, 4vw, 64px); /* Dimension / Scale Token (myfrida-com) */
  --tf-odmik-sekcije: clamp(88px, 7vw, 148px); /* Dimension / Scale Token (myfrida-com) */
  --tf-odmik-sekcije-mali: clamp(56px, 5vw, 96px); /* Dimension / Scale Token (myfrida-com) */
  --tf-rob-okrogel: 9999px; /* Dimension / Scale Token (myfrida-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#b6d4fe` — grounded in `.form-range::-webkit-slider-thu... { background-color: #b6d4fe }`
- **Interactive Accent / Highlight**: `#3d8bfd` — grounded in `.text-bg-primary-400 { background-color: #3d8bfd }`
- **Secondary / Muted Copy**: `#020a0a` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#e7b806` — grounded in `var(--tf-divider-next)` in `:root`
- **Variable Token (`--tf-roza`)**: `#f062a4` — grounded in `var(--tf-roza)` in `:root`
- **Variable Token (`--tf-vijolicna`)**: `#8f5ba7` — grounded in `var(--tf-vijolicna)` in `:root`
- **Variable Token (`--tf-zelena`)**: `#a8c03c` — grounded in `var(--tf-zelena)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1320px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `2rem` lateral canvas padding with `48px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1320px`, `gap: 48px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `2rem` horizontal padding
- **Media Queries**: `@media (min-width:1200px)`, `@media (min-width:576px)`, `@media (min-width:768px)`, `@media (min-width:992px)`
- **Corner Radii**: `0.375rem`, `0.25rem`, `0.25em`, `50%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Source Sans Pro`
- **Body Font Stack**: `Source Sans Pro`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1` (`font-size: 40px`, `line-height: 48px`, `font-weight: 900`); rule `.h1` (`line-height: 1.2`, `font-weight: 500`)
- **H2 Section Rule**: live computed `h2` (`font-size: 110.16px`, `line-height: 92.8649px`, `font-weight: 900`); rule `.h2` (`font-size: calc(1.325rem + 0.9vw)`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`font-size: var(--bs-body-font-size)`, `line-height: var(--bs-body-line-he...`, `font-weight: var(--bs-body...`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `myfrida-com` (`My Frida · Chocolate-Covered Fruit, Smoothies & Cake Bars`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.webp> — `myfrida-com`)**:
   - DOM & Selectors: Landmark `<header class="webp">` (`1440x114px`) hosting `My Frida · Chocolate-Covered Fruit, ` navigation (`Meet Frida · Contact us`), DOM attributes (`data-clou-region="header"`, `data-clou-region-label="HEADER"`, `data-clou-post-id="13"`, `data-clou-editor-url="https://myfrida.com/w..."`), and stylesheet rule `address { margin-bottom:1rem;font-style:normal;line-height:inherit }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.webp> — myfrida-com)** (`myfrida-com`) adapts across `@media (min-width:1200px)`, `@media (min-width:576px)`, `@media (min-width:768px)`, `@media (min-width:992px)` with `cubic-bezier(0.22,1,0.36,1)`, `cubic-bezier(.22,1,.36,1)`, `cubic-bezier(0,0,0.2,1)` transitions and links `Meet Frida · Contact us`.
2. **Hero Stage & Focal Lead (<section.tf-hero> — `My Frida my moment`)**:
   - DOM & Selectors: Landmark `<section class="tf-hero">` presenting display lead `My Frida my moment` and copy excerpt *"Frida always had a way of making moments a little sweeter."* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#ffffff` background with `#000000` headline `My Frida my moment`.
3. **Primary Showcase & Content Grid (<section.tf-uvod> — `Whatever you call her,`)**:
   - DOM & Selectors: Landmark `<section class="tf-uvod container-fluid">` rendering section `Whatever you call her,` with copy *"Choco Fruits Frozen ›"*, asset references (`myfrida-hero-frozen-1200.webp`, `b4751355.assetcdn.net`, `www.googletagmanager.com`, `myfrida-source-sans-pro-400-latin...`), and grid rule `blockquote { margin:0 0 1rem }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.tf-uvod> — Whatever you call her,)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1320px`, `gap: 48px`) on desktop and Single-column vertical stack at `390px` viewport width with `2rem` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.tf-marquee> — `Choco Fruits`)**:
   - DOM & Selectors: Landmark `<section class="tf-marquee container-fluid">` framing `Choco Fruits` and `Choco Smoothies` (*"Frida always had a way of"*) with `#b6d4fe` surface cards, `#3d8bfd` accents, and `sub { bottom:-.25em }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.tf-marquee> — Choco Fruits)** uses `0.375rem`, `0.25rem`, `0.25em`, `50%` radii, `#3d8bfd` highlights, and assets (myfrida-hero-frozen-1200.webp, b4751355.assetcdn.net, www.googletagmanager.com).
5. **Colophon & Global Directory Footer (<footer.wp-singular> — `https://myfrida.com/`)**:
   - DOM & Selectors: Landmark `<footer class="wp-singular">` anchoring `My Frida · Chocolate-Covered Fru` footer links (`Meet Frida · Contact us`), copy *"making moments a little sweeter."*, and `#e7b806` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.wp-singular> — https://myfrida.com/)** aligns to `1320px` (non-`@media` desktop container stylesheet rule) with `2rem` lateral canvas padding with `48px` grid gap and attributes (data-clou-region="header", data-clou-region-label="HEADER", data-clou-post-id="13").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Frida always had a way of making moments a little sweeter."*
- Copy Excerpt 2: *"Choco Fruits Frozen ›"*
- Copy Excerpt 3: *"Frida always had a way of"*
- Copy Excerpt 4: *"making moments a little sweeter."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.22,1,0.36,1)`, `cubic-bezier(.22,1,.36,1)`, `cubic-bezier(0,0,0.2,1)`
- **Extracted Stylesheet Rules (`myfrida-com`)**:
- `address { margin-bottom:1rem;font-style:normal;line-height:inherit }`
- `blockquote { margin:0 0 1rem }`
- `sub { bottom:-.25em }`
- `a:hover { --bs-link-color-rgb:var(--bs-link-hover-color-rgb) }`
- `pre { display:block;margin-top:0;margin-bottom:1rem;overflow:auto;font-size:.8... }`
- **Per-Selector Transition Rules**:
- **Selector `.widget_archive select`**: `transition: border-color .15s ease-in-out,box-shadow .15s ease-in-out` extracted from `myfrida-com` stylesheet.
- **Selector `.select2-selection`**: `transition: border-color .15s ease-in-out,box-shadow .15s ease-in-out` extracted from `myfrida-com` stylesheet.
- **Selector `.form-floating>label`**: `transition: opacity .1s ease-in-out,transform .1s ease-in-out` extracted from `myfrida-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.22,1,0.36,1)`)**: Governs interactive state transitions across `<header.webp>` and `<section.tf-uvod>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`) with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`myfrida-com`)**: Orchestrate `<section.tf-hero>` (`My Frida my moment`, `40.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.22,1,0.36,1)` and spring `{ stiffness: 210, damping: 28, mass: 0.95 }`.
- **Scroll & Motion Runtime (`myfrida-com`)**: Implement `native` progression up to `8501px` across `8` chapters via Framer Motion (`motion/react`) + Lenis smooth inertia (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`myfrida-com`)**: My Frida my moment (0%) -> Whatever you call her, (14%) -> Choco Fruits (27%) -> Choco Fruits (41%) -> Choco Fruits (68%) -> Choco Fruits (67%) -> Let nature speak for itself (78%) -> Let nature speak for itself (82%).
- **Navigation Drawer / Menu State (`myfrida-com`)**: Replicate interactive menu toggle (`PRODUCTS`) with `<AnimatePresence>` and Escape-to-close keyboard handling.
- **Hover Micro-Interaction (`myfrida-com` · `primary_cta`)**: Animate `transform` with `0.18s ease` (`whileHover` / `whileTap`).
- **Hover Micro-Interaction (`myfrida-com` · `first_card`)**: Animate `opacity` with `0.25s ease` (`whileHover` / `whileTap`).
- **Multi-Page Routes (`myfrida-com`)**: Scaffold internal routes `/contact/` (about, MPA), `/meet-frida/` (other, direct), `/choco-fruits/` (other, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `myfrida-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | My Frida my moment | `0` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `14%` | Whatever you call her, | `0` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `27%` | Choco Fruits | `2` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2550px` | `41%` | Choco Fruits | `3` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `4250px` | `68%` | Choco Fruits | `5` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `5100px` | `67%` | Choco Fruits | `5` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `5950px` | `78%` | Let nature speak for itself | `0` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `6218px` | `82%` | Let nature speak for itself | `0` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | My Frida my moment | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `2565px` | `50%` | Choco Fruits | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `5131px` | `100%` | A little note about cookies. | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Interactive UI State Captures (`1440×900` WebP)
| State Type | Trigger / Observation | Visual Asset |
| :--- | :--- | :--- |
| `nav_menu` | Nav/Menu opened (`PRODUCTS`, diff `143.727`) | [state-nav.webp](assets/state-nav.webp) |
| `interactive_control` | Control `tab` (`Mango — Milk Chocolate`, diff `5.288`) | [state-interactive.webp](assets/state-interactive.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `about` | `https://myfrida.com/contact/` | Got chocolate thoughts? | `3063px` | `MPA` (`1523ms`) | [subpage-01-contact.webp](assets/subpage-01-contact.webp) |
| `2` | `other` | `https://myfrida.com/meet-frida/` | Who is Tante Frida? | `6791px` | `direct` (`2581ms`) | [subpage-02-meet-frida.webp](assets/subpage-02-meet-frida.webp) |
| `3` | `other` | `https://myfrida.com/choco-fruits/` | Choco Fruits | `7174px` | `direct` (`7575ms`) | [subpage-03-choco-fruits.webp](assets/subpage-03-choco-fruits.webp) |

