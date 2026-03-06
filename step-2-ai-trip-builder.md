You are Cursor, working inside the `ai-trip` doc set (under `__docs/ai-trip/`).

OUTPUT PATHS

All deliverables live under `__docs/ai-trip/` in project-specific subdirs. Use:

- **Analysis:** `__docs/ai-trip/analysis/ai-trip-builder/`
- **Templates:** `__docs/ai-trip/templates/ai-trip-builder/`
- **Case study:** `__docs/ai-trip/case-study/ai-trip-builder/`
- **Examples (input):** `__docs/ai-trip/examples/ai-trip-builder/`
- **Skill:** `__docs/ai-trip/skills/ai-trip-builder/`

GOAL

Turn my existing app-building prompt(s) (Trip Visualiser prompts are reference data)
into:

1. reusable prompt template(s) for “app build + iterate” workflows,
2. a portable “ai-trip-builder” skill that works across popular AI tools
   (Claude Code, Cursor, Codex, OpenCode, Gemini CLI),
3. (optional later) a clear path to autonomy/automation.

CRITICAL CONCEPTUAL RULE

The build prompts in `__docs/ai-trip/examples/ai-trip-builder/example_build_prompt.md` are reference examples only.

Your job is to EXTRACT → NORMALIZE → TEMPLATE → PACKAGE.

Do NOT improve the product.
Do NOT invent new features.
Do NOT redesign the UI.
Do NOT add new libraries unless already specified by the reference prompts.

You may:

- fix contradictions (by flagging them),
- make implicit structure explicit (templates + variables),
- package the result as a portable skill.

---

## CONTEXT & INPUTS

- Reference build prompts are stored in:
  `__docs/ai-trip/examples/ai-trip-builder/example_build_prompt.md`
- Treat them as training data for pattern extraction.

Repo includes a Node script:
`__docs/ai-trip/install_skills.js`

This script installs skills from `__docs/ai-trip/skills/*` into global directories
for:

- Claude Code
- Cursor
- Codex
- OpenCode
- Gemini CLI

Do NOT modify this script.
Use it once the skill folder is ready.

Also reuse the repo’s skill conventions from:
`__docs/ai-trip/skill-creator.md`

Follow Progressive Disclosure:

- Keep SKILL.md concise.
- Put detailed templates and examples in `references/`.

---

## TECH CONSTRAINTS

- Node.js only.
- No Python.
- No CLI required for generating prompts.
- Minimal dependencies (ideally none).
- Skills must be plain Markdown and portable.

---

## DELIVERABLES

A) EXTRACTION ARTIFACTS

Create `__docs/ai-trip/analysis/ai-trip-builder/` containing:

- source_index.md
- task_map.md
- constraints_catalog.md
- output_patterns.md
- interaction_patterns.md
- failure_modes.md

Focus on extracting:

- Recurring task types (build new app, change UI, add integration, refactor, etc.)
- Recurring constraints (tech stack, “no backend”, “no obscure libs”, etc.)
- Recurring output structures (files, component boundaries, types)
- Interaction patterns (how follow-up prompts patch previous work)
- Structural rules (what is “source of truth”, what must not be invented)
- Where prompts break or drift (hallucinations, scope creep, missing tests, etc.)

Do NOT redesign yet.

---

B) TEMPLATES (PORTABLE, APP-AGNOSTIC)

Create `__docs/ai-trip/templates/ai-trip-builder/`:

- system.md
- build_app.md
- patch_change.md
- add_integration.md (optional)
- examples/

Templates must:

- Accept structured high-level inputs (app name, goals, stack, constraints, UX, data model, parsing rules, etc.)
- Be app-agnostic (NOT hardcoded to Trip Visualiser)
- Still support the Trip Visualiser as an example (in `__docs/ai-trip/templates/ai-trip-builder/examples/`)
- Define output structure and file plan
- Include an “Assumptions” section
- Include a “Non-goals / Do-not” section to prevent feature invention

Keep templates minimal and modular.

---

C) SKILL PACKAGING

Create:

\_\_docs/ai-trip/skills/ai-trip-builder/

Inside (follow `skill-creator.md`):

- SKILL.md (required)
- references/ (required)
- scripts/ (optional)
- assets/ (optional)

The skill must:

- Be usable by AI tools that support “skills” directories
- Be self-contained and destination/app agnostic
- Be readable as structured Markdown
- Follow Progressive Disclosure (keep SKILL.md concise; put details in references/)
- Include example usage that mirrors the reference prompt flow:
  - “Build the initial app from a markdown spec”
  - “Apply a UI/navigation redesign patch”
  - “Add an external API integration with caching + fallback”
- Avoid duplication between SKILL.md and references

After creation:
Instruct me to run:

npm run install:skills

which runs:
node install_skills.js

---

D) CASE STUDY (OPTIONAL, FOR LINKEDIN)

Create `__docs/ai-trip/case-study/ai-trip-builder/`:

- stage1_experimental.md
- stage2_templates.md
- stage3_skill.md
- stage4_autonomy.md (plan only)

Explain visually:

Stage 1 → Raw prompts  
Stage 2 → Templates  
Stage 3 → Installed skill  
Stage 4 → Automation vision

Keep concise and visual-friendly.

---

# WORKFLOW (STEP-BY-STEP) WITH APPROVAL GATES

Work step-by-step and STOP at each Approval Gate.

---

## PHASE 0 — NODE SETUP (IF NEEDED)

1. Ensure `.gitignore` includes:
   - node_modules/
   - .env
   - out/

2. Ensure package.json includes:
   - `"type": "module"`
   - scripts:
     - `"install:skills": "node install_skills.js"`

3. Ensure README.md includes:
   - Purpose of repo
   - The 4-stage maturity (experimental → templates → skill → autonomy)
   - How to install skills (`npm run install:skills`)

APPROVAL GATE 0
Stop and show:

- Repo structure
- package.json
- README summary

Wait for approval.

---

## PHASE 1 — EXTRACT (PROMPT → PATTERNS)

Read `__docs/ai-trip/examples/ai-trip-builder/example_build_prompt.md`.

Produce:

- \_\_docs/ai-trip/analysis/ai-trip-builder/source_index.md
  - Where each prompt starts/ends
  - What each prompt is trying to do (build vs patch vs integrate)

- \_\_docs/ai-trip/analysis/ai-trip-builder/task_map.md
  - Task categories (initial build, feature patch, refactor, integration, polish)
  - For each category: inputs required, outputs expected

- \_\_docs/ai-trip/analysis/ai-trip-builder/constraints_catalog.md
  - Hard constraints (must/never)
  - Soft preferences (should)
  - “No invention” rules

- \_\_docs/ai-trip/analysis/ai-trip-builder/output_patterns.md
  - Typical repo/file structure
  - TypeScript typing expectations
  - Component boundaries
  - Persistence patterns (localStorage, URL encoding)
  - Error handling patterns (friendly parse errors)

- \_\_docs/ai-trip/analysis/ai-trip-builder/interaction_patterns.md
  - How follow-up prompts reference earlier work
  - How to minimize back-and-forth (what questions to ask, what defaults allowed)
  - Patch strategy: “change only these parts”, “remove that UI”, “reuse logic”

- \_\_docs/ai-trip/analysis/ai-trip-builder/failure_modes.md
  - Common drift: adding new libraries, inventing missing data, changing UX not asked
  - Parsing brittleness and table edge-cases
  - State bugs (localStorage schema changes)
  - Overengineering / unrequested architecture

APPROVAL GATE 1
Stop and propose:

- Minimal set of templates to build first (likely: system + build_app + patch_change)
- Proposed input variables / placeholders for each template
- Proposed “output contract” (what the AI must produce)

Wait for approval.

---

## PHASE 2 — TEMPLATIZE (PATTERNS → PORTABLE TEMPLATES)

Create:

**docs/ai-trip/templates/ai-trip-builder/system.md  
**docs/ai-trip/templates/ai-trip-builder/build_app.md  
\_\_docs/ai-trip/templates/ai-trip-builder/patch_change.md

Optional (only if clearly present in reference prompts):
\_\_docs/ai-trip/templates/ai-trip-builder/add_integration.md

Requirements:

- Fully app-agnostic (Trip Visualiser becomes an example, not the default)
- Structured placeholders:
  - App name
  - Primary goal
  - Tech stack (framework, language, styling, allowed libs)
  - UX layout + key flows
  - Data model
  - Parsing / IO requirements
  - Visualisations / views
  - Storage + share/export needs
  - Non-goals
  - “Do not invent content” guardrails
- Output format rules:
  - File tree plan
  - Key types/interfaces
  - Core components list
  - Implementation order (minimal vertical slice first)
  - Lightweight “unit-test-like” helpers when specified

Add examples in:
\_\_docs/ai-trip/templates/ai-trip-builder/examples/

- trip_visualiser_build.md (derived from Prompt 1)
- trip_visualiser_patch.md (derived from Prompt 2)
- trip_visualiser_unsplash.md (derived from Prompt 3)

APPROVAL GATE 2
Stop and show templates + examples.

---

## PHASE 3 — PACKAGE SKILL (TEMPLATES → SKILL)

Create:

\_\_docs/ai-trip/skills/ai-trip-builder/

Populate with:

- SKILL.md (required, YAML frontmatter: name + description)
- references/
  - system.md
  - build_app.md
  - patch_change.md
  - add_integration.md (optional)
  - examples.md (copy/paste example inputs from \_\_docs/ai-trip/templates/ai-trip-builder/examples)
  - checklist.md (short “before you answer” guardrails)
- scripts/ (optional)
  - (Only include if there’s repetitive mechanical work worth scripting; otherwise omit.)
- assets/ (optional)

SKILL.md must include:

- When to use (trigger conditions)
- Quick start (copy/paste commands the user can run, but keep Node-only)
- Workflow:
  1. Extract constraints
  2. Propose file plan
  3. Implement minimal slice
  4. Apply patches safely
  5. Validate against constraints
- Clear “do not” list to prevent scope creep
- Pointer links to `references/*` (no duplication)

Then instruct me to run:

npm run install:skills

APPROVAL GATE 3
Wait for confirmation that skill appears in tools.

---

## PHASE 4 — CASE STUDY (OPTIONAL)

Write the four stage files in `__docs/ai-trip/case-study/ai-trip-builder/`.

Keep concise and strong.

APPROVAL GATE 4
Wait for review.

---

START NOW.
Begin Phase 0 (Node setup + structure).
Stop at Approval Gate 0.
