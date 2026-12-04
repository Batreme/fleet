---
name: ui-prompt-composer
description: Synthesizes high-craft, zero-AI-slop Master UI Generation Prompts from any short natural-language user brief by retrieving and harmonizing verified live behavioral_journey_v2 blueprints, WebP filmstrips, and playbooks from the Fleet knowledge base.
---

# UI Prompt Composer Skill

Use this skill whenever a user asks to **create a UI/app prompt** or **design a new web application** (e.g., *"I want to create a cool, modern, light, motion hero app for my design studio"*) so the resulting prompt or build is grounded in our verified live `behavioral_journey_v2` blueprints, real WebP top-to-bottom filmstrips, and measured motion/interaction telemetry — never generic AI slop.

---

## Workflow

### 1. Ensure the Prompt Composer Index Is Built
From `/root/projects/reverse-harness`:
```bash
.venv/bin/python -m reverse_harness.cli index-prompts
```
*(Only needed once, or after new targets are crawled into `fleet/wiki/targets/`. Note: on the very first run, `fastembed` downloads `BAAI/bge-small-en-v1.5` (~67 MB) from Hugging Face Hub unless already cached locally.)*

### 2. Retrieve Verified References & Compose the Base Prompt
Run the composer with the user's natural-language brief (stack-agnostic by default; pass `--stack` only when the user specifies a framework):
```bash
.venv/bin/python -m reverse_harness.cli compose "<user brief>" --top-k 4
```
Optional flags:
- `--stack "Next.js (App Router) + TypeScript + Tailwind CSS + GSAP/Lenis"` — lock to a specific stack if the user requested one.
- `--out <path.md>` — save the full Markdown report (provenance table + copy-paste fenced prompt).
- `--json` — return structured JSON (`intent`, `references`, `playbooks`, `fenced_prompt`, `validation`).

### 3. Visually Inspect & Refine (High-Craft Pass)
1. Inspect the **matched live references** returned in the provenance table (`wiki/targets/<slug>/assets/desktop-journey.webp`, `mobile-journey.webp`, and `prompt-blueprint.md`).
2. Read the matched **playbook(s)** in `wiki/playbooks/` when domain-specific structural patterns apply.
3. Verify the deterministic **validation gate** passed (`validation.ok == True`):
   - **Polarity lock**: Light requests strictly filter for light canvases (`luma >= 110`); dark requests strictly filter for dark canvases (`luma < 110`).
   - **Zero brand/domain leakage**: No third-party reference brand names, domains, or slugs appear inside the fenced Master Generation Prompt.
   - **Zero AI slop**: No generic clichés (*"modern clean interface"*, *"vibrant gradient"*, *"Lorem ipsum"*), and every token (`:root`), harmonized surface/hairline neutral, normalized type scale, ease-out reveal curve, container width, scroll chapter, kebab-case hover diff, and vertical-matched Desktop (`1440px`) + Mobile (`390px`) wireframe is concrete and self-consistent.
4. Tailor the brand name, copy direction, and domain-specific sections to the user's exact request without breaking the harmonized `:root` token contract or scroll/motion physics.

---

## Strict Boundaries
- **No application code inside `/root/projects/fleet`**: The retrieval/synthesis engine lives strictly in `/root/projects/reverse-harness`.
- **Live references only**: `index-prompts` automatically excludes all `status: blocked` targets and down-ranks shallow `[WARN]` captures.
- **Original output only**: Always remix structural craft, spatial math, tokens, and motion physics into an original brand identity — never copy third-party copy, domains, or trademarks.
