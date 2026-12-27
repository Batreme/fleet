---
title: "UI & UX Architecture: therechabite-com-au"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: therechabite-com-au

## Overview & Design Identity
- **Target**: `therechabite-com-au` (**The Rechabite • Multi-level Palace of Surprise and Delight**)
- **Production URL**: [https://therechabite.com.au/](https://therechabite.com.au/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×1656px`, Mobile `390×2616px`)
- **Visual Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#0f0f0f` canvas, `#ffffff` ink, `#808080` accent)
- **Summary**: M e e t M e A t T h e R e c h a b i t e
- **Total Clean CSS Variables Extracted**: `65` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Founders Grotesk Condensed`
- **Body Font Stack**: `Founders Grotesk`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 201.6px`, `line-height: 141.12px`, `font-weight: 400`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 40px`, `line-height: 30px`, `font-weight: 400`, `letter-spacing: 0.72px`); rule `h2` (`font-size: max(18px,1.1vw)`, `line-height: 1`, `font-weight: var(--font-we...`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 20.8px`, `font-weight: 400`, `letter-spacing: -0.8px`); CSS variables `--text-base: 1rem`, `--text-base--line-height: calc(1.5 / 1)`, `--font-body: "Founders Grotesk", sans-serif`
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 20.8px`, `font-weight: 400`, `letter-spacing: -0.8px`); CSS variables `--default-mono-font-family: var(--font-mono)`; rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#0f0f0f` | live computed `section` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#000000` | `.bg-black { background-color: black }` (`#000000`) |
| **Interactive Accent / Highlight** | `#808080` | `textarea::placeholder { color: gray }` (`#808080`) |
| **Secondary / Muted Copy** | `#ff5598` | `var(--color-hot-pink)` in `:root` |
| **Structural Hairline Border** | `#008000` | `.has-vivid-green-cyan-border-color { border-color: #008000 }` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |
| **Variable Token (`--wp-editor-canvas-background`)** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--color-gray-200` | `oklch(92.8% .006 264.531)` | Brand / Palette Token |
| `--color-gray-400` | `oklch(70.7% .022 261.325)` | Brand / Palette Token |
| `--color-black` | `#000` | Canvas / Surface Token |
| `--color-white` | `#fff` | Canvas / Surface Token |
| `--spacing` | `.25em` | Layout / Spatial Grid Token |
| `--text-base` | `1rem` | Typography Ink Token |
| `--text-base--line-height` | `calc(1.5 / 1)` | Typography Ink Token |
| `--font-weight-normal` | `400` | Typography / Scale Token |
| `--font-weight-bold` | `700` | Typography / Scale Token |
| `--tracking-tighter` | `-.05em` | Typography / Scale Token |
| `--tracking-normal` | `0em` | Typography / Scale Token |
| `--leading-snug` | `1.375` | Typography / Scale Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.pointer-events-none> — `therechabite-com-au`)**:
   - Landmark `<header class="pointer-events-none top-0">` (`1430x119px`) hosting `The Rechabite • Multi-level Palace o` navigation (`What’s On What’s On · Rechabite Hall · Hello Rooftop · Double Rainbow · Goodwill Club`), DOM attributes (`data-template="base.twig"`, `data-navigation`, `data-toggle-menu`, `data-menu-bar`), and stylesheet rule `small { font-size:80% }`.
2. **Hero Stage & Focal Lead (<section.min-h-lvh> — `MEET ME AT THE RECH A BITE`)**:
   - Landmark `<section class="min-h-lvh bg-light-black">` presenting display lead `MEET ME AT THE RECH A BITE` and copy excerpt *"From scorching cabaret and red-hot comedy to live music that’ll m"* over `#0f0f0f` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.bg-light-black> — `M e e t M e A t T h e R e c h a b `)**:
   - Landmark `<section class="bg-light-black relative">` rendering section `M e e t M e A t T h e R e c h a b i t e` with copy *"What's on What's on"*, asset references (`humans.txt`, `embed`, `8e6ca139d2f46ab40fdbeebd912024fe.css`, `rechabite-website.mp4`), and grid rule `sub { bottom:-.25em }`.
4. **Interactive Detail & Feature Matrix (<section.overflow-hidden> — `Buckshot with Sidney Phillips, Osc`)**:
   - Landmark `<section class="overflow-hidden text-white">` framing `Buckshot with Sidney Phillips, Oscar18` and `Barefaced Stories · Nov 26 · Alive, Somehow` (*"All Events All Events"*) with `#000000` surface cards, `#808080` accents, and `table { text-indent:0;border-color:inherit;border-collapse:collapse }`.
5. **Colophon & Global Directory Footer (<footer.bg-light-black> — `https://therechabite.com.au/`)**:
   - Landmark `<footer class="bg-light-black text-white">` anchoring `The Rechabite • Multi-level Pala` footer links (`What’s On What’s On · Rechabite Hall · Hello Rooftop · Double Rainbow · Goodwill Club`), copy *"Tickets Here Tickets Here"*, and `#008000` structural dividers.
