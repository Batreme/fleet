---
title: "UI & UX Architecture: southandstonestudio-com"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: southandstonestudio-com

## Overview & Design Identity
- **Target**: `southandstonestudio-com` (**South & Stone Studio · Web Design & Brand Identity**)
- **Production URL**: [http://southandstonestudio.com](http://southandstonestudio.com)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#e59016`)
- **Summary**: Websites written and built by Kelli Covey, a novelist and designer. Custom sites and brand identities for small businesses, with prices p...
- **Total Clean CSS Variables Extracted**: `117` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Archivo`
- **Body Font Stack**: `Geist`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 80.64px`, `line-height: 72.576px`, `font-weight: 780`, `letter-spacing: -2.8224px`); CSS variables `--page-title-display: block`, `--display: flex`; rule `)h1` (`font-size: 2.5rem`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 106.56px`, `line-height: 101.232px`, `font-weight: 780`, `letter-spacing: -3.7296px`); rule `)h2` (`font-size: 2rem`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`font-size: 1rem`, `line-height: 1.5`, `font-weight: 400`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#673de6` | `.hostinger-reach-block-dialog__... { background: #673de6 }` |
| **Interactive Accent / Highlight** | `#e59016` | `.edd-submit.button.orange:hover { background: #e59016 }` |
| **Secondary / Muted Copy** | `#e8e1d3` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#252422` | `var(--sx-line-d)` in `:root` (`rgba(232,225,211,.16)`) |
| **Variable Token (`--edd-blocks-light-grey`)** | `#eeeeee` | `var(--edd-blocks-light-grey)` in `:root` |
| **Variable Token (`--sx-raise`)** | `#121212` | `var(--sx-raise)` in `:root` |
| **Variable Token (`--sx-bone-2`)** | `#dcd3c1` | `var(--sx-bone-2)` in `:root` |
| **Variable Token (`--sx-red`)** | `#e1251b` | `var(--sx-red)` in `:root` |
| **Variable Token (`--sx-red-ink`)** | `#b3170f` | `var(--sx-red-ink)` in `:root` |
| **Variable Token (`--sx-red-lit`)** | `#ff5146` | `var(--sx-red-lit)` in `:root` |
| **Variable Token (`--sx-muted-l`)** | `#4b463e` | `var(--sx-muted-l)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--edd-blocks-light-grey` | `#eee` | Canvas / Surface Token |
| `--direction-multiplier` | `1` | Design System Custom Token |
| `--page-title-display` | `block` | Design System Custom Token |
| `--sx-serif` | `"Instrument Serif",Georgia,"Times New Roman",serif` | Typography / Scale Token |
| `--sx-hand` | `"Caveat","Segoe Print","Bradley Hand",cursive` | Design System Custom Token |
| `--sx-black` | `#000` | Canvas / Surface Token |
| `--sx-raise` | `#121212` | Color / Atmospheric Token |
| `--sx-bone` | `#E8E1D3` | Color / Atmospheric Token |
| `--sx-bone-2` | `#DCD3C1` | Color / Atmospheric Token |
| `--sx-white` | `#fff` | Canvas / Surface Token |
| `--sx-red` | `#E1251B` | Color / Atmospheric Token |
| `--sx-red-ink` | `#B3170F` | Typography Ink Token |
| `--sx-red-lit` | `#FF5146` | Color / Atmospheric Token |
| `--sx-muted-d` | `rgba(232,225,211,.72)` | Color / Atmospheric Token |
| `--sx-muted-l` | `#4B463E` | Color / Atmospheric Token |
| `--sx-line-d` | `rgba(232,225,211,.16)` | Color / Atmospheric Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.sx-head> — `southandstonestudio-com`)**:
   - Landmark `<header class="sx-head">` (`1440x76px`) hosting `South & Stone Studio · Web Design & ` navigation (`Services · Portfolio · Industries · Estimate Desk · Shop`), DOM attributes (`data-elementor-device-mode="desktop"`, `data-sx-industry`, `data-trade="contractors"`, `data-trade="salons"`), and stylesheet rule `.hostinger-reach-block-connect__t... { color:1d1e20;font-weight:700;margin-bottom:4px }`.
2. **Hero Stage & Focal Lead (<section.sx-hero> — `Every website has a better version`)**:
   - Landmark `<section class="sx-hero">` presenting display lead `Every website has a better version.` and copy excerpt *"Booking projects now Written & built by Kelli Covey Fort Myers, F"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.sx-sec> — `Booking projects now Written & bui`)**:
   - Landmark `<section class="sx-sec sx-t-bone">` rendering section `Booking projects now Written & built by Kelli Co` with copy *"Try the live demo Holloway Home Repair"*, asset references (`cdn-reach.hostinger.com`, `js.stripe.com`, `embed`, `subscription.css`), and grid rule `.hostinger-reach-block-connect a { color:rgba(var(--bs-link-color-rgb), var(--bs-link-opacity, 1));text-dec... }`.
4. **Interactive Detail & Feature Matrix (<section.sx-fst-band> — `Try the live demo Holloway Home Re`)**:
   - Landmark `<section class="sx-fst-band">` framing `Try the live demo Holloway Home Repair` and `Websites for contractors from $1,250` (*"Websites for contractors from $1,250"*) with `#673de6` surface cards, `#e59016` accents, and `.hostinger-reach-block-dialog__ac... { display:flex;justify-content:flex-start;gap:10px }`.
5. **Colophon & Global Directory Footer (<footer.sx-foot> — `http://southandstonestudio.com`)**:
   - Landmark `<footer class="sx-foot">` anchoring `South & Stone Studio · Web Desig` footer links (`Services · Portfolio · Industries · Estimate Desk · Shop`), copy *"Eight concept sites see Meridian Contracting"*, and `#252422` structural dividers.
