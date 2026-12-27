---
title: "UI & UX Architecture: tengilemalamala-com"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: tengilemalamala-com

## Overview & Design Identity
- **Target**: `tengilemalamala-com` (**Luxury Safari Experiences in Greater Kruger & Sabi Sand · Tengile MalaMa...**)
- **Production URL**: [https://tengilemalamala.com/](https://tengilemalamala.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#f5eee9` canvas, `#000000` ink, `#373f1d` accent)
- **Summary**: Discover luxury safari experiences in Greater Kruger and Sabi Sand. Wildlife, luxury accommodation and unforgettable Big Five encounters....
- **Total Clean CSS Variables Extracted**: `5` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `PP Fragment`
- **Body Font Stack**: `Inter`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 120px`, `line-height: 108px`, `font-weight: 220`, `letter-spacing: -2.4px`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 32px`, `line-height: 36.8px`, `font-weight: 310`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 20px`, `font-weight: 400`, `letter-spacing: -0.16px`); rule `p` (`letter-spacing: -.01em`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 40px`, `line-height: 40px`, `font-weight: 220`, `letter-spacing: -0.16px`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f5eee9` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#fbf8f6` | live computed `a` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#373f1d` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#373f1d` | live computed `nav` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#5c6e21` | `.Chapters-module-scss-module__e... { border-color: #5c6e21 }` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--lvh` | `1vh` | Layout / Spatial Grid Token |
| `--svh` | `1vh` | Layout / Spatial Grid Token |
| `--offset` | `150dvw` | Dimension / Scale Token |
| `--size` | `1440` | Layout / Spatial Grid Token |
| `--duration` | `120s` | Motion / Easing Token |
| `--tengilemalamala--bg` | `#f5eee9` | Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) |
| `--tengilemalamala--ink` | `#000000` | Primary Typography Ink (computed-derived) |
| `--tengilemalamala--surface` | `#fbf8f6` | Surface Substrate (computed-derived) |
| `--tengilemalamala--accent` | `#373f1d` | Interactive Accent (computed-derived) |
| `--tengilemalamala--muted` | `#373f1d` | Secondary Ink (computed-derived) |
| `--tengilemalamala--border` | `#5c6e21` | Structural Border (computed-derived) |
| `--tengilemalamala--container` | `1440px` | Container Bound (computed-derived) |
| `--tengilemalamala--gap` | `4px` | Grid Gutter (computed-derived) |
| `--tengilemalamala--pad` | `12px` | Lateral Padding (computed-derived) |
| `--tengilemalamala--ease` | `cubic-bezier(.19,1,.22,1)` | Primary Easing Function |
| `--tengilemalamala--radius` | `2px` | Corner Radius (computed-derived) |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.site-header> — `tengilemalamala-com`)**:
   - Landmark `<header class="site-header">` (`1440x34px`) hosting `Luxury Safari Experiences in Greater` navigation (`About · Accommodation · Experiences · Conservation · Partner Hub`), DOM attributes (`data-next-head`, `data-nimg="1"`, `data-nimg="1"`, `data-nimg="1"`), and stylesheet rule `.Pill-module-scss-module__ivIG4a_... { fill:currentColor;transition:fill .3s }`.
2. **Hero Stage & Focal Lead (<section.no-loader> — `UNMATCHED ABUNDANCE`)**:
   - Landmark `<section class="no-loader">` presenting display lead `UNMATCHED ABUNDANCE` and copy excerpt *"A rare opportunity to experience and protect an iconic African wi"* over `#f5eee9` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.site-header> — `U N M A T C H E D A B U N D A N C `)**:
   - Landmark `<section class="site-header">` rendering section `U N M A T C H E D A B U N D A N C E` with copy *"U N M A T C H E D A B U N D A N C E"*, asset references (`icon-32.png`, `icon-16.png`, `inter-regular.woff2`, `inter-medium.woff2`), and grid rule `.Hero-module-scss-module__4oXE-q_... { position:relative }`.
4. **Interactive Detail & Feature Matrix (<section.parallax-target> — `A Thriving Wilderness`)**:
   - Landmark `<section class="parallax-target">` framing `A Thriving Wilderness` and `Accommodation` (*"Explore Collection"*) with `#fbf8f6` surface cards, `#373f1d` accents, and `.Chapters-module-scss-module__exQ... { width:max-content }`.
5. **Colophon & Global Directory Footer (<footer.action-card-title> — `https://tengilemalamala.com/`)**:
   - Landmark `<footer class="action-card-title">` anchoring `Luxury Safari Experiences in Gre` footer links (`About · Accommodation · Experiences · Conservation · Partner Hub`), copy *"Along one of the most wildlife-rich stretches of the Sand Ri"*, and `#5c6e21` structural dividers.
