---
title: "UI Prompt Blueprint: heirest-com"
date: 2026-12-23
captured_at: 2026-12-23
target: "heirest-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 8
subpages_crawled: 0
http_status: 200
archetype: "Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#0d57ef` accent)"
---

# UI Design System & Master Generation Blueprint: heirest-com

> **HEIREST · Fine Jewellery, Authored By You** (https://heirest.com/) — Fine jewellery for those who choose to author what others inherit. Configured by you and crafted to last.

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **HEIREST · Fine Jewellery, Authored By You** (`https://heirest.com/`). Fine jewellery for those who choose to author what others inherit. Configured by you and crafted to last.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-23`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#0d57ef` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#0d57ef` accents.
  - **Grounded Typographic Hierarchy**: Uses `Moderat-Regular` across display (`HEIREST · Fine Jewellery, Authored B`) and body copy, paired with `ModeratMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1075px` container bounds (`gap: var(--gap)`, padding `var(--page-margin)`) with `cubic-bezier(.25,.1,.25,1)` easing and GSAP Timeline & ScrollTrigger, Swiper Touch Carousel Engine.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=6100px` / doc `11750px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1075px` (measured widest bounded `<section>` landmark width on `1440px` desktop).
- **Canvas Lateral Padding & Spacing**: `var(--page-margin)` lateral canvas padding with `var(--gap)` grid gap.
- **Border Radius Scale**: `3px`, `30px`, `50%`, `8px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1075px`, `gap: var(--gap)`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `var(--page-margin)` horizontal padding.
- **Extracted CSS Media Queries**: `@media (max-width:767.98px)`, `@media (any-pointer:fine)and (prefers-reduced-motion:no-preference)`, `@media (prefers-reduced-motion:no-preference)`, `@media screen and (min-width:768px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `main` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#fefdfc` | live computed `section` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#0d57ef` | `var(--color-accent-tertiary)` in `:root` |
| **Secondary / Muted Copy** | `#737373` | `var(--color-text-tertiary)` in `:root` |
| **Structural Hairline Border** | `#dfdfdf` | `var(--color-border-tertiary)` in `:root` |
| **Variable Token (`--product-image-tint`)** | `#f9f8f6` | `var(--product-image-tint)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--hover-lift-amount` | `4px` | Dimension / Scale Token |
| `--hover-scale-amount` | `1.03` | Design System Custom Token |
| `--hover-subtle-zoom-amount` | `1.015` | Design System Custom Token |
| `--hover-shadow-color` | `var(--color-shadow)` | Brand / Palette Token |
| `--hover-transition-duration` | `var(--global-transition-duration)` | Motion / Easing Token |
| `--hover-transition-timing` | `var(--global-transition-timing-function)` | Motion / Easing Token |
| `--surface-transition-duration` | `var(--global-transition-duration)` | Canvas / Surface Token |
| `--surface-transition-timing` | `var(--global-transition-timing-function)` | Canvas / Surface Token |
| `--submenu-animation-speed` | `.36s` | Motion / Easing Token |
| `--submenu-animation-easing` | `cubic-bezier(.25, .1, .25, 1)` | Motion / Easing Token |
| `--icon-stroke-width` | `1px` | Layout / Spatial Grid Token |
| `--page-margin` | `16px` | Layout / Spatial Grid Token |
| `--product-image-tint` | `#f9f8f6` | Canvas / Surface Token |
| `--sidebar-width` | `25rem` | Layout / Spatial Grid Token |
| `--narrow-content-width` | `36rem` | Layout / Spatial Grid Token |
| `--normal-content-width` | `42rem` | Layout / Spatial Grid Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Moderat-Regular`.
- **Primary Body Stack**: `Moderat-Regular`.
- **Technical / Metadata Stack**: `ModeratMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 62px`, `line-height: 1.08`, `font-weight: 400`); CSS variables `--loyalty-shimmer-display: none`, `--font-h1--spacing: var(--font-heading--spacing)`, `--max-width--display-normal: 13em`; rule `h1` (`line-height: var(--line-height--di...`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 62px`, `line-height: 71.3px`, `font-weight: 400`, `letter-spacing: -2.79px`); CSS variables `--loyalty-banner-subtitle-size: 14px`, `--font-h2--spacing: var(--font-heading--spacing)`, `--font-h2--weight: 400`; rule `h2` (`font-size: var(--heading-font-size)`, `font-weight: var(--heading...`).
- **Body Copy**: live computed `body` (`font-size: 15px`, `line-height: 21.45px`, `font-weight: 400`, `letter-spacing: -0.195px`); CSS variables `--paragraph-font-size: 16px`, `--paragraph-font-weight: 400`, `--form-paragraph-font-weight: var(--paragraph-font-weight)`; rule `p` (`line-height: var(--line-height--bo...`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 15px`, `line-height: 21.45px`, `font-weight: 400`, `letter-spacing: -0.195px`); CSS variables `--section-height-small: 15rem`, `--default-mono-font-family: var(--font-mono)`, `--image-height-small: calc(var(--image-height-basis) * 2)`; rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.25,.1,.25,1)`, `cubic-bezier(.7,-5,.98,.5)`, `cubic-bezier(.15,.57,.9,1.05)`.

### Per-Element Transition & Choreography Rules
- **Selector `.primary-button`**: `transition: var(--button-primary-transition)` extracted from `heirest-com` stylesheet.
- **Selector `.secondary-button`**: `transition: var(--button-secondary-transition)` extracted from `heirest-com` stylesheet.
- **Selector `.tertiary-button`**: `transition: var(--button-tertiary-transition)` extracted from `heirest-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.25,.1,.25,1)`)**: Governs interactive state transitions across `<nav.mobile-menu__default-nav>` and `<section.navbar-main--mobile-left>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger, Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `11750px`, deepest scrollY reached `6100px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `GSAP/ScrollTrigger`.
- **Interactive Control Probe (`tab` · `Quality`)**: Triggered visual diff `17.557` (attr `false -> true`, captured in `assets/state-interactive.webp`).

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — HEIREST · Fine Jewellery, Authored By You  │
│ ====================================================================== │
│ [ <nav.mobile-menu__defa (1440x0px)   | Bespoke · Engagement · Our S ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.search__recommendations> (w=1440px)           | │
│ | H1: HEIREST · Fine Jewellery, Authored By You                      | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #0d57ef                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.navbar-main--mobi) max-w: 1075px           | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Featured Work & Interactive  |  | Technical Architecture & Nar | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.navbar-main__logo) — Global Directory & Co | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.navbar-main_) | https://heirest.com/                 │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: var(--ga)   │
│ ====================================================================== │
│ [ HEADER BAR (<nav.mobile-menu__defaul) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.search__recomme) — 390px Vertical Lead        | │
│ | H1: HEIREST · Fine Jewellery, Authored By You                      | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.navbar-main--) — 1-Col Stack              | │
│ | [ Item 1: Featured Work & Interactive Showcase                   ] | │
│ | [ Item 2: Technical Architecture & Narrative                     ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.navbar-main__lo) — 1-Col (Global Directory &) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.navbar-main_) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<nav.mobile-menu__default-nav> — `heirest-com`)**:
   - Landmark `<nav class="mobile-menu__default-nav">` (`1440x0px`) hosting `HEIREST · Fine Jewellery, Authored B` navigation (`Bespoke · Engagement · Our Standards`), DOM attributes (`data-swym-guest-login-bound="1"`, `data-swym-drawer-close-bound="1"`, `data-swym-evt-bound="1"`, `data-swym-save-click-bound="1"`), and stylesheet rule `img { width:100%;height:auto }`.
2. **Hero Stage & Focal Lead (<section.search__recommendations> — `HEIREST · Fine Jewellery, Authored`)**:
   - Landmark `<section class="search__recommendations">` presenting display lead `HEIREST · Fine Jewellery, Authored By You` and copy excerpt *"cookies are used on this site. Privacy Policy"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.navbar-main--mobile-left> — `Featured Work & Interactive Showca`)**:
   - Landmark `<section class="navbar-main--mobile-left">` rendering section `Featured Work & Interactive Showcase` with copy *"Every decision yours. Every step visible."*, asset references (`cdn.shopify.com`, `heirest-fav-burg.png`, `overflow-list.css`, `base.css`), and grid rule `select { background-color:var(--color-background);color:currentcolor }`.
4. **Interactive Detail & Feature Matrix (<section.navbar-main__logo> — `Technical Architecture & Narrative`)**:
   - Landmark `<section class="navbar-main__logo">` framing `Technical Architecture & Narrative` and `Global Directory & Contact` (*"Clarity and transparency at every step"*) with `#fefdfc` surface cards, `#0d57ef` accents, and `.product-card__link { position:absolute;top:0;right:0;bottom:0;left:0 }`.
5. **Colophon & Global Directory Footer (<footer.navbar-main__grid> — `https://heirest.com/`)**:
   - Landmark `<footer class="navbar-main__grid">` anchoring `HEIREST · Fine Jewellery, Author` footer links (`Bespoke · Engagement · Our Standards`), copy *"Complimentary worldwide shipping"*, and `#dfdfdf` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Author what others inherit.` · sticky/fixed elements: `2`
- **Step 02** (`y=1600px`, `16%`): Active landmark `Section @ 16%` · sticky/fixed elements: `2`
- **Step 03** (`y=2350px`, `23%`): Active landmark `OUR STANDARDS` · sticky/fixed elements: `2`
- **Step 04** (`y=3100px`, `30%`): Active landmark `Start with a category` · sticky/fixed elements: `2`
- **Step 05** (`y=3850px`, `35%`): Active landmark `Studs` · sticky/fixed elements: `2`
- **Step 06** (`y=4600px`, `42%`): Active landmark `Section @ 42%` · sticky/fixed elements: `2`
- **Step 07** (`y=5350px`, `49%`): Active landmark `Our most loved configurations` · sticky/fixed elements: `2`
- **Step 08** (`y=6100px`, `56%`): Active landmark `Raised Bezel Pinky Ring - 9K Yellow Gold` · sticky/fixed elements: `2`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: heirest-com (HEIREST · Fine Jewellery, Authored By You)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `heirest-com` (**HEIREST · Fine Jewellery, Authored By You** — `https://heirest.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#0d57ef` accent).
- **Identity & Domain Context**: Fine jewellery for those who choose to author what others inherit. Configured by you and crafted to last.
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#0d57ef`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#0d57ef` accents.
  - **Grounded Typographic Hierarchy**: Uses `Moderat-Regular` across display (`HEIREST · Fine Jewellery, Authored B`) and body copy, paired with `ModeratMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1075px` container bounds (`gap: var(--gap)`, padding `var(--page-margin)`) with `cubic-bezier(.25,.1,.25,1)` easing and GSAP Timeline & ScrollTrigger, Swiper Touch Carousel Engine.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `heirest-com` in your global stylesheet:

:root {
  /* HEIREST · Fine Jewellery, Authored By You (heirest-com) — Live-Grounded CSS Variables */
  --hover-lift-amount: 4px; /* Dimension / Scale Token (heirest-com) */
  --hover-scale-amount: 1.03; /* Design System Custom Token (heirest-com) */
  --hover-subtle-zoom-amount: 1.015; /* Design System Custom Token (heirest-com) */
  --hover-shadow-color: var(--color-shadow); /* Brand / Palette Token (heirest-com) */
  --hover-transition-duration: var(--global-transition-duration); /* Motion / Easing Token (heirest-com) */
  --hover-transition-timing: var(--global-transition-timing-function); /* Motion / Easing Token (heirest-com) */
  --surface-transition-duration: var(--global-transition-duration); /* Canvas / Surface Token (heirest-com) */
  --surface-transition-timing: var(--global-transition-timing-function); /* Canvas / Surface Token (heirest-com) */
  --submenu-animation-speed: .36s; /* Motion / Easing Token (heirest-com) */
  --submenu-animation-easing: cubic-bezier(.25, .1, .25, 1); /* Motion / Easing Token (heirest-com) */
  --icon-stroke-width: 1px; /* Layout / Spatial Grid Token (heirest-com) */
  --page-margin: 16px; /* Layout / Spatial Grid Token (heirest-com) */
  --product-image-tint: #f9f8f6; /* Canvas / Surface Token (heirest-com) */
  --sidebar-width: 25rem; /* Layout / Spatial Grid Token (heirest-com) */
  --narrow-content-width: 36rem; /* Layout / Spatial Grid Token (heirest-com) */
  --normal-content-width: 42rem; /* Layout / Spatial Grid Token (heirest-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `main` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#fefdfc` — grounded in live computed `section` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#0d57ef` — grounded in `var(--color-accent-tertiary)` in `:root`
- **Secondary / Muted Copy**: `#737373` — grounded in `var(--color-text-tertiary)` in `:root`
- **Structural Hairline Border**: `#dfdfdf` — grounded in `var(--color-border-tertiary)` in `:root`
- **Variable Token (`--product-image-tint`)**: `#f9f8f6` — grounded in `var(--product-image-tint)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1075px` (measured widest bounded `<section>` landmark width on `1440px` desktop)
- **Padding & Gutters**: `var(--page-margin)` lateral canvas padding with `var(--gap)` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1075px`, `gap: var(--gap)`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `var(--page-margin)` horizontal padding
- **Media Queries**: `@media (max-width:767.98px)`, `@media (any-pointer:fine)and (prefers-reduced-motion:no-preference)`, `@media (prefers-reduced-motion:no-preference)`, `@media screen and (min-width:768px)`
- **Corner Radii**: `3px`, `30px`, `50%`, `8px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Moderat-Regular`
- **Body Font Stack**: `Moderat-Regular`
- **Monospace / Technical Font Stack**: `ModeratMono-Regular`
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 62px`, `line-height: 1.08`, `font-weight: 400`); CSS variables `--loyalty-shimmer-display: none`, `--font-h1--spacing: var(--font-heading--spacing)`, `--max-width--display-normal: 13em`; rule `h1` (`line-height: var(--line-height--di...`)
- **H2 Section Rule**: live computed `h2` (`font-size: 62px`, `line-height: 71.3px`, `font-weight: 400`, `letter-spacing: -2.79px`); CSS variables `--loyalty-banner-subtitle-size: 14px`, `--font-h2--spacing: var(--font-heading--spacing)`, `--font-h2--weight: 400`; rule `h2` (`font-size: var(--heading-font-size)`, `font-weight: var(--heading...`)
- **Body Copy Rule**: live computed `body` (`font-size: 15px`, `line-height: 21.45px`, `font-weight: 400`, `letter-spacing: -0.195px`); CSS variables `--paragraph-font-size: 16px`, `--paragraph-font-weight: 400`, `--form-paragraph-font-weight: var(--paragraph-font-weight)`; rule `p` (`line-height: var(--line-height--bo...`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 15px`, `line-height: 21.45px`, `font-weight: 400`, `letter-spacing: -0.195px`); CSS variables `--section-height-small: 15rem`, `--default-mono-font-family: var(--font-mono)`, `--image-height-small: calc(var(--image-height-basis) * 2)`; rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `heirest-com` (`HEIREST · Fine Jewellery, Authored By You`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<nav.mobile-menu__default-nav> — `heirest-com`)**:
   - DOM & Selectors: Landmark `<nav class="mobile-menu__default-nav">` (`1440x0px`) hosting `HEIREST · Fine Jewellery, Authored B` navigation (`Bespoke · Engagement · Our Standards`), DOM attributes (`data-swym-guest-login-bound="1"`, `data-swym-drawer-close-bound="1"`, `data-swym-evt-bound="1"`, `data-swym-save-click-bound="1"`), and stylesheet rule `img { width:100%;height:auto }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<nav.mobile-menu__default-nav> — heirest-com)** (`heirest-com`) adapts across `@media (max-width:767.98px)`, `@media (any-pointer:fine)and (prefers-reduced-motion:no-preference)`, `@media (prefers-reduced-motion:no-preference)`, `@media screen and (min-width:768px)` with `cubic-bezier(.25,.1,.25,1)`, `cubic-bezier(.7,-5,.98,.5)`, `cubic-bezier(.15,.57,.9,1.05)` transitions and links `Bespoke · Engagement · Our Standards`.
2. **Hero Stage & Focal Lead (<section.search__recommendations> — `HEIREST · Fine Jewellery, Authored`)**:
   - DOM & Selectors: Landmark `<section class="search__recommendations">` presenting display lead `HEIREST · Fine Jewellery, Authored By You` and copy excerpt *"cookies are used on this site. Privacy Policy"* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×872px` mobile) sets `#ffffff` background with `#000000` headline `HEIREST · Fine Jewellery, Authored By You`.
3. **Primary Showcase & Content Grid (<section.navbar-main--mobile-left> — `Featured Work & Interactive Showca`)**:
   - DOM & Selectors: Landmark `<section class="navbar-main--mobile-left">` rendering section `Featured Work & Interactive Showcase` with copy *"Every decision yours. Every step visible."*, asset references (`cdn.shopify.com`, `heirest-fav-burg.png`, `overflow-list.css`, `base.css`), and grid rule `select { background-color:var(--color-background);color:currentcolor }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.navbar-main--mobile-left> — Featured Work & Interactive Showca)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1075px`, `gap: var(--gap)`) on desktop and Single-column vertical stack at `390px` viewport width with `var(--page-margin)` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.navbar-main__logo> — `Technical Architecture & Narrative`)**:
   - DOM & Selectors: Landmark `<section class="navbar-main__logo">` framing `Technical Architecture & Narrative` and `Global Directory & Contact` (*"Clarity and transparency at every step"*) with `#fefdfc` surface cards, `#0d57ef` accents, and `.product-card__link { position:absolute;top:0;right:0;bottom:0;left:0 }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.navbar-main__logo> — Technical Architecture & Narrative)** uses `3px`, `30px`, `50%`, `8px` radii, `#0d57ef` highlights, and assets (cdn.shopify.com, heirest-fav-burg.png, overflow-list.css).
5. **Colophon & Global Directory Footer (<footer.navbar-main__grid> — `https://heirest.com/`)**:
   - DOM & Selectors: Landmark `<footer class="navbar-main__grid">` anchoring `HEIREST · Fine Jewellery, Author` footer links (`Bespoke · Engagement · Our Standards`), copy *"Complimentary worldwide shipping"*, and `#dfdfdf` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.navbar-main__grid> — https://heirest.com/)** aligns to `1075px` (measured widest bounded `<section>` landmark width on `1440px` desktop) with `var(--page-margin)` lateral canvas padding with `var(--gap)` grid gap and attributes (data-swym-guest-login-bound="1", data-swym-drawer-close-bound="1", data-swym-evt-bound="1").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"cookies are used on this site. Privacy Policy"*
- Copy Excerpt 2: *"Every decision yours. Every step visible."*
- Copy Excerpt 3: *"Clarity and transparency at every step"*
- Copy Excerpt 4: *"Complimentary worldwide shipping"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.25,.1,.25,1)`, `cubic-bezier(.7,-5,.98,.5)`, `cubic-bezier(.15,.57,.9,1.05)`
- **Extracted Stylesheet Rules (`heirest-com`)**:
- `img { width:100%;height:auto }`
- `select { background-color:var(--color-background);color:currentcolor }`
- `.product-card__link { position:absolute;top:0;right:0;bottom:0;left:0 }`
- `.product-card__content { cursor:pointer }`
- `dialog { --backdrop-color-rgb: var(--color-shadow-rgb);background-color:var(--col... }`
- **Per-Selector Transition Rules**:
- **Selector `.primary-button`**: `transition: var(--button-primary-transition)` extracted from `heirest-com` stylesheet.
- **Selector `.secondary-button`**: `transition: var(--button-secondary-transition)` extracted from `heirest-com` stylesheet.
- **Selector `.tertiary-button`**: `transition: var(--button-tertiary-transition)` extracted from `heirest-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.25,.1,.25,1)`)**: Governs interactive state transitions across `<nav.mobile-menu__default-nav>` and `<section.navbar-main--mobile-left>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger, Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`heirest-com`)**: Orchestrate `<section.search__recommendations>` (`HEIREST · Fine Jewellery, Authore...`, `62.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.25,.1,.25,1)` and spring `{ stiffness: 260, damping: 26, mass: 0.85 }`.
- **Scroll & Motion Runtime (`heirest-com`)**: Implement `wheel` progression up to `11750px` across `8` chapters via GSAP + ScrollTrigger paired with Framer Motion (`motion/react`) UI states (`useScroll`+`useTransform` / `whileInView` `viewport={ once: true, amount: 0.2 }`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`heirest-com`)**: Author what others inherit. (0%) -> Section @ 16% (16%) -> OUR STANDARDS (23%) -> Start with a category (30%) -> Studs (35%) -> Section @ 42% (42%) -> Our most loved configurations (49%) -> Raised Bezel Pinky Ring - 9... (56%).
- **Hover & State Micro-Physics (`heirest-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.search__recommendations>` and `<section.navbar-main--mobile-left>` with `cubic-bezier(.25,.1,.25,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `heirest-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Author what others inherit. | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `1600px` | `16%` | Section @ 16% | `2` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `2350px` | `23%` | OUR STANDARDS | `2` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `3100px` | `30%` | Start with a category | `2` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `3850px` | `35%` | Studs | `2` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `4600px` | `42%` | Section @ 42% | `2` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `5350px` | `49%` | Our most loved configurations | `2` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `6100px` | `56%` | Raised Bezel Pinky Ring - 9K Yellow Gold | `2` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Author what others inherit. | [mobile-step-01.webp](assets/mobile-step-01.webp) |

### Interactive UI State Captures (`1440×900` WebP)
| State Type | Trigger / Observation | Visual Asset |
| :--- | :--- | :--- |
| `interactive_control` | Control `tab` (`Quality`, diff `17.557`) | [state-interactive.webp](assets/state-interactive.webp) |

