---
title: "UI Prompt Blueprint: www-gianpaolotucci-com_work-html"
date: 2026-12-27
captured_at: 2026-12-27
target: "www-gianpaolotucci-com_work-html"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier2_webgl
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 3
subpages_crawled: 0
http_status: 200
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#f5f1e7` / `#1f2bd6`)"
---

# UI Design System & Master Generation Blueprint: www-gianpaolotucci-com_work-html

> **Gianpaolo Tucci — Creative Director, Berlin · AI-native experiences** (https://www.gianpaolotucci.com/work.html) — Gianpaolo Tucci is a Berlin-based creative director and experience design director shaping AI-native products, luxury digital experiences...

![Desktop Journey Filmstrip (1280x2484)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Gianpaolo Tucci — Creative Director, Berlin · AI-native experiences** (`https://www.gianpaolotucci.com/work.html`). Gianpaolo Tucci is a Berlin-based creative director and experience design director shaping AI-native products, luxury digital experiences...
- **Capture Provenance**: Live browser capture (`tier2_webgl`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#f5f1e7` / `#1f2bd6`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f5f1e7` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#1f2bd6` accents.
  - **Grounded Typographic Hierarchy**: Uses `Instrument Sans` across display (`Gianpaolo Tucci — Creative Director,`) and body copy, paired with `DM Mono` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 22px`, padding `16px`) with `cubic-bezier(.22,1,.36,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×2484px` (`assets/desktop-journey.webp`, `3` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `16px` lateral canvas padding with `22px` grid gap.
- **Border Radius Scale**: `999px`, `50%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 22px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `16px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (max-width:819px)`, `@media (prefers-reduced-motion:reduce)`, `@media (max-width:820px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f5f1e7` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#fbf9f4` | `.tcard { background: #fbf9f4 }` |
| **Interactive Accent / Highlight** | `#1f2bd6` | `var(--accent)` in `:root` |
| **Secondary / Muted Copy** | `#0d0d0c` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#d5d1c8` | `.tcard { border: #d5d1c8 }` |
| **Variable Token (`--mute`)** | `#6f6b62` | `var(--mute)` in `:root` |
| **Variable Token (`--faint`)** | `#beb9ac` | `var(--faint)` in `:root` |
| **Variable Token (`--sheet`)** | `#f8f5ee` | `var(--sheet)` in `:root` |
| **Variable Token (`--go`)** | `#13a35e` | `var(--go)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--paper` | `#F5F1E7` | Canvas / Surface Token |
| `--ink` | `#0D0D0C` | Typography Ink Token |
| `--mute` | `#6F6B62` | Color / Atmospheric Token |
| `--faint` | `#BEB9AC` | Color / Atmospheric Token |
| `--dot` | `#0D0D0C` | Color / Atmospheric Token |
| `--accent` | `#1F2BD6` | Brand / Palette Token |
| `--sheet` | `#F8F5EE` | Color / Atmospheric Token |
| `--f-display` | `"Instrument Sans","Helvetica Neue",Helvetica,Arial,sans-serif` | Design System Custom Token |
| `--f-serif` | `"Instrument Serif","Times New Roman",Georgia,serif` | Typography / Scale Token |
| `--f-dot` | `"Doto","DM Mono",ui-monospace,monospace` | Design System Custom Token |
| `--f-mono` | `"DM Mono",ui-monospace,"SFMono-Regular",Menlo,monospace` | Typography / Scale Token |
| `--ease` | `cubic-bezier(.22,1,.36,1)` | Motion / Easing Token |
| `--go` | `#13A35E` | Color / Atmospheric Token |
| `--pc` | `#13A35E` | Color / Atmospheric Token |
| `--hl-w` | `500` | Design System Custom Token |
| `--hl-wd` | `"wdth" 100` | Design System Custom Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Instrument Sans`.
- **Primary Body Stack**: `Instrument Sans`.
- **Technical / Metadata Stack**: `DM Mono`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 32px`, `line-height: normal`, `font-weight: 700`); CSS variables `--f-display: "Instrument Sans","Helvetica Neue",Helvetica,Arial,sans-serif`; rule `h1` (`font-size: clamp(72px,16vw,250px)`, `line-height: .84`, `letter-spacing: -.055em`, `font-weight: var(--hl-w)`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 158.4px`, `line-height: 133.056px`, `font-weight: 500`, `letter-spacing: -8.712px`); rule `h2` (`font-size: clamp(64px,11vw,170px)`, `line-height: .84`, `letter-spacing: -.055em`, `font-weight: 500`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 17px`, `line-height: 1.5`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 11px`, `line-height: normal`, `font-weight: 400`, `letter-spacing: 0.22px`); CSS variables `--f-mono: "DM Mono",ui-monospace,"SFMono-Regular",Menlo,monospace`; rule `.mono` (`font-size: 11px`, `letter-spacing: .02em`, `font-weight: 400`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.22,1,.36,1)`, `cubic-bezier(.77,0,.18,1)`, `cubic-bezier(.34,1.56,.64,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.idx`**: `transition: opacity .5s var(--ease)` extracted from `www-gianpaolotucci-com_work-html` stylesheet.
- **Selector `.idx-list button`**: `transition: color .3s,padding .45s var(--ease)` extracted from `www-gianpaolotucci-com_work-html` stylesheet.
- **Selector `.idx-sheet figure`**: `transition: opacity .4s,filter .4s` extracted from `www-gianpaolotucci-com_work-html` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.22,1,.36,1)`)**: Governs interactive state transitions across `<nav.ui>` and `<article.case:nth(2)>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `3` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `WebGL/Canvas`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Gianpaolo Tucci — Creative Director, Berli │
│ ====================================================================== │
│ [ <nav.ui> (1376x150px)               | Overview · Index · Archive · ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <article.case> (w=1440px)                              | │
│ | H1: Gianpaolo Tucci — Creative Director, Berlin                    | │
│ | Substrate: #f5f1e7 | Ink: #000000 | Accent: #1f2bd6                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<article.case:nth(2)>) max-w: 1440px                | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Gianpaolo Tucci is a Berlin- |  | This site needs JavaScript f | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<article.case:nth(3)>) — I’m Gianpaolo Tucci,       | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.mono>       ) | https://www.gianpaolotucci.com/work  │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 22px)       │
│ ====================================================================== │
│ [ HEADER BAR (<nav.ui>                ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<article.case>) — 390px Vertical Lead                  | │
│ | H1: Gianpaolo Tucci — Creative Director, Berlin                    | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<article.case:nth(2)>) — 1-Col Stack               | │
│ | [ Item 1: Gianpaolo Tucci is a Berlin-based creative direc       ] | │
│ | [ Item 2: This site needs JavaScript for its interactive t       ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<article.case:nth(3)>) — 1-Col (I’m Gianpaolo Tucc)  | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.mono>       ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<nav.ui> — `www-gianpaolotucci-com_work-html`)**:
   - Landmark `<nav class="ui tr-ui">` (`1376x150px`) hosting `Gianpaolo Tucci — Creative Director,` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-go="work"`, `data-go="index"`, `data-go="about"`, `data-go="contact"`), and stylesheet rule `button { font:inherit;color:inherit;background:none;border:0;padding:0;cursor:poi... }`.
2. **Hero Stage & Focal Lead (<article.case> — `Gianpaolo Tucci — Creative Directo`)**:
   - Landmark `<article class="case">` presenting display lead `Gianpaolo Tucci — Creative Director, Berlin` and copy excerpt *"Gianpaolo Tucci is a Berlin-based creative director and experienc"* over `#f5f1e7` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<article.case:nth(2)> — `Gianpaolo Tucci is a Berlin-based `)**:
   - Landmark `<article class="case">` rendering section `Gianpaolo Tucci is a Berlin-based creative direc` with copy *"This site needs JavaScript for its interactive timeline. Contact:"*, asset references (`site.webmanifest`, `portrait.jpg`, `fonts.googleapis.com`, `fonts.gstatic.com`), and grid rule `img { max-width:100% }`.
4. **Interactive Detail & Feature Matrix (<article.case:nth(3)> — `This site needs JavaScript for its`)**:
   - Landmark `<article class="case">` framing `This site needs JavaScript for its interactive t` and `I’m Gianpaolo Tucci, a creative director and exp` (*"I’m Gianpaolo Tucci, a creative director and experience design di"*) with `#fbf9f4` surface cards, `#1f2bd6` accents, and `.mono { font-family:var(--f-mono);font-size:11px;letter-spacing:.02em;text-trans... }`.
5. **Colophon & Global Directory Footer (<footer.mono> — `https://www.gianpaolotucci.com/work.html`)**:
   - Landmark `<footer class="mono">` anchoring `Gianpaolo Tucci — Creative Direc` footer links (`Overview · Index · Archive · About · Contact`), copy *"I was a principal designer at Nokia and HERE, shaping locati"*, and `#d5d1c8` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Index` · sticky/fixed elements: `5`
- **Step 02** (`y=0px`, `20%`): Active landmark `Index` · sticky/fixed elements: `5`
- **Step 03** (`y=0px`, `40%`): Active landmark `Index` · sticky/fixed elements: `5`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-gianpaolotucci-com_work-html (Gianpaolo Tucci — Creative Director, Berlin · AI-native experiences)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-gianpaolotucci-com_work-html` (**Gianpaolo Tucci — Creative Director, Berlin · AI-native experiences** — `https://www.gianpaolotucci.com/work.html`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#f5f1e7` / `#1f2bd6`).
- **Identity & Domain Context**: Gianpaolo Tucci is a Berlin-based creative director and experience design director shaping AI-native products, luxury digital experiences...
- **Primary Substrate**: `#f5f1e7` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#1f2bd6`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f5f1e7` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#1f2bd6` accents.
  - **Grounded Typographic Hierarchy**: Uses `Instrument Sans` across display (`Gianpaolo Tucci — Creative Director,`) and body copy, paired with `DM Mono` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 22px`, padding `16px`) with `cubic-bezier(.22,1,.36,1)` easing and HTML5 `<canvas>` Interactive Viewport Surface.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-gianpaolotucci-com_work-html` in your global stylesheet:

:root {
  /* Gianpaolo Tucci — Creative Director, Berlin · AI-native experiences (www-gianpaolotucci-com_work-html) — Live-Grounded CSS Variables */
  --paper: #F5F1E7; /* Canvas / Surface Token (www-gianpaolotucci-com_work-html) */
  --ink: #0D0D0C; /* Typography Ink Token (www-gianpaolotucci-com_work-html) */
  --mute: #6F6B62; /* Color / Atmospheric Token (www-gianpaolotucci-com_work-html) */
  --faint: #BEB9AC; /* Color / Atmospheric Token (www-gianpaolotucci-com_work-html) */
  --dot: #0D0D0C; /* Color / Atmospheric Token (www-gianpaolotucci-com_work-html) */
  --accent: #1F2BD6; /* Brand / Palette Token (www-gianpaolotucci-com_work-html) */
  --sheet: #F8F5EE; /* Color / Atmospheric Token (www-gianpaolotucci-com_work-html) */
  --f-display: "Instrument Sans","Helvetica Neue",Helvetica,Arial,sans-serif; /* Design System Custom Token (www-gianpaolotucci-com_work-html) */
  --f-serif: "Instrument Serif","Times New Roman",Georgia,serif; /* Typography / Scale Token (www-gianpaolotucci-com_work-html) */
  --f-dot: "Doto","DM Mono",ui-monospace,monospace; /* Design System Custom Token (www-gianpaolotucci-com_work-html) */
  --f-mono: "DM Mono",ui-monospace,"SFMono-Regular",Menlo,monospace; /* Typography / Scale Token (www-gianpaolotucci-com_work-html) */
  --ease: cubic-bezier(.22,1,.36,1); /* Motion / Easing Token (www-gianpaolotucci-com_work-html) */
  --go: #13A35E; /* Color / Atmospheric Token (www-gianpaolotucci-com_work-html) */
  --pc: #13A35E; /* Color / Atmospheric Token (www-gianpaolotucci-com_work-html) */
  --hl-w: 500; /* Design System Custom Token (www-gianpaolotucci-com_work-html) */
  --hl-wd: "wdth" 100; /* Design System Custom Token (www-gianpaolotucci-com_work-html) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#f5f1e7` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#fbf9f4` — grounded in `.tcard { background: #fbf9f4 }`
- **Interactive Accent / Highlight**: `#1f2bd6` — grounded in `var(--accent)` in `:root`
- **Secondary / Muted Copy**: `#0d0d0c` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#d5d1c8` — grounded in `.tcard { border: #d5d1c8 }`
- **Variable Token (`--mute`)**: `#6f6b62` — grounded in `var(--mute)` in `:root`
- **Variable Token (`--faint`)**: `#beb9ac` — grounded in `var(--faint)` in `:root`
- **Variable Token (`--sheet`)**: `#f8f5ee` — grounded in `var(--sheet)` in `:root`
- **Variable Token (`--go`)**: `#13a35e` — grounded in `var(--go)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×2484px` (multi-frame vertical journey filmstrip (2484px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `16px` lateral canvas padding with `22px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 22px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `16px` horizontal padding
- **Media Queries**: `@media (max-width:819px)`, `@media (prefers-reduced-motion:reduce)`, `@media (max-width:820px)`
- **Corner Radii**: `999px`, `50%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Instrument Sans`
- **Body Font Stack**: `Instrument Sans`
- **Monospace / Technical Font Stack**: `DM Mono`
- **H1 Display Rule**: live computed `h1` (`font-size: 32px`, `line-height: normal`, `font-weight: 700`); CSS variables `--f-display: "Instrument Sans","Helvetica Neue",Helvetica,Arial,sans-serif`; rule `h1` (`font-size: clamp(72px,16vw,250px)`, `line-height: .84`, `letter-spacing: -.055em`, `font-weight: var(--hl-w)`)
- **H2 Section Rule**: live computed `h2` (`font-size: 158.4px`, `line-height: 133.056px`, `font-weight: 500`, `letter-spacing: -8.712px`); rule `h2` (`font-size: clamp(64px,11vw,170px)`, `line-height: .84`, `letter-spacing: -.055em`, `font-weight: 500`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 17px`, `line-height: 1.5`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 11px`, `line-height: normal`, `font-weight: 400`, `letter-spacing: 0.22px`); CSS variables `--f-mono: "DM Mono",ui-monospace,"SFMono-Regular",Menlo,monospace`; rule `.mono` (`font-size: 11px`, `letter-spacing: .02em`, `font-weight: 400`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-gianpaolotucci-com_work-html` (`Gianpaolo Tucci — Creative Director, Berlin · AI-native experiences`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<nav.ui> — `www-gianpaolotucci-com_work-html`)**:
   - DOM & Selectors: Landmark `<nav class="ui tr-ui">` (`1376x150px`) hosting `Gianpaolo Tucci — Creative Director,` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-go="work"`, `data-go="index"`, `data-go="about"`, `data-go="contact"`), and stylesheet rule `button { font:inherit;color:inherit;background:none;border:0;padding:0;cursor:poi... }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<nav.ui> — www-gianpaolotucci-com_work-html)** (`www-gianpaolotucci-com_work-html`) adapts across `@media (max-width:819px)`, `@media (prefers-reduced-motion:reduce)`, `@media (max-width:820px)` with `cubic-bezier(.22,1,.36,1)`, `cubic-bezier(.77,0,.18,1)`, `cubic-bezier(.34,1.56,.64,1)` transitions and links `Overview · Index · Archive · About · Contact`.
2. **Hero Stage & Focal Lead (<article.case> — `Gianpaolo Tucci — Creative Directo`)**:
   - DOM & Selectors: Landmark `<article class="case">` presenting display lead `Gianpaolo Tucci — Creative Director, Berlin` and copy excerpt *"Gianpaolo Tucci is a Berlin-based creative director and experienc"* over `#f5f1e7` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×2484px` desktop / `390×872px` mobile) sets `#f5f1e7` background with `#000000` headline `Gianpaolo Tucci — Creative Director, Berlin`.
3. **Primary Showcase & Content Grid (<article.case:nth(2)> — `Gianpaolo Tucci is a Berlin-based `)**:
   - DOM & Selectors: Landmark `<article class="case">` rendering section `Gianpaolo Tucci is a Berlin-based creative direc` with copy *"This site needs JavaScript for its interactive timeline. Contact:"*, asset references (`site.webmanifest`, `portrait.jpg`, `fonts.googleapis.com`, `fonts.gstatic.com`), and grid rule `img { max-width:100% }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<article.case:nth(2)> — Gianpaolo Tucci is a Berlin-based )** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 22px`) on desktop and Single-column vertical stack at `390px` viewport width with `16px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<article.case:nth(3)> — `This site needs JavaScript for its`)**:
   - DOM & Selectors: Landmark `<article class="case">` framing `This site needs JavaScript for its interactive t` and `I’m Gianpaolo Tucci, a creative director and exp` (*"I’m Gianpaolo Tucci, a creative director and experience design di"*) with `#fbf9f4` surface cards, `#1f2bd6` accents, and `.mono { font-family:var(--f-mono);font-size:11px;letter-spacing:.02em;text-trans... }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<article.case:nth(3)> — This site needs JavaScript for its)** uses `999px`, `50%` radii, `#1f2bd6` highlights, and assets (site.webmanifest, portrait.jpg, fonts.googleapis.com).
5. **Colophon & Global Directory Footer (<footer.mono> — `https://www.gianpaolotucci.com/work.html`)**:
   - DOM & Selectors: Landmark `<footer class="mono">` anchoring `Gianpaolo Tucci — Creative Direc` footer links (`Overview · Index · Archive · About · Contact`), copy *"I was a principal designer at Nokia and HERE, shaping locati"*, and `#d5d1c8` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.mono> — https://www.gianpaolotucci.com/work.html)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `16px` lateral canvas padding with `22px` grid gap and attributes (data-go="work", data-go="index", data-go="about").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Gianpaolo Tucci is a Berlin-based creative director and experience design director..."*
- Copy Excerpt 2: *"This site needs JavaScript for its interactive timeline. Contact: gianpaolo.tucci@..."*
- Copy Excerpt 3: *"I’m Gianpaolo Tucci, a creative director and experience design director based in B..."*
- Copy Excerpt 4: *"I was a principal designer at Nokia and HERE, shaping location-based applications..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.22,1,.36,1)`, `cubic-bezier(.77,0,.18,1)`, `cubic-bezier(.34,1.56,.64,1)`
- **Extracted Stylesheet Rules (`www-gianpaolotucci-com_work-html`)**:
- `button { font:inherit;color:inherit;background:none;border:0;padding:0;cursor:poi... }`
- `img { max-width:100% }`
- `.mono { font-family:var(--f-mono);font-size:11px;letter-spacing:.02em;text-trans... }`
- `.idx.on { opacity:1;pointer-events:auto }`
- `body.idx-open .story { opacity:0;pointer-events:none }`
- **Per-Selector Transition Rules**:
- **Selector `.idx`**: `transition: opacity .5s var(--ease)` extracted from `www-gianpaolotucci-com_work-html` stylesheet.
- **Selector `.idx-list button`**: `transition: color .3s,padding .45s var(--ease)` extracted from `www-gianpaolotucci-com_work-html` stylesheet.
- **Selector `.idx-sheet figure`**: `transition: opacity .4s,filter .4s` extracted from `www-gianpaolotucci-com_work-html` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.22,1,.36,1)`)**: Governs interactive state transitions across `<nav.ui>` and `<article.case:nth(2)>`.
- **Runtime Interaction Engine**: Integrates HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-gianpaolotucci-com_work-html`)**: Orchestrate `<article.case>` (`Gianpaolo Tucci — Creative Direct...`, `32.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.22,1,.36,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`www-gianpaolotucci-com_work-html`)**: Implement `wheel` progression up to `900px` across `3` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-gianpaolotucci-com_work-html`)**: Index (0%) -> Index (20%) -> Index (40%).
- **Hover & State Micro-Physics (`www-gianpaolotucci-com_work-html`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<article.case>` and `<article.case:nth(2)>` with `cubic-bezier(.22,1,.36,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-gianpaolotucci-com_work-html`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Index | `5` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `0px` | `20%` | Index | `5` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `0px` | `40%` | Index | `5` | [desktop-step-03.webp](assets/desktop-step-03.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Index | [mobile-step-01.webp](assets/mobile-step-01.webp) |

