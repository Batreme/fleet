---
title: "UI Prompt Blueprint: www-kaviengcreative-com"
date: 2026-12-27
captured_at: 2026-12-27
target: "www-kaviengcreative-com"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: wheel
desktop_keyframes: 8
subpages_crawled: 0
http_status: 200
archetype: "High-Contrast Obsidian / Atmospheric Design System (`#050505` canvas, `#ffffff` ink, `#f0efe9` accent)"
---

# UI Design System & Master Generation Blueprint: www-kaviengcreative-com

> **Kavieng Cheng · Art Director and Creative** (https://www.kaviengcreative.com/) — Kavieng Cheng is a Hong Kong-based art director and creative working across advertising, product, fine art and photography.

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x872)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Kavieng Cheng · Art Director and Creative** (`https://www.kaviengcreative.com/`). Kavieng Cheng is a Hong Kong-based art director and creative working across advertising, product, fine art and photography.
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **High-Contrast Obsidian / Atmospheric Design System (`#050505` canvas, `#ffffff` ink, `#f0efe9` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#050505` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#f0efe9` accents.
  - **Grounded Typographic Hierarchy**: Uses `Heros` across display (`KAVIENG CHENG`) and body copy, paired with `Junicode` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 18px`, padding `24px`) with `cubic-bezier(.16,1,.3,1)` easing.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=0px` / doc `900px`), Mobile `390×872px` (`assets/mobile-journey.webp`, `1` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `24px` lateral canvas padding with `18px` grid gap.
- **Border Radius Scale**: `8px`, `50%`, `5px`, `6px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 18px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `24px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (max-width:700px)`, `@media (max-width:900px)`, `@media (prefers-reduced-motion:reduce)`, `@media (max-width:380px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#050505` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#000000` | `body { background: black }` (`#000000`) |
| **Interactive Accent / Highlight** | `#f0efe9` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#f0efe9` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#323130` | `var(--rule-light)` in `:root` (`rgba(240, 239, 233, .19)`) |
| **Variable Token (`--page-grey`)** | `#c9c8c3` | `var(--page-grey)` in `:root` |
| **Variable Token (`--hard-ink`)** | `#0a0a09` | `var(--hard-ink)` in `:root` |
| **Variable Token (`--graphite`)** | `#8a8a84` | `var(--graphite)` in `:root` |
| **Variable Token (`--silver`)** | `#aaa9a2` | `var(--silver)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--archive-black` | `#050505` | Canvas / Surface Token |
| `--paper` | `#f0efe9` | Canvas / Surface Token |
| `--page-grey` | `#c9c8c3` | Color / Atmospheric Token |
| `--hard-ink` | `#0a0a09` | Typography Ink Token |
| `--graphite` | `#8a8a84` | Color / Atmospheric Token |
| `--silver` | `#aaa9a2` | Color / Atmospheric Token |
| `--rule-dark` | `rgba(10, 10, 9, .19)` | Canvas / Surface Token |
| `--rule-light` | `rgba(240, 239, 233, .19)` | Canvas / Surface Token |
| `--gutter` | `40px` | Layout / Spatial Grid Token |
| `--perspective-blur` | `0px` | Elevation / Border Token |
| `--www-kaviengcreat-bg` | `#050505` | Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) |
| `--www-kaviengcreat-ink` | `#ffffff` | Primary Typography Ink (computed-derived) |
| `--www-kaviengcreat-surface` | `#000000` | Surface Substrate (computed-derived) |
| `--www-kaviengcreat-accent` | `#f0efe9` | Interactive Accent (computed-derived) |
| `--www-kaviengcreat-muted` | `#f0efe9` | Secondary Ink (computed-derived) |
| `--www-kaviengcreat-border` | `#323130` | Structural Border (computed-derived) |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Heros`.
- **Primary Body Stack**: `Heros`.
- **Technical / Metadata Stack**: `Junicode`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 44px`, `line-height: 1.08`, `font-weight: 700`); rule `h1` (`letter-spacing: -.055em`).
- **Section Heading (`H2`)**: observed font-size ladder: `18px`, `16px`, `13px`, `12px`, `11px`.
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`letter-spacing: -.006em`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.16,1,.3,1)`, `cubic-bezier(.3,1,.4,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.tile:before`**: `transition: opacity .36s cubic-bezier(.16,1,.3,1)` extracted from `www-kaviengcreative-com` stylesheet.
- **Selector `.tile img`**: `transition: filter .36s cubic-bezier(.16,1,.3,1)` extracted from `www-kaviengcreative-com` stylesheet.
- **Selector `.focus-reticle`**: `transition: opacity .18s ease` extracted from `www-kaviengcreative-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.16,1,.3,1)`)**: Governs interactive state transitions across `<header.archive-header>` and `<main.experience:nth(2)>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<main.experience>` and `<main.experience:nth(2)>` interactive targets.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.
- **Hover Physics (`primary_cta` · `KAVIENG CHENG Art director + crea...`)**: Computed transition `0s` / `ease` (no static color/transform shift captured at rest).

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Kavieng Cheng · Art Director and Creative  │
│ ====================================================================== │
│ [ <header.archive-header (1440x66px)  | Archive · About · Awards · P ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <main.experience> (w=1440px)                           | │
│ | H1: KAVIENG CHENG                                                  | │
│ | Substrate: #050505 | Ink: #ffffff | Accent: #f0efe9                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<main.experience:nth(2)>) max-w: 1440px             | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Kavieng Cheng                |  | The UN-billed Space          | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<main.experience:nth(3)>) — The Touch Annual Repo   | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.experience> ) | https://www.kaviengcreative.com/     │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 18px)       │
│ ====================================================================== │
│ [ HEADER BAR (<header.archive-header> ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<main.experience>) — 390px Vertical Lead               | │
│ | H1: KAVIENG CHENG                                                  | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<main.experience:nth(2) — 1-Col Stack              | │
│ | [ Item 1: Kavieng Cheng                                          ] | │
│ | [ Item 2: The UN-billed Space                                    ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<main.experience:nth(3)>) — 1-Col (The Touch Annual R) │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.experience> ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.archive-header> — `www-kaviengcreative-com`)**:
   - Landmark `<header class="archive-header">` (`1440x66px`) hosting `Kavieng Cheng · Art Director and Cre` navigation (`Archive · About · Awards · Press · Private`), DOM attributes (`data-route="archive"`, `data-route="archive"`, `data-route="about"`, `data-route="awards"`), and stylesheet rule `html { background:var(--archive-black) }`.
2. **Hero Stage & Focal Lead (<main.experience> — `KAVIENG CHENG`)**:
   - Landmark `<main class="experience">` presenting display lead `KAVIENG CHENG` and copy excerpt *"Art director + creative"* over `#050505` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<main.experience:nth(2)> — `Kavieng Cheng`)**:
   - Landmark `<main class="experience">` rendering section `Kavieng Cheng` with copy *"The UN-billed Space"*, asset references (`main-Cm9BXHlC.css`, `safe-video.jpg (Safe Sketch, image 1)`, `cover.jpg (The UN-billed Space, image 1)`, `orbis-video.jpg (The Touch Annual Report, image 1)`), and grid rule `img { max-width:100%;-webkit-user-select:none;user-select:none;-webkit-user-dr... }`.
4. **Interactive Detail & Feature Matrix (<main.experience:nth(3)> — `The UN-billed Space`)**:
   - Landmark `<main class="experience">` framing `The UN-billed Space` and `The Touch Annual Report` (*"The Touch Annual Report"*) with `#000000` surface cards, `#f0efe9` accents, and `.no-js { margin:0;padding:24px }`.
5. **Colophon & Global Directory Footer (<footer.experience> — `https://www.kaviengcreative.com/`)**:
   - Landmark `<footer class="experience">` anchoring `Kavieng Cheng · Art Director and` footer links (`Archive · About · Awards · Press · Private`), copy *"The Cigarette Book"*, and `#323130` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `KAVIENG CHENG` · sticky/fixed elements: `3`
- **Step 02** (`y=0px`, `8%`): Active landmark `KAVIENG CHENG` · sticky/fixed elements: `3`
- **Step 03** (`y=0px`, `17%`): Active landmark `KAVIENG CHENG` · sticky/fixed elements: `3`
- **Step 04** (`y=0px`, `25%`): Active landmark `KAVIENG CHENG` · sticky/fixed elements: `3`
- **Step 05** (`y=0px`, `33%`): Active landmark `KAVIENG CHENG` · sticky/fixed elements: `3`
- **Step 06** (`y=0px`, `42%`): Active landmark `KAVIENG CHENG` · sticky/fixed elements: `3`
- **Step 07** (`y=0px`, `50%`): Active landmark `KAVIENG CHENG` · sticky/fixed elements: `3`
- **Step 08** (`y=0px`, `58%`): Active landmark `KAVIENG CHENG` · sticky/fixed elements: `3`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-kaviengcreative-com (Kavieng Cheng · Art Director and Creative)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-kaviengcreative-com` (**Kavieng Cheng · Art Director and Creative** — `https://www.kaviengcreative.com/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#050505` canvas, `#ffffff` ink, `#f0efe9` accent).
- **Identity & Domain Context**: Kavieng Cheng is a Hong Kong-based art director and creative working across advertising, product, fine art and photography.
- **Primary Substrate**: `#050505` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#ffffff`, **Accent / Highlight**: `#f0efe9`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#050505` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#ffffff` primary typography and `#f0efe9` accents.
  - **Grounded Typographic Hierarchy**: Uses `Heros` across display (`KAVIENG CHENG`) and body copy, paired with `Junicode` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 18px`, padding `24px`) with `cubic-bezier(.16,1,.3,1)` easing.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-kaviengcreative-com` in your global stylesheet:

:root {
  /* Kavieng Cheng · Art Director and Creative (www-kaviengcreative-com) — Live-Grounded CSS Variables */
  --archive-black: #050505; /* Canvas / Surface Token (www-kaviengcreative-com) */
  --paper: #f0efe9; /* Canvas / Surface Token (www-kaviengcreative-com) */
  --page-grey: #c9c8c3; /* Color / Atmospheric Token (www-kaviengcreative-com) */
  --hard-ink: #0a0a09; /* Typography Ink Token (www-kaviengcreative-com) */
  --graphite: #8a8a84; /* Color / Atmospheric Token (www-kaviengcreative-com) */
  --silver: #aaa9a2; /* Color / Atmospheric Token (www-kaviengcreative-com) */
  --rule-dark: rgba(10, 10, 9, .19); /* Canvas / Surface Token (www-kaviengcreative-com) */
  --rule-light: rgba(240, 239, 233, .19); /* Canvas / Surface Token (www-kaviengcreative-com) */
  --gutter: 40px; /* Layout / Spatial Grid Token (www-kaviengcreative-com) */
  --perspective-blur: 0px; /* Elevation / Border Token (www-kaviengcreative-com) */
  --www-kaviengcreat-bg: #050505; /* Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) (www-kaviengcreative-com) */
  --www-kaviengcreat-ink: #ffffff; /* Primary Typography Ink (computed-derived) (www-kaviengcreative-com) */
  --www-kaviengcreat-surface: #000000; /* Surface Substrate (computed-derived) (www-kaviengcreative-com) */
  --www-kaviengcreat-accent: #f0efe9; /* Interactive Accent (computed-derived) (www-kaviengcreative-com) */
  --www-kaviengcreat-muted: #f0efe9; /* Secondary Ink (computed-derived) (www-kaviengcreative-com) */
  --www-kaviengcreat-border: #323130; /* Structural Border (computed-derived) (www-kaviengcreative-com) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#050505` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#ffffff` — grounded in live computed `html` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#000000` — grounded in `body { background: black }` (`#000000`)
- **Interactive Accent / Highlight**: `#f0efe9` — grounded in live computed `a` `color` (`computed_styles.json`)
- **Secondary / Muted Copy**: `#f0efe9` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#323130` — grounded in `var(--rule-light)` in `:root` (`rgba(240, 239, 233, .19)`)
- **Variable Token (`--page-grey`)**: `#c9c8c3` — grounded in `var(--page-grey)` in `:root`
- **Variable Token (`--hard-ink`)**: `#0a0a09` — grounded in `var(--hard-ink)` in `:root`
- **Variable Token (`--graphite`)**: `#8a8a84` — grounded in `var(--graphite)` in `:root`
- **Variable Token (`--silver`)**: `#aaa9a2` — grounded in `var(--silver)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×872px` (full-page live capture (872px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `24px` lateral canvas padding with `18px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 18px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `24px` horizontal padding
- **Media Queries**: `@media (max-width:700px)`, `@media (max-width:900px)`, `@media (prefers-reduced-motion:reduce)`, `@media (max-width:380px)`
- **Corner Radii**: `8px`, `50%`, `5px`, `6px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Heros`
- **Body Font Stack**: `Heros`
- **Monospace / Technical Font Stack**: `Junicode`
- **H1 Display Rule**: live computed `h1 (visible display scale)` (`font-size: 44px`, `line-height: 1.08`, `font-weight: 700`); rule `h1` (`letter-spacing: -.055em`)
- **H2 Section Rule**: observed font-size ladder: `18px`, `16px`, `13px`, `12px`, `11px`
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`letter-spacing: -.006em`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-kaviengcreative-com` (`Kavieng Cheng · Art Director and Creative`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.archive-header> — `www-kaviengcreative-com`)**:
   - DOM & Selectors: Landmark `<header class="archive-header">` (`1440x66px`) hosting `Kavieng Cheng · Art Director and Cre` navigation (`Archive · About · Awards · Press · Private`), DOM attributes (`data-route="archive"`, `data-route="archive"`, `data-route="about"`, `data-route="awards"`), and stylesheet rule `html { background:var(--archive-black) }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.archive-header> — www-kaviengcreative-com)** (`www-kaviengcreative-com`) adapts across `@media (max-width:700px)`, `@media (max-width:900px)`, `@media (prefers-reduced-motion:reduce)`, `@media (max-width:380px)` with `cubic-bezier(.16,1,.3,1)`, `cubic-bezier(.3,1,.4,1)` transitions and links `Archive · About · Awards · Press · Private`.
2. **Hero Stage & Focal Lead (<main.experience> — `KAVIENG CHENG`)**:
   - DOM & Selectors: Landmark `<main class="experience">` presenting display lead `KAVIENG CHENG` and copy excerpt *"Art director + creative"* over `#050505` canvas and `#ffffff` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×872px` mobile) sets `#050505` background with `#ffffff` headline `KAVIENG CHENG`.
3. **Primary Showcase & Content Grid (<main.experience:nth(2)> — `Kavieng Cheng`)**:
   - DOM & Selectors: Landmark `<main class="experience">` rendering section `Kavieng Cheng` with copy *"The UN-billed Space"*, asset references (`main-Cm9BXHlC.css`, `safe-video.jpg (Safe Sketch, image 1)`, `cover.jpg (The UN-billed Space, image 1)`, `orbis-video.jpg (The Touch Annual Report, image 1)`), and grid rule `img { max-width:100%;-webkit-user-select:none;user-select:none;-webkit-user-dr... }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<main.experience:nth(2)> — Kavieng Cheng)** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 18px`) on desktop and Single-column vertical stack at `390px` viewport width with `24px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<main.experience:nth(3)> — `The UN-billed Space`)**:
   - DOM & Selectors: Landmark `<main class="experience">` framing `The UN-billed Space` and `The Touch Annual Report` (*"The Touch Annual Report"*) with `#000000` surface cards, `#f0efe9` accents, and `.no-js { margin:0;padding:24px }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<main.experience:nth(3)> — The UN-billed Space)** uses `8px`, `50%`, `5px`, `6px` radii, `#f0efe9` highlights, and assets (main-Cm9BXHlC.css, safe-video.jpg (Safe Sketch, image 1), cover.jpg (The UN-billed Space, image 1)).
5. **Colophon & Global Directory Footer (<footer.experience> — `https://www.kaviengcreative.com/`)**:
   - DOM & Selectors: Landmark `<footer class="experience">` anchoring `Kavieng Cheng · Art Director and` footer links (`Archive · About · Awards · Press · Private`), copy *"The Cigarette Book"*, and `#323130` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.experience> — https://www.kaviengcreative.com/)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `24px` lateral canvas padding with `18px` grid gap and attributes (data-route="archive", data-route="archive", data-route="about").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Art director + creative"*
- Copy Excerpt 2: *"The UN-billed Space"*
- Copy Excerpt 3: *"The Touch Annual Report"*
- Copy Excerpt 4: *"The Cigarette Book"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.16,1,.3,1)`, `cubic-bezier(.3,1,.4,1)`
- **Extracted Stylesheet Rules (`www-kaviengcreative-com`)**:
- `html { background:var(--archive-black) }`
- `img { max-width:100%;-webkit-user-select:none;user-select:none;-webkit-user-dr... }`
- `.no-js { margin:0;padding:24px }`
- `.experience { position:fixed;inset:0;isolation:isolate;overflow:hidden;background:var(... }`
- `.experience:before { top:0;height:140px;background:linear-gradient(to bottom,050505eb 0,05050... }`
- **Per-Selector Transition Rules**:
- **Selector `.tile:before`**: `transition: opacity .36s cubic-bezier(.16,1,.3,1)` extracted from `www-kaviengcreative-com` stylesheet.
- **Selector `.tile img`**: `transition: filter .36s cubic-bezier(.16,1,.3,1)` extracted from `www-kaviengcreative-com` stylesheet.
- **Selector `.focus-reticle`**: `transition: opacity .18s ease` extracted from `www-kaviengcreative-com` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.16,1,.3,1)`)**: Governs interactive state transitions across `<header.archive-header>` and `<main.experience:nth(2)>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<main.experience>` and `<main.experience:nth(2)>` interactive targets.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-kaviengcreative-com`)**: Orchestrate `<main.experience>` (`KAVIENG CHENG`, `44px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.16,1,.3,1)` and spring `{ stiffness: 310, damping: 34, mass: 0.9 }`.
- **Scroll & Motion Runtime (`www-kaviengcreative-com`)**: Implement `wheel` progression up to `900px` across `8` chapters via Framer Motion (`motion/react`) + CSS compositor transitions (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-kaviengcreative-com`)**: KAVIENG CHENG (0%) -> KAVIENG CHENG (8%) -> KAVIENG CHENG (17%) -> KAVIENG CHENG (25%) -> KAVIENG CHENG (33%) -> KAVIENG CHENG (42%) -> KAVIENG CHENG (50%) -> KAVIENG CHENG (58%).
- **Hover & State Micro-Physics (`www-kaviengcreative-com`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<main.experience>` and `<main.experience:nth(2)>` with `cubic-bezier(.16,1,.3,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-kaviengcreative-com`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | KAVIENG CHENG | `3` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `0px` | `8%` | KAVIENG CHENG | `3` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `0px` | `17%` | KAVIENG CHENG | `3` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `0px` | `25%` | KAVIENG CHENG | `3` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `0px` | `33%` | KAVIENG CHENG | `3` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `0px` | `42%` | KAVIENG CHENG | `3` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `0px` | `50%` | KAVIENG CHENG | `3` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `0px` | `58%` | KAVIENG CHENG | `3` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | KAVIENG CHENG | [mobile-step-01.webp](assets/mobile-step-01.webp) |

