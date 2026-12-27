---
title: "UI Prompt Blueprint: www-fieldrank-run"
date: 2026-12-27
captured_at: 2026-12-27
target: "www-fieldrank-run"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 2
subpages_crawled: 2
http_status: 200
archetype: "Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#1e1d1a` accent)"
---

# UI Design System & Master Generation Blueprint: www-fieldrank-run

> **FieldRank: Trail and ultra rankings** (https://www.fieldrank.run) — A season ranking of trail and ultra runners, built from race results. Overall and by distance.

![Desktop Journey Filmstrip (1280x1656)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **FieldRank: Trail and ultra rankings** (`https://www.fieldrank.run`). A season ranking of trail and ultra runners, built from race results. Overall and by distance.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#1e1d1a` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `browser-default` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#1e1d1a` accents.
  - **Grounded Typographic Hierarchy**: Uses `Geist` across display (`Trail and ultra rankings`) and body copy, paired with `Geist Mono` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 4px`, padding `var(--card-spacing)`) with `cubic-bezier(.4,0,.6,1)` easing.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×1656px` (`assets/desktop-journey.webp`, `2` keyframes up to `y=366px` / doc `1266px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` viewport stage).
- **Canvas Lateral Padding & Spacing**: `var(--card-spacing)` lateral canvas padding with `4px` grid gap.
- **Border Radius Scale**: `8px`, `0.25rem`, `1px`, `2px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 4px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `var(--card-spacing)` horizontal padding.
- **Extracted CSS Media Queries**: `@media not all and (min-width:40rem)`, `@media (min-width:40rem)`, `@media (min-width:48rem)`, `@media (min-width:64rem)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `browser-default` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f1efea` | `var(--background)` in `:root` |
| **Interactive Accent / Highlight** | `#1e1d1a` | `var(--primary)` in `:root` |
| **Secondary / Muted Copy** | `#66635d` | `var(--muted-foreground)` in `:root` |
| **Structural Hairline Border** | `#ddd9cf` | `var(--border)` in `:root` |
| **Variable Token (`--card`)** | `#faf9f6` | `var(--card)` in `:root` |
| **Variable Token (`--secondary`)** | `#e9e6df` | `var(--secondary)` in `:root` |
| **Variable Token (`--destructive`)** | `#e40014` | `var(--destructive)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--background` | `#f1efea` | Canvas / Surface Token |
| `--foreground` | `#1e1d1a` | Typography Ink Token |
| `--card` | `#faf9f6` | Color / Atmospheric Token |
| `--card-foreground` | `#1e1d1a` | Typography Ink Token |
| `--popover` | `#faf9f6` | Color / Atmospheric Token |
| `--popover-foreground` | `#1e1d1a` | Typography Ink Token |
| `--primary` | `#1e1d1a` | Brand / Palette Token |
| `--primary-foreground` | `#f1efea` | Typography Ink Token |
| `--secondary` | `#e9e6df` | Brand / Palette Token |
| `--secondary-foreground` | `#1e1d1a` | Typography Ink Token |
| `--muted` | `#e9e6df` | Color / Atmospheric Token |
| `--muted-foreground` | `#66635d` | Typography Ink Token |
| `--accent` | `#e9e6df` | Brand / Palette Token |
| `--accent-foreground` | `#1e1d1a` | Typography Ink Token |
| `--destructive` | `#e40014` | Color / Atmospheric Token |
| `--border` | `#ddd9cf` | Elevation / Border Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Geist`.
- **Primary Body Stack**: `Geist`.
- **Technical / Metadata Stack**: `Geist Mono`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 56px`, `line-height: 57.12px`, `font-weight: 600`, `letter-spacing: -1.96px`); CSS variables `--text-4xl: 2.25rem`, `--text-4xl--line-height: calc(2.5 / 2.25)`, `--text-5xl: 3rem`.
- **Section Heading (`H2`)**: CSS variables `--text-2xl: 1.5rem`, `--text-2xl--line-height: calc(2 / 1.5)`.
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); CSS variables `--text-base: 1rem`, `--text-base--line-height: calc(1.5 / 1)`.
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); CSS variables `--font-mono: var(--font-mono)`, `--text-xs: .75rem`, `--text-xs--line-height: calc(1 / .75)`; rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(.4,0,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `<header.top-0>`**: `transition: opacity 0.3s cubic-bezier(.4,0,.6,1), transform 0.3s cubic-bezier(.4,0,.6,1)` calibrated for `www-fieldrank-run`.
- **Selector `<div.light>`**: `transition: transform 0.55s cubic-bezier(.4,0,.6,1), opacity 0.55s cubic-bezier(.4,0,.6,1)` calibrated for `www-fieldrank-run`.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.6,1)`)**: Governs interactive state transitions across `<header.top-0>` and `<div.min-h-screen>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<div.light>` and `<div.min-h-screen>` interactive targets.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `1266px`, deepest scrollY reached `366px` across `2` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.
- **Nav / Drawer Probe (`Settings`)**: Triggered visual change (pixel diff `23.535`, captured in `assets/state-nav.webp`); revealed links: FieldRank, Rankings, Races, Feedback, 2026 Overall, 2026 100M+.
- **Hover Physics (`primary_cta` · `FieldRank`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Hover Physics (`first_card` · `LATEST RESULTS IN New Pacific Tra...`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Theme Toggle Probe (`Dark`)**: Toggled body background `lab(94.4667 0.0291467 2.67346)` -> `lab(6.81519 0.113778 1.32487)` and ink `lab(10.8278 -0.050351 2.3117)` -> `lab(94.4667 0.0291467 2.67346)`.
- **Route Transition Architecture**: First internal navigation (`/rankings`) measured as `SPA` in `1645ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — FieldRank: Trail and ultra rankings        │
│ ====================================================================== │
│ [ <header.top-0> (1440x57px)          | Rankings · Races             ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <div.light> (w=1440px)                                 | │
│ | H1: Trail and ultra rankings                                       | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #1e1d1a                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<div.min-h-screen>) max-w: 1440px                   | │
│ | +------------------------------+  +------------------------------+ | │
│ | | A season ranking of trail an |  | Season in progress           | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<div.bg-background>) — 2026-11-15 · Santa Yn        | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.text-foregro) | https://www.fieldrank.run            │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 4px)        │
│ ====================================================================== │
│ [ HEADER BAR (<header.top-0>          ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<div.light>) — 390px Vertical Lead                     | │
│ | H1: Trail and ultra rankings                                       | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<div.min-h-screen>) — 1-Col Stack                  | │
│ | [ Item 1: A season ranking of trail and ultra runners, bui       ] | │
│ | [ Item 2: Season in progress                                     ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<div.bg-background>) — 1-Col (2026-11-15 · Santa)    | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.text-foregro) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.top-0> — `www-fieldrank-run`)**:
   - Landmark `<header class="top-0 z-40">` (`1440x57px`) hosting `FieldRank: Trail and ultra rankings` navigation (`Rankings · Races`), DOM attributes (`data-slot="button"`, `data-variant="ghost"`, `data-size="sm"`, `data-slot="button"`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<div.light> — `Trail and ultra rankings`)**:
   - Landmark `<div class="light">` presenting display lead `Trail and ultra rankings` and copy excerpt *"A season ranking of trail and ultra runners, built from race resu"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<div.min-h-screen> — `A season ranking of trail and ultr`)**:
   - Landmark `<div class="min-h-screen">` rendering section `A season ranking of trail and ultra runners, bui` with copy *"Season in progress"*, asset references (`2oz0lep7db5t2.css`, `www.fieldrank.run`, `icon.svg`, `icon.png`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<div.bg-background> — `Season in progress`)**:
   - Landmark `<div class="bg-background">` framing `Season in progress` and `2026-11-15 · Santa Ynez, CA, USA · Short · 422 r` (*"2026-11-15 · Santa Ynez, CA, USA · Short · 422 results"*) with `#f1efea` surface cards, `#1e1d1a` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
5. **Colophon & Global Directory Footer (<footer.text-foreground> — `https://www.fieldrank.run`)**:
   - Landmark `<footer class="text-foreground">` anchoring `FieldRank: Trail and ultra ranki` footer links (`Rankings · Races`), copy *"Santa Ynez, CA, USA"*, and `#ddd9cf` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Trail and ultra rankings` · sticky/fixed elements: `1`
- **Step 02** (`y=366px`, `100%`): Active landmark `Footer / Bottom` · sticky/fixed elements: `1`

### Multi-Page Internal Route Map
- **Other Route (`/rankings`)**: `https://www.fieldrank.run/rankings` — H1: `2026 Overall · M`, scrollHeight `2806px`, transition `SPA` (`1645ms`)
- **Other Route (`/races`)**: `https://www.fieldrank.run/races` — H1: `Races`, scrollHeight `4559px`, transition `direct` (`832ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-fieldrank-run (FieldRank: Trail and ultra rankings)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-fieldrank-run` (**FieldRank: Trail and ultra rankings** — `https://www.fieldrank.run`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#1e1d1a` accent).
- **Identity & Domain Context**: A season ranking of trail and ultra runners, built from race results. Overall and by distance.
- **Primary Substrate**: `#ffffff` (live computed `browser-default` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#1e1d1a`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `browser-default` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#1e1d1a` accents.
  - **Grounded Typographic Hierarchy**: Uses `Geist` across display (`Trail and ultra rankings`) and body copy, paired with `Geist Mono` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 4px`, padding `var(--card-spacing)`) with `cubic-bezier(.4,0,.6,1)` easing.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-fieldrank-run` in your global stylesheet:

:root {
  /* FieldRank: Trail and ultra rankings (www-fieldrank-run) — Live-Grounded CSS Variables */
  --background: #f1efea; /* Canvas / Surface Token (www-fieldrank-run) */
  --foreground: #1e1d1a; /* Typography Ink Token (www-fieldrank-run) */
  --card: #faf9f6; /* Color / Atmospheric Token (www-fieldrank-run) */
  --card-foreground: #1e1d1a; /* Typography Ink Token (www-fieldrank-run) */
  --popover: #faf9f6; /* Color / Atmospheric Token (www-fieldrank-run) */
  --popover-foreground: #1e1d1a; /* Typography Ink Token (www-fieldrank-run) */
  --primary: #1e1d1a; /* Brand / Palette Token (www-fieldrank-run) */
  --primary-foreground: #f1efea; /* Typography Ink Token (www-fieldrank-run) */
  --secondary: #e9e6df; /* Brand / Palette Token (www-fieldrank-run) */
  --secondary-foreground: #1e1d1a; /* Typography Ink Token (www-fieldrank-run) */
  --muted: #e9e6df; /* Color / Atmospheric Token (www-fieldrank-run) */
  --muted-foreground: #66635d; /* Typography Ink Token (www-fieldrank-run) */
  --accent: #e9e6df; /* Brand / Palette Token (www-fieldrank-run) */
  --accent-foreground: #1e1d1a; /* Typography Ink Token (www-fieldrank-run) */
  --destructive: #e40014; /* Color / Atmospheric Token (www-fieldrank-run) */
  --border: #ddd9cf; /* Elevation / Border Token (www-fieldrank-run) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `browser-default` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#f1efea` — grounded in `var(--background)` in `:root`
- **Interactive Accent / Highlight**: `#1e1d1a` — grounded in `var(--primary)` in `:root`
- **Secondary / Muted Copy**: `#66635d` — grounded in `var(--muted-foreground)` in `:root`
- **Structural Hairline Border**: `#ddd9cf` — grounded in `var(--border)` in `:root`
- **Variable Token (`--card`)**: `#faf9f6` — grounded in `var(--card)` in `:root`
- **Variable Token (`--secondary`)**: `#e9e6df` — grounded in `var(--secondary)` in `:root`
- **Variable Token (`--destructive`)**: `#e40014` — grounded in `var(--destructive)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×1656px` (full-page live capture (1656px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` viewport stage)
- **Padding & Gutters**: `var(--card-spacing)` lateral canvas padding with `4px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 4px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `var(--card-spacing)` horizontal padding
- **Media Queries**: `@media not all and (min-width:40rem)`, `@media (min-width:40rem)`, `@media (min-width:48rem)`, `@media (min-width:64rem)`
- **Corner Radii**: `8px`, `0.25rem`, `1px`, `2px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Geist`
- **Body Font Stack**: `Geist`
- **Monospace / Technical Font Stack**: `Geist Mono`
- **H1 Display Rule**: live computed `h1` (`font-size: 56px`, `line-height: 57.12px`, `font-weight: 600`, `letter-spacing: -1.96px`); CSS variables `--text-4xl: 2.25rem`, `--text-4xl--line-height: calc(2.5 / 2.25)`, `--text-5xl: 3rem`
- **H2 Section Rule**: CSS variables `--text-2xl: 1.5rem`, `--text-2xl--line-height: calc(2 / 1.5)`
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); CSS variables `--text-base: 1rem`, `--text-base--line-height: calc(1.5 / 1)`
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); CSS variables `--font-mono: var(--font-mono)`, `--text-xs: .75rem`, `--text-xs--line-height: calc(1 / .75)`; rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-fieldrank-run` (`FieldRank: Trail and ultra rankings`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.top-0> — `www-fieldrank-run`)**:
   - DOM & Selectors: Landmark `<header class="top-0 z-40">` (`1440x57px`) hosting `FieldRank: Trail and ultra rankings` navigation (`Rankings · Races`), DOM attributes (`data-slot="button"`, `data-variant="ghost"`, `data-size="sm"`, `data-slot="button"`), and stylesheet rule `small { font-size:80% }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.top-0> — www-fieldrank-run)** (`www-fieldrank-run`) adapts across `@media not all and (min-width:40rem)`, `@media (min-width:40rem)`, `@media (min-width:48rem)`, `@media (min-width:64rem)` with `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(.4,0,.2,1)` transitions and links `Rankings · Races`.
2. **Hero Stage & Focal Lead (<div.light> — `Trail and ultra rankings`)**:
   - DOM & Selectors: Landmark `<div class="light">` presenting display lead `Trail and ultra rankings` and copy excerpt *"A season ranking of trail and ultra runners, built from race resu"* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×1656px` desktop / `390×2616px` mobile) sets `#ffffff` background with `#000000` headline `Trail and ultra rankings`.
3. **Primary Showcase & Content Grid (<div.min-h-screen> — `A season ranking of trail and ultr`)**:
   - DOM & Selectors: Landmark `<div class="min-h-screen">` rendering section `A season ranking of trail and ultra runners, bui` with copy *"Season in progress"*, asset references (`2oz0lep7db5t2.css`, `www.fieldrank.run`, `icon.svg`, `icon.png`), and grid rule `sub { bottom:-.25em }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<div.min-h-screen> — A season ranking of trail and ultr)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 4px`) on desktop and Single-column vertical stack at `390px` viewport width with `var(--card-spacing)` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<div.bg-background> — `Season in progress`)**:
   - DOM & Selectors: Landmark `<div class="bg-background">` framing `Season in progress` and `2026-11-15 · Santa Ynez, CA, USA · Short · 422 r` (*"2026-11-15 · Santa Ynez, CA, USA · Short · 422 results"*) with `#f1efea` surface cards, `#1e1d1a` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<div.bg-background> — Season in progress)** uses `8px`, `0.25rem`, `1px`, `2px` radii, `#1e1d1a` highlights, and assets (2oz0lep7db5t2.css, www.fieldrank.run, icon.svg).
5. **Colophon & Global Directory Footer (<footer.text-foreground> — `https://www.fieldrank.run`)**:
   - DOM & Selectors: Landmark `<footer class="text-foreground">` anchoring `FieldRank: Trail and ultra ranki` footer links (`Rankings · Races`), copy *"Santa Ynez, CA, USA"*, and `#ddd9cf` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.text-foreground> — https://www.fieldrank.run)** aligns to `1440px` (full-bleed `100%` viewport stage) with `var(--card-spacing)` lateral canvas padding with `4px` grid gap and attributes (data-slot="button", data-variant="ghost", data-size="sm").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"A season ranking of trail and ultra runners, built from race results. Overall and..."*
- Copy Excerpt 2: *"Season in progress"*
- Copy Excerpt 3: *"2026-11-15 · Santa Ynez, CA, USA · Short · 422 results"*
- Copy Excerpt 4: *"Santa Ynez, CA, USA"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(.4,0,.2,1)`
- **Extracted Stylesheet Rules (`www-fieldrank-run`)**:
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `table { text-indent:0;border-color:inherit;border-collapse:collapse }`
- `progress { vertical-align:baseline }`
- `textarea { resize:vertical }`
- **Per-Selector Transition Rules**:
- **Selector `<header.top-0>`**: `transition: opacity 0.3s cubic-bezier(.4,0,.6,1), transform 0.3s cubic-bezier(.4,0,.6,1)` calibrated for `www-fieldrank-run`.
- **Selector `<div.light>`**: `transition: transform 0.55s cubic-bezier(.4,0,.6,1), opacity 0.55s cubic-bezier(.4,0,.6,1)` calibrated for `www-fieldrank-run`.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.6,1)`)**: Governs interactive state transitions across `<header.top-0>` and `<div.min-h-screen>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<div.light>` and `<div.min-h-screen>` interactive targets.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-fieldrank-run`)**: Orchestrate `<div.light>` (`Trail and ultra rankings`, `56.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.4,0,.6,1)` and spring `{ stiffness: 190, damping: 28, mass: 1.0 }`.
- **Scroll & Motion Runtime (`www-fieldrank-run`)**: Implement `native` progression up to `1266px` across `2` chapters via Framer Motion (`motion/react`) damped editorial physics (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-fieldrank-run`)**: Trail and ultra rankings (0%) -> Footer / Bottom (100%).
- **Navigation Drawer / Menu State (`www-fieldrank-run`)**: Replicate interactive menu toggle (`Settings`) with `<AnimatePresence>` and Escape-to-close keyboard handling.
- **Hover & State Micro-Physics (`www-fieldrank-run`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<div.light>` and `<div.min-h-screen>` with `cubic-bezier(.4,0,.6,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`www-fieldrank-run`)**: Scaffold internal routes `/rankings` (other, SPA), `/races` (other, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-fieldrank-run`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Trail and ultra rankings | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `366px` | `100%` | Footer / Bottom | `1` | [desktop-step-02.webp](assets/desktop-step-02.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Trail and ultra rankings | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `909px` | `50%` | Section @ 50% | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `1818px` | `100%` | Footer / Bottom | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Interactive UI State Captures (`1440×900` WebP)
| State Type | Trigger / Observation | Visual Asset |
| :--- | :--- | :--- |
| `nav_menu` | Nav/Menu opened (`Settings`, diff `23.535`) | [state-nav.webp](assets/state-nav.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `other` | `https://www.fieldrank.run/rankings` | 2026 Overall · M | `2806px` | `SPA` (`1645ms`) | [subpage-01-rankings.webp](assets/subpage-01-rankings.webp) |
| `2` | `other` | `https://www.fieldrank.run/races` | Races | `4559px` | `direct` (`832ms`) | [subpage-02-races.webp](assets/subpage-02-races.webp) |

