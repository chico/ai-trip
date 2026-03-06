# Example inputs — Trip Visualiser

Copy-paste examples for the three workflows: initial build, patch, add integration.

---

## Example 1 — Build (build_app)

Build a responsive web app called "Trip Visualiser" that turns a Markdown trip plan into structured data and multiple visual views (trip map, timeline, itinerary table, gallery, booking checklist, drive load).

### Tech & constraints

- React + TypeScript + Tailwind CSS (no backend).
- Implement a lightweight local Markdown parser in TypeScript (no obscure parsing libs). You may use: react-leaflet + leaflet for maps.
- On first load, auto-load a bundled static sample Markdown (provided as a local string/file in the codebase).
- Persist the last user-loaded Markdown in localStorage; if present, it overrides the bundled sample on load.
- Persist booking checklist completion state in localStorage.
- Do not add caching beyond what's necessary for UX (no localStorage caching of Unsplash responses).
- Include "unit-test-like" inline parsing tests (simple functions with sample inputs/expected outputs; log only in dev).
- Do not invent trip content. Only visualise what is present in the Markdown, except for the bundled sample trip used by default.

### Branding & design (must follow)

- Visual identity: modern road-trip planner; calm, clean, fast.
- Palette: Background #FAFAF7, Primary #0F766E, Accent #F59E0B, Neutrals slate/gray.
- Typography: system font stack; clear hierarchy. Components: rounded-2xl cards, subtle shadows, thin borders, generous spacing. Mobile-first; top nav + tabbed content.

### Core UX

- Top nav: left = app name; center = tabs (Trip, Gallery, Timeline, Itinerary, Booking, Drive Load); right = "New trip", "Share".
- New trip dialog: textarea, Upload Trip, Reset to Sample, Visualise Trip; parsing feedback = errors/warnings list only (no "Parsed Summary" widget). On Visualise: parse, persist, close, switch to Trip tab.
- Share: copy URL with base64 markdown; show "Copied ✓" in green for 3s (fixed button width); no alert().

### Data model

TripMeta; ItineraryDay[] (source of truth: Itinerary table); DayDetails[]; BookingItems[]; AccommodationBases[]; TripStop[] (order, name, dateRange, lat?, lng?, unsplashQuery, coverImage?, gallery?).

### Parsing

Markdown headings and pipe-separated tables; itinerary table = source of truth; stops = unique bases from itinerary; optional sections OK; section-level error boundaries; mild heading aliasing.

### Tabs

Trip (map, markers, polyline, tooltip with cover + day info); Timeline (by date, drive days); Itinerary (sortable table); Gallery (6 images per stop, lightbox); Booking (checklist, persist by stable id); Drive Load (bar chart from plan text).

### Unsplash

fetchUnsplashPhotos; env key; no persistent cache; 7 images per stop → 1 cover + 6 gallery; credits in tooltip/gallery/lightbox; graceful failure.

### Bundled sample

Trip meta, Itinerary table, Booking checklist, Accommodation recap, Day-by-day (optional). Route: Grenoble → Turin → Riva del Garda → Verona → Aosta → Grenoble. No extra content.

### Non-goals

Do not invent content. Do not add Parsed Summary. Do not add libraries not listed. Do not redesign UX beyond this spec.

---

## Example 2 — Patch (patch_change)

In **Trip Visualiser**, make the following change.

**Scope (change only these parts):** New trip dialog and Share button behaviour.

**New behaviour:**
- New trip dialog: parsing feedback is only a list of errors and warnings with line numbers / section hints. Do not show any "Parsed Summary" widget.
- Share button: on click, copy URL (base64 markdown) to clipboard; show "Copied ✓" in green for 3 seconds then revert; button width constant; no alert().

**Reuse (optional):** Reuse existing dialog layout and Share URL generation; only change feedback UI and Share button label/feedback.

**Do not change (optional):** Data model, localStorage keys, tab order, or other views.

---

## Example 3 — Add integration (add_integration)

Add **Unsplash** integration to **Trip Visualiser**.

**Purpose:** Cover image and gallery images per stop for Trip map tooltip and Gallery tab.

**API / auth:** Unsplash Search API; Authorization: Client-ID &lt;key&gt;; key from env (e.g. UNSPLASH_ACCESS_KEY or import.meta.env for Vite). Never hardcode.

**Caching:** No persistent caching; fetch on demand; keep in component state.

**Where it plugs in:** Extend TripStop with unsplashQuery, coverImage?, gallery?. Map tooltip: one cover per stop. Gallery tab: 6 images per stop. Fetch 7 per stop on mount → 1 cover + 6 gallery.

**Credits:** Store and display photographer name and links in tooltip, gallery, lightbox.

**Fallback:** Skeleton while loading; gray placeholder on error or missing key; app fully usable without Unsplash.
