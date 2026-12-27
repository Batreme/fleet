---
title: "UI Prompt Blueprint: ringpopcandy-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "ringpopcandy-com"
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
archetype: "Light-Substrate Editorial & Modular Grid System (`#fff7e9` canvas, `#000000` ink, `#ff2b0f` accent)"
---

# UI Design System & Master Generation Blueprint: ringpopcandy-com

> **Ring Pop® — Candy for Every Celebration** (https://ringpopcandy.com/) — Ring Pop turns any occasion into a celebration: birthdays, weddings, game days, wins. Shop the collections and find Ring Pop at a store n...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Ring Pop® — Candy for Every Celebration** (`https://ringpopcandy.com/`). Ring Pop turns any occasion into a celebration: birthdays, weddings, game days, wins. Shop the collections and find Ring Pop at a store n...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#fff7e9` canvas, `#000000` ink, `#ff2b0f` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#fff7e9` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#ff2b0f` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Ringold` for display copy (`RING POP`) with `Greed Standard`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: .75rem`, padding `.75rem`) with `cubic-bezier(.5,0,0,1)` easing and GSAP Timeline & ScrollTrigger, Lottie Vector Animation Player.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=11277px` / doc `12337px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `.75rem` lateral canvas padding with `.75rem` grid gap.
- **Border Radius Scale**: `20px`, `0.812rem`, `0.875rem`, `0.625rem`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: .75rem`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `.75rem` horizontal padding.
- **Extracted CSS Media Queries**: `@media print,screen and (min-width:64em)`, `@media print,screen and (max-width:63.99875em)`, `@media print,screen and (max-width:63.99875em)and (min-width:64em)`, `@media screen and (pointer:fine)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#fff7e9` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#fffaf6` | `var(--header-bg-color-sticky)` in `:root` |
| **Interactive Accent / Highlight** | `#ff2b0f` | `var(--color-accent-3)` in `:root` |
| **Secondary / Muted Copy** | `#38292b` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#2b6ffc` | `var(--section-tertiary-button-border)` in `:root` |
| **Variable Token (`--brand-color`)** | `#141723` | `var(--brand-color)` in `:root` |
| **Variable Token (`--color-accent`)** | `#b98c40` | `var(--color-accent)` in `:root` |
| **Variable Token (`--color-accent-hover`)** | `#936f33` | `var(--color-accent-hover)` in `:root` |
| **Variable Token (`--color-accent-2`)** | `#ff91b7` | `var(--color-accent-2)` in `:root` |
| **Variable Token (`--color-accent-2-darker`)** | `#ff5e96` | `var(--color-accent-2-darker)` in `:root` |
| **Variable Token (`--color-accent-3-darker`)** | `#db1a00` | `var(--color-accent-3-darker)` in `:root` |
| **Variable Token (`--color-accent-4`)** | `#3e52ce` | `var(--color-accent-4)` in `:root` |
| **Variable Token (`--color-accent-4-darker`)** | `#2c3ead` | `var(--color-accent-4-darker)` in `:root` |
| **Variable Token (`--color-white`)** | `#ffffff` | `var(--color-white)` in `:root` |
| **Variable Token (`--color-off-white`)** | `#f5f4f3` | `var(--color-off-white)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--brand-color` | `#141723` | Brand / Palette Token |
| `--color-accent` | `#B98C40` | Brand / Palette Token |
| `--color-accent-alpha` | `rgba(185, 140, 64, 0.08)` | Brand / Palette Token |
| `--color-accent-hover` | `#936f33` | Brand / Palette Token |
| `--color-accent-2` | `#FF91B7` | Brand / Palette Token |
| `--color-accent-2-darker` | `#ff5e96` | Canvas / Surface Token |
| `--color-accent-3` | `#ff2b0f` | Brand / Palette Token |
| `--color-accent-3-darker` | `#db1a00` | Canvas / Surface Token |
| `--color-accent-4` | `#3e52ce` | Brand / Palette Token |
| `--color-accent-4-darker` | `#2c3ead` | Canvas / Surface Token |
| `--color-body-text` | `#141723` | Typography Ink Token |
| `--color-body-text-alpha` | `rgba(20, 23, 35, 0.5)` | Typography Ink Token |
| `--color-white` | `#ffffff` | Canvas / Surface Token |
| `--color-off-white` | `#f5f4f3` | Canvas / Surface Token |
| `--color-black` | `#141723` | Canvas / Surface Token |
| `--grid-container-padding-mobile` | `25px` | Layout / Spatial Grid Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Ringold`.
- **Primary Body Stack**: `Greed Standard`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 250px`, `line-height: 213px`, `font-weight: 400`, `letter-spacing: -5px`); CSS variables `--font-heading-h1: 'Ringold', Helvetica, Arial, sans-serif`, `--font-heading-h1-weight: 400`, `--h1-font-case: uppercase`; rule `h1` (`font-size: var(--font-heading-h1-size-mo...`, `line-height: var(--font-heading-h1...`, `letter-spacing: var(--font-heading-h1...`, `font-weight: var(--font-he...`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 250px`, `line-height: 205px`, `font-weight: 500`, `letter-spacing: -5px`); CSS variables `--font-heading-h2: 'Ringold', Helvetica, Arial, sans-serif`, `--font-heading-h2-weight: 400`, `--h2-font-case: uppercase`; rule `h2` (`font-size: var(--font-heading-h2-size-mo...`, `line-height: var(--font-heading-h2...`, `letter-spacing: var(--font-heading-h2...`, `font-weight: var(--font-he...`).
- **Body Copy**: live computed `body` (`font-size: 20px`, `line-height: 26px`, `font-weight: 400`); CSS variables `--font-body: 'Greed Standard', Helvetica, Arial, sans-serif`, `--font-body-size-xsmall: 14px`, `--font-body-size-small: 18px`; rule `)p` (`font-size: var(--font-body-size-regular)`, `line-height: var(--paragraph-line-...`, `letter-spacing: var(--paragraph-lette...`, `font-weight: var(--paragra...`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 19px`, `line-height: 30px`, `font-weight: 400`); CSS variables `--font-heading-small-title: 'Greed Standard', Helvetica, Arial, sans-serif`, `--font-heading-small-title-weight: 900`, `--small_title-font-case: uppercase`; rule `.label` (`font-size: 1.5rem`, `line-height: 1.083em`, `letter-spacing: -.0225rem`, `font-weight: 600`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.5,0,0,1)`, `cubic-bezier(.65,.49,.21,.98)`, `cubic-bezier(0,.96,.4,.93)`.

### Per-Element Transition & Choreography Rules
- **Selector `header.header .header__inner`**: `transition: .4s all cubic-bezier(.5,0,0,1)` extracted from `ringpopcandy-com` stylesheet.
- **Selector `header.header .header__right-cta-dropdown`**: `transition: all .4s cubic-bezier(.5,0,0,1)` extracted from `ringpopcandy-com` stylesheet.
- **Selector `header.header .header__wrapper`**: `transition: .4s all cubic-bezier(.5,0,0,1)` extracted from `ringpopcandy-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.5,0,0,1)`)**: Governs interactive state transitions across `<header.header>` and `<section.mfr-core__banner-with-box>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger, Lottie Vector Animation Player with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `12337px`, deepest scrollY reached `11277px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `GSAP/ScrollTrigger`.
- **Hover Physics (`primary_cta` · `Explore Collection`)**: `transform`: `none` -> `matrix(1.01, 0, 0, 1.01...`; `boxShadow`: `none` -> `rgba(0, 0, 0, 0.25) 0px...` (`transition-duration: 0.2s`, `timing: cubic-bezier(0.5, 0, 0, 1)`).
- **Interactive Control Probe (`carousel_next` · `Next`)**: Triggered visual diff `64.581` (attr ` -> `, captured in `assets/state-interactive.webp`).
- **Route Transition Architecture**: First internal navigation (`/pages/weddings`) measured as `MPA` in `1104ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Ring Pop® — Candy for Every Celebration    │
│ ====================================================================== │
│ [ <header.header> (1440x142px)        | Products · Explore · About   ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.mfr-core__hero-section> (w=1440px)            | │
│ | H1: RING POP                                                       | │
│ | Substrate: #fff7e9 | Ink: #000000 | Accent: #ff2b0f                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.mfr-core__banner-) max-w: 1440px           | │
│ | +------------------------------+  +------------------------------+ | │
│ | | A little Bling to Celebrate  |  | The Sweetest Way To Say Yes! | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.mfr-core__scrolli) — A ring for every thin | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | https://ringpopcandy.com/            │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: .75rem)     │
│ ====================================================================== │
│ [ HEADER BAR (<header.header>         ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.mfr-core__hero-) — 390px Vertical Lead        | │
│ | H1: RING POP                                                       | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.mfr-core__ban) — 1-Col Stack              | │
│ | [ Item 1: A little Bling to Celebrate Your Thing                 ] | │
│ | [ Item 2: The Sweetest Way To Say Yes!                           ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.mfr-core__scrol) — 1-Col (A ring for every t) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.header> — `ringpopcandy-com`)**:
   - Landmark `<header class="header is-inview">` (`1440x142px`) hosting `Ring Pop® — Candy for Every Celebrat` navigation (`Products · Explore · About`), DOM attributes (`data-toggler=".is-fixed"`, `data-acsb`, `data-src="//ringpopcandy.com/cd..."`, `data-srcset="//ringpopcandy.com/cd..."`), and stylesheet rule `header.header { position:fixed;top:0;left:0;width:100%;z-index:100 }`.
2. **Hero Stage & Focal Lead (<section.mfr-core__hero-section> — `RING POP`)**:
   - Landmark `<section class="mfr-core__hero-section rendered">` presenting display lead `RING POP` and copy excerpt *"Explore Collections"* over `#fff7e9` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.mfr-core__banner-with-box> — `A little Bling to Celebrate Your T`)**:
   - Landmark `<section class="mfr-core__banner-with-box grid-gutter-mobile">` rendering section `A little Bling to Celebrate Your Thing` with copy *"Made for every moment"*, asset references (`cdn.shopify.com`, `Ringold-Soft--fixed-verrtical-met...`, `GreedStandard-TRIAL-300.otf`, `GreedStandard-TRIAL-400.otf`), and grid rule `header.header .header__left-inner { display:flex;justify-content:flex-start;align-items:center }`.
4. **Interactive Detail & Feature Matrix (<section.mfr-core__scrolling-bar> — `The Sweetest Way To Say Yes!`)**:
   - Landmark `<section class="mfr-core__scrolling-bar">` framing `The Sweetest Way To Say Yes!` and `A ring for every thing.` (*"Ring Pop x Mindy Weiss"*) with `#fffaf6` surface cards, `#ff2b0f` accents, and `header.header .header__center svg { width:100%;height:100% }`.
5. **Colophon & Global Directory Footer (<footer.footer> — `https://ringpopcandy.com/`)**:
   - Landmark `<footer class="footer">` anchoring `Ring Pop® — Candy for Every Cele` footer links (`Products · Explore · About`), copy *"Perfect for engagements, bridal showers, bachelorettes & wed"*, and `#2b6ffc` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `A LITTLE BLING TO CELEBRATE YOUR THING` · sticky/fixed elements: `1`
- **Step 02** (`y=850px`, `7%`): Active landmark `THE SWEETEST WAY TO SAY YES!` · sticky/fixed elements: `1`
- **Step 03** (`y=2419px`, `21%`): Active landmark `PARTY PACK` · sticky/fixed elements: `1`
- **Step 04** (`y=5100px`, `45%`): Active landmark `PARTY PACK` · sticky/fixed elements: `1`
- **Step 05** (`y=6800px`, `60%`): Active landmark `SEASONAL` · sticky/fixed elements: `1`
- **Step 06** (`y=9350px`, `83%`): Active landmark `STAY IN THE LOOP` · sticky/fixed elements: `1`
- **Step 07** (`y=11050px`, `98%`): Active landmark `Footer` · sticky/fixed elements: `1`
- **Step 08** (`y=11277px`, `100%`): Active landmark `Footer` · sticky/fixed elements: `1`

### Multi-Page Internal Route Map
- **Detail Route (`/pages/weddings`)**: `https://ringpopcandy.com/pages/weddings` — H1: `WEDDINGS`, scrollHeight `6704px`, transition `MPA` (`1104ms`)
- **Detail Route (`/pages/shop`)**: `https://ringpopcandy.com/pages/shop` — H1: `SHOP`, scrollHeight `5564px`, transition `direct` (`1311ms`)
- **Detail Route (`/pages/content-hub`)**: `https://ringpopcandy.com/pages/content-hub` — H1: `CONTENT HUB`, scrollHeight `15902px`, transition `direct` (`1281ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: ringpopcandy-com (Ring Pop® — Candy for Every Celebration)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `ringpopcandy-com` (**Ring Pop® — Candy for Every Celebration** — `https://ringpopcandy.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#fff7e9` canvas, `#000000` ink, `#ff2b0f` accent).
- **Identity & Domain Context**: Ring Pop turns any occasion into a celebration: birthdays, weddings, game days, wins. Shop the collections and find Ring Pop at a store n...
- **Primary Substrate**: `#fff7e9` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#ff2b0f`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#fff7e9` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#ff2b0f` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Ringold` for display copy (`RING POP`) with `Greed Standard`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: .75rem`, padding `.75rem`) with `cubic-bezier(.5,0,0,1)` easing and GSAP Timeline & ScrollTrigger, Lottie Vector Animation Player.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `ringpopcandy-com` in your global stylesheet:

:root {
  /* Ring Pop® — Candy for Every Celebration (ringpopcandy-com) — Live-Grounded CSS Variables */
  --brand-color: #141723; /* Brand / Palette Token (ringpopcandy-com) */
  --color-accent: #B98C40; /* Brand / Palette Token (ringpopcandy-com) */
  --color-accent-alpha: rgba(185, 140, 64, 0.08); /* Brand / Palette Token (ringpopcandy-com) */
  --color-accent-hover: #936f33; /* Brand / Palette Token (ringpopcandy-com) */
  --color-accent-2: #FF91B7; /* Brand / Palette Token (ringpopcandy-com) */
  --color-accent-2-darker: #ff5e96; /* Canvas / Surface Token (ringpopcandy-com) */
  --color-accent-3: #ff2b0f; /* Brand / Palette Token (ringpopcandy-com) */
  --color-accent-3-darker: #db1a00; /* Canvas / Surface Token (ringpopcandy-com) */
  --color-accent-4: #3e52ce; /* Brand / Palette Token (ringpopcandy-com) */
  --color-accent-4-darker: #2c3ead; /* Canvas / Surface Token (ringpopcandy-com) */
  --color-body-text: #141723; /* Typography Ink Token (ringpopcandy-com) */
  --color-body-text-alpha: rgba(20, 23, 35, 0.5); /* Typography Ink Token (ringpopcandy-com) */
  --color-white: #ffffff; /* Canvas / Surface Token (ringpopcandy-com) */
  --color-off-white: #f5f4f3; /* Canvas / Surface Token (ringpopcandy-com) */
  --color-black: #141723; /* Canvas / Surface Token (ringpopcandy-com) */
  --grid-container-padding-mobile: 25px; /* Layout / Spatial Grid Token (ringpopcandy-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#fff7e9` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#fffaf6` — grounded in `var(--header-bg-color-sticky)` in `:root`
- **Interactive Accent / Highlight**: `#ff2b0f` — grounded in `var(--color-accent-3)` in `:root`
- **Secondary / Muted Copy**: `#38292b` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#2b6ffc` — grounded in `var(--section-tertiary-button-border)` in `:root`
- **Variable Token (`--brand-color`)**: `#141723` — grounded in `var(--brand-color)` in `:root`
- **Variable Token (`--color-accent`)**: `#b98c40` — grounded in `var(--color-accent)` in `:root`
- **Variable Token (`--color-accent-hover`)**: `#936f33` — grounded in `var(--color-accent-hover)` in `:root`
- **Variable Token (`--color-accent-2`)**: `#ff91b7` — grounded in `var(--color-accent-2)` in `:root`
- **Variable Token (`--color-accent-2-darker`)**: `#ff5e96` — grounded in `var(--color-accent-2-darker)` in `:root`
- **Variable Token (`--color-accent-3-darker`)**: `#db1a00` — grounded in `var(--color-accent-3-darker)` in `:root`
- **Variable Token (`--color-accent-4`)**: `#3e52ce` — grounded in `var(--color-accent-4)` in `:root`
- **Variable Token (`--color-accent-4-darker`)**: `#2c3ead` — grounded in `var(--color-accent-4-darker)` in `:root`
- **Variable Token (`--color-white`)**: `#ffffff` — grounded in `var(--color-white)` in `:root`
- **Variable Token (`--color-off-white`)**: `#f5f4f3` — grounded in `var(--color-off-white)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `.75rem` lateral canvas padding with `.75rem` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: .75rem`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `.75rem` horizontal padding
- **Media Queries**: `@media print,screen and (min-width:64em)`, `@media print,screen and (max-width:63.99875em)`, `@media print,screen and (max-width:63.99875em)and (min-width:64em)`, `@media screen and (pointer:fine)`
- **Corner Radii**: `20px`, `0.812rem`, `0.875rem`, `0.625rem`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Ringold`
- **Body Font Stack**: `Greed Standard`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 250px`, `line-height: 213px`, `font-weight: 400`, `letter-spacing: -5px`); CSS variables `--font-heading-h1: 'Ringold', Helvetica, Arial, sans-serif`, `--font-heading-h1-weight: 400`, `--h1-font-case: uppercase`; rule `h1` (`font-size: var(--font-heading-h1-size-mo...`, `line-height: var(--font-heading-h1...`, `letter-spacing: var(--font-heading-h1...`, `font-weight: var(--font-he...`)
- **H2 Section Rule**: live computed `h2` (`font-size: 250px`, `line-height: 205px`, `font-weight: 500`, `letter-spacing: -5px`); CSS variables `--font-heading-h2: 'Ringold', Helvetica, Arial, sans-serif`, `--font-heading-h2-weight: 400`, `--h2-font-case: uppercase`; rule `h2` (`font-size: var(--font-heading-h2-size-mo...`, `line-height: var(--font-heading-h2...`, `letter-spacing: var(--font-heading-h2...`, `font-weight: var(--font-he...`)
- **Body Copy Rule**: live computed `body` (`font-size: 20px`, `line-height: 26px`, `font-weight: 400`); CSS variables `--font-body: 'Greed Standard', Helvetica, Arial, sans-serif`, `--font-body-size-xsmall: 14px`, `--font-body-size-small: 18px`; rule `)p` (`font-size: var(--font-body-size-regular)`, `line-height: var(--paragraph-line-...`, `letter-spacing: var(--paragraph-lette...`, `font-weight: var(--paragra...`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 19px`, `line-height: 30px`, `font-weight: 400`); CSS variables `--font-heading-small-title: 'Greed Standard', Helvetica, Arial, sans-serif`, `--font-heading-small-title-weight: 900`, `--small_title-font-case: uppercase`; rule `.label` (`font-size: 1.5rem`, `line-height: 1.083em`, `letter-spacing: -.0225rem`, `font-weight: 600`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `ringpopcandy-com` (`Ring Pop® — Candy for Every Celebration`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.header> — `ringpopcandy-com`)**:
   - DOM & Selectors: Landmark `<header class="header is-inview">` (`1440x142px`) hosting `Ring Pop® — Candy for Every Celebrat` navigation (`Products · Explore · About`), DOM attributes (`data-toggler=".is-fixed"`, `data-acsb`, `data-src="//ringpopcandy.com/cd..."`, `data-srcset="//ringpopcandy.com/cd..."`), and stylesheet rule `header.header { position:fixed;top:0;left:0;width:100%;z-index:100 }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.header> — ringpopcandy-com)** (`ringpopcandy-com`) adapts across `@media print,screen and (min-width:64em)`, `@media print,screen and (max-width:63.99875em)`, `@media print,screen and (max-width:63.99875em)and (min-width:64em)`, `@media screen and (pointer:fine)` with `cubic-bezier(.5,0,0,1)`, `cubic-bezier(.65,.49,.21,.98)`, `cubic-bezier(0,.96,.4,.93)` transitions and links `Products · Explore · About`.
2. **Hero Stage & Focal Lead (<section.mfr-core__hero-section> — `RING POP`)**:
   - DOM & Selectors: Landmark `<section class="mfr-core__hero-section rendered">` presenting display lead `RING POP` and copy excerpt *"Explore Collections"* over `#fff7e9` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#fff7e9` background with `#000000` headline `RING POP`.
3. **Primary Showcase & Content Grid (<section.mfr-core__banner-with-box> — `A little Bling to Celebrate Your T`)**:
   - DOM & Selectors: Landmark `<section class="mfr-core__banner-with-box grid-gutter-mobile">` rendering section `A little Bling to Celebrate Your Thing` with copy *"Made for every moment"*, asset references (`cdn.shopify.com`, `Ringold-Soft--fixed-verrtical-met...`, `GreedStandard-TRIAL-300.otf`, `GreedStandard-TRIAL-400.otf`), and grid rule `header.header .header__left-inner { display:flex;justify-content:flex-start;align-items:center }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.mfr-core__banner-with-box> — A little Bling to Celebrate Your T)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: .75rem`) on desktop and Single-column vertical stack at `390px` viewport width with `.75rem` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.mfr-core__scrolling-bar> — `The Sweetest Way To Say Yes!`)**:
   - DOM & Selectors: Landmark `<section class="mfr-core__scrolling-bar">` framing `The Sweetest Way To Say Yes!` and `A ring for every thing.` (*"Ring Pop x Mindy Weiss"*) with `#fffaf6` surface cards, `#ff2b0f` accents, and `header.header .header__center svg { width:100%;height:100% }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.mfr-core__scrolling-bar> — The Sweetest Way To Say Yes!)** uses `20px`, `0.812rem`, `0.875rem`, `0.625rem` radii, `#ff2b0f` highlights, and assets (cdn.shopify.com, Ringold-Soft--fixed-verrtical-met..., GreedStandard-TRIAL-300.otf).
5. **Colophon & Global Directory Footer (<footer.footer> — `https://ringpopcandy.com/`)**:
   - DOM & Selectors: Landmark `<footer class="footer">` anchoring `Ring Pop® — Candy for Every Cele` footer links (`Products · Explore · About`), copy *"Perfect for engagements, bridal showers, bachelorettes & wed"*, and `#2b6ffc` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.footer> — https://ringpopcandy.com/)** aligns to `1440px` (non-`@media` desktop container stylesheet rule) with `.75rem` lateral canvas padding with `.75rem` grid gap and attributes (data-toggler=".is-fixed", data-acsb, data-src="//ringpopcandy.com/cd...").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Explore Collections"*
- Copy Excerpt 2: *"Made for every moment"*
- Copy Excerpt 3: *"Ring Pop x Mindy Weiss"*
- Copy Excerpt 4: *"Perfect for engagements, bridal showers, bachelorettes & weddings!"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.5,0,0,1)`, `cubic-bezier(.65,.49,.21,.98)`, `cubic-bezier(0,.96,.4,.93)`
- **Extracted Stylesheet Rules (`ringpopcandy-com`)**:
- `header.header { position:fixed;top:0;left:0;width:100%;z-index:100 }`
- `header.header .header__left-inner { display:flex;justify-content:flex-start;align-items:center }`
- `header.header .header__center svg { width:100%;height:100% }`
- `header.header .header__right-cta... { min-height:2.625rem;padding:.75rem .875rem .75rem 1.1875rem }`
- `header.header .header__wrapper--s... { padding:var(--header-offset-sticky-mobile) }`
- **Per-Selector Transition Rules**:
- **Selector `header.header .header__inner`**: `transition: .4s all cubic-bezier(.5,0,0,1)` extracted from `ringpopcandy-com` stylesheet.
- **Selector `header.header .header__right-cta-dropdown`**: `transition: all .4s cubic-bezier(.5,0,0,1)` extracted from `ringpopcandy-com` stylesheet.
- **Selector `header.header .header__wrapper`**: `transition: .4s all cubic-bezier(.5,0,0,1)` extracted from `ringpopcandy-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.5,0,0,1)`)**: Governs interactive state transitions across `<header.header>` and `<section.mfr-core__banner-with-box>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger, Lottie Vector Animation Player with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`ringpopcandy-com`)**: Orchestrate `<section.mfr-core__hero-section>` (`RING POP`, `250.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.5,0,0,1)` and spring `{ stiffness: 260, damping: 26, mass: 0.85 }`.
- **Scroll & Motion Runtime (`ringpopcandy-com`)**: Implement `native` progression up to `12337px` across `8` chapters via GSAP + ScrollTrigger paired with Framer Motion (`motion/react`) UI states (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`ringpopcandy-com`)**: A LITTLE BLING TO CELEBRATE... (0%) -> THE SWEETEST WAY TO SAY YES! (7%) -> PARTY PACK (21%) -> PARTY PACK (45%) -> SEASONAL (60%) -> STAY IN THE LOOP (83%) -> Footer (98%) -> Footer (100%).
- **Hover Micro-Interaction (`ringpopcandy-com` · `primary_cta`)**: Animate `transform, boxShadow` with `0.2s cubic-bezier(0.5, 0, 0, 1)` (`whileHover` / `whileTap`).
- **Multi-Page Routes (`ringpopcandy-com`)**: Scaffold internal routes `/pages/weddings` (detail, MPA), `/pages/shop` (detail, direct), `/pages/content-hub` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `ringpopcandy-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | A LITTLE BLING TO CELEBRATE YOUR THING | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `7%` | THE SWEETEST WAY TO SAY YES! | `1` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `2419px` | `21%` | PARTY PACK | `1` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `5100px` | `45%` | PARTY PACK | `1` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `6800px` | `60%` | SEASONAL | `1` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `9350px` | `83%` | STAY IN THE LOOP | `1` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `11050px` | `98%` | Footer | `1` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `11277px` | `100%` | Footer | `1` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | A LITTLE BLING TO CELEBRATE YOUR THING | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `4852px` | `50%` | PARTY PACK | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `9704px` | `100%` | Footer | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Interactive UI State Captures (`1440×900` WebP)
| State Type | Trigger / Observation | Visual Asset |
| :--- | :--- | :--- |
| `interactive_control` | Control `carousel_next` (`Next`, diff `64.581`) | [state-interactive.webp](assets/state-interactive.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://ringpopcandy.com/pages/weddings` | WEDDINGS | `6704px` | `MPA` (`1104ms`) | [subpage-01-pages-weddings.webp](assets/subpage-01-pages-weddings.webp) |
| `2` | `detail` | `https://ringpopcandy.com/pages/shop` | SHOP | `5564px` | `direct` (`1311ms`) | [subpage-02-pages-shop.webp](assets/subpage-02-pages-shop.webp) |
| `3` | `detail` | `https://ringpopcandy.com/pages/content-hub` | CONTENT HUB | `15902px` | `direct` (`1281ms`) | [subpage-03-pages-content-hub.webp](assets/subpage-03-pages-content-hub.webp) |

