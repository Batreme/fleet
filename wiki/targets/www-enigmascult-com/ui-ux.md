---
title: "UI & UX Architecture: www-enigmascult-com"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-enigmascult-com

## Overview & Design Identity
- **Target**: `www-enigmascult-com` (**Enigma – Sneaker Auctions, Mystery Boxes & Reborn Customs**)
- **Production URL**: [https://www.enigmascult.com/](https://www.enigmascult.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#0a0a0a` / `#1b8ceb`)
- **Summary**: Enigma is the cult of authenticated streetwear: live sneaker auctions, style-coded mystery boxes and Reborn customs. Decode your style. J...
- **Total Clean CSS Variables Extracted**: `74` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Editorial Today`
- **Body Font Stack**: `Helvena`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 75px`, `line-height: 81px`, `font-weight: 200`, `letter-spacing: -3px`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 90px`, `line-height: 82.8px`, `font-weight: 200`); rule `h2` (`font-size: var(--wp--preset--font-size--...`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: clamp(14px,.8854166667vw,17px)`, `line-height: 1.4`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); CSS variables `--wpforms-field-size-sublabel-spacing: 5px`, `--wpforms-label-size-font-size: 16px`, `--wpforms-label-size-line-height: 19px`; rule `small` (`font-size: clamp(11px,.6770833333vw,13px)`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#0a0a0a` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#f9f9f9` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#000000` | live computed `section` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#1b8ceb` | `.rfc-btn.rfc-accept-all { background: #1b8ceb }` |
| **Secondary / Muted Copy** | `#ffffff` | `var(--rfc-text)` in `:root` |
| **Structural Hairline Border** | `#066aab` | `var(--wpforms-button-border-color)` in `:root` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |
| **Variable Token (`--wp-editor-canvas-background`)** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Variable Token (`--woocommerce`)** | `#720eec` | `var(--woocommerce)` in `:root` |
| **Variable Token (`--rfc-bg`)** | `#111111` | `var(--rfc-bg)` in `:root` |
| **Variable Token (`--rfc-acc-bg`)** | `#1cce31` | `var(--rfc-acc-bg)` in `:root` |
| **Variable Token (`--rfc-rej-bg`)** | `#d11a1a` | `var(--rfc-rej-bg)` in `:root` |
| **Variable Token (`--rfc-cus-bg`)** | `#2b2b2b` | `var(--rfc-cus-bg)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--woocommerce` | `#720eec` | Color / Atmospheric Token |
| `--container` | `1200px` | Layout / Spatial Grid Token |
| `--gutter` | `clamp(1.25rem,4vw,2.5rem)` | Layout / Spatial Grid Token |
| `--radius-pill` | `999px` | Elevation / Border Token |
| `--rfc-bg` | `#111111` | Canvas / Surface Token |
| `--rfc-text` | `#ffffff` | Typography Ink Token |
| `--rfc-acc-bg` | `#1cce31` | Canvas / Surface Token |
| `--rfc-acc-text` | `#0a0a0a` | Typography Ink Token |
| `--rfc-rej-bg` | `#d11a1a` | Canvas / Surface Token |
| `--rfc-rej-text` | `#ffffff` | Typography Ink Token |
| `--rfc-cus-bg` | `#2b2b2b` | Canvas / Surface Token |
| `--rfc-cus-text` | `#ffffff` | Typography Ink Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.wp-block-template-part> — `www-enigmascult-com`)**:
   - Landmark `<header class="wp-block-template-part">` (`1440x0px`) hosting `Enigma – Sneaker Auctions, Mystery B` navigation (`My Account · Cart · Wishlist`), DOM attributes (`data-logo-3d`, `data-3d-fit="0.535"`, `data-model="https://www.enigmascu..."`, `data-sound-toggle`), and stylesheet rule `.clear { clear:both }`.
2. **Hero Stage & Focal Lead (<section.block-hero> — `DECODE YOUR STYLE`)**:
   - Landmark `<section class="block-hero alignfull">` presenting display lead `DECODE YOUR STYLE` and copy excerpt *"CREATED FROM STUNNERS, FOR STUNNERS."* over `#0a0a0a` canvas and `#f9f9f9` ink.
3. **Primary Showcase & Content Grid (<section.manifesto> — `Decode Your Style`)**:
   - Landmark `<section class="manifesto alignfull">` rendering section `Decode Your Style` with copy *"Created from stunners, for stunners."*, asset references (`embed`, `woocommerce-blocktheme.css`, `style-index.css`, `woocommerce-layout.css`), and grid rule `.woocommerce div.product::after { content:"";display:block;clear:both }`.
4. **Interactive Detail & Feature Matrix (<section.mystery-box> — `Mini Manifesto`)**:
   - Landmark `<section class="mystery-box alignfull">` framing `Mini Manifesto` and `Honor the Grind` (*"This isn’t fashion — it’s initiation. “we don’t revive fashion. w"*) with `#000000` surface cards, `#1b8ceb` accents, and `.woocommerce div.product .related... { margin-top:5em }`.
5. **Colophon & Global Directory Footer (<footer.wp-block-template-part> — `https://www.enigmascult.com/`)**:
   - Landmark `<footer class="wp-block-template-part">` anchoring `Enigma – Sneaker Auctions, Myste` footer links (`My Account · Cart · Wishlist`), copy *"Enigma is a fashion cult that guards the flame of true hype."*, and `#066aab` structural dividers.
