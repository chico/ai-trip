# Source index

This repo’s `examples/chatgpt/` folder contains reference transcripts used as pattern-training data. They are *not* meant to be copied verbatim into templates or skills.

## Sources

### S1 — Road trip itinerary (iterative constraints)

- **File**: `examples/chatgpt/Trip planning - Italy Road Trip Itinerary (2026-02-23).md`
- **What it contains**:
  - Quick itinerary skeleton (week-by-week then day-by-day)
  - Iterative edits to constraints (e.g. “skip X”, “add Y”, dates change, return day change)
  - “Total driving” budget and max-drive-day constraints
  - “Where to stay” guidance + booking/search table
  - Transportation mode discussion (drive vs train vs fly)
- **Patterns to extract**:
  - Output structure for a brief itinerary, then a more concrete dated plan
  - Constraint-driven revisions without restarting from scratch
  - “Option set” answers (2–3 alternatives) when user is unsure

### S2 — Day-by-day master plan (minimal-questions style)

- **File**: `examples/chatgpt/Trip planning - Day by day Italy Family Trip Summary (2026-02-23).md`
- **What it contains**:
  - Very detailed daily planning with “minimal questions” interaction loop
  - Reusable comparison tables (A vs B) and “default plan vs upgrade plan”
  - A master itinerary table in **Start → End** format
  - “Pre-book checklist” organized by date/time window
  - A correction loop where the user catches a date mismatch and the plan is updated
- **Patterns to extract**:
  - “Just answer 1 or 2” micro-decision sequencing
  - Flexibility design (built-in fallback plans; energy/weather dependent decisions)
  - Booking checklist format and “what needs booking vs not”

## Redaction / privacy notes

The transcripts may include personally identifying information (PII) such as addresses, links, booking references, phone numbers, and confirmation codes.

Extraction artifacts, templates, and skills must:

- Avoid copying PII into outputs
- Treat user-provided artifacts as sensitive input that should be summarized or redacted by default

