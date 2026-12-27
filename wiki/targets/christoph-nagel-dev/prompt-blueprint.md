---
title: "UI Prompt Blueprint: christoph-nagel-dev"
date: 2026-12-27
captured_at: 2026-12-27
target: "christoph-nagel-dev"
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
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#080808` / `#ff4b3e`)"
---

# UI Design System & Master Generation Blueprint: christoph-nagel-dev

> **Christoph Nagel · Webentwickler, Fotograf & Videograf in Dorsten** (https://christoph-nagel.dev/) — Christoph Nagel aus Dorsten: Webentwicklung mit WordPress, HTML, CSS und JavaScript. Einblicke in eigene Projekte, Fotografie und Videogr...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Christoph Nagel · Webentwickler, Fotograf & Videograf in Dorsten** (`https://christoph-nagel.dev/`). Christoph Nagel aus Dorsten: Webentwicklung mit WordPress, HTML, CSS und JavaScript. Einblicke in eigene Projekte, Fotografie und Videogr...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#080808` / `#ff4b3e`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#080808` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#ff4b3e` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Anton` for display copy (`CHRISTOPH NAGEL Webentwickler, Fotog`) with `Manrope`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 28.8px`, padding `0.75rem`) with `cubic-bezier(0.19,1,0.22,1)` easing and GSAP Timeline & ScrollTrigger, HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `0.75rem` lateral canvas padding with `28.8px` grid gap.
- **Border Radius Scale**: `50%`, `999px`, `0.9rem`, `1.3rem`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 28.8px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `0.75rem` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-width: 901px) and (max-width: 1937px)`, `@media (max-width: 900px)`, `@media (max-width: 620px)`, `@media (prefers-reduced-motion: reduce)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#080808` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#111111` | `body { background: #111111 }` |
| **Interactive Accent / Highlight** | `#ff4b3e` | `var(--red)` in `:root` |
| **Secondary / Muted Copy** | `#f4f4f1` | live computed `nav` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#343434` | `var(--line)` in `:root` (`rgba(255, 255, 255, 0.18)`) |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--bg` | `#080808` | Canvas / Surface Token |
| `--text` | `#f4f4f1` | Typography Ink Token |
| `--muted` | `rgba(244, 244, 241, 0.68)` | Color / Atmospheric Token |
| `--line` | `rgba(255, 255, 255, 0.18)` | Color / Atmospheric Token |
| `--glass` | `rgba(12, 12, 12, 0.38)` | Color / Atmospheric Token |
| `--red` | `#ff4b3e` | Color / Atmospheric Token |
| `--safe-top` | `max(1.25rem, env(safe-area-inset-top))` | Dimension / Scale Token |
| `--safe-right` | `max(1.25rem, env(safe-area-inset-right))` | Dimension / Scale Token |
| `--safe-bottom` | `max(1.25rem, env(safe-area-inset-bottom))` | Dimension / Scale Token |
| `--safe-left` | `max(1.25rem, env(safe-area-inset-left))` | Dimension / Scale Token |
| `--cursor-x` | `-120px` | Dimension / Scale Token |
| `--cursor-y` | `-120px` | Dimension / Scale Token |
| `--cursor-size` | `3.75rem` | Layout / Spatial Grid Token |
| `--label-width` | `150px` | Layout / Spatial Grid Token |
| `--label-top` | `52%` | Dimension / Scale Token |
| `--label-z-index` | `40` | Elevation / Border Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Anton`.
- **Primary Body Stack**: `Manrope`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 187.2px`, `line-height: 1.08`, `font-weight: 400`); rule `.hero-title` (`font-size: clamp(4rem, 13vw, 12.8rem)`, `line-height: 0.84`, `letter-spacing: -0.005em`, `font-weight: 400`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 187.2px`, `line-height: 157.248px`, `font-weight: 400`, `letter-spacing: -0.936px`); rule `h2` (`font-size: clamp(2.25rem, 4.25vw, 4.7rem)`, `line-height: 1.15`, `letter-spacing: -0.018em`, `font-weight: 400`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: clamp(0.9rem, 1vw, 1rem)`, `line-height: 1.68`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); CSS variables `--label-width: 150px`, `--label-top: 52%`, `--label-z-index: 40`.

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.19,1,0.22,1)`, `cubic-bezier(.2,.75,.2,1)`, `cubic-bezier(.15,.62,.28,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.skip-link`**: `transition: transform 180ms ease` extracted from `christoph-nagel-dev` stylesheet.
- **Selector `.content-shade`**: `transition: opacity 700ms ease` extracted from `christoph-nagel-dev` stylesheet.
- **Selector `.site-nav button`**: `transition: color 120ms ease` extracted from `christoph-nagel-dev` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.19,1,0.22,1)`)**: Governs interactive state transitions across `<header.topbar>` and `<section.panel--content>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger, HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `GSAP/ScrollTrigger`, `WebGL/Canvas`.
- **Hover Physics (`primary_cta` · `Christoph Nagel`)**: `transform`: `none` -> `matrix(1, 0, 0, 1, 0, 0)` (`transition-duration: 0.2s, 0.2s, 0.2s`, `timing: ease, ease, ease`).
- **Route Transition Architecture**: First internal navigation (`/seo-schnelltest/`) measured as `direct` in `358ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Christoph Nagel · Webentwickler, Fotograf  │
│ ====================================================================== │
│ [ <header.topbar> (1400x64px)         | Kontakt                      ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.panel> (w=1440px)                             | │
│ | H1: CHRISTOPH NAGEL Webentwickler, Fotograf und Video...           | │
│ | Substrate: #080808 | Ink: #ffffff | Accent: #ff4b3e                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.panel--content>) max-w: 1440px             | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Christoph Nagel Webentwickle |  | Code. Kamera. Klartext.      | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.panel:nth(2)>) — Digitale Lösungen mit     | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.legal-links>) | https://christoph-nagel.dev/         │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 28.8px)     │
│ ====================================================================== │
│ [ HEADER BAR (<header.topbar>         ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.panel>) — 390px Vertical Lead                 | │
│ | H1: CHRISTOPH NAGEL Webentwickler, Fotograf und Video...           | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.panel--conten) — 1-Col Stack              | │
│ | [ Item 1: Christoph Nagel Webentwickler, Fotograf und Video...   ] | │
│ | [ Item 2: Code. Kamera. Klartext.                                ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.panel:nth(2)>) — 1-Col (Digitale Lösungen ) | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.legal-links>) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.topbar> — `christoph-nagel-dev`)**:
   - Landmark `<header class="topbar">` (`1400x64px`) hosting `Christoph Nagel · Webentwickler, Fot` navigation (`Kontakt`), DOM attributes (`data-section="intro"`, `data-target="intro"`, `data-target="webentwicklung"`, `data-target="fotografie"`), and stylesheet rule `html { background: 080808; }`.
2. **Hero Stage & Focal Lead (<section.panel> — `CHRISTOPH NAGEL Webentwickler, Fot`)**:
   - Landmark `<section class="panel panel--intro">` presenting display lead `CHRISTOPH NAGEL Webentwickler, Fotograf und Video...` and copy excerpt *"Webentwickler, Fotograf und Videograf aus Dorsten im Ruhrgebiet"* over `#080808` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.panel--content> — `Christoph Nagel Webentwickler, Fot`)**:
   - Landmark `<section class="panel panel--content">` rendering section `Christoph Nagel Webentwickler, Fotograf und Video...` with copy *"Seit 2001 beschäftige ich mich mit Webdesign und Webentwicklung. "*, asset references (`intro.jpg`, `anton-v27-latin-regular.woff2`, `llms.txt`, `site.webmanifest`), and grid rule `button { font: inherit; }`.
4. **Interactive Detail & Feature Matrix (<section.panel:nth(2)> — `Code. Kamera. Klartext.`)**:
   - Landmark `<section class="panel panel--content">` framing `Code. Kamera. Klartext.` and `Digitale Lösungen mit Substanz` (*"Auf Just a Web-Developer teile ich eigene Projekte, praktische Co"*) with `#111111` surface cards, `#ff4b3e` accents, and `.skip-link:focus { transform: translateY(0); }`.
5. **Colophon & Global Directory Footer (<footer.legal-links> — `https://christoph-nagel.dev/`)**:
   - Landmark `<footer class="legal-links">` anchoring `Christoph Nagel · Webentwickler,` footer links (`Kontakt`), copy *"Gute Webentwicklung beginnt für mich nicht mit der ersten Ze"*, and `#343434` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `CHRISTOPH NAGEL Webentwickler, Fotograf und Video...` · sticky/fixed elements: `4`
- **Step 02** (`y=0px`, `8%`): Active landmark `CHRISTOPH NAGEL Webentwickler, Fotograf und Video...` · sticky/fixed elements: `5`
- **Step 03** (`y=0px`, `17%`): Active landmark `CHRISTOPH NAGEL Webentwickler, Fotograf und Video...` · sticky/fixed elements: `5`
- **Step 04** (`y=0px`, `25%`): Active landmark `Digitale Lösungen mit Substanz` · sticky/fixed elements: `5`
- **Step 05** (`y=0px`, `33%`): Active landmark `#webentwicklung` · sticky/fixed elements: `5`
- **Step 06** (`y=0px`, `42%`): Active landmark `Ein klarer Blick für den richtigen Moment` · sticky/fixed elements: `5`
- **Step 07** (`y=0px`, `50%`): Active landmark `Ein klarer Blick für den richtigen Moment` · sticky/fixed elements: `5`
- **Step 08** (`y=0px`, `58%`): Active landmark `Bewegung mit Konzept` · sticky/fixed elements: `5`

### Multi-Page Internal Route Map
- **Other Route (`/seo-schnelltest/`)**: `https://christoph-nagel.dev/seo-schnelltest/` — H1: `Bereit für Suchmaschinen und KI?`, scrollHeight `900px`, transition `direct` (`358ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: christoph-nagel-dev (Christoph Nagel · Webentwickler, Fotograf & Videograf in Dorsten)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `christoph-nagel-dev` (**Christoph Nagel · Webentwickler, Fotograf & Videograf in Dorsten** — `https://christoph-nagel.dev/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#080808` / `#ff4b3e`).
- **Identity & Domain Context**: Christoph Nagel aus Dorsten: Webentwicklung mit WordPress, HTML, CSS und JavaScript. Einblicke in eigene Projekte, Fotografie und Videogr...
- **Primary Substrate**: `#080808` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#ff4b3e`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#080808` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#ff4b3e` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Anton` for display copy (`CHRISTOPH NAGEL Webentwickler, Fotog`) with `Manrope`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 28.8px`, padding `0.75rem`) with `cubic-bezier(0.19,1,0.22,1)` easing and GSAP Timeline & ScrollTrigger, HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `christoph-nagel-dev` in your global stylesheet:

:root {
  /* Christoph Nagel · Webentwickler, Fotograf & Videograf in Dorsten (christoph-nagel-dev) — Live-Grounded CSS Variables */
  --bg: #080808; /* Canvas / Surface Token (christoph-nagel-dev) */
  --text: #f4f4f1; /* Typography Ink Token (christoph-nagel-dev) */
  --muted: rgba(244, 244, 241, 0.68); /* Color / Atmospheric Token (christoph-nagel-dev) */
  --line: rgba(255, 255, 255, 0.18); /* Color / Atmospheric Token (christoph-nagel-dev) */
  --glass: rgba(12, 12, 12, 0.38); /* Color / Atmospheric Token (christoph-nagel-dev) */
  --red: #ff4b3e; /* Color / Atmospheric Token (christoph-nagel-dev) */
  --safe-top: max(1.25rem, env(safe-area-inset-top)); /* Dimension / Scale Token (christoph-nagel-dev) */
  --safe-right: max(1.25rem, env(safe-area-inset-right)); /* Dimension / Scale Token (christoph-nagel-dev) */
  --safe-bottom: max(1.25rem, env(safe-area-inset-bottom)); /* Dimension / Scale Token (christoph-nagel-dev) */
  --safe-left: max(1.25rem, env(safe-area-inset-left)); /* Dimension / Scale Token (christoph-nagel-dev) */
  --cursor-x: -120px; /* Dimension / Scale Token (christoph-nagel-dev) */
  --cursor-y: -120px; /* Dimension / Scale Token (christoph-nagel-dev) */
  --cursor-size: 3.75rem; /* Layout / Spatial Grid Token (christoph-nagel-dev) */
  --label-width: 150px; /* Layout / Spatial Grid Token (christoph-nagel-dev) */
  --label-top: 52%; /* Dimension / Scale Token (christoph-nagel-dev) */
  --label-z-index: 40; /* Elevation / Border Token (christoph-nagel-dev) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#080808` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#111111` — grounded in `body { background: #111111 }`
- **Interactive Accent / Highlight**: `#ff4b3e` — grounded in `var(--red)` in `:root`
- **Secondary / Muted Copy**: `#f4f4f1` — grounded in live computed `nav` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#343434` — grounded in `var(--line)` in `:root` (`rgba(255, 255, 255, 0.18)`)

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `0.75rem` lateral canvas padding with `28.8px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 28.8px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `0.75rem` horizontal padding
- **Media Queries**: `@media (min-width: 901px) and (max-width: 1937px)`, `@media (max-width: 900px)`, `@media (max-width: 620px)`, `@media (prefers-reduced-motion: reduce)`
- **Corner Radii**: `50%`, `999px`, `0.9rem`, `1.3rem`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Anton`
- **Body Font Stack**: `Manrope`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 187.2px`, `line-height: 1.08`, `font-weight: 400`); rule `.hero-title` (`font-size: clamp(4rem, 13vw, 12.8rem)`, `line-height: 0.84`, `letter-spacing: -0.005em`, `font-weight: 400`)
- **H2 Section Rule**: live computed `h2` (`font-size: 187.2px`, `line-height: 157.248px`, `font-weight: 400`, `letter-spacing: -0.936px`); rule `h2` (`font-size: clamp(2.25rem, 4.25vw, 4.7rem)`, `line-height: 1.15`, `letter-spacing: -0.018em`, `font-weight: 400`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: clamp(0.9rem, 1vw, 1rem)`, `line-height: 1.68`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); CSS variables `--label-width: 150px`, `--label-top: 52%`, `--label-z-index: 40`

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `christoph-nagel-dev` (`Christoph Nagel · Webentwickler, Fotograf & Videograf in Dorsten`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.topbar> — `christoph-nagel-dev`)**:
   - DOM & Selectors: Landmark `<header class="topbar">` (`1400x64px`) hosting `Christoph Nagel · Webentwickler, Fot` navigation (`Kontakt`), DOM attributes (`data-section="intro"`, `data-target="intro"`, `data-target="webentwicklung"`, `data-target="fotografie"`), and stylesheet rule `html { background: 080808; }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.topbar> — christoph-nagel-dev)** (`christoph-nagel-dev`) adapts across `@media (min-width: 901px) and (max-width: 1937px)`, `@media (max-width: 900px)`, `@media (max-width: 620px)`, `@media (prefers-reduced-motion: reduce)` with `cubic-bezier(0.19,1,0.22,1)`, `cubic-bezier(.2,.75,.2,1)`, `cubic-bezier(.15,.62,.28,1)` transitions and links `Kontakt`.
2. **Hero Stage & Focal Lead (<section.panel> — `CHRISTOPH NAGEL Webentwickler, Fot`)**:
   - DOM & Selectors: Landmark `<section class="panel panel--intro">` presenting display lead `CHRISTOPH NAGEL Webentwickler, Fotograf und Video...` and copy excerpt *"Webentwickler, Fotograf und Videograf aus Dorsten im Ruhrgebiet"* over `#080808` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×872px` mobile) sets `#080808` background with `#ffffff` headline `CHRISTOPH NAGEL Webentwickler, Fotograf und Video...`.
3. **Primary Showcase & Content Grid (<section.panel--content> — `Christoph Nagel Webentwickler, Fot`)**:
   - DOM & Selectors: Landmark `<section class="panel panel--content">` rendering section `Christoph Nagel Webentwickler, Fotograf und Video...` with copy *"Seit 2001 beschäftige ich mich mit Webdesign und Webentwicklung. "*, asset references (`intro.jpg`, `anton-v27-latin-regular.woff2`, `llms.txt`, `site.webmanifest`), and grid rule `button { font: inherit; }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.panel--content> — Christoph Nagel Webentwickler, Fot)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 28.8px`) on desktop and Single-column vertical stack at `390px` viewport width with `0.75rem` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.panel:nth(2)> — `Code. Kamera. Klartext.`)**:
   - DOM & Selectors: Landmark `<section class="panel panel--content">` framing `Code. Kamera. Klartext.` and `Digitale Lösungen mit Substanz` (*"Auf Just a Web-Developer teile ich eigene Projekte, praktische Co"*) with `#111111` surface cards, `#ff4b3e` accents, and `.skip-link:focus { transform: translateY(0); }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.panel:nth(2)> — Code. Kamera. Klartext.)** uses `50%`, `999px`, `0.9rem`, `1.3rem` radii, `#ff4b3e` highlights, and assets (intro.jpg, anton-v27-latin-regular.woff2, llms.txt).
5. **Colophon & Global Directory Footer (<footer.legal-links> — `https://christoph-nagel.dev/`)**:
   - DOM & Selectors: Landmark `<footer class="legal-links">` anchoring `Christoph Nagel · Webentwickler,` footer links (`Kontakt`), copy *"Gute Webentwicklung beginnt für mich nicht mit der ersten Ze"*, and `#343434` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.legal-links> — https://christoph-nagel.dev/)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `0.75rem` lateral canvas padding with `28.8px` grid gap and attributes (data-section="intro", data-target="intro", data-target="webentwicklung").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Webentwickler, Fotograf und Videograf aus Dorsten im Ruhrgebiet"*
- Copy Excerpt 2: *"Seit 2001 beschäftige ich mich mit Webdesign und Webentwicklung. Seit 2014 arbeite..."*
- Copy Excerpt 3: *"Auf Just a Web-Developer teile ich eigene Projekte, praktische Code-Beispiele und..."*
- Copy Excerpt 4: *"Gute Webentwicklung beginnt für mich nicht mit der ersten Zeile Code, sondern mit..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.19,1,0.22,1)`, `cubic-bezier(.2,.75,.2,1)`, `cubic-bezier(.15,.62,.28,1)`
- **Extracted Stylesheet Rules (`christoph-nagel-dev`)**:
- `html { background: 080808; }`
- `button { font: inherit; }`
- `.skip-link:focus { transform: translateY(0); }`
- `.site-shell { position: relative; isolation: isolate; overflow: hidden; background: 0a... }`
- `.video-stage { z-index: -2; overflow: hidden; background: 101010; }`
- **Per-Selector Transition Rules**:
- **Selector `.skip-link`**: `transition: transform 180ms ease` extracted from `christoph-nagel-dev` stylesheet.
- **Selector `.content-shade`**: `transition: opacity 700ms ease` extracted from `christoph-nagel-dev` stylesheet.
- **Selector `.site-nav button`**: `transition: color 120ms ease` extracted from `christoph-nagel-dev` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.19,1,0.22,1)`)**: Governs interactive state transitions across `<header.topbar>` and `<section.panel--content>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger, HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`christoph-nagel-dev`)**: Orchestrate `<section.panel>` (`CHRISTOPH NAGEL Webentwickler, Fo...`, `187.2px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.19,1,0.22,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`christoph-nagel-dev`)**: Implement `wheel` progression up to `900px` across `8` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`christoph-nagel-dev`)**: CHRISTOPH NAGEL Webentwickl... (0%) -> CHRISTOPH NAGEL Webentwickl... (8%) -> CHRISTOPH NAGEL Webentwickl... (17%) -> Digitale Lösungen mit Substanz (25%) -> #webentwicklung (33%) -> Ein klarer Blick für den ri... (42%) -> Ein klarer Blick für den ri... (50%) -> Bewegung mit Konzept (58%).
- **Hover Micro-Interaction (`christoph-nagel-dev` · `primary_cta`)**: Animate `transform` with `0.2s, 0.2s, 0.2s ease, ease, ease` (`whileHover` / `whileTap`).
- **Multi-Page Routes (`christoph-nagel-dev`)**: Scaffold internal routes `/seo-schnelltest/` (other, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `christoph-nagel-dev`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | CHRISTOPH NAGEL Webentwickler, Fotograf und V... | `4` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `0px` | `8%` | CHRISTOPH NAGEL Webentwickler, Fotograf und V... | `5` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `0px` | `17%` | CHRISTOPH NAGEL Webentwickler, Fotograf und V... | `5` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `0px` | `25%` | Digitale Lösungen mit Substanz | `5` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `0px` | `33%` | #webentwicklung | `5` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `0px` | `42%` | Ein klarer Blick für den richtigen Moment | `5` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `0px` | `50%` | Ein klarer Blick für den richtigen Moment | `5` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `0px` | `58%` | Bewegung mit Konzept | `5` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | CHRISTOPH NAGEL Webentwickler, Fotograf u... | [mobile-step-01.webp](assets/mobile-step-01.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `other` | `https://christoph-nagel.dev/seo-schnelltest/` | Bereit für Suchmaschinen und KI? | `900px` | `direct` (`358ms`) | [subpage-01-seo-schnelltest.webp](assets/subpage-01-seo-schnelltest.webp) |

