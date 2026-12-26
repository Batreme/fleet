---
title: "UI & UX Architecture: tribeofgiants-com"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: tribeofgiants-com

## Overview & Design Identity
- **Target**: `tribeofgiants-com` (**Mindset Coaching & Personal Growth — The Tribe of Giants**)
- **Production URL**: [https://tribeofgiants.com/](https://tribeofgiants.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Dark-Substrate WebGL / Canvas Interactive Experience (`#0c1018` / `#ffa500`)
- **Summary**: Name the pattern that's been running your life — then outgrow it. 12 guided journeys, Rimi your AI guide, the Mirror, and a tribe that wa...
- **Total Clean CSS Variables Extracted**: `93` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Merriweather`
- **Body Font Stack**: `Lato`
- **Monospace / Technical Font Stack**: not declared in live computed styles (uses primary stack / `ui-monospace`)
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 41px`, `line-height: 42.64px`, `font-weight: 700`, `letter-spacing: -0.574px`); rule `h1` (`font-size: clamp(24px,4vw,32px)`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 40px`, `line-height: 43.2px`, `font-weight: 700`, `letter-spacing: -0.32px`); rule `h2` (`font-size: 22px`, `line-height: 1.2`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); CSS variables `--font-body: Lato, system-ui, sans-serif`; rule `p` (`font-size: 14.5px`, `line-height: 1.55`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: normal`, `font-weight: 400`); rule `small` (`font-size: 13.5px`, `line-height: 1.45`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#0c1018` | live computed `html` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#e9e5db` | live computed `main` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#1a222f` | live computed `footer` `background-color` (`computed_styles.json`) |
| **Interactive Accent / Highlight** | `#ffa500` | `.cf-whole>summary.cf-whole-btn:... { background: orange }` (`#ffa500`) |
| **Secondary / Muted Copy** | `#a9b1bf` | live computed `footer` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#c2550f` | `var(--gscp-line)` in `:root` |
| **Variable Token (`--giant-orange`)** | `#fe7624` | `var(--giant-orange)` in `:root` |
| **Variable Token (`--giant-blue`)** | `#42abdb` | `var(--giant-blue)` in `:root` |
| **Variable Token (`--growth-green`)** | `#0b9444` | `var(--growth-green)` in `:root` |
| **Variable Token (`--legacy-peach`)** | `#f89a29` | `var(--legacy-peach)` in `:root` |
| **Variable Token (`--root-brown`)** | `#3b2313` | `var(--root-brown)` in `:root` |
| **Variable Token (`--foundation-black`)** | `#111111` | `var(--foundation-black)` in `:root` |
| **Variable Token (`--potential-white`)** | `#ffffff` | `var(--potential-white)` in `:root` |
| **Variable Token (`--gold`)** | `#f2b25c` | `var(--gold)` in `:root` |
| **Variable Token (`--gold-deep`)** | `#c9a96a` | `var(--gold-deep)` in `:root` |
| **Variable Token (`--eyebrow`)** | `#a8430a` | `var(--eyebrow)` in `:root` |
| **Variable Token (`--bg`)** | `#f5efe3` | `var(--bg)` in `:root` |
| **Variable Token (`--surface`)** | `#fffcf6` | `var(--surface)` in `:root` |
| **Variable Token (`--surface-2`)** | `#f4ede0` | `var(--surface-2)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--giant-orange` | `#fe7624` | Color / Atmospheric Token |
| `--giant-blue` | `#42abdb` | Color / Atmospheric Token |
| `--growth-green` | `#0b9444` | Color / Atmospheric Token |
| `--legacy-peach` | `#f89a29` | Color / Atmospheric Token |
| `--root-brown` | `#3b2313` | Color / Atmospheric Token |
| `--foundation-black` | `#111` | Canvas / Surface Token |
| `--potential-white` | `#fff` | Canvas / Surface Token |
| `--font-heading` | `Merriweather, Georgia, serif` | Typography Ink Token |
| `--font-body` | `Lato, system-ui, sans-serif` | Typography / Scale Token |
| `--gold` | `#f2b25c` | Color / Atmospheric Token |
| `--gold-deep` | `#c9a96a` | Color / Atmospheric Token |
| `--eyebrow` | `#a8430a` | Color / Atmospheric Token |
| `--lit` | `#ffffff61` | Color / Atmospheric Token |
| `--bg` | `#f5efe3` | Canvas / Surface Token |
| `--surface` | `#fffcf6` | Canvas / Surface Token |
| `--surface-2` | `#f4ede0` | Canvas / Surface Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.brand-logo-dark> — `tribeofgiants-com`)**:
   - Landmark `<header class="brand-logo-dark">` (`1440x860px`) hosting `Mindset Coaching & Personal Growth —` navigation (`Join free → · Get All-Access now · The books → · About the book →`), DOM attributes (`data-si="1"`, `data-theme="dark"`, `data-hero-content="true"`, `data-hero-phone="true"`), and stylesheet rule `.lato_f12e19e3-module__zjPV4q__cl... { font-family:Lato,Lato Fallback;font-style:normal }`.
2. **Hero Stage & Focal Lead (<article.fbk-card> — `Name the pattern that's been runni`)**:
   - Landmark `<article class="fbk-card">` presenting display lead `Name the pattern that's been running your life. T...` and copy excerpt *"The Tribe of Giants"* over `#0c1018` canvas and `#e9e5db` ink.
3. **Primary Showcase & Content Grid (<article.fbk-card:nth(2)> — `The Tribe of Giants`)**:
   - Landmark `<article class="fbk-card">` rendering section `The Tribe of Giants` with copy *"Home of the 12 Journeys — where every Giant was once a Small"*, asset references (`248e1dc0efc99276-s.p.0dq1pb0w2tem...`, `345c85a432359eed-s.p.24jxsbewvqxg...`, `8e451580e5e95631-s.p.0ic9f6t6i9np...`, `9be384ea93fe3f49-s.p.0oq27de-d8s-...`), and grid rule `.caveat_67c642ca-module__LIiTRG__... { font-family:Caveat,Caveat Fallback;font-style:normal }`.
4. **Interactive Detail & Feature Matrix (<article.candy> — `Home of the 12 Journeys — where ev`)**:
   - Landmark `<article class="candy compact">` framing `Home of the 12 Journeys — where every Giant was ` and `You've read the books. You've heard the podcasts` (*"You've read the books. You've heard the podcasts. You've collecte"*) with `#1a222f` surface cards, `#ffa500` accents, and `.spl { --spl-dim:080b11b8 }`.
5. **Colophon & Global Directory Footer (<footer.lp-welcome-sub> — `https://tribeofgiants.com/`)**:
   - Landmark `<footer class="lp-welcome-sub">` anchoring `Mindset Coaching & Personal Grow` footer links (`Join free → · Get All-Access now · The books → · About the book →`), copy *"Join free, for life. Your seat in the Tribe, Journey 1 and t"*, and `#c2550f` structural dividers.
