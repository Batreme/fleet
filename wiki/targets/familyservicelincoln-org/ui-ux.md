---
title: "UI & UX Architecture: familyservicelincoln-org"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: familyservicelincoln-org

## Overview & Design Identity
- **Target**: `familyservicelincoln-org` (**Family Service Lincoln: Everyone Deserves the Chance to Thrive**)
- **Production URL**: [https://familyservicelincoln.org](https://familyservicelincoln.org)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×4968px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#044ad3` accent)
- **Summary**: For over 135 years, we have adapted to meet the needs of families, serving as Lincoln's first charitable organization.
- **Total Clean CSS Variables Extracted**: `767` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Google Sans`
- **Body Font Stack**: `Google Sans`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 72px`, `line-height: 72px`, `font-weight: 700`, `letter-spacing: -1.8px`); CSS variables `--gf-field-pwd-str-ind-display: inline-block`, `--gf-local-display: block`; rule `)h1` (`font-size: 2.25rem`, `line-height: 2.5rem`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 70px`, `line-height: 81.9px`, `font-weight: 400`, `letter-spacing: -1.4px`); rule `)h2` (`font-size: 1.875rem`, `line-height: 2.25rem`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`line-height: inherit`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); CSS variables `--gf-label-width: 30%`, `--gf-label-req-gap: 6px`, `--gf-label-space-primary: 8px`; rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Interactive Accent / Highlight** | `#044ad3` | `var(--gf-color-primary-darker)` in `:root` |
| **Secondary / Muted Copy** | `#112337` | `var(--gf-color-secondary-contrast)` in `:root` |
| **Structural Hairline Border** | `#6b7280` | `textarea { border-color: #6b7280 }` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |
| **Variable Token (`--gform-theme-color-primary`)** | `#013056` | `var(--gform-theme-color-primary)` in `:root` |
| **Variable Token (`--gform-theme-color-primary-darker`)** | `#002843` | `var(--gform-theme-color-primary-darker)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--header-height` | `88px` | Layout / Spatial Grid Token |
| `--admin-bar-height` | `32px` | Layout / Spatial Grid Token |
| `--gform-theme-control-shadow` | `none` | Brand / Palette Token |
| `--gform-theme-control-size` | `auto` | Brand / Palette Token |
| `--gform-theme-control-checked-shadow` | `none` | Brand / Palette Token |
| `--gform-theme-control-checkbox-checked-shadow` | `none` | Brand / Palette Token |
| `--gform-theme-control-radio-checked-shadow` | `none` | Brand / Palette Token |
| `--gform-theme-control-checked-icon` | `none` | Brand / Palette Token |
| `--gform-theme-control-checkbox-checked-icon` | `none` | Brand / Palette Token |
| `--gform-theme-control-radio-checked-icon` | `none` | Brand / Palette Token |
| `--gform-theme-color-primary` | `#013056` | Brand / Palette Token |
| `--gform-theme-color-primary-darker` | `#002843` | Canvas / Surface Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.fsl-js> — `familyservicelincoln-org`)**:
   - Landmark `<header class="fsl-js">` (`1440x100px`) hosting `Family Service Lincoln: Everyone Des` navigation (`Learn more · About Us · Leadership Team · Annual Report · Strategic Plan`), DOM attributes (`data-dropdown-panel`, `data-lang="en"`, `data-lang="es"`, `data-lang="ku"`), and stylesheet rule `body { margin:0;line-height:inherit }`.
2. **Hero Stage & Focal Lead (<div.left-0> — `Everyone Deserves the Chance to Th`)**:
   - Landmark `<div class="left-0 right-0">` presenting display lead `Everyone Deserves the Chance to Thrive` and copy excerpt *"Join FSL for Science Saturdays at FiftyOne Commons!"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<div.right-0> — `Join FSL for Science Saturdays at `)**:
   - Landmark `<div class="left-0 right-0">` rendering section `Join FSL for Science Saturdays at FiftyOne Commo` with copy *"Child Care Food Program (CCFP)"*, asset references (`translate.googleapis.com`, `translate-pa.googleapis.com`, `translate.google.com`, `www.gstatic.com`), and grid rule `small { font-size:80% }`.
4. **Interactive Detail & Feature Matrix (<div.top-full> — `Child Care Food Program (CCFP)`)**:
   - Landmark `<div class="left-0 right-0">` framing `Child Care Food Program (CCFP)` and `Housing & Support Services` (*"Housing & Support Services"*) with `#dddddd` surface cards, `#044ad3` accents, and `sub { bottom:-.25em }`.
5. **Colophon & Global Directory Footer (<footer.text-white> — `https://familyservicelincoln.org`)**:
   - Landmark `<footer class="text-white">` anchoring `Family Service Lincoln: Everyone` footer links (`Learn more · About Us · Leadership Team · Annual Report · Strategic Plan`), copy *"Women, Infants, and Children (WIC)"*, and `#6b7280` structural dividers.
