# Failure modes (where prompts drift or break)

## Hardcoding the reference destination

- Overfitting to Italy-specific assumptions (driving-only, certain cities, seasonal specifics).
- Templates must be destination-agnostic and not encode country-specific norms.

## Ignoring max travel time constraints

- Plans that look good on paper but violate “max hours per leg/day”.
- Missing an explicit travel-time summary makes this easy to miss.

## Overplanning / too much detail too early

- Producing a full day-by-day plan before confirming:
  - trip length
  - must-dos / must-avoids
  - transport mode
  - pacing preference

## Underplanning (not actionable)

- Output that lacks dates, start/end locations, or nights per stop.
- Missing “where to stay” guidance when user asks for booking-ready info.

## Unbounded option dumping

- Too many alternatives without a recommendation.
- No decision rule, forcing the user to do the synthesis.

## Calendar mistakes & consistency errors

- Assigning activities to the wrong day.
- Not re-aligning dates when the return day changes.
- Fix: keep a single source-of-truth itinerary table and update it incrementally.

## Missing logistics warnings

- Not flagging common constraints that can break the plan:
  - restricted driving zones
  - parking constraints
  - holiday closures / peak crowds

(Templates should ask whether such constraints exist, not assume specific local rules.)

## Privacy leaks (copying sensitive user data)

- Repeating booking emails, confirmation codes, addresses, or phone numbers in outputs.
- Fix: treat pasted details as sensitive; summarize and redact by default.

