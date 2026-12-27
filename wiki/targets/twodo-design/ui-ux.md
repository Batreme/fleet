---
title: "UI & UX Architecture: twodo-design"
date: 2026-12-27
captured_at: 2026-12-27
status: analyzed
capture: live
capture_tier: tier1_fast
http_status: 200
---

# UI & UX Architecture: twodo-design

## Overview & Design Identity
- **Target**: `twodo-design` (**Two-Do**)
- **Production URL**: [https://twodo.design](https://twodo.design)
- **Capture Provenance**: `capture: live` (`tier1_fast`, HTTP `200`, Desktop `1280×6624px`, Mobile `390×2616px`)
- **Visual Archetype**: High-Contrast Obsidian / Atmospheric Design System (`#1b1815` canvas, `#ffffff` ink, `#b8842a` accent)
- **Summary**: Two-Do case study: a voice-first, shared to-do app for couples, where an AI agent does the legwork and nothing happens until you both agree.
- **Total Clean CSS Variables Extracted**: `19` (curated live-grounded set below)

---

## Typography & Hierarchy
- **Display Font Stack**: `Fraunces`
- **Body Font Stack**: `Manrope`
- **Monospace / Technical Font Stack**: `IBM Plex Mono`
- **Hero Display (`H1`)**: live computed `h1` (`font-size: 105.6px`, `line-height: 100.32px`, `font-weight: 300`, `letter-spacing: -3.696px`); rule `h1` (`font-size: clamp(3.2rem, 7.4vw, 6.6rem)`, `line-height: 0.95`, `letter-spacing: -0.035em`, `font-weight: 300`)
- **Section Heading (`H2`)**: live computed `h2` (`font-size: 57.6px`, `line-height: 60.48px`, `font-weight: 380`, `letter-spacing: -1.152px`); rule `h2` (`font-size: clamp(2.2rem, 4vw, 3.6rem)`)
- **Body Copy**: live computed `body` (`font-size: 17px`, `line-height: 27.2px`, `font-weight: 400`); rule `body` (`font-size: 17px`, `line-height: 1.6`)
- **Metadata & Labels**: live computed `nav/a` (`font-size: 13.76px`, `line-height: 22.016px`, `font-weight: 600`); rule `.mono` (`font-size: 0.72rem`, `letter-spacing: 0.12em`)

---

## Semantic Color System (Live-Computed & Source-Grounded)
| Semantic Role | Ground-Truth Value | Extracted Live / CSS Source |
|---|---|---|
| **Primary Canvas Substrate** | `#1b1815` | live computed `body` `background-color` (`computed_styles.json`) |
| **Primary Typography Ink** | `#ffffff` | live computed `html` `color` (`computed_styles.json`) |
| **Elevated Surface / Card Substrate** | `#0b0a09` | `.island { background: #0b0a09 }` |
| **Interactive Accent / Highlight** | `#b8842a` | `var(--glow)` in `:root` |
| **Secondary / Muted Copy** | `#b3aa9a` | live computed `nav` `color` (`computed_styles.json`) |
| **Structural Hairline Border** | `#494644` | `.demo-close { border: #494644 }` |
| **Variable Token (`--bg`)** | `#f6f2e9` | `var(--bg)` in `:root` |
| **Variable Token (`--bg-deep`)** | `#efe9dc` | `var(--bg-deep)` in `:root` |
| **Variable Token (`--ink`)** | `#211d18` | `var(--ink)` in `:root` |
| **Variable Token (`--ink-soft`)** | `#57524a` | `var(--ink-soft)` in `:root` |
| **Variable Token (`--ink-faint`)** | `#6e685a` | `var(--ink-faint)` in `:root` |
| **Variable Token (`--sage`)** | `#5c6e4e` | `var(--sage)` in `:root` |
| **Variable Token (`--peach`)** | `#c97a4a` | `var(--peach)` in `:root` |
| **Variable Token (`--sage-text`)** | `#4e6042` | `var(--sage-text)` in `:root` |
| **Variable Token (`--peach-text`)** | `#98552c` | `var(--peach-text)` in `:root` |
| **Variable Token (`--glow-text`)** | `#7f590f` | `var(--glow-text)` in `:root` |
| **Variable Token (`--heart`)** | `#c1633c` | `var(--heart)` in `:root` |

---

## Reverse-Engineered CSS Variables (Sanitized Ground Truth)
| Variable Name | Extracted Value | Semantic Role |
|---|---|---|
| `--bg` | `#f6f2e9` | Canvas / Surface Token |
| `--bg-deep` | `#efe9dc` | Canvas / Surface Token |
| `--surface` | `rgba(33, 29, 24, 0.04)` | Canvas / Surface Token |
| `--border` | `rgba(33, 29, 24, 0.12)` | Elevation / Border Token |
| `--border-soft` | `rgba(33, 29, 24, 0.07)` | Elevation / Border Token |
| `--ink` | `#211d18` | Typography Ink Token |
| `--ink-soft` | `#57524a` | Typography Ink Token |
| `--ink-faint` | `#6e685a` | Typography Ink Token |
| `--sage` | `#5c6e4e` | Color / Atmospheric Token |
| `--peach` | `#c97a4a` | Color / Atmospheric Token |
| `--glow` | `#b8842a` | Color / Atmospheric Token |
| `--sage-text` | `#4e6042` | Typography Ink Token |
| `--peach-text` | `#98552c` | Typography Ink Token |
| `--glow-text` | `#7f590f` | Typography Ink Token |
| `--heart` | `#c1633c` | Color / Atmospheric Token |
| `--orb-a` | `rgba(140, 171, 123, 0.34)` | Color / Atmospheric Token |

---

## Structural DOM Landmarks (`dom.html`)
1. **Brand Header & Navigation Bar (<header.bar> — `twodo-design`)**:
   - Landmark `<header class="bar">` (`1440x79px`) hosting `Two-Do` navigation (`The idea · Moments · System`), DOM attributes (`data-theme="dark"`, `data-action="capture"`, `data-arg="checkup"`, `data-title="Say it out loud"`), and stylesheet rule `html { scroll-behavior: smooth; overflow-x: clip; }`.
2. **Hero Stage & Focal Lead (<section.hero> — `The to-do list built for two.`)**:
   - Landmark `<section class="hero">` presenting display lead `The to-do list built for two.` and copy excerpt *"A PRODUCT CONCEPT · 2026"* over `#1b1815` canvas and `#ffffff` ink.
3. **Primary Showcase & Content Grid (<section.idea> — `The to- do list built for two.`)**:
   - Landmark `<section class="idea">` rendering section `The to- do list built for two.` with copy *"A product concept · 2026"*, asset references (`fonts.googleapis.com`, `fonts.gstatic.com`, `css2`, `demo.mp4`), and grid rule `button { font-family: inherit; }`.
4. **Interactive Detail & Feature Matrix (<section.wordmark> — `A product concept · 2026`)**:
   - Landmark `<section class="wordmark">` framing `A product concept · 2026` and `Two-Do is a shared home for a couple's projects.` (*"Two-Do is a shared home for a couple's projects. Say what needs d"*) with `#0b0a09` surface cards, `#b8842a` accents, and `.skip:focus { top: 16px; }`.
5. **Colophon & Global Directory Footer (<footer.credits> — `https://twodo.design`)**:
   - Landmark `<footer class="credits">` anchoring `Two-Do` footer links (`The idea · Moments · System`), copy *"The phone on the right is live — tap anything"*, and `#494644` structural dividers.
