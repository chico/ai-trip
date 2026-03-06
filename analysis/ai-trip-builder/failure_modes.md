# Failure modes — ai-trip-builder

Common drift, parsing brittleness, state bugs, and overengineering observed or implied by the reference.

---

## Common drift

- **Adding new libraries** — e.g. a full Markdown parser, state library, or UI kit when the spec says “lightweight local parser” or “no obscure libs”. Guardrail: only use libs explicitly listed or approved.
- **Inventing missing data** — e.g. fake itinerary rows, placeholder stops, or synthetic Unsplash-style URLs. Guardrail: “do not invent content”; only visualise what’s in the input or bundled sample.
- **Changing UX not asked** — e.g. adding a “Parsed Summary” widget, reordering tabs, or new dialogs. Guardrail: non-goals section; “change only these parts” for patches.
- **Scope creep** — e.g. “also add auth” or “add export to PDF” when not in the spec. Guardrail: explicit non-goals; template says “do not add features not in this spec”.

---

## Parsing brittleness and table edge-cases

- **Fragile table parsing** — Pipe-separated tables break with missing pipes, empty cells, or extra whitespace. Guardrail: define “reference format” (e.g. bundled sample); mild normalisation (trim, case-insensitive headings); friendly errors with line/section hints.
- **Optional sections** — Parser or UI assumes a section exists and throws. Guardrail: optional sections; app works with missing sections; warnings only.
- **Heading aliasing** — Overcomplicated or inconsistent (e.g. “Itinerary table” vs “Itinerary Table” vs “itinerary table”). Guardrail: mild aliasing (case-insensitive, trim punctuation); don’t overcomplicate.
- **Source of truth confusion** — Multiple tables or sections conflict. Guardrail: spec must name “source of truth” (e.g. “Itinerary table”); derivation rules (e.g. unique bases from itinerary, ignore intermediate keyStops).

---

## State bugs (localStorage and URL)

- **Schema change** — New keys or shape without migration; old stored data breaks. Guardrail: document keys and shape; for breaking changes, version key or one-time migration.
- **Stable checklist id** — Keying by array index or unstable string loses state when content changes. Guardrail: stable id (e.g. hash of when+item).
- **Share URL too long** — base64 markdown can exceed URL length limits. Guardrail: document; optionally truncate or warn; keep Share behaviour (e.g. “Copied ✓”) consistent.
- **Load order** — Bundled sample overwriting user data or vice versa. Guardrail: explicit rule (e.g. “localStorage overrides sample on load”).

---

## Overengineering / unrequested architecture

- **Unnecessary abstraction** — Generic “plugin system” or “adapter layer” when a single integration is specified. Guardrail: implement what’s asked; no “for future use” layers.
- **Heavy testing** — Full test runner and coverage when spec asks for “unit-test-like inline parsing tests” only. Guardrail: simple functions + sample in/out + dev-only log.
- **Persistent API cache** — Redis or localStorage cache when spec says “no persistent caching”. Guardrail: constraints catalog; “in-memory only” for API responses unless specified.
- **Backend or build pipeline** — Adding a server or complex tooling when spec says “no backend”. Guardrail: stack constraints in template; “Node.js only”, “minimal dependencies”.

---

## Summary for skill/templates

- **Checklist (before you answer):** No new libs? No invented content? No UX change not asked? No persistent API cache? Env for secrets? Parse errors friendly? Optional sections handled?
- **Patch:** Change only listed parts; reuse existing; same types/keys unless asked.
- **Integration:** Env key, no persistent cache, credits, graceful failure; app usable without the service.
