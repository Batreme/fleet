---
title: "UI Prompt Blueprint: www-dbydt-space"
date: 2026-12-27
captured_at: 2026-12-27
target: "www-dbydt-space"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier2_webgl
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 1
subpages_crawled: 0
http_status: 200
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#eeebe4` / `#2b2b2b`)"
---

# UI Design System & Master Generation Blueprint: www-dbydt-space

> **Deebak Tamilmani · Design Portfolio** (https://www.dbydt.space) — Design portfolio of Deebak Tamilmani. Fragments of architecture and design projects, held as memory rather than archive, drawn in real ti...

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Deebak Tamilmani · Design Portfolio** (`https://www.dbydt.space`). Design portfolio of Deebak Tamilmani. Fragments of architecture and design projects, held as memory rather than archive, drawn in real ti...
- **Capture Provenance**: Live browser capture (`tier2_webgl`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#eeebe4` / `#2b2b2b`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#eeebe4` (live computed `html` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#2b2b2b` accents.
  - **Grounded Typographic Hierarchy**: Uses `Segoe UI` across display (`Deebak Tamilmani · Design Portfolio`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 3px`, padding `8px`) with `cubic-bezier(.16,1,.3,1)` easing and Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` viewport stage).
- **Canvas Lateral Padding & Spacing**: `8px` lateral canvas padding with `3px` grid gap.
- **Border Radius Scale**: `50%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 3px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `8px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (prefers-reduced-motion:reduce)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#eeebe4` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | `.bento-hello-nav-socials { color: #000000 }` |
| **Elevated Surface / Card Substrate** | `#e2dfd9` | calibrated elevated surface step over live computed `html` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#2b2b2b` | `.bento-hello-open-btn.is-active { background: #2b2b2b }` |
| **Secondary / Muted Copy** | `#2b2b2b` | `.bento-hello-card { color: #2b2b2b }` |
| **Structural Hairline Border** | `#dbd8d2` | `.bento-skills-grid-row.is-group... { border-top: #dbd8d2 }` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--pg-annot-mark-thickness` | `1.5px` | Dimension / Scale Token |
| `--pg-annot-bracket-size` | `8px` | Layout / Spatial Grid Token |
| `--fullscreen-ruler-reveal-inset` | `0%` | Dimension / Scale Token |
| `--project-surface` | `#EEEBE4` | Canvas / Surface Token |
| `--scene-clip-left` | `100%` | Dimension / Scale Token |
| `--bhp-caption-row-height` | `44px` | Layout / Spatial Grid Token |
| `--bhp-caption-top-padding` | `16px` | Layout / Spatial Grid Token |
| `--card-slot` | `max(300px, 25%)` | Dimension / Scale Token |
| `--ruler-height` | `30px` | Layout / Spatial Grid Token |
| `--ruler-label-top` | `30px` | Dimension / Scale Token |
| `--bento-title-size` | `clamp(5rem, min(16vw, 15vh), 8rem)` | Layout / Spatial Grid Token |
| `--stack-unit` | `40px` | Dimension / Scale Token |
| `--www-dbydt-space-bg` | `#eeebe4` | Canvas Substrate (from live computed `html` `background-color` (`computed_styles.json`)) |
| `--www-dbydt-space-ink` | `#000000` | Primary Typography Ink (computed-derived) |
| `--www-dbydt-space-surface` | `#e2dfd9` | Surface Substrate (computed-derived) |
| `--www-dbydt-space-accent` | `#2b2b2b` | Interactive Accent (computed-derived) |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Segoe UI`.
- **Primary Body Stack**: `Segoe UI`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 32px`, `line-height: normal`, `font-weight: 700`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 24px`, `line-height: normal`, `font-weight: 700`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 10px`, `line-height: 1.4`, `font-weight: 300`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); CSS variables `--bhp-caption-row-height: 44px`, `--bhp-caption-top-padding: 16px`, `--ruler-label-top: 30px`.

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.16,1,.3,1)`, `cubic-bezier(.3,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.pg-annot`**: `transition: opacity .3s ease` extracted from `www-dbydt-space` stylesheet.
- **Selector `.pg-annot-brackets`**: `transition: opacity .16s ease` extracted from `www-dbydt-space` stylesheet.
- **Selector `.nav-open-hint`**: `transition: opacity .18s ease` extracted from `www-dbydt-space` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.16,1,.3,1)`)**: Governs interactive state transitions across `<header>` and `<main#seo-content:nth(3)>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`, `WebGL/Canvas`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Deebak Tamilmani · Design Portfolio        │
│ ====================================================================== │
│ [ <header> (1440px)                   | Hues of Al'Ula · A Street Wi ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <main#seo-content> (w=1440px)                          | │
│ | H1: Deebak Tamilmani · Design Portfolio                            | │
│ | Substrate: #eeebe4 | Ink: #000000 | Accent: #2b2b2b                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<main#seo-content:nth(3)>) max-w: 1440px            | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Experience and education     |  | Projects                     | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<main#seo-content:nth(4)>) — Research               | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer>            ) | https://www.dbydt.space              │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 3px)        │
│ ====================================================================== │
│ [ HEADER BAR (<header>                ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<main#seo-content>) — 390px Vertical Lead              | │
│ | H1: Deebak Tamilmani · Design Portfolio                            | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<main#seo-content:nth() — 1-Col Stack              | │
│ | [ Item 1: Experience and education                               ] | │
│ | [ Item 2: Projects                                               ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<main#seo-content:nth(4)) — 1-Col (Research)         | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer>            ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header> — `www-dbydt-space`)**:
   - Landmark `<header>` landmark (`1440px`) hosting `Deebak Tamilmani · Design Portfolio` navigation (`Hues of Al'Ula · A Street Within · Olakh · Atmos & Aura · Club & Courts`), DOM attributes (`data-target="www-dbydt-space"`), and stylesheet rule `html { -webkit-text-size-adjust:100%;text-size-adjust:100% }`.
2. **Hero Stage & Focal Lead (<main#seo-content> — `Deebak Tamilmani · Design Portfoli`)**:
   - Landmark `<main id="seo-content">` presenting display lead `Deebak Tamilmani · Design Portfolio` and copy excerpt *"Over the years, I have worked on many projects. Some were built, "* over `#eeebe4` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<main#seo-content:nth(3)> — `Experience and education`)**:
   - Landmark `<main id="seo-content">` rendering section `Experience and education` with copy *"Hues of Al'Ula is a farm dwelling in the Cultural Oasis of Al'Ula"*, asset references (`GeistPixel-Square.woff2`, `LayGrotesk-Semibold.woff`, `index-D-WeTtGt.css`, `App-DUS-WOWB.css`), and grid rule `.nav-scroll-spacer { width:1px;pointer-events:none;visibility:hidden }`.
4. **Interactive Detail & Feature Matrix (<main#seo-content:nth(4)> — `Projects`)**:
   - Landmark `<main id="seo-content">` framing `Projects` and `Research` (*"A Street Within is an office for a real estate developer in Ahmed"*) with `#e2dfd9` surface cards, `#2b2b2b` accents, and `html.lenis.lenis-stopped { overflow:hidden }`.
5. **Colophon & Global Directory Footer (<footer> — `https://www.dbydt.space`)**:
   - Landmark `<footer>` landmark anchoring `Deebak Tamilmani · Design Portfo` footer links (`Hues of Al'Ula · A Street Within · Olakh · Atmos & Aura · Club & Courts`), copy *"Olakh , the Marathi word for identity, reimagines the Pre-Em"*, and `#dbd8d2` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Hero` · sticky/fixed elements: `2`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-dbydt-space (Deebak Tamilmani · Design Portfolio)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-dbydt-space` (**Deebak Tamilmani · Design Portfolio** — `https://www.dbydt.space`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#eeebe4` / `#2b2b2b`).
- **Identity & Domain Context**: Design portfolio of Deebak Tamilmani. Fragments of architecture and design projects, held as memory rather than archive, drawn in real ti...
- **Primary Substrate**: `#eeebe4` (live computed `html` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#2b2b2b`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#eeebe4` (live computed `html` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#2b2b2b` accents.
  - **Grounded Typographic Hierarchy**: Uses `Segoe UI` across display (`Deebak Tamilmani · Design Portfolio`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 3px`, padding `8px`) with `cubic-bezier(.16,1,.3,1)` easing and Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-dbydt-space` in your global stylesheet:

:root {
  /* Deebak Tamilmani · Design Portfolio (www-dbydt-space) — Live-Grounded CSS Variables */
  --pg-annot-mark-thickness: 1.5px; /* Dimension / Scale Token (www-dbydt-space) */
  --pg-annot-bracket-size: 8px; /* Layout / Spatial Grid Token (www-dbydt-space) */
  --fullscreen-ruler-reveal-inset: 0%; /* Dimension / Scale Token (www-dbydt-space) */
  --project-surface: #EEEBE4; /* Canvas / Surface Token (www-dbydt-space) */
  --scene-clip-left: 100%; /* Dimension / Scale Token (www-dbydt-space) */
  --bhp-caption-row-height: 44px; /* Layout / Spatial Grid Token (www-dbydt-space) */
  --bhp-caption-top-padding: 16px; /* Layout / Spatial Grid Token (www-dbydt-space) */
  --card-slot: max(300px, 25%); /* Dimension / Scale Token (www-dbydt-space) */
  --ruler-height: 30px; /* Layout / Spatial Grid Token (www-dbydt-space) */
  --ruler-label-top: 30px; /* Dimension / Scale Token (www-dbydt-space) */
  --bento-title-size: clamp(5rem, min(16vw, 15vh), 8rem); /* Layout / Spatial Grid Token (www-dbydt-space) */
  --stack-unit: 40px; /* Dimension / Scale Token (www-dbydt-space) */
  --www-dbydt-space-bg: #eeebe4; /* Canvas Substrate (from live computed `html` `background-color` (`computed_styles.json`)) (www-dbydt-space) */
  --www-dbydt-space-ink: #000000; /* Primary Typography Ink (computed-derived) (www-dbydt-space) */
  --www-dbydt-space-surface: #e2dfd9; /* Surface Substrate (computed-derived) (www-dbydt-space) */
  --www-dbydt-space-accent: #2b2b2b; /* Interactive Accent (computed-derived) (www-dbydt-space) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#eeebe4` — grounded in live computed `html` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in `.bento-hello-nav-socials { color: #000000 }`
- **Elevated Surface / Card Substrate**: `#e2dfd9` — grounded in calibrated elevated surface step over live computed `html` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#2b2b2b` — grounded in `.bento-hello-open-btn.is-active { background: #2b2b2b }`
- **Secondary / Muted Copy**: `#2b2b2b` — grounded in `.bento-hello-card { color: #2b2b2b }`
- **Structural Hairline Border**: `#dbd8d2` — grounded in `.bento-skills-grid-row.is-group... { border-top: #dbd8d2 }`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` viewport stage)
- **Padding & Gutters**: `8px` lateral canvas padding with `3px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 3px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `8px` horizontal padding
- **Media Queries**: `@media (prefers-reduced-motion:reduce)`
- **Corner Radii**: `50%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Segoe UI`
- **Body Font Stack**: `Segoe UI`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 32px`, `line-height: normal`, `font-weight: 700`)
- **H2 Section Rule**: live computed `h2` (`font-size: 24px`, `line-height: normal`, `font-weight: 700`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 10px`, `line-height: 1.4`, `font-weight: 300`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); CSS variables `--bhp-caption-row-height: 44px`, `--bhp-caption-top-padding: 16px`, `--ruler-label-top: 30px`

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-dbydt-space` (`Deebak Tamilmani · Design Portfolio`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header> — `www-dbydt-space`)**:
   - DOM & Selectors: Landmark `<header>` landmark (`1440px`) hosting `Deebak Tamilmani · Design Portfolio` navigation (`Hues of Al'Ula · A Street Within · Olakh · Atmos & Aura · Club & Courts`), DOM attributes (`data-target="www-dbydt-space"`), and stylesheet rule `html { -webkit-text-size-adjust:100%;text-size-adjust:100% }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header> — www-dbydt-space)** (`www-dbydt-space`) adapts across `@media (prefers-reduced-motion:reduce)` with `cubic-bezier(.16,1,.3,1)`, `cubic-bezier(.3,0,.2,1)`, `cubic-bezier(.4,0,.2,1)` transitions and links `Hues of Al'Ula · A Street Within · Olakh · Atmos & Aura · Club & Courts`.
2. **Hero Stage & Focal Lead (<main#seo-content> — `Deebak Tamilmani · Design Portfoli`)**:
   - DOM & Selectors: Landmark `<main id="seo-content">` presenting display lead `Deebak Tamilmani · Design Portfolio` and copy excerpt *"Over the years, I have worked on many projects. Some were built, "* over `#eeebe4` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×872px` mobile) sets `#eeebe4` background with `#000000` headline `Deebak Tamilmani · Design Portfolio`.
3. **Primary Showcase & Content Grid (<main#seo-content:nth(3)> — `Experience and education`)**:
   - DOM & Selectors: Landmark `<main id="seo-content">` rendering section `Experience and education` with copy *"Hues of Al'Ula is a farm dwelling in the Cultural Oasis of Al'Ula"*, asset references (`GeistPixel-Square.woff2`, `LayGrotesk-Semibold.woff`, `index-D-WeTtGt.css`, `App-DUS-WOWB.css`), and grid rule `.nav-scroll-spacer { width:1px;pointer-events:none;visibility:hidden }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<main#seo-content:nth(3)> — Experience and education)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 3px`) on desktop and Single-column vertical stack at `390px` viewport width with `8px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<main#seo-content:nth(4)> — `Projects`)**:
   - DOM & Selectors: Landmark `<main id="seo-content">` framing `Projects` and `Research` (*"A Street Within is an office for a real estate developer in Ahmed"*) with `#e2dfd9` surface cards, `#2b2b2b` accents, and `html.lenis.lenis-stopped { overflow:hidden }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<main#seo-content:nth(4)> — Projects)** uses `50%` radii, `#2b2b2b` highlights, and assets (GeistPixel-Square.woff2, LayGrotesk-Semibold.woff, index-D-WeTtGt.css).
5. **Colophon & Global Directory Footer (<footer> — `https://www.dbydt.space`)**:
   - DOM & Selectors: Landmark `<footer>` landmark anchoring `Deebak Tamilmani · Design Portfo` footer links (`Hues of Al'Ula · A Street Within · Olakh · Atmos & Aura · Club & Courts`), copy *"Olakh , the Marathi word for identity, reimagines the Pre-Em"*, and `#dbd8d2` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer> — https://www.dbydt.space)** aligns to `1440px` (full-bleed `100%` viewport stage) with `8px` lateral canvas padding with `3px` grid gap and attributes (www-dbydt-space).

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Over the years, I have worked on many projects. Some were built, some were develop..."*
- Copy Excerpt 2: *"Hues of Al'Ula is a farm dwelling in the Cultural Oasis of Al'Ula, a landscape tha..."*
- Copy Excerpt 3: *"A Street Within is an office for a real estate developer in Ahmedabad, planned aro..."*
- Copy Excerpt 4: *"Olakh , the Marathi word for identity, reimagines the Pre-Embarkation Security Che..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.16,1,.3,1)`, `cubic-bezier(.3,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`
- **Extracted Stylesheet Rules (`www-dbydt-space`)**:
- `html { -webkit-text-size-adjust:100%;text-size-adjust:100% }`
- `.nav-scroll-spacer { width:1px;pointer-events:none;visibility:hidden }`
- `html.lenis.lenis-stopped { overflow:hidden }`
- `canvas { display:block }`
- `.pg-annot-plus { position:absolute;left:0;top:0;width:0;height:0;will-change:transform }`
- **Per-Selector Transition Rules**:
- **Selector `.pg-annot`**: `transition: opacity .3s ease` extracted from `www-dbydt-space` stylesheet.
- **Selector `.pg-annot-brackets`**: `transition: opacity .16s ease` extracted from `www-dbydt-space` stylesheet.
- **Selector `.nav-open-hint`**: `transition: opacity .18s ease` extracted from `www-dbydt-space` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.16,1,.3,1)`)**: Governs interactive state transitions across `<header>` and `<main#seo-content:nth(3)>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-dbydt-space`)**: Orchestrate `<main#seo-content>` (`Deebak Tamilmani · Design Portfolio`, `32.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.16,1,.3,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`www-dbydt-space`)**: Implement `wheel` progression up to `900px` across `1` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD + Lenis (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-dbydt-space`)**: Hero (0%).
- **Hover & State Micro-Physics (`www-dbydt-space`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<main#seo-content>` and `<main#seo-content:nth(3)>` with `cubic-bezier(.16,1,.3,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-dbydt-space`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Hero | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Hero | [mobile-step-01.webp](assets/mobile-step-01.webp) |

