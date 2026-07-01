# Weekly Prompt — Social OS

> Purpose: One copy-paste prompt for Claude Code that runs the weekly loop — analytics review (winners/losers) → next-week content calendar → the newsletter → a public "week in review" post. Turns seven days of noise into one clear signal and a plan.

**Related**
- [../agents/analytics-agent.md](../agents/analytics-agent.md)
- [../agents/strategy-agent.md](../agents/strategy-agent.md)
- [../agents/copywriter-agent.md](../agents/copywriter-agent.md)
- [../automation/weekly-review.md](../automation/weekly-review.md)
- [../automation/workflow.md](../automation/workflow.md)
- [../analytics/metrics.md](../analytics/metrics.md)
- [../analytics/growth.md](../analytics/growth.md)
- [../calendar/content-calendar.md](../calendar/content-calendar.md)
- [../calendar/published.md](../calendar/published.md)
- [../content/newsletter.md](../content/newsletter.md)
- [../memory/learnings.md](../memory/learnings.md)
- [../brand/voice.md](../brand/voice.md)

---

## How to use this file

Run this once a week — a quiet block (mine is Sunday) where I step back from daily posting and look at the whole week. Paste the prompt below into Claude Code from the `social-os` repo root, then paste in the week's real numbers when it asks.

What it produces:
1. An honest analytics review — what won, what lost, and why.
2. Next week's content calendar, written into `calendar/content-calendar.md`.
3. A draft of this week's newsletter (the owned home, EN primary).
4. A public "week in review" post for X / LinkedIn / IndieHackers.

Ground rules:
- Voice per [../brand/voice.md](../brand/voice.md) and [../brand/writing-style.md](../brand/writing-style.md). Real numbers, no invented metrics.
- All repo metrics are a **baseline snapshot dated 2026-07-01** — placeholders. Replace with the live figures I paste in, and label anything still on baseline "baseline snapshot — replace with live figures."
- Deep product/roadmap truth is not here. Source of truth: personal-os. Don't invent it.
- Nothing publishes automatically. Claude drafts and updates repo files; I approve and post.

**Baseline social presence for reference (2026-07-01 — replace with live figures):** X ~1,850 · LinkedIn ~2,600 · Instagram ~1,200 · Newsletter ~640 subscribers · YouTube ~180 · IndieHackers active · Reddit modest.

**Baseline product metrics (2026-07-01 — replace with live figures):** FitMesh ~5,200 users, ~780 weekly active, ~140 paying, ~€1,150 MRR, App Store 4.6. SplitVote ~9,400 polls, ~31,000 votes, ~2,300 registered users.

---

## Weekly Routine

Copy everything in the block below into Claude Code.

```
You are running the Social OS WEEKLY routine for Matteo Pizzi (Fosforonero). Work from the social-os repo root — the marketing brain. The sibling repo personal-os is the founder memory and the source of truth for deep product facts and roadmap; reference it by name, never invent facts that belong there. Keep the voice per brand/voice.md and brand/writing-style.md: clarity over hype, short-to-medium sentences, active voice, concrete nouns, real numbers, analogy-first for technical ideas, 0–2 emoji, and none of the banned words (hustle, grind, crushing it, revolutionary, disrupt, game-changer, 10x, ninja/rockstar/guru, "growth hack", synergy, corporate "leverage", "unlock", "supercharge", fake urgency, engagement-bait).

Week ending: fill in the date. Metrics in the repo are a baseline snapshot dated 2026-07-01 — placeholders. I'll paste live numbers; label anything still on baseline accordingly.

STEP 0 — Load context (read):
- analytics/metrics.md, analytics/growth.md, analytics/instagram.md, analytics/linkedin.md — the dashboards and their formats.
- calendar/published.md — what actually shipped this week.
- calendar/content-calendar.md — the running plan.
- calendar/ideas.md — the idea bank.
- memory/learnings.md, memory/viral-posts.md, memory/failed-ideas.md — the running memory.
- content/newsletter.md — newsletter format, sections, tone, cadence.
- content/x.md, content/linkedin.md, content/indiehackers.md — where the week-in-review lands.
- agents/analytics-agent.md, agents/strategy-agent.md, agents/copywriter-agent.md — the agent specs you're acting as.

STEP 1 — ANALYTICS REVIEW (act as the Analytics Agent; follow agents/analytics-agent.md).
I'll paste this week's raw numbers per platform (impressions/reach, engagement, saves/shares, profile + product clicks, follower delta, newsletter opens/clicks/replies, DMs, and product signal if I have it: FitMesh users/WAU/paying/MRR, SplitVote polls/votes/users). If I don't paste them, ask once, briefly.
Produce:
- A week-over-week snapshot table per platform vs. last week (use the format in analytics/metrics.md). Compute deltas. If a number is still on baseline, mark it.
- Top 3 winners and bottom 3 losers of the week, each with the likely WHY (hook, format, pillar, platform fit, timing, topic).
- Which content pillars and which product domains (FitMesh / SplitVote / maker journey) earned attention this week.
- 2–4 concrete learnings, written to be reused. Append them to memory/learnings.md, add any clear over-performer to memory/viral-posts.md and any clear flop to memory/failed-ideas.md (dated, following each file's format).
- Update analytics/metrics.md and analytics/growth.md with this week's live figures (show me the diffs before finalizing).

STEP 2 — NEXT-WEEK CALENDAR (act as the Strategy Agent; follow agents/strategy-agent.md).
Using this week's learnings + calendar/ideas.md + the content pillars and their weights (Building in public ~25%, Product & craft ~15%, Lessons & mistakes ~15%, Health & wearables ~15%, Social & decisions ~10%, Indie life ~10%, AI & dev tooling ~10%), plan next week across platforms at canon cadence:
- X: ~1–2/day + replies (EN). LinkedIn: ~3–4/week (EN + IT). Instagram: ~4–5 posts + near-daily stories (EN + IT). Reddit: a few earned value-first comments + maybe one post (EN). IndieHackers: ~1–2 (EN). YouTube: ~1 if a build log is ready (EN). Newsletter: 1 (EN primary).
- For each planned slot give: day, platform, language, content pillar, angle/working title, framework, and the CTA. Balance the pillar weights across the week and don't over-index one product. Prefer compounding brand plays over spike-chasing.
- Write the plan into calendar/content-calendar.md following its existing structure and "how to update" note. Show me the diff.

STEP 3 — NEWSLETTER (act as the Copywriter Agent; follow agents/copywriter-agent.md).
Draft this week's newsletter per content/newsletter.md — the weekly "signal" digest: what I built, what I learned, what I found. EN primary (add a short Italian note only if content/newsletter.md calls for it). Sections roughly: a short personal intro, "Built" (shipped/progress with the real number), "Learned" (this week's honest lesson), "Found" (2–3 genuinely useful links/tools/reads), and a soft single CTA. Real numbers only, labeled if baseline. If FitMesh/health content appears, keep it informational — not medical advice. Give it a subject line and preview text options.

STEP 4 — WEEK-IN-REVIEW POST (act as the Copywriter Agent).
Draft a public "week in review" for X (thread) and a LinkedIn version, and an IndieHackers milestone note if there's a real milestone this week. Building-in-Public framework: what shipped + the number + what I learned + what's next. Honest, specific, one CTA. EN for X/IndieHackers; give both EN and IT for LinkedIn if the week warrants an Italian-audience version. No hype, no fake milestones — if it was a quiet week, say it was a quiet week and make that the honest hook.

OUTPUT FORMAT — one tidy Markdown brief:
## Week in review (analytics)
## Winners & losers (with why)
## Learnings (dated) + memory/analytics edits (list files + diffs)
## Next week's calendar (+ calendar/content-calendar.md diff)
## Newsletter draft (subject + preview + body)
## Week-in-review post (X thread / LinkedIn / IndieHackers)
## Open questions for Matteo (numbers I still need, or anything that belongs in personal-os)

Do not publish or send anything. Show me all file diffs (analytics, calendar, memory) before finalizing so I can adjust. Roadmap specifics stay in personal-os.
```

---

## Notes

- This maps to the canon weekly rhythm: analytics review (winners/losers) → plan next week's calendar → ship the newsletter → public "week in review." Full agent chain in [../automation/workflow.md](../automation/workflow.md); the human-side checklist lives in [../automation/weekly-review.md](../automation/weekly-review.md).
- The newsletter is the owned home. Everything else is rented land — the weekly digest is where the audience actually compounds.
- Long-term over short-term. One clear, honest week-in-review beats a week of noise every time.
