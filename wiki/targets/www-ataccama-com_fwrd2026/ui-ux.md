---
title: "UI & UX Architecture: www-ataccama-com_fwrd2026"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-ataccama-com_fwrd2026

## Overview & Design Identity
- **Target**: `www-ataccama-com_fwrd2026` (**Ataccama FWRD 2026: Press play on what's next in data trust · Ataccama**)
- **Production URL**: [https://www.ataccama.com/fwrd2026](https://www.ataccama.com/fwrd2026)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×4968px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#ffffff` / `#f31c9c`)
- **Summary**: Rewind through the shifts in data quality, agentic data management, and governed context that shaped trusted AI in 2026, then fast-forwar...
- **Total Clean CSS Variables Extracted**: `24` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Poppins`
- **Body Font Stack**: `Poppins`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 56px`, `line-height: 67.2px`, `font-weight: 600`); rule `.h1` (`font-size: clamp(2.75rem,2.4vw + 1.58rem...`, `line-height: 1.2`, `font-weight: 400`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 44px`, `line-height: 52.8px`, `font-weight: 600`); rule `.h2` (`font-size: clamp(1.75rem,1.6vw + .97rem,...`, `line-height: 1.2`, `font-weight: 400`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)p` (`font-size: 16px`, `line-height: 1.6`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `small` (`font-weight: normal`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Interactive Accent / Highlight** | `#f31c9c` | `.tabs-menu-rectangle-h-40.tabs-... { color: #f31c9c }` |
| **Secondary / Muted Copy** | `#665d81` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#1a0c42` | `var(--btn-hover-border)` in `:root` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |
| **Variable Token (`--vbox-title-background`)** | `#101010` | `var(--vbox-title-background)` in `:root` |
| **Variable Token (`--sk-color`)** | `#333333` | `var(--sk-color)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--vbox-tools-color` | `#fff` | Brand / Palette Token |
| `--vbox-title-background` | `#101010` | Canvas / Surface Token |
| `--vbox-title-width` | `"auto"` | Layout / Spatial Grid Token |
| `--vbox-title-radius` | `0` | Elevation / Border Token |
| `--vbox-share-background` | `#101010` | Canvas / Surface Token |
| `--vbox-share-width` | `"auto"` | Layout / Spatial Grid Token |
| `--vbox-share-radius` | `0` | Elevation / Border Token |
| `--vbox-padding` | `0` | Layout / Spatial Grid Token |
| `--vbox-max-width` | `100%` | Layout / Spatial Grid Token |
| `--vb-aspect-ratio` | `100%` | Dimension / Scale Token |
| `--sk-size` | `40px` | Layout / Spatial Grid Token |
| `--sk-color` | `#333` | Brand / Palette Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.position-relative> — `www-ataccama-com_fwrd2026`)**:
   - Landmark `<header class="position-relative pt-md-96">` (`1440x96px`) hosting `Ataccama FWRD 2026: Press play on wh` navigation (`Register now`), DOM attributes (`data-lottie-intro-src="/dist/images/other/an..."`, `data-lottie-loop-src="/dist/images/other/an..."`, `data-lottie-intro-src="/dist/images/other/an..."`, `data-lottie-loop-src="/dist/images/other/an..."`), and stylesheet rule `.a0-footer { display: none; }`.
2. **Hero Stage & Focal Lead (<section.py-56> — `Press play on what’s next in data `)**:
   - Landmark `<section class="py-56 py-sm-120">` presenting display lead `Press play on what’s next in data trust` and copy excerpt *"Get an inside look at how data and AI strategies are evolving fro"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.pb-56> — `Hear from the leaders moving data `)**:
   - Landmark `<section class="pb-56 pb-sm-120">` rendering section `Hear from the leaders moving data and AI FWRD` with copy *"NOV 5 · 10 AM ET · VIRTUAL"*, asset references (`main-qGdQcxOC.css`, `cdnjs.cloudflare.com`, `feed`, `embed`), and grid rule `wp-login-form-wrapper { display: none; }`.
4. **Interactive Detail & Feature Matrix (<section.bg-navy> — `Camilla Björkqvist`)**:
   - Landmark `<section class="bg-navy py-56">` framing `Camilla Björkqvist` and `Chantale Boulanger` (*"Join hundreds of data leaders at our biggest event of the year. L"*) with `#dddddd` surface cards, `#f31c9c` accents, and `.a0-message small { font-weight: normal; cursor: pointer; }`.
5. **Colophon & Global Directory Footer (<footer.page-id-13449> — `https://www.ataccama.com/fwrd2026`)**:
   - Landmark `<footer class="page-id-13449">` anchoring `Ataccama FWRD 2026: Press play o` footer links (`Register now`), copy *"You're joining speakers and attendees from:"*, and `#1a0c42` structural dividers.
