# Budget template (currency-agnostic)

Use this template when the user wants a rough budget plan and trade-offs.

## Input

```yaml
trip:
  days: null
  travelers:
    adults: null
    children: []
budget:
  currency: "" # optional
  total: null  # optional
  per_day: null # optional
preferences:
  accommodation_level: "" # budget | mid | comfortable
  paid_activities_level: "" # low | medium | high
transport_mode: "" # drive | train | fly | mix
```

## Output

### Assumptions

- (e.g., “currency not provided, using ‘local currency’ labels”)

### Budget breakdown (rough ranges)

| Category | Per day | Total | Notes |
| --- | --- | --- | --- |
| Lodging |  |  |  |
| Food |  |  |  |
| Local transport |  |  |  |
| Intercity transport |  |  |  |
| Activities |  |  |  |
| Buffer |  |  |  |

### Trade-offs (2–3)

- If you want to reduce cost: …
- If you want higher comfort: …

### Next small decision (ask 1–2 only)

1) Pick accommodation level: budget / mid / comfortable
2) Pick activity spend: low / medium / high

