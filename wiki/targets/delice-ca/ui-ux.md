---
title: "UI & UX Architecture: delice-ca"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: delice-ca

## Overview & Design Identity
- **Target**: `delice-ca` (**Accueil - Délice**)
- **Production URL**: [https://delice.ca/](https://delice.ca/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×828px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#f8efdc` / `#de2b2b`)
- **Summary**: Pizza Délice depuis 1970 Au cœur de Lévis, alliant chaleur, grandeur et convivialité dans une ambiance vibrante et accueillante.
- **Total Clean CSS Variables Extracted**: `76` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Filson Soft`
- **Body Font Stack**: `Filson Soft`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 64px`, `line-height: 1.08`, `font-weight: 600`); rule `)h1` (`font-size: max(40px,min(25.9155px + 3.75...`, `line-height: 1`, `letter-spacing: 0`, `font-weight: 600`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 64px`, `line-height: 64px`, `font-weight: 600`); rule `)h2` (`font-size: max(40px,min(31.5493px + 2.25...`, `line-height: 1`, `letter-spacing: 0`, `font-weight: 600`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`font-size: max(16px,min(16px,1rem))`, `line-height: 1.5`, `letter-spacing: 0`, `font-weight: 400`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f8efdc` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#00b2ff` | `.plyr--audio .plyr__control:foc... { background: #00b2ff }` |
| **Interactive Accent / Highlight** | `#de2b2b` | live computed `button` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#273e2a` | `var(--secondary-700)` in `:root` |
| **Structural Hairline Border** | `#d3d3d3` | `.rc-anchor-light.rc-anchor-normal { border: #d3d3d3 }` |
| **Variable Token (`--primary-300`)** | `#f5dbca` | `var(--primary-300)` in `:root` |
| **Variable Token (`--on-primary-300-alt`)** | `#7c2627` | `var(--on-primary-300-alt)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--header-banner-height` | `2.75rem` | Layout / Spatial Grid Token |
| `--header-inner-height` | `clamp(64px, 47.0986px + 4.50704vw, 7rem)` | Layout / Spatial Grid Token |
| `--header-height` | `calc(var(--header-banner-height) + var(--header-inner-height))` | Layout / Spatial Grid Token |
| `--menu-banner-height` | `2.5rem` | Layout / Spatial Grid Token |
| `--menu-nav-height` | `6rem` | Layout / Spatial Grid Token |
| `--promotion-media-size` | `min(34rem, 55vh)` | Layout / Spatial Grid Token |
| `--section-spacing-top-default` | `clamp(64px, 41.4648px + 6.00939vw, 8rem)` | Layout / Spatial Grid Token |
| `--section-spacing-bottom-default` | `clamp(64px, 41.4648px + 6.00939vw, 8rem)` | Layout / Spatial Grid Token |
| `--section-spacing-top-compact` | `clamp(64px, 64px + 0vw, 4rem)` | Layout / Spatial Grid Token |
| `--section-spacing-bottom-compact` | `clamp(64px, 64px + 0vw, 4rem)` | Layout / Spatial Grid Token |
| `--container-spacing-md` | `clamp(32px, 20.7324px + 3.0047vw, 4rem)` | Layout / Spatial Grid Token |
| `--primary-300` | `#f5dbca` | Brand / Palette Token |
| `--primary-300-rgb` | `245, 219, 202` | Brand / Palette Token |
| `--on-primary-300` | `#de2b2b` | Brand / Palette Token |
| `--on-primary-300-rgb` | `222, 43, 43` | Brand / Palette Token |
| `--on-primary-300-alt` | `#7c2627` | Brand / Palette Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.c-header> — `delice-ca`)**:
   - Landmark `<header class="c-header">` (`1440x156px`) hosting `Accueil - Délice` navigation (`Les menus · Le restaurant`), DOM attributes (`data-module-swup="m1"`, `data-module-scroll="m2"`, `data-module-effects="m3"`, `data-module-dev-utils="m4"`), and stylesheet rule `.flickity-enabled { position:relative }`.
2. **Hero Stage & Focal Lead (<section.c-hero> — `PIZZA DÉLICE DEPUIS 1970 Au cœur d`)**:
   - Landmark `<section class="c-hero">` presenting display lead `PIZZA DÉLICE DEPUIS 1970 Au cœur de Lévis, allian...` and copy excerpt *"Au cœur de Lévis, alliant chaleur, grandeur et convivialité dans "* over `#f8efdc` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.o-section> — `Pizza Délice depuis 1970 Au cœur d`)**:
   - Landmark `<section class="o-section u-relative">` rendering section `Pizza Délice depuis 1970 Au cœur de Lévis, allian...` with copy *"Des saveurs du monde, des ingrédients frais, et des plats pensés "*, asset references (`www.googletagmanager.com`, `mainCss.css`, `full-scaled.jpg`, `mask-scaled.png`), and grid rule `.flickity-viewport { touch-action:pan-y;height:100%;position:relative;overflow:hidden }`.
4. **Interactive Detail & Feature Matrix (<section.o-section:nth(2)> — `Un choix pour tous les goûts`)**:
   - Landmark `<section class="o-section">` framing `Un choix pour tous les goûts` and `Plaisirs du jour` (*"Vos fins d’après-midi, rehaussées."*) with `#00b2ff` surface cards, `#de2b2b` accents, and `.flickity-rtl .flickity-slider { left:unset;right:0 }`.
5. **Colophon & Global Directory Footer (<footer.c-footer> — `https://delice.ca/`)**:
   - Landmark `<footer class="c-footer">` anchoring `Accueil - Délice` footer links (`Les menus · Le restaurant`), copy *"Tous les jours de 14 h à 18 h."*, and `#d3d3d3` structural dividers.
