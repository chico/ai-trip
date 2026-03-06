# Examples (copy/paste inputs)

## Example 1 — “Plan a 7-day trip to Japan in October for 2 adults”

Use `trip_overview.md` first:

```yaml
trip:
  origin: "Japan (arrive/depart via Tokyo)"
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

Then, after you accept the macro plan, use `day_plan.md`.

## Example 2 — “Plan a 3-day solo trip to Lisbon under €800”

```yaml
trip:
  origin: "Lisbon"
  destinations: ["Lisbon"]
  date_range:
    start: ""
    end: ""
  days: 3
travelers:
  adults: 1
  children: []
budget:
  currency: "EUR"
  total: 800
style:
  pace: "slow"
  themes: ["food", "culture"]
constraints:
  max_travel_time_per_leg_hours: 1
  max_travel_time_per_day_hours: 2
  must_do: []
  must_avoid: []
accommodation:
  types: ["apartment", "hotel"]
  priorities: ["walkable", "easy_transit"]
transport:
  preferred_modes: ["public_transit", "walk"]
output:
  detail_level: "brief"
  include:
    - accommodation_search_table
    - travel_time_budget
    - next_questions
```

