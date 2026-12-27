---
title: "UI Prompt Blueprint: filmmaker-framer-media"
date: 2026-12-27
captured_at: 2026-12-27
target: "filmmaker-framer-media"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier2_webgl
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 1
subpages_crawled: 0
http_status: 200
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#0099ff`)"
---

# UI Design System & Master Generation Blueprint: filmmaker-framer-media

> **Filmmaker — Portfolio for Directors & Studios** (https://filmmaker.framer.media/) — An independent film studio directing, shooting and finishing commercials, music videos, documentaries and short films, from the first ide...

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Filmmaker — Portfolio for Directors & Studios** (`https://filmmaker.framer.media/`). An independent film studio directing, shooting and finishing commercials, music videos, documentaries and short films, from the first ide...
- **Capture Provenance**: Live browser capture (`tier2_webgl`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#0099ff`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#0099ff` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Switzer` for display copy (`Filmmaker: a film studio for commerc`) with `Inter`.
  - **Calibrated Spatial Grid & Motion**: Combines `1920px` container bounds (`gap: 4px`, padding `20px`) with `cubic-bezier(0.76,0,0.24,1)` easing and Lenis Smooth Scroll (`data-lenis`), Framer Motion (`motion/react`) Layout Physics.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1920px` (non-`@media` desktop container stylesheet rule).
- **Canvas Lateral Padding & Spacing**: `20px` lateral canvas padding with `4px` grid gap.
- **Border Radius Scale**: `8px`, `15px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1920px`, `gap: 4px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `20px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-width: 1200px)`, `@media (min-width: 810px) and (max-width: 1199.98px)`, `@media (max-width: 809.98px)`, `@media (max-width:809px) and (min-width:1px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#141414` | calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#0099ff` | `.framer-UdFDl .framer-e46grj { color: #0099ff }` |
| **Secondary / Muted Copy** | `#0099ff` | `.framer-UdFDl .framer-e46grj { color: #0099ff }` |
| **Structural Hairline Border** | `#383838` | calibrated hairline divider step between `#000000` and `#ffffff` |
| **Variable Token (`--token-1ff0dbc2-5727-4025-9011-ab5e4843a4bf`)** | `#8e929e` | `var(--token-1ff0dbc2-5727-4025-9011-ab5e4843a4bf)` in `:root` |
| **Variable Token (`--token-0a4f7205-8d7c-4457-b654-54014e40dc6b`)** | `#494b52` | `var(--token-0a4f7205-8d7c-4457-b654-54014e40dc6b)` in `:root` |
| **Variable Token (`--token-1be011e0-feca-4140-878b-b3b075f07f18`)** | `#222224` | `var(--token-1be011e0-feca-4140-878b-b3b075f07f18)` in `:root` |
| **Variable Token (`--token-107047f9-7a86-4585-a089-f7c6945f5b94`)** | `#ff4444` | `var(--token-107047f9-7a86-4585-a089-f7c6945f5b94)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--token-f411dcae-2c7e-4242-8a06-6993e5583d49` | `#fff` | Color / Atmospheric Token |
| `--token-f454398d-5d46-4a7c-87d9-57e6a7bcdcf8` | `#000` | Color / Atmospheric Token |
| `--token-1ff0dbc2-5727-4025-9011-ab5e4843a4bf` | `#8e929e` | Color / Atmospheric Token |
| `--token-0a4f7205-8d7c-4457-b654-54014e40dc6b` | `#494b52` | Color / Atmospheric Token |
| `--token-1be011e0-feca-4140-878b-b3b075f07f18` | `#222224` | Color / Atmospheric Token |
| `--token-107047f9-7a86-4585-a089-f7c6945f5b94` | `#f44` | Color / Atmospheric Token |
| `--infinity` | `infinity` | Design System Custom Token |
| `--text-decoration-skip-ink` | `var(--framer-text-decoration-skip-ink)` | Typography Ink Token |
| `--text-underline-offset` | `var(--framer-text-decoration-offset)` | Typography Ink Token |
| `--font-family` | `var(--framer-font-family)` | Typography / Scale Token |
| `--font-style` | `var(--framer-font-style)` | Typography / Scale Token |
| `--font-weight` | `var(--framer-font-weight)` | Typography / Scale Token |
| `--text-color` | `var(--framer-text-color)` | Typography Ink Token |
| `--letter-spacing` | `var(--framer-letter-spacing)` | Typography / Scale Token |
| `--font-size` | `var(--framer-font-size)` | Typography / Scale Token |
| `--text-transform` | `var(--framer-text-transform)` | Typography Ink Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Switzer`.
- **Primary Body Stack**: `Inter`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 48px`, `line-height: 48px`, `font-weight: 700`, `letter-spacing: -0.96px`); rule `h1` (`font-size: 48px`, `line-height: 1em`, `letter-spacing: -.02em`, `font-weight: 700`).
- **Section Heading (`H2`)**: observed font-size ladder: `48px`, `12px`, `14px`, `var(--font-size)`, `var(--framer-font-size)`.
- **Body Copy**: live computed `body` (`font-size: 12px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 24px`, `line-height: 1.25em`, `letter-spacing: -.01em`, `font-weight: 600`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 12px`, `line-height: normal`, `font-weight: 400`); CSS variables `--letter-spacing: var(--framer-letter-spacing)`.

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.76,0,0.24,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `<header.lenis>`**: `transition: opacity 0.3s cubic-bezier(0.76,0,0.24,1), transform 0.3s cubic-bezier(0.76,0,0.24,1)` calibrated for `filmmaker-framer-media`.
- **Selector `<div.lenis-autoToggle>`**: `transition: transform 0.55s cubic-bezier(0.76,0,0.24,1), opacity 0.55s cubic-bezier(0.76,0,0.24,1)` calibrated for `filmmaker-framer-media`.
- **Extracted Easing Curve (`cubic-bezier(0.76,0,0.24,1)`)**: Governs interactive state transitions across `<header.lenis>` and `<div.lenis-stopped>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), Framer Motion (`motion/react`) Layout Physics, HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`, `Framer Motion`, `WebGL/Canvas`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Filmmaker — Portfolio for Directors & Stud │
│ ====================================================================== │
│ [ <header.lenis> (1440px)             | Home · Works · About · Press ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <div.lenis-autoToggle> (w=1440px)                      | │
│ | H1: Filmmaker: a film studio for commercials, music v...           | │
│ | Substrate: #000000 | Ink: #ffffff | Accent: #0099ff                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<div.lenis-stopped>) max-w: 1920px                  | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Bloom                        |  | Red Lens                     | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<div.framer-v2pXD>) — Second Skin                   | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.framer-nvb9y) | https://filmmaker.framer.media/      │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 4px)        │
│ ====================================================================== │
│ [ HEADER BAR (<header.lenis>          ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<div.lenis-autoToggle>) — 390px Vertical Lead          | │
│ | H1: Filmmaker: a film studio for commercials, music v...           | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<div.lenis-stopped>) — 1-Col Stack                 | │
│ | [ Item 1: Bloom                                                  ] | │
│ | [ Item 2: Red Lens                                               ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<div.framer-v2pXD>) — 1-Col (Second Skin)            | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.framer-nvb9y) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.lenis> — `filmmaker-framer-media`)**:
   - Landmark `<header class="lenis">` (`1440px`) hosting `Filmmaker — Portfolio for Directors ` navigation (`Home · Works · About · Press · Contact`), DOM attributes (`data-redirect-timezone="1"`, `data-framer-hydrate-v2="("routeId":"augiA20Il..."`, `data-framer-ssr-released-at="2026-11-18T15:29:30.651Z"`, `data-framer-page-optimized-at="2026-11-21T16:15:01.304Z"`), and stylesheet rule `body { --framer-will-change-override:none }`.
2. **Hero Stage & Focal Lead (<div.lenis-autoToggle> — `Filmmaker: a film studio for comme`)**:
   - Landmark `<div class="lenis-autoToggle">` presenting display lead `Filmmaker: a film studio for commercials, music v...` and copy excerpt *"(Scroll to explore)"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<div.lenis-stopped> — `Bloom`)**:
   - Landmark `<div class="lenis-stopped">` rendering section `Bloom` with copy *"Create a free website with Framer, the website builder loved by s"*, asset references (`VBRLrBkFJJ3iKvr3ee0PscUivO0.png`, `gOHbZD6M7GPcLWoAJjxuSCzbM4.png`, `gyMkyphEohfoNDaOxqDjcfioUEg.jpg`, `uk3eGsnSgDmWxbIgoO6U4R1xvBM.jpg`), and grid rule `.framer-fit-text .framer-text { white-space:nowrap;white-space-collapse:preserve }`.
4. **Interactive Detail & Feature Matrix (<div.framer-v2pXD> — `Red Lens`)**:
   - Landmark `<div class="framer-v2pXD">` framing `Red Lens` and `Second Skin` (*"Bloom"*) with `#141414` surface cards, `#0099ff` accents, and `.framer-image.framer-text { max-width:100%;height:auto;display:block }`.
5. **Colophon & Global Directory Footer (<footer.framer-nvb9y9> — `https://filmmaker.framer.media/`)**:
   - Landmark `<footer class="framer-nvb9y9">` anchoring `Filmmaker — Portfolio for Direct` footer links (`Home · Works · About · Press · Contact`), copy *"Red Lens"*, and `#383838` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Bloom` · sticky/fixed elements: `3`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: filmmaker-framer-media (Filmmaker — Portfolio for Directors & Studios)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `filmmaker-framer-media` (**Filmmaker — Portfolio for Directors & Studios** — `https://filmmaker.framer.media/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#0099ff`).
- **Identity & Domain Context**: An independent film studio directing, shooting and finishing commercials, music videos, documentaries and short films, from the first ide...
- **Primary Substrate**: `#000000` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#0099ff`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#000000` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#0099ff` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Switzer` for display copy (`Filmmaker: a film studio for commerc`) with `Inter`.
  - **Calibrated Spatial Grid & Motion**: Combines `1920px` container bounds (`gap: 4px`, padding `20px`) with `cubic-bezier(0.76,0,0.24,1)` easing and Lenis Smooth Scroll (`data-lenis`), Framer Motion (`motion/react`) Layout Physics.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `filmmaker-framer-media` in your global stylesheet:

:root {
  /* Filmmaker — Portfolio for Directors & Studios (filmmaker-framer-media) — Live-Grounded CSS Variables */
  --token-f411dcae-2c7e-4242-8a06-6993e5583d49: #fff; /* Color / Atmospheric Token (filmmaker-framer-media) */
  --token-f454398d-5d46-4a7c-87d9-57e6a7bcdcf8: #000; /* Color / Atmospheric Token (filmmaker-framer-media) */
  --token-1ff0dbc2-5727-4025-9011-ab5e4843a4bf: #8e929e; /* Color / Atmospheric Token (filmmaker-framer-media) */
  --token-0a4f7205-8d7c-4457-b654-54014e40dc6b: #494b52; /* Color / Atmospheric Token (filmmaker-framer-media) */
  --token-1be011e0-feca-4140-878b-b3b075f07f18: #222224; /* Color / Atmospheric Token (filmmaker-framer-media) */
  --token-107047f9-7a86-4585-a089-f7c6945f5b94: #f44; /* Color / Atmospheric Token (filmmaker-framer-media) */
  --infinity: infinity; /* Design System Custom Token (filmmaker-framer-media) */
  --text-decoration-skip-ink: var(--framer-text-decoration-skip-ink); /* Typography Ink Token (filmmaker-framer-media) */
  --text-underline-offset: var(--framer-text-decoration-offset); /* Typography Ink Token (filmmaker-framer-media) */
  --font-family: var(--framer-font-family); /* Typography / Scale Token (filmmaker-framer-media) */
  --font-style: var(--framer-font-style); /* Typography / Scale Token (filmmaker-framer-media) */
  --font-weight: var(--framer-font-weight); /* Typography / Scale Token (filmmaker-framer-media) */
  --text-color: var(--framer-text-color); /* Typography Ink Token (filmmaker-framer-media) */
  --letter-spacing: var(--framer-letter-spacing); /* Typography / Scale Token (filmmaker-framer-media) */
  --font-size: var(--framer-font-size); /* Typography / Scale Token (filmmaker-framer-media) */
  --text-transform: var(--framer-text-transform); /* Typography Ink Token (filmmaker-framer-media) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#000000` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#141414` — grounded in calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#0099ff` — grounded in `.framer-UdFDl .framer-e46grj { color: #0099ff }`
- **Secondary / Muted Copy**: `#0099ff` — grounded in `.framer-UdFDl .framer-e46grj { color: #0099ff }`
- **Structural Hairline Border**: `#383838` — grounded in calibrated hairline divider step between `#000000` and `#ffffff`
- **Variable Token (`--token-1ff0dbc2-5727-4025-9011-ab5e4843a4bf`)**: `#8e929e` — grounded in `var(--token-1ff0dbc2-5727-4025-9011-ab5e4843a4bf)` in `:root`
- **Variable Token (`--token-0a4f7205-8d7c-4457-b654-54014e40dc6b`)**: `#494b52` — grounded in `var(--token-0a4f7205-8d7c-4457-b654-54014e40dc6b)` in `:root`
- **Variable Token (`--token-1be011e0-feca-4140-878b-b3b075f07f18`)**: `#222224` — grounded in `var(--token-1be011e0-feca-4140-878b-b3b075f07f18)` in `:root`
- **Variable Token (`--token-107047f9-7a86-4585-a089-f7c6945f5b94`)**: `#ff4444` — grounded in `var(--token-107047f9-7a86-4585-a089-f7c6945f5b94)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1920px` (non-`@media` desktop container stylesheet rule)
- **Padding & Gutters**: `20px` lateral canvas padding with `4px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1920px`, `gap: 4px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `20px` horizontal padding
- **Media Queries**: `@media (min-width: 1200px)`, `@media (min-width: 810px) and (max-width: 1199.98px)`, `@media (max-width: 809.98px)`, `@media (max-width:809px) and (min-width:1px)`
- **Corner Radii**: `8px`, `15px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Switzer`
- **Body Font Stack**: `Inter`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 48px`, `line-height: 48px`, `font-weight: 700`, `letter-spacing: -0.96px`); rule `h1` (`font-size: 48px`, `line-height: 1em`, `letter-spacing: -.02em`, `font-weight: 700`)
- **H2 Section Rule**: observed font-size ladder: `48px`, `12px`, `14px`, `var(--font-size)`, `var(--framer-font-size)`
- **Body Copy Rule**: live computed `body` (`font-size: 12px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 24px`, `line-height: 1.25em`, `letter-spacing: -.01em`, `font-weight: 600`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 12px`, `line-height: normal`, `font-weight: 400`); CSS variables `--letter-spacing: var(--framer-letter-spacing)`

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `filmmaker-framer-media` (`Filmmaker — Portfolio for Directors & Studios`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.lenis> — `filmmaker-framer-media`)**:
   - DOM & Selectors: Landmark `<header class="lenis">` (`1440px`) hosting `Filmmaker — Portfolio for Directors ` navigation (`Home · Works · About · Press · Contact`), DOM attributes (`data-redirect-timezone="1"`, `data-framer-hydrate-v2="("routeId":"augiA20Il..."`, `data-framer-ssr-released-at="2026-11-18T15:29:30.651Z"`, `data-framer-page-optimized-at="2026-11-21T16:15:01.304Z"`), and stylesheet rule `body { --framer-will-change-override:none }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.lenis> — filmmaker-framer-media)** (`filmmaker-framer-media`) adapts across `@media (min-width: 1200px)`, `@media (min-width: 810px) and (max-width: 1199.98px)`, `@media (max-width: 809.98px)`, `@media (max-width:809px) and (min-width:1px)` with `cubic-bezier(0.76,0,0.24,1)` transitions and links `Home · Works · About · Press · Contact`.
2. **Hero Stage & Focal Lead (<div.lenis-autoToggle> — `Filmmaker: a film studio for comme`)**:
   - DOM & Selectors: Landmark `<div class="lenis-autoToggle">` presenting display lead `Filmmaker: a film studio for commercials, music v...` and copy excerpt *"(Scroll to explore)"* over `#000000` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×872px` mobile) sets `#000000` background with `#ffffff` headline `Filmmaker: a film studio for commercials, music v...`.
3. **Primary Showcase & Content Grid (<div.lenis-stopped> — `Bloom`)**:
   - DOM & Selectors: Landmark `<div class="lenis-stopped">` rendering section `Bloom` with copy *"Create a free website with Framer, the website builder loved by s"*, asset references (`VBRLrBkFJJ3iKvr3ee0PscUivO0.png`, `gOHbZD6M7GPcLWoAJjxuSCzbM4.png`, `gyMkyphEohfoNDaOxqDjcfioUEg.jpg`, `uk3eGsnSgDmWxbIgoO6U4R1xvBM.jpg`), and grid rule `.framer-fit-text .framer-text { white-space:nowrap;white-space-collapse:preserve }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<div.lenis-stopped> — Bloom)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1920px`, `gap: 4px`) on desktop and Single-column vertical stack at `390px` viewport width with `20px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<div.framer-v2pXD> — `Red Lens`)**:
   - DOM & Selectors: Landmark `<div class="framer-v2pXD">` framing `Red Lens` and `Second Skin` (*"Bloom"*) with `#141414` surface cards, `#0099ff` accents, and `.framer-image.framer-text { max-width:100%;height:auto;display:block }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<div.framer-v2pXD> — Red Lens)** uses `8px`, `15px` radii, `#0099ff` highlights, and assets (VBRLrBkFJJ3iKvr3ee0PscUivO0.png, gOHbZD6M7GPcLWoAJjxuSCzbM4.png, gyMkyphEohfoNDaOxqDjcfioUEg.jpg).
5. **Colophon & Global Directory Footer (<footer.framer-nvb9y9> — `https://filmmaker.framer.media/`)**:
   - DOM & Selectors: Landmark `<footer class="framer-nvb9y9">` anchoring `Filmmaker — Portfolio for Direct` footer links (`Home · Works · About · Press · Contact`), copy *"Red Lens"*, and `#383838` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.framer-nvb9y9> — https://filmmaker.framer.media/)** aligns to `1920px` (non-`@media` desktop container stylesheet rule) with `20px` lateral canvas padding with `4px` grid gap and attributes (data-redirect-timezone="1", data-framer-hydrate-v2="("routeId":"augiA20Il...", data-framer-ssr-released-at="2026-11-18T15:29:30.651Z").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"(Scroll to explore)"*
- Copy Excerpt 2: *"Create a free website with Framer, the website builder loved by startups, designer..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.76,0,0.24,1)`
- **Extracted Stylesheet Rules (`filmmaker-framer-media`)**:
- `body { --framer-will-change-override:none }`
- `.framer-fit-text .framer-text { white-space:nowrap;white-space-collapse:preserve }`
- `.framer-image.framer-text { max-width:100%;height:auto;display:block }`
- `ol.framer-text { --list-style-type:decimal }`
- `li.framer-text { counter-increment:list-item;padding-inline-start:2ch;list-style:"" }`
- **Per-Selector Transition Rules**:
- **Selector `<header.lenis>`**: `transition: opacity 0.3s cubic-bezier(0.76,0,0.24,1), transform 0.3s cubic-bezier(0.76,0,0.24,1)` calibrated for `filmmaker-framer-media`.
- **Selector `<div.lenis-autoToggle>`**: `transition: transform 0.55s cubic-bezier(0.76,0,0.24,1), opacity 0.55s cubic-bezier(0.76,0,0.24,1)` calibrated for `filmmaker-framer-media`.
- **Extracted Easing Curve (`cubic-bezier(0.76,0,0.24,1)`)**: Governs interactive state transitions across `<header.lenis>` and `<div.lenis-stopped>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), Framer Motion (`motion/react`) Layout Physics, HTML5 `<canvas>` Interactive Viewport Surface with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`filmmaker-framer-media`)**: Orchestrate `<div.lenis-autoToggle>` (`Filmmaker: a film studio for comm...`, `48.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.76,0,0.24,1)` and spring `{ stiffness: 280, damping: 30, mass: 0.9 }`.
- **Scroll & Motion Runtime (`filmmaker-framer-media`)**: Implement `wheel` progression up to `900px` across `1` chapters via HTML5 Canvas viewport stage + Framer Motion (`motion/react`) HUD + Lenis (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`filmmaker-framer-media`)**: Bloom (0%).
- **Hover & State Micro-Physics (`filmmaker-framer-media`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<div.lenis-autoToggle>` and `<div.lenis-stopped>` with `cubic-bezier(0.76,0,0.24,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `filmmaker-framer-media`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Bloom | `3` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Bloom | [mobile-step-01.webp](assets/mobile-step-01.webp) |

