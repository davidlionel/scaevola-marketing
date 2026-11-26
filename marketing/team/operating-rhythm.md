---
type: team
status: draft
owner: [owner]
last_reviewed: 2026-11-26
---

# Operating rhythm

How a business's marketing runs, from intake to a number the business can count on.

## The cycle

| Step | Who | Output | Gate |
|---|---|---|---|
| 1. Intake | Strategist | The pack in `businesses/<name>/`, with the source of truth settled ([source-of-truth.md](source-of-truth.md)) | Decider approves the setup, `positioning.md`, `targets.md`, and `icp.md` and `offer.md` when held here |
| 2. Research | Researcher | `research/<date>-<topic>.md`: buyer language, questions, competitor claims, each sourced and rated | Reviewer spot-checks 10 sources |
| 3. Channels | Strategist, with the marketing manager | `channels.md`: which channels, what each is for, cadence, the number that shows it works, and what we won't do | Reviewer, then decider |
| 4. Campaign brief | Marketing manager | `campaigns/<date>-<name>/brief.md`: one buyer, one trigger, one message, channels, assets, budget (zero unless approved), confirm and kill counts ([method](../playbooks/campaign-brief.md)) | Reviewer, then decider |
| 5. Assets | Content, SEO and AEO, social, lifecycle, paid, by channel | `assets.md` in the campaign folder, each asset with its Lens line and tracking link | Reviewer, then decider |
| 6. Publish | A person | `calendar.md` updated: what went live, when, where, the link | A person publishes; agents never do |
| 7. Measure | Analytics | `tally.md` and the scorecard in `targets.md` | None |
| 8. Hand off | Analytics, with the sales team or the decider | Each lead routed and recorded ([sales-handoff.md](sales-handoff.md)) | Sales or the decider accepts |
| 9. Weekly review | Marketing manager, with analytics | Keep, change or stop each campaign and channel; the one decision needed | Decider |
| 10. Learn | Marketing manager when a campaign closes; whoever was corrected | Results: lines in the business's `learnings.md`. Corrections: a lesson in [lessons.md](../lessons.md) | Decider confirms |
| 11. Improvement review | Marketing manager, monthly, with analytics' [what works](calculations.md#what-works-the-monthly-review) review | Up to three proposals: fix the biggest leak, double down, test the next hypothesis ([improvement.md](improvement.md)) | Reviewer, then decider |

Evergreen work (the site, search pages, the newsletter) runs as standing campaigns: a brief once, then the weekly review.

## Weekly review (one page)
Built from the [scorecard](calculations.md#weekly-scorecard) and [sales outcomes](calculations.md#sales-outcomes), calculated with a code tool, never estimated.
1. **The number:** qualified leads and pipeline sourced by marketing this week and to date, against `targets.md`.
2. **Each live campaign:** reach, engagement that signals intent (replies, saves, clicks to the offer), leads, qualified leads, spend. Say plainly when a confirm or kill count is hit.
3. **What buyers did,** not what they said: who signed up, booked, came back, paid.
4. **Rates** once a stage has 20 or more records; below that, counts only, and say the sample is small.
5. **Keep, change or stop,** with the strategy level the change sits at.
6. **The one decision needed,** as a yes or no question.

## Making the number predictable
Work back from the goal in `business.md`. If a sales team exists, take deals needed and win rates from its targets; otherwise from this pack.

> deals needed / qualified-lead-to-deal rate = qualified leads needed
> qualified leads / lead-to-qualified rate = leads needed
> leads / visitor- or audience-to-lead rate = reach needed, split by channel

Work it out with the [funnel math](calculations.md#funnel-math); it swaps in real rates as they arrive. Every rate is a labeled assumption until the business has 20 or more records at that stage. The review says which rates are real and which are still guesses.

## Making it profitable
- Track cost per qualified lead and per won deal, by channel, once there is spend or measurable time.
- No spend without a decider-approved amount, cap and end date ([paid.md](../playbooks/paid.md)).
- Owned channels (search, email list, the business's own audience) compound; rented reach stops when spend stops. Say which a plan relies on.
