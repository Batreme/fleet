---
title: "UI & UX Architecture: www-aat-architecten-be"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-aat-architecten-be

## Overview & Design Identity
- **Target**: `www-aat-architecten-be` (**AAT Architecten**)
- **Production URL**: [https://www.aat-architecten.be/](https://www.aat-architecten.be/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#e24a4a` accent)
- **Summary**: Architectenbureau uit Turnhout (Antwerpen), actief in een ruimer gebied. Architectuurprojecten voor openbare besturen, scholen en bedrijv...
- **Total Clean CSS Variables Extracted**: `149` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Suisse Intl`
- **Body Font Stack**: `Suisse Intl`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 40px`, `line-height: 50px`, `font-weight: 400`); CSS variables `--h1-size: clamp(32px, 3vw + 1.5rem, 72px)`; rule `)h1` (`font-size: var(--h1-size)`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 31.52px`, `line-height: 39.4px`, `font-weight: 400`); CSS variables `--h2-size: clamp(28px, 2.2vw + 1.2rem, 48px)`; rule `)h2` (`font-size: var(--h2-size)`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`line-height: var(--leading-normal)`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); CSS variables `--form-field-small-width: calc(25% - calc(var(--spacing) * 4))`, `--text-sm: .875rem`, `--text-sm--line-height: calc(1.25 / .875)`; rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#f9f9f9` | `.rc-anchor-light { background: #f9f9f9 }` |
| **Interactive Accent / Highlight** | `#e24a4a` | `.rc-button-red { background: #e24a4a }` |
| **Secondary / Muted Copy** | `#1d1d1b` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#808080` | `.border-gray-300 { border-color: #808080 }` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--reverse-aspect-ratio` | `1` | Design System Custom Token |
| `--form-spacing-x` | `calc(var(--spacing) * 8)` | Layout / Spatial Grid Token |
| `--form-spacing-y` | `calc(var(--spacing) * 10)` | Layout / Spatial Grid Token |
| `--form-submit-spacing` | `calc(var(--spacing) * 10)` | Layout / Spatial Grid Token |
| `--form-field-small-width` | `calc(25% - calc(var(--spacing) * 4))` | Layout / Spatial Grid Token |
| `--rte-margin` | `calc(var(--spacing) * 6)` | Layout / Spatial Grid Token |
| `--rte-link-color` | `var(--color-black-500)` | Typography Ink Token |
| `--g-spacing` | `calc(var(--spacing) * 24)` | Layout / Spatial Grid Token |
| `--none` | `linear(0, 1)` | Design System Custom Token |
| `--h1-size` | `clamp(32px, 3vw + 1.5rem, 72px)` | Typography / Scale Token |
| `--h2-size` | `clamp(28px, 2.2vw + 1.2rem, 48px)` | Typography / Scale Token |
| `--h3-size` | `clamp(24px, 1.8vw + 1rem, 40px)` | Typography / Scale Token |
| `--h4-size` | `clamp(20px, 1.3vw + .8rem, 32px)` | Layout / Spatial Grid Token |
| `--h5-size` | `clamp(18px, .5vw + 1rem, 20px)` | Layout / Spatial Grid Token |
| `--h6-size` | `clamp(16px, .4vw + .9rem, 18px)` | Layout / Spatial Grid Token |
| `--font-sans` | `ui-sans-serif, system-ui, sans-serif` | Typography / Scale Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.site-wrapper__row> — `www-aat-architecten-be`)**:
   - Landmark `<header class="site-wrapper__row site-wrapper__row--header">` (`1440x110px`) hosting `AAT Architecten` navigation (`Projecten · Over · Contact`), DOM attributes (`data-lenis-prevent`, `data-split="heading"`, `data-duration="1.6"`, `data-stagger="0.18"`), and stylesheet rule `.lenis.lenis-stopped { overflow:clip }`.
2. **Hero Stage & Focal Lead (<section.home-intro-block> — `Wij ontwerpen gebouwen die werken `)**:
   - Landmark `<section class="home-intro-block mb-g">` presenting display lead `Wij ontwerpen gebouwen die werken voor publieke r...` and copy excerpt *"Schooltje van de Hei"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.block-featured-projects> — `Projecten`)**:
   - Landmark `<section class="block-featured-projects block-featured-projects--first">` rendering section `Projecten` with copy *"Jakob Smits Museum"*, asset references (`site.webmanifest`, `app-DXgojJ2m.css`, `humans.txt`, `media-lightbox-CqVqtwr-.css`), and grid rule `small { font-size:80% }`.
4. **Interactive Detail & Feature Matrix (<section.block-text-and-portrait> — `Jakob Smits Museum`)**:
   - Landmark `<section class="block-text-and-portrait row">` framing `Jakob Smits Museum` and `info@aat-architecten.be` (*"info@aat-architecten.be"*) with `#f9f9f9` surface cards, `#e24a4a` accents, and `sub { bottom:-.25em }`.
5. **Colophon & Global Directory Footer (<footer.mobile-nav__footer> — `https://www.aat-architecten.be/`)**:
   - Landmark `<footer class="mobile-nav__footer">` anchoring `AAT Architecten` footer links (`Projecten · Over · Contact`), copy *"Everdongenlaan 9/18 2300 Turnhout"*, and `#808080` structural dividers.
