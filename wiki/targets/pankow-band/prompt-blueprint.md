---
title: "UI Prompt Blueprint: pankow-band"
date: 2026-12-27
captured_at: 2026-12-27
target: "pankow-band"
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
archetype: "Light-Substrate Editorial & Modular Grid System (`#e3bd8e` canvas, `#000000` ink, `#b52f0e` accent)"
---

# UI Design System & Master Generation Blueprint: pankow-band

> **Die Pankow Zeitmaschine - Website der Berliner Rockband PANKOW** (https://pankow.band) — Die PANKOW Zeitmaschine ist die Band-Website der Rolling Stones des Ostens mit Diskografie, Videos, Chronik, Fangeschichten und Bildern a...

![Desktop Journey Filmstrip (1280x4968)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Die Pankow Zeitmaschine - Website der Berliner Rockband PANKOW** (`https://pankow.band`). Die PANKOW Zeitmaschine ist die Band-Website der Rolling Stones des Ostens mit Diskografie, Videos, Chronik, Fangeschichten und Bildern a...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#e3bd8e` canvas, `#000000` ink, `#b52f0e` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#e3bd8e` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#b52f0e` accents.
  - **Grounded Typographic Hierarchy**: Uses `Poppins` across display (`Die Pankow-Zeitmaschine`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `100vw` container bounds (`gap: 0.5rem`, padding `0.75rem`) with `cubic-bezier(0.25,0.1,0.25,1)` easing and GSAP Timeline & ScrollTrigger.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×4968px` (`assets/desktop-journey.webp`, `6` keyframes up to `y=3981px` / doc `4881px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `100vw` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `0.75rem` lateral canvas padding with `0.5rem` grid gap.
- **Border Radius Scale**: `10px`, `5px`, `12px`, `0.25rem`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 100vw`, `gap: 0.5rem`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `0.75rem` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-height: 52rem)`, `@media (max-width: 600px)`, `@media (prefers-reduced-motion: reduce)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#e3bd8e` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `nav` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffffff` | `.bilder-card { background: #ffffff }` |
| **Interactive Accent / Highlight** | `#b52f0e` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#080808` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#dddddd` | `var(--zeitmaschine-card-border)` in `:root` |
| **Variable Token (`--farbe-schrift-auf-dunkel`)** | `#fff7ee` | `var(--farbe-schrift-auf-dunkel)` in `:root` |
| **Variable Token (`--farbe-fokus`)** | `#b82608` | `var(--farbe-fokus)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--farbe-schrift-auf-dunkel` | `#fff7ee` | Color / Atmospheric Token |
| `--farbe-schrift-auf-hell` | `#080808` | Color / Atmospheric Token |
| `--farbe-link` | `rgba(181, 47, 14, 0.7)` | Typography Ink Token |
| `--farbe-link-auf-dunkel` | `rgb(185, 93, 71)` | Typography Ink Token |
| `--farbe-fokus` | `#B82608` | Color / Atmospheric Token |
| `--farbe-headline` | `rgba(181, 47, 14, 0.8)` | Color / Atmospheric Token |
| `--zeitmaschine-card-passive-mehr-bg` | `rgba(255, 255, 255, 0.3)` | Canvas / Surface Token |
| `--zeitmaschine-card-active-mehr-bg` | `rgba(181, 47, 14, 0.3)` | Canvas / Surface Token |
| `--overlay-article-bg` | `rgba(181, 47, 14, 0.2)` | Canvas / Surface Token |
| `--overlay-nav-elemente-color-lightbg` | `rgba(181, 47, 14, 0.6)` | Canvas / Surface Token |
| `--overlay-nav-elemente-color-darkbg` | `rgba(246, 100, 64, 0.4)` | Canvas / Surface Token |
| `--zeitmaschine-card-border` | `#ddd` | Elevation / Border Token |
| `--zeitmaschine-card-active-weniger-bg` | `url("../bgs/zeitmaschine/pankow-card-bg-weniger-active.jpg")` | Canvas / Surface Token |
| `--zeitmaschine-card-passive-weniger-bg` | `url("../bgs/zeitmaschine/pankow-card-bg-weniger-passive.jpg")` | Canvas / Surface Token |
| `--menu-width-closed` | `6rem` | Layout / Spatial Grid Token |
| `--menu-width-open` | `400px` | Layout / Spatial Grid Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Poppins`.
- **Primary Body Stack**: `Poppins`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 32px`, `line-height: normal`, `font-weight: 700`); rule `h1` (`font-size: clamp(2rem, 5vw, 3rem)`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 80px`, `line-height: 96px`, `font-weight: 400`, `letter-spacing: -6.4px`); rule `h2` (`font-size: clamp(1.2rem, 2.2vw, 2rem)`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 500`); rule `p` (`font-size: clamp(1.05rem, 2vw, 1.35rem)`, `line-height: 1.55`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 19.2px`, `line-height: normal`, `font-weight: 400`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.25,0.1,0.25,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.main-menu-shell`**: `transition: width 0.1s ease 0.5s, height 0.1s ease 0.5s` extracted from `pankow-band` stylesheet.
- **Selector `.main-menu-shell img`**: `transition: opacity 0.4s ease 0.1s` extracted from `pankow-band` stylesheet.
- **Selector `.main-menu-panel`**: `transition: visibility 0s linear 1.5s, opacity 0.3s ease 0.2s` extracted from `pankow-band` stylesheet.
- **Standard CSS Easing (`cubic-bezier(0.25,0.1,0.25,1)`)**: Default timing curve (no custom `cubic-bezier()` declared in captured CSS).
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `4881px`, deepest scrollY reached `3981px` across `6` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `GSAP/ScrollTrigger`.
- **Route Transition Architecture**: First internal navigation (`/album/pankow-album-kille-kille.html`) measured as `direct` in `771ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Die Pankow Zeitmaschine - Website der Berl │
│ ====================================================================== │
│ [ <header.font-global> (96x80px)      | Overview · Index · Archive · ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.hero> (w=1440px)                              | │
│ | H1: Die Pankow-Zeitmaschine                                        | │
│ | Substrate: #e3bd8e | Ink: #000000 | Accent: #b52f0e                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.info>) max-w: 100vw                        | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Willkommen auf der Website d |  | Deine Technik ist leider zu  | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.zeitmaschine-comp) — Hans im Glück         | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.main-menu>  ) | https://pankow.band                  │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 0.5rem)     │
│ ====================================================================== │
│ [ HEADER BAR (<header.font-global>    ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.hero>) — 390px Vertical Lead                  | │
│ | H1: Die Pankow-Zeitmaschine                                        | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.info>) — 1-Col Stack                      | │
│ | [ Item 1: Willkommen auf der Website der Band PANKOW (1981-...   ] | │
│ | [ Item 2: Deine Technik ist leider zu alt oder Du lässt kei...   ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.zeitmaschine-co) — 1-Col (Hans im Glück)    | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.main-menu>  ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.font-global> — `pankow-band`)**:
   - Landmark `<header class="font-global">` (`96x80px`) hosting `Die Pankow Zeitmaschine - Website de` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-zeitmaschine-compat`, `data-zeitmaschine-loader`, `data-zeitmaschine-loader-text`, `data-zeitmaschine-loader-percent`), and stylesheet rule `.palette0 { font-palette: --palette0; color: currentColor; }`.
2. **Hero Stage & Focal Lead (<section.hero> — `Die Pankow-Zeitmaschine`)**:
   - Landmark `<section class="hero">` presenting display lead `Die Pankow-Zeitmaschine` and copy excerpt *"Ich habe mir einen Ort gewünscht, an dem man sich an die Band PAN"* over `#e3bd8e` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.info> — `Willkommen auf der Website der Ban`)**:
   - Landmark `<section class="info inhalts-section">` rendering section `Willkommen auf der Website der Band PANKOW (1981-...` with copy *"Mein Dank geht an Monika Herold von SoulSite Design für die Zusam"*, asset references (`rubik-dirt-v2-latin-regular.woff2`, `pankow-hero-grunge-overlay-unten....`, `major.css`, `icons.css`), and grid rule `.icon-mouse-scroll--fill:before { content: "\101b0"; }`.
4. **Interactive Detail & Feature Matrix (<section.zeitmaschine-compat-message> — `Deine Technik ist leider zu alt od`)**:
   - Landmark `<section class="zeitmaschine-compat-message">` framing `Deine Technik ist leider zu alt oder Du lässt kei...` and `Hans im Glück` (*"Stöbere mit der Zeitmaschine durch die Band-Historie, alle Alben "*) with `#ffffff` surface cards, `#b52f0e` accents, and `.icon-mouse-scroll:before { content: "\f73d"; }`.
5. **Colophon & Global Directory Footer (<footer.main-menu> — `https://pankow.band`)**:
   - Landmark `<footer class="main-menu">` anchoring `Die Pankow Zeitmaschine - Websit` footer links (`Overview · Index · Archive · About · Contact`), copy *"Deshalb kann die Zeitmaschine hier nicht richtig angezeigt u"*, and `#dddddd` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Pankow Website-Hero mit Hintergrundvideo und Logo` · sticky/fixed elements: `2`
- **Step 02** (`y=850px`, `21%`): Active landmark `Willkommen auf der Website der Band PANKOW (1981-...` · sticky/fixed elements: `2`
- **Step 03** (`y=1700px`, `43%`): Active landmark `Willkommen auf der Website der Band PANKOW (1981-...` · sticky/fixed elements: `2`
- **Step 04** (`y=2550px`, `64%`): Active landmark `ALBEN` · sticky/fixed elements: `2`
- **Step 05** (`y=3400px`, `85%`): Active landmark `Trauer um Wolfgang Schubert` · sticky/fixed elements: `2`
- **Step 06** (`y=3981px`, `100%`): Active landmark `Footer / Bottom` · sticky/fixed elements: `2`

### Multi-Page Internal Route Map
- **Detail Route (`/album/pankow-album-kille-kille.html`)**: `https://pankow.band/album/pankow-album-kille-kille.html` — H1: `PANKOW - Kille Kille (1983) · PANKOW Diskographie`, scrollHeight `1027px`, transition `direct` (`771ms`)
- **Detail Route (`/album/pankow-album-hans-im-glueck.html`)**: `https://pankow.band/album/pankow-album-hans-im-glueck.html` — H1: `PANKOW - Hans im Glück (1984) · PANKOW Diskographie`, scrollHeight `1027px`, transition `direct` (`499ms`)
- **Detail Route (`/album/pankow-album-keine-stars.html`)**: `https://pankow.band/album/pankow-album-keine-stars.html` — H1: `PANKOW - Keine Stars (1986) · PANKOW Diskographie`, scrollHeight `1027px`, transition `direct` (`229ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: pankow-band (Die Pankow Zeitmaschine - Website der Berliner Rockband PANKOW)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `pankow-band` (**Die Pankow Zeitmaschine - Website der Berliner Rockband PANKOW** — `https://pankow.band`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#e3bd8e` canvas, `#000000` ink, `#b52f0e` accent).
- **Identity & Domain Context**: Die PANKOW Zeitmaschine ist die Band-Website der Rolling Stones des Ostens mit Diskografie, Videos, Chronik, Fangeschichten und Bildern a...
- **Primary Substrate**: `#e3bd8e` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#b52f0e`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#e3bd8e` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#b52f0e` accents.
  - **Grounded Typographic Hierarchy**: Uses `Poppins` across display (`Die Pankow-Zeitmaschine`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `100vw` container bounds (`gap: 0.5rem`, padding `0.75rem`) with `cubic-bezier(0.25,0.1,0.25,1)` easing and GSAP Timeline & ScrollTrigger.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `pankow-band` in your global stylesheet:

:root {
  /* Die Pankow Zeitmaschine - Website der Berliner Rockband PANKOW (pankow-band) — Live-Grounded CSS Variables */
  --farbe-schrift-auf-dunkel: #fff7ee; /* Color / Atmospheric Token (pankow-band) */
  --farbe-schrift-auf-hell: #080808; /* Color / Atmospheric Token (pankow-band) */
  --farbe-link: rgba(181, 47, 14, 0.7); /* Typography Ink Token (pankow-band) */
  --farbe-link-auf-dunkel: rgb(185, 93, 71); /* Typography Ink Token (pankow-band) */
  --farbe-fokus: #B82608; /* Color / Atmospheric Token (pankow-band) */
  --farbe-headline: rgba(181, 47, 14, 0.8); /* Color / Atmospheric Token (pankow-band) */
  --zeitmaschine-card-passive-mehr-bg: rgba(255, 255, 255, 0.3); /* Canvas / Surface Token (pankow-band) */
  --zeitmaschine-card-active-mehr-bg: rgba(181, 47, 14, 0.3); /* Canvas / Surface Token (pankow-band) */
  --overlay-article-bg: rgba(181, 47, 14, 0.2); /* Canvas / Surface Token (pankow-band) */
  --overlay-nav-elemente-color-lightbg: rgba(181, 47, 14, 0.6); /* Canvas / Surface Token (pankow-band) */
  --overlay-nav-elemente-color-darkbg: rgba(246, 100, 64, 0.4); /* Canvas / Surface Token (pankow-band) */
  --zeitmaschine-card-border: #ddd; /* Elevation / Border Token (pankow-band) */
  --zeitmaschine-card-active-weniger-bg: url("../bgs/zeitmaschine/pankow-card-bg-weniger-active.jpg"); /* Canvas / Surface Token (pankow-band) */
  --zeitmaschine-card-passive-weniger-bg: url("../bgs/zeitmaschine/pankow-card-bg-weniger-passive.jpg"); /* Canvas / Surface Token (pankow-band) */
  --menu-width-closed: 6rem; /* Layout / Spatial Grid Token (pankow-band) */
  --menu-width-open: 400px; /* Layout / Spatial Grid Token (pankow-band) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#e3bd8e` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `nav` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#ffffff` — grounded in `.bilder-card { background: #ffffff }`
- **Interactive Accent / Highlight**: `#b52f0e` — grounded in live computed `a` `color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#080808` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#dddddd` — grounded in `var(--zeitmaschine-card-border)` in `:root`
- **Variable Token (`--farbe-schrift-auf-dunkel`)**: `#fff7ee` — grounded in `var(--farbe-schrift-auf-dunkel)` in `:root`
- **Variable Token (`--farbe-fokus`)**: `#b82608` — grounded in `var(--farbe-fokus)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×4968px` (multi-frame vertical journey filmstrip (4968px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `100vw` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `0.75rem` lateral canvas padding with `0.5rem` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 100vw`, `gap: 0.5rem`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `0.75rem` horizontal padding
- **Media Queries**: `@media (min-height: 52rem)`, `@media (max-width: 600px)`, `@media (prefers-reduced-motion: reduce)`
- **Corner Radii**: `10px`, `5px`, `12px`, `0.25rem`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Poppins`
- **Body Font Stack**: `Poppins`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 32px`, `line-height: normal`, `font-weight: 700`); rule `h1` (`font-size: clamp(2rem, 5vw, 3rem)`)
- **H2 Section Rule**: live computed `h2` (`font-size: 80px`, `line-height: 96px`, `font-weight: 400`, `letter-spacing: -6.4px`); rule `h2` (`font-size: clamp(1.2rem, 2.2vw, 2rem)`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 500`); rule `p` (`font-size: clamp(1.05rem, 2vw, 1.35rem)`, `line-height: 1.55`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 19.2px`, `line-height: normal`, `font-weight: 400`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `pankow-band` (`Die Pankow Zeitmaschine - Website der Berliner Rockband PANKOW`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.font-global> — `pankow-band`)**:
   - DOM & Selectors: Landmark `<header class="font-global">` (`96x80px`) hosting `Die Pankow Zeitmaschine - Website de` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-zeitmaschine-compat`, `data-zeitmaschine-loader`, `data-zeitmaschine-loader-text`, `data-zeitmaschine-loader-percent`), and stylesheet rule `.palette0 { font-palette: --palette0; color: currentColor; }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.font-global> — pankow-band)** (`pankow-band`) adapts across `@media (min-height: 52rem)`, `@media (max-width: 600px)`, `@media (prefers-reduced-motion: reduce)` with `cubic-bezier(0.25,0.1,0.25,1)` transitions and links `Overview · Index · Archive · About · Contact`.
2. **Hero Stage & Focal Lead (<section.hero> — `Die Pankow-Zeitmaschine`)**:
   - DOM & Selectors: Landmark `<section class="hero">` presenting display lead `Die Pankow-Zeitmaschine` and copy excerpt *"Ich habe mir einen Ort gewünscht, an dem man sich an die Band PAN"* over `#e3bd8e` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×4968px` desktop / `390×2616px` mobile) sets `#e3bd8e` background with `#000000` headline `Die Pankow-Zeitmaschine`.
3. **Primary Showcase & Content Grid (<section.info> — `Willkommen auf der Website der Ban`)**:
   - DOM & Selectors: Landmark `<section class="info inhalts-section">` rendering section `Willkommen auf der Website der Band PANKOW (1981-...` with copy *"Mein Dank geht an Monika Herold von SoulSite Design für die Zusam"*, asset references (`rubik-dirt-v2-latin-regular.woff2`, `pankow-hero-grunge-overlay-unten....`, `major.css`, `icons.css`), and grid rule `.icon-mouse-scroll--fill:before { content: "\101b0"; }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.info> — Willkommen auf der Website der Ban)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 100vw`, `gap: 0.5rem`) on desktop and Single-column vertical stack at `390px` viewport width with `0.75rem` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.zeitmaschine-compat-message> — `Deine Technik ist leider zu alt od`)**:
   - DOM & Selectors: Landmark `<section class="zeitmaschine-compat-message">` framing `Deine Technik ist leider zu alt oder Du lässt kei...` and `Hans im Glück` (*"Stöbere mit der Zeitmaschine durch die Band-Historie, alle Alben "*) with `#ffffff` surface cards, `#b52f0e` accents, and `.icon-mouse-scroll:before { content: "\f73d"; }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.zeitmaschine-compat-message> — Deine Technik ist leider zu alt od)** uses `10px`, `5px`, `12px`, `0.25rem` radii, `#b52f0e` highlights, and assets (rubik-dirt-v2-latin-regular.woff2, pankow-hero-grunge-overlay-unten...., major.css).
5. **Colophon & Global Directory Footer (<footer.main-menu> — `https://pankow.band`)**:
   - DOM & Selectors: Landmark `<footer class="main-menu">` anchoring `Die Pankow Zeitmaschine - Websit` footer links (`Overview · Index · Archive · About · Contact`), copy *"Deshalb kann die Zeitmaschine hier nicht richtig angezeigt u"*, and `#dddddd` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.main-menu> — https://pankow.band)** aligns to `100vw` (non-`@media` desktop container stylesheet rule) with `0.75rem` lateral canvas padding with `0.5rem` grid gap and attributes (data-zeitmaschine-compat, data-zeitmaschine-loader, data-zeitmaschine-loader-text).

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Ich habe mir einen Ort gewünscht, an dem man sich an die Band PANKOW erinnern kann..."*
- Copy Excerpt 2: *"Mein Dank geht an Monika Herold von SoulSite Design für die Zusammenarbeit und fre..."*
- Copy Excerpt 3: *"Stöbere mit der Zeitmaschine durch die Band-Historie, alle Alben und legendäre Liv..."*
- Copy Excerpt 4: *"Deshalb kann die Zeitmaschine hier nicht richtig angezeigt und benutzt werden. Bit..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.25,0.1,0.25,1)`
- **Extracted Stylesheet Rules (`pankow-band`)**:
- `.palette0 { font-palette: --palette0; color: currentColor; }`
- `.icon-mouse-scroll--fill:before { content: "\101b0"; }`
- `.icon-mouse-scroll:before { content: "\f73d"; }`
- `.icon-caret-circle-up-down--fill:... { content: "\f03c"; }`
- `.icon-chevrons-up-down:before { content: "\f51e"; }`
- **Per-Selector Transition Rules**:
- **Selector `.main-menu-shell`**: `transition: width 0.1s ease 0.5s, height 0.1s ease 0.5s` extracted from `pankow-band` stylesheet.
- **Selector `.main-menu-shell img`**: `transition: opacity 0.4s ease 0.1s` extracted from `pankow-band` stylesheet.
- **Selector `.main-menu-panel`**: `transition: visibility 0s linear 1.5s, opacity 0.3s ease 0.2s` extracted from `pankow-band` stylesheet.
- **Standard CSS Easing (`cubic-bezier(0.25,0.1,0.25,1)`)**: Default timing curve (no custom `cubic-bezier()` declared in captured CSS).
- **Runtime Interaction Engine**: Integrates GSAP Timeline & ScrollTrigger with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`pankow-band`)**: Orchestrate `<section.hero>` (`Die Pankow-Zeitmaschine`, `32.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.25,0.1,0.25,1)` and spring `{ stiffness: 260, damping: 26, mass: 0.85 }`.
- **Scroll & Motion Runtime (`pankow-band`)**: Implement `native` progression up to `4881px` across `6` chapters via GSAP + ScrollTrigger paired with Framer Motion (`motion/react`) UI states (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`pankow-band`)**: Pankow Website-Hero mit Hin... (0%) -> Willkommen auf der Website... (21%) -> Willkommen auf der Website... (43%) -> ALBEN (64%) -> Trauer um Wolfgang Schubert (85%) -> Footer / Bottom (100%).
- **Hover & State Micro-Physics (`pankow-band`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.hero>` and `<section.info>` with `cubic-bezier(0.25,0.1,0.25,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`pankow-band`)**: Scaffold internal routes `/album/pankow-album-kille-kille.html` (detail, direct), `/album/pankow-album-hans-im-glueck.html` (detail, direct), `/album/pankow-album-keine-stars.html` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `pankow-band`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Pankow Website-Hero mit Hintergrundvideo und... | `2` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `21%` | Willkommen auf der Website der Band PANKOW (1... | `2` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `43%` | Willkommen auf der Website der Band PANKOW (1... | `2` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2550px` | `64%` | ALBEN | `2` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `3400px` | `85%` | Trauer um Wolfgang Schubert | `2` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `3981px` | `100%` | Footer / Bottom | `2` | [desktop-step-06.webp](assets/desktop-step-06.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Pankow Website-Hero mit Hintergrundvideo... | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `1982px` | `50%` | #zeitmaschine | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `3964px` | `100%` | Footer / Bottom | [mobile-step-03.webp](assets/mobile-step-03.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `detail` | `https://pankow.band/album/pankow-album-kille-kille.html` | PANKOW - Kille Kille (1983) · PANKOW... | `1027px` | `direct` (`771ms`) | [subpage-01-album-pankow-album-kille-kille-html.webp](assets/subpage-01-album-pankow-album-kille-kille-html.webp) |
| `2` | `detail` | `https://pankow.band/album/pankow-album-hans-im-glueck.html` | PANKOW - Hans im Glück (1984) · PANKO... | `1027px` | `direct` (`499ms`) | [subpage-02-album-pankow-album-hans-im-glueck-ht.webp](assets/subpage-02-album-pankow-album-hans-im-glueck-ht.webp) |
| `3` | `detail` | `https://pankow.band/album/pankow-album-keine-stars.html` | PANKOW - Keine Stars (1986) · PANKOW... | `1027px` | `direct` (`229ms`) | [subpage-03-album-pankow-album-keine-stars-html.webp](assets/subpage-03-album-pankow-album-keine-stars-html.webp) |

