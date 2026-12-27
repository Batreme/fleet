---
title: "UI & UX Architecture: digitalofthings-studio"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: digitalofthings-studio

## Overview & Design Identity
- **Target**: `digitalofthings-studio` (**digital of things · user experience digital studio**)
- **Production URL**: [https://digitalofthings.studio/](https://digitalofthings.studio/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×828px`, Mobile `390×872px`)
- **Visual Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#9ca3af`)
- **Summary**: digital of things is an independent user experience digital studio based in Barcelona. We design and build websites, e-commerce and digit...
- **Total Clean CSS Variables Extracted**: `3` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `CenturyExpandedBT-Roman`
- **Body Font Stack**: `FoundersGrotesk-Medium`
- **Monospace / Technical Font Stack**: `Geist Mono`
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 40px`, `line-height: 1.08`, `font-weight: 400`); rule `.title` (`font-size: 15px`, `line-height: 19px`, `letter-spacing: -.15px`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 15px`, `line-height: 20px`, `font-weight: 400`, `letter-spacing: -0.15px`); rule `h2` (`font-size: 16px`, `line-height: 22px`, `letter-spacing: -.16px`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `p` (`font-size: 15px`, `line-height: 20px`, `letter-spacing: -.15px`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `p` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#212121` | `.navigation-card .tag { background-color: #212121 }` |
| **Interactive Accent / Highlight** | `#9ca3af` | `textarea::-moz-placeholder { color: #9ca3af }` |
| **Secondary / Muted Copy** | `#9ca3af` | `textarea::-moz-placeholder { color: #9ca3af }` |
| **Structural Hairline Border** | `#383838` | calibrated hairline divider step between `#000000` and `#ffffff` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--mask-x` | `50%` | Dimension / Scale Token |
| `--mask-y` | `50%` | Dimension / Scale Token |
| `--mask-radius` | `0px` | Elevation / Border Token |
| `--digitalofthings--bg` | `#000000` | Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) |
| `--digitalofthings--ink` | `#ffffff` | Primary Typography Ink (computed-derived) |
| `--digitalofthings--surface` | `#212121` | Surface Substrate (computed-derived) |
| `--digitalofthings--accent` | `#9ca3af` | Interactive Accent (computed-derived) |
| `--digitalofthings--muted` | `#9ca3af` | Secondary Ink (computed-derived) |
| `--digitalofthings--border` | `#383838` | Structural Border (computed-derived) |
| `--digitalofthings--container` | `1536px` | Container Bound (computed-derived) |
| `--digitalofthings--gap` | `10px` | Grid Gutter (computed-derived) |
| `--digitalofthings--pad` | `2rem` | Lateral Padding (computed-derived) |
| `--digitalofthings--ease` | `cubic-bezier(.4,0,.2,1)` | Primary Easing Function |
| `--digitalofthings--radius` | `9999px` | Corner Radius (computed-derived) |
| `--digitalofthings--fs-base` | `16px` | Observed Font Size Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<nav.js> — `digitalofthings-studio`)**:
   - Landmark `<nav class="js">` (`1440px`) hosting `digital of things · user experience ` navigation (`Projects · Pet Projects · Contact · Easter Eggs · Clients`), DOM attributes (`data-prefix`, `data-home-title="digital of things · u..."`, `data-ga="G-WW56TNJ6LL"`, `data-nosnippet`), and stylesheet rule `.__className_8eaea4 { font-family:Geist,Geist Fallback;font-style:normal }`.
2. **Hero Stage & Focal Lead (<section.has-bar> — `digital of things — user experienc`)**:
   - Landmark `<section class="has-bar">` presenting display lead `digital of things — user experience digital studi...` and copy excerpt *"Explore our projects"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.antialiased> — `Selected projects`)**:
   - Landmark `<section class="antialiased">` rendering section `Selected projects` with copy *"or know more about us"*, asset references (`manifest.webmanifest`, `digitalofthings.studio`, `icon-512.png`, `site.css`), and grid rule `html { scroll-behavior:smooth }`.
4. **Interactive Detail & Feature Matrix (<section.app-container> — `or know more about us`)**:
   - Landmark `<section class="app-container">` framing `or know more about us` and `User experience digital studio` (*"User experience digital studio"*) with `#212121` surface cards, `#9ca3af` accents, and `.seo-content { max-width:720px;margin:0 auto;padding:2rem 1.5rem }`.
5. **Colophon & Global Directory Footer (<footer.app-footer> — `https://digitalofthings.studio/`)**:
   - Landmark `<footer class="app-footer">` anchoring `digital of things · user experie` footer links (`Projects · Pet Projects · Contact · Easter Eggs · Clients`), copy *"Turning ideas into digital experiences."*, and `#383838` structural dividers.
