---
title: "UI & UX Architecture: bluntumbrellas-com"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: bluntumbrellas-com

## Overview & Design Identity
- **Target**: `bluntumbrellas-com` (**BLUNT Umbrellas · Built to Resist Every Weather**)
- **Production URL**: [https://bluntumbrellas.com](https://bluntumbrellas.com)
- **Final Redirected URL**: [https://bluntumbrellas.eu/](https://bluntumbrellas.eu/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#f1f1f1` canvas, `#000000` ink, `#1990c6` accent)
- **Summary**: Discover Blunt Umbrellas: premium stormproof umbrellas designed to withstand extreme weather. Innovative design, superior durability, and...
- **Total Clean CSS Variables Extracted**: `1037` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Poppins`
- **Body Font Stack**: `Poppins`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 28px`, `line-height: 46.2px`, `font-weight: 700`); CSS variables `--loyalty-shimmer-display: none`, `--x-shell-disclosure-display: block`, `--x-shell-order-summary-display: none`; rule `)h1` (`font-size: 2em`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 28px`, `line-height: 39.2px`, `font-weight: 400`, `letter-spacing: 2.8px`); CSS variables `--loyalty-banner-subtitle-size: 14px`; rule `.h2` (`font-size: 95px`, `line-height: .95em`, `font-weight: 600`)
- **Body Copy**: live computed `body` (`font-size: 14px`, `line-height: 23.1px`, `font-weight: 400`); CSS variables `--text-base: 0.875rem`, `--paragraph-font-size: 16px`, `--paragraph-font-weight: 400`; rule `)body` (`font-weight: 500`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 14px`, `line-height: 23.1px`, `font-weight: 400`); CSS variables `--heading-letter-spacing: 0.1em`, `--text-letter-spacing: 0.0em`, `--button-letter-spacing: 0.18em`; rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f1f1f1` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffffff` | `var(--bundle-component-background)` in `:root` |
| **Interactive Accent / Highlight** | `#1990c6` | `.shopify-payment-button__button... { background-color: #1990c6 }` |
| **Secondary / Muted Copy** | `#606775` | `var(--cs-secondary-text)` in `:root` |
| **Structural Hairline Border** | `#cccccc` | `var(--bundle-option-border-color)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--container-max-width` | `100%` | Layout / Spatial Grid Token |
| `--container-xxs-max-width` | `27.5rem` | Layout / Spatial Grid Token |
| `--container-xs-max-width` | `42.5rem` | Layout / Spatial Grid Token |
| `--container-sm-max-width` | `61.25rem` | Layout / Spatial Grid Token |
| `--container-md-max-width` | `71.875rem` | Layout / Spatial Grid Token |
| `--container-lg-max-width` | `78.75rem` | Layout / Spatial Grid Token |
| `--container-xl-max-width` | `85rem` | Layout / Spatial Grid Token |
| `--container-gutter` | `1.25rem` | Layout / Spatial Grid Token |
| `--section-vertical-spacing` | `2.5rem` | Layout / Spatial Grid Token |
| `--section-vertical-spacing-tight` | `2.5rem` | Layout / Spatial Grid Token |
| `--section-stack-gap` | `2.25rem` | Layout / Spatial Grid Token |
| `--section-stack-gap-tight` | `2.25rem` | Layout / Spatial Grid Token |
| `--form-gap` | `1.25rem` | Layout / Spatial Grid Token |
| `--fieldset-gap` | `1rem` | Layout / Spatial Grid Token |
| `--form-control-gap` | `0.625rem` | Layout / Spatial Grid Token |
| `--checkbox-control-gap` | `0.75rem` | Layout / Spatial Grid Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.features--button-transition> — `bluntumbrellas-com`)**:
   - Landmark `<header class="features--button-transition">` (`1440x75px`) hosting `BLUNT Umbrellas · Built to Resist Ev` navigation (`Regular Models · Limited Editions · UV Umbrellas · All Umbrellas · Our Design`), DOM attributes (`data-follow-link="/pages/all-collections"`, `data-title="Shop"`, `data-title="Our Design"`, `data-follow-link="/pages/about"`), and stylesheet rule `html { line-height:1.15;-webkit-text-size-adjust:100% }`.
2. **Hero Stage & Focal Lead (<section.shopify-section> — `BLUNT Umbrellas EU`)**:
   - Landmark `<section class="shopify-section shopify-section--neo-hero">` presenting display lead `BLUNT Umbrellas EU` and copy excerpt *"Our smallest and lightest yet. Folds to just 26 cm and slips into"* over `#f1f1f1` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.shopify-section--scrolling-content> — `What others say about Blunt`)**:
   - Landmark `<section class="shopify-section shopify-section--scrolling-content">` rendering section `What others say about Blunt` with copy *"Your trusted sidekick. Compact, collapsible and convenient for li"*, asset references (`fonts.shopifycdn.com`, `poppins_n4.0ba78fa5af9b0e1a374041...`, `shop.app`, `accelerated-checkout-backwards-co...`), and grid rule `main { display:block }`.
4. **Interactive Detail & Feature Matrix (<section.shopify-section:nth(2)> — `Your trusted sidekick. Compact, co`)**:
   - Landmark `<section class="shopify-section">` framing `Your trusted sidekick. Compact, collapsible and ` and `The original full length umbrella, inspired by t` (*"The original full length umbrella, inspired by tradition and desi"*) with `#ffffff` surface cards, `#1990c6` accents, and `pre { font-family:monospace,monospace;font-size:1em }`.
5. **Colophon & Global Directory Footer (<footer.shopify-pc__banner__dialog> — `https://bluntumbrellas.com`)**:
   - Landmark `<footer class="shopify-pc__banner__dialog">` anchoring `BLUNT Umbrellas · Built to Resis` footer links (`Regular Models · Limited Editions · UV Umbrellas · All Umbrellas · Our Design`), copy *"In the business of keeping you dry with relentless performan"*, and `#cccccc` structural dividers.
