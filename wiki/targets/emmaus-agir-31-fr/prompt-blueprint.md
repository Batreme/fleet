---
title: "UI Prompt Blueprint: emmaus-agir-31-fr"
date: 2026-12-27
captured_at: 2026-12-27
target: "emmaus-agir-31-fr"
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
archetype: "Light-Gallery WebGL / Canvas Interactive Experience (`#f1ece1` / `#33669b`)"
---

# UI Design System & Master Generation Blueprint: emmaus-agir-31-fr

> **Emmaüs A.G.I.R. — Boutiques solidaires à Toulouse et autour** (https://emmaus-agir-31.fr/) — Donnez une seconde vie à vos objets. Emmaüs A.G.I.R. collecte, trie et revend vos dons dans six boutiques solidaires à Toulouse et autour...

![Desktop Journey Filmstrip (1280x828)](assets/desktop-journey.webp)

![Mobile Journey Filmstrip (390x2616)](assets/mobile-journey.webp)

---

## 1. Executive Visual Persona & Design Archetype

- **Brand Essence & Persona**: **Emmaüs A.G.I.R. — Boutiques solidaires à Toulouse et autour** (`https://emmaus-agir-31.fr/`). Donnez une seconde vie à vos objets. Emmaüs A.G.I.R. collecte, trie et revend vos dons dans six boutiques solidaires à Toulouse et autour...
- **Capture Provenance**: Live browser capture (`tier1_fast`, HTTP `200`, captured `2026-12-27`).
- **Visual Archetype**: **Light-Gallery WebGL / Canvas Interactive Experience (`#f1ece1` / `#33669b`)**.
- **Anti-AI-Slop Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f1ece1` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#1b1b1b` primary typography and `#33669b` accents.
  - **Grounded Typographic Hierarchy**: Uses `Bricolage Grotesque` across display (`Seconde vie, seconde chance.`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 28px 24px`, padding `57.6px`) with `cubic-bezier(0.16,1,0.3,1)` easing and Lenis Smooth Scroll (`data-lenis`), Three.js / WebGL Canvas Pipeline.

---

## 2. Spatial Architecture & Modular Grid Mathematics

### Viewport Allocation & Container Geometry
- **Captured Journey Filmstrips**: Desktop `1280×828px` (`assets/desktop-journey.webp`, `1` keyframes up to `y=0px` / doc `900px`), Mobile `390×2616px` (`assets/mobile-journey.webp`, `3` keyframes).
- **Master Container Bounds**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport).
- **Canvas Lateral Padding & Spacing**: `57.6px` lateral canvas padding with `28px 24px` grid gap.
- **Border Radius Scale**: `50%`, `999px`, `8px`, `6px`.

### Responsive Breakpoint Architecture
- **Desktop Layout**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 28px 24px`).
- **Mobile Layout**: Single-column vertical stack at `390px` viewport width with `57.6px` horizontal padding.
- **Extracted CSS Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (max-width:640px)`, `@media (max-width:1024px)`, `@media (max-width:1024px)and (orientation:portrait)`.

---

## 3. Color System, Materiality & Atmospheric Lighting

### Semantic Palette & Source Grounding
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f1ece1` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#1b1b1b` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ebc017` | live computed `a` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#33669b` | `var(--bleu)` in `:root` |
| **Secondary / Muted Copy** | `#5f5d57` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#d1cdc3` | `.menu__shop { border-top: #d1cdc3 }` |
| **Variable Token (`--fond-2`)** | `#e7e1d3` | `var(--fond-2)` in `:root` |
| **Variable Token (`--vert`)** | `#43744e` | `var(--vert)` in `:root` |

### Sanitized Root CSS Variables (`ui-ux.md` Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--fond` | `#f1ece1` | Color / Atmospheric Token |
| `--fond-2` | `#e7e1d3` | Color / Atmospheric Token |
| `--gris` | `#1b1b1b` | Color / Atmospheric Token |
| `--gris-doux` | `#5f5d57` | Color / Atmospheric Token |
| `--ligne` | `rgba(27,27,27,0.18)` | Color / Atmospheric Token |
| `--jaune` | `#ebc017` | Color / Atmospheric Token |
| `--bleu` | `#33669b` | Color / Atmospheric Token |
| `--vert` | `#43744e` | Color / Atmospheric Token |
| `--ink` | `var(--gris)` | Typography Ink Token |
| `--header-h` | `clamp(56px,8vw,88px)` | Layout / Spatial Grid Token |
| `--radius-pill` | `999px` | Elevation / Border Token |
| `--tap` | `44px` | Dimension / Scale Token |
| `--z-flower` | `2` | Elevation / Border Token |
| `--z-guide` | `3` | Elevation / Border Token |
| `--z-scene` | `4` | Elevation / Border Token |
| `--z-scene-raised` | `5` | Elevation / Border Token |

---

## 4. Typographic Scale & Editorial Hierarchy

### Font Family Stacks
- **Display Typography**: `Bricolage Grotesque`.
- **Primary Body Stack**: `Bricolage Grotesque`.
- **Technical / Metadata Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`).

### Typographic Scale & Rules (Live Computed & Stylesheet Grounded)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 164.8px`, `line-height: 138.432px`, `font-weight: 740`, `letter-spacing: -6.592px`); CSS variables `--fs-display: clamp(3.2rem,0.8rem + 7.2vw,11.5rem)`.
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 195.2px`, `line-height: 167.872px`, `font-weight: 720`, `letter-spacing: -6.832px`); CSS variables `--fs-h2: clamp(2.5rem,1.3rem + 4.6vw,6.5rem)`; rule `).h2` (`font-size: var(--fs-h2)`, `line-height: .92`, `letter-spacing: -.03em`, `font-weight: 680`).
- **Body Copy**: live computed `body` (`font-size: 18px`, `line-height: 27px`, `font-weight: 400`); CSS variables `--fs-body: clamp(1rem,0.95rem + 0.2vw,1.125rem)`; rule `)body` (`font-size: var(--fs-body)`, `line-height: 1.5`).
- **Metadata & Navigation Labels**: live computed `nav/a` (`font-size: 14px`, `line-height: 21px`, `font-weight: 400`); CSS variables `--fs-small: 0.9375rem`, `--fs-label: clamp(0.75rem,0.72rem + 0.12vw,0.8125rem)`; rule `).label` (`font-size: var(--fs-label)`, `line-height: 1.2`, `letter-spacing: .1em`, `font-weight: 560`).

---

## 5. Choreographed Motion & Interaction Physics

### Primary Easing Curves
- **Extracted Timing Functions**: `cubic-bezier(0.16,1,0.3,1)`, `cubic-bezier(0.65,0,0.35,1)`, `cubic-bezier(0.34,1.8,0.64,1)`.

### Per-Element Transition & Choreography Rules
- **Selector `.btn`**: `transition: color .45s var(--ease-out)` extracted from `emmaus-agir-31-fr` stylesheet.
- **Selector `.btn .arrow svg`**: `transition: transform .5s var(--ease-out)` extracted from `emmaus-agir-31-fr` stylesheet.
- **Selector `.header`**: `transition: color .5s var(--ease-out)` extracted from `emmaus-agir-31-fr` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.16,1,0.3,1)`)**: Governs interactive state transitions across `<header.header>` and `<section.activites>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), Three.js / WebGL Canvas Pipeline with `prefers-reduced-motion: reduce` fallback guards.
### Measured Runtime Scroll & Interaction Telemetry (`behavioral_journey_v2`)
- **Scroll Driver Mode**: `wheel` (max document height `900px`, deepest scrollY reached `0px` across `1` desktop keyframes).
- **Detected Scroll / Motion Libraries**: `Lenis`.

---

## 6. Component Wireframe & Structural DOM Map

### Visual Layout Schematic — Desktop (`1440px`, Grounded in `dom.html` & Landmark Bounding Boxes)
```
┌────────────────────────────────────────────────────────────────────────┐
│ DESKTOP VIEWPORT (1440px) — Emmaüs A.G.I.R. — Boutiques solidaires à T │
│ ====================================================================== │
│ [ <header.header> (1440x88px)         | 0 1 Accueil Accueil · 05 61  ] │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE: <section.hero> (w=1440px)                              | │
│ | H1: Seconde vie, seconde chance.                                   | │
│ | Substrate: #f1ece1 | Ink: #1b1b1b | Accent: #33669b                | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE GRID (<section.activites>) max-w: 1440px                  | │
│ | +------------------------------+  +------------------------------+ | │
│ | | S e c o n d e v i e , s e c  |  | Réception des dons           | | │
│ | +------------------------------+  +------------------------------+ | │
│ ---------------------------------------------------------------------- │
│ | DETAIL MODULE (<article.activites__text>) — Tri par catégorie      | │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | https://emmaus-agir-31.fr/           │
└────────────────────────────────────────────────────────────────────────┘
```

### Visual Layout Schematic — Mobile Reflow (`390px`)
```
┌────────────────────────────────────────────────────────────────────────┐
│ MOBILE VIEWPORT REFLOW (390px) — Single-Column Stack (gap: 28px 24p)   │
│ ====================================================================== │
│ [ HEADER BAR (<header.header>         ) | Compact Menu (390px)         │
│ ---------------------------------------------------------------------- │
│ | HERO STAGE (<section.hero>) — 390px Vertical Lead                  | │
│ | H1: Seconde vie, seconde chance.                                   | │
│ ---------------------------------------------------------------------- │
│ | SHOWCASE STACK (<section.activites>) — 1-Col Stack                 | │
│ | [ Item 1: S e c o n d e v i e , s e c o n d e c h a n c e .      ] | │
│ | [ Item 2: Réception des dons                                     ] | │
│ ---------------------------------------------------------------------- │
│ | DETAIL STACK (<article.activites__text) — 1-Col (Tri par catégorie)  │
│ ---------------------------------------------------------------------- │
│ [ FOOTER (<footer.footer>     ) | Stacked 390px Colophon               │
└────────────────────────────────────────────────────────────────────────┘
```

### Granular DOM Region Breakdown
1. **Brand Header & Navigation Bar (<header.header> — `emmaus-agir-31-fr`)**:
   - Landmark `<header class="header">` (`1440x88px`) hosting `Emmaüs A.G.I.R. — Boutiques solidair` navigation (`0 1 Accueil Accueil · 05 61 63 14 94 · 05 61 52 02 23 · 09 53 53 93 05 · 09 84 12 80 62`), DOM attributes (`data-next-head`, `data-nimg="1"`, `data-cursor="hover"`, `data-lenis-prevent="true"`), and stylesheet rule `.__className_2a1a39 { font-family:Bricolage Grotesque,Bricolage Grotesque Fallback;font-style:... }`.
2. **Hero Stage & Focal Lead (<section.hero> — `Seconde vie, seconde chance.`)**:
   - Landmark `<section class="hero">` presenting display lead `Seconde vie, seconde chance.` and copy excerpt *"Emmaüs A.G.I.R. collecte vos dons, leur redonne de la valeur et l"* over `#f1ece1` canvas and `#1b1b1b` ink.
3. **Primary Showcase & Content Grid (<section.activites> — `S e c o n d e v i e , s e c o n d `)**:
   - Landmark `<section class="activites">` rendering section `S e c o n d e v i e , s e c o n d e c h a n c e .` with copy *"Emmaüs A.G.I.R. reçoit les dons des particuliers : en grande majo"*, asset references (`logo.svg`, `manifest.webmanifest`, `6f186b99b056d3e3-s.p.woff2`, `9cc5b37ab1350db7-s.p.woff2`), and grid rule `html { text-size-adjust:100%;background:var(--fond);color:var(--ink) }`.
4. **Interactive Detail & Feature Matrix (<article.activites__text> — `Réception des dons`)**:
   - Landmark `<article class="activites__text is-active">` framing `Réception des dons` and `Tri par catégorie` (*"Chaque don est examiné puis trié par catégorie. Tout ce qui est e"*) with `#ebc017` surface cards, `#33669b` accents, and `.lenis.lenis-stopped { overflow:hidden }`.
5. **Colophon & Global Directory Footer (<footer.footer> — `https://emmaus-agir-31.fr/`)**:
   - Landmark `<footer class="footer">` anchoring `Emmaüs A.G.I.R. — Boutiques soli` footer links (`0 1 Accueil Accueil · 05 61 63 14 94 · 05 61 52 02 23 · 09 53 53 93 05 · 09 84 12 80 62`), copy *"Abîmé ? À l’Atelier, il est recousu, réparé et remis en bout"*, and `#d1cdc3` structural dividers.
### Full Vertical Scroll Sequence (Desktop `1440×900` Keyframes)
- **Step 01** (`y=0px`, `0%`): Active landmark `Viewport` · sticky/fixed elements: `0`

---

## 7. Master Zero-Shot AI Generation Prompt

```markdown
# Master Zero-Shot Frontend Generation Prompt: emmaus-agir-31-fr (Emmaüs A.G.I.R. — Boutiques solidaires à Toulouse et autour)

You are a principal frontend architect and design systems engineer. Build a complete, production-ready web application replicating the exact design system, DOM landmarks, typographic hierarchy, color tokens, and motion physics of `emmaus-agir-31-fr` (**Emmaüs A.G.I.R. — Boutiques solidaires à Toulouse et autour** — `https://emmaus-agir-31.fr/`).

### 1. Visual Archetype & Anti-AI-Slop Mandates
- **Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#f1ece1` / `#33669b`).
- **Identity & Domain Context**: Donnez une seconde vie à vos objets. Emmaüs A.G.I.R. collecte, trie et revend vos dons dans six boutiques solidaires à Toulouse et autour...
- **Primary Substrate**: `#f1ece1` (live computed `body` `background-color` (`computed_styles.json`)), **Primary Ink**: `#1b1b1b`, **Accent / Highlight**: `#33669b`.
- **Site-Specific Differentiators**:
  - **Live-Computed Chromatic Polarity**: Anchors the viewport in `#f1ece1` (live computed `body` `background-color` (`computed_styles.json`)) paired with `#1b1b1b` primary typography and `#33669b` accents.
  - **Grounded Typographic Hierarchy**: Uses `Bricolage Grotesque` across display (`Seconde vie, seconde chance.`) and body copy.
  - **Calibrated Spatial Grid & Motion**: Combines `1440px` container bounds (`gap: 28px 24px`, padding `57.6px`) with `cubic-bezier(0.16,1,0.3,1)` easing and Lenis Smooth Scroll (`data-lenis`), Three.js / WebGL Canvas Pipeline.

### 2. Ground-Truth CSS Variables (`:root` Token Contract)
Declare and consume these exact custom properties extracted from `emmaus-agir-31-fr` in your global stylesheet:

:root {
  /* Emmaüs A.G.I.R. — Boutiques solidaires à Toulouse et autour (emmaus-agir-31-fr) — Live-Grounded CSS Variables */
  --fond: #f1ece1; /* Color / Atmospheric Token (emmaus-agir-31-fr) */
  --fond-2: #e7e1d3; /* Color / Atmospheric Token (emmaus-agir-31-fr) */
  --gris: #1b1b1b; /* Color / Atmospheric Token (emmaus-agir-31-fr) */
  --gris-doux: #5f5d57; /* Color / Atmospheric Token (emmaus-agir-31-fr) */
  --ligne: rgba(27,27,27,0.18); /* Color / Atmospheric Token (emmaus-agir-31-fr) */
  --jaune: #ebc017; /* Color / Atmospheric Token (emmaus-agir-31-fr) */
  --bleu: #33669b; /* Color / Atmospheric Token (emmaus-agir-31-fr) */
  --vert: #43744e; /* Color / Atmospheric Token (emmaus-agir-31-fr) */
  --ink: var(--gris); /* Typography Ink Token (emmaus-agir-31-fr) */
  --header-h: clamp(56px,8vw,88px); /* Layout / Spatial Grid Token (emmaus-agir-31-fr) */
  --radius-pill: 999px; /* Elevation / Border Token (emmaus-agir-31-fr) */
  --tap: 44px; /* Dimension / Scale Token (emmaus-agir-31-fr) */
  --z-flower: 2; /* Elevation / Border Token (emmaus-agir-31-fr) */
  --z-guide: 3; /* Elevation / Border Token (emmaus-agir-31-fr) */
  --z-scene: 4; /* Elevation / Border Token (emmaus-agir-31-fr) */
  --z-scene-raised: 5; /* Elevation / Border Token (emmaus-agir-31-fr) */
}

### 3. Semantic Color & Materiality Contract
Map every surface, ink, and border strictly to these source-grounded tokens:
- **Primary Canvas Substrate**: `#f1ece1` — grounded in live computed `body` `background-color` (`computed_styles.json`)
- **Primary Typography Ink**: `#1b1b1b` — grounded in live computed `h1` `color` (`computed_styles.json`)
- **Elevated Surface / Card Substrate**: `#ebc017` — grounded in live computed `a` `background-color` (`computed_styles.json`)
- **Interactive Accent / Highlight**: `#33669b` — grounded in `var(--bleu)` in `:root`
- **Secondary / Muted Copy**: `#5f5d57` — grounded in live computed `p` `color` (`computed_styles.json`)
- **Structural Hairline Border**: `#d1cdc3` — grounded in `.menu__shop { border-top: #d1cdc3 }`
- **Variable Token (`--fond-2`)**: `#e7e1d3` — grounded in `var(--fond-2)` in `:root`
- **Variable Token (`--vert`)**: `#43744e` — grounded in `var(--vert)` in `:root`

### 4. Spatial Grid, Container Bounds & Responsive Breakpoints
- **Desktop Viewport Reference**: `1280×828px` (single-viewport 100vh live capture (900px), `1440px` standard desktop width).
- **Mobile Viewport Reference**: `390×2616px` (multi-frame vertical journey filmstrip (2616px), `390px` standard mobile width).
- **Container Max-Width**: `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport)
- **Padding & Gutters**: `57.6px` lateral canvas padding with `28px 24px` grid gap
- **Desktop Grid**: Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 28px 24px`)
- **Mobile Adaptation**: Single-column vertical stack at `390px` viewport width with `57.6px` horizontal padding
- **Media Queries**: `@media (prefers-reduced-motion:reduce)`, `@media (max-width:640px)`, `@media (max-width:1024px)`, `@media (max-width:1024px)and (orientation:portrait)`
- **Corner Radii**: `50%`, `999px`, `8px`, `6px`

### 5. Typography & Editorial Scale Contract
- **Display Font Stack**: `Bricolage Grotesque`
- **Body Font Stack**: `Bricolage Grotesque`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **H1 Display Rule**: live computed `h1` (`font-size: 164.8px`, `line-height: 138.432px`, `font-weight: 740`, `letter-spacing: -6.592px`); CSS variables `--fs-display: clamp(3.2rem,0.8rem + 7.2vw,11.5rem)`
- **H2 Section Rule**: live computed `h2` (`font-size: 195.2px`, `line-height: 167.872px`, `font-weight: 720`, `letter-spacing: -6.832px`); CSS variables `--fs-h2: clamp(2.5rem,1.3rem + 4.6vw,6.5rem)`; rule `).h2` (`font-size: var(--fs-h2)`, `line-height: .92`, `letter-spacing: -.03em`, `font-weight: 680`)
- **Body Copy Rule**: live computed `body` (`font-size: 18px`, `line-height: 27px`, `font-weight: 400`); CSS variables `--fs-body: clamp(1rem,0.95rem + 0.2vw,1.125rem)`; rule `)body` (`font-size: var(--fs-body)`, `line-height: 1.5`)
- **Metadata & Index Rule**: live computed `nav/a` (`font-size: 14px`, `line-height: 21px`, `font-weight: 400`); CSS variables `--fs-small: 0.9375rem`, `--fs-label: clamp(0.75rem,0.72rem + 0.12vw,0.8125rem)`; rule `).label` (`font-size: var(--fs-label)`, `line-height: 1.2`, `letter-spacing: .1em`, `font-weight: 560`)

### 6. Component Hierarchy, Verbatim Copy & Real DOM Landmarks
Scaffold `emmaus-agir-31-fr` (`Emmaüs A.G.I.R. — Boutiques solidaires à Toulouse et autour`) with these exact structural regions, extracted copy, and CSS rules from `dom.html`:
1. **Brand Header & Navigation Bar (<header.header> — `emmaus-agir-31-fr`)**:
   - DOM & Selectors: Landmark `<header class="header">` (`1440x88px`) hosting `Emmaüs A.G.I.R. — Boutiques solidair` navigation (`0 1 Accueil Accueil · 05 61 63 14 94 · 05 61 52 02 23 · 09 53 53 93 05 · 09 84 12 80 62`), DOM attributes (`data-next-head`, `data-nimg="1"`, `data-cursor="hover"`, `data-lenis-prevent="true"`), and stylesheet rule `.__className_2a1a39 { font-family:Bricolage Grotesque,Bricolage Grotesque Fallback;font-style:... }`.
   - Responsive Contract: Header **Brand Header & Navigation Bar (<header.header> — emmaus-agir-31-fr)** (`emmaus-agir-31-fr`) adapts across `@media (prefers-reduced-motion:reduce)`, `@media (max-width:640px)`, `@media (max-width:1024px)`, `@media (max-width:1024px)and (orientation:portrait)` with `cubic-bezier(0.16,1,0.3,1)`, `cubic-bezier(0.65,0,0.35,1)`, `cubic-bezier(0.34,1.8,0.64,1)` transitions and links `0 1 Accueil Accueil · 05 61 63 14 94 · 05 61 52 02 23 · 09 53 53 93 05 · 09 84 12 80 62`.
2. **Hero Stage & Focal Lead (<section.hero> — `Seconde vie, seconde chance.`)**:
   - DOM & Selectors: Landmark `<section class="hero">` presenting display lead `Seconde vie, seconde chance.` and copy excerpt *"Emmaüs A.G.I.R. collecte vos dons, leur redonne de la valeur et l"* over `#f1ece1` canvas and `#1b1b1b` ink.
   - Responsive Contract: Hero stage (`1280×828px` desktop / `390×2616px` mobile) sets `#f1ece1` background with `#1b1b1b` headline `Seconde vie, seconde chance.`.
3. **Primary Showcase & Content Grid (<section.activites> — `S e c o n d e v i e , s e c o n d `)**:
   - DOM & Selectors: Landmark `<section class="activites">` rendering section `S e c o n d e v i e , s e c o n d e c h a n c e .` with copy *"Emmaüs A.G.I.R. reçoit les dons des particuliers : en grande majo"*, asset references (`logo.svg`, `manifest.webmanifest`, `6f186b99b056d3e3-s.p.woff2`, `9cc5b37ab1350db7-s.p.woff2`), and grid rule `html { text-size-adjust:100%;background:var(--fond);color:var(--ink) }`.
   - Responsive Contract: Showcase grid **Primary Showcase & Content Grid (<section.activites> — S e c o n d e v i e , s e c o n d )** applies Multi-column CSS Grid / Flexbox layout at `1440px` (`max-width: 1440px`, `gap: 28px 24px`) on desktop and Single-column vertical stack at `390px` viewport width with `57.6px` horizontal padding on mobile.
4. **Interactive Detail & Feature Matrix (<article.activites__text> — `Réception des dons`)**:
   - DOM & Selectors: Landmark `<article class="activites__text is-active">` framing `Réception des dons` and `Tri par catégorie` (*"Chaque don est examiné puis trié par catégorie. Tout ce qui est e"*) with `#ebc017` surface cards, `#33669b` accents, and `.lenis.lenis-stopped { overflow:hidden }`.
   - Responsive Contract: Detail module **Interactive Detail & Feature Matrix (<article.activites__text> — Réception des dons)** uses `50%`, `999px`, `8px`, `6px` radii, `#33669b` highlights, and assets (logo.svg, manifest.webmanifest, 6f186b99b056d3e3-s.p.woff2).
5. **Colophon & Global Directory Footer (<footer.footer> — `https://emmaus-agir-31.fr/`)**:
   - DOM & Selectors: Landmark `<footer class="footer">` anchoring `Emmaüs A.G.I.R. — Boutiques soli` footer links (`0 1 Accueil Accueil · 05 61 63 14 94 · 05 61 52 02 23 · 09 53 53 93 05 · 09 84 12 80 62`), copy *"Abîmé ? À l’Atelier, il est recousu, réparé et remis en bout"*, and `#d1cdc3` structural dividers.
   - Responsive Contract: Footer **Colophon & Global Directory Footer (<footer.footer> — https://emmaus-agir-31.fr/)** aligns to `1440px` (full-bleed `100%` desktop stage measured on `1440px` viewport) with `57.6px` lateral canvas padding with `28px 24px` grid gap and attributes (data-next-head, data-nimg="1", data-cursor="hover").

#### Verbatim DOM Copy Excerpts (`dom.html`)
- Copy Excerpt 1: *"Emmaüs A.G.I.R. collecte vos dons, leur redonne de la valeur et les revend dans si..."*
- Copy Excerpt 2: *"Emmaüs A.G.I.R. reçoit les dons des particuliers : en grande majorité du textile,..."*
- Copy Excerpt 3: *"Chaque don est examiné puis trié par catégorie. Tout ce qui est en bon état prend..."*
- Copy Excerpt 4: *"Abîmé ? À l’Atelier, il est recousu, réparé et remis en boutique. Ce qui ne peut p..."*

### 7. Motion, Extracted Stylesheet Rules & Interaction Choreography
- **Primary Easing Functions**: `cubic-bezier(0.16,1,0.3,1)`, `cubic-bezier(0.65,0,0.35,1)`, `cubic-bezier(0.34,1.8,0.64,1)`
- **Extracted Stylesheet Rules (`emmaus-agir-31-fr`)**:
- `.__className_2a1a39 { font-family:Bricolage Grotesque,Bricolage Grotesque Fallback;font-style:... }`
- `html { text-size-adjust:100%;background:var(--fond);color:var(--ink) }`
- `.lenis.lenis-stopped { overflow:hidden }`
- `button { font:inherit;background:none;border:0;padding:0;cursor:pointer }`
- `html :focus-visible { outline:3px solid var(--gris);outline-offset:3px }`
- **Per-Selector Transition Rules**:
- **Selector `.btn`**: `transition: color .45s var(--ease-out)` extracted from `emmaus-agir-31-fr` stylesheet.
- **Selector `.btn .arrow svg`**: `transition: transform .5s var(--ease-out)` extracted from `emmaus-agir-31-fr` stylesheet.
- **Selector `.header`**: `transition: color .5s var(--ease-out)` extracted from `emmaus-agir-31-fr` stylesheet.
- **Extracted Easing Curve (`cubic-bezier(0.16,1,0.3,1)`)**: Governs interactive state transitions across `<header.header>` and `<section.activites>`.
- **Runtime Interaction Engine**: Integrates Lenis Smooth Scroll (`data-lenis`), Three.js / WebGL Canvas Pipeline with `prefers-reduced-motion: reduce` fallback guards.
### 7b. Full-Page Scroll Choreography, Interactive States & Multi-Page Routes
- **Dynamic Hero Entry Choreography (`emmaus-agir-31-fr`)**: Orchestrate `<section.hero>` (`Seconde vie, seconde chance.`, `164.8px`) over `0ms–900ms` (header fade `100ms`, masked `H1` `clip-path`/`translateY(105%->0%)` stagger `180ms–680ms`, focal media settle `340ms–880ms`) using `cubic-bezier(0.16,1,0.3,1)` and spring `{ stiffness: 300, damping: 32, mass: 0.9 }`.
- **Scroll & Motion Runtime (`emmaus-agir-31-fr`)**: Implement `wheel` progression up to `900px` across `1` chapters via Three.js / WebGL stage + Framer Motion (`motion/react`) HUD + Lenis (`useScroll`+`useTransform` / `whileInView` `viewport={{ once: true, amount: 0.2 }}`, GPU-only `transform`/`opacity`/`clip-path`, coarse-pointer `390px` fallback, and `<MotionConfig reducedMotion="user">` / `prefers-reduced-motion: reduce`).
- **Vertical Chapter Sequence (`emmaus-agir-31-fr`)**: Viewport (0%).
- **Hover & State Micro-Physics (`emmaus-agir-31-fr`)**: Apply fine-pointer `whileHover` (`y: -2px`) / `whileTap` (`scale: 0.98`) across `<section.hero>` and `<section.activites>` with `cubic-bezier(0.16,1,0.3,1)` and `layoutId` active indicators.

### 8. Technical Deliverables
- Implement in Next.js (App Router) with TypeScript and Tailwind CSS consuming the `:root` custom properties defined above for `emmaus-agir-31-fr`.
- Reproduce both the `1440px` desktop architecture and `390px` mobile breakpoint transitions, preserving semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) and `prefers-reduced-motion` accessibility guards.
```
---

## 8. Full-Page Scroll Journey, Interactive States & Subpage Inventory

### Desktop Scroll Keyframes (`1440×900` WebP)
| Step | Scroll Y | Progress | Active Landmark / Section | Sticky/Fixed | Visual Asset |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `#01` | `0px` | `0%` | Viewport | `0` | [desktop-step-01.webp](assets/desktop-step-01.webp) |

### Mobile Condensed Keyframes (`390×844` WebP)
| Step | Scroll Y | Progress | Active Landmark | Visual Asset |
| :---: | :---: | :---: | :--- | :--- |
| `#01` | `0px` | `0%` | Seconde vie, seconde chance. | [mobile-step-01.webp](assets/mobile-step-01.webp) |
| `#02` | `7200px` | `50%` | Neuilly-Plaisance | [mobile-step-02.webp](assets/mobile-step-02.webp) |
| `#03` | `14329px` | `100%` | Muret | [mobile-step-03.webp](assets/mobile-step-03.webp) |

