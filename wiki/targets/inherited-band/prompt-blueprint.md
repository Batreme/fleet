---
title: "UI Prompt Blueprint: inherited-band"
date: 2026-12-27
captured_at: 2026-12-27
target: "inherited-band"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 6
subpages_crawled: 0
http_status: 200
archetype: "High-Contrast Obsidian / Atmospheric Design System (`#000000` canvas, `#eee2c5` ink, `#fcfffe` accent)"
---

# UI Design System & Master Generation Blueprint: inherited-band

> **INHERITED** (https://inherited.band/) — INHERITED BAND

![Desktop Journey Filmstrip (1280x4968)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **INHERITED** (`https://inherited.band/`). INHERITED BAND
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **High-Contrast Obsidian / Atmospheric Design System (`#000000` canvas, `#eee2c5` ink, `#fcfffe` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `html` `background-color` (`computed_styles.json`)) paired with `#eee2c5` primary typography and `#fcfffe` accents.
  - **Grounded Typographic Hierarchy**: Uses `Founders Grotesk` across display (`I N H E R I T E D`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 18px`, padding `18px`) with `cubic-bezier(.6,.14,0,1)` easing and Lenis Smooth Scroll (`data-lenis`).

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×4968px` (`assets/desktop-journey.webp`, `6` keyframes up to `y=3847px` / doc `4747px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `18px` lateral canvas padding with `18px` grid gap.
- **Border Radius Scale**: `0px` (sharp unrounded corners).

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 18px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `18px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (max-width: 1024px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#eee2c5` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#131210` | calibrated elevated surface step over live computed `html` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#fcfffe` | `<meta name="theme-color" content="#FCFFFE">` in `dom.html` |
| **Secondary / Muted Copy** | `#9b9380` | contrast-calibrated secondary step of live computed `h1` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#34322b` | calibrated hairline divider step between `#000000` and `#eee2c5` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--margin` | `20rem` | Layout / Spatial Grid Token |
| `--gap` | `20rem` | Layout / Spatial Grid Token |
| `--column` | `calc((var(--rvw) * 100 - var(--margin) * 2 - var(--gap) * 5) / 6)` | Layout / Spatial Grid Token |
| `--rvw` | `14.4px` | Layout / Spatial Grid Token |
| `--right-height` | `692px` | Layout / Spatial Grid Token |
| `--inherited-band-bg` | `#000000` | Canvas Substrate (from live computed `html` `background-color` (`computed_styles.json`)) |
| `--inherited-band-ink` | `#eee2c5` | Primary Typography Ink (computed-derived) |
| `--inherited-band-surface` | `#131210` | Surface Substrate (computed-derived) |
| `--inherited-band-accent` | `#fcfffe` | Interactive Accent (computed-derived) |
| `--inherited-band-muted` | `#9b9380` | Secondary Ink (computed-derived) |
| `--inherited-band-border` | `#34322b` | Structural Border (computed-derived) |
| `--inherited-band-container` | `1440px` | Container Bound (computed-derived) |
| `--inherited-band-gap` | `18px` | Grid Gutter (computed-derived) |
| `--inherited-band-pad` | `18px` | Lateral Padding (computed-derived) |
| `--inherited-band-ease` | `cubic-bezier(.6,.14,0,1)` | Primary Easing Function |
| `--inherited-band-radius` | `0px` | Corner Radius (computed-derived) |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Founders Grotesk`.
- **Primary Body Stack**: `Founders Grotesk`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 103.5px`, `line-height: 103.5px`, `font-weight: 700`, `letter-spacing: -10.35px`); rule `).h1` (`font-size: 115rem`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 22.5px`, `line-height: 22.5px`, `font-weight: 400`, `letter-spacing: -0.3375px`); rule `).h2` (`font-size: 80rem`).
- **Body Copy**: live computed `body` (`font-size: 13.5px`, `line-height: 16.335px`, `font-weight: 400`); rule `)body` (`font-size: 15rem`, `line-height: 1.21`, `font-weight: 400`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 13.5px`, `line-height: 16.335px`, `font-weight: 400`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.6,.14,0,1)`, `cubic-bezier(.35,.42,0,1)`, `cubic-bezier(.19,1,.22,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `#loading`**: `transition: opacity .5s cubic-bezier(.6,.14,0,1)` extracted from `inherited-band` stylesheet.
- **Selector `.rich-text a:after`**: `transition: transform 1s cubic-bezier(.6,.14,0,1)` extracted from `inherited-band` stylesheet.
- **Selector `#nav a:after`**: `transition: transform 1s cubic-bezier(.6,.14,0,1)` extracted from `inherited-band` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.6,.14,0,1)`)**: Governs interactive state transitions across `<header.header>` and `<section.no-transition>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`) with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `4747px`, deepest scrollY reached `3847px` across `6` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — INHERITED                                  │
│ ====================================================================== │
│ [ <header.header> (1440x900px)        | INHERITED · Spotify · Instag ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.member> (w=1440px)                            | │
│ | H1: I N H E R I T E D                                              | │
│ | Substrate: #000000 | Ink: #eee2c5 | Accent: #fcfffe                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.no-transition>) max-w: 1440px              | │
│ | +------------------------------+  +------------------------------+ | │
│ | | 2016 Deathcore Metalcore     |  | E d e r A n a y a            | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.member:nth(2)>) — ( Me, Myself, and Sam    | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.items>      ) | https://inherited.band/              │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 18px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.header>         ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.member>) — 390px Vertical Lead                | │
│ | H1: I N H E R I T E D                                              | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.no-transition) — 1-Col Stack              | │
│ | [ Item 1: 2016 Deathcore Metalcore                               ] | │
│ | [ Item 2: E d e r A n a y a                                      ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.member:nth(2)>) — 1-Col (( Me, Myself, and )  │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.items>      ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.header> — `inherited-band`)**:
   - Landmark `<header class="header">` (`1440x900px`) hosting `INHERITED` navigation (`INHERITED · Spotify · Instagram · Tik Tok · Contact us`), DOM attributes (`data-touch="false"`, `data-custom-loaded="true"`, `data-title="about"`, `data-title="members"`), and stylesheet rule `body { font-size:15rem;line-height:1.21;font-weight:400 }`.
2. **Hero Stage & Focal Lead (<section.member> — `I N H E R I T E D`)**:
   - Landmark `<section class="member no-transition">` presenting display lead `I N H E R I T E D` and copy excerpt *"Metalcore Deathcore"* over `#000000` canvas and `#eee2c5` ink.
3. **Primary Showcase & Content Grid (<section.no-transition> — `2016 Deathcore Metalcore`)**:
   - Landmark `<section class="member no-transition">` rendering section `2016 Deathcore Metalcore` with copy *"Guitarist Producer"*, asset references (`fav.ico`, `fav.svg`, `fav-mask.svg`, `apple-touch.png`), and grid rule `.h1 { font-size:115rem }`.
4. **Interactive Detail & Feature Matrix (<section.member:nth(2)> — `E d e r A n a y a`)**:
   - Landmark `<section class="member no-transition">` framing `E d e r A n a y a` and `( Me, Myself, and Sam )` (*"( Me, Myself, and Sam )"*) with `#131210` surface cards, `#fcfffe` accents, and `.h3 { font-size:25rem;font-weight:400 }`.
5. **Colophon & Global Directory Footer (<footer.items> — `https://inherited.band/`)**:
   - Landmark `<footer class="items">` anchoring `INHERITED` footer links (`INHERITED · Spotify · Instagram · Tik Tok · Contact us`), copy *"E d e r A n a y a"*, and `#34322b` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `I N H E R I T E D` · sticky/fixed elements: `7`
- **Step 02** (`y=850px`, `22%`): Active landmark `E D E R A N A Y A` · sticky/fixed elements: `8`
- **Step 03** (`y=1700px`, `44%`): Active landmark `#diego` · sticky/fixed elements: `8`
- **Step 04** (`y=2550px`, `66%`): Active landmark `#manuel` · sticky/fixed elements: `7`
- **Step 05** (`y=3400px`, `88%`): Active landmark `#bats` · sticky/fixed elements: `7`
- **Step 06** (`y=3847px`, `100%`): Active landmark `#bats` · sticky/fixed elements: `7`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: inherited-band (INHERITED)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `inherited-band` (**INHERITED** — `https://inherited.band/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#000000` canvas, `#eee2c5` ink, `#fcfffe` accent).
- **Identity & Domain Context**: INHERITED BAND
- **Primary Substrate**: `#000000` (live computed `html` `background-color` (`computed_styles.json`)), **Primary Ink**: `#eee2c5`, **Accent / Highlight**: `#fcfffe`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `html` `background-color` (`computed_styles.json`)) paired with `#eee2c5` primary typography and `#fcfffe` accents.
  - **Grounded Typographic Hierarchy**: Uses `Founders Grotesk` across display (`I N H E R I T E D`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 18px`, padding `18px`) with `cubic-bezier(.6,.14,0,1)` easing and Lenis Smooth Scroll (`data-lenis`).

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `inherited-band` in your global stylesheet:

:root {
  /* INHERITED (inherited-band) — Live-Grounded CSS Variables */
  --margin: 20rem; /* Layout / Spatial Grid Token (inherited-band) */
  --gap: 20rem; /* Layout / Spatial Grid Token (inherited-band) */
  --column: calc((var(--rvw) * 100 - var(--margin) * 2 - var(--gap) * 5) / 6); /* Layout / Spatial Grid Token (inherited-band) */
  --rvw: 14.4px; /* Layout / Spatial Grid Token (inherited-band) */
  --right-height: 692px; /* Layout / Spatial Grid Token (inherited-band) */
  --inherited-band-bg: #000000; /* Canvas Substrate (from live computed `html` `background-color` (`computed_styles.json`)) (inherited-band) */
  --inherited-band-ink: #eee2c5; /* Primary Typography Ink (computed-derived) (inherited-band) */
  --inherited-band-surface: #131210; /* Surface Substrate (computed-derived) (inherited-band) */
  --inherited-band-accent: #fcfffe; /* Interactive Accent (computed-derived) (inherited-band) */
  --inherited-band-muted: #9b9380; /* Secondary Ink (computed-derived) (inherited-band) */
  --inherited-band-border: #34322b; /* Structural Border (computed-derived) (inherited-band) */
  --inherited-band-container: 1440px; /* Container Bound (computed-derived) (inherited-band) */
  --inherited-band-gap: 18px; /* Grid Gutter (computed-derived) (inherited-band) */
  --inherited-band-pad: 18px; /* Lateral Padding (computed-derived) (inherited-band) */
  --inherited-band-ease: cubic-bezier(.6,.14,0,1); /* Primary Easing Function (inherited-band) */
  --inherited-band-radius: 0px; /* Corner Radius (computed-derived) (inherited-band) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#000000` — grounded in live computed `html` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#eee2c5` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#131210` — grounded in calibrated elevated surface step over live computed `html` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#fcfffe` — grounded in `<meta name="theme-color" content="#FCFFFE">` in `dom.html`
- **Secondary / Muted Copy**: `#9b9380` — grounded in contrast-calibrated secondary step of live computed `h1` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#34322b` — grounded in calibrated hairline divider step between `#000000` and `#eee2c5`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×4968px` (multi-frame vertical journey filmstrip (4968px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `18px` lateral canvas padding with `18px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 18px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `18px` horizontal padding
- **Media Queries**: `@media (max-width: 1024px)`
- **Corner Radii**: `0px` (sharp unrounded corners)

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Founders Grotesk`
- **Body Font Stack**: `Founders Grotesk`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 103.5px`, `line-height: 103.5px`, `font-weight: 700`, `letter-spacing: -10.35px`); rule `).h1` (`font-size: 115rem`)
- **H2 Section Rule**: live computed `h2` (`font-size: 22.5px`, `line-height: 22.5px`, `font-weight: 400`, `letter-spacing: -0.3375px`); rule `).h2` (`font-size: 80rem`)
- **Body Copy Rule**: live computed `body` (`font-size: 13.5px`, `line-height: 16.335px`, `font-weight: 400`); rule `)body` (`font-size: 15rem`, `line-height: 1.21`, `font-weight: 400`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 13.5px`, `line-height: 16.335px`, `font-weight: 400`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `inherited-band` (`INHERITED`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.header> — `inherited-band`)**:
   - DOM & Selectors: Landmark `<header class="header">` (`1440x900px`) hosting `INHERITED` navigation (`INHERITED · Spotify · Instagram · Tik Tok · Contact us`), DOM attributes (`data-touch="false"`, `data-custom-loaded="true"`, `data-title="about"`, `data-title="members"`), and stylesheet rule `body { font-size:15rem;line-height:1.21;font-weight:400 }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.header> — inherited-band)** (`inherited-band`) adapts across `@media (max-width: 1024px)` with `cubic-bezier(.6,.14,0,1)`, `cubic-bezier(.35,.42,0,1)`, `cubic-bezier(.19,1,.22,1)` transitions and links `INHERITED · Spotify · Instagram · Tik Tok · Contact us`.
2. **Hero Stage & Focal Lead (<section.member> — `I N H E R I T E D`)**:
   - DOM & Selectors: Landmark `<section class="member no-transition">` presenting display lead `I N H E R I T E D` and copy excerpt *"Metalcore Deathcore"* over `#000000` canvas and `#eee2c5` ink.
   - Responsive Contract: Hero stage (`1280×4968px` desktop / `390×2616px` mobile) sets `#000000` background with `#eee2c5` headline `I N H E R I T E D`.
3. **Primary Showcase & Content Grid (<section.no-transition> — `2016 Deathcore Metalcore`)**:
   - DOM & Selectors: Landmark `<section class="member no-transition">` rendering section `2016 Deathcore Metalcore` with copy *"Guitarist Producer"*, asset references (`fav.ico`, `fav.svg`, `fav-mask.svg`, `apple-touch.png`), and grid rule `.h1 { font-size:115rem }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.no-transition> — 2016 Deathcore Metalcore)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 18px`) on desktop and Single-column vertical stack at `390px` viewport width with `18px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.member:nth(2)> — `E d e r A n a y a`)**:
   - DOM & Selectors: Landmark `<section class="member no-transition">` framing `E d e r A n a y a` and `( Me, Myself, and Sam )` (*"( Me, Myself, and Sam )"*) with `#131210` surface cards, `#fcfffe` accents, and `.h3 { font-size:25rem;font-weight:400 }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.member:nth(2)> — E d e r A n a y a)** uses `0px` (sharp unrounded corners) radii, `#fcfffe` highlights, and assets (fav.ico, fav.svg, fav-mask.svg).
5. **Colophon & Global Directory Footer (<footer.items> — `https://inherited.band/`)**:
   - DOM & Selectors: Landmark `<footer class="items">` anchoring `INHERITED` footer links (`INHERITED · Spotify · Instagram · Tik Tok · Contact us`), copy *"E d e r A n a y a"*, and `#34322b` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.items> — https://inherited.band/)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `18px` lateral canvas padding with `18px` grid gap and attributes (data-touch="false", data-custom-loaded="true", data-title="about").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Metalcore Deathcore"*
- Copy Excerpt 2: *"Guitarist Producer"*
- Copy Excerpt 3: *"( Me, Myself, and Sam )"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.6,.14,0,1)`, `cubic-bezier(.35,.42,0,1)`, `cubic-bezier(.19,1,.22,1)`
- **Extracted Stylesheet Rules (`inherited-band`)**:
- `body { font-size:15rem;line-height:1.21;font-weight:400 }`
- `.h1 { font-size:115rem }`
- `.h3 { font-size:25rem;font-weight:400 }`
- `grid div { background:ff03 }`
- `.smart-text .line { display:block;font-weight:inherit;will-change:transform }`
- **Per-Selector Transition Rules**:
- **Selector `#loading`**: `transition: opacity .5s cubic-bezier(.6,.14,0,1)` extracted from `inherited-band` stylesheet.
- **Selector `.rich-text a:after`**: `transition: transform 1s cubic-bezier(.6,.14,0,1)` extracted from `inherited-band` stylesheet.
- **Selector `#nav a:after`**: `transition: transform 1s cubic-bezier(.6,.14,0,1)` extracted from `inherited-band` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.6,.14,0,1)`)**: Governs interactive state transitions across `<header.header>` and `<section.no-transition>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`) with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`inherited-band`)**: Orchestrate `<section.member>` (`I N H E R I T E D`, `103.5px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.6,.14,0,1)` and spring `{ stiffness: 210, damping: 28, mass: 0.95 }`.
- **Scroll & Motion Runtime (`inherited-band`)**: Implement `native` progression up to `4747px` across `6` chapters via Framer Motion (`motion/react`) + Lenis smooth inertia (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`inherited-band`)**: I N H E R I T E D (0%) -> E D E R A N A Y A (22%) -> #diego (44%) -> #manuel (66%) -> #bats (88%) -> #bats (100%).
- **Hover & State Micro-Physics (`inherited-band`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.member>` and `<section.no-transition>` with `cubic-bezier(.6,.14,0,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `inherited-band`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | I N H E R I T E D | `7` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `22%` | E D E R A N A Y A | `8` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `44%` | #diego | `8` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2550px` | `66%` | #manuel | `7` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `3400px` | `88%` | #bats | `7` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `3847px` | `100%` | #bats | `7` | [desktop-step-06.webp](assets/desktop-step-06.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | I N H E R I T E D | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `0px` | `50%` | I N H E R I T E D | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `0px` | `100%` | I N H E R I T E D | [mobile-step-03.webp](assets/mobile-step-03.webp) |

