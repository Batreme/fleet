---
title: "UI & UX Architecture: myfrida-com"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: myfrida-com

## Overview & Design Identity
- **Target**: `myfrida-com` (**My Frida · Chocolate-Covered Fruit, Smoothies & Cake Bars**)
- **Production URL**: [https://myfrida.com/](https://myfrida.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#3d8bfd` accent)
- **Summary**: Discover My Frida: real fruit wrapped in chocolate, fruity Choco Smoothies, frozen treats and layered Fridika Cake Bars. Find your favour...
- **Total Clean CSS Variables Extracted**: `72` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Source Sans Pro`
- **Body Font Stack**: `Source Sans Pro`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 40px`, `line-height: 48px`, `font-weight: 900`); rule `.h1` (`line-height: 1.2`, `font-weight: 500`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 110.16px`, `line-height: 92.8649px`, `font-weight: 900`); rule `.h2` (`font-size: calc(1.325rem + 0.9vw)`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`font-size: var(--bs-body-font-size)`, `line-height: var(--bs-body-line-he...`, `font-weight: var(--bs-body...`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#b6d4fe` | `.form-range::-webkit-slider-thu... { background-color: #b6d4fe }` |
| **Interactive Accent / Highlight** | `#3d8bfd` | `.text-bg-primary-400 { background-color: #3d8bfd }` |
| **Secondary / Muted Copy** | `#020a0a` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#e7b806` | `var(--tf-divider-next)` in `:root` |
| **Variable Token (`--tf-roza`)** | `#f062a4` | `var(--tf-roza)` in `:root` |
| **Variable Token (`--tf-vijolicna`)** | `#8f5ba7` | `var(--tf-vijolicna)` in `:root` |
| **Variable Token (`--tf-zelena`)** | `#a8c03c` | `var(--tf-zelena)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--header-height` | `56px` | Layout / Spatial Grid Token |
| `--wp-adminbar-height` | `32px` | Layout / Spatial Grid Token |
| `--tf-temna` | `#020a0a` | Color / Atmospheric Token |
| `--tf-roza` | `#f062a4` | Color / Atmospheric Token |
| `--tf-rumena` | `#e7b806` | Color / Atmospheric Token |
| `--tf-vijolicna` | `#8f5ba7` | Color / Atmospheric Token |
| `--tf-zelena` | `#a8c03c` | Color / Atmospheric Token |
| `--tf-bela` | `#ffffff` | Color / Atmospheric Token |
| `--tf-pisava-osnovna` | `"Source Sans Pro", Arial, sans-serif` | Design System Custom Token |
| `--tf-pisava-rocna` | `"Glamour Palace", cursive` | Design System Custom Token |
| `--tf-pisava-navigacija` | `"Josefin Sans", Arial, sans-serif` | Layout / Spatial Grid Token |
| `--tf-okvir` | `1532px` | Dimension / Scale Token |
| `--tf-odmik-stran` | `clamp(24px, 4vw, 64px)` | Dimension / Scale Token |
| `--tf-odmik-sekcije` | `clamp(88px, 7vw, 148px)` | Dimension / Scale Token |
| `--tf-odmik-sekcije-mali` | `clamp(56px, 5vw, 96px)` | Dimension / Scale Token |
| `--tf-rob-okrogel` | `9999px` | Dimension / Scale Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.webp> — `myfrida-com`)**:
   - Landmark `<header class="webp">` (`1440x114px`) hosting `My Frida · Chocolate-Covered Fruit, ` navigation (`Meet Frida · Contact us`), DOM attributes (`data-clou-region="header"`, `data-clou-region-label="HEADER"`, `data-clou-post-id="13"`, `data-clou-editor-url="https://myfrida.com/w..."`), and stylesheet rule `address { margin-bottom:1rem;font-style:normal;line-height:inherit }`.
2. **Hero Stage & Focal Lead (<section.tf-hero> — `My Frida my moment`)**:
   - Landmark `<section class="tf-hero">` presenting display lead `My Frida my moment` and copy excerpt *"Frida always had a way of making moments a little sweeter."* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.tf-uvod> — `Whatever you call her,`)**:
   - Landmark `<section class="tf-uvod container-fluid">` rendering section `Whatever you call her,` with copy *"Choco Fruits Frozen ›"*, asset references (`myfrida-hero-frozen-1200.webp`, `b4751355.assetcdn.net`, `www.googletagmanager.com`, `myfrida-source-sans-pro-400-latin...`), and grid rule `blockquote { margin:0 0 1rem }`.
4. **Interactive Detail & Feature Matrix (<section.tf-marquee> — `Choco Fruits`)**:
   - Landmark `<section class="tf-marquee container-fluid">` framing `Choco Fruits` and `Choco Smoothies` (*"Frida always had a way of"*) with `#b6d4fe` surface cards, `#3d8bfd` accents, and `sub { bottom:-.25em }`.
5. **Colophon & Global Directory Footer (<footer.wp-singular> — `https://myfrida.com/`)**:
   - Landmark `<footer class="wp-singular">` anchoring `My Frida · Chocolate-Covered Fru` footer links (`Meet Frida · Contact us`), copy *"making moments a little sweeter."*, and `#e7b806` structural dividers.
