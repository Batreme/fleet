---
title: "UI Prompt Blueprint: concretaceramiche-it"
date: 2026-12-27
captured_at: 2026-12-27
target: "concretaceramiche-it"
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
archetype: "High-Contrast Obsidian / Atmospheric Design System (`#2d0d01` canvas, `#c0d2cc` ink, `#e24a4a` accent)"
---

# UI Design System & Master Generation Blueprint: concretaceramiche-it

> **Concreta Ceramiche Artigianali Fatte a Mano** (https://concretaceramiche.it/) — Ceramiche artigianali uniche, realizzate a mano nei Castelli Romani. Gres, stampa 3D e tradizione familiare in ogni pezzo. Scopri la coll...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Concreta Ceramiche Artigianali Fatte a Mano** (`https://concretaceramiche.it/`). Ceramiche artigianali uniche, realizzate a mano nei Castelli Romani. Gres, stampa 3D e tradizione familiare in ogni pezzo. Scopri la coll...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **High-Contrast Obsidian / Atmospheric Design System (`#2d0d01` canvas, `#c0d2cc` ink, `#e24a4a` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#2d0d01` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#c0d2cc` primary typography and `#e24a4a` accents.
  - **Grounded Typographic Hierarchy**: Uses `Elgoc` across display (`ConCreta ceramiche artigianali Roma`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1325px` container bounds (`gap: 12px`, padding `15px`) with `cubic-bezier(.5856,.0703,.4143,.9297)` easing and Swiper Touch Carousel Engine.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=8147px` / doc `9047px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1325px` (measured widest bounded `<section>` landmark width on `1440px` desktop).
- **Canvas Lateral Padding & Spacing**: `15px` lateral canvas padding with `12px` grid gap.
- **Border Radius Scale**: `4px`, `3px`, `50%`, `0.25rem`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1325px`, `gap: 12px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `15px` horizontal padding.
- **Extracted CSS Media Queries**: `@media only screen and (min-width:768px)`, `@media only screen and (min-width:1168px)`, `@media screen and (prefers-reduced-motion:reduce)`, `@media (max-width:600px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#2d0d01` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#c0d2cc` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#2f2f2f` | `.wc-block-components-notice-ban... { background-color: #2f2f2f }` |
| **Interactive Accent / Highlight** | `#e24a4a` | `.rc-button-red { background: #e24a4a }` |
| **Secondary / Muted Copy** | `#777777` | `.recaptchaJavascriptChallengeQr... { color: #777777 }` |
| **Structural Hairline Border** | `#c0d2cc` | `var(--cmplz_banner_border_color)` in `:root` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |
| **Variable Token (`--wp-editor-canvas-background`)** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Variable Token (`--woocommerce`)** | `#720eec` | `var(--woocommerce)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--drawer-width` | `480px` | Layout / Spatial Grid Token |
| `--neg-drawer-width` | `calc(var(--drawer-width) * -1)` | Layout / Spatial Grid Token |
| `--woocommerce` | `#720eec` | Color / Atmospheric Token |
| `--border-radius` | `10px` | Elevation / Border Token |
| `--border-radius-md` | `20px` | Elevation / Border Token |
| `--padding-top-hero` | `102px` | Layout / Spatial Grid Token |
| `--padding-top-hero-home` | `380px` | Layout / Spatial Grid Token |
| `--cmplz_banner_width` | `526px` | Layout / Spatial Grid Token |
| `--cmplz_banner_background_color` | `#2d0d01` | Canvas / Surface Token |
| `--cmplz_banner_border_color` | `#c0d2cc` | Brand / Palette Token |
| `--cmplz_banner_border_width` | `0px 0px 0px 0px` | Layout / Spatial Grid Token |
| `--cmplz_banner_border_radius` | `12px 12px 12px 12px` | Elevation / Border Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Elgoc`.
- **Primary Body Stack**: `Elgoc`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 171.0px`, `line-height: 1.08`, `font-weight: 700`); rule `h1` (`font-size: 25px`, `line-height: 32px`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 40px`, `line-height: 40px`, `font-weight: 400`); rule `h2` (`font-weight: 400`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 16px`, `font-weight: 400`); CSS variables `--cmplz_category_body_font_size: 12px`; rule `)body` (`font-size: 1rem`, `line-height: 1.5`, `font-weight: 400`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 16px`, `font-weight: 400`); rule `small` (`font-size: 15px`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.5856,.0703,.4143,.9297)`, `cubic-bezier(.795,-.035,0,1)`, `cubic-bezier(.075,.82,.165,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.wc-block-components-button:not(.is-link)`**: `transition: box-shadow .1s linear` extracted from `concretaceramiche-it` stylesheet.
- **Selector `.wc-block-components-drawer__screen-overlay`**: `transition: opacity .3s` extracted from `concretaceramiche-it` stylesheet.
- **Selector `p a:hover`**: `transition: opacity .4s ease` extracted from `concretaceramiche-it` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.5856,.0703,.4143,.9297)`)**: Governs interactive state transitions across `<header.fixed>` and `<section.logo>`.
- **Runtime Interaction Engine**: Integrates Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `9047px`, deepest scrollY reached `8147px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.
- **Route Transition Architecture**: First internal navigation (`/shop/`) measured as `MPA` in `1835ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Concreta Ceramiche Artigianali Fatte a Man │
│ ====================================================================== │
│ [ <header.fixed> (1425x78px)          | h o m e h o m e · c o r s i  ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.home> (w=1425px)                              | │
│ | H1: ConCreta ceramiche artigianali Roma                            | │
│ | Substrate: #2d0d01 | Ink: #c0d2cc | Accent: #e24a4a                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.logo>) max-w: 1325px                       | │
│ | +------------------------------+  +------------------------------+ | │
│ | | La ceramica artigianale pren |  | Oggetti in ceramica nati dal | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.page-template>) — Un luogo dove la terr    | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.page-templat) | https://concretaceramiche.it/        │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 12px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.fixed>          ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.home>) — 390px Vertical Lead                  | │
│ | H1: ConCreta ceramiche artigianali Roma                            | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.logo>) — 1-Col Stack                      | │
│ | [ Item 1: La ceramica artigianale prende forma tra gesti an...   ] | │
│ | [ Item 2: Oggetti in ceramica nati dall’incontro tra tecnic...   ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.page-template>) — 1-Col (Un luogo dove la t)  │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.page-templat) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.fixed> — `concretaceramiche-it`)**:
   - Landmark `<header class="fixed">` (`1425x78px`) hosting `Concreta Ceramiche Artigianali Fatte` navigation (`h o m e h o m e · c o r s i c o r s i · S h o p S h o p · EN · Home`), DOM attributes (`data-burst_id="116"`, `data-burst_type="page"`, `data-visible="xl"`, `data-hidden="xl"`), and stylesheet rule `.wc-block-grid__product-price { display:block }`.
2. **Hero Stage & Focal Lead (<section.home> — `ConCreta ceramiche artigianali Rom`)**:
   - Landmark `<section class="home">` presenting display lead `ConCreta ceramiche artigianali Roma` and copy excerpt *"l a b o r a t o r i o l a b o r a t o r i o"* over `#2d0d01` canvas and `#c0d2cc` ink.
3. **Primary Showcase & Content Grid (<section.logo> — `La ceramica artigianale prende for`)**:
   - Landmark `<section class="logo">` rendering section `La ceramica artigianale prende forma tra gesti an...` with copy *"l a b o r a t o r i o"*, asset references (`Elgoc-Bold.woff2`, `Elgoc-Regular.woff2`, `Inter28pt-Medium.woff2`, `Inter28pt-Regular.woff2`), and grid rule `.wc-block-components-notice-banne... { fill:fff;background-color:2f2f2f;border-radius:50%;flex-grow:0;flex-shri... }`.
4. **Interactive Detail & Feature Matrix (<section.page-template> — `Oggetti in ceramica nati dall’inco`)**:
   - Landmark `<section class="page-template">` framing `Oggetti in ceramica nati dall’incontro tra tecnic...` and `Un luogo dove la terra diventa forma e prende vita` (*"c o s a r e a l i z z i a m o c o s a r e a l i z z i a m o"*) with `#2f2f2f` surface cards, `#e24a4a` accents, and `.wc-block-components-validation-e... { align-items:center;display:flex;gap:2px;line-height:1;margin:0;padding:0 }`.
5. **Colophon & Global Directory Footer (<footer.page-template-page-tpl-home> — `https://concretaceramiche.it/`)**:
   - Landmark `<footer class="page-template-page-tpl-home">` anchoring `Concreta Ceramiche Artigianali F` footer links (`h o m e h o m e · c o r s i c o r s i · S h o p S h o p · EN · Home`), copy *"c o s a r e a l i z z i a m o"*, and `#c0d2cc` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Hero` · sticky/fixed elements: `1`
- **Step 02** (`y=850px`, `10%`): Active landmark `#intro` · sticky/fixed elements: `1`
- **Step 03** (`y=2550px`, `31%`): Active landmark `Section @ 31%` · sticky/fixed elements: `1`
- **Step 04** (`y=3400px`, `42%`): Active landmark `Un luogo dove la terra diventa forma e prende vita` · sticky/fixed elements: `0`
- **Step 05** (`y=5100px`, `63%`): Active landmark `#projects` · sticky/fixed elements: `1`
- **Step 06** (`y=5950px`, `73%`): Active landmark `Scopri la nostra collezione artigianale, unica e...` · sticky/fixed elements: `1`
- **Step 07** (`y=7650px`, `94%`): Active landmark `Entra nel nostro mondo: workshop, eventi e collab...` · sticky/fixed elements: `0`
- **Step 08** (`y=8147px`, `100%`): Active landmark `creta` · sticky/fixed elements: `0`

### Multi-Page Internal Route Map
- **Listing Route (`/shop/`)**: `https://concretaceramiche.it/shop/` — H1: `s h o p`, scrollHeight `1955px`, transition `MPA` (`1835ms`)
- **Detail Route (`/prodotto/vaso-mod/`)**: `https://concretaceramiche.it/prodotto/vaso-mod/` — H1: `s h o p`, scrollHeight `2830px`, transition `direct` (`8708ms`)
- **Detail Route (`/prodotto/vaso-lica-m-in-gres-stampato-in-3d/`)**: `https://concretaceramiche.it/prodotto/vaso-lica-m-in-gres-stampato-in-3d/` — H1: `s h o p`, scrollHeight `2796px`, transition `direct` (`2899ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: concretaceramiche-it (Concreta Ceramiche Artigianali Fatte a Mano)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `concretaceramiche-it` (**Concreta Ceramiche Artigianali Fatte a Mano** — `https://concretaceramiche.it/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#2d0d01` canvas, `#c0d2cc` ink, `#e24a4a` accent).
- **Identity & Domain Context**: Ceramiche artigianali uniche, realizzate a mano nei Castelli Romani. Gres, stampa 3D e tradizione familiare in ogni pezzo. Scopri la coll...
- **Primary Substrate**: `#2d0d01` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#c0d2cc`, **Accent / Highlight**: `#e24a4a`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#2d0d01` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#c0d2cc` primary typography and `#e24a4a` accents.
  - **Grounded Typographic Hierarchy**: Uses `Elgoc` across display (`ConCreta ceramiche artigianali Roma`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1325px` container bounds (`gap: 12px`, padding `15px`) with `cubic-bezier(.5856,.0703,.4143,.9297)` easing and Swiper Touch Carousel Engine.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `concretaceramiche-it` in your global stylesheet:

:root {
  /* Concreta Ceramiche Artigianali Fatte a Mano (concretaceramiche-it) — Live-Grounded CSS Variables */
  --wp-block-synced-color: #7a00df; /* Brand / Palette Token (concretaceramiche-it) */
  --wp-block-synced-color--rgb: 122,0,223; /* Brand / Palette Token (concretaceramiche-it) */
  --wp-bound-block-color: var(--wp-block-synced-color); /* Brand / Palette Token (concretaceramiche-it) */
  --wp-editor-canvas-background: #ddd; /* Canvas / Surface Token (concretaceramiche-it) */
  --drawer-width: 480px; /* Layout / Spatial Grid Token (concretaceramiche-it) */
  --neg-drawer-width: calc(var(--drawer-width) * -1); /* Layout / Spatial Grid Token (concretaceramiche-it) */
  --woocommerce: #720eec; /* Color / Atmospheric Token (concretaceramiche-it) */
  --border-radius: 10px; /* Elevation / Border Token (concretaceramiche-it) */
  --border-radius-md: 20px; /* Elevation / Border Token (concretaceramiche-it) */
  --padding-top-hero: 102px; /* Layout / Spatial Grid Token (concretaceramiche-it) */
  --padding-top-hero-home: 380px; /* Layout / Spatial Grid Token (concretaceramiche-it) */
  --cmplz_banner_width: 526px; /* Layout / Spatial Grid Token (concretaceramiche-it) */
  --cmplz_banner_background_color: #2d0d01; /* Canvas / Surface Token (concretaceramiche-it) */
  --cmplz_banner_border_color: #c0d2cc; /* Brand / Palette Token (concretaceramiche-it) */
  --cmplz_banner_border_width: 0px 0px 0px 0px; /* Layout / Spatial Grid Token (concretaceramiche-it) */
  --cmplz_banner_border_radius: 12px 12px 12px 12px; /* Elevation / Border Token (concretaceramiche-it) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#2d0d01` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#c0d2cc` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#2f2f2f` — grounded in `.wc-block-components-notice-ban... { background-color: #2f2f2f }`
- **Interactive Accent / Highlight**: `#e24a4a` — grounded in `.rc-button-red { background: #e24a4a }`
- **Secondary / Muted Copy**: `#777777` — grounded in `.recaptchaJavascriptChallengeQr... { color: #777777 }`
- **Structural Hairline Border**: `#c0d2cc` — grounded in `var(--cmplz_banner_border_color)` in `:root`
- **Variable Token (`--wp-block-synced-color`)**: `#7a00df` — grounded in `var(--wp-block-synced-color)` in `:root`
- **Variable Token (`--wp-editor-canvas-background`)**: `#dddddd` — grounded in `var(--wp-editor-canvas-background)` in `:root`
- **Variable Token (`--woocommerce`)**: `#720eec` — grounded in `var(--woocommerce)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1325px` (measured widest bounded `<section>` landmark width on `1440px` desktop)
- **Padding & Gutters**: `15px` lateral canvas padding with `12px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1325px`, `gap: 12px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `15px` horizontal padding
- **Media Queries**: `@media only screen and (min-width:768px)`, `@media only screen and (min-width:1168px)`, `@media screen and (prefers-reduced-motion:reduce)`, `@media (max-width:600px)`
- **Corner Radii**: `4px`, `3px`, `50%`, `0.25rem`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Elgoc`
- **Body Font Stack**: `Elgoc`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 171.0px`, `line-height: 1.08`, `font-weight: 700`); rule `h1` (`font-size: 25px`, `line-height: 32px`)
- **H2 Section Rule**: live computed `h2` (`font-size: 40px`, `line-height: 40px`, `font-weight: 400`); rule `h2` (`font-weight: 400`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 16px`, `font-weight: 400`); CSS variables `--cmplz_category_body_font_size: 12px`; rule `)body` (`font-size: 1rem`, `line-height: 1.5`, `font-weight: 400`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 16px`, `font-weight: 400`); rule `small` (`font-size: 15px`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `concretaceramiche-it` (`Concreta Ceramiche Artigianali Fatte a Mano`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.fixed> — `concretaceramiche-it`)**:
   - DOM & Selectors: Landmark `<header class="fixed">` (`1425x78px`) hosting `Concreta Ceramiche Artigianali Fatte` navigation (`h o m e h o m e · c o r s i c o r s i · S h o p S h o p · EN · Home`), DOM attributes (`data-burst_id="116"`, `data-burst_type="page"`, `data-visible="xl"`, `data-hidden="xl"`), and stylesheet rule `.wc-block-grid__product-price { display:block }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.fixed> — concretaceramiche-it)** (`concretaceramiche-it`) adapts across `@media only screen and (min-width:768px)`, `@media only screen and (min-width:1168px)`, `@media screen and (prefers-reduced-motion:reduce)`, `@media (max-width:600px)` with `cubic-bezier(.5856,.0703,.4143,.9297)`, `cubic-bezier(.795,-.035,0,1)`, `cubic-bezier(.075,.82,.165,1)` transitions and links `h o m e h o m e · c o r s i c o r s i · S h o p S h o p · EN · Home`.
2. **Hero Stage & Focal Lead (<section.home> — `ConCreta ceramiche artigianali Rom`)**:
   - DOM & Selectors: Landmark `<section class="home">` presenting display lead `ConCreta ceramiche artigianali Roma` and copy excerpt *"l a b o r a t o r i o l a b o r a t o r i o"* over `#2d0d01` canvas and `#c0d2cc` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#2d0d01` background with `#c0d2cc` headline `ConCreta ceramiche artigianali Roma`.
3. **Primary Showcase & Content Grid (<section.logo> — `La ceramica artigianale prende for`)**:
   - DOM & Selectors: Landmark `<section class="logo">` rendering section `La ceramica artigianale prende forma tra gesti an...` with copy *"l a b o r a t o r i o"*, asset references (`Elgoc-Bold.woff2`, `Elgoc-Regular.woff2`, `Inter28pt-Medium.woff2`, `Inter28pt-Regular.woff2`), and grid rule `.wc-block-components-notice-banne... { fill:fff;background-color:2f2f2f;border-radius:50%;flex-grow:0;flex-shri... }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.logo> — La ceramica artigianale prende for)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1325px`, `gap: 12px`) on desktop and Single-column vertical stack at `390px` viewport width with `15px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.page-template> — `Oggetti in ceramica nati dall’inco`)**:
   - DOM & Selectors: Landmark `<section class="page-template">` framing `Oggetti in ceramica nati dall’incontro tra tecnic...` and `Un luogo dove la terra diventa forma e prende vita` (*"c o s a r e a l i z z i a m o c o s a r e a l i z z i a m o"*) with `#2f2f2f` surface cards, `#e24a4a` accents, and `.wc-block-components-validation-e... { align-items:center;display:flex;gap:2px;line-height:1;margin:0;padding:0 }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.page-template> — Oggetti in ceramica nati dall’inco)** uses `4px`, `3px`, `50%`, `0.25rem` radii, `#e24a4a` highlights, and assets (Elgoc-Bold.woff2, Elgoc-Regular.woff2, Inter28pt-Medium.woff2).
5. **Colophon & Global Directory Footer (<footer.page-template-page-tpl-home> — `https://concretaceramiche.it/`)**:
   - DOM & Selectors: Landmark `<footer class="page-template-page-tpl-home">` anchoring `Concreta Ceramiche Artigianali F` footer links (`h o m e h o m e · c o r s i c o r s i · S h o p S h o p · EN · Home`), copy *"c o s a r e a l i z z i a m o"*, and `#c0d2cc` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.page-template-page-tpl-home> — https://concretaceramiche.it/)** aligns to `1325px` (measured widest bounded `<section>` landmark width on `1440px` desktop) with `15px` lateral canvas padding with `12px` grid gap and attributes (data-burst_id="116", data-burst_type="page", data-visible="xl").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"l a b o r a t o r i o l a b o r a t o r i o"*
- Copy Excerpt 2: *"l a b o r a t o r i o"*
- Copy Excerpt 3: *"c o s a r e a l i z z i a m o c o s a r e a l i z z i a m o"*
- Copy Excerpt 4: *"c o s a r e a l i z z i a m o"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.5856,.0703,.4143,.9297)`, `cubic-bezier(.795,-.035,0,1)`, `cubic-bezier(.075,.82,.165,1)`
- **Extracted Stylesheet Rules (`concretaceramiche-it`)**:
- `.wc-block-grid__product-price { display:block }`
- `.wc-block-components-notice-banne... { fill:fff;background-color:2f2f2f;border-radius:50%;flex-grow:0;flex-shri... }`
- `.wc-block-components-validation-e... { align-items:center;display:flex;gap:2px;line-height:1;margin:0;padding:0 }`
- `.wc-block-components-form { counter-reset:checkout-step }`
- `.wc-block-components-checkout-ste... { position:relative }`
- **Per-Selector Transition Rules**:
- **Selector `.wc-block-components-button:not(.is-link)`**: `transition: box-shadow .1s linear` extracted from `concretaceramiche-it` stylesheet.
- **Selector `.wc-block-components-drawer__screen-overlay`**: `transition: opacity .3s` extracted from `concretaceramiche-it` stylesheet.
- **Selector `p a:hover`**: `transition: opacity .4s ease` extracted from `concretaceramiche-it` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.5856,.0703,.4143,.9297)`)**: Governs interactive state transitions across `<header.fixed>` and `<section.logo>`.
- **Runtime Interaction Engine**: Integrates Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`concretaceramiche-it`)**: Orchestrate `<section.home>` (`ConCreta ceramiche artigianali Roma`, `171.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.5856,.0703,.4143,.9297)` and spring `{ stiffness: 310, damping: 34, mass: 0.9 }`.
- **Scroll & Motion Runtime (`concretaceramiche-it`)**: Implement `native` progression up to `9047px` across `8` chapters via Framer Motion (`motion/react`) + CSS compositor transitions (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`concretaceramiche-it`)**: Hero (0%) -> #intro (10%) -> Section @ 31% (31%) -> Un luogo dove la terra dive... (42%) -> #projects (63%) -> Scopri la nostra collezione... (73%) -> Entra nel nostro mondo: wor... (94%) -> creta (100%).
- **Hover & State Micro-Physics (`concretaceramiche-it`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.home>` and `<section.logo>` with `cubic-bezier(.5856,.0703,.4143,.9297)` and `layoutId` active indicators.
- **Multi-Page Routes (`concretaceramiche-it`)**: Scaffold internal routes `/shop/` (listing, MPA), `/prodotto/vaso-mod/` (detail, direct), `/prodotto/vaso-lica-m-in-gres-stampato-in-3d/` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `concretaceramiche-it`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Hero | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `10%` | #intro | `1` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `2550px` | `31%` | Section @ 31% | `1` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `3400px` | `42%` | Un luogo dove la terra diventa forma e prende... | `0` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `5100px` | `63%` | #projects | `1` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `5950px` | `73%` | Scopri la nostra collezione artigianale, unic... | `1` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `7650px` | `94%` | Entra nel nostro mondo: workshop, eventi e co... | `0` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `8147px` | `100%` | creta | `0` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | La ceramica artigianale prende forma tra... | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `3343px` | `50%` | #projects | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `6687px` | `100%` | SOCIAL | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `listing` | `https://concretaceramiche.it/shop/` | s h o p | `1955px` | `MPA` (`1835ms`) | [subpage-01-shop.webp](assets/subpage-01-shop.webp) |
| `2` | `detail` | `https://concretaceramiche.it/prodotto/vaso-mod/` | s h o p | `2830px` | `direct` (`8708ms`) | [subpage-02-prodotto-vaso-mod.webp](assets/subpage-02-prodotto-vaso-mod.webp) |
| `3` | `detail` | `https://concretaceramiche.it/prodotto/vaso-lica-m-in-gres-stampato-in-3d/` | s h o p | `2796px` | `direct` (`2899ms`) | [subpage-03-prodotto-vaso-lica-m-in-gres-stampat.webp](assets/subpage-03-prodotto-vaso-lica-m-in-gres-stampat.webp) |

