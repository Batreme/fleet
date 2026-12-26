---
title: "UI Prompt Blueprint: jetalto-com"
date: 2026-12-23
captured_at: 2026-12-23
target: "jetalto-com"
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
archetype: "Light-Substrate Editorial & Modular Grid System (`#faf7f2` canvas, `#000000` ink, `#000080` accent)"
---

# UI Design System & Master Generation Blueprint: jetalto-com

> **JetALto, Private Jet Charter · Fly Anywhere, On Your Schedule** (https://jetalto.com/) — Instant private jet charter quotes from vetted operators. On-demand flights to 5,000+ airports worldwide. Empty-leg alerts, transparent p...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **JetALto, Private Jet Charter · Fly Anywhere, On Your Schedule** (`https://jetalto.com/`). Instant private jet charter quotes from vetted operators. On-demand flights to 5,000+ airports worldwide. Empty-leg alerts, transparent p...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-23`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#faf7f2` canvas, `#000000` ink, `#000080` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#faf7f2` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#000080` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Cormorant Garamond` for display copy (`Private Jet Charters`) with `Inter` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `1192px` container bounds (`gap: 32px`, padding `136px`) with `cubic-bezier(.2,.7,.2,1)` easing.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=14400px` / doc `17478px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1192px` (measured widest bounded `<section>` landmark width on `1440px` desktop).
- **Canvas Lateral Padding & Spacing**: `136px` lateral canvas padding with `32px` grid gap.
- **Border Radius Scale**: `8px`, `6px`, `2px`, `999px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1192px`, `gap: 32px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `136px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (max-width:480px)`, `@media (max-width:600px)`, `@media (max-width:900px)`, `@media (max-width:520px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#faf7f2` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffffff` | live computed `header` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#000080` | `.nav .cta:hover { background: navy }` (`#000080`) |
| **Secondary / Muted Copy** | `#5d6b82` | `var(--muted)` in `:root` |
| **Structural Hairline Border** | `#e5ded1` | `var(--line)` in `:root` |
| **Variable Token (`--navy`)** | `#0a2540` | `var(--navy)` in `:root` |
| **Variable Token (`--navy-2`)** | `#122d4d` | `var(--navy-2)` in `:root` |
| **Variable Token (`--navy-3`)** | `#1a3860` | `var(--navy-3)` in `:root` |
| **Variable Token (`--ink`)** | `#0b1220` | `var(--ink)` in `:root` |
| **Variable Token (`--paper-2`)** | `#f2ede4` | `var(--paper-2)` in `:root` |
| **Variable Token (`--gold`)** | `#c5964b` | `var(--gold)` in `:root` |
| **Variable Token (`--gold-2`)** | `#d4a24c` | `var(--gold-2)` in `:root` |
| **Variable Token (`--gold-soft`)** | `#f3e4c1` | `var(--gold-soft)` in `:root` |
| **Variable Token (`--danger`)** | `#b93a2a` | `var(--danger)` in `:root` |
| **Variable Token (`--ok`)** | `#1f7a4e` | `var(--ok)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--navy` | `#0a2540` | Layout / Spatial Grid Token |
| `--navy-2` | `#122d4d` | Layout / Spatial Grid Token |
| `--navy-3` | `#1a3860` | Layout / Spatial Grid Token |
| `--ink` | `#0b1220` | Typography Ink Token |
| `--paper` | `#faf7f2` | Canvas / Surface Token |
| `--paper-2` | `#f2ede4` | Canvas / Surface Token |
| `--line` | `#e5ded1` | Color / Atmospheric Token |
| `--muted` | `#5d6b82` | Color / Atmospheric Token |
| `--gold` | `#c5964b` | Color / Atmospheric Token |
| `--gold-2` | `#d4a24c` | Color / Atmospheric Token |
| `--gold-soft` | `#f3e4c1` | Color / Atmospheric Token |
| `--danger` | `#b93a2a` | Color / Atmospheric Token |
| `--ok` | `#1f7a4e` | Color / Atmospheric Token |
| `--radius` | `6px` | Elevation / Border Token |
| `--shadow-lg` | `0 40px 80px -30px rgba(10,37,64,.35), 0 8px 24px -8px rgba(10,37,64,.2)` | Elevation / Border Token |
| `--shadow-md` | `0 10px 24px -12px rgba(10,37,64,.25)` | Elevation / Border Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Cormorant Garamond`.
- **Primary Body Stack**: `Inter`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 72px`, `line-height: 73.44px`, `font-weight: 500`, `letter-spacing: -1.08px`); rule `h1` (`font-size: clamp(30px,4.4vw,52px)`, `line-height: 1.06`, `letter-spacing: -.01em`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 44px`, `line-height: 48.4px`, `font-weight: 500`, `letter-spacing: -0.22px`); rule `h2` (`font-size: 26px`, `letter-spacing: -.005em`, `font-weight: 600`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24.8px`, `font-weight: 400`); rule `body` (`font-size: 16px`, `line-height: 1.55`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24.8px`, `font-weight: 400`); rule `small` (`font-size: 11px`, `letter-spacing: .06em`, `font-weight: 600`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.2,.7,.2,1)`, `cubic-bezier(.4,.1,.3,1)`, `cubic-bezier(0.36,0.07,0.19,0.97)`.

### Per-Element Transition & Choreography Rules
- **Selector `.trip-type label`**: `transition: .15s` extracted from `jetalto-com` stylesheet.
- **Selector `.field textarea`**: `transition: border-color .15s, box-shadow .15s` extracted from `jetalto-com` stylesheet.
- **Selector `.oneway-toggle > span`**: `transition: color .12s` extracted from `jetalto-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.2,.7,.2,1)`)**: Governs interactive state transitions across `<header.site-header>` and `<section.pad>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<section.hero>` and `<section.pad>` interactive targets.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `17478px`, deepest scrollY reached `14400px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.
- **Hover Physics (`primary_cta` · `Get a Quote`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Hover Physics (`first_card` · `Get a private jet charter quote F...`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).
- **Interactive Control Probe (`accordion`)**: Tested `How fast can I actually fly?` (diff `2.078`).

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — JetALto, Private Jet Charter · Fly Anywher │
│ ====================================================================== │
│ [ <header.site-header> (1440x71px)    | Home · Our Fleet · Destinati ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.hero> (w=1440px)                              | │
│ | H1: Private Jet Charters                                           | │
│ | Substrate: #faf7f2 | Ink: #000000 | Accent: #000080                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.pad>) max-w: 1192px                        | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Almost done, where should we |  | Global charter · 24 / 7 · Em | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.section-dark>) — Get an instant charte     | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.nav>        ) | https://jetalto.com/                 │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 32px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.site-header>    ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.hero>) — 390px Vertical Lead                  | │
│ | H1: Private Jet Charters                                           | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.pad>) — 1-Col Stack                       | │
│ | [ Item 1: Almost done, where should we send it?                  ] | │
│ | [ Item 2: Global charter · 24 / 7 · Email support                ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.section-dark>) — 1-Col (Get an instant cha) | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.nav>        ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.site-header> — `jetalto-com`)**:
   - Landmark `<header class="site-header">` (`1440x71px`) hosting `JetALto, Private Jet Charter · Fly A` navigation (`Home · Our Fleet · Destinations · Blog · Get a Quote`), DOM attributes (`data-step-panel="1"`, `data-lat="50.0333"`, `data-lon="8.5706"`, `data-min="1"`), and stylesheet rule `.phone-field .iti { width:100%;--iti-border-color:d8dee6;--iti-border-radius:8px;--iti-hover... }`.
2. **Hero Stage & Focal Lead (<section.hero> — `Private Jet Charters`)**:
   - Landmark `<section class="hero hero-wide">` presenting display lead `Private Jet Charters` and copy excerpt *"On-demand private jet charter quotes from 3,800+ vetted operators"* over `#faf7f2` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.pad> — `Almost done, where should we send `)**:
   - Landmark `<section class="pad step2-only">` rendering section `Almost done, where should we send it?` with copy *"Global charter · 24 / 7 · Email support"*, asset references (`mask-icon.svg`, `site.webmanifest`, `fonts.googleapis.com`, `fonts.gstatic.com`), and grid rule `.phone-field .iti__selected-count... { gap:5px;padding:0 7px;background:transparent }`.
4. **Interactive Detail & Feature Matrix (<section.section-dark> — `Global charter · 24 / 7 · Email su`)**:
   - Landmark `<section class="pad section-dark">` framing `Global charter · 24 / 7 · Email support` and `Get an instant charter quote` (*"Get an instant charter quote"*) with `#ffffff` surface cards, `#000080` accents, and `.phone-region-label { font-size:11px;font-weight:600;letter-spacing:.02em }`.
5. **Colophon & Global Directory Footer (<footer.nav> — `https://jetalto.com/`)**:
   - Landmark `<footer class="nav">` anchoring `JetALto, Private Jet Charter · F` footer links (`Home · Our Fleet · Destinations · Blog · Get a Quote`), copy *"6 classes, 18 models"*, and `#e5ded1` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Private Jet Charters` · sticky/fixed elements: `1`
- **Step 02** (`y=850px`, `5%`): Active landmark `The right aircraft for every mission` · sticky/fixed elements: `1`
- **Step 03** (`y=3400px`, `21%`): Active landmark `From request to takeoff in four steps` · sticky/fixed elements: `1`
- **Step 04** (`y=5950px`, `36%`): Active landmark `#routes` · sticky/fixed elements: `1`
- **Step 05** (`y=8500px`, `51%`): Active landmark `#routes` · sticky/fixed elements: `1`
- **Step 06** (`y=11050px`, `67%`): Active landmark `Charter to Budapest` · sticky/fixed elements: `1`
- **Step 07** (`y=13600px`, `82%`): Active landmark `#faq` · sticky/fixed elements: `1`
- **Step 08** (`y=14400px`, `87%`): Active landmark `Section @ 87%` · sticky/fixed elements: `1`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: jetalto-com (JetALto, Private Jet Charter · Fly Anywhere, On Your Schedule)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `jetalto-com` (**JetALto, Private Jet Charter · Fly Anywhere, On Your Schedule** — `https://jetalto.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#faf7f2` canvas, `#000000` ink, `#000080` accent).
- **Identity & Domain Context**: Instant private jet charter quotes from vetted operators. On-demand flights to 5,000+ airports worldwide. Empty-leg alerts, transparent p...
- **Primary Substrate**: `#faf7f2` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#000080`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#faf7f2` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#000080` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Cormorant Garamond` for display copy (`Private Jet Charters`) with `Inter` and `SFMono-Regular`.
  - **Calibrated Spatial Grid & Motion**: Combines `1192px` container bounds (`gap: 32px`, padding `136px`) with `cubic-bezier(.2,.7,.2,1)` easing.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `jetalto-com` in your global stylesheet:

:root {
  /* JetALto, Private Jet Charter · Fly Anywhere, On Your Schedule (jetalto-com) — Live-Grounded CSS Variables */
  --navy: #0a2540; /* Layout / Spatial Grid Token (jetalto-com) */
  --navy-2: #122d4d; /* Layout / Spatial Grid Token (jetalto-com) */
  --navy-3: #1a3860; /* Layout / Spatial Grid Token (jetalto-com) */
  --ink: #0b1220; /* Typography Ink Token (jetalto-com) */
  --paper: #faf7f2; /* Canvas / Surface Token (jetalto-com) */
  --paper-2: #f2ede4; /* Canvas / Surface Token (jetalto-com) */
  --line: #e5ded1; /* Color / Atmospheric Token (jetalto-com) */
  --muted: #5d6b82; /* Color / Atmospheric Token (jetalto-com) */
  --gold: #c5964b; /* Color / Atmospheric Token (jetalto-com) */
  --gold-2: #d4a24c; /* Color / Atmospheric Token (jetalto-com) */
  --gold-soft: #f3e4c1; /* Color / Atmospheric Token (jetalto-com) */
  --danger: #b93a2a; /* Color / Atmospheric Token (jetalto-com) */
  --ok: #1f7a4e; /* Color / Atmospheric Token (jetalto-com) */
  --radius: 6px; /* Elevation / Border Token (jetalto-com) */
  --shadow-lg: 0 40px 80px -30px rgba(10,37,64,.35), 0 8px 24px -8px rgba(10,37,64,.2); /* Elevation / Border Token (jetalto-com) */
  --shadow-md: 0 10px 24px -12px rgba(10,37,64,.25); /* Elevation / Border Token (jetalto-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#faf7f2` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#ffffff` — grounded in live computed `header` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#000080` — grounded in `.nav .cta:hover { background: navy }` (`#000080`)
- **Secondary / Muted Copy**: `#5d6b82` — grounded in `var(--muted)` in `:root`
- **Structural Hairline Border**: `#e5ded1` — grounded in `var(--line)` in `:root`
- **Variable Token (`--navy`)**: `#0a2540` — grounded in `var(--navy)` in `:root`
- **Variable Token (`--navy-2`)**: `#122d4d` — grounded in `var(--navy-2)` in `:root`
- **Variable Token (`--navy-3`)**: `#1a3860` — grounded in `var(--navy-3)` in `:root`
- **Variable Token (`--ink`)**: `#0b1220` — grounded in `var(--ink)` in `:root`
- **Variable Token (`--paper-2`)**: `#f2ede4` — grounded in `var(--paper-2)` in `:root`
- **Variable Token (`--gold`)**: `#c5964b` — grounded in `var(--gold)` in `:root`
- **Variable Token (`--gold-2`)**: `#d4a24c` — grounded in `var(--gold-2)` in `:root`
- **Variable Token (`--gold-soft`)**: `#f3e4c1` — grounded in `var(--gold-soft)` in `:root`
- **Variable Token (`--danger`)**: `#b93a2a` — grounded in `var(--danger)` in `:root`
- **Variable Token (`--ok`)**: `#1f7a4e` — grounded in `var(--ok)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1192px` (measured widest bounded `<section>` landmark width on `1440px` desktop)
- **Padding & Gutters**: `136px` lateral canvas padding with `32px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1192px`, `gap: 32px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `136px` horizontal padding
- **Media Queries**: `@media (max-width:480px)`, `@media (max-width:600px)`, `@media (max-width:900px)`, `@media (max-width:520px)`
- **Corner Radii**: `8px`, `6px`, `2px`, `999px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Cormorant Garamond`
- **Body Font Stack**: `Inter`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1` (`font-size: 72px`, `line-height: 73.44px`, `font-weight: 500`, `letter-spacing: -1.08px`); rule `h1` (`font-size: clamp(30px,4.4vw,52px)`, `line-height: 1.06`, `letter-spacing: -.01em`)
- **H2 Section Rule**: live computed `h2` (`font-size: 44px`, `line-height: 48.4px`, `font-weight: 500`, `letter-spacing: -0.22px`); rule `h2` (`font-size: 26px`, `letter-spacing: -.005em`, `font-weight: 600`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 24.8px`, `font-weight: 400`); rule `body` (`font-size: 16px`, `line-height: 1.55`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 24.8px`, `font-weight: 400`); rule `small` (`font-size: 11px`, `letter-spacing: .06em`, `font-weight: 600`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `jetalto-com` (`JetALto, Private Jet Charter · Fly Anywhere, On Your Schedule`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.site-header> — `jetalto-com`)**:
   - DOM & Selectors: Landmark `<header class="site-header">` (`1440x71px`) hosting `JetALto, Private Jet Charter · Fly A` navigation (`Home · Our Fleet · Destinations · Blog · Get a Quote`), DOM attributes (`data-step-panel="1"`, `data-lat="50.0333"`, `data-lon="8.5706"`, `data-min="1"`), and stylesheet rule `.phone-field .iti { width:100%;--iti-border-color:d8dee6;--iti-border-radius:8px;--iti-hover... }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.site-header> — jetalto-com)** (`jetalto-com`) adapts across `@media (max-width:480px)`, `@media (max-width:600px)`, `@media (max-width:900px)`, `@media (max-width:520px)` with `cubic-bezier(.2,.7,.2,1)`, `cubic-bezier(.4,.1,.3,1)`, `cubic-bezier(0.36,0.07,0.19,0.97)` transitions and links `Home · Our Fleet · Destinations · Blog · Get a Quote`.
2. **Hero Stage & Focal Lead (<section.hero> — `Private Jet Charters`)**:
   - DOM & Selectors: Landmark `<section class="hero hero-wide">` presenting display lead `Private Jet Charters` and copy excerpt *"On-demand private jet charter quotes from 3,800+ vetted operators"* over `#faf7f2` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#faf7f2` background with `#000000` headline `Private Jet Charters`.
3. **Primary Showcase & Content Grid (<section.pad> — `Almost done, where should we send `)**:
   - DOM & Selectors: Landmark `<section class="pad step2-only">` rendering section `Almost done, where should we send it?` with copy *"Global charter · 24 / 7 · Email support"*, asset references (`mask-icon.svg`, `site.webmanifest`, `fonts.googleapis.com`, `fonts.gstatic.com`), and grid rule `.phone-field .iti__selected-count... { gap:5px;padding:0 7px;background:transparent }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.pad> — Almost done, where should we send )** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1192px`, `gap: 32px`) on desktop and Single-column vertical stack at `390px` viewport width with `136px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.section-dark> — `Global charter · 24 / 7 · Email su`)**:
   - DOM & Selectors: Landmark `<section class="pad section-dark">` framing `Global charter · 24 / 7 · Email support` and `Get an instant charter quote` (*"Get an instant charter quote"*) with `#ffffff` surface cards, `#000080` accents, and `.phone-region-label { font-size:11px;font-weight:600;letter-spacing:.02em }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.section-dark> — Global charter · 24 / 7 · Email su)** uses `8px`, `6px`, `2px`, `999px` radii, `#000080` highlights, and assets (mask-icon.svg, site.webmanifest, fonts.googleapis.com).
5. **Colophon & Global Directory Footer (<footer.nav> — `https://jetalto.com/`)**:
   - DOM & Selectors: Landmark `<footer class="nav">` anchoring `JetALto, Private Jet Charter · F` footer links (`Home · Our Fleet · Destinations · Blog · Get a Quote`), copy *"6 classes, 18 models"*, and `#e5ded1` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.nav> — https://jetalto.com/)** aligns to `1192px` (measured widest bounded `<section>` landmark width on `1440px` desktop) with `136px` lateral canvas padding with `32px` grid gap and attributes (data-step-panel="1", data-lat="50.0333", data-lon="8.5706").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"On-demand private jet charter quotes from 3,800+ vetted operators across 5,000+ ai..."*
- Copy Excerpt 2: *"Global charter · 24 / 7 · Email support"*
- Copy Excerpt 3: *"Get an instant charter quote"*
- Copy Excerpt 4: *"6 classes, 18 models"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.2,.7,.2,1)`, `cubic-bezier(.4,.1,.3,1)`, `cubic-bezier(0.36,0.07,0.19,0.97)`
- **Extracted Stylesheet Rules (`jetalto-com`)**:
- `.phone-field .iti { width:100%;--iti-border-color:d8dee6;--iti-border-radius:8px;--iti-hover... }`
- `.phone-field .iti__selected-count... { gap:5px;padding:0 7px;background:transparent }`
- `.phone-region-label { font-size:11px;font-weight:600;letter-spacing:.02em }`
- `.iti__search-input { font:inherit!important;font-size:16px!important;min-height:46px }`
- `.phone-field .hint { display:block;line-height:1.5 }`
- **Per-Selector Transition Rules**:
- **Selector `.trip-type label`**: `transition: .15s` extracted from `jetalto-com` stylesheet.
- **Selector `.field textarea`**: `transition: border-color .15s, box-shadow .15s` extracted from `jetalto-com` stylesheet.
- **Selector `.oneway-toggle > span`**: `transition: color .12s` extracted from `jetalto-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.2,.7,.2,1)`)**: Governs interactive state transitions across `<header.site-header>` and `<section.pad>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<section.hero>` and `<section.pad>` interactive targets.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`jetalto-com`)**: Orchestrate `<section.hero>` (`Private Jet Charters`, `72.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.2,.7,.2,1)` and spring `{ stiffness: 190, damping: 28, mass: 1.0 }`.
- **Scroll & Motion Runtime (`jetalto-com`)**: Implement `native` progression up to `17478px` across `8` chapters via Framer Motion (`motion/react`) damped editorial physics (`useScroll`+`useTransform` / `whileInView` `viewport={ once: true, amount: 0.2 }`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`jetalto-com`)**: Private Jet Charters (0%) -> The right aircraft for ever... (5%) -> From request to takeoff in... (21%) -> #routes (36%) -> #routes (51%) -> Charter to Budapest (67%) -> #faq (82%) -> Section @ 87% (87%).
- **Hover & State Micro-Physics (`jetalto-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.hero>` and `<section.pad>` with `cubic-bezier(.2,.7,.2,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `jetalto-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Private Jet Charters | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `5%` | The right aircraft for every mission | `1` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `3400px` | `21%` | From request to takeoff in four steps | `1` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `5950px` | `36%` | #routes | `1` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `8500px` | `51%` | #routes | `1` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `11050px` | `67%` | Charter to Budapest | `1` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `13600px` | `82%` | #faq | `1` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `14400px` | `87%` | Section @ 87% | `1` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Private Jet Charters | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `7200px` | `50%` | #routes | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `14400px` | `100%` | #routes | [mobile-step-03.webp](assets/mobile-step-03.webp) |

