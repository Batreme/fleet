---
title: "UI Prompt Blueprint: jonmccormack-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "jonmccormack-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 8
subpages_crawled: 3
http_status: 200
capture_quality_note: "mobile hero step-01 frame low-signal/fade-in (std=0.0)"
archetype: "Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#e1002d` accent)"
---

# UI Design System & Master Generation Blueprint: jonmccormack-com

> **Patterns - Jon McCormack** (https://jonmccormack.com/) — Explore the intriguing repeating patterns in nature that captivate the eye and remind us of the awe and beauty in the world.

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x1744)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Patterns - Jon McCormack** (`https://jonmccormack.com/`). Explore the intriguing repeating patterns in nature that captivate the eye and remind us of the awe and beauty in the world.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Capture Quality Note**: mobile hero step-01 frame low-signal/fade-in (std=0.0)
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#e1002d` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#e1002d` accents.
  - **Grounded Typographic Hierarchy**: Uses `Aeonik Pro` across display (`A e r i a l P a t t e r n s`) and body copy, paired with `Fira Code` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 19.2px`, padding `0.875rem`) with `cubic-bezier(0.22,1,0.36,1)` easing and GSAP Timeline & ScrollTrigger.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=0px` / doc `900px`), Mobile `390×1744px` (`assets/mobile-journey.webp`, `2` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` viewport stage).
- **Canvas Lateral Padding & Spacing**: `0.875rem` lateral canvas padding with `19.2px` grid gap.
- **Border Radius Scale**: `50%`, `5px`, `8px`, `28px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 19.2px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `0.875rem` horizontal padding.
- **Extracted CSS Media Queries**: `@media only screen and (max-width: 781px)`, `@media (min-width: 769px)`, `@media only screen and (max-width: 768px)`, `@media only screen and (min-width: 769px) and (max-width: 1200px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Interactive Accent / Highlight** | `#e1002d` | `.ytp-settings-button.ytp-hdr-qu... { background-color: #e1002d }` |
| **Secondary / Muted Copy** | `#111111` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#e2e2e2` | `.iv-card-image { border-bottom: #e2e2e2 }` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--jm-shell-header` | `10vh` | Layout / Spatial Grid Token |
| `--jm-shell-content` | `80vh` | Dimension / Scale Token |
| `--jm-shell-footer` | `8vh` | Dimension / Scale Token |
| `--gf-field-gap` | `1.5rem` | Layout / Spatial Grid Token |
| `--gf-input-padding` | `0.875rem 1rem` | Layout / Spatial Grid Token |
| `--gf-border-width` | `1px` | Layout / Spatial Grid Token |
| `--td176b92ada598f8f` | `initial` | Design System Custom Token |
| `--td851cd75a8793667` | `initial` | Design System Custom Token |
| `--tc58f4bf5a9869b3e` | `initial` | Design System Custom Token |
| `--t3a480c2f814ef19c` | `initial` | Design System Custom Token |
| `--t77e217518bcd986b` | `initial` | Design System Custom Token |
| `--tc5e0863356bf5767` | `initial` | Design System Custom Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Aeonik Pro`.
- **Primary Body Stack**: `Aeonik Pro`.
- **Technical / Metadata Stack**: `Fira Code`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 31.7px`, `line-height: 1.08`, `font-weight: 400`); rule `)h1` (`font-size: var(--wp--preset--font-size--...`).
- **Section Heading (`H2`)**: live computed `h3 (primary section heading)` (`font-size: 31.68px`, `line-height: 34.848px`, `font-weight: 400`); rule `h2` (`font-size: 13px`, `line-height: 15px`, `font-weight: 500`).
- **Body Copy**: live computed `body` (`font-size: 18.4064px`, `line-height: 27.6096px`, `font-weight: 300`); rule `p` (`line-height: 18px`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 20.304px`, `line-height: 30.456px`, `font-weight: 300`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.22,1,0.36,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.html5-video-player a`**: `transition: color .1s cubic-bezier(0.22,1,0.36,1)` extracted from `jonmccormack-com` stylesheet.
- **Selector `.ytp-timely-actions-overlay`**: `transition: opacity .25s cubic-bezier(0.22,1,0.36,1)` extracted from `jonmccormack-com` stylesheet.
- **Selector `.ytp-replay-button`**: `transition: opacity .1s cubic-bezier(0.22,1,0.36,1)` extracted from `jonmccormack-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.22,1,0.36,1)`)**: Governs interactive state transitions across `<header.wp-block-template-part>` and `<article.jm-patterns-landing__item:nth(2)>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `GSAP/ScrollTrigger`.
- **Hover Physics (`primary_cta` · `Jon McCormack`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Hover Physics (`first_card` · `Patterns in Plants`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Route Transition Architecture**: First internal navigation (`/news/`) measured as `direct` in `967ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Patterns - Jon McCormack                   │
│ ====================================================================== │
│ [ <header.wp-block-templ (1440x87px)  | Patterns · News · TEDx · Boo ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <article.jm-patterns-landing__item> (w=1440px)         | │
│ | H1: A e r i a l P a t t e r n s                                    | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #e1002d                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<article.jm-patterns-landi) max-w: 1440px           | │
│ | +------------------------------+  +------------------------------+ | │
│ | | T i n y P a t t e r n s      |  | P o l a r P a t t e r n s    | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<article.jm-patterns-landi) — S m a l l P a t t e r | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.wp-block-tem) | https://jonmccormack.com/            │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 19.2px)     │
│ ====================================================================== │
│ [ HEADER BAR (<header.wp-block-templat) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<article.jm-patterns-lan) — 390px Vertical Lead        | │
│ | H1: A e r i a l P a t t e r n s                                    | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<article.jm-patterns-l) — 1-Col Stack              | │
│ | [ Item 1: T i n y P a t t e r n s                                ] | │
│ | [ Item 2: P o l a r P a t t e r n s                              ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<article.jm-patterns-lan) — 1-Col (S m a l l P a t t ) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.wp-block-tem) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.wp-block-template-part> — `jonmccormack-com`)**:
   - Landmark `<header class="wp-block-template-part">` (`1440x87px`) hosting `Patterns - Jon McCormack` navigation (`Patterns · News · TEDx · Book · Bio`), DOM attributes (`data-wp-interactive="core/navigation"`, `data-wp-context="("overlayOpenedBy":("..."`, `data-wp-on--click="actions.openMenuOnClick"`, `data-wp-on--keydown="actions.handleMenuKey..."`), and stylesheet rule `html.jm-splash-viewed .jm-splash { display: none !important; }`.
2. **Hero Stage & Focal Lead (<article.jm-patterns-landing__item> — `A e r i a l P a t t e r n s`)**:
   - Landmark `<article class="jm-patterns-landing__item">` presenting display lead `A e r i a l P a t t e r n s` and copy excerpt *"Explore the intriguing repeating patterns in nature that captivat"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<article.jm-patterns-landing__item:nth(2)> — `T i n y P a t t e r n s`)**:
   - Landmark `<article class="jm-patterns-landing__item">` rendering section `T i n y P a t t e r n s` with copy *"A e r i a l P a t t e r n s"*, asset references (`cdnjs.cloudflare.com`, `www.googletagmanager.com`, `embed`, `splash.css`), and grid rule `.wp-block-site-title a { letter-spacing: 0; font-size: clamp(1.95rem, 1.6vw, 2.8rem); }`.
4. **Interactive Detail & Feature Matrix (<article.jm-patterns-landing__item:nth(3)> — `P o l a r P a t t e r n s`)**:
   - Landmark `<article class="jm-patterns-landing__item">` framing `P o l a r P a t t e r n s` and `S m a l l P a t t e r n s` (*"T i n y P a t t e r n s"*) with `#dddddd` surface cards, `#e1002d` accents, and `.site-wrapper--default { display: flex; flex-direction: column; width: 100%; min-height: 100svh; }`.
5. **Colophon & Global Directory Footer (<footer.wp-block-template-part> — `https://jonmccormack.com/`)**:
   - Landmark `<footer class="wp-block-template-part">` anchoring `Patterns - Jon McCormack` footer links (`Patterns · News · TEDx · Book · Bio`), copy *"P o l a r P a t t e r n s"*, and `#e2e2e2` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Hero` · sticky/fixed elements: `3`
- **Step 02** (`y=0px`, `8%`): Active landmark `Hero` · sticky/fixed elements: `3`
- **Step 03** (`y=0px`, `17%`): Active landmark `Hero` · sticky/fixed elements: `3`
- **Step 04** (`y=0px`, `25%`): Active landmark `Hero` · sticky/fixed elements: `3`
- **Step 05** (`y=0px`, `33%`): Active landmark `Hero` · sticky/fixed elements: `3`
- **Step 06** (`y=0px`, `42%`): Active landmark `Hero` · sticky/fixed elements: `3`
- **Step 07** (`y=0px`, `50%`): Active landmark `Hero` · sticky/fixed elements: `3`
- **Step 08** (`y=0px`, `58%`): Active landmark `Hero` · sticky/fixed elements: `3`

### Multi-Page Internal Route Map
- **Listing Route (`/news/`)**: `https://jonmccormack.com/news/` — H1: `News`, scrollHeight `1671px`, transition `direct` (`967ms`)
- **Other Route (`/tedx/`)**: `https://jonmccormack.com/tedx/` — H1: `TEDx Berkeley`, scrollHeight `1292px`, transition `direct` (`479ms`)
- **Other Route (`/book/`)**: `https://jonmccormack.com/book/` — H1: `Book`, scrollHeight `2220px`, transition `direct` (`581ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: jonmccormack-com (Patterns - Jon McCormack)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `jonmccormack-com` (**Patterns - Jon McCormack** — `https://jonmccormack.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#e1002d` accent).
- **Identity & Domain Context**: Explore the intriguing repeating patterns in nature that captivate the eye and remind us of the awe and beauty in the world.
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#e1002d`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#e1002d` accents.
  - **Grounded Typographic Hierarchy**: Uses `Aeonik Pro` across display (`A e r i a l P a t t e r n s`) and body copy, paired with `Fira Code` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 19.2px`, padding `0.875rem`) with `cubic-bezier(0.22,1,0.36,1)` easing and GSAP Timeline & ScrollTrigger.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `jonmccormack-com` in your global stylesheet:

:root {
  /* Patterns - Jon McCormack (jonmccormack-com) — Live-Grounded CSS Variables */
  --wp-block-synced-color: #7a00df; /* Brand / Palette Token (jonmccormack-com) */
  --wp-block-synced-color--rgb: 122,0,223; /* Brand / Palette Token (jonmccormack-com) */
  --wp-bound-block-color: var(--wp-block-synced-color); /* Brand / Palette Token (jonmccormack-com) */
  --wp-editor-canvas-background: #ddd; /* Canvas / Surface Token (jonmccormack-com) */
  --jm-shell-header: 10vh; /* Layout / Spatial Grid Token (jonmccormack-com) */
  --jm-shell-content: 80vh; /* Dimension / Scale Token (jonmccormack-com) */
  --jm-shell-footer: 8vh; /* Dimension / Scale Token (jonmccormack-com) */
  --gf-field-gap: 1.5rem; /* Layout / Spatial Grid Token (jonmccormack-com) */
  --gf-input-padding: 0.875rem 1rem; /* Layout / Spatial Grid Token (jonmccormack-com) */
  --gf-border-width: 1px; /* Layout / Spatial Grid Token (jonmccormack-com) */
  --td176b92ada598f8f: initial; /* Design System Custom Token (jonmccormack-com) */
  --td851cd75a8793667: initial; /* Design System Custom Token (jonmccormack-com) */
  --tc58f4bf5a9869b3e: initial; /* Design System Custom Token (jonmccormack-com) */
  --t3a480c2f814ef19c: initial; /* Design System Custom Token (jonmccormack-com) */
  --t77e217518bcd986b: initial; /* Design System Custom Token (jonmccormack-com) */
  --tc5e0863356bf5767: initial; /* Design System Custom Token (jonmccormack-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#dddddd` — grounded in `var(--wp-editor-canvas-background)` in `:root`
- **Interactive Accent / Highlight**: `#e1002d` — grounded in `.ytp-settings-button.ytp-hdr-qu... { background-color: #e1002d }`
- **Secondary / Muted Copy**: `#111111` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#e2e2e2` — grounded in `.iv-card-image { border-bottom: #e2e2e2 }`
- **Variable Token (`--wp-block-synced-color`)**: `#7a00df` — grounded in `var(--wp-block-synced-color)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×1744px` (full-page live capture (1744px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` viewport stage)
- **Padding & Gutters**: `0.875rem` lateral canvas padding with `19.2px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 19.2px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `0.875rem` horizontal padding
- **Media Queries**: `@media only screen and (max-width: 781px)`, `@media (min-width: 769px)`, `@media only screen and (max-width: 768px)`, `@media only screen and (min-width: 769px) and (max-width: 1200px)`
- **Corner Radii**: `50%`, `5px`, `8px`, `28px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Aeonik Pro`
- **Body Font Stack**: `Aeonik Pro`
- **Monospace / Technical Font Stack**: `Fira Code`
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 31.7px`, `line-height: 1.08`, `font-weight: 400`); rule `)h1` (`font-size: var(--wp--preset--font-size--...`)
- **H2 Section Rule**: live computed `h3 (primary section heading)` (`font-size: 31.68px`, `line-height: 34.848px`, `font-weight: 400`); rule `h2` (`font-size: 13px`, `line-height: 15px`, `font-weight: 500`)
- **Body Copy Rule**: live computed `body` (`font-size: 18.4064px`, `line-height: 27.6096px`, `font-weight: 300`); rule `p` (`line-height: 18px`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 20.304px`, `line-height: 30.456px`, `font-weight: 300`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `jonmccormack-com` (`Patterns - Jon McCormack`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.wp-block-template-part> — `jonmccormack-com`)**:
   - DOM & Selectors: Landmark `<header class="wp-block-template-part">` (`1440x87px`) hosting `Patterns - Jon McCormack` navigation (`Patterns · News · TEDx · Book · Bio`), DOM attributes (`data-wp-interactive="core/navigation"`, `data-wp-context="("overlayOpenedBy":("..."`, `data-wp-on--click="actions.openMenuOnClick"`, `data-wp-on--keydown="actions.handleMenuKey..."`), and stylesheet rule `html.jm-splash-viewed .jm-splash { display: none !important; }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.wp-block-template-part> — jonmccormack-com)** (`jonmccormack-com`) adapts across `@media only screen and (max-width: 781px)`, `@media (min-width: 769px)`, `@media only screen and (max-width: 768px)`, `@media only screen and (min-width: 769px) and (max-width: 1200px)` with `cubic-bezier(0.22,1,0.36,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)` transitions and links `Patterns · News · TEDx · Book · Bio`.
2. **Hero Stage & Focal Lead (<article.jm-patterns-landing__item> — `A e r i a l P a t t e r n s`)**:
   - DOM & Selectors: Landmark `<article class="jm-patterns-landing__item">` presenting display lead `A e r i a l P a t t e r n s` and copy excerpt *"Explore the intriguing repeating patterns in nature that captivat"* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×1744px` mobile) sets `#ffffff` background with `#000000` headline `A e r i a l P a t t e r n s`.
3. **Primary Showcase & Content Grid (<article.jm-patterns-landing__item:nth(2)> — `T i n y P a t t e r n s`)**:
   - DOM & Selectors: Landmark `<article class="jm-patterns-landing__item">` rendering section `T i n y P a t t e r n s` with copy *"A e r i a l P a t t e r n s"*, asset references (`cdnjs.cloudflare.com`, `www.googletagmanager.com`, `embed`, `splash.css`), and grid rule `.wp-block-site-title a { letter-spacing: 0; font-size: clamp(1.95rem, 1.6vw, 2.8rem); }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<article.jm-patterns-landing__item:nth(2)> — T i n y P a t t e r n s)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 19.2px`) on desktop and Single-column vertical stack at `390px` viewport width with `0.875rem` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<article.jm-patterns-landing__item:nth(3)> — `P o l a r P a t t e r n s`)**:
   - DOM & Selectors: Landmark `<article class="jm-patterns-landing__item">` framing `P o l a r P a t t e r n s` and `S m a l l P a t t e r n s` (*"T i n y P a t t e r n s"*) with `#dddddd` surface cards, `#e1002d` accents, and `.site-wrapper--default { display: flex; flex-direction: column; width: 100%; min-height: 100svh; }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<article.jm-patterns-landing__item:nth(3)> — P o l a r P a t t e r n s)** uses `50%`, `5px`, `8px`, `28px` radii, `#e1002d` highlights, and assets (cdnjs.cloudflare.com, www.googletagmanager.com, embed).
5. **Colophon & Global Directory Footer (<footer.wp-block-template-part> — `https://jonmccormack.com/`)**:
   - DOM & Selectors: Landmark `<footer class="wp-block-template-part">` anchoring `Patterns - Jon McCormack` footer links (`Patterns · News · TEDx · Book · Bio`), copy *"P o l a r P a t t e r n s"*, and `#e2e2e2` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.wp-block-template-part> — https://jonmccormack.com/)** aligns to `1440px` (full-bleed `100%` viewport stage) with `0.875rem` lateral canvas padding with `19.2px` grid gap and attributes (data-wp-interactive="core/navigation", data-wp-context="("overlayOpenedBy":("...", data-wp-on--click="actions.openMenuOnClick").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Lead Copy: *"Explore the intriguing repeating patterns in nature that captivate the eye and remind us of the awe and beauty in the world."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.22,1,0.36,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,1,1)`
- **Extracted Stylesheet Rules (`jonmccormack-com`)**:
- `html.jm-splash-viewed .jm-splash { display: none !important; }`
- `.wp-block-site-title a { letter-spacing: 0; font-size: clamp(1.95rem, 1.6vw, 2.8rem); }`
- `.site-wrapper--default { display: flex; flex-direction: column; width: 100%; min-height: 100svh; }`
- `.header-wrapper { z-index: 9980; background: white; }`
- `footer { background: white; }`
- **Per-Selector Transition Rules**:
- **Selector `.html5-video-player a`**: `transition: color .1s cubic-bezier(0.22,1,0.36,1)` extracted from `jonmccormack-com` stylesheet.
- **Selector `.ytp-timely-actions-overlay`**: `transition: opacity .25s cubic-bezier(0.22,1,0.36,1)` extracted from `jonmccormack-com` stylesheet.
- **Selector `.ytp-replay-button`**: `transition: opacity .1s cubic-bezier(0.22,1,0.36,1)` extracted from `jonmccormack-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.22,1,0.36,1)`)**: Governs interactive state transitions across `<header.wp-block-template-part>` and `<article.jm-patterns-landing__item:nth(2)>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`jonmccormack-com`)**: Orchestrate `<article.jm-patterns-landing__item>` (`A e r i a l P a t t e r n s`, `31.7px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.22,1,0.36,1)` and spring `{ stiffness: 260, damping: 26, mass: 0.85 }`.
- **Scroll & Motion Runtime (`jonmccormack-com`)**: Implement `wheel` progression up to `900px` across `8` chapters via GSAP + ScrollTrigger paired with Framer Motion (`motion/react`) UI states (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`jonmccormack-com`)**: Hero (0%) -> Hero (8%) -> Hero (17%) -> Hero (25%) -> Hero (33%) -> Hero (42%) -> Hero (50%) -> Hero (58%).
- **Hover & State Micro-Physics (`jonmccormack-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<article.jm-patterns-landing__item>` and `<article.jm-patterns-landing__item:nth(2)>` with `cubic-bezier(0.22,1,0.36,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`jonmccormack-com`)**: Scaffold internal routes `/news/` (listing, direct), `/tedx/` (other, direct), `/book/` (other, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `jonmccormack-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Hero | `3` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `0px` | `8%` | Hero | `3` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `0px` | `17%` | Hero | `3` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `0px` | `25%` | Hero | `3` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `0px` | `33%` | Hero | `3` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `0px` | `42%` | Hero | `3` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `0px` | `50%` | Hero | `3` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `0px` | `58%` | Hero | `3` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Aerial Patterns | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `2284px` | `100%` | Familiar Patterns | [mobile-step-02.webp](assets/mobile-step-02.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `listing` | `https://jonmccormack.com/news/` | News | `1671px` | `direct` (`967ms`) | [subpage-01-news.webp](assets/subpage-01-news.webp) |
| `2` | `other` | `https://jonmccormack.com/tedx/` | TEDx Berkeley | `1292px` | `direct` (`479ms`) | [subpage-02-tedx.webp](assets/subpage-02-tedx.webp) |
| `3` | `other` | `https://jonmccormack.com/book/` | Book | `2220px` | `direct` (`581ms`) | [subpage-03-book.webp](assets/subpage-03-book.webp) |

