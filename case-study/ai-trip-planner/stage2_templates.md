# Stage 2 — Templates (normalized)

## Goal

Extract and normalize recurring planning patterns into modular prompt templates.

## Inputs become structured

```text
destination(s) + dates + travelers + budget + pace + max travel time + must-do/avoid
```

## Outputs become stable artifacts

- Trip overview (routing, bases, travel-time budget)
- Day plan (Start → End itinerary table)
- Accommodation search table
- Booking checklist (date/time window)
- Optional: budget + packing

## Key interaction pattern

**Minimal questions loop**:

```text
Ask 1–2 choices → update one artifact → ask next 1–2 choices
```

