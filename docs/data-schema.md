# Data schema (production)

One row per company research lead. A lead is a **hypothesis** until validated.

## Required fields
- `id` (string, unique)
- `company` (string)
- `sector` (string)
- `city` / `region`
- `signal` (short public-signal description)
- `signalType` (succession | governance | ownership change | capital need | partnership | consolidation | off-market | other)
- `sourceName`, `sourceUrl`, `sourceDate` (evidence)
- `confidence` (low | medium | high)
- `lastUpdate` (ISO date)

## Recommended fields
- `ownership` (publicly reported only; e.g. "family-owned (reported)")
- `generation` (1st/2nd/unknown)
- `employees` (range)
- `readiness` (low | medium | high) — internal prioritization, not a claim about intent
- `score` (0-100, heuristic)
- `nextAction` (verification step)
- `reviewer`, `reviewedAt`, `notes`

## Hard boundaries (do not collect)
- Private family circumstances, health, personal disputes
- Personal wealth estimates or private addresses
- Speculative claims about intent to sell
- Personal contact data scraped without lawful basis

## Quality rules
1. Every lead must cite a public source and date.
2. "Readiness" reflects signal strength, not confirmed intent.
3. Human review required before any outreach.
4. Keep demo/sample rows clearly labeled.
