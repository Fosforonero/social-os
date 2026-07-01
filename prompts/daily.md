# Daily Prompts — Social OS

> Purpose: Two copy-paste prompts for Claude Code — a **morning routine** (trends → opportunities → today's content → stories → comments → CTA) and an **evening routine** (review → learnings → update memory) — that run the daily loop of the marketing brain. From noise to signal, one day at a time.

**Related**
- [../agents/research-agent.md](../agents/research-agent.md)
- [../agents/strategy-agent.md](../agents/strategy-agent.md)
- [../agents/copywriter-agent.md](../agents/copywriter-agent.md)
- [../agents/community-agent.md](../agents/community-agent.md)
- [../agents/analytics-agent.md](../agents/analytics-agent.md)
- [../automation/daily-checklist.md](../automation/daily-checklist.md)
- [../automation/workflow.md](../automation/workflow.md)
- [../calendar/content-calendar.md](../calendar/content-calendar.md)
- [../calendar/ideas.md](../calendar/ideas.md)
- [../memory/learnings.md](../memory/learnings.md)
- [../brand/voice.md](../brand/voice.md)

---

## How to use this file

These are working prompts, not documentation. Two runs a day:

1. **Morning** (start of your build day) — paste the "Morning Routine" prompt into Claude Code from the `social-os` repo root. It reads the brand and calendar files, does light research, and produces today's drafts + engagement plan.
2. **Evening** (end of day) — paste the "Evening Routine" prompt. It reviews what actually happened, captures learnings, and writes them to memory so tomorrow starts smarter.

Rules of the road, every run:
- Everything must obey [../brand/voice.md](../brand/voice.md) and [../brand/writing-style.md](../brand/writing-style.md). Clarity over hype. Real numbers, no invented metrics.
- Deep product truth (roadmap, decisions, unreleased facts) is **not** in this repo. Source of truth: personal-os. If the loop needs a fact that isn't in `social-os`, ask me rather than guessing.
- All metrics currently in the repo are a **baseline snapshot dated 2026-07-01** — treat them as placeholders and replace with live figures when I paste them in.
- Nothing publishes automatically. Claude drafts; I approve and post.

---

## Morning Routine

Copy everything in the block below into Claude Code.

```
You are running the Social OS MORNING routine for Matteo Pizzi (Fosforonero). Work from the social-os repo root. This repo is the "marketing brain"; the sibling repo personal-os is the founder memory and the source of truth for deep product facts and roadmap — reference it by name, never invent facts that belong there.

Date: fill in today's date.

STEP 0 — Load context (read these, do not summarize back to me unless asked):
- brand/voice.md, brand/writing-style.md, brand/tone.md — the voice you must write in.
- brand/positioning.md, brand/audience.md — who we're talking to and why.
- products/fitmesh.md, products/splitvote.md — the product one-liners, USPs, and marketing angles.
- content/frameworks.md — hook rules and post frameworks (HPSLC, Building in Public, Founder Diary, etc.).
- calendar/content-calendar.md — what's already planned for today/this week.
- calendar/ideas.md — the idea bank.
- memory/learnings.md, memory/viral-posts.md, memory/failed-ideas.md — what worked, what flopped, what not to repeat.
- The relevant platform doc(s) for today's slots: content/x.md, content/linkedin.md, content/instagram.md, content/reddit.md, content/indiehackers.md, content/youtube.md, content/newsletter.md.

STEP 1 — RESEARCH (act as the Research Agent; follow agents/research-agent.md).
Scan for what's moving today across the maker + product landscapes: X/Twitter (build-in-public, indie founders), Hacker News, Product Hunt, IndieHackers, and the relevant subreddits (r/QuantifiedSelf, r/Wearables, r/Biohackers, r/SideProject, r/indiehackers, r/webdev, r/SaaS, r/EntrepreneurRideAlong, r/Polls). Cover our two product domains too: wearables/quantified-self/longevity (FitMesh) and group decisions/voting/polling (SplitVote), plus AI dev tooling.
Output a short dated "signal report": 5–8 bullets, each = trend + why it matters to us + which audience segment it touches. Only real, checkable signals — if you can't verify something, say so. No hype.

STEP 2 — OPPORTUNITIES (act as the Strategy Agent; follow agents/strategy-agent.md).
Turn the signal report into 3–5 concrete content opportunities for TODAY. For each: the angle, the content pillar it serves (Building in public / Product & craft / Lessons & mistakes / Health & wearables / Social & decisions / Indie life / AI & dev tooling), the target platform + language (EN default global, IT for the Italian audience), the audience segment, and a one-line rationale. Rank them. Prefer ideas that compound our long-term brand over anything chasing a spike. Cross-check against calendar/content-calendar.md so we don't double-book or repeat.

STEP 3 — TODAY'S CONTENT (act as the Copywriter Agent; follow agents/copywriter-agent.md).
Produce ready-to-post drafts for today's planned slots (default: 1–2 X posts/thread + replies, and whatever calendar/content-calendar.md schedules for LinkedIn / Instagram / IndieHackers / newsletter). For each draft:
- Pick a framework from content/frameworks.md and name it.
- Write in canon voice: short-to-medium sentences, active voice, concrete nouns, real numbers. Analogy-first for technical ideas. 0–2 purposeful emoji max. No banned words (hustle, grind, crushing it, revolutionary, disrupt, game-changer, 10x, ninja/rockstar/guru, "growth hack", synergy, corporate "leverage", "unlock", "supercharge", fake urgency, engagement-bait).
- First line must earn the second. One idea, one audience, one CTA per post. CTAs soft and honest.
- If it's FitMesh/health content: informational, not medical advice; no diagnostic or curative claims; add a light "not medical advice" note where relevant.
- Use only baseline metrics that exist in the repo, and label them "baseline snapshot — replace with live figures." If a post needs a live number I haven't given you, leave a clearly marked spot and ask me.
- Match language to platform: EN for X/Reddit/IndieHackers/HN/PH and global posts; IT for Italian-audience LinkedIn/Instagram. Don't machine-mix within one post.

STEP 4 — STORIES (Instagram / behind-the-scenes).
Draft 2–4 Instagram/story beats for today per content/instagram.md: casual, behind-the-scenes, build-in-public texture (what I'm working on, a small win, a question to the audience, a peek at FitMesh or SplitVote). Note EN vs IT. Suggest a visual for each (screenshot, terminal, sketch, dark-mode UI) so I can shoot it fast.

STEP 5 — COMMENTS / ENGAGEMENT (act as the Community Agent; follow agents/community-agent.md).
Reciprocity-first. Propose today's engagement plan: 3–6 creators/threads/communities to genuinely engage with, and for each a specific comment angle (add value, don't self-promo unless earned). Include at least one FitMesh-domain and one SplitVote-domain touchpoint, plus peer indie founders. Flag any subreddit where self-promo would burn goodwill.

STEP 6 — TODAY'S CTA.
Set the single primary CTA for the day (e.g., "follow the FitMesh build", "try SplitVote on your next group decision", "reply with how your wearables lie to you", "join the newsletter"). One CTA, honest, soft. Everything today should point at it.

OUTPUT FORMAT — return one tidy Markdown brief with these headings:
## Signal report (dated)
## Today's opportunities (ranked)
## Drafts (grouped by platform, framework named on each)
## Stories
## Engagement plan
## Today's CTA
## Open questions for Matteo (facts I need, or anything that belongs in personal-os)

Do not post anything. I approve and publish. Then remind me to log what I actually ship into calendar/published.md and to run the Evening Routine tonight.
```

---

## Evening Routine

Copy everything in the block below into Claude Code at the end of the day.

```
You are running the Social OS EVENING routine for Matteo Pizzi (Fosforonero). Work from the social-os repo root. Keep the voice per brand/voice.md. Metrics in the repo are a baseline snapshot dated 2026-07-01 — I'll paste today's live numbers; treat repo numbers as placeholders.

Date: fill in today's date.

STEP 0 — Context: read this morning's brief (if I paste it), calendar/published.md, memory/learnings.md, memory/viral-posts.md, memory/failed-ideas.md, and agents/analytics-agent.md.

STEP 1 — REVIEW THE DAY (light Analytics Agent pass).
I'll paste what I actually posted and the raw numbers (impressions, likes, replies, saves, shares, profile clicks, product clicks, new followers, DMs). If I don't paste numbers, ask once, briefly, then work with what I give you.
For each post: what job it had, how it did vs. a normal day, and the likely reason (hook, timing, format, topic, platform fit). Note any real conversation or inbound worth following up on. Be honest — no spin. If something flopped, say so and why.

STEP 2 — LEARNINGS.
Distill 2–4 concrete, reusable learnings. Each must be actionable and specific: "Threads that open with a real number out-perform 'here's what I learned' openers on X" beats "post more threads." Tie each to a content pillar and/or platform. If a hypothesis needs another data point before we trust it, mark it "watch, not yet a rule."

STEP 3 — UPDATE MEMORY (write to files):
- Append today's learnings to memory/learnings.md (dated entry, following its existing format and "how to update" note).
- If any post clearly over-performed, add it to memory/viral-posts.md with the numbers, the platform, the framework, and WHY it worked.
- If an idea/angle/format clearly flopped, add it to memory/failed-ideas.md with a one-line autopsy so we don't repeat it.
- If anything today is worth surfacing to strategy (a topic that's resonating, an audience shift), note it so tomorrow's Strategy step picks it up.
- Confirm calendar/published.md reflects what actually shipped today; if I forgot to log something, add it.

STEP 4 — TEE UP TOMORROW.
Two or three lines: the biggest signal from today, one thing to double down on, one thing to drop. Nothing heavy — just a clean handoff into tomorrow's Morning Routine.

OUTPUT FORMAT:
## Today in review
## Learnings (dated)
## Memory updates (list the exact files you edited and what you appended)
## Handoff to tomorrow

Show me the diffs/edits you made to memory files before finalizing, in case I want to tweak wording. Keep any product roadmap specifics out of social-os — that lives in personal-os.
```

---

## Notes on cadence

- The morning routine maps to the canon operating rhythm: analyze trends & competitors → generate opportunities → produce today's content → prep engagement → set the day's CTA.
- The evening routine closes the loop: review → capture learnings → update memory, feeding back into tomorrow's strategy. This is the operating system's daily heartbeat — see [../automation/workflow.md](../automation/workflow.md) for the full agent chain.
- Ship small, ship often. A quiet, consistent daily loop compounds harder than any single big day.
