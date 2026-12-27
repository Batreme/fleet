---
title: "UI Prompt Blueprint: www-197historiasilustradas-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "www-197historiasilustradas-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 1
subpages_crawled: 3
http_status: 200
archetype: "Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#171717` accent)"
---

# UI Design System & Master Generation Blueprint: www-197historiasilustradas-com

> **197 Historias Ilustradas** (https://www.197historiasilustradas.com/) — 197 historias ilustradas es un proyecto que busca dar a conocer la vida de cada una de las personas detenidas desaparecidas nacidas en Ur...

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **197 Historias Ilustradas** (`https://www.197historiasilustradas.com/`). 197 historias ilustradas es un proyecto que busca dar a conocer la vida de cada una de las personas detenidas desaparecidas nacidas en Ur...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#171717` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#171717` accents.
  - **Grounded Typographic Hierarchy**: Uses `font` across display (`197 Historias Ilustradas`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `96rem` container bounds (`gap: 17px`, padding `17px`) with `cubic-bezier(.4,0,1,1)` easing and Lenis Smooth Scroll (`data-lenis`).

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `96rem` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `17px` lateral canvas padding with `17px` grid gap.
- **Border Radius Scale**: `0px` (sharp unrounded corners).

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 96rem`, `gap: 17px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `17px` horizontal padding.
- **Extracted CSS Media Queries**: `@media screen and (max-width:1920px)`, `@media screen and (max-width:1440px)`, `@media screen and (max-width:479px)`, `@media (prefers-reduced-motion:reduce)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f2f2f2` | calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#171717` | live computed `button` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#737373` | `var(--muted)` in `:root` |
| **Structural Hairline Border** | `#c7c7c7` | calibrated hairline divider step between `#ffffff` and `#000000` |
| **Variable Token (`--color-neutral-300`)** | `#d4d4d4` | `var(--color-neutral-300)` in `:root` |
| **Variable Token (`--color-neutral-400`)** | `#a1a1a1` | `var(--color-neutral-400)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--background` | `#fff` | Canvas / Surface Token |
| `--foreground` | `#171717` | Typography Ink Token |
| `--muted` | `#737373` | Color / Atmospheric Token |
| `--ease` | `cubic-bezier(.645,.045,.355,1)` | Motion / Easing Token |
| `--ease-out-expo` | `cubic-bezier(.19,1,.22,1)` | Motion / Easing Token |
| `--ease-base` | `cubic-bezier(.46,.03,.12,1)` | Motion / Easing Token |
| `--ease-magic` | `cubic-bezier(.33,0,0,1)` | Motion / Easing Token |
| `--ease-quart` | `cubic-bezier(.41,.35,.2,1)` | Motion / Easing Token |
| `--ease-overshoot` | `cubic-bezier(.175,.885,.43,1.6)` | Motion / Easing Token |
| `--ease-anticipate` | `cubic-bezier(1,-.4,.35,.95)` | Motion / Easing Token |
| `--scrollbar-gutter` | `0px` | Layout / Spatial Grid Token |
| `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | Typography / Scale Token |
| `--color-neutral-300` | `#d4d4d4` | Brand / Palette Token |
| `--color-neutral-400` | `#a1a1a1` | Brand / Palette Token |
| `--color-black` | `#000` | Canvas / Surface Token |
| `--color-white` | `#fff` | Canvas / Surface Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `font`.
- **Primary Body Stack**: `font`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 47px`, `line-height: 1.08`, `font-weight: 400`).
- **Section Heading (`H2`)**: observed font-size ladder: `17px`, `13.8125px`, `1em`, `80%`, `75%`.
- **Body Copy**: live computed `body` (`font-size: 17px`, `line-height: 25.5px`, `font-weight: 400`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 13.8125px`, `line-height: 17.9563px`, `font-weight: 400`, `letter-spacing: -3%`); CSS variables `--default-mono-font-family: var(--font-mono)`; rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.4,0,1,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `#content [data-caption]`**: `transition: opacity 1.6s` extracted from `www-197historiasilustradas-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,1,1)`)**: Governs interactive state transitions across `<header.px-global>` and `<div.px-global>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`) with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`.
- **Route Transition Architecture**: First internal navigation (`/archivo`) measured as `SPA` in `2176ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — 197 Historias Ilustradas                   │
│ ====================================================================== │
│ [ <header.px-global> (1430x52px)      | [ Grilla ] · [ Listado ] · [ ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <div.is-ready> (w=1440px)                              | │
│ | H1: 197 Historias Ilustradas                                       | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #171717                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<div.px-global>) max-w: 96rem                       | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Entre las décadas de 1970 y  |  | Historias Ilustradas         | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<div.fixed>) — E n t r e l a s d é c                | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.top-0>      ) | https://www.197historiasilustradas.  │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 17px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.px-global>      ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<div.is-ready>) — 390px Vertical Lead                  | │
│ | H1: 197 Historias Ilustradas                                       | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<div.px-global>) — 1-Col Stack                     | │
│ | [ Item 1: Entre las décadas de 1970 y 1980, tanto Uruguay        ] | │
│ | [ Item 2: Historias Ilustradas                                   ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<div.fixed>) — 1-Col (E n t r e l a s d )            | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.top-0>      ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.px-global> — `www-197historiasilustradas-com`)**:
   - Landmark `<header class="px-global top-0">` (`1430x52px`) hosting `197 Historias Ilustradas` navigation (`[ Grilla ] · [ Listado ] · [ Galería ]`), DOM attributes (`data-navbar-menu="true"`, `data-active="true"`, `data-menu-item="true"`, `data-menu-item="true"`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<div.is-ready> — `197 Historias Ilustradas`)**:
   - Landmark `<div class="is-ready">` presenting display lead `197 Historias Ilustradas` and copy excerpt *"Entre las décadas de 1970 y 1980, tanto Uruguay como Argentina at"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<div.px-global> — `Entre las décadas de 1970 y 1980, `)**:
   - Landmark `<div class="px-global">` rendering section `Entre las décadas de 1970 y 1980, tanto Uruguay ` with copy *"Historias Ilustradas"*, asset references (`882aee3e7e5fa64f.css`, `3068344f6b59fc28.css`, `images.prismic.io`, `www.197historiasilustradas.com`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<div.fixed> — `Historias Ilustradas`)**:
   - Landmark `<div class="fixed">` framing `Historias Ilustradas` and `E n t r e l a s d é c a d a s d e 1 9 7 0 y 1 9 ` (*"E n t r e l a s d é c a d a s d e 1 9 7 0 y 1 9 8 0 , t a n t o U"*) with `#f2f2f2` surface cards, `#171717` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
5. **Colophon & Global Directory Footer (<footer.top-0> — `https://www.197historiasilustradas.com/`)**:
   - Landmark `<footer class="top-0">` anchoring `197 Historias Ilustradas` footer links (`[ Grilla ] · [ Listado ] · [ Galería ]`), copy *"R e c o r d a r e s v o l v e r a d a r v i d a ; p o r q u "*, and `#c7c7c7` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Hero` · sticky/fixed elements: `2`

### Multi-Page Internal Route Map
- **Other Route (`/archivo`)**: `https://www.197historiasilustradas.com/archivo` — H1: `197 Historias Ilustradas - Listado`, scrollHeight `5346px`, transition `SPA` (`2176ms`)
- **Other Route (`/galeria`)**: `https://www.197historiasilustradas.com/galeria` — H1: `galeria`, scrollHeight `900px`, transition `direct` (`372ms`)
- **Other Route (`/sobre-nosotros`)**: `https://www.197historiasilustradas.com/sobre-nosotros` — H1: `Sobre el proyecto`, scrollHeight `6950px`, transition `direct` (`914ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-197historiasilustradas-com (197 Historias Ilustradas)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-197historiasilustradas-com` (**197 Historias Ilustradas** — `https://www.197historiasilustradas.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#171717` accent).
- **Identity & Domain Context**: 197 historias ilustradas es un proyecto que busca dar a conocer la vida de cada una de las personas detenidas desaparecidas nacidas en Ur...
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#171717`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#171717` accents.
  - **Grounded Typographic Hierarchy**: Uses `font` across display (`197 Historias Ilustradas`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `96rem` container bounds (`gap: 17px`, padding `17px`) with `cubic-bezier(.4,0,1,1)` easing and Lenis Smooth Scroll (`data-lenis`).

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-197historiasilustradas-com` in your global stylesheet:

:root {
  /* 197 Historias Ilustradas (www-197historiasilustradas-com) — Live-Grounded CSS Variables */
  --background: #fff; /* Canvas / Surface Token (www-197historiasilustradas-com) */
  --foreground: #171717; /* Typography Ink Token (www-197historiasilustradas-com) */
  --muted: #737373; /* Color / Atmospheric Token (www-197historiasilustradas-com) */
  --ease: cubic-bezier(.645,.045,.355,1); /* Motion / Easing Token (www-197historiasilustradas-com) */
  --ease-out-expo: cubic-bezier(.19,1,.22,1); /* Motion / Easing Token (www-197historiasilustradas-com) */
  --ease-base: cubic-bezier(.46,.03,.12,1); /* Motion / Easing Token (www-197historiasilustradas-com) */
  --ease-magic: cubic-bezier(.33,0,0,1); /* Motion / Easing Token (www-197historiasilustradas-com) */
  --ease-quart: cubic-bezier(.41,.35,.2,1); /* Motion / Easing Token (www-197historiasilustradas-com) */
  --ease-overshoot: cubic-bezier(.175,.885,.43,1.6); /* Motion / Easing Token (www-197historiasilustradas-com) */
  --ease-anticipate: cubic-bezier(1,-.4,.35,.95); /* Motion / Easing Token (www-197historiasilustradas-com) */
  --scrollbar-gutter: 0px; /* Layout / Spatial Grid Token (www-197historiasilustradas-com) */
  --font-sans: ui-sans-serif, system-ui, sans-serif; /* Typography / Scale Token (www-197historiasilustradas-com) */
  --color-neutral-300: #d4d4d4; /* Brand / Palette Token (www-197historiasilustradas-com) */
  --color-neutral-400: #a1a1a1; /* Brand / Palette Token (www-197historiasilustradas-com) */
  --color-black: #000; /* Canvas / Surface Token (www-197historiasilustradas-com) */
  --color-white: #fff; /* Canvas / Surface Token (www-197historiasilustradas-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#f2f2f2` — grounded in calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#171717` — grounded in live computed `button` `color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#737373` — grounded in `var(--muted)` in `:root`
- **Structural Hairline Border**: `#c7c7c7` — grounded in calibrated hairline divider step between `#ffffff` and `#000000`
- **Variable Token (`--color-neutral-300`)**: `#d4d4d4` — grounded in `var(--color-neutral-300)` in `:root`
- **Variable Token (`--color-neutral-400`)**: `#a1a1a1` — grounded in `var(--color-neutral-400)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `96rem` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `17px` lateral canvas padding with `17px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 96rem`, `gap: 17px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `17px` horizontal padding
- **Media Queries**: `@media screen and (max-width:1920px)`, `@media screen and (max-width:1440px)`, `@media screen and (max-width:479px)`, `@media (prefers-reduced-motion:reduce)`
- **Corner Radii**: `0px` (sharp unrounded corners)

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `font`
- **Body Font Stack**: `font`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 47px`, `line-height: 1.08`, `font-weight: 400`)
- **H2 Section Rule**: observed font-size ladder: `17px`, `13.8125px`, `1em`, `80%`, `75%`
- **Body Copy Rule**: live computed `body` (`font-size: 17px`, `line-height: 25.5px`, `font-weight: 400`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 13.8125px`, `line-height: 17.9563px`, `font-weight: 400`, `letter-spacing: -3%`); CSS variables `--default-mono-font-family: var(--font-mono)`; rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-197historiasilustradas-com` (`197 Historias Ilustradas`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.px-global> — `www-197historiasilustradas-com`)**:
   - DOM & Selectors: Landmark `<header class="px-global top-0">` (`1430x52px`) hosting `197 Historias Ilustradas` navigation (`[ Grilla ] · [ Listado ] · [ Galería ]`), DOM attributes (`data-navbar-menu="true"`, `data-active="true"`, `data-menu-item="true"`, `data-menu-item="true"`), and stylesheet rule `small { font-size:80% }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.px-global> — www-197historiasilustradas-com)** (`www-197historiasilustradas-com`) adapts across `@media screen and (max-width:1920px)`, `@media screen and (max-width:1440px)`, `@media screen and (max-width:479px)`, `@media (prefers-reduced-motion:reduce)` with `cubic-bezier(.4,0,1,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)` transitions and links `[ Grilla ] · [ Listado ] · [ Galería ]`.
2. **Hero Stage & Focal Lead (<div.is-ready> — `197 Historias Ilustradas`)**:
   - DOM & Selectors: Landmark `<div class="is-ready">` presenting display lead `197 Historias Ilustradas` and copy excerpt *"Entre las décadas de 1970 y 1980, tanto Uruguay como Argentina at"* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×872px` mobile) sets `#ffffff` background with `#000000` headline `197 Historias Ilustradas`.
3. **Primary Showcase & Content Grid (<div.px-global> — `Entre las décadas de 1970 y 1980, `)**:
   - DOM & Selectors: Landmark `<div class="px-global">` rendering section `Entre las décadas de 1970 y 1980, tanto Uruguay ` with copy *"Historias Ilustradas"*, asset references (`882aee3e7e5fa64f.css`, `3068344f6b59fc28.css`, `images.prismic.io`, `www.197historiasilustradas.com`), and grid rule `sub { bottom:-.25em }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<div.px-global> — Entre las décadas de 1970 y 1980, )** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 96rem`, `gap: 17px`) on desktop and Single-column vertical stack at `390px` viewport width with `17px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<div.fixed> — `Historias Ilustradas`)**:
   - DOM & Selectors: Landmark `<div class="fixed">` framing `Historias Ilustradas` and `E n t r e l a s d é c a d a s d e 1 9 7 0 y 1 9 ` (*"E n t r e l a s d é c a d a s d e 1 9 7 0 y 1 9 8 0 , t a n t o U"*) with `#f2f2f2` surface cards, `#171717` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<div.fixed> — Historias Ilustradas)** uses `0px` (sharp unrounded corners) radii, `#171717` highlights, and assets (882aee3e7e5fa64f.css, 3068344f6b59fc28.css, images.prismic.io).
5. **Colophon & Global Directory Footer (<footer.top-0> — `https://www.197historiasilustradas.com/`)**:
   - DOM & Selectors: Landmark `<footer class="top-0">` anchoring `197 Historias Ilustradas` footer links (`[ Grilla ] · [ Listado ] · [ Galería ]`), copy *"R e c o r d a r e s v o l v e r a d a r v i d a ; p o r q u "*, and `#c7c7c7` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.top-0> — https://www.197historiasilustradas.com/)** aligns to `96rem` (non-`@media` desktop container stylesheet rule) with `17px` lateral canvas padding with `17px` grid gap and attributes (data-navbar-menu="true", data-active="true", data-menu-item="true").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Entre las décadas de 1970 y 1980, tanto Uruguay como Argentina atravesaron dictadura"*
- Copy Excerpt 2: *"Historias Ilustradas"*
- Copy Excerpt 3: *"E n t r e l a s d é c a d a s d e 1 9 7 0 y 1 9 8 0 , t a n t o U r u g u a y c o..."*
- Copy Excerpt 4: *"R e c o r d a r e s v o l v e r a d a r v i d a ; p o r q u e s o l o l o q u e n..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.4,0,1,1)`, `cubic-bezier(0,0,.2,1)`, `cubic-bezier(.4,0,.2,1)`
- **Extracted Stylesheet Rules (`www-197historiasilustradas-com`)**:
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `table { text-indent:0;border-color:inherit;border-collapse:collapse }`
- `progress { vertical-align:baseline }`
- `textarea { resize:vertical }`
- **Per-Selector Transition Rules**:
- **Selector `#content [data-caption]`**: `transition: opacity 1.6s` extracted from `www-197historiasilustradas-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,1,1)`)**: Governs interactive state transitions across `<header.px-global>` and `<div.px-global>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`) with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-197historiasilustradas-com`)**: Orchestrate `<div.is-ready>` (`197 Historias Ilustradas`, `47px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.4,0,1,1)` and spring `{ stiffness: 210, damping: 28, mass: 0.95 }`.
- **Scroll & Motion Runtime (`www-197historiasilustradas-com`)**: Implement `wheel` progression up to `900px` across `1` chapters via Framer Motion (`motion/react`) + Lenis smooth inertia (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-197historiasilustradas-com`)**: Hero (0%).
- **Hover & State Micro-Physics (`www-197historiasilustradas-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<div.is-ready>` and `<div.px-global>` with `cubic-bezier(.4,0,1,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`www-197historiasilustradas-com`)**: Scaffold internal routes `/archivo` (other, SPA), `/galeria` (other, direct), `/sobre-nosotros` (other, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-197historiasilustradas-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Hero | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Hero | [mobile-step-01.webp](assets/mobile-step-01.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `other` | `https://www.197historiasilustradas.com/archivo` | 197 Historias Ilustradas - Listado | `5346px` | `SPA` (`2176ms`) | [subpage-01-archivo.webp](assets/subpage-01-archivo.webp) |
| `2` | `other` | `https://www.197historiasilustradas.com/galeria` | galeria | `900px` | `direct` (`372ms`) | [subpage-02-galeria.webp](assets/subpage-02-galeria.webp) |
| `3` | `other` | `https://www.197historiasilustradas.com/sobre-nosotros` | Sobre el proyecto | `6950px` | `direct` (`914ms`) | [subpage-03-sobre-nosotros.webp](assets/subpage-03-sobre-nosotros.webp) |

