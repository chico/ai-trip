# Source index — example_build_prompt.md

## Overview

**Source file:** `__docs/ai-trip/examples/ai-trip-builder/example_build_prompt.md`  
**Total lines:** 184

The reference is a **single consolidated prompt** that describes building the full app (including one external integration) in one go. For templating, we treat it as the “initial build” pattern; patch and integration are derived as follow-up task types.

---

## Prompt boundary

| Prompt | Lines   | Type   | Intent |
|--------|---------|--------|--------|
| 1      | 1–184   | **Build** | Build responsive web app “Trip Visualiser”: Markdown → structured data + multiple views (map, timeline, itinerary, gallery, booking, drive load). Includes tech constraints, branding, UX structure, data model, parsing rules, tab views, Unsplash integration, bundled sample, and polish. |

**Note:** No separate “patch” or “add integration” prompts appear in the file. The step-2 spec assumes follow-up prompts for “UI/navigation redesign” and “add external API integration”; those patterns are inferred from how such prompts would reference this initial spec (see interaction_patterns.md).

---

## Section mapping (within the single prompt)

| Lines  | Section / intent |
|--------|-------------------|
| 1–2    | App name + one-line goal |
| 3–14   | Tech & constraints (stack, parser, persistence, no invention) |
| 15–26  | Branding & design (visual identity, palette, typography, layout) |
| 27–55  | Core UX & app structure (nav, New trip dialog, Share) |
| 61–81  | Data model (TypeScript types) + parsing requirements |
| 83–137 | Tabs/views (Trip map, Timeline, Itinerary, Gallery, Booking, Drive Load) |
| 139–158| Unsplash integration (cover + gallery, env key, no caching) |
| 160–172| Bundled sample markdown requirements |
| 174–184| Polish + code structure (parser, storage, Unsplash client, map, tabs) |

---

## Extraction note

When building **build_app** vs **patch_change** vs **add_integration** templates, use:

- **Build:** Lines 1–184 as the canonical “full spec” pattern (goal, constraints, UX, data model, views, integration, sample, polish).
- **Patch:** Inferred—follow-up that changes only named parts (e.g. “change only the nav and New trip dialog”).
- **Integration:** Inferred—Unsplash block (139–158) as the “add external API with env key, no caching, graceful failure” pattern.
