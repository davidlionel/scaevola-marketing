---
type: team
status: draft
owner: [owner]
last_reviewed: [YYYY-MM-DD]
---

# Source of truth

Every business has one home for its shared facts, so marketing and sales never drift apart. The shared facts are the customer profile (buyer and trigger), the offer (including pricing rules and proof) and the voice. Everything else in a pack (positioning, channels, campaigns, calendar, targets) belongs to the team that runs it.

## Who holds the shared facts

| Setup | Who holds them | Notes |
|---|---|---|
| 1. Under a Scaevola executive team | The Scaevola team repository: `customer-profile.md` (the CMO seat's) and `pricing-rules.md` (the CRO seat's) | Both teams link to them. Anything Scaevola doesn't hold (proof, voice) lives in the pack the owner picks |
| 2. Marketing and sales, no executive team | The team the owner picks: this marketing repository or the sales repository | Supported, not recommended (below). Recorded in both packs' `business.md` |
| 3. Marketing alone | This repository, in the business's pack | Marketing owns everything |

**Default:** whoever holds the customer profile also holds the offer, proof and voice, because splitting them is how two teams drift. The owner can split them; `business.md` then names the holder of each.

## Why setup 2 is not recommended
With no executive team, nobody owns the tie-break when marketing's research and sales' results point different ways. The owner becomes the tie-break by default. When the owner picks setup 2, the strategist says so once, records the choice, and the team follows it.

A hint for choosing, not a rule: the team closest to buyer evidence usually holds it best. Mostly outbound, sales hears buyers first; mostly inbound, marketing does.

## How it works in the pack
- **Holder:** the pack holds the full `icp.md`, `offer.md` and `voice.md`.
- **Not the holder:** those files hold only a link to the holder's file, plus a short "marketing additions" section for what only marketing needs (where buyers pay attention, the questions they type, which proof is cleared for public use). Additions never restate or change the shared facts.
- **Read each time.** Agents read the holder's file at the start of every task; never from memory or a copy.

## When marketing disagrees with the source
Marketing's research may contradict the customer profile or offer. The strategist writes the finding with its evidence and sends it to the holder: the CMO seat under Scaevola, otherwise the sales team's strategist and the owner. Until the holder changes its file, marketing works from it as written.

## Changing the holder
Only the owner changes it. Record a dated decision in the business's `decisions/` in both repositories, move the files to the new holder, and leave links behind.
