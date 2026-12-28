# Knowledge Base (Wiki)

A lightweight, Obsidian-compatible knowledge base designed for agents and humans. It tracks historical ventures, outcomes, reusable engineering playbooks, and an exhaustive production catalog of **575 reverse-engineered web applications** across all 26 Awwwards creative and technical verticals.

---

## 🗺️ Map of Content (MOC)

### 🚀 Historical Ventures (`wiki/ventures/`)
Logs of past projects, refactors, and investigations—capturing the intended goal, obstacles, and actual outcome.

- [2026-10-31-fleet-harness-setup](ventures/2026-10-31-fleet-harness-setup.md) — Initial harness setup, migration to native skills (`tstack`), and wiki integration.
- [2026-10-31-reverse-harness-setup](ventures/2026-10-31-reverse-harness-setup.md) — Setup of standalone reverse-harness engine, upstream reverse-skill submodule, and vector store.
- [2026-10-31-cinematic-studio-portfolio](ventures/2026-10-31-cinematic-studio-portfolio.md) — High-craft 35mm photography portfolio with interactive scroll-scrub optical lens hero and EXIF inspector.
- [2026-11-14-awwwards-photography-expansion](ventures/2026-11-14-awwwards-photography-expansion.md) — Scale reverse-harness knowledge base with 50 live Awwwards photography portfolio targets, vector indexing, and new design DNA archetypes.
- [2026-11-14-awwwards-multi-category-expansion](ventures/2026-11-14-awwwards-multi-category-expansion.md) — Massive multi-vertical expansion across all 25 Awwwards industry categories (575 production targets cataloged).
- [2026-11-14-custom-city-streetwear-embroidery](ventures/2026-11-14-custom-city-streetwear-embroidery.md) — Dark heavyweight industrial streetwear e-commerce platform with interactive 2D live embroidery simulator, 3D puff relief preview, Tech Pack generator, and BLIK checkout.
- [2026-11-15-ui-prompt-designer-and-claude-loop](ventures/2026-11-15-ui-prompt-designer-and-claude-loop.md) — UI Prompt Designer skill ([ui-prompt-designer](../skills/ui-prompt-designer/SKILL.md)), Anthropic `claude-loop` verification workflow ([claude-loop](../skills/claude-loop/SKILL.md)), Batch 1 zero-shot UI Prompt Blueprints (`prompt-blueprint.md`) with full-page desktop/mobile captures, and [UI_EVALS_DASHBOARD](UI_EVALS_DASHBOARD.md).
- [2026-11-16-anthropic-trace-dashboard](ventures/2026-11-16-anthropic-trace-dashboard.md) — Precision Obsidian darkmode telemetry HUD and agent control plane for Antigravity with left navigation rail, live duration clocks, Trace Flow Map (DAG), and deep turn inspection.
- [2026-11-23-full-behavioral-journey-webp](ventures/2026-11-23-full-behavioral-journey-webp.md) — Full top-to-bottom `behavioral_journey_v2` crawl & WebP (`q=82`) migration across all 575 targets (`435/435` live at `25.0/25.0`, `0` legacy PNGs, `140/140` blocked C15-clean, labeled desktop/mobile journey filmstrips, interactive UI probes, multi-page subpage crawls, and enriched Sections 5–8 blueprints).
- [2026-12-04-ui-prompt-composer](ventures/2026-12-04-ui-prompt-composer.md) — Grounded UI Prompt Composer (`reverse-harness index-prompts` / `compose` + `skills/ui-prompt-composer`), hybrid SQLite + `sqlite-vec` retrieval over all 435 live `behavioral_journey_v2` blueprints, deterministic prompt quality validator, and benchmark verification.
- [2026-12-26-catalog-v3-motion-composer-9-5-loop](ventures/2026-12-26-catalog-v3-motion-composer-9-5-loop.md) — 575-target audit, deterministic v3 hygiene & dynamic hero motion backfill across all 435 live blueprints (`25.0/25.0`, C13 max Jaccard `0.201`), Framer Motion (`motion/react`) prompt composer upgrades + live-site feedback loop (`22/22` tests PASS), and 4 verified Next.js 15 + Framer Motion websites (`9.70–9.77/10`).

---

### 📊 Dashboards & Execution Traces (`wiki/`)
- [AGENT_TRACES_DASHBOARD](AGENT_TRACES_DASHBOARD.md) — Live agent token telemetry, context window saturation gauges, provider rate cards, and execution step inspector.
- [UI_EVALS_DASHBOARD](UI_EVALS_DASHBOARD.md) — Master Obsidian dashboard tracking all 575 cataloged targets across 58 Execution Rounds (`435/435` live `behavioral_journey_v2` targets at `25.0/25.0`, `0` synthetic specimens, `0` legacy PNGs, `65` `site-blocked` WAF/HTTP/dead targets + `75` `capture-incomplete` preloader/WebGPU/timeout targets = `140` `status: blocked` excluded cleanly per `C1`/`C15`), live top-to-bottom WebP (`q=82`) desktop & mobile journey filmstrips, subpage crawls, and `claude-loop` audit status.
- [round-01-trace](traces/round-01-trace.md) .. [round-58-trace](traces/round-58-trace.md) — Complete 58-round live-recrawl execution traces and `C1`–`C15` verification ledgers.
- [claude-loop-ledger](traces/claude-loop-ledger.json) — Full multi-round audit ledger across Rounds 1–13 (`claude-sonnet-5-5-high`), including Round 12 `behavioral_journey_v2` `VERDICT: APPROVE` (`22/25`) and Round 13 PR Code Review (`Batreme/reverse-harness#3` & `Batreme/fleet#4`).

---

### 🛠️ Agent Skills (`skills/`)
Reusable autonomous agent skills:

- [ui-prompt-designer](../skills/ui-prompt-designer/SKILL.md) — Reverse-engineers web properties, design tokens, DOM hierarchies, and visual assets into actionable, production-grade AI prompt blueprints.
- [ui-prompt-composer](../skills/ui-prompt-composer/SKILL.md) — Synthesizes `>= 9.5/10`, zero-AI-slop Master UI Generation Prompts with dynamic `0ms–1200ms` hero choreography, Framer Motion (`motion/react`) physics, 8 spatial layout archetypes, and multi-reference creative remixing grounded in live `behavioral_journey_v2` blueprints and playbooks.
- [claude-loop](../skills/claude-loop/SKILL.md) — Anthropic Claude-powered review loop for autonomous multi-round rubrics verification.
- [leaving-pr-comments](../skills/leaving-pr-comments/SKILL.md) — High-craft PR review feedback and merge guardrails.
- [takeover](../skills/takeover/SKILL.md) — Takeover existing branches, pull requests, and agent thread workflows.
- [trace-dashboard](../skills/trace-dashboard/SKILL.md) — Precision multi-view live agent telemetry control plane, trace inspector daemon, and DAG visualizer.

---

### 📖 Playbooks & Standards (`wiki/playbooks/`)
Actionable, proven patterns synthesized from past ventures.

- [motion-and-hero-choreography](playbooks/motion-and-hero-choreography.md) — Production reference for dynamic hero archetypes (`0ms–1200ms` entry timelines), calibrated Framer Motion (`motion/react`) spring & scroll choreography, multi-engine selection (`framer-motion` / `framer-lenis` / `r3f-framer` / `gsap-lenis` / `css-scroll` / `css-minimal`), mobile coarse-pointer & reduced-motion degradation, and 8-archetype creative remix rules.
- [agency-and-ecommerce-patterns](playbooks/agency-and-ecommerce-patterns.md) — Production-tested architectural blueprints, headless commerce state patterns, design token systems, and anti-AI-slop design principles reverse-engineered from elite agency and e-commerce targets.
- [agent-harness-principles](playbooks/agent-harness-principles.md) — Core principles for designing agent skills without unnecessary wrappers or dependencies.
- [architectural-and-spatial-patterns](playbooks/architectural-and-spatial-patterns.md) — Architectural and spatial design patterns: blueprint framing, modular grid mathematics, elevation viewports, austere serif/monoline typography, and anti-slop technical case studies.
- [tech-and-experimental-patterns](playbooks/tech-and-experimental-patterns.md) — Architectural patterns for high-craft technology and experimental web applications (real-time telemetry HUDs, WebGL canvas integration, fluid state management, neon phosphor tokens on pitch-black substrates).

---

### 📝 Templates (`wiki/templates/`)
Standard blueprints for recording new knowledge.

- [venture-template](templates/venture-template.md) — Template for logging a completed or attempted project/task.
- [playbook-template](templates/playbook-template.md) — Template for writing a reusable operational pattern or standard.
- [target-template](templates/target-template.md) — Template for reverse-engineered web application dossiers.

---

### 🎯 Reverse-Engineered Targets (`wiki/targets/`) — 575 Production Targets
Comprehensive dossiers covering network APIs, schemas, DOM layout primitives, CSS custom properties, and source maps extracted directly from live production sites.

| Target / Dossier | Application / Identity | Framework | Production URL |
|---|---|---|---|
| [100yearsmonet-com](targets/100yearsmonet-com/overview.md) | Monet 100 — A century without Claude Monet · 3D gallery | `Modern Web Application` | [https://100yearsmonet.com](https://100yearsmonet.com) |
| [11moissanstoit-com](targets/11moissanstoit-com/overview.md) | 11 mois sans toi(t), le tour du monde de Josué & Philippe | `Modern Web Application` | [https://11moissanstoit.com/](https://11moissanstoit.com/) |
| [1stdecember-com](targets/1stdecember-com/overview.md) | First December Films | `Modern Web Application` | [https://1stdecember.com](https://1stdecember.com) |
| [21oaks-org](targets/21oaks-org/overview.md) | 21Oaks Student Apartments • USC & Williams-Brice | `Modern Web Application` | [https://21oaks.org/](https://21oaks.org/) |
| [360lexingtonave-com](targets/360lexingtonave-com/overview.md) | 360 Lexington Avenue | `Modern Web Application` | [https://360lexingtonave.com](https://360lexingtonave.com) |
| [abhayrohit-com](targets/abhayrohit-com/overview.md) | Abhay Rohit — Creative Product Engineer | `Modern Web Application` | [https://abhayrohit.com/](https://abhayrohit.com/) |
| [about-centra-com](targets/about-centra-com/overview.md) | Centra? Centra! The definitive guide. | `Modern Web Application` | [https://about.centra.com](https://about.centra.com) |
| [abyme-app](targets/abyme-app/overview.md) | Curiouser and Curiouser | `Modern Web Application` | [https://abyme.app](https://abyme.app) |
| [actl-me](targets/actl-me/overview.md) | ACTL — Arabian Community Tennis League | `Modern Web Application` | [https://actl.me/](https://actl.me/) |
| [adamperlis-com](targets/adamperlis-com/overview.md) | Adam Perlis — I design and build apps | `Modern Web Application` | [https://adamperlis.com](https://adamperlis.com) |
| [ads-apple-com](targets/ads-apple-com/overview.md) | Apple Ads | `Modern Web Application` | [http://ads.apple.com](http://ads.apple.com) |
| [aestudio-studio_hozon](targets/aestudio-studio_hozon/overview.md) | Hozon — Pickle & Fermented Food Recipe App | `Modern Web Application` | [https://aestudio.studio/hozon](https://aestudio.studio/hozon) |
| [agnestoth-com](targets/agnestoth-com/overview.md) | AGNESTOTH | `Modern Web Application` | [https://agnestoth.com](https://agnestoth.com) |
| [aikissfiy-com](targets/aikissfiy-com/overview.md) | Free AI Kissing Video Generator: Create AI Kiss Videos On... | `Modern Web Application` | [https://aikissfiy.com](https://aikissfiy.com) |
| [aizeitgeist-tv](targets/aizeitgeist-tv/overview.md) | AI Zeitgeist · What the world says about AI | `Modern Web Application` | [https://aizeitgeist.tv](https://aizeitgeist.tv) |
| [akaiito-ai](targets/akaiito-ai/overview.md) | Akai Ito — Your twin dates millions. You go on one date. | `Modern Web Application` | [https://akaiito.ai](https://akaiito.ai) |
| [alexandracapitanescu-com](targets/alexandracapitanescu-com/overview.md) | Alexandra Căpitănescu - Official Website | `Modern Web Application` | [https://alexandracapitanescu.com/](https://alexandracapitanescu.com/) |
| [allsorts-andrew-rip](targets/allsorts-andrew-rip/overview.md) | Allsorts · Andrew Robinson | `Modern Web Application` | [https://allsorts.andrew.rip](https://allsorts.andrew.rip) |
| [almadalabel-com](targets/almadalabel-com/overview.md) | ALMADA LABEL - A modern take on a seasonless wardrobe | `Modern Web Application` | [https://almadalabel.com/](https://almadalabel.com/) |
| [almirakho-com](targets/almirakho-com/overview.md) | Almira Kho - Photographer and Director | `Vue` | [https://almirakho.com/](https://almirakho.com/) |
| [altamedfoundation-org](targets/altamedfoundation-org/overview.md) | AltaMed Foundation | `Modern Web Application` | [https://altamedfoundation.org/](https://altamedfoundation.org/) |
| [altufanulu-com_en](targets/altufanulu-com_en/overview.md) | Altufan Ulu Law Office | `Modern Web Application` | [https://altufanulu.com/en/](https://altufanulu.com/en/) |
| [andreas-vision](targets/andreas-vision/overview.md) | Andreas Kruszakin, growth-focused design engineer in Europe | `Modern Web Application` | [https://andreas.vision](https://andreas.vision) |
| [anemone-mina-massoud-com](targets/anemone-mina-massoud-com/overview.md) | Anemone: an interactive paper-theatre film by Mina Massoud | `Modern Web Application` | [https://anemone.mina-massoud.com/](https://anemone.mina-massoud.com/) |
| [annnimate-com](targets/annnimate-com/overview.md) | GSAP Motion Components for React & Vue | `Modern Web Application` | [https://annnimate.com](https://annnimate.com) |
| [anokhee-dev_albatross](targets/anokhee-dev_albatross/overview.md) | The Albatross | `Modern Web Application` | [https://anokhee.dev/albatross](https://anokhee.dev/albatross) |
| [apricode-agency](targets/apricode-agency/overview.md) | Apricode — Immersive Websites, Ecommerce, Apps & AI | `Modern Web Application` | [https://apricode.agency](https://apricode.agency) |
| [aqualoqa-com](targets/aqualoqa-com/overview.md) | AQUALOQA | `Modern Web Application` | [https://aqualoqa.com/](https://aqualoqa.com/) |
| [arcteryx-com_us-en-explore-system0](targets/arcteryx-com_us-en-explore-system0/overview.md) | System 0 | `Modern Web Application` | [https://arcteryx.com/us/en/explore/system0](https://arcteryx.com/us/en/explore/system0) |
| [armor-bd-com](targets/armor-bd-com/overview.md) | Armor Bangladesh Limited — ATM, CRM & Banking Technology ... | `Modern Web Application` | [https://armor-bd.com](https://armor-bd.com) |
| [art-appstate-edu](targets/art-appstate-edu/overview.md) | art-appstate-edu | `Modern Web Application` | [https://art.appstate.edu/](https://art.appstate.edu/) |
| [articles-gamcare-org-uk](targets/articles-gamcare-org-uk/overview.md) | The Gamification of Everything | `Modern Web Application` | [https://articles.gamcare.org.uk/](https://articles.gamcare.org.uk/) |
| [aryabhangybuilders-com](targets/aryabhangybuilders-com/overview.md) | Premium Builders In Kochi | `Modern Web Application` | [https://aryabhangybuilders.com/](https://aryabhangybuilders.com/) |
| [ascension-pegassi-be](targets/ascension-pegassi-be/overview.md) | Ascension — Pegassi | `Modern Web Application` | [https://ascension.pegassi.be/](https://ascension.pegassi.be/) |
| [atmos-gallery](targets/atmos-gallery/overview.md) | Atmos Gallery | `Tailwind CSS` | [https://atmos.gallery](https://atmos.gallery) |
| [auge-xp-com](targets/auge-xp-com/overview.md) | Digital Experience Studio | `Modern Web Application` | [https://auge-xp.com/](https://auge-xp.com/) |
| [aviator-yakudoo-games](targets/aviator-yakudoo-games/overview.md) | Aviator | `Modern Web Application` | [https://aviator.yakudoo.games](https://aviator.yakudoo.games) |
| [awards-racing](targets/awards-racing/overview.md) | Awards Racing | `Modern Web Application` | [https://awards.racing](https://awards.racing) |
| [awmedia-marketing](targets/awmedia-marketing/overview.md) | AW Media & Marketing | `Tailwind CSS` | [https://awmedia.marketing/](https://awmedia.marketing/) |
| [aya-nl](targets/aya-nl/overview.md) | Danstheater AYA - eigenzinnige voorstellingen voor jong p... | `Modern Web Application` | [https://aya.nl](https://aya.nl) |
| [azimuteresidencial-com-br](targets/azimuteresidencial-com-br/overview.md) | Azimute — Seu próximo horizonte | `Modern Web Application` | [https://azimuteresidencial.com.br/](https://azimuteresidencial.com.br/) |
| [b3xgraphics-com](targets/b3xgraphics-com/overview.md) | B3X Graphics | `Modern Web Application` | [https://b3xgraphics.com/](https://b3xgraphics.com/) |
| [baboonbutts-com](targets/baboonbutts-com/overview.md) | Baboon Butts - The redder the better! | `Modern Web Application` | [https://baboonbutts.com/](https://baboonbutts.com/) |
| [bar-topas-ch](targets/bar-topas-ch/overview.md) | Tòpas - bar-topas.ch | `Modern Web Application` | [https://bar-topas.ch/](https://bar-topas.ch/) |
| [baztan-race-com](targets/baztan-race-com/overview.md) | Baztan Race | `Tailwind CSS` | [https://baztan-race.com](https://baztan-race.com) |
| [bb-b-net](targets/bb-b-net/overview.md) | bb-b-net | `Modern Web Application` | [https://bb-b.net](https://bb-b.net) |
| [bcgbuildingdesign-com-au](targets/bcgbuildingdesign-com-au/overview.md) | Building Designer Gold Coast | `Modern Web Application` | [https://bcgbuildingdesign.com.au/](https://bcgbuildingdesign.com.au/) |
| [becore-se](targets/becore-se/overview.md) | Becore | `Modern Web Application` | [https://becore.se/](https://becore.se/) |
| [belgradearbor-rs_en](targets/belgradearbor-rs_en/overview.md) | Belgrade Arbor | `Modern Web Application` | [https://belgradearbor.rs/en](https://belgradearbor.rs/en) |
| [bennos-light-org](targets/bennos-light-org/overview.md) | Benno's Light | `Vue` | [https://bennos-light.org/](https://bennos-light.org/) |
| [bespokegroup-io](targets/bespokegroup-io/overview.md) | Bespoke Group | `Modern Web Application` | [https://bespokegroup.io/](https://bespokegroup.io/) |
| [bettr-academy](targets/bettr-academy/overview.md) | Bettr Academy | `Modern Web Application` | [https://bettr.academy/](https://bettr.academy/) |
| [biipmk-com](targets/biipmk-com/overview.md) | biipmk | `Modern Web Application` | [https://biipmk.com/](https://biipmk.com/) |
| [bluntumbrellas-com](targets/bluntumbrellas-com/overview.md) | BLUNT Umbrellas | `Modern Web Application` | [https://bluntumbrellas.com](https://bluntumbrellas.com) |
| [book-sequel-co](targets/book-sequel-co/overview.md) | The First Fifty | `Modern Web Application` | [https://book.sequel.co/](https://book.sequel.co/) |
| [booleansequence-niceunderground-xyz](targets/booleansequence-niceunderground-xyz/overview.md) | booleanSequence · generative art by niceunderground | `Modern Web Application` | [https://booleansequence.niceunderground.xyz/](https://booleansequence.niceunderground.xyz/) |
| [boomballtour-com](targets/boomballtour-com/overview.md) | Boom Ball Baseball | `Modern Web Application` | [https://boomballtour.com/](https://boomballtour.com/) |
| [both-sides-the7eye-org-il_en](targets/both-sides-the7eye-org-il_en/overview.md) | Extremists on Both Sides | `Modern Web Application` | [https://both-sides.the7eye.org.il/en/](https://both-sides.the7eye.org.il/en/) |
| [brand-helloasso-com](targets/brand-helloasso-com/overview.md) | Accueil – Brandbook HelloAsso | `Modern Web Application` | [https://brand.helloasso.com/](https://brand.helloasso.com/) |
| [brandonyasin-com](targets/brandonyasin-com/overview.md) | Brandon Yasin — Creative Director & Designer | `Modern Web Application` | [https://brandonyasin.com](https://brandonyasin.com) |
| [bright-avenue-jp](targets/bright-avenue-jp/overview.md) | 株式会社ブライトアベニュー | `Modern Web Application` | [https://bright-avenue.jp/](https://bright-avenue.jp/) |
| [bybang-co](targets/bybang-co/overview.md) | Estudio Bang | `Modern Web Application` | [https://bybang.co/](https://bybang.co/) |
| [carnilove-ashfall-studio](targets/carnilove-ashfall-studio/overview.md) | Carnilove | `Modern Web Application` | [https://carnilove.ashfall.studio/](https://carnilove.ashfall.studio/) |
| [chandebootcamp-com](targets/chandebootcamp-com/overview.md) | Chande Bootcamp 2026 by Mingg Patreon - Design Community ... | `Modern Web Application` | [http://chandebootcamp.com/](http://chandebootcamp.com/) |
| [chanpan-com-ar](targets/chanpan-com-ar/overview.md) | ChanPan | `Modern Web Application` | [https://chanpan.com.ar](https://chanpan.com.ar) |
| [chicago-com](targets/chicago-com/overview.md) | chicago.com | `Modern Web Application` | [https://chicago.com/](https://chicago.com/) |
| [christoph-nagel-dev](targets/christoph-nagel-dev/overview.md) | Christoph Nagel | `Modern Web Application` | [https://christoph-nagel.dev/](https://christoph-nagel.dev/) |
| [cinetic-creatives-com](targets/cinetic-creatives-com/overview.md) | Home - Cinetic Creatives | `Modern Web Application` | [https://cinetic-creatives.com/](https://cinetic-creatives.com/) |
| [citadelgroup-org](targets/citadelgroup-org/overview.md) | Citadel National Construction Group | `Modern Web Application` | [https://citadelgroup.org/](https://citadelgroup.org/) |
| [ciuslabs-com](targets/ciuslabs-com/overview.md) | CIUSLABS — Independent Product Lab for Apps & AI Tools | `Tailwind CSS` | [https://ciuslabs.com/](https://ciuslabs.com/) |
| [classe-squarespace-com](targets/classe-squarespace-com/overview.md) | Common Language | `Modern Web Application` | [https://classe.squarespace.com/?password=demo](https://classe.squarespace.com/?password=demo) |
| [clinia-com](targets/clinia-com/overview.md) | Patient Context for Healthcare AI | `Modern Web Application` | [https://clinia.com](https://clinia.com) |
| [clipdance-ai](targets/clipdance-ai/overview.md) | Seedance 2.0 - Free AI Video Generator | `Modern Web Application` | [https://clipdance.ai](https://clipdance.ai) |
| [clubcharlestown-com-au](targets/clubcharlestown-com-au/overview.md) | Home | `Modern Web Application` | [https://clubcharlestown.com.au/](https://clubcharlestown.com.au/) |
| [cobaltaf-org](targets/cobaltaf-org/overview.md) | Cobalt Abortion Fund | `Modern Web Application` | [https://cobaltaf.org/](https://cobaltaf.org/) |
| [coloniazacamil-com](targets/coloniazacamil-com/overview.md) | Colonia Zacamil | `Modern Web Application` | [https://coloniazacamil.com/](https://coloniazacamil.com/) |
| [concretaceramiche-it](targets/concretaceramiche-it/overview.md) | Concreta Ceramiche Artigianali Fatte a Mano | `Modern Web Application` | [https://concretaceramiche.it/](https://concretaceramiche.it/) |
| [constellations-icilalune-com](targets/constellations-icilalune-com/overview.md) | Constellation(s) — Immersive virtual 3D art exhibitions | `Modern Web Application` | [https://constellations.icilalune.com/](https://constellations.icilalune.com/) |
| [continuance-ai](targets/continuance-ai/overview.md) | Continuance - A novel by Chris Bennett | `Modern Web Application` | [https://continuance.ai/](https://continuance.ai/) |
| [crl-2026-webflow-io](targets/crl-2026-webflow-io/overview.md) | Creative Reference Library | `Modern Web Application` | [https://crl-2026.webflow.io/](https://crl-2026.webflow.io/) |
| [crun-ai](targets/crun-ai/overview.md) | One API for All Top AI Models – Cost-Effective AI API | `Modern Web Application` | [https://crun.ai](https://crun.ai) |
| [cue-onebranding-webflow-io](targets/cue-onebranding-webflow-io/overview.md) | Cue - Creating Unforgettable Experiences | `Modern Web Application` | [https://cue-onebranding.webflow.io/](https://cue-onebranding.webflow.io/) |
| [daddyyankee-com](targets/daddyyankee-com/overview.md) | Daddy Yankee | `Modern Web Application` | [https://daddyyankee.com/](https://daddyyankee.com/) |
| [daikifujita-com](targets/daikifujita-com/overview.md) | Daiki Fujita — Web & Interactive Designer | `Modern Web Application` | [https://daikifujita.com](https://daikifujita.com) |
| [dailymoscow-ru_mirpay](targets/dailymoscow-ru_mirpay/overview.md) | Спорт без лишних действий — Mir Pay × Daily Moscow | `Modern Web Application` | [https://dailymoscow.ru/mirpay](https://dailymoscow.ru/mirpay) |
| [dairyfoodbg-com](targets/dairyfoodbg-com/overview.md) | Dairy Food Bulgaria — Private-Label UHT Dairy Manufacturer | `Modern Web Application` | [https://dairyfoodbg.com/](https://dairyfoodbg.com/) |
| [dark-moon-org](targets/dark-moon-org/overview.md) | Darkmoon: Autonomous AI Penetration Testing Platform | `Modern Web Application` | [https://dark-moon.org/](https://dark-moon.org/) |
| [davaris-gr](targets/davaris-gr/overview.md) | Homepage - Davaris | `Modern Web Application` | [https://davaris.gr/](https://davaris.gr/) |
| [davidcata-com_en-musica](targets/davidcata-com_en-musica/overview.md) | Music — “Queridos todos:” and “Origen”, by David Catá | `Modern Web Application` | [https://davidcata.com/en/musica/](https://davidcata.com/en/musica/) |
| [dcspaces-co-uk](targets/dcspaces-co-uk/overview.md) | Chorley Builders | `Modern Web Application` | [https://dcspaces.co.uk/](https://dcspaces.co.uk/) |
| [deadlyponies-com](targets/deadlyponies-com/overview.md) | Deadly Ponies - Luxury Leather Bags & Accessories | `Modern Web Application` | [https://deadlyponies.com](https://deadlyponies.com) |
| [deathbyscroll-com](targets/deathbyscroll-com/overview.md) | Death by Scroll | `Modern Web Application` | [https://deathbyscroll.com](https://deathbyscroll.com) |
| [degacsid-com](targets/degacsid-com/overview.md) | DEGACSID | `Modern Web Application` | [https://degacsid.com/](https://degacsid.com/) |
| [delice-ca](targets/delice-ca/overview.md) | Accueil - Délice | `Modern Web Application` | [https://delice.ca/](https://delice.ca/) |
| [deltacafes-com_en](targets/deltacafes-com_en/overview.md) | Delta, coffee with heart | `Modern Web Application` | [https://deltacafes.com/en](https://deltacafes.com/en) |
| [dennypratama-com](targets/dennypratama-com/overview.md) | Denny Pratama · Product designer who now builds what he d... | `Modern Web Application` | [https://dennypratama.com](https://dennypratama.com) |
| [departmentofemotions-com](targets/departmentofemotions-com/overview.md) | Department of Emotions | `Modern Web Application` | [https://departmentofemotions.com/](https://departmentofemotions.com/) |
| [derive-ocean-com](targets/derive-ocean-com/overview.md) | Dérive — a contemplative game: a rowing boat on an endles... | `Modern Web Application` | [https://derive-ocean.com/](https://derive-ocean.com/) |
| [digitalofthings-studio](targets/digitalofthings-studio/overview.md) | digital of things · user experience digital studio | `Modern Web Application` | [https://digitalofthings.studio/](https://digitalofthings.studio/) |
| [diseinuz-com](targets/diseinuz-com/overview.md) | DISEINUZ — Bilbao Bizkaia Design Summit | `Modern Web Application` | [https://diseinuz.com/](https://diseinuz.com/) |
| [diversify-nz](targets/diversify-nz/overview.md) | diversify.nz | `Modern Web Application` | [https://diversify.nz](https://diversify.nz) |
| [douglus-co](targets/douglus-co/overview.md) | Douglus Nguyen — Web Designer from Vietnam | `Modern Web Application` | [https://douglus.co](https://douglus.co) |
| [dream-with-ai-com](targets/dream-with-ai-com/overview.md) | Dream with AI | `Modern Web Application` | [https://dream-with-ai.com](https://dream-with-ai.com) |
| [dreams-paulvl-eu](targets/dreams-paulvl-eu/overview.md) | I'm having bad dreams | `Modern Web Application` | [https://dreams.paulvl.eu/](https://dreams.paulvl.eu/) |
| [drshabri-com](targets/drshabri-com/overview.md) | Cosmetic Dentist & Facial Aesthetics, Marylebone | `Modern Web Application` | [https://drshabri.com/](https://drshabri.com/) |
| [dsquaredmedia-net](targets/dsquaredmedia-net/overview.md) | South Florida Marketing Agency | `Modern Web Application` | [https://dsquaredmedia.net](https://dsquaredmedia.net) |
| [duda-works](targets/duda-works/overview.md) | Duda Lima | `Modern Web Application` | [http://duda.works](http://duda.works) |
| [dwell-au](targets/dwell-au/overview.md) | Dwell | `Modern Web Application` | [https://dwell.au/](https://dwell.au/) |
| [earthwallet-com](targets/earthwallet-com/overview.md) | Earth Wallet — Real assets for unreal markets | `Modern Web Application` | [https://earthwallet.com/](https://earthwallet.com/) |
| [edisonfangworkshop-com](targets/edisonfangworkshop-com/overview.md) | Edison Fang Workshop | `Modern Web Application` | [https://edisonfangworkshop.com](https://edisonfangworkshop.com) |
| [effepinnastudio-com](targets/effepinnastudio-com/overview.md) | Fabio Pinna — Art Director e Graphic Designer | `Modern Web Application` | [https://effepinnastudio.com/](https://effepinnastudio.com/) |
| [ellioteriksson-com](targets/ellioteriksson-com/overview.md) | Elliot Eriksson — UI/UX, web & brand design, Stockholm & ... | `Modern Web Application` | [https://ellioteriksson.com/](https://ellioteriksson.com/) |
| [emmaus-agir-31-fr](targets/emmaus-agir-31-fr/overview.md) | Emmaüs A.G.I.R. — Boutiques solidaires à Toulouse et autour | `Next.js` | [https://emmaus-agir-31.fr/](https://emmaus-agir-31.fr/) |
| [equitifyasset-com](targets/equitifyasset-com/overview.md) | EquitiFy Assets | `Modern Web Application` | [https://equitifyasset.com/](https://equitifyasset.com/) |
| [errormade-tech](targets/errormade-tech/overview.md) | Entrance — Errormade | `Modern Web Application` | [https://errormade.tech/](https://errormade.tech/) |
| [estudioniksen-com](targets/estudioniksen-com/overview.md) | Estudio Niksen | `Modern Web Application` | [https://estudioniksen.com/](https://estudioniksen.com/) |
| [ethanwong-photography](targets/ethanwong-photography/overview.md) | Ethan W · Film-Inspired Wedding & Editorial Photographer ... | `Modern Web Application` | [http://ethanwong.photography](http://ethanwong.photography) |
| [ethiack-com](targets/ethiack-com/overview.md) | Ethiack | `Modern Web Application` | [https://ethiack.com/](https://ethiack.com/) |
| [example-app](targets/example-app/overview.md) | Example Domain | `Modern Web Application` | [https://example.com](https://example.com) |
| [exp-fiddle-digital](targets/exp-fiddle-digital/overview.md) | Fiddle.Digital — Experiments | `Modern Web Application` | [https://exp.fiddle.digital](https://exp.fiddle.digital) |
| [explorajourneys-com_int-en-explora-journal](targets/explorajourneys-com_int-en-explora-journal/overview.md) | The Explora Journal, A Magazine by Explora Journeys | `Modern Web Application` | [https://explorajourneys.com/int/en/explora-journal](https://explorajourneys.com/int/en/explora-journal) |
| [explore-auravinyl-com](targets/explore-auravinyl-com/overview.md) | Aura Vinyl Color Explorer | `Modern Web Application` | [https://explore.auravinyl.com](https://explore.auravinyl.com) |
| [explorewashingtonpark-org](targets/explorewashingtonpark-org/overview.md) | Explore Washington Park | `Vue` | [https://explorewashingtonpark.org](https://explorewashingtonpark.org) |
| [exspeedia-com](targets/exspeedia-com/overview.md) | Official IShowSpeed Travel Site Powered by Expedia | `Vue` | [https://exspeedia.com](https://exspeedia.com) |
| [f-list-cleancreatives-org](targets/f-list-cleancreatives-org/overview.md) | F-List 2026 | `Modern Web Application` | [https://f-list.cleancreatives.org/](https://f-list.cleancreatives.org/) |
| [fabiantjoeaon-com](targets/fabiantjoeaon-com/overview.md) | Fabian Tjoe-A-On — Creative technologist | `Modern Web Application` | [https://fabiantjoeaon.com](https://fabiantjoeaon.com) |
| [faithibiza-com](targets/faithibiza-com/overview.md) | Faith Ibiza | `Modern Web Application` | [https://faithibiza.com/](https://faithibiza.com/) |
| [familyservicelincoln-org](targets/familyservicelincoln-org/overview.md) | Family Service Lincoln: Everyone Deserves the Chance to T... | `Tailwind CSS` | [https://familyservicelincoln.org](https://familyservicelincoln.org) |
| [fighterready-com](targets/fighterready-com/overview.md) | Fighter Ready — UK Combat Sports Matchmaking Platform | `Modern Web Application` | [https://fighterready.com/](https://fighterready.com/) |
| [filmmaker-framer-media](targets/filmmaker-framer-media/overview.md) | Site Not Found | `Modern Web Application` | [https://filmmaker.framer.media/](https://filmmaker.framer.media/) |
| [findra-art](targets/findra-art/overview.md) | Findra: the AI character feed | `Modern Web Application` | [https://findra.art/](https://findra.art/) |
| [fineacts-co](targets/fineacts-co/overview.md) | fineacts-co | `Modern Web Application` | [https://fineacts.co/](https://fineacts.co/) |
| [fitosauna-com](targets/fitosauna-com/overview.md) | fitosauna.com | `Modern Web Application` | [https://fitosauna.com/](https://fitosauna.com/) |
| [flycrooked-com](targets/flycrooked-com/overview.md) | Crow · Trip planner and flight finder for iPhone | `Modern Web Application` | [https://flycrooked.com/](https://flycrooked.com/) |
| [fondation-canadiens-com](targets/fondation-canadiens-com/overview.md) | Fondation des Canadiens pour l'enfance - Bouger pour grandir | `Modern Web Application` | [https://fondation.canadiens.com/](https://fondation.canadiens.com/) |
| [fontsight-xyz](targets/fontsight-xyz/overview.md) | Fontsight: What Font Is That? Font Finder for Chrome | `Modern Web Application` | [https://fontsight.xyz/](https://fontsight.xyz/) |
| [forgeautomotive-co-uk](targets/forgeautomotive-co-uk/overview.md) | Bespoke Vehicle Builds & Styling | `Modern Web Application` | [https://forgeautomotive.co.uk/](https://forgeautomotive.co.uk/) |
| [foxvaluations-com-au](targets/foxvaluations-com-au/overview.md) | Property valuations Brisbane | `Modern Web Application` | [https://foxvaluations.com.au](https://foxvaluations.com.au) |
| [fromearth-love](targets/fromearth-love/overview.md) | fromearth · 2050 — Explore climate projections | `Modern Web Application` | [http://fromearth.love](http://fromearth.love) |
| [gallery-play-be](targets/gallery-play-be/overview.md) | Home - Gallery Play | `Modern Web Application` | [https://gallery-play.be/](https://gallery-play.be/) |
| [giallostudio-it_en-the-experience](targets/giallostudio-it_en-the-experience/overview.md) | The Experience: Milan lights up in yellow | `Modern Web Application` | [https://giallostudio.it/en/the-experience](https://giallostudio.it/en/the-experience) |
| [giga-ai](targets/giga-ai/overview.md) | Giga: AI support agents that improve your metrics | `Modern Web Application` | [https://giga.ai/](https://giga.ai/) |
| [giordanobetti-com](targets/giordanobetti-com/overview.md) | Giordano Betti - Independent Cinematographer | `Tailwind CSS` | [https://giordanobetti.com/](https://giordanobetti.com/) |
| [glinto-co-kr](targets/glinto-co-kr/overview.md) | Glinto — Creative studio | `Modern Web Application` | [https://glinto.co.kr](https://glinto.co.kr) |
| [gmxdigital-com_en](targets/gmxdigital-com_en/overview.md) | GMX Digital — Visual Engineering for Real Estate Launches | `Modern Web Application` | [https://gmxdigital.com/en/](https://gmxdigital.com/en/) |
| [gpg-dops-agency](targets/gpg-dops-agency/overview.md) | Garvinpromo | `Modern Web Application` | [https://gpg.dops.agency/](https://gpg.dops.agency/) |
| [gracefashion-ai](targets/gracefashion-ai/overview.md) | KI-Fotostudio für Mode: Bilder ohne Shooting | `Modern Web Application` | [https://gracefashion.ai](https://gracefashion.ai) |
| [grail-app-com](targets/grail-app-com/overview.md) | Grail: Real-world quests, every day | `Modern Web Application` | [https://grail-app.com/](https://grail-app.com/) |
| [grids03-obys-agency](targets/grids03-obys-agency/overview.md) | Grids — DES Season 03 | `Modern Web Application` | [https://grids03.obys.agency/](https://grids03.obys.agency/) |
| [grubogrubo-com](targets/grubogrubo-com/overview.md) | GruboGrubo — Creative Ideas & Visual Production Studio | `Modern Web Application` | [https://grubogrubo.com](https://grubogrubo.com) |
| [guillaumecolombel-fr](targets/guillaumecolombel-fr/overview.md) | Guillaume Colombel — Freelance Interactive Developer | `Modern Web Application` | [https://guillaumecolombel.fr/](https://guillaumecolombel.fr/) |
| [halloween-ferayna-com](targets/halloween-ferayna-com/overview.md) | Every brief has a face | `Modern Web Application` | [https://halloween.ferayna.com/](https://halloween.ferayna.com/) |
| [heirest-com](targets/heirest-com/overview.md) | HEIREST | `Tailwind CSS` | [https://heirest.com/](https://heirest.com/) |
| [helmetverse-ai](targets/helmetverse-ai/overview.md) | Helmetverse | `Modern Web Application` | [https://helmetverse.ai/](https://helmetverse.ai/) |
| [henrietta-wearetattoodigital-com](targets/henrietta-wearetattoodigital-com/overview.md) | Henrietta Said : Scandalously Spicy | `Modern Web Application` | [https://henrietta.wearetattoodigital.com/](https://henrietta.wearetattoodigital.com/) |
| [henwoodcourt-co-uk](targets/henwoodcourt-co-uk/overview.md) | Henwood Court | `Modern Web Application` | [https://henwoodcourt.co.uk](https://henwoodcourt.co.uk) |
| [herasymenkox-com](targets/herasymenkox-com/overview.md) | Yehor Herasymenko — Digital Designer | `Modern Web Application` | [https://herasymenkox.com/](https://herasymenkox.com/) |
| [heronaiapp-com](targets/heronaiapp-com/overview.md) | Heron AI | `Modern Web Application` | [https://heronaiapp.com/](https://heronaiapp.com/) |
| [hole-money](targets/hole-money/overview.md) | Money Hole | `Modern Web Application` | [https://hole.money](https://hole.money) |
| [holmchrome-byholm-co](targets/holmchrome-byholm-co/overview.md) | HOLMCHROME · Portrait Photography | `Modern Web Application` | [https://holmchrome.byholm.co/](https://holmchrome.byholm.co/) |
| [hopecancerresources-org](targets/hopecancerresources-org/overview.md) | Hope Cancer Resources - Support. Educate. Prevent. | `Modern Web Application` | [https://hopecancerresources.org/](https://hopecancerresources.org/) |
| [hotelaurelia-online](targets/hotelaurelia-online/overview.md) | Villa Aurelia — Butik Lüks Otel & Rezervasyon | `Modern Web Application` | [https://hotelaurelia.online/](https://hotelaurelia.online/) |
| [houseofgiants-com](targets/houseofgiants-com/overview.md) | House of Giants | `Modern Web Application` | [https://houseofgiants.com](https://houseofgiants.com) |
| [hoyojerez-com](targets/hoyojerez-com/overview.md) | HOYO Jerez · Discoteca en Jerez de la Frontera | `Modern Web Application` | [https://hoyojerez.com/](https://hoyojerez.com/) |
| [ieqtechnology-com](targets/ieqtechnology-com/overview.md) | IEQ Technology | `Modern Web Application` | [https://ieqtechnology.com/](https://ieqtechnology.com/) |
| [iginusa-com](targets/iginusa-com/overview.md) | IGIN USA | `Modern Web Application` | [https://iginusa.com](https://iginusa.com) |
| [imdday-ch](targets/imdday-ch/overview.md) | IMDDay 2026 | `Modern Web Application` | [https://imdday.ch/](https://imdday.ch/) |
| [infinitytechstack-uk_pulsebridge](targets/infinitytechstack-uk_pulsebridge/overview.md) | PulseBridge [2026] | `Modern Web Application` | [https://infinitytechstack.uk/pulsebridge](https://infinitytechstack.uk/pulsebridge) |
| [inherited-band](targets/inherited-band/overview.md) | INHERITED | `Modern Web Application` | [https://inherited.band/](https://inherited.band/) |
| [inks-studio](targets/inks-studio/overview.md) | Ink Studio - UI UX Design, CRO & Webflow Development Agency | `Modern Web Application` | [http://inks.studio/](http://inks.studio/) |
| [iroom-devinthehood-com](targets/iroom-devinthehood-com/overview.md) | iRoom framework 3 | `Modern Web Application` | [https://iroom.devinthehood.com/](https://iroom.devinthehood.com/) |
| [its-tomo-dev](targets/its-tomo-dev/overview.md) | its_tomo - creative engineer | `Tailwind CSS` | [https://its-tomo.dev/](https://its-tomo.dev/) |
| [janiswanger-ch](targets/janiswanger-ch/overview.md) | Janis Wanger — Creative Engineer in Bern | `Tailwind CSS` | [https://janiswanger.ch](https://janiswanger.ch) |
| [jaspreetsingh-xyz](targets/jaspreetsingh-xyz/overview.md) | Jaspreet Singh | `Modern Web Application` | [https://jaspreetsingh.xyz/](https://jaspreetsingh.xyz/) |
| [jetalto-com](targets/jetalto-com/overview.md) | JetALto, Private Jet Charter · Fly Anywhere, On Your Sche... | `Modern Web Application` | [https://jetalto.com/](https://jetalto.com/) |
| [jimo-ai_product-ai](targets/jimo-ai_product-ai/overview.md) | AI Agent for User Onboarding in SaaS | `Modern Web Application` | [https://jimo.ai/product/ai](https://jimo.ai/product/ai) |
| [jjettas-com](targets/jjettas-com/overview.md) | Justin Jefferson | `Tailwind CSS` | [https://jjettas.com](https://jjettas.com) |
| [jld2nd-dev](targets/jld2nd-dev/overview.md) | JLD'2nd – Designer & Developer | `Modern Web Application` | [https://jld2nd.dev](https://jld2nd.dev) |
| [jockey-stuudio-xyz](targets/jockey-stuudio-xyz/overview.md) | Jockey by TwelveLabs: The Video Intelligence Agent | `Modern Web Application` | [https://jockey.stuudio.xyz/](https://jockey.stuudio.xyz/) |
| [johnhardy-com_collections-billie-eilish-and-finneas](targets/johnhardy-com_collections-billie-eilish-and-finneas/overview.md) | Billie Eilish and FINNEAS – John Hardy | `Vue` | [https://johnhardy.com/collections/billie-eilish-and-finneas](https://johnhardy.com/collections/billie-eilish-and-finneas) |
| [jonmccormack-com](targets/jonmccormack-com/overview.md) | Patterns - Jon McCormack | `Modern Web Application` | [https://jonmccormack.com/](https://jonmccormack.com/) |
| [jozue-fr](targets/jozue-fr/overview.md) | Josué Pichot, freelance art director and photographer in ... | `Modern Web Application` | [https://jozue.fr](https://jozue.fr) |
| [kamdalej-sk_en](targets/kamdalej-sk_en/overview.md) | Mastercard | `Vue` | [https://kamdalej.sk/en](https://kamdalej.sk/en) |
| [karma-tracks-com](targets/karma-tracks-com/overview.md) | karma tracks | `Modern Web Application` | [https://karma-tracks.com/](https://karma-tracks.com/) |
| [kelvin-8b-com](targets/kelvin-8b-com/overview.md) | Kelvin — three nights of music, filmed in heat | `Modern Web Application` | [https://kelvin.8b.com/](https://kelvin.8b.com/) |
| [key-co](targets/key-co/overview.md) | KEY.co | `Modern Web Application` | [https://key.co/](https://key.co/) |
| [kindi-land](targets/kindi-land/overview.md) | Kindi & Kitir — a confectionery manufacturer in Turkmenistan | `Modern Web Application` | [https://kindi.land/](https://kindi.land/) |
| [kingriver-com-au](targets/kingriver-com-au/overview.md) | Australian Wagyu Beef | `Modern Web Application` | [https://kingriver.com.au/](https://kingriver.com.au/) |
| [kinoria-studio](targets/kinoria-studio/overview.md) | KINORIA | `Modern Web Application` | [https://kinoria.studio/](https://kinoria.studio/) |
| [kissbranding-co-uk](targets/kissbranding-co-uk/overview.md) | Kiss | `Modern Web Application` | [https://kissbranding.co.uk/](https://kissbranding.co.uk/) |
| [klad-design](targets/klad-design/overview.md) | Multidisciplinary Design Syndicate – KLAD | `Modern Web Application` | [https://klad.design/](https://klad.design/) |
| [kohenavocats-com_avocats-droit-famille-paris](targets/kohenavocats-com_avocats-droit-famille-paris/overview.md) | Avocat Droit de la Famille Paris | `Modern Web Application` | [https://kohenavocats.com/avocats-droit-famille-paris/](https://kohenavocats.com/avocats-droit-famille-paris/) |
| [konkelectrical-com](targets/konkelectrical-com/overview.md) | Konk Electrical | `Modern Web Application` | [https://konkelectrical.com/](https://konkelectrical.com/) |
| [ksenpanchenko-com](targets/ksenpanchenko-com/overview.md) | Ksen Panchenko — UX/UI & Product Designer in Dublin · Fin... | `Modern Web Application` | [https://ksenpanchenko.com/](https://ksenpanchenko.com/) |
| [labellavista-es](targets/labellavista-es/overview.md) | LABELLAVISTA — Creative production co. | `Modern Web Application` | [https://labellavista.es/](https://labellavista.es/) |
| [labs-griflan-com](targets/labs-griflan-com/overview.md) | Griflan Labs | `Modern Web Application` | [https://labs.griflan.com/](https://labs.griflan.com/) |
| [ladolfinajumping-com](targets/ladolfinajumping-com/overview.md) | La Dolfina Jumping. World class genetics, breed in Argentina | `Modern Web Application` | [https://ladolfinajumping.com/](https://ladolfinajumping.com/) |
| [lajoya-foods-com_en](targets/lajoya-foods-com_en/overview.md) | LAJOYA GOURMET | `Modern Web Application` | [https://lajoya-foods.com/en](https://lajoya-foods.com/en) |
| [later-com_made-you-look](targets/later-com_made-you-look/overview.md) | Made You Look: Campaigns so good you break the algorithm. | `Tailwind CSS` | [https://later.com/made-you-look/](https://later.com/made-you-look/) |
| [launch-joinautopilot-com](targets/launch-joinautopilot-com/overview.md) | Home | `Modern Web Application` | [https://launch.joinautopilot.com](https://launch.joinautopilot.com) |
| [layernative-com_tinkeroll](targets/layernative-com_tinkeroll/overview.md) | Tinkeroll — Build the road. Tilt the marble. | `Modern Web Application` | [https://layernative.com/tinkeroll/](https://layernative.com/tinkeroll/) |
| [layersoftime-studio](targets/layersoftime-studio/overview.md) | LAYERS OF TIME — The show runs on our clock. | `Modern Web Application` | [https://layersoftime.studio/](https://layersoftime.studio/) |
| [layrmedia-com](targets/layrmedia-com/overview.md) | LAYR Media | `Modern Web Application` | [https://layrmedia.com/](https://layrmedia.com/) |
| [lcg-media](targets/lcg-media/overview.md) | LCG | `Modern Web Application` | [https://lcg.media](https://lcg.media) |
| [legacybridge-software](targets/legacybridge-software/overview.md) | AI Document Entry for AS/400 & Legacy Systems | `Modern Web Application` | [https://legacybridge.software/](https://legacybridge.software/) |
| [lenvalproperties-com](targets/lenvalproperties-com/overview.md) | Lenval Properties — Creators of Refined Living & Iconic S... | `Modern Web Application` | [https://lenvalproperties.com](https://lenvalproperties.com) |
| [levigav-com](targets/levigav-com/overview.md) | Levi Gavrilut · I build what I want to exist | `Tailwind CSS` | [https://levigav.com](https://levigav.com) |
| [lfs-org-uk](targets/lfs-org-uk/overview.md) | London Film School | `Modern Web Application` | [https://lfs.org.uk/](https://lfs.org.uk/) |
| [lifetimepastapass-com](targets/lifetimepastapass-com/overview.md) | LIFETIME PASTA PASS | `Modern Web Application` | [https://lifetimepastapass.com](https://lifetimepastapass.com) |
| [lofliballs-com](targets/lofliballs-com/overview.md) | LoFli Balls—Innovative Training Tools for Youth Athletes ... | `Modern Web Application` | [http://lofliballs.com](http://lofliballs.com) |
| [lolawilde-com](targets/lolawilde-com/overview.md) | LOLA WILDE — Learning Me | `Modern Web Application` | [https://lolawilde.com/](https://lolawilde.com/) |
| [loopsii-com](targets/loopsii-com/overview.md) | Loopsii: the all-in-one app for freelancers | `Modern Web Application` | [https://loopsii.com/](https://loopsii.com/) |
| [loot-games-ru](targets/loot-games-ru/overview.md) | LOOT – награды в играх за активность в реальной жизни | `Modern Web Application` | [https://loot-games.ru](https://loot-games.ru) |
| [lorenzolottici-it_en](targets/lorenzolottici-it_en/overview.md) | Lorenzo Lottici · Order in chaos | `Tailwind CSS` | [https://lorenzolottici.it/en](https://lorenzolottici.it/en) |
| [lpas-com](targets/lpas-com/overview.md) | LPAS - Architecture and Interiors | `Modern Web Application` | [https://lpas.com/](https://lpas.com/) |
| [m3-pg-de](targets/m3-pg-de/overview.md) | M3 Planungsgruppe | `Modern Web Application` | [https://m3-pg.de](https://m3-pg.de) |
| [macmillan-studio](targets/macmillan-studio/overview.md) | Christian MacMillan · Independent Tech Lead—Developer | `Modern Web Application` | [https://macmillan.studio](https://macmillan.studio) |
| [madetodisrupt-com](targets/madetodisrupt-com/overview.md) | Disrupt | `Modern Web Application` | [https://madetodisrupt.com](https://madetodisrupt.com) |
| [magicshot-ai](targets/magicshot-ai/overview.md) | AI Image, Video & Audio Generator all in One Plan | `Modern Web Application` | [https://magicshot.ai](https://magicshot.ai) |
| [manifesto-blandina-org](targets/manifesto-blandina-org/overview.md) | Connect, Create, Change: Manifesto of Blandina | `Modern Web Application` | [https://manifesto.blandina.org/](https://manifesto.blandina.org/) |
| [matchball-today](targets/matchball-today/overview.md) | Matchball · Football quiz: name the match ball in flight | `Modern Web Application` | [https://matchball.today/](https://matchball.today/) |
| [matthisgarnier-com](targets/matthisgarnier-com/overview.md) | Matthis Garnier · Head of Creative Engineering, Polymarket | `Modern Web Application` | [https://matthisgarnier.com](https://matthisgarnier.com) |
| [mauricemoynihan-com](targets/mauricemoynihan-com/overview.md) | Maurice Moynihan | `Modern Web Application` | [https://mauricemoynihan.com](https://mauricemoynihan.com) |
| [mejuma-tuscany-com](targets/mejuma-tuscany-com/overview.md) | Mejuma Tuscany | `Modern Web Application` | [https://mejuma-tuscany.com/](https://mejuma-tuscany.com/) |
| [members-play-lacoste-com_ace-breaker-rg](targets/members-play-lacoste-com_ace-breaker-rg/overview.md) | Lacoste - Ace breaker | `Vue` | [https://members-play.lacoste.com/ace-breaker-rg](https://members-play.lacoste.com/ace-breaker-rg) |
| [michellekayewashington-com](targets/michellekayewashington-com/overview.md) | Michelle Kaye — Fine Arts | `Modern Web Application` | [https://michellekayewashington.com/](https://michellekayewashington.com/) |
| [microdose-studio](targets/microdose-studio/overview.md) | Microdose Studio - Design & Development Agency for Startups | `Modern Web Application` | [https://microdose.studio/](https://microdose.studio/) |
| [midnightvideo-cuchillo-rocks](targets/midnightvideo-cuchillo-rocks/overview.md) | Cuchillo Midnight Video | `Modern Web Application` | [https://midnightvideo.cuchillo.rocks/](https://midnightvideo.cuchillo.rocks/) |
| [miligram-pt](targets/miligram-pt/overview.md) | Miligram Brand Agency | `Modern Web Application` | [https://miligram.pt](https://miligram.pt) |
| [milky-solar](targets/milky-solar/overview.md) | Earth | `Modern Web Application` | [https://milky.solar](https://milky.solar) |
| [milledollars-fr](targets/milledollars-fr/overview.md) | MilleDollars | `Modern Web Application` | [https://milledollars.fr/](https://milledollars.fr/) |
| [mindofakira-com](targets/mindofakira-com/overview.md) | Mind of Akira | `Modern Web Application` | [http://mindofakira.com](http://mindofakira.com) |
| [mms-inherited-band](targets/mms-inherited-band/overview.md) | INHERITED – ME, MYSELF & SAM (EP DEBUT) | `Modern Web Application` | [https://mms.inherited.band/](https://mms.inherited.band/) |
| [moderncraftaz-com](targets/moderncraftaz-com/overview.md) | Select A Location | `Modern Web Application` | [https://moderncraftaz.com/](https://moderncraftaz.com/) |
| [mont-rural-emblematica-agency](targets/mont-rural-emblematica-agency/overview.md) | MontRural — Private Masia Among the Vineyards of Penedès | `Modern Web Application` | [https://mont-rural.emblematica.agency](https://mont-rural.emblematica.agency) |
| [montarville-ca](targets/montarville-ca/overview.md) | montarville | `Modern Web Application` | [https://montarville.ca/](https://montarville.ca/) |
| [monument-tv](targets/monument-tv/overview.md) | Homepage - Monument | `Modern Web Application` | [https://monument.tv/](https://monument.tv/) |
| [morphowater-com](targets/morphowater-com/overview.md) | MORPHO | `Modern Web Application` | [https://morphowater.com](https://morphowater.com) |
| [morrow-valerian-studio](targets/morrow-valerian-studio/overview.md) | MORROW | `Modern Web Application` | [https://morrow.valerian.studio](https://morrow.valerian.studio) |
| [mosaic-flabbergast-agency](targets/mosaic-flabbergast-agency/overview.md) | Mosaic – Split & Back Up Your Seed Phrase | `Tailwind CSS` | [https://mosaic.flabbergast.agency](https://mosaic.flabbergast.agency) |
| [mrcresidencesbocaraton-com](targets/mrcresidencesbocaraton-com/overview.md) | Mr. C Residences Boca Raton | `Modern Web Application` | [https://mrcresidencesbocaraton.com](https://mrcresidencesbocaraton.com) |
| [mstage-group-jp](targets/mstage-group-jp/overview.md) | ERROR: The request could not be satisfied | `Modern Web Application` | [https://mstage-group.jp/](https://mstage-group.jp/) |
| [mubien-com](targets/mubien-com/overview.md) | mubien-com | `Modern Web Application` | [https://mubien.com/](https://mubien.com/) |
| [mychess-events](targets/mychess-events/overview.md) | Find Chess Tournaments Worldwide | `Modern Web Application` | [https://mychess.events/](https://mychess.events/) |
| [myfrida-com](targets/myfrida-com/overview.md) | My Frida | `Modern Web Application` | [https://myfrida.com/](https://myfrida.com/) |
| [nader-io](targets/nader-io/overview.md) | Nader Cserny | `Modern Web Application` | [https://nader.io](https://nader.io) |
| [nakagawa-corp-com](targets/nakagawa-corp-com/overview.md) | 久留米・うきはで注文住宅を建てるなら株式会社ナカガワ（ナカガワホーム） | `Modern Web Application` | [https://nakagawa-corp.com/](https://nakagawa-corp.com/) |
| [namaha-healthcare](targets/namaha-healthcare/overview.md) | Namaha Healthcare | `Modern Web Application` | [https://namaha.healthcare](https://namaha.healthcare) |
| [navtec-com](targets/navtec-com/overview.md) | Moab Adventure Tours | `Modern Web Application` | [https://navtec.com/](https://navtec.com/) |
| [newminds-studio_concept-elune](targets/newminds-studio_concept-elune/overview.md) | ELUNE Women's Health App UX/UI Concept | `Modern Web Application` | [https://newminds.studio/concept-elune](https://newminds.studio/concept-elune) |
| [nickho-motorsports-nl](targets/nickho-motorsports-nl/overview.md) | Nick Ho - Dutch Racing Driver | `Modern Web Application` | [https://nickho-motorsports.nl/](https://nickho-motorsports.nl/) |
| [no-merci-michel-com](targets/no-merci-michel-com/overview.md) | No Mercy Michel | `Vue` | [https://no.merci-michel.com](https://no.merci-michel.com) |
| [nodenza-com](targets/nodenza-com/overview.md) | Home | `Modern Web Application` | [https://nodenza.com/](https://nodenza.com/) |
| [noho-ink](targets/noho-ink/overview.md) | Noho | `Modern Web Application` | [https://noho.ink](https://noho.ink) |
| [noravale-framer-website](targets/noravale-framer-website/overview.md) | Blankit – Ultimate Portfolio System for Framer | `Modern Web Application` | [https://noravale.framer.website/](https://noravale.framer.website/) |
| [north-cloud](targets/north-cloud/overview.md) | North - Take control of your cloud costs with AI-powered ... | `Modern Web Application` | [https://north.cloud](https://north.cloud) |
| [oblikworks-com](targets/oblikworks-com/overview.md) | oblikworks | `Modern Web Application` | [https://oblikworks.com/](https://oblikworks.com/) |
| [offform-net](targets/offform-net/overview.md) | offform-net | `Modern Web Application` | [https://offform.net/](https://offform.net/) |
| [offpossible-com](targets/offpossible-com/overview.md) | OffPossible | `Modern Web Application` | [https://offpossible.com/](https://offpossible.com/) |
| [ofrenda-davidlangarica-dev](targets/ofrenda-davidlangarica-dev/overview.md) | OFRENDA — Create a personal Día de Muertos altar | `Modern Web Application` | [https://ofrenda.davidlangarica.dev](https://ofrenda.davidlangarica.dev) |
| [oliviaarents-com](targets/oliviaarents-com/overview.md) | OliviaOS 96 — Personal Edition | `Modern Web Application` | [https://oliviaarents.com/](https://oliviaarents.com/) |
| [ondocollective-jp](targets/ondocollective-jp/overview.md) | Ondo Collective | `Modern Web Application` | [https://ondocollective.jp/](https://ondocollective.jp/) |
| [onecoldnight-com](targets/onecoldnight-com/overview.md) | The Little Match Girl | `Modern Web Application` | [https://onecoldnight.com/](https://onecoldnight.com/) |
| [opportunity-waltonfamilyfoundation-org](targets/opportunity-waltonfamilyfoundation-org/overview.md) | Access to Opportunity: Gallup Research | `Modern Web Application` | [https://opportunity.waltonfamilyfoundation.org/](https://opportunity.waltonfamilyfoundation.org/) |
| [overworldaudio-com](targets/overworldaudio-com/overview.md) | Overworld Audio | `Modern Web Application` | [https://overworldaudio.com/](https://overworldaudio.com/) |
| [palaceskateboards-com](targets/palaceskateboards-com/overview.md) | PALACE SKATEBOARDS | `Modern Web Application` | [https://palaceskateboards.com/](https://palaceskateboards.com/) |
| [palominoprod-com](targets/palominoprod-com/overview.md) | Palomino — Cinematic Sports & Brand Films | `Next.js` | [https://palominoprod.com/](https://palominoprod.com/) |
| [pankow-band](targets/pankow-band/overview.md) | Die Pankow Zeitmaschine - Website der Berliner Rockband P... | `Modern Web Application` | [https://pankow.band](https://pankow.band) |
| [patmos-studio](targets/patmos-studio/overview.md) | Patmos | `Tailwind CSS` | [https://patmos.studio/](https://patmos.studio/) |
| [pda-archi_en](targets/pda-archi_en/overview.md) | Architecture firm in Paris: renovation, refurbishment — PDA | `Modern Web Application` | [https://pda.archi/en](https://pda.archi/en) |
| [peabodyhouse-com](targets/peabodyhouse-com/overview.md) | Peabody House • Digital Brand World Implementation Studio | `Modern Web Application` | [https://peabodyhouse.com](https://peabodyhouse.com) |
| [peaches-world](targets/peaches-world/overview.md) | Peaches – Webdesign Pratteln, Basel | `Modern Web Application` | [https://peaches.world/](https://peaches.world/) |
| [perappelgren-de](targets/perappelgren-de/overview.md) | Per Appelgren | `Modern Web Application` | [https://perappelgren.de/](https://perappelgren.de/) |
| [performeurope-eu](targets/performeurope-eu/overview.md) | Perform Europe - Reimagine International Touring | `Modern Web Application` | [https://performeurope.eu/](https://performeurope.eu/) |
| [phin-helenadang-work](targets/phin-helenadang-work/overview.md) | PHIN PHIN · Saigon coffee, stirred by you | `Modern Web Application` | [https://phin.helenadang.work/](https://phin.helenadang.work/) |
| [pinreply-com](targets/pinreply-com/overview.md) | PinReply — Design feedback, in the right place | `Modern Web Application` | [https://pinreply.com/](https://pinreply.com/) |
| [pixlpin-com_designs](targets/pixlpin-com_designs/overview.md) | Pixlpin: 58K+ Free UI Designs, App Screens, Motion & Grap... | `Modern Web Application` | [https://pixlpin.com/designs](https://pixlpin.com/designs) |
| [pixvibe-ai](targets/pixvibe-ai/overview.md) | PixVibe — Free Background Remover, Converter & Upscaler | `Modern Web Application` | [https://pixvibe.ai](https://pixvibe.ai) |
| [plastic-audio_dot](targets/plastic-audio_dot/overview.md) | Record internal audio on Mac, with key and BPM · DOT | `Modern Web Application` | [https://plastic.audio/dot/](https://plastic.audio/dot/) |
| [plastic-ocean-com](targets/plastic-ocean-com/overview.md) | Plastic Ocean | `Modern Web Application` | [http://plastic-ocean.com/](http://plastic-ocean.com/) |
| [powa-snp-agency](targets/powa-snp-agency/overview.md) | Donate to POWA & Stand for Women's Equality | `Next.js` | [https://powa.snp.agency/](https://powa.snp.agency/) |
| [premotio-com](targets/premotio-com/overview.md) | premotio — finished design into polished motion | `Modern Web Application` | [https://premotio.com/](https://premotio.com/) |
| [preymaker-com](targets/preymaker-com/overview.md) | Preymaker | `Modern Web Application` | [https://preymaker.com/](https://preymaker.com/) |
| [productionportugal-com](targets/productionportugal-com/overview.md) | Production Portugal: Your trusted film production company... | `Modern Web Application` | [https://productionportugal.com/](https://productionportugal.com/) |
| [pyzhevsky-estate](targets/pyzhevsky-estate/overview.md) | Pyzhevsky — official website of a deluxe residence five m... | `Modern Web Application` | [https://pyzhevsky.estate/](https://pyzhevsky.estate/) |
| [re-cycle-org](targets/re-cycle-org/overview.md) | Re-Cycle | `Modern Web Application` | [https://re-cycle.org/](https://re-cycle.org/) |
| [realevate-agency](targets/realevate-agency/overview.md) | Realevate | `Modern Web Application` | [https://realevate.agency/](https://realevate.agency/) |
| [reapi-ai_models-gpt-image-2-5](targets/reapi-ai_models-gpt-image-2-5/overview.md) | GPT Image 2.5 — Sharper Detail, Precise Editing | `Modern Web Application` | [https://reapi.ai/models/gpt-image-2-5](https://reapi.ai/models/gpt-image-2-5) |
| [recurziv-com](targets/recurziv-com/overview.md) | Recurziv — Web & App Development Studio in Goa | `Modern Web Application` | [https://recurziv.com](https://recurziv.com) |
| [reelmotion-fit](targets/reelmotion-fit/overview.md) | Reel Motion: Turn Workout Videos Into Exercise Routines | `Modern Web Application` | [https://reelmotion.fit/](https://reelmotion.fit/) |
| [relevovinco-com](targets/relevovinco-com/overview.md) | Relevo & Vinco — inkless packaging, pressed into the board | `Modern Web Application` | [https://relevovinco.com/](https://relevovinco.com/) |
| [residences-loamhouse-com-au](targets/residences-loamhouse-com-au/overview.md) | Loam House — Sandringham | `Modern Web Application` | [https://residences.loamhouse.com.au](https://residences.loamhouse.com.au) |
| [revelatio-studio](targets/revelatio-studio/overview.md) | Revelatio | `Modern Web Application` | [https://revelatio.studio/](https://revelatio.studio/) |
| [rialto-com-au](targets/rialto-com-au/overview.md) | Rialto | `Modern Web Application` | [https://rialto.com.au/](https://rialto.com.au/) |
| [ridetorio-com](targets/ridetorio-com/overview.md) | The Ride to Rio · Bicycle documentary, Los Angeles to Rio | `Modern Web Application` | [https://ridetorio.com/](https://ridetorio.com/) |
| [ringpopcandy-com](targets/ringpopcandy-com/overview.md) | Ring Pop® — Candy for Every Celebration | `Modern Web Application` | [https://ringpopcandy.com/](https://ringpopcandy.com/) |
| [robertoattanasio-com_en](targets/robertoattanasio-com_en/overview.md) | Roberto Attanasio | `Modern Web Application` | [https://robertoattanasio.com/en](https://robertoattanasio.com/en) |
| [ross-oneill-com](targets/ross-oneill-com/overview.md) | Ross O'Neill | `Modern Web Application` | [https://ross-oneill.com/](https://ross-oneill.com/) |
| [rozaliabomawrites-com](targets/rozaliabomawrites-com/overview.md) | Rozalia Boma — Multicultural Romance Author | `Modern Web Application` | [https://rozaliabomawrites.com/](https://rozaliabomawrites.com/) |
| [rubenwalma-nl](targets/rubenwalma-nl/overview.md) | Ruben Walma – Filmmaker & videoproductie Groningen | `Modern Web Application` | [https://rubenwalma.nl/](https://rubenwalma.nl/) |
| [runtimewire-com](targets/runtimewire-com/overview.md) | RuntimeWire: Breaking tech news. Before everyone else. | `Modern Web Application` | [https://runtimewire.com](https://runtimewire.com) |
| [ruthgriffioen-art](targets/ruthgriffioen-art/overview.md) | Ruth Griffioen – Colourful paintings & art prints | `Modern Web Application` | [https://ruthgriffioen.art/](https://ruthgriffioen.art/) |
| [sadok-mx](targets/sadok-mx/overview.md) | Sadok Cervantes · \Designer \Engineer \Entrepreneur | `Modern Web Application` | [https://sadok.mx/](https://sadok.mx/) |
| [santalarch-com](targets/santalarch-com/overview.md) | Santalarch | `Modern Web Application` | [https://santalarch.com](https://santalarch.com) |
| [santionispirits-com](targets/santionispirits-com/overview.md) | Not Supported | `Modern Web Application` | [https://santionispirits.com/](https://santionispirits.com/) |
| [sc-aesthetic-labs-com](targets/sc-aesthetic-labs-com/overview.md) | Digital Systems for Visible Trust – S/C Lab | `Modern Web Application` | [https://sc-aesthetic-labs.com/](https://sc-aesthetic-labs.com/) |
| [secure-the-unknown-cyera-com](targets/secure-the-unknown-cyera-com/overview.md) | Not Supported | `Modern Web Application` | [https://secure-the-unknown.cyera.com/](https://secure-the-unknown.cyera.com/) |
| [seedance3-si](targets/seedance3-si/overview.md) | Seedance 3.0 AI Video Generator: Make Videos from References | `Modern Web Application` | [https://seedance3.si/](https://seedance3.si/) |
| [seedjewelry-com](targets/seedjewelry-com/overview.md) | Seed Jewelry | `Modern Web Application` | [https://seedjewelry.com/](https://seedjewelry.com/) |
| [seedrouter-ai](targets/seedrouter-ai/overview.md) | SeedRouter | `Modern Web Application` | [https://seedrouter.ai](https://seedrouter.ai) |
| [seemecreative-com](targets/seemecreative-com/overview.md) | SEE ME Creative | `Modern Web Application` | [https://seemecreative.com/](https://seemecreative.com/) |
| [senawastudio-com](targets/senawastudio-com/overview.md) | Senawa | `Modern Web Application` | [https://senawastudio.com](https://senawastudio.com) |
| [serus-ai](targets/serus-ai/overview.md) | Serus — Agentic Privacy & Intelligence | `Modern Web Application` | [https://serus.ai/](https://serus.ai/) |
| [shorodo-nagoya](targets/shorodo-nagoya/overview.md) | 松露堂 — 手の中の温度 | `Modern Web Application` | [https://shorodo.nagoya/](https://shorodo.nagoya/) |
| [sibaldesign-com](targets/sibaldesign-com/overview.md) | Jeff Sibal — Visual & Digital Designer · SIBALDESIGN | `Modern Web Application` | [https://sibaldesign.com/](https://sibaldesign.com/) |
| [siglitos-com](targets/siglitos-com/overview.md) | Siglitos | `Modern Web Application` | [https://siglitos.com](https://siglitos.com) |
| [sincro-es_en-us](targets/sincro-es_en-us/overview.md) | Us - Sincro | `Tailwind CSS` | [https://sincro.es/en/us/](https://sincro.es/en/us/) |
| [sinedogma-com-tr](targets/sinedogma-com-tr/overview.md) | sinedogma | `Modern Web Application` | [https://sinedogma.com.tr/](https://sinedogma.com.tr/) |
| [sixescricket-com](targets/sixescricket-com/overview.md) | Sixes Party Cricket | `Modern Web Application` | [https://sixescricket.com/](https://sixescricket.com/) |
| [skhiladze-com](targets/skhiladze-com/overview.md) | Luka Skhiladze, motion designer and product engineer | `Modern Web Application` | [https://skhiladze.com](https://skhiladze.com) |
| [sleutelaar-xyz](targets/sleutelaar-xyz/overview.md) | Hans Sleutelaar | `Modern Web Application` | [https://sleutelaar.xyz/](https://sleutelaar.xyz/) |
| [sotz-org](targets/sotz-org/overview.md) | Shout out to Zanzibar | `Modern Web Application` | [https://sotz.org/](https://sotz.org/) |
| [southandstonestudio-com](targets/southandstonestudio-com/overview.md) | South & Stone Studio | `Modern Web Application` | [http://southandstonestudio.com](http://southandstonestudio.com) |
| [sparkle-ankatms-com](targets/sparkle-ankatms-com/overview.md) | Kids Reward Chart & Chore App | `Modern Web Application` | [https://sparkle.ankatms.com](https://sparkle.ankatms.com) |
| [spykercars-com](targets/spykercars-com/overview.md) | Hand-Built Super Sports Cars Since 1880 | `Modern Web Application` | [https://spykercars.com/](https://spykercars.com/) |
| [stateofaidesign-com](targets/stateofaidesign-com/overview.md) | AI in Design Report 2026 | `Modern Web Application` | [https://stateofaidesign.com/](https://stateofaidesign.com/) |
| [statusisup-com](targets/statusisup-com/overview.md) | Status Is UP — Index für Service-Uptime, Performance & Zu... | `Modern Web Application` | [https://statusisup.com/](https://statusisup.com/) |
| [stillform-homes](targets/stillform-homes/overview.md) | STILL / FORM — Contemporary Architecture & Residences | `Modern Web Application` | [https://stillform.homes/](https://stillform.homes/) |
| [stillhere-hdfund-org](targets/stillhere-hdfund-org/overview.md) | STILL HERE. | `Modern Web Application` | [https://stillhere.hdfund.org/](https://stillhere.hdfund.org/) |
| [straw-page](targets/straw-page/overview.md) | Straw.Page - Extremely simple website builder | `Modern Web Application` | [https://straw.page](https://straw.page) |
| [structureengineering-com-au](targets/structureengineering-com-au/overview.md) | Structure Consulting Engineers | `Modern Web Application` | [https://structureengineering.com.au/](https://structureengineering.com.au/) |
| [studyhall-design](targets/studyhall-design/overview.md) | Home | `Tailwind CSS` | [https://studyhall.design/](https://studyhall.design/) |
| [suho-studio](targets/suho-studio/overview.md) | Suho Video Editor | `Modern Web Application` | [https://suho.studio/](https://suho.studio/) |
| [superlogica-com](targets/superlogica-com/overview.md) | Superlógica: Plataforma de Gestão para Condomínios e Imob... | `Modern Web Application` | [https://superlogica.com/](https://superlogica.com/) |
| [supermodels-phototypelabs-com](targets/supermodels-phototypelabs-com/overview.md) | SUPERMODELS — Image, Video, Voice & Music, Pay Per Use | `Vue` | [https://supermodels.phototypelabs.com](https://supermodels.phototypelabs.com) |
| [switchblade-awwwards-vercel-app](targets/switchblade-awwwards-vercel-app/overview.md) | SWITCHBLADE™ | `Modern Web Application` | [https://switchblade-awwwards.vercel.app/](https://switchblade-awwwards.vercel.app/) |
| [tabletales-crz-studio](targets/tabletales-crz-studio/overview.md) | Table Tales by CRZ.STUDIO | `Modern Web Application` | [https://tabletales.crz.studio/](https://tabletales.crz.studio/) |
| [tamasolajos-com](targets/tamasolajos-com/overview.md) | Tamás Olajos — AI Filmmaker & Director | `Modern Web Application` | [https://tamasolajos.com/](https://tamasolajos.com/) |
| [tej-as_story](targets/tej-as_story/overview.md) | The testimony and autobiography of Tejas Kumar | `Modern Web Application` | [https://tej.as/story](https://tej.as/story) |
| [templates-preview-oxvo-app_t-oxvo-original-studio-max-commerce-3d-latest](targets/templates-preview-oxvo-app_t-oxvo-original-studio-max-commerce-3d-latest/overview.md) | SOLARA HALO S1 | `Modern Web Application` | [https://templates-preview.oxvo.app/t/oxvo-original-studio-max-commerce-3d/latest/#/](https://templates-preview.oxvo.app/t/oxvo-original-studio-max-commerce-3d/latest/#/) |
| [tengilemalamala-com](targets/tengilemalamala-com/overview.md) | Luxury Safari Experiences in Greater Kruger & Sabi Sand | `Next.js` | [https://tengilemalamala.com/](https://tengilemalamala.com/) |
| [the-family-rice-tray-vercel-app](targets/the-family-rice-tray-vercel-app/overview.md) | Mâm Cơm — the Vietnamese family rice tray | `Modern Web Application` | [https://the-family-rice-tray.vercel.app](https://the-family-rice-tray.vercel.app) |
| [thebranx-com](targets/thebranx-com/overview.md) | The branding agency for startups, AI & SaaS - The Branx | `Modern Web Application` | [https://thebranx.com](https://thebranx.com) |
| [thecassandravale-com](targets/thecassandravale-com/overview.md) | Cassandra Vale | `Modern Web Application` | [https://thecassandravale.com/](https://thecassandravale.com/) |
| [thecontenders-co](targets/thecontenders-co/overview.md) | The Contenders | `Modern Web Application` | [https://thecontenders.co/](https://thecontenders.co/) |
| [thefwa-net](targets/thefwa-net/overview.md) | FWA Wire — winners' newswire | `Modern Web Application` | [https://thefwa.net/](https://thefwa.net/) |
| [theimmortals-world](targets/theimmortals-world/overview.md) | The Immortals | `Modern Web Application` | [https://theimmortals.world/](https://theimmortals.world/) |
| [theinfinitysocks-com](targets/theinfinitysocks-com/overview.md) | Infinity Socks — Performance Basketball Socks | `Modern Web Application` | [https://theinfinitysocks.com/](https://theinfinitysocks.com/) |
| [thenest-pl_en](targets/thenest-pl_en/overview.md) | The Nest — a registered business address in central Warsaw | `Modern Web Application` | [https://thenest.pl/en](https://thenest.pl/en) |
| [theobromachocolat-com](targets/theobromachocolat-com/overview.md) | Cure Your Chocolate Craving | `Modern Web Application` | [https://theobromachocolat.com/](https://theobromachocolat.com/) |
| [theperformancelab-ca](targets/theperformancelab-ca/overview.md) | The Performance Lab — Sports Science & Athletic Testing i... | `Modern Web Application` | [https://theperformancelab.ca/](https://theperformancelab.ca/) |
| [therechabite-com-au](targets/therechabite-com-au/overview.md) | The Rechabite • Multi-level Palace of Surprise and Delight | `Modern Web Application` | [https://therechabite.com.au/](https://therechabite.com.au/) |
| [thesovietflip-com](targets/thesovietflip-com/overview.md) | The Soviet Flip | `Modern Web Application` | [https://thesovietflip.com/](https://thesovietflip.com/) |
| [thestudiobyjuliegranger-com](targets/thestudiobyjuliegranger-com/overview.md) | The Studio by Julie Granger | `Modern Web Application` | [https://thestudiobyjuliegranger.com/](https://thestudiobyjuliegranger.com/) |
| [thetiebreak-merci-michel-com](targets/thetiebreak-merci-michel-com/overview.md) | The Tie-break! | `Vue` | [https://thetiebreak.merci-michel.com/](https://thetiebreak.merci-michel.com/) |
| [thewayapp-com](targets/thewayapp-com/overview.md) | The Way App - Meditation that lasts a lifetime — The Way | `Modern Web Application` | [https://thewayapp.com](https://thewayapp.com) |
| [thunder-buns-com](targets/thunder-buns-com/overview.md) | Thunderbuns | `Modern Web Application` | [https://thunder-buns.com/](https://thunder-buns.com/) |
| [tibdigital-com](targets/tibdigital-com/overview.md) | TIB Digital | `Modern Web Application` | [https://tibdigital.com](https://tibdigital.com) |
| [tigris-lorolabs-ai](targets/tigris-lorolabs-ai/overview.md) | TIGRIS · Instinct, in Its Rarest Form | `Modern Web Application` | [https://tigris.lorolabs.ai/](https://tigris.lorolabs.ai/) |
| [tochi-sanwa-jp](targets/tochi-sanwa-jp/overview.md) | 岐阜県美濃加茂市でおしゃれな新築一戸建てはサンワ｜ワガママ採用率100%の工務店 | `Modern Web Application` | [https://tochi-sanwa.jp/](https://tochi-sanwa.jp/) |
| [tour-kyrgyzstan-com](targets/tour-kyrgyzstan-com/overview.md) | Tour Kyrgyzstan — Central Asia, unmapped | `Modern Web Application` | [https://tour-kyrgyzstan.com/](https://tour-kyrgyzstan.com/) |
| [traced-life](targets/traced-life/overview.md) | At-Home Environmental Exposure Test | `Modern Web Application` | [https://traced.life/](https://traced.life/) |
| [trek-cards](targets/trek-cards/overview.md) | Trek Cards - The AI-Powered TCG Where Every Card Has a Story | `Modern Web Application` | [https://trek.cards/](https://trek.cards/) |
| [tribeofgiants-com](targets/tribeofgiants-com/overview.md) | Mindset Coaching & Personal Growth — The Tribe of Giants | `Modern Web Application` | [https://tribeofgiants.com/](https://tribeofgiants.com/) |
| [tridentstars-maserati-com_en](targets/tridentstars-maserati-com_en/overview.md) | Discover Maserati’s Trident Constellation in the Sky | `Modern Web Application` | [https://tridentstars.maserati.com/en/](https://tridentstars.maserati.com/en/) |
| [turismo-gov-st_fr](targets/turismo-gov-st_fr/overview.md) | Homepage | `Modern Web Application` | [https://turismo.gov.st/fr](https://turismo.gov.st/fr) |
| [twodo-design](targets/twodo-design/overview.md) | Two-Do | `Modern Web Application` | [https://twodo.design](https://twodo.design) |
| [twohalves-co](targets/twohalves-co/overview.md) | Two Halves — design & development studio, Cairo | `Modern Web Application` | [https://twohalves.co/](https://twohalves.co/) |
| [ty1official-com](targets/ty1official-com/overview.md) | TY1 — DJ & Producer | `Modern Web Application` | [https://ty1official.com](https://ty1official.com) |
| [uimaven-art](targets/uimaven-art/overview.md) | uimaven.art | `Modern Web Application` | [https://uimaven.art](https://uimaven.art) |
| [untitledfilm-framer-website](targets/untitledfilm-framer-website/overview.md) | “Untitled.” | `Modern Web Application` | [https://untitledfilm.framer.website/](https://untitledfilm.framer.website/) |
| [useguidely-co](targets/useguidely-co/overview.md) | guidely - the hospitality of the future | `Modern Web Application` | [https://useguidely.co/](https://useguidely.co/) |
| [v4vevilos-gr](targets/v4vevilos-gr/overview.md) | Βέβηλος • Once dead twice alive | `Modern Web Application` | [https://v4vevilos.gr](https://v4vevilos.gr) |
| [vadimcarazan-com](targets/vadimcarazan-com/overview.md) | Vadim Carazan, Creative Director | `Modern Web Application` | [https://vadimcarazan.com/](https://vadimcarazan.com/) |
| [vastworld-ai](targets/vastworld-ai/overview.md) | VAST-A global Leading AI Company | `Modern Web Application` | [https://vastworld.ai/](https://vastworld.ai/) |
| [vault-hyperiux-com](targets/vault-hyperiux-com/overview.md) | Hyperiux Vault - React & Next.js Interaction Effects. | `Modern Web Application` | [https://vault.hyperiux.com](https://vault.hyperiux.com) |
| [vc-prty-jp](targets/vc-prty-jp/overview.md) | PARTY STARTUP STUDIO FUND | `Modern Web Application` | [https://vc.prty.jp/](https://vc.prty.jp/) |
| [velourproductions-com](targets/velourproductions-com/overview.md) | Velour Productions | `Modern Web Application` | [https://velourproductions.com/](https://velourproductions.com/) |
| [verasfawaz-com](targets/verasfawaz-com/overview.md) | Véras Fawaz | `Modern Web Application` | [https://verasfawaz.com](https://verasfawaz.com) |
| [vivmgmt-com](targets/vivmgmt-com/overview.md) | Photographer Agency & Commercial Photo Production — ViV MGMT | `Modern Web Application` | [https://vivmgmt.com/](https://vivmgmt.com/) |
| [vploss-com](targets/vploss-com/overview.md) | VPLOSS | `Modern Web Application` | [https://vploss.com](https://vploss.com) |
| [waverunmedia-com](targets/waverunmedia-com/overview.md) | WaveRun Media | `Modern Web Application` | [https://waverunmedia.com/](https://waverunmedia.com/) |
| [web-smith-de](targets/web-smith-de/overview.md) | Internetagentur Ostwestfalen: Websites & SEO | `Modern Web Application` | [https://web-smith.de](https://web-smith.de) |
| [webdesign-kernjosh-com](targets/webdesign-kernjosh-com/overview.md) | Josh Kern | `Modern Web Application` | [https://webdesign.kernjosh.com](https://webdesign.kernjosh.com) |
| [wedding-s-tmro-com](targets/wedding-s-tmro-com/overview.md) | Wedding Invitation | `Modern Web Application` | [https://wedding.s-tmro.com/](https://wedding.s-tmro.com/) |
| [white-desert-com](targets/white-desert-com/overview.md) | Luxury Adventures in Antarctica | `Modern Web Application` | [https://white-desert.com/](https://white-desert.com/) |
| [wild-ag-ch](targets/wild-ag-ch/overview.md) | Wild AG – Entwicklung von Liegenschaften & Immobilien | `Modern Web Application` | [https://wild-ag.ch/](https://wild-ag.ch/) |
| [wiro-ae](targets/wiro-ae/overview.md) | Wiro | `Modern Web Application` | [https://wiro.ae/](https://wiro.ae/) |
| [withwise-com](targets/withwise-com/overview.md) | Compliance-First Onboarding Software | `Modern Web Application` | [https://withwise.com/](https://withwise.com/) |
| [wndws-space](targets/wndws-space/overview.md) | windows · place is temporary. you are not. | `Modern Web Application` | [https://wndws.space/](https://wndws.space/) |
| [woonpact-gent](targets/woonpact-gent/overview.md) | Home - Woonpact | `Modern Web Application` | [https://woonpact.gent/](https://woonpact.gent/) |
| [www-197historiasilustradas-com](targets/www-197historiasilustradas-com/overview.md) | 197 Historias Ilustradas | `Modern Web Application` | [https://www.197historiasilustradas.com/](https://www.197historiasilustradas.com/) |
| [www-1centre-com](targets/www-1centre-com/overview.md) | 1Centre — Trade Credit Software for NZ & Australia | `Modern Web Application` | [https://www.1centre.com/](https://www.1centre.com/) |
| [www-31-for-31-com](targets/www-31-for-31-com/overview.md) | 31 for 31 · One scary movie for every night of October | `Modern Web Application` | [https://www.31-for-31.com/](https://www.31-for-31.com/) |
| [www-3d-discovery-fr](targets/www-3d-discovery-fr/overview.md) | 3D Discovery · Exploring New Dimensions | `Modern Web Application` | [https://www.3d-discovery.fr/](https://www.3d-discovery.fr/) |
| [www-3moons-it](targets/www-3moons-it/overview.md) | 3Moons Studio · App mobile, software enterprise e AI su m... | `Modern Web Application` | [https://www.3moons.it](https://www.3moons.it) |
| [www-aaronbrimhall-com](targets/www-aaronbrimhall-com/overview.md) | Aaron Brimhall | `Modern Web Application` | [https://www.aaronbrimhall.com/](https://www.aaronbrimhall.com/) |
| [www-aat-architecten-be](targets/www-aat-architecten-be/overview.md) | AAT Architecten | `Modern Web Application` | [https://www.aat-architecten.be/](https://www.aat-architecten.be/) |
| [www-agencejacquesparis-fr](targets/www-agencejacquesparis-fr/overview.md) | Jacques Paris - Agence à impact positif | `Modern Web Application` | [https://www.agencejacquesparis.fr/](https://www.agencejacquesparis.fr/) |
| [www-agrumeafarm-it_en](targets/www-agrumeafarm-it_en/overview.md) | Agrumea Farm | `Modern Web Application` | [https://www.agrumeafarm.it/en](https://www.agrumeafarm.it/en) |
| [www-alexadevaney-com](targets/www-alexadevaney-com/overview.md) | North County San Diego Luxury Homes – Alexa Devaney | `Modern Web Application` | [https://www.alexadevaney.com/](https://www.alexadevaney.com/) |
| [www-allerstudio-com](targets/www-allerstudio-com/overview.md) | ALLER Studio — Product design and development studio | `Modern Web Application` | [https://www.allerstudio.com/](https://www.allerstudio.com/) |
| [www-alpineguides-co-nz](targets/www-alpineguides-co-nz/overview.md) | Alpine Guides Aoraki | `Modern Web Application` | [https://www.alpineguides.co.nz/](https://www.alpineguides.co.nz/) |
| [www-amberjs-dev](targets/www-amberjs-dev/overview.md) | Amber — Scroll & Motion Toolkit | `Modern Web Application` | [https://www.amberjs.dev/](https://www.amberjs.dev/) |
| [www-andriimur-com](targets/www-andriimur-com/overview.md) | Andrii Mur | `Modern Web Application` | [https://www.andriimur.com/](https://www.andriimur.com/) |
| [www-anduril-com](targets/www-anduril-com/overview.md) | Transforming U.S. Defense Capabilities with Advanced Tech... | `Modern Web Application` | [https://www.anduril.com/](https://www.anduril.com/) |
| [www-apc-pallets-nl](targets/www-apc-pallets-nl/overview.md) | Algemeen Pallet Centrum | `Modern Web Application` | [https://www.apc-pallets.nl/](https://www.apc-pallets.nl/) |
| [www-areyoudami-com](targets/www-areyoudami-com/overview.md) | AreyouDami. — Damilare Olawoyin, Creative Director | `Modern Web Application` | [https://www.areyoudami.com](https://www.areyoudami.com) |
| [www-arsenals-com](targets/www-arsenals-com/overview.md) | Arsenals | `Modern Web Application` | [http://www.arsenals.com](http://www.arsenals.com) |
| [www-arshawnarbabi-com](targets/www-arshawnarbabi-com/overview.md) | Arshawn Arbabi, design engineer | `Modern Web Application` | [https://www.arshawnarbabi.com](https://www.arshawnarbabi.com) |
| [www-ataccama-com_fwrd2026](targets/www-ataccama-com_fwrd2026/overview.md) | Ataccama FWRD 2026: Press play on what's next in data trust | `Modern Web Application` | [https://www.ataccama.com/fwrd2026](https://www.ataccama.com/fwrd2026) |
| [www-avara-band](targets/www-avara-band/overview.md) | AVARA | `Vue` | [http://www.avara.band](http://www.avara.band) |
| [www-avilus-com](targets/www-avilus-com/overview.md) | Avilus | `Modern Web Application` | [https://www.avilus.com/](https://www.avilus.com/) |
| [www-banham-co-uk](targets/www-banham-co-uk/overview.md) | Banham | `Modern Web Application` | [https://www.banham.co.uk/](https://www.banham.co.uk/) |
| [www-barebonescollective-com](targets/www-barebonescollective-com/overview.md) | Bare Bones Collective | `Modern Web Application` | [https://www.barebonescollective.com/](https://www.barebonescollective.com/) |
| [www-baseline-agency](targets/www-baseline-agency/overview.md) | Baseline | `Modern Web Application` | [https://www.baseline.agency/](https://www.baseline.agency/) |
| [www-beige-zone](targets/www-beige-zone/overview.md) | Alex/Avery Beige Artist, Playwright / Creative Technologi... | `Modern Web Application` | [https://www.beige.zone](https://www.beige.zone) |
| [www-bitwip-fr_en](targets/www-bitwip-fr_en/overview.md) | Communications consulting agency for Overseas France | `Modern Web Application` | [https://www.bitwip.fr/en](https://www.bitwip.fr/en) |
| [www-bluesqx-com](targets/www-bluesqx-com/overview.md) | Blue Square X – Premium LED Displays & Immersive Digital ... | `Modern Web Application` | [https://www.bluesqx.com/](https://www.bluesqx.com/) |
| [www-blumjeffrey-com](targets/www-blumjeffrey-com/overview.md) | Jeffrey Blum — AI Digital Creative Director | `Modern Web Application` | [https://www.blumjeffrey.com](https://www.blumjeffrey.com) |
| [www-brandlos-nl](targets/www-brandlos-nl/overview.md) | Brandlos | `Modern Web Application` | [https://www.brandlos.nl](https://www.brandlos.nl) |
| [www-brandtheagency-com](targets/www-brandtheagency-com/overview.md) | BR& – Creating brands that make you smile | `Modern Web Application` | [https://www.brandtheagency.com/](https://www.brandtheagency.com/) |
| [www-butter-video](targets/www-butter-video/overview.md) | Butter Video | `Modern Web Application` | [https://www.butter.video/](https://www.butter.video/) |
| [www-cadillacf1team-com](targets/www-cadillacf1team-com/overview.md) | ERROR: The request could not be satisfied | `Modern Web Application` | [https://www.cadillacf1team.com/](https://www.cadillacf1team.com/) |
| [www-cartier-com_en-fr-lechoeurdespierres](targets/www-cartier-com_en-fr-lechoeurdespierres/overview.md) | Access Denied | `Modern Web Application` | [https://www.cartier.com/en-fr/lechoeurdespierres](https://www.cartier.com/en-fr/lechoeurdespierres) |
| [www-cartier-com_en-us-roadster-universe-html](targets/www-cartier-com_en-us-roadster-universe-html/overview.md) | Access Denied | `Modern Web Application` | [https://www.cartier.com/en-us/roadster-universe.html](https://www.cartier.com/en-us/roadster-universe.html) |
| [www-casamomo-at](targets/www-casamomo-at/overview.md) | Casa Momo • Boutique Apartments in Graz | `Modern Web Application` | [https://www.casamomo.at/](https://www.casamomo.at/) |
| [www-chriswilliamsart-com](targets/www-chriswilliamsart-com/overview.md) | Chris Williams Art Gallery | `Modern Web Application` | [https://www.chriswilliamsart.com/](https://www.chriswilliamsart.com/) |
| [www-codeofsagar-in](targets/www-codeofsagar-in/overview.md) | Sagar K. Ghosh — Full-stack Developer & Designer | `Tailwind CSS` | [https://www.codeofsagar.in/](https://www.codeofsagar.in/) |
| [www-concretemanagement-fr](targets/www-concretemanagement-fr/overview.md) | Concrete. | `Modern Web Application` | [https://www.concretemanagement.fr/](https://www.concretemanagement.fr/) |
| [www-cybear-it_world](targets/www-cybear-it_world/overview.md) | Cybear World | `Modern Web Application` | [https://www.cybear.it/world/](https://www.cybear.it/world/) |
| [www-danielebuser-com](targets/www-danielebuser-com/overview.md) | Deployment Paused | `Modern Web Application` | [https://www.danielebuser.com/](https://www.danielebuser.com/) |
| [www-davidecarusio-it](targets/www-davidecarusio-it/overview.md) | Davide Carusio - Web Designer / Webflow Dev | `Modern Web Application` | [https://www.davidecarusio.it/](https://www.davidecarusio.it/) |
| [www-dbydt-space](targets/www-dbydt-space/overview.md) | Deebak Tamilmani | `Modern Web Application` | [https://www.dbydt.space](https://www.dbydt.space) |
| [www-deathtorobots-com](targets/www-deathtorobots-com/overview.md) | Death to Robots | `Modern Web Application` | [https://www.deathtorobots.com/](https://www.deathtorobots.com/) |
| [www-designbomb-it](targets/www-designbomb-it/overview.md) | Design Bomb Festival | `Modern Web Application` | [https://www.designbomb.it/](https://www.designbomb.it/) |
| [www-discoverforgiveness-org](targets/www-discoverforgiveness-org/overview.md) | Discover Forgiveness | `Modern Web Application` | [https://www.discoverforgiveness.org/](https://www.discoverforgiveness.org/) |
| [www-dontlookup-app](targets/www-dontlookup-app/overview.md) | Don't Look Up — a game about keeping everyone looking down | `Modern Web Application` | [https://www.dontlookup.app/](https://www.dontlookup.app/) |
| [www-east64films-com](targets/www-east64films-com/overview.md) | EAST 64 Films | `Modern Web Application` | [https://www.east64films.com/](https://www.east64films.com/) |
| [www-easyseller-it](targets/www-easyseller-it/overview.md) | EASYSELLER | `Modern Web Application` | [https://www.easyseller.it/](https://www.easyseller.it/) |
| [www-eladiodieste-com](targets/www-eladiodieste-com/overview.md) | Eladio Dieste | `Modern Web Application` | [https://www.eladiodieste.com/](https://www.eladiodieste.com/) |
| [www-emblematica-agency](targets/www-emblematica-agency/overview.md) | emblematica — concept-led brand & web design agency in ba... | `Modern Web Application` | [https://www.emblematica.agency](https://www.emblematica.agency) |
| [www-enigmascult-com](targets/www-enigmascult-com/overview.md) | Enigma – Sneaker Auctions, Mystery Boxes & Reborn Customs | `Modern Web Application` | [https://www.enigmascult.com/](https://www.enigmascult.com/) |
| [www-era-residence-com](targets/www-era-residence-com/overview.md) | ERA Residence — Contemporary Mediterranean Residences in ... | `Modern Web Application` | [https://www.era-residence.com/](https://www.era-residence.com/) |
| [www-esrbespoke-au](targets/www-esrbespoke-au/overview.md) | ESR | `Next.js` | [https://www.esrbespoke.au/](https://www.esrbespoke.au/) |
| [www-extrafazant-nl](targets/www-extrafazant-nl/overview.md) | Extrafazant | `Modern Web Application` | [https://www.extrafazant.nl/](https://www.extrafazant.nl/) |
| [www-feelreformed-com](targets/www-feelreformed-com/overview.md) | Reformed: The biggest thing to happen to Coffee since Cof... | `Modern Web Application` | [https://www.feelreformed.com/](https://www.feelreformed.com/) |
| [www-fiabamia-com](targets/www-fiabamia-com/overview.md) | FiabaMia — Personalized bedtime stories for children | `Modern Web Application` | [https://www.fiabamia.com/](https://www.fiabamia.com/) |
| [www-fieldrank-run](targets/www-fieldrank-run/overview.md) | FieldRank: Trail and ultra rankings | `Modern Web Application` | [https://www.fieldrank.run](https://www.fieldrank.run) |
| [www-fixchocolatier-com](targets/www-fixchocolatier-com/overview.md) | FIX Dessert Chocolatier | `Modern Web Application` | [https://www.fixchocolatier.com/](https://www.fixchocolatier.com/) |
| [www-flatlineagency-com](targets/www-flatlineagency-com/overview.md) | Shopify, Marketing & AI Agency Amsterdam | `Modern Web Application` | [https://www.flatlineagency.com/](https://www.flatlineagency.com/) |
| [www-fragment-im](targets/www-fragment-im/overview.md) | Fragment Studio · Independent Designer for Visual Identit... | `Modern Web Application` | [https://www.fragment.im](https://www.fragment.im) |
| [www-future-human-de](targets/www-future-human-de/overview.md) | FUTURE HUMAN | `Modern Web Application` | [https://www.future-human.de/](https://www.future-human.de/) |
| [www-genomines-com](targets/www-genomines-com/overview.md) | Home | `Modern Web Application` | [https://www.genomines.com/](https://www.genomines.com/) |
| [www-gerd-web-de](targets/www-gerd-web-de/overview.md) | Gerd Web 3 Second - Design | `Modern Web Application` | [https://www.gerd-web.de](https://www.gerd-web.de) |
| [www-get-daffed-com](targets/www-get-daffed-com/overview.md) | Dafne Salvatori | `Modern Web Application` | [https://www.get-daffed.com/](https://www.get-daffed.com/) |
| [www-gianpaolotucci-com_work-html](targets/www-gianpaolotucci-com_work-html/overview.md) | Gianpaolo Tucci — Creative Director, Berlin · AI-native e... | `Modern Web Application` | [https://www.gianpaolotucci.com/work.html](https://www.gianpaolotucci.com/work.html) |
| [www-glowingcheetah-com](targets/www-glowingcheetah-com/overview.md) | Glowing Cheetah Studios | `Modern Web Application` | [https://www.glowingcheetah.com/](https://www.glowingcheetah.com/) |
| [www-governorsmansion-org](targets/www-governorsmansion-org/overview.md) | Louisiana's House | `Modern Web Application` | [https://www.governorsmansion.org/](https://www.governorsmansion.org/) |
| [www-gravelleduparc-com](targets/www-gravelleduparc-com/overview.md) | Gravelle du Parc | `Modern Web Application` | [https://www.gravelleduparc.com/](https://www.gravelleduparc.com/) |
| [www-greenlock-io](targets/www-greenlock-io/overview.md) | Independent Wealth Oversight for Family Offices | `Modern Web Application` | [https://www.greenlock.io](https://www.greenlock.io) |
| [www-halcyon-co-nz](targets/www-halcyon-co-nz/overview.md) | Halcyon | `Modern Web Application` | [https://www.halcyon.co.nz/](https://www.halcyon.co.nz/) |
| [www-hauntedbouldercity-com](targets/www-hauntedbouldercity-com/overview.md) | Boulder City Ghost & UFO Walking Tour | `Modern Web Application` | [https://www.hauntedbouldercity.com/](https://www.hauntedbouldercity.com/) |
| [www-hollywoodexhibit2026-com](targets/www-hollywoodexhibit2026-com/overview.md) | ELLE & Esquire, The New Hollywood Photography Exhibition | `Modern Web Application` | [https://www.hollywoodexhibit2026.com](https://www.hollywoodexhibit2026.com) |
| [www-honeyquote-com](targets/www-honeyquote-com/overview.md) | Compare Insurance Quotes Worth Trusting | `Modern Web Application` | [https://www.honeyquote.com/](https://www.honeyquote.com/) |
| [www-hoteldutassosorrento-com](targets/www-hoteldutassosorrento-com/overview.md) | hoteldutassosorrento.com | `Modern Web Application` | [https://www.hoteldutassosorrento.com/](https://www.hoteldutassosorrento.com/) |
| [www-huxleysaga-com](targets/www-huxleysaga-com/overview.md) | Huxley | `Modern Web Application` | [https://www.huxleysaga.com/](https://www.huxleysaga.com/) |
| [www-iamsunnywang-com](targets/www-iamsunnywang-com/overview.md) | Sunny's Journey | `Modern Web Application` | [http://www.iamsunnywang.com/](http://www.iamsunnywang.com/) |
| [www-imersion-io](targets/www-imersion-io/overview.md) | Imersion — Get Immersed in the World's Most Beautiful Places | `Modern Web Application` | [https://www.imersion.io](https://www.imersion.io) |
| [www-impastofornoantico-com](targets/www-impastofornoantico-com/overview.md) | Handcrafted Bread with Soul - Impasto | `Modern Web Application` | [https://www.impastofornoantico.com/](https://www.impastofornoantico.com/) |
| [www-incroy-com](targets/www-incroy-com/overview.md) | Incroy | `Modern Web Application` | [https://www.incroy.com/](https://www.incroy.com/) |
| [www-jarnket-com](targets/www-jarnket-com/overview.md) | JarnKet · Ketsadaphone Boutpanyda, web engineer in Vientiane | `Tailwind CSS` | [https://www.jarnket.com/](https://www.jarnket.com/) |
| [www-jasmin-karatas-ch](targets/www-jasmin-karatas-ch/overview.md) | Jasmin Deniz Karatas – Product Designer, Gamification Spe... | `Modern Web Application` | [http://www.jasmin-karatas.ch](http://www.jasmin-karatas.ch) |
| [www-johnbolster-design](targets/www-johnbolster-design/overview.md) | John Bolster · Brand Identity Designer and Art Director, ... | `Modern Web Application` | [https://www.johnbolster.design/](https://www.johnbolster.design/) |
| [www-kaviengcreative-com](targets/www-kaviengcreative-com/overview.md) | Kavieng Cheng · Art Director and Creative | `Modern Web Application` | [https://www.kaviengcreative.com/](https://www.kaviengcreative.com/) |
| [www-killstar-com](targets/www-killstar-com/overview.md) | KILLSTAR | `Modern Web Application` | [https://www.killstar.com/](https://www.killstar.com/) |
| [www-kubehotel-saint-tropez-com_fr](targets/www-kubehotel-saint-tropez-com_fr/overview.md) | Hôtel 5 étoiles à Saint-Tropez – Nouveau site bientôt en ... | `Modern Web Application` | [https://www.kubehotel-saint-tropez.com/fr](https://www.kubehotel-saint-tropez.com/fr) |
| [www-lamagadan-studio](targets/www-lamagadan-studio/overview.md) | La Magadán · Branding y diseño para emprendedoras | `Modern Web Application` | [https://www.lamagadan.studio/](https://www.lamagadan.studio/) |
| [www-lapl-org](targets/www-lapl-org/overview.md) | Homepage | `Modern Web Application` | [https://www.lapl.org/](https://www.lapl.org/) |
| [www-leadoff-fr](targets/www-leadoff-fr/overview.md) | Agence digitale à Vannes : web, mobile & acquisition | `Modern Web Application` | [https://www.leadoff.fr](https://www.leadoff.fr) |
| [www-lesgmstudios-com](targets/www-lesgmstudios-com/overview.md) | GM Studios — Du contenu qui dépasse les chiffres | `Modern Web Application` | [https://www.lesgmstudios.com/](https://www.lesgmstudios.com/) |
| [www-lev-com](targets/www-lev-com/overview.md) | Lev | `Modern Web Application` | [https://www.lev.com/](https://www.lev.com/) |
| [www-lingers-it_en](targets/www-lingers-it_en/overview.md) | Lingers – your hotel in Girlan | `Vue` | [https://www.lingers.it/en](https://www.lingers.it/en) |
| [www-lucaslima-design](targets/www-lucaslima-design/overview.md) | Lucas Lima · Product designer and design engineer | `Modern Web Application` | [https://www.lucaslima.design/](https://www.lucaslima.design/) |
| [www-mathildedechiara-com](targets/www-mathildedechiara-com/overview.md) | Mathilde De Chiara, designer and interior architect | `Modern Web Application` | [https://www.mathildedechiara.com/](https://www.mathildedechiara.com/) |
| [www-mbidirectmail-com](targets/www-mbidirectmail-com/overview.md) | Direct Mail & Digital Marketing | `Modern Web Application` | [https://www.mbidirectmail.com/](https://www.mbidirectmail.com/) |
| [www-mdscollective-com](targets/www-mdscollective-com/overview.md) | MDS Collective | `Modern Web Application` | [https://www.mdscollective.com](https://www.mdscollective.com) |
| [www-memedia-de](targets/www-memedia-de/overview.md) | Webdesign München für nachhaltig denkende Unternehmer | `Modern Web Application` | [https://www.memedia.de](https://www.memedia.de) |
| [www-miljofyrtarn-no](targets/www-miljofyrtarn-no/overview.md) | Hjem | `Modern Web Application` | [https://www.miljofyrtarn.no/](https://www.miljofyrtarn.no/) |
| [www-motorq-com](targets/www-motorq-com/overview.md) | Motorq | `Modern Web Application` | [https://www.motorq.com/](https://www.motorq.com/) |
| [www-mynobs-co](targets/www-mynobs-co/overview.md) | NoBS - No Brief Shit | `Modern Web Application` | [https://www.mynobs.co](https://www.mynobs.co) |
| [www-nereo-io](targets/www-nereo-io/overview.md) | Nereo — AI Video Generator for Creators & Marketers | `Modern Web Application` | [https://www.nereo.io/](https://www.nereo.io/) |
| [www-nettiesbees-com](targets/www-nettiesbees-com/overview.md) | Raw Local Honey in Rochester, MA | `Modern Web Application` | [https://www.nettiesbees.com/](https://www.nettiesbees.com/) |
| [www-norddeutscher-figuralchor-de](targets/www-norddeutscher-figuralchor-de/overview.md) | Norddeutscher Figuralchor Hannover — Kammerchor seit 1981 | `Modern Web Application` | [https://www.norddeutscher-figuralchor.de](https://www.norddeutscher-figuralchor.de) |
| [www-oceans-faith_moralcatch](targets/www-oceans-faith_moralcatch/overview.md) | The Moral Catch: Fisheries & Ocean Justice — Faiths for O... | `Modern Web Application` | [https://www.oceans.faith/moralcatch](https://www.oceans.faith/moralcatch) |
| [www-offforum-com](targets/www-offforum-com/overview.md) | A WEEK OF DESIGN, ART & DIGITAL CULTURE · FORUM · SEPT 15... | `Tailwind CSS` | [https://www.offforum.com/](https://www.offforum.com/) |
| [www-omni-org](targets/www-omni-org/overview.md) | Omni Institute | `Modern Web Application` | [https://www.omni.org](https://www.omni.org) |
| [www-oregonoutdooralliance-org](targets/www-oregonoutdooralliance-org/overview.md) | Oregon Outdoor Alliance | `Modern Web Application` | [https://www.oregonoutdooralliance.org/](https://www.oregonoutdooralliance.org/) |
| [www-ouiwill-com](targets/www-ouiwill-com/overview.md) | Oui Will | `Modern Web Application` | [https://www.ouiwill.com/](https://www.ouiwill.com/) |
| [www-paaspop-nl](targets/www-paaspop-nl/overview.md) | Paaspop 2027 | `Modern Web Application` | [https://www.paaspop.nl/](https://www.paaspop.nl/) |
| [www-palaraiffeisen-ch](targets/www-palaraiffeisen-ch/overview.md) | Il palazzetto dello sport di Lugano — Palaraiffeisen | `Modern Web Application` | [https://www.palaraiffeisen.ch](https://www.palaraiffeisen.ch) |
| [www-paragonproductions-co](targets/www-paragonproductions-co/overview.md) | PARAGON | `Modern Web Application` | [https://www.paragonproductions.co/](https://www.paragonproductions.co/) |
| [www-peryton-film-com](targets/www-peryton-film-com/overview.md) | Werbefilm & Social Ads aus Gießen | `Modern Web Application` | [https://www.peryton-film.com/](https://www.peryton-film.com/) |
| [www-photiu-ai](targets/www-photiu-ai/overview.md) | Remove Background, Upscale & Erase Objects – Photiu.ai | `Modern Web Application` | [https://www.photiu.ai](https://www.photiu.ai) |
| [www-pistacchioecaffe-it](targets/www-pistacchioecaffe-it/overview.md) | Pistacchio & Caffè | `Modern Web Application` | [http://www.pistacchioecaffe.it](http://www.pistacchioecaffe.it) |
| [www-plugandplaydesign-co-uk](targets/www-plugandplaydesign-co-uk/overview.md) | Web Design Agency London & Guildford | `Modern Web Application` | [https://www.plugandplaydesign.co.uk/](https://www.plugandplaydesign.co.uk/) |
| [www-politico-eu_sponsored-content-saving-costs-and-improving-lives](targets/www-politico-eu_sponsored-content-saving-costs-and-improving-lives/overview.md) | Saving costs and improving lives – POLITICO | `Modern Web Application` | [https://www.politico.eu/sponsored-content/saving-costs-and-improving-lives/](https://www.politico.eu/sponsored-content/saving-costs-and-improving-lives/) |
| [www-polpharmabiologics-com](targets/www-polpharmabiologics-com/overview.md) | Polpharma Biologics | `Modern Web Application` | [https://www.polpharmabiologics.com/](https://www.polpharmabiologics.com/) |
| [www-poulo-site](targets/www-poulo-site/overview.md) | Vercel Security Checkpoint | `Modern Web Application` | [https://www.poulo.site/](https://www.poulo.site/) |
| [www-pragenhatlen-com](targets/www-pragenhatlen-com/overview.md) | Prägen Hätlen | `Modern Web Application` | [https://www.pragenhatlen.com/](https://www.pragenhatlen.com/) |
| [www-qissa-co-uk](targets/www-qissa-co-uk/overview.md) | Indian Restaurant in Sevenoaks, Kent | `Modern Web Application` | [https://www.qissa.co.uk/](https://www.qissa.co.uk/) |
| [www-quintadamalia-com](targets/www-quintadamalia-com/overview.md) | Quinta D. Amália - Redefining Luxury Living in Portugal | `Modern Web Application` | [https://www.quintadamalia.com/](https://www.quintadamalia.com/) |
| [www-raomuhammadhamza-tech](targets/www-raomuhammadhamza-tech/overview.md) | Rao Muhammad Hamza, AI Engineer | `Modern Web Application` | [https://www.raomuhammadhamza.tech/](https://www.raomuhammadhamza.tech/) |
| [www-rebelliously-optimistic-com](targets/www-rebelliously-optimistic-com/overview.md) | Rebelliously Optimistic — A movement for the human future | `Modern Web Application` | [https://www.rebelliously-optimistic.com/](https://www.rebelliously-optimistic.com/) |
| [www-remyshoots-co-za](targets/www-remyshoots-co-za/overview.md) | Remy Shoots | `Modern Web Application` | [https://www.remyshoots.co.za/](https://www.remyshoots.co.za/) |
| [www-rikoutaku-work](targets/www-rikoutaku-work/overview.md) | Rikoutaku（リコウタク）— RI.Studio | `Modern Web Application` | [https://www.rikoutaku.work/](https://www.rikoutaku.work/) |
| [www-romainavalle-dev](targets/www-romainavalle-dev/overview.md) | Romain Avalle - Interactive developper | `Tailwind CSS` | [https://www.romainavalle.dev/](https://www.romainavalle.dev/) |
| [www-rosshalfin-com](targets/www-rosshalfin-com/overview.md) | Ross Halfin Photography | `Modern Web Application` | [https://www.rosshalfin.com](https://www.rosshalfin.com) |
| [www-routedurhum-com](targets/www-routedurhum-com/overview.md) | Route du Rhum 2026 – Destination Guadeloupe | `React` | [https://www.routedurhum.com/](https://www.routedurhum.com/) |
| [www-rtmaudio-com](targets/www-rtmaudio-com/overview.md) | RTM Audio · Audio plug-ins for mixing and mastering | `Modern Web Application` | [https://www.rtmaudio.com](https://www.rtmaudio.com) |
| [www-schemeengine-com](targets/www-schemeengine-com/overview.md) | Home - Scheme Engine | `Modern Web Application` | [https://www.schemeengine.com/](https://www.schemeengine.com/) |
| [www-schlosshotel-kitzbuehel-com_en](targets/www-schlosshotel-kitzbuehel-com_en/overview.md) | Schlosshotel Kitzbühel – a premium experience | `Vue` | [https://www.schlosshotel-kitzbuehel.com/en](https://www.schlosshotel-kitzbuehel.com/en) |
| [www-seasats-com](targets/www-seasats-com/overview.md) | Seasats | `Modern Web Application` | [https://www.seasats.com/](https://www.seasats.com/) |
| [www-selkirk-com_pages-omni-pickleball-paddle](targets/www-selkirk-com_pages-omni-pickleball-paddle/overview.md) | Selkirk OMNI™ Pickleball Paddle | `Modern Web Application` | [https://www.selkirk.com/pages/omni-pickleball-paddle](https://www.selkirk.com/pages/omni-pickleball-paddle) |
| [www-sentientx-com](targets/www-sentientx-com/overview.md) | SentientX | `React` | [https://www.sentientx.com](https://www.sentientx.com) |
| [www-serko-ai](targets/www-serko-ai/overview.md) | Serko.ai | `Modern Web Application` | [https://www.serko.ai](https://www.serko.ai) |
| [www-sharplink-com](targets/www-sharplink-com/overview.md) | Sharplink : Home | `Tailwind CSS` | [https://www.sharplink.com/](https://www.sharplink.com/) |
| [www-si-edu](targets/www-si-edu/overview.md) | Just a moment... | `Modern Web Application` | [https://www.si.edu/](https://www.si.edu/) |
| [www-sigma-imaging-se](targets/www-sigma-imaging-se/overview.md) | SIGMA Imaging Nordics & Baltics | `Modern Web Application` | [https://www.sigma-imaging.se/](https://www.sigma-imaging.se/) |
| [www-soe-org-uk](targets/www-soe-org-uk/overview.md) | Checking your browser... | `Modern Web Application` | [https://www.soe.org.uk/](https://www.soe.org.uk/) |
| [www-spectup-com](targets/www-spectup-com/overview.md) | Private Capital Advisory: Capital Raising and M&A | `Modern Web Application` | [https://www.spectup.com/](https://www.spectup.com/) |
| [www-stellarmanagement-com](targets/www-stellarmanagement-com/overview.md) | Stellar Management | `Modern Web Application` | [https://www.stellarmanagement.com](https://www.stellarmanagement.com) |
| [www-studioplato-co](targets/www-studioplato-co/overview.md) | Studio Plato - Contemporary Interior Design | `Modern Web Application` | [https://www.studioplato.co/](https://www.studioplato.co/) |
| [www-sztanki-com](targets/www-sztanki-com/overview.md) | Portfolio of Attila Sztankovics | `Modern Web Application` | [https://www.sztanki.com/](https://www.sztanki.com/) |
| [www-teamcafeteria-com_2027](targets/www-teamcafeteria-com_2027/overview.md) | 2027 — a [cafeteria] report | `Modern Web Application` | [https://www.teamcafeteria.com/2027](https://www.teamcafeteria.com/2027) |
| [www-tedxportland-com](targets/www-tedxportland-com/overview.md) | TEDxPortland | `Modern Web Application` | [https://www.tedxportland.com/](https://www.tedxportland.com/) |
| [www-terakawaoffice-com_en](targets/www-terakawaoffice-com_en/overview.md) | Architectural Photographer in Tokyo, Japan | `Modern Web Application` | [https://www.terakawaoffice.com/en/](https://www.terakawaoffice.com/en/) |
| [www-terrenohotel-com_en](targets/www-terrenohotel-com_en/overview.md) | Terreno Barrio Hotel | `Modern Web Application` | [https://www.terrenohotel.com/en/](https://www.terrenohotel.com/en/) |
| [www-theboringblog-ai](targets/www-theboringblog-ai/overview.md) | The Boring Blog — art, engineering and AI | `Modern Web Application` | [http://www.theboringblog.ai/](http://www.theboringblog.ai/) |
| [www-thecandyvault-com-au](targets/www-thecandyvault-com-au/overview.md) | The Candy Vault | `React` | [https://www.thecandyvault.com.au/](https://www.thecandyvault.com.au/) |
| [www-thedesignsociety-fr](targets/www-thedesignsociety-fr/overview.md) | The Design Society Lyon — la communauté des designers | `Modern Web Application` | [https://www.thedesignsociety.fr/](https://www.thedesignsociety.fr/) |
| [www-thefriedegg-com](targets/www-thefriedegg-com/overview.md) | Fried Egg Golf | `Modern Web Application` | [https://www.thefriedegg.com/](https://www.thefriedegg.com/) |
| [www-thelasttango-com](targets/www-thelasttango-com/overview.md) | The Last Tango / For the one who made us happy. | `Modern Web Application` | [https://www.thelasttango.com/](https://www.thelasttango.com/) |
| [www-tokonoma-xyz](targets/www-tokonoma-xyz/overview.md) | Tokonoma Studio — Image Making, Art, AI & Creative Direction | `Modern Web Application` | [https://www.tokonoma.xyz/](https://www.tokonoma.xyz/) |
| [www-tomdekoning-work](targets/www-tomdekoning-work/overview.md) | tomdekoning.work — Building brands that turn heads | `Modern Web Application` | [https://www.tomdekoning.work/](https://www.tomdekoning.work/) |
| [www-unbelievablycrap-com](targets/www-unbelievablycrap-com/overview.md) | Liubomyr Ulytskyi - Digital Designer | `Modern Web Application` | [https://www.unbelievablycrap.com/](https://www.unbelievablycrap.com/) |
| [www-undplus-com](targets/www-undplus-com/overview.md) | UNDPLUS — Brand Architecture & Spatial Design Studio | `Modern Web Application` | [https://www.undplus.com](https://www.undplus.com) |
| [www-unimaticwatches-com](targets/www-unimaticwatches-com/overview.md) | UNIMATIC Watches | `Modern Web Application` | [https://www.unimaticwatches.com/?srsltid=AfmBOor1S-k1GXW2WUlgmQd-YbKuDQWHeKBxyRjTFNyURmTvXoeNJXHD](https://www.unimaticwatches.com/?srsltid=AfmBOor1S-k1GXW2WUlgmQd-YbKuDQWHeKBxyRjTFNyURmTvXoeNJXHD) |
| [www-upscayl-app](targets/www-upscayl-app/overview.md) | Upscale Image Online Free – Upscale to 8K with AI | `Modern Web Application` | [https://www.upscayl.app](https://www.upscayl.app) |
| [www-urbik-eu](targets/www-urbik-eu/overview.md) | Jakub 'Urbik' Urbanec | `Modern Web Application` | [https://www.urbik.eu/](https://www.urbik.eu/) |
| [www-vanderhotel-com](targets/www-vanderhotel-com/overview.md) | Hotel & Restaurant Ljubljana | `Modern Web Application` | [https://www.vanderhotel.com](https://www.vanderhotel.com) |
| [www-vanguardinitiative-com](targets/www-vanguardinitiative-com/overview.md) | Vanguard Initiative | `Tailwind CSS` | [https://www.vanguardinitiative.com/](https://www.vanguardinitiative.com/) |
| [www-velaaprivateisland-com](targets/www-velaaprivateisland-com/overview.md) | Velaa Private Island Maldives | `Modern Web Application` | [https://www.velaaprivateisland.com/](https://www.velaaprivateisland.com/) |
| [www-vibr-studio](targets/www-vibr-studio/overview.md) | Vibr — Figma to code for designers who ship | `Modern Web Application` | [https://www.vibr.studio/](https://www.vibr.studio/) |
| [www-villiers-ai](targets/www-villiers-ai/overview.md) | Private Jet Charter and Empty Leg Flights | `Tailwind CSS` | [https://www.villiers.ai/](https://www.villiers.ai/) |
| [www-vineyard-co-za](targets/www-vineyard-co-za/overview.md) | The Vineyard Hotel | `Modern Web Application` | [https://www.vineyard.co.za/](https://www.vineyard.co.za/) |
| [www-weisslameraner-com_en](targets/www-weisslameraner-com_en/overview.md) | Weiss & Lameraner Media Group – Lifestyle Media House Vienna | `Modern Web Application` | [https://www.weisslameraner.com/en](https://www.weisslameraner.com/en) |
| [www-worksruthi-com](targets/www-worksruthi-com/overview.md) | meet Sruthi. a copywriter, marketer and artist with chutz... | `Modern Web Application` | [https://www.worksruthi.com/](https://www.worksruthi.com/) |
| [www-xantium-com](targets/www-xantium-com/overview.md) | Xantium | `Modern Web Application` | [https://www.xantium.com](https://www.xantium.com) |
| [www-zagrebwebusluge-com](targets/www-zagrebwebusluge-com/overview.md) | Web agencija i digitalna rješenja | `Modern Web Application` | [https://www.zagrebwebusluge.com/](https://www.zagrebwebusluge.com/) |
| [www-zrk-technology](targets/www-zrk-technology/overview.md) | Shahed interceptor with auto-guidance | `Modern Web Application` | [https://www.zrk.technology/](https://www.zrk.technology/) |
| [www-zzdp-nl](targets/www-zzdp-nl/overview.md) | Al meer dan 70 jaar betekenisvolle architectuur · ZZDP | `Next.js` | [https://www.zzdp.nl/](https://www.zzdp.nl/) |
| [xavierjoliot-com](targets/xavierjoliot-com/overview.md) | Xavier Joliot · Développeur Créatif | `Modern Web Application` | [https://xavierjoliot.com](https://xavierjoliot.com) |
| [xiloteca-it_en](targets/xiloteca-it_en/overview.md) | Xiloteca Trevigiana. Woods from around the world. Digital... | `Modern Web Application` | [https://xiloteca.it/en/](https://xiloteca.it/en/) |
| [yaas-energy-com](targets/yaas-energy-com/overview.md) | YAAS Energy — Zero-Sugar Energy Drink in 5 Bold Flavors | `Modern Web Application` | [https://yaas-energy.com/](https://yaas-energy.com/) |
| [yigua-art](targets/yigua-art/overview.md) | 一卦 | `Modern Web Application` | [https://yigua.art/?lang=en](https://yigua.art/?lang=en) |
| [yoloexe-com](targets/yoloexe-com/overview.md) | YOLO — DxL | `Modern Web Application` | [https://yoloexe.com](https://yoloexe.com) |
| [yoyu-design](targets/yoyu-design/overview.md) | ヨユデザ（よゆでざ）｜幼稚園・保育園・認定こども園の技術支援サービス | `Vue` | [https://yoyu.design/](https://yoyu.design/) |
| [yumlog-dev](targets/yumlog-dev/overview.md) | YumLog — the calorie tracker you can talk to, for Apple W... | `Modern Web Application` | [https://yumlog.dev/](https://yumlog.dev/) |
| [yuyafilmstudio-dev](targets/yuyafilmstudio-dev/overview.md) | YUYA FILM STUDIO | `Modern Web Application` | [https://yuyafilmstudio.dev/](https://yuyafilmstudio.dev/) |
| [zarcerog-com](targets/zarcerog-com/overview.md) | Nicolás Zarcero — Box Office | `Modern Web Application` | [https://zarcerog.com](https://zarcerog.com) |
| [zenobasi-com](targets/zenobasi-com/overview.md) | Zen Obasi — Art Director | `Modern Web Application` | [https://zenobasi.com](https://zenobasi.com) |
| [zeropact-co](targets/zeropact-co/overview.md) | Zeropact | `Modern Web Application` | [https://zeropact.co](https://zeropact.co) |
| [zeyraglow-com](targets/zeyraglow-com/overview.md) | Zeyra Glow | `Modern Web Application` | [https://zeyraglow.com/](https://zeyraglow.com/) |
| [zujistudio-com](targets/zujistudio-com/overview.md) | zuji studio - index | `Modern Web Application` | [https://zujistudio.com/](https://zujistudio.com/) |

---

## 🔍 Semantic Search Quick-Start
To search patterns across all targets:
```bash
uv run --directory ../reverse-harness reverse-harness query "<concept or pattern>"
```
