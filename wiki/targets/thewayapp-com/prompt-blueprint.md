---
title: "UI Prompt Blueprint: thewayapp-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "thewayapp-com"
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
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#1c5349`)"
---

# UI Design System & Master Generation Blueprint: thewayapp-com

> **The Way App - Meditation that lasts a lifetime — The Way** (https://thewayapp.com) — A long-term path of deep meditation training, guided by Zen Master Henry Shukman

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **The Way App - Meditation that lasts a lifetime — The Way** (`https://thewayapp.com`). A long-term path of deep meditation training, guided by Zen Master Henry Shukman
- **Final Redirected URL**: [https://www.thewayapp.com/](https://www.thewayapp.com/)
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#1c5349`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#1c5349` accents.
  - **Grounded Typographic Hierarchy**: Pairs `nunito` for display copy (`The end of your search. The start of`) with `nunito Fallback` and `SF Mono`.
  - **Calibrated Spatial Grid & Motion**: Combines `1200px` container bounds (`gap: 1.5151515152vw`, padding `var(--space-40)`) with `cubic-bezier(0.55,0.055,0.675,0.19)` easing and Three.js / WebGL Canvas Pipeline.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1200px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `var(--space-40)` lateral canvas padding with `1.5151515152vw` grid gap.
- **Border Radius Scale**: `4px`, `23px`, `25px`, `9999px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1200px`, `gap: 1.5151515152vw`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `var(--space-40)` horizontal padding.
- **Extracted CSS Media Queries**: `@media (-webkit-min-device-pixel-ratio:2),(min-resolution:2dppx)`, `@media (prefers-reduced-motion:reduce)`, `@media screen and (min-width:769px)`, `@media screen and (max-width:704px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `main` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffe9e7` | `.Pricing_card___plmb { background: #ffe9e7 }` |
| **Interactive Accent / Highlight** | `#1c5349` | live computed `a` `background-color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#1c5349` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#e5e5e5` | `.Accordion_item__siU0V { border-bottom: #e5e5e5 }` |
| **Variable Token (`--color-evergreen-light`)** | `#e8f2f0` | `var(--color-evergreen-light)` in `:root` |
| **Variable Token (`--color-evergreen-dark`)** | `#122e28` | `var(--color-evergreen-dark)` in `:root` |
| **Variable Token (`--color-deepsea-light`)** | `#e6f2f0` | `var(--color-deepsea-light)` in `:root` |
| **Variable Token (`--color-deepsea-default`)** | `#267768` | `var(--color-deepsea-default)` in `:root` |
| **Variable Token (`--color-deepsea-dark`)** | `#1a5249` | `var(--color-deepsea-dark)` in `:root` |
| **Variable Token (`--color-terracotta-light`)** | `#f7ede8` | `var(--color-terracotta-light)` in `:root` |
| **Variable Token (`--color-terracotta-default`)** | `#c1775b` | `var(--color-terracotta-default)` in `:root` |
| **Variable Token (`--color-terracotta-dark`)** | `#8f5440` | `var(--color-terracotta-dark)` in `:root` |
| **Variable Token (`--color-cloudberry-light`)** | `#fff7f6` | `var(--color-cloudberry-light)` in `:root` |
| **Variable Token (`--color-cloudberry-dark`)** | `#f5c4bf` | `var(--color-cloudberry-dark)` in `:root` |
| **Variable Token (`--color-sky-light`)** | `#e7f8ff` | `var(--color-sky-light)` in `:root` |
| **Variable Token (`--color-sky-default`)** | `#e8f8ff` | `var(--color-sky-default)` in `:root` |
| **Variable Token (`--color-desert-light`)** | `#f8e1d9` | `var(--color-desert-light)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--blur-background` | `blur(12px)` | Canvas / Surface Token |
| `--color-evergreen-light` | `#e8f2f0` | Canvas / Surface Token |
| `--color-evergreen-default` | `#1c5349` | Brand / Palette Token |
| `--color-evergreen-dark` | `#122e28` | Canvas / Surface Token |
| `--color-deepsea-light` | `#e6f2f0` | Canvas / Surface Token |
| `--color-deepsea-default` | `#267768` | Brand / Palette Token |
| `--color-deepsea-dark` | `#1a5249` | Canvas / Surface Token |
| `--color-terracotta-light` | `#f7ede8` | Canvas / Surface Token |
| `--color-terracotta-default` | `#c1775b` | Brand / Palette Token |
| `--color-terracotta-dark` | `#8f5440` | Canvas / Surface Token |
| `--color-cloudberry-light` | `#fff7f6` | Canvas / Surface Token |
| `--color-cloudberry-default` | `#ffe9e7` | Brand / Palette Token |
| `--color-cloudberry-dark` | `#f5c4bf` | Canvas / Surface Token |
| `--color-sky-light` | `#e7f8ff` | Canvas / Surface Token |
| `--color-sky-default` | `#e8f8ff` | Brand / Palette Token |
| `--color-desert-light` | `#f8e1d9` | Canvas / Surface Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `nunito`.
- **Primary Body Stack**: `nunito Fallback`.
- **Technical / Metadata Stack**: `SF Mono`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 80px`, `line-height: 92px`, `font-weight: 500`, `letter-spacing: -1.6px`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 48px`, `line-height: 58px`, `font-weight: 500`, `letter-spacing: -0.96px`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 18px`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.55,0.055,0.675,0.19)`, `cubic-bezier(0.215,0.61,0.355,1)`, `cubic-bezier(0.645,0.045,0.355,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `body:after`**: `transition: opacity .4s ease` extracted from `thewayapp-com` stylesheet.
- **Selector `.Accordion_item__siU0V`**: `transition: background-color .2s ease-in-out` extracted from `thewayapp-com` stylesheet.
- **Selector `.Accordion_triggerIcon__Q6fGf`**: `transition: transform .15s ease` extracted from `thewayapp-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.55,0.055,0.675,0.19)`)**: Governs interactive state transitions across `<header.Header_header__gtmFw>` and `<main.js>`.
- **Runtime Interaction Engine**: Integrates Three.js / WebGL Canvas Pipeline with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `900px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — The Way App - Meditation that lasts a life │
│ ====================================================================== │
│ [ <header.Header_header_ (1440x60px)  | Overview · Index · Archive · ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <main.page-home> (w=1440px)                            | │
│ | H1: The end of your search. The start of your journey.             | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #1c5349                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<main.js>) max-w: 1200px                            | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Your first guided moment is  |  | Most meditation apps give yo | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<main.SkipLink_skipLink__0) — Meet your teacher:    | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.Header_heade) | https://thewayapp.com                │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 1.515151)   │
│ ====================================================================== │
│ [ HEADER BAR (<header.Header_header__g) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<main.page-home>) — 390px Vertical Lead                | │
│ | H1: The end of your search. The start of your journey.             | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<main.js>) — 1-Col Stack                           | │
│ | [ Item 1: Your first guided moment is about to begin...          ] | │
│ | [ Item 2: Most meditation apps give you countless options.       ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<main.SkipLink_skipLink_) — 1-Col (Meet your teacher:) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.Header_heade) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.Header_header__gtmFw> — `thewayapp-com`)**:
   - Landmark `<header class="Header_header__gtmFw theme-light">` (`1440x60px`) hosting `The Way App - Meditation that lasts ` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-state="closed"`, `data-page-type="home"`, `data-theme="light"`), and stylesheet rule `html { overflow-x:hidden;scrollbar-width:thin;scroll-behavior:smooth }`.
2. **Hero Stage & Focal Lead (<main.page-home> — `The end of your search. The start `)**:
   - Landmark `<main class="page-home">` presenting display lead `The end of your search. The start of your journey.` and copy excerpt *"Your first guided moment is about to begin..."* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<main.js> — `Your first guided moment is about `)**:
   - Landmark `<main class="js">` rendering section `Your first guided moment is about to begin...` with copy *"Most meditation apps give you countless options. The Way offers o"*, asset references (`75aacf3429424351-s.p.woff2`, `df8e05a132a73a9c-s.p.woff2`, `95817d087ee99a00.css`, `6fc6cebf31cdec86.css`), and grid rule `dialog { max-width:none;max-height:none }`.
4. **Interactive Detail & Feature Matrix (<main.SkipLink_skipLink__0c9jp> — `Most meditation apps give you coun`)**:
   - Landmark `<main class="SkipLink_skipLink__0c9jp">` framing `Most meditation apps give you countless options.` and `Meet your teacher:` (*"Meet your teacher:"*) with `#ffe9e7` surface cards, `#1c5349` accents, and `.type-display { font-weight:500;color:var(--color-headline);font-size:9.0909090909vw }`.
5. **Colophon & Global Directory Footer (<footer.Header_header__gtmFw> — `https://thewayapp.com`)**:
   - Landmark `<footer class="Header_header__gtmFw">` anchoring `The Way App - Meditation that la` footer links (`Overview · Index · Archive · About · Contact`), copy *"Henry has been meditating for over 35 years, and is one of o"*, and `#e5e5e5` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Hero` · sticky/fixed elements: `3`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: thewayapp-com (The Way App - Meditation that lasts a lifetime — The Way)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `thewayapp-com` (**The Way App - Meditation that lasts a lifetime — The Way** — `https://thewayapp.com`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#1c5349`).
- **Identity & Domain Context**: A long-term path of deep meditation training, guided by Zen Master Henry Shukman
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#1c5349`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#1c5349` accents.
  - **Grounded Typographic Hierarchy**: Pairs `nunito` for display copy (`The end of your search. The start of`) with `nunito Fallback` and `SF Mono`.
  - **Calibrated Spatial Grid & Motion**: Combines `1200px` container bounds (`gap: 1.5151515152vw`, padding `var(--space-40)`) with `cubic-bezier(0.55,0.055,0.675,0.19)` easing and Three.js / WebGL Canvas Pipeline.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `thewayapp-com` in your global stylesheet:

:root {
  /* The Way App - Meditation that lasts a lifetime — The Way (thewayapp-com) — Live-Grounded CSS Variables */
  --blur-background: blur(12px); /* Canvas / Surface Token (thewayapp-com) */
  --color-evergreen-light: #e8f2f0; /* Canvas / Surface Token (thewayapp-com) */
  --color-evergreen-default: #1c5349; /* Brand / Palette Token (thewayapp-com) */
  --color-evergreen-dark: #122e28; /* Canvas / Surface Token (thewayapp-com) */
  --color-deepsea-light: #e6f2f0; /* Canvas / Surface Token (thewayapp-com) */
  --color-deepsea-default: #267768; /* Brand / Palette Token (thewayapp-com) */
  --color-deepsea-dark: #1a5249; /* Canvas / Surface Token (thewayapp-com) */
  --color-terracotta-light: #f7ede8; /* Canvas / Surface Token (thewayapp-com) */
  --color-terracotta-default: #c1775b; /* Brand / Palette Token (thewayapp-com) */
  --color-terracotta-dark: #8f5440; /* Canvas / Surface Token (thewayapp-com) */
  --color-cloudberry-light: #fff7f6; /* Canvas / Surface Token (thewayapp-com) */
  --color-cloudberry-default: #ffe9e7; /* Brand / Palette Token (thewayapp-com) */
  --color-cloudberry-dark: #f5c4bf; /* Canvas / Surface Token (thewayapp-com) */
  --color-sky-light: #e7f8ff; /* Canvas / Surface Token (thewayapp-com) */
  --color-sky-default: #e8f8ff; /* Brand / Palette Token (thewayapp-com) */
  --color-desert-light: #f8e1d9; /* Canvas / Surface Token (thewayapp-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `main` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#ffe9e7` — grounded in `.Pricing_card___plmb { background: #ffe9e7 }`
- **Interactive Accent / Highlight**: `#1c5349` — grounded in live computed `a` `background-color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#1c5349` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#e5e5e5` — grounded in `.Accordion_item__siU0V { border-bottom: #e5e5e5 }`
- **Variable Token (`--color-evergreen-light`)**: `#e8f2f0` — grounded in `var(--color-evergreen-light)` in `:root`
- **Variable Token (`--color-evergreen-dark`)**: `#122e28` — grounded in `var(--color-evergreen-dark)` in `:root`
- **Variable Token (`--color-deepsea-light`)**: `#e6f2f0` — grounded in `var(--color-deepsea-light)` in `:root`
- **Variable Token (`--color-deepsea-default`)**: `#267768` — grounded in `var(--color-deepsea-default)` in `:root`
- **Variable Token (`--color-deepsea-dark`)**: `#1a5249` — grounded in `var(--color-deepsea-dark)` in `:root`
- **Variable Token (`--color-terracotta-light`)**: `#f7ede8` — grounded in `var(--color-terracotta-light)` in `:root`
- **Variable Token (`--color-terracotta-default`)**: `#c1775b` — grounded in `var(--color-terracotta-default)` in `:root`
- **Variable Token (`--color-terracotta-dark`)**: `#8f5440` — grounded in `var(--color-terracotta-dark)` in `:root`
- **Variable Token (`--color-cloudberry-light`)**: `#fff7f6` — grounded in `var(--color-cloudberry-light)` in `:root`
- **Variable Token (`--color-cloudberry-dark`)**: `#f5c4bf` — grounded in `var(--color-cloudberry-dark)` in `:root`
- **Variable Token (`--color-sky-light`)**: `#e7f8ff` — grounded in `var(--color-sky-light)` in `:root`
- **Variable Token (`--color-sky-default`)**: `#e8f8ff` — grounded in `var(--color-sky-default)` in `:root`
- **Variable Token (`--color-desert-light`)**: `#f8e1d9` — grounded in `var(--color-desert-light)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1200px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `var(--space-40)` lateral canvas padding with `1.5151515152vw` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1200px`, `gap: 1.5151515152vw`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `var(--space-40)` horizontal padding
- **Media Queries**: `@media (-webkit-min-device-pixel-ratio:2),(min-resolution:2dppx)`, `@media (prefers-reduced-motion:reduce)`, `@media screen and (min-width:769px)`, `@media screen and (max-width:704px)`
- **Corner Radii**: `4px`, `23px`, `25px`, `9999px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `nunito`
- **Body Font Stack**: `nunito Fallback`
- **Monospace / Technical Font Stack**: `SF Mono`
- **H1 Display Rule**: live computed `h1` (`font-size: 80px`, `line-height: 92px`, `font-weight: 500`, `letter-spacing: -1.6px`)
- **H2 Section Rule**: live computed `h2` (`font-size: 48px`, `line-height: 58px`, `font-weight: 500`, `letter-spacing: -0.96px`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 18px`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `thewayapp-com` (`The Way App - Meditation that lasts a lifetime — The Way`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.Header_header__gtmFw> — `thewayapp-com`)**:
   - DOM & Selectors: Landmark `<header class="Header_header__gtmFw theme-light">` (`1440x60px`) hosting `The Way App - Meditation that lasts ` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-state="closed"`, `data-page-type="home"`, `data-theme="light"`), and stylesheet rule `html { overflow-x:hidden;scrollbar-width:thin;scroll-behavior:smooth }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.Header_header__gtmFw> — thewayapp-com)** (`thewayapp-com`) adapts across `@media (-webkit-min-device-pixel-ratio:2),(min-resolution:2dppx)`, `@media (prefers-reduced-motion:reduce)`, `@media screen and (min-width:769px)`, `@media screen and (max-width:704px)` with `cubic-bezier(0.55,0.055,0.675,0.19)`, `cubic-bezier(0.215,0.61,0.355,1)`, `cubic-bezier(0.645,0.045,0.355,1)` transitions and links `Overview · Index · Archive · About · Contact`.
2. **Hero Stage & Focal Lead (<main.page-home> — `The end of your search. The start `)**:
   - DOM & Selectors: Landmark `<main class="page-home">` presenting display lead `The end of your search. The start of your journey.` and copy excerpt *"Your first guided moment is about to begin..."* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×872px` mobile) sets `#ffffff` background with `#000000` headline `The end of your search. The start of your journey.`.
3. **Primary Showcase & Content Grid (<main.js> — `Your first guided moment is about `)**:
   - DOM & Selectors: Landmark `<main class="js">` rendering section `Your first guided moment is about to begin...` with copy *"Most meditation apps give you countless options. The Way offers o"*, asset references (`75aacf3429424351-s.p.woff2`, `df8e05a132a73a9c-s.p.woff2`, `95817d087ee99a00.css`, `6fc6cebf31cdec86.css`), and grid rule `dialog { max-width:none;max-height:none }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<main.js> — Your first guided moment is about )** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1200px`, `gap: 1.5151515152vw`) on desktop and Single-column vertical stack at `390px` viewport width with `var(--space-40)` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<main.SkipLink_skipLink__0c9jp> — `Most meditation apps give you coun`)**:
   - DOM & Selectors: Landmark `<main class="SkipLink_skipLink__0c9jp">` framing `Most meditation apps give you countless options.` and `Meet your teacher:` (*"Meet your teacher:"*) with `#ffe9e7` surface cards, `#1c5349` accents, and `.type-display { font-weight:500;color:var(--color-headline);font-size:9.0909090909vw }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<main.SkipLink_skipLink__0c9jp> — Most meditation apps give you coun)** uses `4px`, `23px`, `25px`, `9999px` radii, `#1c5349` highlights, and assets (75aacf3429424351-s.p.woff2, df8e05a132a73a9c-s.p.woff2, 95817d087ee99a00.css).
5. **Colophon & Global Directory Footer (<footer.Header_header__gtmFw> — `https://thewayapp.com`)**:
   - DOM & Selectors: Landmark `<footer class="Header_header__gtmFw">` anchoring `The Way App - Meditation that la` footer links (`Overview · Index · Archive · About · Contact`), copy *"Henry has been meditating for over 35 years, and is one of o"*, and `#e5e5e5` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.Header_header__gtmFw> — https://thewayapp.com)** aligns to `1200px` (non-`@media` desktop container stylesheet rule) with `var(--space-40)` lateral canvas padding with `1.5151515152vw` grid gap and attributes (data-state="closed", data-page-type="home", data-theme="light").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Your first guided moment is about to begin..."*
- Copy Excerpt 2: *"Most meditation apps give you countless options. The Way offers one single path. N..."*
- Copy Excerpt 3: *"Meet your teacher:"*
- Copy Excerpt 4: *"Henry has been meditating for over 35 years, and is one of only five authorised Ze..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.55,0.055,0.675,0.19)`, `cubic-bezier(0.215,0.61,0.355,1)`, `cubic-bezier(0.645,0.045,0.355,1)`
- **Extracted Stylesheet Rules (`thewayapp-com`)**:
- `html { overflow-x:hidden;scrollbar-width:thin;scroll-behavior:smooth }`
- `dialog { max-width:none;max-height:none }`
- `.type-display { font-weight:500;color:var(--color-headline);font-size:9.0909090909vw }`
- `.type-h1 { font-weight:500;color:var(--color-headline);font-size:6.0606060606vw }`
- `.type-h2 { font-weight:400;color:var(--color-headline);font-size:4.8484848485vw }`
- **Per-Selector Transition Rules**:
- **Selector `body:after`**: `transition: opacity .4s ease` extracted from `thewayapp-com` stylesheet.
- **Selector `.Accordion_item__siU0V`**: `transition: background-color .2s ease-in-out` extracted from `thewayapp-com` stylesheet.
- **Selector `.Accordion_triggerIcon__Q6fGf`**: `transition: transform .15s ease` extracted from `thewayapp-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.55,0.055,0.675,0.19)`)**: Governs interactive state transitions across `<header.Header_header__gtmFw>` and `<main.js>`.
- **Runtime Interaction Engine**: Integrates Three.js / WebGL Canvas Pipeline with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`thewayapp-com`)**: Orchestrate `<main.page-home>` (`The end of your search. The start...`, `80.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.55,0.055,0.675,0.19)` and spring `{ stiffness: 300, damping: 32, mass: 0.9 }`.
- **Scroll & Motion Runtime (`thewayapp-com`)**: Implement `native` progression up to `900px` across `1` chapters via Three.js / WebGL stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`thewayapp-com`)**: Hero (0%).
- **Hover & State Micro-Physics (`thewayapp-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<main.page-home>` and `<main.js>` with `cubic-bezier(0.55,0.055,0.675,0.19)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `thewayapp-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Hero | `3` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Hero | [mobile-step-01.webp](assets/mobile-step-01.webp) |

