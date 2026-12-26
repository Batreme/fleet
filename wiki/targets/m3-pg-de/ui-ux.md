---
title: "UI & UX Architecture: m3-pg-de"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: m3-pg-de

## Overview & Design Identity
- **Target**: `m3-pg-de` (**M3 Planungsgruppe**)
- **Production URL**: [https://m3-pg.de](https://m3-pg.de)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×4968px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#6b6b6b` accent)
- **Summary**: Nachhaltigkeit. Ästhetik. Wirtschaftlichkeit.
- **Total Clean CSS Variables Extracted**: `9` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Inter`
- **Body Font Stack**: `Inter`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 155.4px`, `line-height: 155.4px`, `font-weight: 700`, `letter-spacing: -4.662px`); rule `h1` (`font-size: calc(1.375rem + 1.5vw)`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 64px`, `line-height: 74px`, `font-weight: 600`, `letter-spacing: -1.92px`); rule `h2` (`font-size: calc(1.325rem + .9vw)`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`, `letter-spacing: -0.16px`); rule `)body` (`font-size: var(--bs-body-font-size)`, `line-height: var(--bs-body-line-he...`, `font-weight: var(--bs-body...`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 20px`, `line-height: 24px`, `font-weight: 600`, `letter-spacing: -0.4px`); rule `small` (`font-size: .875em`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `a` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Interactive Accent / Highlight** | `#6b6b6b` | `.bottom-row a:hover { color: #6b6b6b }` |
| **Secondary / Muted Copy** | `#202020` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#86b7fe` | `.form-control:focus { border-color: #86b7fe }` |
| **Variable Token (`--accent`)** | `#9e9e9e` | `var(--accent)` in `:root` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--card-hover-bg` | `#202020` | Canvas / Surface Token |
| `--card-hover-text` | `#ffffff` | Typography Ink Token |
| `--card-open-bg` | `#ffffff` | Canvas / Surface Token |
| `--text-dark` | `#000000` | Canvas / Surface Token |
| `--accent` | `#9e9e9e` | Brand / Palette Token |
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--m3-pg-de-bg` | `#ffffff` | Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) |
| `--m3-pg-de-ink` | `#000000` | Primary Typography Ink (computed-derived) |
| `--m3-pg-de-surface` | `#dddddd` | Surface Substrate (computed-derived) |
| `--m3-pg-de-accent` | `#6b6b6b` | Interactive Accent (computed-derived) |
| `--m3-pg-de-muted` | `#202020` | Secondary Ink (computed-derived) |
| `--m3-pg-de-border` | `#86b7fe` | Structural Border (computed-derived) |
| `--m3-pg-de-container` | `1420px` | Container Bound (computed-derived) |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.header-desk> — `m3-pg-de`)**:
   - Landmark `<header class="header-desk">` (`1440x60px`) hosting `M3 Planungsgruppe` navigation (`M3 Planungsgruppe · Leistungen · Projekte · Über uns · Blog`), DOM attributes (`data-more="Mehr erfahren"`, `data-less="Weniger"`, `data-more="Mehr erfahren"`, `data-less="Weniger"`), and stylesheet rule `.bi-123::before { content:"\f67f" }`.
2. **Hero Stage & Focal Lead (<section.wp-singular> — `M3 Planungsgruppe`)**:
   - Landmark `<section class="wp-singular">` presenting display lead `M3 Planungsgruppe` and copy excerpt *"Gute Planung verbindet für uns Nachhaltigkeit, Ästhetik und Wirts"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.page-template> — `Nachhaltigkeit. Ästhetik. Wirtscha`)**:
   - Landmark `<section class="page-template">` rendering section `Nachhaltigkeit. Ästhetik. Wirtschaftlichkeit.` with copy *"Unser Fokus liegt auf präziser Planung, bewusst eingesetzten Mate"*, asset references (`bootstrap.min.css`, `slick.min.css`, `main.css`, `responsive.css`), and grid rule `.bi-alarm::before { content:"\f102" }`.
4. **Interactive Detail & Feature Matrix (<section.page-template-templates> — `Planung, die Bestand hat.`)**:
   - Landmark `<section class="page-template-templates">` framing `Planung, die Bestand hat.` and `B18 – Fachwerk trifft Glas` (*"Jedes Projekt beginnt mit einem offenen und zielgerichteten Dialo"*) with `#dddddd` surface cards, `#6b6b6b` accents, and `.bi-align-center::before { content:"\f104" }`.
5. **Colophon & Global Directory Footer (<footer.page-template-home> — `https://m3-pg.de`)**:
   - Landmark `<footer class="page-template-home">` anchoring `M3 Planungsgruppe` footer links (`M3 Planungsgruppe · Leistungen · Projekte · Über uns · Blog`), copy *"Auf dieser Grundlage entwickeln wir eine klare Projektstrate"*, and `#86b7fe` structural dividers.
