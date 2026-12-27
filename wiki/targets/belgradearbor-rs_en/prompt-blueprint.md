---
title: "UI Prompt Blueprint: belgradearbor-rs_en"
date: 2026-12-27
captured_at: 2026-12-27
target: "belgradearbor-rs_en"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 8
subpages_crawled: 2
http_status: 200
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#fdfbef` / `#2e3a26`)"
---

# UI Design System & Master Generation Blueprint: belgradearbor-rs_en

> **Belgrade Arbor · Residential & Business Complex in New Belgrade** (https://belgradearbor.rs/en) — Discover Belgrade Arbor - premium apartments and business spaces in New Belgrade. Explore residences, amenities, location, and availability.

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Belgrade Arbor · Residential & Business Complex in New Belgrade** (`https://belgradearbor.rs/en`). Discover Belgrade Arbor - premium apartments and business spaces in New Belgrade. Explore residences, amenities, location, and availability.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#fdfbef` / `#2e3a26`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#fdfbef` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#2e3a26` accents.
  - **Grounded Typographic Hierarchy**: Pairs `editorialOld` for display copy (`BELGRADE ARBOR`) with `editorialOld Fallback` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `1601px` container bounds (`gap: 0px (flush layout)`, padding `0px`) with `cubic-bezier(.4,0,.2,1)` easing and Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=8500px` / doc `20121px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1601px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `0px` lateral canvas padding with `0px (flush layout)` grid gap.
- **Border Radius Scale**: `0.25rem`, `1.25rem`, `1.75rem`, `9999px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1601px`, `gap: 0px (flush layout)`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `0px` horizontal padding.
- **Extracted CSS Media Queries**: `@media not all and (min-width:1121px)`, `@media not all and (min-width:601px)`, `@media (min-width:481px)`, `@media (min-width:601px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#fdfbef` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffffff` | `var(--card)` in `:root` |
| **Interactive Accent / Highlight** | `#2e3a26` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#737373` | `var(--muted-foreground)` in `:root` |
| **Structural Hairline Border** | `#e5e5e5` | `var(--border)` in `:root` |
| **Variable Token (`--card-foreground`)** | `#0a0a0a` | `var(--card-foreground)` in `:root` |
| **Variable Token (`--primary`)** | `#171717` | `var(--primary)` in `:root` |
| **Variable Token (`--primary-foreground`)** | `#fafafa` | `var(--primary-foreground)` in `:root` |
| **Variable Token (`--secondary`)** | `#f5f5f5` | `var(--secondary)` in `:root` |
| **Variable Token (`--destructive`)** | `#e40014` | `var(--destructive)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--radius` | `.625rem` | Elevation / Border Token |
| `--background` | `var(--color-vanilla)` | Canvas / Surface Token |
| `--foreground` | `var(--color-pine-green)` | Typography Ink Token |
| `--card` | `#fff` | Color / Atmospheric Token |
| `--card-foreground` | `#0a0a0a` | Typography Ink Token |
| `--popover` | `#fff` | Color / Atmospheric Token |
| `--popover-foreground` | `#0a0a0a` | Typography Ink Token |
| `--primary` | `#171717` | Brand / Palette Token |
| `--primary-foreground` | `#fafafa` | Typography Ink Token |
| `--secondary` | `#f5f5f5` | Brand / Palette Token |
| `--secondary-foreground` | `#171717` | Typography Ink Token |
| `--muted` | `#f5f5f5` | Color / Atmospheric Token |
| `--muted-foreground` | `#737373` | Typography Ink Token |
| `--accent` | `#f5f5f5` | Brand / Palette Token |
| `--accent-foreground` | `#171717` | Typography Ink Token |
| `--destructive` | `#e40014` | Color / Atmospheric Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `editorialOld`.
- **Primary Body Stack**: `editorialOld Fallback`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 151.2px`, `line-height: 151.2px`, `font-weight: 400`); rule `).heading-1` (`font-size: 6.25rem`, `line-height: 1`, `font-weight: var(--font-we...`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 239.76px`, `line-height: 239.76px`, `font-weight: 300`); rule `).heading-2` (`font-size: 3.5rem`, `line-height: 1.1em`, `letter-spacing: .02em`, `font-weight: var(--font-we...`).
- **Body Copy**: live computed `body` (`font-size: 15.984px`, `line-height: 23.976px`, `font-weight: 400`); CSS variables `--text-base: 1rem`, `--text-base--line-height: calc(1.5 / 1)`; rule `).paragraph` (`font-size: 1rem`, `line-height: 1.2em`, `font-weight: var(--font-we...`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 15.984px`, `line-height: 23.976px`, `font-weight: 400`); CSS variables `--text-xs: .75rem`, `--text-xs--line-height: calc(1 / .75)`, `--text-sm: .875rem`; rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.4,0,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `<nav.mt-12>`**: `transition: opacity 0.3s cubic-bezier(.4,0,.2,1), transform 0.3s cubic-bezier(.4,0,.2,1)` calibrated for `belgradearbor-rs_en`.
- **Selector `<section.relative>`**: `transition: transform 0.55s cubic-bezier(.4,0,.2,1), opacity 0.55s cubic-bezier(.4,0,.2,1)` calibrated for `belgradearbor-rs_en`.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.2,1)`)**: Governs interactive state transitions across `<nav.mt-12>` and `<section.introduction-mobile>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger, Three.js / WebGL Canvas Pipeline with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `20121px`, deepest scrollY reached `8500px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`, `GSAP/ScrollTrigger`, `WebGL/Canvas`.
- **Nav / Drawer Probe (`Open navigation menu`)**: Triggered visual change (pixel diff `100.475`, captured in `assets/state-nav.webp`); revealed links: Home Home, 3D Experience 3D Expe..., Residences Residences, Business Business, Retail Spaces Retail..., Location Location.
- **Interactive Control Probe (`carousel_next`)**: Tested `Next image` (diff `0.0`).
- **Route Transition Architecture**: First internal navigation (`/en/3d`) measured as `MPA` in `8639ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Belgrade Arbor · Residential & Business Co │
│ ====================================================================== │
│ [ <nav.mt-12> (220x431px)             | Home Home · Business Busines ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.relative> (w=1440px)                          | │
│ | H1: BELGRADE ARBOR                                                 | │
│ | Substrate: #fdfbef | Ink: #000000 | Accent: #2e3a26                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.introduction-mobi) max-w: 1601px           | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Belgrade Arbor               |  | The visual identity of Belgr | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.z-1>) — Belgrade Arbor isn't               | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.to-vanilla> ) | https://belgradearbor.rs/en          │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 0px (flu)   │
│ ====================================================================== │
│ [ HEADER BAR (<nav.mt-12>             ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.relative>) — 390px Vertical Lead              | │
│ | H1: BELGRADE ARBOR                                                 | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.introduction-) — 1-Col Stack              | │
│ | [ Item 1: Belgrade Arbor                                         ] | │
│ | [ Item 2: The visual identity of Belgrade Arbor is defined...    ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.z-1>) — 1-Col (Belgrade Arbor isn)          | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.to-vanilla> ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<nav.mt-12> — `belgradearbor-rs_en`)**:
   - Landmark `<nav class="mt-12 flex">` (`220x431px`) hosting `Belgrade Arbor · Residential & Busin` navigation (`Home Home · Business Business · Location Location · Amenities Amenities · Contact Contact`), DOM attributes (`data-slot="button"`, `data-variant="darkOutline"`, `data-size="default"`, `data-slot="button"`), and stylesheet rule `.VqkbDq_className { font-family:Work Sans,Work Sans Fallback;font-style:normal }`.
2. **Hero Stage & Focal Lead (<section.relative> — `BELGRADE ARBOR`)**:
   - Landmark `<section class="relative">` presenting display lead `BELGRADE ARBOR` and copy excerpt *"BELGRADE ARBOR DESIGN"* over `#fdfbef` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.introduction-mobile> — `Belgrade Arbor`)**:
   - Landmark `<section class="introduction-mobile relative">` rendering section `Belgrade Arbor` with copy *"B E L G R A D E A R B O R D E S I G N"*, asset references (`0kbue0j55e2ep.css`, `2l_3j-qfad4j4.css`, `2zlpkz7lx5tcy.css`, `3814sw-a00xt-.css`), and grid rule `.UoXJ4a_className { font-family:editorialOld,editorialOld Fallback }`.
4. **Interactive Detail & Feature Matrix (<section.z-1> — `The visual identity of Belgrade Ar`)**:
   - Landmark `<section class="z-1 relative">` framing `The visual identity of Belgrade Arbor is defined...` and `Belgrade Arbor isn't just another addition to the...` (*"Explore in 3d Explore in 3d"*) with `#ffffff` surface cards, `#2e3a26` accents, and `small { font-size:80% }`.
5. **Colophon & Global Directory Footer (<footer.to-vanilla> — `https://belgradearbor.rs/en`)**:
   - Landmark `<footer class="to-vanilla bg-linear-to-t">` anchoring `Belgrade Arbor · Residential & B` footer links (`Home Home · Business Business · Location Location · Amenities Amenities · Contact Contact`), copy *"A clear architectural vision, a carefully selected location,"*, and `#e5e5e5` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=200px`, `0%`): Active landmark `BELGRADE ARBOR` · sticky/fixed elements: `3`
- **Step 02** (`y=850px`, `4%`): Active landmark `The visual identity of Belgrade Arbor is defined...` · sticky/fixed elements: `3`
- **Step 03** (`y=1700px`, `9%`): Active landmark `The visual identity of Belgrade Arbor is defined...` · sticky/fixed elements: `3`
- **Step 04** (`y=3400px`, `18%`): Active landmark `The visual identity of Belgrade Arbor is defined...` · sticky/fixed elements: `3`
- **Step 05** (`y=4250px`, `22%`): Active landmark `The visual identity of Belgrade Arbor is defined...` · sticky/fixed elements: `3`
- **Step 06** (`y=5950px`, `31%`): Active landmark `The visual identity of Belgrade Arbor is defined...` · sticky/fixed elements: `3`
- **Step 07** (`y=7650px`, `40%`): Active landmark `The visual identity of Belgrade Arbor is defined...` · sticky/fixed elements: `3`
- **Step 08** (`y=8500px`, `44%`): Active landmark `The visual identity of Belgrade Arbor is defined...` · sticky/fixed elements: `3`

### Multi-Page Internal Route Map
- **Detail Route (`/en/3d`)**: `https://belgradearbor.rs/en/3d` — H1: `en-3d`, scrollHeight `900px`, transition `MPA` (`8639ms`)
- **Detail Route (`/en/residences`)**: `https://belgradearbor.rs/en/residences` — H1: `RESIDENCES`, scrollHeight `6408px`, transition `direct` (`3018ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: belgradearbor-rs_en (Belgrade Arbor · Residential & Business Complex in New Belgrade)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `belgradearbor-rs_en` (**Belgrade Arbor · Residential & Business Complex in New Belgrade** — `https://belgradearbor.rs/en`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#fdfbef` / `#2e3a26`).
- **Identity & Domain Context**: Discover Belgrade Arbor - premium apartments and business spaces in New Belgrade. Explore residences, amenities, location, and availability.
- **Primary Substrate**: `#fdfbef` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#2e3a26`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#fdfbef` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#2e3a26` accents.
  - **Grounded Typographic Hierarchy**: Pairs `editorialOld` for display copy (`BELGRADE ARBOR`) with `editorialOld Fallback` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `1601px` container bounds (`gap: 0px (flush layout)`, padding `0px`) with `cubic-bezier(.4,0,.2,1)` easing and Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `belgradearbor-rs_en` in your global stylesheet:

:root {
  /* Belgrade Arbor · Residential & Business Complex in New Belgrade (belgradearbor-rs_en) — Live-Grounded CSS Variables */
  --radius: .625rem; /* Elevation / Border Token (belgradearbor-rs_en) */
  --background: var(--color-vanilla); /* Canvas / Surface Token (belgradearbor-rs_en) */
  --foreground: var(--color-pine-green); /* Typography Ink Token (belgradearbor-rs_en) */
  --card: #fff; /* Color / Atmospheric Token (belgradearbor-rs_en) */
  --card-foreground: #0a0a0a; /* Typography Ink Token (belgradearbor-rs_en) */
  --popover: #fff; /* Color / Atmospheric Token (belgradearbor-rs_en) */
  --popover-foreground: #0a0a0a; /* Typography Ink Token (belgradearbor-rs_en) */
  --primary: #171717; /* Brand / Palette Token (belgradearbor-rs_en) */
  --primary-foreground: #fafafa; /* Typography Ink Token (belgradearbor-rs_en) */
  --secondary: #f5f5f5; /* Brand / Palette Token (belgradearbor-rs_en) */
  --secondary-foreground: #171717; /* Typography Ink Token (belgradearbor-rs_en) */
  --muted: #f5f5f5; /* Color / Atmospheric Token (belgradearbor-rs_en) */
  --muted-foreground: #737373; /* Typography Ink Token (belgradearbor-rs_en) */
  --accent: #f5f5f5; /* Brand / Palette Token (belgradearbor-rs_en) */
  --accent-foreground: #171717; /* Typography Ink Token (belgradearbor-rs_en) */
  --destructive: #e40014; /* Color / Atmospheric Token (belgradearbor-rs_en) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#fdfbef` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#ffffff` — grounded in `var(--card)` in `:root`
- **Interactive Accent / Highlight**: `#2e3a26` — grounded in live computed `a` `color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#737373` — grounded in `var(--muted-foreground)` in `:root`
- **Structural Hairline Border**: `#e5e5e5` — grounded in `var(--border)` in `:root`
- **Variable Token (`--card-foreground`)**: `#0a0a0a` — grounded in `var(--card-foreground)` in `:root`
- **Variable Token (`--primary`)**: `#171717` — grounded in `var(--primary)` in `:root`
- **Variable Token (`--primary-foreground`)**: `#fafafa` — grounded in `var(--primary-foreground)` in `:root`
- **Variable Token (`--secondary`)**: `#f5f5f5` — grounded in `var(--secondary)` in `:root`
- **Variable Token (`--destructive`)**: `#e40014` — grounded in `var(--destructive)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1601px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `0px` lateral canvas padding with `0px (flush layout)` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1601px`, `gap: 0px (flush layout)`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `0px` horizontal padding
- **Media Queries**: `@media not all and (min-width:1121px)`, `@media not all and (min-width:601px)`, `@media (min-width:481px)`, `@media (min-width:601px)`
- **Corner Radii**: `0.25rem`, `1.25rem`, `1.75rem`, `9999px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `editorialOld`
- **Body Font Stack**: `editorialOld Fallback`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1` (`font-size: 151.2px`, `line-height: 151.2px`, `font-weight: 400`); rule `).heading-1` (`font-size: 6.25rem`, `line-height: 1`, `font-weight: var(--font-we...`)
- **H2 Section Rule**: live computed `h2` (`font-size: 239.76px`, `line-height: 239.76px`, `font-weight: 300`); rule `).heading-2` (`font-size: 3.5rem`, `line-height: 1.1em`, `letter-spacing: .02em`, `font-weight: var(--font-we...`)
- **Body Copy Rule**: live computed `body` (`font-size: 15.984px`, `line-height: 23.976px`, `font-weight: 400`); CSS variables `--text-base: 1rem`, `--text-base--line-height: calc(1.5 / 1)`; rule `).paragraph` (`font-size: 1rem`, `line-height: 1.2em`, `font-weight: var(--font-we...`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 15.984px`, `line-height: 23.976px`, `font-weight: 400`); CSS variables `--text-xs: .75rem`, `--text-xs--line-height: calc(1 / .75)`, `--text-sm: .875rem`; rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `belgradearbor-rs_en` (`Belgrade Arbor · Residential & Business Complex in New Belgrade`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<nav.mt-12> — `belgradearbor-rs_en`)**:
   - DOM & Selectors: Landmark `<nav class="mt-12 flex">` (`220x431px`) hosting `Belgrade Arbor · Residential & Busin` navigation (`Home Home · Business Business · Location Location · Amenities Amenities · Contact Contact`), DOM attributes (`data-slot="button"`, `data-variant="darkOutline"`, `data-size="default"`, `data-slot="button"`), and stylesheet rule `.VqkbDq_className { font-family:Work Sans,Work Sans Fallback;font-style:normal }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<nav.mt-12> — belgradearbor-rs_en)** (`belgradearbor-rs_en`) adapts across `@media not all and (min-width:1121px)`, `@media not all and (min-width:601px)`, `@media (min-width:481px)`, `@media (min-width:601px)` with `cubic-bezier(.4,0,.2,1)` transitions and links `Home Home · Business Business · Location Location · Amenities Amenities · Contact Contact`.
2. **Hero Stage & Focal Lead (<section.relative> — `BELGRADE ARBOR`)**:
   - DOM & Selectors: Landmark `<section class="relative">` presenting display lead `BELGRADE ARBOR` and copy excerpt *"BELGRADE ARBOR DESIGN"* over `#fdfbef` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#fdfbef` background with `#000000` headline `BELGRADE ARBOR`.
3. **Primary Showcase & Content Grid (<section.introduction-mobile> — `Belgrade Arbor`)**:
   - DOM & Selectors: Landmark `<section class="introduction-mobile relative">` rendering section `Belgrade Arbor` with copy *"B E L G R A D E A R B O R D E S I G N"*, asset references (`0kbue0j55e2ep.css`, `2l_3j-qfad4j4.css`, `2zlpkz7lx5tcy.css`, `3814sw-a00xt-.css`), and grid rule `.UoXJ4a_className { font-family:editorialOld,editorialOld Fallback }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.introduction-mobile> — Belgrade Arbor)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1601px`, `gap: 0px (flush layout)`) on desktop and Single-column vertical stack at `390px` viewport width with `0px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.z-1> — `The visual identity of Belgrade Ar`)**:
   - DOM & Selectors: Landmark `<section class="z-1 relative">` framing `The visual identity of Belgrade Arbor is defined...` and `Belgrade Arbor isn't just another addition to the...` (*"Explore in 3d Explore in 3d"*) with `#ffffff` surface cards, `#2e3a26` accents, and `small { font-size:80% }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.z-1> — The visual identity of Belgrade Ar)** uses `0.25rem`, `1.25rem`, `1.75rem`, `9999px` radii, `#2e3a26` highlights, and assets (0kbue0j55e2ep.css, 2l_3j-qfad4j4.css, 2zlpkz7lx5tcy.css).
5. **Colophon & Global Directory Footer (<footer.to-vanilla> — `https://belgradearbor.rs/en`)**:
   - DOM & Selectors: Landmark `<footer class="to-vanilla bg-linear-to-t">` anchoring `Belgrade Arbor · Residential & B` footer links (`Home Home · Business Business · Location Location · Amenities Amenities · Contact Contact`), copy *"A clear architectural vision, a carefully selected location,"*, and `#e5e5e5` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.to-vanilla> — https://belgradearbor.rs/en)** aligns to `1601px` (non-`@media` desktop container stylesheet rule) with `0px` lateral canvas padding with `0px (flush layout)` grid gap and attributes (data-slot="button", data-variant="darkOutline", data-size="default").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"BELGRADE ARBOR DESIGN"*
- Copy Excerpt 2: *"B E L G R A D E A R B O R D E S I G N"*
- Copy Excerpt 3: *"Explore in 3d Explore in 3d"*
- Copy Excerpt 4: *"A clear architectural vision, a carefully selected location, and thoughtfully cura..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.4,0,.2,1)`
- **Extracted Stylesheet Rules (`belgradearbor-rs_en`)**:
- `.VqkbDq_className { font-family:Work Sans,Work Sans Fallback;font-style:normal }`
- `.UoXJ4a_className { font-family:editorialOld,editorialOld Fallback }`
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `table { text-indent:0;border-color:inherit;border-collapse:collapse }`
- **Per-Selector Transition Rules**:
- **Selector `<nav.mt-12>`**: `transition: opacity 0.3s cubic-bezier(.4,0,.2,1), transform 0.3s cubic-bezier(.4,0,.2,1)` calibrated for `belgradearbor-rs_en`.
- **Selector `<section.relative>`**: `transition: transform 0.55s cubic-bezier(.4,0,.2,1), opacity 0.55s cubic-bezier(.4,0,.2,1)` calibrated for `belgradearbor-rs_en`.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.2,1)`)**: Governs interactive state transitions across `<nav.mt-12>` and `<section.introduction-mobile>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger, Three.js / WebGL Canvas Pipeline with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`belgradearbor-rs_en`)**: Orchestrate `<section.relative>` (`BELGRADE ARBOR`, `151.2px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.4,0,.2,1)` and spring `{ stiffness: 300, damping: 32, mass: 0.9 }`.
- **Scroll & Motion Runtime (`belgradearbor-rs_en`)**: Implement `native` progression up to `20121px` across `8` chapters via Three.js / WebGL stage + Framer Motion (`motion/react`) HUD + Lenis (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`belgradearbor-rs_en`)**: BELGRADE ARBOR (0%) -> The visual identity of Belg... (4%) -> The visual identity of Belg... (9%) -> The visual identity of Belg... (18%) -> The visual identity of Belg... (22%) -> The visual identity of Belg... (31%) -> The visual identity of Belg... (40%) -> The visual identity of Belg... (44%).
- **Navigation Drawer / Menu State (`belgradearbor-rs_en`)**: Replicate interactive menu toggle (`Open navigation menu`) with `<AnimatePresence>` and Escape-to-close keyboard handling.
- **Hover & State Micro-Physics (`belgradearbor-rs_en`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.relative>` and `<section.introduction-mobile>` with `cubic-bezier(.4,0,.2,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`belgradearbor-rs_en`)**: Scaffold internal routes `/en/3d` (detail, MPA), `/en/residences` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `belgradearbor-rs_en`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `200px` | `0%` | BELGRADE ARBOR | `3` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `4%` | The visual identity of Belgrade Arbor is defi... | `3` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `9%` | The visual identity of Belgrade Arbor is defi... | `3` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `3400px` | `18%` | The visual identity of Belgrade Arbor is defi... | `3` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `4250px` | `22%` | The visual identity of Belgrade Arbor is defi... | `3` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `5950px` | `31%` | The visual identity of Belgrade Arbor is defi... | `3` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `7650px` | `40%` | The visual identity of Belgrade Arbor is defi... | `3` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `8500px` | `44%` | The visual identity of Belgrade Arbor is defi... | `3` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | BELGRADE ARBOR | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `7200px` | `50%` | #Residences | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `14400px` | `100%` | AMENITIES | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Interactive UI State Captures (`1440×900` WebP)
| State Type | Trigger / Observation | Visual Asset |
| :--- | :--- | :--- |
| `nav_menu` | Nav/Menu opened (`Open navigation menu`, diff `100.475`) | [state-nav.webp](assets/state-nav.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://belgradearbor.rs/en/3d` | en-3d | `900px` | `MPA` (`8639ms`) | [subpage-01-en-3d.webp](assets/subpage-01-en-3d.webp) |
| `2` | `detail` | `https://belgradearbor.rs/en/residences` | RESIDENCES | `6408px` | `direct` (`3018ms`) | [subpage-02-en-residences.webp](assets/subpage-02-en-residences.webp) |

