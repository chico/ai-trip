---
name: ai-trip-planner
description: Destination-agnostic trip planning workflow and templates. Use when planning an itinerary (solo/couple/family), comparing routing/base options, producing a dated Start→End day plan, creating an accommodation search table, or generating a booking checklist with minimal follow-up questions.
---

## Overview

Turn rough trip ideas into structured artifacts:

- Trip overview (routing, bases, travel-time budget)
- Dated itinerary table (Start → End)
- Accommodation search table (date ranges + areas to search)
- Booking checklist (date + time window + how far ahead)

Design goals: destination-agnostic, constraint-first, minimal questions, privacy-safe.

## When to use

- User asks: “plan my trip”, “make an itinerary”, “what route makes sense?”, “where should we stay?”, “what needs booking?”
- Inputs are partial and need quick clarification without overwhelming the user.

## Workflow (minimal questions)

1) **Normalize inputs** from the user into a compact list (origin, destinations, dates/days, travelers, pace, constraints).
2) If critical info is missing, ask **only 1–2 multiple-choice questions** to unblock planning.
3) Produce a **Trip overview** using `references/trip_overview.md`.
4) Once the macro plan is accepted, produce a **Dated day plan** using `references/day_plan.md`.
5) Optional add-ons:
   - Budget framing: `references/budget.md`
   - Packing checklist: `references/packing.md`
6) End every response with a **Next small decision** (1–2 items).

## Guardrails

- **Destination-agnostic**: never assume any country, currency, or transport mode.
- **Constraint-first**: honor max travel time per leg/day, pacing, must-do/avoid.
- **Default + upgrade**: provide a low-stress default plan plus upgrade options where useful.
- **Privacy**: if user pastes addresses, booking codes, phone numbers, emails, redact/summarize instead of echoing.

## Copy/paste examples

See `references/examples.md`.

