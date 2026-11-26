---
type: playbook
status: draft
owner: [owner]
last_reviewed: 2026-11-26
---

# Lifecycle email

How the lifecycle agent drafts email to people who opted in, so the list becomes an owned channel that compounds.

## Sequences

| Sequence | Starts when | Job |
|---|---|---|
| Welcome | Someone joins the list or downloads a lead magnet | Deliver what they asked for; say what to expect; one useful next step |
| Nurture | A lead isn't ready to buy, or sales hands one back as "not now" | Help with the struggling moment until they are ready; one invitation to talk per few emails |
| Newsletter | A set cadence in `channels.md` | The best new thing for this buyer, plainly |
| Onboarding | A new customer | Get them to the first result fast; reduce buyer's regret |
| Win-back | A subscriber or customer goes quiet | Ask what changed; offer to stop |

## The standard
- One email, one job, one call to action.
- Subject lines say what's inside. No tricks, no false "Re:" or urgency.
- From a real person, in their voice, replyable.
- Every email has the sender, the business's postal address and a working unsubscribe ([compliance.md](compliance.md)).

## Consent and the list
- Only people with a consent record (when, where, what they agreed to) or a lawful basis the decider approved.
- Never import contacts from another business, a purchased list, or a scraped source.
- Sales leads go into nurture only if they agreed to hear more.

## List health (monthly)
Run the [list health](../team/calculations.md#list-health) check on the month's `sends.csv`. Bounces, unsubscribes and spam complaints per send, against the limits of the business's email tool and the major inbox providers. Mailbox providers have published bulk sender rules (authentication, one-click unsubscribe, low complaint rates); the person who runs the email tool keeps the sending domain set up. If complaints rise, stop and review before the next send.

## Numbers
Replies, clicks to the offer, and what readers did next (booked, bought, came back). Open rates are unreliable because of privacy features in mail apps: context only.

## Never
Send, schedule or switch on a sequence. Build in draft or paused state only, where `business.md` allows.
