---
title: "UI & UX Architecture: jozue-fr"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: jozue-fr

## Overview & Design Identity
- **Target**: `jozue-fr` (**Josué Pichot, freelance art director and photographer in Paris**)
- **Production URL**: [https://jozue.fr](https://jozue.fr)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#111319` ink, `#f73326` accent)
- **Summary**: Paris-based freelance art director, photographer, director and product designer. 15+ years in advertising and digital. Available in-house...
- **Total Clean CSS Variables Extracted**: `104` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Neue Haas Grotesk Display`
- **Body Font Stack**: `Neue Haas Grotesk Display`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 170px`, `line-height: 125.8px`, `font-weight: 700`, `letter-spacing: -5.1px`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 170px`, `line-height: 125.8px`, `font-weight: 700`, `letter-spacing: -5.1px`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 25.6px`, `font-weight: 400`); rule `)body` (`font-size: 1.6rem`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 25.6px`, `font-weight: 400`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#111319` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f3f2f0` | live computed `section` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#f73326` | `.button-selected:hover { color: #f73326 }` |
| **Secondary / Muted Copy** | `#2e2f37` | `.project-quote-source { color: #2e2f37 }` |
| **Structural Hairline Border** | `#dcdcd9` | `.homepage__work.visible .homepa... { border-color: #dcdcd9 }` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--motion-fast` | `200ms` | Motion / Easing Token |
| `--motion-base` | `300ms` | Motion / Easing Token |
| `--motion-slow` | `1000ms` | Motion / Easing Token |
| `--ease-default` | `ease` | Motion / Easing Token |
| `--ease-in` | `ease-in` | Motion / Easing Token |
| `--ease-in-out` | `ease-in-out` | Motion / Easing Token |
| `--transition-fade-in` | `300ms` | Motion / Easing Token |
| `--transition-hold` | `1000ms` | Motion / Easing Token |
| `--transition-fade-out` | `300ms` | Motion / Easing Token |
| `--dur-micro` | `160ms` | Motion / Timing Token |
| `--dur-base` | `380ms` | Motion / Timing Token |
| `--dur-move` | `720ms` | Motion / Timing Token |
| `--dur-cine` | `1400ms` | Motion / Timing Token |
| `--ease-enter` | `cubic-bezier(0.22,0.61,0.36,1)` | Motion / Easing Token |
| `--ease-exit` | `cubic-bezier(0.4,0,1,1)` | Motion / Easing Token |
| `--ease-move` | `cubic-bezier(0.4,0,0.2,1)` | Motion / Easing Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<nav.homepage__nav> — `jozue-fr`)**:
   - Landmark `<nav class="homepage__nav">` (`1440x900px`) hosting `Josué Pichot, freelance art director` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-intro="done"`, `data-color="111319"`, `data-depth-scene`, `data-depth="0.3"`), and stylesheet rule `.lazyframe__title { z-index:3;padding:15px 17px;position:absolute;top:0;left:0;right:0 }`.
2. **Hero Stage & Focal Lead (<article.homepage> — `art director + photo grapher`)**:
   - Landmark `<article class="homepage">` presenting display lead `art director + photo grapher` and copy excerpt *"93310 Le Pré-Saint-Gervais"* over `#ffffff` canvas and `#111319` ink.
3. **Primary Showcase & Content Grid (<section.js-infos> — `a r t d i r e c t o r + p h o t o `)**:
   - Landmark `<section class="js-infos homepage__infos">` rendering section `a r t d i r e c t o r + p h o t o g r a p h e r c...` with copy *"As a multidisciplinary creative, I do"*, asset references (`jozue-logo-full.DpMZCk-F.svg`, `sitemap-index.xml`, `Base.Db0Vu-aS.css`, `MotionTokens.mJrO5Au9.css`), and grid rule `.lazyframe:hover { cursor:pointer }`.
4. **Interactive Detail & Feature Matrix (<section.wrapper> — `selected works 18`)**:
   - Landmark `<section class="wrapper wrapper--infos">` framing `selected works 18` and `Awards & Archives` (*"Graphic design Copywriting Photography Filmmaking Art Direction P"*) with `#f3f2f0` surface cards, `#f73326` accents, and `.lazyframe iframe { z-index:5;width:100%;height:100%;position:absolute;top:0;bottom:0;left:0... }`.
5. **Colophon & Global Directory Footer (<footer.transi> — `https://jozue.fr`)**:
   - Landmark `<footer class="transi">` anchoring `Josué Pichot, freelance art dire` footer links (`Overview · Index · Archive · About · Contact`), copy *"Campaigns Websites Branding Social Media"*, and `#dcdcd9` structural dividers.
