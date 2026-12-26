---
title: "UI & UX Architecture: www-lamagadan-studio"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-lamagadan-studio

## Overview & Design Identity
- **Target**: `www-lamagadan-studio` (**La Magadán · Branding y diseño para emprendedoras**)
- **Production URL**: [https://www.lamagadan.studio/](https://www.lamagadan.studio/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#f5f5f5` canvas, `#000000` ink, `#222222` accent)
- **Summary**: Soy Cristina, diseñadora y creativa en La Magadán. Ayudo a emprendedoras como tú a crear marcas que conectan, destacan y venden.
- **Total Clean CSS Variables Extracted**: `0` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Animal Condensed`
- **Body Font Stack**: `Inter`
- **Monospace / Technical Font Stack**: `Geist Mono`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 129.6px`, `line-height: 132.192px`, `font-weight: 400`, `letter-spacing: -1.296px`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 92.16px`, `line-height: 87.552px`, `font-weight: 400`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f5f5f5` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ff5f26` | live computed `button` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#222222` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#222222` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#bfbfbf` | calibrated hairline divider step between `#f5f5f5` and `#000000` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--www-lamagadan-st-bg` | `#f5f5f5` | Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) |
| `--www-lamagadan-st-ink` | `#000000` | Primary Typography Ink (computed-derived) |
| `--www-lamagadan-st-surface` | `#ff5f26` | Surface Substrate (computed-derived) |
| `--www-lamagadan-st-accent` | `#222222` | Interactive Accent (computed-derived) |
| `--www-lamagadan-st-muted` | `#222222` | Secondary Ink (computed-derived) |
| `--www-lamagadan-st-border` | `#bfbfbf` | Structural Border (computed-derived) |
| `--www-lamagadan-st-container` | `1440px` | Container Bound (computed-derived) |
| `--www-lamagadan-st-gap` | `16px` | Grid Gutter (computed-derived) |
| `--www-lamagadan-st-pad` | `4px` | Lateral Padding (computed-derived) |
| `--www-lamagadan-st-ease` | `cubic-bezier(0.4,0,0.2,1)` | Primary Easing Function |
| `--www-lamagadan-st-radius` | `28px` | Corner Radius (computed-derived) |
| `--www-lamagadan-st-fs-base` | `129.6px` | Observed Font Size Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.sc-host> — `www-lamagadan-studio`)**:
   - Landmark `<header class="sc-host">` (`1408x64px`) hosting `La Magadán · Branding y diseño para ` navigation (`Quién soy · Proyectos · Servicios · Mi proceso · Testimonios`), DOM attributes (`data-dc-tpl="1"`, `data-sc-name="Root"`, `data-dc-tpl="24"`, `data-dc-tpl="25"`), and stylesheet rule `.sc-host.sc-has-error { position:relative }`.
2. **Hero Stage & Focal Lead (<section.scp0> — `Branding para emprendedoras con un`)**:
   - Landmark `<section class="scp0">` presenting display lead `Branding para emprendedoras con una historia que...` and copy excerpt *"Acompaño a mujeres emprendedoras como tú a construir su identidad"* over `#f5f5f5` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.scp1> — `Acompaño a mujeres emprendedoras c`)**:
   - Landmark `<section class="scp1">` rendering section `Acompaño a mujeres emprendedoras como tú a const` with copy *"¿Hablamos? ¿Hablamos?"*, asset references (`fonts.googleapis.com`, `css2`, `Animal-CondensedRegular.woff2`, `hero-volador-1.png`), and grid rule `x-dc { display:none!important }`.
4. **Interactive Detail & Feature Matrix (<section.sc-interp> — `¿Hablamos? ¿Hablamos?`)**:
   - Landmark `<section class="sc-interp">` framing `¿Hablamos? ¿Hablamos?` and `Busco la esencia de tu proyecto para que tu marc` (*"Busco la esencia de tu proyecto para que tu marca sea fiel a quié"*) with `#ff5f26` surface cards, `#222222` accents, and `body { margin:0;background:F5F5F5;color:222;font-family:'Inter',sans-serif;-web... }`.
5. **Colophon & Global Directory Footer (<footer.scp3> — `https://www.lamagadan.studio/`)**:
   - Landmark `<footer class="scp3">` anchoring `La Magadán · Branding y diseño p` footer links (`Quién soy · Proyectos · Servicios · Mi proceso · Testimonios`), copy *"Transformo tus ideas en relatos memorables: marcas que conec"*, and `#bfbfbf` structural dividers.
