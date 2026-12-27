---
title: "UI & UX Architecture: www-spectup-com"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: www-spectup-com

## Overview & Design Identity
- **Target**: `www-spectup-com` (**Private Capital Advisory: Capital Raising and M&A · spectup**)
- **Production URL**: [https://www.spectup.com/](https://www.spectup.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#121212` / `#f8f32b`)
- **Summary**: Private capital advisory with $760M+ advised, raised or placed since 2022: capital raising for companies and funds, fund placement and M&...
- **Total Clean CSS Variables Extracted**: `189` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Inter`
- **Body Font Stack**: `Inter`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 196px`, `line-height: 176.4px`, `font-weight: 620`, `letter-spacing: -10.192px`); CSS variables `--t-h1: clamp(30px,4.2vw,64px)`, `--kh-h1: 196.0px`; rule `).h1` (`font-size: var(--t-h1)`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 120.96px`, `line-height: 113.702px`, `font-weight: 500`, `letter-spacing: -5.08032px`); CSS variables `--t-h2: clamp(22px,2.5vw,36px)`; rule `).h2` (`font-size: var(--t-h2)`)
- **Body Copy**: live computed `body` (`font-size: 15px`, `line-height: 23.25px`, `font-weight: 400`, `letter-spacing: 0.03px`); CSS variables `--t-body: 15px`; rule `)body` (`font-size: var(--t-body)`, `line-height: 1.55`, `letter-spacing: .002em`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 15px`, `line-height: 23.25px`, `font-weight: 400`, `letter-spacing: 0.03px`); CSS variables `--t-meta: 12.5px`, `--mono: ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,monospace`, `--ck-mono: ui-monospace,SFMono-Regular,"SF Mono",Menlo,Consolas,monospace`; rule `).meta` (`font-size: var(--t-meta)`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#121212` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#fafafa` | live computed `h1` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#1a1a19` | `var(--m-panel)` in `:root` |
| **Interactive Accent / Highlight** | `#f8f32b` | live computed `a` `background-color` (`computed_styles.json`) |
| **Secondary / Muted Copy** | `#8f8f8a` | `.cmp-old b { color: #8f8f8a }` |
| **Structural Hairline Border** | `#323232` | `var(--line-d)` in `:root` (`rgba(250,250,250,.14)`) |
| **Variable Token (`--g-d`)** | `#8a8a8a` | `var(--g-d)` in `:root` |
| **Variable Token (`--g-l`)** | `#6b6b6b` | `var(--g-l)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--hero-vh` | `100svh` | Layout / Spatial Grid Token |
| `--hero-bar` | `0px` | Dimension / Scale Token |
| `--ink` | `#121212` | Typography Ink Token |
| `--light` | `#FAFAFA` | Canvas / Surface Token |
| `--yellow` | `#F8F32B` | Color / Atmospheric Token |
| `--g-d` | `#8A8A8A` | Color / Atmospheric Token |
| `--g-l` | `#6B6B6B` | Color / Atmospheric Token |
| `--line-d` | `rgba(250,250,250,.14)` | Color / Atmospheric Token |
| `--line-l` | `rgba(18,18,18,.13)` | Color / Atmospheric Token |
| `--t-hero` | `clamp(40px,6.4vw,102px)` | Dimension / Scale Token |
| `--t-h1` | `clamp(30px,4.2vw,64px)` | Typography / Scale Token |
| `--t-h2` | `clamp(22px,2.5vw,36px)` | Typography / Scale Token |
| `--t-h3` | `clamp(17px,1.6vw,21px)` | Typography / Scale Token |
| `--t-lede` | `clamp(16px,1.3vw,19px)` | Dimension / Scale Token |
| `--t-body` | `15px` | Dimension / Scale Token |
| `--t-meta` | `12.5px` | Dimension / Scale Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<nav.mo> — `www-spectup-com`)**:
   - Landmark `<nav class="mo">` (`1440x84px`) hosting `Private Capital Advisory: Capital Ra` navigation (`Overview · Index · Archive · About · Contact`), DOM attributes (`data-nosnippet`, `data-lf-cf`, `data-base="/assets/"`, `data-drift-s="120"`), and stylesheet rule `site-nav { min-height:74px }`.
2. **Hero Stage & Focal Lead (<section.kh> — `PRIVATE CAPITAL ADVISORY : Access `)**:
   - Landmark `<section class="kh in">` presenting display lead `PRIVATE CAPITAL ADVISORY : Access to private capi...` and copy excerpt *"spectup is a private capital advisory firm running capital raisin"* over `#121212` canvas and `#fafafa` ink.
3. **Primary Showcase & Content Grid (<section.s--light> — `Private capital advisory : A c c e`)**:
   - Landmark `<section class="s--light offrest">` rendering section `Private capital advisory : A c c e s s t o p r i...` with copy *"Top Capital Market Consulting Company 2026 18 Clutch reviews"*, asset references (`alps-blue-hour-phone-poster.webp`, `alps-blue-hour-desktop-poster.webp`, `inter-latin.woff2`, `site.css`), and grid rule `html { -webkit-font-smoothing:antialiased;overflow-x:clip }`.
4. **Interactive Detail & Feature Matrix (<section.s--flush> — `spectup’s track record`)**:
   - Landmark `<section class="s--light s--flush">` framing `spectup’s track record` and `How we get capital raises, M&A deals and secondar...` (*"Raised, placed and advised since 2022"*) with `#1a1a19` surface cards, `#f8f32b` accents, and `html.gtop { background:var(--ground-top,var(--ink)) }`.
5. **Colophon & Global Directory Footer (<footer.ft> — `https://www.spectup.com/`)**:
   - Landmark `<footer class="ft has-canvas">` anchoring `Private Capital Advisory: Capita` footer links (`Overview · Index · Archive · About · Contact`), copy *"Capital raised on raises we ran, for companies and funds"*, and `#323232` structural dividers.
