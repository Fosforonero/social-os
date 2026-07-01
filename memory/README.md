# Memory

The growth memory of the Social OS: what worked, what didn't, and why — so the system compounds instead of repeating itself.

Marketing without memory is just noise on repeat. This folder is where signal accumulates. Every week the Analytics Agent reads these files before it proposes anything, and writes back to them after every review. Over time they turn scattered results into a body of hard-won pattern knowledge that any agent — or any human picking up the repo — can act on.

> Source of truth for deep product facts, roadmap, and founder decisions: **personal-os**. This folder holds *marketing* memory only — post performance, community signals, and launch results. When product truth changes in personal-os, refresh the marketing docs, not this log.

---

## What lives here

| File | What it is | Who writes it | Cadence |
|------|------------|---------------|---------|
| [`learnings.md`](./learnings.md) | Running log of learnings — what worked, what didn't, why | Analytics Agent (weekly), any agent as it discovers | Weekly + ad hoc |
| [`failed-ideas.md`](./failed-ideas.md) | Graveyard of abandoned ideas and dead experiments, with the reason | Strategy + Analytics Agents | On kill decision |
| [`viral-posts.md`](./viral-posts.md) | Best-performing posts with a why-it-worked breakdown | Analytics Agent (weekly) | Weekly |
| [`community-feedback.md`](./community-feedback.md) | Notable community/user feedback (product + content), source, action taken | Community Agent (daily), Analytics rolls up | Daily capture, weekly roll-up |
| [`launches.md`](./launches.md) | Past and upcoming launches — date, channels, result | Strategy Agent plans, Analytics logs the result | Per launch |

All five are **living logs**. They are meant to be appended to, not rewritten. Newest entry on top.

---

## How the agents read and write memory

Memory is the loop's flywheel. From the canon: **Research → Strategy → Copywriter → (publish) → Community (daily) → Analytics (weekly) → Memory → back into Strategy.**

- **Analytics Agent** is the primary owner. Weekly, it:
  1. Reads the last 2–4 weeks of `viral-posts.md`, `learnings.md`, and `community-feedback.md`.
  2. Pulls fresh numbers from `../analytics/metrics.md` and the per-platform analytics docs.
  3. Flags winners and losers, then writes new entries here.
  4. Promotes repeatable wins into `viral-posts.md` patterns and dead ends into `failed-ideas.md`.

- **Strategy Agent** reads all five *before* planning a week. A learning that says "IT-language SplitVote posts out-save EN ones 2:1" should change the next calendar. It also owns the "upcoming" section of `launches.md`.

- **Community Agent** writes to `community-feedback.md` as it goes — a sharp DM, a recurring complaint, a feature request from a real user. It doesn't wait for the weekly review.

- **Copywriter Agent** reads `viral-posts.md` for structure and `learnings.md` for what to avoid. It does not write here.

---

## How to use / update this folder

- **One entry = one fact.** Keep entries short and specific. A learning is a claim plus the evidence for it.
- **Numbers, not adjectives.** "Reel hit 4,100 views vs. 900 baseline" beats "did well." Label any figure carried from the canon as a *baseline snapshot — replace with live figures*.
- **Date everything** (`YYYY-MM-DD`) and tag the platform. Memory is only useful if it's traceable.
- **Newest on top**, so the freshest signal is what a reader sees first.
- **Be honest.** A failed idea logged is worth more than a win half-remembered. Value 6 (Honesty): admit what didn't work.
- When a learning gets strong enough to change how we operate, don't just log it — push it into the relevant `../content/` or `../brand/` doc so it becomes standing practice, not buried memory.

### Baseline snapshot (2026-07-01 — replace with live figures at each review)

The starting line these logs measure against:

- **X** ~1,850 · **LinkedIn** ~2,600 · **Instagram** ~1,200 · **Newsletter** ~640 · **YouTube** ~180 · IndieHackers active · Reddit modest.
- **FitMesh:** ~5,200 users, ~780 weekly active, ~140 paying, ~€1,150 MRR, 4.6 App Store.
- **SplitVote:** ~9,400 polls, ~31,000 votes, ~2,300 registered users.

---

## Related

- [`../README.md`](../README.md) — repo front door and the two-repo split
- [`../CLAUDE.md`](../CLAUDE.md) — operating manual for running the Social OS
- [`../agents/analytics-agent.md`](../agents/analytics-agent.md) — the agent that owns this folder
- [`../agents/community-agent.md`](../agents/community-agent.md) — feeds `community-feedback.md`
- [`../agents/strategy-agent.md`](../agents/strategy-agent.md) — reads memory before planning
- [`../analytics/metrics.md`](../analytics/metrics.md) — the live numbers memory measures against
