---
title: "UI & UX Architecture: www-era-residence-com"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-era-residence-com

## Overview & Design Identity
- **Target**: `www-era-residence-com` (**ERA Residence — Contemporary Mediterranean Residences in Estepona**)
- **Production URL**: [https://www.era-residence.com/](https://www.era-residence.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×872px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#f3f3ec` canvas, `#000000` ink, `#0082f3` accent)
- **Summary**: Boutique residences on the New Golden Mile combining contemporary architecture, natural materials and resort-style living near Marbella a...
- **Total Clean CSS Variables Extracted**: `201` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `ambroise-francois-std`
- **Body Font Stack**: `Maison Neue Extended`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 172.8px`, `line-height: 150.336px`, `font-weight: 400`, `letter-spacing: -4.1472px`); CSS variables `--_fonts---font-display: ambroise-francois-std, sans-serif`, `--_fonts---h1--size: calc(192rem/var(--_special-units---scale-ratio))`, `--_fonts---h1--line-height: 87.5%`; rule `)h1` (`font-size: 2em`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 349.211px`, `line-height: 303.813px`, `font-weight: 400`, `letter-spacing: -8.38106px`); CSS variables `--_fonts---h2--size: calc(136rem/var(--_special-units---scale-ratio))`, `--_fonts---h2--line-height: 88.235%`, `--_fonts---h2--letter-spacing: -.024em`; rule `)h2` (`font-size: 32px`, `line-height: 36px`)
- **Body Copy**: live computed `body` (`font-size: 14.4px`, `line-height: 14.4px`, `font-weight: 400`); CSS variables `--_fonts---font-body: "Maison Neue Extended", Arial, sans-serif`; rule `)body` (`font-size: 14px`, `line-height: 20px`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 14.4px`, `line-height: 14.4px`, `font-weight: 400`); CSS variables `--_fonts---h1--letter-spacing: -.024em`, `--_fonts---h2--letter-spacing: -.024em`, `--_fonts---h3--letter-spacing: -.024em`; rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f3f3ec` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffdede` | `.w-form-fail { background-color: #ffdede }` |
| **Interactive Accent / Highlight** | `#0082f3` | `.w-nav-link.w--current { color: #0082f3 }` |
| **Secondary / Muted Copy** | `#17233b` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#e2e2e2` | `blockquote { border-left: #e2e2e2 }` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--_fonts---font-body` | `"Maison Neue Extended", Arial, sans-serif` | Typography / Scale Token |
| `--_colors---base-1000--primary` | `var(--_global-colors---base-1000--100)` | Brand / Palette Token |
| `--_fonts---font-display` | `ambroise-francois-std, sans-serif` | Typography / Scale Token |
| `--_fonts---h1--size` | `calc(192rem/var(--_special-units---scale-ratio))` | Typography / Scale Token |
| `--_fonts---h1--line-height` | `87.5%` | Typography / Scale Token |
| `--_fonts---h1--letter-spacing` | `-.024em` | Typography / Scale Token |
| `--_fonts---h2--size` | `calc(136rem/var(--_special-units---scale-ratio))` | Typography / Scale Token |
| `--_fonts---h2--line-height` | `88.235%` | Typography / Scale Token |
| `--_fonts---h2--letter-spacing` | `-.024em` | Typography / Scale Token |
| `--_fonts---h3--size` | `calc(96rem/var(--_special-units---scale-ratio))` | Typography / Scale Token |
| `--_fonts---h3--line-height` | `91.667%` | Typography / Scale Token |
| `--_fonts---h3--letter-spacing` | `-.024em` | Typography / Scale Token |
| `--_fonts---h4--size` | `calc(63rem/var(--_special-units---scale-ratio))` | Typography / Scale Token |
| `--_fonts---h4--line-height` | `88.889%` | Typography / Scale Token |
| `--_fonts---h4--letter-spacing` | `-.016em` | Typography / Scale Token |
| `--_fonts---h5--size` | `calc(40rem/var(--_special-units---scale-ratio))` | Typography / Scale Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.w-mod-js> — `www-era-residence-com`)**:
   - Landmark `<header class="w-mod-js">` (`1440px`) hosting `ERA Residence — Contemporary Mediter` navigation (`Menu Menu · Close Close · Contact Contact · by day by day · by night by night`), DOM attributes (`data-wf-domain="www.era-residence.com"`, `data-wf-page="6a068da7ad91b057365bf968"`, `data-wf-site="6a068da7ad91b057365bf967"`, `data-barba="wrapper"`), and stylesheet rule `html { -webkit-text-size-adjust:100%;-ms-text-size-adjust:100%;font-family:sans... }`.
2. **Hero Stage & Focal Lead (<section.section> — `ERA RESIDENCE`)**:
   - Landmark `<section class="section clip">` presenting display lead `ERA RESIDENCE` and copy excerpt *"A PLACE TO LIVE — TORETURN YEAR AFTER YEAR"* over `#f3f3ec` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.arch> — `E r a R e s i d e n c e`)**:
   - Landmark `<section class="section arch">` rendering section `E r a R e s i d e n c e` with copy *"t o r e t u r n t o"*, asset references (`cdn.prod.website-files.com`, `era-residence.webflow.shared.c955...`, `6a068e9190b0417295a747e4_fav_512x...`, `6a068e91bb279e3f7fc5b425_fav_512x...`), and grid rule `dfn { font-style:italic }`.
4. **Interactive Detail & Feature Matrix (<section.z-2> — `E s t e p o n a`)**:
   - Landmark `<section class="section z-2">` framing `E s t e p o n a` and `A p l a c e by day by day by night by night t o r...` (*"A place to live — to return year after year"*) with `#ffdede` surface cards, `#0082f3` accents, and `mark { color:000;background:ff0 }`.
5. **Colophon & Global Directory Footer (<footer.lenis> — `https://www.era-residence.com/`)**:
   - Landmark `<footer class="lenis">` anchoring `ERA Residence — Contemporary Med` footer links (`Menu Menu · Close Close · Contact Contact · by day by day · by night by night`), copy *"Nestled between pristine beaches, world-class golf courses a"*, and `#e2e2e2` structural dividers.
