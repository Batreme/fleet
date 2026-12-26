---
title: "UI & UX Architecture: book-sequel-co"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: book-sequel-co

## Overview & Design Identity
- **Target**: `book-sequel-co` (**The First Fifty**)
- **Production URL**: [https://book.sequel.co/](https://book.sequel.co/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×828px`, Mobile `390×1744px`)
- **Visual Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#000000` / `#e6e6e6`)
- **Summary**: The film can't play in this viewer. Open on desktop
- **Total Clean CSS Variables Extracted**: `29` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Geist Mono`
- **Body Font Stack**: `Bradford`
- **Monospace / Technical Font Stack**: `Geist Mono`
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 44px`, `line-height: 1.08`, `font-weight: 600`); CSS variables `--display: "HD Colton", "VisueltPro", system-ui, sans-serif`, `--type-display: clamp(4rem, 9vw, 7rem)`; rule `h1` (`font-size: clamp(1.75rem, 2.6vw, 2.5rem)`, `line-height: 1.02`, `letter-spacing: -.02em`, `font-weight: 500`)
- **Section Heading (`H2`)**: rule `h2` (`font-size: clamp(2rem, 4.4vw, 3.5rem)`, `line-height: 1`, `letter-spacing: .01em`, `font-weight: 900`)
- **Body Copy**: CSS variables `--type-body: 1rem`; rule `body` (`font-size: var(--type-body)`, `line-height: 1.5`)
- **Metadata & Labels**: CSS variables `--mono: "Geist Mono", ui-monospace, monospace`, `--type-label: .875rem`, `--type-meta: .8125rem`; rule `small` (`font-size: .5625rem`, `letter-spacing: .14em`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#000000` | live computed `canvas-modal-luma` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | `var(--ink)` in `:root` |
| **Elevated Surface / Card Substrate** | `#0d0d0d` | `var(--paper)` in `:root` |
| **Interactive Accent / Highlight** | `#e6e6e6` | `.pill .pill-cta:hover { background: #e6e6e6 }` |
| **Secondary / Muted Copy** | `#8a8a8e` | `.co-site { color: #8a8a8e }` |
| **Structural Hairline Border** | `#333333` | `.bk-rail li { border-left: #333333 }` |
| **Variable Token (`--dark-grey`)** | `#181818` | `var(--dark-grey)` in `:root` |
| **Variable Token (`--mid-grey`)** | `#282828` | `var(--mid-grey)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--black` | `#0d0d0d` | Canvas / Surface Token |
| `--dark-grey` | `#181818` | Canvas / Surface Token |
| `--mid-grey` | `#282828` | Color / Atmospheric Token |
| `--white` | `#ffffff` | Canvas / Surface Token |
| `--white-60` | `rgba(255,255,255,.6)` | Canvas / Surface Token |
| `--paper` | `#0d0d0d` | Canvas / Surface Token |
| `--ink` | `#ffffff` | Typography Ink Token |
| `--ink-60` | `rgba(255,255,255,.6)` | Typography Ink Token |
| `--ink-08` | `rgba(255,255,255,.08)` | Typography Ink Token |
| `--sans` | `"VisueltPro", system-ui, sans-serif` | Typography / Scale Token |
| `--mono` | `"Geist Mono", ui-monospace, monospace` | Typography / Scale Token |
| `--display` | `"HD Colton", "VisueltPro", system-ui, sans-serif` | Dimension / Scale Token |
| `--type-display` | `clamp(4rem, 9vw, 7rem)` | Typography / Scale Token |
| `--type-lede` | `1.25rem` | Typography / Scale Token |
| `--type-body` | `1rem` | Typography / Scale Token |
| `--type-label` | `.875rem` | Typography / Scale Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.hero-top> — `book-sequel-co`)**:
   - Landmark `<header class="hero-top">` (`1440px`) hosting `The First Fifty` navigation (`Book · Cast · Posters`), DOM attributes (`data-page="home"`, `data-page="home"`, `data-page="home"`, `data-page="cast"`), and stylesheet rule `html { scroll-padding-top:env(safe-area-inset-top,0px) }`.
2. **Hero Stage & Focal Lead (<section.chero> — `The First Fifty`)**:
   - Landmark `<section class="chero">` presenting display lead `The First Fifty` and copy excerpt *"The film can't play in this viewer. Open on desktop"* over `#000000` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.hero> — `The film can't play in this viewer`)**:
   - Landmark `<section class="hero">` rendering section `The film can't play in this viewer. Open on desk` with copy *"Limited edition book 01:11"*, asset references (`fonts.googleapis.com`, `fonts.gstatic.com`, `css2`, `43.webp`), and grid rule `img { max-width:100% }`.
4. **Interactive Detail & Feature Matrix (<section.page-home> — `Limited edition book 01:11`)**:
   - Landmark `<section class="page-home">` framing `Limited edition book 01:11` and `VOLUME I · LIMITED EDITION` (*"VOLUME I · LIMITED EDITION"*) with `#0d0d0d` surface cards, `#e6e6e6` accents, and `body { font-family: var(--sans); font-size: var(--type-body); line-height: 1.5;... }`.
5. **Colophon & Global Directory Footer (<footer.sf> — `https://book.sequel.co/`)**:
   - Landmark `<footer class="sf js">` anchoring `The First Fifty` footer links (`Book · Cast · Posters`), copy *"Be first to hear when The First Fifty, the posters and the f"*, and `#333333` structural dividers.
