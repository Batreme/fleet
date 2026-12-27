---
title: "Playbook: Motion Physics, Framer Motion & Dynamic Hero Choreography"
date: 2026-12-23
tags:
  - playbook
  - motion
  - framer-motion
  - hero-choreography
  - scroll-physics
  - anti-ai-slop
  - creative-remix
summary: "Production-grade reference playbook for dynamic hero choreography (0ms-1200ms timelines), idiomatic Framer Motion (motion/react) spring & scroll recipes, multi-engine motion selection, mobile coarse-pointer & reduced-motion degradation, and anti-clone creative remix synthesis."
---

# Playbook: Motion Physics, Framer Motion & Dynamic Hero Choreography

## Overview

Static centered headlines with generic fade-ins, untuned bouncy springs, scroll-hijacking wheels, and single-reference template clones are the clearest tells of AI-generated web interfaces. Production studio work treats motion as **calibrated spatial physics**: every hero entry obeys an explicit `0ms–1200ms` timeline, every interactive state settles with domain-matched spring damping, every scroll transform stays strictly on the GPU compositor thread, and every experience degrades cleanly for coarse touch pointers and `prefers-reduced-motion: reduce`.

This playbook synthesizes verified telemetry from top live `behavioral_journey_v2` targets in the Fleet catalog:

- **Framer Motion & Hybrid Kinetic Catalog Exemplars**:
  - [360lexingtonave-com](../targets/360lexingtonave-com/overview.md) — Architectural commercial showcase (`Lenis` + `Framer Motion`, 8 keyframes, 100% scroll coverage).
  - [stateofaidesign-com](../targets/stateofaidesign-com/overview.md) — Editorial research report (`Framer Motion`, light substrate, chaptered reveal rhythm).
  - [www-flatlineagency-com](../targets/www-flatlineagency-com/overview.md) — Creative commerce studio (`Framer Motion`, structured card/filter micro-physics).
  - [www-velaaprivateisland-com](../targets/www-velaaprivateisland-com/overview.md) — Quiet luxury hospitality (`Framer Motion`, silk deceleration, full-bleed plates).
  - [www-casamomo-at](../targets/www-casamomo-at/overview.md) — Dark boutique hospitality (`Lenis` + `Framer Motion`, masked editorial transitions).
  - [www-designbomb-it](../targets/www-designbomb-it/overview.md) — Creative festival (`Lenis` + `Framer Motion` + `WebGL/Canvas`, multi-plane kinetic stage).
  - [www-gravelleduparc-com](../targets/www-gravelleduparc-com/overview.md) — Editorial event showcase (`Lenis` + `GSAP/ScrollTrigger` + `Framer Motion`).
  - [equitifyasset-com](../targets/equitifyasset-com/overview.md) — Financial platform (`Lenis` + `Framer Motion`, crisp structured section reveals).
  - [untitledfilm-framer-website](../targets/untitledfilm-framer-website/overview.md) — Dark film/director showcase (`Lenis` + `Framer Motion`, optical framing).
- **Cross-Engine Hero, Scroll & Spatial Craft References (Live `behavioral_journey_v2`)**:
  - [twohalves-co](../targets/twohalves-co/overview.md) — Dual-tone split hero, `cubic-bezier(0.22, 1, 0.36, 1)` settle curve.
  - [microdose-studio](../targets/microdose-studio/overview.md) — Kinetic studio pacing (`Lenis` + `GSAP/ScrollTrigger`, `cubic-bezier(0.22, 1, 0.36, 1)`).
  - [preymaker-com](../targets/preymaker-com/overview.md) — Cinematic VFX grid (`cubic-bezier(0.19, 1, 0.22, 1)`, 12-column editorial rhythm).
  - [arcteryx-com_us-en-explore-system0](../targets/arcteryx-com_us-en-explore-system0/overview.md) — Pinned scroll track math & intro replay-fatigue suppression.
  - [www-anduril-com](../targets/www-anduril-com/overview.md) — WebGL spatial cockpit under `pointer-events: none` telemetry HUD.
  - [pda-archi_en](../targets/pda-archi_en/overview.md) — `Lenis` architectural cadence (`cubic-bezier(0.23, 1, 0.32, 1)`), dual Grid/Tabular archive.
  - [errormade-tech](../targets/errormade-tech/overview.md) — Dark mathematical grid + `Lenis` + `cubic-bezier(0.22, 1, 0.36, 1)`.
  - [www-plugandplaydesign-co-uk](../targets/www-plugandplaydesign-co-uk/overview.md) — Strict `prefers-reduced-motion: reduce` discipline & chunked hero media.
- **Historical Qualitative Dossiers *(archived structural references; currently `status: blocked` and excluded from live retrieval)***:
  - [stillform-homes](../targets/stillform-homes/overview.md) — Full-bleed optical frame with `mix-blend-mode: difference` header.
  - [www-romainavalle-dev](../targets/www-romainavalle-dev/overview.md) — Floating bottom pill navigation dock & canvas footer stage.
  - [recurziv-com](../targets/recurziv-com/overview.md) — `55vw` slide-over case-study inspection drawer.

---

## 1. Dynamic Hero Section Archetypes & `0ms–1200ms` Entry Timelines

### 1.1 Six Dynamic Hero Composition Archetypes

Never collapse unrelated verticals into a generic centered headline + subcopy + two pill buttons. Select one of **six distinct hero archetypes** matched to vertical, polarity, mood, and motion tier:

| Archetype | Primary Verticals | Structural & Kinetic Signature |
| :--- | :--- | :--- |
| **`kinetic-editorial-stage`** | Design Studio, Creative Agency, Portfolio | `min-h-[100svh]` asymmetric 12-col stage: oversized masked display `H1` spanning cols `1–8`, floating kinetic showcase/reel frame in cols `9–12`, hairline coordinate index in corners, fine-pointer magnetic primary CTA, and minimal scroll cue. |
| **`dual-tone-split-hero`** | Brand Studio, Editorial, Architecture | `50/50` or `58/42` vertical tectonic split (`--canvas-bg` vs inverted `--ink-primary` or `--surface-elevated`) divided by a `1px` animated seam; opposing typographic lead and focal visual frame that counter-translate subtly (`±4%` Y) on scroll. |
| **`webgl-spatial-cockpit`** | AI, Robotics, Hardware, Experimental | Multi-plane spatial layering: `z-0` full-bleed interactive Three.js / Canvas stage, `z-10 pointer-events-none` monospace telemetry HUD with corner reticles & live coordinate/FPS readout, `z-20 pointer-events-auto` mode switcher & primary CTA. |
| **`atelier-product-spotlight`** | Luxury E-Commerce, Fashion, Ceramics, Hospitality | Asymmetric `min-h-[90svh]` showcase pairing serene editorial serif display with an aspect-ratio-locked (`3:4` or `4:5`) tactile hero frame, floating material/edition spec tag, subtle hover optical zoom (`scale: 1 -> 1.035`), and a single high-contrast primary action. |
| **`full-bleed-optical-frame`** | Photography, Film, Culture & Art | Edge-to-edge `100svh` visual plate under a transparent `mix-blend-mode: difference` floating header backed by a calibrated top gradient scrim (`linear-gradient(to bottom, rgba(0,0,0,0.32) 0%, rgba(0,0,0,0) 22%)`, `pointer-events: none`) for `>= 4.5:1` header contrast, bottom monospace plate index (`01 / 06`, location/medium, scroll scrub bar), and cross-fading focal frame switcher. |
| **`interactive-telemetry-stage`** | SaaS, Developer Tools, Fintech | Structured 12-col split/bento hero: crisp value-proposition `H1` + primary/secondary actions on cols `1–6` paired with a live, stateful interactive mini-workbench on cols `7–12` (`layoutId` mode tabs, tabular-nums metrics — zero static screenshot mockups). |

### 1.2 Decoupling Visual Minimalism from Motion Tier (4-Tier Physics Model)

Aesthetic minimalism (`"minimal editorial ceramics"`, `"austere Swiss architecture"`) is a **visual mood**, not a mandate for dead static HTML. Separate motion intensity cleanly into four tiers:

| `motion_tier` | Trigger Intent | Hero & Scroll Choreography Policy |
| :--- | :--- | :--- |
| **`none`** | Explicit `"zero motion"`, `"no animation"`, `"static"`, `"motionless"`, `"reduced motion"` | Immediate `opacity: 1` paint; zero parallax, zero spring sweeps, zero smooth-scroll libraries; subtle `<= 150ms` CSS opacity/color hover feedback only. |
| **`refined`** | `"minimal"`, `"minimalist"`, `"quiet"`, `"calm"`, `"austere"`, `"subtle motion"` | Silky damped Framer Motion micro-physics (`SPRING_SILK` / `SPRING_CRISP`, short `0.7×` entry timeline, `8px–12px` masked lift, `layoutId` filter pills, animated drawers) with **zero parallax (`±5%` travel banned)** and **zero scroll-jacking**. |
| **`expressive`** | Default modern studios, agencies, SaaS, editorial, `"dynamic hero"`, `"framer motion"` | Full `0ms–1200ms` staged hero entry, masked line-stagger `H1`, scroll-linked hero exit (`0% → 18%`), `useScroll` reading progress + subtle bounded media travel (`±5%`), `layoutId` shared elements, magnetic fine-pointer CTA. |
| **`cinematic`** | `"cinematic"`, `"immersive"`, `"3D"`, `"WebGL"`, `"interactive showcase"` | Expressive choreography plus interactive 3D/Canvas focal stage (`z-0`), pinned multi-chapter scroll tracks (`240vh` CSS sticky containers), and replay-fatigue suppression (`sessionStorage`). |

### 1.3 Mandatory `0ms–1200ms` Hero Entry Choreography Timeline

Every `refined`, `expressive`, and `cinematic` hero must obey an explicit beat-by-beat entry sequence so elements settle purposefully within `1.2s` without delaying Largest Contentful Paint (LCP):

| Window | Visual Layer | `expressive` / `cinematic` Spec | `refined` Spec |
| :--- | :--- | :--- | :--- |
| **`0ms–120ms`** | Canvas & Hairline Guides | Immediate `--canvas-bg` paint (zero white flash); `1px` structural guide rules draw via `scaleX: 0 -> 1` (`transformOrigin: "left"`, `0.55s`, `[0.22, 1, 0.36, 1]`). | Instant substrate and static hairlines (zero entrance delay). |
| **`100ms–320ms`** | Header & Index Eyebrow | Single-row fixed header (`64px`) & monospace coordinate eyebrow lift in (`opacity: 0 -> 1`, `y: 10px -> 0`). | Gentle opacity fade (`0.35s`, `y: 6px -> 0`). |
| **`180ms–720ms`** | Kinetic Display `H1` | Masked line-by-line reveal inside `overflow: hidden` wrappers: `y: "105%" -> "0%"` (or `clipPath: "inset(0 0 100% 0)" -> "inset(0 0 0% 0)"`), `delayChildren: 0.14`, stagger `0.07s` per line, `0.72s`, ease `[0.22, 1, 0.36, 1]`. **LCP Guard**: first line is rendered immediately in DOM (never `display: none` or hydration-blocked splash preloader). | Calm masked lift (`180ms–680ms` beat: `y: "44%" -> "0%"`, `opacity: 0 -> 1`, `delayChildren: 0.18`, stagger `0.05s`, `0.56s`, settling within `950ms`). |
| **`340ms–900ms`** | Focal Media / Canvas Stage | Curtain reveal `clipPath: "inset(6% 0 0 0)" -> "inset(0% 0 0 0)"` paired with optical settle `scale: 1.06 -> 1.0` (`0.85s`, `[0.22, 1, 0.36, 1]`) inside an explicit aspect-ratio-locked container (zero CLS). | Smooth opacity & subtle settle (`scale: 1.025 -> 1.0`, `0.65s`). |
| **`520ms–1020ms`** | Primary CTA & Subcopy / Telemetry | Staggered entrance (`y: 16px -> 0`, `opacity: 0 -> 1`, calibrated spring `{ stiffness: 260, damping: 28 }`). | Opacity + `8px` lift (`0.4s`, `SPRING_SILK`). |
| **`900ms–1200ms`** | Idle → Scroll Handoff | Fine-pointer idle interactions activate (magnetic CTA `±8px` via `useSpring`, subtle focal pointer tilt/drift `±10px`, or slow shader drift). Once `scrollY > 24px`, idle offset yields smoothly to scroll-linked exit transforms. | No ambient idle loop; motion responds solely to direct hover, focus, or click. |

### 1.4 Scroll-Linked Hero Exit (`0% → 18%`) & Repeat-Visit Guard

- **Hero Exit Mechanics (`expressive` / `cinematic`)**: Bind `useScroll({ target: heroRef, offset: ["start start", "end start"] })` strictly to GPU-composited properties:
  - Focal media/stage inside `overflow-hidden`: `y: [0, 72]` (`px`) and `scale: [1, 1.05]`.
  - Headline column: upward drift `y: [0, -32]` and `opacity: [1, 0.25]`.
  - Fixed header: past `scrollY > 40px`, reveal `1px solid var(--hairline-border)` bottom rule and subtle translucent backdrop tint (except `full-bleed-optical-frame` / `tectonic-architectural-grid`, which preserve transparent `mix-blend-mode: difference` backed on full-bleed plates by a calibrated top gradient scrim `rgba(0,0,0,0.32) → transparent` over the top `22%` with `pointer-events: none`).
- **Intro Replay-Fatigue Guard**: For long cinematic intros (pattern from `arcteryx-com_us-en-explore-system0`), store `sessionStorage.setItem("hero-intro-seen", "1")` and fast-forward entry delays (`0.2×`) on in-session back-navigation.

---

## 2. Framer Motion (`motion/react`) Choreography Recipes

### 2.1 Calibrated Spring Presets & Measured Easing Curves

Never leave Framer Motion on untuned defaults or cartoon bounce. Pair calibrated spring presets with measured cubic-bezier curves extracted from live catalog benchmarks:

```ts
// lib/motion.ts — Calibrated Framer Motion physics tokens
export const EASE_OUT_QUART = [0.22, 1, 0.36, 1] as const;     // twohalves-co, microdose-studio, errormade-tech
export const EASE_OUT_EXPO  = [0.19, 1, 0.22, 1] as const;     // preymaker-com, www-ouiwill-com
export const EASE_ARCHITECT = [0.23, 1, 0.32, 1] as const;     // pda-archi_en

// Architectural / Swiss / Hardware / AI — crisp settle, zero overshoot
export const SPRING_CRISP = { type: "spring", stiffness: 320, damping: 34, mass: 0.9 } as const;

// Editorial / Luxury / Ceramics / Photography — weighted silk deceleration
export const SPRING_SILK = { type: "spring", stiffness: 180, damping: 28, mass: 1.0 } as const;

// Kinetic Studio / Agency / Expressive — lively tactile snap
export const SPRING_TACTILE = { type: "spring", stiffness: 260, damping: 24, mass: 0.85 } as const;

// Playful — ONLY when the brief explicitly requests playful/bouncy energy
export const SPRING_PLAYFUL = { type: "spring", stiffness: 380, damping: 20, mass: 0.8 } as const;
```

### 2.2 Global Root Accessibility & Typed Hero Masked Line-Stagger `variants`

Wrap the application shell once in `<MotionConfig reducedMotion="user">` so every descendant `motion.*` node neutralizes positional travel automatically. Because `<MotionConfig>` alone preserves `delayChildren`, `staggerChildren`, and opacity durations, **always pair it with `useReducedMotion()`** to swap hero/variant transitions to `{ delay: 0, duration: 0.15 }` with zero stagger:

```tsx
"use client";
import { MotionConfig, motion, useReducedMotion, type Variants } from "motion/react";
import { EASE_OUT_QUART } from "@/lib/motion";

export function MotionRoot({ children }: { children: React.ReactNode }) {
  return <MotionConfig reducedMotion="user">{children}</MotionConfig>;
}

export function KineticHeroHeadline({ lines }: { lines: string[] }) {
  const reduce = useReducedMotion();

  const heroContainerVariants: Variants = {
    hidden: {},
    visible: {
      transition: reduce
        ? { staggerChildren: 0, delayChildren: 0 }
        : { staggerChildren: 0.07, delayChildren: 0.14 },
    },
  };

  const maskedLineVariants: Variants = {
    hidden: { y: reduce ? "0%" : "105%", opacity: 0 },
    visible: {
      y: "0%",
      opacity: 1,
      transition: reduce
        ? { delay: 0, duration: 0.15 }
        : { duration: 0.72, ease: EASE_OUT_QUART },
    },
  };

  return (
    <motion.h1
      variants={heroContainerVariants}
      initial="hidden"
      animate="visible"
      className="font-display tracking-tight leading-[0.96]"
    >
      {lines.map((line) => (
        <span key={line} className="block overflow-hidden pb-[0.06em]">
          <motion.span variants={maskedLineVariants} className="block will-change-transform">
            {line}
          </motion.span>
        </span>
      ))}
    </motion.h1>
  );
}
```

### 2.3 Scroll-Linked Reading Progress & Bounded Media Parallax (`useScroll` + `useTransform` + `useSpring`)

Attach scroll physics directly to MotionValues — never call `setState` inside a `scroll` event listener:

```tsx
"use client";
import { useRef } from "react";
import { motion, useScroll, useSpring, useTransform } from "motion/react";

export function ReadingProgressRail() {
  const { scrollYProgress } = useScroll();
  const scaleX = useSpring(scrollYProgress, { stiffness: 120, damping: 24, restDelta: 0.001 });
  return (
    <motion.div
      aria-hidden="true"
      style={{ scaleX, transformOrigin: "0%" }}
      className="fixed top-0 left-0 right-0 h-[1px] bg-[var(--accent-primary)] z-50 pointer-events-none"
    />
  );
}

// Expressive / Cinematic tiers ONLY (omit vertical travel on "refined" / "none")
export function ScrollMediaFrame({ children }: { children: React.ReactNode }) {
  const frameRef = useRef<HTMLDivElement>(null);
  const { scrollYProgress } = useScroll({
    target: frameRef,
    offset: ["start end", "end start"],
  });
  const y = useTransform(scrollYProgress, [0, 1], ["-5%", "5%"]);

  return (
    <div ref={frameRef} className="relative overflow-hidden aspect-[4/3]">
      <motion.div style={{ y }} className="h-[112%] -mt-[6%] w-full will-change-transform">
        {children}
      </motion.div>
    </div>
  );
}
```

### 2.4 Shared-Element `layoutId` Tabs, `<AnimatePresence mode="wait">` Drawers & `whileInView` Chapters

1. **Viewport Chapter Reveals (`amount: 0.2` Mandatory)**:
   - Always use `initial="hidden" whileInView="visible" viewport={{ once: true, amount: 0.2 }}`.
   - Never set `amount: 0.5` or higher: tall cards or multi-column chapters on `390×844` mobile viewports exceed `50%` of viewport height and remain permanently trapped at `opacity: 0`.
2. **Shared-Element `layoutId` Indicators**:
   - Wrap filter tabs, discipline switchers, or `[Elevation Grid] ↔ [Tabular Spec]` toggles in `<LayoutGroup>` and animate the active pill/underline via `layoutId="active-filter-pill"` with `transition={SPRING_CRISP}` or `SPRING_TACTILE`.
3. **Mount/Unmount Choreography (`<AnimatePresence mode="wait">`)**:
   - Drive mobile navigation drawers, `55vw` case-study inspection panels, and slide-over commerce bag drawers with `<AnimatePresence mode="wait">`, clean exit easing (`duration: 0.22, ease: EASE_OUT_QUART`), body scroll lock, focus restoration, and `Escape` key dismissal.
4. **Fine-Pointer Magnetic CTA & Tactile Press**:
   - Combine `whileHover={{ y: -2 }}` / `whileTap={{ scale: 0.98 }}` (`transition={SPRING_TACTILE}`) with optional `useMotionValue` + `useSpring` magnetic offset (`±8px`) gated strictly behind `window.matchMedia("(hover: hover) and (pointer: fine)")`.

### 2.5 Strict GPU-Only Compositor Mandate

- **Permitted Animated Properties**: `transform` (`x`, `y`, `scale`, `rotate`), `opacity`, and `clip-path`.
- **Prohibited Animated Properties on Scroll/Hover**: `width`, `height`, `top`, `left`, `margin`, `padding`, `font-size`, and `box-shadow`.
- Avoid blanket `transition: all` in CSS; enumerate explicit properties (e.g., `transition: transform 220ms var(--ease-reveal), opacity 220ms var(--ease-reveal), border-color 180ms ease`).
- Apply `will-change: transform` sparingly only to actively scrubbed layers; never slap `will-change` onto every card in a grid.

---

## 3. Scroll Choreography & Multi-Engine Selection Guidance

```mermaid
flowchart TD
    Brief["User Brief + Target Stack + Motion Tier"] --> TierCheck{"motion_tier == 'none'?"}
    TierCheck -->|Yes| CSSMin["css-minimal<br/>(Instant paint, <=160ms opacity hover)"]
    TierCheck -->|No| WebGLCheck{"wants_webgl == true?"}
    WebGLCheck -->|Yes| R3F["r3f-framer<br/>(z-0 Three.js/R3F Canvas + z-10/20 Framer Motion HUD)"]
    WebGLCheck -->|No| StackCheck{"Stack = React / Next.js?"}
    StackCheck -->|Yes| ScrollStyle{"Long editorial inertia requested?"}
    ScrollStyle -->|Yes| FramerLenis["framer-lenis<br/>(Framer Motion + Lenis RAF sync)"]
    ScrollStyle -->|No| FramerOnly["framer-motion<br/>(motion/react native useScroll + springs)"]
    StackCheck -->|No: Astro/Svelte/Vue/Vanilla| HeavyScroll{"Complex pinned timelines or GSAP requested?"}
    HeavyScroll -->|Yes| GSAPLenis["gsap-lenis<br/>(GSAP + ScrollTrigger + Lenis)"]
    HeavyScroll -->|No| CSSScroll["css-scroll<br/>(animation-timeline: view() + WAAPI + View Transitions)"]
```

### 3.1 Multi-Engine Pairing Decision Matrix

| `motion_engine` | When to Choose | Engineering Guardrails |
| :--- | :--- | :--- |
| **`framer-motion`** | Default for React / Next.js apps (`refined` or `expressive`). | Single runtime for hero entry, `useScroll` progress, `layoutId` shared elements, and `<AnimatePresence>` drawers. |
| **`framer-lenis`** | React / Next.js studios, luxury editorials, and long-scroll storytelling requesting inertial wheel glide. | Run Lenis inside a single RAF loop; disable Lenis automatically when `prefers-reduced-motion: reduce` is active; add `data-lenis-prevent` on scrollable drawers/modals; preserve native `position: sticky`. |
| **`r3f-framer`** | AI, robotics, hardware, spatial R&D, and WebGL showcases (`wants_webgl=True`). | Keep `<Canvas>` on `z-0` with clamped DPR (`[1, 1.75]`); overlay telemetry HUD at `z-10 pointer-events-none`; drive mode tabs, drawers, and hero type with Framer Motion on `z-20 pointer-events-auto`. |
| **`gsap-lenis`** | Explicit GSAP briefs, or Astro / SvelteKit / Nuxt / Vanilla JS sites needing pinned scrub choreography. | Use `gsap.context()` for clean teardown, `ScrollTrigger.matchMedia()` for mobile degradation, and CSS sticky tracks (`--pin-range: calc(var(--track-height) - 100svh)`) — never hijack raw `wheel` events. |
| **`css-scroll`** | Lightweight content/documentation apps wanting zero JS animation bundle. | Use CSS Scroll-Driven Animations (`animation-timeline: view()`) behind `@supports (animation-timeline: view())`, paired with progressive View Transitions API. |
| **`css-minimal`** | Explicit `motion_tier="none"` or ultra-austere static specs. | Zero scroll libraries, zero parallax, instant paint, `<= 160ms` color/opacity states only. |

---

## 4. Mobile Coarse-Pointer Degradation & Reduced-Motion Fallbacks

### 4.1 Mobile (`390×844`) & Coarse-Pointer Contract

1. **Pointer-Capability Gate**: Gate all magnetic CTAs, custom cursor reticles, and pointer-parallax layers behind `window.matchMedia("(hover: hover) and (pointer: fine)")`. Coarse touch pointers receive crisp `whileTap={{ scale: 0.98 }}` press feedback instead.
2. **Above-the-Fold Mobile Hero Budget**: Use `min-h-[86svh]` (never raw `100vh`, which clips beneath iOS Safari toolbars). Stack focal media cleanly beneath `H1` + primary CTA on `< 768px` so the headline, value proposition, and primary action sit unmistakably above the fold at `390×844`.
3. **Touch Targets & Zero Horizontal Overflow**: Enforce `>= 44×44px` interactive tap targets, `overflow-x: clip` (never `overflow-x: hidden` on ancestors of `position: sticky` elements!), and verify `document.documentElement.scrollWidth <= window.innerWidth` across `1440×900` and `390×844`.
4. **Low-Power / Mobile WebGL Fallback**: When `navigator.hardwareConcurrency <= 4`, `navigator.connection?.saveData === true`, or `(pointer: coarse)` matches a constrained GPU, swap heavy Three.js shaders for a crisp 2D `<canvas>` or GPU-lightweight animated SVG/CSS poster composition while preserving identical HUD controls.

### 4.2 Strict `prefers-reduced-motion: reduce` Guarantee

- Root `<MotionConfig reducedMotion="user">` disables positional transforms while keeping opacity state clarity; **mandatorily pair with `useReducedMotion()`** so reduced-motion users receive `{ delay: 0, duration: 0.15 }` with zero `delayChildren` / `staggerChildren` wait.
- Pair with a CSS fallback rule disabling non-essential keyframe loops and smooth-scroll inertia:

```css
@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto !important;
  }
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 150ms !important;
  }
}
```

- **Zero Stuck-Hidden Elements**: Under `emulateMedia({ reducedMotion: "reduce" })`, 100% of hero elements and scrolled chapters must settle cleanly at `opacity: 1` with zero clipped `clip-path` masks left at `inset(0 0 100% 0)`.

---

## 5. Creative Remix Rules & Spatial Originality ("Invent, Never Clone")

### 5.1 Four-Slot Multi-Reference Synthesis

Never clone `refs[0]` verbatim. Synthesize across multiple verified catalog references plus matched Fleet playbooks:

1. **Canvas & Materiality Slot**: Anchor requested polarity, then elevate raw `#ffffff` to warm linen/bone/washi (`#f6f3ee`, `#f7f5f0`, `#f3efe8`) for editorial/craft/luxury briefs unless pure white is explicitly requested; anchor dark tech/AI briefs on deep obsidian (`#05070b`, `#0a0b0e`) with visible elevated carbon separation (`#12141a`).
2. **Domain-Coherent Accent Intelligence**: Never inherit scraped CSS error/remove/browser-default leaks (`#ff0000`, `#0000ff`, `#0000ee`, `#0d6efd`, `#008300`, `#ff3535`). Select or synthesize a domain-authentic pigment (e.g., fired terracotta `#9e472d` or kiln moss `#2f5a47` for ceramics; signal vermilion `#e5482e` for creative studios; phosphor orange `#ff5c00` or telemetry cyan `#38bdf8` for dark robotics/AI) and verify WCAG `>= 3.0:1` UI contrast (`>= 4.5:1` for text links).
3. **Typographic Voice Slot**: Pair domain-calibrated open-source display, body, and monospace stacks (e.g., `Bricolage Grotesque` + `Instrument Sans` + `JetBrains Mono` for studios; `Instrument Serif` + `Plus Jakarta Sans` + `IBM Plex Mono` for luxury craft; `Newsreader` + `Work Sans` + `IBM Plex Mono` for architecture; `Archivo` + `Inter Tight` + `JetBrains Mono` for robotics/hardware). Clamp `H1` weights to supported optical weights (`400–700` sans, `400` editorial serif).
4. **Motion & Playbook Primitive Slot**: Combine measured cubic-bezier timing DNA with calibrated Framer Motion springs and 2–3 concrete playbook primitives (e.g., `twohalves-co` split seam + `recurziv-com` `55vw` inspection drawer, or `stillform-homes` `mix-blend-difference` header + `pda-archi_en` dual Grid/Tabular index).

### 5.2 Eight Distinct Spatial Layout Archetypes

Rotate across **eight distinct spatial compositions** instead of recycling a single 4-band skeleton across unrelated briefs:

| Layout Archetype | Signature Spatial Cadence |
| :--- | :--- |
| **`asymmetric-kinetic-studio`** | Hairline header → `100svh` Kinetic Editorial Hero + floating reel → Asymmetric 7/5 + 5/7 staggered case-study grid → Sticky manifesto + `55vw` slide-over inspection drawer → Architectural footer. |
| **`dual-tone-atelier-split`** | Floating minimal header → `50/50` Dual-Tone Inverted Split Hero → Horizontal/asymmetric featured strip → Pinned craft/process story track → Colophon & inquiry footer. |
| **`spatial-webgl-cockpit`** | `pointer-events-none` Telemetry HUD + corner reticles → `100svh` Interactive 3D/Canvas stage → Subsystem matrix with `layoutId` spec tabs & tabular-nums benchmarks → Sticky architecture diagram → Terminal CTA footer. |
| **`floating-dock-gallery`** | Transparent `mix-blend-difference` top mark + Floating bottom pill dock → Full-bleed optical hero plate → Editorial contact sheet (`3:4` & `16:10`) → Chronological index table with hover preview → Minimal footer. |
| **`luxury-atelier-commerce`** | Compact header + live bag trigger → `90svh` Asymmetric editorial product hero (`3:4` frame) → Filterable collection (`layoutId` material/glaze chips + strict `3:4` hover-swap cards) → Materiality process band → Animated slide-over bag drawer. |
| **`tectonic-architectural-grid`** | Transparent `mix-blend-difference` optical header → `0px`-radius elevation hero + coordinate crosshairs → Dual-mode archive (`[Elevation Grid] ↔ [Tabular Spec Index]` + lifecycle filters) → Scrubbable spatial elevation stage → Monoline commission footer. |
| **`interactive-saas-workbench`** | Crisp sticky header → Split hero with live interactive mini-workbench canvas → Hairline-bordered bento system grid → Tabbed workflow & API/telemetry stage → Transparent access band & footer. |
| **`pinned-narrative-showcase`** | Minimal header + `1px` top reading progress rail → Full-bleed typographic poster hero → Pinned multi-chapter scroll track (`240vh` sticky visual + scrolling chapters) → Interactive detail matrix → Closing statement footer. |

### 5.3 Mandatory Signature Interactive Centerpiece Rule

Every generated application must invent **one domain-authentic Signature Interactive Centerpiece** that directly serves the user's subject matter rather than copying any reference site:

- *Handmade Ceramics Atelier*: Interactive clay-body & kiln-glaze light-shift previewer paired with an animated slide-over edition bag drawer and millimeter vessel spec sheet.
- *Autonomous Robotics Hardware*: Pointer-reactive 3D/Canvas kinematics stage under a live telemetry HUD with `layoutId` subsystem mode tabs (`Actuation`, `Perception`, `Autonomy`) and tabular-nums latency benchmarks.
- *Brand & Motion Design Studio*: Live kinetic showreel cursor-follow frame paired with a `layoutId` discipline filter and `55vw` `<AnimatePresence>` case-study inspection drawer.
- *Swiss Architectural Practice*: `0px`-radius dual-mode `[Elevation Grid] ↔ [Tabular Spec Index]` switcher with `layoutId` lifecycle status filters (`Delivered`, `In Construction`, `Competition`, `R&D`) and scroll-linked elevation progress scale bar.

---

## 6. Anti-Patterns & 9.5/10 Motion Verification Checklist

### 6.1 Motion Anti-Patterns to Reject

- **Preloader / Hydration Traps**: Never block `y=0` hero visibility behind a 2-second splash curtain or `display: none` hydration gate; hero `H1`, CTA, and focal visual must reach `opacity >= 0.99` within `1400ms–1800ms`.
- **Untuned Bouncy Springs**: Never apply high-overshoot cartoon springs (`damping < 18`) to luxury, architectural, fintech, or industrial UI.
- **High `whileInView` Thresholds**: Never use `viewport={{ amount: 0.5 }}` on tall sections; always use `viewport={{ once: true, amount: 0.2 }}`.
- **Wheel Hijacking**: Never call `e.preventDefault()` on `wheel` events to force full-page slide jumps; use CSS `position: sticky` inside a tall scroll track (`200vh–300vh`).
- **Layout-Thrashing Animations**: Never animate `width`, `height`, `top`, `left`, `padding`, or `box-shadow` on scroll or hover.
- **Single-Site Cloning**: Never leak third-party reference brand names, domains, slugs, or 1:1 copied section templates into generated output.

### 6.2 Verification Checklist (`>= 9.5/10` Standard)

1. **Entry Delta Verified**: Early hero capture (~`150ms`) vs. settled hero capture (~`1400ms`) confirms deliberate staged entry (`0ms–1200ms`) and `opacity >= 0.99` on `H1`, CTA, and focal visual.
2. **Scroll-Linked Delta Verified**: Scrolling `0% → 25% → 50% → 75% → 100%` updates the progress indicator / sticky header / bounded transforms smoothly with zero stuck `opacity: 0` chapters.
3. **Interactive State Verified**: Clicking `layoutId` tabs/filters and opening/closing drawers (`click` + `Escape`) mutates DOM state cleanly with zero console errors or layout shift.
4. **Desktop & Mobile Geometry Verified**: Zero horizontal overflow (`scrollWidth <= innerWidth`) at both `1440×900` and `390×844`; all touch targets `>= 44×44px`; magnetic/pointer effects strictly gated to `(hover: hover) and (pointer: fine)`.
5. **Reduced-Motion Verified**: Under `prefers-reduced-motion: reduce`, `<MotionConfig reducedMotion="user">` paired with `useReducedMotion()` (`{ delay: 0, duration: 0.15 }`, zero stagger) renders 100% of content immediately visible at `opacity: 1` with zero broken masks or active scroll-jacking.

---

## Related Playbooks & Ventures

- [Agency & E-Commerce Patterns](agency-and-ecommerce-patterns.md) — Split heroes, floating bottom pill docks, `55vw` inspection drawers, native `<dialog>` carts, and pinned manifesto math.
- [Architectural & Spatial Patterns](architectural-and-spatial-patterns.md) — `mix-blend-difference` optical headers, `0px` tectonic grids, dual Grid/Tabular project archives, and elevation scrubbers.
- [Technology & Experimental Patterns](tech-and-experimental-patterns.md) — Multi-plane WebGL spatial cockpits, `pointer-events-none` telemetry HUDs, PBR shader pipelines, and obsidian phosphor tokens.
- [Agent Harness Principles](agent-harness-principles.md) — Strict repository boundary (`fleet` holds skills & wiki only; all generated apps live in isolated external repositories).
- [UI Prompt Composer Venture](../ventures/2026-12-04-ui-prompt-composer.md) — Hybrid retrieval & deterministic validation pipeline over 435 live `behavioral_journey_v2` blueprints.
- [Catalog v3 Hygiene, Dynamic Hero Motion Backfill & 9.5+ Framer Motion Composer Loop](../ventures/2026-12-26-catalog-v3-motion-composer-9-5-loop.md) — 575-target audit, 435-blueprint v3 backfill, live Next.js 15 + Framer Motion feedback loop (`useReducedMotion()`, optical top gradient scrim, refined-tier H1 calibration).
