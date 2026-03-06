# Example: Trip Visualiser — add Unsplash (add_integration)

This is a filled-in example of the **add_integration** template: adding the Unsplash API as a follow-up (or as a reference for how the integration block in the main build should behave).

---

Add **Unsplash** integration to **Trip Visualiser**.

**Purpose:** Provide cover image and gallery images per stop for the Trip map tooltip and the Gallery tab.

**API / auth:** Use the Unsplash Search API (`https://api.unsplash.com/search/photos?query=...&per_page=...`). Send the access key in the `Authorization` header as `Client-ID <key>`. The key must come from an environment variable (e.g. `UNSPLASH_ACCESS_KEY` or `import.meta.env.VITE_UNSPLASH_ACCESS_KEY` for Vite). Never hardcode the key.

**Caching:** No persistent caching of Unsplash responses. Fetch on demand and keep results in component state only.

**Where it plugs in:** Extend the TripStop type with `unsplashQuery` (string), `coverImage?` (url, creditName, creditUrl, photoUrl), and `gallery?` (array of same shape). Use in the Trip tab map tooltip (one cover thumbnail per stop) and in the Gallery tab (6 images per stop). For each stop, fetch 7 images once on mount and split: 1 cover + 6 gallery.

**Credits / attribution:** Store photographer name and links (creditName, creditUrl, photoUrl) for each image. Display them unobtrusively in the map tooltip, gallery grid, and lightbox.

**Fallback:** Show a skeleton while loading and a neutral (e.g. gray gradient) placeholder on failure or missing API key. The app must remain fully usable without Unsplash; no blocking errors.

---

## Rules

- API key from env only.
- No persistent cache.
- Loading and error states; app usable without the service.
- Credits displayed as specified.
