# AI Trip

Portable AI skills for trip planning and trip-related app building. Use destination-agnostic planning workflows and structured build/patch templates across Claude Code, Cursor, Codex, OpenCode, and Gemini CLI.

## Overview

AI Trip packages two independent skills that can be installed into popular AI coding environments. The **ai-trip-planner** skill turns rough trip ideas into structured itineraries, day plans, accommodation search tables, and booking checklists with minimal follow-up. The **ai-trip-builder** skill builds and iterates on front-end apps from a structured spec, including patches and external API integrations.

Skills are plain Markdown with references; no backend or heavy tooling. A single install script symlinks the repo’s `skills/` into each tool’s global skills directory.

## The Skills

### 1. AI Trip Planner

**Destination-agnostic trip planning** — Use when planning an itinerary (solo/couple/family), comparing routing and base options, producing a dated Start→End day plan, creating an accommodation search table, or generating a booking checklist. Asks only 1–2 multiple-choice questions when critical info is missing; produces trip overview, day plan, optional budget and packing; ends with a next small decision.

### 2. AI Trip Builder

**Build and iterate on front-end apps from a spec** — Use when (1) building a new app from a markdown/spec (goal, stack, UX, data model, views), (2) applying a UI or flow patch to an existing app, or (3) adding an external API integration with env-based auth and graceful failure. Node.js only; no backend; minimal dependencies.

> **For detailed skill specs**, workflows, guardrails, and reference templates, see [`skills/ai-trip-planner/SKILL.md`](./skills/ai-trip-planner/SKILL.md) and [`skills/ai-trip-builder/SKILL.md`](./skills/ai-trip-builder/SKILL.md).

## How to Use

1. **Install the skills** (optional): from the repo root run  
   `npm run install:skills`  
   This symlinks each folder under `skills/` into:
   - Claude Code (`.claude/skills`)
   - Cursor (`.cursor/skills`)
   - Codex (`.codex/skills`)
   - OpenCode (`.opencode/skills`)
   - Gemini CLI (`.gemini/skills`)

2. **Use the planner**: In your AI tool, ask to plan a trip (destination, dates, travelers, pace, constraints). The planner will normalize inputs, ask 1–2 questions if needed, then produce overview → day plan → optional budget/packing.

3. **Use the builder**: Provide or derive a spec (app name, goal, stack, UX, data model, views), or ask for a patch/integration. The builder follows the templates in `skills/ai-trip-builder/references/`.

Outputs from step-by-step workflows (e.g. from `step-1-ai-trip-planner.md` / `step-2-ai-trip-builder.md`) go under `analysis/`, `templates/`, `case-study/`, and `results/` as specified in those guides.

## Examples

- **Planner**: [`examples/ai-trip-planner/`](./examples/ai-trip-planner/) — sample trip summaries and itineraries; [`results/ai-trip-planner/`](./results/ai-trip-planner/) — example outputs.
- **Builder**: [`examples/ai-trip-builder/`](./examples/ai-trip-builder/) — reference build prompts; [`templates/ai-trip-builder/examples/`](./templates/ai-trip-builder/examples/) — trip visualiser build/patch examples.

## Skill Specifications

For each skill, see its `SKILL.md` and `references/`:

- **Planner**: [`skills/ai-trip-planner/`](./skills/ai-trip-planner/) — workflow, guardrails, trip_overview, day_plan, budget, packing.
- **Builder**: [`skills/ai-trip-builder/`](./skills/ai-trip-builder/) — build_app, patch_change, add_integration, system, checklist, examples.

Step guides for extracting and packaging these skills: [`step-1-ai-trip-planner.md`](./step-1-ai-trip-planner.md), [`step-2-ai-trip-builder.md`](./step-2-ai-trip-builder.md). Skill authoring conventions: [`skill-creator.md`](./skill-creator.md).

## Key Features

- **Portable skills**: Plain Markdown; work in Claude Code, Cursor, Codex, OpenCode, Gemini CLI.
- **Destination-agnostic planning**: No hardcoded countries, currencies, or transport; constraint-first, minimal questions.
- **Structured app building**: Spec-driven build, scope-limited patches, env-based API integration with fallbacks.
- **One-command install**: `npm run install:skills` symlinks `skills/` into each tool’s global skills directory.
- **Clear separation**: Planner for itineraries and checklists; builder for front-end apps and integrations.

## License

See [LICENSE](./LICENSE) for details.
