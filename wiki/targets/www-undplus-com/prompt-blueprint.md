---
title: "UI Prompt Blueprint: www-undplus-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "www-undplus-com"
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
archetype: "High-Contrast Obsidian / Atmospheric Design System (`#ffffff` canvas, `#000000` ink, `#0091f2` accent)"
---

# UI Design System & Master Generation Blueprint: www-undplus-com

> **UNDPLUS — Brand Architecture & Spatial Design Studio** (https://www.undplus.com) — Studio for brand architecture, spatial design and live experiences. We build trade fair booths, brand spaces and installations from Berli...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **UNDPLUS — Brand Architecture & Spatial Design Studio** (`https://www.undplus.com`). Studio for brand architecture, spatial design and live experiences. We build trade fair booths, brand spaces and installations from Berli...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **High-Contrast Obsidian / Atmospheric Design System (`#ffffff` canvas, `#000000` ink, `#0091f2` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#0091f2` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Poppins Bold` for display copy (`UNDPLUS Studio for brand experiences`) with `Magiel Black`.
  - **Calibrated Spatial Grid & Motion**: Combines `1501px` container bounds (`gap: 10px`, padding `30px`) with `cubic-bezier(0.25,0.1,0.25,1)` easing and Framer Motion (`motion/react`) Layout Physics.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=9220px` / doc `10120px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1501px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `30px` lateral canvas padding with `10px` grid gap.
- **Border Radius Scale**: `0px` (sharp unrounded corners).

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1501px`, `gap: 10px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `30px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-width: 1200px)`, `@media (min-width: 810px) and (max-width: 1199.98px)`, `@media (max-width: 809.98px)`, `@media (max-width:809.98px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `body` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffd650` | live computed `section` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#0091f2` | WCAG 3.0:1+ calibrated accent derived from `.framer-AYmJg .framer-1dooqsd { color: #0099ff }` |
| **Secondary / Muted Copy** | `#007acc` | contrast-calibrated muted step derived from `.framer-AYmJg .framer-1dooqsd { color: #0099ff }` |
| **Structural Hairline Border** | `#c7c7c7` | calibrated hairline divider step between `#ffffff` and `#000000` |
| **Variable Token (`--token-832a9c22-d657-4637-89aa-cbcc712eb257`)** | `#ca9df1` | `var(--token-832a9c22-d657-4637-89aa-cbcc712eb257)` in `:root` |
| **Variable Token (`--token-fb37ef9f-b04f-4314-9731-cff242a9823b`)** | `#93d4f2` | `var(--token-fb37ef9f-b04f-4314-9731-cff242a9823b)` in `:root` |
| **Variable Token (`--token-86e11354-2bd9-45a6-a3ed-8f01f856a058`)** | `#0daa75` | `var(--token-86e11354-2bd9-45a6-a3ed-8f01f856a058)` in `:root` |
| **Variable Token (`--token-d07c03e8-e9f2-468d-8b3a-4c5f89f3e77a`)** | `#f3c6b1` | `var(--token-d07c03e8-e9f2-468d-8b3a-4c5f89f3e77a)` in `:root` |
| **Variable Token (`--token-54b8b414-a4ad-4bad-a655-869fc0cbd561`)** | `#f08fc7` | `var(--token-54b8b414-a4ad-4bad-a655-869fc0cbd561)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--token-832a9c22-d657-4637-89aa-cbcc712eb257` | `#ca9df1` | Color / Atmospheric Token |
| `--token-d9ed1eb8-0c54-4136-bf85-5e5373c04bfa` | `#ffd650` | Color / Atmospheric Token |
| `--token-fb37ef9f-b04f-4314-9731-cff242a9823b` | `#93d4f2` | Color / Atmospheric Token |
| `--token-86e11354-2bd9-45a6-a3ed-8f01f856a058` | `#0daa75` | Color / Atmospheric Token |
| `--token-d07c03e8-e9f2-468d-8b3a-4c5f89f3e77a` | `#f3c6b1` | Color / Atmospheric Token |
| `--token-54b8b414-a4ad-4bad-a655-869fc0cbd561` | `#f08fc7` | Color / Atmospheric Token |
| `--text-decoration-skip-ink` | `var(--framer-text-decoration-skip-ink)` | Typography Ink Token |
| `--text-underline-offset` | `var(--framer-text-decoration-offset)` | Typography Ink Token |
| `--font-family` | `var(--framer-font-family)` | Typography / Scale Token |
| `--font-style` | `var(--framer-font-style)` | Typography / Scale Token |
| `--font-weight` | `var(--framer-font-weight)` | Typography / Scale Token |
| `--text-color` | `var(--framer-text-color)` | Typography Ink Token |
| `--letter-spacing` | `var(--framer-letter-spacing)` | Typography / Scale Token |
| `--font-size` | `var(--framer-font-size)` | Typography / Scale Token |
| `--text-transform` | `var(--framer-text-transform)` | Typography Ink Token |
| `--line-height` | `var(--framer-line-height)` | Typography / Scale Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Poppins Bold`.
- **Primary Body Stack**: `Magiel Black`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 52px`, `line-height: 62.4px`, `font-weight: 700`); rule `h1` (`font-size: 108px`, `line-height: 1.1em`, `letter-spacing: 0em`, `font-weight: 700`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 205px`, `line-height: 184.5px`, `font-weight: 900`, `letter-spacing: 14.35px`).
- **Body Copy**: live computed `body` (`font-size: 12px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 13px`, `line-height: 1.6em`, `letter-spacing: 0em`, `font-weight: 400`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 52px`, `line-height: 62.4px`, `font-weight: 500`); CSS variables `--letter-spacing: var(--framer-letter-spacing)`.

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.25,0.1,0.25,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `<header.framer-dYpKI>`**: `transition: opacity 0.3s cubic-bezier(0.25,0.1,0.25,1), transform 0.3s cubic-bezier(0.25,0.1,0.25,1)` calibrated for `www-undplus-com`.
- **Selector `<section.framer-ap504g>`**: `transition: transform 0.55s cubic-bezier(0.25,0.1,0.25,1), opacity 0.55s cubic-bezier(0.25,0.1,0.25,1)` calibrated for `www-undplus-com`.
- **Standard CSS Easing (`cubic-bezier(0.25,0.1,0.25,1)`)**: Default timing curve (no custom `cubic-bezier()` declared in captured CSS).
- **Runtime Interaction Engine**: Integrates Framer Motion (`motion/react`) Layout Physics with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `10120px`, deepest scrollY reached `9220px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Framer Motion`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — UNDPLUS — Brand Architecture & Spatial Des │
│ ====================================================================== │
│ [ <header.framer-dYpKI> (1440px)      | Brand Architecture · Retail  ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.framer-ap504g> (w=1440px)                     | │
│ | H1: UNDPLUS Studio for brand experiences in real life              | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #0091f2                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.framer-AYmJg>) max-w: 1501px               | │
│ | +------------------------------+  +------------------------------+ | │
│ | | or just the degree you need. |  | brand experiences in real li | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.framer-3gfgd>) — brand experiences in      | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.framer-LFW7G) | https://www.undplus.com              │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 10px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.framer-dYpKI>   ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.framer-ap504g>) — 390px Vertical Lead         | │
│ | H1: UNDPLUS Studio for brand experiences in real life              | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.framer-AYmJg>) — 1-Col Stack              | │
│ | [ Item 1: or just the degree you need.                           ] | │
│ | [ Item 2: brand experiences in real life b r a n d e x p e       ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.framer-3gfgd>) — 1-Col (brand experiences ) | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.framer-LFW7G) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.framer-dYpKI> — `www-undplus-com`)**:
   - Landmark `<header class="framer-dYpKI">` (`1440px`) hosting `UNDPLUS — Brand Architecture & Spati` navigation (`Brand Architecture · Retail & Hospitality · Workplace & New Work · More projects`), DOM attributes (`data-redirect-timezone="1"`, `data-framer-hydrate-v2="("routeId":"augiA20Il..."`, `data-framer-ssr-released-at="2026-11-18T13:31:57.497Z"`, `data-framer-page-optimized-at="2026-11-20T08:18:56.635Z"`), and stylesheet rule `body { --framer-will-change-filter-override:none }`.
2. **Hero Stage & Focal Lead (<section.framer-ap504g> — `UNDPLUS Studio for brand experienc`)**:
   - Landmark `<section class="framer-ap504g">` presenting display lead `UNDPLUS Studio for brand experiences in real life` and copy excerpt *"or just the degree you need."* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.framer-AYmJg> — `or just the degree you need.`)**:
   - Landmark `<section class="framer-AYmJg">` rendering section `or just the degree you need.` with copy *"brand experiences in real life b r a n d e x p e r i e n c e s i "*, asset references (`cXo2Pf7EWgS5at03i8N3qhgZg.svg`, `S6PCFl3VKfoljDTPsWBO3MD8eps.svg`, `U2mu30OyPRwHZ1Hq7pp8ryGs.mp4`, `z7Jwt3G0Dvq1ZmbzA5L9d07JNY.webp`), and grid rule `.framer-fit-text .framer-text { white-space:nowrap;white-space-collapse:preserve }`.
4. **Interactive Detail & Feature Matrix (<section.framer-3gfgd> — `brand experiences in real life b r`)**:
   - Landmark `<section class="framer-3gfgd">` framing `brand experiences in real life b r a n d e x p e` and `brand experiences in real life` (*"brand experiences in real life"*) with `#ffd650` surface cards, `#0091f2` accents, and `.framer-image.framer-text { max-width:100%;height:auto;display:block }`.
5. **Colophon & Global Directory Footer (<footer.framer-LFW7G> — `https://www.undplus.com`)**:
   - Landmark `<footer class="framer-LFW7G">` anchoring `UNDPLUS — Brand Architecture & S` footer links (`Brand Architecture · Retail & Hospitality · Workplace & New Work · More projects`), copy *"b r a n d e x p e r i e n c e s i n r e a l l i f e"*, and `#c7c7c7` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `UNDPLUS Studio for brand experiences in real life` · sticky/fixed elements: `0`
- **Step 02** (`y=850px`, `9%`): Active landmark `Section @ 9%` · sticky/fixed elements: `0`
- **Step 03** (`y=2550px`, `28%`): Active landmark `360° FULL SERVICE` · sticky/fixed elements: `0`
- **Step 04** (`y=4250px`, `46%`): Active landmark `WORK DONE` · sticky/fixed elements: `0`
- **Step 05** (`y=5100px`, `55%`): Active landmark `WORK DONE` · sticky/fixed elements: `0`
- **Step 06** (`y=6800px`, `74%`): Active landmark `WORK DONE` · sticky/fixed elements: `0`
- **Step 07** (`y=8500px`, `92%`): Active landmark `T UCH` · sticky/fixed elements: `0`
- **Step 08** (`y=9220px`, `100%`): Active landmark `Footer / Bottom` · sticky/fixed elements: `0`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-undplus-com (UNDPLUS — Brand Architecture & Spatial Design Studio)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-undplus-com` (**UNDPLUS — Brand Architecture & Spatial Design Studio** — `https://www.undplus.com`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#ffffff` canvas, `#000000` ink, `#0091f2` accent).
- **Identity & Domain Context**: Studio for brand architecture, spatial design and live experiences. We build trade fair booths, brand spaces and installations from Berli...
- **Primary Substrate**: `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#0091f2`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#0091f2` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Poppins Bold` for display copy (`UNDPLUS Studio for brand experiences`) with `Magiel Black`.
  - **Calibrated Spatial Grid & Motion**: Combines `1501px` container bounds (`gap: 10px`, padding `30px`) with `cubic-bezier(0.25,0.1,0.25,1)` easing and Framer Motion (`motion/react`) Layout Physics.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-undplus-com` in your global stylesheet:

:root {
  /* UNDPLUS — Brand Architecture & Spatial Design Studio (www-undplus-com) — Live-Grounded CSS Variables */
  --token-832a9c22-d657-4637-89aa-cbcc712eb257: #ca9df1; /* Color / Atmospheric Token (www-undplus-com) */
  --token-d9ed1eb8-0c54-4136-bf85-5e5373c04bfa: #ffd650; /* Color / Atmospheric Token (www-undplus-com) */
  --token-fb37ef9f-b04f-4314-9731-cff242a9823b: #93d4f2; /* Color / Atmospheric Token (www-undplus-com) */
  --token-86e11354-2bd9-45a6-a3ed-8f01f856a058: #0daa75; /* Color / Atmospheric Token (www-undplus-com) */
  --token-d07c03e8-e9f2-468d-8b3a-4c5f89f3e77a: #f3c6b1; /* Color / Atmospheric Token (www-undplus-com) */
  --token-54b8b414-a4ad-4bad-a655-869fc0cbd561: #f08fc7; /* Color / Atmospheric Token (www-undplus-com) */
  --text-decoration-skip-ink: var(--framer-text-decoration-skip-ink); /* Typography Ink Token (www-undplus-com) */
  --text-underline-offset: var(--framer-text-decoration-offset); /* Typography Ink Token (www-undplus-com) */
  --font-family: var(--framer-font-family); /* Typography / Scale Token (www-undplus-com) */
  --font-style: var(--framer-font-style); /* Typography / Scale Token (www-undplus-com) */
  --font-weight: var(--framer-font-weight); /* Typography / Scale Token (www-undplus-com) */
  --text-color: var(--framer-text-color); /* Typography Ink Token (www-undplus-com) */
  --letter-spacing: var(--framer-letter-spacing); /* Typography / Scale Token (www-undplus-com) */
  --font-size: var(--framer-font-size); /* Typography / Scale Token (www-undplus-com) */
  --text-transform: var(--framer-text-transform); /* Typography Ink Token (www-undplus-com) */
  --line-height: var(--framer-line-height); /* Typography / Scale Token (www-undplus-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `body` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#ffd650` — grounded in live computed `section` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#0091f2` — grounded in WCAG 3.0:1+ calibrated accent derived from `.framer-AYmJg .framer-1dooqsd { color: #0099ff }`
- **Secondary / Muted Copy**: `#007acc` — grounded in contrast-calibrated muted step derived from `.framer-AYmJg .framer-1dooqsd { color: #0099ff }`
- **Structural Hairline Border**: `#c7c7c7` — grounded in calibrated hairline divider step between `#ffffff` and `#000000`
- **Variable Token (`--token-832a9c22-d657-4637-89aa-cbcc712eb257`)**: `#ca9df1` — grounded in `var(--token-832a9c22-d657-4637-89aa-cbcc712eb257)` in `:root`
- **Variable Token (`--token-fb37ef9f-b04f-4314-9731-cff242a9823b`)**: `#93d4f2` — grounded in `var(--token-fb37ef9f-b04f-4314-9731-cff242a9823b)` in `:root`
- **Variable Token (`--token-86e11354-2bd9-45a6-a3ed-8f01f856a058`)**: `#0daa75` — grounded in `var(--token-86e11354-2bd9-45a6-a3ed-8f01f856a058)` in `:root`
- **Variable Token (`--token-d07c03e8-e9f2-468d-8b3a-4c5f89f3e77a`)**: `#f3c6b1` — grounded in `var(--token-d07c03e8-e9f2-468d-8b3a-4c5f89f3e77a)` in `:root`
- **Variable Token (`--token-54b8b414-a4ad-4bad-a655-869fc0cbd561`)**: `#f08fc7` — grounded in `var(--token-54b8b414-a4ad-4bad-a655-869fc0cbd561)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1501px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `30px` lateral canvas padding with `10px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1501px`, `gap: 10px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `30px` horizontal padding
- **Media Queries**: `@media (min-width: 1200px)`, `@media (min-width: 810px) and (max-width: 1199.98px)`, `@media (max-width: 809.98px)`, `@media (max-width:809.98px)`
- **Corner Radii**: `0px` (sharp unrounded corners)

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Poppins Bold`
- **Body Font Stack**: `Magiel Black`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 52px`, `line-height: 62.4px`, `font-weight: 700`); rule `h1` (`font-size: 108px`, `line-height: 1.1em`, `letter-spacing: 0em`, `font-weight: 700`)
- **H2 Section Rule**: live computed `h2` (`font-size: 205px`, `line-height: 184.5px`, `font-weight: 900`, `letter-spacing: 14.35px`)
- **Body Copy Rule**: live computed `body` (`font-size: 12px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 13px`, `line-height: 1.6em`, `letter-spacing: 0em`, `font-weight: 400`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 52px`, `line-height: 62.4px`, `font-weight: 500`); CSS variables `--letter-spacing: var(--framer-letter-spacing)`

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-undplus-com` (`UNDPLUS — Brand Architecture & Spatial Design Studio`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.framer-dYpKI> — `www-undplus-com`)**:
   - DOM & Selectors: Landmark `<header class="framer-dYpKI">` (`1440px`) hosting `UNDPLUS — Brand Architecture & Spati` navigation (`Brand Architecture · Retail & Hospitality · Workplace & New Work · More projects`), DOM attributes (`data-redirect-timezone="1"`, `data-framer-hydrate-v2="("routeId":"augiA20Il..."`, `data-framer-ssr-released-at="2026-11-18T13:31:57.497Z"`, `data-framer-page-optimized-at="2026-11-20T08:18:56.635Z"`), and stylesheet rule `body { --framer-will-change-filter-override:none }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.framer-dYpKI> — www-undplus-com)** (`www-undplus-com`) adapts across `@media (min-width: 1200px)`, `@media (min-width: 810px) and (max-width: 1199.98px)`, `@media (max-width: 809.98px)`, `@media (max-width:809.98px)` with `cubic-bezier(0.25,0.1,0.25,1)` transitions and links `Brand Architecture · Retail & Hospitality · Workplace & New Work · More projects`.
2. **Hero Stage & Focal Lead (<section.framer-ap504g> — `UNDPLUS Studio for brand experienc`)**:
   - DOM & Selectors: Landmark `<section class="framer-ap504g">` presenting display lead `UNDPLUS Studio for brand experiences in real life` and copy excerpt *"or just the degree you need."* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×2616px` mobile) sets `#ffffff` background with `#000000` headline `UNDPLUS Studio for brand experiences in real life`.
3. **Primary Showcase & Content Grid (<section.framer-AYmJg> — `or just the degree you need.`)**:
   - DOM & Selectors: Landmark `<section class="framer-AYmJg">` rendering section `or just the degree you need.` with copy *"brand experiences in real life b r a n d e x p e r i e n c e s i "*, asset references (`cXo2Pf7EWgS5at03i8N3qhgZg.svg`, `S6PCFl3VKfoljDTPsWBO3MD8eps.svg`, `U2mu30OyPRwHZ1Hq7pp8ryGs.mp4`, `z7Jwt3G0Dvq1ZmbzA5L9d07JNY.webp`), and grid rule `.framer-fit-text .framer-text { white-space:nowrap;white-space-collapse:preserve }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.framer-AYmJg> — or just the degree you need.)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1501px`, `gap: 10px`) on desktop and Single-column vertical stack at `390px` viewport width with `30px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.framer-3gfgd> — `brand experiences in real life b r`)**:
   - DOM & Selectors: Landmark `<section class="framer-3gfgd">` framing `brand experiences in real life b r a n d e x p e` and `brand experiences in real life` (*"brand experiences in real life"*) with `#ffd650` surface cards, `#0091f2` accents, and `.framer-image.framer-text { max-width:100%;height:auto;display:block }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.framer-3gfgd> — brand experiences in real life b r)** uses `0px` (sharp unrounded corners) radii, `#0091f2` highlights, and assets (cXo2Pf7EWgS5at03i8N3qhgZg.svg, S6PCFl3VKfoljDTPsWBO3MD8eps.svg, U2mu30OyPRwHZ1Hq7pp8ryGs.mp4).
5. **Colophon & Global Directory Footer (<footer.framer-LFW7G> — `https://www.undplus.com`)**:
   - DOM & Selectors: Landmark `<footer class="framer-LFW7G">` anchoring `UNDPLUS — Brand Architecture & S` footer links (`Brand Architecture · Retail & Hospitality · Workplace & New Work · More projects`), copy *"b r a n d e x p e r i e n c e s i n r e a l l i f e"*, and `#c7c7c7` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.framer-LFW7G> — https://www.undplus.com)** aligns to `1501px` (non-`@media` desktop container stylesheet rule) with `30px` lateral canvas padding with `10px` grid gap and attributes (data-redirect-timezone="1", data-framer-hydrate-v2="("routeId":"augiA20Il...", data-framer-ssr-released-at="2026-11-18T13:31:57.497Z").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"or just the degree you need."*
- Copy Excerpt 2: *"brand experiences in real life b r a n d e x p e r i e n c e s i n r e a l l i f e"*
- Copy Excerpt 3: *"brand experiences in real life"*
- Copy Excerpt 4: *"b r a n d e x p e r i e n c e s i n r e a l l i f e"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.25,0.1,0.25,1)`
- **Extracted Stylesheet Rules (`www-undplus-com`)**:
- `body { --framer-will-change-filter-override:none }`
- `.framer-fit-text .framer-text { white-space:nowrap;white-space-collapse:preserve }`
- `.framer-image.framer-text { max-width:100%;height:auto;display:block }`
- `ol.framer-text { --list-style-type:decimal }`
- `li.framer-text { counter-increment:list-item;padding-inline-start:2ch;list-style:"" }`
- **Per-Selector Transition Rules**:
- **Selector `<header.framer-dYpKI>`**: `transition: opacity 0.3s cubic-bezier(0.25,0.1,0.25,1), transform 0.3s cubic-bezier(0.25,0.1,0.25,1)` calibrated for `www-undplus-com`.
- **Selector `<section.framer-ap504g>`**: `transition: transform 0.55s cubic-bezier(0.25,0.1,0.25,1), opacity 0.55s cubic-bezier(0.25,0.1,0.25,1)` calibrated for `www-undplus-com`.
- **Standard CSS Easing (`cubic-bezier(0.25,0.1,0.25,1)`)**: Default timing curve (no custom `cubic-bezier()` declared in captured CSS).
- **Runtime Interaction Engine**: Integrates Framer Motion (`motion/react`) Layout Physics with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-undplus-com`)**: Orchestrate `<section.framer-ap504g>` (`UNDPLUS Studio for brand experien...`, `52.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.25,0.1,0.25,1)` and spring `{ stiffness: 260, damping: 24, mass: 0.85 }`.
- **Scroll & Motion Runtime (`www-undplus-com`)**: Implement `native` progression up to `10120px` across `8` chapters via Framer Motion (`motion/react`) (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-undplus-com`)**: UNDPLUS Studio for brand ex... (0%) -> Section @ 9% (9%) -> 360° FULL SERVICE (28%) -> WORK DONE (46%) -> WORK DONE (55%) -> WORK DONE (74%) -> T UCH (92%) -> Footer / Bottom (100%).
- **Hover & State Micro-Physics (`www-undplus-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.framer-ap504g>` and `<section.framer-AYmJg>` with `cubic-bezier(0.25,0.1,0.25,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-undplus-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | UNDPLUS Studio for brand experiences in real... | `0` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `9%` | Section @ 9% | `0` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `2550px` | `28%` | 360° FULL SERVICE | `0` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `4250px` | `46%` | WORK DONE | `0` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `5100px` | `55%` | WORK DONE | `0` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `6800px` | `74%` | WORK DONE | `0` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `8500px` | `92%` | T UCH | `0` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `9220px` | `100%` | Footer / Bottom | `0` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | UNDPLUS Studio for brand experiences in r... | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `4288px` | `50%` | WORK DONE | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `8576px` | `100%` | Footer / Bottom | [mobile-step-03.webp](assets/mobile-step-03.webp) |

