# Workflow — the Social OS operating loop

> Purpose: the end-to-end operating workflow for running Social OS with Claude Code — the agent loop, how a real day runs, and how the pieces connect. This is the operating system that turns founder facts into audience-facing growth. *From noise to signal.*

## Related

- [Daily checklist](daily-checklist.md)
- [Weekly review](weekly-review.md)
- [CLAUDE.md](../CLAUDE.md) — operating manual for Claude Code
- [Research Agent](../agents/research-agent.md) · [Strategy Agent](../agents/strategy-agent.md) · [Copywriter Agent](../agents/copywriter-agent.md) · [Community Agent](../agents/community-agent.md) · [Analytics Agent](../agents/analytics-agent.md)
- [Daily prompt](../prompts/daily.md) · [Weekly prompt](../prompts/weekly.md) · [Monthly prompt](../prompts/monthly.md)
- [Content calendar](../calendar/content-calendar.md) · [Ideas bank](../calendar/ideas.md) · [Published log](../calendar/published.md)
- [Memory README](../memory/README.md) · [Learnings](../memory/learnings.md)

---

## The one-line version

Research finds signal in the noise → Strategy picks the bets → Copywriter writes them in voice → I publish → Community shows up for other people → Analytics tells the truth about what worked → Memory remembers it → and that memory feeds back into Strategy. That loop, run daily, is the whole machine.

The point of the loop isn't volume. It's compounding. Each pass makes the next pass smarter because the memory files get better. A day of Social OS should leave the repo slightly wiser than it found it.

---

## Where the facts come from (the two-repo boundary)

Social OS is the **marketing brain**. It does not invent product truth. Deep facts — roadmap, decisions, real numbers, what's actually shipping — live in **personal-os**, the founder memory. That's the upstream source of truth.

- **personal-os** decides *what's true*. When the roadmap or a decision changes there, this repo refreshes to match.
- **social-os** decides *how to say it* — the angle, the story, the CTA, the platform.

So the loop below always starts one step earlier than it looks: before Research runs, the founder facts it reasons over are the ones personal-os already made true. If a doc here needs a deep product fact, the phrase is always "source of truth: personal-os" — never a broken relative link, because it's a separate repo.

---

## The agent loop (diagram)

Five agents, one direction of travel, one feedback edge that closes the loop.

```
                          ┌─────────────────────────────┐
                          │   personal-os (upstream)     │
                          │   founder facts · roadmap    │
                          │   decisions · real numbers   │
                          └──────────────┬──────────────┘
                                         │ facts in
                                         ▼
        ┌───────────────────────────────────────────────────────────┐
        │                                                             │
        │   1. RESEARCH ──► 2. STRATEGY ──► 3. COPYWRITER ──► PUBLISH │
        │   trends,          prioritized     posts, reels,     (me,   │
        │   competitors      opportunities   threads, IT/EN    hand   │
        │   dated reports    → calendar      in canon voice    on     │
        │                                                    keys)    │
        │        ▲                                              │     │
        │        │                                              ▼     │
        │        │                                    4. COMMUNITY    │
        │        │                                    (daily) engage, │
        │        │                                    reply, show up  │
        │        │                                              │     │
        │   6. MEMORY ◄──────── 5. ANALYTICS (weekly) ◄─────────┘     │
        │   learnings,          winners/losers,                       │
        │   viral posts,        proposals,                            │
        │   failed ideas        updates memory                        │
        │                                                             │
        └───────────────────────────────────────────────────────────┘
                     │
                     └──► Memory feeds back into STRATEGY (the loop closes)
```

Read the edges out loud: Research feeds Strategy. Strategy feeds Copywriter. Copywriter feeds the publish step, which is me. Community runs every day off what got published. Analytics runs weekly on what everything did. Analytics writes to Memory. Memory feeds Strategy on the next pass. That last edge is the whole reason this is a *system* and not a content mill.

---

## The five agents, in plain terms

Full specs live in `/agents`. Here's the role each one plays in the loop and what it hands off.

### 1. Research Agent → dated reports
Finds trends and analyzes competitors across Reddit, Hacker News, Product Hunt, IndieHackers, X, and the wearable/health + AI landscapes. Output is a **dated report** — not opinions, observations with sources. It writes into `research/` (competitors, wearables, ai, health, creator-analysis).

- **Input:** yesterday's signal, the platforms it watches, open questions from Strategy.
- **Output:** "here's what's moving this week, here's who's doing it, here's the gap."
- **Hands off to:** Strategy.

### 2. Strategy Agent → prioritized opportunities
Turns raw research into a ranked list of content bets. It doesn't write posts — it decides *which* posts are worth writing, matches them to pillars and platforms, and feeds the calendar. This is where taste and focus live.

- **Input:** Research reports + Memory (what worked last time) + the pillar weights.
- **Output:** a short, prioritized list of opportunities with the angle and the platform named.
- **Hands off to:** Copywriter, via the [content calendar](../calendar/content-calendar.md).

### 3. Copywriter Agent → finished drafts
Generates the actual artifacts — threads, carousels, reels scripts, stories, LinkedIn posts, Reddit posts, newsletters, blog articles — always in canon voice, bilingual where the platform calls for it (EN global, IT local). It pulls voice rules from `brand/` and frameworks from `content/frameworks.md`.

- **Input:** a prioritized opportunity + the voice/tone/style docs + the framework to use.
- **Output:** publish-ready drafts, one job per post, one soft honest CTA each.
- **Hands off to:** me, for the publish step.

### 4. Community Agent → daily engagement plan
The one that runs every single day. Tells me which creators to engage, what to comment, which conversations and communities to join. Reciprocity-first — I show up for other people's work before I ask for attention on mine.

- **Input:** the day's published content + the creator-analysis research + relevant subreddits.
- **Output:** a short list: reply here, comment there, join this thread. With the actual angle, not "engage more."
- **Feeds back into:** Community feedback memory, and signals for the next Research pass.

### 5. Analytics Agent → weekly truth
Runs weekly. Reviews performance, flags the winners and the losers honestly, proposes concrete improvements, and updates memory. No vanity metrics. If something flopped, it says so and asks why.

- **Input:** the week's `analytics/` numbers + the published log.
- **Output:** winners/losers, a testable hypothesis for next week, and memory updates.
- **Hands off to:** Memory → Strategy.

### The publish step is mine
The agents draft, plan, and analyze. **I press publish.** That's deliberate. The voice stays honest because a human who owns the brand reads every post before it goes out. Claude Code is the crew; I'm the founder. No auto-posting to platforms without a human in the loop — that's a values line, not a tooling limitation.

---

## Memory: the part that makes it compound

Memory is not a log I keep for tidiness. It's the input that makes next week smarter than this week. Four files carry the weight:

- **[learnings.md](../memory/learnings.md)** — what I now believe, and why, with the number that taught me.
- **[viral-posts.md](../memory/viral-posts.md)** — the ones that worked, reverse-engineered.
- **[failed-ideas.md](../memory/failed-ideas.md)** — the ones that didn't, so I don't repeat them.
- **[community-feedback.md](../memory/community-feedback.md)** — what real people actually said.

The rule: **nothing gets forgotten silently.** If Analytics finds something, it goes into Memory the same day. If Memory says "we tried this hook three times and it never landed," Strategy respects that. A learning that isn't written down is a learning you'll pay for twice.

---

## How a real day runs with Claude Code

This is the day, not the theory. It's built to fit around actually building two live products (FitMesh, SplitVote) — so it's tight, not sprawling. Morning is roughly 30–45 minutes; evening is 10–15.

### Morning (the make-and-launch block)

I open Claude Code in the repo and run the [daily prompt](../prompts/daily.md). In order:

1. **Research pass.** Claude runs the Research Agent brief: what's moving on X, HN, Reddit, IndieHackers today; anything new from competitors (Apple Health, Doodle, StrawPoll, the usual list). It appends to the relevant `research/` file, dated.
2. **Strategy pass.** Feeds that into the Strategy Agent: given today's signal + Memory + the pillar weights, what are today's 1–3 best bets and on which platform? Output lands in the [content calendar](../calendar/content-calendar.md).
3. **Copywriter pass.** For each bet, draft the artifact in voice — an X thread, a LinkedIn post (EN or IT), an IG carousel outline, a story. One idea, one audience, one soft CTA per post.
4. **I read every draft.** Edit for truth and voice. Kill anything that smells like hype. Then I publish by hand and move each item to [published.md](../calendar/published.md).
5. **Community prep.** Run the Community Agent: today's reciprocity list — three to five specific places to show up for other makers, with the actual comment angle.
6. **Set the day's CTA.** One honest ask across the day (follow the build / try FitMesh / try SplitVote / reply with your take). Never manipulative, never "comment YES."

### Through the day (async, light)
Reply to the conversations Community flagged. Answer DMs. Note anything worth remembering — a good question, a sharp piece of feedback — straight into [community-feedback.md](../memory/community-feedback.md). Don't let a good signal evaporate.

### Evening (the capture block)
Short and honest. Run the evening part of the [daily prompt](../prompts/daily.md):

1. **Review the day's numbers.** What got posted, what moved. Not a deep dive — a glance.
2. **Capture learnings.** One or two lines into [learnings.md](../memory/learnings.md). "The FitMesh 'insights not numbers' angle out-performed the feature list — again." With the number.
3. **Update memory.** Winners go to [viral-posts.md](../memory/viral-posts.md), duds to [failed-ideas.md](../memory/failed-ideas.md).
4. **Tee up tomorrow.** Leave one open question for tomorrow's Research pass so it starts warm.

The full checkbox version is in [daily-checklist.md](daily-checklist.md).

---

## The weekly and monthly rhythm on top of the day

The daily loop is the engine. Two slower cycles keep it pointed the right way.

- **Weekly** — run the [weekly prompt](../prompts/weekly.md) and the [weekly review](weekly-review.md). Analytics does its real pass: winners/losers, next week's calendar, ship the newsletter (the owned home — EN primary, weekly "signal" digest), and post a public "week in review." Update the growth numbers in `analytics/`.
- **Monthly** — run the [monthly prompt](../prompts/monthly.md). Step back: metric trends across the month, strategy adjustments, and a **roadmap-to-marketing sync with personal-os** — because if the product truth moved upstream, the marketing lens has to move with it. This is where the bigger bets get made.

---

## What "good" looks like (so the loop stays honest)

The loop can run and still drift. These are the guardrails baked into every pass:

- **Clarity over hype.** Say the true, useful thing plainly. If a draft needs a superlative to work, the draft is wrong.
- **Ship small, ship often.** A modest post today beats a perfect post next week. Momentum compounds; spikes don't.
- **Build in public, tastefully.** Real numbers, real failures — with a point. The [baseline snapshot](#baseline-snapshot) below is the kind of number we share honestly.
- **Long-term over short-term.** Optimize for brand equity that compounds, never for a viral spike that fades by Friday.
- **Health content is informational, not medical advice.** Anything touching FitMesh's domain carries a light "not medical advice" note. Hard rule, no exceptions.

---

## Baseline snapshot

*Baseline snapshot — replace with live figures at each review. As of 2026-07-01.*

**Products**
- **FitMesh** (live, launched Nov 2024): ~5,200 total users · ~780 weekly active · ~140 paying · ~€1,150 MRR · App Store 4.6. One-liner: *FitMesh unifies the data from all your wearables into one clear, private, actionable health picture.*
- **SplitVote** (live, launched Feb 2026): ~9,400 polls created · ~31,000 votes cast · ~2,300 registered users · free today, Pro tier planned. One-liner: *SplitVote turns messy group opinions into one fair, fast decision.*

**Social presence**
- X ~1,850 · LinkedIn ~2,600 · Instagram ~1,200 · Newsletter ~640 · YouTube ~180 · IndieHackers active · Reddit modest.

Both products share the through-line, and so does this repo: **fragmented signals → clarity and action.** Scattered health data → one picture. Scattered opinions → one decision. Scattered founder noise → a documented, useful story. That's the thesis, and the loop above is how we live it. *Build quietly. Think sharply.*
