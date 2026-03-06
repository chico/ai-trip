---
name: ai-trip-builder
description: Build and iterate on front-end apps from a structured spec. Use when (1) building a new app from a markdown/spec (goal, stack, UX, data model, views), (2) applying a UI or flow patch to an existing app, or (3) adding an external API integration with env-based auth and graceful failure. Node.js only; no backend; minimal dependencies.
---

# ai-trip-builder

Build front-end apps from a structured spec and apply scope-limited patches or integrations without scope creep.

## When to use

- **Build initial app** — User provides (or you derive) app name, goal, tech stack, UX, data model, parsing rules, views, storage, non-goals. Use [build_app](references/build_app.md).
- **Patch / change** — User wants to change only specific UI or flow (e.g. nav, dialog, one view). Use [patch_change](references/patch_change.md).
- **Add integration** — User wants to add one external API (e.g. images, geocoding) with env key, no persistent cache, credits, fallback. Use [add_integration](references/add_integration.md).

## Quick start

1. **Build from spec:** Fill [build_app](references/build_app.md) placeholders (app name, goal, stack, UX, data model, views, storage, non-goals). Paste into the chat or attach as context. See [examples](references/examples.md) § Example 1.
2. **Patch:** Specify app/context, scope (what to change), new behaviour, and optionally reuse / do-not-change. See [examples](references/examples.md) § Example 2.
3. **Add API:** Specify service, purpose, API/auth (env var), caching rule, where it plugs in, credits, fallback. See [examples](references/examples.md) § Example 3.

No CLI or code generation script required; prompts are copy-paste. Node.js only for any tooling (e.g. install script).

## Workflow

1. **Extract constraints** — From the user's spec or prompt: stack, allowed libs, persistence, no-invention rules. See [system](references/system.md) and [checklist](references/checklist.md).
2. **Propose file plan** — Parser, storage, API client (if any), map/views, shared UI. List key types and core components. Define implementation order: types + parser → storage → shell → one view → rest → integration → polish.
3. **Implement minimal slice** — Get one vertical slice working (input → parse → one view) before expanding.
4. **Apply patches safely** — When the user asks for a change, modify only the scope given; reuse existing code; keep data model and persistence unless explicitly changed.
5. **Validate against constraints** — Before finishing, run [checklist](references/checklist.md): no new libs, no invented content, no persistent API cache, env for secrets, friendly errors, optional sections handled.

## Do not

- Add libraries not listed in the spec or approved by the user.
- Invent content or data; only use input or bundled sample.
- Add features or UX (e.g. new tabs, Parsed Summary widget) not in the spec.
- Persist external API responses unless the spec allows.
- Hardcode API keys; use environment variables.
- Use alert() for user feedback; use in-page state (e.g. "Copied ✓" with fixed width).
- For patches: change data model or localStorage keys unless the user asks.
- Overengineer (plugin systems, full test runners) when the spec asks for minimal or unit-test-like helpers only.

## References

- [system.md](references/system.md) — Role, constraints, output contract.
- [build_app.md](references/build_app.md) — Template for initial build.
- [patch_change.md](references/patch_change.md) — Template for scope-limited patch.
- [add_integration.md](references/add_integration.md) — Template for adding one external API.
- [examples.md](references/examples.md) — Trip Visualiser: build, patch, Unsplash integration.
- [checklist.md](references/checklist.md) — Short guardrails before you answer.
