---
title: "UI Prompt Blueprint: performeurope-eu"
date: 2026-12-27
captured_at: 2026-12-27
target: "performeurope-eu"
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
archetype: "High-Contrast Obsidian / Atmospheric Design System (`#000000` canvas, `#ffffff` ink, `#ff00ff` accent)"
---

# UI Design System & Master Generation Blueprint: performeurope-eu

> **Perform Europe - Reimagine International Touring** (https://performeurope.eu/) — Discover Perform Europe: a funding scheme for the European performing arts. Supporting inclusive, diverse and green touring projects via...

![Desktop Journey Filmstrip (1280x4968)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Perform Europe - Reimagine International Touring** (`https://performeurope.eu/`). Discover Perform Europe: a funding scheme for the European performing arts. Supporting inclusive, diverse and green touring projects via...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **High-Contrast Obsidian / Atmospheric Design System (`#000000` canvas, `#ffffff` ink, `#ff00ff` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#ff00ff` accents.
  - **Grounded Typographic Hierarchy**: Uses `Favorit` across display (`Dear performing arts communities acr`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `100vw` container bounds (`gap: 1.5rem`, padding `24px`) with `cubic-bezier(0,0,.2,1)` easing and GSAP Timeline & ScrollTrigger, Swiper Touch Carousel Engine.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×4968px` (`assets/desktop-journey.webp`, `6` keyframes up to `y=3706px` / doc `4606px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `100vw` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `24px` lateral canvas padding with `1.5rem` grid gap.
- **Border Radius Scale**: `16px`, `999px`, `4px`, `8px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 100vw`, `gap: 1.5rem`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `24px` horizontal padding.
- **Extracted CSS Media Queries**: `@media screen and (max-width: 991px)`, `@media screen and (max-width: 767px)`, `@media screen and (max-width: 479px)`, `@media (min-width: 768px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `main` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#0b0b0f` | `var(--sl-a11y-panel-text)` in `:root` |
| **Interactive Accent / Highlight** | `#ff00ff` | `.txt-link--small:hover { color: #ff00ff }` |
| **Secondary / Muted Copy** | `#888888` | `.ytp-ad-overlay-attribution { color: #888888 }` |
| **Structural Hairline Border** | `#3898ec` | `.w-select:focus { border-color: #3898ec }` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |
| **Variable Token (`--wp-editor-canvas-background`)** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Variable Token (`--mint-color`)** | `#cbf2d9` | `var(--mint-color)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--wp--custom--spacing--small` | `max(1.5rem, 2vw)` | Layout / Spatial Grid Token |
| `--wp--custom--spacing--medium` | `clamp(2rem, 8vw, calc(4 * 1.5rem))` | Layout / Spatial Grid Token |
| `--wp--custom--spacing--large` | `clamp(4rem, 10vw, 8rem)` | Layout / Spatial Grid Token |
| `--wp--custom--spacing--outer` | `var(--wp--custom--spacing--small, 1.5rem)` | Layout / Spatial Grid Token |
| `--wp--custom--typography--font-size--huge` | `clamp(2.25rem, 4vw, 2.75rem)` | Typography / Scale Token |
| `--wp--custom--typography--font-size--gigantic` | `clamp(2.75rem, 6vw, 3.25rem)` | Typography / Scale Token |
| `--wp--custom--typography--font-size--colossal` | `clamp(3.25rem, 8vw, 6.25rem)` | Typography / Scale Token |
| `--wp--custom--typography--line-height--tiny` | `1.15` | Typography / Scale Token |
| `--wp--custom--typography--line-height--small` | `1.2` | Typography / Scale Token |
| `--wp--custom--typography--line-height--medium` | `1.4` | Typography / Scale Token |
| `--wp--custom--typography--line-height--normal` | `1.6` | Typography / Scale Token |
| `--mint-color` | `#CBF2D9` | Brand / Palette Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Favorit`.
- **Primary Body Stack**: `Favorit`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 64px`, `line-height: 1.08`, `font-weight: 400`); rule `h1` (`font-size: 2em`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 48px`, `line-height: 48px`, `font-weight: 400`, `letter-spacing: -2.4px`); rule `h2` (`font-size: 32px`, `line-height: 36px`).
- **Body Copy**: live computed `body` (`font-size: 19px`, `line-height: 22.8px`, `font-weight: 400`); rule `p` (`font-size: 1.25rem`, `line-height: 130%`, `letter-spacing: -.05rem`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 19px`, `line-height: 22.8px`, `font-weight: 400`); CSS variables `--wp--custom--spacing--small: max(1.5rem, 2vw)`, `--wp--custom--typography--line-height--small: 1.2`; rule `small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)`, `cubic-bezier(.05,0,0,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.swiper-slide .txt--4rem-slid.txt-up._w-700`**: `transition: all .2s` extracted from `performeurope-eu` stylesheet.
- **Selector `.form__txt-i`**: `transition: all .2s` extracted from `performeurope-eu` stylesheet.
- **Selector `.external-link-wrp`**: `transition: all .2s` extracted from `performeurope-eu` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0,0,.2,1)`)**: Governs interactive state transitions across `<nav.nav__cont>` and `<section.s-card>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger, Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `4606px`, deepest scrollY reached `3706px` across `6` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `GSAP/ScrollTrigger`.
- **Hover Physics (`primary_cta` · `Learn More`)**: Computed transition `0.2s` / `ease` (no static color/transform shift captured at rest).
- **Hover Physics (`first_card` · `Perform Europe’s Open Call is clo...`)**: `transform`: `matrix(1, 0, 0, 1, 0, -...` -> `matrix(1, 0, 0, 1, 0, -...` (`transition-duration: 0s`, `timing: ease`).
- **Route Transition Architecture**: First internal navigation (`/category/events/`) measured as `direct` in `1554ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Perform Europe - Reimagine International T │
│ ====================================================================== │
│ [ <nav.nav__cont> (1440x0px)          | L o g i n · Home · About Us  ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.section-wrp> (w=1440px)                       | │
│ | H1: Dear performing arts communities across Europe… hi!            | │
│ | Substrate: #000000 | Ink: #ffffff | Accent: #ff00ff                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.s-card>) max-w: 100vw                      | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Collaborative                |  | Perform Europe’s Open Call i | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.s-latest>) — Latest news and event         | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | https://performeurope.eu/            │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 1.5rem)     │
│ ====================================================================== │
│ [ HEADER BAR (<nav.nav__cont>         ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.section-wrp>) — 390px Vertical Lead           | │
│ | H1: Dear performing arts communities across Europe… hi!            | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.s-card>) — 1-Col Stack                    | │
│ | [ Item 1: Collaborative                                          ] | │
│ | [ Item 2: Perform Europe’s Open Call is closed. What Happen...   ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.s-latest>) — 1-Col (Latest news and ev)     | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<nav.nav__cont> — `performeurope-eu`)**:
   - Landmark `<nav class="nav__cont">` (`1440x0px`) hosting `Perform Europe - Reimagine Internati` navigation (`L o g i n · Home · About Us · who we are · Timeline`), DOM attributes (`data-speed="1.09"`, `data-lag="0"`, `data-speed="0.95"`, `data-lag="0"`), and stylesheet rule `.select2-container { box-sizing:border-box;display:inline-block;margin:0;position:relative;ve... }`.
2. **Hero Stage & Focal Lead (<section.section-wrp> — `Dear performing arts communities a`)**:
   - Landmark `<section class="section-wrp s-landing-animation">` presenting display lead `Dear performing arts communities across Europe… hi!` and copy excerpt *"Perform Europe is a forward-looking funding scheme for the Europe"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.s-card> — `Collaborative`)**:
   - Landmark `<section class="section-wrp s-card">` rendering section `Collaborative` with copy *"Submissions for the Perform Europe Open Call are now closed. A to"*, asset references (`perform-europe-fav.png`, `cdnjs.cloudflare.com`, `embed`, `password-lost.css`), and grid rule `.select2-container .select2-searc... { float:left }`.
4. **Interactive Detail & Feature Matrix (<section.s-latest> — `Perform Europe’s Open Call is clos`)**:
   - Landmark `<section class="section-wrp s-latest">` framing `Perform Europe’s Open Call is closed. What Happen...` and `Latest news and events` (*"While we await the public announcement of the selected projects f"*) with `#0b0b0f` surface cards, `#ff00ff` accents, and `.select2-results { display:block }`.
5. **Colophon & Global Directory Footer (<footer.footer> — `https://performeurope.eu/`)**:
   - Landmark `<footer class="footer">` anchoring `Perform Europe - Reimagine Inter` footer links (`L o g i n · Home · About Us · who we are · Timeline`), copy *"Perform Europe is co-funded by the European Union and implem"*, and `#3898ec` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Innovative` · sticky/fixed elements: `2`
- **Step 02** (`y=850px`, `23%`): Active landmark `Perform Europe’s Open Call is closed. What Happen...` · sticky/fixed elements: `2`
- **Step 03** (`y=1700px`, `46%`): Active landmark `Section @ 46%` · sticky/fixed elements: `2`
- **Step 04** (`y=2550px`, `69%`): Active landmark `Selected Projects` · sticky/fixed elements: `2`
- **Step 05** (`y=3400px`, `92%`): Active landmark `Consortium partners` · sticky/fixed elements: `2`
- **Step 06** (`y=3706px`, `100%`): Active landmark `Consortium partners` · sticky/fixed elements: `2`

### Multi-Page Internal Route Map
- **Detail Route (`/category/events/`)**: `https://performeurope.eu/category/events/` — H1: `Activities`, scrollHeight `2030px`, transition `direct` (`1554ms`)
- **About Route (`/about-us`)**: `https://performeurope.eu/about-us` — H1: `About Us`, scrollHeight `6336px`, transition `direct` (`1236ms`)
- **Detail Route (`/category/news/`)**: `https://performeurope.eu/category/news/` — H1: `Activities`, scrollHeight `2977px`, transition `direct` (`743ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: performeurope-eu (Perform Europe - Reimagine International Touring)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `performeurope-eu` (**Perform Europe - Reimagine International Touring** — `https://performeurope.eu/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#000000` canvas, `#ffffff` ink, `#ff00ff` accent).
- **Identity & Domain Context**: Discover Perform Europe: a funding scheme for the European performing arts. Supporting inclusive, diverse and green touring projects via...
- **Primary Substrate**: `#000000` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#ff00ff`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#ff00ff` accents.
  - **Grounded Typographic Hierarchy**: Uses `Favorit` across display (`Dear performing arts communities acr`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `100vw` container bounds (`gap: 1.5rem`, padding `24px`) with `cubic-bezier(0,0,.2,1)` easing and GSAP Timeline & ScrollTrigger, Swiper Touch Carousel Engine.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `performeurope-eu` in your global stylesheet:

:root {
  /* Perform Europe - Reimagine International Touring (performeurope-eu) — Live-Grounded CSS Variables */
  --wp-block-synced-color: #7a00df; /* Brand / Palette Token (performeurope-eu) */
  --wp-block-synced-color--rgb: 122,0,223; /* Brand / Palette Token (performeurope-eu) */
  --wp-bound-block-color: var(--wp-block-synced-color); /* Brand / Palette Token (performeurope-eu) */
  --wp-editor-canvas-background: #ddd; /* Canvas / Surface Token (performeurope-eu) */
  --wp--custom--spacing--small: max(1.5rem, 2vw); /* Layout / Spatial Grid Token (performeurope-eu) */
  --wp--custom--spacing--medium: clamp(2rem, 8vw, calc(4 * 1.5rem)); /* Layout / Spatial Grid Token (performeurope-eu) */
  --wp--custom--spacing--large: clamp(4rem, 10vw, 8rem); /* Layout / Spatial Grid Token (performeurope-eu) */
  --wp--custom--spacing--outer: var(--wp--custom--spacing--small, 1.5rem); /* Layout / Spatial Grid Token (performeurope-eu) */
  --wp--custom--typography--font-size--huge: clamp(2.25rem, 4vw, 2.75rem); /* Typography / Scale Token (performeurope-eu) */
  --wp--custom--typography--font-size--gigantic: clamp(2.75rem, 6vw, 3.25rem); /* Typography / Scale Token (performeurope-eu) */
  --wp--custom--typography--font-size--colossal: clamp(3.25rem, 8vw, 6.25rem); /* Typography / Scale Token (performeurope-eu) */
  --wp--custom--typography--line-height--tiny: 1.15; /* Typography / Scale Token (performeurope-eu) */
  --wp--custom--typography--line-height--small: 1.2; /* Typography / Scale Token (performeurope-eu) */
  --wp--custom--typography--line-height--medium: 1.4; /* Typography / Scale Token (performeurope-eu) */
  --wp--custom--typography--line-height--normal: 1.6; /* Typography / Scale Token (performeurope-eu) */
  --mint-color: #CBF2D9; /* Brand / Palette Token (performeurope-eu) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#000000` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `main` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#0b0b0f` — grounded in `var(--sl-a11y-panel-text)` in `:root`
- **Interactive Accent / Highlight**: `#ff00ff` — grounded in `.txt-link--small:hover { color: #ff00ff }`
- **Secondary / Muted Copy**: `#888888` — grounded in `.ytp-ad-overlay-attribution { color: #888888 }`
- **Structural Hairline Border**: `#3898ec` — grounded in `.w-select:focus { border-color: #3898ec }`
- **Variable Token (`--wp-block-synced-color`)**: `#7a00df` — grounded in `var(--wp-block-synced-color)` in `:root`
- **Variable Token (`--wp-editor-canvas-background`)**: `#dddddd` — grounded in `var(--wp-editor-canvas-background)` in `:root`
- **Variable Token (`--mint-color`)**: `#cbf2d9` — grounded in `var(--mint-color)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×4968px` (multi-frame vertical journey filmstrip (4968px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `100vw` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `24px` lateral canvas padding with `1.5rem` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 100vw`, `gap: 1.5rem`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `24px` horizontal padding
- **Media Queries**: `@media screen and (max-width: 991px)`, `@media screen and (max-width: 767px)`, `@media screen and (max-width: 479px)`, `@media (min-width: 768px)`
- **Corner Radii**: `16px`, `999px`, `4px`, `8px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Favorit`
- **Body Font Stack**: `Favorit`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 64px`, `line-height: 1.08`, `font-weight: 400`); rule `h1` (`font-size: 2em`)
- **H2 Section Rule**: live computed `h2` (`font-size: 48px`, `line-height: 48px`, `font-weight: 400`, `letter-spacing: -2.4px`); rule `h2` (`font-size: 32px`, `line-height: 36px`)
- **Body Copy Rule**: live computed `body` (`font-size: 19px`, `line-height: 22.8px`, `font-weight: 400`); rule `p` (`font-size: 1.25rem`, `line-height: 130%`, `letter-spacing: -.05rem`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 19px`, `line-height: 22.8px`, `font-weight: 400`); CSS variables `--wp--custom--spacing--small: max(1.5rem, 2vw)`, `--wp--custom--typography--line-height--small: 1.2`; rule `small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `performeurope-eu` (`Perform Europe - Reimagine International Touring`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<nav.nav__cont> — `performeurope-eu`)**:
   - DOM & Selectors: Landmark `<nav class="nav__cont">` (`1440x0px`) hosting `Perform Europe - Reimagine Internati` navigation (`L o g i n · Home · About Us · who we are · Timeline`), DOM attributes (`data-speed="1.09"`, `data-lag="0"`, `data-speed="0.95"`, `data-lag="0"`), and stylesheet rule `.select2-container { box-sizing:border-box;display:inline-block;margin:0;position:relative;ve... }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<nav.nav__cont> — performeurope-eu)** (`performeurope-eu`) adapts across `@media screen and (max-width: 991px)`, `@media screen and (max-width: 767px)`, `@media screen and (max-width: 479px)`, `@media (min-width: 768px)` with `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)`, `cubic-bezier(.05,0,0,1)` transitions and links `L o g i n · Home · About Us · who we are · Timeline`.
2. **Hero Stage & Focal Lead (<section.section-wrp> — `Dear performing arts communities a`)**:
   - DOM & Selectors: Landmark `<section class="section-wrp s-landing-animation">` presenting display lead `Dear performing arts communities across Europe… hi!` and copy excerpt *"Perform Europe is a forward-looking funding scheme for the Europe"* over `#000000` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×4968px` desktop / `390×2616px` mobile) sets `#000000` background with `#ffffff` headline `Dear performing arts communities across Europe… hi!`.
3. **Primary Showcase & Content Grid (<section.s-card> — `Collaborative`)**:
   - DOM & Selectors: Landmark `<section class="section-wrp s-card">` rendering section `Collaborative` with copy *"Submissions for the Perform Europe Open Call are now closed. A to"*, asset references (`perform-europe-fav.png`, `cdnjs.cloudflare.com`, `embed`, `password-lost.css`), and grid rule `.select2-container .select2-searc... { float:left }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.s-card> — Collaborative)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 100vw`, `gap: 1.5rem`) on desktop and Single-column vertical stack at `390px` viewport width with `24px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.s-latest> — `Perform Europe’s Open Call is clos`)**:
   - DOM & Selectors: Landmark `<section class="section-wrp s-latest">` framing `Perform Europe’s Open Call is closed. What Happen...` and `Latest news and events` (*"While we await the public announcement of the selected projects f"*) with `#0b0b0f` surface cards, `#ff00ff` accents, and `.select2-results { display:block }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.s-latest> — Perform Europe’s Open Call is clos)** uses `16px`, `999px`, `4px`, `8px` radii, `#ff00ff` highlights, and assets (perform-europe-fav.png, cdnjs.cloudflare.com, embed).
5. **Colophon & Global Directory Footer (<footer.footer> — `https://performeurope.eu/`)**:
   - DOM & Selectors: Landmark `<footer class="footer">` anchoring `Perform Europe - Reimagine Inter` footer links (`L o g i n · Home · About Us · who we are · Timeline`), copy *"Perform Europe is co-funded by the European Union and implem"*, and `#3898ec` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.footer> — https://performeurope.eu/)** aligns to `100vw` (non-`@media` desktop container stylesheet rule) with `24px` lateral canvas padding with `1.5rem` grid gap and attributes (data-speed="1.09", data-lag="0", data-speed="0.95").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Perform Europe is a forward-looking funding scheme for the European performing art..."*
- Copy Excerpt 2: *"Submissions for the Perform Europe Open Call are now closed. A total of 685 partne..."*
- Copy Excerpt 3: *"While we await the public announcement of the selected projects from the third Per..."*
- Copy Excerpt 4: *"Perform Europe is co-funded by the European Union and implemented by a consortium..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)`, `cubic-bezier(.05,0,0,1)`
- **Extracted Stylesheet Rules (`performeurope-eu`)**:
- `.select2-container { box-sizing:border-box;display:inline-block;margin:0;position:relative;ve... }`
- `.select2-container .select2-searc... { float:left }`
- `.select2-results { display:block }`
- `.select2-results__option { padding:6px;user-select:none;-webkit-user-select:none }`
- `.select2-search--dropdown { display:block;padding:4px }`
- **Per-Selector Transition Rules**:
- **Selector `.swiper-slide .txt--4rem-slid.txt-up._w-700`**: `transition: all .2s` extracted from `performeurope-eu` stylesheet.
- **Selector `.form__txt-i`**: `transition: all .2s` extracted from `performeurope-eu` stylesheet.
- **Selector `.external-link-wrp`**: `transition: all .2s` extracted from `performeurope-eu` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0,0,.2,1)`)**: Governs interactive state transitions across `<nav.nav__cont>` and `<section.s-card>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger, Swiper Touch Carousel Engine with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`performeurope-eu`)**: Orchestrate `<section.section-wrp>` (`Dear performing arts communities...`, `64.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0,0,.2,1)` and spring `{ stiffness: 260, damping: 26, mass: 0.85 }`.
- **Scroll & Motion Runtime (`performeurope-eu`)**: Implement `native` progression up to `4606px` across `6` chapters via GSAP + ScrollTrigger paired with Framer Motion (`motion/react`) UI states (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`performeurope-eu`)**: Innovative (0%) -> Perform Europe’s Open Call... (23%) -> Section @ 46% (46%) -> Selected Projects (69%) -> Consortium partners (92%) -> Consortium partners (100%).
- **Hover Micro-Interaction (`performeurope-eu` · `first_card`)**: Animate `transform` with `0s ease` (`whileHover` / `whileTap`).
- **Multi-Page Routes (`performeurope-eu`)**: Scaffold internal routes `/category/events/` (detail, direct), `/about-us` (about, direct), `/category/news/` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `performeurope-eu`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Innovative | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `23%` | Perform Europe’s Open Call is closed. What Ha... | `2` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `46%` | Section @ 46% | `2` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2550px` | `69%` | Selected Projects | `2` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `3400px` | `92%` | Consortium partners | `2` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `3706px` | `100%` | Consortium partners | `2` | [desktop-step-06.webp](assets/desktop-step-06.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Perform Europe’s Open Call is closed. Wha... | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `1664px` | `50%` | Selected Projects | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `3328px` | `100%` | Footer | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://performeurope.eu/category/events/` | Activities | `2030px` | `direct` (`1554ms`) | [subpage-01-category-events.webp](assets/subpage-01-category-events.webp) |
| `2` | `about` | `https://performeurope.eu/about-us` | About Us | `6336px` | `direct` (`1236ms`) | [subpage-02-about-us.webp](assets/subpage-02-about-us.webp) |
| `3` | `detail` | `https://performeurope.eu/category/news/` | Activities | `2977px` | `direct` (`743ms`) | [subpage-03-category-news.webp](assets/subpage-03-category-news.webp) |

