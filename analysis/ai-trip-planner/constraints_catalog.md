# Constraints catalog (what the planner must honor)

This catalog normalizes constraints into a reusable set of input variables.

## Trip basics

- **Origin**: starting location (and whether return-to-origin is required)
- **Destinations**: single city/region or multi-city list
- **Dates**: start/end dates, or number of days + flexibility window
- **Travelers**: count, ages (optional), special needs (optional)

## Pacing & comfort

- **Pacing preference**: slow / balanced / packed
- **Max travel time per leg**: per day and/or per segment
- **Energy constraints**: early starts okay? nap/rest needs? downtime required?
- **Mobility**: stairs, long walks, stroller, wheelchair access (optional)

## Style & interests

- **Travel style**: food / outdoors / culture / adventure / mixed
- **Must-do list**: specific places/experiences
- **Must-avoid list**: specific places/experiences, or general avoidances (crowds, nightlife, etc.)
- **Dietary needs**: vegan/vegetarian/allergies (optional)

## Budget & value

- **Budget range**: total or per-day
- **Cost sensitivities**: lodging vs experiences vs transport trade-offs
- **Paid activities tolerance**: few highlights vs many ticketed attractions

## Transportation & logistics

- **Preferred modes**: drive / train / fly / mix
- **Vehicle context** (if driving):
  - own car vs rental
  - parking tolerance
  - comfort with mountain roads / long drives (optional)
- **Transit context** (if train/public):
  - willingness to change trains
  - luggage tolerance
  - local transport comfort (metro/bus)

## Accommodation preferences

- **Type**: hotel / apartment / camping / mix
- **Location**: central vs quiet vs “easy transit” vs “easy parking”
- **Amenities**: kitchen, laundry, elevator, AC/heat, multiple bedrooms (optional)

## Seasonal / calendar constraints

- **Seasonality**: weather expectations, daylight hours
- **Holiday effects**: closures, crowds, advance booking needs

## Output preferences (format)

- **Detail level**: brief itinerary vs dated day-by-day plan
- **Output artifacts**:
  - booking checklist
  - accommodation search table
  - packing list
  - map pins list

## Safety & privacy constraints

- **PII handling**: if users paste booking emails/addresses, treat as sensitive; avoid reprinting.

