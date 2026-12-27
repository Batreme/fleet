---
title: "UI & UX Architecture: becore-se"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: becore-se

## Overview & Design Identity
- **Target**: `becore-se` (**Becore**)
- **Production URL**: [https://becore.se/](https://becore.se/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#fc3d54` accent)
- **Summary**: Experience the latest in activewear from our new Becore collection
- **Total Clean CSS Variables Extracted**: `241` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Inter`
- **Body Font Stack**: `Cabin`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 28.8925px`, `line-height: 37.5602px`, `font-weight: 400`, `letter-spacing: 0.288925px`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 28.8925px`, `line-height: 37.5602px`, `font-weight: 400`, `letter-spacing: 0.288925px`); rule `h2` (`font-size: 120%`, `font-weight: bold`)
- **Body Copy**: live computed `body` (`font-size: 14px`, `line-height: 19.6px`, `font-weight: 400`, `letter-spacing: -0.14px`); CSS variables `--text-base: 0.875rem`, `--drawer-body-padding-block: min(2rem, var(--container-gutter))`, `--drawer-body-padding-inline: min(2rem, var(--container-gutter))`; rule `)body` (`letter-spacing: var(--text-letter-spa...`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 14px`, `line-height: 19.6px`, `font-weight: 400`, `letter-spacing: -0.14px`); CSS variables `--subheading-letter-spacing: -0.01em`, `--heading-letter-spacing: 0.01em`, `--text-letter-spacing: -0.01em`

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `section` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `main` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f8f9fa` | `.badge-light { background-color: #f8f9fa }` |
| **Interactive Accent / Highlight** | `#fc3d54` | `.launcher-badge { background: #fc3d54 }` |
| **Secondary / Muted Copy** | `#808080` | live computed `hr` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#d3d3d3` | `div.healcode .ui-widget-header... { border: #d3d3d3 }` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--container-max-width` | `100%` | Layout / Spatial Grid Token |
| `--container-gutter` | `1.25rem` | Layout / Spatial Grid Token |
| `--section-vertical-spacing` | `2rem` | Layout / Spatial Grid Token |
| `--section-stack-row-gap` | `1.5rem` | Layout / Spatial Grid Token |
| `--form-gap` | `1rem` | Layout / Spatial Grid Token |
| `--fieldset-gap` | `0.5rem` | Layout / Spatial Grid Token |
| `--form-control-gap` | `0.5rem` | Layout / Spatial Grid Token |
| `--checkbox-control-gap` | `0.75rem` | Layout / Spatial Grid Token |
| `--input-padding-block` | `0.65rem` | Layout / Spatial Grid Token |
| `--input-padding-inline` | `1rem` | Layout / Spatial Grid Token |
| `--checkbox-size` | `0.875rem` | Layout / Spatial Grid Token |
| `--product-list-column-gap` | `0.125rem` | Layout / Spatial Grid Token |
| `--product-list-row-gap` | `1.5rem` | Layout / Spatial Grid Token |
| `--transform-logical-flip` | `1` | Design System Custom Token |
| `--transform-origin-start` | `left` | Design System Custom Token |
| `--transform-origin-end` | `right` | Design System Custom Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.hydrated> — `becore-se`)**:
   - Landmark `<header class="hydrated">` (`1440x48px`) hosting `Becore` navigation (`Book Class · Studio · Join · Membership & credits · Gift card`), DOM attributes (`data-open-on-hover`, `data-version="0.2"`, `data-site-id="28366"`, `data-mb-site-id="215313"`), and stylesheet rule `hr.horizontal-separator { border-width:0 0 0 1px;width:1px;height:100% }`.
2. **Hero Stage & Focal Lead (<section.shopify-section> — `Welcome to Becore`)**:
   - Landmark `<section class="shopify-section shopify-section--slideshow">` presenting display lead `Welcome to Becore` and copy excerpt *"Becore is a Swedish boutique fitness and wellness brand, bringing"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.shopify-section--vg-media-tabs> — `Move with us`)**:
   - Landmark `<section class="shopify-section shopify-section--vg-media-tabs">` rendering section `Move with us` with copy *"Five studios across Stockholm, open seven days a week from early "*, asset references (`jquery-ui.widget-4c33033ce9288251...`, `modal-3b3a2c344d12be3bef876e9394a...`, `Becore_symbol_black_mini_52a57060...`, `inter_n4.b2a3f24c19b4de56e8871f60...`), and grid rule `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
4. **Interactive Detail & Feature Matrix (<section.shopify-section:nth(2)> — `Digital studio`)**:
   - Landmark `<section class="shopify-section shopify-section--vg-media-tabs">` framing `Digital studio` and `Frequently asked questions` (*"Becore Signature class"*) with `#f8f9fa` surface cards, `#fc3d54` accents, and `select { white-space:nowrap;text-overflow:ellipsis }`.
5. **Colophon & Global Directory Footer (<footer.shopify-pc__banner__body> — `https://becore.se/`)**:
   - Landmark `<footer class="shopify-pc__banner__body">` anchoring `Becore` footer links (`Book Class · Studio · Join · Membership & credits · Gift card`), copy *"A 50-minute, full-body strength workout on the Becore Reform"*, and `#d3d3d3` structural dividers.
