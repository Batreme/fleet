---
title: "UI & UX Architecture: tridentstars-maserati-com_en"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: tridentstars-maserati-com_en

## Overview & Design Identity
- **Target**: `tridentstars-maserati-com_en` (**Discover Maserati’s Trident Constellation in the Sky**)
- **Production URL**: [https://tridentstars.maserati.com/en/](https://tridentstars.maserati.com/en/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×828px`, Mobile `390×872px`)
- **Visual Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#ffc845`)
- **Summary**: A real constellation of stars created to celebrate 100 years of vision, performance and iconic design.
- **Total Clean CSS Variables Extracted**: `90` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `TWK Everett`
- **Body Font Stack**: `TWK Everett`
- **Monospace / Technical Font Stack**: `Roboto Mono`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 64px`, `line-height: 64px`, `font-weight: 200`); rule `h1` (`font-size: 1.5rem`, `line-height: 1.2`)
- **Section Heading (`H2`)**: CSS variables `--text-2xl: 1.5rem`, `--text-2xl--line-height: 1.33333`; rule `h2` (`font-size: 1.5rem`, `line-height: 1.25`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 300`); rule `p` (`font-size: .75em`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 11px`, `line-height: 15px`, `font-weight: 500`, `letter-spacing: 1px`); CSS variables `--text-sm: .875rem`, `--text-sm--line-height: 1.42857`, `--default-mono-font-family: var(--font-mono)`; rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#2d2d2d` | `var(--tl-thumb-bg)` in `:root` |
| **Interactive Accent / Highlight** | `#ffc845` | `var(--color-accent-yellow)` in `:root` |
| **Secondary / Muted Copy** | `#a1a5a8` | `.text-secondary-slate-grey { color: #a1a5a8 }` |
| **Structural Hairline Border** | `#2d2d2d` | `var(--tl-border-color)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--easing` | `cubic-brazier(.19,.39,0,1.04)` | Motion / Easing Token |
| `--tl-border-color` | `#2d2d2d` | Brand / Palette Token |
| `--tl-thumb-bg` | `#2d2d2d` | Canvas / Surface Token |
| `--spin` | `0deg` | Design System Custom Token |
| `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | Typography / Scale Token |
| `--color-black` | `#000` | Canvas / Surface Token |
| `--color-white` | `#fff` | Canvas / Surface Token |
| `--spacing` | `.25rem` | Layout / Spatial Grid Token |
| `--container-xl` | `36rem` | Layout / Spatial Grid Token |
| `--container-3xl` | `48rem` | Layout / Spatial Grid Token |
| `--text-sm` | `.875rem` | Typography Ink Token |
| `--text-sm--line-height` | `1.42857` | Typography Ink Token |
| `--text-xl` | `1.25rem` | Typography Ink Token |
| `--text-xl--line-height` | `1.4` | Typography Ink Token |
| `--text-2xl` | `1.5rem` | Typography Ink Token |
| `--text-2xl--line-height` | `1.33333` | Typography Ink Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.top-0> — `tridentstars-maserati-com_en`)**:
   - Landmark `<header class="top-0 right-0">` (`1440x90px`) hosting `Discover Maserati’s Trident Constell` navigation (`the manifesto · discover more`), DOM attributes (`data-ap="0"`, `data-v-9b07791a`, `data-v-af84c496`, `data-v-d15909b9`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<main.h-full> — `100 YEARS OF THE TRIDENT LOGO 1 0 `)**:
   - Landmark `<main class="h-full w-full">` presenting display lead `100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F...` and copy excerpt *"SCROLL TO EXPLORE THE TRIDENT CONSTELLATION"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<main.w-full> — `SCROLL TO EXPLORE THE TRIDENT CONS`)**:
   - Landmark `<main class="h-full w-full">` rendering section `SCROLL TO EXPLORE THE TRIDENT CONSTELLATION` with copy *"100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O F T H E T R I D E"*, asset references (`entry.Btz3ffrH.css`, `default.CffeYOeI.css`, `MoleculesExternalLink.BgGEM1Uz.css`, `MoleculesPopup.CyDrrBxz.css`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<main.h-full:nth(2)> — `100 YEARS OF THE TRIDENT LOGO 1 0 `)**:
   - Landmark `<main class="h-full w-full">` framing `100 YEARS OF THE TRIDENT LOGO 1 0 0 Y E A R S O ` and `100 STARS BEHIND ITS LEGEND 1 0 0 S T A R S B E ` (*"100 STARS BEHIND ITS LEGEND 1 0 0 S T A R S B E H I N D I T S L E"*) with `#2d2d2d` surface cards, `#ffc845` accents, and `table { border-collapse:collapse;border-color:inherit;text-indent:0 }`.
5. **Colophon & Global Directory Footer (<footer.z-header> — `https://tridentstars.maserati.com/en/`)**:
   - Landmark `<footer class="z-header">` anchoring `Discover Maserati’s Trident Cons` footer links (`the manifesto · discover more`), copy *"START THE EXPERIENCE"*, and `#2d2d2d` structural dividers.
