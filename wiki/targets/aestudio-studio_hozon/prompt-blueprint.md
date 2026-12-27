---
title: "UI Prompt Blueprint: aestudio-studio_hozon"
date: 2026-12-27
captured_at: 2026-12-27
target: "aestudio-studio_hozon"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 4
subpages_crawled: 1
http_status: 200
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#008000`)"
---

# UI Design System & Master Generation Blueprint: aestudio-studio_hozon

> **Hozon — Pickle & Fermented Food Recipe App** (https://aestudio.studio/hozon) — Find Japanese pickle recipes and fermented food recipes in Hozon for iPhone. Explore quick pickles and nukazuke, track jars and discover...

![Desktop Journey Filmstrip (1280x3312)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Hozon — Pickle & Fermented Food Recipe App** (`https://aestudio.studio/hozon`). Find Japanese pickle recipes and fermented food recipes in Hozon for iPhone. Explore quick pickles and nukazuke, track jars and discover...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#008000`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `html` `background-color` (`computed_styles.json`)) paired with `#20221c` primary typography and `#008000` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Georgia` for display copy (`HOZON`) with `Hiragino Kaku Gothic ProN`.
  - **Calibrated Spatial Grid & Motion**: Combines `1600px` container bounds (`gap: 24px`, padding `72px`) with `cubic-bezier(0.25,0.1,0.25,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×3312px` (`assets/desktop-journey.webp`, `4` keyframes up to `y=2548px` / doc `3448px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1600px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `72px` lateral canvas padding with `24px` grid gap.
- **Border Radius Scale**: `50%`, `3px`, `40px`, `2px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1600px`, `gap: 24px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `72px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-width:1600px)`, `@media (max-width:1000px)`, `@media (max-width:700px)`, `@media (max-width:370px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#20221c` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#eef0e5` | `.scroll-link:hover { background: #eef0e5 }` |
| **Interactive Accent / Highlight** | `#008000` | `.text-link:hover { color: green }` (`#008000`) |
| **Secondary / Muted Copy** | `#62665b` | `var(--muted)` in `:root` |
| **Structural Hairline Border** | `#dedfd7` | `var(--line)` in `:root` |
| **Variable Token (`--green`)** | `#4b603c` | `var(--green)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--ink` | `#20221c` | Typography Ink Token |
| `--green` | `#4b603c` | Color / Atmospheric Token |
| `--line` | `#dedfd7` | Color / Atmospheric Token |
| `--paper` | `#fff` | Canvas / Surface Token |
| `--muted` | `#62665b` | Color / Atmospheric Token |
| `--angle` | `-26deg` | Design System Custom Token |
| `--px` | `0px` | Dimension / Scale Token |
| `--sy` | `0px` | Dimension / Scale Token |
| `--study-shift` | `0px` | Dimension / Scale Token |
| `--rock` | `0deg` | Design System Custom Token |
| `--aestudio-studio--bg` | `#ffffff` | Canvas Substrate (from live computed `html` `background-color` (`computed_styles.json`)) |
| `--aestudio-studio--ink` | `#20221c` | Primary Typography Ink (computed-derived) |
| `--aestudio-studio--surface` | `#eef0e5` | Surface Substrate (computed-derived) |
| `--aestudio-studio--accent` | `#008000` | Interactive Accent (computed-derived) |
| `--aestudio-studio--muted` | `#62665b` | Secondary Ink (computed-derived) |
| `--aestudio-studio--border` | `#dedfd7` | Structural Border (computed-derived) |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Georgia`.
- **Primary Body Stack**: `Hiragino Kaku Gothic ProN`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 324px`, `line-height: 246.24px`, `font-weight: 900`, `letter-spacing: -24.3px`); rule `h1` (`font-size: clamp(100px,22.5vw,345px)`, `line-height: .76`, `letter-spacing: -.075em`, `font-weight: 900`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 100.8px`, `line-height: 100.8px`, `font-weight: 400`, `letter-spacing: -6.552px`); rule `h2` (`font-size: clamp(32px,3.4vw,52px)`, `line-height: 1.04`, `letter-spacing: -.045em`, `font-weight: 400`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 15px`, `line-height: 1.7`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 14px`, `line-height: normal`, `font-weight: 400`); rule `nav` (`font-size: 14px`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.25,0.1,0.25,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.scroll-link`**: `transition: background .2s,transform .2s` extracted from `aestudio-studio_hozon` stylesheet.
- **Selector `.closing-cta`**: `transition: background .2s` extracted from `aestudio-studio_hozon` stylesheet.
- **Standard CSS Easing (`cubic-bezier(0.25,0.1,0.25,1)`)**: Default timing curve (no custom `cubic-bezier()` declared in captured CSS).
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `3448px`, deepest scrollY reached `2548px` across `4` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `WebGL/Canvas`.
- **Hover Physics (`primary_cta` · `HOZON`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Interactive Control Probe (`tab` · `02 Give every jar its time. ↗`)**: Triggered visual diff `5.911` (attr `false -> true`, captured in `assets/state-interactive.webp`).
- **Route Transition Architecture**: First internal navigation (`/hozon/ja`) measured as `MPA` in `1078ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Hozon — Pickle & Fermented Food Recipe App │
│ ====================================================================== │
│ [ <header.header> (1440x98px)         | The app · The idea           ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.hero> (w=1440px)                              | │
│ | H1: HOZON                                                          | │
│ | Substrate: #ffffff | Ink: #20221c | Accent: #008000                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.app-section>) max-w: 1600px                | │
│ | +------------------------------+  +------------------------------+ | │
│ | | A little time. A lot of flav |  | Pickle recipes. Fermented fa | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.idea-section>) — Less waste. More wond     | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | https://aestudio.studio/hozon        │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 24px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.header>         ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.hero>) — 390px Vertical Lead                  | │
│ | H1: HOZON                                                          | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.app-section>) — 1-Col Stack               | │
│ | [ Item 1: A little time. A lot of flavour.                       ] | │
│ | [ Item 2: Pickle recipes. Fermented favourites.                  ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.idea-section>) — 1-Col (Less waste. More w) | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.header> — `aestudio-studio_hozon`)**:
   - Landmark `<header class="header">` (`1440x98px`) hosting `Hozon — Pickle & Fermented Food Reci` navigation (`The app · The idea`), DOM attributes (`data-target="aestudio-studio_hozon"`), and stylesheet rule `button { font:inherit;color:inherit }`.
2. **Hero Stage & Focal Lead (<section.hero> — `HOZON`)**:
   - Landmark `<section class="hero">` presenting display lead `HOZON` and copy excerpt *"THE ART OF KEEPING."* over `#ffffff` canvas and `#20221c` ink.
3. **Primary Showcase & Content Grid (<section.app-section> — `A little time. A lot of flavour.`)**:
   - Landmark `<section class="app-section section-wrap">` rendering section `A little time. A lot of flavour.` with copy *"A pickling companion. A slower kind of good."*, asset references (`hozon`, `jar-v1.webp`, `cucumber-v2.webp`, `style-v4.css`), and grid rule `img { display:block;max-width:100%;height:auto }`.
4. **Interactive Detail & Feature Matrix (<section.idea-section> — `Pickle recipes. Fermented favourit`)**:
   - Landmark `<section class="idea-section section-wrap">` framing `Pickle recipes. Fermented favourites.` and `Less waste. More wonder.` (*"Turn everyday ingredients into something worth waiting for. Find "*) with `#eef0e5` surface cards, `#008000` accents, and `.skip { position:fixed;top:8px;left:8px;z-index:100;background:fff;padding:14px;... }`.
5. **Colophon & Global Directory Footer (<footer.footer> — `https://aestudio.studio/hozon`)**:
   - Landmark `<footer class="footer">` anchoring `Hozon — Pickle & Fermented Food ` footer links (`The app · The idea`), copy *"01 / THE COMPANION"*, and `#dedfd7` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `HOZON` · sticky/fixed elements: `1`
- **Step 02** (`y=850px`, `33%`): Active landmark `Pickle recipes. Fermented favourites.` · sticky/fixed elements: `1`
- **Step 03** (`y=1700px`, `67%`): Active landmark `Less waste. More wonder.` · sticky/fixed elements: `1`
- **Step 04** (`y=2548px`, `100%`): Active landmark `Make a little room for good.` · sticky/fixed elements: `1`

### Multi-Page Internal Route Map
- **Detail Route (`/hozon/ja`)**: `https://aestudio.studio/hozon/ja` — H1: `HOZON`, scrollHeight `3482px`, transition `MPA` (`1078ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: aestudio-studio_hozon (Hozon — Pickle & Fermented Food Recipe App)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `aestudio-studio_hozon` (**Hozon — Pickle & Fermented Food Recipe App** — `https://aestudio.studio/hozon`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#008000`).
- **Identity & Domain Context**: Find Japanese pickle recipes and fermented food recipes in Hozon for iPhone. Explore quick pickles and nukazuke, track jars and discover...
- **Primary Substrate**: `#ffffff` (live computed `html` `background-color` (`computed_styles.json`)), **Primary Ink**: `#20221c`, **Accent / Highlight**: `#008000`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `html` `background-color` (`computed_styles.json`)) paired with `#20221c` primary typography and `#008000` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Georgia` for display copy (`HOZON`) with `Hiragino Kaku Gothic ProN`.
  - **Calibrated Spatial Grid & Motion**: Combines `1600px` container bounds (`gap: 24px`, padding `72px`) with `cubic-bezier(0.25,0.1,0.25,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `aestudio-studio_hozon` in your global stylesheet:

:root {
  /* Hozon — Pickle & Fermented Food Recipe App (aestudio-studio_hozon) — Live-Grounded CSS Variables */
  --ink: #20221c; /* Typography Ink Token (aestudio-studio_hozon) */
  --green: #4b603c; /* Color / Atmospheric Token (aestudio-studio_hozon) */
  --line: #dedfd7; /* Color / Atmospheric Token (aestudio-studio_hozon) */
  --paper: #fff; /* Canvas / Surface Token (aestudio-studio_hozon) */
  --muted: #62665b; /* Color / Atmospheric Token (aestudio-studio_hozon) */
  --angle: -26deg; /* Design System Custom Token (aestudio-studio_hozon) */
  --px: 0px; /* Dimension / Scale Token (aestudio-studio_hozon) */
  --sy: 0px; /* Dimension / Scale Token (aestudio-studio_hozon) */
  --study-shift: 0px; /* Dimension / Scale Token (aestudio-studio_hozon) */
  --rock: 0deg; /* Design System Custom Token (aestudio-studio_hozon) */
  --aestudio-studio--bg: #ffffff; /* Canvas Substrate (from live computed `html` `background-color` (`computed_styles.json`)) (aestudio-studio_hozon) */
  --aestudio-studio--ink: #20221c; /* Primary Typography Ink (computed-derived) (aestudio-studio_hozon) */
  --aestudio-studio--surface: #eef0e5; /* Surface Substrate (computed-derived) (aestudio-studio_hozon) */
  --aestudio-studio--accent: #008000; /* Interactive Accent (computed-derived) (aestudio-studio_hozon) */
  --aestudio-studio--muted: #62665b; /* Secondary Ink (computed-derived) (aestudio-studio_hozon) */
  --aestudio-studio--border: #dedfd7; /* Structural Border (computed-derived) (aestudio-studio_hozon) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `html` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#20221c` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#eef0e5` — grounded in `.scroll-link:hover { background: #eef0e5 }`
- **Interactive Accent / Highlight**: `#008000` — grounded in `.text-link:hover { color: green }` (`#008000`)
- **Secondary / Muted Copy**: `#62665b` — grounded in `var(--muted)` in `:root`
- **Structural Hairline Border**: `#dedfd7` — grounded in `var(--line)` in `:root`
- **Variable Token (`--green`)**: `#4b603c` — grounded in `var(--green)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×3312px` (multi-frame vertical journey filmstrip (3312px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1600px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `72px` lateral canvas padding with `24px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1600px`, `gap: 24px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `72px` horizontal padding
- **Media Queries**: `@media (min-width:1600px)`, `@media (max-width:1000px)`, `@media (max-width:700px)`, `@media (max-width:370px)`
- **Corner Radii**: `50%`, `3px`, `40px`, `2px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Georgia`
- **Body Font Stack**: `Hiragino Kaku Gothic ProN`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 324px`, `line-height: 246.24px`, `font-weight: 900`, `letter-spacing: -24.3px`); rule `h1` (`font-size: clamp(100px,22.5vw,345px)`, `line-height: .76`, `letter-spacing: -.075em`, `font-weight: 900`)
- **H2 Section Rule**: live computed `h2` (`font-size: 100.8px`, `line-height: 100.8px`, `font-weight: 400`, `letter-spacing: -6.552px`); rule `h2` (`font-size: clamp(32px,3.4vw,52px)`, `line-height: 1.04`, `letter-spacing: -.045em`, `font-weight: 400`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 15px`, `line-height: 1.7`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 14px`, `line-height: normal`, `font-weight: 400`); rule `nav` (`font-size: 14px`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `aestudio-studio_hozon` (`Hozon — Pickle & Fermented Food Recipe App`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.header> — `aestudio-studio_hozon`)**:
   - DOM & Selectors: Landmark `<header class="header">` (`1440x98px`) hosting `Hozon — Pickle & Fermented Food Reci` navigation (`The app · The idea`), DOM attributes (`data-target="aestudio-studio_hozon"`), and stylesheet rule `button { font:inherit;color:inherit }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.header> — aestudio-studio_hozon)** (`aestudio-studio_hozon`) adapts across `@media (min-width:1600px)`, `@media (max-width:1000px)`, `@media (max-width:700px)`, `@media (max-width:370px)` with `cubic-bezier(0.25,0.1,0.25,1)` transitions and links `The app · The idea`.
2. **Hero Stage & Focal Lead (<section.hero> — `HOZON`)**:
   - DOM & Selectors: Landmark `<section class="hero">` presenting display lead `HOZON` and copy excerpt *"THE ART OF KEEPING."* over `#ffffff` canvas and `#20221c` ink.
   - Responsive Contract: Hero stage (`1280×3312px` desktop / `390×2616px` mobile) sets `#ffffff` background with `#20221c` headline `HOZON`.
3. **Primary Showcase & Content Grid (<section.app-section> — `A little time. A lot of flavour.`)**:
   - DOM & Selectors: Landmark `<section class="app-section section-wrap">` rendering section `A little time. A lot of flavour.` with copy *"A pickling companion. A slower kind of good."*, asset references (`hozon`, `jar-v1.webp`, `cucumber-v2.webp`, `style-v4.css`), and grid rule `img { display:block;max-width:100%;height:auto }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.app-section> — A little time. A lot of flavour.)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1600px`, `gap: 24px`) on desktop and Single-column vertical stack at `390px` viewport width with `72px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.idea-section> — `Pickle recipes. Fermented favourit`)**:
   - DOM & Selectors: Landmark `<section class="idea-section section-wrap">` framing `Pickle recipes. Fermented favourites.` and `Less waste. More wonder.` (*"Turn everyday ingredients into something worth waiting for. Find "*) with `#eef0e5` surface cards, `#008000` accents, and `.skip { position:fixed;top:8px;left:8px;z-index:100;background:fff;padding:14px;... }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.idea-section> — Pickle recipes. Fermented favourit)** uses `50%`, `3px`, `40px`, `2px` radii, `#008000` highlights, and assets (hozon, jar-v1.webp, cucumber-v2.webp).
5. **Colophon & Global Directory Footer (<footer.footer> — `https://aestudio.studio/hozon`)**:
   - DOM & Selectors: Landmark `<footer class="footer">` anchoring `Hozon — Pickle & Fermented Food ` footer links (`The app · The idea`), copy *"01 / THE COMPANION"*, and `#dedfd7` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.footer> — https://aestudio.studio/hozon)** aligns to `1600px` (non-`@media` desktop container stylesheet rule) with `72px` lateral canvas padding with `24px` grid gap and attributes (aestudio-studio_hozon).

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"THE ART OF KEEPING."*
- Copy Excerpt 2: *"A pickling companion. A slower kind of good."*
- Copy Excerpt 3: *"Turn everyday ingredients into something worth waiting for. Find your recipe. Star..."*
- Copy Excerpt 4: *"01 / THE COMPANION"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.25,0.1,0.25,1)`
- **Extracted Stylesheet Rules (`aestudio-studio_hozon`)**:
- `button { font:inherit;color:inherit }`
- `img { display:block;max-width:100%;height:auto }`
- `.skip { position:fixed;top:8px;left:8px;z-index:100;background:fff;padding:14px;... }`
- `.brand { font-size:22px;font-weight:900;letter-spacing:-1.2px;display:inline-flex... }`
- `.header nav { display:flex;gap:36px;font-size:14px }`
- **Per-Selector Transition Rules**:
- **Selector `.scroll-link`**: `transition: background .2s,transform .2s` extracted from `aestudio-studio_hozon` stylesheet.
- **Selector `.closing-cta`**: `transition: background .2s` extracted from `aestudio-studio_hozon` stylesheet.
- **Standard CSS Easing (`cubic-bezier(0.25,0.1,0.25,1)`)**: Default timing curve (no custom `cubic-bezier()` declared in captured CSS).
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`aestudio-studio_hozon`)**: Orchestrate `<section.hero>` (`HOZON`, `324.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.25,0.1,0.25,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`aestudio-studio_hozon`)**: Implement `native` progression up to `3448px` across `4` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`aestudio-studio_hozon`)**: HOZON (0%) -> Pickle recipes. Fermented f... (33%) -> Less waste. More wonder. (67%) -> Make a little room for good. (100%).
- **Hover & State Micro-Physics (`aestudio-studio_hozon`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.hero>` and `<section.app-section>` with `cubic-bezier(0.25,0.1,0.25,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`aestudio-studio_hozon`)**: Scaffold internal routes `/hozon/ja` (detail, MPA) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `aestudio-studio_hozon`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | HOZON | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `33%` | Pickle recipes. Fermented favourites. | `1` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `67%` | Less waste. More wonder. | `1` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2548px` | `100%` | Make a little room for good. | `1` | [desktop-step-04.webp](assets/desktop-step-04.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | HOZON | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `1496px` | `50%` | #the-idea | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `2992px` | `100%` | Make a little room for good. | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Interactive UI State Captures (`1440×900` WebP)
| State Type | Trigger / Observation | Visual Asset |
| :--- | :--- | :--- |
| `interactive_control` | Control `tab` (`02 Give every jar its time. ↗`, diff `5.911`) | [state-interactive.webp](assets/state-interactive.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://aestudio.studio/hozon/ja` | HOZON | `3482px` | `MPA` (`1078ms`) | [subpage-01-hozon-ja.webp](assets/subpage-01-hozon-ja.webp) |

