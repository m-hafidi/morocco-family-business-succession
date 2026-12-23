# Data schema (production)

One row per company-level research profile or public signal. A record documents evidence; it does **not** imply a succession event or intent to sell.

## Required fields
- `id` (string, unique)
- `company` (string)
- `sector` (string)
- `city` / `region`
- `signal` (short, factual description of the cited public statement/event)
- `signalType` (ownership change | governance | succession event publicly announced | capital need | partnership | acquisition activity | other public event)
- `sourceName`, `sourceUrl`, `sourceDate` (evidence)
- `confidence` (low | medium | high) with reviewer rationale
- `lastUpdate` (ISO month/date)

## Recommended fields
- `ownership` (only as publicly disclosed, with its own source when possible)
- `generation` (only if disclosed; otherwise `Not disclosed`)
- `reviewStatus` (profile only | needs review | verified | parked)
- `nextAction` (verification step, not sales intent)
- `reviewer`, `reviewedAt`, `notes`
- `score` defaults to `null`; do not create a target-fit score without a defensible, documented methodology and explicit human review.

## Hard boundaries (do not collect)
- Private family circumstances, health, family disputes, or personal relationships
- Personal wealth estimates or private addresses
- Age-based or other speculative claims about succession or intent to sell
- Personal contact data scraped without a lawful basis

## Quality rules
1. Every factual claim must cite a public source and date.
2. A public acquisition, leadership change, or family ownership description is not evidence of willingness to sell.
3. Keep verification status separate from transaction / succession status.
4. Require human review before outreach; use respectful advisor-led contact.
5. Do not seed synthetic companies/signals as if they were real.
