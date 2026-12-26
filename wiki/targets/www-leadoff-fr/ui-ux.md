---
title: "UI & UX Architecture: www-leadoff-fr"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-leadoff-fr

## Overview & Design Identity
- **Target**: `www-leadoff-fr` (**Agence digitale à Vannes : web, mobile & acquisition · LEADOFF**)
- **Production URL**: [https://www.leadoff.fr](https://www.leadoff.fr)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#0000ff` canvas, `#ffffff` ink, `#ffff00` accent)
- **Summary**: LEADOFF conçoit des applications web et mobiles, sites e-commerce et stratégies d’acquisition. Une équipe digitale experte basée à Vannes.
- **Total Clean CSS Variables Extracted**: `15` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `NewTitle-Variable`
- **Body Font Stack**: `GeneralSans-Variable`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 129.6px`, `line-height: 132.84px`, `font-weight: 650`, `letter-spacing: 1.296px`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 144px`, `line-height: 144px`, `font-weight: 650`, `letter-spacing: 1.44px`); rule `h2` (`font-size: max(80px,min(10vw,100vw))`, `font-weight: 650`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `)body` (`font-size: 16px`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#0000ff` | live computed `section` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#000000` | `.bg-yellow ::-moz-selection { background: #000000 }` |
| **Interactive Accent / Highlight** | `#ffff00` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#ffff00` | live computed `a` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#000000` | `.editorial-faq.bg-yellow { border-bottom: #000000 }` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |
| **Variable Token (`--wp-editor-canvas-background`)** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--focus-color` | `#00f` | Brand / Palette Token |
| `--focus-ring-color` | `var(--focus-color)` | Brand / Palette Token |
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--menu-focus-color` | `#ff0` | Brand / Palette Token |
| `--menu-focus-contrast` | `#000` | Color / Atmospheric Token |
| `--expandable-focus-color` | `#ff0` | Brand / Palette Token |
| `--editorial-expandable-focus-color` | `#ff0` | Brand / Palette Token |
| `--highlight-focus-color` | `#ff0` | Canvas / Surface Token |
| `--highlight-focus-contrast` | `#000` | Canvas / Surface Token |
| `--highlight-list-height` | `100vh` | Canvas / Surface Token |
| `--highlight-item-width` | `max(320px,min(84vw,420px))` | Canvas / Surface Token |
| `--highlight-image-height` | `max(240px,min(20vw,100vw))` | Canvas / Surface Token |
| `--www-leadoff-fr-bg` | `#0000ff` | Canvas Substrate (from live computed `section` `background-color` (`computed_styles.json`)) |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.lenis> — `www-leadoff-fr`)**:
   - Landmark `<header class="lenis">` (`1440x0px`) hosting `Agence digitale à Vannes : web, mobi` navigation (`L’équipe L’équipe · Manifeste Manifeste · Histoire Histoire`), DOM attributes (`data-barba="wrapper"`, `data-skip-link-ready="true"`, `data-icon="false"`, `data-icon="false"`), and stylesheet rule `.loader.loader--hidden { opacity:0;-webkit-transform:scale(.98);transform:scale(.98) }`.
2. **Hero Stage & Focal Lead (<section.observe-section> — `DES APPLICATIONS ET DES SITES QUI `)**:
   - Landmark `<section class="observe-section bg-blue">` presenting display lead `DES APPLICATIONS ET DES SITES QUI PERFORMENT` and copy excerpt *"Rapide. Fluide. Bien pensé. Pas un projet bricolé qui commence à "* over `#0000ff` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.editorial-pitch> — `Des applications et des sites qui `)**:
   - Landmark `<section class="editorial-pitch observe-section">` rendering section `Des applications et des sites qui performent` with copy *"Des applications et"*, asset references (`bundle.68ec1454.css`, `flash-images-web.mp4`, `Vertical_Art_franchise_-_Home-web...`, `baden-web.mp4`), and grid rule `.loader .loader-skip:focus-visible { color:ff0;outline:none }`.
4. **Interactive Detail & Feature Matrix (<section.editorial-highlight> — `On conçoit des solutions pensées p`)**:
   - Landmark `<section class="editorial-highlight observe-section">` framing `On conçoit des solutions pensées pour durer` and `Ce qu’on fait (et bien)` (*"des sites qui performent"*) with `#000000` surface cards, `#ffff00` accents, and `.loader .loader-word-space { width:.22em }`.
5. **Colophon & Global Directory Footer (<footer.observe-section> — `https://www.leadoff.fr`)**:
   - Landmark `<footer class="observe-section bg-blue">` anchoring `Agence digitale à Vannes : web, ` footer links (`L’équipe L’équipe · Manifeste Manifeste · Histoire Histoire`), copy *"Un site web, une boutique en ligne, une application… C’est u"*, and `#000000` structural dividers.
