# Task map — ai-trip-builder

Task categories derived from the reference prompt and implied follow-up flows.

---

## 1. Initial build

**What:** Create the app from a markdown spec (name, goal, stack, UX, data model, views, optional integration, sample content).

**Inputs required:**

- App name and one-line goal
- Tech stack (framework, language, styling; allowed libs; “no backend” etc.)
- Constraints (no obscure libs, no invented content, persistence rules)
- Branding/design (palette, typography, layout, micro-interactions)
- UX structure (nav, main flows, dialogs, tabs)
- Data model (types derived from input format, e.g. Markdown)
- Parsing/IO rules (source of truth, optional sections, error handling)
- List of views/tabs and what each shows
- Storage + share/export (localStorage keys, URL encoding)
- Optional: one external integration (API, env key, no caching, fallbacks)
- Bundled sample (structure, format, minimal realistic content)
- Non-goals / do-not list

**Outputs expected:**

- File tree / module plan (parser, storage, API client, map, tab views)
- TypeScript types/interfaces
- Core components list
- Implementation order (minimal vertical slice first)
- Unit-test-like parsing helpers (sample in/out, dev-only log)
- Working app that loads sample, persists state, and renders all views

---

## 2. Feature patch (UI / flow change)

**What:** Change specific UI or flow without rewriting the app (e.g. nav order, dialog layout, remove a widget).

**Inputs required:**

- Reference to existing work (“the Trip Visualiser app”, or “current nav/dialog”)
- Scope: which parts change (e.g. “top nav only”, “New trip dialog”, “remove Parsed Summary”)
- New behaviour or layout (copy, order, buttons, validation)
- Explicit “reuse existing” hints (e.g. “reuse Timeline day card visual language”)

**Outputs expected:**

- Only modified files/components
- No new libraries unless specified
- No change to data model or persistence unless asked
- Same types and storage keys where still relevant

---

## 3. Refactor

**What:** Restructure code (split modules, rename, extract helpers) without changing behaviour or UX.

**Inputs required:**

- Target area (e.g. “parser module”, “storage helpers”)
- Goal (e.g. “smaller files”, “clearer boundaries”, “shared types in one place”)

**Outputs expected:**

- Same external behaviour and UX
- Clearer file/component boundaries
- No new features or UI changes

---

## 4. Integration (add external API / service)

**What:** Add one external integration (e.g. Unsplash) with env key, rate limiting, and graceful failure.

**Inputs required:**

- Service name and purpose (e.g. “Unsplash for cover + gallery images”)
- API endpoint pattern and auth (e.g. Client-ID header, env var name)
- Caching rule (e.g. “no persistent caching”, “in-memory only”)
- Where it plugs in (which views, which data shape, e.g. TripStop.coverImage)
- Credit/attribution requirements
- Fallback behaviour (placeholder, skeleton, non-blocking warning)

**Outputs expected:**

- New or extended types (e.g. coverImage, gallery)
- Helper (e.g. fetchUnsplashPhotos) and usage in relevant components
- Env var documented; no secrets in code
- Loading/error states; app usable without the service

---

## 5. Polish

**What:** Improve UX or code quality within existing scope (empty states, error copy, typing, tests).

**Inputs required:**

- Area (e.g. “parse errors”, “empty states”, “TypeScript strict”)
- Constraints (e.g. “friendly errors with line hints”, “no alert()”)

**Outputs expected:**

- No new features or new libraries
- Better messaging, accessibility, or type safety
- Optional: more unit-test-like helpers

---

## Summary table

| Category     | Primary input                          | Primary output                          |
|-------------|----------------------------------------|-----------------------------------------|
| Initial build | Full spec (goal, stack, UX, data, views) | File plan, types, components, working app |
| Feature patch | Scope + new behaviour                  | Only changed files, reuse rest           |
| Refactor    | Target area + goal                      | Same behaviour, clearer structure        |
| Integration | Service + auth + caching + fallback    | Types, helper, env, graceful failure      |
| Polish      | Area + constraints                     | Better UX/code, no scope creep           |
