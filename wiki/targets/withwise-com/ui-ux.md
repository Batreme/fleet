---
title: "UI & UX Architecture: withwise-com"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: withwise-com

## Overview & Design Identity
- **Target**: `withwise-com` (**Compliance-First Onboarding Software · Wise**)
- **Production URL**: [https://withwise.com/](https://withwise.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#4e1c4f` canvas, `#ffffff` ink, `#00c2ff` accent)
- **Summary**: Wise is built for self-employed workforces. We protect you from compliance risks, help you onboard users digitally, and pay them securely.
- **Total Clean CSS Variables Extracted**: `980` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Merriweather`
- **Body Font Stack**: `Figtree`
- **Monospace / Technical Font Stack**: `Consolas`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 60px`, `line-height: 84px`, `font-weight: 900`, `letter-spacing: -2px`); CSS variables `--gf-field-pwd-str-ind-display: inline-block`, `--gf-local-display: block`; rule `)h1` (`font-size: 2em`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 42px`, `line-height: 58.8px`, `font-weight: 900`, `letter-spacing: -1px`); rule `.h2` (`font-size: 1.8125rem`, `line-height: 1.4`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 300`); rule `p` (`font-size: var(--gf-ctrl-date-picker-hel...`, `line-height: var(--gf-ctrl-date-pi...`, `letter-spacing: var(--gf-ctrl-date-pi...`, `font-weight: var(--gf-ctrl...`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 300`); CSS variables `--gf-label-space-primary: 8px`, `--gf-label-choice-field-space-primary: 12px`, `--gf-label-space-x-secondary: 12px`; rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#4e1c4f` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `p` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#381334` | live computed `header` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#00c2ff` | `var(--gf-field-pg-prog-bar-bg-gradient-blues)` in `:root` |
| **Secondary / Muted Copy** | `#f2f3f5` | `var(--gf-color-secondary-darker)` in `:root` |
| **Structural Hairline Border** | `#dddddd` | `var(--border-color)` in `:root` |
| **Variable Token (`--text-color`)** | `#111111` | `var(--text-color)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--fa-family-brands` | `"Font Awesome 7 Brands"` | Brand / Palette Token |
| `--fa-font-brands` | `normal 400 1em/1 var(--fa-family-brands)` | Brand / Palette Token |
| `--fa-family-classic` | `"Font Awesome 7 Free"` | Typography / Scale Token |
| `--fa-font-regular` | `normal 400 1em/1 var(--fa-family-classic)` | Typography / Scale Token |
| `--fa-style-family-classic` | `var(--fa-family-classic)` | Typography / Scale Token |
| `--fa-font-solid` | `normal 900 1em/1 var(--fa-family-classic)` | Typography / Scale Token |
| `--input-fz` | `1rem` | Dimension / Scale Token |
| `--input-lh` | `1.5` | Design System Custom Token |
| `--input-pt` | `0.6875rem` | Dimension / Scale Token |
| `--input-pb` | `0.6875rem` | Dimension / Scale Token |
| `--input-pl` | `1rem` | Dimension / Scale Token |
| `--input-pr` | `1rem` | Dimension / Scale Token |
| `--input-bd` | `1px` | Dimension / Scale Token |
| `--grid-col-gap` | `2.5rem` | Layout / Spatial Grid Token |
| `--text-color` | `#111` | Typography Ink Token |
| `--head-text-color` | `var(--text-color)` | Typography Ink Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<nav.top-bar> — `withwise-com`)**:
   - Landmark `<nav class="top-bar">` (`1440x92px`) hosting `Compliance-First Onboarding Software` navigation (`Request a callback · Platform · See article · Industries · Why Wise`), DOM attributes (`data-cky-tag="title"`, `data-cky-tag="description"`, `data-cky-tag="settings-button"`, `data-cky-tag="reject-button"`), and stylesheet rule `.tablepress>.row-hover>tr { content-visibility:auto }`.
2. **Hero Stage & Focal Lead (<div.cky-notice-des> — `Stay compliant. Pay on time. Grow `)**:
   - Landmark `<div class="cky-notice-des">` presenting display lead `Stay compliant. Pay on time. Grow without the risk.` and copy excerpt *"Now live: October 2026 Right to work rules"* over `#4e1c4f` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<div.cky-notice-des:nth(2)> — `Now live: October 2026 Right to wo`)**:
   - Landmark `<div class="cky-notice-des">` rendering section `Now live: October 2026 Right to work rules` with copy *"Onboard your workforce in minutes, pay them accurately, and keep "*, asset references (`js-eu1.hs-scripts.com`, `www.googletagmanager.com`, `embed`, `style.css`), and grid rule `.tablepress img { border:none;margin:0;max-width:none;padding:0 }`.
4. **Interactive Detail & Feature Matrix (<div.cky-notice-des:nth(3)> — `Onboard your workforce in minutes,`)**:
   - Landmark `<div class="cky-notice-des">` framing `Onboard your workforce in minutes, pay them accu` and `We look after your workforce too.` (*"We look after your workforce too."*) with `#381334` surface cards, `#00c2ff` accents, and `.dt-scroll { width:100% }`.
5. **Colophon & Global Directory Footer (<footer.cky-btn-reject> — `https://withwise.com/`)**:
   - Landmark `<footer class="cky-btn-reject">` anchoring `Compliance-First Onboarding Soft` footer links (`Request a callback · Platform · See article · Industries · Why Wise`), copy *"Payments powered by"*, and `#dddddd` structural dividers.
