# Example — Trip overview (Lisbon, 3 days, under €800)

This example intentionally includes a currency symbol because real users do. The template remains currency-agnostic.

## Filled input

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

## Expected output shape (skeleton)

- Inputs (normalized)
- Assumptions
- Transportation strategy (default + alternative)
- Route & bases (single-base + day options)
- Accommodation search table
- Next small decision (1–2 questions)

