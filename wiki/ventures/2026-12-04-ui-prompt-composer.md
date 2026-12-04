---
title: "Grounded UI Prompt Composer (Hybrid Vector + Facet Synthesis)"
date: 2026-12-04
status: completed
branch: feat/ui-prompt-composer
repositories:
  - Batreme/reverse-harness
  - Batreme/fleet
---

# Venture: Grounded UI Prompt Composer (`ui-prompt-composer`)

## Goal
Deliver the end-user payoff of the reverse-engineering & `behavioral_journey_v2` WebP catalog: take any short natural-language user brief (e.g., *"I want to create cool, modern, light, motion hero app for my design studio"*) and synthesize a complete, zero-AI-slop Master Generation Prompt grounded directly in verified live blueprints, harmonized `:root` CSS tokens, normalized typography scales, scroll choreography, kebab-case hover/nav micro-physics, domain-matched wireframes, and multi-page routes — with zero third-party brand/domain leakage.

## Implementation
- **Engine (`reverse-harness/src/reverse_harness/prompt_composer.py` & `cli.py`)**:
  - `reverse-harness index-prompts`: Indexes all live `behavioral_journey_v2` targets (strictly excluding `status: blocked` targets) into `storage/prompt_composer.sqlite` using `fastembed` (`BAAI/bge-small-en-v1.5`) + `sqlite-vec` alongside structured design/behavioral facets.
  - `reverse-harness compose "<brief>" [--stack "..."] [--top-k 4] [--out ...] [--json]`: Parses user intent (word-boundary regexes + negation stripping), runs hybrid vector + structured re-ranking with hard polarity filtering, harmonizes surface/border neutrals and ease-out reveal curves, generates vertical-matched Desktop (`1440px`) + Mobile (`390px`) ASCII wireframes, strips third-party brand/domain tokens, and validates output via `validate_composed_prompt`.
- **Reusable Skill (`fleet/skills/ui-prompt-composer/SKILL.md`)**:
  - Packaged as a native Fleet skill with relative symlink `.agents/skills/ui-prompt-composer -> ../../skills/ui-prompt-composer` (strictly keeping all Python/vector engine code inside `reverse-harness`).

## Verification
- **Full Test Suite (`unittest discover -s tests -v`)**: All tests passing (including `tests/test_prompt_composer.py` with self-contained tmp-dir fixture tests + live-index benchmark checks + `tests/test_catalog_integrity.py`).
- **Benchmark Briefs Verified**:
  1. *"I want to create cool, modern, light, motion hero app for my design studio"* (`light`, `high` motion, stack-agnostic)
  2. *"Dark obsidian WebGL 3D interactive showcase for an AI robotics hardware company in Next.js"* (`dark`, `webgl`, Next.js)
  3. *"Minimal editorial light luxury e-commerce storefront for handmade ceramics"* (`light`, `ecommerce`, `minimal` motion, stack-agnostic)
