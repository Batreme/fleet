---
title: "UI & UX Architecture: jonmccormack-com"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: jonmccormack-com

## Overview & Design Identity
- **Target**: `jonmccormack-com` (**Patterns - Jon McCormack**)
- **Production URL**: [https://jonmccormack.com/](https://jonmccormack.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×1744px`)
- **Visual Archetype**: Light-Substrate Editorial & Modular Grid System (`#ffffff` canvas, `#000000` ink, `#e1002d` accent)
- **Summary**: Explore the intriguing repeating patterns in nature that captivate the eye and remind us of the awe and beauty in the world.
- **Total Clean CSS Variables Extracted**: `198` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Aeonik Pro`
- **Body Font Stack**: `Aeonik Pro`
- **Monospace / Technical Font Stack**: `Fira Code`
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 31.7px`, `line-height: 1.08`, `font-weight: 400`); rule `)h1` (`font-size: var(--wp--preset--font-size--...`)
- **Section Heading (`H2`)**: live computed `h3 (primary section heading)` (`font-size: 31.68px`, `line-height: 34.848px`, `font-weight: 400`); rule `h2` (`font-size: 13px`, `line-height: 15px`, `font-weight: 500`)
- **Body Copy**: live computed `body` (`font-size: 18.4064px`, `line-height: 27.6096px`, `font-weight: 300`); rule `p` (`line-height: 18px`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 20.304px`, `line-height: 30.456px`, `font-weight: 300`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#ffffff` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#dddddd` | `var(--wp-editor-canvas-background)` in `:root` |
| **Interactive Accent / Highlight** | `#e1002d` | `.ytp-settings-button.ytp-hdr-qu... { background-color: #e1002d }` |
| **Secondary / Muted Copy** | `#111111` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#e2e2e2` | `.iv-card-image { border-bottom: #e2e2e2 }` |
| **Variable Token (`--wp-block-synced-color`)** | `#7a00df` | `var(--wp-block-synced-color)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--wp-block-synced-color` | `#7a00df` | Brand / Palette Token |
| `--wp-block-synced-color--rgb` | `122,0,223` | Brand / Palette Token |
| `--wp-bound-block-color` | `var(--wp-block-synced-color)` | Brand / Palette Token |
| `--wp-editor-canvas-background` | `#ddd` | Canvas / Surface Token |
| `--jm-shell-header` | `10vh` | Layout / Spatial Grid Token |
| `--jm-shell-content` | `80vh` | Dimension / Scale Token |
| `--jm-shell-footer` | `8vh` | Dimension / Scale Token |
| `--gf-field-gap` | `1.5rem` | Layout / Spatial Grid Token |
| `--gf-input-padding` | `0.875rem 1rem` | Layout / Spatial Grid Token |
| `--gf-border-width` | `1px` | Layout / Spatial Grid Token |
| `--td176b92ada598f8f` | `initial` | Design System Custom Token |
| `--td851cd75a8793667` | `initial` | Design System Custom Token |
| `--tc58f4bf5a9869b3e` | `initial` | Design System Custom Token |
| `--t3a480c2f814ef19c` | `initial` | Design System Custom Token |
| `--t77e217518bcd986b` | `initial` | Design System Custom Token |
| `--tc5e0863356bf5767` | `initial` | Design System Custom Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.wp-block-template-part> — `jonmccormack-com`)**:
   - Landmark `<header class="wp-block-template-part">` (`1440x87px`) hosting `Patterns - Jon McCormack` navigation (`Patterns · News · TEDx · Book · Bio`), DOM attributes (`data-wp-interactive="core/navigation"`, `data-wp-context="("overlayOpenedBy":("..."`, `data-wp-on--click="actions.openMenuOnClick"`, `data-wp-on--keydown="actions.handleMenuKey..."`), and stylesheet rule `html.jm-splash-viewed .jm-splash { display: none !important; }`.
2. **Hero Stage & Focal Lead (<article.jm-patterns-landing__item> — `A e r i a l P a t t e r n s`)**:
   - Landmark `<article class="jm-patterns-landing__item">` presenting display lead `A e r i a l P a t t e r n s` and copy excerpt *"Explore the intriguing repeating patterns in nature that captivat"* over `#ffffff` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<article.jm-patterns-landing__item:nth(2)> — `T i n y P a t t e r n s`)**:
   - Landmark `<article class="jm-patterns-landing__item">` rendering section `T i n y P a t t e r n s` with copy *"A e r i a l P a t t e r n s"*, asset references (`cdnjs.cloudflare.com`, `www.googletagmanager.com`, `embed`, `splash.css`), and grid rule `.wp-block-site-title a { letter-spacing: 0; font-size: clamp(1.95rem, 1.6vw, 2.8rem); }`.
4. **Interactive Detail & Feature Matrix (<article.jm-patterns-landing__item:nth(3)> — `P o l a r P a t t e r n s`)**:
   - Landmark `<article class="jm-patterns-landing__item">` framing `P o l a r P a t t e r n s` and `S m a l l P a t t e r n s` (*"T i n y P a t t e r n s"*) with `#dddddd` surface cards, `#e1002d` accents, and `.site-wrapper--default { display: flex; flex-direction: column; width: 100%; min-height: 100svh; }`.
5. **Colophon & Global Directory Footer (<footer.wp-block-template-part> — `https://jonmccormack.com/`)**:
   - Landmark `<footer class="wp-block-template-part">` anchoring `Patterns - Jon McCormack` footer links (`Patterns · News · TEDx · Book · Bio`), copy *"P o l a r P a t t e r n s"*, and `#e2e2e2` structural dividers.
