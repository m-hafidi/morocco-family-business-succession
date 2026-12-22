# Succession Intelligence
**Morocco family-business succession & origination research — public signals, human review, ethical boundaries.**

Succession Intelligence is a lightweight workspace for sourcing potential succession-led M&A opportunities in Morocco. It organizes *public, company-level signals* into a reviewable pipeline, with explicit rules to avoid speculation about private family matters.

![Pipeline](docs/preview-pipeline.png)

## Why this exists
In Morocco, many attractive private-company opportunities are family-owned and transition-driven. The hard part is not “scraping names” — it’s building a **credible, respectful** signal-to-verification workflow that an M&A team can actually use.

## Product preview
| Lead review | Origination playbook |
|---|---|
| ![Lead](docs/preview-lead.png) | ![Playbook](docs/preview-playbook.png) |

## What’s included (MVP)
- **Lead pipeline** — searchable/filterable research leads with readiness and a heuristic score.
- **Lead detail modal** — signal, ownership (reported), next action, and source fields.
- **Signals taxonomy** — leadership transition, governance, ownership change, capital need, consolidation, off-market.
- **Ethical guardrails** — public signals only; human review before outreach; no private personal inference.
- **CSV export** — export the current filtered view.
- **Schema & sample data** — ready-to-replace structure for real research.

## Data quality / honesty
The leads in `src/data/seed.js` are **illustrative sample placeholders** (example companies/signals). They are not real targets and must be replaced with verified, public-source records.

## Suggested production record schema
| Field | Example | Purpose |
|---|---|---|
| `id` | `S-2026-001` | Stable ID |
| `company` / `sector` / `region` | `...` | Universe mapping |
| `signal` / `signalType` | `Shareholder restructuring / ownership change` | Why it’s on the list |
| `ownership` / `generation` | `Family-owned (reported) / 2nd gen` | Publicly reported context |
| `readiness` / `score` | `Medium / 72` | Prioritization (not intent) |
| `sourceName` / `sourceUrl` / `sourceDate` | `Registry notice / ... / 2026-04-15` | Evidence |
| `nextAction` | `Pull filing; confirm stake` | Verification step |
| `reviewer` / `reviewedAt` / `confidence` | `analyst / ... / medium` | QA |

See also: [`docs/data-schema.md`](docs/data-schema.md) and [`sample-data/leads.sample.csv`](sample-data/leads.sample.csv).

## Ethical / legal guardrails (important)
- **Public, company-level info only.** No health, family conflict, personal wealth, or private-address data.
- **No intent claims.** “Readiness” = signal strength, not a statement that an owner wants to sell.
- **Human review required** before any outreach.
- **Respectful approach** via trusted advisors; lead with continuity/value, not pressure.
- Comply with applicable data-protection rules and platform terms when collecting sources.

## Run locally
```bash
npm install
npm run dev
```
Build:
```bash
npm run build
npm run preview
```

## Project structure
```text
src/
  data/seed.js      # sample leads (replace with verified public-source records)
  main.jsx          # UI
  styles.css        # design system
docs/               # previews + schema notes
sample-data/        # CSV template for ingestion
```

## Roadmap (high-value next steps)
- [ ] Source capture (URL, date, quote/snippet) + evidence attachments
- [ ] Reviewer workflow (new → verified → approached → parked)
- [ ] Company registry / press / filings connectors (with source logging)
- [ ] Deduplication & entity resolution (company names/subsidiaries)
- [ ] CRM export (HubSpot/Pipedrive) with consent-aware notes
- [ ] Sector playbooks (distribution, clinics, agro, packaging, logistics)

## Disclaimer
Research/demo tool only. Not investment advice. Do not use to make personal inferences; verify all information with primary sources and professional advisors.
