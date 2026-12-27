---
title: "UI Prompt Blueprint: deathbyscroll-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "deathbyscroll-com"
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
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#111111` / `#d52127`)"
---

# UI Design System & Master Generation Blueprint: deathbyscroll-com

> **Death by Scroll** (https://deathbyscroll.com) — Killer scroll animation. Perfect for product launches, microsites, and explainers. Create a cult-like devotion to your brand.

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Death by Scroll** (`https://deathbyscroll.com`). Killer scroll animation. Perfect for product launches, microsites, and explainers. Create a cult-like devotion to your brand.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#111111` / `#d52127`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#111111` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#d52127` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Girthy` for display copy (`DEATH BY SCROLL. KILLER SCROLL ANIMA`) with `Satoshi` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `1920px` container bounds (`gap: 1.5rem`, padding `24px`) with `cubic-bezier(0.2,1,0.3,1)` easing and Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=8500px` / doc `32360px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1920px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `24px` lateral canvas padding with `1.5rem` grid gap.
- **Border Radius Scale**: `6px`, `1.25rem`, `999px`, `50%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1920px`, `gap: 1.5rem`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `24px` horizontal padding.
- **Extracted CSS Media Queries**: `@media screen and (min-width:768px)`, `@media screen and (min-width:1600px)`, `@media (prefers-reduced-motion:reduce)`, `@media screen and (min-width:1020px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#111111` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#d52127` | `html.is-arriving:after { background-color: #d52127 }` |
| **Interactive Accent / Highlight** | `#d52127` | `.dxs-menu__link:hover { color: #d52127 }` |
| **Secondary / Muted Copy** | `#f4efed` | live computed `footer` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#d52127` | `.narrative-heading.narrative-he... { stroke: #d52127 }` |
| **Variable Token (`--color-medium-grey`)** | `#282828` | `var(--color-medium-grey)` in `:root` |
| **Variable Token (`--color-dark-grey`)** | `#1e1e1e` | `var(--color-dark-grey)` in `:root` |
| **Variable Token (`--color-light-grey`)** | `#777777` | `var(--color-light-grey)` in `:root` |
| **Variable Token (`--color-highlight`)** | `#e8e8e8` | `var(--color-highlight)` in `:root` |
| **Variable Token (`--color-purple`)** | `#ae5eff` | `var(--color-purple)` in `:root` |
| **Variable Token (`--color-red-muted`)** | `#ff5e5e` | `var(--color-red-muted)` in `:root` |
| **Variable Token (`--color-red-white`)** | `#fad2d2` | `var(--color-red-white)` in `:root` |
| **Variable Token (`--color-green`)** | `#4cc44c` | `var(--color-green)` in `:root` |
| **Variable Token (`--color-shadow-2`)** | `#212121` | `var(--color-shadow-2)` in `:root` |
| **Variable Token (`--color-shadow-3`)** | `#222222` | `var(--color-shadow-3)` in `:root` |
| **Variable Token (`--color-brass`)** | `#f9de95` | `var(--color-brass)` in `:root` |
| **Variable Token (`--color-brass-dark`)** | `#e7b882` | `var(--color-brass-dark)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--color-off-black` | `#111` | Canvas / Surface Token |
| `--color-medium-grey` | `#282828` | Brand / Palette Token |
| `--color-dark-grey` | `#1e1e1e` | Canvas / Surface Token |
| `--color-light-grey` | `#777` | Canvas / Surface Token |
| `--color-off-white` | `#f4efed` | Canvas / Surface Token |
| `--color-highlight` | `#e8e8e8` | Canvas / Surface Token |
| `--color-red` | `#d52127` | Brand / Palette Token |
| `--color-purple` | `#ae5eff` | Brand / Palette Token |
| `--color-red-rgb` | `213,33,39` | Brand / Palette Token |
| `--color-red-muted` | `#ff5e5e` | Brand / Palette Token |
| `--color-red-white` | `#fad2d2` | Canvas / Surface Token |
| `--color-green` | `#4cc44c` | Brand / Palette Token |
| `--color-shadow-2` | `#212121` | Brand / Palette Token |
| `--color-shadow-3` | `#222` | Brand / Palette Token |
| `--color-brass` | `#f9de95` | Brand / Palette Token |
| `--color-brass-dark` | `#e7b882` | Canvas / Surface Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Girthy`.
- **Primary Body Stack**: `Satoshi`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 66px`, `line-height: 66px`, `font-weight: 400`); CSS variables `--font-size--h1: 2.3125rem`, `--line-height--h1: 2.375rem`; rule `)h1` (`font-size: 2em`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 54px`, `line-height: 54px`, `font-weight: 400`); CSS variables `--font-size--h2: 2.5rem`, `--line-height--h2: 3rem`; rule `)h2` (`font-size: 2.5rem`, `line-height: 3rem`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 22px`, `font-weight: 400`); CSS variables `--typeface-body: "Satoshi",sans-serif`, `--typeface-body-bold: "Satoshi Black",sans-serif`, `--line-height--body: 1.375rem`; rule `)body` (`font-weight: 400`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 22px`, `font-weight: 400`); rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.2,1,0.3,1)`, `cubic-bezier(.2,1,.3,1)`, `cubic-bezier(.22,1,.36,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.outline-text span:after`**: `transition: opacity .3s ease` extracted from `deathbyscroll-com` stylesheet.
- **Selector `a svg`**: `transition: fill .5s cubic-bezier(0.2,1,0.3,1)` extracted from `deathbyscroll-com` stylesheet.
- **Selector `.preloader`**: `transition: opacity 1.2s ease,visibility 1.2s ease` extracted from `deathbyscroll-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.2,1,0.3,1)`)**: Governs interactive state transitions across `<header.dxs-header>` and `<section.temple-scene>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger, HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `32360px`, deepest scrollY reached `8500px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`, `GSAP/ScrollTrigger`, `WebGL/Canvas`.
- **Hover Physics (`primary_cta` · `THE OFFERING`)**: Computed transition `0.35s, 0.45s, 0.6s, 0.6s, 0.6s` / `ease, ease, cubic-bezier(0.22, 1, 0.36, 1), cubic-bezier(0.22, 1, 0.36, 1), cubic-bezier(0.22, 1, 0.36, 1)` (no static color/transform shift captured at rest).
- **Route Transition Architecture**: First internal navigation (`/the-offering/`) measured as `MPA` in `1923ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Death by Scroll                            │
│ ====================================================================== │
│ [ <header.dxs-header> (1440x160px)    | Summon us Summon us          ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.guided-player> (w=1440px)                     | │
│ | H1: DEATH BY SCROLL. KILLER SCROLL ANIMATION                       | │
│ | Substrate: #111111 | Ink: #ffffff | Accent: #d52127                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.temple-scene>) max-w: 1920px               | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Summon Us                    |  | The great convergence is upo | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.heads-scene>) — Everything is beginni      | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.dxs-footer> ) | https://deathbyscroll.com            │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 1.5rem)     │
│ ====================================================================== │
│ [ HEADER BAR (<header.dxs-header>     ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.guided-player>) — 390px Vertical Lead         | │
│ | H1: DEATH BY SCROLL. KILLER SCROLL ANIMATION                       | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.temple-scene>) — 1-Col Stack              | │
│ | [ Item 1: Summon Us                                              ] | │
│ | [ Item 2: The great convergence is upon us!                      ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.heads-scene>) — 1-Col (Everything is begi)  | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.dxs-footer> ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.dxs-header> — `deathbyscroll-com`)**:
   - Landmark `<header class="dxs-header">` (`1440x160px`) hosting `Death by Scroll` navigation (`Summon us Summon us`), DOM attributes (`data-open-accessibility="accessibility-toggle-..."`, `data-end-announce="Summon Us. The page n..."`, `data-guided="prev"`, `data-guided="playpause"`), and stylesheet rule `html { -webkit-text-size-adjust:100%;line-height:1.15 }`.
2. **Hero Stage & Focal Lead (<section.guided-player> — `DEATH BY SCROLL. KILLER SCROLL ANI`)**:
   - Landmark `<section class="guided-player">` presenting display lead `DEATH BY SCROLL. KILLER SCROLL ANIMATION` and copy excerpt *"A circle of hooded cult members stands on a pentagram sigil in th"* over `#111111` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.temple-scene> — `Summon Us`)**:
   - Landmark `<section class="temple-scene">` rendering section `Summon Us` with copy *"The great convergence is upon us!"*, asset references (`tg-girthyultra-webfont.woff2`, `Satoshi-Bold.woff2`, `styles.min.css`, `x.svg`), and grid rule `pre { font-family:monospace,monospace;font-size:1em }`.
4. **Interactive Detail & Feature Matrix (<section.heads-scene> — `The great convergence is upon us!`)**:
   - Landmark `<section class="heads-scene">` framing `The great convergence is upon us!` and `Everything is beginning to look the same.` (*"Everything is beginning to look the same."*) with `#d52127` surface cards, `#d52127` accents, and `small { font-size:80% }`.
5. **Colophon & Global Directory Footer (<footer.dxs-footer> — `https://deathbyscroll.com`)**:
   - Landmark `<footer class="dxs-footer">` anchoring `Death by Scroll` footer links (`Summon us Summon us`), copy *"Death by Scroll exists to restore the balance. We build scro"*, and `#d52127` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Hero` · sticky/fixed elements: `2`
- **Step 02** (`y=850px`, `3%`): Active landmark `Section @ 3%` · sticky/fixed elements: `2`
- **Step 03** (`y=2550px`, `8%`): Active landmark `DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE'S A...` · sticky/fixed elements: `2`
- **Step 04** (`y=3400px`, `11%`): Active landmark `DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE'S A...` · sticky/fixed elements: `2`
- **Step 05** (`y=5100px`, `16%`): Active landmark `DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE'S A...` · sticky/fixed elements: `3`
- **Step 06** (`y=5950px`, `19%`): Active landmark `DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE'S A...` · sticky/fixed elements: `3`
- **Step 07** (`y=7650px`, `24%`): Active landmark `DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE'S A...` · sticky/fixed elements: `3`
- **Step 08** (`y=8500px`, `27%`): Active landmark `DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE'S A...` · sticky/fixed elements: `3`

### Multi-Page Internal Route Map
- **Other Route (`/the-offering/`)**: `https://deathbyscroll.com/the-offering/` — H1: `THE OFFERING`, scrollHeight `1660px`, transition `MPA` (`1923ms`)
- **Other Route (`/death-scrolls/`)**: `https://deathbyscroll.com/death-scrolls/` — H1: `DEATH SCROLLS`, scrollHeight `1214px`, transition `direct` (`632ms`)
- **Other Route (`/summon-us/`)**: `https://deathbyscroll.com/summon-us/` — H1: `SUMMON US`, scrollHeight `1220px`, transition `direct` (`266ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: deathbyscroll-com (Death by Scroll)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `deathbyscroll-com` (**Death by Scroll** — `https://deathbyscroll.com`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#111111` / `#d52127`).
- **Identity & Domain Context**: Killer scroll animation. Perfect for product launches, microsites, and explainers. Create a cult-like devotion to your brand.
- **Primary Substrate**: `#111111` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#d52127`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#111111` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#d52127` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Girthy` for display copy (`DEATH BY SCROLL. KILLER SCROLL ANIMA`) with `Satoshi` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `1920px` container bounds (`gap: 1.5rem`, padding `24px`) with `cubic-bezier(0.2,1,0.3,1)` easing and Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `deathbyscroll-com` in your global stylesheet:

:root {
  /* Death by Scroll (deathbyscroll-com) — Live-Grounded CSS Variables */
  --color-off-black: #111; /* Canvas / Surface Token (deathbyscroll-com) */
  --color-medium-grey: #282828; /* Brand / Palette Token (deathbyscroll-com) */
  --color-dark-grey: #1e1e1e; /* Canvas / Surface Token (deathbyscroll-com) */
  --color-light-grey: #777; /* Canvas / Surface Token (deathbyscroll-com) */
  --color-off-white: #f4efed; /* Canvas / Surface Token (deathbyscroll-com) */
  --color-highlight: #e8e8e8; /* Canvas / Surface Token (deathbyscroll-com) */
  --color-red: #d52127; /* Brand / Palette Token (deathbyscroll-com) */
  --color-purple: #ae5eff; /* Brand / Palette Token (deathbyscroll-com) */
  --color-red-rgb: 213,33,39; /* Brand / Palette Token (deathbyscroll-com) */
  --color-red-muted: #ff5e5e; /* Brand / Palette Token (deathbyscroll-com) */
  --color-red-white: #fad2d2; /* Canvas / Surface Token (deathbyscroll-com) */
  --color-green: #4cc44c; /* Brand / Palette Token (deathbyscroll-com) */
  --color-shadow-2: #212121; /* Brand / Palette Token (deathbyscroll-com) */
  --color-shadow-3: #222; /* Brand / Palette Token (deathbyscroll-com) */
  --color-brass: #f9de95; /* Brand / Palette Token (deathbyscroll-com) */
  --color-brass-dark: #e7b882; /* Canvas / Surface Token (deathbyscroll-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#111111` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#d52127` — grounded in `html.is-arriving:after { background-color: #d52127 }`
- **Interactive Accent / Highlight**: `#d52127` — grounded in `.dxs-menu__link:hover { color: #d52127 }`
- **Secondary / Muted Copy**: `#f4efed` — grounded in live computed `footer` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#d52127` — grounded in `.narrative-heading.narrative-he... { stroke: #d52127 }`
- **Variable Token (`--color-medium-grey`)**: `#282828` — grounded in `var(--color-medium-grey)` in `:root`
- **Variable Token (`--color-dark-grey`)**: `#1e1e1e` — grounded in `var(--color-dark-grey)` in `:root`
- **Variable Token (`--color-light-grey`)**: `#777777` — grounded in `var(--color-light-grey)` in `:root`
- **Variable Token (`--color-highlight`)**: `#e8e8e8` — grounded in `var(--color-highlight)` in `:root`
- **Variable Token (`--color-purple`)**: `#ae5eff` — grounded in `var(--color-purple)` in `:root`
- **Variable Token (`--color-red-muted`)**: `#ff5e5e` — grounded in `var(--color-red-muted)` in `:root`
- **Variable Token (`--color-red-white`)**: `#fad2d2` — grounded in `var(--color-red-white)` in `:root`
- **Variable Token (`--color-green`)**: `#4cc44c` — grounded in `var(--color-green)` in `:root`
- **Variable Token (`--color-shadow-2`)**: `#212121` — grounded in `var(--color-shadow-2)` in `:root`
- **Variable Token (`--color-shadow-3`)**: `#222222` — grounded in `var(--color-shadow-3)` in `:root`
- **Variable Token (`--color-brass`)**: `#f9de95` — grounded in `var(--color-brass)` in `:root`
- **Variable Token (`--color-brass-dark`)**: `#e7b882` — grounded in `var(--color-brass-dark)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1920px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `24px` lateral canvas padding with `1.5rem` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1920px`, `gap: 1.5rem`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `24px` horizontal padding
- **Media Queries**: `@media screen and (min-width:768px)`, `@media screen and (min-width:1600px)`, `@media (prefers-reduced-motion:reduce)`, `@media screen and (min-width:1020px)`
- **Corner Radii**: `6px`, `1.25rem`, `999px`, `50%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Girthy`
- **Body Font Stack**: `Satoshi`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1` (`font-size: 66px`, `line-height: 66px`, `font-weight: 400`); CSS variables `--font-size--h1: 2.3125rem`, `--line-height--h1: 2.375rem`; rule `)h1` (`font-size: 2em`)
- **H2 Section Rule**: live computed `h2` (`font-size: 54px`, `line-height: 54px`, `font-weight: 400`); CSS variables `--font-size--h2: 2.5rem`, `--line-height--h2: 3rem`; rule `)h2` (`font-size: 2.5rem`, `line-height: 3rem`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 22px`, `font-weight: 400`); CSS variables `--typeface-body: "Satoshi",sans-serif`, `--typeface-body-bold: "Satoshi Black",sans-serif`, `--line-height--body: 1.375rem`; rule `)body` (`font-weight: 400`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 22px`, `font-weight: 400`); rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `deathbyscroll-com` (`Death by Scroll`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.dxs-header> — `deathbyscroll-com`)**:
   - DOM & Selectors: Landmark `<header class="dxs-header">` (`1440x160px`) hosting `Death by Scroll` navigation (`Summon us Summon us`), DOM attributes (`data-open-accessibility="accessibility-toggle-..."`, `data-end-announce="Summon Us. The page n..."`, `data-guided="prev"`, `data-guided="playpause"`), and stylesheet rule `html { -webkit-text-size-adjust:100%;line-height:1.15 }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.dxs-header> — deathbyscroll-com)** (`deathbyscroll-com`) adapts across `@media screen and (min-width:768px)`, `@media screen and (min-width:1600px)`, `@media (prefers-reduced-motion:reduce)`, `@media screen and (min-width:1020px)` with `cubic-bezier(0.2,1,0.3,1)`, `cubic-bezier(.2,1,.3,1)`, `cubic-bezier(.22,1,.36,1)` transitions and links `Summon us Summon us`.
2. **Hero Stage & Focal Lead (<section.guided-player> — `DEATH BY SCROLL. KILLER SCROLL ANI`)**:
   - DOM & Selectors: Landmark `<section class="guided-player">` presenting display lead `DEATH BY SCROLL. KILLER SCROLL ANIMATION` and copy excerpt *"A circle of hooded cult members stands on a pentagram sigil in th"* over `#111111` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#111111` background with `#ffffff` headline `DEATH BY SCROLL. KILLER SCROLL ANIMATION`.
3. **Primary Showcase & Content Grid (<section.temple-scene> — `Summon Us`)**:
   - DOM & Selectors: Landmark `<section class="temple-scene">` rendering section `Summon Us` with copy *"The great convergence is upon us!"*, asset references (`tg-girthyultra-webfont.woff2`, `Satoshi-Bold.woff2`, `styles.min.css`, `x.svg`), and grid rule `pre { font-family:monospace,monospace;font-size:1em }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.temple-scene> — Summon Us)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1920px`, `gap: 1.5rem`) on desktop and Single-column vertical stack at `390px` viewport width with `24px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.heads-scene> — `The great convergence is upon us!`)**:
   - DOM & Selectors: Landmark `<section class="heads-scene">` framing `The great convergence is upon us!` and `Everything is beginning to look the same.` (*"Everything is beginning to look the same."*) with `#d52127` surface cards, `#d52127` accents, and `small { font-size:80% }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.heads-scene> — The great convergence is upon us!)** uses `6px`, `1.25rem`, `999px`, `50%` radii, `#d52127` highlights, and assets (tg-girthyultra-webfont.woff2, Satoshi-Bold.woff2, styles.min.css).
5. **Colophon & Global Directory Footer (<footer.dxs-footer> — `https://deathbyscroll.com`)**:
   - DOM & Selectors: Landmark `<footer class="dxs-footer">` anchoring `Death by Scroll` footer links (`Summon us Summon us`), copy *"Death by Scroll exists to restore the balance. We build scro"*, and `#d52127` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.dxs-footer> — https://deathbyscroll.com)** aligns to `1920px` (non-`@media` desktop container stylesheet rule) with `24px` lateral canvas padding with `1.5rem` grid gap and attributes (data-open-accessibility="accessibility-toggle-...", data-end-announce="Summon Us. The page n...", data-guided="prev").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"A circle of hooded cult members stands on a pentagram sigil in the dark. Candles l..."*
- Copy Excerpt 2: *"The great convergence is upon us!"*
- Copy Excerpt 3: *"Everything is beginning to look the same."*
- Copy Excerpt 4: *"Death by Scroll exists to restore the balance. We build scroll animation experienc..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.2,1,0.3,1)`, `cubic-bezier(.2,1,.3,1)`, `cubic-bezier(.22,1,.36,1)`
- **Extracted Stylesheet Rules (`deathbyscroll-com`)**:
- `html { -webkit-text-size-adjust:100%;line-height:1.15 }`
- `pre { font-family:monospace,monospace;font-size:1em }`
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `img { border-style:none }`
- **Per-Selector Transition Rules**:
- **Selector `.outline-text span:after`**: `transition: opacity .3s ease` extracted from `deathbyscroll-com` stylesheet.
- **Selector `a svg`**: `transition: fill .5s cubic-bezier(0.2,1,0.3,1)` extracted from `deathbyscroll-com` stylesheet.
- **Selector `.preloader`**: `transition: opacity 1.2s ease,visibility 1.2s ease` extracted from `deathbyscroll-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.2,1,0.3,1)`)**: Governs interactive state transitions across `<header.dxs-header>` and `<section.temple-scene>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), GSAP Timeline & ScrollTrigger, HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`deathbyscroll-com`)**: Orchestrate `<section.guided-player>` (`DEATH BY SCROLL. KILLER SCROLL AN...`, `66.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.2,1,0.3,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`deathbyscroll-com`)**: Implement `native` progression up to `32360px` across `8` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD + Lenis (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`deathbyscroll-com`)**: Hero (0%) -> Section @ 3% (3%) -> DON'T DON'T JUST JUST GET G... (8%) -> DON'T DON'T JUST JUST GET G... (11%) -> DON'T DON'T JUST JUST GET G... (16%) -> DON'T DON'T JUST JUST GET G... (19%) -> DON'T DON'T JUST JUST GET G... (24%) -> DON'T DON'T JUST JUST GET G... (27%).
- **Hover & State Micro-Physics (`deathbyscroll-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.guided-player>` and `<section.temple-scene>` with `cubic-bezier(0.2,1,0.3,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`deathbyscroll-com`)**: Scaffold internal routes `/the-offering/` (other, MPA), `/death-scrolls/` (other, direct), `/summon-us/` (other, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `deathbyscroll-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Hero | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `3%` | Section @ 3% | `2` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `2550px` | `8%` | DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE... | `2` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `3400px` | `11%` | DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE... | `2` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `5100px` | `16%` | DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE... | `3` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `5950px` | `19%` | DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE... | `3` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `7650px` | `24%` | DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE... | `3` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `8500px` | `27%` | DON'T DON'T JUST JUST GET GET PEOPLE'S PEOPLE... | `3` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Hero | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `7200px` | `50%` | DON'T DON'T JUST JUST GET GET PEOPLE'S PE... | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `14400px` | `100%` | DON'T DON'T JUST JUST GET GET PEOPLE'S PE... | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `other` | `https://deathbyscroll.com/the-offering/` | THE OFFERING | `1660px` | `MPA` (`1923ms`) | [subpage-01-the-offering.webp](assets/subpage-01-the-offering.webp) |
| `2` | `other` | `https://deathbyscroll.com/death-scrolls/` | DEATH SCROLLS | `1214px` | `direct` (`632ms`) | [subpage-02-death-scrolls.webp](assets/subpage-02-death-scrolls.webp) |
| `3` | `other` | `https://deathbyscroll.com/summon-us/` | SUMMON US | `1220px` | `direct` (`266ms`) | [subpage-03-summon-us.webp](assets/subpage-03-summon-us.webp) |

