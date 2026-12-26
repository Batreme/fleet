---
title: "UI & UX Architecture: gpg-dops-agency"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: gpg-dops-agency

## Overview & Design Identity
- **Target**: `gpg-dops-agency` (**Garvinpromo**)
- **Production URL**: [https://gpg.dops.agency/](https://gpg.dops.agency/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#003c97` accent)
- **Summary**: Welcome to Garvin Promotion Group, a leading provider of rebate management, spiffs, and loyalty incentive programs
- **Total Clean CSS Variables Extracted**: `50` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `PPMori`
- **Body Font Stack**: `PPMori`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 64px`, `line-height: 65.28px`, `font-weight: 400`, `letter-spacing: -3.2px`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 96px`, `line-height: 94.08px`, `font-weight: 400`, `letter-spacing: -4.8px`)
- **Body Copy**: live computed `body` (`font-size: 22px`, `line-height: 22px`, `font-weight: 400`); rule `)body` (`line-height: 1`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 22px`, `line-height: 22px`, `font-weight: 400`); rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#dddddd` | `.input:after { background-color: #dddddd }` |
| **Interactive Accent / Highlight** | `#003c97` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#686f7a` | live computed `footer` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#c0c0c0` | `fieldset { border: #c0c0c0 }` |
| **Variable Token (`--vc-clr-secondary`)** | `#090f20` | `var(--vc-clr-secondary)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--vc-clr-primary` | `#000` | Brand / Palette Token |
| `--vc-clr-secondary` | `#090f207f` | Brand / Palette Token |
| `--vc-clr-white` | `#fff` | Canvas / Surface Token |
| `--vc-icn-width` | `1.2em` | Layout / Spatial Grid Token |
| `--vc-nav-width` | `30px` | Layout / Spatial Grid Token |
| `--vc-nav-height` | `30px` | Layout / Spatial Grid Token |
| `--vc-nav-border-radius` | `0` | Layout / Spatial Grid Token |
| `--vc-nav-color` | `var(--vc-clr-primary)` | Brand / Palette Token |
| `--vc-nav-color-hover` | `var(--vc-clr-secondary)` | Brand / Palette Token |
| `--vc-nav-background` | `transparent` | Canvas / Surface Token |
| `--vc-pgn-width` | `12px` | Layout / Spatial Grid Token |
| `--vc-pgn-height` | `4px` | Layout / Spatial Grid Token |
| `--vc-pgn-margin` | `4px` | Layout / Spatial Grid Token |
| `--vc-pgn-border-radius` | `0` | Elevation / Border Token |
| `--vc-pgn-background-color` | `var(--vc-clr-secondary)` | Canvas / Surface Token |
| `--vc-pgn-active-color` | `var(--vc-clr-primary)` | Brand / Palette Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.header> — `gpg-dops-agency`)**:
   - Landmark `<header class="header header--light">` (`1430x79px`) hosting `Garvinpromo` navigation (`Services Services · About us About us · Let's Talk`), DOM attributes (`data-v-5f87b270`, `data-v-05812e15`, `data-v-f8de3fbd`, `data-v-d171fbed`), and stylesheet rule `.carousel { box-sizing:border-box;overscroll-behavior:none;position:relative;text-al... }`.
2. **Hero Stage & Focal Lead (<section.carousel> — `Welcome to Garvin Promotion Group,`)**:
   - Landmark `<section class="carousel home-strategic__carousel">` presenting display lead `Welcome to Garvin Promotion Group, a leading prov...` and copy excerpt *"Clients success Clients success"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.carousel:nth(2)> — `Clients success Clients success`)**:
   - Landmark `<section class="carousel">` rendering section `Clients success Clients success` with copy *"Garvin Promotion Group 10220 South 51st Street Phoenix, AZ 85044"*, asset references (`garvinpromo.com`, `PPMori-Regular.87a8c06a.woff2`, `PPMori-SemiBold.ae7907fb.woff2`, `home-top-poster.webp`), and grid rule `.carousel__track { display:flex;padding:0!important;position:relative }`.
4. **Interactive Detail & Feature Matrix (<section.c-2> — `Garvin Promotion Group 10220 South`)**:
   - Landmark `<section class="c-2">` framing `Garvin Promotion Group 10220 South 51st Street P` and `Welcome to Garvin Promotion Group, a leading pro` (*"Welcome to Garvin Promotion Group, a leading provider of rebate m"*) with `#dddddd` surface cards, `#003c97` accents, and `.carousel--rtl .carousel__prev { left:auto;right:0 }`.
5. **Colophon & Global Directory Footer (<footer.footer> — `https://gpg.dops.agency/`)**:
   - Landmark `<footer class="footer bg-dark">` anchoring `Garvinpromo` footer links (`Services Services · About us About us · Let's Talk`), copy *"Discover our services Discover our services"*, and `#c0c0c0` structural dividers.
