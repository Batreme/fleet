---
title: "UI & UX Architecture: davaris-gr"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: davaris-gr

## Overview & Design Identity
- **Target**: `davaris-gr` (**Homepage - Davaris**)
- **Production URL**: [https://davaris.gr/](https://davaris.gr/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#f5f2e5` canvas, `#000000` ink, `#522323` accent)
- **Summary**: We are a family-owned company built on heritage, excellence, and a human-centric approach. Taking all the necessary steps for the protect...
- **Total Clean CSS Variables Extracted**: `41` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Moderat Extended`
- **Body Font Stack**: `Moderat`
- **Monospace / Technical Font Stack**: `Moderat Mono`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 90px`, `line-height: 81px`, `font-weight: 500`, `letter-spacing: -1.8px`); CSS variables `--fs-h1: clamp(3.75rem, 3.09rem + 2.817vw, 5.625rem)`, `--lh-h1: .9`; rule `.h1` (`line-height: 1.2`, `font-weight: 500`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 45.008px`, `line-height: 45.008px`, `font-weight: 500`); CSS variables `--fs-h2: clamp(2.125rem, 1.4rem + 3.6vw, 4.688rem)`, `--lh-h2: 1`; rule `.h2` (`font-size: calc(1.325rem + .9vw)`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 17.6px`, `font-weight: 400`); CSS variables `--fs-body-xl: clamp(1.125rem, 1.004rem + .518vw, 2rem)`, `--lh-body-xl: 1.2`, `--fs-body-lg: clamp(1rem, .956rem + .188vw, 1.125rem)`; rule `)body` (`font-size: var(--bs-body-font-size)`, `line-height: var(--bs-body-line-he...`, `font-weight: var(--bs-body...`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 17.6px`, `font-weight: 400`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f5f2e5` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Interactive Accent / Highlight** | `#522323` | `.btn-secondary.active { background-color: #522323 }` |
| **Secondary / Muted Copy** | `#2e1414` | live computed `footer` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#86b7fe` | `.form-control:focus { border-color: #86b7fe }` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--space-xs` | `clamp(1rem, 2.2vw, 2.65rem)` | Layout / Spatial Grid Token |
| `--space-sm` | `clamp(1.875rem, 4.43vw, 5.3125rem)` | Layout / Spatial Grid Token |
| `--space-md` | `clamp(2.5rem, 6.5vw, 7.8125rem)` | Layout / Spatial Grid Token |
| `--space-lg` | `clamp(3.75rem, 8.85vw, 10.625rem)` | Layout / Spatial Grid Token |
| `--block-spacing` | `var(--space-lg)` | Layout / Spatial Grid Token |
| `--fs-h1` | `clamp(3.75rem, 3.09rem + 2.817vw, 5.625rem)` | Typography / Scale Token |
| `--lh-h1` | `.9` | Typography / Scale Token |
| `--fs-h2` | `clamp(2.125rem, 1.4rem + 3.6vw, 4.688rem)` | Typography / Scale Token |
| `--lh-h2` | `1` | Typography / Scale Token |
| `--fs-h3` | `clamp(2.375rem, 1.891rem + 2.066vw, 3.75rem)` | Typography / Scale Token |
| `--lh-h3` | `1` | Typography / Scale Token |
| `--fs-h4` | `clamp(1.875rem, 1.545rem + 1.408vw, 2.813rem)` | Dimension / Scale Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.site-header> — `davaris-gr`)**:
   - Landmark `<header class="site-header">` (`1440x72px`) hosting `Homepage - Davaris` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-barba="wrapper"`, `data-component="SiteHeader"`, `data-h-theme="dark"`, `data-svg-origin="0 0.5414960384368896"`), and stylesheet rule `.flickity-enabled { position:relative }`.
2. **Hero Stage & Focal Lead (<section.hero> — `Fashion textiles that inspire`)**:
   - Landmark `<section class="hero hero--video">` presenting display lead `Fashion textiles that inspire` and copy excerpt *"62 Ermou Str, 144 52 Metamorfosi, Greece"* over `#f5f2e5` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.scrolled-text> — `We are a family-owned company buil`)**:
   - Landmark `<section class="scrolled-text u-escape-container">` rendering section `We are a family-owned company built on heritage,...` with copy *"Premium fabrics crafted for elegance, versatility, and superior q"*, asset references (`site.webmanifest`, `embed`, `xmlrpc.php`, `Moderat-Regular-DHKAO90P.woff2`), and grid rule `.flickity-viewport { overflow:hidden;position:relative;height:100%;touch-action:pan-y }`.
4. **Interactive Detail & Feature Matrix (<section.collections-media> — `Plain Collection`)**:
   - Landmark `<section class="collections-media u-escape-container">` framing `Plain Collection` and `Fancy Collection` (*"Bold and luxurious fancy fabrics — lace, jacquards, metallics, an"*) with `#dddddd` surface cards, `#522323` accents, and `.flickity-rtl .flickity-slider { left:unset;right:0 }`.
5. **Colophon & Global Directory Footer (<footer.nav-primary__footer> — `https://davaris.gr/`)**:
   - Landmark `<footer class="nav-primary__footer">` anchoring `Homepage - Davaris` footer links (`Overview · Index · Archive · About · Contact`), copy *"Vibrant prints, always on trend, designed and printed in Gre"*, and `#86b7fe` structural dividers.
