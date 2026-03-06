# Interaction patterns (how the dialogue stays productive)

## Minimal-questions loop

- Ask only the next 1–2 decisions that unblock planning.
- Prefer multiple-choice answers over open-ended essays.
- After each answer, update a single section of the plan (not the whole plan).

## Constraint-first revisions

Common revision triggers:

- Skip a stop
- Add a stop
- Change dates / return day
- Change number of nights per location
- Change max travel time per day

Planner behavior:

- Reuse the existing itinerary structure.
- Recompute only impacted legs and totals.
- Surface what changed (implicitly via updated table/summary).

## Compare, then recommend

When user is unsure, provide:

- 2–3 options
- a clear “best fit” recommendation
- a rule of thumb based on the user’s stated constraints (energy, pace, kids, etc.)

## Flexibility by design

- Intentionally keep 1–2 “flex blocks” per trip section:
  - decide based on weather, queues, and energy
- Pair with a backup plan so decisions aren’t stressful.

## Error-catching & correction

- Users may catch inconsistencies (e.g., wrong day assignment).
- Planner should:
  - acknowledge correction
  - update the affected output artifact
  - keep the rest stable

## Progressive output artifacts

Outputs can “graduate”:

- Brief itinerary → dated itinerary table → booking checklist → logistics cheatsheets

…without changing the underlying plan unless constraints change.

