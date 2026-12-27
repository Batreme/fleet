---
title: "UI & UX Architecture: www-hollywoodexhibit2026-com"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-hollywoodexhibit2026-com

## Overview & Design Identity
- **Target**: `www-hollywoodexhibit2026-com` (**ELLE & Esquire, The New Hollywood Photography Exhibition**)
- **Production URL**: [https://www.hollywoodexhibit2026.com](https://www.hollywoodexhibit2026.com)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×828px`, Mobile `390×872px`)
- **Visual Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#ffffff`)
- **Summary**: Hearst Galleries presented a joint photography exhibition for ELLE and Esquire, ELLE: The New Hollywood and Esquire Goes to Hollywood, fe...
- **Total Clean CSS Variables Extracted**: `46` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `abcArizona`
- **Body Font Stack**: `Instrument Sans`
- **Monospace / Technical Font Stack**: `safiraMarch`
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 52px`, `line-height: 1.08`, `font-weight: 600`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 18.7573px`, `line-height: 23.4466px`, `font-weight: 400`, `letter-spacing: -2%`)
- **Body Copy**: live computed `body` (`font-size: 18.7573px`, `line-height: 23.4466px`, `font-weight: 400`, `letter-spacing: -2%`); CSS variables `--text-body-10--font-weight: 400`, `--text-body-10--line-height: 1.25`, `--text-body-10--letter-spacing: -2%`; rule `)body` (`font-size: var(--text-body-10)`, `line-height: var(--tw-leading,var(...`, `letter-spacing: var(--tw-tracking,var...`, `font-weight: var(--tw-font...`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 18.7573px`, `line-height: 23.4466px`, `font-weight: 400`, `letter-spacing: -2%`); CSS variables `--text-label--font-weight: 400`, `--text-label--line-height: 1`, `--text-label--letter-spacing: .03em`; rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h2` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#141414` | calibrated elevated surface step over live computed `html` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#ffffff` | live computed `h2` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#a6a6a6` | contrast-calibrated secondary step of live computed `h2` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#383838` | calibrated hairline divider step between `#000000` and `#ffffff` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--spacing` | `.0625rem` | Layout / Spatial Grid Token |
| `--font-weight-light` | `300` | Canvas / Surface Token |
| `--animate-spin` | `spin 1s linear infinite` | Motion / Easing Token |
| `--default-transition-duration` | `.15s` | Motion / Easing Token |
| `--default-transition-timing-function` | `cubic-bezier(.4,0,.2,1)` | Motion / Easing Token |
| `--fluid-min-w` | `var(--layout-min-w,375)` | Design System Custom Token |
| `--fluid-max-w` | `var(--layout-max-w,1920)` | Layout / Spatial Grid Token |
| `--text-label--font-weight` | `400` | Typography Ink Token |
| `--text-label--line-height` | `1` | Typography Ink Token |
| `--text-label--letter-spacing` | `.03em` | Typography Ink Token |
| `--text-body-10--font-weight` | `400` | Typography Ink Token |
| `--text-body-10--line-height` | `1.25` | Typography Ink Token |
| `--text-body-10--letter-spacing` | `-2%` | Typography Ink Token |
| `--text-headline-10--font-weight` | `400` | Typography Ink Token |
| `--text-headline-10--line-height` | `1` | Typography Ink Token |
| `--text-headline-10--letter-spacing` | `normal` | Typography Ink Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.wf-helveticaltpro-i4-active> — `www-hollywoodexhibit2026-com`)**:
   - Landmark `<header class="wf-helveticaltpro-i4-active">` (`1440px`) hosting `ELLE & Esquire, The New Hollywood Ph` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-engine="three.js r182"`, `data-nimg="fill"`, `data-nimg="fill"`, `data-engine="three.js r182"`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<main.wf-helveticaltpro-n7-active> — `Choose which gallery you want to e`)**:
   - Landmark `<main class="wf-helveticaltpro-n7-active">` presenting display lead `Choose which gallery you want to explore` and copy excerpt *"Choose which gallery you"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<main.wf-ivyprestodisplay-n3-active> — `Choose which gallery you`)**:
   - Landmark `<main class="wf-ivyprestodisplay-n3-active">` rendering section `Choose which gallery you` with copy *"Choose which gallery you want to explore"*, asset references (`ABCArizonaVariable-s.p.6844b0f6.w...`, `Haigrast-s.p.42f2de84.woff2`, `IvyPrestoHeadline_Thin-s.p.830ff3...`, `IvyPrestoText_Thin-s.p.3ba47ad4.w...`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<main.wf-helveticaltpro-n3-active> — `www-hollywoodexhibit2026-com Inter`)**:
   - Landmark `<main class="wf-helveticaltpro-n3-active">` framing `www-hollywoodexhibit2026-com Interactive Matrix` and `www-hollywoodexhibit2026-com Archive & Directory` (*"Choose which gallery you"*) with `#141414` surface cards, `#ffffff` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
5. **Colophon & Global Directory Footer (<footer.wf-ivyprestodisplay-n4-active> — `https://www.hollywoodexhibit2026.com`)**:
   - Landmark `<footer class="wf-ivyprestodisplay-n4-active">` anchoring `ELLE & Esquire, The New Hollywoo` footer links (`Overview · Index · Archive · About · Contact`), copy *"www-hollywoodexhibit2026-com Interactive Matrix"*, and `#383838` structural dividers.
