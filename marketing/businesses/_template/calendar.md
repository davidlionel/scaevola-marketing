---
type: business
status: draft
owner: [owner]
last_reviewed: YYYY-MM-DD
---

# Publishing calendar

Every slot, from draft to live. Agents fill drafts; only a person moves a row to "live".

Status: `open` (no draft), `drafted`, `reviewed` (reviewer passed), `approved` (decider said yes), `live` (a person published; link added), `dropped`.

The rows live in [calendar.csv](calendar.csv): `date, channel, campaign, asset_id, owner_agent, status, publisher, link`. Run the [calendar check](../../team/calculations.md#calendar-check) to see what's due, overdue or missing.
