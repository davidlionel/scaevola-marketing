---
type: campaign
status: draft
owner: [owner]
last_reviewed: 2026-11-26
---

# Campaigns

One folder per campaign: `campaigns/<yyyy-mm-dd>-<name>/`, copied from [_campaign-template/](_campaign-template/brief.md). The folder name is the `utm_campaign` value in every tracking link.

| File | Owner | Holds |
|---|---|---|
| `brief.md` | Marketing manager | The test: buyer, trigger, message, channels, budget, confirm and kill counts ([method](../../../playbooks/campaign-brief.md)) |
| `assets.md` | Content, SEO and AEO, social, lifecycle, paid | The drafts, each with its Lens line |
| `assets.csv` | The same | One row per asset: ID, channel, landing page, tracking link, status, publisher ([tracking links](../../../team/calculations.md#tracking-links)) |
| `tally.md` | Analytics | Counts against the confirm and kill counts, and the outcome |
