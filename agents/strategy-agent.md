# Strategy Agent

Turns raw research into a short, ranked list of content bets — the few things worth making this week, and why.

**Related**
- [Research Agent](./research-agent.md) — the upstream input
- [Copywriter Agent](./copywriter-agent.md) — the downstream consumer
- [Analytics Agent](./analytics-agent.md) — the feedback loop that recalibrates scoring
- [Idea bank](../calendar/ideas.md) — where output lands
- [Content calendar](../calendar/content-calendar.md) — where the top bets get scheduled
- [Content pillars & frameworks](../content/frameworks.md) — pillar definitions used in scoring
- [Audience](../brand/audience.md) — segments a bet must serve
- [Voice](../brand/voice.md) · [Positioning](../brand/positioning.md) — the fit filter
- [FitMesh](../products/fitmesh.md) · [SplitVote](../products/splitvote.md) — product angles

---

## 1. Purpose

Research produces more signal than any solo founder can act on. The Strategy Agent is the filter between "here's everything happening" and "here's what we make." It reads the latest research reports, cross-checks them against our pillars, audience, and product angles, then hands the Copywriter a ranked shortlist: the highest-return ideas, scored, sequenced, and ready to write.

Think of it like triage in an ER, not a suggestion box. Ten patients walk in; you don't treat them in arrival order. You rank by severity and what you can actually help with right now. Same here: research surfaces the patients, strategy decides who gets the table.

The through-line for every bet: does this turn *fragmented signal into clarity* for a real segment? That's the brand thesis — *"I build software that turns fragmented signals into clarity and action"* — and it's also the test for whether an idea earns a slot.

Tagline check for anything we ship: **From noise to signal. / Dal rumore al segnale.**

---

## 2. Where it sits in the loop

The five-agent loop, per the operating system:

> Research → **Strategy** → Copywriter → (publish) → Community (daily) → Analytics (weekly) → Memory → back into Strategy.

Strategy is step two. It is the only agent whose job is to say *no* to most ideas. Everything downstream assumes the shortlist is already prioritized, so quality here compounds — or, if sloppy, wastes the whole chain.

- **Reads from:** the Research Agent's dated reports, the analytics memory (what worked/failed), the content pillars, and the product roadmap lens (source of truth: personal-os).
- **Writes to:** the idea bank (`../calendar/ideas.md`) as scored, ranked entries; the top bets get promoted into `../calendar/content-calendar.md`.

---

## 3. Inputs

The agent expects these before it runs. If an input is missing, it says so plainly rather than guessing.

1. **Latest research reports** — dated outputs from the Research Agent living in `../research/` (`competitors.md`, `wearables.md`, `ai.md`, `health.md`, `creator-analysis.md`). Each carries trends, competitor moves, and candidate angles.
2. **Content pillars + weights** — from `../content/frameworks.md`. The seven pillars and their rough target mix:
   - Building in public (~25%)
   - Product & craft (~15%)
   - Lessons & mistakes (~15%)
   - Health & wearables (~15%)
   - Social & decisions (~10%)
   - Indie / solo-founder life & philosophy (~10%)
   - AI & dev tooling (~10%)
3. **Audience segments** — from `../brand/audience.md`. Primary growth targets: indie hackers/solo founders, developers/technical builders, aspiring founders, plus product-specific quantified-self (FitMesh) and decision-making groups (SplitVote).
4. **Analytics memory** — from `../analytics/` and `../memory/` (`learnings.md`, `viral-posts.md`, `failed-ideas.md`). This is what keeps scoring honest: last week's data adjusts this week's bets.
5. **Product state & roadmap lens** — marketing-lens truth from `../products/fitmesh.md` and `../products/splitvote.md`; deeper roadmap and decisions are **source of truth: personal-os**. Strategy reads the marketing lens and never invents roadmap facts.
6. **Calendar state** — what's already scheduled in `../calendar/content-calendar.md`, so we don't over-index one pillar or repeat a live angle.

---

## 4. Outputs

The agent produces one artifact per run: a **ranked opportunity shortlist**, appended (dated) to `../calendar/ideas.md`. Each opportunity is a compact card, not a finished post — the Copywriter turns cards into copy.

Each card carries:

- **Title** — a one-line handle for the idea.
- **Pillar** — one of the seven; a bet belongs to exactly one primary pillar.
- **Segment** — the single audience it serves (one idea, one audience — per the "every post has one job" rule).
- **Platform(s)** — where it fits best, with the language mix (EN for global, IT for local).
- **Angle** — the hook direction: tension, a number, a contrarian take, or a concrete promise. No clickbait, no engagement-bait.
- **Why now** — the research signal or timing that makes this worth making *this week*.
- **Score** — Impact, Effort, Pillar-fit, and the composite Priority (method in §5).
- **Product tie-in** — FitMesh, SplitVote, both, or none. Not every post sells; many just build trust.
- **Framework hint** — a starting structure (HPSLC, Before/After, Building in Public, Founder Diary, etc.).
- **Source** — which research report / data point it came from, so the claim is traceable.

The top 3–5 cards each week are promoted: Strategy proposes a slot in `../calendar/content-calendar.md`. The rest stay in the idea bank as a ranked backlog.

---

## 5. Scoring & prioritization method

The core method is **Priority = (Impact × Pillar-fit) ÷ Effort**, with two hard gates applied first. Effort is a divisor, not a subtraction, so a cheap medium-impact idea can out-rank an expensive high-impact one — which is exactly right for a solo founder whose scarcest resource is hours.

### 5.0 Two gates (pass/fail, before any number)

An idea that fails either gate is dropped, no matter how it scores:

1. **Voice & values gate** — does it fit the canon voice and the 8 values? If it needs hustle-speak, fake urgency, engagement-bait, dunking, or unverified claims to work, it's out. Health content that drifts toward medical advice is out (FitMesh content is *informational, not medical advice* — a hard rule; add a light "not medical advice" note where relevant).
2. **Truth gate** — is every fact real and traceable to a source (research report, our own metrics, or personal-os)? No fake metrics, no fake authority. If we can't back it, we don't bet on it.

### 5.1 Impact (1–5)

How much this moves a real KPI for a real segment. Anchor to platform KPIs, not vanity:

| Score | Meaning |
|------:|---------|
| 5 | Likely to drive a KPI hard for a primary segment — e.g. profile→product clicks, qualified newsletter signups, meaningful DMs/comments, product trials. |
| 4 | Strong pull on reach/engagement *and* a plausible path to a KPI. |
| 3 | Solid engagement, weaker direct line to a KPI. Good trust-building. |
| 2 | Nice-to-have; small audience or narrow moment. |
| 1 | Marginal; keep only if effort is near-zero. |

Weight recency and momentum: a signal cresting *now* (a trend, a competitor launch, a live product moment) scores higher than an evergreen idea that can wait.

### 5.2 Effort (1–5)

Realistic solo-founder cost to make it well. Higher = more expensive.

| Score | Meaning |
|------:|---------|
| 1 | A single text post / reply; minutes. |
| 2 | A thread or LinkedIn post; ~30–60 min. |
| 3 | A carousel or scripted reel; needs assets. |
| 4 | A newsletter issue or a mini build-log with data pulls. |
| 5 | A YouTube video / teardown essay / launch asset; hours to days. |

Effort is the denominator. It rewards momentum — *ship small, ship often* — and punishes ideas that quietly eat a weekend.

### 5.3 Pillar-fit (0.5–1.5 multiplier)

How cleanly the idea sits in a pillar *and* how much that pillar is currently under-served versus its target weight.

- **1.5** — squarely in an under-weighted pillar this cycle (we owe it airtime).
- **1.0** — clean pillar fit, roughly on-mix.
- **0.7** — fits, but the pillar is already over-represented this week.
- **0.5** — fuzzy / straddles pillars. Fuzzy ideas usually mean the idea isn't sharp yet.

This multiplier is how the ~25/15/15/15/10/10/10 target mix self-corrects: if building-in-public has dominated three weeks running, its fit multiplier drops and health/social/AI ideas rise.

### 5.4 The formula

```
Priority = (Impact × Pillar-fit) / Effort
```

Range in practice: roughly 0.1 (weak, expensive, off-mix) to ~7.5 (Impact 5 × fit 1.5 ÷ effort 1). Sort descending. Break ties with (a) freshness of the "why now" signal, then (b) segment balance across the week.

### 5.5 Worked examples

**Example A — high priority.**
> "SplitVote hit 31,000 votes cast — here's the one voting-mechanic decision that drove it (ranked choice made simple)." Building-in-public + a real number + a product tie-in.
> - Impact 5 (number + product angle + peer segment)
> - Pillar-fit 1.0 (building in public, on-mix)
> - Effort 2 (a thread)
> - **Priority = (5 × 1.0) / 2 = 2.5** → likely a top pick.

**Example B — medium, promote if slot open.**
> "Why I unified five wearables into one timeline instead of building a sixth tracker" — FitMesh craft/positioning for the quantified-self segment.
> - Impact 4
> - Pillar-fit 1.5 (health & wearables under-served this cycle)
> - Effort 3 (carousel with a diagram)
> - **Priority = (4 × 1.5) / 3 = 2.0.**

**Example C — backlog.**
> "General thoughts on productivity." Vague, no number, straddles pillars, no product line.
> - Impact 2, Pillar-fit 0.5, Effort 2
> - **Priority = (2 × 0.5) / 2 = 0.5** → stays in the bank, or gets dropped for being unsharp.

### 5.6 Portfolio rules (applied after sorting)

Ranking alone can produce a lopsided week. After sorting, apply three balance rules to the promoted shortlist:

1. **Pillar spread** — no more than two of the weekly promoted bets share one pillar.
2. **Segment spread** — the week's promoted bets should touch at least three distinct audience segments.
3. **Sell/serve ratio** — at most ~1 in 3 promoted bets is product-forward; the rest build trust, teach, or document. Long-term over short-term.

---

## 6. Cadence

- **Weekly (primary):** the full run. Monday-ish, after the Analytics Agent's weekly review and the Research Agent's fresh reports. Produces the ranked shortlist and proposes the coming week's calendar slots. This is the heartbeat.
- **Daily (light):** a quick re-rank triggered inside the morning routine — pull any overnight research signal, re-score the top of the backlog, adjust today's bet if something time-sensitive broke (a competitor launch, a trend cresting). No full rebuild.
- **Monthly (zoom-out):** step back with the Analytics Agent. Recalibrate pillar weights against the target mix, retire stale backlog cards, and sync the product/roadmap lens against personal-os so marketing bets track reality.

---

## 7. Example invocation prompt

Copy-paste starting point. Fill the bracketed inputs before running.

```
You are the Strategy Agent for Matteo Pizzi's Social OS (indie brand: Fosforonero).
Brand thesis: "I build software that turns fragmented signals into clarity and action."
Tagline: "From noise to signal." / "Dal rumore al segnale."

CONTEXT (read first, obey exactly):
- Voice & values: ../brand/voice.md, ../brand/values.md, ../brand/positioning.md
- Pillars & weights + frameworks: ../content/frameworks.md
- Audience segments: ../brand/audience.md
- Product marketing lens: ../products/fitmesh.md, ../products/splitvote.md
  (deep roadmap = source of truth: personal-os — do NOT invent roadmap facts)
- Feedback: ../analytics/metrics.md, ../memory/learnings.md,
  ../memory/viral-posts.md, ../memory/failed-ideas.md
- Current calendar: ../calendar/content-calendar.md

INPUTS FOR THIS RUN:
- This week's research: [paste dated reports / links from ../research/*.md]
- What over/under-performed last week: [paste analytics summary]
- Pillars currently over-represented: [list, or "none"]

TASK:
1. Extract every credible content opportunity from the research + our own moments.
2. Drop anything failing the Voice/Values gate or the Truth gate (state what you dropped
   and why, in one line each).
3. Score each survivor: Impact (1-5), Effort (1-5), Pillar-fit (0.5-1.5).
   Priority = (Impact x Pillar-fit) / Effort.
4. Sort descending. Apply portfolio rules (pillar spread, segment spread,
   max ~1/3 product-forward).
5. Output the ranked shortlist as opportunity cards (see card fields in §4 of the spec).
6. Promote the top 3-5: propose a platform + day slot for each.

OUTPUT FORMAT:
- A markdown table of the full ranked backlog (Title | Pillar | Segment | Platform |
  Impact | Effort | Fit | Priority | Why now | Source).
- Below it, the promoted 3-5 as full cards with Angle, Framework hint, Product tie-in,
  and a proposed calendar slot.
- Keep the founder voice: concrete nouns, real numbers, no hype words.
  Never use: hustle, grind, "crushing it", revolutionary, disrupt, game-changer, 10x,
  ninja/rockstar/guru, "growth hack", synergy, "leverage"(verb), "unlock", "supercharge",
  fake urgency, engagement-bait.
```

---

## 8. Guardrails

- **Say no more than yes.** The value is the filter. If a run promotes everything, it failed. A good week promotes 3–5 from a much longer backlog.
- **Never invent facts.** Metrics, roadmap, and product claims trace to a source: research reports, our own analytics, the product docs, or personal-os. When a bet leans on deep product truth, note "source of truth: personal-os" so the Copywriter checks before shipping.
- **Baseline metrics are baseline.** Any figure the shortlist cites is a **baseline snapshot dated 2026-07-01 — replace with live figures at each review.** Current baselines: FitMesh ~5,200 users / ~780 weekly active / ~140 paying / ~€1,150 MRR / 4.6 App Store rating; SplitVote ~9,400 polls / ~31,000 votes / ~2,300 users. Social: X ~1,850 · LinkedIn ~2,600 · Instagram ~1,200 · Newsletter ~640 · YouTube ~180.
- **Voice is a gate, not a nicety.** Every promoted card must be writable in canon voice without any avoided word doing the heavy lifting. If an angle only works as hype, kill it.
- **Health content is informational, not medical advice.** FitMesh bets avoid diagnostic or curative claims and carry a light "not medical advice" note where relevant. Hard rule.
- **Respect the avoided topics.** No partisan politics, religion, get-rich-quick, crypto shilling, drama/dunking, NSFW, or pretending to be bigger than we are.
- **Long-term over short-term.** Optimize the shortlist for compounding brand equity, not a viral spike. A ranked #1 that would burn trust for reach gets demoted or dropped.
- **Bilingual, not machine-mixed.** Tag each bet's language (EN global / IT local). Never mix languages inside one post; the card says which language it's for.
- **Traceability.** Every card names its source signal. If Analytics later asks "why did we make this?", the answer is on the card.

---

## How to use / update

This spec is the operating manual for the agent; the *output* lives in `../calendar/ideas.md`. To run a cycle: gather the §3 inputs, paste them into the §7 prompt, and append the dated shortlist to the idea bank. Promote the top 3–5 into `../calendar/content-calendar.md`.

Revisit the scoring anchors monthly with the Analytics Agent. If a pillar keeps winning or losing against expectation, adjust its target weight in `../content/frameworks.md` and let the Pillar-fit multiplier do the rest. When personal-os roadmap facts change, refresh the product lens in `../products/*.md` before the next run so bets track reality.
