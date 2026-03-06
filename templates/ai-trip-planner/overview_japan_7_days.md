# Example — Trip overview (Japan, 7 days)

This is an example of how to *fill the inputs* for `templates/trip_overview.md`.

## Filled input

```yaml
trip:
  origin: "Tokyo (arrive/depart)"
  destinations: ["Tokyo", "Kyoto"]
  date_range:
    start: ""
    end: ""
  days: 7
travelers:
  adults: 2
  children: []
budget:
  currency: "JPY"
  total: null
style:
  pace: "balanced"
  themes: ["food", "culture"]
constraints:
  max_travel_time_per_leg_hours: 3
  max_travel_time_per_day_hours: 4
  must_do: []
  must_avoid: []
accommodation:
  types: ["hotel"]
  priorities: ["easy_transit", "quiet"]
transport:
  preferred_modes: ["train"]
output:
  detail_level: "brief"
  include:
    - accommodation_search_table
    - travel_time_budget
    - next_questions
```

## Expected output shape (skeleton)

- Inputs (normalized)
- Assumptions
- Transportation strategy (default + alternative)
- Route & bases (stops + nights)
- Travel-time budget
- Accommodation search table
- Next small decision (1–2 questions)

