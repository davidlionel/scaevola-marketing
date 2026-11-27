# Changelog

## 1.0.2 (2026-11-26)
- Updates no longer depend on release tags. Setup records the exact version of the files it installed from (the source commit) in your CLAUDE.md, and updates compare against it, so your own edits are always told apart from what a release changed.
- Setups before 1.0.2 still work: the update uses the release tag if there is one, and otherwise shows both copies and asks.
- Files that changed: PROMPT.md, marketing/CLAUDE.md, VERSION, CHANGELOG.md.

## 1.0.1 (2026-11-26)
- Community links now point to the one Scaevola community room, in its Marketing category (README.md). Scaevola Marketing keeps its own Discussions off.

## 1.0.0 (2026-11-26)
First release. Built with Scaevola, and released early on purpose: it improves in the open, with every release. Share what you made in the Scaevola community.
- Ten assistants: marketing manager, strategist, researcher, content, SEO and AEO, social, lifecycle, paid, analytics and reviewer.
- Your own method: buyer lens, strategy, evidence rules and house rules, with starters to replace.
- Runs on its own or bolted on to Scaevola 1.0.0 or later, reporting to the CMO seat (or to you, if there's no CMO seat).
- One source of truth per business for who you sell to, your offer and your voice: your Scaevola files, this repository, or your sales team's, as you choose. Scaevola Sales doesn't read this setting yet.
- Campaigns as tests, with a prediction and confirm and kill counts set before anything goes live.
- A loop that gets better at getting results: every closed campaign adds a learning, a monthly review shows what brings qualified leads and revenue and proposes up to three changes, and every learning reports up to your executive team, or to you.
- Playbooks for positioning, research, content, search and AI answers, social, email, paid, measurement and compliance.
- No code: every calculation and check is a written method in marketing/team/calculations.md, and Claude calculates with its own code tool. Nothing from this repository runs on your computer.
- Scheduled runs never change your files. They use only the connectors you name, never one that can publish, send or spend, and write to a connected tool only where you allow it, to record a lead or leave a draft.
