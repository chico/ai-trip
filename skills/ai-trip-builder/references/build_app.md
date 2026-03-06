# Build app — initial build from spec

Use this template for the first prompt that defines and builds the full app. Fill the placeholders; remove or shorten sections that don't apply.

---

## Instruction

Build a responsive web app called **{{APP_NAME}}** that {{GOAL}}.

---

## Tech & constraints

- {{TECH_STACK}} ({{NO_BACKEND}}).
- {{PARSING_OR_INPUT}} (no obscure parsing libs unless listed). Allowed libs: {{ALLOWED_LIBS}}.
- On first load, auto-load a bundled static sample (provided as a local string/file in the codebase).
- Persist the last user-loaded input in localStorage; if present, it overrides the bundled sample on load.
- {{PERSISTENCE_RULES}}
- Do not add caching beyond what's necessary for UX (no persistent caching of external API responses unless specified).
- {{UNIT_TESTS_OR_OMIT}}
- Do not invent content. Only visualise what is present in the input, except for the bundled sample used by default.

---

## Branding & design (optional)

{{BRANDING}}

*(If not needed, omit or set: "Use a clean, minimal default; mobile-first layout.")*

---

## Core UX & app structure

{{UX_STRUCTURE}}

*(Describe: top nav, tabs or main views, dialogs, key flows, button labels and order.)*

---

## Data model

Implement TypeScript types derived from the input format:

{{DATA_MODEL}}

*(List types and main fields; e.g. TripMeta, ItineraryDay[], ….)*

---

## Parsing / IO requirements

{{PARSING_RULES}}

*(Source of truth, optional sections, error handling, section-level error boundaries, mild normalisation.)*

---

## Tabs / views

{{VIEWS_LIST}}

*(For each view: what it shows, key behaviour, empty/error states.)*

---

## Storage & share/export

{{STORAGE_RULES}}

*(localStorage keys/purpose; share mechanism if any—e.g. URL encode, copy button; no alert().)*

---

## Bundled sample

{{BUNDLED_SAMPLE}}

*(What the sample must contain; format; minimal realistic content. Do not add extra content beyond what's needed for a realistic demo.)*

---

## Assumptions

{{ASSUMPTIONS}}

*(e.g. Single-page app; input format is Markdown; no backend.)*

---

## Non-goals / Do not

{{NON_GOALS}}

*(e.g. Do not invent trip content. Do not add a "Parsed Summary" widget. Do not add libraries not listed. Do not redesign UX beyond this spec.)*

---

## Output contract

Before or as you implement, provide:

1. **File tree / plan** — Parser, storage, API client (if any), map/views, shared UI.
2. **Key types** — Names and main fields.
3. **Core components** — Nav, dialog, each view, map (if any).
4. **Implementation order** — Types + parser → storage → shell → one view → remaining views → integration (if any) → polish.
5. **Code** — Working app; friendly parse errors; section-level error boundaries; optional sections handled without breaking the app.

If the spec requests unit-test-like parsing checks: add simple functions with sample input and expected output; log only in dev.
