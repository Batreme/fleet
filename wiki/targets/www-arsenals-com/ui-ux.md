---
title: "UI & UX Architecture: www-arsenals-com"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier2_webgl
http_status: 200
---

# UI & UX Architecture: www-arsenals-com

## Overview & Design Identity
- **Target**: `www-arsenals-com` (**Arsenals · Liberty is built**)
- **Production URL**: [http://www.arsenals.com](http://www.arsenals.com)
- **Final Redirected URL**: [https://arsenals.com/](https://arsenals.com/)
- **Capture Provenance**: `capture: live` (`tier2_webgl`, HTTP `200`, Desktop `1280×828px`, Mobile `390×1744px`)
- **Visual Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#061a2b` / `#f0ebde`)
- **Summary**: Liberty is built. Arsenals builds a new maritime arsenal: autonomous, attritable, massed. The Harpoon is our first asset.
- **Total Clean CSS Variables Extracted**: `14` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Battling`
- **Body Font Stack**: `Battling Loader`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 32px`, `line-height: normal`, `font-weight: 700`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 24px`, `line-height: normal`, `font-weight: 700`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`font-size: 44px`, `line-height: 54px`, `letter-spacing: 0`, `font-weight: 400`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 500`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#061a2b` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `body` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#1a2c3c` | calibrated elevated surface step over live computed `body` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#f0ebde` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#f0ebde` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#273844` | `#menu.menu-m .menu-box { border: #273844 }` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--lightningcss-dark` | `initial` | Canvas / Surface Token |
| `--bg` | `#061a2b` | Canvas / Surface Token |
| `--cream` | `#f0ebde` | Color / Atmospheric Token |
| `--hv-ease` | `cubic-bezier(.65, 0, .35, 1)` | Motion / Easing Token |
| `--hv-time` | `.5s` | Motion / Timing Token |
| `--in` | `80px` | Dimension / Scale Token |
| `--lead` | `108px` | Dimension / Scale Token |
| `--edge` | `9px` | Dimension / Scale Token |
| `--edge-x` | `0px` | Dimension / Scale Token |
| `--edge-top` | `0px` | Dimension / Scale Token |
| `--sw` | `1` | Design System Custom Token |
| `--period` | `1.8s` | Motion / Timing Token |
| `--lo` | `0.2` | Design System Custom Token |
| `--hi` | `0.95` | Design System Custom Token |
| `--www-arsenals-com-bg` | `#061a2b` | Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) |
| `--www-arsenals-com-ink` | `#ffffff` | Primary Typography Ink (computed-derived) |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<nav.el> — `www-arsenals-com`)**:
   - Landmark `<nav class="el">` (`1920x1080px`) hosting `Arsenals · Liberty is built` navigation (`Careers Careers · LinkedIn LinkedIn`), DOM attributes (`data-layout="width"`, `data-hover-style="none"`, `data-btn="frame"`, `data-el="bg-dim"`), and stylesheet rule `body { overflow-x:hidden }`.
2. **Hero Stage & Focal Lead (<main.glints> — `Arsenals`)**:
   - Landmark `<main class="glints">` presenting display lead `Arsenals` and copy excerpt *"Liberty is not granted. Not given. It must be built. And today it"* over `#061a2b` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<main.frame> — `Liberty is not granted. Not given.`)**:
   - Landmark `<main class="frame">` rendering section `Liberty is not granted. Not given. It must be bu` with copy *"Contact Us Contact Us"*, asset references (`site.webmanifest`, `BattlingTrial-Medium.otf`, `ClearfaceStd-Regular.otf`, `index-LoZjFEfY.css`), and grid rule `.frame { transform-origin:0 0;width:1920px;height:1080px;display:block;position:a... }`.
4. **Interactive Detail & Feature Matrix (<main.el> — `Contact Us Contact Us`)**:
   - Landmark `<main class="el">` framing `Contact Us Contact Us` and `Contact Us for more information Contact Us for m` (*"Contact Us for more information Contact Us for more information"*) with `#1a2c3c` surface cards, `#f0ebde` accents, and `dim { background:0003;position:absolute;inset:0 }`.
5. **Colophon & Global Directory Footer (<footer.has-glint> — `http://www.arsenals.com`)**:
   - Landmark `<footer class="has-glint">` anchoring `Arsenals · Liberty is built` footer links (`Careers Careers · LinkedIn LinkedIn`), copy *"Contact Us for more information"*, and `#273844` structural dividers.
