---
title: "UI Prompt Blueprint: delice-ca"
date: 2026-12-27
captured_at: 2026-12-27
target: "delice-ca"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 1
subpages_crawled: 0
http_status: 200
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#f8efdc` / `#de2b2b`)"
---

# UI Design System & Master Generation Blueprint: delice-ca

> **Accueil - Délice** (https://delice.ca/) — Pizza Délice depuis 1970 Au cœur de Lévis, alliant chaleur, grandeur et convivialité dans une ambiance vibrante et accueillante.

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Accueil - Délice** (`https://delice.ca/`). Pizza Délice depuis 1970 Au cœur de Lévis, alliant chaleur, grandeur et convivialité dans une ambiance vibrante et accueillante.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#f8efdc` / `#de2b2b`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f8efdc` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#de2b2b` accents.
  - **Grounded Typographic Hierarchy**: Uses `Filson Soft` across display (`PIZZA DÉLICE DEPUIS 1970 Au cœur de `) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `120rem` container bounds (`gap: 32px`, padding `3px`) with `cubic-bezier(.4,0,.2,1)` easing and Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `14331px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `120rem` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `3px` lateral canvas padding with `32px` grid gap.
- **Border Radius Scale**: `50%`, `2px`, `4px`, `8px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 120rem`, `gap: 32px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `3px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-width:480px)`, `@media (min-width:768px)`, `@media (max-width:767px)`, `@media (min-width:1024px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f8efdc` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#00b2ff` | `.plyr--audio .plyr__control:foc... { background: #00b2ff }` |
| **Interactive Accent / Highlight** | `#de2b2b` | live computed `button` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#273e2a` | `var(--secondary-700)` in `:root` |
| **Structural Hairline Border** | `#d3d3d3` | `.rc-anchor-light.rc-anchor-normal { border: #d3d3d3 }` |
| **Variable Token (`--primary-300`)** | `#f5dbca` | `var(--primary-300)` in `:root` |
| **Variable Token (`--on-primary-300-alt`)** | `#7c2627` | `var(--on-primary-300-alt)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--header-banner-height` | `2.75rem` | Layout / Spatial Grid Token |
| `--header-inner-height` | `clamp(64px, 47.0986px + 4.50704vw, 7rem)` | Layout / Spatial Grid Token |
| `--header-height` | `calc(var(--header-banner-height) + var(--header-inner-height))` | Layout / Spatial Grid Token |
| `--menu-banner-height` | `2.5rem` | Layout / Spatial Grid Token |
| `--menu-nav-height` | `6rem` | Layout / Spatial Grid Token |
| `--promotion-media-size` | `min(34rem, 55vh)` | Layout / Spatial Grid Token |
| `--section-spacing-top-default` | `clamp(64px, 41.4648px + 6.00939vw, 8rem)` | Layout / Spatial Grid Token |
| `--section-spacing-bottom-default` | `clamp(64px, 41.4648px + 6.00939vw, 8rem)` | Layout / Spatial Grid Token |
| `--section-spacing-top-compact` | `clamp(64px, 64px + 0vw, 4rem)` | Layout / Spatial Grid Token |
| `--section-spacing-bottom-compact` | `clamp(64px, 64px + 0vw, 4rem)` | Layout / Spatial Grid Token |
| `--container-spacing-md` | `clamp(32px, 20.7324px + 3.0047vw, 4rem)` | Layout / Spatial Grid Token |
| `--primary-300` | `#f5dbca` | Brand / Palette Token |
| `--primary-300-rgb` | `245, 219, 202` | Brand / Palette Token |
| `--on-primary-300` | `#de2b2b` | Brand / Palette Token |
| `--on-primary-300-rgb` | `222, 43, 43` | Brand / Palette Token |
| `--on-primary-300-alt` | `#7c2627` | Brand / Palette Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Filson Soft`.
- **Primary Body Stack**: `Filson Soft`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 64px`, `line-height: 1.08`, `font-weight: 600`); rule `)h1` (`font-size: max(40px,min(25.9155px + 3.75...`, `line-height: 1`, `letter-spacing: 0`, `font-weight: 600`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 64px`, `line-height: 64px`, `font-weight: 600`); rule `)h2` (`font-size: max(40px,min(31.5493px + 2.25...`, `line-height: 1`, `letter-spacing: 0`, `font-weight: 600`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`font-size: max(16px,min(16px,1rem))`, `line-height: 1.5`, `letter-spacing: 0`, `font-weight: 400`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.23,1,.32,1)`, `cubic-bezier(.215,.61,.355,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.plyr`**: `transition: box-shadow .3s` extracted from `delice-ca` stylesheet.
- **Selector `.plyr__captions`**: `transition: transform .4s ease-in-out` extracted from `delice-ca` stylesheet.
- **Selector `.plyr__control`**: `transition: all .1s ease-in-out` extracted from `delice-ca` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.2,1)`)**: Governs interactive state transitions across `<header.c-header>` and `<section.o-section>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `14331px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Accueil - Délice                           │
│ ====================================================================== │
│ [ <header.c-header> (1440x156px)      | Les menus · Le restaurant    ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.c-hero> (w=1440px)                            | │
│ | H1: PIZZA DÉLICE DEPUIS 1970 Au cœur de Lévis, allian...           | │
│ | Substrate: #f8efdc | Ink: #000000 | Accent: #de2b2b                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.o-section>) max-w: 120rem                  | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Pizza Délice depuis 1970 Au  |  | Un choix pour tous les goûts | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.o-section:nth(2)>) — Plaisirs du jour      | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.c-footer>   ) | https://delice.ca/                   │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 32px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.c-header>       ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.c-hero>) — 390px Vertical Lead                | │
│ | H1: PIZZA DÉLICE DEPUIS 1970 Au cœur de Lévis, allian...           | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.o-section>) — 1-Col Stack                 | │
│ | [ Item 1: Pizza Délice depuis 1970 Au cœur de Lévis, allian...   ] | │
│ | [ Item 2: Un choix pour tous les goûts                           ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.o-section:nth(2) — 1-Col (Plaisirs du jour) | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.c-footer>   ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.c-header> — `delice-ca`)**:
   - Landmark `<header class="c-header">` (`1440x156px`) hosting `Accueil - Délice` navigation (`Les menus · Le restaurant`), DOM attributes (`data-module-swup="m1"`, `data-module-scroll="m2"`, `data-module-effects="m3"`, `data-module-dev-utils="m4"`), and stylesheet rule `.flickity-enabled { position:relative }`.
2. **Hero Stage & Focal Lead (<section.c-hero> — `PIZZA DÉLICE DEPUIS 1970 Au cœur d`)**:
   - Landmark `<section class="c-hero">` presenting display lead `PIZZA DÉLICE DEPUIS 1970 Au cœur de Lévis, allian...` and copy excerpt *"Au cœur de Lévis, alliant chaleur, grandeur et convivialité dans "* over `#f8efdc` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.o-section> — `Pizza Délice depuis 1970 Au cœur d`)**:
   - Landmark `<section class="o-section u-relative">` rendering section `Pizza Délice depuis 1970 Au cœur de Lévis, allian...` with copy *"Des saveurs du monde, des ingrédients frais, et des plats pensés "*, asset references (`www.googletagmanager.com`, `mainCss.css`, `full-scaled.jpg`, `mask-scaled.png`), and grid rule `.flickity-viewport { touch-action:pan-y;height:100%;position:relative;overflow:hidden }`.
4. **Interactive Detail & Feature Matrix (<section.o-section:nth(2)> — `Un choix pour tous les goûts`)**:
   - Landmark `<section class="o-section">` framing `Un choix pour tous les goûts` and `Plaisirs du jour` (*"Vos fins d’après-midi, rehaussées."*) with `#00b2ff` surface cards, `#de2b2b` accents, and `.flickity-rtl .flickity-slider { left:unset;right:0 }`.
5. **Colophon & Global Directory Footer (<footer.c-footer> — `https://delice.ca/`)**:
   - Landmark `<footer class="c-footer">` anchoring `Accueil - Délice` footer links (`Les menus · Le restaurant`), copy *"Tous les jours de 14 h à 18 h."*, and `#d3d3d3` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `PIZZA DÉLICE DEPUIS 1970 Au cœur de Lévis, allian...` · sticky/fixed elements: `3`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: delice-ca (Accueil - Délice)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `delice-ca` (**Accueil - Délice** — `https://delice.ca/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#f8efdc` / `#de2b2b`).
- **Identity & Domain Context**: Pizza Délice depuis 1970 Au cœur de Lévis, alliant chaleur, grandeur et convivialité dans une ambiance vibrante et accueillante.
- **Primary Substrate**: `#f8efdc` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#de2b2b`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f8efdc` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#de2b2b` accents.
  - **Grounded Typographic Hierarchy**: Uses `Filson Soft` across display (`PIZZA DÉLICE DEPUIS 1970 Au cœur de `) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `120rem` container bounds (`gap: 32px`, padding `3px`) with `cubic-bezier(.4,0,.2,1)` easing and Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `delice-ca` in your global stylesheet:

:root {
  /* Accueil - Délice (delice-ca) — Live-Grounded CSS Variables */
  --header-banner-height: 2.75rem; /* Layout / Spatial Grid Token (delice-ca) */
  --header-inner-height: clamp(64px, 47.0986px + 4.50704vw, 7rem); /* Layout / Spatial Grid Token (delice-ca) */
  --header-height: calc(var(--header-banner-height) + var(--header-inner-height)); /* Layout / Spatial Grid Token (delice-ca) */
  --menu-banner-height: 2.5rem; /* Layout / Spatial Grid Token (delice-ca) */
  --menu-nav-height: 6rem; /* Layout / Spatial Grid Token (delice-ca) */
  --promotion-media-size: min(34rem, 55vh); /* Layout / Spatial Grid Token (delice-ca) */
  --section-spacing-top-default: clamp(64px, 41.4648px + 6.00939vw, 8rem); /* Layout / Spatial Grid Token (delice-ca) */
  --section-spacing-bottom-default: clamp(64px, 41.4648px + 6.00939vw, 8rem); /* Layout / Spatial Grid Token (delice-ca) */
  --section-spacing-top-compact: clamp(64px, 64px + 0vw, 4rem); /* Layout / Spatial Grid Token (delice-ca) */
  --section-spacing-bottom-compact: clamp(64px, 64px + 0vw, 4rem); /* Layout / Spatial Grid Token (delice-ca) */
  --container-spacing-md: clamp(32px, 20.7324px + 3.0047vw, 4rem); /* Layout / Spatial Grid Token (delice-ca) */
  --primary-300: #f5dbca; /* Brand / Palette Token (delice-ca) */
  --primary-300-rgb: 245, 219, 202; /* Brand / Palette Token (delice-ca) */
  --on-primary-300: #de2b2b; /* Brand / Palette Token (delice-ca) */
  --on-primary-300-rgb: 222, 43, 43; /* Brand / Palette Token (delice-ca) */
  --on-primary-300-alt: #7c2627; /* Brand / Palette Token (delice-ca) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#f8efdc` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#00b2ff` — grounded in `.plyr--audio .plyr__control:foc... { background: #00b2ff }`
- **Interactive Accent / Highlight**: `#de2b2b` — grounded in live computed `button` `color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#273e2a` — grounded in `var(--secondary-700)` in `:root`
- **Structural Hairline Border**: `#d3d3d3` — grounded in `.rc-anchor-light.rc-anchor-normal { border: #d3d3d3 }`
- **Variable Token (`--primary-300`)**: `#f5dbca` — grounded in `var(--primary-300)` in `:root`
- **Variable Token (`--on-primary-300-alt`)**: `#7c2627` — grounded in `var(--on-primary-300-alt)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `120rem` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `3px` lateral canvas padding with `32px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 120rem`, `gap: 32px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `3px` horizontal padding
- **Media Queries**: `@media (min-width:480px)`, `@media (min-width:768px)`, `@media (max-width:767px)`, `@media (min-width:1024px)`
- **Corner Radii**: `50%`, `2px`, `4px`, `8px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Filson Soft`
- **Body Font Stack**: `Filson Soft`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 64px`, `line-height: 1.08`, `font-weight: 600`); rule `)h1` (`font-size: max(40px,min(25.9155px + 3.75...`, `line-height: 1`, `letter-spacing: 0`, `font-weight: 600`)
- **H2 Section Rule**: live computed `h2` (`font-size: 64px`, `line-height: 64px`, `font-weight: 600`); rule `)h2` (`font-size: max(40px,min(31.5493px + 2.25...`, `line-height: 1`, `letter-spacing: 0`, `font-weight: 600`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`font-size: max(16px,min(16px,1rem))`, `line-height: 1.5`, `letter-spacing: 0`, `font-weight: 400`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `delice-ca` (`Accueil - Délice`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.c-header> — `delice-ca`)**:
   - DOM & Selectors: Landmark `<header class="c-header">` (`1440x156px`) hosting `Accueil - Délice` navigation (`Les menus · Le restaurant`), DOM attributes (`data-module-swup="m1"`, `data-module-scroll="m2"`, `data-module-effects="m3"`, `data-module-dev-utils="m4"`), and stylesheet rule `.flickity-enabled { position:relative }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.c-header> — delice-ca)** (`delice-ca`) adapts across `@media (min-width:480px)`, `@media (min-width:768px)`, `@media (max-width:767px)`, `@media (min-width:1024px)` with `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.23,1,.32,1)`, `cubic-bezier(.215,.61,.355,1)` transitions and links `Les menus · Le restaurant`.
2. **Hero Stage & Focal Lead (<section.c-hero> — `PIZZA DÉLICE DEPUIS 1970 Au cœur d`)**:
   - DOM & Selectors: Landmark `<section class="c-hero">` presenting display lead `PIZZA DÉLICE DEPUIS 1970 Au cœur de Lévis, allian...` and copy excerpt *"Au cœur de Lévis, alliant chaleur, grandeur et convivialité dans "* over `#f8efdc` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×2616px` mobile) sets `#f8efdc` background with `#000000` headline `PIZZA DÉLICE DEPUIS 1970 Au cœur de Lévis, allian...`.
3. **Primary Showcase & Content Grid (<section.o-section> — `Pizza Délice depuis 1970 Au cœur d`)**:
   - DOM & Selectors: Landmark `<section class="o-section u-relative">` rendering section `Pizza Délice depuis 1970 Au cœur de Lévis, allian...` with copy *"Des saveurs du monde, des ingrédients frais, et des plats pensés "*, asset references (`www.googletagmanager.com`, `mainCss.css`, `full-scaled.jpg`, `mask-scaled.png`), and grid rule `.flickity-viewport { touch-action:pan-y;height:100%;position:relative;overflow:hidden }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.o-section> — Pizza Délice depuis 1970 Au cœur d)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 120rem`, `gap: 32px`) on desktop and Single-column vertical stack at `390px` viewport width with `3px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.o-section:nth(2)> — `Un choix pour tous les goûts`)**:
   - DOM & Selectors: Landmark `<section class="o-section">` framing `Un choix pour tous les goûts` and `Plaisirs du jour` (*"Vos fins d’après-midi, rehaussées."*) with `#00b2ff` surface cards, `#de2b2b` accents, and `.flickity-rtl .flickity-slider { left:unset;right:0 }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.o-section:nth(2)> — Un choix pour tous les goûts)** uses `50%`, `2px`, `4px`, `8px` radii, `#de2b2b` highlights, and assets (www.googletagmanager.com, mainCss.css, full-scaled.jpg).
5. **Colophon & Global Directory Footer (<footer.c-footer> — `https://delice.ca/`)**:
   - DOM & Selectors: Landmark `<footer class="c-footer">` anchoring `Accueil - Délice` footer links (`Les menus · Le restaurant`), copy *"Tous les jours de 14 h à 18 h."*, and `#d3d3d3` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.c-footer> — https://delice.ca/)** aligns to `120rem` (non-`@media` desktop container stylesheet rule) with `3px` lateral canvas padding with `32px` grid gap and attributes (data-module-swup="m1", data-module-scroll="m2", data-module-effects="m3").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Au cœur de Lévis, alliant chaleur, grandeur et convivialité dans une ambiance vibr..."*
- Copy Excerpt 2: *"Des saveurs du monde, des ingrédients frais, et des plats pensés pour vous régaler..."*
- Copy Excerpt 3: *"Vos fins d’après-midi, rehaussées."*
- Copy Excerpt 4: *"Tous les jours de 14 h à 18 h."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.23,1,.32,1)`, `cubic-bezier(.215,.61,.355,1)`
- **Extracted Stylesheet Rules (`delice-ca`)**:
- `.flickity-enabled { position:relative }`
- `.flickity-viewport { touch-action:pan-y;height:100%;position:relative;overflow:hidden }`
- `.flickity-rtl .flickity-slider { left:unset;right:0 }`
- `.flickity-cell { position:absolute;left:0 }`
- `.flickity-button { color:333;background:rgba(255,255,255,.75);border:none;position:absolute }`
- **Per-Selector Transition Rules**:
- **Selector `.plyr`**: `transition: box-shadow .3s` extracted from `delice-ca` stylesheet.
- **Selector `.plyr__captions`**: `transition: transform .4s ease-in-out` extracted from `delice-ca` stylesheet.
- **Selector `.plyr__control`**: `transition: all .1s ease-in-out` extracted from `delice-ca` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.2,1)`)**: Governs interactive state transitions across `<header.c-header>` and `<section.o-section>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`delice-ca`)**: Orchestrate `<section.c-hero>` (`PIZZA DÉLICE DEPUIS 1970 Au cœur...`, `64.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.4,0,.2,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`delice-ca`)**: Implement `native` progression up to `14331px` across `1` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD + Lenis (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`delice-ca`)**: PIZZA DÉLICE DEPUIS 1970 Au... (0%).
- **Hover & State Micro-Physics (`delice-ca`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.c-hero>` and `<section.o-section>` with `cubic-bezier(.4,0,.2,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `delice-ca`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | PIZZA DÉLICE DEPUIS 1970 Au cœur de Lévis, al... | `3` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | On engage | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `5593px` | `50%` | On engage | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `11187px` | `100%` | On engage | [mobile-step-03.webp](assets/mobile-step-03.webp) |

