---
title: "UI Prompt Blueprint: almadalabel-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "almadalabel-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 5
subpages_crawled: 3
http_status: 200
archetype: "Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#0077b3` accent)"
---

# UI Design System & Master Generation Blueprint: almadalabel-com

> **ALMADA LABEL - A modern take on a seasonless wardrobe** (https://almadalabel.com/) — Seasonless modern wardrobe staples designed with Scandinavian minimalism, resonating beyond trends. Responsibly crafted from high-quality...

![Desktop Journey Filmstrip (1280x4140)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **ALMADA LABEL - A modern take on a seasonless wardrobe** (`https://almadalabel.com/`). Seasonless modern wardrobe staples designed with Scandinavian minimalism, resonating beyond trends. Responsibly crafted from high-quality...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#0077b3` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `browser-default` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#0077b3` accents.
  - **Grounded Typographic Hierarchy**: Uses `Paragraph Primary Font` across display (`ALMADA`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 16px`, padding `32px`) with `cubic-bezier(0.25,0.1,0.25,1)` easing and Swiper Touch Carousel Engine.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×4140px` (`assets/desktop-journey.webp`, `5` keyframes up to `y=3108px` / doc `4008px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `32px` lateral canvas padding with `16px` grid gap.
- **Border Radius Scale**: `50%`, `4px`, `5px`, `8px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 16px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `32px` horizontal padding.
- **Extracted CSS Media Queries**: `@media screen and (min-width:1025px)`, `@media screen and (min-width:1440px)and (max-width:1440px)`, `@media screen and (min-width:1441px)`, `@media (min-width:1025px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `browser-default` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f3f2f2` | `var(--background_color_2)` in `:root` |
| **Interactive Accent / Highlight** | `#0077b3` | `.country-selector a:hover { color: #0077b3 }` |
| **Secondary / Muted Copy** | `#808080` | live computed `hr` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#a6a6a5` | `var(--button-border)` in `:root` |
| **Variable Token (`--primary_text`)** | `#17140f` | `var(--primary_text)` in `:root` |
| **Variable Token (`--secondary_accent`)** | `#38302e` | `var(--secondary_accent)` in `:root` |
| **Variable Token (`--primary_gray`)** | `#55534e` | `var(--primary_gray)` in `:root` |
| **Variable Token (`--secondary_gray`)** | `#88847c` | `var(--secondary_gray)` in `:root` |
| **Variable Token (`--loader_color`)** | `#1e242a` | `var(--loader_color)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--background_color` | `#ffffff` | Canvas / Surface Token |
| `--background_color_2` | `#f3f2f2` | Canvas / Surface Token |
| `--primary_text` | `#17140f` | Typography Ink Token |
| `--secondary_text` | `#ffffff` | Typography Ink Token |
| `--primary_accent` | `#a6a6a5` | Brand / Palette Token |
| `--secondary_accent` | `#38302e` | Brand / Palette Token |
| `--primary_gray` | `#55534e` | Brand / Palette Token |
| `--secondary_gray` | `#88847c` | Brand / Palette Token |
| `--tertiary_gray` | `#f3f2f2` | Color / Atmospheric Token |
| `--button-bg` | `#a6a6a5` | Canvas / Surface Token |
| `--button-content` | `#ffffff` | Color / Atmospheric Token |
| `--button-border` | `#a6a6a5` | Elevation / Border Token |
| `--body_color` | `#FFF` | Brand / Palette Token |
| `--loader_color` | `#1e242a` | Brand / Palette Token |
| `--submenu-position` | `54px` | Dimension / Scale Token |
| `--header-height` | `54px` | Layout / Spatial Grid Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Paragraph Primary Font`.
- **Primary Body Stack**: `Paragraph Primary Font`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 44px`, `line-height: 1.08`, `font-weight: 400`); rule `h1` (`font-size: 32px`, `line-height: normal`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 18px`, `line-height: 24px`, `font-weight: 400`); rule `h2` (`font-size: .875rem`, `line-height: 1.125rem`, `letter-spacing: 0`, `font-weight: 400`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 20.8px`, `font-weight: 400`); CSS variables `--type_primary_paragraph_font: 'Paragraph Primary Font'`, `--weight_paragraph_font: 400`; rule `)body` (`font-size: .875rem`, `line-height: 1.3`, `letter-spacing: 0`, `font-weight: var(--type_pa...`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 14px`, `line-height: 18.2px`, `font-weight: 400`); CSS variables `--mobile-menu-label-gap: .375rem`.

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.25,0.1,0.25,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.search[aria-hidden=true]`**: `transition: all .5s ease-in` extracted from `almadalabel-com` stylesheet.
- **Selector `.Image--FadeIn`**: `transition: filter .3s .1s,-webkit-filter .3s .1s` extracted from `almadalabel-com` stylesheet.
- **Selector `.localizationOverlay`**: `transition: opacity .3s ease-in-out` extracted from `almadalabel-com` stylesheet.
- **Standard CSS Easing (`cubic-bezier(0.25,0.1,0.25,1)`)**: Default timing curve (no custom `cubic-bezier()` declared in captured CSS).
- **Runtime Interaction Engine**: Integrates Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `4008px`, deepest scrollY reached `3108px` across `5` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.
- **Interactive Control Probe (`carousel_next`)**: Tested `Previous slide` (diff `0.0`).
- **Route Transition Architecture**: First internal navigation (`/blogs/journal`) measured as `direct` in `4206ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — ALMADA LABEL - A modern take on a seasonle │
│ ====================================================================== │
│ [ <header.header-mobile- (1440px)     | Shop · Explore · Journal · S ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <div.header-mobile-group> (w=1425px)                   | │
│ | H1: ALMADA                                                         | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #0077b3                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<div.not_desktop>) max-w: 1440px                    | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Free shipping to Germany on  |  | Shop occasion edit           | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<div.header-mobile-group:n) — Search Wishlist Cart  | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.Svg>        ) | https://almadalabel.com/             │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 16px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.header-mobile-gr) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<div.header-mobile-group) — 390px Vertical Lead        | │
│ | H1: ALMADA                                                         | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<div.not_desktop>) — 1-Col Stack                   | │
│ | [ Item 1: Free shipping to Germany on orders over 300€           ] | │
│ | [ Item 2: Shop occasion edit                                     ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<div.header-mobile-group) — 1-Col (Search Wishlist Ca) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.Svg>        ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.header-mobile-group> — `almadalabel-com`)**:
   - Landmark `<header class="header-mobile-group">` (`1440px`) hosting `ALMADA LABEL - A modern take on a se` navigation (`Shop · Explore · Journal · Search · Wishlist`), DOM attributes (`data-action="toggle-drawer"`, `data-toggle-id="mobile-menu-drawer"`, `data-has-menu`, `data-menu-handle="shop"`), and stylesheet rule `.icon-text-block { display:flex;align-items:center }`.
2. **Hero Stage & Focal Lead (<div.header-mobile-group> — `ALMADA`)**:
   - Landmark `<div class="header-mobile-group not_desktop">` presenting display lead `ALMADA` and copy excerpt *"Free shipping to Germany on orders over 300€"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<div.not_desktop> — `Free shipping to Germany on orders`)**:
   - Landmark `<div class="header-mobile-group not_desktop">` rendering section `Free shipping to Germany on orders over 300€` with copy *"Shop occasion edit"*, asset references (`cdn.shopify.com`, `Henry-Regular.woff2`, `untitled-sans-regular.woff2`, `component-drawer.css`), and grid rule `.adjustment { margin-top:var(--adjustment_m) }`.
4. **Interactive Detail & Feature Matrix (<div.header-mobile-group:nth(2)> — `Shop occasion edit`)**:
   - Landmark `<div class="header-mobile-group not_desktop">` framing `Shop occasion edit` and `Search Wishlist Cart 0` (*"Search Wishlist Cart 0"*) with `#f3f2f2` surface cards, `#0077b3` accents, and `.content-alignment--left { text-align:start;margin-right:auto }`.
5. **Colophon & Global Directory Footer (<footer.Svg> — `https://almadalabel.com/`)**:
   - Landmark `<footer class="Svg">` anchoring `ALMADA LABEL - A modern take on ` footer links (`Shop · Explore · Journal · Search · Wishlist`), copy *"Autumn / Winter 26"*, and `#a6a6a5` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Hero` · sticky/fixed elements: `1`
- **Step 02** (`y=850px`, `27%`): Active landmark `Section @ 27%` · sticky/fixed elements: `0`
- **Step 03** (`y=1700px`, `55%`): Active landmark `Silk, lustrous satin and delicate sheer layers` · sticky/fixed elements: `0`
- **Step 04** (`y=2550px`, `82%`): Active landmark `Section @ 82%` · sticky/fixed elements: `0`
- **Step 05** (`y=3108px`, `100%`): Active landmark `Join our mailing list` · sticky/fixed elements: `0`

### Multi-Page Internal Route Map
- **Detail Route (`/blogs/journal`)**: `https://almadalabel.com/blogs/journal` — H1: `Journal`, scrollHeight `25474px`, transition `direct` (`4206ms`)
- **Detail Route (`/collections/new-arrivals`)**: `https://almadalabel.com/collections/new-arrivals` — H1: `New arrivals`, scrollHeight `11121px`, transition `direct` (`9516ms`)
- **Detail Route (`/collections/coming-soon`)**: `https://almadalabel.com/collections/coming-soon` — H1: `Coming soon`, scrollHeight `2164px`, transition `direct` (`8131ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: almadalabel-com (ALMADA LABEL - A modern take on a seasonless wardrobe)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `almadalabel-com` (**ALMADA LABEL - A modern take on a seasonless wardrobe** — `https://almadalabel.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#0077b3` accent).
- **Identity & Domain Context**: Seasonless modern wardrobe staples designed with Scandinavian minimalism, resonating beyond trends. Responsibly crafted from high-quality...
- **Primary Substrate**: `#ffffff` (live computed `browser-default` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#0077b3`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `browser-default` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#0077b3` accents.
  - **Grounded Typographic Hierarchy**: Uses `Paragraph Primary Font` across display (`ALMADA`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 16px`, padding `32px`) with `cubic-bezier(0.25,0.1,0.25,1)` easing and Swiper Touch Carousel Engine.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `almadalabel-com` in your global stylesheet:

:root {
  /* ALMADA LABEL - A modern take on a seasonless wardrobe (almadalabel-com) — Live-Grounded CSS Variables */
  --background_color: #ffffff; /* Canvas / Surface Token (almadalabel-com) */
  --background_color_2: #f3f2f2; /* Canvas / Surface Token (almadalabel-com) */
  --primary_text: #17140f; /* Typography Ink Token (almadalabel-com) */
  --secondary_text: #ffffff; /* Typography Ink Token (almadalabel-com) */
  --primary_accent: #a6a6a5; /* Brand / Palette Token (almadalabel-com) */
  --secondary_accent: #38302e; /* Brand / Palette Token (almadalabel-com) */
  --primary_gray: #55534e; /* Brand / Palette Token (almadalabel-com) */
  --secondary_gray: #88847c; /* Brand / Palette Token (almadalabel-com) */
  --tertiary_gray: #f3f2f2; /* Color / Atmospheric Token (almadalabel-com) */
  --button-bg: #a6a6a5; /* Canvas / Surface Token (almadalabel-com) */
  --button-content: #ffffff; /* Color / Atmospheric Token (almadalabel-com) */
  --button-border: #a6a6a5; /* Elevation / Border Token (almadalabel-com) */
  --body_color: #FFF; /* Brand / Palette Token (almadalabel-com) */
  --loader_color: #1e242a; /* Brand / Palette Token (almadalabel-com) */
  --submenu-position: 54px; /* Dimension / Scale Token (almadalabel-com) */
  --header-height: 54px; /* Layout / Spatial Grid Token (almadalabel-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `browser-default` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#f3f2f2` — grounded in `var(--background_color_2)` in `:root`
- **Interactive Accent / Highlight**: `#0077b3` — grounded in `.country-selector a:hover { color: #0077b3 }`
- **Secondary / Muted Copy**: `#808080` — grounded in live computed `hr` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#a6a6a5` — grounded in `var(--button-border)` in `:root`
- **Variable Token (`--primary_text`)**: `#17140f` — grounded in `var(--primary_text)` in `:root`
- **Variable Token (`--secondary_accent`)**: `#38302e` — grounded in `var(--secondary_accent)` in `:root`
- **Variable Token (`--primary_gray`)**: `#55534e` — grounded in `var(--primary_gray)` in `:root`
- **Variable Token (`--secondary_gray`)**: `#88847c` — grounded in `var(--secondary_gray)` in `:root`
- **Variable Token (`--loader_color`)**: `#1e242a` — grounded in `var(--loader_color)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×4140px` (multi-frame vertical journey filmstrip (4140px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `32px` lateral canvas padding with `16px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 16px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `32px` horizontal padding
- **Media Queries**: `@media screen and (min-width:1025px)`, `@media screen and (min-width:1440px)and (max-width:1440px)`, `@media screen and (min-width:1441px)`, `@media (min-width:1025px)`
- **Corner Radii**: `50%`, `4px`, `5px`, `8px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Paragraph Primary Font`
- **Body Font Stack**: `Paragraph Primary Font`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 44px`, `line-height: 1.08`, `font-weight: 400`); rule `h1` (`font-size: 32px`, `line-height: normal`)
- **H2 Section Rule**: live computed `h2` (`font-size: 18px`, `line-height: 24px`, `font-weight: 400`); rule `h2` (`font-size: .875rem`, `line-height: 1.125rem`, `letter-spacing: 0`, `font-weight: 400`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 20.8px`, `font-weight: 400`); CSS variables `--type_primary_paragraph_font: 'Paragraph Primary Font'`, `--weight_paragraph_font: 400`; rule `)body` (`font-size: .875rem`, `line-height: 1.3`, `letter-spacing: 0`, `font-weight: var(--type_pa...`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 14px`, `line-height: 18.2px`, `font-weight: 400`); CSS variables `--mobile-menu-label-gap: .375rem`

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `almadalabel-com` (`ALMADA LABEL - A modern take on a seasonless wardrobe`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.header-mobile-group> — `almadalabel-com`)**:
   - DOM & Selectors: Landmark `<header class="header-mobile-group">` (`1440px`) hosting `ALMADA LABEL - A modern take on a se` navigation (`Shop · Explore · Journal · Search · Wishlist`), DOM attributes (`data-action="toggle-drawer"`, `data-toggle-id="mobile-menu-drawer"`, `data-has-menu`, `data-menu-handle="shop"`), and stylesheet rule `.icon-text-block { display:flex;align-items:center }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.header-mobile-group> — almadalabel-com)** (`almadalabel-com`) adapts across `@media screen and (min-width:1025px)`, `@media screen and (min-width:1440px)and (max-width:1440px)`, `@media screen and (min-width:1441px)`, `@media (min-width:1025px)` with `cubic-bezier(0.25,0.1,0.25,1)` transitions and links `Shop · Explore · Journal · Search · Wishlist`.
2. **Hero Stage & Focal Lead (<div.header-mobile-group> — `ALMADA`)**:
   - DOM & Selectors: Landmark `<div class="header-mobile-group not_desktop">` presenting display lead `ALMADA` and copy excerpt *"Free shipping to Germany on orders over 300€"* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×4140px` desktop / `390×2616px` mobile) sets `#ffffff` background with `#000000` headline `ALMADA`.
3. **Primary Showcase & Content Grid (<div.not_desktop> — `Free shipping to Germany on orders`)**:
   - DOM & Selectors: Landmark `<div class="header-mobile-group not_desktop">` rendering section `Free shipping to Germany on orders over 300€` with copy *"Shop occasion edit"*, asset references (`cdn.shopify.com`, `Henry-Regular.woff2`, `untitled-sans-regular.woff2`, `component-drawer.css`), and grid rule `.adjustment { margin-top:var(--adjustment_m) }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<div.not_desktop> — Free shipping to Germany on orders)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 16px`) on desktop and Single-column vertical stack at `390px` viewport width with `32px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<div.header-mobile-group:nth(2)> — `Shop occasion edit`)**:
   - DOM & Selectors: Landmark `<div class="header-mobile-group not_desktop">` framing `Shop occasion edit` and `Search Wishlist Cart 0` (*"Search Wishlist Cart 0"*) with `#f3f2f2` surface cards, `#0077b3` accents, and `.content-alignment--left { text-align:start;margin-right:auto }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<div.header-mobile-group:nth(2)> — Shop occasion edit)** uses `50%`, `4px`, `5px`, `8px` radii, `#0077b3` highlights, and assets (cdn.shopify.com, Henry-Regular.woff2, untitled-sans-regular.woff2).
5. **Colophon & Global Directory Footer (<footer.Svg> — `https://almadalabel.com/`)**:
   - DOM & Selectors: Landmark `<footer class="Svg">` anchoring `ALMADA LABEL - A modern take on ` footer links (`Shop · Explore · Journal · Search · Wishlist`), copy *"Autumn / Winter 26"*, and `#a6a6a5` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.Svg> — https://almadalabel.com/)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `32px` lateral canvas padding with `16px` grid gap and attributes (data-action="toggle-drawer", data-toggle-id="mobile-menu-drawer", data-has-menu).

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Free shipping to Germany on orders over 300€"*
- Copy Excerpt 2: *"Shop occasion edit"*
- Copy Excerpt 3: *"Search Wishlist Cart 0"*
- Copy Excerpt 4: *"Autumn / Winter 26"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.25,0.1,0.25,1)`
- **Extracted Stylesheet Rules (`almadalabel-com`)**:
- `.icon-text-block { display:flex;align-items:center }`
- `.adjustment { margin-top:var(--adjustment_m) }`
- `.content-alignment--left { text-align:start;margin-right:auto }`
- `.content-alignment--right>.Button { margin-left:auto }`
- `.sectionMax_width { max-width:var(--section_max_width);margin:auto }`
- **Per-Selector Transition Rules**:
- **Selector `.search[aria-hidden=true]`**: `transition: all .5s ease-in` extracted from `almadalabel-com` stylesheet.
- **Selector `.Image--FadeIn`**: `transition: filter .3s .1s,-webkit-filter .3s .1s` extracted from `almadalabel-com` stylesheet.
- **Selector `.localizationOverlay`**: `transition: opacity .3s ease-in-out` extracted from `almadalabel-com` stylesheet.
- **Standard CSS Easing (`cubic-bezier(0.25,0.1,0.25,1)`)**: Default timing curve (no custom `cubic-bezier()` declared in captured CSS).
- **Runtime Interaction Engine**: Integrates Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`almadalabel-com`)**: Orchestrate `<div.header-mobile-group>` (`ALMADA`, `44px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.25,0.1,0.25,1)` and spring `{ stiffness: 190, damping: 28, mass: 1.0 }`.
- **Scroll & Motion Runtime (`almadalabel-com`)**: Implement `native` progression up to `4008px` across `5` chapters via Framer Motion (`motion/react`) damped editorial physics (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`almadalabel-com`)**: Hero (0%) -> Section @ 27% (27%) -> Silk, lustrous satin and de... (55%) -> Section @ 82% (82%) -> Join our mailing list (100%).
- **Hover & State Micro-Physics (`almadalabel-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<div.header-mobile-group>` and `<div.not_desktop>` with `cubic-bezier(0.25,0.1,0.25,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`almadalabel-com`)**: Scaffold internal routes `/blogs/journal` (detail, direct), `/collections/new-arrivals` (detail, direct), `/collections/coming-soon` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `almadalabel-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Hero | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `27%` | Section @ 27% | `0` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `55%` | Silk, lustrous satin and delicate sheer layers | `0` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2550px` | `82%` | Section @ 82% | `0` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `3108px` | `100%` | Join our mailing list | `0` | [desktop-step-05.webp](assets/desktop-step-05.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Hero | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `1134px` | `50%` | Silk, lustrous satin and delicate sheer l... | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `2269px` | `100%` | Join our mailing list | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://almadalabel.com/blogs/journal` | Journal | `25474px` | `direct` (`4206ms`) | [subpage-01-blogs-journal.webp](assets/subpage-01-blogs-journal.webp) |
| `2` | `detail` | `https://almadalabel.com/collections/new-arrivals` | New arrivals | `11121px` | `direct` (`9516ms`) | [subpage-02-collections-new-arrivals.webp](assets/subpage-02-collections-new-arrivals.webp) |
| `3` | `detail` | `https://almadalabel.com/collections/coming-soon` | Coming soon | `2164px` | `direct` (`8131ms`) | [subpage-03-collections-coming-soon.webp](assets/subpage-03-collections-coming-soon.webp) |

