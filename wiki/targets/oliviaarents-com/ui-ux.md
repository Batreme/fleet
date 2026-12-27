---
title: "UI & UX Architecture: oliviaarents-com"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: oliviaarents-com

## Overview & Design Identity
- **Target**: `oliviaarents-com` (**OliviaOS 96 — Personal Edition**)
- **Production URL**: [https://oliviaarents.com/](https://oliviaarents.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×828px`, Mobile `390×872px`)
- **Visual Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#000000` canvas, `#fffde5` ink, `#9e9eff` accent)
- **Summary**: OliviaOS 96 — Personal Edition. Olivia's personal portfolio, imagined as a late-1990s desktop operating system.
- **Total Clean CSS Variables Extracted**: `7` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `VT323`
- **Body Font Stack**: `Tahoma`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 48px`, `line-height: 57.6px`, `font-weight: 400`, `letter-spacing: 2.88px`); rule `h1` (`letter-spacing: 1px`)
- **Section Heading (`H2`)**: rule `h2` (`font-size: 17px`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `p` (`font-size: 11px`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#fffde5` | live computed `button` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#163e2e` | live computed `main` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#9e9eff` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#99b79a` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#7a935f` | `.calculator__key--operator { border-color: #7a935f }` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--lightningcss-dark` | `initial` | Canvas / Surface Token |
| `--lightningcss-light` | `initial` | Canvas / Surface Token |
| `--touch-dock-height` | `calc(70px + env(safe-area-inset-bottom,0px))` | Layout / Spatial Grid Token |
| `--taskbar-height` | `48px` | Layout / Spatial Grid Token |
| `--desktop-icon-width` | `94px` | Layout / Spatial Grid Token |
| `--desktop-icon-height` | `88px` | Layout / Spatial Grid Token |
| `--boot-fade-duration` | `450ms` | Motion / Easing Token |
| `--oliviaarents-com-bg` | `#000000` | Canvas Substrate (from live computed `html` `background-color` (`computed_styles.json`)) |
| `--oliviaarents-com-ink` | `#fffde5` | Primary Typography Ink (computed-derived) |
| `--oliviaarents-com-surface` | `#163e2e` | Surface Substrate (computed-derived) |
| `--oliviaarents-com-accent` | `#9e9eff` | Interactive Accent (computed-derived) |
| `--oliviaarents-com-muted` | `#99b79a` | Secondary Ink (computed-derived) |
| `--oliviaarents-com-border` | `#7a935f` | Structural Border (computed-derived) |
| `--oliviaarents-com-container` | `1440px` | Container Bound (computed-derived) |
| `--oliviaarents-com-gap` | `8px` | Grid Gutter (computed-derived) |
| `--oliviaarents-com-pad` | `8px` | Lateral Padding (computed-derived) |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.boot-screen> — `oliviaarents-com`)**:
   - Landmark `<header class="boot-screen">` (`1440px`) hosting `OliviaOS 96 — Personal Edition` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-stage="waiting"`), and stylesheet rule `root { height:100dvh;overflow:hidden }`.
2. **Hero Stage & Focal Lead (<main.boot-screen> — `OLIVIAOS 96`)**:
   - Landmark `<main class="boot-screen">` presenting display lead `OLIVIAOS 96` and copy excerpt *"Drag an icon or use arrow keys to move it. Hold Shift for smaller"* over `#000000` canvas and `#fffde5` ink.
3. **Primary Showcase & Content Grid (<main.boot-screen:nth(2)> — `OliviaOS 96`)**:
   - Landmark `<main class="boot-screen">` rendering section `OliviaOS 96` with copy *"Click anywhere to boot _"*, asset references (`index-BnFyCq9P.css`), and grid rule `.boot-screen__content { text-align:center;width:100%;max-width:48rem }`.
4. **Interactive Detail & Feature Matrix (<main.boot-screen:nth(3)> — `Click anywhere to boot _`)**:
   - Landmark `<main class="boot-screen">` framing `Click anywhere to boot _` and `oliviaarents-com Archive & Directory` (*"OliviaOS 96"*) with `#163e2e` surface cards, `#9e9eff` accents, and `.boot-screen__edition { color:a1afa0;letter-spacing:.12em;margin:.375rem 0 2rem;font-size:1.125rem }`.
5. **Colophon & Global Directory Footer (<footer.boot-screen__prompt> — `https://oliviaarents.com/`)**:
   - Landmark `<footer class="boot-screen__prompt">` anchoring `OliviaOS 96 — Personal Edition` footer links (`Overview · Index · Archive · About · Contact`), copy *"Click anywhere to boot _"*, and `#7a935f` structural dividers.
