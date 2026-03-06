# Example: Trip Visualiser — initial build (build_app)

This is a filled-in example of the **build_app** template. It corresponds to the reference prompt in `__docs/ai-trip/examples/ai-trip-builder/example_build_prompt.md`.

---

Build a responsive web app called “Trip Visualiser” that turns a Markdown trip plan into structured data and multiple visual views (trip map, timeline, itinerary table, gallery, booking checklist, drive load).

## Tech & constraints

- React + TypeScript + Tailwind CSS (no backend).
- Implement a lightweight local Markdown parser in TypeScript (no obscure parsing libs). You may use:
  - react-leaflet + leaflet for maps
- On first load, auto-load a bundled static sample Markdown (provided as a local string/file in the codebase).
- Persist the last user-loaded Markdown in localStorage; if present, it overrides the bundled sample on load.
- Persist booking checklist completion state in localStorage.
- Do not add caching beyond what’s necessary for UX (no localStorage caching of Unsplash responses).
- Include “unit-test-like” inline parsing tests (simple functions with sample inputs/expected outputs; log only in dev).
- Do not invent trip content. Only visualise what is present in the Markdown, except for the bundled sample trip used by default.

## Branding & design style (must follow)

- Visual identity: modern road-trip planner; calm, clean, fast.
- Palette:
  - Background: warm off-white (#FAFAF7)
  - Primary: deep teal (#0F766E) for primary actions/active tab
  - Accent: amber (#F59E0B) for highlights/badges
  - Neutrals: slate/gray for text and borders
- Typography: system font stack; clear hierarchy (xl headings, base body).
- Components: rounded-2xl cards, subtle shadows, thin borders, generous spacing.
- Micro-interactions: small transitions on hover; skeleton loaders for images; minimal motion.
- Layout: mobile-first. Top nav + tabbed content. Full-width stacked cards on mobile; multi-column where appropriate on desktop.

## Core UX & app structure

1. **Top navigation bar**
   - Left: app name “Trip Visualiser”.
   - Center: tabs in this order: Trip, Gallery, Timeline, Itinerary, Booking, Drive Load. “Trip” is default.
   - Right: two icon buttons: “New trip”, “Share”.

2. **New trip dialog**
   - Opened via “New trip” icon in the top nav.
   - Title row: suitable icon + “New trip”.
   - Large textarea to paste Markdown.
   - Button row: “Upload Trip” (file upload .md), “Reset to Sample”, primary CTA “Visualise Trip”.
   - Parsing feedback: friendly errors and warnings list with line numbers / section hints. Do NOT show a “Parsed Summary” widget.
   - On “Visualise Trip”: parse and render, persist markdown to localStorage, close dialog and switch to Trip tab.

3. **Share**
   - Share button copies a URL that encodes the current markdown in the URL using base64.
   - The Share button must show “Copied ✓” in green for 3 seconds then revert (button width must remain constant to avoid layout shift). No alert().

## Data model (derive from markdown)

Implement TypeScript types:

- TripMeta: title, origin, route, dateRangeStart, dateRangeEnd, totalDays, travelers (adults, kids + ages), pace
- ItineraryDay[] from “Itinerary table (source of truth)”: date, start, end, planShort, keyStops[], prebook (string|boolean), optional driveEstimateText
- DayDetails[] from “Day-by-day details”: dateLabel, defaultText, upgradeText, flexText
- BookingItems[] from “Booking checklist (chronological)”: when, item, window, leadTime, notes
- AccommodationBases[] from “Accommodation search table (recap)”: dateRange, base, nights, areas[], lookFor[]
- TripStop[] (map + gallery): order, name, dateRange; lat?, lng?; unsplashQuery; coverImage?; gallery?

## Parsing requirements

- Parse Markdown headings (##, ###) and pipe-separated tables.
- Parser must work based on the bundled sample markdown structure (use it as the reference format).
- “Itinerary table” is the source of truth for itinerary days.
- Stops are UNIQUE BASES (derive from the itinerary: unique bases in travel order; ignore intermediate keyStops for stop identity).
- Optional sections can be missing; app still works.
- If a section fails, show warnings but keep other views functional.
- Use section-level error boundaries so one broken section doesn’t break the whole app.
- Mild heading aliasing (case-insensitive, trims punctuation); don’t overcomplicate.

## Tabs / views

- **Trip:** TripStopsMap (react-leaflet), numbered markers, polyline, tooltip with cover image and day info; hardcoded coords for sample route; user trips: Nominatim geocoding with rate limit and graceful failure.
- **Timeline:** Horizontal timeline by date; day cards with Start→End, planShort, keyStops chips, prebook badge; mark drive days when Start != End.
- **Itinerary:** Sortable table (default sort by date); optional drive estimate column.
- **Gallery:** Per-stop sections, grid of 6 images, lightbox on click; placeholders if Unsplash fails.
- **Booking:** Checklist with checkboxes, grouped by “When”; persist state in localStorage keyed by stable id (e.g. hash of when+item).
- **Drive Load:** Bar chart of drive intensity from plan text patterns; total known drive hours; “unknown” if none.

## Unsplash integration (cover + gallery)

- Extend TripStop with unsplashQuery; sample trip sets explicit queries per stop.
- Helper fetchUnsplashPhotos(query, count); Authorization: Client-ID from env (e.g. UNSPLASH_ACCESS_KEY or import.meta.env for Vite).
- No persistent caching; fetch on demand, keep in component state.
- On mount (Trip/Gallery), for each stop fetch 7 images once; split 1 cover + 6 gallery.
- Loading/error graceful; app usable without Unsplash.
- Store and display photographer name and links in tooltip/gallery/lightbox.

## Bundled sample markdown

- Bundle a small sample as static string/file; auto-load on startup unless localStorage has user markdown.
- Sample must include: Trip meta, Itinerary table, Booking checklist, Accommodation recap (optional), Day-by-day details (optional).
- Sample route: Grenoble → Turin → Lake Garda (Riva del Garda) → Verona → Aosta → Grenoble.
- Do not add extra trip content beyond what’s needed for a realistic demo.

## Polish

- Clean, fast UI; good empty states.
- Friendly parse errors with line hints.
- Strong TypeScript typing and modular code: parser module, storage helpers, Unsplash client, map component, tab views.
