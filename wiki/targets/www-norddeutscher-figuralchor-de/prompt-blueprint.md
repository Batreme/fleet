---
title: "UI Prompt Blueprint: www-norddeutscher-figuralchor-de"
date: 2026-12-23
captured_at: 2026-12-23
target: "www-norddeutscher-figuralchor-de"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native+wheel
desktop_keyframes: 7
subpages_crawled: 3
http_status: 200
archetype: "Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#191915` accent)"
---

# UI Design System & Master Generation Blueprint: www-norddeutscher-figuralchor-de

> **Norddeutscher Figuralchor Hannover — Kammerchor seit 1981** (https://www.norddeutscher-figuralchor.de) — Norddeutscher Figuralchor Hannover — semiprofessioneller Kammerchor seit 1981 unter Jörg Straube. Konzerte, CD-Einspielungen und Mitsinge...

![Desktop Journey Filmstrip (1280x5796)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Norddeutscher Figuralchor Hannover — Kammerchor seit 1981** (`https://www.norddeutscher-figuralchor.de`). Norddeutscher Figuralchor Hannover — semiprofessioneller Kammerchor seit 1981 unter Jörg Straube. Konzerte, CD-Einspielungen und Mitsinge...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-23`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#191915` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#191915` accents.
  - **Grounded Typographic Hierarchy**: Uses `Syne` across display (`Norddeutscher Figuralchor — Kammerch`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 3.6px`, padding `2vw`) with `cubic-bezier(0.4,0,0.2,1)` easing and GSAP Timeline & ScrollTrigger.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×5796px` (`assets/desktop-journey.webp`, `7` keyframes up to `y=3212px` / doc `4112px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `2vw` lateral canvas padding with `3.6px` grid gap.
- **Border Radius Scale**: `50%`, `0.25rem`, `16px`, `8px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 3.6px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `2vw` horizontal padding.
- **Extracted CSS Media Queries**: `@media (width >= 40rem)`, `@media (width >= 48rem)`, `@media (width >= 64rem)`, `@media (width >= 80rem)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#e6cac7` | live computed `header` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#191915` | live computed `a` `background-color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#1877f2` | `.social-fb:hover { color: #1877f2 }` |
| **Structural Hairline Border** | `#e3e3e3` | `#navi-top { border: #e3e3e3 }` |
| **Variable Token (`--color-gold`)** | `#bd7716` | `var(--color-gold)` in `:root` |
| **Variable Token (`--color-charcoal`)** | `#404040` | `var(--color-charcoal)` in `:root` |
| **Variable Token (`--color-conductor`)** | `#d3d1de` | `var(--color-conductor)` in `:root` |
| **Variable Token (`--color-silver`)** | `#d6d6d6` | `var(--color-silver)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--font-sans` | `ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji",` | Typography / Scale Token |
| `--font-mono` | `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono",` | Typography / Scale Token |
| `--color-white` | `#ffffff` | Canvas / Surface Token |
| `--font-weight-medium` | `500` | Typography / Scale Token |
| `--font-weight-bold` | `700` | Typography / Scale Token |
| `--ease-in-out` | `cubic-bezier(0.4, 0, 0.2, 1)` | Motion / Easing Token |
| `--default-transition-duration` | `150ms` | Motion / Easing Token |
| `--default-transition-timing-function` | `cubic-bezier(0.4, 0, 0.2, 1)` | Motion / Easing Token |
| `--default-font-family` | `var(--font-sans)` | Typography / Scale Token |
| `--default-mono-font-family` | `var(--font-mono)` | Typography / Scale Token |
| `--color-rose` | `#e6cac7` | Brand / Palette Token |
| `--color-gold` | `#bd7716` | Brand / Palette Token |
| `--color-ink` | `#000000` | Typography Ink Token |
| `--color-charcoal` | `#404040` | Brand / Palette Token |
| `--color-conductor` | `#d3d1de` | Brand / Palette Token |
| `--color-silver` | `#d6d6d6` | Brand / Palette Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Syne`.
- **Primary Body Stack**: `Syne`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 123.8px`, `line-height: 1.08`, `font-weight: 400`); CSS variables `--font-display: "Playfair Display", Georgia, serif`.
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 123.84px`, `line-height: 185.76px`, `font-weight: 400`); rule `h2` (`font-size: 8.6vw`, `letter-spacing: 0`, `font-weight: 400`).
- **Body Copy**: live computed `body` (`font-size: 0px`, `line-height: 0px`, `font-weight: 400`); CSS variables `--font-body: "Syne", system-ui, sans-serif`; rule `body` (`font-size: 0`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 43.2px`, `line-height: 64.8px`, `font-weight: 400`); CSS variables `--font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono",`, `--default-mono-font-family: var(--font-mono)`; rule `small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.4,0,0.2,1)`, `cubic-bezier(0.25,0.46,0.45,0.94)`, `cubic-bezier(0.65,0,0.35,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `#os-cursor`**: `transition: opacity 0.3s` extracted from `www-norddeutscher-figuralchor-de` stylesheet.
- **Selector `.quote-glow`**: `transition: text-shadow 1.8s ease` extracted from `www-norddeutscher-figuralchor-de` stylesheet.
- **Selector `.join-area`**: `transition: background-color 0.5s ease` extracted from `www-norddeutscher-figuralchor-de` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.4,0,0.2,1)`)**: Governs interactive state transitions across `<header.bg-rose>` and `<section.bg-white:nth(2)>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native+wheel` (max document height `4112px`, deepest scrollY reached `3212px` across `7` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `GSAP/ScrollTrigger`.
- **Nav / Drawer Probe (`Navigation öffnen`)**: Triggered visual change (pixel diff `31.337`, captured in `assets/state-nav.webp`); revealed links: Home, Der Chor, Der Dirigent, Instagram, Facebook, KONTAKT@NORDDEUTSCHER....
- **Route Transition Architecture**: First internal navigation (`/index.html`) measured as `direct` in `1417ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Norddeutscher Figuralchor Hannover — Kamme │
│ ====================================================================== │
│ [ <header.bg-rose> (1425x679px)       | Home · Der Chor · Der Dirige ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.bg-white> (w=1440px)                          | │
│ | H1: Norddeutscher Figuralchor — Kammerchor aus Hannover            | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #191915                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.bg-white:nth(2)>) max-w: 1440px            | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Der Maßstab seit 1981        |  | wird Teil von einem.         | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.bg-charcoal>) — Der Norddeutsche Figu      | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.bg-ink>     ) | https://www.norddeutscher-figuralch  │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 3.6px)      │
│ ====================================================================== │
│ [ HEADER BAR (<header.bg-rose>        ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.bg-white>) — 390px Vertical Lead              | │
│ | H1: Norddeutscher Figuralchor — Kammerchor aus Hannover            | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.bg-white:nth() — 1-Col Stack              | │
│ | [ Item 1: Der Maßstab seit 1981                                  ] | │
│ | [ Item 2: wird Teil von einem.                                   ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.bg-charcoal>) — 1-Col (Der Norddeutsche F)  | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.bg-ink>     ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.bg-rose> — `www-norddeutscher-figuralchor-de`)**:
   - Landmark `<header class="bg-rose relative">` (`1425x679px`) hosting `Norddeutscher Figuralchor Hannover —` navigation (`Home · Der Chor · Der Dirigent · Konzerte · CDs`), DOM attributes (`data-infos="konzerte.html"`, `data-email="a29udGFrdEBub3JkZGV1d..."`, `data-email="a29udGFrdEBub3JkZGV1d..."`, `data-email="a29udGFrdEBub3JkZGV1d..."`), and stylesheet rule `hr { height: 0; color: inherit; border-top-width: 1px; }`.
2. **Hero Stage & Focal Lead (<section.bg-white> — `Norddeutscher Figuralchor — Kammer`)**:
   - Landmark `<section class="bg-white overflow-hidden">` presenting display lead `Norddeutscher Figuralchor — Kammerchor aus Hannover` and copy excerpt *"Der Maßstab seit 1981"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.bg-white:nth(2)> — `Der Maßstab seit 1981`)**:
   - Landmark `<section class="bg-white">` rendering section `Der Maßstab seit 1981` with copy *"wird Teil von einem."*, asset references (`PlayfairDisplay-Regular.woff2`, `PlayfairDisplay-Italic.woff2`, `Syne-Regular.woff2`, `Syne-Medium.woff2`), and grid rule `small { font-size: 80%; }`.
4. **Interactive Detail & Feature Matrix (<section.bg-charcoal> — `wird Teil von einem.`)**:
   - Landmark `<section class="bg-charcoal">` framing `wird Teil von einem.` and `Der Norddeutsche Figuralchor gestaltet seit 1981` (*"Der Norddeutsche Figuralchor gestaltet seit 1981 Konzerte, die Me"*) with `#e6cac7` surface cards, `#191915` accents, and `sub { bottom: -0.25em; }`.
5. **Colophon & Global Directory Footer (<footer.bg-ink> — `https://www.norddeutscher-figuralchor.de`)**:
   - Landmark `<footer class="bg-ink">` anchoring `Norddeutscher Figuralchor Hannov` footer links (`Home · Der Chor · Der Dirigent · Konzerte · CDs`), copy *"// 5 x Echo Klassik // Deutscher Chorwettbewerb // Brahms-We"*, and `#e3e3e3` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `D e r M a ẞ s t a b` · sticky/fixed elements: `1`
- **Step 02** (`y=1358px`, `42%`): Active landmark `Section @ 42%` · sticky/fixed elements: `3`
- **Step 03** (`y=2250px`, `70%`): Active landmark `Section @ 70%` · sticky/fixed elements: `1`
- **Step 04** (`y=2997px`, `93%`): Active landmark `Footer` · sticky/fixed elements: `1`
- **Step 05** (`y=3211px`, `100%`): Active landmark `Footer` · sticky/fixed elements: `1`
- **Step 06** (`y=3212px`, `100%`): Active landmark `Footer` · sticky/fixed elements: `1`
- **Step 07** (`y=3212px`, `100%`): Active landmark `Footer` · sticky/fixed elements: `1`

### Multi-Page Internal Route Map
- **Other Route (`/index.html`)**: `https://www.norddeutscher-figuralchor.de/index.html` — H1: `Norddeutscher Figuralchor — Kammerchor aus Hannover`, scrollHeight `4112px`, transition `direct` (`1417ms`)
- **Other Route (`/chor.html`)**: `https://www.norddeutscher-figuralchor.de/chor.html` — H1: `Der Chor — Norddeutscher Figuralchor`, scrollHeight `5043px`, transition `direct` (`620ms`)
- **Other Route (`/dirigent.html`)**: `https://www.norddeutscher-figuralchor.de/dirigent.html` — H1: `Der Dirigent — Jörg Straube — Norddeutscher Figur...`, scrollHeight `5819px`, transition `direct` (`405ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-norddeutscher-figuralchor-de (Norddeutscher Figuralchor Hannover — Kammerchor seit 1981)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-norddeutscher-figuralchor-de` (**Norddeutscher Figuralchor Hannover — Kammerchor seit 1981** — `https://www.norddeutscher-figuralchor.de`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#191915` accent).
- **Identity & Domain Context**: Norddeutscher Figuralchor Hannover — semiprofessioneller Kammerchor seit 1981 unter Jörg Straube. Konzerte, CD-Einspielungen und Mitsinge...
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#191915`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#191915` accents.
  - **Grounded Typographic Hierarchy**: Uses `Syne` across display (`Norddeutscher Figuralchor — Kammerch`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 3.6px`, padding `2vw`) with `cubic-bezier(0.4,0,0.2,1)` easing and GSAP Timeline & ScrollTrigger.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-norddeutscher-figuralchor-de` in your global stylesheet:

:root {
  /* Norddeutscher Figuralchor Hannover — Kammerchor seit 1981 (www-norddeutscher-figuralchor-de) — Live-Grounded CSS Variables */
  --font-sans: ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji",; /* Typography / Scale Token (www-norddeutscher-figuralchor-de) */
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono",; /* Typography / Scale Token (www-norddeutscher-figuralchor-de) */
  --color-white: #ffffff; /* Canvas / Surface Token (www-norddeutscher-figuralchor-de) */
  --font-weight-medium: 500; /* Typography / Scale Token (www-norddeutscher-figuralchor-de) */
  --font-weight-bold: 700; /* Typography / Scale Token (www-norddeutscher-figuralchor-de) */
  --ease-in-out: cubic-bezier(0.4, 0, 0.2, 1); /* Motion / Easing Token (www-norddeutscher-figuralchor-de) */
  --default-transition-duration: 150ms; /* Motion / Easing Token (www-norddeutscher-figuralchor-de) */
  --default-transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1); /* Motion / Easing Token (www-norddeutscher-figuralchor-de) */
  --default-font-family: var(--font-sans); /* Typography / Scale Token (www-norddeutscher-figuralchor-de) */
  --default-mono-font-family: var(--font-mono); /* Typography / Scale Token (www-norddeutscher-figuralchor-de) */
  --color-rose: #e6cac7; /* Brand / Palette Token (www-norddeutscher-figuralchor-de) */
  --color-gold: #bd7716; /* Brand / Palette Token (www-norddeutscher-figuralchor-de) */
  --color-ink: #000000; /* Typography Ink Token (www-norddeutscher-figuralchor-de) */
  --color-charcoal: #404040; /* Brand / Palette Token (www-norddeutscher-figuralchor-de) */
  --color-conductor: #d3d1de; /* Brand / Palette Token (www-norddeutscher-figuralchor-de) */
  --color-silver: #d6d6d6; /* Brand / Palette Token (www-norddeutscher-figuralchor-de) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#e6cac7` — grounded in live computed `header` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#191915` — grounded in live computed `a` `background-color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#1877f2` — grounded in `.social-fb:hover { color: #1877f2 }`
- **Structural Hairline Border**: `#e3e3e3` — grounded in `#navi-top { border: #e3e3e3 }`
- **Variable Token (`--color-gold`)**: `#bd7716` — grounded in `var(--color-gold)` in `:root`
- **Variable Token (`--color-charcoal`)**: `#404040` — grounded in `var(--color-charcoal)` in `:root`
- **Variable Token (`--color-conductor`)**: `#d3d1de` — grounded in `var(--color-conductor)` in `:root`
- **Variable Token (`--color-silver`)**: `#d6d6d6` — grounded in `var(--color-silver)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×5796px` (multi-frame vertical journey filmstrip (5796px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `2vw` lateral canvas padding with `3.6px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 3.6px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `2vw` horizontal padding
- **Media Queries**: `@media (width >= 40rem)`, `@media (width >= 48rem)`, `@media (width >= 64rem)`, `@media (width >= 80rem)`
- **Corner Radii**: `50%`, `0.25rem`, `16px`, `8px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Syne`
- **Body Font Stack**: `Syne`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 123.8px`, `line-height: 1.08`, `font-weight: 400`); CSS variables `--font-display: "Playfair Display", Georgia, serif`
- **H2 Section Rule**: live computed `h2` (`font-size: 123.84px`, `line-height: 185.76px`, `font-weight: 400`); rule `h2` (`font-size: 8.6vw`, `letter-spacing: 0`, `font-weight: 400`)
- **Body Copy Rule**: live computed `body` (`font-size: 0px`, `line-height: 0px`, `font-weight: 400`); CSS variables `--font-body: "Syne", system-ui, sans-serif`; rule `body` (`font-size: 0`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 43.2px`, `line-height: 64.8px`, `font-weight: 400`); CSS variables `--font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono",`, `--default-mono-font-family: var(--font-mono)`; rule `small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-norddeutscher-figuralchor-de` (`Norddeutscher Figuralchor Hannover — Kammerchor seit 1981`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.bg-rose> — `www-norddeutscher-figuralchor-de`)**:
   - DOM & Selectors: Landmark `<header class="bg-rose relative">` (`1425x679px`) hosting `Norddeutscher Figuralchor Hannover —` navigation (`Home · Der Chor · Der Dirigent · Konzerte · CDs`), DOM attributes (`data-infos="konzerte.html"`, `data-email="a29udGFrdEBub3JkZGV1d..."`, `data-email="a29udGFrdEBub3JkZGV1d..."`, `data-email="a29udGFrdEBub3JkZGV1d..."`), and stylesheet rule `hr { height: 0; color: inherit; border-top-width: 1px; }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.bg-rose> — www-norddeutscher-figuralchor-de)** (`www-norddeutscher-figuralchor-de`) adapts across `@media (width >= 40rem)`, `@media (width >= 48rem)`, `@media (width >= 64rem)`, `@media (width >= 80rem)` with `cubic-bezier(0.4,0,0.2,1)`, `cubic-bezier(0.25,0.46,0.45,0.94)`, `cubic-bezier(0.65,0,0.35,1)` transitions and links `Home · Der Chor · Der Dirigent · Konzerte · CDs`.
2. **Hero Stage & Focal Lead (<section.bg-white> — `Norddeutscher Figuralchor — Kammer`)**:
   - DOM & Selectors: Landmark `<section class="bg-white overflow-hidden">` presenting display lead `Norddeutscher Figuralchor — Kammerchor aus Hannover` and copy excerpt *"Der Maßstab seit 1981"* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×5796px` desktop / `390×872px` mobile) sets `#ffffff` background with `#000000` headline `Norddeutscher Figuralchor — Kammerchor aus Hannover`.
3. **Primary Showcase & Content Grid (<section.bg-white:nth(2)> — `Der Maßstab seit 1981`)**:
   - DOM & Selectors: Landmark `<section class="bg-white">` rendering section `Der Maßstab seit 1981` with copy *"wird Teil von einem."*, asset references (`PlayfairDisplay-Regular.woff2`, `PlayfairDisplay-Italic.woff2`, `Syne-Regular.woff2`, `Syne-Medium.woff2`), and grid rule `small { font-size: 80%; }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.bg-white:nth(2)> — Der Maßstab seit 1981)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 3.6px`) on desktop and Single-column vertical stack at `390px` viewport width with `2vw` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.bg-charcoal> — `wird Teil von einem.`)**:
   - DOM & Selectors: Landmark `<section class="bg-charcoal">` framing `wird Teil von einem.` and `Der Norddeutsche Figuralchor gestaltet seit 1981` (*"Der Norddeutsche Figuralchor gestaltet seit 1981 Konzerte, die Me"*) with `#e6cac7` surface cards, `#191915` accents, and `sub { bottom: -0.25em; }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.bg-charcoal> — wird Teil von einem.)** uses `50%`, `0.25rem`, `16px`, `8px` radii, `#191915` highlights, and assets (PlayfairDisplay-Regular.woff2, PlayfairDisplay-Italic.woff2, Syne-Regular.woff2).
5. **Colophon & Global Directory Footer (<footer.bg-ink> — `https://www.norddeutscher-figuralchor.de`)**:
   - DOM & Selectors: Landmark `<footer class="bg-ink">` anchoring `Norddeutscher Figuralchor Hannov` footer links (`Home · Der Chor · Der Dirigent · Konzerte · CDs`), copy *"// 5 x Echo Klassik // Deutscher Chorwettbewerb // Brahms-We"*, and `#e3e3e3` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.bg-ink> — https://www.norddeutscher-figuralchor.de)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `2vw` lateral canvas padding with `3.6px` grid gap and attributes (data-infos="konzerte.html", data-email="a29udGFrdEBub3JkZGV1d...", data-email="a29udGFrdEBub3JkZGV1d...").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Der Maßstab seit 1981"*
- Copy Excerpt 2: *"wird Teil von einem."*
- Copy Excerpt 3: *"Der Norddeutsche Figuralchor gestaltet seit 1981 Konzerte, die Menschen bewegen —..."*
- Copy Excerpt 4: *"// 5 x Echo Klassik // Deutscher Chorwettbewerb // Brahms-Wettbewerb Hamburg // 2..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.4,0,0.2,1)`, `cubic-bezier(0.25,0.46,0.45,0.94)`, `cubic-bezier(0.65,0,0.35,1)`
- **Extracted Stylesheet Rules (`www-norddeutscher-figuralchor-de`)**:
- `hr { height: 0; color: inherit; border-top-width: 1px; }`
- `small { font-size: 80%; }`
- `sub { bottom: -0.25em; }`
- `table { text-indent: 0; border-color: inherit; border-collapse: collapse; }`
- `progress { vertical-align: baseline; }`
- **Per-Selector Transition Rules**:
- **Selector `#os-cursor`**: `transition: opacity 0.3s` extracted from `www-norddeutscher-figuralchor-de` stylesheet.
- **Selector `.quote-glow`**: `transition: text-shadow 1.8s ease` extracted from `www-norddeutscher-figuralchor-de` stylesheet.
- **Selector `.join-area`**: `transition: background-color 0.5s ease` extracted from `www-norddeutscher-figuralchor-de` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.4,0,0.2,1)`)**: Governs interactive state transitions across `<header.bg-rose>` and `<section.bg-white:nth(2)>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-norddeutscher-figuralchor-de`)**: Orchestrate `<section.bg-white>` (`Norddeutscher Figuralchor — Kamme...`, `123.8px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.4,0,0.2,1)` and spring `{ stiffness: 260, damping: 26, mass: 0.85 }`.
- **Scroll & Motion Runtime (`www-norddeutscher-figuralchor-de`)**: Implement `native+wheel` progression up to `4112px` across `7` chapters via GSAP + ScrollTrigger paired with Framer Motion (`motion/react`) UI states (`useScroll`+`useTransform` / `whileInView` `viewport={ once: true, amount: 0.2 }`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-norddeutscher-figuralchor-de`)**: D e r M a ẞ s t a b (0%) -> Section @ 42% (42%) -> Section @ 70% (70%) -> Footer (93%) -> Footer (100%) -> Footer (100%) -> Footer (100%).
- **Navigation Drawer / Menu State (`www-norddeutscher-figuralchor-de`)**: Replicate interactive menu toggle (`Navigation öffnen`) with `<AnimatePresence>` and Escape-to-close keyboard handling.
- **Hover & State Micro-Physics (`www-norddeutscher-figuralchor-de`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.bg-white>` and `<section.bg-white:nth(2)>` with `cubic-bezier(0.4,0,0.2,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`www-norddeutscher-figuralchor-de`)**: Scaffold internal routes `/index.html` (other, direct), `/chor.html` (other, direct), `/dirigent.html` (other, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-norddeutscher-figuralchor-de`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | D e r M a ẞ s t a b | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `1358px` | `42%` | Section @ 42% | `3` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `2250px` | `70%` | Section @ 70% | `1` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2997px` | `93%` | Footer | `1` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `3211px` | `100%` | Footer | `1` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `3212px` | `100%` | Footer | `1` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `3212px` | `100%` | Footer | `1` | [desktop-step-07.webp](assets/desktop-step-07.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | D e r M a ẞ s t a b | [mobile-step-01.webp](assets/mobile-step-01.webp) |

### Interactive UI State Captures (`1440×900` WebP)
| State Type | Trigger / Observation | Visual Asset |
| :--- | :--- | :--- |
| `nav_menu` | Nav/Menu opened (`Navigation öffnen`, diff `31.337`) | [state-nav.webp](assets/state-nav.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `other` | `https://www.norddeutscher-figuralchor.de/index.html` | Norddeutscher Figuralchor — Kammercho... | `4112px` | `direct` (`1417ms`) | [subpage-01-index-html.webp](assets/subpage-01-index-html.webp) |
| `2` | `other` | `https://www.norddeutscher-figuralchor.de/chor.html` | Der Chor — Norddeutscher Figuralchor | `5043px` | `direct` (`620ms`) | [subpage-02-chor-html.webp](assets/subpage-02-chor-html.webp) |
| `3` | `other` | `https://www.norddeutscher-figuralchor.de/dirigent.html` | Der Dirigent — Jörg Straube — Norddeu... | `5819px` | `direct` (`405ms`) | [subpage-03-dirigent-html.webp](assets/subpage-03-dirigent-html.webp) |

