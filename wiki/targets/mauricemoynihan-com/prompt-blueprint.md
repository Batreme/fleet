---
title: "UI Prompt Blueprint: mauricemoynihan-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "mauricemoynihan-com"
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
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#efede6` / `#161511`)"
---

# UI Design System & Master Generation Blueprint: mauricemoynihan-com

> **Maurice Moynihan** (https://mauricemoynihan.com) — Advertising creative director, Melbourne. A portfolio. Some of it won things. It also has an album, which hasn’t.

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Maurice Moynihan** (`https://mauricemoynihan.com`). Advertising creative director, Melbourne. A portfolio. Some of it won things. It also has an album, which hasn’t.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#efede6` / `#161511`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#efede6` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#161511` accents.
  - **Grounded Typographic Hierarchy**: Uses `Archivo` across display (`MAURICE MOYNIHAN`) and body copy, paired with `Space Mono` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 16px`, padding `48px`) with `cubic-bezier(.35,.05,.4,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `7938px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `48px` lateral canvas padding with `16px` grid gap.
- **Border Radius Scale**: `2px`, `1px`, `50%`, `42px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 16px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `48px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (max-height:800px) and (min-width:769px)`, `@media (min-width:769px)`, `@media (max-width:768px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#efede6` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffffff` | `var(--paper)` in `:root` |
| **Interactive Accent / Highlight** | `#161511` | live computed `a` `background-color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#4c4a43` | `var(--ink-soft)` in `:root` |
| **Structural Hairline Border** | `#a3a19b` | `.about-hero h1 a { border-bottom: #a3a19b }` |
| **Variable Token (`--bone-deep`)** | `#e6e3d9` | `var(--bone-deep)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--bone` | `#EFEDE6` | Color / Atmospheric Token |
| `--bone-deep` | `#E6E3D9` | Color / Atmospheric Token |
| `--ink` | `#161511` | Typography Ink Token |
| `--ink-soft` | `#4c4a43` | Typography Ink Token |
| `--red` | `#161511` | Color / Atmospheric Token |
| `--red-deep` | `#161511` | Color / Atmospheric Token |
| `--red-lift` | `#EFEDE6` | Color / Atmospheric Token |
| `--paper` | `#FFFFFF` | Canvas / Surface Token |
| `--sans` | `"Archivo","Helvetica Neue",Helvetica,Arial,sans-serif` | Typography / Scale Token |
| `--mono` | `"Space Mono","Courier New",monospace` | Typography / Scale Token |
| `--serif` | `"Archivo","Helvetica Neue",Helvetica,Arial,sans-serif` | Typography / Scale Token |
| `--pad` | `clamp(1rem, 3.4vw, 3rem)` | Layout / Spatial Grid Token |
| `--hair` | `1.5px solid var(--ink)` | Dimension / Scale Token |
| `--card` | `clamp(7rem,13.2vw,11.5rem)` | Dimension / Scale Token |
| `--shelf-pad` | `clamp(1rem,3vh,2.4rem)` | Layout / Spatial Grid Token |
| `--shelf` | `calc(var(--card) * 1.22 + var(--shelf-pad) + var(--nav-h) + 1.6rem + 1.8vw)` | Dimension / Scale Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Archivo`.
- **Primary Body Stack**: `Archivo`.
- **Technical / Metadata Stack**: `Space Mono`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 117.36px`, `line-height: 100.93px`, `font-weight: 900`, `letter-spacing: -4.45968px`); rule `h1` (`font-size: clamp(1.9rem,5.2vw,4.4rem)`, `line-height: 1.02`, `letter-spacing: -.02em`, `font-weight: 900`).
- **Section Heading (`H2`)**: rule `h2` (`font-size: clamp(2rem,7vw,5.2rem)`, `line-height: .92`, `letter-spacing: -.02em`, `font-weight: 900`).
- **Body Copy**: live computed `body` (`font-size: 17px`, `line-height: 26.35px`, `font-weight: 400`); rule `body` (`font-size: 1.0625rem`, `line-height: 1.55`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 17px`, `line-height: 26.35px`, `font-weight: 400`); CSS variables `--mono: "Space Mono","Courier New",monospace`.

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.35,.05,.4,1)`, `cubic-bezier(.45,0,.25,1)`, `cubic-bezier(.2,.8,.3,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.skip`**: `transition: top .15s` extracted from `mauricemoynihan-com` stylesheet.
- **Selector `.nav--home`**: `transition: background .18s ease` extracted from `mauricemoynihan-com` stylesheet.
- **Selector `.nav-icon`**: `transition: transform .16s ease` extracted from `mauricemoynihan-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.35,.05,.4,1)`)**: Governs interactive state transitions across `<header.nav>` and `<section.hero:nth(2)>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `7938px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Maurice Moynihan                           │
│ ====================================================================== │
│ [ <header.nav> (1440x49px)            | Advertising · adnauseum.ai · ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.hero> (w=1440px)                              | │
│ | H1: MAURICE MOYNIHAN                                               | │
│ | Substrate: #efede6 | Ink: #000000 | Accent: #161511                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.hero:nth(2)>) max-w: 1440px                | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Maurice Moynihan             |  | is a Creative Director, Song | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.hero:nth(3)>) — Things that made peop      | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | https://mauricemoynihan.com          │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 16px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.nav>            ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.hero>) — 390px Vertical Lead                  | │
│ | H1: MAURICE MOYNIHAN                                               | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.hero:nth(2)>) — 1-Col Stack               | │
│ | [ Item 1: Maurice Moynihan                                       ] | │
│ | [ Item 2: is a Creative Director, Songwriter and Governor        ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.hero:nth(3)>) — 1-Col (Things that made p)  | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.nav> — `mauricemoynihan-com`)**:
   - Landmark `<header class="nav nav--home">` (`1440x49px`) hosting `Maurice Moynihan` navigation (`Advertising · adnauseum.ai · Music · About`), DOM attributes (`data-panel`, `data-cards="8"`, `data-nosnippet`, `data-cards="8"`), and stylesheet rule `html { scroll-behavior:smooth; }`.
2. **Hero Stage & Focal Lead (<section.hero> — `MAURICE MOYNIHAN`)**:
   - Landmark `<section class="hero">` presenting display lead `MAURICE MOYNIHAN` and copy excerpt *"is a Creative Director, Songwriter and Governor of the Central Ba"* over `#efede6` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.hero:nth(2)> — `Maurice Moynihan`)**:
   - Landmark `<section class="hero">` rendering section `Maurice Moynihan` with copy *"is a Creative Director, Songwriter and Governor of the Central Ba"*, asset references (`fonts.googleapis.com`, `fonts.gstatic.com`, `css2`, `style.css`), and grid rule `.skip:focus { top:.8rem; }`.
4. **Interactive Detail & Feature Matrix (<section.hero:nth(3)> — `is a Creative Director, Songwriter`)**:
   - Landmark `<section class="hero">` framing `is a Creative Director, Songwriter and Governor ` and `Things that made people buy other things.` (*"Things that made people buy other things."*) with `#ffffff` surface cards, `#161511` accents, and `.m--soft { color:var(--ink-soft); }`.
5. **Colophon & Global Directory Footer (<footer.footer> — `https://mauricemoynihan.com`)**:
   - Landmark `<footer class="footer">` anchoring `Maurice Moynihan` footer links (`Advertising · adnauseum.ai · Music · About`), copy *"It's not stealing if they put it in an award annual."*, and `#a3a19b` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `MAURICE MOYNIHAN` · sticky/fixed elements: `2`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: mauricemoynihan-com (Maurice Moynihan)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `mauricemoynihan-com` (**Maurice Moynihan** — `https://mauricemoynihan.com`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#efede6` / `#161511`).
- **Identity & Domain Context**: Advertising creative director, Melbourne. A portfolio. Some of it won things. It also has an album, which hasn’t.
- **Primary Substrate**: `#efede6` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#161511`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#efede6` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#161511` accents.
  - **Grounded Typographic Hierarchy**: Uses `Archivo` across display (`MAURICE MOYNIHAN`) and body copy, paired with `Space Mono` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 16px`, padding `48px`) with `cubic-bezier(.35,.05,.4,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `mauricemoynihan-com` in your global stylesheet:

:root {
  /* Maurice Moynihan (mauricemoynihan-com) — Live-Grounded CSS Variables */
  --bone: #EFEDE6; /* Color / Atmospheric Token (mauricemoynihan-com) */
  --bone-deep: #E6E3D9; /* Color / Atmospheric Token (mauricemoynihan-com) */
  --ink: #161511; /* Typography Ink Token (mauricemoynihan-com) */
  --ink-soft: #4c4a43; /* Typography Ink Token (mauricemoynihan-com) */
  --red: #161511; /* Color / Atmospheric Token (mauricemoynihan-com) */
  --red-deep: #161511; /* Color / Atmospheric Token (mauricemoynihan-com) */
  --red-lift: #EFEDE6; /* Color / Atmospheric Token (mauricemoynihan-com) */
  --paper: #FFFFFF; /* Canvas / Surface Token (mauricemoynihan-com) */
  --sans: "Archivo","Helvetica Neue",Helvetica,Arial,sans-serif; /* Typography / Scale Token (mauricemoynihan-com) */
  --mono: "Space Mono","Courier New",monospace; /* Typography / Scale Token (mauricemoynihan-com) */
  --serif: "Archivo","Helvetica Neue",Helvetica,Arial,sans-serif; /* Typography / Scale Token (mauricemoynihan-com) */
  --pad: clamp(1rem, 3.4vw, 3rem); /* Layout / Spatial Grid Token (mauricemoynihan-com) */
  --hair: 1.5px solid var(--ink); /* Dimension / Scale Token (mauricemoynihan-com) */
  --card: clamp(7rem,13.2vw,11.5rem); /* Dimension / Scale Token (mauricemoynihan-com) */
  --shelf-pad: clamp(1rem,3vh,2.4rem); /* Layout / Spatial Grid Token (mauricemoynihan-com) */
  --shelf: calc(var(--card) * 1.22 + var(--shelf-pad) + var(--nav-h) + 1.6rem + 1.8vw); /* Dimension / Scale Token (mauricemoynihan-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#efede6` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#ffffff` — grounded in `var(--paper)` in `:root`
- **Interactive Accent / Highlight**: `#161511` — grounded in live computed `a` `background-color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#4c4a43` — grounded in `var(--ink-soft)` in `:root`
- **Structural Hairline Border**: `#a3a19b` — grounded in `.about-hero h1 a { border-bottom: #a3a19b }`
- **Variable Token (`--bone-deep`)**: `#e6e3d9` — grounded in `var(--bone-deep)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `48px` lateral canvas padding with `16px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 16px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `48px` horizontal padding
- **Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (max-height:800px) and (min-width:769px)`, `@media (min-width:769px)`, `@media (max-width:768px)`
- **Corner Radii**: `2px`, `1px`, `50%`, `42px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Archivo`
- **Body Font Stack**: `Archivo`
- **Monospace / Technical Font Stack**: `Space Mono`
- **H1 Display Rule**: live computed `h1` (`font-size: 117.36px`, `line-height: 100.93px`, `font-weight: 900`, `letter-spacing: -4.45968px`); rule `h1` (`font-size: clamp(1.9rem,5.2vw,4.4rem)`, `line-height: 1.02`, `letter-spacing: -.02em`, `font-weight: 900`)
- **H2 Section Rule**: rule `h2` (`font-size: clamp(2rem,7vw,5.2rem)`, `line-height: .92`, `letter-spacing: -.02em`, `font-weight: 900`)
- **Body Copy Rule**: live computed `body` (`font-size: 17px`, `line-height: 26.35px`, `font-weight: 400`); rule `body` (`font-size: 1.0625rem`, `line-height: 1.55`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 17px`, `line-height: 26.35px`, `font-weight: 400`); CSS variables `--mono: "Space Mono","Courier New",monospace`

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `mauricemoynihan-com` (`Maurice Moynihan`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.nav> — `mauricemoynihan-com`)**:
   - DOM & Selectors: Landmark `<header class="nav nav--home">` (`1440x49px`) hosting `Maurice Moynihan` navigation (`Advertising · adnauseum.ai · Music · About`), DOM attributes (`data-panel`, `data-cards="8"`, `data-nosnippet`, `data-cards="8"`), and stylesheet rule `html { scroll-behavior:smooth; }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.nav> — mauricemoynihan-com)** (`mauricemoynihan-com`) adapts across `@media (prefers-reduced-motion:reduce)`, `@media (max-height:800px) and (min-width:769px)`, `@media (min-width:769px)`, `@media (max-width:768px)` with `cubic-bezier(.35,.05,.4,1)`, `cubic-bezier(.45,0,.25,1)`, `cubic-bezier(.2,.8,.3,1)` transitions and links `Advertising · adnauseum.ai · Music · About`.
2. **Hero Stage & Focal Lead (<section.hero> — `MAURICE MOYNIHAN`)**:
   - DOM & Selectors: Landmark `<section class="hero">` presenting display lead `MAURICE MOYNIHAN` and copy excerpt *"is a Creative Director, Songwriter and Governor of the Central Ba"* over `#efede6` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×2616px` mobile) sets `#efede6` background with `#000000` headline `MAURICE MOYNIHAN`.
3. **Primary Showcase & Content Grid (<section.hero:nth(2)> — `Maurice Moynihan`)**:
   - DOM & Selectors: Landmark `<section class="hero">` rendering section `Maurice Moynihan` with copy *"is a Creative Director, Songwriter and Governor of the Central Ba"*, asset references (`fonts.googleapis.com`, `fonts.gstatic.com`, `css2`, `style.css`), and grid rule `.skip:focus { top:.8rem; }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.hero:nth(2)> — Maurice Moynihan)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 16px`) on desktop and Single-column vertical stack at `390px` viewport width with `48px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.hero:nth(3)> — `is a Creative Director, Songwriter`)**:
   - DOM & Selectors: Landmark `<section class="hero">` framing `is a Creative Director, Songwriter and Governor ` and `Things that made people buy other things.` (*"Things that made people buy other things."*) with `#ffffff` surface cards, `#161511` accents, and `.m--soft { color:var(--ink-soft); }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.hero:nth(3)> — is a Creative Director, Songwriter)** uses `2px`, `1px`, `50%`, `42px` radii, `#161511` highlights, and assets (fonts.googleapis.com, fonts.gstatic.com, css2).
5. **Colophon & Global Directory Footer (<footer.footer> — `https://mauricemoynihan.com`)**:
   - DOM & Selectors: Landmark `<footer class="footer">` anchoring `Maurice Moynihan` footer links (`Advertising · adnauseum.ai · Music · About`), copy *"It's not stealing if they put it in an award annual."*, and `#a3a19b` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.footer> — https://mauricemoynihan.com)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `48px` lateral canvas padding with `16px` grid gap and attributes (data-panel, data-cards="8", data-nosnippet).

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"is a Creative Director, Songwriter and Governor of the Central Bank of Ireland."*
- Copy Excerpt 2: *"is a Creative Director, Songwriter and Governor of the Central Bank of Ireland ."*
- Copy Excerpt 3: *"Things that made people buy other things."*
- Copy Excerpt 4: *"It's not stealing if they put it in an award annual."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.35,.05,.4,1)`, `cubic-bezier(.45,0,.25,1)`, `cubic-bezier(.2,.8,.3,1)`
- **Extracted Stylesheet Rules (`mauricemoynihan-com`)**:
- `html { scroll-behavior:smooth; }`
- `.skip:focus { top:.8rem; }`
- `.m--soft { color:var(--ink-soft); }`
- `.nav__name:hover { color:var(--red-deep); }`
- `.mark { height:5.96rem;width:10.26rem;margin:-.48rem;display:block; }`
- **Per-Selector Transition Rules**:
- **Selector `.skip`**: `transition: top .15s` extracted from `mauricemoynihan-com` stylesheet.
- **Selector `.nav--home`**: `transition: background .18s ease` extracted from `mauricemoynihan-com` stylesheet.
- **Selector `.nav-icon`**: `transition: transform .16s ease` extracted from `mauricemoynihan-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.35,.05,.4,1)`)**: Governs interactive state transitions across `<header.nav>` and `<section.hero:nth(2)>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`mauricemoynihan-com`)**: Orchestrate `<section.hero>` (`MAURICE MOYNIHAN`, `117.4px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.35,.05,.4,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`mauricemoynihan-com`)**: Implement `native` progression up to `7938px` across `1` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`mauricemoynihan-com`)**: MAURICE MOYNIHAN (0%).
- **Hover & State Micro-Physics (`mauricemoynihan-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.hero>` and `<section.hero:nth(2)>` with `cubic-bezier(.35,.05,.4,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `mauricemoynihan-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | MAURICE MOYNIHAN | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | MAURICE MOYNIHAN | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `2003px` | `50%` | Section @ 50% | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `4006px` | `100%` | Footer / Bottom | [mobile-step-03.webp](assets/mobile-step-03.webp) |

