---
title: "UI & UX Architecture: www-kaviengcreative-com"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-kaviengcreative-com

## Overview & Design Identity
- **Target**: `www-kaviengcreative-com` (**Kavieng Cheng · Art Director and Creative**)
- **Production URL**: [https://www.kaviengcreative.com/](https://www.kaviengcreative.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×872px`)
- **Visual Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#050505` canvas, `#ffffff` ink, `#f0efe9` accent)
- **Summary**: Kavieng Cheng is a Hong Kong-based art director and creative working across advertising, product, fine art and photography.
- **Total Clean CSS Variables Extracted**: `10` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Heros`
- **Body Font Stack**: `Heros`
- **Monospace / Technical Font Stack**: `Junicode`
- **Hero Display (`H1`)**: live computed `h1 (visible display scale)` (`font-size: 44px`, `line-height: 1.08`, `font-weight: 700`); rule `h1` (`letter-spacing: -.055em`)
- **Section Heading (`H2`)**: observed font-size ladder: `18px`, `16px`, `13px`, `12px`, `11px`
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `p` (`letter-spacing: -.006em`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#050505` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#000000` | `body { background: black }` (`#000000`) |
| **Interactive Accent / Highlight** | `#f0efe9` | live computed `a` `color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#f0efe9` | live computed `p` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#323130` | `var(--rule-light)` in `:root` (`rgba(240, 239, 233, .19)`) |
| **Variable Token (`--page-grey`)** | `#c9c8c3` | `var(--page-grey)` in `:root` |
| **Variable Token (`--hard-ink`)** | `#0a0a09` | `var(--hard-ink)` in `:root` |
| **Variable Token (`--graphite`)** | `#8a8a84` | `var(--graphite)` in `:root` |
| **Variable Token (`--silver`)** | `#aaa9a2` | `var(--silver)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--archive-black` | `#050505` | Canvas / Surface Token |
| `--paper` | `#f0efe9` | Canvas / Surface Token |
| `--page-grey` | `#c9c8c3` | Color / Atmospheric Token |
| `--hard-ink` | `#0a0a09` | Typography Ink Token |
| `--graphite` | `#8a8a84` | Color / Atmospheric Token |
| `--silver` | `#aaa9a2` | Color / Atmospheric Token |
| `--rule-dark` | `rgba(10, 10, 9, .19)` | Canvas / Surface Token |
| `--rule-light` | `rgba(240, 239, 233, .19)` | Canvas / Surface Token |
| `--gutter` | `40px` | Layout / Spatial Grid Token |
| `--perspective-blur` | `0px` | Elevation / Border Token |
| `--www-kaviengcreat-bg` | `#050505` | Canvas Substrate (from live computed `body` `background-color` (`computed_styles.json`)) |
| `--www-kaviengcreat-ink` | `#ffffff` | Primary Typography Ink (computed-derived) |
| `--www-kaviengcreat-surface` | `#000000` | Surface Substrate (computed-derived) |
| `--www-kaviengcreat-accent` | `#f0efe9` | Interactive Accent (computed-derived) |
| `--www-kaviengcreat-muted` | `#f0efe9` | Secondary Ink (computed-derived) |
| `--www-kaviengcreat-border` | `#323130` | Structural Border (computed-derived) |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.archive-header> — `www-kaviengcreative-com`)**:
   - Landmark `<header class="archive-header">` (`1440x66px`) hosting `Kavieng Cheng · Art Director and Cre` navigation (`Archive · About · Awards · Press · Private`), DOM attributes (`data-route="archive"`, `data-route="archive"`, `data-route="about"`, `data-route="awards"`), and stylesheet rule `html { background:var(--archive-black) }`.
2. **Hero Stage & Focal Lead (<main.experience> — `KAVIENG CHENG`)**:
   - Landmark `<main class="experience">` presenting display lead `KAVIENG CHENG` and copy excerpt *"Art director + creative"* over `#050505` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<main.experience:nth(2)> — `Kavieng Cheng`)**:
   - Landmark `<main class="experience">` rendering section `Kavieng Cheng` with copy *"The UN-billed Space"*, asset references (`main-Cm9BXHlC.css`, `safe-video.jpg (Safe Sketch, image 1)`, `cover.jpg (The UN-billed Space, image 1)`, `orbis-video.jpg (The Touch Annual Report, image 1)`), and grid rule `img { max-width:100%;-webkit-user-select:none;user-select:none;-webkit-user-dr... }`.
4. **Interactive Detail & Feature Matrix (<main.experience:nth(3)> — `The UN-billed Space`)**:
   - Landmark `<main class="experience">` framing `The UN-billed Space` and `The Touch Annual Report` (*"The Touch Annual Report"*) with `#000000` surface cards, `#f0efe9` accents, and `.no-js { margin:0;padding:24px }`.
5. **Colophon & Global Directory Footer (<footer.experience> — `https://www.kaviengcreative.com/`)**:
   - Landmark `<footer class="experience">` anchoring `Kavieng Cheng · Art Director and` footer links (`Archive · About · Awards · Press · Private`), copy *"The Cigarette Book"*, and `#323130` structural dividers.
