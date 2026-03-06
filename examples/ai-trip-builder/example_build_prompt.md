Build a responsive web app called “Trip Visualiser” that turns a Markdown trip plan into structured data and multiple visual views (trip map, timeline, itinerary table, gallery, booking checklist, drive load).

Tech & constraints

- React + TypeScript + Tailwind CSS (no backend).
- Implement a lightweight local Markdown parser in TypeScript (no obscure parsing libs). You may use:
  - react-leaflet + leaflet for maps
- On first load, auto-load a bundled static sample Markdown (provided as a local string/file in the codebase).
- Persist the last user-loaded Markdown in localStorage; if present, it overrides the bundled sample on load.
- Persist booking checklist completion state in localStorage.
- Do not add caching beyond what’s necessary for UX (no localStorage caching of Unsplash responses).
- Include “unit-test-like” inline parsing tests (simple functions with sample inputs/expected outputs; log only in dev).
- Do not invent trip content. Only visualise what is present in the Markdown, except for the bundled sample trip used by default.

Branding & design style (must follow)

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

Core UX & app structure

1. Top navigation bar

- Left: app name “Trip Visualiser”.
- Center: tabs in this order: Trip, Gallery, Timeline, Itinerary, Booking, Drive Load.
  - “Trip” is default.
- Right: two icon buttons:
  - “New trip”
  - “Share”

2. New trip dialog

- Opened via “New trip” icon in the top nav.
- Title row: suitable icon + “New trip”.
- Large textarea to paste Markdown.
- Button row:
  - “Upload Trip” (file upload .md; read as text)
  - Secondary action: “Reset to Sample” (restores bundled sample markdown into textarea)
  - Primary CTA: “Visualise Trip”
- Parsing feedback:
  - Friendly errors and warnings list with line numbers / section hints.
  - Do NOT show a “Parsed Summary” widget.
- On “Visualise Trip”:
  - Parse and render results.
  - Persist markdown to localStorage.
  - Close dialog and switch to Trip tab.

3. Share

- Share button copies a URL that encodes the current markdown in the URL using base64.
- The Share button must show “Copied ✓” in green for 3 seconds then revert (button width must remain constant to avoid layout shift).
- No alert().

Data model (derive from markdown)
Implement TypeScript types:

- TripMeta: title, origin, route, dateRangeStart, dateRangeEnd, totalDays, travelers (adults, kids + ages), pace
- ItineraryDay[] from “Itinerary table (source of truth)”:
  - date (string), start, end, planShort, keyStops[], prebook (string|boolean), optional driveEstimateText (string)
- DayDetails[] from “Day-by-day details” sections:
  - dateLabel, defaultText, upgradeText, flexText
- BookingItems[] from “Booking checklist (chronological)” table:
  - when, item, window, leadTime, notes
- AccommodationBases[] from “Accommodation search table (recap)”:
  - dateRange, base, nights, areas[], lookFor[]
- TripStop[] (map + gallery):
  - order (1..n), name, dateRange (string)
  - lat?: number, lng?: number
  - unsplashQuery: string
  - coverImage?: { url, creditName, creditUrl, photoUrl }
  - gallery?: Array<{ url, creditName, creditUrl, photoUrl }>

Parsing requirements

- Parse Markdown headings (##, ###) and pipe-separated tables.
- Parser must work based on the bundled sample markdown structure (use it as the reference format).
- “Itinerary table” is the source of truth for itinerary days.
- Stops are UNIQUE BASES (derive from the itinerary: unique bases in travel order; ignore intermediate keyStops for stop identity).
- Optional sections can be missing; app still works.
- If a section fails, show warnings but keep other views functional.
- Use section-level error boundaries so one broken section doesn’t break the whole app.
- Provide mild heading aliasing (case-insensitive, trims punctuation) but don’t overcomplicate.

Tabs / views

A) Trip tab (interactive map)

- Build a component TripStopsMap using react-leaflet + leaflet with OpenStreetMap tiles.
- Stop derivation:
  - Build ordered unique bases from itinerary days (primarily from start/end).
  - Treat a base as the canonical “stop”. Keep order of first appearance.
- Coordinates:
  - For the bundled sample trip, hardcode approximate coordinates for:
    Grenoble → Turin → Riva del Garda → Verona → Aosta → Grenoble
  - For user trips, attempt client-side geocoding using Nominatim (OpenStreetMap) with rate limiting + graceful failure:
    - If some stops can’t be geocoded, show a non-blocking warning and render remaining markers.
- Map rendering:
  - Render numbered circular markers for each stop (1,2,3...).
  - On hover: show a tooltip with:
    - Cover image thumbnail at top (Unsplash; skeleton while loading; gray gradient placeholder on failure)
    - Stop name + dateRange
    - Compact relevant day-to-day info for that base (reuse visual language of Timeline day cards where sensible).
  - Draw a subtle polyline connecting stops in ascending order.
  - Visually close the loop by connecting last stop back to first stop.
  - Fit bounds to all stops on load.

B) Timeline tab

- Horizontal timeline grouped by date.
- Each day card shows Start→End, planShort, keyStops chips, and prebook badge.
- Mark “drive days” when Start != End.

C) Itinerary tab

- Render itinerary as a sortable table (default sort by date).
- Include optional drive duration estimate column if present; otherwise blank.

D) Gallery tab (browse images by stop)

- For each stop in order:
  - Section header: stop name + dateRange
  - Responsive grid of 6 images
  - Clicking an image opens a minimal lightbox/modal (full-size image + close)
- If Unsplash fails or key missing, show neutral placeholders.

E) Booking tab

- Render booking items as checklist with checkboxes.
- Group by the “When” column text into sections (Before trip, Optional, etc.).
- Persist checkbox states in localStorage keyed by a stable identifier (e.g., hash of when+item).

F) Drive Load tab

- Simple bar chart of drive intensity:
  - Extract durations from plan text patterns like (~2h 15), 2h15, 2:15, 135 min, etc.
  - If none: mark as “unknown”
- Show total known drive hours sum.

Unsplash integration (cover + gallery)

- Extend TripStop with unsplashQuery derived from stop name:
  - The sample trip must set explicit good queries for each stop.
- Create helper fetchUnsplashPhotos(query, count):
  - Calls: https://api.unsplash.com/search/photos?query=...&per_page=...
  - Uses Authorization header: Client-ID <key>
- The access key must come from an env variable, e.g. process.env.UNSPLASH_ACCESS_KEY (or import.meta.env equivalent if using Vite); implement whichever is appropriate for the chosen setup.
- No persistent caching of Unsplash responses; just fetch on demand and keep in component state.
- On mount (Trip/Gallery usage), for each stop fetch 7 images once and split: 1 cover + 6 gallery.
- Handle loading/error states gracefully and keep the app usable without Unsplash.
- Include required credits:
  - store photographer name and links; display unobtrusively in tooltip/gallery/lightbox.

Bundled sample markdown (must include)

- Bundle a small sample Markdown as a static string/file in the codebase and auto-load it on app startup (unless localStorage has user markdown).
- The sample must conform to the parser and include:
  - Trip meta section
  - Itinerary table (source of truth)
  - Booking checklist table
  - Accommodation recap table (optional but preferred)
  - Day-by-day details (optional)
- The sample trip route must be:
  Grenoble → Turin → Lake Garda (Riva del Garda) → Verona → Aosta → Grenoble
- Do not add extra trip content beyond what’s needed for a realistic demo.

Polish

- Clean, fast UI; good empty states.
- Friendly parse errors with line hints.
- Strong TypeScript typing and modular code structure:
  - parser module
  - storage helpers
  - Unsplash client
  - map component
  - tab views
