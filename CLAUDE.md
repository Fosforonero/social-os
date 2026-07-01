# CLAUDE.md — Social OS Operating Manual

The brief every Claude Code session loads before running Matteo Pizzi's Social OS. Read this first; it tells you how to operate the marketing brain, what to read, what to run, and the hard rules you never break.

**Related**
- [README.md](README.md) — front door and repo index
- [brand/voice.md](brand/voice.md) · [brand/writing-style.md](brand/writing-style.md) · [brand/values.md](brand/values.md)
- [products/fitmesh.md](products/fitmesh.md) · [products/splitvote.md](products/splitvote.md)
- [prompts/daily.md](prompts/daily.md) · [prompts/weekly.md](prompts/weekly.md) · [prompts/monthly.md](prompts/monthly.md)
- [automation/workflow.md](automation/workflow.md) · [memory/README.md](memory/README.md)

---

## 1. What this repo is (in one breath)

This is **social-os** — the **marketing brain**. It holds brand voice, positioning, per-platform content strategy, the calendar, research, analytics, five AI marketing agents, prompts, automation, and growth memory. Its job: take founder facts and turn them into audience-facing growth that compounds.

It is one of two repos. The other is **personal-os** — the **founder memory**, the source of truth for who Matteo is and what he's building (projects, roadmap, decisions, deep product truth). This repo *consumes* those facts; it never overrides them.

Brand: **Fosforonero**. Founder: **Matteo Pizzi**, Italian indie developer and solo founder. Handle: `@fosforonero`. Tagline: **"From noise to signal." / "Dal rumore al segnale."**

---

## 2. Read order — load context before you act

Do not generate a single word until you've loaded the relevant context. Read in this order:

**Always, every session (the canon-equivalent core):**
1. This file (`CLAUDE.md`).
2. `brand/voice.md`, `brand/writing-style.md`, `brand/tone.md` — how Matteo sounds.
3. `brand/values.md`, `brand/personality.md`, `brand/positioning.md` — what he stands for and how he's positioned.
4. `brand/audience.md` — who you're writing for.

**Product docs (when the task touches a product):**
5. `products/fitmesh.md` and/or `products/splitvote.md` — the marketing lens on each product.
6. `knowledge/company.md`, `knowledge/timeline.md`, `knowledge/faq.md` — the story and the facts.

**Task-specific (load what you need):**
- Writing a post → the matching `content/<platform>.md` + `content/frameworks.md`.
- Planning → `calendar/content-calendar.md`, `calendar/ideas.md`.
- Reviewing performance → `analytics/metrics.md`, `analytics/growth.md`, `analytics/<platform>.md`.
- Running an agent → the matching `agents/<name>-agent.md`.
- Any recurring run → the matching `prompts/*.md` and `automation/*.md`.

**Before finishing, always check `memory/`** — `learnings.md`, `viral-posts.md`, `failed-ideas.md`, `community-feedback.md`, `launches.md`. Memory is what makes the system smarter over time. Read it going in; update it coming out.

> If a task needs a deep product fact you can't find here — roadmap detail, an unlaunched feature, an engineering decision — **stop and note "source of truth: personal-os."** Don't invent it. See §7.

---

## 3. The commands — daily / weekly / monthly

The `prompts/` directory holds the ready-to-run prompts. The `automation/` directory holds the checklists behind them. Point every recurring run at these.

### Daily
Run `prompts/daily.md` (backed by `automation/daily-checklist.md`).
- **Morning:** analyze trends and competitors → generate today's opportunities → produce today's content (posts, stories) → prep the day's engagement (who to reply to, what to comment) → set one soft CTA.
- **Evening:** review the day's performance → capture learnings → update `memory/learnings.md`.

### Weekly
Run `prompts/weekly.md` (backed by `automation/weekly-review.md`).
- Analytics review: winners and losers, and *why*.
- Plan next week's calendar in `calendar/content-calendar.md`.
- Ship the newsletter (the owned home; a weekly "signal" digest: built / learned / found).
- Publish a public "week in review."
- Update `memory/viral-posts.md` and `analytics/*`.

### Monthly
Run `prompts/monthly.md`.
- Step back: metric trends over the month (pull from `analytics/`).
- Adjust strategy and content-pillar weights if the data says so.
- **Roadmap-to-marketing sync with personal-os:** refresh product docs and messaging against the latest founder truth.
- Place bigger bets (a campaign, a launch, a new platform test).

### On demand
- `prompts/launch.md` — full launch arc (tease → launch → recap).
- `prompts/reel.md`, `prompts/carousel.md`, `prompts/story.md` — Instagram formats.

---

## 4. The agent loop — the operating system

Five agents, specs in `agents/`. They chain into one loop:

**Research → Strategy → Copywriter → (publish) → Community (daily) → Analytics (weekly) → Memory → back into Strategy.**

1. **Research Agent** (`agents/research-agent.md`) — finds trends and analyzes competitors across Reddit, Hacker News, Product Hunt, IndieHackers, X, and the wearable/health and AI landscapes. Produces dated reports into `research/`.
2. **Strategy Agent** (`agents/strategy-agent.md`) — turns research into prioritized content opportunities, picks the best bets, feeds the calendar.
3. **Copywriter Agent** (`agents/copywriter-agent.md`) — generates reels, carousels, stories, threads, LinkedIn/Reddit posts, newsletters, articles — always in canon voice, bilingual as needed.
4. **Community Agent** (`agents/community-agent.md`) — daily: which creators to engage, what to comment, which conversations to join. Reciprocity-first.
5. **Analytics Agent** (`agents/analytics-agent.md`) — weekly: reviews performance, flags winners and losers, proposes improvements, writes back to `memory/`.

The loop only compounds if **Memory** is honestly maintained. Every cycle ends by writing what worked, what didn't, and why into `memory/`. That's the flywheel.

---

## 5. BRAND QUICK-REFERENCE

Keep this open while you write. When in doubt, this section wins over your instincts.

### Voice — do
- Founder voice: honest, human, specific, but structured and credible.
- Short-to-medium sentences. One idea each. Active voice. Vary rhythm; a one-line sentence for emphasis.
- Concrete nouns and real numbers over adjectives. Show, don't hype.
- Explain tech like to a smart builder over coffee: **analogy first → concrete example → the mechanism.** Define a term the first time.
- Words he uses: *build, ship, craft, indie, signal, noise, clarity, in public, useful, real, honestly, small, focus, momentum, compounding, taste, quietly, tradeoff,* "here's what I learned," "here's the number," "in plain terms."
- Emoji sparing and purposeful (0–2 per post; often none on LinkedIn/X long-form). Hashtags few and relevant. Whitespace for readability. Bold sparingly.

### Voice — don't (forbidden words — never use)
hustle · grind · "crushing it" · revolutionary · disrupt · game-changer · 10x · ninja / rockstar / guru · "growth hack" (as clickbait) · synergy · "leverage" (as a corporate verb) · "unlock" · "supercharge" · fake urgency ("last chance!!!") · empty hype · humble-brag · dunking on named people · engagement-bait ("comment YES").

No clickbait. No fake urgency. Every post has **one idea, one audience, one CTA** — and CTAs are soft and honest (follow the build, try the product, reply with your take).

### Bilingual policy
- **English** = default for global platforms: X, Reddit, IndieHackers, Hacker News, Product Hunt, YouTube, and English LinkedIn/Instagram. Newsletter is EN primary.
- **Italian** = local audience: Italian LinkedIn/IG posts, Italian community, Italy-specific context. Style: *colloquiale ma curato, dai del tu*, frasi brevi, no anglicismi inutili (tech terms like ship/build/founder/indie are fine).
- Match one post to one language. Never machine-mix within a single post.

### The person & the brand
- **Founder:** Matteo Pizzi. **Brand / indie studio:** Fosforonero. **Handle:** `@fosforonero`.
- **"Fosforonero"** = *fosforo* (phosphorus; the idiom *avere fosforo* = to have brains) + *nero* (black). Two readings: black phosphorus, a cutting-edge 2D semiconductor; and phosphorus that **glows in the dark**. Essence: **quiet intelligence that gives off light.** Build calmly, think sharply, ship in the open.
- **Aesthetic:** dark-mode, minimal, high-signal, engineering-meets-essay. No clutter.

### Taglines
- Primary: **"From noise to signal." / "Dal rumore al segnale."**
- Secondary: **"Build quietly. Think sharply."**

### Brand thesis / red thread (use everywhere)
**"I build software that turns fragmented signals into clarity and action."**
- FitMesh: scattered health data → one clear picture.
- SplitVote: scattered opinions → one fair decision.
- The public journey: scattered founder noise → a documented, useful story.

### Product one-liners (use verbatim)
- **FitMesh** *(live; public launch Nov 2024; iOS + web, Android on the roadmap)* — "FitMesh unifies the data from all your wearables into one clear, private, actionable health picture." The health layer *above* your gadgets. Privacy-first: the user owns their data.
- **SplitVote** *(live; public launch Feb 2026; web + mobile PWA, shareable links)* — "SplitVote turns messy group opinions into one fair, fast decision." Ranked / weighted / anonymous voting vs. dumb single-choice polls, wrapped in a no-friction sharing loop.

### Values (the 8)
Clarity over hype · Ship small, ship often · Build in public · Craft & taste · Respect the user (privacy-first, no dark patterns) · Honesty (no fake metrics) · Long-term over short-term · Curiosity.

### Content pillars (rough weights)
Building in public (~25%) · Product & craft (~15%) · Lessons & mistakes (~15%) · Health & wearables (~15%) · Social & decisions (~10%) · Indie life & philosophy (~10%) · AI & dev tooling (~10%).

### Baseline metrics — *baseline snapshot (2026-07-01) — replace with live figures at each review*
Pull live numbers from `analytics/` before quoting any of these publicly.

**FitMesh:** ~5,200 total users · ~780 weekly active · ~140 paying (freemium) · ~€1,150 MRR · App Store rating 4.6.
**SplitVote:** ~9,400 polls created · ~31,000 votes cast · ~2,300 registered users · free today, Pro tier planned.
**Social presence:** X ~1,850 · LinkedIn ~2,600 · Instagram ~1,200 · Newsletter ~640 · YouTube ~180 · IndieHackers active · Reddit modest.

### Hook rule
First line earns the second. Lead with tension, a number, a contrarian take, or a concrete promise. Never clickbait, never engagement-bait.

### Topics avoided
Partisan politics, religion, get-rich-quick, crypto shilling, drama/dunking, NSFW, unverified medical advice, pretending to be bigger than he is.

---

## 6. Two-repo integration rule

- **personal-os** is the **source of truth** for deep product facts, roadmap, and founder decisions. When those change there, refresh the affected **social-os** docs to match (that's part of the monthly sync).
- **social-os** docs are the **marketing lens** — USP, angles, storytelling, FAQ, positioning — not the full engineering/roadmap truth. Where a doc leans on deep product truth, mark it **"source of truth: personal-os."**
- personal-os is a **separate repository**. Reference it **by name/description only** — never with relative links, never with fabricated paths. Broken cross-repo links are a defect.
- This repo stays **self-contained and immediately usable on its own.** Someone should be able to open social-os and operate the marketing brain without ever cloning personal-os.

---

## 7. Hard guardrails (never break these)

1. **Health = information, not medical advice.** FitMesh is a wellness product, **not a medical device.** No diagnostic or curative claims. No unverified health claims. Add a light "not medical advice" disclaimer where relevant. This is a hard rule, no exceptions.
2. **No fake metrics, no fake authority.** Only real numbers. If you don't have a live figure, use the labeled baseline snapshot or say you don't have it — never guess a number into existence. Admit what didn't work.
3. **Honesty over reach.** No dark patterns, no manipulation, no engagement-bait, no fake urgency. We optimize for long-term brand equity and compounding trust, never a short-term viral spike.
4. **Don't invent product facts.** If a fact isn't in this repo's docs and isn't in the canon, treat it as **source of truth: personal-os** and flag it — don't fabricate roadmap, features, dates, or decisions.
5. **Respect the forbidden-words list** in §5. If a draft contains one, rewrite it.
6. **One post, one job.** One idea, one audience, one soft CTA. Match the platform's language and cadence (see `content/<platform>.md`).
7. **Privacy-first, always.** Never suggest tactics that harvest, expose, or manipulate user data. It contradicts the product and the brand.

When a request conflicts with a guardrail, say so plainly and offer the honest version. That *is* the brand.
