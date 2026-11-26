---
type: playbook
status: reference
owner: [owner]
last_reviewed: 2026-11-26
review_after: 2027-02-26
---

# Search and AI answers (SEO and AEO)

How the team gets found in search results and in AI answers. Search changes fast: recheck the sources below after `review_after`.

## What Google says (strong; official, page updated 10 Jul 2026)
Source: [Google Search Central, optimizing for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).
- AI Overviews and AI Mode draw on Google's core ranking systems, so ordinary SEO still applies. Google treats optimizing for AI search as SEO, not a separate discipline.
- A page must be indexed and eligible to show with a snippet. Beyond that, the site must be included in generative AI features through Search Console.
- Do: original, non-commodity content with first-hand experience; clear headings and structure; useful images and video; structured data for its general value; Google Business Profile for local businesses.
- Don't: make llms.txt files, special AI markup or Markdown copies for Google's sake (Google ignores them; other services may not); chop content into chunks for AI; mass-produce pages for query variations (scaled content abuse); chase inauthentic mentions.
- Measure with Search Console's generative AI performance report, alongside the usual search reports.

## Other AI assistants (weak to moderate; little official guidance)
Assistants such as ChatGPT, Perplexity, Claude and Gemini answer from their own search indexes and training. Treat every tactic as a hypothesis. What helps everywhere: be the clearest primary source on the buyer's questions, be consistent about who the business is across its site and profiles, and be mentioned for real by sources buyers trust.

## The work
1. **Question map:** buyer questions from the research, search data and AI answers, grouped by stage, ranked by closeness to the trigger and to cash.
2. **Page briefs:** one question per page; the answer up front; what first-hand proof the page adds that others lack; internal links.
3. **Technical basics:** pages indexed, crawlable, fast, without duplicates; structured data where it fits. Findings go to whoever runs the site.
4. **Monthly AI check:** ask the main assistants the 10 priority questions; record mention, citation and accuracy, with the date, in `ai-checks.csv`, and tally it as [calculations.md](../team/calculations.md#ai-answer-checks) says. Small sample: track the trend; never decide on it alone.
5. **Numbers:** impressions, clicks and leads by page, through analytics' scorecard.

## Never
Buy links, run link schemes, publish pages with no first-hand value, hide text, or promise rankings or citations.
