---
title: "UI & UX Architecture: zeyraglow-com"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: zeyraglow-com

## Overview & Design Identity
- **Target**: `zeyraglow-com` (**Zeyra Glow · Natural Body Care Products in the UAE**)
- **Production URL**: [https://zeyraglow.com/](https://zeyraglow.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×4968px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#375efb` accent)
- **Summary**: Discover natural body care products by Zeyra Glow, made with comfortable, skin-friendly ingredients for simple everyday care. Shop online...
- **Total Clean CSS Variables Extracted**: `108` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `TikTok Sans`
- **Body Font Stack**: `Outfit`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 40px`, `line-height: 1.08`, `font-weight: 500`); CSS variables `--page-title-display: block`, `--display: flex`; rule `)h1` (`font-size: 2.5rem`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 20px`, `line-height: 19.2px`, `font-weight: 500`, `letter-spacing: 0.02px`); rule `)h2` (`font-size: 2rem`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`font-size: 1rem`, `line-height: 1.5`, `font-weight: 400`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `small` (`font-size: 15px`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `body` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f2f2f2` | `var(--zg-grey-bg)` in `:root` |
| **Interactive Accent / Highlight** | `#375efb` | `.elementor .e-button-base { background-color: #375efb }` |
| **Secondary / Muted Copy** | `#050505` | live computed `main` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#cccccc` | `pre { border: #cccccc }` |
| **Variable Token (`--woocommerce`)** | `#720eec` | `var(--woocommerce)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--woocommerce` | `#720eec` | Color / Atmospheric Token |
| `--direction-multiplier` | `1` | Design System Custom Token |
| `--page-title-display` | `block` | Design System Custom Token |
| `--zg-full-100` | `100%` | Dimension / Scale Token |
| `--zg-site-max-w` | `1680px` | Layout / Spatial Grid Token |
| `--zg-pad-wide-and-desktop` | `clamp(20px, 0.3811vw + 16.098px, 32px)` | Layout / Spatial Grid Token |
| `--zg-pad-tablet-to-mob` | `clamp(20px, 3.1746vw + 7.619px, 32px)` | Layout / Spatial Grid Token |
| `--zg-full-h` | `100dvh` | Dimension / Scale Token |
| `--za-font-fam` | `TikTok Sans` | Typography / Scale Token |
| `--zg-h-desk-to-tab` | `clamp(20px, 1.9817vw - 0.2927px, 33px)` | Dimension / Scale Token |
| `--zg-h-tab-to-mob` | `28px` | Dimension / Scale Token |
| `--zg-b-desk-to-tab` | `clamp(0.625rem, 0.3612rem + 0.5488vw, 0.9375rem)` | Dimension / Scale Token |
| `--zg-b-tab-to-mob` | `14px` | Dimension / Scale Token |
| `--zg-white` | `#ffffff` | Canvas / Surface Token |
| `--zg-transparent` | `#00000000` | Color / Atmospheric Token |
| `--zg-black` | `#000000` | Canvas / Surface Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.elementor> — `zeyraglow-com`)**:
   - Landmark `<header class="elementor elementor-1083">` (`424x67px`) hosting `Zeyra Glow · Natural Body Care Produ` navigation (`Our story · Shop`), DOM attributes (`data-elementor-device-mode="desktop"`, `data-elementor-type="header"`, `data-elementor-id="1083"`, `data-elementor-post-type="elementor_library"`), and stylesheet rule `.woocommerce form .form-row { padding:3px;margin:0 0 6px }`.
2. **Hero Stage & Focal Lead (<section.products> — `Body care you'll actually keep usi`)**:
   - Landmark `<section class="products">` presenting display lead `Body care you'll actually keep using` and copy excerpt *"Taxes, shipping and promos are calculated at checkout."* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<article.p-card> — `Glow Nila Body Cream`)**:
   - Landmark `<article class="p-card">` rendering section `Glow Nila Body Cream` with copy *"Soft daily moisture, with argan"*, asset references (`fonts.googleapis.com`, `embed`, `woocommerce-layout.css`, `woocommerce-smallscreen.css`), and grid rule `.woocommerce form .form-row label { line-height:2 }`.
4. **Interactive Detail & Feature Matrix (<article.p-card:nth(2)> — `Glow Nila Body Scrub`)**:
   - Landmark `<article class="p-card">` framing `Glow Nila Body Scrub` and `Glow Nila Powder` (*"A rinse-off body scrub with argan, for uneven-feeling"*) with `#f2f2f2` surface cards, `#375efb` accents, and `.woocommerce form .form-row label... { display:inline }`.
5. **Colophon & Global Directory Footer (<footer.footer> — `https://zeyraglow.com/`)**:
   - Landmark `<footer class="footer zg-home-official-footer">` anchoring `Zeyra Glow · Natural Body Care P` footer links (`Our story · Shop`), copy *"A traditional beauty powder with Moroccan roots"*, and `#cccccc` structural dividers.
