# Constraints catalog — ai-trip-builder

Extracted from the reference prompt. Use for templates and skill guardrails.

---

## Hard constraints (must / never)

### Stack and runtime

- **Node.js / browser only** (no backend server in the reference).
- **React + TypeScript + Tailwind CSS** (per reference; template should parameterise).
- **No obscure parsing libs** — implement a lightweight parser in TypeScript or use explicitly allowed libs.
- **Allowed libs (reference):** react-leaflet + leaflet for maps; no other libs unless specified.

### Persistence and caching

- **Persist** last user-loaded input (e.g. Markdown) in localStorage; override bundled sample when present.
- **Persist** checklist completion state in localStorage (keyed by stable id, e.g. hash of when+item).
- **No persistent caching** of external API responses (e.g. Unsplash) unless specified; in-memory/component state only.

### Content and data

- **Do not invent content.** Only visualise what is present in the input (e.g. Markdown). Exception: bundled sample used as default.
- **Bundled sample** must be a static string/file in the codebase; auto-load on startup unless localStorage has user content.
- **Do not add extra trip content** beyond what’s needed for a realistic demo.

### UX and behaviour

- **Friendly parse errors** with line numbers / section hints; no raw stack traces to user.
- **Section-level error boundaries** so one broken section doesn’t break the whole app.
- **Share** must not use `alert()`; e.g. “Copied ✓” with fixed button width to avoid layout shift.
- **No “Parsed Summary” widget** in the New trip dialog (per reference); parsing feedback = errors/warnings list only.

### Integration

- **External API key** must come from env (e.g. `process.env.UNSPLASH_ACCESS_KEY` or `import.meta.env`); never hardcode.
- **Credits** for third-party content (e.g. photographer name and links) must be stored and displayed.

---

## Soft preferences (should)

- **Mobile-first** layout; full-width stacked cards on mobile, multi-column where appropriate on desktop.
- **Minimal motion**; small transitions on hover, skeleton loaders for async content.
- **Mild heading aliasing** (case-insensitive, trim punctuation); don’t overcomplicate the parser.
- **Optional sections** — app still works if some sections are missing; show warnings but keep other views functional.
- **Rate limiting + graceful failure** for client-side geocoding or external APIs; non-blocking warnings.

---

## “No invention” rules

1. **No inventing trip/content data** — only what’s in the input or the bundled sample.
2. **No new libraries** unless already specified in the spec or the user’s prompt.
3. **No new features or UI** unless explicitly requested (e.g. no “Parsed Summary”, no extra tabs).
4. **No redesign of UX** beyond what the prompt describes (e.g. same tab order, same dialog flow).
5. **No persistent caching** of API responses unless the spec allows it.
6. **No hardcoded secrets** — use env vars for API keys.

---

## Template usage

- **build_app:** Include placeholders for stack, persistence rules, “no invention” list, and non-goals.
- **patch_change:** Enforce “change only these parts”; “reuse existing”; “no new libs”.
- **add_integration:** Enforce env key, no persistent cache, credits, graceful failure.
- **Skill checklist:** Short “before you answer” list derived from the hard + no-invention rules above.
