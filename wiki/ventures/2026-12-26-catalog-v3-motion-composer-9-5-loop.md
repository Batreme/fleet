---
title: "Venture: Catalog v3 Hygiene, Dynamic Hero Motion Backfill & 9.5+ Framer Motion Prompt Composer Loop"
date: 2026-12-26
status: completed
branch: feat/catalog-v3-motion-composer
repositories:
  - Batreme/reverse-harness
  - Batreme/fleet
tags:
  - venture
  - ui-prompt-composer
  - catalog-v3
  - framer-motion
  - behavioral-capture
outcome_summary: "Audited all 575 targets, backfilled v3 token/motion hygiene across all 435 live blueprints (25.0/25.0, C13 max Jaccard 0.201), upgraded the Framer Motion + dynamic hero prompt composer with a live-site feedback loop (22/22 tests PASS), and verified 4 diverse Next.js 15 + Framer Motion websites at 9.70–9.77/10."
---

# Venture: Catalog v3 Hygiene, Dynamic Hero Motion Backfill & 9.5+ Framer Motion Prompt Composer Loop

## Context & Desired Outcome
- **Problem / Goal**: Audit all 575 cataloged targets in the Fleet knowledge base for systemic token, contrast, font, script-leak, and false Three.js/WebGL claims; backfill dynamic `0ms–900ms` hero choreography across all 435 live blueprints; upgrade the `ui-prompt-composer` engine and playbooks to synthesize `>= 9.5/10` Framer Motion (`motion/react`) Master UI Generation Prompts with creative multi-reference remixing; and validate end-to-end prompt quality by building and inspecting 4 diverse live Next.js 15 + Framer Motion websites outside `/fleet`.
- **Target Outcome**:
  - `435/435` live blueprints pass strict `25.0/25.0` evaluation with `C13` Section `#7` Jaccard `<= 0.30` and `140/140` blocked targets C15-clean.
  - All 4 diverse benchmark Master Prompts score `>= 9.50/10` (no dimension `< 9.0`, 7/7 hard gates PASS) on Part A.
  - All 4 live Next.js 15 + Framer Motion websites (built strictly outside `/fleet`) pass headless Chromium (`1440×900` & `390×844`) + visual screenshot verification at `>= 9.50/10` on Part B.
  - Lessons from live website verification fed back into `prompt_composer.py` and re-verified green (`22/22` unit tests PASS).

## Approach Taken

### 1. 575-Target Audit & 435-Blueprint v3 Hygiene + Dynamic Hero Motion Backfill
- **Future-Crawl Capture Fixes (`reverse-harness/src/reverse_harness/behavioral_capture.py`, `run_all_rounds.py`)**:
  - Upgraded `SCROLL_LIB_DETECT_JS` to accurately detect Framer Motion (`[data-framer-appear-id]`, `[data-projection-id]`, `[data-framer-name]`, `[data-framer-component-type]`, `window.__FRAMER_MOTION__`, `framer-motion`/`motion/react`) and eliminate bare `"three"` substring false positives (requiring `window.THREE`, `canvas[data-engine*="three"]`, or `three.*.js`/`@react-three` plus visible `<canvas>`).
  - Added hero-stage telemetry (`heroHeight`, `hasHeroVideo`, `hasHeroCanvas`, `hasHeroSvg`, `h1FontSizePx`) to `STEP_TELEMETRY_JS`.
  - Added `is_genuine_preloader_block()` and `refine_behavioral_block_reason()` guards so rich HTTP 200 renders are not falsely flagged as blocked by benign UI copy.
- **Deterministic Catalog v3 Backfill (`reverse-harness/scripts/backfill_catalog_v3.py`, `fleet/wiki/targets/*`)**:
  - Eliminated false `Three.js / WebGL Canvas Pipeline` claims (**185 → 0**).
  - Resolved WCAG AA primary ink contrast failures `< 4.5:1` (**4 → 0**), low-contrast secondary copy `< 3.0:1` (**122 → 0**), invisible hairline borders `< 1.12:1` (**45 → 0**), leaked browser/error/cookie accents (**85 → 0**), low-contrast accents `< 3.0:1` (**130 → 0**), `surface == ink` inversions (**10 → 0**), and desktop `modal_luma` polarity archetype mismatches (**53 → 0**).
  - Cleaned emoji/hash display & body fonts (**13 → 0**), unresolved `var(--...)` radii (**129 → 0**), scientific-notation/int32 radii (**20 → 0**), cookie-widget radii (**2 → 0**), Bootstrap/Tailwind/cookie `:root` pollution (**15 → 0**), analytics/tracker leaks (**55 → 0**), collapsed H1s `< 24px` (**52 → 0**), template H1 placeholders (**1 → 0**), nested broken backticks in Section `#7` (**435 → 0**), Section 5 CSS/widget selector debris (**204 → 0**), and `transition: none`/`0s` entries (**58 → 0**).
  - Backfilled target-interpolated, C13-safe Section `#7` Dynamic Hero Entry (`0ms–900ms`) & Motion Choreography specs across **435/435 (100%)** live blueprints and added honest `capture_quality_note` provenance flags on **27** low-signal/blank hero step-01 live captures.

### 2. Framer Motion Prompt Composer Upgrades & Playbooks
- **Composer Engine (`reverse-harness/src/reverse_harness/prompt_composer.py`, `cli.py`, `tests/test_prompt_composer.py`)**:
  - Re-indexed all 435 cleaned live blueprints into `storage/prompt_composer.sqlite` (`target_profiles = 435`, `vec_profiles = 435`, `PRAGMA integrity_check = ok`).
  - Added calibrated Framer Motion (`motion/react`) spring/scroll choreography, multi-engine selection (`framer-motion`, `framer-lenis`, `r3f-framer`, `gsap-lenis`, `css-scroll`, `css-minimal`), dynamic `0ms–1200ms` hero timelines, 8 spatial layout archetypes, and multi-reference creative remixing.
- **Playbooks & Skill (`fleet/wiki/playbooks/`, `fleet/skills/ui-prompt-composer/SKILL.md`)**:
  - Authored [motion-and-hero-choreography](../playbooks/motion-and-hero-choreography.md) and updated the 4 existing playbooks + `skills/ui-prompt-composer/SKILL.md` to align with v3 motion choreography and creative remix guidelines.

### 3. Live-Site Feedback Loop
- During live Next.js 15 + Framer Motion verification, builders and verifiers surfaced three high-leverage refinements that were fed directly back into `prompt_composer.py` and validator tests:
  1. **`useReducedMotion()` pairing**: `<MotionConfig reducedMotion="user">` collapses transform travel but retains `delayChildren`/opacity duration unless paired with `useReducedMotion()` swapping transitions to `{ delay: 0, duration: 0.15 }` with zero stagger. Now mandated in Section 6 and enforced by `validate_composed_prompt`.
  2. **Optical-header gradient scrim**: `full-bleed-optical-frame` hero specs and `tectonic-architectural-grid` nav chrome now require a calibrated top gradient scrim (`rgba(0,0,0,0.32) → transparent` over the top 22% of the hero, `pointer-events: none`) ensuring `>= 4.5:1` header readability.
  3. **Refined-tier hero calibration**: Refined motion tiers (`03`, `04`) use masked H1 `y: "44%"`, `delayChildren: 0.18`, stagger `0.05` (`180ms–680ms` beat, settling within `950ms`) for an unmistakable early-vs-settled entrance while keeping expressive/cinematic tiers at `y: "105%"`, `delayChildren: 0.14`.

## Final Outcome & Verification

### Harness, Catalog & Repo Boundary Checks
- **Unit test suite** (`.venv/bin/python -m unittest discover -s tests -v`): **`22/22` OK** (including `test_markdown_links_and_anchors` and `test_repo_boundary_and_relative_symlinks`).
- **Strict catalog evaluation** (`.venv/bin/python evaluate_batch.py --all --strict`): **`435/435` at `25.0/25.0`** (`Avg: 25.0/25.0`, Warnings dropped **89 → 38**), **Blocked C15 Audit**: `140/140` clean, **Global Duplicate PNG Hashes**: `0`.
- **C13 Section `#7` Jaccard**: max 10-peer slice = **`0.169`**, max global `435×435` = **`0.201`** (strictly `<= 0.30`).
- **Repository boundary**: Zero Python/JS/TS/app files inside `/root/projects/fleet`; all 4 verification websites were built strictly outside `/fleet` in `/root/projects/composer-test-sites/`.

### Part A — Master Prompt Verification (Post-Feedback Loop, Bar `>= 9.50/10`)
| Prompt | Hard Gates | A1 Grounding | A2 Hero/Motion | A3 Type/WCAG | A4 Layout | A5 Originality | Weighted | Verdict |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| `01_design_studio.md` | PASS (7/7) | 9.6 | 9.8 | 9.5 | 9.6 | 9.6 | **9.63** | **PASS** |
| `02_ai_robotics.md` | PASS (7/7) | 9.7 | 9.9 | 9.8 | 9.6 | 9.7 | **9.76** | **PASS** |
| `03_luxury_ceramics.md` | PASS (7/7) | 9.7 | 9.7 | 9.7 | 9.6 | 9.6 | **9.67** | **PASS** |
| `04_swiss_architecture.md` | PASS (7/7) | 9.6 | 9.8 | 9.5 | 9.7 | 9.7 | **9.67** | **PASS** |

### Part B — Live Next.js 15 + Framer Motion Website Verification (`1440×900` & `390×844` Chromium + Visual Inspection)
| Case | Brand & Location (Outside `/fleet`) | Hard Gates | B1 Craft | B2 Hero/Motion | B3 Type/WCAG | B4 Layout/Mobile | B5 Originality | Weighted | Verdict |
| :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| **Case 1** | **KADENZ Studio** (`/root/projects/composer-test-sites/01-design-studio`) | PASS (7/7) | 9.8 | 9.7 | 9.8 | 9.5 | 9.8 | **9.73** | **PASS** |
| **Case 2** | **Kaldor Autonomous** (`/root/projects/composer-test-sites/02-ai-robotics`) | PASS (7/7) | 9.8 | 9.8 | 9.8 | 9.6 | 9.8 | **9.77** | **PASS** |
| **Case 3** | **Atelier Marne** (`/root/projects/composer-test-sites/03-luxury-ceramics`) | PASS (7/7) | 9.9 | 9.7 | 9.8 | 9.5 | 9.9 | **9.77** | **PASS** |
| **Case 4** | **Keller & Mattioli Architektur & Raumforschung** (`/root/projects/composer-test-sites/04-swiss-architecture`) | PASS (7/7) | 9.8 | 9.7 | 9.8 | 9.3 | 9.8 | **9.70** | **PASS** |

## Reusable Lessons
- **Always pair `<MotionConfig reducedMotion="user">` with `useReducedMotion()`**: Relying on `<MotionConfig>` alone suppresses spatial travel while still leaving staggered `delayChildren` and opacity waits active.
- **Guard optical hero headers with a subtle top gradient scrim**: Full-bleed photographic or architectural hero frames need an explicit `rgba(0,0,0,0.32) → transparent` scrim across the top 22% (`pointer-events: none`) to guarantee `>= 4.5:1` nav contrast across varying plate luminances.
- **Avoid substring heuristics when detecting WebGL/Three.js**: Bare `"three"` matches unrelated script names and copy; require explicit runtime/DOM signals (`window.THREE`, `canvas[data-engine*="three"]`, or `three.*.js`/`@react-three` + visible `<canvas>`).
- **Relevant Playbook**: [motion-and-hero-choreography](../playbooks/motion-and-hero-choreography.md)
