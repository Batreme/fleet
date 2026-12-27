---
title: "UI Prompt Blueprint: www-photiu-ai"
date: 2026-12-27
captured_at: 2026-12-27
target: "www-photiu-ai"
status: analyzed
capture: live
capture_desktop: live
capture_mobile: live
capture_tier: tier1_fast
capture_mode: behavioral_journey_v2
asset_format: webp
scroll_driver: native
desktop_keyframes: 8
subpages_crawled: 3
http_status: 200
archetype: "Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#111827` accent)"
---

# UI Design System & Master Generation Blueprint: www-photiu-ai

> **Remove Background, Upscale & Erase Objects – Photiu.ai** (https://www.photiu.ai) — Discover Photiu.ai's AI tools: remove backgrounds, upscale images, and erase unwanted objects. Achieve stunning photo edits online quickl...

![Desktop Journey Filmstrip (1280x6624)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x1744)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Remove Background, Upscale & Erase Objects – Photiu.ai** (`https://www.photiu.ai`). Discover Photiu.ai's AI tools: remove backgrounds, upscale images, and erase unwanted objects. Achieve stunning photo edits online quickl...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#111827` accent)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `browser-default` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#111827` accents.
  - **Grounded Typographic Hierarchy**: Uses `Segoe UI` across display (`Remove background`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1200px` container bounds (`gap: 1rem`, padding `.25rem`) with `cubic-bezier(.4,0,.2,1)` easing.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×6624px` (`assets/desktop-journey.webp`, `8` keyframes up to `y=5311px` / doc `6211px`), Mobile `390×1744px` (`assets/mobile-journey.webp`, `2` keyframes).
- **Master Container Bounds**: `1200px` (measured widest bounded `<section>` landmark width on `1440px` desktop).
- **Canvas Lateral Padding & Spacing**: `.25rem` lateral canvas padding with `1rem` grid gap.
- **Border Radius Scale**: `0.5rem`, `8px`, `0.25rem`, `1rem`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1200px`, `gap: 1rem`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `.25rem` horizontal padding.
- **Extracted CSS Media Queries**: `@media (min-width:640px)`, `@media (min-width:768px)`, `@media (min-width:1024px)`, `@media (min-width:1280px)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `browser-default` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#eeeeff` | `.homebg { background: #eeeeff }` |
| **Interactive Accent / Highlight** | `#111827` | `.admin-theme-dark .main-button { background-color: #111827 }` |
| **Secondary / Muted Copy** | `#626262` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#e1e3e6` | `.termly-styles-module-checkbox-... { border: #e1e3e6 }` |
| **Variable Token (`--board-black-color`)** | `#f8f9f9` | `var(--board-black-color)` in `:root` |
| **Variable Token (`--termly-theme-button-background-color`)** | `#003afa` | `var(--termly-theme-button-background-color)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--container-width` | `1200px` | Layout / Spatial Grid Token |
| `--header-h` | `80px` | Layout / Spatial Grid Token |
| `--header-h-sm` | `60px` | Layout / Spatial Grid Token |
| `--footer-h` | `200px` | Dimension / Scale Token |
| `--board-black-color` | `#f8f9f9` | Canvas / Surface Token |
| `--board-white-color` | `transparent` | Canvas / Surface Token |
| `--termly-prompt-padding` | `2.5em` | Layout / Spatial Grid Token |
| `--termly-theme-background-color` | `#ffffff` | Canvas / Surface Token |
| `--termly-theme-button-background-color` | `var(--termly-override-button-background-color, #003afa)` | Canvas / Surface Token |
| `--termly-theme-button-text-color` | `var(--termly-override-button-text-color, #ffffff)` | Typography Ink Token |
| `--termly-theme-color` | `#000000` | Brand / Palette Token |
| `--termly-theme-font-family` | `Roboto, "Open Sans", Arial, Helvetica` | Brand / Palette Token |
| `--termly-theme-font-size` | `12px` | Brand / Palette Token |
| `--termly-z-index` | `var(--termly-override-z-index, 999999)` | Elevation / Border Token |
| `--www-photiu-ai-bg` | `#ffffff` | Canvas Substrate (from live computed `browser-default` `background-color` (`computed_styles.json`)) |
| `--www-photiu-ai-ink` | `#000000` | Primary Typography Ink (computed-derived) |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Segoe UI`.
- **Primary Body Stack**: `Segoe UI`.
- **Technical / Metadata Stack**: `SFMono-Regular`.

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 48px`, `line-height: 48px`, `font-weight: 700`); rule `h1` (`font-size: 2.25rem`, `line-height: 2.5rem`, `font-weight: 700`).
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 36px`, `line-height: 42px`, `font-weight: 700`); rule `h2` (`font-size: 1.875rem`, `line-height: 2.25rem`, `font-weight: 700`).
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 600`); rule `)body` (`line-height: inherit`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 600`); rule `)small` (`font-size: 80%`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(0,0,.2,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.termly-styles-closeButton-b843e0`**: `transition: opacity .2s` extracted from `www-photiu-ai` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.2,1)`)**: Governs interactive state transitions across `<nav.flex-1>` and `<section.w-full:nth(2)>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<section.w-full>` and `<section.w-full:nth(2)>` interactive targets.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `native` (max document height `6211px`, deepest scrollY reached `5311px` across `8` desktop keyframes).
- **Detected Scroll / Motion Libraries**: Native browser scroll / standard CSS transitions.
- **Nav / Drawer Probe**: Tested trigger `more` (diff `1.3`, below state-capture threshold).
- **Hover Physics (`primary_cta` · `AI Photo Editor`)**: `color`: `rgb(0, 0, 0)` -> `rgb(74, 74, 244)`; `backgroundColor`: `rgba(0, 0, 0, 0)` -> `rgb(234, 234, 255)` (`transition-duration: 0.15s`, `timing: cubic-bezier(0.4, 0, 0.2, 1)`).
- **Interactive Control Probe (`accordion` · `Can Photiu.ai create a transparen...`)**: Triggered visual diff `6.835` (attr ` -> `, captured in `assets/state-interactive.webp`).
- **Route Transition Architecture**: First internal navigation (`/pricing`) measured as `MPA` in `1352ms`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Remove Background, Upscale & Erase Objects │
│ ====================================================================== │
│ [ <nav.flex-1> (1024x36px)            | AI Photo Editor · Image Gene ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.w-full> (w=1440px)                            | │
│ | H1: Remove background                                              | │
│ | Substrate: #ffffff | Ink: #000000 | Accent: #111827                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.w-full:nth(2)>) max-w: 1200px              | │
│ | +------------------------------+  +------------------------------+ | │
│ | | Remove backgrounds instantly |  | HD Background Removal        | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<section.w-full:nth(3)>) — Erase Freely, Cut Per    | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.flex>       ) | https://www.photiu.ai                │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 1rem)       │
│ ====================================================================== │
│ [ HEADER BAR (<nav.flex-1>            ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.w-full>) — 390px Vertical Lead                | │
│ | H1: Remove background                                              | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.w-full:nth(2)) — 1-Col Stack              | │
│ | [ Item 1: Remove backgrounds instantly with just one click!      ] | │
│ | [ Item 2: HD Background Removal                                  ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<section.w-full:nth(3)>) — 1-Col (Erase Freely, Cut )  │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.flex>       ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<nav.flex-1> — `www-photiu-ai`)**:
   - Landmark `<nav class="flex-1 hidden">` (`1024x36px`) hosting `Remove Background, Upscale & Erase O` navigation (`AI Photo Editor · Image Generator · Image Upscale · Remove Background · Magic Eraser`), DOM attributes (`data-nimg="1"`, `data-nimg="1"`, `data-nimg="1"`, `data-nimg="1"`), and stylesheet rule `body { margin:0;line-height:inherit }`.
2. **Hero Stage & Focal Lead (<section.w-full> — `Remove background`)**:
   - Landmark `<section class="w-full">` presenting display lead `Remove background` and copy excerpt *"Photiu.ai's advanced AI technology ensures precise background rem"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.w-full:nth(2)> — `Remove backgrounds instantly with `)**:
   - Landmark `<section class="w-full">` rendering section `Remove backgrounds instantly with just one click!` with copy *"AI Photo Editor Image Generator Image Upscale Remove Background M"*, asset references (`www.googletagmanager.com`, `www.google-analytics.com`, `app.termly.io`, `logo.png`), and grid rule `small { font-size:80% }`.
4. **Interactive Detail & Feature Matrix (<section.w-full:nth(3)> — `HD Background Removal`)**:
   - Landmark `<section class="w-full">` framing `HD Background Removal` and `Erase Freely, Cut Perfectly` (*"Quick Tools Image Resizer Compress Image HEIC to JPG Font Generat"*) with `#eeeeff` surface cards, `#111827` accents, and `sub { bottom:-.25em }`.
5. **Colophon & Global Directory Footer (<footer.flex> — `https://www.photiu.ai`)**:
   - Landmark `<footer class="flex w-full">` anchoring `Remove Background, Upscale & Era` footer links (`AI Photo Editor · Image Generator · Image Upscale · Remove Background · Magic Eraser`), copy *"Upload multiple files or folder [max 50 images]"*, and `#e1e3e6` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Remove background` · sticky/fixed elements: `1`
- **Step 02** (`y=850px`, `16%`): Active landmark `Remove backgrounds instantly with just one click!` · sticky/fixed elements: `1`
- **Step 03** (`y=1700px`, `32%`): Active landmark `All-in-One AI Photo Editing Tools Online` · sticky/fixed elements: `1`
- **Step 04** (`y=2550px`, `48%`): Active landmark `Everything You Need to Upgrade Your Images` · sticky/fixed elements: `1`
- **Step 05** (`y=3400px`, `64%`): Active landmark `AI Tools for Creators, Sellers, and Businesses` · sticky/fixed elements: `1`
- **Step 06** (`y=4250px`, `80%`): Active landmark `Frequently Asked Questions:` · sticky/fixed elements: `1`
- **Step 07** (`y=5100px`, `96%`): Active landmark `Do I need any technical skills to use Photiu.ai?` · sticky/fixed elements: `1`
- **Step 08** (`y=5311px`, `100%`): Active landmark `Why should I use this online background eraser?` · sticky/fixed elements: `1`

### Multi-Page Internal Route Map
- **Listing Route (`/pricing`)**: `https://www.photiu.ai/pricing` — H1: `Choose Your Plan`, scrollHeight `1882px`, transition `MPA` (`1352ms`)
- **Detail Route (`/tools/image-resizer`)**: `https://www.photiu.ai/tools/image-resizer` — H1: `Resize image online Free`, scrollHeight `4378px`, transition `direct` (`1132ms`)
- **Detail Route (`/tools/compress-image`)**: `https://www.photiu.ai/tools/compress-image` — H1: `Compress Image`, scrollHeight `3108px`, transition `direct` (`1258ms`)

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: www-photiu-ai (Remove Background, Upscale & Erase Objects – Photiu.ai)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `www-photiu-ai` (**Remove Background, Upscale & Erase Objects – Photiu.ai** — `https://www.photiu.ai`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#111827` accent).
- **Identity & Domain Context**: Discover Photiu.ai's AI tools: remove backgrounds, upscale images, and erase unwanted objects. Achieve stunning photo edits online quickl...
- **Primary Substrate**: `#ffffff` (live computed `browser-default` `background-color` (`computed_styles.json`)), **Primary Ink**: `#000000`, **Accent / Highlight**: `#111827`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#ffffff` (live computed `browser-default` `background-color` (`computed_styles.json`)) paired with `#000000` primary typography and `#111827` accents.
  - **Grounded Typographic Hierarchy**: Uses `Segoe UI` across display (`Remove background`) and body copy, paired with `SFMono-Regular` for monospace/code.
  - **Calibrated Spatial Grid & Motion**: Combines `1200px` container bounds (`gap: 1rem`, padding `.25rem`) with `cubic-bezier(.4,0,.2,1)` easing.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `www-photiu-ai` in your global stylesheet:

:root {
  /* Remove Background, Upscale & Erase Objects – Photiu.ai (www-photiu-ai) — Live-Grounded CSS Variables */
  --container-width: 1200px; /* Layout / Spatial Grid Token (www-photiu-ai) */
  --header-h: 80px; /* Layout / Spatial Grid Token (www-photiu-ai) */
  --header-h-sm: 60px; /* Layout / Spatial Grid Token (www-photiu-ai) */
  --footer-h: 200px; /* Dimension / Scale Token (www-photiu-ai) */
  --board-black-color: #f8f9f9; /* Canvas / Surface Token (www-photiu-ai) */
  --board-white-color: transparent; /* Canvas / Surface Token (www-photiu-ai) */
  --termly-prompt-padding: 2.5em; /* Layout / Spatial Grid Token (www-photiu-ai) */
  --termly-theme-background-color: #ffffff; /* Canvas / Surface Token (www-photiu-ai) */
  --termly-theme-button-background-color: var(--termly-override-button-background-color, #003afa); /* Canvas / Surface Token (www-photiu-ai) */
  --termly-theme-button-text-color: var(--termly-override-button-text-color, #ffffff); /* Typography Ink Token (www-photiu-ai) */
  --termly-theme-color: #000000; /* Brand / Palette Token (www-photiu-ai) */
  --termly-theme-font-family: Roboto, "Open Sans", Arial, Helvetica; /* Brand / Palette Token (www-photiu-ai) */
  --termly-theme-font-size: 12px; /* Brand / Palette Token (www-photiu-ai) */
  --termly-z-index: var(--termly-override-z-index, 999999); /* Elevation / Border Token (www-photiu-ai) */
  --www-photiu-ai-bg: #ffffff; /* Canvas Substrate (from live computed `browser-default` `background-color` (`computed_styles.json`)) (www-photiu-ai) */
  --www-photiu-ai-ink: #000000; /* Primary Typography Ink (computed-derived) (www-photiu-ai) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#ffffff` — grounded in live computed `browser-default` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#000000` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#eeeeff` — grounded in `.homebg { background: #eeeeff }`
- **Interactive Accent / Highlight**: `#111827` — grounded in `.admin-theme-dark .main-button { background-color: #111827 }`
- **Secondary / Muted Copy**: `#626262` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#e1e3e6` — grounded in `.termly-styles-module-checkbox-... { border: #e1e3e6 }`
- **Variable Token (`--board-black-color`)**: `#f8f9f9` — grounded in `var(--board-black-color)` in `:root`
- **Variable Token (`--termly-theme-button-background-color`)**: `#003afa` — grounded in `var(--termly-theme-button-background-color)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×6624px` (multi-frame vertical journey filmstrip (6624px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×1744px` (full-page live capture (1744px), `390px` standard mobile width).
- **Container Max-Width**: `1200px` (measured widest bounded `<section>` landmark width on `1440px` desktop)
- **Padding & Gutters**: `.25rem` lateral canvas padding with `1rem` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1200px`, `gap: 1rem`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `.25rem` horizontal padding
- **Media Queries**: `@media (min-width:640px)`, `@media (min-width:768px)`, `@media (min-width:1024px)`, `@media (min-width:1280px)`
- **Corner Radii**: `0.5rem`, `8px`, `0.25rem`, `1rem`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Segoe UI`
- **Body Font Stack**: `Segoe UI`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **H1 Display Rule**: live computed `h1` (`font-size: 48px`, `line-height: 48px`, `font-weight: 700`); rule `h1` (`font-size: 2.25rem`, `line-height: 2.5rem`, `font-weight: 700`)
- **H2 Section Rule**: live computed `h2` (`font-size: 36px`, `line-height: 42px`, `font-weight: 700`); rule `h2` (`font-size: 1.875rem`, `line-height: 2.25rem`, `font-weight: 700`)
- **Body Copy Rule**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 600`); rule `)body` (`line-height: inherit`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 600`); rule `)small` (`font-size: 80%`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `www-photiu-ai` (`Remove Background, Upscale & Erase Objects – Photiu.ai`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<nav.flex-1> — `www-photiu-ai`)**:
   - DOM & Selectors: Landmark `<nav class="flex-1 hidden">` (`1024x36px`) hosting `Remove Background, Upscale & Erase O` navigation (`AI Photo Editor · Image Generator · Image Upscale · Remove Background · Magic Eraser`), DOM attributes (`data-nimg="1"`, `data-nimg="1"`, `data-nimg="1"`, `data-nimg="1"`), and stylesheet rule `body { margin:0;line-height:inherit }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<nav.flex-1> — www-photiu-ai)** (`www-photiu-ai`) adapts across `@media (min-width:640px)`, `@media (min-width:768px)`, `@media (min-width:1024px)`, `@media (min-width:1280px)` with `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(0,0,.2,1)` transitions and links `AI Photo Editor · Image Generator · Image Upscale · Remove Background · Magic Eraser`.
2. **Hero Stage & Focal Lead (<section.w-full> — `Remove background`)**:
   - DOM & Selectors: Landmark `<section class="w-full">` presenting display lead `Remove background` and copy excerpt *"Photiu.ai's advanced AI technology ensures precise background rem"* over `#ffffff` canvas and `#000000` ink.
   - Responsive Contract: Hero stage (`1280×6624px` desktop / `390×1744px` mobile) sets `#ffffff` background with `#000000` headline `Remove background`.
3. **Primary Showcase & Content Grid (<section.w-full:nth(2)> — `Remove backgrounds instantly with `)**:
   - DOM & Selectors: Landmark `<section class="w-full">` rendering section `Remove backgrounds instantly with just one click!` with copy *"AI Photo Editor Image Generator Image Upscale Remove Background M"*, asset references (`www.googletagmanager.com`, `www.google-analytics.com`, `app.termly.io`, `logo.png`), and grid rule `small { font-size:80% }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.w-full:nth(2)> — Remove backgrounds instantly with )** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1200px`, `gap: 1rem`) on desktop and Single-column vertical stack at `390px` viewport width with `.25rem` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<section.w-full:nth(3)> — `HD Background Removal`)**:
   - DOM & Selectors: Landmark `<section class="w-full">` framing `HD Background Removal` and `Erase Freely, Cut Perfectly` (*"Quick Tools Image Resizer Compress Image HEIC to JPG Font Generat"*) with `#eeeeff` surface cards, `#111827` accents, and `sub { bottom:-.25em }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<section.w-full:nth(3)> — HD Background Removal)** uses `0.5rem`, `8px`, `0.25rem`, `1rem` radii, `#111827` highlights, and assets (www.googletagmanager.com, www.google-analytics.com, app.termly.io).
5. **Colophon & Global Directory Footer (<footer.flex> — `https://www.photiu.ai`)**:
   - DOM & Selectors: Landmark `<footer class="flex w-full">` anchoring `Remove Background, Upscale & Era` footer links (`AI Photo Editor · Image Generator · Image Upscale · Remove Background · Magic Eraser`), copy *"Upload multiple files or folder [max 50 images]"*, and `#e1e3e6` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.flex> — https://www.photiu.ai)** aligns to `1200px` (measured widest bounded `<section>` landmark width on `1440px` desktop) with `.25rem` lateral canvas padding with `1rem` grid gap and attributes (data-nimg="1", data-nimg="1", data-nimg="1").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Photiu.ai's advanced AI technology ensures precise background removal in seconds,..."*
- Copy Excerpt 2: *"AI Photo Editor Image Generator Image Upscale Remove Background Magic Eraser Quick..."*
- Copy Excerpt 3: *"Quick Tools Image Resizer Compress Image HEIC to JPG Font Generator"*
- Copy Excerpt 4: *"Upload multiple files or folder [max 50 images]"*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(.4,0,.2,1)`, `cubic-bezier(.4,0,.6,1)`, `cubic-bezier(0,0,.2,1)`
- **Extracted Stylesheet Rules (`www-photiu-ai`)**:
- `body { margin:0;line-height:inherit }`
- `small { font-size:80% }`
- `sub { bottom:-.25em }`
- `table { text-indent:0;border-color:inherit;border-collapse:collapse }`
- `progress { vertical-align:baseline }`
- **Per-Selector Transition Rules**:
- **Selector `.termly-styles-closeButton-b843e0`**: `transition: opacity .2s` extracted from `www-photiu-ai` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(.4,0,.2,1)`)**: Governs interactive state transitions across `<nav.flex-1>` and `<section.w-full:nth(2)>`.
- **State & Hover Choreography**: Opacity and transform transitions on `<section.w-full>` and `<section.w-full:nth(2)>` interactive targets.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`www-photiu-ai`)**: Orchestrate `<section.w-full>` (`Remove background`, `48.0px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(.4,0,.2,1)` and spring `{ stiffness: 190, damping: 28, mass: 1.0 }`.
- **Scroll & Motion Runtime (`www-photiu-ai`)**: Implement `native` progression up to `6211px` across `8` chapters via Framer Motion (`motion/react`) damped editorial physics (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`www-photiu-ai`)**: Remove background (0%) -> Remove backgrounds instantl... (16%) -> All-in-One AI Photo Editing... (32%) -> Everything You Need to Upgr... (48%) -> AI Tools for Creators, Sell... (64%) -> Frequently Asked Questions: (80%) -> Do I need any technical ski... (96%) -> Why should I use this onlin... (100%).
- **Hover Micro-Interaction (`www-photiu-ai` · `primary_cta`)**: Animate `color, backgroundColor` with `0.15s cubic-bezier(0.4, 0, 0.2, 1)` (`whileHover` / `whileTap`).
- **Multi-Page Routes (`www-photiu-ai`)**: Scaffold internal routes `/pricing` (listing, MPA), `/tools/image-resizer` (detail, direct), `/tools/compress-image` (detail, direct) sharing the global header/footer shell and design tokens.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `www-photiu-ai`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Remove background | `1` | [desktop-step-01.webp](assets/desktop-step-01.webp) |
| `#02` | `850px` | `16%` | Remove backgrounds instantly with just one cl... | `1` | [desktop-step-02.webp](assets/desktop-step-02.webp) |
| `#03` | `1700px` | `32%` | All-in-One AI Photo Editing Tools Online | `1` | [desktop-step-03.webp](assets/desktop-step-03.webp) |
| `#04` | `2550px` | `48%` | Everything You Need to Upgrade Your Images | `1` | [desktop-step-04.webp](assets/desktop-step-04.webp) |
| `#05` | `3400px` | `64%` | AI Tools for Creators, Sellers, and Businesses | `1` | [desktop-step-05.webp](assets/desktop-step-05.webp) |
| `#06` | `4250px` | `80%` | Frequently Asked Questions: | `1` | [desktop-step-06.webp](assets/desktop-step-06.webp) |
| `#07` | `5100px` | `96%` | Do I need any technical skills to use Photiu.ai? | `1` | [desktop-step-07.webp](assets/desktop-step-07.webp) |
| `#08` | `5311px` | `100%` | Why should I use this online background eraser? | `1` | [desktop-step-08.webp](assets/desktop-step-08.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Remove background | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `7758px` | `100%` | Footer | [mobile-step-02.webp](assets/mobile-step-02.webp) |

### Interactive UI State Captures (`1440×900` WebP)
| State Type | Trigger / Observation | Visual Asset |
| :--- | :--- | :--- |
| `interactive_control` | Control `accordion` (`Can Photiu.ai create a transp...`, diff `6.835`) | [state-interactive.webp](assets/state-interactive.webp) |

### Internal Subpage Filmstrips (`1080px` Wide WebP)
| # | Template | Route URL | H1 / Title | Scroll Height | Transition | Filmstrip Asset |
| :-: | :---: | :--- | :--- | :---: | :---: | :--- |
| `1` | `listing` | `https://www.photiu.ai/pricing` | Choose Your Plan | `1882px` | `MPA` (`1352ms`) | [subpage-01-pricing.webp](assets/subpage-01-pricing.webp) |
| `2` | `detail` | `https://www.photiu.ai/tools/image-resizer` | Resize image online Free | `4378px` | `direct` (`1132ms`) | [subpage-02-tools-image-resizer.webp](assets/subpage-02-tools-image-resizer.webp) |
| `3` | `detail` | `https://www.photiu.ai/tools/compress-image` | Compress Image | `3108px` | `direct` (`1258ms`) | [subpage-03-tools-compress-image.webp](assets/subpage-03-tools-compress-image.webp) |

