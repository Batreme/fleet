---
title: "UI & UX Architecture: www-quintadamalia-com"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-quintadamalia-com

## Overview & Design Identity
- **Target**: `www-quintadamalia-com` (**Quinta D. Amália - Redefining Luxury Living in Portugal**)
- **Production URL**: [https://www.quintadamalia.com/](https://www.quintadamalia.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#007fff`)
- **Summary**: Set in the heart of Vila Nova de Gaia, Quinta D. Amália is more than a residence - it’s a lifestyle defined by exclusivity, wellness & na...
- **Total Clean CSS Variables Extracted**: `139` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Marcellus`
- **Body Font Stack**: `Syne`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 140px`, `line-height: 140px`, `font-weight: 400`, `letter-spacing: -5.6px`); CSS variables `--page-title-display: block`, `--display: flex`; rule `h1` (`font-size: calc(1.375rem + 1.5vw)`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 200px`, `line-height: 200px`, `font-weight: 400`, `letter-spacing: -4px`); rule `h2` (`font-size: calc(1.325rem + .9vw)`)
- **Body Copy**: live computed `body` (`font-size: 14px`, `line-height: 26px`, `font-weight: 400`); CSS variables `--tp-ff-body: 'Syne', sans-serif`; rule `)body` (`font-size: var(--bs-body-font-size)`, `line-height: var(--bs-body-line-he...`, `font-weight: var(--bs-body...`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 14px`, `line-height: 26px`, `font-weight: 400`); rule `small` (`font-size: .875em`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f5f7f5` | live computed `button` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#007fff` | `a.ui-button:active { background: #007fff }` |
| **Secondary / Muted Copy** | `#5d5d63` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#eaeaeb` | `var(--tp-border-1)` in `:root` |
| **Variable Token (`--tp-common-black`)** | `#1e1e1e` | `var(--tp-common-black)` in `:root` |
| **Variable Token (`--tp-common-black-3`)** | `#141414` | `var(--tp-common-black-3)` in `:root` |
| **Variable Token (`--tp-common-dark`)** | `#121212` | `var(--tp-common-dark)` in `:root` |
| **Variable Token (`--tp-common-orange`)** | `#eb5939` | `var(--tp-common-orange)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--tp-ff-body` | `'Syne', sans-serif` | Design System Custom Token |
| `--tp-ff-heading` | `'Syne', sans-serif` | Typography Ink Token |
| `--tp-ff-p` | `'Syne', sans-serif` | Design System Custom Token |
| `--tp-ff-syne` | `'Syne', sans-serif` | Design System Custom Token |
| `--tp-ff-gallery` | `'gallery_modernregular', sans-serif` | Design System Custom Token |
| `--tp-ff-shoulders` | `'Big Shoulders Display', cursive` | Design System Custom Token |
| `--tp-ff-marcellus` | `'Marcellus', sans-serif` | Design System Custom Token |
| `--tp-ff-aladin` | `'Aladin', system-ui` | Dimension / Scale Token |
| `--tp-ff-fontawesome` | `"Font Awesome 6 Pro"` | Typography / Scale Token |
| `--tp-common-white` | `#F5F7F5` | Canvas / Surface Token |
| `--tp-common-white-solid` | `#fff` | Canvas / Surface Token |
| `--tp-common-black` | `#1E1E1E` | Canvas / Surface Token |
| `--tp-common-black-2` | `#1E1E1E` | Canvas / Surface Token |
| `--tp-common-black-3` | `#141414` | Canvas / Surface Token |
| `--tp-common-dark` | `#121212` | Canvas / Surface Token |
| `--tp-common-orange` | `#EB5939` | Color / Atmospheric Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.qda-header> — `www-quintadamalia-com`)**:
   - Landmark `<header class="qda-header">` (`1440x78px`) hosting `Quinta D. Amália - Redefining Luxury` navigation (`Home · About · Apartments · Lifestyle · Contact`), DOM attributes (`data-elementor-device-mode="desktop"`, `data-elementor-type="wp-post"`, `data-elementor-id="385"`, `data-qda-orphan`), and stylesheet rule `.themepure-theme-btn:hover { background-color:var(--tp-common-white);border-color:var(--tp-common-bla... }`.
2. **Hero Stage & Focal Lead (<div.elementor> — `Where luxury meets serenity`)**:
   - Landmark `<div class="elementor elementor-385">` presenting display lead `Where luxury meets serenity` and copy excerpt *"Contact us today to clear any questions, get more information and"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<div.elementor-385> — `Contact us today to clear any ques`)**:
   - Landmark `<div class="elementor elementor-385">` rendering section `Contact us today to clear any questions, get mor` with copy *"Quinta D. Amália is more than a residence - it’s a lifestyle defi"*, asset references (`ff19e2716e4af741afc51614093bc.css`, `8vIH7w4qzmVxm2BL9A.woff2`, `marcellus-weo_ebrok8hqldviaf81vvo...`, `css2`), and grid rule `.themepure-theme-btn img { object-fit:cover }`.
4. **Interactive Detail & Feature Matrix (<div.elementor:nth(2)> — `Quinta D. Amália is more than a re`)**:
   - Landmark `<div class="elementor elementor-385">` framing `Quinta D. Amália is more than a residence - it’s` and `Every residence is a masterpiece of craftsmanshi` (*"Every residence is a masterpiece of craftsmanship, featuring prem"*) with `#f5f7f5` surface cards, `#007fff` accents, and `.themepure-theme-btn-line-effect:... { background-color:fff;color:var(--tp-common-black) }`.
5. **Colophon & Global Directory Footer (<footer.wp-singular> — `https://www.quintadamalia.com/`)**:
   - Landmark `<footer class="wp-singular">` anchoring `Quinta D. Amália - Redefining Lu` footer links (`Home · About · Apartments · Lifestyle · Contact`), copy *"With construction beginning in Q4 2026, Quinta D. Amália is "*, and `#eaeaeb` structural dividers.
