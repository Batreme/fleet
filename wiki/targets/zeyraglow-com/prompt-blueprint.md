---
title: "UI Prompt Blueprint: zeyraglow-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "zeyraglow-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 6
subpages_crawled: 3
http_status: 200
archetype: "Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#375efb` accent)"
---

# UI Design System & Master Generation Blueprint: zeyraglow-com

> **Zeyra Glow · Natural Body Care Products in the UAE** (https://zeyraglow.com/) — Discover natural body care products by Zeyra Glow, made with comfortable, skin-friendly ingredients for simple everyday care. Shop online...

![Desktop Journey Filmstrip (1280x4968)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Zeyra Glow · Natural Body Care Products in the UAE** (`https://zeyraglow.com/`). Discover natural body care products by Zeyra Glow, made with comfortable, skin-friendly ingredients for simple everyday care. Shop online...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#375efb` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#375efb` accents.
  - **Grounded Typographic Hierarchy**: Pairs `TikTok Sans` for display copy (`Body care you'll actually keep using`) with `Outfit`.
  - **Calibrated Spatial Grid & Motion**: Combines `1680px` container bounds (`gap: .5rem`, padding `28px`) with `cubic-bezier(.795,-.035,0,1)` easing and Swiper Touch Carousel Engine.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×4968px` (`assets/desktop-journey.webp`, `6` keyframes up to `y=3620px` / doc `4520px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1680px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `28px` lateral canvas padding with `.5rem` grid gap.
- **Border Radius Scale**: `3px`, `4px`, `8px`, `100%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1680px`, `gap: .5rem`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `28px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (max-width:767px)`, `@media (max-width:991px)`, `@media (max-width:575px)`, `@media (min-width:768px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `body` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f2f2f2` | `var(--zg-grey-bg)` in `:root` |
| **Interactive Accent / Highlight** | `#375efb` | `.elementor .e-button-base { background-color: #375efb }` |
| **Secondary / Muted Copy** | `#050505` | live computed `main` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#cccccc` | `pre { border: #cccccc }` |
| **Variable Token (`--woocommerce`)** | `#720eec` | `var(--woocommerce)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--woocommerce` | `#720eec` | Color / Atmospheric Token |
| `--direction-multiplier` | `1` | Design System Custom Token |
| `--page-title-display` | `block` | Design System Custom Token |
| `--zg-full-100` | `100%` | Dimension / Scale Token |
| `--zg-site-max-w` | `1680px` | Layout / Spatial Grid Token |
| `--zg-pad-wide-and-desktop` | `clamp(20px, 0.3811vw + 16.098px, 32px)` | Layout / Spatial Grid Token |
| `--zg-pad-tablet-to-mob` | `clamp(20px, 3.1746vw + 7.619px, 32px)` | Layout / Spatial Grid Token |
| `--zg-full-h` | `100dvh` | Dimension / Scale Token |
| `--za-font-fam` | `TikTok Sans` | Typography / Scale Token |
| `--zg-h-desk-to-tab` | `clamp(20px, 1.9817vw - 0.2927px, 33px)` | Dimension / Scale Token |
| `--zg-h-tab-to-mob` | `28px` | Dimension / Scale Token |
| `--zg-b-desk-to-tab` | `clamp(0.625rem, 0.3612rem + 0.5488vw, 0.9375rem)` | Dimension / Scale Token |
| `--zg-b-tab-to-mob` | `14px` | Dimension / Scale Token |
| `--zg-white` | `#ffffff` | Canvas / Surface Token |
| `--zg-transparent` | `#00000000` | Color / Atmospheric Token |
| `--zg-black` | `#000000` | Canvas / Surface Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `TikTok Sans`.
- **Primary Body Stack**: `Outfit`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 40px`, `line-height: 1.08`, `font-weight: 500`); CSS variables `--page-title-display: block`, `--display: flex`; rule `)h1` (`font-size: 2.5rem`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 20px`, `line-height: 19.2px`, `font-weight: 500`, `letter-spacing: 0.02px`); rule `)h2` (`font-size: 2rem`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`font-size: 1rem`, `line-height: 1.5`, `font-weight: 400`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `small` (`font-size: 15px`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.795,-.035,0,1)`, `cubic-bezier(.58,.3,.005,1)`, `cubic-bezier(0.22,1,0.36,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.site-navigation-dropdown`**: `transition: max-height .3s,transform .3s` extracted from `zeyraglow-com` stylesheet.
- **Selector `.site-navigation-dropdown ul.menu>li li`**: `transition: max-height .3s,transform .3s` extracted from `zeyraglow-com` stylesheet.
- **Selector `.elementor-item:before`**: `transition: .3s` extracted from `zeyraglow-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.795,-.035,0,1)`)**: Governs interactive state transitions across `<header.elementor>` and `<article.p-card>`.
- **Runtime Interaction Engine**: Integrates Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `4520px`, deepest scrollY reached `3620px` across `6` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.
- **Route Transition Architecture**: First internal navigation (`/shop/`) measured as `MPA` in `2073ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Zeyra Glow · Natural Body Care Products in │
│ ====================================================================== │
│ [ <header.elementor> (424x67px)       | Our story · Shop             ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.products> (w=1440px)                          | │
│ | H1: Body care you'll actually keep using                           | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #375efb                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<article.p-card>) max-w: 1680px                     | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Glow Nila Body Cream         |  | Glow Nila Body Scrub         | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<article.p-card:nth(2)>) — Glow Nila Powder         | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | https://zeyraglow.com/               │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: .5rem)      │
│ ====================================================================== │
│ [ HEADER BAR (<header.elementor>      ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.products>) — 390px Vertical Lead              | │
│ | H1: Body care you'll actually keep using                           | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<article.p-card>) — 1-Col Stack                    | │
│ | [ Item 1: Glow Nila Body Cream                                   ] | │
│ | [ Item 2: Glow Nila Body Scrub                                   ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<article.p-card:nth(2)>) — 1-Col (Glow Nila Powder)  | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.elementor> — `zeyraglow-com`)**:
   - Landmark `<header class="elementor elementor-1083">` (`424x67px`) hosting `Zeyra Glow · Natural Body Care Produ` navigation (`Our story · Shop`), DOM attributes (`data-elementor-device-mode="desktop"`, `data-elementor-type="header"`, `data-elementor-id="1083"`, `data-elementor-post-type="elementor_library"`), and stylesheet rule `.woocommerce form .form-row { padding:3px;margin:0 0 6px }`.
2. **Hero Stage & Focal Lead (<section.products> — `Body care you'll actually keep usi`)**:
   - Landmark `<section class="products">` presenting display lead `Body care you'll actually keep using` and copy excerpt *"Taxes, shipping and promos are calculated at checkout."* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<article.p-card> — `Glow Nila Body Cream`)**:
   - Landmark `<article class="p-card">` rendering section `Glow Nila Body Cream` with copy *"Soft daily moisture, with argan"*, asset references (`fonts.googleapis.com`, `embed`, `woocommerce-layout.css`, `woocommerce-smallscreen.css`), and grid rule `.woocommerce form .form-row label { line-height:2 }`.
4. **Interactive Detail & Feature Matrix (<article.p-card:nth(2)> — `Glow Nila Body Scrub`)**:
   - Landmark `<article class="p-card">` framing `Glow Nila Body Scrub` and `Glow Nila Powder` (*"A rinse-off body scrub with argan, for uneven-feeling"*) with `#f2f2f2` surface cards, `#375efb` accents, and `.woocommerce form .form-row label... { display:inline }`.
5. **Colophon & Global Directory Footer (<footer.footer> — `https://zeyraglow.com/`)**:
   - Landmark `<footer class="footer zg-home-official-footer">` anchoring `Zeyra Glow · Natural Body Care P` footer links (`Our story · Shop`), copy *"A traditional beauty powder with Moroccan roots"*, and `#cccccc` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Body care you'll actually keep using` · sticky/fixed elements: `10`
- **Step 02** (`y=850px`, `23%`): Active landmark `Some days are quick. Some aren't` · sticky/fixed elements: `10`
- **Step 03** (`y=1700px`, `47%`): Active landmark `Glow Nila Powder` · sticky/fixed elements: `10`
- **Step 04** (`y=2550px`, `70%`): Active landmark `Natural ingredients for everyday rituals.` · sticky/fixed elements: `9`
- **Step 05** (`y=3400px`, `94%`): Active landmark `Footer` · sticky/fixed elements: `8`
- **Step 06** (`y=3620px`, `100%`): Active landmark `Footer` · sticky/fixed elements: `8`

### Multi-Page Internal Route Map
- **Listing Route (`/shop/`)**: `https://zeyraglow.com/shop/` — H1: `Zeyra Glow · Shop Natural Body Care Products UAE`, scrollHeight `3470px`, transition `MPA` (`2073ms`)
- **Detail Route (`/product/glow-nila-body-scrub/`)**: `https://zeyraglow.com/product/glow-nila-body-scrub/` — H1: `Glow Nila Body Scrub`, scrollHeight `3264px`, transition `direct` (`3961ms`)
- **Detail Route (`/product/glow-nila-body-cream/`)**: `https://zeyraglow.com/product/glow-nila-body-cream/` — H1: `Glow Nila Body Cream`, scrollHeight `3214px`, transition `direct` (`7061ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: zeyraglow-com (Zeyra Glow · Natural Body Care Products in the UAE)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `zeyraglow-com` (**Zeyra Glow · Natural Body Care Products in the UAE** — `https://zeyraglow.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#375efb` accent).
- **Identity & Domain Context**: Discover natural body care products by Zeyra Glow, made with comfortable, skin-friendly ingredients for simple everyday care. Shop online...
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#375efb`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#375efb` accents.
  - **Grounded Typographic Hierarchy**: Pairs `TikTok Sans` for display copy (`Body care you'll actually keep using`) with `Outfit`.
  - **Calibrated Spatial Grid & Motion**: Combines `1680px` container bounds (`gap: .5rem`, padding `28px`) with `cubic-bezier(.795,-.035,0,1)` easing and Swiper Touch Carousel Engine.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `zeyraglow-com` in your global stylesheet:

:root {
  /* Zeyra Glow · Natural Body Care Products in the UAE (zeyraglow-com) — Live-Grounded CSS Variables */
  --woocommerce: #720eec; /* Color / Atmospheric Token (zeyraglow-com) */
  --direction-multiplier: 1; /* Design System Custom Token (zeyraglow-com) */
  --page-title-display: block; /* Design System Custom Token (zeyraglow-com) */
  --zg-full-100: 100%; /* Dimension / Scale Token (zeyraglow-com) */
  --zg-site-max-w: 1680px; /* Layout / Spatial Grid Token (zeyraglow-com) */
  --zg-pad-wide-and-desktop: clamp(20px, 0.3811vw + 16.098px, 32px); /* Layout / Spatial Grid Token (zeyraglow-com) */
  --zg-pad-tablet-to-mob: clamp(20px, 3.1746vw + 7.619px, 32px); /* Layout / Spatial Grid Token (zeyraglow-com) */
  --zg-full-h: 100dvh; /* Dimension / Scale Token (zeyraglow-com) */
  --za-font-fam: TikTok Sans; /* Typography / Scale Token (zeyraglow-com) */
  --zg-h-desk-to-tab: clamp(20px, 1.9817vw - 0.2927px, 33px); /* Dimension / Scale Token (zeyraglow-com) */
  --zg-h-tab-to-mob: 28px; /* Dimension / Scale Token (zeyraglow-com) */
  --zg-b-desk-to-tab: clamp(0.625rem, 0.3612rem + 0.5488vw, 0.9375rem); /* Dimension / Scale Token (zeyraglow-com) */
  --zg-b-tab-to-mob: 14px; /* Dimension / Scale Token (zeyraglow-com) */
  --zg-white: #ffffff; /* Canvas / Surface Token (zeyraglow-com) */
  --zg-transparent: #00000000; /* Color / Atmospheric Token (zeyraglow-com) */
  --zg-black: #000000; /* Canvas / Surface Token (zeyraglow-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `body` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#f2f2f2` — grounded in `var(--zg-grey-bg)` in `:root`
- **Interactive Accent / Highlight**: `#375efb` — grounded in `.elementor .e-button-base { background-color: #375efb }`
- **Secondary / Muted Copy**: `#050505` — grounded in live computed `main` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#cccccc` — grounded in `pre { border: #cccccc }`
- **Variable Token (`--woocommerce`)**: `#720eec` — grounded in `var(--woocommerce)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×4968px` (multi-frame vertical journey filmstrip (4968px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1680px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `28px` lateral canvas padding with `.5rem` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1680px`, `gap: .5rem`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `28px` horizontal padding
- **Media Queries**: `@media (max-width:767px)`, `@media (max-width:991px)`, `@media (max-width:575px)`, `@media (min-width:768px)`
- **Corner Radii**: `3px`, `4px`, `8px`, `100%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `TikTok Sans`
- **Body Font Stack**: `Outfit`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 40px`, `line-height: 1.08`, `font-weight: 500`); CSS variables `--page-title-display: block`, `--display: flex`; rule `)h1` (`font-size: 2.5rem`)
- **H2 Section Rule**: live computed `h2` (`font-size: 20px`, `line-height: 19.2px`, `font-weight: 500`, `letter-spacing: 0.02px`); rule `)h2` (`font-size: 2rem`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`font-size: 1rem`, `line-height: 1.5`, `font-weight: 400`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `small` (`font-size: 15px`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `zeyraglow-com` (`Zeyra Glow · Natural Body Care Products in the UAE`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.elementor> — `zeyraglow-com`)**:
   - DOM & Selectors: Landmark `<header class="elementor elementor-1083">` (`424x67px`) hosting `Zeyra Glow · Natural Body Care Produ` navigation (`Our story · Shop`), DOM attributes (`data-elementor-device-mode="desktop"`, `data-elementor-type="header"`, `data-elementor-id="1083"`, `data-elementor-post-type="elementor_library"`), and stylesheet rule `.woocommerce form .form-row { padding:3px;margin:0 0 6px }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.elementor> — zeyraglow-com)** (`zeyraglow-com`) adapts across `@media (max-width:767px)`, `@media (max-width:991px)`, `@media (max-width:575px)`, `@media (min-width:768px)` with `cubic-bezier(.795,-.035,0,1)`, `cubic-bezier(.58,.3,.005,1)`, `cubic-bezier(0.22,1,0.36,1)` transitions and links `Our story · Shop`.
2. **Hero Stage & Focal Lead (<section.products> — `Body care you'll actually keep usi`)**:
   - DOM & Selectors: Landmark `<section class="products">` presenting display lead `Body care you'll actually keep using` and copy excerpt *"Taxes, shipping and promos are calculated at checkout."* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×4968px` desktop / `390×2616px` mobile) sets `#ffffff` background with `#000000` headline `Body care you'll actually keep using`.
3. **Primary Showcase & Content Grid (<article.p-card> — `Glow Nila Body Cream`)**:
   - DOM & Selectors: Landmark `<article class="p-card">` rendering section `Glow Nila Body Cream` with copy *"Soft daily moisture, with argan"*, asset references (`fonts.googleapis.com`, `embed`, `woocommerce-layout.css`, `woocommerce-smallscreen.css`), and grid rule `.woocommerce form .form-row label { line-height:2 }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<article.p-card> — Glow Nila Body Cream)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1680px`, `gap: .5rem`) on desktop and Single-column vertical stack at `390px` viewport width with `28px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<article.p-card:nth(2)> — `Glow Nila Body Scrub`)**:
   - DOM & Selectors: Landmark `<article class="p-card">` framing `Glow Nila Body Scrub` and `Glow Nila Powder` (*"A rinse-off body scrub with argan, for uneven-feeling"*) with `#f2f2f2` surface cards, `#375efb` accents, and `.woocommerce form .form-row label... { display:inline }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<article.p-card:nth(2)> — Glow Nila Body Scrub)** uses `3px`, `4px`, `8px`, `100%` radii, `#375efb` highlights, and assets (fonts.googleapis.com, embed, woocommerce-layout.css).
5. **Colophon & Global Directory Footer (<footer.footer> — `https://zeyraglow.com/`)**:
   - DOM & Selectors: Landmark `<footer class="footer zg-home-official-footer">` anchoring `Zeyra Glow · Natural Body Care P` footer links (`Our story · Shop`), copy *"A traditional beauty powder with Moroccan roots"*, and `#cccccc` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.footer> — https://zeyraglow.com/)** aligns to `1680px` (non-`@media` desktop container stylesheet rule) with `28px` lateral canvas padding with `.5rem` grid gap and attributes (data-elementor-device-mode="desktop", data-elementor-type="header", data-elementor-id="1083").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Taxes, shipping and promos are calculated at checkout."*
- Copy Excerpt 2: *"Soft daily moisture, with argan"*
- Copy Excerpt 3: *"A rinse-off body scrub with argan, for uneven-feeling"*
- Copy Excerpt 4: *"A traditional beauty powder with Moroccan roots"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.795,-.035,0,1)`, `cubic-bezier(.58,.3,.005,1)`, `cubic-bezier(0.22,1,0.36,1)`
- **Extracted Stylesheet Rules (`zeyraglow-com`)**:
- `.woocommerce form .form-row { padding:3px;margin:0 0 6px }`
- `.woocommerce form .form-row label { line-height:2 }`
- `.woocommerce form .form-row label... { display:inline }`
- `.woocommerce form .form-row .inpu... { display:inline;margin:-2px 8px 0 0;text-align:center;vertical-align:middle }`
- `.woocommerce form .form-row textarea { height:4em;line-height:1.5;box-shadow:none }`
- **Per-Selector Transition Rules**:
- **Selector `.site-navigation-dropdown`**: `transition: max-height .3s,transform .3s` extracted from `zeyraglow-com` stylesheet.
- **Selector `.site-navigation-dropdown ul.menu>li li`**: `transition: max-height .3s,transform .3s` extracted from `zeyraglow-com` stylesheet.
- **Selector `.elementor-item:before`**: `transition: .3s` extracted from `zeyraglow-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.795,-.035,0,1)`)**: Governs interactive state transitions across `<header.elementor>` and `<article.p-card>`.
- **Runtime Interaction Engine**: Integrates Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`zeyraglow-com`)**: Orchestrate `<section.products>` (`Body care you'll actually keep using`, `40.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.795,-.035,0,1)` and spring `{ stiffness: 190, damping: 28, mass: 1.0 }`.
- **Scroll & Motion Runtime (`zeyraglow-com`)**: Implement `native` progression up to `4520px` across `6` chapters via Framer Motion (`motion/react`) damped editorial physics (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`zeyraglow-com`)**: Body care you'll actually k... (0%) -> Some days are quick. Some a... (23%) -> Glow Nila Powder (47%) -> Natural ingredients for eve... (70%) -> Footer (94%) -> Footer (100%).
- **Hover & State Micro-Physics (`zeyraglow-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.products>` and `<article.p-card>` with `cubic-bezier(.795,-.035,0,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`zeyraglow-com`)**: Scaffold internal routes `/shop/` (listing, MPA), `/product/glow-nila-body-scrub/` (detail, direct), `/product/glow-nila-body-cream/` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `zeyraglow-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Body care you'll actually keep using | `10` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `23%` | Some days are quick. Some aren't | `10` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `47%` | Glow Nila Powder | `10` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2550px` | `70%` | Natural ingredients for everyday rituals. | `9` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `3400px` | `94%` | Footer | `8` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `3620px` | `100%` | Footer | `8` | [desktop-step-06.webp](assets/desktop-step-06.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Body care you'll actually keep using | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `1511px` | `50%` | Glow Nila Powder | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `3022px` | `100%` | Footer | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `listing` | `https://zeyraglow.com/shop/` | Zeyra Glow · Shop Natural Body Care P... | `3470px` | `MPA` (`2073ms`) | [subpage-01-shop.webp](assets/subpage-01-shop.webp) |
| `2` | `detail` | `https://zeyraglow.com/product/glow-nila-body-scrub/` | Glow Nila Body Scrub | `3264px` | `direct` (`3961ms`) | [subpage-02-product-glow-nila-body-scrub.webp](assets/subpage-02-product-glow-nila-body-scrub.webp) |
| `3` | `detail` | `https://zeyraglow.com/product/glow-nila-body-cream/` | Glow Nila Body Cream | `3214px` | `direct` (`7061ms`) | [subpage-03-product-glow-nila-body-cream.webp](assets/subpage-03-product-glow-nila-body-cream.webp) |

