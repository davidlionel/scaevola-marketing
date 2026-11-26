---
type: playbook
status: draft
owner: [owner]
last_reviewed: 2026-11-26
---

# Measurement

How the analytics agent keeps the numbers honest.

## The funnel
| Stage | Means | Where it's recorded |
|---|---|---|
| Reach | People who saw it | Platform and search reports |
| Engaged | Did something that signals intent: replied, saved, clicked to the offer | Platform reports, tracking links |
| Lead | Took an action that gives us a way to reply ([sales-handoff.md](../team/sales-handoff.md)) | CRM or `pipeline` file, with source |
| Qualified lead | Passes the fit check | CRM, with score or check result |
| Opportunity, won | As sales defines them | Sales' records |

## Source on every lead
- **Tracking links:** `utm_source` (the site or platform), `utm_medium` (organic-social, paid-social, email, search-ads, referral, partner), `utm_campaign` (the campaign folder name, for example `2026-12-01-bid-day`), `utm_content` (the asset's ID from `assets.md`). Lower case, hyphens.
- **First touch:** the first tracked visit or action, from the business's tools.
- **Self-reported:** a free-text "how did you hear about us?" on every form and booking page. It catches what tracking misses (podcasts, word of mouth, AI answers, dark social).
- Build links and check old ones as [calculations.md](../team/calculations.md#tracking-links) says.
- Report first touch and self-reported side by side (the [source check](../team/calculations.md#weekly-scorecard) lists the pairs). Where they disagree, say so; don't pick one quietly.

## The scorecard (weekly, in `targets.md`)
By channel and campaign: reach, engaged, leads, qualified leads, opportunities, won, spend, cost per qualified lead. Plus the owned-audience count (list size, followers who fit the ICP) as a running asset.

## Rules
- **20 or more** records in a stage before reporting a rate. Below that, counts only, and say the sample is small.
- **Vanity is context.** Impressions, likes and open rates never decide anything alone.
- **Platforms grade themselves.** Check their conversions against the business's own lead records.
- **Time lags.** Search and content take months; say how long a channel has run before judging it.
- **Labeled estimates only.** A missing number is "unknown", or an estimate marked as one, with how it was made.
- **Privacy.** Personal data stays in the business's own tools. Reports use counts, not names.
