You are Cursor, working inside the `ai-trip` doc set (under `__docs/ai-trip/`).

OUTPUT PATHS

All deliverables live under `__docs/ai-trip/` in project-specific subdirs. Use:

- **Analysis:** `__docs/ai-trip/analysis/ai-trip-planner/`
- **Templates:** `__docs/ai-trip/templates/ai-trip-planner/`
- **Case study:** `__docs/ai-trip/case-study/ai-trip-planner/`
- **Examples (input):** `__docs/ai-trip/examples/ai-trip-planner/` (or `examples/chatgpt/` if reference data lives there)
- **Skill:** `__docs/ai-trip/skills/ai-trip-planner/`

GOAL

Turn my existing trip-planning ChatGPT conversations (Italy is just reference data)
into:

1. reusable prompt template(s),
2. a portable “ai-trip-planner” skill that works across popular AI tools
   (Claude Code, Cursor, Codex, OpenCode, Gemini CLI),
3. (optional later) a clear path to autonomy/automation.

CRITICAL CONCEPTUAL RULE

The Italy trip conversations are reference examples only.

Your goal is to extract generalizable patterns for a reusable,
destination-agnostic trip planning skill.

The final ai-trip-planner must:

- Work for ANY destination (country, region, city, multi-city trip)
- Work for family trips OR solo trips OR couples trips
- Accept structured high-level inputs like:
  - destination(s)
  - date range
  - number of travelers + ages (optional)
  - budget range
  - travel style (slow / food / outdoors / culture / adventure / mix)
  - max travel time per leg
  - pacing preference
  - must-do items
  - must-avoid items
  - accommodation preferences
- Not contain hardcoded Italy assumptions
- Not assume euros, driving-only trips, or Italian cities
- Be adaptable globally

Do NOT improve the travel advice.
Do NOT invent new itinerary ideas.
Your job is to EXTRACT → NORMALIZE → TEMPLATE → PACKAGE.

Work step-by-step and STOP at each Approval Gate.

---

## CONTEXT & INPUTS

- Example ChatGPT conversations are stored in:
  `__docs/ai-trip/examples/ai-trip-planner/` or `__docs/ai-trip/examples/chatgpt/`
- They may include Italy examples.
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

---

## TECH CONSTRAINTS

- Node.js only.
- No Python.
- No CLI required for generating prompts.
- Must still set up Node correctly:
  - package.json
  - type: module
  - script entry to run install script
- Minimal dependencies (ideally none).

---

## DELIVERABLES

A) EXTRACTION ARTIFACTS

Create `__docs/ai-trip/analysis/ai-trip-planner/` containing:

- source_index.md
- task_map.md
- constraints_catalog.md
- output_patterns.md
- interaction_patterns.md
- failure_modes.md

Focus on extracting:

- Recurring tasks
- Recurring constraints
- Recurring output structures
- Interaction patterns (e.g. minimal questions loop)
- Structural rules
- Where prompts break or drift

Do NOT redesign yet.

---

## B) TEMPLATES (DESTINATION-AGNOSTIC)

Create `__docs/ai-trip/templates/ai-trip-planner/`:

- system.md
- trip_overview.md
- day_plan.md (optional)
- budget.md (optional)
- packing.md (optional)
- examples/

The templates must:

- Accept structured high-level inputs
- Not reference Italy
- Not assume driving-only
- Work for any geography
- Work for solo or multi-traveler trips
- Clearly define output structure
- Include assumptions section

Keep templates minimal and modular.

---

## C) SKILL PACKAGING

Create:

__docs/ai-trip/skills/ai-trip-planner/

Inside (follow `skill-creator.md`):

- SKILL.md (required)
- references/ (optional)
- scripts/ (optional)
- assets/ (optional)

The skill must:

- Be usable by AI tools that support "skills" directories
- Be self-contained
- Be readable as structured Markdown
- Follow Progressive Disclosure (keep SKILL.md concise; put details in references/)
- Include example usage:
  - “Plan a 7-day trip to Japan in October for 2 adults”
  - “Plan a 3-day solo trip to Lisbon under €800”
- Not contain extraneous documentation (do NOT add README.md, INSTALLATION_GUIDE.md, CHANGELOG.md, etc.)
- Avoid duplication between SKILL.md and references

After creation:
Use `npm run install:skills`
which runs:
node install_skills.js

This will symlink the skill into supported AI tools.

---

## D) CASE STUDY (FOR LINKEDIN)

Create `__docs/ai-trip/case-study/ai-trip-planner/`:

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

## PHASE 0 — NODE SETUP

1. Ensure `.gitignore` includes:
   - node_modules/
   - .env
   - out/

2. Create package.json:
   - type: module
   - scripts:
     "install:skills": "node install_skills.js"

3. Update README.md:
   - Explain purpose
   - Explain 4-stage maturity
   - Explain how to install skill

APPROVAL GATE 0
Stop and show:

- Repo structure
- package.json
- README summary

Wait for approval.

---

## PHASE 1 — EXTRACT

Read all files in __docs/ai-trip/examples/ai-trip-planner/ (or examples/chatgpt/ if used).

Produce:

- __docs/ai-trip/analysis/ai-trip-planner/source_index.md
- __docs/ai-trip/analysis/ai-trip-planner/task_map.md
- __docs/ai-trip/analysis/ai-trip-planner/constraints_catalog.md
- __docs/ai-trip/analysis/ai-trip-planner/output_patterns.md
- __docs/ai-trip/analysis/ai-trip-planner/interaction_patterns.md
- __docs/ai-trip/analysis/ai-trip-planner/failure_modes.md

Focus on pattern detection, not content improvement.

APPROVAL GATE 1
Stop and propose:

- Minimal set of templates to build first
- Proposed input variables
- Proposed output structure

Wait for approval.

---

## PHASE 2 — TEMPLATIZE

Create:

__docs/ai-trip/templates/ai-trip-planner/system.md  
__docs/ai-trip/templates/ai-trip-planner/trip_overview.md

Optional:
__docs/ai-trip/templates/ai-trip-planner/day_plan.md

Ensure:

- Fully destination-agnostic
- Fully traveler-agnostic
- Structured output
- Clear placeholders
- Assumptions section
- Constraints respected

Add examples.

APPROVAL GATE 2
Stop and show templates + examples.

---

## PHASE 3 — PACKAGE SKILL

Create:

__docs/ai-trip/skills/ai-trip-planner/

Populate with:

- SKILL.md (required, includes YAML frontmatter: name + description)
- references/
  - system.md (planner rules)
  - trip_overview.md (template)
  - day_plan.md (template)
  - budget.md (optional)
  - packing.md (optional)
  - examples.md (copy/paste example inputs)
- scripts/ (optional)
- assets/ (optional)

Then instruct me to run:

npm run install:skills

APPROVAL GATE 3
Wait for confirmation that skill appears in tools.

---

## PHASE 4 — CASE STUDY

Write the four stage files in `__docs/ai-trip/case-study/ai-trip-planner/`.

Keep concise and strong.

APPROVAL GATE 4
Wait for review.

---

START NOW.
Begin Phase 0 (Node setup + structure).
Stop at Approval Gate 0.
