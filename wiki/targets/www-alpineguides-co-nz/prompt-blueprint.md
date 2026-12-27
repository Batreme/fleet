---
title: "UI Prompt Blueprint: www-alpineguides-co-nz"
date: 2026-12-27
captured_at: 2026-12-27
target: "www-alpineguides-co-nz"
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
archetype: "Light-Substrate Editorial & Modular Grid System (`#191919` canvas, `#ffffff` ink, `#0082f3` accent)"
---

# UI Design System & Master Generation Blueprint: www-alpineguides-co-nz

> **Alpine Guides Aoraki · NZ Mountain Guiding Since 1966** (https://www.alpineguides.co.nz/) — Explore guided ascents, mountaineering courses, ski touring, Tasman Glacier heli-hike and alpine adventures in Aoraki/Mount Cook with pro...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Alpine Guides Aoraki · NZ Mountain Guiding Since 1966** (`https://www.alpineguides.co.nz/`). Explore guided ascents, mountaineering courses, ski touring, Tasman Glacier heli-hike and alpine adventures in Aoraki/Mount Cook with pro...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#191919` canvas, `#ffffff` ink, `#0082f3` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#191919` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#0082f3` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Mozillaheadline Variablefont Wdth Wght` for display copy (`Expert Mountain Adventures Since 196`) with `Helvetica Neue`.
  - **Calibrated Spatial Grid & Motion**: Combines `1392px` container bounds (`gap: 16px`, padding `9px`) with `cubic-bezier(.49,.78,.46,1.34)` easing and GSAP Timeline & ScrollTrigger.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=14400px` / doc `17501px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1392px` (measured widest bounded `<section>` landmark width on `1440px` desktop).
- **Canvas Lateral Padding & Spacing**: `9px` lateral canvas padding with `16px` grid gap.
- **Border Radius Scale**: `999px`, `7px`, `3px`, `100%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1392px`, `gap: 16px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `9px` horizontal padding.
- **Extracted CSS Media Queries**: `@media screen and (max-width: 991px)`, `@media screen and (max-width: 767px)`, `@media screen and (max-width: 479px)`, `@media (min-width: 768px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#191919` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `button` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#343435` | live computed `a` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#0082f3` | `.w-nav-link.w--current { color: #0082f3 }` |
| **Secondary / Muted Copy** | `#f2f2f3` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#3898ec` | `.w-select:focus { border-color: #3898ec }` |
| **Variable Token (`--_theme---agl-gold`)** | `#fcb124` | `var(--_theme---agl-gold)` in `:root` |
| **Variable Token (`--_theme---carbon`)** | `#1e1e1e` | `var(--_theme---carbon)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--_text-syle---font-family` | `Robotocondensed, Arial, sans-serif` | Typography Ink Token |
| `--_theme---color--heading` | `var(--_theme---white)` | Typography Ink Token |
| `--_responsive---h1` | `7rem` | Typography / Scale Token |
| `--_text-syle---line-height` | `1.25` | Typography Ink Token |
| `--_text-syle---font-weight` | `200` | Typography Ink Token |
| `--_text-syle---letter-spacing` | `0rem` | Typography Ink Token |
| `--_responsive---h2` | `3rem` | Typography / Scale Token |
| `--_theme---color--eyebrow` | `var(--_theme---agl-gold)` | Brand / Palette Token |
| `--_text-syle---text-size` | `var(--_responsive---paragraph)` | Typography Ink Token |
| `--_theme---color--text` | `var(--_theme---white)` | Typography Ink Token |
| `--_responsive---paragraph` | `1.4rem` | Typography / Scale Token |
| `--_theme---agl-gold` | `#fcb124` | Brand / Palette Token |
| `--_theme---color--border` | `var(--_theme---ash)` | Brand / Palette Token |
| `--_theme---color--background` | `var(--_theme---black)` | Canvas / Surface Token |
| `--_theme---white` | `#f2f2f3` | Canvas / Surface Token |
| `--_theme---carbon` | `#1e1e1e` | Brand / Palette Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Mozillaheadline Variablefont Wdth Wght`.
- **Primary Body Stack**: `Helvetica Neue`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 112px`, `line-height: 100.8px`, `font-weight: 800`, `letter-spacing: -3.2px`); CSS variables `--_responsive---h1: 7rem`, `--_responsive---h1-line-height: .5rem`; rule `h1` (`font-size: 2em`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 48px`, `line-height: 43.2px`, `font-weight: 600`, `letter-spacing: -0.96px`); CSS variables `--_responsive---h2: 3rem`; rule `h2` (`font-size: 32px`, `line-height: 36px`).
- **Body Copy**: live computed `body` (`font-size: 14px`, `line-height: 20px`, `font-weight: 400`); CSS variables `--_responsive---paragraph: 1.4rem`, `--_responsive---paragraph_small: 1rem`; rule `body` (`font-size: 14px`, `line-height: 20px`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 14.4px`, `line-height: 15px`, `font-weight: 200`, `letter-spacing: 0.8px`); CSS variables `--_text-syle---letter-spacing: 0rem`, `--_responsive---spacer-small: .7rem`, `--_responsive---paragraph_small: 1rem`; rule `small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.49,.78,.46,1.34)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.w-slider-dot`**: `transition: background-color .1s, color .1s` extracted from `www-alpineguides-co-nz` stylesheet.
- **Selector `.w-lightbox-control`**: `transition: all .3s` extracted from `www-alpineguides-co-nz` stylesheet.
- **Selector `.btn-main`**: `transition: color .3s, box-shadow .3s, background-color .3s` extracted from `www-alpineguides-co-nz` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.49,.78,.46,1.34)`)**: Governs interactive state transitions across `<header.w-mod-js>` and `<section.prepare-mega>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `17501px`, deepest scrollY reached `14400px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `GSAP/ScrollTrigger`.
- **Route Transition Architecture**: First internal navigation (`/trips/private-guiding`) measured as `direct` in `3690ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Alpine Guides Aoraki · NZ Mountain Guiding │
│ ====================================================================== │
│ [ <header.w-mod-js> (1440px)          | prepare · contact us · alpin ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.explore-mega> (w=1440px)                      | │
│ | H1: Expert Mountain Adventures Since 1966                          | │
│ | Substrate: #191919 | Ink: #ffffff | Accent: #0082f3                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.prepare-mega>) max-w: 1392px               | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Alpine Guides offers unmatch |  | A spectacular heli-hike expe | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.c-hero>) — A 7-day intermediate-           | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | https://www.alpineguides.co.nz/      │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 16px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.w-mod-js>       ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.explore-mega>) — 390px Vertical Lead          | │
│ | H1: Expert Mountain Adventures Since 1966                          | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.prepare-mega>) — 1-Col Stack              | │
│ | [ Item 1: Alpine Guides offers unmatched access to the vas       ] | │
│ | [ Item 2: A spectacular heli-hike experience exploring the       ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.c-hero>) — 1-Col (A 7-day intermedia)       | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.w-mod-js> — `www-alpineguides-co-nz`)**:
   - Landmark `<header class="w-mod-js">` (`1440px`) hosting `Alpine Guides Aoraki · NZ Mountain G` navigation (`prepare · contact us · alpine hiking · learn the ropes · guided ascents`), DOM attributes (`data-wf-domain="www.alpineguides.co.nz"`, `data-wf-page="6948a91537f8a4167b84e785"`, `data-wf-site="6948a91537f8a4167b84e770"`, `data-page="home"`), and stylesheet rule `html { -webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; font-family:... }`.
2. **Hero Stage & Focal Lead (<section.explore-mega> — `Expert Mountain Adventures Since 1`)**:
   - Landmark `<section class="explore-mega">` presenting display lead `Expert Mountain Adventures Since 1966` and copy excerpt *"Alpine Guides offers unmatched access to the vast mountain playgr"* over `#191919` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.prepare-mega> — `Alpine Guides offers unmatched acc`)**:
   - Landmark `<section class="prepare-mega">` rendering section `Alpine Guides offers unmatched access to the vas` with copy *"A spectacular heli-hike experience exploring the white ice of New"*, asset references (`cdn.prod.website-files.com`, `alpine-guides.webflow.shared.ac09...`, `6948d817c4ba3d0d8ae7c5bd_AGL-webc...`, `www.alpineguides.co.nz`), and grid rule `dfn { font-style: italic; }`.
4. **Interactive Detail & Feature Matrix (<section.c-hero> — `A spectacular heli-hike experience`)**:
   - Landmark `<section class="c-hero">` framing `A spectacular heli-hike experience exploring the` and `A 7-day intermediate-level course teaching an in` (*"A 7-day intermediate-level course teaching an introduction to mod"*) with `#343435` surface cards, `#0082f3` accents, and `mark { color: 000; background: ff0; }`.
5. **Colophon & Global Directory Footer (<footer.footer> — `https://www.alpineguides.co.nz/`)**:
   - Landmark `<footer class="footer">` anchoring `Alpine Guides Aoraki · NZ Mounta` footer links (`prepare · contact us · alpine hiking · learn the ropes · guided ascents`), copy *"A tailor-made package for bespoke mountaineering and ski tou"*, and `#3898ec` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Expert Mountain Adventures Since 1966` · sticky/fixed elements: `2`
- **Step 02** (`y=850px`, `5%`): Active landmark `Expert Mountain Adventures Since 1966` · sticky/fixed elements: `2`
- **Step 03** (`y=3400px`, `20%`): Active landmark `Expert Mountain Adventures Since 1966` · sticky/fixed elements: `2`
- **Step 04** (`y=5950px`, `36%`): Active landmark `Section @ 36%` · sticky/fixed elements: `2`
- **Step 05** (`y=8500px`, `51%`): Active landmark `TRIPS WORTH CHECKING OUT` · sticky/fixed elements: `2`
- **Step 06** (`y=11050px`, `67%`): Active landmark `#c-split-gallery` · sticky/fixed elements: `2`
- **Step 07** (`y=13600px`, `82%`): Active landmark `#c-split-gallery` · sticky/fixed elements: `2`
- **Step 08** (`y=14400px`, `87%`): Active landmark `#c-split-gallery` · sticky/fixed elements: `2`

### Multi-Page Internal Route Map
- **Detail Route (`/trips/private-guiding`)**: `https://www.alpineguides.co.nz/trips/private-guiding` — H1: `Private Guiding`, scrollHeight `11540px`, transition `direct` (`3690ms`)
- **About Route (`/about`)**: `https://www.alpineguides.co.nz/about` — H1: `Mountains Define Us`, scrollHeight `22347px`, transition `direct` (`2902ms`)
- **Detail Route (`/trips/tasman-glacier-heli-hike`)**: `https://www.alpineguides.co.nz/trips/tasman-glacier-heli-hike` — H1: `Tasman Glacier Helihike`, scrollHeight `16065px`, transition `direct` (`2913ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-alpineguides-co-nz (Alpine Guides Aoraki · NZ Mountain Guiding Since 1966)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-alpineguides-co-nz` (**Alpine Guides Aoraki · NZ Mountain Guiding Since 1966** — `https://www.alpineguides.co.nz/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#191919` canvas, `#ffffff` ink, `#0082f3` accent).
- **Identity & Domain Context**: Explore guided ascents, mountaineering courses, ski touring, Tasman Glacier heli-hike and alpine adventures in Aoraki/Mount Cook with pro...
- **Primary Substrate**: `#191919` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#0082f3`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#191919` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#0082f3` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Mozillaheadline Variablefont Wdth Wght` for display copy (`Expert Mountain Adventures Since 196`) with `Helvetica Neue`.
  - **Calibrated Spatial Grid & Motion**: Combines `1392px` container bounds (`gap: 16px`, padding `9px`) with `cubic-bezier(.49,.78,.46,1.34)` easing and GSAP Timeline & ScrollTrigger.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-alpineguides-co-nz` in your global stylesheet:

:root {
  /* Alpine Guides Aoraki · NZ Mountain Guiding Since 1966 (www-alpineguides-co-nz) — Live-Grounded CSS Variables */
  --_text-syle---font-family: Robotocondensed, Arial, sans-serif; /* Typography Ink Token (www-alpineguides-co-nz) */
  --_theme---color--heading: var(--_theme---white); /* Typography Ink Token (www-alpineguides-co-nz) */
  --_responsive---h1: 7rem; /* Typography / Scale Token (www-alpineguides-co-nz) */
  --_text-syle---line-height: 1.25; /* Typography Ink Token (www-alpineguides-co-nz) */
  --_text-syle---font-weight: 200; /* Typography Ink Token (www-alpineguides-co-nz) */
  --_text-syle---letter-spacing: 0rem; /* Typography Ink Token (www-alpineguides-co-nz) */
  --_responsive---h2: 3rem; /* Typography / Scale Token (www-alpineguides-co-nz) */
  --_theme---color--eyebrow: var(--_theme---agl-gold); /* Brand / Palette Token (www-alpineguides-co-nz) */
  --_text-syle---text-size: var(--_responsive---paragraph); /* Typography Ink Token (www-alpineguides-co-nz) */
  --_theme---color--text: var(--_theme---white); /* Typography Ink Token (www-alpineguides-co-nz) */
  --_responsive---paragraph: 1.4rem; /* Typography / Scale Token (www-alpineguides-co-nz) */
  --_theme---agl-gold: #fcb124; /* Brand / Palette Token (www-alpineguides-co-nz) */
  --_theme---color--border: var(--_theme---ash); /* Brand / Palette Token (www-alpineguides-co-nz) */
  --_theme---color--background: var(--_theme---black); /* Canvas / Surface Token (www-alpineguides-co-nz) */
  --_theme---white: #f2f2f3; /* Canvas / Surface Token (www-alpineguides-co-nz) */
  --_theme---carbon: #1e1e1e; /* Brand / Palette Token (www-alpineguides-co-nz) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#191919` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `button` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#343435` — grounded in live computed `a` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#0082f3` — grounded in `.w-nav-link.w--current { color: #0082f3 }`
- **Secondary / Muted Copy**: `#f2f2f3` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#3898ec` — grounded in `.w-select:focus { border-color: #3898ec }`
- **Variable Token (`--_theme---agl-gold`)**: `#fcb124` — grounded in `var(--_theme---agl-gold)` in `:root`
- **Variable Token (`--_theme---carbon`)**: `#1e1e1e` — grounded in `var(--_theme---carbon)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1392px` (measured widest bounded `<section>` landmark width on `1440px` desktop)
- **Padding & Gutters**: `9px` lateral canvas padding with `16px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1392px`, `gap: 16px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `9px` horizontal padding
- **Media Queries**: `@media screen and (max-width: 991px)`, `@media screen and (max-width: 767px)`, `@media screen and (max-width: 479px)`, `@media (min-width: 768px)`
- **Corner Radii**: `999px`, `7px`, `3px`, `100%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Mozillaheadline Variablefont Wdth Wght`
- **Body Font Stack**: `Helvetica Neue`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 112px`, `line-height: 100.8px`, `font-weight: 800`, `letter-spacing: -3.2px`); CSS variables `--_responsive---h1: 7rem`, `--_responsive---h1-line-height: .5rem`; rule `h1` (`font-size: 2em`)
- **H2 Section Rule**: live computed `h2` (`font-size: 48px`, `line-height: 43.2px`, `font-weight: 600`, `letter-spacing: -0.96px`); CSS variables `--_responsive---h2: 3rem`; rule `h2` (`font-size: 32px`, `line-height: 36px`)
- **Body Copy Rule**: live computed `body` (`font-size: 14px`, `line-height: 20px`, `font-weight: 400`); CSS variables `--_responsive---paragraph: 1.4rem`, `--_responsive---paragraph_small: 1rem`; rule `body` (`font-size: 14px`, `line-height: 20px`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 14.4px`, `line-height: 15px`, `font-weight: 200`, `letter-spacing: 0.8px`); CSS variables `--_text-syle---letter-spacing: 0rem`, `--_responsive---spacer-small: .7rem`, `--_responsive---paragraph_small: 1rem`; rule `small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-alpineguides-co-nz` (`Alpine Guides Aoraki · NZ Mountain Guiding Since 1966`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.w-mod-js> — `www-alpineguides-co-nz`)**:
   - DOM & Selectors: Landmark `<header class="w-mod-js">` (`1440px`) hosting `Alpine Guides Aoraki · NZ Mountain G` navigation (`prepare · contact us · alpine hiking · learn the ropes · guided ascents`), DOM attributes (`data-wf-domain="www.alpineguides.co.nz"`, `data-wf-page="6948a91537f8a4167b84e785"`, `data-wf-site="6948a91537f8a4167b84e770"`, `data-page="home"`), and stylesheet rule `html { -webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; font-family:... }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.w-mod-js> — www-alpineguides-co-nz)** (`www-alpineguides-co-nz`) adapts across `@media screen and (max-width: 991px)`, `@media screen and (max-width: 767px)`, `@media screen and (max-width: 479px)`, `@media (min-width: 768px)` with `cubic-bezier(.49,.78,.46,1.34)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)` transitions and links `prepare · contact us · alpine hiking · learn the ropes · guided ascents`.
2. **Hero Stage & Focal Lead (<section.explore-mega> — `Expert Mountain Adventures Since 1`)**:
   - DOM & Selectors: Landmark `<section class="explore-mega">` presenting display lead `Expert Mountain Adventures Since 1966` and copy excerpt *"Alpine Guides offers unmatched access to the vast mountain playgr"* over `#191919` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#191919` background with `#ffffff` headline `Expert Mountain Adventures Since 1966`.
3. **Primary Showcase & Content Grid (<section.prepare-mega> — `Alpine Guides offers unmatched acc`)**:
   - DOM & Selectors: Landmark `<section class="prepare-mega">` rendering section `Alpine Guides offers unmatched access to the vas` with copy *"A spectacular heli-hike experience exploring the white ice of New"*, asset references (`cdn.prod.website-files.com`, `alpine-guides.webflow.shared.ac09...`, `6948d817c4ba3d0d8ae7c5bd_AGL-webc...`, `www.alpineguides.co.nz`), and grid rule `dfn { font-style: italic; }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.prepare-mega> — Alpine Guides offers unmatched acc)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1392px`, `gap: 16px`) on desktop and Single-column vertical stack at `390px` viewport width with `9px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.c-hero> — `A spectacular heli-hike experience`)**:
   - DOM & Selectors: Landmark `<section class="c-hero">` framing `A spectacular heli-hike experience exploring the` and `A 7-day intermediate-level course teaching an in` (*"A 7-day intermediate-level course teaching an introduction to mod"*) with `#343435` surface cards, `#0082f3` accents, and `mark { color: 000; background: ff0; }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.c-hero> — A spectacular heli-hike experience)** uses `999px`, `7px`, `3px`, `100%` radii, `#0082f3` highlights, and assets (cdn.prod.website-files.com, alpine-guides.webflow.shared.ac09..., 6948d817c4ba3d0d8ae7c5bd_AGL-webc...).
5. **Colophon & Global Directory Footer (<footer.footer> — `https://www.alpineguides.co.nz/`)**:
   - DOM & Selectors: Landmark `<footer class="footer">` anchoring `Alpine Guides Aoraki · NZ Mounta` footer links (`prepare · contact us · alpine hiking · learn the ropes · guided ascents`), copy *"A tailor-made package for bespoke mountaineering and ski tou"*, and `#3898ec` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.footer> — https://www.alpineguides.co.nz/)** aligns to `1392px` (measured widest bounded `<section>` landmark width on `1440px` desktop) with `9px` lateral canvas padding with `16px` grid gap and attributes (data-wf-domain="www.alpineguides.co.nz", data-wf-page="6948a91537f8a4167b84e785", data-wf-site="6948a91537f8a4167b84e770").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Alpine Guides offers unmatched access to the vast mountain playground of the South..."*
- Copy Excerpt 2: *"A spectacular heli-hike experience exploring the white ice of New Zealand’s longes..."*
- Copy Excerpt 3: *"A 7-day intermediate-level course teaching an introduction to modern snow, ice, an..."*
- Copy Excerpt 4: *"A tailor-made package for bespoke mountaineering and ski touring in the Southern A..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.49,.78,.46,1.34)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)`
- **Extracted Stylesheet Rules (`www-alpineguides-co-nz`)**:
- `html { -webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; font-family:... }`
- `dfn { font-style: italic; }`
- `mark { color: 000; background: ff0; }`
- `sup { top: -.5em; }`
- `img { border: 0; }`
- **Per-Selector Transition Rules**:
- **Selector `.w-slider-dot`**: `transition: background-color .1s, color .1s` extracted from `www-alpineguides-co-nz` stylesheet.
- **Selector `.w-lightbox-control`**: `transition: all .3s` extracted from `www-alpineguides-co-nz` stylesheet.
- **Selector `.btn-main`**: `transition: color .3s, box-shadow .3s, background-color .3s` extracted from `www-alpineguides-co-nz` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.49,.78,.46,1.34)`)**: Governs interactive state transitions across `<header.w-mod-js>` and `<section.prepare-mega>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-alpineguides-co-nz`)**: Orchestrate `<section.explore-mega>` (`Expert Mountain Adventures Since...`, `112.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.49,.78,.46,1.34)` and spring `{ stiffness: 260, damping: 26, mass: 0.85 }`.
- **Scroll & Motion Runtime (`www-alpineguides-co-nz`)**: Implement `native` progression up to `17501px` across `8` chapters via GSAP + ScrollTrigger paired with Framer Motion (`motion/react`) UI states (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-alpineguides-co-nz`)**: Expert Mountain Adventures... (0%) -> Expert Mountain Adventures... (5%) -> Expert Mountain Adventures... (20%) -> Section @ 36% (36%) -> TRIPS WORTH CHECKING OUT (51%) -> #c-split-gallery (67%) -> #c-split-gallery (82%) -> #c-split-gallery (87%).
- **Hover & State Micro-Physics (`www-alpineguides-co-nz`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.explore-mega>` and `<section.prepare-mega>` with `cubic-bezier(.49,.78,.46,1.34)` and `layoutId` active indicators.
- **Multi-Page Routes (`www-alpineguides-co-nz`)**: Scaffold internal routes `/trips/private-guiding` (detail, direct), `/about` (about, direct), `/trips/tasman-glacier-heli-hike` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-alpineguides-co-nz`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Expert Mountain Adventures Since 1966 | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `5%` | Expert Mountain Adventures Since 1966 | `2` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `3400px` | `20%` | Expert Mountain Adventures Since 1966 | `2` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `5950px` | `36%` | Section @ 36% | `2` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `8500px` | `51%` | TRIPS WORTH CHECKING OUT | `2` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `11050px` | `67%` | #c-split-gallery | `2` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `13600px` | `82%` | #c-split-gallery | `2` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `14400px` | `87%` | #c-split-gallery | `2` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Expert Mountain Adventures Since 1966 | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `4330px` | `50%` | WHERE WE GUIDE | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `8701px` | `100%` | Footer | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://www.alpineguides.co.nz/trips/private-guiding` | Private Guiding | `11540px` | `direct` (`3690ms`) | [subpage-01-trips-private-guiding.webp](assets/subpage-01-trips-private-guiding.webp) |
| `2` | `about` | `https://www.alpineguides.co.nz/about` | Mountains Define Us | `22347px` | `direct` (`2902ms`) | [subpage-02-about.webp](assets/subpage-02-about.webp) |
| `3` | `detail` | `https://www.alpineguides.co.nz/trips/tasman-glacier-heli-hike` | Tasman Glacier Helihike | `16065px` | `direct` (`2913ms`) | [subpage-03-trips-tasman-glacier-heli-hike.webp](assets/subpage-03-trips-tasman-glacier-heli-hike.webp) |

