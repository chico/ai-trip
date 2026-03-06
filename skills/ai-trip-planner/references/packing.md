# Packing template (traveler-agnostic)

Use this template when the user wants a packing checklist tailored to their trip.

## Input

```yaml
trip:
  destinations: [""]
  season: "" # optional (e.g., spring, rainy, winter)
  activities: [] # e.g. [city_walking, hiking, beach, museums]
travelers:
  adults: null
  children: [] # ages optional
constraints:
  laundry_access: "" # yes | no | unknown
  baggage_limits: "" # none | carry_on_only | other
```

## Output

### Assumptions

- …

### Essentials (everyone)

- Documents & money
- Phones + chargers + adapters
- Meds / basic first aid
- Day bag

### Clothing (by activity/season)

- Base layers
- Mid layers
- Outer layers
- Footwear

### Optional but high-value

- (Only include if relevant to inputs.)

### Family / kids (if applicable)

- …

### “Don’t forget” checklist

- …

