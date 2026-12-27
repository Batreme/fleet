---
title: "UI Prompt Blueprint: 100yearsmonet-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "100yearsmonet-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 1
subpages_crawled: 0
http_status: 200
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#fbf3c6`)"
---

# UI Design System & Master Generation Blueprint: 100yearsmonet-com

> **Monet 100 — A century without Claude Monet · 3D gallery** (https://100yearsmonet.com) — A hundred years after Claude Monet’s death: walk on water through his paintings into the room of Water Lilies. An immersive 3D tribute wi...

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Monet 100 — A century without Claude Monet · 3D gallery** (`https://100yearsmonet.com`). A hundred years after Claude Monet’s death: walk on water through his paintings into the room of Water Lilies. An immersive 3D tribute wi...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#fbf3c6`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#fbf3c6` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Manrope` for display copy (`100 years without Monet`) with `Quelia`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 16px`, padding `40px`) with `cubic-bezier(.3,.6,.2,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `18000px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `40px` lateral canvas padding with `16px` grid gap.
- **Border Radius Scale**: `50%`, `2px`, `3px`, `1px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 16px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `40px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (max-width:600px)`, `@media (max-width:760px)`, `@media (prefers-reduced-motion:reduce)`, `@media (max-width:700px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `p` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#141006` | live computed `button` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#fbf3c6` | `.mui .mui-gslot .btn--solid { background: #fbf3c6 }` |
| **Secondary / Muted Copy** | `#e5dce9` | live computed `body` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#8c8c8c` | `.mui .mui-go:active { border-color: #8c8c8c }` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--snd-r` | `var(--mui-gutter,24px)` | Dimension / Scale Token |
| `--snd-b` | `calc(26px + env(safe-area-inset-bottom,0px))` | Dimension / Scale Token |
| `--cat` | `calc(1 - var(--p,0))` | Design System Custom Token |
| `--fs` | `min(52vh,30vw)` | Dimension / Scale Token |
| `--bx` | `50%` | Dimension / Scale Token |
| `--by` | `46%` | Dimension / Scale Token |
| `--ch` | `150px` | Dimension / Scale Token |
| `--100yearsmonet-co-bg` | `#000000` | Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) |
| `--100yearsmonet-co-ink` | `#ffffff` | Primary Typography Ink (computed-derived) |
| `--100yearsmonet-co-surface` | `#141006` | Surface Substrate (computed-derived) |
| `--100yearsmonet-co-accent` | `#fbf3c6` | Interactive Accent (computed-derived) |
| `--100yearsmonet-co-muted` | `#e5dce9` | Secondary Ink (computed-derived) |
| `--100yearsmonet-co-border` | `#8c8c8c` | Structural Border (computed-derived) |
| `--100yearsmonet-co-container` | `1440px` | Container Bound (computed-derived) |
| `--100yearsmonet-co-gap` | `16px` | Grid Gutter (computed-derived) |
| `--100yearsmonet-co-pad` | `40px` | Lateral Padding (computed-derived) |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Manrope`.
- **Primary Body Stack**: `Quelia`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 32px`, `line-height: 49.6px`, `font-weight: 400`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 60.48px`, `line-height: 62.8992px`, `font-weight: 400`); rule `h2` (`letter-spacing: -.01em`).
- **Body Copy**: live computed `body` (`font-size: 12px`, `line-height: normal`, `font-weight: 400`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 11.5px`, `line-height: 17.25px`, `font-weight: 400`); rule `small` (`letter-spacing: .12em`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.3,.6,.2,1)`, `cubic-bezier(.5,0,.2,1)`, `cubic-bezier(.2,.7,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.mui-pre`**: `transition: opacity 1.4s ease .1s,visibility 1.6s` extracted from `100yearsmonet-com` stylesheet.
- **Selector `.mui-hero`**: `transition: opacity .9s ease,transform 1.4s cubic-bezier(.3,.6,.2,1),filter 1s` extracted from `100yearsmonet-com` stylesheet.
- **Selector `.mui .btn`**: `transition: background .25s,color .25s,border-color .25s` extracted from `100yearsmonet-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.3,.6,.2,1)`)**: Governs interactive state transitions across `<header.mui-hud>` and `<article.mui-card>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `18000px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `WebGL/Canvas`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Monet 100 — A century without Claude Monet │
│ ====================================================================== │
│ [ <header.mui-hud> (1360x0px)         | Musée de l’Orangerie · Musée ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.mui-hero> (w=1440px)                          | │
│ | H1: 100 years without Monet                                        | │
│ | Substrate: #000000 | Ink: #ffffff | Accent: #fbf3c6                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<article.mui-card>) max-w: 1440px                   | │
│ | +------------------------------+  +------------------------------+ | │
│ | | 100 Years without Monet      |  | Claude Monet died at Giverny | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<article.mui-card:nth(2)>) — This experience needs  | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.mui>        ) | https://100yearsmonet.com            │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 16px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.mui-hud>        ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.mui-hero>) — 390px Vertical Lead              | │
│ | H1: 100 years without Monet                                        | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<article.mui-card>) — 1-Col Stack                  | │
│ | [ Item 1: 100 Years without Monet                                ] | │
│ | [ Item 2: Claude Monet died at Giverny on 5 December 1926.       ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<article.mui-card:nth(2)) — 1-Col (This experience ne) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.mui>        ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.mui-hud> — `100yearsmonet-com`)**:
   - Landmark `<header class="mui-hud mui-hud--top">` (`1360x0px`) hosting `Monet 100 — A century without Claude` navigation (`Musée de l’Orangerie · Musée d’Orsay · The Met · MFA Boston · Museum Barberini`), DOM attributes (`data-title-stay`, `data-enter="sound"`, `data-v="Dawn"`, `data-card="impression"`), and stylesheet rule `body { margin:0;background:000;color:e5dce9;font:12px Arial,sans-serif }`.
2. **Hero Stage & Focal Lead (<section.mui-hero> — `100 years without Monet`)**:
   - Landmark `<section class="mui-hero">` presenting display lead `100 years without Monet` and copy excerpt *"He died at Giverny on 5 December 1926. A century later, walk on t"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<article.mui-card> — `100 Years without Monet`)**:
   - Landmark `<article class="mui-card">` rendering section `100 Years without Monet` with copy *"Claude Monet died at Giverny on 5 December 1926. A hundred years "*, asset references (`site.webmanifest`, `quelia.woff2`, `manrope.woff2`), and grid rule `journey { height:2000vh;pointer-events:none }`.
4. **Interactive Detail & Feature Matrix (<article.mui-card:nth(2)> — `Claude Monet died at Giverny on 5 `)**:
   - Landmark `<article class="mui-card">` framing `Claude Monet died at Giverny on 5 December 1926.` and `This experience needs JavaScript and WebGL.` (*"This experience needs JavaScript and WebGL."*) with `#141006` surface cards, `#fbf3c6` accents, and `footer { position:fixed;bottom:28px;left:30px;right:30px;display:flex;justify-con... }`.
5. **Colophon & Global Directory Footer (<footer.mui> — `https://100yearsmonet.com`)**:
   - Landmark `<footer class="mui">` anchoring `Monet 100 — A century without Cl` footer links (`Musée de l’Orangerie · Musée d’Orsay · The Met · MFA Boston · Museum Barberini`), copy *"or click & hold anywhere"*, and `#8c8c8c` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `“I perhaps owe having become a painter to flowers.”` · sticky/fixed elements: `7`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: 100yearsmonet-com (Monet 100 — A century without Claude Monet · 3D gallery)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `100yearsmonet-com` (**Monet 100 — A century without Claude Monet · 3D gallery** — `https://100yearsmonet.com`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#fbf3c6`).
- **Identity & Domain Context**: A hundred years after Claude Monet’s death: walk on water through his paintings into the room of Water Lilies. An immersive 3D tribute wi...
- **Primary Substrate**: `#000000` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#fbf3c6`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#fbf3c6` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Manrope` for display copy (`100 years without Monet`) with `Quelia`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 16px`, padding `40px`) with `cubic-bezier(.3,.6,.2,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `100yearsmonet-com` in your global stylesheet:

:root {
  /* Monet 100 — A century without Claude Monet · 3D gallery (100yearsmonet-com) — Live-Grounded CSS Variables */
  --snd-r: var(--mui-gutter,24px); /* Dimension / Scale Token (100yearsmonet-com) */
  --snd-b: calc(26px + env(safe-area-inset-bottom,0px)); /* Dimension / Scale Token (100yearsmonet-com) */
  --cat: calc(1 - var(--p,0)); /* Design System Custom Token (100yearsmonet-com) */
  --fs: min(52vh,30vw); /* Dimension / Scale Token (100yearsmonet-com) */
  --bx: 50%; /* Dimension / Scale Token (100yearsmonet-com) */
  --by: 46%; /* Dimension / Scale Token (100yearsmonet-com) */
  --ch: 150px; /* Dimension / Scale Token (100yearsmonet-com) */
  --100yearsmonet-co-bg: #000000; /* Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) (100yearsmonet-com) */
  --100yearsmonet-co-ink: #ffffff; /* Primary Typography Ink (computed-derived) (100yearsmonet-com) */
  --100yearsmonet-co-surface: #141006; /* Surface Substrate (computed-derived) (100yearsmonet-com) */
  --100yearsmonet-co-accent: #fbf3c6; /* Interactive Accent (computed-derived) (100yearsmonet-com) */
  --100yearsmonet-co-muted: #e5dce9; /* Secondary Ink (computed-derived) (100yearsmonet-com) */
  --100yearsmonet-co-border: #8c8c8c; /* Structural Border (computed-derived) (100yearsmonet-com) */
  --100yearsmonet-co-container: 1440px; /* Container Bound (computed-derived) (100yearsmonet-com) */
  --100yearsmonet-co-gap: 16px; /* Grid Gutter (computed-derived) (100yearsmonet-com) */
  --100yearsmonet-co-pad: 40px; /* Lateral Padding (computed-derived) (100yearsmonet-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#000000` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#141006` — grounded in live computed `button` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#fbf3c6` — grounded in `.mui .mui-gslot .btn--solid { background: #fbf3c6 }`
- **Secondary / Muted Copy**: `#e5dce9` — grounded in live computed `body` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#8c8c8c` — grounded in `.mui .mui-go:active { border-color: #8c8c8c }`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `40px` lateral canvas padding with `16px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 16px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `40px` horizontal padding
- **Media Queries**: `@media (max-width:600px)`, `@media (max-width:760px)`, `@media (prefers-reduced-motion:reduce)`, `@media (max-width:700px)`
- **Corner Radii**: `50%`, `2px`, `3px`, `1px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Manrope`
- **Body Font Stack**: `Quelia`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 32px`, `line-height: 49.6px`, `font-weight: 400`)
- **H2 Section Rule**: live computed `h2` (`font-size: 60.48px`, `line-height: 62.8992px`, `font-weight: 400`); rule `h2` (`letter-spacing: -.01em`)
- **Body Copy Rule**: live computed `body` (`font-size: 12px`, `line-height: normal`, `font-weight: 400`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 11.5px`, `line-height: 17.25px`, `font-weight: 400`); rule `small` (`letter-spacing: .12em`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `100yearsmonet-com` (`Monet 100 — A century without Claude Monet · 3D gallery`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.mui-hud> — `100yearsmonet-com`)**:
   - DOM & Selectors: Landmark `<header class="mui-hud mui-hud--top">` (`1360x0px`) hosting `Monet 100 — A century without Claude` navigation (`Musée de l’Orangerie · Musée d’Orsay · The Met · MFA Boston · Museum Barberini`), DOM attributes (`data-title-stay`, `data-enter="sound"`, `data-v="Dawn"`, `data-card="impression"`), and stylesheet rule `body { margin:0;background:000;color:e5dce9;font:12px Arial,sans-serif }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.mui-hud> — 100yearsmonet-com)** (`100yearsmonet-com`) adapts across `@media (max-width:600px)`, `@media (max-width:760px)`, `@media (prefers-reduced-motion:reduce)`, `@media (max-width:700px)` with `cubic-bezier(.3,.6,.2,1)`, `cubic-bezier(.5,0,.2,1)`, `cubic-bezier(.2,.7,.2,1)` transitions and links `Musée de l’Orangerie · Musée d’Orsay · The Met · MFA Boston · Museum Barberini`.
2. **Hero Stage & Focal Lead (<section.mui-hero> — `100 years without Monet`)**:
   - DOM & Selectors: Landmark `<section class="mui-hero">` presenting display lead `100 years without Monet` and copy excerpt *"He died at Giverny on 5 December 1926. A century later, walk on t"* over `#000000` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×2616px` mobile) sets `#000000` background with `#ffffff` headline `100 years without Monet`.
3. **Primary Showcase & Content Grid (<article.mui-card> — `100 Years without Monet`)**:
   - DOM & Selectors: Landmark `<article class="mui-card">` rendering section `100 Years without Monet` with copy *"Claude Monet died at Giverny on 5 December 1926. A hundred years "*, asset references (`site.webmanifest`, `quelia.woff2`, `manrope.woff2`), and grid rule `journey { height:2000vh;pointer-events:none }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<article.mui-card> — 100 Years without Monet)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 16px`) on desktop and Single-column vertical stack at `390px` viewport width with `40px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<article.mui-card:nth(2)> — `Claude Monet died at Giverny on 5 `)**:
   - DOM & Selectors: Landmark `<article class="mui-card">` framing `Claude Monet died at Giverny on 5 December 1926.` and `This experience needs JavaScript and WebGL.` (*"This experience needs JavaScript and WebGL."*) with `#141006` surface cards, `#fbf3c6` accents, and `footer { position:fixed;bottom:28px;left:30px;right:30px;display:flex;justify-con... }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<article.mui-card:nth(2)> — Claude Monet died at Giverny on 5 )** uses `50%`, `2px`, `3px`, `1px` radii, `#fbf3c6` highlights, and assets (site.webmanifest, quelia.woff2, manrope.woff2).
5. **Colophon & Global Directory Footer (<footer.mui> — `https://100yearsmonet.com`)**:
   - DOM & Selectors: Landmark `<footer class="mui">` anchoring `Monet 100 — A century without Cl` footer links (`Musée de l’Orangerie · Musée d’Orsay · The Met · MFA Boston · Museum Barberini`), copy *"or click & hold anywhere"*, and `#8c8c8c` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.mui> — https://100yearsmonet.com)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `40px` lateral canvas padding with `16px` grid gap and attributes (data-title-stay, data-enter="sound", data-v="Dawn").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"He died at Giverny on 5 December 1926. A century later, walk on the water through..."*
- Copy Excerpt 2: *"Claude Monet died at Giverny on 5 December 1926. A hundred years later, walk on th..."*
- Copy Excerpt 3: *"This experience needs JavaScript and WebGL."*
- Copy Excerpt 4: *"or click & hold anywhere"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.3,.6,.2,1)`, `cubic-bezier(.5,0,.2,1)`, `cubic-bezier(.2,.7,.2,1)`
- **Extracted Stylesheet Rules (`100yearsmonet-com`)**:
- `body { margin:0;background:000;color:e5dce9;font:12px Arial,sans-serif }`
- `journey { height:2000vh;pointer-events:none }`
- `footer { position:fixed;bottom:28px;left:30px;right:30px;display:flex;justify-con... }`
- `caption small { display:block;font:11px Arial;margin-top:9px;letter-spacing:.12em }`
- `button { width:28px;height:32px;border:0;background:transparent;color:777;cursor:... }`
- **Per-Selector Transition Rules**:
- **Selector `.mui-pre`**: `transition: opacity 1.4s ease .1s,visibility 1.6s` extracted from `100yearsmonet-com` stylesheet.
- **Selector `.mui-hero`**: `transition: opacity .9s ease,transform 1.4s cubic-bezier(.3,.6,.2,1),filter 1s` extracted from `100yearsmonet-com` stylesheet.
- **Selector `.mui .btn`**: `transition: background .25s,color .25s,border-color .25s` extracted from `100yearsmonet-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.3,.6,.2,1)`)**: Governs interactive state transitions across `<header.mui-hud>` and `<article.mui-card>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`100yearsmonet-com`)**: Orchestrate `<section.mui-hero>` (`100 years without Monet`, `32.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.3,.6,.2,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`100yearsmonet-com`)**: Implement `wheel` progression up to `18000px` across `1` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`100yearsmonet-com`)**: “I perhaps owe having becom... (0%).
- **Hover & State Micro-Physics (`100yearsmonet-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.mui-hero>` and `<article.mui-card>` with `cubic-bezier(.3,.6,.2,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `100yearsmonet-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | “I perhaps owe having become a painter to flo... | `7` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | “I perhaps owe having become a painter to... | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `0px` | `50%` | “I perhaps owe having become a painter to... | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `0px` | `100%` | “I perhaps owe having become a painter to... | [mobile-step-03.webp](assets/mobile-step-03.webp) |

