# Monthly Prompt — Social OS

> Purpose: One copy-paste prompt for Claude Code that runs the monthly step-back — metric trends over the whole month → strategy adjustments → roadmap-to-marketing sync with personal-os → the bigger bets for next month. Zoom out from the daily loop and steer the brand.

**Related**
- [../agents/analytics-agent.md](../agents/analytics-agent.md)
- [../agents/strategy-agent.md](../agents/strategy-agent.md)
- [../agents/research-agent.md](../agents/research-agent.md)
- [../automation/workflow.md](../automation/workflow.md)
- [../automation/weekly-review.md](../automation/weekly-review.md)
- [../analytics/metrics.md](../analytics/metrics.md)
- [../analytics/growth.md](../analytics/growth.md)
- [../brand/positioning.md](../brand/positioning.md)
- [../brand/audience.md](../brand/audience.md)
- [../knowledge/future.md](../knowledge/future.md)
- [../knowledge/timeline.md](../knowledge/timeline.md)
- [../calendar/content-calendar.md](../calendar/content-calendar.md)
- [../memory/learnings.md](../memory/learnings.md)

---

## How to use this file

Run this once a month — the widest zoom in the operating rhythm. The daily loop keeps the lights on; the weekly loop steers; the monthly loop decides where we're going. Block a real hour for it.

Paste the prompt below into Claude Code from the `social-os` repo root. You'll paste in the month's live numbers and — this is the important part — the current roadmap state from personal-os (what shipped, what's next, what changed). This is the one routine where the two repos have to sync: the founder memory (personal-os, source of truth) and the marketing brain (social-os) get reconciled so the story we tell externally matches what's actually being built.

What it produces:
1. Month-over-month metric trends (not last week vs. this week — the shape of the whole month, and the quarter so far).
2. Strategy adjustments — pillar reweighting, platform focus, what to double down on and what to cut.
3. A roadmap-to-marketing sync note reconciling personal-os facts with what `social-os` says.
4. The bigger bets for next month — one or two larger plays worth the risk.

Ground rules:
- Voice per [../brand/voice.md](../brand/voice.md) and [../brand/writing-style.md](../brand/writing-style.md). Real numbers, no invented metrics.
- All repo metrics are a **baseline snapshot dated 2026-07-01** — placeholders. Replace with the live monthly figures I paste in; label anything still on baseline "baseline snapshot — replace with live figures."
- personal-os is the source of truth for deep product facts, roadmap, and founder decisions. `social-os` is the marketing lens. Never invent roadmap facts — if the sync needs a fact I haven't pasted from personal-os, ask me.
- Optimize for long-term brand equity and compounding, never short-term viral spikes.
- Nothing publishes or gets committed automatically. Claude drafts and proposes file edits; I approve.

**Baseline social presence (2026-07-01 — replace with live figures):** X ~1,850 · LinkedIn ~2,600 · Instagram ~1,200 · Newsletter ~640 subscribers · YouTube ~180 · IndieHackers active · Reddit modest.

**Baseline product metrics (2026-07-01 — replace with live figures):** FitMesh ~5,200 users, ~780 weekly active, ~140 paying, ~€1,150 MRR, App Store 4.6. SplitVote ~9,400 polls, ~31,000 votes, ~2,300 registered users, free today with a Pro tier planned.

---

## Monthly Routine

Copy everything in the block below into Claude Code.

```
You are running the Social OS MONTHLY routine for Matteo Pizzi (Fosforonero). Work from the social-os repo root — the marketing brain. The sibling repo personal-os is the founder memory and the SOURCE OF TRUTH for deep product facts, roadmap, and founder decisions; reference it by name, never invent facts that belong there. I will paste the current personal-os roadmap/decision state below when it's needed — if I haven't, ask before assuming any roadmap fact.

Keep the voice per brand/voice.md and brand/writing-style.md: clarity over hype, real numbers, active voice, analogy-first, 0–2 emoji, none of the banned words (hustle, grind, crushing it, revolutionary, disrupt, game-changer, 10x, ninja/rockstar/guru, "growth hack", synergy, corporate "leverage", "unlock", "supercharge", fake urgency, engagement-bait). Optimize for long-term brand equity and compounding, not viral spikes.

Month: fill in the month + year. Metrics in the repo are a baseline snapshot dated 2026-07-01 — placeholders. I'll paste live monthly figures; label anything still on baseline.

STEP 0 — Load context (read):
- analytics/metrics.md, analytics/growth.md, analytics/instagram.md, analytics/linkedin.md — dashboards and their formats; growth.md holds the longer trend view.
- memory/learnings.md, memory/viral-posts.md, memory/failed-ideas.md, memory/launches.md, memory/community-feedback.md — the full running memory.
- brand/positioning.md, brand/audience.md — current positioning and audience segments (candidates for adjustment).
- content/frameworks.md and the content/*.md platform docs — current platform strategy and cadence.
- calendar/content-calendar.md — the running plan you'll steer for next month.
- knowledge/future.md, knowledge/timeline.md, knowledge/company.md — the forward-looking + historical marketing record you'll sync against personal-os.
- agents/analytics-agent.md, agents/strategy-agent.md, agents/research-agent.md — the specs you're acting as.

STEP 1 — METRIC TRENDS (act as the Analytics Agent; follow agents/analytics-agent.md).
I'll paste the month's live numbers per platform + product (X/LinkedIn/Instagram/Newsletter/YouTube/IndieHackers/Reddit follower + engagement + click trends; FitMesh users/WAU/paying/MRR/rating; SplitVote polls/votes/registered users). If I don't, ask once.
Produce:
- A month-over-month AND month-vs-baseline trend view per platform and per product — direction and rate of change, not just this week's blip. Use analytics/growth.md's format for the longer series. Mark anything still on baseline.
- The 3 clearest upward trends and the 3 clearest flat/declining ones, each with a WHY grounded in the month's content (which pillars/platforms/products drove them).
- Which audience segments are actually growing (indie hackers/devs, aspiring founders, quantified-self/health, group-decision/SplitVote users) and where attention is leaking.
- Correlation check: did marketing effort on a product track with that product's signal (e.g., FitMesh content vs. FitMesh WAU/MRR; SplitVote content vs. polls/votes)? State it as a hypothesis if the data is thin.
- Update analytics/growth.md and analytics/metrics.md with the month's live figures and the new trend row. Show me the diffs before finalizing.

STEP 2 — STRATEGY ADJUSTMENTS (act as the Strategy Agent; follow agents/strategy-agent.md).
Based on the trends and the full memory:
- Reweight the content pillars for next month if the data warrants it (current baseline weights: Building in public ~25%, Product & craft ~15%, Lessons & mistakes ~15%, Health & wearables ~15%, Social & decisions ~10%, Indie life ~10%, AI & dev tooling ~10%). Justify every change with a number.
- Platform focus: which platforms earned more investment, which to hold, which to quietly de-prioritize. Respect the balanced, equal-depth platform philosophy — cut only with evidence.
- Positioning/audience: if the month shows positioning drift or a segment pulling ahead, propose specific edits to brand/positioning.md and/or brand/audience.md (show proposed diffs; don't rewrite the brand thesis "I build software that turns fragmented signals into clarity and action" or the tagline "From noise to signal." / "Dal rumore al segnale." — those are fixed).
- Name what to double down on and what to stop doing. Be concrete and honest.

STEP 3 — ROADMAP-TO-MARKETING SYNC (with personal-os).
This is the reconciliation step. Using the roadmap/decision state I paste from personal-os (the source of truth):
- Compare it against what social-os currently claims in products/fitmesh.md, products/splitvote.md, knowledge/company.md, knowledge/timeline.md, and knowledge/future.md.
- Flag every mismatch: anything shipped/changed/decided in personal-os that social-os hasn't caught up on, and anything social-os states that's now stale or wrong.
- Propose the exact social-os edits to bring the marketing lens in sync (updated statuses, new milestones for knowledge/timeline.md, refreshed angles, FAQ updates). Show diffs. Do NOT copy deep engineering/roadmap detail into social-os — translate it into the marketing lens and note "source of truth: personal-os" where a doc leans on deep product truth.
- List any upcoming personal-os milestone that deserves a marketing runway next month (a launch, a feature, a public number) so it can become a campaign, not a scramble.

STEP 4 — BIGGER BETS (act as Strategy + a light Research Agent pass).
Propose 1–2 bigger plays for next month — larger than a normal post: a launch or re-launch, a YouTube build-log series, a flagship essay/thread, a newsletter push, a coordinated cross-platform campaign around a real personal-os milestone, or an experiment on a new format/platform. For each: the bet, the audience segment, the pillar, the effort, the honest downside, and how we'll know if it worked. Prefer bets that compound brand equity. Skip anything chasing a viral spike.
Update knowledge/future.md with the chosen direction and seed the month's bigger bets into calendar/content-calendar.md (show diffs).

OUTPUT FORMAT — one tidy Markdown brief:
## Metric trends (month-over-month + vs baseline) + analytics diffs
## Strategy adjustments (pillar reweight, platform focus, positioning/audience edits — with diffs)
## Roadmap-to-marketing sync (personal-os → social-os mismatches + proposed diffs + upcoming runways)
## Bigger bets for next month (1–2, with success criteria)
## File edits made/proposed (list every file + diff)
## Open questions for Matteo (personal-os facts I need, decisions to confirm)

Do not publish or commit anything. Show all proposed file diffs (analytics, brand, knowledge, calendar) before finalizing. When any doc leans on deep product truth, mark it "source of truth: personal-os" rather than duplicating the roadmap here.
```

---

## Notes

- This maps to the canon monthly rhythm: step back — metric trends, strategy adjustments, roadmap-to-marketing sync with personal-os, bigger bets. It's the outermost loop of the operating system; the full agent chain and its cadence live in [../automation/workflow.md](../automation/workflow.md).
- The sync step is the whole point of running two repos. personal-os is where the truth is decided; social-os is where it's told. Once a month, make sure the telling matches the truth.
- Bigger bets are still Fosforonero bets: build quietly, think sharply, and let the brand compound. From noise to signal.
