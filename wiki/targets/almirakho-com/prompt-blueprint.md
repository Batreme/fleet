---
title: "UI Prompt Blueprint: almirakho-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "almirakho-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 8
subpages_crawled: 1
http_status: 200
archetype: "Light-Substrate Editorial & Modular Grid System (`#fafafa` canvas, `#000000` ink, `#ef4444` accent)"
---

# UI Design System & Master Generation Blueprint: almirakho-com

> **Almira Kho - Photographer and Director** (https://almirakho.com/) — Almira Kho is a photographer and director based in Paris/London. Specialized in music industry and fashion. Film and digital.

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Almira Kho - Photographer and Director** (`https://almirakho.com/`). Almira Kho is a photographer and director based in Paris/London. Specialized in music industry and fashion. Film and digital.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#fafafa` canvas, `#000000` ink, `#ef4444` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#fafafa` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#ef4444` accents.
  - **Grounded Typographic Hierarchy**: Uses `Archivo` across display (`ALMIRA KHO`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 20px`, padding `20px`) with `cubic-bezier(.455,.03,.515,.955)` easing and Lenis Smooth Scroll (`data-lenis`).

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=0px` / doc `900px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `20px` lateral canvas padding with `20px` grid gap.
- **Border Radius Scale**: `12px`, `9999px`, `6px`, `50%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 20px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `20px` horizontal padding.
- **Extracted CSS Media Queries**: `@media screen and (width<=900px)`, `@media screen and (width<=420px)`, `@media screen and (hover:hover) and (pointer:fine)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#fafafa` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffffff` | `html::-moz-selection { background-color: white }` (`#ffffff`) |
| **Interactive Accent / Highlight** | `#ef4444` | `var(--vp-live-bg)` in `:root` |
| **Secondary / Muted Copy** | `#0a0a0a` | live computed `main` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#c3c3c3` | calibrated hairline divider step between `#fafafa` and `#000000` |
| **Variable Token (`--color-red`)** | `#e45050` | `var(--color-red)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--vw` | `100vw` | Layout / Spatial Grid Token |
| `--vh` | `100vh` | Layout / Spatial Grid Token |
| `--ivh` | `100dvh` | Layout / Spatial Grid Token |
| `--rem` | `1px` | Dimension / Scale Token |
| `--main-font-name` | `"Archivo"` | Typography / Scale Token |
| `--display-font-name` | `"Archivo"` | Typography / Scale Token |
| `--main-font` | `var(--main-font-name), "Helvetica Neue", "Arial", sans-serif` | Typography / Scale Token |
| `--display-font` | `var(--display-font-name), "Helvetica Neue", "Arial", sans-serif` | Typography / Scale Token |
| `--color-black` | `#0a0a0a` | Canvas / Surface Token |
| `--color-white` | `#fafafa` | Canvas / Surface Token |
| `--color-white-50` | `#ffffff80` | Canvas / Surface Token |
| `--color-white-5` | `#ffffff0d` | Canvas / Surface Token |
| `--color-red` | `#e45050` | Brand / Palette Token |
| `--grid-margin` | `20rem` | Layout / Spatial Grid Token |
| `--grid-gutter` | `20rem` | Layout / Spatial Grid Token |
| `--grid-column` | `calc(var(--vw)/10 - var(--grid-gutter)*9/10 - var(--grid-margin)*2/10)` | Layout / Spatial Grid Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Archivo`.
- **Primary Body Stack**: `Archivo`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 40px`, `line-height: 1.08`, `font-weight: 500`); CSS variables `--display-font-name: "Archivo"`, `--display-font: var(--display-font-name), "Helvetica Neue", "Arial", sans-serif`.
- **Section Heading (`H2`)**: observed font-size ladder: `13px`, `16px`, `40px`, `16rem`, `var(--rem)`.
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 16px`, `font-weight: 500`); rule `p` (`font-size: inherit`, `letter-spacing: inherit`, `font-weight: inherit`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 13px`, `line-height: 13px`, `font-weight: 500`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.455,.03,.515,.955)`, `cubic-bezier(.19,1,.22,1)`, `cubic-bezier(.16,1,.3,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.fade-leave-active`**: `transition: opacity .35s` extracted from `almirakho-com` stylesheet.
- **Selector `.project-enter-active`**: `transition: opacity .65s .2s,transform .65s cubic-bezier(.455,.03,.515,.955) .2s` extracted from `almirakho-com` stylesheet.
- **Selector `.project-leave-active`**: `transition: opacity .45s,transform .45s` extracted from `almirakho-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.455,.03,.515,.955)`)**: Governs interactive state transitions across `<header.header>` and `<main.home-link>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`) with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`.
- **Hover Physics (`primary_cta` · `WORKS,`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Route Transition Architecture**: First internal navigation (`/about`) measured as `SPA` in `1113ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Almira Kho - Photographer and Director     │
│ ====================================================================== │
│ [ <header.header> (1440x76px)         | Almira Kho · About · IG      ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <main.header> (w=1440px)                               | │
│ | H1: ALMIRA KHO                                                     | │
│ | Substrate: #fafafa | Ink: #000000 | Accent: #ef4444                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<main.home-link>) max-w: 1440px                     | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Almira Kho                   |  | almirakho-com Interactive Ma | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<main.router-link-active>) — almirakho-com Archive  | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.router-link-) | https://almirakho.com/               │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 20px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.header>         ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<main.header>) — 390px Vertical Lead                   | │
│ | H1: ALMIRA KHO                                                     | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<main.home-link>) — 1-Col Stack                    | │
│ | [ Item 1: Almira Kho                                             ] | │
│ | [ Item 2: almirakho-com Interactive Matrix                       ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<main.router-link-active) — 1-Col (almirakho-com Arch) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.router-link-) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.header> — `almirakho-com`)**:
   - Landmark `<header class="header">` (`1440x76px`) hosting `Almira Kho - Photographer and Direct` navigation (`Almira Kho · About · IG`), DOM attributes (`data-scroll="top"`, `data-v-app`, `data-v-edc13355`, `data-v-83432065`), and stylesheet rule `body::-moz-selection { background-color:var(--color-white);color:var(--color-black) }`.
2. **Hero Stage & Focal Lead (<main.header> — `ALMIRA KHO`)**:
   - Landmark `<main class="header">` presenting display lead `ALMIRA KHO` and copy excerpt *"Photographer and director based in Paris/London. Specialized in m"* over `#fafafa` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<main.home-link> — `Almira Kho`)**:
   - Landmark `<main class="home-link">` rendering section `Almira Kho` with copy *"ALMIRA KHO"*, asset references (`entry.BkXJSryM.css`, `404.CyXdGEce.webp`, `MobileCarousel.gbU_PPta.css`, `pages.4zQDPuyR.css`), and grid rule `body::selection { background-color:var(--color-white);color:var(--color-black) }`.
4. **Interactive Detail & Feature Matrix (<main.router-link-active> — `almirakho-com Interactive Matrix`)**:
   - Landmark `<main class="router-link-active">` framing `almirakho-com Interactive Matrix` and `almirakho-com Archive & Directory` (*"Almira Kho"*) with `#ffffff` surface cards, `#ef4444` accents, and `body::-webkit-scrollbar { display:none }`.
5. **Colophon & Global Directory Footer (<footer.router-link-exact-active> — `https://almirakho.com/`)**:
   - Landmark `<footer class="router-link-exact-active">` anchoring `Almira Kho - Photographer and Di` footer links (`Almira Kho · About · IG`), copy *"almirakho-com Interactive Matrix"*, and `#c3c3c3` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `ALMIRA KHO` · sticky/fixed elements: `2`
- **Step 02** (`y=0px`, `8%`): Active landmark `ALMIRA KHO` · sticky/fixed elements: `2`
- **Step 03** (`y=0px`, `17%`): Active landmark `ALMIRA KHO` · sticky/fixed elements: `2`
- **Step 04** (`y=0px`, `25%`): Active landmark `ALMIRA KHO` · sticky/fixed elements: `2`
- **Step 05** (`y=0px`, `33%`): Active landmark `ALMIRA KHO` · sticky/fixed elements: `2`
- **Step 06** (`y=0px`, `42%`): Active landmark `ALMIRA KHO` · sticky/fixed elements: `2`
- **Step 07** (`y=0px`, `50%`): Active landmark `ALMIRA KHO` · sticky/fixed elements: `2`
- **Step 08** (`y=0px`, `58%`): Active landmark `ALMIRA KHO` · sticky/fixed elements: `2`

### Multi-Page Internal Route Map
- **About Route (`/about`)**: `https://almirakho.com/about` — H1: `ALMIRA KHO`, scrollHeight `2480px`, transition `SPA` (`1113ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: almirakho-com (Almira Kho - Photographer and Director)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `almirakho-com` (**Almira Kho - Photographer and Director** — `https://almirakho.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#fafafa` canvas, `#000000` ink, `#ef4444` accent).
- **Identity & Domain Context**: Almira Kho is a photographer and director based in Paris/London. Specialized in music industry and fashion. Film and digital.
- **Primary Substrate**: `#fafafa` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#ef4444`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#fafafa` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#ef4444` accents.
  - **Grounded Typographic Hierarchy**: Uses `Archivo` across display (`ALMIRA KHO`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 20px`, padding `20px`) with `cubic-bezier(.455,.03,.515,.955)` easing and Lenis Smooth Scroll (`data-lenis`).

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `almirakho-com` in your global stylesheet:

:root {
  /* Almira Kho - Photographer and Director (almirakho-com) — Live-Grounded CSS Variables */
  --vw: 100vw; /* Layout / Spatial Grid Token (almirakho-com) */
  --vh: 100vh; /* Layout / Spatial Grid Token (almirakho-com) */
  --ivh: 100dvh; /* Layout / Spatial Grid Token (almirakho-com) */
  --rem: 1px; /* Dimension / Scale Token (almirakho-com) */
  --main-font-name: "Archivo"; /* Typography / Scale Token (almirakho-com) */
  --display-font-name: "Archivo"; /* Typography / Scale Token (almirakho-com) */
  --main-font: var(--main-font-name), "Helvetica Neue", "Arial", sans-serif; /* Typography / Scale Token (almirakho-com) */
  --display-font: var(--display-font-name), "Helvetica Neue", "Arial", sans-serif; /* Typography / Scale Token (almirakho-com) */
  --color-black: #0a0a0a; /* Canvas / Surface Token (almirakho-com) */
  --color-white: #fafafa; /* Canvas / Surface Token (almirakho-com) */
  --color-white-50: #ffffff80; /* Canvas / Surface Token (almirakho-com) */
  --color-white-5: #ffffff0d; /* Canvas / Surface Token (almirakho-com) */
  --color-red: #e45050; /* Brand / Palette Token (almirakho-com) */
  --grid-margin: 20rem; /* Layout / Spatial Grid Token (almirakho-com) */
  --grid-gutter: 20rem; /* Layout / Spatial Grid Token (almirakho-com) */
  --grid-column: calc(var(--vw)/10 - var(--grid-gutter)*9/10 - var(--grid-margin)*2/10); /* Layout / Spatial Grid Token (almirakho-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#fafafa` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#ffffff` — grounded in `html::-moz-selection { background-color: white }` (`#ffffff`)
- **Interactive Accent / Highlight**: `#ef4444` — grounded in `var(--vp-live-bg)` in `:root`
- **Secondary / Muted Copy**: `#0a0a0a` — grounded in live computed `main` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#c3c3c3` — grounded in calibrated hairline divider step between `#fafafa` and `#000000`
- **Variable Token (`--color-red`)**: `#e45050` — grounded in `var(--color-red)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `20px` lateral canvas padding with `20px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 20px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `20px` horizontal padding
- **Media Queries**: `@media screen and (width<=900px)`, `@media screen and (width<=420px)`, `@media screen and (hover:hover) and (pointer:fine)`
- **Corner Radii**: `12px`, `9999px`, `6px`, `50%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Archivo`
- **Body Font Stack**: `Archivo`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 40px`, `line-height: 1.08`, `font-weight: 500`); CSS variables `--display-font-name: "Archivo"`, `--display-font: var(--display-font-name), "Helvetica Neue", "Arial", sans-serif`
- **H2 Section Rule**: observed font-size ladder: `13px`, `16px`, `40px`, `16rem`, `var(--rem)`
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 16px`, `font-weight: 500`); rule `p` (`font-size: inherit`, `letter-spacing: inherit`, `font-weight: inherit`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 13px`, `line-height: 13px`, `font-weight: 500`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `almirakho-com` (`Almira Kho - Photographer and Director`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.header> — `almirakho-com`)**:
   - DOM & Selectors: Landmark `<header class="header">` (`1440x76px`) hosting `Almira Kho - Photographer and Direct` navigation (`Almira Kho · About · IG`), DOM attributes (`data-scroll="top"`, `data-v-app`, `data-v-edc13355`, `data-v-83432065`), and stylesheet rule `body::-moz-selection { background-color:var(--color-white);color:var(--color-black) }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.header> — almirakho-com)** (`almirakho-com`) adapts across `@media screen and (width<=900px)`, `@media screen and (width<=420px)`, `@media screen and (hover:hover) and (pointer:fine)` with `cubic-bezier(.455,.03,.515,.955)`, `cubic-bezier(.19,1,.22,1)`, `cubic-bezier(.16,1,.3,1)` transitions and links `Almira Kho · About · IG`.
2. **Hero Stage & Focal Lead (<main.header> — `ALMIRA KHO`)**:
   - DOM & Selectors: Landmark `<main class="header">` presenting display lead `ALMIRA KHO` and copy excerpt *"Photographer and director based in Paris/London. Specialized in m"* over `#fafafa` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#fafafa` background with `#000000` headline `ALMIRA KHO`.
3. **Primary Showcase & Content Grid (<main.home-link> — `Almira Kho`)**:
   - DOM & Selectors: Landmark `<main class="home-link">` rendering section `Almira Kho` with copy *"ALMIRA KHO"*, asset references (`entry.BkXJSryM.css`, `404.CyXdGEce.webp`, `MobileCarousel.gbU_PPta.css`, `pages.4zQDPuyR.css`), and grid rule `body::selection { background-color:var(--color-white);color:var(--color-black) }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<main.home-link> — Almira Kho)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 20px`) on desktop and Single-column vertical stack at `390px` viewport width with `20px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<main.router-link-active> — `almirakho-com Interactive Matrix`)**:
   - DOM & Selectors: Landmark `<main class="router-link-active">` framing `almirakho-com Interactive Matrix` and `almirakho-com Archive & Directory` (*"Almira Kho"*) with `#ffffff` surface cards, `#ef4444` accents, and `body::-webkit-scrollbar { display:none }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<main.router-link-active> — almirakho-com Interactive Matrix)** uses `12px`, `9999px`, `6px`, `50%` radii, `#ef4444` highlights, and assets (entry.BkXJSryM.css, 404.CyXdGEce.webp, MobileCarousel.gbU_PPta.css).
5. **Colophon & Global Directory Footer (<footer.router-link-exact-active> — `https://almirakho.com/`)**:
   - DOM & Selectors: Landmark `<footer class="router-link-exact-active">` anchoring `Almira Kho - Photographer and Di` footer links (`Almira Kho · About · IG`), copy *"almirakho-com Interactive Matrix"*, and `#c3c3c3` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.router-link-exact-active> — https://almirakho.com/)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `20px` lateral canvas padding with `20px` grid gap and attributes (data-scroll="top", data-v-app, data-v-edc13355).

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Photographer and director based in Paris/London. Specialized in music industry and..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.455,.03,.515,.955)`, `cubic-bezier(.19,1,.22,1)`, `cubic-bezier(.16,1,.3,1)`
- **Extracted Stylesheet Rules (`almirakho-com`)**:
- `body::-moz-selection { background-color:var(--color-white);color:var(--color-black) }`
- `body::selection { background-color:var(--color-white);color:var(--color-black) }`
- `body::-webkit-scrollbar { display:none }`
- `body { overflow:unset!important }`
- `html.desktop.no-scroll body { height:var(--vh);overflow:hidden }`
- **Per-Selector Transition Rules**:
- **Selector `.fade-leave-active`**: `transition: opacity .35s` extracted from `almirakho-com` stylesheet.
- **Selector `.project-enter-active`**: `transition: opacity .65s .2s,transform .65s cubic-bezier(.455,.03,.515,.955) .2s` extracted from `almirakho-com` stylesheet.
- **Selector `.project-leave-active`**: `transition: opacity .45s,transform .45s` extracted from `almirakho-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.455,.03,.515,.955)`)**: Governs interactive state transitions across `<header.header>` and `<main.home-link>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`) with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`almirakho-com`)**: Orchestrate `<main.header>` (`ALMIRA KHO`, `40.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.455,.03,.515,.955)` and spring `{ stiffness: 210, damping: 28, mass: 0.95 }`.
- **Scroll & Motion Runtime (`almirakho-com`)**: Implement `wheel` progression up to `900px` across `8` chapters via Framer Motion (`motion/react`) + Lenis smooth inertia (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`almirakho-com`)**: ALMIRA KHO (0%) -> ALMIRA KHO (8%) -> ALMIRA KHO (17%) -> ALMIRA KHO (25%) -> ALMIRA KHO (33%) -> ALMIRA KHO (42%) -> ALMIRA KHO (50%) -> ALMIRA KHO (58%).
- **Hover & State Micro-Physics (`almirakho-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<main.header>` and `<main.home-link>` with `cubic-bezier(.455,.03,.515,.955)` and `layoutId` active indicators.
- **Multi-Page Routes (`almirakho-com`)**: Scaffold internal routes `/about` (about, SPA) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `almirakho-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | ALMIRA KHO | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `0px` | `8%` | ALMIRA KHO | `2` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `0px` | `17%` | ALMIRA KHO | `2` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `0px` | `25%` | ALMIRA KHO | `2` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `0px` | `33%` | ALMIRA KHO | `2` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `0px` | `42%` | ALMIRA KHO | `2` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `0px` | `50%` | ALMIRA KHO | `2` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `0px` | `58%` | ALMIRA KHO | `2` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | ALMIRA KHO | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `4642px` | `50%` | ALMIRA KHO | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `9284px` | `100%` | ALMIRA KHO | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `about` | `https://almirakho.com/about` | ALMIRA KHO | `2480px` | `SPA` (`1113ms`) | [subpage-01-about.webp](assets/subpage-01-about.webp) |

