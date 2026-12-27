---
title: "UI Prompt Blueprint: senawastudio-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "senawastudio-com"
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
capture_quality_note: "mobile hero step-01 frame low-signal/fade-in (std=5.7)"
archetype: "High-Contrast Obsidian / Atmospheric Design System (`#f6f2eb` canvas, `#000000` ink, `#302620` accent)"
---

# UI Design System & Master Generation Blueprint: senawastudio-com

> **Senawa · Architecture & Interior Design Studio in Jakarta** (https://senawastudio.com) — Architecture made for how people actually live. An architecture, interior, and furniture design studio in the Greater Jakarta area.

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Senawa · Architecture & Interior Design Studio in Jakarta** (`https://senawastudio.com`). Architecture made for how people actually live. An architecture, interior, and furniture design studio in the Greater Jakarta area.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Capture Quality Note**: mobile hero step-01 frame low-signal/fade-in (std=5.7)
- **Visual Archetype**: **High-Contrast Obsidian / Atmospheric Design System (`#f6f2eb` canvas, `#000000` ink, `#302620` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f6f2eb` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#302620` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Sora` for display copy (`Senawa, Architecture & Interior Desi`) with `Inter`.
  - **Calibrated Spatial Grid & Motion**: Combines `1480px` container bounds (`gap: 16px`, padding `48px`) with `cubic-bezier(.4,0,.2,1)` easing.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1480px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `48px` lateral canvas padding with `16px` grid gap.
- **Border Radius Scale**: `2px`, `3px`, `4px`, `50%`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1480px`, `gap: 16px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `48px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (min-width:1024px) and (max-height:860px)`, `@media (max-width:1023px)`, `@media (max-width:767px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f6f2eb` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#eae6df` | calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#302620` | live computed `a` `background-color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#302620` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#dcd2bf` | `var(--rule-light)` in `:root` |
| **Variable Token (`--linen`)** | `#ede6d8` | `var(--linen)` in `:root` |
| **Variable Token (`--sand`)** | `#d4c9b4` | `var(--sand)` in `:root` |
| **Variable Token (`--oak`)** | `#a8967e` | `var(--oak)` in `:root` |
| **Variable Token (`--walnut`)** | `#6b5a48` | `var(--walnut)` in `:root` |
| **Variable Token (`--lichen`)** | `#4a5247` | `var(--lichen)` in `:root` |
| **Variable Token (`--flax`)** | `#8c7b5c` | `var(--flax)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wool` | `#f6f2eb` | Color / Atmospheric Token |
| `--linen` | `#ede6d8` | Color / Atmospheric Token |
| `--sand` | `#d4c9b4` | Color / Atmospheric Token |
| `--oak` | `#a8967e` | Color / Atmospheric Token |
| `--walnut` | `#6b5a48` | Color / Atmospheric Token |
| `--slate` | `#302620` | Color / Atmospheric Token |
| `--lichen` | `#4a5247` | Color / Atmospheric Token |
| `--flax` | `#8c7b5c` | Color / Atmospheric Token |
| `--color-bg` | `var(--wool)` | Canvas / Surface Token |
| `--color-text` | `var(--slate)` | Typography Ink Token |
| `--color-text-sub` | `var(--slate)` | Typography Ink Token |
| `--color-text-caption` | `var(--slate)` | Typography Ink Token |
| `--color-border` | `var(--sand)` | Brand / Palette Token |
| `--font-body` | `var(--font-sans), "Inter", "Helvetica Neue", sans-serif` | Typography / Scale Token |
| `--font-display` | `var(--font-sora), "Sora", var(--font-sans), "Helvetica Neue", sans-serif` | Typography / Scale Token |
| `--font-accent` | `var(--font-sora), "Sora", var(--font-sans), "Helvetica Neue", sans-serif` | Brand / Palette Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Sora`.
- **Primary Body Stack**: `Inter`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 31.5px`, `line-height: 37.8px`, `font-weight: 300`, `letter-spacing: -0.315px`); CSS variables `--font-display: var(--font-sora), "Sora", var(--font-sans), "Helvetica Neue", sans-serif`; rule `)h1` (`font-size: clamp(1.5rem,2.6vw,2.25rem)`).
- **Section Heading (`H2`)**: rule `)h2` (`font-size: clamp(1.25rem,1.8vw,1.625rem)`).
- **Body Copy**: live computed `body` (`font-size: 14px`, `line-height: 24.5px`, `font-weight: 300`); CSS variables `--font-body: var(--font-sans), "Inter", "Helvetica Neue", sans-serif`, `--leading-body: 1.75`; rule `p` (`font-size: clamp(.9375rem,1vw,1.0625rem)`, `line-height: var(--leading-body)`, `font-weight: 300`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 14px`, `line-height: 24.5px`, `font-weight: 300`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.33,1,.68,1)`, `cubic-bezier(.5,1,.89,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.PageTransition-module__kKDxmW__revealing`**: `transition: opacity .55s cubic-bezier(.4,0,.2,1)` extracted from `senawastudio-com` stylesheet.
- **Selector `.page-module__Ro7qTW__railLogo`**: `transition: opacity var(--duration-fast) var(--ease-out)` extracted from `senawastudio-com` stylesheet.
- **Selector `.page-module__Ro7qTW__railMenu`**: `transition: opacity var(--duration-fast) var(--ease-out)` extracted from `senawastudio-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.2,1)`)**: Governs interactive state transitions across `<nav.Nav-module__bLoQaq__nav>` and `<section.skip-link>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<section.antialiased>` and `<section.skip-link>` interactive targets.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.
- **Hover Physics (`primary_cta` · `NSB PS 2024COMMERCIAL`)**: Computed transition `0.6s` / `cubic-bezier(0.16, 1, 0.3, 1)` (no static color/transform shift captured at rest).
- **Route Transition Architecture**: First internal navigation (`/work`) measured as `direct` in `1156ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Senawa · Architecture & Interior Design St │
│ ====================================================================== │
│ [ <nav.Nav-module__bLoQa (1440x88px)  | Overview · Index · Archive · ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.antialiased> (w=1440px)                       | │
│ | H1: Senawa, Architecture & Interior Design Studio in...            | │
│ | Substrate: #f6f2eb | Ink: #000000 | Accent: #302620                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.skip-link>) max-w: 1480px                  | │
│ | +------------------------------+  +------------------------------+ | │
│ | | AA House, Residential, 2025  |  | Residential · 2025           | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.Nav-module__bLoQa) — Louver House Giriloka | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.Nav-module__) | https://senawastudio.com             │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 16px)       │
│ ====================================================================== │
│ [ HEADER BAR (<nav.Nav-module__bLoQaq_) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.antialiased>) — 390px Vertical Lead           | │
│ | H1: Senawa, Architecture & Interior Design Studio in...            | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.skip-link>) — 1-Col Stack                 | │
│ | [ Item 1: AA House, Residential, 2025 (1 of 8)                   ] | │
│ | [ Item 2: Residential · 2025                                     ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.Nav-module__bLo) — 1-Col (Louver House Giril) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.Nav-module__) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<nav.Nav-module__bLoQaq__nav> — `senawastudio-com`)**:
   - Landmark `<nav class="Nav-module__bLoQaq__nav Nav-module__bLoQaq__navHome">` (`1440x88px`) hosting `Senawa · Architecture & Interior Des` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-ready`, `data-active`), and stylesheet rule `.inter_c21b1aaa-module__0pqmKW__c... { font-family:Inter,Inter Fallback;font-style:normal }`.
2. **Hero Stage & Focal Lead (<section.antialiased> — `Senawa, Architecture & Interior De`)**:
   - Landmark `<section class="antialiased">` presenting display lead `Senawa, Architecture & Interior Design Studio in...` and copy excerpt *"AA House, Residential, 2025 (1 of 8)"* over `#f6f2eb` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.skip-link> — `AA House, Residential, 2025 (1 of `)**:
   - Landmark `<section class="skip-link">` rendering section `AA House, Residential, 2025 (1 of 8)` with copy *"Residential · 2025"*, asset references (`manifest.webmanifest`, `senawastudio.com`, `icon.svg`, `apple-icon`), and grid rule `.sora_2a023f4c-module__BGqKYq__cl... { font-family:Sora,Sora Fallback;font-style:normal }`.
4. **Interactive Detail & Feature Matrix (<section.Nav-module__bLoQaq__nav> — `Residential · 2025`)**:
   - Landmark `<section class="Nav-module__bLoQaq__nav">` framing `Residential · 2025` and `Louver House Giriloka` (*"Louver House Giriloka"*) with `#eae6df` surface cards, `#302620` accents, and `.PageTransition-module__kKDxmW__c... { opacity:1;visibility:visible;pointer-events:auto;transition:opacity .45s... }`.
5. **Colophon & Global Directory Footer (<footer.Nav-module__bLoQaq__navHome> — `https://senawastudio.com`)**:
   - Landmark `<footer class="Nav-module__bLoQaq__navHome">` anchoring `Senawa · Architecture & Interior` footer links (`Overview · Index · Archive · About · Contact`), copy *"Residential · 2024"*, and `#dcd2bf` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Hero` · sticky/fixed elements: `5`
- **Step 02** (`y=0px`, `8%`): Active landmark `Hero` · sticky/fixed elements: `5`
- **Step 03** (`y=0px`, `17%`): Active landmark `Hero` · sticky/fixed elements: `5`
- **Step 04** (`y=0px`, `25%`): Active landmark `Hero` · sticky/fixed elements: `5`
- **Step 05** (`y=0px`, `33%`): Active landmark `Hero` · sticky/fixed elements: `5`
- **Step 06** (`y=0px`, `42%`): Active landmark `Hero` · sticky/fixed elements: `5`
- **Step 07** (`y=0px`, `50%`): Active landmark `Hero` · sticky/fixed elements: `5`
- **Step 08** (`y=0px`, `58%`): Active landmark `Hero` · sticky/fixed elements: `5`

### Multi-Page Internal Route Map
- **Listing Route (`/work`)**: `https://senawastudio.com/work` — H1: `Work: Selected Architecture & Interior Projects i...`, scrollHeight `2643px`, transition `direct` (`1156ms`)
- **Detail Route (`/work/aa-house`)**: `https://senawastudio.com/work/aa-house` — H1: `AA House`, scrollHeight `3638px`, transition `direct` (`2533ms`)
- **About Route (`/studio`)**: `https://senawastudio.com/studio` — H1: `INSIDE THE STUDIO`, scrollHeight `3292px`, transition `direct` (`428ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: senawastudio-com (Senawa · Architecture & Interior Design Studio in Jakarta)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `senawastudio-com` (**Senawa · Architecture & Interior Design Studio in Jakarta** — `https://senawastudio.com`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#f6f2eb` canvas, `#000000` ink, `#302620` accent).
- **Identity & Domain Context**: Architecture made for how people actually live. An architecture, interior, and furniture design studio in the Greater Jakarta area.
- **Primary Substrate**: `#f6f2eb` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#302620`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f6f2eb` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#302620` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Sora` for display copy (`Senawa, Architecture & Interior Desi`) with `Inter`.
  - **Calibrated Spatial Grid & Motion**: Combines `1480px` container bounds (`gap: 16px`, padding `48px`) with `cubic-bezier(.4,0,.2,1)` easing.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `senawastudio-com` in your global stylesheet:

:root {
  /* Senawa · Architecture & Interior Design Studio in Jakarta (senawastudio-com) — Live-Grounded CSS Variables */
  --wool: #f6f2eb; /* Color / Atmospheric Token (senawastudio-com) */
  --linen: #ede6d8; /* Color / Atmospheric Token (senawastudio-com) */
  --sand: #d4c9b4; /* Color / Atmospheric Token (senawastudio-com) */
  --oak: #a8967e; /* Color / Atmospheric Token (senawastudio-com) */
  --walnut: #6b5a48; /* Color / Atmospheric Token (senawastudio-com) */
  --slate: #302620; /* Color / Atmospheric Token (senawastudio-com) */
  --lichen: #4a5247; /* Color / Atmospheric Token (senawastudio-com) */
  --flax: #8c7b5c; /* Color / Atmospheric Token (senawastudio-com) */
  --color-bg: var(--wool); /* Canvas / Surface Token (senawastudio-com) */
  --color-text: var(--slate); /* Typography Ink Token (senawastudio-com) */
  --color-text-sub: var(--slate); /* Typography Ink Token (senawastudio-com) */
  --color-text-caption: var(--slate); /* Typography Ink Token (senawastudio-com) */
  --color-border: var(--sand); /* Brand / Palette Token (senawastudio-com) */
  --font-body: var(--font-sans), "Inter", "Helvetica Neue", sans-serif; /* Typography / Scale Token (senawastudio-com) */
  --font-display: var(--font-sora), "Sora", var(--font-sans), "Helvetica Neue", sans-serif; /* Typography / Scale Token (senawastudio-com) */
  --font-accent: var(--font-sora), "Sora", var(--font-sans), "Helvetica Neue", sans-serif; /* Brand / Palette Token (senawastudio-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#f6f2eb` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#eae6df` — grounded in calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#302620` — grounded in live computed `a` `background-color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#302620` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#dcd2bf` — grounded in `var(--rule-light)` in `:root`
- **Variable Token (`--linen`)**: `#ede6d8` — grounded in `var(--linen)` in `:root`
- **Variable Token (`--sand`)**: `#d4c9b4` — grounded in `var(--sand)` in `:root`
- **Variable Token (`--oak`)**: `#a8967e` — grounded in `var(--oak)` in `:root`
- **Variable Token (`--walnut`)**: `#6b5a48` — grounded in `var(--walnut)` in `:root`
- **Variable Token (`--lichen`)**: `#4a5247` — grounded in `var(--lichen)` in `:root`
- **Variable Token (`--flax`)**: `#8c7b5c` — grounded in `var(--flax)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1480px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `48px` lateral canvas padding with `16px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1480px`, `gap: 16px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `48px` horizontal padding
- **Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (min-width:1024px) and (max-height:860px)`, `@media (max-width:1023px)`, `@media (max-width:767px)`
- **Corner Radii**: `2px`, `3px`, `4px`, `50%`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Sora`
- **Body Font Stack**: `Inter`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 31.5px`, `line-height: 37.8px`, `font-weight: 300`, `letter-spacing: -0.315px`); CSS variables `--font-display: var(--font-sora), "Sora", var(--font-sans), "Helvetica Neue", sans-serif`; rule `)h1` (`font-size: clamp(1.5rem,2.6vw,2.25rem)`)
- **H2 Section Rule**: rule `)h2` (`font-size: clamp(1.25rem,1.8vw,1.625rem)`)
- **Body Copy Rule**: live computed `body` (`font-size: 14px`, `line-height: 24.5px`, `font-weight: 300`); CSS variables `--font-body: var(--font-sans), "Inter", "Helvetica Neue", sans-serif`, `--leading-body: 1.75`; rule `p` (`font-size: clamp(.9375rem,1vw,1.0625rem)`, `line-height: var(--leading-body)`, `font-weight: 300`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 14px`, `line-height: 24.5px`, `font-weight: 300`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `senawastudio-com` (`Senawa · Architecture & Interior Design Studio in Jakarta`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<nav.Nav-module__bLoQaq__nav> — `senawastudio-com`)**:
   - DOM & Selectors: Landmark `<nav class="Nav-module__bLoQaq__nav Nav-module__bLoQaq__navHome">` (`1440x88px`) hosting `Senawa · Architecture & Interior Des` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-ready`, `data-active`), and stylesheet rule `.inter_c21b1aaa-module__0pqmKW__c... { font-family:Inter,Inter Fallback;font-style:normal }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<nav.Nav-module__bLoQaq__nav> — senawastudio-com)** (`senawastudio-com`) adapts across `@media (prefers-reduced-motion:reduce)`, `@media (min-width:1024px) and (max-height:860px)`, `@media (max-width:1023px)`, `@media (max-width:767px)` with `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.33,1,.68,1)`, `cubic-bezier(.5,1,.89,1)` transitions and links `Overview · Index · Archive · About · Contact`.
2. **Hero Stage & Focal Lead (<section.antialiased> — `Senawa, Architecture & Interior De`)**:
   - DOM & Selectors: Landmark `<section class="antialiased">` presenting display lead `Senawa, Architecture & Interior Design Studio in...` and copy excerpt *"AA House, Residential, 2025 (1 of 8)"* over `#f6f2eb` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×872px` mobile) sets `#f6f2eb` background with `#000000` headline `Senawa, Architecture & Interior Design Studio in...`.
3. **Primary Showcase & Content Grid (<section.skip-link> — `AA House, Residential, 2025 (1 of `)**:
   - DOM & Selectors: Landmark `<section class="skip-link">` rendering section `AA House, Residential, 2025 (1 of 8)` with copy *"Residential · 2025"*, asset references (`manifest.webmanifest`, `senawastudio.com`, `icon.svg`, `apple-icon`), and grid rule `.sora_2a023f4c-module__BGqKYq__cl... { font-family:Sora,Sora Fallback;font-style:normal }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.skip-link> — AA House, Residential, 2025 (1 of )** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1480px`, `gap: 16px`) on desktop and Single-column vertical stack at `390px` viewport width with `48px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.Nav-module__bLoQaq__nav> — `Residential · 2025`)**:
   - DOM & Selectors: Landmark `<section class="Nav-module__bLoQaq__nav">` framing `Residential · 2025` and `Louver House Giriloka` (*"Louver House Giriloka"*) with `#eae6df` surface cards, `#302620` accents, and `.PageTransition-module__kKDxmW__c... { opacity:1;visibility:visible;pointer-events:auto;transition:opacity .45s... }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.Nav-module__bLoQaq__nav> — Residential · 2025)** uses `2px`, `3px`, `4px`, `50%` radii, `#302620` highlights, and assets (manifest.webmanifest, senawastudio.com, icon.svg).
5. **Colophon & Global Directory Footer (<footer.Nav-module__bLoQaq__navHome> — `https://senawastudio.com`)**:
   - DOM & Selectors: Landmark `<footer class="Nav-module__bLoQaq__navHome">` anchoring `Senawa · Architecture & Interior` footer links (`Overview · Index · Archive · About · Contact`), copy *"Residential · 2024"*, and `#dcd2bf` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.Nav-module__bLoQaq__navHome> — https://senawastudio.com)** aligns to `1480px` (non-`@media` desktop container stylesheet rule) with `48px` lateral canvas padding with `16px` grid gap and attributes (data-ready, data-active).

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"AA House, Residential, 2025 (1 of 8)"*
- Copy Excerpt 2: *"Residential · 2025"*
- Copy Excerpt 3: *"Louver House Giriloka"*
- Copy Excerpt 4: *"Residential · 2024"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.33,1,.68,1)`, `cubic-bezier(.5,1,.89,1)`
- **Extracted Stylesheet Rules (`senawastudio-com`)**:
- `.inter_c21b1aaa-module__0pqmKW__c... { font-family:Inter,Inter Fallback;font-style:normal }`
- `.sora_2a023f4c-module__BGqKYq__cl... { font-family:Sora,Sora Fallback;font-style:normal }`
- `.PageTransition-module__kKDxmW__c... { opacity:1;visibility:visible;pointer-events:auto;transition:opacity .45s... }`
- `.page-module__Ro7qTW__detail { background-color:var(--wool);grid-template-columns:clamp(300px,28vw,384p... }`
- `.page-module__Ro7qTW__railTop { flex-direction:column;gap:clamp(26px,5vh,60px);display:flex }`
- **Per-Selector Transition Rules**:
- **Selector `.PageTransition-module__kKDxmW__revealing`**: `transition: opacity .55s cubic-bezier(.4,0,.2,1)` extracted from `senawastudio-com` stylesheet.
- **Selector `.page-module__Ro7qTW__railLogo`**: `transition: opacity var(--duration-fast) var(--ease-out)` extracted from `senawastudio-com` stylesheet.
- **Selector `.page-module__Ro7qTW__railMenu`**: `transition: opacity var(--duration-fast) var(--ease-out)` extracted from `senawastudio-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.2,1)`)**: Governs interactive state transitions across `<nav.Nav-module__bLoQaq__nav>` and `<section.skip-link>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<section.antialiased>` and `<section.skip-link>` interactive targets.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`senawastudio-com`)**: Orchestrate `<section.antialiased>` (`Senawa, Architecture & Interior D...`, `31.5px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.4,0,.2,1)` and spring `{ stiffness: 310, damping: 34, mass: 0.9 }`.
- **Scroll & Motion Runtime (`senawastudio-com`)**: Implement `wheel` progression up to `900px` across `8` chapters via Framer Motion (`motion/react`) + CSS compositor transitions (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`senawastudio-com`)**: Hero (0%) -> Hero (8%) -> Hero (17%) -> Hero (25%) -> Hero (33%) -> Hero (42%) -> Hero (50%) -> Hero (58%).
- **Hover & State Micro-Physics (`senawastudio-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.antialiased>` and `<section.skip-link>` with `cubic-bezier(.4,0,.2,1)` and `layoutId` active indicators.
- **Multi-Page Routes (`senawastudio-com`)**: Scaffold internal routes `/work` (listing, direct), `/work/aa-house` (detail, direct), `/studio` (about, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `senawastudio-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Hero | `5` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `0px` | `8%` | Hero | `5` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `0px` | `17%` | Hero | `5` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `0px` | `25%` | Hero | `5` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `0px` | `33%` | Hero | `5` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `0px` | `42%` | Hero | `5` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `0px` | `50%` | Hero | `5` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `0px` | `58%` | Hero | `5` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Hero | [mobile-step-01.webp](assets/mobile-step-01.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `listing` | `https://senawastudio.com/work` | Work: Selected Architecture & Interio... | `2643px` | `direct` (`1156ms`) | [subpage-01-work.webp](assets/subpage-01-work.webp) |
| `2` | `detail` | `https://senawastudio.com/work/aa-house` | AA House | `3638px` | `direct` (`2533ms`) | [subpage-02-work-aa-house.webp](assets/subpage-02-work-aa-house.webp) |
| `3` | `about` | `https://senawastudio.com/studio` | INSIDE THE STUDIO | `3292px` | `direct` (`428ms`) | [subpage-03-studio.webp](assets/subpage-03-studio.webp) |

