---
title: "UI & UX Architecture: structureengineering-com-au"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: structureengineering-com-au

## Overview & Design Identity
- **Target**: `structureengineering-com-au` (**Structure Consulting Engineers · Structural Engineering Sydney**)
- **Production URL**: [https://structureengineering.com.au/](https://structureengineering.com.au/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#f5f5f5` canvas, `#000000` ink, `#444444` accent)
- **Summary**: Specialists in structural engineering in Sydney, we work across a range of industries from residential to commercial, remedial, governmen...
- **Total Clean CSS Variables Extracted**: `5` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `SequelSans`
- **Body Font Stack**: `SequelSans`
- **Monospace / Technical Font Stack**: `PPFraktionMono`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 81.6px`, `line-height: 81.6px`, `font-weight: 400`); rule `h1` (`font-size: 2em`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 81.6px`, `line-height: 81.6px`, `font-weight: 400`); rule `.h2` (`font-size: 3.7em`, `line-height: 1`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 20.8px`, `font-weight: 400`); rule `p` (`font-size: 0.8em`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 20.8px`, `font-weight: 400`); rule `small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f5f5f5` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `main` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffffff` | `.background-color-white { background-color: white }` (`#ffffff`) |
| **Interactive Accent / Highlight** | `#444444` | `.nf-form-wrap .ql-toolbar button { color: #444444 }` |
| **Secondary / Muted Copy** | `#777777` | `.nf-form-wrap .dropdown-menu>.d... { color: #777777 }` |
| **Structural Hairline Border** | `#c6c6c6` | `.preloader-animation { border: #c6c6c6 }` |
| **Variable Token (`--color-gold`)** | `#b9b36d` | `var(--color-gold)` in `:root` |
| **Variable Token (`--color-grey`)** | `#bebebe` | `var(--color-grey)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--color-black` | `#000` | Canvas / Surface Token |
| `--color-white` | `#ffffff` | Canvas / Surface Token |
| `--color-gold` | `#B9B36D` | Brand / Palette Token |
| `--color-background-grey` | `#F5F5F5` | Canvas / Surface Token |
| `--color-grey` | `#BEBEBE` | Brand / Palette Token |
| `--structureenginee-bg` | `#f5f5f5` | Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) |
| `--structureenginee-ink` | `#000000` | Primary Typography Ink (computed-derived) |
| `--structureenginee-surface` | `#ffffff` | Surface Substrate (computed-derived) |
| `--structureenginee-accent` | `#444444` | Interactive Accent (computed-derived) |
| `--structureenginee-muted` | `#777777` | Secondary Ink (computed-derived) |
| `--structureenginee-border` | `#c6c6c6` | Structural Border (computed-derived) |
| `--structureenginee-container` | `1440px` | Container Bound (computed-derived) |
| `--structureenginee-gap` | `12px` | Grid Gutter (computed-derived) |
| `--structureenginee-pad` | `0.5rem` | Lateral Padding (computed-derived) |
| `--structureenginee-ease` | `cubic-bezier(0.015,0.791,0.757,1.024)` | Primary Easing Function |
| `--structureenginee-radius` | `1.04px` | Corner Radius (computed-derived) |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<nav.top-nav> — `structureengineering-com-au`)**:
   - Landmark `<nav class="top-nav font-PPFraktionMono">` (`878x93px`) hosting `Structure Consulting Engineers · Str` navigation (`About · Company · Careers · People · Sectors`), DOM attributes (`data-section-background-color="background-color-black"`, `data-rocket-lazyload="fitvidscompatible"`, `data-lazy-src="https://www.googletag..."`, `data-rocket-lazy-bg-0faf19bb-7e7d-4f63-a479-6061864716a9="excluded"`), and stylesheet rule `html { scrollbar-gutter: stable; }`.
2. **Hero Stage & Focal Lead (<section.section> — `A different approach to traditiona`)**:
   - Landmark `<section class="section section-intro">` presenting display lead `A different approach to traditional structural en...` and copy excerpt *"Residential Northbridge House II"* over `#f5f5f5` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.section-spread> — `Northbridge House II`)**:
   - Landmark `<section class="section section-spread">` rendering section `Northbridge House II` with copy *"Residential Castlecrag House"*, asset references (`www.googletagmanager.com`, `SequelSans-Medium.woff2`, `PPFraktionMono-Regular.woff2`, `s.svg`), and grid rule `figure { border: none; padding: 0; display: inline-block; margin: 1em 0; }`.
4. **Interactive Detail & Feature Matrix (<section.section-4> — `Castlecrag House`)**:
   - Landmark `<section class="section section-spread">` framing `Castlecrag House` and `Marrickville House` (*"Residential Marrickville House"*) with `#ffffff` surface cards, `#444444` accents, and `img { pointer-events: none; }`.
5. **Colophon & Global Directory Footer (<footer.preloadergone> — `https://structureengineering.com.au/`)**:
   - Landmark `<footer class="preloadergone">` anchoring `Structure Consulting Engineers ·` footer links (`About · Company · Careers · People · Sectors`), copy *"Through thoughtful design, clear communication and lateral t"*, and `#c6c6c6` structural dividers.
