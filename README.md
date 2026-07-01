# Social OS — the marketing brain

> The system that turns Fosforonero's founder facts into audience-facing growth.
> **From noise to signal. / Dal rumore al segnale.**

This repository is the marketing operating system for [Fosforonero](https://github.com/Fosforonero) — the indie studio of Matteo Pizzi, an Italian solo founder building software. It holds the brand voice, positioning, per-platform content strategy, editorial calendar, research, analytics, a crew of five AI marketing agents, prompts, automation, and growth memory.

One brand thesis runs through everything here:

> **I build software that turns fragmented signals into clarity and action.**

FitMesh turns scattered health data into one clear picture. SplitVote turns scattered opinions into one fair decision. This repo turns scattered founder noise into a documented, useful story. Same idea, three surfaces.

---

## The two-repo architecture

Matteo runs a two-repository operating system. The boundary is deliberate, and it matters.

| Repo | Role | Owns |
|------|------|------|
| **personal-os** | Founder memory | Who Matteo is and what he's building — projects, goals, product roadmaps, decisions, ideas, private notes. The upstream truth. |
| **social-os** (this repo) | Marketing brain | Brand voice, positioning, content strategy, calendar, research, analytics, AI agents, prompts, automation, growth memory. The audience-facing lens. |

Think of it like a factory. **personal-os** is the workshop where the products and the real story are made. **social-os** is the storefront and the loading dock: it takes what the workshop makes and gets it, honestly and clearly, to the people who care.

### The integration contract

Read this once; it governs how the two repos stay in sync without stepping on each other.

- **personal-os is the source of truth** for deep product facts, roadmap, and founder decisions. When those change there, the docs in this repo get refreshed to match. Any product doc here that leans on deep product truth carries the note *"source of truth: personal-os."*
- **social-os is the marketing lens**, not the engineering truth. The product docs here are USP, angles, storytelling, FAQ, and positioning — the version of the truth an audience needs, not the full internal roadmap.
- **social-os stays self-contained.** Everything you need to run the marketing operation lives in this repo. It reads *from* personal-os as a fact source, but it never depends on it to function.
- **No relative links across repos.** personal-os is a separate repository. This repo references it by name and description only — never with a relative path, because that path would break.

---

## How it works — the agent loop

The Social OS is not a folder of docs. It's a loop. Five AI agents run in sequence, feed each other, and write what they learn back into memory so the next cycle starts smarter. The full specs live in [`agents/`](agents/); here's the shape of it.

1. **Research Agent** — scans Reddit, Hacker News, Product Hunt, IndieHackers, X, and the wearable / health / AI landscapes for trends and competitor moves. Produces dated reports.
2. **Strategy Agent** — turns raw research into a short list of prioritized content opportunities, picks the best bets, and feeds the calendar.
3. **Copywriter Agent** — writes the actual posts: reels, carousels, stories, threads, LinkedIn posts, Reddit posts, newsletters, articles — always in canon voice, bilingual where the platform calls for it.
4. **Community Agent** — runs daily: which creators to engage, what to comment, which conversations to join. Reciprocity first, never spray-and-pray.
5. **Analytics Agent** — runs weekly: reviews performance, flags winners and losers, proposes improvements, and updates memory.

The chain closes on itself:

```
Research → Strategy → Copywriter → (publish) → Community (daily) →
Analytics (weekly) → Memory → back into Strategy
```

That loop is the operating system. Everything else in this repo is either an input to it (brand, products, knowledge) or an artifact of it (calendar, analytics, memory).

---

## Quick start

You can run the whole thing with a text editor and Claude Code. No build step.

1. **Clone the repo.**
   ```
   git clone https://github.com/Fosforonero/social-os.git
   cd social-os
   ```
2. **Read [`CLAUDE.md`](CLAUDE.md)** — the operating manual for Claude Code. It explains how to run the Social OS and carries the brand quick-reference so any generation stays on-voice.
3. **Run the daily loop.** Open [`prompts/daily.md`](prompts/daily.md) in Claude Code and follow it: analyze trends, generate today's opportunities, draft the content, prep engagement, set the day's CTA. For the weekly and monthly rhythm, use [`prompts/weekly.md`](prompts/weekly.md) and [`prompts/monthly.md`](prompts/monthly.md).
4. **Before you publish anything**, sanity-check it against [`brand/voice.md`](brand/voice.md) and the forbidden-words list in [`brand/writing-style.md`](brand/writing-style.md). On-voice or it doesn't ship.

That's the loop. Do it every day and the compounding takes care of the rest.

---

## The products (marketing lens)

Deep truth for both lives in **personal-os**. Here's the audience-facing version.

- **FitMesh** — *FitMesh unifies the data from all your wearables into one clear, private, actionable health picture.* Live since November 2024 (iOS + web). The health layer *above* your gadgets. Full doc: [`products/fitmesh.md`](products/fitmesh.md).
- **SplitVote** — *SplitVote turns messy group opinions into one fair, fast decision.* Live since February 2026 (web + mobile PWA). Ranked, weighted, and anonymous voting wrapped in a shareable loop. Full doc: [`products/splitvote.md`](products/splitvote.md).

---

## Baseline metrics

*Baseline snapshot — dated 2026-07-01, replace with live figures at each review.* These are realistic indie-scale starting numbers, kept here so the system is usable on day one. Live figures belong in [`analytics/metrics.md`](analytics/metrics.md).

**Products**

| Metric | FitMesh | SplitVote |
|--------|---------|-----------|
| Users | ~5,200 total · ~780 weekly active | ~2,300 registered |
| Activity | ~140 paying (freemium) | ~9,400 polls · ~31,000 votes |
| Revenue | ~€1,150 MRR | Free today, Pro tier planned |
| Other | App Store rating 4.6 | — |

**Social presence**

| X | LinkedIn | Instagram | Newsletter | YouTube | IndieHackers | Reddit |
|---|----------|-----------|------------|---------|--------------|--------|
| ~1,850 | ~2,600 | ~1,200 | ~640 | ~180 | active | modest |

---

## Repository index

Every folder, with a relative link to the key files inside it.

### Root
- [`README.md`](README.md) — this file. The front door.
- [`CLAUDE.md`](CLAUDE.md) — operating manual for Claude Code + brand quick-reference.

### `brand/` — who we are and how we sound
- [`mission.md`](brand/mission.md) · [`vision.md`](brand/vision.md) · [`values.md`](brand/values.md) · [`personality.md`](brand/personality.md)
- [`voice.md`](brand/voice.md) · [`tone.md`](brand/tone.md) · [`writing-style.md`](brand/writing-style.md)
- [`positioning.md`](brand/positioning.md) · [`audience.md`](brand/audience.md)

### `products/` — the marketing lens on what we ship
- [`fitmesh.md`](products/fitmesh.md) · [`splitvote.md`](products/splitvote.md)

### `content/` — per-platform playbooks
- [`instagram.md`](content/instagram.md) · [`linkedin.md`](content/linkedin.md) · [`x.md`](content/x.md) · [`reddit.md`](content/reddit.md) · [`indiehackers.md`](content/indiehackers.md) · [`youtube.md`](content/youtube.md) · [`newsletter.md`](content/newsletter.md)
- [`frameworks.md`](content/frameworks.md) — reusable content frameworks (HPSLC, Before/After, and more)

### `calendar/` — what's planned, what's an idea, what shipped
- [`content-calendar.md`](calendar/content-calendar.md) · [`ideas.md`](calendar/ideas.md) · [`published.md`](calendar/published.md)

### `research/` — what the Research Agent gathers
- [`competitors.md`](research/competitors.md) · [`wearables.md`](research/wearables.md) · [`ai.md`](research/ai.md) · [`health.md`](research/health.md) · [`creator-analysis.md`](research/creator-analysis.md)

### `analytics/` — the numbers
- [`metrics.md`](analytics/metrics.md) · [`growth.md`](analytics/growth.md) · [`instagram.md`](analytics/instagram.md) · [`linkedin.md`](analytics/linkedin.md)

### `agents/` — the five AI marketing agents
- [`research-agent.md`](agents/research-agent.md) · [`strategy-agent.md`](agents/strategy-agent.md) · [`copywriter-agent.md`](agents/copywriter-agent.md) · [`community-agent.md`](agents/community-agent.md) · [`analytics-agent.md`](agents/analytics-agent.md)

### `prompts/` — runnable prompts for the loop
- [`daily.md`](prompts/daily.md) · [`weekly.md`](prompts/weekly.md) · [`monthly.md`](prompts/monthly.md) · [`launch.md`](prompts/launch.md)
- [`reel.md`](prompts/reel.md) · [`carousel.md`](prompts/carousel.md) · [`story.md`](prompts/story.md)

### `automation/` — the operating rhythm
- [`workflow.md`](automation/workflow.md) · [`daily-checklist.md`](automation/daily-checklist.md) · [`weekly-review.md`](automation/weekly-review.md)

### `knowledge/` — the reference desk
- [`company.md`](knowledge/company.md) · [`timeline.md`](knowledge/timeline.md) · [`faq.md`](knowledge/faq.md) · [`future.md`](knowledge/future.md)

### `assets/` — brand assets
- [`brand-kit.md`](assets/brand-kit.md)

### `memory/` — what the system has learned
- [`README.md`](memory/README.md) · [`learnings.md`](memory/learnings.md) · [`failed-ideas.md`](memory/failed-ideas.md) · [`viral-posts.md`](memory/viral-posts.md) · [`community-feedback.md`](memory/community-feedback.md) · [`launches.md`](memory/launches.md)

---

## Philosophy — from noise to signal

Most marketing advice optimizes for spikes: the viral post, the launch-day peak, the number that looks good for a week. This repo optimizes for the opposite. Long-term brand equity compounds; short-term hype decays.

The name says it. *Fosforonero* — from the Italian *avere fosforo* (to be sharp) and *nero* (black). Two readings, both true: black phosphorus, a cutting-edge semiconductor, and phosphorus that glows in the dark. **Quiet intelligence that gives off light.** Build calmly, think sharply, ship in the open.

So the rules here are simple. Say the true, useful thing plainly. Ship small and often. Build in public with real numbers and real failures. Respect the reader — no dark patterns, no fake urgency, no engagement-bait. Health content is informational, never medical advice. And write like you're explaining something to a smart friend over coffee: analogy first, then a concrete example, then the mechanism.

Do that consistently, across the platforms in [`content/`](content/), through the loop in [`agents/`](agents/), and the signal wins.

**Build quietly. Think sharply.**
