# Trip overview template

Use this template when the user wants a high-level plan and routing/bases.

## Input

Fill in as much as possible; ask minimal follow-ups if required.

```yaml
trip:
  origin: ""
  destinations: [""] # list; can be a single destination
  date_range:
    start: "" # YYYY-MM-DD or empty
    end: ""   # YYYY-MM-DD or empty
  days: null # integer if dates unknown
travelers:
  adults: null
  children: [] # e.g. [9, 12]
budget:
  currency: "" # e.g. USD, EUR, JPY (optional)
  total: null  # number (optional)
style:
  pace: "" # slow | balanced | packed
  themes: [] # e.g. [food, outdoors, culture]
constraints:
  max_travel_time_per_leg_hours: null
  max_travel_time_per_day_hours: null
  must_do: []
  must_avoid: []
accommodation:
  types: [] # e.g. [hotel, apartment, camping]
  priorities: [] # e.g. [parking, quiet, walkable, easy_transit]
transport:
  preferred_modes: [] # e.g. [drive, train, fly, mix]
output:
  detail_level: "" # brief | medium
  include:
    - accommodation_search_table
    - travel_time_budget
    - next_questions
```

## Output (destination-agnostic)

### Inputs (normalized)

- Origin:
- Destinations:
- Dates / days:
- Travelers:
- Budget (optional):
- Pace/style:
- Hard constraints:

### Assumptions

- (List any assumptions you had to make because inputs were missing.)

### Transportation strategy (default + one alternative)

- **Default**:
  - Mode:
  - Why it fits constraints:
  - Key trade-offs:
- **Alternative**:
  - Mode:
  - When to choose it:

### Route & bases (macro plan)

Provide a compact plan that a user can sanity-check quickly.

- **Overall shape**: loop | open-jaw | hub-and-spoke
- **Stops (recommended)**:
  - Stop A — nights: N — why it’s chosen
  - Stop B — nights: N — why it’s chosen
  - (…)

### Travel-time budget

- Total travel-time estimate (rough):
- Max travel day(s):
- Legs that may need splitting (if any):

### Accommodation search table

| Date range (or Day #) | Location/base | Nights | Search areas / positioning | “Look for” checklist |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

### Key decision rules (keep it simple)

- If energy/pace is low → …
- If crowds/weather are bad → …

### Next small decision (ask 1–2 only)

Offer multiple-choice where possible.

1) …
2) …

