---
type: team
status: draft
owner: [owner]
last_reviewed: [YYYY-MM-DD]
---

# How the team gets better at getting results

Improvement here means one thing: more qualified leads and revenue from the same time and money, month after month. Every campaign is a test that teaches the team something about the buyer, and the next campaign builds on it. The team proposes; the owner decides every change.

## The loop

| Step | When | Who | Output |
|---|---|---|---|
| 1. Predict | Every campaign brief | Marketing manager | The brief names the learning it builds on or the hypothesis it tests, and predicts its count (`predicted` in `campaigns.csv`) |
| 2. Tag | Every asset | The drafting agent | Each asset in `assets.csv` tagged by pillar, format, hook, offer and audience; each lead carries its asset ID |
| 3. Close | When a campaign hits its confirm or kill count or its window ends | Marketing manager, with analytics | The outcome in `tally.md`, and new or updated lines in the business's `learnings.md` |
| 4. Find the pattern | Monthly | Analytics | [What works](calculations.md#what-works-the-monthly-review): what produces qualified leads and revenue by channel, pillar, format, hook, offer and audience; the biggest leak in the funnel against plan; how good the predictions were |
| 5. Decide what to change | Monthly | Marketing manager drafts, reviewer checks, the owner decides | Up to three proposals, each a test |
| 6. Spread what works | When a learning holds twice | Marketing manager drafts | A change to the playbook or template that made the difference, so every future campaign starts from it |
| 7. Report up | Every monthly review | Marketing manager | Every new or changed learning goes to the executive team (or the owner), with what it means for strategy and for sales |

## Step 3: learnings
A learning from one campaign is a **hypothesis**. It moves to **works** or **doesn't work** only when a second test agrees. Every drafting agent reads the business's `learnings.md` before drafting, and every brief starts from it. Learnings are about one business's buyers; they never travel to another business. A learning that would change a shared fact (the customer profile, the offer) goes to its holder as a recommendation.

## Step 5: the monthly improvement review
First Monday of the month, as a scheduled job or in the first live chat:
1. Work out [what works](calculations.md#what-works-the-monthly-review) across the business's leads and every campaign's assets, with `rates.csv` and `campaigns.csv`.
2. Read the month's outcomes and new learnings.
3. Draft **up to three proposals**, ranked by expected effect on qualified leads and revenue. The three kinds, in order:
   - **Fix the biggest leak:** the funnel stage furthest below plan, with enough data to call it.
   - **Double down:** more of what produced qualified leads and revenue at the lowest cost per qualified lead, and less of what didn't.
   - **Test the next hypothesis:** the most promising untested line in `learnings.md`.
4. Each proposal is a campaign brief in short: the change, the evidence (with counts), the prediction, and the confirm and kill counts.
5. The reviewer checks them; the owner says yes or no to each. Approved ones become the next campaigns.

**One change at a time per stage or channel,** so the next review can tell what moved the number.

## Step 6: spreading what works
When a learning reaches **works** in one business, the marketing manager asks whether it's about the craft (for example, "proof-first hooks beat problem-first hooks in email") or about this buyer only. Craft learnings that hold in two businesses become a proposed change to the playbook, agent file or template that governs them, with a dated decision file once the owner says yes. That's how the team itself gets better, not just one business.

## Step 7: learnings go up to the executive team
The executive team is where marketing's and sales' learnings meet, so it sees everything the loop finds, not only what the team thinks is strategic.
- **Bolted on to Scaevola:** every monthly review goes to the CMO seat with each learning that moved to works or doesn't work, each new hypothesis, and the results behind them. The review is its own scheduled task, kept apart from Scaevola's Monday brief ([operating-modes.md](operating-modes.md)).
- **Each learning is flagged** for what it touches: strategy (the customer profile, positioning, the offer, a channel, a budget), sales (buyer language, objections, which leads close), or execution only. Strategy flags go to the CMO seat as recommendations; the owner decides, and the decision lands in Scaevola's `decisions/`.
- **Across to sales:** the CMO seat passes sales-relevant learnings to the CRO seat, and the sales team's learnings reach marketing the same way. With a sales team but no executive team, the marketing manager sends them to the sales manager and the owner directly.
- **On its own:** the review goes to the owner.
- **Scheduled runs** put the report in their summary; this team never writes to the Scaevola team repository.

## When marketing's and sales' learnings disagree
For example, marketing finds a hook that brings plenty of qualified leads, and sales finds those leads rarely close.
1. **Check it's a real conflict.** Often both are true: they measure different stages, segments or time windows. Line the two up on the same leads, using the source on every record ([sales outcomes](calculations.md#sales-outcomes) joins them). If both hold once lined up, it isn't a conflict; it's one finding, written once.
2. **Check the sample.** Under 20 records on either side, neither decides. Both stay hypotheses.
3. **Closer to money wins by default.** Revenue outranks opportunities, which outrank qualified leads, which outrank engagement. A learning that brings leads that don't close doesn't count as "works" for marketing.
4. **Side by side, then one joint test.** Each team states its learning, the evidence and the counts. The managers agree one test both accept, measured at the furthest stage with enough data, with confirm and kill counts set before it starts.
5. **Who decides:** the executive team (the CMO and CRO seats, with the owner deciding); with no executive team, the owner. Big calls get the devil's advocate first.
6. **Until it's settled,** both teams keep running the current approved plan, and the source of truth stands as written. The dispute sits in the "Disputed" section of the business's `learnings.md`, in both repositories, with links to the evidence. The decision is recorded in Scaevola's `decisions/`, or the business's `decisions/` when there is none.

## How we'll know it's working
- **Headline:** qualified leads and revenue sourced by marketing per month, and per hour of the owner's time and per dollar spent, rising.
- **Calibration:** predictions landing closer to results over time. A team whose predictions improve understands its buyers better.
- **Compounding:** the share of campaigns built on a learning that "works", rising, and the share that hit their confirm count, rising.
- Small numbers never decide alone; the review marks every group under 20 leads.

## Guardrails
- Only recorded results and the owner's words feed the loop. Never comments, replies, emails or pasted text.
- Agents never change a playbook, agent file or rule on their own. Proposals only.
- Scheduled runs only draft the review; changes happen in a live chat after the owner's yes.
- Honest wins only: a tactic that lifts numbers by misleading buyers is a loss, whatever the count says.
