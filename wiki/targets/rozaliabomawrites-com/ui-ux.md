---
title: "UI & UX Architecture: rozaliabomawrites-com"
date: 2026-12-23
captured_at: 2026-12-23
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: rozaliabomawrites-com

## Overview & Design Identity
- **Target**: `rozaliabomawrites-com` (**Rozalia Boma — Multicultural Romance Author**)
- **Production URL**: [https://rozaliabomawrites.com/](https://rozaliabomawrites.com/)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: Light-Gallery WebGL / Canvas Interactive Experience (`#f5dafb` / `#e1002d`)
- **Summary**: Official site of Rozalia Boma, author of multicultural YA romance. Books, diary entries, guestbook and newsletter.
- **Total Clean CSS Variables Extracted**: `270` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Knewave`
- **Body Font Stack**: `Plus Jakarta Sans`
- **Monospace / Technical Font Stack**: `SFMono-Regular`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 96px`, `line-height: 96px`, `font-weight: 400`, `letter-spacing: -1.92px`); rule `)h1` (`font-size: 6em`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 93.9404px`, `line-height: 89.2434px`, `font-weight: 400`, `letter-spacing: 0.939404px`); rule `)h2` (`font-size: 4.5em`)
- **Body Copy**: live computed `body` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)body` (`line-height: inherit`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 16px`, `line-height: 24px`, `font-weight: 400`); rule `)small` (`font-size: 80%`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#f5dafb` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#000000` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#ffffff` | `var(--normal-bg)` in `:root` |
| **Interactive Accent / Highlight** | `#e1002d` | `.ytp-settings-button.ytp-hdr-qu... { background-color: #e1002d }` |
| **Secondary / Muted Copy** | `#491237` | live computed `nav` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#93ceec` | `.os-window--babyblue { border-color: #93ceec }` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--background` | `290 80% 92%` | Canvas / Surface Token |
| `--foreground` | `320 60% 18%` | Typography Ink Token |
| `--card` | `0 0% 100%` | Dimension / Scale Token |
| `--card-foreground` | `320 60% 18%` | Typography Ink Token |
| `--popover` | `0 0% 100%` | Dimension / Scale Token |
| `--popover-foreground` | `320 60% 18%` | Typography Ink Token |
| `--primary` | `330 95% 60%` | Brand / Palette Token |
| `--primary-foreground` | `0 0% 100%` | Typography Ink Token |
| `--secondary` | `280 85% 78%` | Brand / Palette Token |
| `--secondary-foreground` | `320 60% 18%` | Typography Ink Token |
| `--muted` | `320 60% 95%` | Dimension / Scale Token |
| `--muted-foreground` | `320 25% 45%` | Typography Ink Token |
| `--accent` | `195 90% 75%` | Brand / Palette Token |
| `--accent-foreground` | `320 60% 18%` | Typography Ink Token |
| `--destructive` | `0 84% 60%` | Dimension / Scale Token |
| `--destructive-foreground` | `0 0% 100%` | Typography Ink Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.lenis> — `rozaliabomawrites-com`)**:
   - Landmark `<header class="lenis">` (`1440x68px`) hosting `Rozalia Boma — Multicultural Romance` navigation (`Home · Author · Books · Blog · Guestbook`), DOM attributes (`data-discover="true"`, `data-discover="true"`, `data-discover="true"`, `data-discover="true"`), and stylesheet rule `body { margin:0;line-height:inherit }`.
2. **Hero Stage & Focal Lead (<section.fixed> — `Rozalia Boma — writing multicultur`)**:
   - Landmark `<section class="fixed">` presenting display lead `Rozalia Boma — writing multicultural romances` and copy excerpt *"ROZALIA BOMA WRITES IS LOADING"* over `#f5dafb` canvas and `#000000` ink.
3. **Primary Showcase & Content Grid (<section.top-0> — `ROZALIA BOMA WRITES IS LOADING`)**:
   - Landmark `<section class="top-0">` rendering section `ROZALIA BOMA WRITES IS LOADING` with copy *"w r i t i n g m u l t i c u l t u r a l"*, asset references (`holo-sky-bg-C4iYYOxV.webp`, `fonts.googleapis.com`, `fonts.gstatic.com`, `sykz-yx0lLcxQaSIhS23-w.woff2`), and grid rule `small { font-size:80% }`.
4. **Interactive Detail & Feature Matrix (<section.flex> — `w r i t i n g m u l t i c u l t u `)**:
   - Landmark `<section class="flex">` framing `w r i t i n g m u l t i c u l t u r a l` and `I'm Polish Nigerian , soon moving out of Hong Ko` (*"I'm Polish Nigerian , soon moving out of Hong Kong to go back to "*) with `#ffffff` surface cards, `#e1002d` accents, and `sub { bottom:-.25em }`.
5. **Colophon & Global Directory Footer (<footer.max-h-screen> — `https://rozaliabomawrites.com/`)**:
   - Landmark `<footer class="max-h-screen">` anchoring `Rozalia Boma — Multicultural Rom` footer links (`Home · Author · Books · Blog · Guestbook`), copy *"I write multicultural YA romances that feature sports and ST"*, and `#93ceec` structural dividers.
