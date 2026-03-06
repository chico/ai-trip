# Day plan template (dated Start → End)

Use this template when the user wants a concrete, dated plan.

## Inputs

- Use the output from `trip_overview.md` as the source-of-truth for stops and nights.
- If dates are unknown, use Day 1..N instead of calendar dates.
- Keep each day realistic and within the max travel time constraints.

```yaml
plan:
  start_date: "" # optional YYYY-MM-DD
  days: null
  bases:
    - name: ""
      nights: null
constraints:
  max_travel_time_per_leg_hours: null
  max_travel_time_per_day_hours: null
output:
  include_booking_checklist: true
  include_options: true
```

## Output

### Itinerary table (source of truth)

| Date / Day | Start → End | Plan (short) | Key stops (optional) | Pre-book? |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

### Day-by-day details (light by default)

For each day:

- **Default plan (low stress)**: 3–6 bullets
- **Upgrade option (if energy/weather align)**: 1–3 bullets
- **Flex decision**: a single A/B choice with a rule of thumb

### Booking checklist (chronological)

| Date / Day | Item | Suggested time window | How far ahead | Notes |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

### Next small decision (ask 1–2 only)

1) …
2) …

