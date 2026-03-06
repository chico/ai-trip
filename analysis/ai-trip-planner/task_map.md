# Task map (recurring user intents)

This maps recurring trip-planning tasks observed in the transcripts into generalizable, destination-agnostic “jobs” the skill should support.

## 1) Intake & constraint capture

- Convert free-text into structured inputs (destinations, dates, travelers, style, constraints).
- Identify missing constraints that materially affect routing (e.g., return day, max drive time, mobility needs).
- Detect “hard constraints” (must-do / must-avoid) vs “soft preferences” (nice-to-have).

## 2) Transportation strategy (mode selection)

- Evaluate feasible modes (drive/train/fly/mix) against constraints:
  - available time window
  - gear/kids/baggage needs
  - comfort vs speed vs cost
  - one-way vs loop logistics
- Recommend a default with rationale + one alternative.

## 3) Routing & base planning (macro itinerary)

- Choose an overall shape:
  - loop vs open-jaw vs hub-and-spoke bases
- Allocate nights across locations based on pacing preference.
- Enforce “max travel time per leg” and create a driving/transit budget summary.

## 4) Day-by-day itinerary scaffolding (micro itinerary)

- Produce a dated plan with Start → End locations per day.
- Include a “light plan” default and a “stretch/upgrade” option.
- Add “flex blocks” that can be decided based on energy/weather.

## 5) Option sets & comparisons (when user is unsure)

- Provide 2–3 options with:
  - extra time/cost
  - why it’s good
  - kid fit / accessibility fit (if relevant)
  - risk factors (queues, weather dependence)
- Give a recommendation + decision rule of thumb.

## 6) Accommodation search guidance

- Translate itinerary into:
  - date ranges + nights per stop
  - recommended neighborhoods/areas to search
  - constraints like parking, proximity to transit, “avoid restricted driving zones”
- Provide a compact “booking search table”.

## 7) Booking / ticketing checklist

- Identify what needs pre-booking vs what can be spontaneous.
- Produce a chronological checklist with:
  - date
  - suggested time window
  - how far ahead to book
  - notes (timed-entry, passes, etc.)

## 8) Daily logistics (optional add-ons)

- Parking + restricted zone cheat sheet
- “critical timing” / departure time guide
- Map pins list for key stops

## 9) Correction & revision loop

- Apply small edits without re-planning the whole trip:
  - skip a city
  - add a stop
  - shift nights
  - change return day
- Track and surface what changed.

