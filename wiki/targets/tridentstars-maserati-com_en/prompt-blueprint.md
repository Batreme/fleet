---
title: "UI Prompt Blueprint: tridentstars-maserati-com_en"
date: 2026-12-27
captured_at: 2026-12-27
target: "tridentstars-maserati-com_en"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 1
subpages_crawled: 1
http_status: 200
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#ffc845`)"
---

# UI Design System & Master Generation Blueprint: tridentstars-maserati-com_en

> **Discover Maserati’s Trident Constellation in the Sky** (https://tridentstars.maserati.com/en/) — A real constellation of stars created to celebrate 100 years of vision, performance and iconic design.

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Discover Maserati’s Trident Constellation in the Sky** (`https://tridentstars.maserati.com/en/`). A real constellation of stars created to celebrate 100 years of vision, performance and iconic design.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#ffc845`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `html` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#ffc845` accents.
  - **Grounded Typographic Hierarchy**: Uses `TWK Everett` across display (`100 YEARS OF THE TRIDENT LOGO 1 0 0 `) and body copy, paired with `Roboto Mono` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `96rem` container bounds (`gap: 1rem`, padding `24px`) with `cubic-bezier(.4,0,1,1)` easing and Three.js / WebGL Canvas Pipeline.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `96rem` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `24px` lateral canvas padding with `1rem` grid gap.
- **Border Radius Scale**: `1rem`, `9999px`, `0.75rem`, `64px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 96rem`, `gap: 1rem`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `24px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-width:27.5rem)`, `@media (min-width:40rem)`, `@media (min-width:51.25rem)`, `@media (min-width:64rem)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#2d2d2d` | `var(--tl-thumb-bg)` in `:root` |
| **Interactive Accent / Highlight** | `#ffc845` | `var(--color-accent-yellow)` in `:root` |
| **Secondary / Muted Copy** | `#a1a5a8` | `.text-secondary-slate-grey { color: #a1a5a8 }` |
| **Structural Hairline Border** | `#2d2d2d` | `var(--tl-border-color)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--easing` | `cubic-brazier(.19,.39,0,1.04)` | Motion / Easing Token |
| `--tl-border-color` | `#2d2d2d` | Brand / Palette Token |
| `--tl-thumb-bg` | `#2d2d2d` | Canvas / Surface Token |
| `--spin` | `0deg` | Design System Custom Token |
| `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | Typography / Scale Token |
| `--color-black` | `#000` | Canvas / Surface Token |
| `--color-white` | `#fff` | Canvas / Surface Token |
| `--spacing` | `.25rem` | Layout / Spatial Grid Token |
| `--container-xl` | `36rem` | Layout / Spatial Grid Token |
| `--container-3xl` | `48rem` | Layout / Spatial Grid Token |
| `--text-sm` | `.875rem` | Typography Ink Token |
| `--text-sm--line-height` | `1.42857` | Typography Ink Token |
| `--text-xl` | `1.25rem` | Typography Ink Token |
| `--text-xl--line-height` | `1.4` | Typography Ink Token |
| `--text-2xl` | `1.5rem` | Typography Ink Token |
| `--text-2xl--line-height` | `1.33333` | Typography Ink Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `TWK Everett`.
- **Primary Body Stack**: `TWK Everett`.
- **Technical / Metadata Stack**: `Roboto Mono`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 64px`, `line-height: 64px`, `font-weight: 200`); rule `h1` (`font-size: 1.5rem`, `line-height: 1.2`).
- **Section Heading (`H2`)**: CSS variables `--text-2xl: 1.5rem`, `--text-2xl--line-height: 1.33333`; rule `h2` (`font-size: 1.5rem`, `line-height: 1.25`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 300`); rule `p` (`font-size: .75em`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 11px`, `line-height: 15px`, `font-weight: 500`, `letter-spacing: 1px`); CSS variables `--text-sm: .875rem`, `--text-sm--line-height: 1.42857`, `--default-mono-font-family: var(--font-mono)`; rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.4,0,1,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.button[data-v-9b07791a]:after`**: `transition: all .9s` extracted from `tridentstars-maserati-com_en` stylesheet.
- **Selector `.button .button__icon[data-v-9b07791a]`**: `transition: color 25ms ease-out .45s` extracted from `tridentstars-maserati-com_en` stylesheet.
- **Selector `.button-icon[data-v-9b07791a]:after`**: `transition: opacity .8s ease-out,--opacity-border .8s ease-out` extracted from `tridentstars-maserati-com_en` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,1,1)`)**: Governs interactive state transitions across `<header.top-0>` and `<main.w-full>`.
- **Runtime Interaction Engine**: Integrates Three.js / WebGL Canvas Pipeline with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `WebGL/Canvas`.
- **Nav / Drawer Probe**: Tested trigger `EN` (diff `0.103`, below state-capture threshold).
- **Hover Physics (`primary_cta` · `START THE EXPERIENCE`)**: Computed transition `0.7s` / `cubic-bezier(0, 0, 0.2, 1)` (no static color/transform shift captured at rest).
- **Route Transition Architecture**: First internal navigation (`/en/manifest`) measured as `direct` in `2787ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Discover Maserati’s Trident Constellation  │
│ ====================================================================== │
│ [ <header.top-0> (1440x90px)          | the manifesto · discover mor ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <main.h-full> (w=1440px)                               | │
│ | H1: 100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F...           | │
│ | Substrate: #000000 | Ink: #ffffff | Accent: #ffc845                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<main.w-full>) max-w: 96rem                         | │
│ | +------------------------------+  +------------------------------+ | │
│ | | SCROLL TO EXPLORE THE TRIDEN |  | 100 YEARS OF THE TRIDENT LOG | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<main.h-full:nth(2)>) — 100 STARS BEHIND ITS        | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.z-header>   ) | https://tridentstars.maserati.com/e  │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 1rem)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.top-0>          ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<main.h-full>) — 390px Vertical Lead                   | │
│ | H1: 100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F...           | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<main.w-full>) — 1-Col Stack                       | │
│ | [ Item 1: SCROLL TO EXPLORE THE TRIDENT CONSTELLATION            ] | │
│ | [ Item 2: 100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O        ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<main.h-full:nth(2)>) — 1-Col (100 STARS BEHIND I)   | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.z-header>   ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.top-0> — `tridentstars-maserati-com_en`)**:
   - Landmark `<header class="top-0 right-0">` (`1440x90px`) hosting `Discover Maserati’s Trident Constell` navigation (`the manifesto · discover more`), DOM attributes (`data-ap="0"`, `data-v-9b07791a`, `data-v-af84c496`, `data-v-d15909b9`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<main.h-full> — `100 YEARS OF THE TRIDENT LOGO 1 0 `)**:
   - Landmark `<main class="h-full w-full">` presenting display lead `100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F...` and copy excerpt *"SCROLL TO EXPLORE THE TRIDENT CONSTELLATION"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<main.w-full> — `SCROLL TO EXPLORE THE TRIDENT CONS`)**:
   - Landmark `<main class="h-full w-full">` rendering section `SCROLL TO EXPLORE THE TRIDENT CONSTELLATION` with copy *"100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F T H E T R I D E"*, asset references (`entry.Btz3ffrH.css`, `default.CffeYOeI.css`, `MoleculesExternalLink.BgGEM1Uz.css`, `MoleculesPopup.CyDrrBxz.css`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<main.h-full:nth(2)> — `100 YEARS OF THE TRIDENT LOGO 1 0 `)**:
   - Landmark `<main class="h-full w-full">` framing `100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O ` and `100 STARS BEHIND ITS LEGEND 1 0 0 S T A R S B E ` (*"100 STARS BEHIND ITS LEGEND 1 0 0 S T A R S B E H I N D I T S L E"*) with `#2d2d2d` surface cards, `#ffc845` accents, and `table { border-collapse:collapse;border-color:inherit;text-indent:0 }`.
5. **Colophon & Global Directory Footer (<footer.z-header> — `https://tridentstars.maserati.com/en/`)**:
   - Landmark `<footer class="z-header">` anchoring `Discover Maserati’s Trident Cons` footer links (`the manifesto · discover more`), copy *"START THE EXPERIENCE"*, and `#2d2d2d` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F...` · sticky/fixed elements: `3`

### Multi-Page Internal Route Map
- **Detail Route (`/en/manifest`)**: `https://tridentstars.maserati.com/en/manifest` — H1: `100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F...`, scrollHeight `900px`, transition `direct` (`2787ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: tridentstars-maserati-com_en (Discover Maserati’s Trident Constellation in the Sky)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `tridentstars-maserati-com_en` (**Discover Maserati’s Trident Constellation in the Sky** — `https://tridentstars.maserati.com/en/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#ffc845`).
- **Identity & Domain Context**: A real constellation of stars created to celebrate 100 years of vision, performance and iconic design.
- **Primary Substrate**: `#000000` (live computed `html` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#ffc845`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `html` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#ffc845` accents.
  - **Grounded Typographic Hierarchy**: Uses `TWK Everett` across display (`100 YEARS OF THE TRIDENT LOGO 1 0 0 `) and body copy, paired with `Roboto Mono` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `96rem` container bounds (`gap: 1rem`, padding `24px`) with `cubic-bezier(.4,0,1,1)` easing and Three.js / WebGL Canvas Pipeline.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `tridentstars-maserati-com_en` in your global stylesheet:

:root {
  /* Discover Maserati’s Trident Constellation in the Sky (tridentstars-maserati-com_en) — Live-Grounded CSS Variables */
  --easing: cubic-brazier(.19,.39,0,1.04); /* Motion / Easing Token (tridentstars-maserati-com_en) */
  --tl-border-color: #2d2d2d; /* Brand / Palette Token (tridentstars-maserati-com_en) */
  --tl-thumb-bg: #2d2d2d; /* Canvas / Surface Token (tridentstars-maserati-com_en) */
  --spin: 0deg; /* Design System Custom Token (tridentstars-maserati-com_en) */
  --font-sans: ui-sans-serif, system-ui, sans-serif; /* Typography / Scale Token (tridentstars-maserati-com_en) */
  --color-black: #000; /* Canvas / Surface Token (tridentstars-maserati-com_en) */
  --color-white: #fff; /* Canvas / Surface Token (tridentstars-maserati-com_en) */
  --spacing: .25rem; /* Layout / Spatial Grid Token (tridentstars-maserati-com_en) */
  --container-xl: 36rem; /* Layout / Spatial Grid Token (tridentstars-maserati-com_en) */
  --container-3xl: 48rem; /* Layout / Spatial Grid Token (tridentstars-maserati-com_en) */
  --text-sm: .875rem; /* Typography Ink Token (tridentstars-maserati-com_en) */
  --text-sm--line-height: 1.42857; /* Typography Ink Token (tridentstars-maserati-com_en) */
  --text-xl: 1.25rem; /* Typography Ink Token (tridentstars-maserati-com_en) */
  --text-xl--line-height: 1.4; /* Typography Ink Token (tridentstars-maserati-com_en) */
  --text-2xl: 1.5rem; /* Typography Ink Token (tridentstars-maserati-com_en) */
  --text-2xl--line-height: 1.33333; /* Typography Ink Token (tridentstars-maserati-com_en) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#000000` — grounded in live computed `html` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#2d2d2d` — grounded in `var(--tl-thumb-bg)` in `:root`
- **Interactive Accent / Highlight**: `#ffc845` — grounded in `var(--color-accent-yellow)` in `:root`
- **Secondary / Muted Copy**: `#a1a5a8` — grounded in `.text-secondary-slate-grey { color: #a1a5a8 }`
- **Structural Hairline Border**: `#2d2d2d` — grounded in `var(--tl-border-color)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `96rem` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `24px` lateral canvas padding with `1rem` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 96rem`, `gap: 1rem`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `24px` horizontal padding
- **Media Queries**: `@media (min-width:27.5rem)`, `@media (min-width:40rem)`, `@media (min-width:51.25rem)`, `@media (min-width:64rem)`
- **Corner Radii**: `1rem`, `9999px`, `0.75rem`, `64px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `TWK Everett`
- **Body Font Stack**: `TWK Everett`
- **Monospace / Technical Font Stack**: `Roboto Mono`
- **H1 Display Rule**: live computed `h1` (`font-size: 64px`, `line-height: 64px`, `font-weight: 200`); rule `h1` (`font-size: 1.5rem`, `line-height: 1.2`)
- **H2 Section Rule**: CSS variables `--text-2xl: 1.5rem`, `--text-2xl--line-height: 1.33333`; rule `h2` (`font-size: 1.5rem`, `line-height: 1.25`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 300`); rule `p` (`font-size: .75em`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 11px`, `line-height: 15px`, `font-weight: 500`, `letter-spacing: 1px`); CSS variables `--text-sm: .875rem`, `--text-sm--line-height: 1.42857`, `--default-mono-font-family: var(--font-mono)`; rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `tridentstars-maserati-com_en` (`Discover Maserati’s Trident Constellation in the Sky`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.top-0> — `tridentstars-maserati-com_en`)**:
   - DOM & Selectors: Landmark `<header class="top-0 right-0">` (`1440x90px`) hosting `Discover Maserati’s Trident Constell` navigation (`the manifesto · discover more`), DOM attributes (`data-ap="0"`, `data-v-9b07791a`, `data-v-af84c496`, `data-v-d15909b9`), and stylesheet rule `small { font-size:80% }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.top-0> — tridentstars-maserati-com_en)** (`tridentstars-maserati-com_en`) adapts across `@media (min-width:27.5rem)`, `@media (min-width:40rem)`, `@media (min-width:51.25rem)`, `@media (min-width:64rem)` with `cubic-bezier(.4,0,1,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)` transitions and links `the manifesto · discover more`.
2. **Hero Stage & Focal Lead (<main.h-full> — `100 YEARS OF THE TRIDENT LOGO 1 0 `)**:
   - DOM & Selectors: Landmark `<main class="h-full w-full">` presenting display lead `100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F...` and copy excerpt *"SCROLL TO EXPLORE THE TRIDENT CONSTELLATION"* over `#000000` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×872px` mobile) sets `#000000` background with `#ffffff` headline `100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F...`.
3. **Primary Showcase & Content Grid (<main.w-full> — `SCROLL TO EXPLORE THE TRIDENT CONS`)**:
   - DOM & Selectors: Landmark `<main class="h-full w-full">` rendering section `SCROLL TO EXPLORE THE TRIDENT CONSTELLATION` with copy *"100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F T H E T R I D E"*, asset references (`entry.Btz3ffrH.css`, `default.CffeYOeI.css`, `MoleculesExternalLink.BgGEM1Uz.css`, `MoleculesPopup.CyDrrBxz.css`), and grid rule `sub { bottom:-.25em }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<main.w-full> — SCROLL TO EXPLORE THE TRIDENT CONS)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 96rem`, `gap: 1rem`) on desktop and Single-column vertical stack at `390px` viewport width with `24px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<main.h-full:nth(2)> — `100 YEARS OF THE TRIDENT LOGO 1 0 `)**:
   - DOM & Selectors: Landmark `<main class="h-full w-full">` framing `100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O ` and `100 STARS BEHIND ITS LEGEND 1 0 0 S T A R S B E ` (*"100 STARS BEHIND ITS LEGEND 1 0 0 S T A R S B E H I N D I T S L E"*) with `#2d2d2d` surface cards, `#ffc845` accents, and `table { border-collapse:collapse;border-color:inherit;text-indent:0 }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<main.h-full:nth(2)> — 100 YEARS OF THE TRIDENT LOGO 1 0 )** uses `1rem`, `9999px`, `0.75rem`, `64px` radii, `#ffc845` highlights, and assets (entry.Btz3ffrH.css, default.CffeYOeI.css, MoleculesExternalLink.BgGEM1Uz.css).
5. **Colophon & Global Directory Footer (<footer.z-header> — `https://tridentstars.maserati.com/en/`)**:
   - DOM & Selectors: Landmark `<footer class="z-header">` anchoring `Discover Maserati’s Trident Cons` footer links (`the manifesto · discover more`), copy *"START THE EXPERIENCE"*, and `#2d2d2d` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.z-header> — https://tridentstars.maserati.com/en/)** aligns to `96rem` (non-`@media` desktop container stylesheet rule) with `24px` lateral canvas padding with `1rem` grid gap and attributes (data-ap="0", data-v-9b07791a, data-v-af84c496).

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"SCROLL TO EXPLORE THE TRIDENT CONSTELLATION"*
- Copy Excerpt 2: *"100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F T H E T R I D E N T L O G O"*
- Copy Excerpt 3: *"100 STARS BEHIND ITS LEGEND 1 0 0 S T A R S B E H I N D I T S L E G E N D"*
- Copy Excerpt 4: *"START THE EXPERIENCE"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.4,0,1,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`
- **Extracted Stylesheet Rules (`tridentstars-maserati-com_en`)**:
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `table { border-collapse:collapse;border-color:inherit;text-indent:0 }`
- `progress { vertical-align:baseline }`
- `textarea { resize:vertical }`
- **Per-Selector Transition Rules**:
- **Selector `.button[data-v-9b07791a]:after`**: `transition: all .9s` extracted from `tridentstars-maserati-com_en` stylesheet.
- **Selector `.button .button__icon[data-v-9b07791a]`**: `transition: color 25ms ease-out .45s` extracted from `tridentstars-maserati-com_en` stylesheet.
- **Selector `.button-icon[data-v-9b07791a]:after`**: `transition: opacity .8s ease-out,--opacity-border .8s ease-out` extracted from `tridentstars-maserati-com_en` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,1,1)`)**: Governs interactive state transitions across `<header.top-0>` and `<main.w-full>`.
- **Runtime Interaction Engine**: Integrates Three.js / WebGL Canvas Pipeline with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`tridentstars-maserati-com_en`)**: Orchestrate `<main.h-full>` (`100 YEARS OF THE TRIDENT LOGO 1 0...`, `64.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.4,0,1,1)` and spring `{ stiffness: 300, damping: 32, mass: 0.9 }`.
- **Scroll & Motion Runtime (`tridentstars-maserati-com_en`)**: Implement `wheel` progression up to `900px` across `1` chapters via Three.js / WebGL stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`tridentstars-maserati-com_en`)**: 100 YEARS OF THE TRIDENT LO... (0%).
- **Hover & State Micro-Physics (`tridentstars-maserati-com_en`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<main.h-full>` and `<main.w-full>` with `cubic-bezier(.4,0,1,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`tridentstars-maserati-com_en`)**: Scaffold internal routes `/en/manifest` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `tridentstars-maserati-com_en`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | 100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S... | `3` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | 100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A... | [mobile-step-01.webp](assets/mobile-step-01.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://tridentstars.maserati.com/en/manifest` | 100 YEARS OF THE TRIDENT LOGO 1 0 0 Y... | `900px` | `direct` (`2787ms`) | [subpage-01-en-manifest.webp](assets/subpage-01-en-manifest.webp) |

