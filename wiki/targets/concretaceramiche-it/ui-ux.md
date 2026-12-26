---
title: "UI & UX Architecture: concretaceramiche-it"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: concretaceramiche-it

## Overview & Design Identity
- **Target**: `concretaceramiche-it` (**Concreta Ceramiche Artigianali Fatte a Mano**)
- **Production URL**: [https://concretaceramiche.it/](https://concretaceramiche.it/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#2d0d01` canvas, `#c0d2cc` ink, `#e24a4a` accent)
- **Summary**: Ceramiche artigianali uniche, realizzate a mano nei Castelli Romani. Gres, stampa 3D e tradizione familiare in ogni pezzo. Scopri la coll...
- **Total Clean CSS Variables Extracted**: `44` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Elgoc`
- **Body Font Stack**: `Elgoc`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 171.0px`, `line-height: 1.08`, `font-weight: 700`); rule `h1` (`font-size: 25px`, `line-height: 32px`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 40px`, `line-height: 40px`, `font-weight: 400`); rule `h2` (`font-weight: 400`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 16px`, `font-weight: 400`); CSS variables `--cmplz_category_body_font_size: 12px`; rule `)body` (`font-size: 1rem`, `line-height: 1.5`, `font-weight: 400`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 16px`, `font-weight: 400`); rule `small` (`font-size: 15px`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#2d0d01` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#c0d2cc` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#2f2f2f` | `.wc-block-components-notice-ban... { background-color: #2f2f2f }` |
| **Interactive Accent / Highlight** | `#e24a4a` | `.rc-button-red { background: #e24a4a }` |
| **Secondary / Muted Copy** | `#777777` | `.recaptchaJavascriptChallengeQr... { color: #777777 }` |
| **Structural Hairline Border** | `#c0d2cc` | `var(--cmplz_banner_border_color)` in `:root` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |
| **Variable Token (`--wp-editor-canvas-background`)** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Variable Token (`--woocommerce`)** | `#720eec` | `var(--woocommerce)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--drawer-width` | `480px` | Layout / Spatial Grid Token |
| `--neg-drawer-width` | `calc(var(--drawer-width) * -1)` | Layout / Spatial Grid Token |
| `--woocommerce` | `#720eec` | Color / Atmospheric Token |
| `--border-radius` | `10px` | Elevation / Border Token |
| `--border-radius-md` | `20px` | Elevation / Border Token |
| `--padding-top-hero` | `102px` | Layout / Spatial Grid Token |
| `--padding-top-hero-home` | `380px` | Layout / Spatial Grid Token |
| `--cmplz_banner_width` | `526px` | Layout / Spatial Grid Token |
| `--cmplz_banner_background_color` | `#2d0d01` | Canvas / Surface Token |
| `--cmplz_banner_border_color` | `#c0d2cc` | Brand / Palette Token |
| `--cmplz_banner_border_width` | `0px 0px 0px 0px` | Layout / Spatial Grid Token |
| `--cmplz_banner_border_radius` | `12px 12px 12px 12px` | Elevation / Border Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.fixed> — `concretaceramiche-it`)**:
   - Landmark `<header class="fixed">` (`1425x78px`) hosting `Concreta Ceramiche Artigianali Fatte` navigation (`h o m e h o m e · c o r s i c o r s i · S h o p S h o p · EN · Home`), DOM attributes (`data-burst_id="116"`, `data-burst_type="page"`, `data-visible="xl"`, `data-hidden="xl"`), and stylesheet rule `.wc-block-grid__product-price { display:block }`.
2. **Hero Stage & Focal Lead (<section.home> — `ConCreta ceramiche artigianali Rom`)**:
   - Landmark `<section class="home">` presenting display lead `ConCreta ceramiche artigianali Roma` and copy excerpt *"l a b o r a t o r i o l a b o r a t o r i o"* over `#2d0d01` canvas and `#c0d2cc` ink.
3. **Primary Showcase & Content Grid (<section.logo> — `La ceramica artigianale prende for`)**:
   - Landmark `<section class="logo">` rendering section `La ceramica artigianale prende forma tra gesti an...` with copy *"l a b o r a t o r i o"*, asset references (`Elgoc-Bold.woff2`, `Elgoc-Regular.woff2`, `Inter28pt-Medium.woff2`, `Inter28pt-Regular.woff2`), and grid rule `.wc-block-components-notice-banne... { fill:fff;background-color:2f2f2f;border-radius:50%;flex-grow:0;flex-shri... }`.
4. **Interactive Detail & Feature Matrix (<section.page-template> — `Oggetti in ceramica nati dall’inco`)**:
   - Landmark `<section class="page-template">` framing `Oggetti in ceramica nati dall’incontro tra tecnic...` and `Un luogo dove la terra diventa forma e prende vita` (*"c o s a r e a l i z z i a m o c o s a r e a l i z z i a m o"*) with `#2f2f2f` surface cards, `#e24a4a` accents, and `.wc-block-components-validation-e... { align-items:center;display:flex;gap:2px;line-height:1;margin:0;padding:0 }`.
5. **Colophon & Global Directory Footer (<footer.page-template-page-tpl-home> — `https://concretaceramiche.it/`)**:
   - Landmark `<footer class="page-template-page-tpl-home">` anchoring `Concreta Ceramiche Artigianali F` footer links (`h o m e h o m e · c o r s i c o r s i · S h o p S h o p · EN · Home`), copy *"c o s a r e a l i z z i a m o"*, and `#c0d2cc` structural dividers.
