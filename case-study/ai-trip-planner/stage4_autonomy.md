# Stage 4 — Autonomy (plan only)

This stage is optional. The goal is to move from “templates + manual iteration” toward “automated workflows”.

## Autonomy vision

```text
Inputs → (clarifying questions) → overview → day plan → booking checklist → exports
```

## Building blocks

- **Structured inputs**: single YAML/JSON block as the source of truth
- **Deterministic artifacts**: overview/day-plan/checklist generated from that input
- **Revision engine**: apply deltas (skip/add stop, shift nights) without full rewrite
- **Export targets** (optional):
  - Notion doc
  - Google Maps pins list
  - calendar-ready day plan

## Guardrails

- Privacy-safe handling of user-provided bookings and addresses
- Constraint validation (max travel time per leg/day, pacing)
- “Ask-before-assuming” rule for missing inputs

