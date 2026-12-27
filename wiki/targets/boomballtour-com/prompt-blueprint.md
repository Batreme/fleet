---
title: "UI Prompt Blueprint: boomballtour-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "boomballtour-com"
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
archetype: "Light-Substrate Editorial & Modular Grid System (`#f4eddf` canvas, `#000000` ink, `#ff1e96` accent)"
---

# UI Design System & Master Generation Blueprint: boomballtour-com

> **Boom Ball Baseball · The Ultimate Family Sports Experience** (https://boomballtour.com/) — Discover Boom Ball — the interactive, family-friendly baseball show packed with energy, music, and nonstop fun for all ages.

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Boom Ball Baseball · The Ultimate Family Sports Experience** (`https://boomballtour.com/`). Discover Boom Ball — the interactive, family-friendly baseball show packed with energy, music, and nonstop fun for all ages.
- **Final Redirected URL**: [https://boomball.com/](https://boomball.com/)
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#f4eddf` canvas, `#000000` ink, `#ff1e96` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f4eddf` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#ff1e96` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Groundout` for display copy (`Bigger Than Baseball`) with `Inter-400`.
  - **Calibrated Spatial Grid & Motion**: Combines `1320px` container bounds (`gap: 16px`, padding `40px`) with `cubic-bezier(0.22,1,0.36,1)` easing and GSAP Timeline & ScrollTrigger.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=5409px` / doc `6339px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1320px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `40px` lateral canvas padding with `16px` grid gap.
- **Border Radius Scale**: `4px`, `8px`, `10px`, `50%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1320px`, `gap: 16px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `40px` horizontal padding.
- **Extracted CSS Media Queries**: `@media screen and (min-width:673px)`, `@media screen and (min-width:1040px)`, `@media screen and (min-width:1110px)`, `@media screen and (min-width:1218px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f4eddf` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f3ebdc` | `var(--bb-color-paper)` in `:root` |
| **Interactive Accent / Highlight** | `#ff1e96` | live computed `button` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#43433d` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#b8b3a8` | `var(--bb-color-divider)` in `:root` |
| **Variable Token (`--bb-color-blue`)** | `#1f335e` | `var(--bb-color-blue)` in `:root` |
| **Variable Token (`--bb-color-gold`)** | `#c2a155` | `var(--bb-color-gold)` in `:root` |
| **Variable Token (`--bb-color-white`)** | `#ffffff` | `var(--bb-color-white)` in `:root` |
| **Variable Token (`--bb-color-slate`)** | `#79859f` | `var(--bb-color-slate)` in `:root` |
| **Variable Token (`--bb-color-inactive`)** | `#f894c5` | `var(--bb-color-inactive)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--bb-color-pink` | `#ff1e96` | Typography Ink Token |
| `--bb-color-blue` | `#1f335e` | Brand / Palette Token |
| `--bb-color-gold` | `#c2a155` | Brand / Palette Token |
| `--bb-color-ink` | `#43433d` | Typography Ink Token |
| `--bb-color-paper` | `#f3ebdc` | Canvas / Surface Token |
| `--bb-color-white` | `#ffffff` | Canvas / Surface Token |
| `--bb-color-slate` | `#79859f` | Brand / Palette Token |
| `--bb-color-frame` | `rgb(255 255 255 / 35%)` | Brand / Palette Token |
| `--bb-color-divider` | `#B8B3A8` | Brand / Palette Token |
| `--bb-color-inactive` | `#f894c5` | Brand / Palette Token |
| `--bb-font-body` | `"Inter-400", Arial, Helvetica, sans-serif` | Typography / Scale Token |
| `--bb-font-body-medium` | `"Inter-500", Arial, Helvetica, sans-serif` | Typography / Scale Token |
| `--bb-font-heading` | `"Hamburg-700", Arial, Helvetica, sans-serif` | Typography Ink Token |
| `--bb-font-display` | `"Groundout", Georgia, serif` | Typography / Scale Token |
| `--bb-font-script` | `"Brooklyn-700", Georgia, serif` | Typography / Scale Token |
| `--bb-font-mono` | `"Roboto-600", "Courier New", monospace` | Typography / Scale Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Groundout`.
- **Primary Body Stack**: `Inter-400`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 96px`, `line-height: 76.8px`, `font-weight: 500`); CSS variables `--bb-font-display: "Groundout", Georgia, serif`, `--bbc-font-display: var(--bb-font-display, Georgia, serif)`; rule `h1` (`font-size: calc(1.375rem + 1.5vw)`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 239.04px`, `line-height: 191.232px`, `font-weight: 400`, `letter-spacing: -3px`); rule `h2` (`font-size: calc(1.325rem + .9vw)`).
- **Body Copy**: live computed `body` (`font-size: 18px`, `line-height: 23.4px`, `font-weight: 400`); CSS variables `--bb-font-body: "Inter-400", Arial, Helvetica, sans-serif`, `--bb-font-body-medium: "Inter-500", Arial, Helvetica, sans-serif`, `--bbc-font-body: var(--bb-font-body, Arial, Helvetica, sans-serif)`; rule `)body` (`font-size: var(--bs-body-font-size)`, `line-height: var(--bs-body-line-he...`, `font-weight: var(--bs-body...`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 18px`, `line-height: 23.4px`, `font-weight: 400`); CSS variables `--bb-font-mono: "Roboto-600", "Courier New", monospace`, `--bbc-font-label: var(--bb-font-heading, Arial, Helvetica, sans-serif)`, `--wpforms-field-size-sublabel-spacing: 5px`; rule `small` (`font-size: .875em`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.22,1,0.36,1)`, `cubic-bezier(.215,.61,.355,1)`, `cubic-bezier(.22,1,.36,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.form-floating>label`**: `transition: opacity .1s ease-in-out,transform .1s ease-in-out` extracted from `boomballtour-com` stylesheet.
- **Selector `.fade`**: `transition: opacity .15s linear` extracted from `boomballtour-com` stylesheet.
- **Selector `.collapsing`**: `transition: height .35s ease` extracted from `boomballtour-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.22,1,0.36,1)`)**: Governs interactive state transitions across `<nav.footer-nav>` and `<section.bb-feature>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `6339px`, deepest scrollY reached `5409px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `GSAP/ScrollTrigger`.
- **Route Transition Architecture**: First internal navigation (`/shop/`) measured as `direct` in `1985ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Boom Ball Baseball · The Ultimate Family S │
│ ====================================================================== │
│ [ <nav.footer-nav> (273x144px)        | What’s Boom Ball · Teams · A ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.hero-banner> (w=1440px)                       | │
│ | H1: Bigger Than Baseball                                           | │
│ | Substrate: #f4eddf | Ink: #000000 | Accent: #ff1e96                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.bb-feature>) max-w: 1320px                 | │
│ | +------------------------------+  +------------------------------+ | │
│ | | See The Great Bambino take t |  | EVERY INNING BRINGS          | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<article.bb-feature__item>) — Boom Ball is baseball | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.site-footer>) | https://boomballtour.com/            │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 16px)       │
│ ====================================================================== │
│ [ HEADER BAR (<nav.footer-nav>        ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.hero-banner>) — 390px Vertical Lead           | │
│ | H1: Bigger Than Baseball                                           | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.bb-feature>) — 1-Col Stack                | │
│ | [ Item 1: See The Great Bambino take the field and re-crea       ] | │
│ | [ Item 2: EVERY INNING BRINGS                                    ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<article.bb-feature__ite) — 1-Col (Boom Ball is baseb) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.site-footer>) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<nav.footer-nav> — `boomballtour-com`)**:
   - Landmark `<nav class="footer-nav">` (`273x144px`) hosting `Boom Ball Baseball · The Ultimate Fa` navigation (`What’s Boom Ball · Teams · About · Tickets · Merch`), DOM attributes (`data-bs-dismiss="offcanvas"`, `data-name="045bc917-cd9c-447e-83..."`, `data-bs-toggle="offcanvas"`, `data-bs-target="#offcanvasMenu"`), and stylesheet rule `.twentyfourteen .tfwc { padding:12px 10px 0;max-width:474px;margin:0 auto }`.
2. **Hero Stage & Focal Lead (<section.hero-banner> — `Bigger Than Baseball`)**:
   - Landmark `<section class="hero-banner">` presenting display lead `Bigger Than Baseball` and copy excerpt *"See The Great Bambino take the field and re-create his legendary "* over `#f4eddf` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.bb-feature> — `See The Great Bambino take the fie`)**:
   - Landmark `<section class="bb-feature is-enhanced">` rendering section `See The Great Bambino take the field and re-crea` with copy *"EVERY INNING BRINGS"*, asset references (`site.webmanifest`, `hero-thumbnail-loading2.jpg`, `vz-71d7f9cc-3ce.b-cdn.net`, `embed`), and grid rule `.full-width .twentyfourteen .tfwc { margin-right:auto }`.
4. **Interactive Detail & Feature Matrix (<article.bb-feature__item> — `EVERY INNING BRINGS`)**:
   - Landmark `<article class="bb-feature__item reveal-slide">` framing `EVERY INNING BRINGS` and `Boom Ball is baseball reimagined for families—a ` (*"Boom Ball is baseball reimagined for families—a fast-paced, high-"*) with `#f3ebdc` surface cards, `#ff1e96` accents, and `.twentyfifteen .t15wc .page-title { margin-left:0 }`.
5. **Colophon & Global Directory Footer (<footer.site-footer> — `https://boomballtour.com/`)**:
   - Landmark `<footer class="site-footer">` anchoring `Boom Ball Baseball · The Ultimat` footer links (`What’s Boom Ball · Teams · About · Tickets · Merch`), copy *"Babe Ruth Hologram"*, and `#b8b3a8` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Bigger Than Baseball` · sticky/fixed elements: `1`
- **Step 02** (`y=850px`, `16%`): Active landmark `BABE RUTH HOLOGRAM` · sticky/fixed elements: `1`
- **Step 03** (`y=1700px`, `31%`): Active landmark `WHAT the FANS ARE SAYING` · sticky/fixed elements: `1`
- **Step 04** (`y=2550px`, `47%`): Active landmark `MEET THE TEAMS` · sticky/fixed elements: `1`
- **Step 05** (`y=3400px`, `63%`): Active landmark `THE FUN STARTS BEFORE the FIRST PITCH` · sticky/fixed elements: `2`
- **Step 06** (`y=4250px`, `79%`): Active landmark `THE FUN STARTS BEFORE the FIRST PITCH` · sticky/fixed elements: `2`
- **Step 07** (`y=5100px`, `94%`): Active landmark `LIVE MUSIC AND DANCING` · sticky/fixed elements: `2`
- **Step 08** (`y=5409px`, `100%`): Active landmark `JOIN THE LOTTERY FOR A CHANCE TO SEE BOOM BALL IN...` · sticky/fixed elements: `2`

### Multi-Page Internal Route Map
- **Listing Route (`/shop/`)**: `https://boomball.com/shop/` — H1: `GEAR UP FOR the SHOW`, scrollHeight `4604px`, transition `direct` (`1985ms`)
- **Other Route (`/what-is-boom-ball/`)**: `https://boomball.com/what-is-boom-ball/` — H1: `A NEW CHAPTER in SPORTS ENTERTAINMENT`, scrollHeight `7003px`, transition `direct` (`1015ms`)
- **Other Route (`/teams/`)**: `https://boomball.com/teams/` — H1: `TWO TEAMS BUILT FOR the SPOTLIGHT`, scrollHeight `4603px`, transition `direct` (`657ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: boomballtour-com (Boom Ball Baseball · The Ultimate Family Sports Experience)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `boomballtour-com` (**Boom Ball Baseball · The Ultimate Family Sports Experience** — `https://boomballtour.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#f4eddf` canvas, `#000000` ink, `#ff1e96` accent).
- **Identity & Domain Context**: Discover Boom Ball — the interactive, family-friendly baseball show packed with energy, music, and nonstop fun for all ages.
- **Primary Substrate**: `#f4eddf` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#ff1e96`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f4eddf` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#ff1e96` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Groundout` for display copy (`Bigger Than Baseball`) with `Inter-400`.
  - **Calibrated Spatial Grid & Motion**: Combines `1320px` container bounds (`gap: 16px`, padding `40px`) with `cubic-bezier(0.22,1,0.36,1)` easing and GSAP Timeline & ScrollTrigger.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `boomballtour-com` in your global stylesheet:

:root {
  /* Boom Ball Baseball · The Ultimate Family Sports Experience (boomballtour-com) — Live-Grounded CSS Variables */
  --bb-color-pink: #ff1e96; /* Typography Ink Token (boomballtour-com) */
  --bb-color-blue: #1f335e; /* Brand / Palette Token (boomballtour-com) */
  --bb-color-gold: #c2a155; /* Brand / Palette Token (boomballtour-com) */
  --bb-color-ink: #43433d; /* Typography Ink Token (boomballtour-com) */
  --bb-color-paper: #f3ebdc; /* Canvas / Surface Token (boomballtour-com) */
  --bb-color-white: #ffffff; /* Canvas / Surface Token (boomballtour-com) */
  --bb-color-slate: #79859f; /* Brand / Palette Token (boomballtour-com) */
  --bb-color-frame: rgb(255 255 255 / 35%); /* Brand / Palette Token (boomballtour-com) */
  --bb-color-divider: #B8B3A8; /* Brand / Palette Token (boomballtour-com) */
  --bb-color-inactive: #f894c5; /* Brand / Palette Token (boomballtour-com) */
  --bb-font-body: "Inter-400", Arial, Helvetica, sans-serif; /* Typography / Scale Token (boomballtour-com) */
  --bb-font-body-medium: "Inter-500", Arial, Helvetica, sans-serif; /* Typography / Scale Token (boomballtour-com) */
  --bb-font-heading: "Hamburg-700", Arial, Helvetica, sans-serif; /* Typography Ink Token (boomballtour-com) */
  --bb-font-display: "Groundout", Georgia, serif; /* Typography / Scale Token (boomballtour-com) */
  --bb-font-script: "Brooklyn-700", Georgia, serif; /* Typography / Scale Token (boomballtour-com) */
  --bb-font-mono: "Roboto-600", "Courier New", monospace; /* Typography / Scale Token (boomballtour-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#f4eddf` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#f3ebdc` — grounded in `var(--bb-color-paper)` in `:root`
- **Interactive Accent / Highlight**: `#ff1e96` — grounded in live computed `button` `color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#43433d` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#b8b3a8` — grounded in `var(--bb-color-divider)` in `:root`
- **Variable Token (`--bb-color-blue`)**: `#1f335e` — grounded in `var(--bb-color-blue)` in `:root`
- **Variable Token (`--bb-color-gold`)**: `#c2a155` — grounded in `var(--bb-color-gold)` in `:root`
- **Variable Token (`--bb-color-white`)**: `#ffffff` — grounded in `var(--bb-color-white)` in `:root`
- **Variable Token (`--bb-color-slate`)**: `#79859f` — grounded in `var(--bb-color-slate)` in `:root`
- **Variable Token (`--bb-color-inactive`)**: `#f894c5` — grounded in `var(--bb-color-inactive)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1320px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `40px` lateral canvas padding with `16px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1320px`, `gap: 16px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `40px` horizontal padding
- **Media Queries**: `@media screen and (min-width:673px)`, `@media screen and (min-width:1040px)`, `@media screen and (min-width:1110px)`, `@media screen and (min-width:1218px)`
- **Corner Radii**: `4px`, `8px`, `10px`, `50%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Groundout`
- **Body Font Stack**: `Inter-400`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 96px`, `line-height: 76.8px`, `font-weight: 500`); CSS variables `--bb-font-display: "Groundout", Georgia, serif`, `--bbc-font-display: var(--bb-font-display, Georgia, serif)`; rule `h1` (`font-size: calc(1.375rem + 1.5vw)`)
- **H2 Section Rule**: live computed `h2` (`font-size: 239.04px`, `line-height: 191.232px`, `font-weight: 400`, `letter-spacing: -3px`); rule `h2` (`font-size: calc(1.325rem + .9vw)`)
- **Body Copy Rule**: live computed `body` (`font-size: 18px`, `line-height: 23.4px`, `font-weight: 400`); CSS variables `--bb-font-body: "Inter-400", Arial, Helvetica, sans-serif`, `--bb-font-body-medium: "Inter-500", Arial, Helvetica, sans-serif`, `--bbc-font-body: var(--bb-font-body, Arial, Helvetica, sans-serif)`; rule `)body` (`font-size: var(--bs-body-font-size)`, `line-height: var(--bs-body-line-he...`, `font-weight: var(--bs-body...`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 18px`, `line-height: 23.4px`, `font-weight: 400`); CSS variables `--bb-font-mono: "Roboto-600", "Courier New", monospace`, `--bbc-font-label: var(--bb-font-heading, Arial, Helvetica, sans-serif)`, `--wpforms-field-size-sublabel-spacing: 5px`; rule `small` (`font-size: .875em`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `boomballtour-com` (`Boom Ball Baseball · The Ultimate Family Sports Experience`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<nav.footer-nav> — `boomballtour-com`)**:
   - DOM & Selectors: Landmark `<nav class="footer-nav">` (`273x144px`) hosting `Boom Ball Baseball · The Ultimate Fa` navigation (`What’s Boom Ball · Teams · About · Tickets · Merch`), DOM attributes (`data-bs-dismiss="offcanvas"`, `data-name="045bc917-cd9c-447e-83..."`, `data-bs-toggle="offcanvas"`, `data-bs-target="#offcanvasMenu"`), and stylesheet rule `.twentyfourteen .tfwc { padding:12px 10px 0;max-width:474px;margin:0 auto }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<nav.footer-nav> — boomballtour-com)** (`boomballtour-com`) adapts across `@media screen and (min-width:673px)`, `@media screen and (min-width:1040px)`, `@media screen and (min-width:1110px)`, `@media screen and (min-width:1218px)` with `cubic-bezier(0.22,1,0.36,1)`, `cubic-bezier(.215,.61,.355,1)`, `cubic-bezier(.22,1,.36,1)` transitions and links `What’s Boom Ball · Teams · About · Tickets · Merch`.
2. **Hero Stage & Focal Lead (<section.hero-banner> — `Bigger Than Baseball`)**:
   - DOM & Selectors: Landmark `<section class="hero-banner">` presenting display lead `Bigger Than Baseball` and copy excerpt *"See The Great Bambino take the field and re-create his legendary "* over `#f4eddf` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#f4eddf` background with `#000000` headline `Bigger Than Baseball`.
3. **Primary Showcase & Content Grid (<section.bb-feature> — `See The Great Bambino take the fie`)**:
   - DOM & Selectors: Landmark `<section class="bb-feature is-enhanced">` rendering section `See The Great Bambino take the field and re-crea` with copy *"EVERY INNING BRINGS"*, asset references (`site.webmanifest`, `hero-thumbnail-loading2.jpg`, `vz-71d7f9cc-3ce.b-cdn.net`, `embed`), and grid rule `.full-width .twentyfourteen .tfwc { margin-right:auto }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.bb-feature> — See The Great Bambino take the fie)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1320px`, `gap: 16px`) on desktop and Single-column vertical stack at `390px` viewport width with `40px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<article.bb-feature__item> — `EVERY INNING BRINGS`)**:
   - DOM & Selectors: Landmark `<article class="bb-feature__item reveal-slide">` framing `EVERY INNING BRINGS` and `Boom Ball is baseball reimagined for families—a ` (*"Boom Ball is baseball reimagined for families—a fast-paced, high-"*) with `#f3ebdc` surface cards, `#ff1e96` accents, and `.twentyfifteen .t15wc .page-title { margin-left:0 }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<article.bb-feature__item> — EVERY INNING BRINGS)** uses `4px`, `8px`, `10px`, `50%` radii, `#ff1e96` highlights, and assets (site.webmanifest, hero-thumbnail-loading2.jpg, vz-71d7f9cc-3ce.b-cdn.net).
5. **Colophon & Global Directory Footer (<footer.site-footer> — `https://boomballtour.com/`)**:
   - DOM & Selectors: Landmark `<footer class="site-footer">` anchoring `Boom Ball Baseball · The Ultimat` footer links (`What’s Boom Ball · Teams · About · Tickets · Merch`), copy *"Babe Ruth Hologram"*, and `#b8b3a8` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.site-footer> — https://boomballtour.com/)** aligns to `1320px` (non-`@media` desktop container stylesheet rule) with `40px` lateral canvas padding with `16px` grid gap and attributes (data-bs-dismiss="offcanvas", data-name="045bc917-cd9c-447e-83...", data-bs-toggle="offcanvas").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"See The Great Bambino take the field and re-create his legendary Called Shot momen..."*
- Copy Excerpt 2: *"EVERY INNING BRINGS"*
- Copy Excerpt 3: *"Boom Ball is baseball reimagined for families—a fast-paced, high-energy show packe..."*
- Copy Excerpt 4: *"Babe Ruth Hologram"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.22,1,0.36,1)`, `cubic-bezier(.215,.61,.355,1)`, `cubic-bezier(.22,1,.36,1)`
- **Extracted Stylesheet Rules (`boomballtour-com`)**:
- `.twentyfourteen .tfwc { padding:12px 10px 0;max-width:474px;margin:0 auto }`
- `.full-width .twentyfourteen .tfwc { margin-right:auto }`
- `.twentyfifteen .t15wc .page-title { margin-left:0 }`
- `.twentysixteen .site-main { margin-right:7.6923%;margin-left:7.6923% }`
- `.no-sidebar .twentysixteen .site-... { margin-right:15%;margin-left:15% }`
- **Per-Selector Transition Rules**:
- **Selector `.form-floating>label`**: `transition: opacity .1s ease-in-out,transform .1s ease-in-out` extracted from `boomballtour-com` stylesheet.
- **Selector `.fade`**: `transition: opacity .15s linear` extracted from `boomballtour-com` stylesheet.
- **Selector `.collapsing`**: `transition: height .35s ease` extracted from `boomballtour-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.22,1,0.36,1)`)**: Governs interactive state transitions across `<nav.footer-nav>` and `<section.bb-feature>`.
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`boomballtour-com`)**: Orchestrate `<section.hero-banner>` (`Bigger Than Baseball`, `96.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.22,1,0.36,1)` and spring `{ stiffness: 260, damping: 26, mass: 0.85 }`.
- **Scroll & Motion Runtime (`boomballtour-com`)**: Implement `native` progression up to `6339px` across `8` chapters via GSAP + ScrollTrigger paired with Framer Motion (`motion/react`) UI states (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`boomballtour-com`)**: Bigger Than Baseball (0%) -> BABE RUTH HOLOGRAM (16%) -> WHAT the FANS ARE SAYING (31%) -> MEET THE TEAMS (47%) -> THE FUN STARTS BEFORE the F... (63%) -> THE FUN STARTS BEFORE the F... (79%) -> LIVE MUSIC AND DANCING (94%) -> JOIN THE LOTTERY FOR A CHAN... (100%).
- **Hover & State Micro-Physics (`boomballtour-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.hero-banner>` and `<section.bb-feature>` with `cubic-bezier(0.22,1,0.36,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`boomballtour-com`)**: Scaffold internal routes `/shop/` (listing, direct), `/what-is-boom-ball/` (other, direct), `/teams/` (other, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `boomballtour-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Bigger Than Baseball | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `16%` | BABE RUTH HOLOGRAM | `1` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `31%` | WHAT the FANS ARE SAYING | `1` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2550px` | `47%` | MEET THE TEAMS | `1` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `3400px` | `63%` | THE FUN STARTS BEFORE the FIRST PITCH | `2` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `4250px` | `79%` | THE FUN STARTS BEFORE the FIRST PITCH | `2` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `5100px` | `94%` | LIVE MUSIC AND DANCING | `2` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `5409px` | `100%` | JOIN THE LOTTERY FOR A CHANCE TO SEE BOOM BAL... | `2` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Bigger Than Baseball | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `2938px` | `50%` | MEET THE TEAMS | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `5876px` | `100%` | Footer | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `listing` | `https://boomball.com/shop/` | GEAR UP FOR the SHOW | `4604px` | `direct` (`1985ms`) | [subpage-01-shop.webp](assets/subpage-01-shop.webp) |
| `2` | `other` | `https://boomball.com/what-is-boom-ball/` | A NEW CHAPTER in SPORTS ENTERTAINMENT | `7003px` | `direct` (`1015ms`) | [subpage-02-what-is-boom-ball.webp](assets/subpage-02-what-is-boom-ball.webp) |
| `3` | `other` | `https://boomball.com/teams/` | TWO TEAMS BUILT FOR the SPOTLIGHT | `4603px` | `direct` (`657ms`) | [subpage-03-teams.webp](assets/subpage-03-teams.webp) |

