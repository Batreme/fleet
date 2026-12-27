---
name: ui-prompt-composer
description: Synthesizes high-craft, zero-AI-slop Master UI Generation Prompts from any short natural-language user brief by retrieving and harmonizing verified live behavioral_journey_v2 blueprints, WebP filmstrips, and playbooks from the Fleet knowledge base.
---

# UI Prompt Composer Skill

Use this skill whenever a user asks to **create a UI/app prompt** or **design a new web application** (e.g., *"Create a cool, modern, light, dynamic motion hero app for my brand & motion design studio in Next.js with Framer Motion"*) so the resulting prompt and build meet the **`>= 9.5/10` production craft bar** — grounded in verified live `behavioral_journey_v2` blueprints, real WebP top-to-bottom filmstrips, calibrated Framer Motion (`motion/react`) physics, dynamic hero choreography, and Fleet playbooks — never generic AI slop or single-site clones.

---

## Workflow

### 1. Ensure the Prompt Composer Index Is Built
From `/root/projects/reverse-harness`:
```bash
.venv/bin/python -m reverse_harness.cli index-prompts
```
*(Only needed once, or after catalog blueprints are updated/recrawled into `fleet/wiki/targets/`. On the first run, `fastembed` downloads `BAAI/bge-small-en-v1.5` (~67 MB) unless already cached locally.)*

### 2. Retrieve Verified References & Compose the Master Prompt
Run the composer with the user's natural-language brief (stack-agnostic by default; pass `--stack` or `--motion-engine` when the user specifies a framework or motion stack):
```bash
.venv/bin/python -m reverse_harness.cli compose "<user brief>" --top-k 4
```
Optional flags:
- `--stack "Next.js (App Router) + TypeScript + Tailwind CSS + Framer Motion"` — lock to a specific framework/UI stack when requested.
- `--motion-engine <engine>` — explicitly pin the motion runtime (`framer-motion`, `framer-lenis`, `r3f-framer`, `gsap-lenis`, `css-scroll`, or `css-minimal`) instead of auto-selecting from stack + brief intent.
- `--out <path.md>` — save the full Markdown report (provenance table + matched playbooks + copy-paste fenced Master Generation Prompt).
- `--json` — return structured JSON (`brief`, `intent`, `references`, `playbooks`, `fenced_prompt`, `markdown`, `validation`).

### 3. Consult Matched Playbooks (Mandatory Motion & Domain Grounding)
Read the matched playbooks in `/root/projects/fleet/wiki/playbooks/` alongside the composer's distilled recipes:
- [motion-and-hero-choreography.md](../../wiki/playbooks/motion-and-hero-choreography.md) — **Always consult for `refined`, `expressive`, and `cinematic` briefs**: covers the 6 Dynamic Hero archetypes (including the calibrated `rgba(0,0,0,0.32) → transparent` top gradient scrim over the top 22% for `full-bleed-optical-frame` / `mix-blend-mode: difference` headers), `0ms–1200ms` entry choreography timeline, 4-tier motion model (`none` / `refined` / `expressive` / `cinematic` — never confusing minimalist aesthetics with dead zero-motion!), Framer Motion (`motion/react`) spring presets & scroll/layout recipes, multi-engine guidance, mobile coarse-pointer degradation, `<MotionConfig reducedMotion="user">` paired with `useReducedMotion()` (`{ delay: 0, duration: 0.15 }`, zero stagger), and 8 spatial layout archetypes.
- [agency-and-ecommerce-patterns.md](../../wiki/playbooks/agency-and-ecommerce-patterns.md) — Split heroes, floating bottom pill docks, `55vw` inspection drawers, `3:4` aspect-ratio luxury catalog discipline, native `<dialog>` carts, and warm paper materiality.
- [architectural-and-spatial-patterns.md](../../wiki/playbooks/architectural-and-spatial-patterns.md) — `mix-blend-difference` optical headers, `0px` tectonic blueprint grids, dual `[Elevation Grid] ↔ [Tabular Spec Index]` archives, and elevation scrubbers.
- [tech-and-experimental-patterns.md](../../wiki/playbooks/tech-and-experimental-patterns.md) — Multi-plane WebGL spatial cockpits (`z-0` canvas, `z-10 pointer-events-none` telemetry HUD, `z-20` controls), PBR shader pipelines, and obsidian phosphor palettes.

### 4. Inspect Provenance, Attach WebPs & Creative Remix Pass
1. Inspect the **matched live references** in the provenance table (paths relative to the `fleet/` repository root: `wiki/targets/<slug>/assets/desktop-journey.webp`, `mobile-journey.webp`, and `prompt-blueprint.md`).
2. When handing the composed prompt to a multimodal coding/UI model, **attach the primary reference's `desktop-journey.webp` and `mobile-journey.webp`** alongside the prompt so composition and scroll rhythm are visually grounded.
3. Verify the **Creative Remix & Anti-Clone Synthesis**:
   - **4-Slot Multi-Reference Decomposition**: Confirm canvas materiality, domain-coherent accent (rejecting raw error/link leaks like `#ff0000`, `#0000ff`, `#0000ee`, `#0d6efd`), typography pairing, and motion DNA are synthesized across multiple references + playbooks rather than cloning `refs[0]`.
   - **Signature Interactive Centerpiece**: Confirm the prompt defines an original brand identity, domain-specific taxonomy, and one bespoke interactive centerpiece tailored directly to the user's brief.
   - **Dynamic Hero & Motion Physics**: Confirm the prompt specifies an explicit `0ms–1200ms` hero entry timeline, masked display `H1` reveal, scroll-linked hero exit (`expressive`/`cinematic`), calibrated top gradient scrim (`rgba(0,0,0,0.32) → transparent` over top 22%, `pointer-events: none`) on `full-bleed-optical-frame` / `mix-blend-mode: difference` heroes, calibrated spring physics (`stiffness`/`damping`/`mass`), `viewport={{ once: true, amount: 0.2 }}`, `layoutId` shared elements, `<AnimatePresence mode="wait">`, GPU-only compositor rules (`transform`, `opacity`, `clip-path`), coarse-pointer mobile degradation (`(hover: hover) and (pointer: fine)`), and `<MotionConfig reducedMotion="user">` paired with `useReducedMotion()` (`{ delay: 0, duration: 0.15 }`, zero stagger).

### 5. Enforce the `>= 9.5/10` Verification Standard
Every composed prompt (Part A) and any live website built from it (Part B) must satisfy the strict **`>= 9.5/10`** quality standard (**weighted overall `>= 9.50/10`**, **zero dimension `< 9.0/10`**, **zero hard-fail violations**):

#### Part A — Composed Prompt Gates (Deterministic Validator + Craft Audit)
- `validation.ok == True` with zero errors.
- **Polarity & WCAG 2.1 Lock**: Light briefs strictly yield light canvases (`luma >= 110`); dark briefs strictly yield dark canvases (`luma < 110`); `--ink-primary` and `--ink-muted` enforce `>= 4.5:1` on both canvas and elevated surfaces; `--accent-primary` and `--focus-ring` enforce `>= 3.0:1`; no unrequested raw error/browser hex leaks.
- **Zero Brand/Domain Leakage & Zero AI Slop**: No third-party reference brand names, domains, or slugs inside the fenced prompt; valid ascending CSS `:root` radii (`--radius-sm <= --radius-md`), container `<= 1440px`, portable open-source font stacks, non-truncated Desktop (`1440px`) + Mobile (`390px`) schematics.
- **Motion Tier Consistency**: `motion_tier="none"` bans parallax/scroll-jacking/spring sweeps; `motion_tier="refined"` allows damped Framer Motion micro-physics while strictly omitting `±5%` parallax; `expressive`/`cinematic` specify full `0ms–1200ms` hero timelines + calibrated springs + scroll choreography.
- **5 Scored Dimensions**: Grounding & Anti-Slop (20%), Dynamic Hero & Framer Motion Specificity (25%), Typography/WCAG/Token Precision (20%), Layout/Viewport/Responsive Clarity (15%), Creative Originality & Remix Novelty (20%).

#### Part B — Rendered Live Website Verification (Headless Chromium at `1440×900` & `390×844`)
When building an app from the composed prompt (always in an isolated directory **outside `/root/projects/fleet`**):
- **Zero Runtime/Asset Failures**: `0` `console.error`, `0` uncaught `pageerror`, `0` failed requests (`>= 400`), `0` broken `<img>`.
- **Zero Horizontal Overflow**: `document.documentElement.scrollWidth <= window.innerWidth` across `0%→100%` scroll on both `1440×900` desktop and `390×844` mobile.
- **Live Motion & Settled Visibility**: Capture early hero (~`150ms`) vs. settled hero (~`1400ms`) to verify staged animation delta and `opacity >= 0.99` on `H1`, CTA, and focal visual; verify `whileInView` sections never stall at `opacity: 0`; verify `layoutId` controls and mobile nav drawer (`click` + `Escape`) mutate DOM cleanly; verify `prefers-reduced-motion: reduce` (`<MotionConfig reducedMotion="user">` + `useReducedMotion()` zero-stagger fallback) renders 100% of content immediately visible.
- **Token & Font Fidelity**: Confirm `document.fonts` loads declared display/body/mono families and computed contrast passes WCAG AA across hero, body, muted metadata, and primary actions.

---

## Strict Boundaries
- **No application code inside `/root/projects/fleet`**: The retrieval/synthesis engine lives strictly in `/root/projects/reverse-harness`, and every generated web application must be created in its own separate Git repository outside `/root/projects/fleet` (see [agent-harness-principles.md](../../wiki/playbooks/agent-harness-principles.md)).
- **Live references only**: `index-prompts` automatically excludes `status: blocked` targets and down-ranks preloader-stuck, cookie-polluted, or shallow captures.
- **Original output only**: Always remix structural craft, spatial math, tokens, and motion physics into an original brand identity — never copy third-party copy, domains, or trademarks.
