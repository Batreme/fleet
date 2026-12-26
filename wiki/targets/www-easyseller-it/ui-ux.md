---
title: "UI & UX Architecture: www-easyseller-it"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-easyseller-it

## Overview & Design Identity
- **Target**: `www-easyseller-it` (**EASYSELLER · Sales Digital Agency**)
- **Production URL**: [https://www.easyseller.it/](https://www.easyseller.it/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×4140px`, Mobile `390×872px`)
- **Visual Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#1811ff`)
- **Summary**: Aiutiamo i brand e retail multibrand a crescere online attraverso percorsi completi di consulenza · digitalizzazione · gestione · promozi...
- **Total Clean CSS Variables Extracted**: `21` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Font2`
- **Body Font Stack**: `Font1`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 172.8px`, `line-height: 207.36px`, `font-weight: 400`); CSS variables `--h1-val: 14rem`, `--h1-font-size: calc(var(--h1-val) + 0.2 * ((100vw - 1440px) / 200))`; rule `)h1` (`font-size: var(--h1-font-size)`, `line-height: 1`, `letter-spacing: 0`, `font-weight: 400`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 96px`, `line-height: 105.6px`, `font-weight: 400`); CSS variables `--h2-val: 10rem`, `--h2-font-size: calc(var(--h2-val) + 0.2 * ((100vw - 1440px) / 200))`; rule `)h2` (`font-size: var(--h2-font-size)`, `line-height: 1.1`, `letter-spacing: 0`, `font-weight: 400`)
- **Body Copy**: live computed `body` (`font-size: 20px`, `line-height: 28px`, `font-weight: 400`); rule `)body` (`font-size: var(--p-font-size)`, `line-height: 140%`, `letter-spacing: 0`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 20px`, `line-height: 28px`, `font-weight: 400`); CSS variables `--p-small-val: 1rem`, `--p-small-font-size: calc(var(--p-small-val) + 0.2 * ((100vw - 1440px) / 200))`; rule `small` (`font-size: .875em`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `main` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Interactive Accent / Highlight** | `#1811ff` | `a:hover { color: #1811ff }` |
| **Secondary / Muted Copy** | `#1811ff` | live computed `p` `color` (`computed_styles.json`) |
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
| `--border-radius` | `1.5rem` | Elevation / Border Token |
| `--h1-val` | `14rem` | Typography / Scale Token |
| `--h2-val` | `10rem` | Typography / Scale Token |
| `--h3-val` | `7.5rem` | Typography / Scale Token |
| `--h4-val` | `6rem` | Dimension / Scale Token |
| `--h5-val` | `3rem` | Dimension / Scale Token |
| `--p-val` | `1.25rem` | Dimension / Scale Token |
| `--p-small-val` | `1rem` | Dimension / Scale Token |
| `--h1-font-size` | `calc(var(--h1-val) + 0.2 * ((100vw - 1440px) / 200))` | Typography / Scale Token |
| `--h2-font-size` | `calc(var(--h2-val) + 0.2 * ((100vw - 1440px) / 200))` | Typography / Scale Token |
| `--h3-font-size` | `calc(var(--h3-val) + 0.2 * ((100vw - 1440px) / 200))` | Typography / Scale Token |
| `--h4-font-size` | `calc(var(--h4-val) + 0.2 * ((100vw - 1440px) / 200))` | Typography / Scale Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.py-4> — `www-easyseller-it`)**:
   - Landmark `<header class="py-4 ready">` (`1440x76px`) hosting `EASYSELLER · Sales Digital Agency` navigation (`Instagram · LinkedIn · Facebook · Youtube · Servizi`), DOM attributes (`data-barba="wrapper"`, `data-barba="container"`, `data-barba-namespace="home"`, `data-bs-toggle="collapse"`), and stylesheet rule `.wpcf7 form.sent .wpcf7-response-... { border-color: 46b450; }`.
2. **Hero Stage & Focal Lead (<section.hero_section> — `Elevate Your Sales`)**:
   - Landmark `<section class="hero_section">` presenting display lead `Elevate Your Sales` and copy excerpt *"Dal 2013 il nostro obiettivo è aiutarti a vendere di più, acquisi"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.py-5> — `E l e v a t e Y o u r S a l e s`)**:
   - Landmark `<section class="py-5">` rendering section `E l e v a t e Y o u r S a l e s` with copy *"Alcuni dei brand che abbiamo supportato nel raggiungere nuovi ris"*, asset references (`embed`, `styles.css`, `bootstrap.min.css`, `icomoon.css`), and grid rule `.wpcf7 form.spam .wpcf7-response-... { border-color: f56e28; }`.
4. **Interactive Detail & Feature Matrix (<section.py-5:nth(2)> — `Aiutiamo i brand e retail multibra`)**:
   - Landmark `<section class="py-5">` framing `Aiutiamo i brand e retail multibrand a crescere o...` and `Operatività concreta.` (*"Woman · Man · Kids Beachwear"*) with `#dddddd` surface cards, `#1811ff` accents, and `.wpcf7-list-item { display: inline-block; margin: 0 0 0 1em; }`.
5. **Colophon & Global Directory Footer (<footer.py-5> — `https://www.easyseller.it/`)**:
   - Landmark `<footer class="py-5">` anchoring `EASYSELLER · Sales Digital Agenc` footer links (`Instagram · LinkedIn · Facebook · Youtube · Servizi`), copy *"Woman · Man Beachwear"*, and `#86b7fe` structural dividers.
