---
title: "UI & UX Architecture: miligram-pt"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: miligram-pt

## Overview & Design Identity
- **Target**: `miligram-pt` (**Miligram Brand Agency**)
- **Production URL**: [https://miligram.pt](https://miligram.pt)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#f5f4f4` canvas, `#000000` ink, `#cc3366` accent)
- **Summary**: Somos uma agência de Branding, Design e Marketing Digital em Portugal. Criamos marcas, websites e experiências digitais que fazem negócio...
- **Total Clean CSS Variables Extracted**: `156` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `ivypresto-headline`
- **Body Font Stack**: `neue-haas-unica`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 64px`, `line-height: 1.08`, `font-weight: 300`); CSS variables `--page-title-display: block`, `--display: flex`; rule `)h1` (`font-size: 2.5rem`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 64px`, `line-height: 70.4px`, `font-weight: 300`, `letter-spacing: -0.2px`); rule `)h2` (`font-size: 2rem`)
- **Body Copy**: live computed `body` (`font-size: 18px`, `line-height: 25.2px`, `font-weight: 400`, `letter-spacing: -0.2px`); rule `)body` (`font-size: 1rem`, `line-height: 1.5`, `font-weight: 400`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 18px`, `line-height: 25.2px`, `font-weight: 400`, `letter-spacing: -0.2px`); rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f5f4f4` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffffff` | `var(--card-stack-green-soft)` in `:root` |
| **Interactive Accent / Highlight** | `#cc3366` | `button:hover { background-color: #cc3366 }` |
| **Secondary / Muted Copy** | `#1f1f1f` | `var(--msacc-ink)` in `:root` |
| **Structural Hairline Border** | `#d5d8dc` | `var(--n-accordion-border-color)` in `:root` |
| **Variable Token (`--woocommerce`)** | `#720eec` | `var(--woocommerce)` in `:root` |
| **Variable Token (`--timeline-accent`)** | `#0f4d40` | `var(--timeline-accent)` in `:root` |
| **Variable Token (`--timeline-ink`)** | `#1a1a1a` | `var(--timeline-ink)` in `:root` |
| **Variable Token (`--timeline-mobile-accent`)** | `#8bbf33` | `var(--timeline-mobile-accent)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--woocommerce` | `#720eec` | Color / Atmospheric Token |
| `--direction-multiplier` | `1` | Design System Custom Token |
| `--page-title-display` | `block` | Design System Custom Token |
| `--column-gap` | `0px` | Layout / Spatial Grid Token |
| `--columns` | `1` | Layout / Spatial Grid Token |
| `--gap` | `20px` | Layout / Spatial Grid Token |
| `--spinner-color` | `rgba(100, 100, 100, 0.8)` | Brand / Palette Token |
| `--spinner-size` | `36px` | Layout / Spatial Grid Token |
| `--row-gap` | `20px` | Layout / Spatial Grid Token |
| `--timeline-accent` | `var(--e-global-color-secondary, #0f4d40)` | Brand / Palette Token |
| `--timeline-ink` | `var(--e-global-color-primary, #1a1a1a)` | Typography Ink Token |
| `--timeline-muted` | `color-mix(in srgb, var(--timeline-ink) 26%, transparent)` | Dimension / Scale Token |
| `--timeline-art-left` | `0px` | Dimension / Scale Token |
| `--timeline-art-height` | `165%` | Layout / Spatial Grid Token |
| `--timeline-mobile-accent` | `var(--e-global-color-accent, #8bbf33)` | Brand / Palette Token |
| `--timeline-mobile-ink` | `var(--e-global-color-primary, #1a1a1a)` | Typography Ink Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.elementor> — `miligram-pt`)**:
   - Landmark `<header class="elementor elementor-282">` (`1440x0px`) hosting `Miligram Brand Agency` navigation (`Cultura · Serviços · Loja · Blog · PT`), DOM attributes (`data-elementor-device-mode="desktop"`, `data-elementor-type="header"`, `data-elementor-id="282"`, `data-elementor-post-type="elementor_library"`), and stylesheet rule `.lenis.lenis-stopped { overflow:clip }`.
2. **Hero Stage & Focal Lead (<section.home> — `Real Brands Content Photos Videos `)**:
   - Landmark `<section class="home">` presenting display lead `Real Brands Content Photos Videos Design Websites` and copy excerpt *"O carrinho está vazio."* over `#f5f4f4` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.miligram-evolua> — `for Real People`)**:
   - Landmark `<section class="miligram-evolua">` rendering section `for Real People` with copy *"Brands Content Photos Videos Design Websites"*, asset references (`cdn.jsdelivr.net`, `unpkg.com`, `www.googletagmanager.com`, `embed`), and grid rule `.tk-neue-haas-unica { font-family: "neue-haas-unica",sans-serif; }`.
4. **Interactive Detail & Feature Matrix (<article.miligram-evolua__block> — `Aqui, o Branding é pensado como um`)**:
   - Landmark `<article class="miligram-evolua__block">` framing `Aqui, o Branding é pensado como um todo.` and `Não precisamos de sorte, temos um método .` (*"Mais de 20 anos a redefinir o conceito de Branding. Da estratégia"*) with `#ffffff` surface cards, `#cc3366` accents, and `html.miligram-scroll-locked { scrollbar-gutter: stable; }`.
5. **Colophon & Global Directory Footer (<footer.elementor> — `https://miligram.pt`)**:
   - Landmark `<footer class="elementor elementor-371">` anchoring `Miligram Brand Agency` footer links (`Cultura · Serviços · Loja · Blog · PT`), copy *"Com mais de 20 anos de história, a Miligram tem redefinido o"*, and `#d5d8dc` structural dividers.
