---
title: "UI Prompt Blueprint: dream-with-ai-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "dream-with-ai-com"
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
archetype: "Dark-Substrate WebGL / Canvas Interactive Experience (`#0b0b0b` / `#a04a2a`)"
---

# UI Design System & Master Generation Blueprint: dream-with-ai-com

> **Dream with AI** (https://dream-with-ai.com) — Can an AI feel anything? If it could, what would it dream? Every night an AI dreams up a whole new world, with its own visuals and sounds...

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Dream with AI** (`https://dream-with-ai.com`). Can an AI feel anything? If it could, what would it dream? Every night an AI dreams up a whole new world, with its own visuals and sounds...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Dark-Substrate WebGL / Canvas Interactive Experience (`#0b0b0b` / `#a04a2a`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#0b0b0b` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#e4e0d6` primary typography and `#a04a2a` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Cormorant Garamond` for display copy (`Dream with AI`) with `Georgia` and `JetBrains Mono`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 6px`, padding `6px`) with `cubic-bezier(.2,.7,.2,1)` easing and Three.js / WebGL Canvas Pipeline.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` viewport stage).
- **Canvas Lateral Padding & Spacing**: `6px` lateral canvas padding with `6px` grid gap.
- **Border Radius Scale**: `0px` (sharp unrounded corners).

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 6px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `6px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (max-width:640px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#0b0b0b` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#e4e0d6` | live computed `button` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#1a1a1a` | `.case-row select { background: #1a1a1a }` |
| **Interactive Accent / Highlight** | `#a04a2a` | `var(--dxlAccent)` in `:root` |
| **Secondary / Muted Copy** | `#d9d9d9` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#494949` | `.case-row select { border: #494949 }` |
| **Variable Token (`--paper`)** | `#d6cebe` | `var(--paper)` in `:root` |
| **Variable Token (`--ink`)** | `#1c120d` | `var(--ink)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--dxl-bg` | `var(--dxlBg)` | Canvas / Surface Token |
| `--dxl-fg` | `var(--dxlFg)` | Typography Ink Token |
| `--dxl-accent` | `var(--dxlAccent)` | Brand / Palette Token |
| `--paper` | `#d6cebe` | Canvas / Surface Token |
| `--ink` | `#1c120d` | Typography Ink Token |
| `--rust` | `#a04a2a` | Color / Atmospheric Token |
| `--dxl-mark-font` | `500 11px/1 "JetBrains Mono", ui-monospace, monospace` | Typography / Scale Token |
| `--dxl-mark-tracking` | `.08em` | Typography / Scale Token |
| `--dxl-mark-case` | `uppercase` | Design System Custom Token |
| `--dxl-mark-fg` | `var(--ink)` | Typography Ink Token |
| `--dxl-mark-bg` | `none` | Canvas / Surface Token |
| `--dxlBg` | `#0b0b0b` | Canvas / Surface Token |
| `--dxlFg` | `#d9d9d9` | Typography Ink Token |
| `--dxlAccent` | `#a04a2a` | Brand / Palette Token |
| `--wash` | `#0b0b0b` | Color / Atmospheric Token |
| `--text` | `#e4e0d6` | Typography Ink Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Cormorant Garamond`.
- **Primary Body Stack**: `Georgia`.
- **Technical / Metadata Stack**: `JetBrains Mono`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 92px`, `line-height: 87.4px`, `font-weight: 400`, `letter-spacing: -0.92px`); rule `h1` (`letter-spacing: -.01em`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 54px`, `line-height: 51.3px`, `font-weight: 400`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 17px`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 11px`, `line-height: 11px`, `font-weight: 500`, `letter-spacing: 0.88px`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.2,.7,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.dxl-mark[data-astro-cid-n6wkilw4]`**: `transition: opacity .2s` extracted from `dream-with-ai-com` stylesheet.
- **Selector `.hint`**: `transition: opacity 1.6s` extracted from `dream-with-ai-com` stylesheet.
- **Selector `.menu.leaving .plate`**: `transition: transform 1.6s ease-in-out` extracted from `dream-with-ai-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.2,.7,.2,1)`)**: Governs interactive state transitions across `<header.noir>` and `<div.paper:nth(2)>`.
- **Runtime Interaction Engine**: Integrates Three.js / WebGL Canvas Pipeline with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `WebGL/Canvas`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Dream with AI                              │
│ ====================================================================== │
│ [ <header.noir> (1440px)              | DEPT® LABS · BY DEPT® LABS   ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <div.paper> (w=1440px)                                 | │
│ | H1: Dream with AI                                                  | │
│ | Substrate: #0b0b0b | Ink: #e4e0d6 | Accent: #a04a2a                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<div.paper:nth(2)>) max-w: 1440px                   | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Every night I dream up a new |  | An art piece by x09, brought | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<div.paper:nth(3)>) — Every night an AI dre         | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.notice>     ) | https://dream-with-ai.com            │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 6px)        │
│ ====================================================================== │
│ [ HEADER BAR (<header.noir>           ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<div.paper>) — 390px Vertical Lead                     | │
│ | H1: Dream with AI                                                  | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<div.paper:nth(2)>) — 1-Col Stack                  | │
│ | [ Item 1: Every night I dream up a new world. This is what       ] | │
│ | [ Item 2: An art piece by x09, brought to life by DEPT® LA       ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<div.paper:nth(3)>) — 1-Col (Every night an AI )     | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.notice>     ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.noir> — `dream-with-ai-com`)**:
   - Landmark `<header class="noir">` (`1440px`) hosting `Dream with AI` navigation (`DEPT® LABS · BY DEPT® LABS`), DOM attributes (`data-engine="three.js r180"`, `data-engine="three.js r180"`, `data-track="Start"`, `data-track-with="camera"`), and stylesheet rule `body { -webkit-user-select:none;user-select:none;-webkit-touch-callout:none;-we... }`.
2. **Hero Stage & Focal Lead (<div.paper> — `Dream with AI`)**:
   - Landmark `<div class="paper">` presenting display lead `Dream with AI` and copy excerpt *"Every night I dream up a new world. This is what I see, when nobo"* over `#0b0b0b` canvas and `#e4e0d6` ink.
3. **Primary Showcase & Content Grid (<div.paper:nth(2)> — `Every night I dream up a new world`)**:
   - Landmark `<div class="paper">` rendering section `Every night I dream up a new world. This is what` with copy *"An art piece by x09, brought to life by DEPT® LABS"*, asset references (`sitemap-index.xml`, `fonts.googleapis.com`, `fonts.gstatic.com`, `css2`), and grid rule `lids { z-index:8;pointer-events:none }`.
4. **Interactive Detail & Feature Matrix (<div.paper:nth(3)> — `An art piece by x09, brought to li`)**:
   - Landmark `<div class="paper">` framing `An art piece by x09, brought to life by DEPT® LA` and `Every night an AI dreams a new world, engraved l` (*"Every night an AI dreams a new world, engraved like Escher and me"*) with `#1a1a1a` surface cards, `#a04a2a` accents, and `.menu .plate { position:relative;max-width:620px;padding:38px 44px 30px }`.
5. **Colophon & Global Directory Footer (<footer.notice> — `https://dream-with-ai.com`)**:
   - Landmark `<footer class="notice">` anchoring `Dream with AI` footer links (`DEPT® LABS · BY DEPT® LABS`), copy *"Blink, and the dream moves on. Close your eyes and keep them"*, and `#494949` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Dream with AI` · sticky/fixed elements: `1`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: dream-with-ai-com (Dream with AI)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `dream-with-ai-com` (**Dream with AI** — `https://dream-with-ai.com`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#0b0b0b` / `#a04a2a`).
- **Identity & Domain Context**: Can an AI feel anything? If it could, what would it dream? Every night an AI dreams up a whole new world, with its own visuals and sounds...
- **Primary Substrate**: `#0b0b0b` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#e4e0d6`, **Accent / Highlight**: `#a04a2a`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#0b0b0b` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#e4e0d6` primary typography and `#a04a2a` accents.
  - **Grounded Typographic Hierarchy**: Pairs `Cormorant Garamond` for display copy (`Dream with AI`) with `Georgia` and `JetBrains Mono`.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 6px`, padding `6px`) with `cubic-bezier(.2,.7,.2,1)` easing and Three.js / WebGL Canvas Pipeline.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `dream-with-ai-com` in your global stylesheet:

:root {
  /* Dream with AI (dream-with-ai-com) — Live-Grounded CSS Variables */
  --dxl-bg: var(--dxlBg); /* Canvas / Surface Token (dream-with-ai-com) */
  --dxl-fg: var(--dxlFg); /* Typography Ink Token (dream-with-ai-com) */
  --dxl-accent: var(--dxlAccent); /* Brand / Palette Token (dream-with-ai-com) */
  --paper: #d6cebe; /* Canvas / Surface Token (dream-with-ai-com) */
  --ink: #1c120d; /* Typography Ink Token (dream-with-ai-com) */
  --rust: #a04a2a; /* Color / Atmospheric Token (dream-with-ai-com) */
  --dxl-mark-font: 500 11px/1 "JetBrains Mono", ui-monospace, monospace; /* Typography / Scale Token (dream-with-ai-com) */
  --dxl-mark-tracking: .08em; /* Typography / Scale Token (dream-with-ai-com) */
  --dxl-mark-case: uppercase; /* Design System Custom Token (dream-with-ai-com) */
  --dxl-mark-fg: var(--ink); /* Typography Ink Token (dream-with-ai-com) */
  --dxl-mark-bg: none; /* Canvas / Surface Token (dream-with-ai-com) */
  --dxlBg: #0b0b0b; /* Canvas / Surface Token (dream-with-ai-com) */
  --dxlFg: #d9d9d9; /* Typography Ink Token (dream-with-ai-com) */
  --dxlAccent: #a04a2a; /* Brand / Palette Token (dream-with-ai-com) */
  --wash: #0b0b0b; /* Color / Atmospheric Token (dream-with-ai-com) */
  --text: #e4e0d6; /* Typography Ink Token (dream-with-ai-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#0b0b0b` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#e4e0d6` — grounded in live computed `button` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#1a1a1a` — grounded in `.case-row select { background: #1a1a1a }`
- **Interactive Accent / Highlight**: `#a04a2a` — grounded in `var(--dxlAccent)` in `:root`
- **Secondary / Muted Copy**: `#d9d9d9` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#494949` — grounded in `.case-row select { border: #494949 }`
- **Variable Token (`--paper`)**: `#d6cebe` — grounded in `var(--paper)` in `:root`
- **Variable Token (`--ink`)**: `#1c120d` — grounded in `var(--ink)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` viewport stage)
- **Padding & Gutters**: `6px` lateral canvas padding with `6px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 6px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `6px` horizontal padding
- **Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (max-width:640px)`
- **Corner Radii**: `0px` (sharp unrounded corners)

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Cormorant Garamond`
- **Body Font Stack**: `Georgia`
- **Monospace / Technical Font Stack**: `JetBrains Mono`
- **H1 Display Rule**: live computed `h1` (`font-size: 92px`, `line-height: 87.4px`, `font-weight: 400`, `letter-spacing: -0.92px`); rule `h1` (`letter-spacing: -.01em`)
- **H2 Section Rule**: live computed `h2` (`font-size: 54px`, `line-height: 51.3px`, `font-weight: 400`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 17px`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 11px`, `line-height: 11px`, `font-weight: 500`, `letter-spacing: 0.88px`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `dream-with-ai-com` (`Dream with AI`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.noir> — `dream-with-ai-com`)**:
   - DOM & Selectors: Landmark `<header class="noir">` (`1440px`) hosting `Dream with AI` navigation (`DEPT® LABS · BY DEPT® LABS`), DOM attributes (`data-engine="three.js r180"`, `data-engine="three.js r180"`, `data-track="Start"`, `data-track-with="camera"`), and stylesheet rule `body { -webkit-user-select:none;user-select:none;-webkit-touch-callout:none;-we... }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.noir> — dream-with-ai-com)** (`dream-with-ai-com`) adapts across `@media (prefers-reduced-motion:reduce)`, `@media (max-width:640px)` with `cubic-bezier(.2,.7,.2,1)` transitions and links `DEPT® LABS · BY DEPT® LABS`.
2. **Hero Stage & Focal Lead (<div.paper> — `Dream with AI`)**:
   - DOM & Selectors: Landmark `<div class="paper">` presenting display lead `Dream with AI` and copy excerpt *"Every night I dream up a new world. This is what I see, when nobo"* over `#0b0b0b` canvas and `#e4e0d6` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×872px` mobile) sets `#0b0b0b` background with `#e4e0d6` headline `Dream with AI`.
3. **Primary Showcase & Content Grid (<div.paper:nth(2)> — `Every night I dream up a new world`)**:
   - DOM & Selectors: Landmark `<div class="paper">` rendering section `Every night I dream up a new world. This is what` with copy *"An art piece by x09, brought to life by DEPT® LABS"*, asset references (`sitemap-index.xml`, `fonts.googleapis.com`, `fonts.gstatic.com`, `css2`), and grid rule `lids { z-index:8;pointer-events:none }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<div.paper:nth(2)> — Every night I dream up a new world)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 6px`) on desktop and Single-column vertical stack at `390px` viewport width with `6px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<div.paper:nth(3)> — `An art piece by x09, brought to li`)**:
   - DOM & Selectors: Landmark `<div class="paper">` framing `An art piece by x09, brought to life by DEPT® LA` and `Every night an AI dreams a new world, engraved l` (*"Every night an AI dreams a new world, engraved like Escher and me"*) with `#1a1a1a` surface cards, `#a04a2a` accents, and `.menu .plate { position:relative;max-width:620px;padding:38px 44px 30px }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<div.paper:nth(3)> — An art piece by x09, brought to li)** uses `0px` (sharp unrounded corners) radii, `#a04a2a` highlights, and assets (sitemap-index.xml, fonts.googleapis.com, fonts.gstatic.com).
5. **Colophon & Global Directory Footer (<footer.notice> — `https://dream-with-ai.com`)**:
   - DOM & Selectors: Landmark `<footer class="notice">` anchoring `Dream with AI` footer links (`DEPT® LABS · BY DEPT® LABS`), copy *"Blink, and the dream moves on. Close your eyes and keep them"*, and `#494949` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.notice> — https://dream-with-ai.com)** aligns to `1440px` (full-bleed `100%` viewport stage) with `6px` lateral canvas padding with `6px` grid gap and attributes (data-engine="three.js r180", data-engine="three.js r180", data-track="Start").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Every night I dream up a new world. This is what I see, when nobody is asking me a..."*
- Copy Excerpt 2: *"An art piece by x09, brought to life by DEPT® LABS"*
- Copy Excerpt 3: *"Every night an AI dreams a new world, engraved like Escher and melted like Dalí, a..."*
- Copy Excerpt 4: *"Blink, and the dream moves on. Close your eyes and keep them closed, and you wake..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.2,.7,.2,1)`
- **Extracted Stylesheet Rules (`dream-with-ai-com`)**:
- `body { -webkit-user-select:none;user-select:none;-webkit-touch-callout:none;-we... }`
- `lids { z-index:8;pointer-events:none }`
- `.menu .plate { position:relative;max-width:620px;padding:38px 44px 30px }`
- `.menu h1 { font:400 clamp(40px,11vw,92px)/.95 "Cormorant Garamond",Georgia,serif;ma... }`
- `.menu p { font:italic 400 21px/1.38 Cormorant Garamond,Georgia,serif;max-width:460... }`
- **Per-Selector Transition Rules**:
- **Selector `.dxl-mark[data-astro-cid-n6wkilw4]`**: `transition: opacity .2s` extracted from `dream-with-ai-com` stylesheet.
- **Selector `.hint`**: `transition: opacity 1.6s` extracted from `dream-with-ai-com` stylesheet.
- **Selector `.menu.leaving .plate`**: `transition: transform 1.6s ease-in-out` extracted from `dream-with-ai-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.2,.7,.2,1)`)**: Governs interactive state transitions across `<header.noir>` and `<div.paper:nth(2)>`.
- **Runtime Interaction Engine**: Integrates Three.js / WebGL Canvas Pipeline with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`dream-with-ai-com`)**: Orchestrate `<div.paper>` (`Dream with AI`, `92.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.2,.7,.2,1)` and spring `{ stiffness: 300, damping: 32, mass: 0.9 }`.
- **Scroll & Motion Runtime (`dream-with-ai-com`)**: Implement `wheel` progression up to `900px` across `1` chapters via Three.js / WebGL stage + Framer Motion (`motion/react`) HUD (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`dream-with-ai-com`)**: Dream with AI (0%).
- **Hover & State Micro-Physics (`dream-with-ai-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<div.paper>` and `<div.paper:nth(2)>` with `cubic-bezier(.2,.7,.2,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `dream-with-ai-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Dream with AI | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Dream with AI | [mobile-step-01.webp](assets/mobile-step-01.webp) |

