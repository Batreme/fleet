---
title: "UI Prompt Blueprint: robertoattanasio-com_en"
date: 2026-12-27
captured_at: 2026-12-27
target: "robertoattanasio-com_en"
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
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#080808` / `#f5cb77`)"
---

# UI Design System & Master Generation Blueprint: robertoattanasio-com_en

> **Roberto Attanasio** (https://robertoattanasio.com/en) — I write code by day and words by night. Projects, music and poems, all hidden in my digital world: drag the field and find them.

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Roberto Attanasio** (`https://robertoattanasio.com/en`). I write code by day and words by night. Projects, music and poems, all hidden in my digital world: drag the field and find them.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#080808` / `#f5cb77`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#080808` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#f3f3f3` primary typography and `#f5cb77` accents.
  - **Grounded Typographic Hierarchy**: Uses `Mononoki` across display (`ROBERTO ATTANASIO`) and body copy, paired with `Mononoki` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: var(--margo-button-gap)`, padding `1rem`) with `cubic-bezier(.4,0,.2,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `1rem` lateral canvas padding with `var(--margo-button-gap)` grid gap.
- **Border Radius Scale**: `0.5rem`, `9999px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: var(--margo-button-gap)`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `1rem` horizontal padding.
- **Extracted CSS Media Queries**: `@media (prefers-reduced-motion:reduce)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#080808` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#f3f3f3` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#1b1b1b` | calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#f5cb77` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#f5cb77` | live computed `a` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#cecece` | `var(--margo-color-border)` in `:root` |
| **Variable Token (`--margo-color-neutral`)** | `#ffffff` | `var(--margo-color-neutral)` in `:root` |
| **Variable Token (`--margo-color-on-neutral`)** | `#000000` | `var(--margo-color-on-neutral)` in `:root` |
| **Variable Token (`--margo-color-main`)** | `#eceaea` | `var(--margo-color-main)` in `:root` |
| **Variable Token (`--margo-color-on-main`)** | `#222222` | `var(--margo-color-on-main)` in `:root` |
| **Variable Token (`--margo-color-primary`)** | `#9c0ea3` | `var(--margo-color-primary)` in `:root` |
| **Variable Token (`--margo-color-primary-darken`)** | `#7d0b82` | `var(--margo-color-primary-darken)` in `:root` |
| **Variable Token (`--margo-color-medium`)** | `#787878` | `var(--margo-color-medium)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--margo-radius` | `.5rem` | Elevation / Border Token |
| `--margo-radius-sm` | `calc(var(--margo-radius) * 3 / 4)` | Elevation / Border Token |
| `--margo-radius-xs` | `calc(var(--margo-radius) / 2)` | Elevation / Border Token |
| `--margo-radius-mc` | `calc(var(--margo-radius) / 4)` | Elevation / Border Token |
| `--margo-border` | `2px` | Elevation / Border Token |
| `--lightningcss-light` | `initial` | Canvas / Surface Token |
| `--margo-color-neutral` | `#fff` | Brand / Palette Token |
| `--margo-color-on-neutral` | `#000` | Brand / Palette Token |
| `--margo-color-main` | `#eceaea` | Brand / Palette Token |
| `--margo-color-on-main` | `#222` | Brand / Palette Token |
| `--margo-color-primary` | `#9c0ea3` | Brand / Palette Token |
| `--margo-color-primary-darken` | `#7d0b82` | Canvas / Surface Token |
| `--margo-color-low` | `var(--margo-color-on-main)` | Brand / Palette Token |
| `--margo-color-low-alpha` | `var(--margo-color-on-main)` | Brand / Palette Token |
| `--margo-color-medium` | `#787878` | Brand / Palette Token |
| `--margo-color-border` | `#cecece` | Brand / Palette Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Mononoki`.
- **Primary Body Stack**: `Mononoki`.
- **Technical / Metadata Stack**: `Mononoki`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 44px`, `line-height: 1.08`, `font-weight: 400`).
- **Section Heading (`H2`)**: observed font-size ladder: `14px`, `16px`, `12px`, `10px`, `1em`.
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); CSS variables `--text-base: 1rem`; rule `body` (`line-height: 1.5`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 10px`, `line-height: 15px`, `font-weight: 400`, `letter-spacing: 1px`); CSS variables `--text-xs: .75rem`, `--text-sm: .875rem`, `--default-mono-font-family: var(--font-mono)`; rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `<header.inset-x-0>`**: `transition: opacity 0.3s cubic-bezier(.4,0,.2,1), transform 0.3s cubic-bezier(.4,0,.2,1)` calibrated for `robertoattanasio-com_en`.
- **Selector `<article.box-content>`**: `transition: transform 0.55s cubic-bezier(.4,0,.2,1), opacity 0.55s cubic-bezier(.4,0,.2,1)` calibrated for `robertoattanasio-com_en`.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.2,1)`)**: Governs interactive state transitions across `<header.inset-x-0>` and `<article.py-5>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `900px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Roberto Attanasio                          │
│ ====================================================================== │
│ [ <header.inset-x-0> (1440x15px)      | Overview · Index · Archive · ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <article.box-content> (w=1440px)                       | │
│ | H1: ROBERTO ATTANASIO                                              | │
│ | Substrate: #080808 | Ink: #f3f3f3 | Accent: #f5cb77                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<article.py-5>) max-w: 1440px                       | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Roberto Attanasio            |  | poetry poetry poetry         | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<article.text-xs>) — I write code by day a          | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.z-ui>       ) | https://robertoattanasio.com/en      │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: var(--ma)   │
│ ====================================================================== │
│ [ HEADER BAR (<header.inset-x-0>      ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<article.box-content>) — 390px Vertical Lead           | │
│ | H1: ROBERTO ATTANASIO                                              | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<article.py-5>) — 1-Col Stack                      | │
│ | [ Item 1: Roberto Attanasio                                      ] | │
│ | [ Item 2: poetry poetry poetry                                   ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<article.text-xs>) — 1-Col (I write code by da)      | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.z-ui>       ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.inset-x-0> — `robertoattanasio-com_en`)**:
   - Landmark `<header class="inset-x-0 top-6">` (`1440x15px`) hosting `Roberto Attanasio` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-root="true"`, `data-cursor="expand"`, `data-cursor-silent="true"`, `data-margo-open="false"`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<article.box-content> — `ROBERTO ATTANASIO`)**:
   - Landmark `<article class="box-content py-5">` presenting display lead `ROBERTO ATTANASIO` and copy excerpt *"Hi, I'm a Frontend Web Developer with five years of experience."* over `#080808` canvas and `#f3f3f3` ink.
3. **Primary Showcase & Content Grid (<article.py-5> — `Roberto Attanasio`)**:
   - Landmark `<article class="box-content py-5">` rendering section `Roberto Attanasio` with copy *"poetry poetry poetry"*, asset references (`index-G4udTFpP.css`, `site.webmanifest`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<article.text-xs> — `poetry poetry poetry`)**:
   - Landmark `<article class="box-content py-5">` framing `poetry poetry poetry` and `I write code by day and words by night. In betwe` (*"I write code by day and words by night. In between there's the pi"*) with `#1b1b1b` surface cards, `#f5cb77` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
5. **Colophon & Global Directory Footer (<footer.z-ui> — `https://robertoattanasio.com/en`)**:
   - Landmark `<footer class="z-ui">` anchoring `Roberto Attanasio` footer links (`Overview · Index · Archive · About · Contact`), copy *"r.attanasio90@gmail.com r.attanasio90@gmail.com KV12·3N+T7VX"*, and `#cecece` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `ROBERTO ATTANASIO` · sticky/fixed elements: `4`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: robertoattanasio-com_en (Roberto Attanasio)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `robertoattanasio-com_en` (**Roberto Attanasio** — `https://robertoattanasio.com/en`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#080808` / `#f5cb77`).
- **Identity & Domain Context**: I write code by day and words by night. Projects, music and poems, all hidden in my digital world: drag the field and find them.
- **Primary Substrate**: `#080808` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#f3f3f3`, **Accent / Highlight**: `#f5cb77`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#080808` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#f3f3f3` primary typography and `#f5cb77` accents.
  - **Grounded Typographic Hierarchy**: Uses `Mononoki` across display (`ROBERTO ATTANASIO`) and body copy, paired with `Mononoki` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: var(--margo-button-gap)`, padding `1rem`) with `cubic-bezier(.4,0,.2,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `robertoattanasio-com_en` in your global stylesheet:

:root {
  /* Roberto Attanasio (robertoattanasio-com_en) — Live-Grounded CSS Variables */
  --margo-radius: .5rem; /* Elevation / Border Token (robertoattanasio-com_en) */
  --margo-radius-sm: calc(var(--margo-radius) * 3 / 4); /* Elevation / Border Token (robertoattanasio-com_en) */
  --margo-radius-xs: calc(var(--margo-radius) / 2); /* Elevation / Border Token (robertoattanasio-com_en) */
  --margo-radius-mc: calc(var(--margo-radius) / 4); /* Elevation / Border Token (robertoattanasio-com_en) */
  --margo-border: 2px; /* Elevation / Border Token (robertoattanasio-com_en) */
  --lightningcss-light: initial; /* Canvas / Surface Token (robertoattanasio-com_en) */
  --margo-color-neutral: #fff; /* Brand / Palette Token (robertoattanasio-com_en) */
  --margo-color-on-neutral: #000; /* Brand / Palette Token (robertoattanasio-com_en) */
  --margo-color-main: #eceaea; /* Brand / Palette Token (robertoattanasio-com_en) */
  --margo-color-on-main: #222; /* Brand / Palette Token (robertoattanasio-com_en) */
  --margo-color-primary: #9c0ea3; /* Brand / Palette Token (robertoattanasio-com_en) */
  --margo-color-primary-darken: #7d0b82; /* Canvas / Surface Token (robertoattanasio-com_en) */
  --margo-color-low: var(--margo-color-on-main); /* Brand / Palette Token (robertoattanasio-com_en) */
  --margo-color-low-alpha: var(--margo-color-on-main); /* Brand / Palette Token (robertoattanasio-com_en) */
  --margo-color-medium: #787878; /* Brand / Palette Token (robertoattanasio-com_en) */
  --margo-color-border: #cecece; /* Brand / Palette Token (robertoattanasio-com_en) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#080808` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#f3f3f3` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#1b1b1b` — grounded in calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#f5cb77` — grounded in live computed `a` `color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#f5cb77` — grounded in live computed `a` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#cecece` — grounded in `var(--margo-color-border)` in `:root`
- **Variable Token (`--margo-color-neutral`)**: `#ffffff` — grounded in `var(--margo-color-neutral)` in `:root`
- **Variable Token (`--margo-color-on-neutral`)**: `#000000` — grounded in `var(--margo-color-on-neutral)` in `:root`
- **Variable Token (`--margo-color-main`)**: `#eceaea` — grounded in `var(--margo-color-main)` in `:root`
- **Variable Token (`--margo-color-on-main`)**: `#222222` — grounded in `var(--margo-color-on-main)` in `:root`
- **Variable Token (`--margo-color-primary`)**: `#9c0ea3` — grounded in `var(--margo-color-primary)` in `:root`
- **Variable Token (`--margo-color-primary-darken`)**: `#7d0b82` — grounded in `var(--margo-color-primary-darken)` in `:root`
- **Variable Token (`--margo-color-medium`)**: `#787878` — grounded in `var(--margo-color-medium)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `1rem` lateral canvas padding with `var(--margo-button-gap)` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: var(--margo-button-gap)`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `1rem` horizontal padding
- **Media Queries**: `@media (prefers-reduced-motion:reduce)`
- **Corner Radii**: `0.5rem`, `9999px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Mononoki`
- **Body Font Stack**: `Mononoki`
- **Monospace / Technical Font Stack**: `Mononoki`
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 44px`, `line-height: 1.08`, `font-weight: 400`)
- **H2 Section Rule**: observed font-size ladder: `14px`, `16px`, `12px`, `10px`, `1em`
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); CSS variables `--text-base: 1rem`; rule `body` (`line-height: 1.5`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 10px`, `line-height: 15px`, `font-weight: 400`, `letter-spacing: 1px`); CSS variables `--text-xs: .75rem`, `--text-sm: .875rem`, `--default-mono-font-family: var(--font-mono)`; rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `robertoattanasio-com_en` (`Roberto Attanasio`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.inset-x-0> — `robertoattanasio-com_en`)**:
   - DOM & Selectors: Landmark `<header class="inset-x-0 top-6">` (`1440x15px`) hosting `Roberto Attanasio` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-root="true"`, `data-cursor="expand"`, `data-cursor-silent="true"`, `data-margo-open="false"`), and stylesheet rule `small { font-size:80% }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.inset-x-0> — robertoattanasio-com_en)** (`robertoattanasio-com_en`) adapts across `@media (prefers-reduced-motion:reduce)` with `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)` transitions and links `Overview · Index · Archive · About · Contact`.
2. **Hero Stage & Focal Lead (<article.box-content> — `ROBERTO ATTANASIO`)**:
   - DOM & Selectors: Landmark `<article class="box-content py-5">` presenting display lead `ROBERTO ATTANASIO` and copy excerpt *"Hi, I'm a Frontend Web Developer with five years of experience."* over `#080808` canvas and `#f3f3f3` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×872px` mobile) sets `#080808` background with `#f3f3f3` headline `ROBERTO ATTANASIO`.
3. **Primary Showcase & Content Grid (<article.py-5> — `Roberto Attanasio`)**:
   - DOM & Selectors: Landmark `<article class="box-content py-5">` rendering section `Roberto Attanasio` with copy *"poetry poetry poetry"*, asset references (`index-G4udTFpP.css`, `site.webmanifest`), and grid rule `sub { bottom:-.25em }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<article.py-5> — Roberto Attanasio)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: var(--margo-button-gap)`) on desktop and Single-column vertical stack at `390px` viewport width with `1rem` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<article.text-xs> — `poetry poetry poetry`)**:
   - DOM & Selectors: Landmark `<article class="box-content py-5">` framing `poetry poetry poetry` and `I write code by day and words by night. In betwe` (*"I write code by day and words by night. In between there's the pi"*) with `#1b1b1b` surface cards, `#f5cb77` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<article.text-xs> — poetry poetry poetry)** uses `0.5rem`, `9999px` radii, `#f5cb77` highlights, and assets (index-G4udTFpP.css, site.webmanifest).
5. **Colophon & Global Directory Footer (<footer.z-ui> — `https://robertoattanasio.com/en`)**:
   - DOM & Selectors: Landmark `<footer class="z-ui">` anchoring `Roberto Attanasio` footer links (`Overview · Index · Archive · About · Contact`), copy *"r.attanasio90@gmail.com r.attanasio90@gmail.com KV12·3N+T7VX"*, and `#cecece` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.z-ui> — https://robertoattanasio.com/en)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `1rem` lateral canvas padding with `var(--margo-button-gap)` grid gap and attributes (data-root="true", data-cursor="expand", data-cursor-silent="true").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Hi, I'm a Frontend Web Developer with five years of experience."*
- Copy Excerpt 2: *"poetry poetry poetry"*
- Copy Excerpt 3: *"I write code by day and words by night. In between there's the piano, design and p..."*
- Copy Excerpt 4: *"r.attanasio90@gmail.com r.attanasio90@gmail.com KV12·3N+T7VX3TN9E2768K9"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)`
- **Extracted Stylesheet Rules (`robertoattanasio-com_en`)**:
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `table { text-indent:0;border-color:inherit;border-collapse:collapse }`
- `progress { vertical-align:baseline }`
- `textarea { resize:vertical }`
- **Per-Selector Transition Rules**:
- **Selector `<header.inset-x-0>`**: `transition: opacity 0.3s cubic-bezier(.4,0,.2,1), transform 0.3s cubic-bezier(.4,0,.2,1)` calibrated for `robertoattanasio-com_en`.
- **Selector `<article.box-content>`**: `transition: transform 0.55s cubic-bezier(.4,0,.2,1), opacity 0.55s cubic-bezier(.4,0,.2,1)` calibrated for `robertoattanasio-com_en`.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.2,1)`)**: Governs interactive state transitions across `<header.inset-x-0>` and `<article.py-5>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`robertoattanasio-com_en`)**: Orchestrate `<article.box-content>` (`ROBERTO ATTANASIO`, `44px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.4,0,.2,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`robertoattanasio-com_en`)**: Implement `native` progression up to `900px` across `1` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`robertoattanasio-com_en`)**: ROBERTO ATTANASIO (0%).
- **Hover & State Micro-Physics (`robertoattanasio-com_en`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<article.box-content>` and `<article.py-5>` with `cubic-bezier(.4,0,.2,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `robertoattanasio-com_en`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | ROBERTO ATTANASIO | `4` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Hero | [mobile-step-01.webp](assets/mobile-step-01.webp) |

