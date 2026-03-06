# Interaction patterns — ai-trip-builder

How follow-up prompts reference prior work, how to minimise back-and-forth, and patch strategy.

---

## How follow-up prompts reference earlier work

- **By app name:** “In Trip Visualiser, …” or “In the app we built, …”.
- **By component/area:** “In the New trip dialog …”, “In the Trip tab map …”, “the parser module”.
- **By file or module:** “In `parser.ts` …”, “the storage helpers”.
- **By behaviour:** “The Share button …”, “the booking checklist persistence”.
- **By data:** “TripStop”, “the itinerary table (source of truth)”.

Best practice: user or template should name **scope** (what to change) and **intent** (what to achieve), and optionally “reuse X” or “don’t change Y”.

---

## Minimising back-and-forth

### Up front (initial build)

- **Provide in the first prompt:** App name, goal, stack, constraints, UX structure, data model, parsing rules, views list, storage/share, non-goals.
- **Defaults:** Template can supply defaults (e.g. “React + TypeScript + Tailwind”, “no backend”) so user only overrides.
- **Assumptions section:** Template includes “Assumptions” (e.g. “single-page app”, “input format is Markdown”) so the AI doesn’t ask obvious questions.
- **Non-goals / do-not:** Reduces feature creep and “should I also add X?”.

### For patches

- **Explicit scope:** “Change only the top nav”, “Only the New trip dialog”, “Remove the Parsed Summary widget”.
- **Reuse instructions:** “Reuse the Timeline day card visual language for the map tooltip”.
- **No change to:** “Don’t change the data model or localStorage keys”.

### For integrations

- **One integration per prompt** when possible; specify: service, auth (env var), caching rule, where it plugs in, credits, fallback.

---

## Patch strategy

- **Change only these parts:** List files or components to touch; AI should not refactor unrelated code.
- **Remove that UI:** Name the widget/section to remove; confirm no orphaned types or routes.
- **Reuse logic:** Point to existing component or helper (“reuse X for Y”) so the AI doesn’t duplicate.
- **Same types, same keys:** For persistence, “keep existing localStorage keys and shape” unless the prompt explicitly changes them.
- **No new libraries:** Unless the user says “you may use lib X”, the patch should not add dependencies.

---

## What the AI can assume (to avoid questions)

- **Single prompt = one scope.** If the user says “change the nav”, they mean only the nav unless they say otherwise.
- **Existing spec is source of truth.** For follow-ups, the already-built app and its spec define behaviour; only override what the new prompt says.
- **Bundled sample stays unless asked.** Don’t replace or extend the sample unless the user requests it.
- **Env for secrets.** Any new API key → env var; no need to ask “where should the key come from?” if the template says “env variable”.

---

## Template implications

- **build_app:** One-shot spec with all sections; “Assumptions” and “Non-goals” reduce clarification.
- **patch_change:** Placeholders for “scope” (what to change), “new behaviour”, “reuse”, “do not change”.
- **add_integration:** Placeholders for service, auth, caching, where it plugs in, credits, fallback — so one prompt is enough.
