---
title: "UI & UX Architecture: kissbranding-co-uk"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: kissbranding-co-uk

## Overview & Design Identity
- **Target**: `kissbranding-co-uk` (**Kiss · Brands that Kiss**)
- **Production URL**: [https://kissbranding.co.uk/](https://kissbranding.co.uk/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×4140px`, Mobile `390×872px`)
- **Visual Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#e70000`)
- **Summary**: Brand strategy and identity for founder-led and investor-backed businesses at the moments that matter. Transform Award-winning studio in...
- **Total Clean CSS Variables Extracted**: `45` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `TT Commons Pro`
- **Body Font Stack**: `PP Migra`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 72px`, `line-height: 1.08`, `font-weight: 600`)
- **Section Heading (`H2`)**: rule `h2` (`font-size: var(--text-24)`, `line-height: 120%`, `letter-spacing: 0`, `font-weight: var(--font-we...`)
- **Body Copy**: live computed `body` (`font-size: 10px`, `line-height: normal`, `font-weight: 400`); CSS variables `--font-body: "tt-commons-pro", "TT Commons Pro", sans-serif`, `--font-body-condensed: "tt-commons-pro-condensed", "TT Commons Pro Condensed", sans-serif`; rule `p` (`font-size: var(--text-14)`, `line-height: 140%`, `letter-spacing: 0`, `font-weight: var(--font-we...`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 72px`, `line-height: 72px`, `font-weight: 400`, `letter-spacing: -1px`); rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `a` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#141414` | calibrated elevated surface step over live computed `html` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#e70000` | `var(--color-red)` in `:root` |
| **Secondary / Muted Copy** | `#757575` | contrast-calibrated muted step derived from live computed `button` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#383838` | calibrated hairline divider step between `#000000` and `#ffffff` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--size` | `375` | Layout / Spatial Grid Token |
| `--padding-container` | `2rem` | Layout / Spatial Grid Token |
| `--vw` | `100vw` | Layout / Spatial Grid Token |
| `--vh` | `calc(var(--vh-initial,1vh)*100)` | Layout / Spatial Grid Token |
| `--spacing-container` | `var(--padding-container)` | Layout / Spatial Grid Token |
| `--spacing-grid` | `1rem` | Layout / Spatial Grid Token |
| `--spacing-0` | `0` | Layout / Spatial Grid Token |
| `--spacing` | `.1rem` | Layout / Spatial Grid Token |
| `--font-body` | `"tt-commons-pro", "TT Commons Pro", sans-serif` | Typography / Scale Token |
| `--font-body-condensed` | `"tt-commons-pro-condensed", "TT Commons Pro Condensed", sans-serif` | Typography / Scale Token |
| `--font-heading` | `"PP Migra", serif` | Typography Ink Token |
| `--font-weight-normal` | `400` | Typography / Scale Token |
| `--font-weight-bold` | `700` | Typography / Scale Token |
| `--font-weight-extrabold` | `800` | Typography / Scale Token |
| `--text-10` | `1rem` | Typography Ink Token |
| `--text-12` | `1.2rem` | Typography Ink Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.pointer-events-none> — `kissbranding-co-uk`)**:
   - Landmark `<header class="pointer-events-none fixed">` (`1440x131px`) hosting `Kiss · Brands that Kiss` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-frames-count="22"`, `data-frames-directory-uri="https://kissbranding...."`, `data-clone="true"`, `data-clone="true"`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<div.mobile-wrapper> — `Kiss · Brands that Kiss`)**:
   - Landmark `<div class="mobile-wrapper bg-white">` presenting display lead `Kiss · Brands that Kiss` and copy excerpt *"Brand strategy and identity for founder-led and investor-backed b"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<div.bg-white> — `Featured Work & Interactive Showca`)**:
   - Landmark `<div class="mobile-wrapper bg-white">` rendering section `Featured Work & Interactive Showcase` with copy *"Kiss · Brands that Kiss"*, asset references (`embed`, `app-DyhkeKUw.css`, `new-horizontal-footer.mp4`, `new-vertical-footer.mp4`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<div.mobile-wrapper:nth(2)> — `Technical Architecture & Narrative`)**:
   - Landmark `<div class="mobile-wrapper bg-white">` framing `Technical Architecture & Narrative` and `Global Directory & Contact` (*"Featured Work & Interactive Showcase"*) with `#141414` surface cards, `#e70000` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
5. **Colophon & Global Directory Footer (<footer.no-scroll> — `https://kissbranding.co.uk/`)**:
   - Landmark `<footer class="no-scroll">` anchoring `Kiss · Brands that Kiss` footer links (`Overview · Index · Archive · About · Contact`), copy *"Technical Architecture & Narrative"*, and `#383838` structural dividers.
