# Output patterns — ai-trip-builder

Typical repo structure, typing, components, persistence, and error handling derived from the reference.

---

## Repo / file structure

- **Flat or shallow modules** by concern (no deep nesting unless the app grows).
- **Suggested modules (reference):**
  - `parser` — Markdown/input parsing, section detection, table parsing, types for parsed output.
  - `storage` — localStorage read/write, keys, URL encode/decode for share.
  - `unsplash` (or `api/<service>`) — fetch helper, env key, no caching; used by map/gallery.
  - `map` — map component (e.g. TripStopsMap with react-leaflet).
  - Tab/view components — one per main view (Trip, Timeline, Itinerary, Gallery, Booking, Drive Load).
  - Shared UI — nav, dialog, buttons, cards (reused across views).
- **Entry:** Single app entry (e.g. main.tsx + root component); top nav + tab content.
- **Sample data:** Bundled sample as static string or file in repo (e.g. `sampleTrip.md` or inline constant).

---

## TypeScript typing expectations

- **Explicit types** for all parsed/derived data: e.g. TripMeta, ItineraryDay[], DayDetails[], BookingItems[], AccommodationBases[], TripStop[].
- **Optional fields** marked with `?`; use `string | boolean` or unions where the spec allows (e.g. prebook).
- **No `any`** for public APIs; use `unknown` and narrow if needed.
- **Types live** in a dedicated file or next to the parser (e.g. `parser/types.ts` or `types.ts`).
- **External API response** — type the shape used in the app (e.g. Unsplash photo with url, creditName, creditUrl, photoUrl); don’t expose full API schema.

---

## Component boundaries

- **One top-level layout:** Nav + tab panel; routing can be state (e.g. activeTab) or path.
- **Tab = one view component** per tab (Trip, Gallery, Timeline, Itinerary, Booking, Drive Load).
- **Map:** Single map component (e.g. TripStopsMap) owning markers, polyline, bounds, tooltips.
- **Dialog:** New trip dialog as one component (textarea, upload, reset, visualise, error list).
- **Lists/tables:** Dedicated components for itinerary table, booking checklist, drive load chart; receive data as props.
- **Section-level error boundaries** around each major view or section so one failure doesn’t crash the app.
- **Shared primitives:** Buttons, cards, badges, skeletons — reuse across views for consistent design.

---

## Persistence patterns

- **localStorage keys:** Stable, namespaced (e.g. `trip-visualiser/markdown`, `trip-visualiser/booking-state`).
- **Stored shape:** Serialise only what’s needed (string for markdown; object or JSON for checklist state).
- **Checklist:** Key by stable id (e.g. hash of when+item) so reordering or minor text changes don’t lose state.
- **Load order:** On startup, check localStorage first; if present, use it and skip bundled sample.
- **Share/export:** Encode state in URL (e.g. base64 markdown); no server; copy-to-clipboard with visual feedback (“Copied ✓”), fixed button width.

---

## Error handling patterns

- **Parse errors:** Friendly list with line numbers and/or section hints; no raw stack or “Parsed Summary” widget.
- **Per-section failure:** Try/catch or error boundary per section; show warning in that section; keep other views functional.
- **Geocoding/API failure:** Non-blocking warning; render what succeeded (e.g. markers for geocoded stops only).
- **Missing optional sections:** Don’t fail; show empty or “N/A”; optional warnings in dev.
- **No `alert()`** for user feedback; use in-page message or button state (e.g. “Copied ✓” for 3s).
- **Unit-test-like parsing:** Simple functions with sample input + expected output; log only in dev; no test runner required.

---

## Implementation order (minimal slice)

1. **Types + parser** — Define types from spec; implement parser against bundled sample; unit-test-like checks.
2. **Storage + load** — Read/write markdown and checklist; load order (localStorage vs sample).
3. **Shell** — Nav, tabs, New trip dialog (paste, upload, reset, visualise, error list), Share.
4. **One view first** — e.g. Itinerary table (simplest) or Timeline to validate data flow.
5. **Remaining views** — Map, Gallery, Booking, Drive Load.
6. **Integration** — External API (e.g. Unsplash) with env key, loading/error, credits.
7. **Polish** — Empty states, copy, skeleton loaders, error boundaries.

This order keeps a vertical slice (input → parse → one view) before expanding to all tabs and integrations.
