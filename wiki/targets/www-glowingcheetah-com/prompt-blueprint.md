---
title: "UI Prompt Blueprint: www-glowingcheetah-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "www-glowingcheetah-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 8
subpages_crawled: 0
http_status: 200
archetype: "Light-Substrate Editorial & Modular Grid System (`#131313` canvas, `#ffffff` ink, `#ffff00` accent)"
---

# UI Design System & Master Generation Blueprint: www-glowingcheetah-com

> **Glowing Cheetah Studios · Father & Son Indie Game Studio** (https://www.glowingcheetah.com/) — Glowing Cheetah is a father and son indie studio making games, books and animation. Creators of Pigeon’s Mission, a pixel platformer on S...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Glowing Cheetah Studios · Father & Son Indie Game Studio** (`https://www.glowingcheetah.com/`). Glowing Cheetah is a father and son indie studio making games, books and animation. Creators of Pigeon’s Mission, a pixel platformer on S...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#131313` canvas, `#ffffff` ink, `#ffff00` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#131313` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#ffff00` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Ojuju` for display copy (`WE CRAFT STORIES`) with `Circular Std` and `SF Mono`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 20px 32px`, padding `4px`) with `cubic-bezier(.2,.8,.2,1)` easing.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=7659px` / doc `8559px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `4px` lateral canvas padding with `20px 32px` grid gap.
- **Border Radius Scale**: `2px`, `3px`, `4px`, `50%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 20px 32px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `4px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (max-width:900px)`, `@media (max-width:640px)`, `@media (min-width:641px) and (max-width:900px)`, `@media (max-width:1024px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#131313` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#262626` | calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#ffff00` | `.gc-menu__links a:active .gc-me... { color: yellow }` (`#ffff00`) |
| **Secondary / Muted Copy** | `#fffdb8` | live computed `button` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#2f2f2f` | `var(--line-1)` in `:root` (`rgba(255,255,255,.12)`) |
| **Variable Token (`--night`)** | `#1f1f1f` | `var(--night)` in `:root` |
| **Variable Token (`--night-2`)** | `#2a2a2a` | `var(--night-2)` in `:root` |
| **Variable Token (`--yellow-glow`)** | `#d5b123` | `var(--yellow-glow)` in `:root` |
| **Variable Token (`--yellow-deep`)** | `#b8981c` | `var(--yellow-deep)` in `:root` |
| **Variable Token (`--ember`)** | `#df7042` | `var(--ember)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--night-deep` | `#131313` | Color / Atmospheric Token |
| `--night` | `#1F1F1F` | Color / Atmospheric Token |
| `--night-2` | `#2A2A2A` | Color / Atmospheric Token |
| `--yellow` | `#FFFDB8` | Color / Atmospheric Token |
| `--yellow-glow` | `#D5B123` | Color / Atmospheric Token |
| `--yellow-deep` | `#B8981C` | Color / Atmospheric Token |
| `--ember` | `#DF7042` | Color / Atmospheric Token |
| `--white` | `#FFFFFF` | Canvas / Surface Token |
| `--ink` | `#1F1F1F` | Typography Ink Token |
| `--fg-1` | `#FFFFFF` | Typography Ink Token |
| `--fg-2` | `rgba(255,255,255,.72)` | Typography Ink Token |
| `--fg-3` | `rgba(255,255,255,.48)` | Typography Ink Token |
| `--line-1` | `rgba(255,255,255,.12)` | Color / Atmospheric Token |
| `--line-2` | `rgba(255,255,255,.24)` | Color / Atmospheric Token |
| `--ink-1` | `#1F1F1F` | Typography Ink Token |
| `--ink-2` | `rgba(31,31,31,.72)` | Typography Ink Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Ojuju`.
- **Primary Body Stack**: `Circular Std`.
- **Technical / Metadata Stack**: `SF Mono`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 153px`, `line-height: 137.7px`, `font-weight: 800`, `letter-spacing: 3.06px`); CSS variables `--font-display: "Thanks", Impact, "Arial Narrow", sans-serif`, `--text-display: clamp(56px,6.5vw,96px)`, `--text-h1: 56px`.
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 136.8px`, `line-height: 123.12px`, `font-weight: 800`, `letter-spacing: 1.368px`); CSS variables `--text-h2: 40px`.
- **Body Copy**: live computed `body` (`font-size: 17px`, `line-height: 25.5px`, `font-weight: 400`); CSS variables `--text-body: var(--fg-2)`, `--font-body: "Circular Std", system-ui, sans-serif`, `--leading-body: 1.5`; rule `body` (`font-size: var(--text-body)`, `line-height: var(--leading-body)`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 17px`, `line-height: 25.5px`, `font-weight: 400`); CSS variables `--font-mono: "SF Mono", Menlo, Consolas, monospace`, `--text-small: 14px`, `--text-caption: 12px`.

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.2,.8,.2,1)`, `cubic-bezier(.34,1.56,.64,1)`, `cubic-bezier(.7,0,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.gc-menu__word`**: `transition: color .2s` extracted from `www-glowingcheetah-com` stylesheet.
- **Selector `html.gc-rv [data-rv="img"] img`**: `transition: transform 1.4s cubic-bezier(.2,.8,.2,1)` extracted from `www-glowingcheetah-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.2,.8,.2,1)`)**: Governs interactive state transitions across `<nav.gc-rv>` and `<section.gc-skip>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<section.sc-host>` and `<section.gc-skip>` interactive targets.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `8559px`, deepest scrollY reached `7659px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.
- **Hover Physics (`primary_cta` · `PROJECTS`)**: `color`: `rgb(255, 255, 255)` -> `rgb(213, 177, 35)`; `borderColor`: `rgb(255, 255, 255)` -> `rgb(213, 177, 35)` (`transition-duration: 0.12s`, `timing: cubic-bezier(0.2, 0.8, 0.2, 1)`).
- **Hover Physics (`first_card` · `main section a[href]`)**: `color`: `rgb(255, 255, 255)` -> `rgb(213, 177, 35)`; `borderColor`: `rgb(255, 255, 255)` -> `rgb(213, 177, 35)` (`transition-duration: 0.12s`, `timing: cubic-bezier(0.2, 0.8, 0.2, 1)`).

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Glowing Cheetah Studios · Father & Son Ind │
│ ====================================================================== │
│ [ <nav.gc-rv> (1440x144px)            | Projects · Team · Contact    ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.sc-host> (w=1440px)                           | │
│ | H1: WE CRAFT STORIES                                               | │
│ | Substrate: #131313 | Ink: #ffffff | Accent: #ffff00                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.gc-skip>) max-w: 1440px                    | │
│ | +------------------------------+  +------------------------------+ | │
│ | | We craft stories             |  | An indie studio              | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.gc-sr>) — Pigeon's Mission                 | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.gc-title>   ) | https://www.glowingcheetah.com/      │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 20px 32p)   │
│ ====================================================================== │
│ [ HEADER BAR (<nav.gc-rv>             ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.sc-host>) — 390px Vertical Lead               | │
│ | H1: WE CRAFT STORIES                                               | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.gc-skip>) — 1-Col Stack                   | │
│ | [ Item 1: We craft stories                                       ] | │
│ | [ Item 2: An indie studio                                        ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.gc-sr>) — 1-Col (Pigeon's Mission)          | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.gc-title>   ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<nav.gc-rv> — `www-glowingcheetah-com`)**:
   - Landmark `<nav class="gc-rv">` (`1440x144px`) hosting `Glowing Cheetah Studios · Father & S` navigation (`Projects · Team · Contact`), DOM attributes (`data-sc-name="Root"`, `data-dc-tpl="2"`, `data-dc-tpl="3"`, `data-screen-label="Home"`), and stylesheet rule `.sc-host.sc-has-error { position:relative }`.
2. **Hero Stage & Focal Lead (<section.sc-host> — `WE CRAFT STORIES`)**:
   - Landmark `<section class="sc-host">` presenting display lead `WE CRAFT STORIES` and copy excerpt *"We're a father and son creative studio bringing stories to life t"* over `#131313` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.gc-skip> — `We craft stories`)**:
   - Landmark `<section class="gc-skip">` rendering section `We craft stories` with copy *"We're a father and son creative studio bringing stories to life t"*, asset references (`icon.svg`, `ojuju-latin-1.woff2`, `thanks.woff2`, `circularstd-book.woff2`), and grid rule `a:hover { color:var(--link-hover);text-shadow:var(--glow-sm) }`.
4. **Interactive Detail & Feature Matrix (<section.gc-sr> — `An indie studio`)**:
   - Landmark `<section class="gc-sr">` framing `An indie studio` and `Pigeon's Mission` (*"Fly into a world of excitement as Archie embarks on a mission to "*) with `#262626` surface cards, `#ffff00` accents, and `x-dc { display:none!important }`.
5. **Colophon & Global Directory Footer (<footer.gc-title> — `https://www.glowingcheetah.com/`)**:
   - Landmark `<footer class="gc-title">` anchoring `Glowing Cheetah Studios · Father` footer links (`Projects · Team · Contact`), copy *"A sci-fi epic rooted in Afrofuturism about three interconnec"*, and `#2f2f2f` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `WE CRAFT STORIES` · sticky/fixed elements: `1`
- **Step 02** (`y=850px`, `11%`): Active landmark `AN INDIE STUDIO` · sticky/fixed elements: `0`
- **Step 03** (`y=2550px`, `33%`): Active landmark `#clip` · sticky/fixed elements: `0`
- **Step 04** (`y=3400px`, `44%`): Active landmark `#team` · sticky/fixed elements: `0`
- **Step 05** (`y=5100px`, `67%`): Active landmark `#team` · sticky/fixed elements: `0`
- **Step 06** (`y=5950px`, `78%`): Active landmark `LOGAN SAUNDERS` · sticky/fixed elements: `0`
- **Step 07** (`y=7650px`, `100%`): Active landmark `#contact` · sticky/fixed elements: `0`
- **Step 08** (`y=7659px`, `100%`): Active landmark `WE'D LOVE TO HEAR FROM YOU!` · sticky/fixed elements: `0`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-glowingcheetah-com (Glowing Cheetah Studios · Father & Son Indie Game Studio)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-glowingcheetah-com` (**Glowing Cheetah Studios · Father & Son Indie Game Studio** — `https://www.glowingcheetah.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#131313` canvas, `#ffffff` ink, `#ffff00` accent).
- **Identity & Domain Context**: Glowing Cheetah is a father and son indie studio making games, books and animation. Creators of Pigeon’s Mission, a pixel platformer on S...
- **Primary Substrate**: `#131313` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#ffff00`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#131313` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#ffff00` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Ojuju` for display copy (`WE CRAFT STORIES`) with `Circular Std` and `SF Mono`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 20px 32px`, padding `4px`) with `cubic-bezier(.2,.8,.2,1)` easing.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-glowingcheetah-com` in your global stylesheet:

:root {
  /* Glowing Cheetah Studios · Father & Son Indie Game Studio (www-glowingcheetah-com) — Live-Grounded CSS Variables */
  --night-deep: #131313; /* Color / Atmospheric Token (www-glowingcheetah-com) */
  --night: #1F1F1F; /* Color / Atmospheric Token (www-glowingcheetah-com) */
  --night-2: #2A2A2A; /* Color / Atmospheric Token (www-glowingcheetah-com) */
  --yellow: #FFFDB8; /* Color / Atmospheric Token (www-glowingcheetah-com) */
  --yellow-glow: #D5B123; /* Color / Atmospheric Token (www-glowingcheetah-com) */
  --yellow-deep: #B8981C; /* Color / Atmospheric Token (www-glowingcheetah-com) */
  --ember: #DF7042; /* Color / Atmospheric Token (www-glowingcheetah-com) */
  --white: #FFFFFF; /* Canvas / Surface Token (www-glowingcheetah-com) */
  --ink: #1F1F1F; /* Typography Ink Token (www-glowingcheetah-com) */
  --fg-1: #FFFFFF; /* Typography Ink Token (www-glowingcheetah-com) */
  --fg-2: rgba(255,255,255,.72); /* Typography Ink Token (www-glowingcheetah-com) */
  --fg-3: rgba(255,255,255,.48); /* Typography Ink Token (www-glowingcheetah-com) */
  --line-1: rgba(255,255,255,.12); /* Color / Atmospheric Token (www-glowingcheetah-com) */
  --line-2: rgba(255,255,255,.24); /* Color / Atmospheric Token (www-glowingcheetah-com) */
  --ink-1: #1F1F1F; /* Typography Ink Token (www-glowingcheetah-com) */
  --ink-2: rgba(31,31,31,.72); /* Typography Ink Token (www-glowingcheetah-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#131313` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#262626` — grounded in calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#ffff00` — grounded in `.gc-menu__links a:active .gc-me... { color: yellow }` (`#ffff00`)
- **Secondary / Muted Copy**: `#fffdb8` — grounded in live computed `button` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#2f2f2f` — grounded in `var(--line-1)` in `:root` (`rgba(255,255,255,.12)`)
- **Variable Token (`--night`)**: `#1f1f1f` — grounded in `var(--night)` in `:root`
- **Variable Token (`--night-2`)**: `#2a2a2a` — grounded in `var(--night-2)` in `:root`
- **Variable Token (`--yellow-glow`)**: `#d5b123` — grounded in `var(--yellow-glow)` in `:root`
- **Variable Token (`--yellow-deep`)**: `#b8981c` — grounded in `var(--yellow-deep)` in `:root`
- **Variable Token (`--ember`)**: `#df7042` — grounded in `var(--ember)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `4px` lateral canvas padding with `20px 32px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 20px 32px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `4px` horizontal padding
- **Media Queries**: `@media (max-width:900px)`, `@media (max-width:640px)`, `@media (min-width:641px) and (max-width:900px)`, `@media (max-width:1024px)`
- **Corner Radii**: `2px`, `3px`, `4px`, `50%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Ojuju`
- **Body Font Stack**: `Circular Std`
- **Monospace / Technical Font Stack**: `SF Mono`
- **H1 Display Rule**: live computed `h1` (`font-size: 153px`, `line-height: 137.7px`, `font-weight: 800`, `letter-spacing: 3.06px`); CSS variables `--font-display: "Thanks", Impact, "Arial Narrow", sans-serif`, `--text-display: clamp(56px,6.5vw,96px)`, `--text-h1: 56px`
- **H2 Section Rule**: live computed `h2` (`font-size: 136.8px`, `line-height: 123.12px`, `font-weight: 800`, `letter-spacing: 1.368px`); CSS variables `--text-h2: 40px`
- **Body Copy Rule**: live computed `body` (`font-size: 17px`, `line-height: 25.5px`, `font-weight: 400`); CSS variables `--text-body: var(--fg-2)`, `--font-body: "Circular Std", system-ui, sans-serif`, `--leading-body: 1.5`; rule `body` (`font-size: var(--text-body)`, `line-height: var(--leading-body)`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 17px`, `line-height: 25.5px`, `font-weight: 400`); CSS variables `--font-mono: "SF Mono", Menlo, Consolas, monospace`, `--text-small: 14px`, `--text-caption: 12px`

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-glowingcheetah-com` (`Glowing Cheetah Studios · Father & Son Indie Game Studio`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<nav.gc-rv> — `www-glowingcheetah-com`)**:
   - DOM & Selectors: Landmark `<nav class="gc-rv">` (`1440x144px`) hosting `Glowing Cheetah Studios · Father & S` navigation (`Projects · Team · Contact`), DOM attributes (`data-sc-name="Root"`, `data-dc-tpl="2"`, `data-dc-tpl="3"`, `data-screen-label="Home"`), and stylesheet rule `.sc-host.sc-has-error { position:relative }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<nav.gc-rv> — www-glowingcheetah-com)** (`www-glowingcheetah-com`) adapts across `@media (max-width:900px)`, `@media (max-width:640px)`, `@media (min-width:641px) and (max-width:900px)`, `@media (max-width:1024px)` with `cubic-bezier(.2,.8,.2,1)`, `cubic-bezier(.34,1.56,.64,1)`, `cubic-bezier(.7,0,.2,1)` transitions and links `Projects · Team · Contact`.
2. **Hero Stage & Focal Lead (<section.sc-host> — `WE CRAFT STORIES`)**:
   - DOM & Selectors: Landmark `<section class="sc-host">` presenting display lead `WE CRAFT STORIES` and copy excerpt *"We're a father and son creative studio bringing stories to life t"* over `#131313` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#131313` background with `#ffffff` headline `WE CRAFT STORIES`.
3. **Primary Showcase & Content Grid (<section.gc-skip> — `We craft stories`)**:
   - DOM & Selectors: Landmark `<section class="gc-skip">` rendering section `We craft stories` with copy *"We're a father and son creative studio bringing stories to life t"*, asset references (`icon.svg`, `ojuju-latin-1.woff2`, `thanks.woff2`, `circularstd-book.woff2`), and grid rule `a:hover { color:var(--link-hover);text-shadow:var(--glow-sm) }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.gc-skip> — We craft stories)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 20px 32px`) on desktop and Single-column vertical stack at `390px` viewport width with `4px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.gc-sr> — `An indie studio`)**:
   - DOM & Selectors: Landmark `<section class="gc-sr">` framing `An indie studio` and `Pigeon's Mission` (*"Fly into a world of excitement as Archie embarks on a mission to "*) with `#262626` surface cards, `#ffff00` accents, and `x-dc { display:none!important }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.gc-sr> — An indie studio)** uses `2px`, `3px`, `4px`, `50%` radii, `#ffff00` highlights, and assets (icon.svg, ojuju-latin-1.woff2, thanks.woff2).
5. **Colophon & Global Directory Footer (<footer.gc-title> — `https://www.glowingcheetah.com/`)**:
   - DOM & Selectors: Landmark `<footer class="gc-title">` anchoring `Glowing Cheetah Studios · Father` footer links (`Projects · Team · Contact`), copy *"A sci-fi epic rooted in Afrofuturism about three interconnec"*, and `#2f2f2f` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.gc-title> — https://www.glowingcheetah.com/)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `4px` lateral canvas padding with `20px 32px` grid gap and attributes (data-sc-name="Root", data-dc-tpl="2", data-dc-tpl="3").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"We're a father and son creative studio bringing stories to life through games, boo..."*
- Copy Excerpt 2: *"We're a father and son creative studio bringing stories to life through games , bo..."*
- Copy Excerpt 3: *"Fly into a world of excitement as Archie embarks on a mission to save his family f..."*
- Copy Excerpt 4: *"A sci-fi epic rooted in Afrofuturism about three interconnected individuals workin..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.2,.8,.2,1)`, `cubic-bezier(.34,1.56,.64,1)`, `cubic-bezier(.7,0,.2,1)`
- **Extracted Stylesheet Rules (`www-glowingcheetah-com`)**:
- `.sc-host.sc-has-error { position:relative }`
- `a:hover { color:var(--link-hover);text-shadow:var(--glow-sm) }`
- `x-dc { display:none!important }`
- `body { margin:0;background:var(--night-deep) }`
- `team { padding-bottom:120px!important }`
- **Per-Selector Transition Rules**:
- **Selector `.gc-menu__word`**: `transition: color .2s` extracted from `www-glowingcheetah-com` stylesheet.
- **Selector `html.gc-rv [data-rv="img"] img`**: `transition: transform 1.4s cubic-bezier(.2,.8,.2,1)` extracted from `www-glowingcheetah-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.2,.8,.2,1)`)**: Governs interactive state transitions across `<nav.gc-rv>` and `<section.gc-skip>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<section.sc-host>` and `<section.gc-skip>` interactive targets.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-glowingcheetah-com`)**: Orchestrate `<section.sc-host>` (`WE CRAFT STORIES`, `153.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.2,.8,.2,1)` and spring `{ stiffness: 190, damping: 28, mass: 1.0 }`.
- **Scroll & Motion Runtime (`www-glowingcheetah-com`)**: Implement `native` progression up to `8559px` across `8` chapters via Framer Motion (`motion/react`) damped editorial physics (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-glowingcheetah-com`)**: WE CRAFT STORIES (0%) -> AN INDIE STUDIO (11%) -> #clip (33%) -> #team (44%) -> #team (67%) -> LOGAN SAUNDERS (78%) -> #contact (100%) -> WE'D LOVE TO HEAR FROM YOU! (100%).
- **Hover Micro-Interaction (`www-glowingcheetah-com` · `primary_cta`)**: Animate `color, borderColor` with `0.12s cubic-bezier(0.2, 0.8, 0.2, 1)` (`whileHover` / `whileTap`).
- **Hover Micro-Interaction (`www-glowingcheetah-com` · `first_card`)**: Animate `color, borderColor` with `0.12s cubic-bezier(0.2, 0.8, 0.2, 1)` (`whileHover` / `whileTap`).

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-glowingcheetah-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | WE CRAFT STORIES | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `11%` | AN INDIE STUDIO | `0` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `2550px` | `33%` | #clip | `0` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `3400px` | `44%` | #team | `0` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `5100px` | `67%` | #team | `0` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `5950px` | `78%` | LOGAN SAUNDERS | `0` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `7650px` | `100%` | #contact | `0` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `7659px` | `100%` | WE'D LOVE TO HEAR FROM YOU! | `0` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | WE CRAFT STORIES | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `3177px` | `50%` | BEGINNINGS. | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `6355px` | `100%` | WE'D LOVE TO HEAR FROM YOU! | [mobile-step-03.webp](assets/mobile-step-03.webp) |

