---
title: "UI Prompt Blueprint: davidcata-com_en-musica"
date: 2026-12-27
captured_at: 2026-12-27
target: "davidcata-com_en-musica"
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
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#f2eee7` / `#18110b`)"
---

# UI Design System & Master Generation Blueprint: davidcata-com_en-musica

> **Music — “Queridos todos:” and “Origen”, by David Catá** (https://davidcata.com/en/musica/) — The music of David Catá: his new album “Queridos todos:” (20 November 2026), pre-order signed and dedicated, and the instrumental album “...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Music — “Queridos todos:” and “Origen”, by David Catá** (`https://davidcata.com/en/musica/`). The music of David Catá: his new album “Queridos todos:” (20 November 2026), pre-order signed and dedicated, and the instrumental album “...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#f2eee7` / `#18110b`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f2eee7` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#18110b` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Fraunces` for display copy (`Queridos todos:`) with `Karla` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `72rem` container bounds (`gap: 32px`, padding `1.5rem`) with `cubic-bezier(0,0,.2,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=14400px` / doc `15937px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `72rem` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `1.5rem` lateral canvas padding with `32px` grid gap.
- **Border Radius Scale**: `0.25rem`, `1rem`, `14px`, `3px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 72rem`, `gap: 32px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `1.5rem` horizontal padding.
- **Extracted CSS Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (min-width:768px)`, `@media (max-width:767px)`, `@media (max-width:639px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f2eee7` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#cc8b3d` | live computed `button` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#18110b` | live computed `button` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#171512` | live computed `main` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#dcd8d2` | `.nav-posado { border-bottom: #dcd8d2 }` |
| **Variable Token (`--tinta-pluma`)** | `#1f3a78` | `var(--tinta-pluma)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--f-titular` | `"Fraunces",Georgia,serif` | Dimension / Scale Token |
| `--f-texto` | `"Karla",system-ui,sans-serif` | Typography Ink Token |
| `--papel` | `242 238 231` | Design System Custom Token |
| `--sala` | `10 9 8` | Design System Custom Token |
| `--hilo` | `158 43 37` | Design System Custom Token |
| `--renglon` | `2.25rem` | Dimension / Scale Token |
| `--tinta-pluma` | `#1f3a78` | Canvas / Surface Token |
| `--f-mano` | `"Caveat","Caveat Fallback"` | Design System Custom Token |
| `--marca` | `29, 185, 84` | Design System Custom Token |
| `--movil` | `0% 50%` | Dimension / Scale Token |
| `--pos` | `50% 50%` | Dimension / Scale Token |
| `--acento` | `204, 139, 61` | Design System Custom Token |
| `--davidcata-com-en-bg` | `#f2eee7` | Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) |
| `--davidcata-com-en-ink` | `#000000` | Primary Typography Ink (computed-derived) |
| `--davidcata-com-en-surface` | `#cc8b3d` | Surface Substrate (computed-derived) |
| `--davidcata-com-en-accent` | `#18110b` | Interactive Accent (computed-derived) |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Fraunces`.
- **Primary Body Stack**: `Karla`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 168px`, `line-height: 151.2px`, `font-weight: 300`, `letter-spacing: -7.56px`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 83.2px`, `line-height: 81.536px`, `font-weight: 300`, `letter-spacing: -3.744px`); rule `h2` (`font-size: 1.55rem`, `line-height: 1.15`, `letter-spacing: -.02em`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`line-height: inherit`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(.4,0,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.carta-papel`**: `transition: transform 1.4s cubic-bezier(0,0,.2,1),opacity 1.4s ease` extracted from `davidcata-com_en-musica` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0,0,.2,1)`)**: Governs interactive state transitions across `<header.mundo-calido>` and `<section.overflow-clip>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `15937px`, deepest scrollY reached `14400px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `WebGL/Canvas`.
- **Hover Physics (`primary_cta` · `Music`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Interactive Control Probe (`tab` · `Origen Album · 2023 · 12 tracks`)**: Triggered visual diff `16.44` (attr `false -> true`, captured in `assets/state-interactive.webp`).
- **Route Transition Architecture**: First internal navigation (`/en/musica/arriba-tutto/`) measured as `MPA` in `1096ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Music — “Queridos todos:” and “Origen”, by │
│ ====================================================================== │
│ [ <header.mundo-calido> (1440x80px)   | In cinemas · Albums ▾ · Orig ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.h-hero> (w=1440px)                            | │
│ | H1: Queridos todos:                                                | │
│ | Substrate: #f2eee7 | Ink: #000000 | Accent: #18110b                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.overflow-clip>) max-w: 72rem               | │
│ | +------------------------------+  +------------------------------+ | │
│ | | His theme in “Arriba Tutto”  |  | Three ways to experience it  | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.border-t>) — Two albums. One memor         | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.bg-papel>   ) | https://davidcata.com/en/musica/     │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 32px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.mundo-calido>   ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.h-hero>) — 390px Vertical Lead                | │
│ | H1: Queridos todos:                                                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.overflow-clip) — 1-Col Stack              | │
│ | [ Item 1: His theme in “Arriba Tutto”                            ] | │
│ | [ Item 2: Three ways to experience it                            ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.border-t>) — 1-Col (Two albums. One me)     | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.bg-papel>   ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.mundo-calido> — `davidcata-com_en-musica`)**:
   - Landmark `<header class="mundo-calido mundo-musica">` (`1440x80px`) hosting `Music — “Queridos todos:” and “Orige` navigation (`In cinemas · Albums ▾ · Origen Album · 2023 · Listen · Concerts`), DOM attributes (`data-umami-event="cabecera-en-cines"`, `data-menu-movil="true"`, `data-umami-event="musica-fragmento-quer..."`, `data-umami-event="musica-hero-tema-quer..."`), and stylesheet rule `body { margin:0;line-height:inherit }`.
2. **Hero Stage & Focal Lead (<section.h-hero> — `Queridos todos:`)**:
   - Landmark `<section class="h-hero relative">` presenting display lead `Queridos todos:` and copy excerpt *"DAVID CATÁ · NEW ALBUM · 20.11.2026"* over `#f2eee7` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.overflow-clip> — `His theme in “Arriba Tutto”`)**:
   - Landmark `<section class="overflow-clip pb-14">` rendering section `His theme in “Arriba Tutto”` with copy *"Queridos todos: New album · 20.11.2026"*, asset references (`6ba5f591ae6c56f6-s.p.woff2`, `af4bf8399d1aacdf-s.p.woff2`, `b7ae23d8a9c319da-s.p.woff2`, `cd-queridos-limpio-240.webp`), and grid rule `small { font-size:80% }`.
4. **Interactive Detail & Feature Matrix (<section.border-t> — `Three ways to experience it`)**:
   - Landmark `<section class="border-t py-20">` framing `Three ways to experience it` and `Two albums. One memory.` (*"New album · 20.11.2026"*) with `#cc8b3d` surface cards, `#18110b` accents, and `sub { bottom:-.25em }`.
5. **Colophon & Global Directory Footer (<footer.bg-papel> — `https://davidcata.com/en/musica/`)**:
   - Landmark `<footer class="bg-papel text-tinta">` anchoring `Music — “Queridos todos:” and “O` footer links (`In cinemas · Albums ▾ · Origen Album · 2023 · Listen · Concerts`), copy *"Origen Album · 2023"*, and `#dcd8d2` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Queridos todos:` · sticky/fixed elements: `2`
- **Step 02** (`y=850px`, `6%`): Active landmark `His theme in “Arriba Tutto”` · sticky/fixed elements: `2`
- **Step 03** (`y=3400px`, `23%`): Active landmark `#escuchar` · sticky/fixed elements: `3`
- **Step 04** (`y=5950px`, `40%`): Active landmark `Section @ 40%` · sticky/fixed elements: `3`
- **Step 05** (`y=8500px`, `57%`): Active landmark `Queridos todos:` · sticky/fixed elements: `3`
- **Step 06** (`y=11050px`, `73%`): Active landmark `Origen` · sticky/fixed elements: `3`
- **Step 07** (`y=13600px`, `90%`): Active landmark `Let’s talk` · sticky/fixed elements: `3`
- **Step 08** (`y=14400px`, `96%`): Active landmark `Hear about concerts and new music` · sticky/fixed elements: `3`

### Multi-Page Internal Route Map
- **Detail Route (`/en/musica/arriba-tutto/`)**: `https://davidcata.com/en/musica/arriba-tutto/` — H1: `His theme in the film`, scrollHeight `5769px`, transition `MPA` (`1096ms`)
- **Detail Route (`/en/musica/conciertos/`)**: `https://davidcata.com/en/musica/conciertos/` — H1: `Concerts`, scrollHeight `7463px`, transition `direct` (`216ms`)
- **Detail Route (`/en/musica/cine/`)**: `https://davidcata.com/en/musica/cine/` — H1: `Music for images`, scrollHeight `9742px`, transition `direct` (`473ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: davidcata-com_en-musica (Music — “Queridos todos:” and “Origen”, by David Catá)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `davidcata-com_en-musica` (**Music — “Queridos todos:” and “Origen”, by David Catá** — `https://davidcata.com/en/musica/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#f2eee7` / `#18110b`).
- **Identity & Domain Context**: The music of David Catá: his new album “Queridos todos:” (20 November 2026), pre-order signed and dedicated, and the instrumental album “...
- **Primary Substrate**: `#f2eee7` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#18110b`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f2eee7` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#18110b` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Fraunces` for display copy (`Queridos todos:`) with `Karla` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `72rem` container bounds (`gap: 32px`, padding `1.5rem`) with `cubic-bezier(0,0,.2,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `davidcata-com_en-musica` in your global stylesheet:

:root {
  /* Music — “Queridos todos:” and “Origen”, by David Catá (davidcata-com_en-musica) — Live-Grounded CSS Variables */
  --f-titular: "Fraunces",Georgia,serif; /* Dimension / Scale Token (davidcata-com_en-musica) */
  --f-texto: "Karla",system-ui,sans-serif; /* Typography Ink Token (davidcata-com_en-musica) */
  --papel: 242 238 231; /* Design System Custom Token (davidcata-com_en-musica) */
  --sala: 10 9 8; /* Design System Custom Token (davidcata-com_en-musica) */
  --hilo: 158 43 37; /* Design System Custom Token (davidcata-com_en-musica) */
  --renglon: 2.25rem; /* Dimension / Scale Token (davidcata-com_en-musica) */
  --tinta-pluma: #1f3a78; /* Canvas / Surface Token (davidcata-com_en-musica) */
  --f-mano: "Caveat","Caveat Fallback"; /* Design System Custom Token (davidcata-com_en-musica) */
  --marca: 29, 185, 84; /* Design System Custom Token (davidcata-com_en-musica) */
  --movil: 0% 50%; /* Dimension / Scale Token (davidcata-com_en-musica) */
  --pos: 50% 50%; /* Dimension / Scale Token (davidcata-com_en-musica) */
  --acento: 204, 139, 61; /* Design System Custom Token (davidcata-com_en-musica) */
  --davidcata-com-en-bg: #f2eee7; /* Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) (davidcata-com_en-musica) */
  --davidcata-com-en-ink: #000000; /* Primary Typography Ink (computed-derived) (davidcata-com_en-musica) */
  --davidcata-com-en-surface: #cc8b3d; /* Surface Substrate (computed-derived) (davidcata-com_en-musica) */
  --davidcata-com-en-accent: #18110b; /* Interactive Accent (computed-derived) (davidcata-com_en-musica) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#f2eee7` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#cc8b3d` — grounded in live computed `button` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#18110b` — grounded in live computed `button` `color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#171512` — grounded in live computed `main` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#dcd8d2` — grounded in `.nav-posado { border-bottom: #dcd8d2 }`
- **Variable Token (`--tinta-pluma`)**: `#1f3a78` — grounded in `var(--tinta-pluma)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `72rem` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `1.5rem` lateral canvas padding with `32px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 72rem`, `gap: 32px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `1.5rem` horizontal padding
- **Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (min-width:768px)`, `@media (max-width:767px)`, `@media (max-width:639px)`
- **Corner Radii**: `0.25rem`, `1rem`, `14px`, `3px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Fraunces`
- **Body Font Stack**: `Karla`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1` (`font-size: 168px`, `line-height: 151.2px`, `font-weight: 300`, `letter-spacing: -7.56px`)
- **H2 Section Rule**: live computed `h2` (`font-size: 83.2px`, `line-height: 81.536px`, `font-weight: 300`, `letter-spacing: -3.744px`); rule `h2` (`font-size: 1.55rem`, `line-height: 1.15`, `letter-spacing: -.02em`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`line-height: inherit`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `davidcata-com_en-musica` (`Music — “Queridos todos:” and “Origen”, by David Catá`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.mundo-calido> — `davidcata-com_en-musica`)**:
   - DOM & Selectors: Landmark `<header class="mundo-calido mundo-musica">` (`1440x80px`) hosting `Music — “Queridos todos:” and “Orige` navigation (`In cinemas · Albums ▾ · Origen Album · 2023 · Listen · Concerts`), DOM attributes (`data-umami-event="cabecera-en-cines"`, `data-menu-movil="true"`, `data-umami-event="musica-fragmento-quer..."`, `data-umami-event="musica-hero-tema-quer..."`), and stylesheet rule `body { margin:0;line-height:inherit }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.mundo-calido> — davidcata-com_en-musica)** (`davidcata-com_en-musica`) adapts across `@media (prefers-reduced-motion:reduce)`, `@media (min-width:768px)`, `@media (max-width:767px)`, `@media (max-width:639px)` with `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(.4,0,.2,1)` transitions and links `In cinemas · Albums ▾ · Origen Album · 2023 · Listen · Concerts`.
2. **Hero Stage & Focal Lead (<section.h-hero> — `Queridos todos:`)**:
   - DOM & Selectors: Landmark `<section class="h-hero relative">` presenting display lead `Queridos todos:` and copy excerpt *"DAVID CATÁ · NEW ALBUM · 20.11.2026"* over `#f2eee7` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#f2eee7` background with `#000000` headline `Queridos todos:`.
3. **Primary Showcase & Content Grid (<section.overflow-clip> — `His theme in “Arriba Tutto”`)**:
   - DOM & Selectors: Landmark `<section class="overflow-clip pb-14">` rendering section `His theme in “Arriba Tutto”` with copy *"Queridos todos: New album · 20.11.2026"*, asset references (`6ba5f591ae6c56f6-s.p.woff2`, `af4bf8399d1aacdf-s.p.woff2`, `b7ae23d8a9c319da-s.p.woff2`, `cd-queridos-limpio-240.webp`), and grid rule `small { font-size:80% }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.overflow-clip> — His theme in “Arriba Tutto”)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 72rem`, `gap: 32px`) on desktop and Single-column vertical stack at `390px` viewport width with `1.5rem` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.border-t> — `Three ways to experience it`)**:
   - DOM & Selectors: Landmark `<section class="border-t py-20">` framing `Three ways to experience it` and `Two albums. One memory.` (*"New album · 20.11.2026"*) with `#cc8b3d` surface cards, `#18110b` accents, and `sub { bottom:-.25em }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.border-t> — Three ways to experience it)** uses `0.25rem`, `1rem`, `14px`, `3px` radii, `#18110b` highlights, and assets (6ba5f591ae6c56f6-s.p.woff2, af4bf8399d1aacdf-s.p.woff2, b7ae23d8a9c319da-s.p.woff2).
5. **Colophon & Global Directory Footer (<footer.bg-papel> — `https://davidcata.com/en/musica/`)**:
   - DOM & Selectors: Landmark `<footer class="bg-papel text-tinta">` anchoring `Music — “Queridos todos:” and “O` footer links (`In cinemas · Albums ▾ · Origen Album · 2023 · Listen · Concerts`), copy *"Origen Album · 2023"*, and `#dcd8d2` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.bg-papel> — https://davidcata.com/en/musica/)** aligns to `72rem` (non-`@media` desktop container stylesheet rule) with `1.5rem` lateral canvas padding with `32px` grid gap and attributes (data-umami-event="cabecera-en-cines", data-menu-movil="true", data-umami-event="musica-fragmento-quer...").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"DAVID CATÁ · NEW ALBUM · 20.11.2026"*
- Copy Excerpt 2: *"Queridos todos: New album · 20.11.2026"*
- Copy Excerpt 3: *"New album · 20.11.2026"*
- Copy Excerpt 4: *"Origen Album · 2023"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(.4,0,.2,1)`
- **Extracted Stylesheet Rules (`davidcata-com_en-musica`)**:
- `body { margin:0;line-height:inherit }`
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `table { text-indent:0;border-color:inherit;border-collapse:collapse }`
- `progress { vertical-align:baseline }`
- **Per-Selector Transition Rules**:
- **Selector `.carta-papel`**: `transition: transform 1.4s cubic-bezier(0,0,.2,1),opacity 1.4s ease` extracted from `davidcata-com_en-musica` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0,0,.2,1)`)**: Governs interactive state transitions across `<header.mundo-calido>` and `<section.overflow-clip>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`davidcata-com_en-musica`)**: Orchestrate `<section.h-hero>` (`Queridos todos:`, `168.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0,0,.2,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`davidcata-com_en-musica`)**: Implement `native` progression up to `15937px` across `8` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`davidcata-com_en-musica`)**: Queridos todos: (0%) -> His theme in “Arriba Tutto” (6%) -> #escuchar (23%) -> Section @ 40% (40%) -> Queridos todos: (57%) -> Origen (73%) -> Let’s talk (90%) -> Hear about concerts and new... (96%).
- **Hover & State Micro-Physics (`davidcata-com_en-musica`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.h-hero>` and `<section.overflow-clip>` with `cubic-bezier(0,0,.2,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`davidcata-com_en-musica`)**: Scaffold internal routes `/en/musica/arriba-tutto/` (detail, MPA), `/en/musica/conciertos/` (detail, direct), `/en/musica/cine/` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `davidcata-com_en-musica`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Queridos todos: | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `6%` | His theme in “Arriba Tutto” | `2` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `3400px` | `23%` | #escuchar | `3` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `5950px` | `40%` | Section @ 40% | `3` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `8500px` | `57%` | Queridos todos: | `3` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `11050px` | `73%` | Origen | `3` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `13600px` | `90%` | Let’s talk | `3` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `14400px` | `96%` | Hear about concerts and new music | `3` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Queridos todos: | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `7200px` | `50%` | Section @ 43% | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `14400px` | `100%` | #carta | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Interactive UI State Captures (`1440×900` WebP)
| State Type | Trigger / Observation | Visual Asset |
| :--- | :--- | :--- |
| `interactive_control` | Control `tab` (`Origen Album · 2023 · 12 tracks`, diff `16.44`) | [state-interactive.webp](assets/state-interactive.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://davidcata.com/en/musica/arriba-tutto/` | His theme in the film | `5769px` | `MPA` (`1096ms`) | [subpage-01-en-musica-arriba-tutto.webp](assets/subpage-01-en-musica-arriba-tutto.webp) |
| `2` | `detail` | `https://davidcata.com/en/musica/conciertos/` | Concerts | `7463px` | `direct` (`216ms`) | [subpage-02-en-musica-conciertos.webp](assets/subpage-02-en-musica-conciertos.webp) |
| `3` | `detail` | `https://davidcata.com/en/musica/cine/` | Music for images | `9742px` | `direct` (`473ms`) | [subpage-03-en-musica-cine.webp](assets/subpage-03-en-musica-cine.webp) |

