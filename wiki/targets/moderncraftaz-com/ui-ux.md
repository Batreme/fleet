---
title: "UI & UX Architecture: moderncraftaz-com"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: moderncraftaz-com

## Overview & Design Identity
- **Target**: `moderncraftaz-com` (**Select A Location · AllHaus**)
- **Production URL**: [https://moderncraftaz.com/](https://moderncraftaz.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×872px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#0074db` accent)
- **Summary**: Crafting exceptional residences with unmatched service in Arizona, Montana, and beyond.
- **Total Clean CSS Variables Extracted**: `19` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `helveticaneue`
- **Body Font Stack**: `helveticaneue`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 72px`, `line-height: 86.4px`, `font-weight: 200`, `letter-spacing: 1px`); rule `)h1` (`font-size: clamp(2.032rem, 2.032rem + ((...`, `line-height: 1.2`)
- **Section Heading (`H2`)**: rule `)h2` (`font-size: clamp(2.625rem, calc(2.625rem...`, `line-height: 1.2`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 25.6px`, `font-weight: 400`); rule `body` (`font-size: 16px`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 25.6px`, `font-weight: 400`); rule `small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Interactive Accent / Highlight** | `#0074db` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#404040` | live computed `body` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#d3d3d3` | `.rc-anchor-light.rc-anchor-normal { border: #d3d3d3 }` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |
| **Variable Token (`--sk-color`)** | `#333333` | `var(--sk-color)` in `:root` |
| **Variable Token (`--oxynav-brand-color`)** | `#4831b0` | `var(--oxynav-brand-color)` in `:root` |
| **Variable Token (`--oxynav-activehover-color`)** | `#efedf4` | `var(--oxynav-activehover-color)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--sk-size` | `40px` | Layout / Spatial Grid Token |
| `--sk-color` | `#333` | Brand / Palette Token |
| `--oxynav-brand-color` | `#4831B0` | Brand / Palette Token |
| `--oxynav-neutral-color` | `#FFFFFF` | Brand / Palette Token |
| `--oxynav-activehover-color` | `#EFEDF4` | Brand / Palette Token |
| `--oxynav-background-color` | `#4831B0` | Canvas / Surface Token |
| `--oxynav-border-radius` | `0px` | Layout / Spatial Grid Token |
| `--oxynav-other-spacing` | `8px` | Layout / Spatial Grid Token |
| `--oxynav-transition-duration` | `0.3s` | Layout / Spatial Grid Token |
| `--oxynav-transition-timing-function` | `cubic-bezier(.84,.05,.31,.93)` | Layout / Spatial Grid Token |
| `--oxynav-animation-name` | `none` | Layout / Spatial Grid Token |
| `--extras-hide-accordion` | `block` | Design System Custom Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.home> — `moderncraftaz-com`)**:
   - Landmark `<header class="home">` (`1440px`) hosting `Select A Location · AllHaus` navigation (`AZ AZ AZ · CO CO CO · MT MT MT`), DOM attributes (`data-again="always_show"`, `data-wait="load"`, `data-wait-sec="2"`, `data-nosnippet`), and stylesheet rule `.has-didot-01-font-family { font-family:"didot-01"; }`.
2. **Hero Stage & Focal Lead (<section.ct-section> — `UNPARALLELLED SERVICE FOR EXCEPTIO`)**:
   - Landmark `<section class="ct-section">` presenting display lead `UNPARALLELLED SERVICE FOR EXCEPTIONAL HOMES` and copy excerpt *"Code Snippet ma-customfonts 3.4.2"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.ct-section:nth(2)> — `Unparallelled Service For Exceptio`)**:
   - Landmark `<section class="ct-section">` rendering section `Unparallelled Service For Exceptional Homes` with copy *"UNPARALLELLED SERVICE FOR EXCEPTIONAL HOMES"*, asset references (`cdn.jsdelivr.net`, `embed`, `ma-customfonts.css`, `styles.css`), and grid rule `.has-helveticaneue-font-family { font-family:"helveticaneue"; }`.
4. **Interactive Detail & Feature Matrix (<section.ct-section:nth(3)> — `moderncraftaz-com Interactive Matr`)**:
   - Landmark `<section class="ct-section">` framing `moderncraftaz-com Interactive Matrix` and `moderncraftaz-com Archive & Directory` (*"Unparallelled Service For Exceptional Homes"*) with `#dddddd` surface cards, `#0074db` accents, and `.wpcf7 form.sent .wpcf7-response-... { border-color: 46b450; }`.
5. **Colophon & Global Directory Footer (<footer.page-id-27> — `https://moderncraftaz.com/`)**:
   - Landmark `<footer class="page-id-27">` anchoring `Select A Location · AllHaus` footer links (`AZ AZ AZ · CO CO CO · MT MT MT`), copy *"moderncraftaz-com Interactive Matrix"*, and `#d3d3d3` structural dividers.
