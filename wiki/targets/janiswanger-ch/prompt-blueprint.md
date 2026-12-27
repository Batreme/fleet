---
title: "UI Prompt Blueprint: janiswanger-ch"
date: 2026-12-27
captured_at: 2026-12-27
target: "janiswanger-ch"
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
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#e5e5e5` / `#007bc4`)"
---

# UI Design System & Master Generation Blueprint: janiswanger-ch

> **Janis Wanger — Creative Engineer in Bern** (https://janiswanger.ch) — Portfolio of Janis Wanger, a creative Frontend Engineer in Bern working across design and code. Projects, experience, and how to get in t...

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Janis Wanger — Creative Engineer in Bern** (`https://janiswanger.ch`). Portfolio of Janis Wanger, a creative Frontend Engineer in Bern working across design and code. Projects, experience, and how to get in t...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#e5e5e5` / `#007bc4`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#e5e5e5` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#007bc4` accents.
  - **Grounded Typographic Hierarchy**: Uses `PolySans` across display (`Janis is a Bern-based creative Front`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 8px`, padding `var(--spacing-container-level-1)`) with `cubic-bezier(.4,0,1,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `9679px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `var(--spacing-container-level-1)` lateral canvas padding with `8px` grid gap.
- **Border Radius Scale**: `9999px`, `0.25rem`, `999px`, `50%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 8px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `var(--spacing-container-level-1)` horizontal padding.
- **Extracted CSS Media Queries**: `@media (width>=48rem)`, `@media (prefers-reduced-motion:reduce)`, `@media not all and (width>=64rem)`, `@media not all and (width>=48rem)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#e5e5e5` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ff8a3d` | live computed `footer` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#007bc4` | `var(--color-accent-inverted)` in `:root` |
| **Secondary / Muted Copy** | `#6d6a66` | `var(--color-muted)` in `:root` |
| **Structural Hairline Border** | `#c8c8c8` | `var(--color-hairline)` in `:root` (`1a1a1924`) |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--page-transition-duration` | `.45s` | Motion / Easing Token |
| `--page-transition-ease` | `cubic-bezier(.22, 1, .36, 1)` | Motion / Easing Token |
| `--page-transition-blur` | `1rem` | Motion / Easing Token |
| `--spacing-container-level-1` | `4svw` | Layout / Spatial Grid Token |
| `--spacing-container-level-2` | `6svw` | Layout / Spatial Grid Token |
| `--spacing-container-level-3` | `8svw` | Layout / Spatial Grid Token |
| `--spacing-container-level-4` | `10svw` | Layout / Spatial Grid Token |
| `--navbar-height` | `3rem` | Layout / Spatial Grid Token |
| `--font-sans` | `PolySans, ui-sans-serif, system-ui, sans-serif` | Typography / Scale Token |
| `--font-serif` | `Georgia, ui-serif, "Times New Roman", Times, serif` | Typography / Scale Token |
| `--spacing` | `.25rem` | Layout / Spatial Grid Token |
| `--text-xs` | `.75rem` | Typography Ink Token |
| `--text-xs--line-height` | `1.33333` | Typography Ink Token |
| `--text-sm` | `.875rem` | Typography Ink Token |
| `--text-sm--line-height` | `1.42857` | Typography Ink Token |
| `--text-base` | `1rem` | Typography Ink Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `PolySans`.
- **Primary Body Stack**: `PolySans`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 50.4px`, `line-height: 56.448px`, `font-weight: 700`, `letter-spacing: -1.26px`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 86.4px`, `line-height: 82.08px`, `font-weight: 700`, `letter-spacing: -2.16px`); CSS variables `--text-2xl: 1.5rem`, `--text-2xl--line-height: 1.33333`.
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 25.6px`, `font-weight: 400`); CSS variables `--text-base: 1rem`, `--text-base--line-height: 1.5`; rule `)body` (`line-height: 1.6`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 25.6px`, `font-weight: 400`); CSS variables `--text-xs: .75rem`, `--text-xs--line-height: 1.33333`, `--text-sm: .875rem`; rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.4,0,1,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.chladni-slider::-webkit-slider-thumb`**: `transition: transform .12s` extracted from `janiswanger-ch` stylesheet.
- **Selector `.js-color-text[data-v-6b463a05]`**: `transition: fill .18s` extracted from `janiswanger-ch` stylesheet.
- **Selector `.like-counter__digit-wheel[data-v-99c0fedc]`**: `transition: transform .42s cubic-bezier(.4,0,1,1)` extracted from `janiswanger-ch` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,1,1)`)**: Governs interactive state transitions across `<header.hero-home>` and `<section.scroll-mt-navbar-height>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `9679px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Janis Wanger — Creative Engineer in Bern   │
│ ====================================================================== │
│ [ <header.hero-home> (1430x900px)     | Main navigation              ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.py-32> (w=1430px)                             | │
│ | H1: Janis is a Bern-based creative Frontend Engineer...            | │
│ | Substrate: #e5e5e5 | Ink: #000000 | Accent: #007bc4                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.scroll-mt-navbar-) max-w: 1440px           | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Technical skills             |  | Want to work together ?      | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<article.skills-enter>) — Will I fit in your of     | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.site-footer>) | https://janiswanger.ch               │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 8px)        │
│ ====================================================================== │
│ [ HEADER BAR (<header.hero-home>      ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.py-32>) — 390px Vertical Lead                 | │
│ | H1: Janis is a Bern-based creative Frontend Engineer...            | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.scroll-mt-nav) — 1-Col Stack              | │
│ | [ Item 1: Technical skills                                       ] | │
│ | [ Item 2: Want to work together ?                                ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<article.skills-enter>) — 1-Col (Will I fit in your) | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.site-footer>) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.hero-home> — `janiswanger-ch`)**:
   - Landmark `<header class="hero-home gap-2">` (`1430x900px`) hosting `Janis Wanger — Creative Engineer in ` navigation (`Main navigation`), DOM attributes (`data-v-6b463a05`, `data-v-8c9fb0da`, `data-v-163802bc`, `data-container-indent="level-4"`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<section.py-32> — `Janis is a Bern-based creative Fro`)**:
   - Landmark `<section class="py-32 scroll-mt-navbar-height">` presenting display lead `Janis is a Bern-based creative Frontend Engineer...` and copy excerpt *"Sometimes the frequencies just match"* over `#e5e5e5` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.scroll-mt-navbar-height> — `Technical skills`)**:
   - Landmark `<section class="py-32 scroll-mt-navbar-height">` rendering section `Technical skills` with copy *"so beautiful patterns emerge."*, asset references (`entry.CeVzuLMF.css`, `HireBadge.BgIwIulx.css`, `AutoplayVideo.ulh4C2Gx.css`, `CursorPlateTrail.BgNG84TB.css`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<article.skills-enter> — `Want to work together ?`)**:
   - Landmark `<article class="skills-enter relative">` framing `Want to work together ?` and `Will I fit in your office?` (*"Based in Switzerland, Bern"*) with `#ff8a3d` surface cards, `#007bc4` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
5. **Colophon & Global Directory Footer (<footer.site-footer> — `https://janiswanger.ch`)**:
   - Landmark `<footer class="site-footer overflow-x-clip">` anchoring `Janis Wanger — Creative Engineer` footer links (`Main navigation`), copy *"0 1 2 3 4 5 6 7 8 9 ' 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 "*, and `#c8c8c8` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `#about` · sticky/fixed elements: `3`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: janiswanger-ch (Janis Wanger — Creative Engineer in Bern)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `janiswanger-ch` (**Janis Wanger — Creative Engineer in Bern** — `https://janiswanger.ch`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#e5e5e5` / `#007bc4`).
- **Identity & Domain Context**: Portfolio of Janis Wanger, a creative Frontend Engineer in Bern working across design and code. Projects, experience, and how to get in t...
- **Primary Substrate**: `#e5e5e5` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#007bc4`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#e5e5e5` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#007bc4` accents.
  - **Grounded Typographic Hierarchy**: Uses `PolySans` across display (`Janis is a Bern-based creative Front`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 8px`, padding `var(--spacing-container-level-1)`) with `cubic-bezier(.4,0,1,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `janiswanger-ch` in your global stylesheet:

:root {
  /* Janis Wanger — Creative Engineer in Bern (janiswanger-ch) — Live-Grounded CSS Variables */
  --page-transition-duration: .45s; /* Motion / Easing Token (janiswanger-ch) */
  --page-transition-ease: cubic-bezier(.22, 1, .36, 1); /* Motion / Easing Token (janiswanger-ch) */
  --page-transition-blur: 1rem; /* Motion / Easing Token (janiswanger-ch) */
  --spacing-container-level-1: 4svw; /* Layout / Spatial Grid Token (janiswanger-ch) */
  --spacing-container-level-2: 6svw; /* Layout / Spatial Grid Token (janiswanger-ch) */
  --spacing-container-level-3: 8svw; /* Layout / Spatial Grid Token (janiswanger-ch) */
  --spacing-container-level-4: 10svw; /* Layout / Spatial Grid Token (janiswanger-ch) */
  --navbar-height: 3rem; /* Layout / Spatial Grid Token (janiswanger-ch) */
  --font-sans: PolySans, ui-sans-serif, system-ui, sans-serif; /* Typography / Scale Token (janiswanger-ch) */
  --font-serif: Georgia, ui-serif, "Times New Roman", Times, serif; /* Typography / Scale Token (janiswanger-ch) */
  --spacing: .25rem; /* Layout / Spatial Grid Token (janiswanger-ch) */
  --text-xs: .75rem; /* Typography Ink Token (janiswanger-ch) */
  --text-xs--line-height: 1.33333; /* Typography Ink Token (janiswanger-ch) */
  --text-sm: .875rem; /* Typography Ink Token (janiswanger-ch) */
  --text-sm--line-height: 1.42857; /* Typography Ink Token (janiswanger-ch) */
  --text-base: 1rem; /* Typography Ink Token (janiswanger-ch) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#e5e5e5` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#ff8a3d` — grounded in live computed `footer` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#007bc4` — grounded in `var(--color-accent-inverted)` in `:root`
- **Secondary / Muted Copy**: `#6d6a66` — grounded in `var(--color-muted)` in `:root`
- **Structural Hairline Border**: `#c8c8c8` — grounded in `var(--color-hairline)` in `:root` (`1a1a1924`)

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `var(--spacing-container-level-1)` lateral canvas padding with `8px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 8px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `var(--spacing-container-level-1)` horizontal padding
- **Media Queries**: `@media (width>=48rem)`, `@media (prefers-reduced-motion:reduce)`, `@media not all and (width>=64rem)`, `@media not all and (width>=48rem)`
- **Corner Radii**: `9999px`, `0.25rem`, `999px`, `50%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `PolySans`
- **Body Font Stack**: `PolySans`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1` (`font-size: 50.4px`, `line-height: 56.448px`, `font-weight: 700`, `letter-spacing: -1.26px`)
- **H2 Section Rule**: live computed `h2` (`font-size: 86.4px`, `line-height: 82.08px`, `font-weight: 700`, `letter-spacing: -2.16px`); CSS variables `--text-2xl: 1.5rem`, `--text-2xl--line-height: 1.33333`
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 25.6px`, `font-weight: 400`); CSS variables `--text-base: 1rem`, `--text-base--line-height: 1.5`; rule `)body` (`line-height: 1.6`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 25.6px`, `font-weight: 400`); CSS variables `--text-xs: .75rem`, `--text-xs--line-height: 1.33333`, `--text-sm: .875rem`; rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `janiswanger-ch` (`Janis Wanger — Creative Engineer in Bern`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.hero-home> — `janiswanger-ch`)**:
   - DOM & Selectors: Landmark `<header class="hero-home gap-2">` (`1430x900px`) hosting `Janis Wanger — Creative Engineer in ` navigation (`Main navigation`), DOM attributes (`data-v-6b463a05`, `data-v-8c9fb0da`, `data-v-163802bc`, `data-container-indent="level-4"`), and stylesheet rule `small { font-size:80% }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.hero-home> — janiswanger-ch)** (`janiswanger-ch`) adapts across `@media (width>=48rem)`, `@media (prefers-reduced-motion:reduce)`, `@media not all and (width>=64rem)`, `@media not all and (width>=48rem)` with `cubic-bezier(.4,0,1,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)` transitions and links `Main navigation`.
2. **Hero Stage & Focal Lead (<section.py-32> — `Janis is a Bern-based creative Fro`)**:
   - DOM & Selectors: Landmark `<section class="py-32 scroll-mt-navbar-height">` presenting display lead `Janis is a Bern-based creative Frontend Engineer...` and copy excerpt *"Sometimes the frequencies just match"* over `#e5e5e5` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×2616px` mobile) sets `#e5e5e5` background with `#000000` headline `Janis is a Bern-based creative Frontend Engineer...`.
3. **Primary Showcase & Content Grid (<section.scroll-mt-navbar-height> — `Technical skills`)**:
   - DOM & Selectors: Landmark `<section class="py-32 scroll-mt-navbar-height">` rendering section `Technical skills` with copy *"so beautiful patterns emerge."*, asset references (`entry.CeVzuLMF.css`, `HireBadge.BgIwIulx.css`, `AutoplayVideo.ulh4C2Gx.css`, `CursorPlateTrail.BgNG84TB.css`), and grid rule `sub { bottom:-.25em }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.scroll-mt-navbar-height> — Technical skills)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 8px`) on desktop and Single-column vertical stack at `390px` viewport width with `var(--spacing-container-level-1)` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<article.skills-enter> — `Want to work together ?`)**:
   - DOM & Selectors: Landmark `<article class="skills-enter relative">` framing `Want to work together ?` and `Will I fit in your office?` (*"Based in Switzerland, Bern"*) with `#ff8a3d` surface cards, `#007bc4` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<article.skills-enter> — Want to work together ?)** uses `9999px`, `0.25rem`, `999px`, `50%` radii, `#007bc4` highlights, and assets (entry.CeVzuLMF.css, HireBadge.BgIwIulx.css, AutoplayVideo.ulh4C2Gx.css).
5. **Colophon & Global Directory Footer (<footer.site-footer> — `https://janiswanger.ch`)**:
   - DOM & Selectors: Landmark `<footer class="site-footer overflow-x-clip">` anchoring `Janis Wanger — Creative Engineer` footer links (`Main navigation`), copy *"0 1 2 3 4 5 6 7 8 9 ' 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 "*, and `#c8c8c8` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.site-footer> — https://janiswanger.ch)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `var(--spacing-container-level-1)` lateral canvas padding with `8px` grid gap and attributes (data-v-6b463a05, data-v-8c9fb0da, data-v-163802bc).

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Sometimes the frequencies just match"*
- Copy Excerpt 2: *"so beautiful patterns emerge."*
- Copy Excerpt 3: *"Based in Switzerland, Bern"*
- Copy Excerpt 4: *"0 1 2 3 4 5 6 7 8 9 ' 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.4,0,1,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`
- **Extracted Stylesheet Rules (`janiswanger-ch`)**:
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `table { text-indent:0;border-color:inherit;border-collapse:collapse }`
- `progress { vertical-align:baseline }`
- `textarea { resize:vertical }`
- **Per-Selector Transition Rules**:
- **Selector `.chladni-slider::-webkit-slider-thumb`**: `transition: transform .12s` extracted from `janiswanger-ch` stylesheet.
- **Selector `.js-color-text[data-v-6b463a05]`**: `transition: fill .18s` extracted from `janiswanger-ch` stylesheet.
- **Selector `.like-counter__digit-wheel[data-v-99c0fedc]`**: `transition: transform .42s cubic-bezier(.4,0,1,1)` extracted from `janiswanger-ch` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,1,1)`)**: Governs interactive state transitions across `<header.hero-home>` and `<section.scroll-mt-navbar-height>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`janiswanger-ch`)**: Orchestrate `<section.py-32>` (`Janis is a Bern-based creative Fr...`, `50.4px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.4,0,1,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`janiswanger-ch`)**: Implement `native` progression up to `9679px` across `1` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`janiswanger-ch`)**: #about (0%).
- **Hover & State Micro-Physics (`janiswanger-ch`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.py-32>` and `<section.scroll-mt-navbar-height>` with `cubic-bezier(.4,0,1,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `janiswanger-ch`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | #about | `3` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | #about | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `4663px` | `50%` | Will I fit in your office? | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `8999px` | `100%` | Contact | [mobile-step-03.webp](assets/mobile-step-03.webp) |

