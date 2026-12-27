---
title: "UI Prompt Blueprint: bybang-co"
date: 2026-12-27
captured_at: 2026-12-27
target: "bybang-co"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 2
subpages_crawled: 0
http_status: 200
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#946ec4`)"
---

# UI Design System & Master Generation Blueprint: bybang-co

> **Estudio Bang · Architecture, Interiors, Objects & Digital Media** (https://bybang.co/) — Estudio Bang is a Barcelona-based architecture studio working across architecture, interiors, objects and digital media. We create spaces...

![Desktop Journey Filmstrip (1280x1656)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Estudio Bang · Architecture, Interiors, Objects & Digital Media** (`https://bybang.co/`). Estudio Bang is a Barcelona-based architecture studio working across architecture, interiors, objects and digital media. We create spaces...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#946ec4`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#141414` primary typography and `#946ec4` accents.
  - **Grounded Typographic Hierarchy**: Uses `Geist` across display (`estudiobang`) and body copy, paired with `Geist Mono` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 18px`, padding `10px`) with `cubic-bezier(.2,.8,.2,1)` easing and Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×1656px` (`assets/desktop-journey.webp`, `2` keyframes up to `y=25330px` / doc `56160px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `10px` lateral canvas padding with `18px` grid gap.
- **Border Radius Scale**: `999px`, `8px`, `6px`, `50%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 18px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `10px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (max-width:700px)`, `@media (max-width:980px)`, `@media (max-width:1100px)`, `@media (max-width:760px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#141414` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f5f5f2` | `var(--bg)` in `:root` |
| **Interactive Accent / Highlight** | `#946ec4` | `var(--accent)` in `:root` |
| **Secondary / Muted Copy** | `#2e2e2e` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#ececec` | `var(--border)` in `:root` (`rgba(20, 20, 20, .08)`) |
| **Variable Token (`--panel`)** | `#e1e1e1` | `var(--panel)` in `:root` |
| **Variable Token (`--panel-dark`)** | `#d7d7d0` | `var(--panel-dark)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--bg` | `#f5f5f2` | Canvas / Surface Token |
| `--panel` | `#e1e1e1` | Color / Atmospheric Token |
| `--panel-dark` | `#d7d7d0` | Canvas / Surface Token |
| `--text` | `#141414` | Typography Ink Token |
| `--muted` | `rgba(20, 20, 20, .3)` | Color / Atmospheric Token |
| `--border` | `rgba(20, 20, 20, .08)` | Elevation / Border Token |
| `--accent` | `#946ec4` | Brand / Palette Token |
| `--shadow` | `0 24px 80px rgba(11, 12, 11, .12)` | Elevation / Border Token |
| `--mono` | `"Geist Mono", ui-monospace, monospace` | Typography / Scale Token |
| `--sans` | `"Geist", "Helvetica Neue", Arial, sans-serif` | Typography / Scale Token |
| `--stable-viewport-height` | `100vh` | Layout / Spatial Grid Token |
| `--site-bg` | `#ffffff` | Canvas / Surface Token |
| `--site-ink` | `#141414` | Typography Ink Token |
| `--site-muted` | `rgba(20, 20, 20, .3)` | Color / Atmospheric Token |
| `--site-faint` | `rgba(20, 20, 20, .2)` | Color / Atmospheric Token |
| `--site-grid-edge` | `32px` | Layout / Spatial Grid Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Geist`.
- **Primary Body Stack**: `Geist`.
- **Technical / Metadata Stack**: `Geist Mono`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 74px`, `line-height: 76px`, `font-weight: 500`, `letter-spacing: -2.96px`); rule `h1` (`font-size: 32px`, `line-height: .95`, `letter-spacing: -.02em`).
- **Section Heading (`H2`)**: rule `h2` (`font-size: 32px`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 16px`, `line-height: 1.4`, `letter-spacing: -.02em`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); CSS variables `--mono: "Geist Mono", ui-monospace, monospace`; rule `small` (`font-size: 11px`, `line-height: 1`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.2,.8,.2,1)`, `cubic-bezier(.68,-.48,.28,1.48)`, `cubic-bezier(.16,1,.3,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.home-stage`**: `transition: transform .42s cubic-bezier(.2,.8,.2,1),opacity .22s ease` extracted from `bybang-co` stylesheet.
- **Selector `.site-language__option`**: `transition: opacity .24s ease` extracted from `bybang-co` stylesheet.
- **Selector `.clock-label__colon`**: `transition: opacity .18s linear` extracted from `bybang-co` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.2,.8,.2,1)`)**: Governs interactive state transitions across `<header.site-chrome>` and `<main.site-home--ready>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `56160px`, deepest scrollY reached `25330px` across `2` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`, `WebGL/Canvas`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Estudio Bang · Architecture, Interiors, Ob │
│ ====================================================================== │
│ [ <header.site-chrome> (1376x24px)    | Overview · Index · Archive · ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <main.site-home> (w=1440px)                            | │
│ | H1: estudiobang                                                    | │
│ | Substrate: #ffffff | Ink: #141414 | Accent: #946ec4                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<main.site-home--ready>) max-w: 1440px              | │
│ | +------------------------------+  +------------------------------+ | │
│ | | BCN 13 : 59 BUE 09 : 59      |  | Copyright Estudio Bang® 2026 | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<main.site-home:nth(2)>) — Copyright Estudio Ban    | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.bang-mark>  ) | https://bybang.co/                   │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 18px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.site-chrome>    ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<main.site-home>) — 390px Vertical Lead                | │
│ | H1: estudiobang                                                    | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<main.site-home--ready) — 1-Col Stack              | │
│ | [ Item 1: BCN 13 : 59 BUE 09 : 59                                ] | │
│ | [ Item 2: Copyright Estudio Bang® 2026 · Legal & Privacy ·       ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<main.site-home:nth(2)>) — 1-Col (Copyright Estudio )  │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.bang-mark>  ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.site-chrome> — `bybang-co`)**:
   - Landmark `<header class="site-chrome">` (`1376x24px`) hosting `Estudio Bang · Architecture, Interio` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-cursor-target="logo"`, `data-cursor-target="logo"`, `data-entry-signal="0"`, `data-filter="all"`), and stylesheet rule `.lenis.lenis-smooth iframe { pointer-events:none }`.
2. **Hero Stage & Focal Lead (<main.site-home> — `estudiobang`)**:
   - Landmark `<main class="site-home site-home--ready">` presenting display lead `estudiobang` and copy excerpt *"BCN 13 : 59 BUE 09 : 59"* over `#ffffff` canvas and `#141414` ink.
3. **Primary Showcase & Content Grid (<main.site-home--ready> — `BCN 13 : 59 BUE 09 : 59`)**:
   - Landmark `<main class="site-home site-home--ready">` rendering section `BCN 13 : 59 BUE 09 : 59` with copy *"Copyright Estudio Bang® 2026 · Legal & Privacy · Made by Tremendo"*, asset references (`intro-01.webp`, `intro-02.webp`, `intro-03.webp`, `intro-04.webp`), and grid rule `body { margin:0;min-width:320px;overscroll-behavior:none;scrollbar-width:none }`.
4. **Interactive Detail & Feature Matrix (<main.site-home:nth(2)> — `Copyright Estudio Bang® 2026 · Leg`)**:
   - Landmark `<main class="site-home site-home--ready">` framing `Copyright Estudio Bang® 2026 · Legal & Privacy ·` and `Copyright Estudio Bang® 2026` (*"Copyright Estudio Bang® 2026"*) with `#f5f5f2` surface cards, `#946ec4` accents, and `img { display:block;width:100% }`.
5. **Colophon & Global Directory Footer (<footer.bang-mark> — `https://bybang.co/`)**:
   - Landmark `<footer class="bang-mark">` anchoring `Estudio Bang · Architecture, Int` footer links (`Overview · Index · Archive · About · Contact`), copy *"Copyright Estudio Bang® 2026 · Legal & Privacy ·"*, and `#ececec` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=24480px`, `0%`): Active landmark `estudiobang` · sticky/fixed elements: `4`
- **Step 02** (`y=25330px`, `46%`): Active landmark `estudiobang` · sticky/fixed elements: `4`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: bybang-co (Estudio Bang · Architecture, Interiors, Objects & Digital Media)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `bybang-co` (**Estudio Bang · Architecture, Interiors, Objects & Digital Media** — `https://bybang.co/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#946ec4`).
- **Identity & Domain Context**: Estudio Bang is a Barcelona-based architecture studio working across architecture, interiors, objects and digital media. We create spaces...
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#141414`, **Accent / Highlight**: `#946ec4`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#141414` primary typography and `#946ec4` accents.
  - **Grounded Typographic Hierarchy**: Uses `Geist` across display (`estudiobang`) and body copy, paired with `Geist Mono` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 18px`, padding `10px`) with `cubic-bezier(.2,.8,.2,1)` easing and Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `bybang-co` in your global stylesheet:

:root {
  /* Estudio Bang · Architecture, Interiors, Objects & Digital Media (bybang-co) — Live-Grounded CSS Variables */
  --bg: #f5f5f2; /* Canvas / Surface Token (bybang-co) */
  --panel: #e1e1e1; /* Color / Atmospheric Token (bybang-co) */
  --panel-dark: #d7d7d0; /* Canvas / Surface Token (bybang-co) */
  --text: #141414; /* Typography Ink Token (bybang-co) */
  --muted: rgba(20, 20, 20, .3); /* Color / Atmospheric Token (bybang-co) */
  --border: rgba(20, 20, 20, .08); /* Elevation / Border Token (bybang-co) */
  --accent: #946ec4; /* Brand / Palette Token (bybang-co) */
  --shadow: 0 24px 80px rgba(11, 12, 11, .12); /* Elevation / Border Token (bybang-co) */
  --mono: "Geist Mono", ui-monospace, monospace; /* Typography / Scale Token (bybang-co) */
  --sans: "Geist", "Helvetica Neue", Arial, sans-serif; /* Typography / Scale Token (bybang-co) */
  --stable-viewport-height: 100vh; /* Layout / Spatial Grid Token (bybang-co) */
  --site-bg: #ffffff; /* Canvas / Surface Token (bybang-co) */
  --site-ink: #141414; /* Typography Ink Token (bybang-co) */
  --site-muted: rgba(20, 20, 20, .3); /* Color / Atmospheric Token (bybang-co) */
  --site-faint: rgba(20, 20, 20, .2); /* Color / Atmospheric Token (bybang-co) */
  --site-grid-edge: 32px; /* Layout / Spatial Grid Token (bybang-co) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#141414` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#f5f5f2` — grounded in `var(--bg)` in `:root`
- **Interactive Accent / Highlight**: `#946ec4` — grounded in `var(--accent)` in `:root`
- **Secondary / Muted Copy**: `#2e2e2e` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#ececec` — grounded in `var(--border)` in `:root` (`rgba(20, 20, 20, .08)`)
- **Variable Token (`--panel`)**: `#e1e1e1` — grounded in `var(--panel)` in `:root`
- **Variable Token (`--panel-dark`)**: `#d7d7d0` — grounded in `var(--panel-dark)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×1656px` (full-page live capture (1656px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `10px` lateral canvas padding with `18px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 18px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `10px` horizontal padding
- **Media Queries**: `@media (max-width:700px)`, `@media (max-width:980px)`, `@media (max-width:1100px)`, `@media (max-width:760px)`
- **Corner Radii**: `999px`, `8px`, `6px`, `50%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Geist`
- **Body Font Stack**: `Geist`
- **Monospace / Technical Font Stack**: `Geist Mono`
- **H1 Display Rule**: live computed `h1` (`font-size: 74px`, `line-height: 76px`, `font-weight: 500`, `letter-spacing: -2.96px`); rule `h1` (`font-size: 32px`, `line-height: .95`, `letter-spacing: -.02em`)
- **H2 Section Rule**: rule `h2` (`font-size: 32px`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 16px`, `line-height: 1.4`, `letter-spacing: -.02em`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); CSS variables `--mono: "Geist Mono", ui-monospace, monospace`; rule `small` (`font-size: 11px`, `line-height: 1`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `bybang-co` (`Estudio Bang · Architecture, Interiors, Objects & Digital Media`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.site-chrome> — `bybang-co`)**:
   - DOM & Selectors: Landmark `<header class="site-chrome">` (`1376x24px`) hosting `Estudio Bang · Architecture, Interio` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-cursor-target="logo"`, `data-cursor-target="logo"`, `data-entry-signal="0"`, `data-filter="all"`), and stylesheet rule `.lenis.lenis-smooth iframe { pointer-events:none }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.site-chrome> — bybang-co)** (`bybang-co`) adapts across `@media (max-width:700px)`, `@media (max-width:980px)`, `@media (max-width:1100px)`, `@media (max-width:760px)` with `cubic-bezier(.2,.8,.2,1)`, `cubic-bezier(.68,-.48,.28,1.48)`, `cubic-bezier(.16,1,.3,1)` transitions and links `Overview · Index · Archive · About · Contact`.
2. **Hero Stage & Focal Lead (<main.site-home> — `estudiobang`)**:
   - DOM & Selectors: Landmark `<main class="site-home site-home--ready">` presenting display lead `estudiobang` and copy excerpt *"BCN 13 : 59 BUE 09 : 59"* over `#ffffff` canvas and `#141414` ink.
   - Responsive Contract: Hero stage (`1280×1656px` desktop / `390×2616px` mobile) sets `#ffffff` background with `#141414` headline `estudiobang`.
3. **Primary Showcase & Content Grid (<main.site-home--ready> — `BCN 13 : 59 BUE 09 : 59`)**:
   - DOM & Selectors: Landmark `<main class="site-home site-home--ready">` rendering section `BCN 13 : 59 BUE 09 : 59` with copy *"Copyright Estudio Bang® 2026 · Legal & Privacy · Made by Tremendo"*, asset references (`intro-01.webp`, `intro-02.webp`, `intro-03.webp`, `intro-04.webp`), and grid rule `body { margin:0;min-width:320px;overscroll-behavior:none;scrollbar-width:none }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<main.site-home--ready> — BCN 13 : 59 BUE 09 : 59)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 18px`) on desktop and Single-column vertical stack at `390px` viewport width with `10px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<main.site-home:nth(2)> — `Copyright Estudio Bang® 2026 · Leg`)**:
   - DOM & Selectors: Landmark `<main class="site-home site-home--ready">` framing `Copyright Estudio Bang® 2026 · Legal & Privacy ·` and `Copyright Estudio Bang® 2026` (*"Copyright Estudio Bang® 2026"*) with `#f5f5f2` surface cards, `#946ec4` accents, and `img { display:block;width:100% }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<main.site-home:nth(2)> — Copyright Estudio Bang® 2026 · Leg)** uses `999px`, `8px`, `6px`, `50%` radii, `#946ec4` highlights, and assets (intro-01.webp, intro-02.webp, intro-03.webp).
5. **Colophon & Global Directory Footer (<footer.bang-mark> — `https://bybang.co/`)**:
   - DOM & Selectors: Landmark `<footer class="bang-mark">` anchoring `Estudio Bang · Architecture, Int` footer links (`Overview · Index · Archive · About · Contact`), copy *"Copyright Estudio Bang® 2026 · Legal & Privacy ·"*, and `#ececec` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.bang-mark> — https://bybang.co/)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `10px` lateral canvas padding with `18px` grid gap and attributes (data-cursor-target="logo", data-cursor-target="logo", data-entry-signal="0").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"BCN 13 : 59 BUE 09 : 59"*
- Copy Excerpt 2: *"Copyright Estudio Bang® 2026 · Legal & Privacy · Made by Tremendo Studio"*
- Copy Excerpt 3: *"Copyright Estudio Bang® 2026"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.2,.8,.2,1)`, `cubic-bezier(.68,-.48,.28,1.48)`, `cubic-bezier(.16,1,.3,1)`
- **Extracted Stylesheet Rules (`bybang-co`)**:
- `.lenis.lenis-smooth iframe { pointer-events:none }`
- `body { margin:0;min-width:320px;overscroll-behavior:none;scrollbar-width:none }`
- `img { display:block;width:100% }`
- `.public-experience { min-height:100vh;overscroll-behavior-x:none;overflow-x:clip;position:rel... }`
- `.not-found__scroll-spacer { height:calc(100svh + 4180px);pointer-events:none }`
- **Per-Selector Transition Rules**:
- **Selector `.home-stage`**: `transition: transform .42s cubic-bezier(.2,.8,.2,1),opacity .22s ease` extracted from `bybang-co` stylesheet.
- **Selector `.site-language__option`**: `transition: opacity .24s ease` extracted from `bybang-co` stylesheet.
- **Selector `.clock-label__colon`**: `transition: opacity .18s linear` extracted from `bybang-co` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.2,.8,.2,1)`)**: Governs interactive state transitions across `<header.site-chrome>` and `<main.site-home--ready>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`bybang-co`)**: Orchestrate `<main.site-home>` (`estudiobang`, `74.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.2,.8,.2,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`bybang-co`)**: Implement `native` progression up to `56160px` across `2` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD + Lenis (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`bybang-co`)**: estudiobang (0%) -> estudiobang (46%).
- **Hover & State Micro-Physics (`bybang-co`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<main.site-home>` and `<main.site-home--ready>` with `cubic-bezier(.2,.8,.2,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `bybang-co`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `24480px` | `0%` | estudiobang | `4` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `25330px` | `46%` | estudiobang | `4` | [desktop-step-02.webp](assets/desktop-step-02.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Hero | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `7200px` | `50%` | Section @ 14% | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `14400px` | `100%` | Section @ 28% | [mobile-step-03.webp](assets/mobile-step-03.webp) |

