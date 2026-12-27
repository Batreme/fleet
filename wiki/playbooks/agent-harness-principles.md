---
title: "Playbook: Agent Harness Principles"
date: 2026-10-31
tags:
  - playbook
  - architecture
  - agent-harness
summary: "Core design guidelines for building and maintaining decoupled agent skills, Markdown knowledge bases, and strict repository boundaries."
---

# Playbook: Agent Harness Principles

## Overview
Guidelines for building, extending, and organizing tools, skills, and playbooks for autonomous AI agents (such as Antigravity `agy`, Claude Code, and Codex) without coupling application code into the harness repository.

## Recommended Patterns

### 1. Native Skills Over Custom Wrappers
- Modern agent runtimes are their own dispatchers.
- Use declarative `SKILL.md` documents rather than external Python/Node runner wrappers inside the harness.
- Let progressive disclosure load tools, playbooks, and domain instructions on demand.

### 2. Decoupled Repositories & Isolated Application Projects
- Keep the agent harness repository (`fleet`) strictly for reusable skills (`skills/`) and the knowledge base (`wiki/`). **Never create or build application code inside `fleet`.**
- Every application or client project must be created in its own dedicated directory and separate Git repository outside `fleet` (e.g., `../<project-name>`).
- Mount or symlink skills from `fleet/skills` into target projects (`.agents/skills/` or `~/.claude/skills/`).
- Log venture outcomes, verification scores, and architectural lessons back into `fleet/wiki/ventures/`.

### 3. Obsidian-Compatible Markdown Knowledge & Playbooks
- Store lessons, venture outcomes, and playbooks in clean Markdown with YAML frontmatter and crisp `###` section headings so retrieval tools can distill actionable recipes directly.
- Use valid relative Markdown links (and canonical wiki paths) for relationships between ventures, targets, and playbooks so automated link audits verify zero broken references.

## Anti-Patterns & Pitfalls

- **Application Code Inside the Harness**: Scaffolding Next.js, TypeScript, or Python apps inside `/fleet` violates repository boundaries and pollutes the knowledge base.
- **Premature Automation**: Writing custom orchestrators or complex wrapper CLIs before determining if native skills suffice.
- **Unstructured Agent Logs**: Leaving architectural lessons trapped in ephemeral agent conversation transcripts instead of documenting them in the wiki.

## Related Playbooks

- [Motion & Hero Choreography](motion-and-hero-choreography.md) — Dynamic hero timelines, Framer Motion (`motion/react`) recipes, and creative remix rules.
- [Agency & E-Commerce Patterns](agency-and-ecommerce-patterns.md) — Headless commerce state, split heroes, floating pill docks, and anti-AI-slop craft.
- [Architectural & Spatial Patterns](architectural-and-spatial-patterns.md) — Optical inversion headers, `0px` tectonic grids, and dual Grid/Tabular archives.
- [Technology & Experimental Patterns](tech-and-experimental-patterns.md) — WebGL spatial cockpits, telemetry HUDs, and obsidian phosphor token systems.
