# Add integration — external API / service

Use this template when the user wants to add one external integration (e.g. image API, geocoding) to an existing app with env-based auth and graceful failure.

---

## Instruction

Add **{{SERVICE_NAME}}** integration to **{{APP_OR_CONTEXT}}**.

**Purpose:** {{PURPOSE}}

**API / auth:** {{API_AUTH}}  
*(e.g. “Client-ID header from env UNSPLASH_ACCESS_KEY”; never hardcode the key.)*

**Caching:** {{CACHING_RULE}}  
*(e.g. “No persistent caching; fetch on demand and keep in component state.”)*

**Where it plugs in:** {{WHERE_IT_PLUGS_IN}}  
*(e.g. “Extend TripStop with coverImage and gallery; use in Trip map tooltip and Gallery tab.”)*

**Credits / attribution:** {{CREDITS}}  
*(e.g. “Store photographer name and link; display in tooltip and lightbox.”)*

**Fallback:** {{FALLBACK}}  
*(e.g. “Skeleton while loading; gray placeholder on error or missing key; app remains usable without the service.”)*

---

## Rules

- API key must come from an environment variable; document the variable name.
- No persistent caching of API responses unless the user explicitly allows.
- Handle loading and error states; the app must remain usable if the service fails or the key is missing.
- Store and display credits as required by the service terms.

---

## Output

- New or extended types (e.g. coverImage, gallery array).
- Helper function (e.g. fetchX(query, count)) and where it’s called.
- Wiring in the specified views with loading/error UI.
- Credits displayed as specified.
