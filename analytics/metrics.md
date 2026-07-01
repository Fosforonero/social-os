# Metrics

> The measurement framework for Social OS: the one number that matters, the funnel that feeds it, and what "good" looks like at each stage. From noise to signal — including our own.

**Related**
- [growth.md](./growth.md) — the growth model and experiments that move these numbers
- [analytics/instagram.md](./instagram.md) — Instagram-specific dashboard
- [analytics/linkedin.md](./linkedin.md) — LinkedIn-specific dashboard
- [../agents/analytics-agent.md](../agents/analytics-agent.md) — the agent that reads and updates this file
- [../agents/strategy-agent.md](../agents/strategy-agent.md) — where these numbers turn back into decisions
- [../automation/weekly-review.md](../automation/weekly-review.md) — the ritual that refreshes this file
- [../content/newsletter.md](../content/newsletter.md) — the owned home this funnel feeds into
- [../products/fitmesh.md](../products/fitmesh.md) · [../products/splitvote.md](../products/splitvote.md) — the products at the end of the funnel

---

## Principle: measure the compounding, not the spike

We optimize for long-term brand equity, not viral peaks. A post that gets 200k impressions and zero new subscribers is a bad post. A post that gets 4k impressions and 12 real replies from builders we want in our corner is a good one.

So the rule for this whole file: every metric has to trace, directly or with one clear hop, to the north star. If a number can go up while nothing real gets better, we don't track it as a goal — we track it as diagnostics.

In plain terms: vanity metrics tell you the room is loud. Signal metrics tell you someone actually moved closer to the products.

---

## 1. North-star metric

**North star: Weekly Engaged Reach that converts — measured as _new newsletter subscribers per week_.**

The newsletter is the owned home. Every platform is rented land; the subscriber list is the one asset we keep if a platform changes its rules overnight. New subscribers per week is the cleanest single proxy for "the build-in-public engine is actually compounding," because a subscriber has:

1. seen enough of the work to trust it (top of funnel is working),
2. taken a real action off-platform (mid funnel is working),
3. and opted into the one channel that reliably drives product clicks (bottom of funnel is set up to work).

- **Baseline snapshot — replace with live figures at each review (2026-07-01):** ~640 total subscribers, adding **~18 net new/week**.
- **90-day target:** ~35 net new/week.
- **Guardrail:** open rate stays above 40% and reply rate above 2% while the list grows. Growth that dilutes engagement is not growth — it's a bigger, quieter room.

**Why not MRR as the north star?** MRR is the business's north star and it lives with the products (source of truth: personal-os). Social OS is the marketing brain: its job is to feed qualified attention into the funnel. Subscribers are the metric Social OS actually controls week to week; MRR is the lagging outcome we sanity-check monthly (see §5).

---

## 2. The funnel

One straight line, six stages. Each stage has a single job: move a person one step closer to being a user of FitMesh or SplitVote — or a trusted peer who amplifies the work.

```
REACH        →  someone sees the work
ENGAGEMENT   →  they react to it (like, save, reply, watch)
FOLLOWER     →  they choose to keep seeing it
SUBSCRIBER   →  they move to owned ground (the newsletter)
PRODUCT CLICK→  they click through to FitMesh or SplitVote
USER         →  they sign up / activate in the product
```

Think of it like a river narrowing into a turbine. Reach is the wide, noisy top; each stage is a narrower channel with less water but more force. The north star (subscribers) sits at the hinge — wide enough to grow fast, narrow enough to mean something.

**Two things the funnel is not:**
- It's not a machine for squeezing. CTAs stay soft and honest — follow the build, try the product, reply with your take. We never bait a stage.
- It's not linear for everyone. A peer might jump straight from Reach to a DM. A FitMesh user might arrive from the App Store and never touch social. The funnel is the *dominant path*, not the only one.

---

## 3. Per-stage metrics & definitions

### Stage 1 — Reach

**Definition:** Unique accounts that saw at least one piece of our content in the period. Impressions is the volume; reach is the people.

| Metric | Definition | Type |
|---|---|---|
| Weekly reach (all platforms) | Sum of unique-account reach across X, LinkedIn, Instagram, Reddit, IndieHackers, YouTube | Diagnostic |
| Impressions | Total content views (can exceed reach) | Diagnostic |
| Reach mix | % of reach per platform | Diagnostic |
| Non-follower reach % | Share of reach from accounts that don't yet follow us | **Signal** (discovery is working) |

Reach is diagnostic, not a goal in itself. High reach with a flat follower count means the content traveled but didn't earn a second look. Non-follower reach % is the one reach number worth chasing: it tells us the top of the funnel is actually widening, not just re-serving the same room.

- **Baseline snapshot — replace with live figures (2026-07-01):** ~90k weekly impressions across platforms, ~48k unique weekly reach, non-follower reach ~55%.

### Stage 2 — Engagement

**Definition:** Any deliberate reaction to content. We weight *quality* engagement (saves, shares, replies, watch-through) over *cheap* engagement (a like costs nothing).

| Metric | Definition | Type |
|---|---|---|
| Engagement rate | (all engagements) / reach | Diagnostic |
| Quality engagement rate | (saves + shares + meaningful replies + DMs) / reach | **Signal** |
| Saves & shares | Content someone kept or passed on | **Signal** (durable value) |
| Meaningful replies | Replies with a real point, not "great post" / emoji | **Signal** |
| Watch-through (video) | % of a reel/video watched | Diagnostic |

A save is a vote that the content is useful later. A share is a vote worth staking one's own reputation on. Those two are the truest signals that content matches the "useful, real, high-signal" bar — far more than likes.

- **Baseline snapshot — replace with live figures (2026-07-01):** blended engagement rate ~3.8%, quality engagement rate ~1.1%, ~150 saves/week, ~40 shares/week.

### Stage 3 — Follower

**Definition:** An account that chose to keep seeing the work. Followers are permission to show up in someone's feed again — not a trophy.

| Metric | Definition | Type |
|---|---|---|
| Net new followers/week | Gross new minus lost, per platform and blended | **Signal** |
| Follower growth rate | Net new / starting followers | Diagnostic |
| Reach-to-follow rate | Net new followers / reach | **Signal** (does discovery convert?) |
| Follower quality (spot-check) | Manual sample: are new followers in our audience segments? | Diagnostic |

We watch follower *growth rate*, not follower count. A count is a lagging vanity number; the rate tells us whether the last two weeks of work compounded. Reach-to-follow rate closes the loop with Stage 1: lots of reach that doesn't convert to follows means the profile or the hook, not the reach, is the problem.

- **Baseline snapshot — replace with live figures (2026-07-01):** X ~1,850 · LinkedIn ~2,600 · Instagram ~1,200 · YouTube ~180. Blended net new ~+110/week. Reach-to-follow ~0.23%.

### Stage 4 — Subscriber (the hinge — this is the north star)

**Definition:** Someone on the newsletter list. The move from rented land to owned ground.

| Metric | Definition | Type |
|---|---|---|
| Net new subscribers/week | Confirmed opt-ins minus unsubscribes | **North star** |
| Source attribution | Which platform / post / link drove the subscribe | **Signal** |
| Open rate | Opens / delivered | **Signal** (list health) |
| Click rate | Clicks / delivered | **Signal** |
| Reply rate | Replies / delivered | **Signal** (real relationship) |
| Unsubscribe rate | Unsubs / delivered | Guardrail |

The newsletter is the "signal digest" — built / learned / found, weekly. Its job is to be so useful that opening it is a habit, then to send warm traffic to the products. Open, click, and reply rates are the health check: a growing list with falling opens is a warning that we're widening the mouth of the funnel with the wrong water.

- **Baseline snapshot — replace with live figures (2026-07-01):** ~640 subscribers, ~+18 net new/week, open rate ~44%, click rate ~6.5%, reply rate ~2.3%, unsubscribe ~0.4%.

### Stage 5 — Product click

**Definition:** A click from any owned or social surface to a FitMesh or SplitVote destination (site, App Store, poll link).

| Metric | Definition | Type |
|---|---|---|
| Product clicks/week | Total outbound clicks to product destinations | **Signal** |
| Click source mix | Newsletter vs. profile links vs. in-post links vs. bio | Diagnostic |
| Newsletter → product CTR | Product clicks / newsletter delivered | **Signal** |
| Profile → product rate | Product clicks from profile/bio / profile views | Diagnostic |

This is where marketing hands off to product. We can't fully own what happens after the click (activation lives in the product, source of truth: personal-os), but we own *getting the right people to click.* Click source mix tells us whether the owned channel (newsletter) is pulling its weight versus rented profile links.

- **Baseline snapshot — replace with live figures (2026-07-01):** ~320 product clicks/week (FitMesh ~190, SplitVote ~130). Newsletter → product CTR ~4.2%. Roughly 45% of clicks originate from the newsletter, 35% from profile/bio links, 20% from in-post links.

### Stage 6 — User

**Definition:** Someone who signed up / activated in a product. This is the outcome; deep product analytics (activation, retention, MRR) live in **personal-os** — Social OS tracks the *marketing-attributed slice* only.

| Metric | Definition | Type |
|---|---|---|
| Marketing-attributed signups/week | New product signups traceable to a social/newsletter source | **Signal** |
| Click → signup rate | Signups / product clicks (per product) | Diagnostic |
| Attributed share of new users | Marketing-attributed signups / all new users (from personal-os) | **Signal** |

We stay honest about attribution: we report *marketing-attributed* signups, not total signups, and we cross-check the total against personal-os monthly. Claiming credit for organic App Store traffic would be a fake-metric violation of our own values.

- **Baseline snapshot — replace with live figures (2026-07-01):** ~38 marketing-attributed signups/week (FitMesh ~22, SplitVote ~16). Click → signup ~11%. Marketing-attributed share of new users ~28% (cross-check against personal-os monthly).

---

## 4. Targets

Targets are 90-day horizons from the baseline, set to be ambitious-but-plausible at indie scale. They are not promises to an audience — they're internal aim points. We revise them monthly against reality.

| Stage | Metric | Baseline (2026-07-01) | 90-day target | Guardrail |
|---|---|---|---|---|
| Reach | Non-follower reach % | ~55% | ≥ 60% | Blended reach not falling |
| Engagement | Quality engagement rate | ~1.1% | ≥ 1.6% | Overall ER not dropping |
| Follower | Blended net new/week | ~+110 | ~+200 | Follower quality holds |
| **Subscriber** | **Net new/week (north star)** | **~+18** | **~+35** | **Open rate ≥ 40%** |
| Product click | Product clicks/week | ~320 | ~500 | Newsletter share ≥ 40% |
| User | Marketing-attributed signups/week | ~38 | ~65 | Attribution stays honest |

**Reading the table:** the targets roughly double the north star and product clicks while only lifting reach modestly. That's deliberate — the growth thesis is *better conversion down the funnel*, not *more noise at the top*. We'd rather a tighter river than a wider swamp.

---

## 5. Baseline snapshot

The single source of truth for "where we started." Every metric below is a **baseline snapshot — replace with live figures at each review.** Stamp: **2026-07-01**.

### Funnel snapshot

| Stage | Metric | Value (baseline snapshot — replace with live) |
|---|---|---|
| Reach | Weekly impressions | ~90,000 |
| Reach | Weekly unique reach | ~48,000 |
| Reach | Non-follower reach % | ~55% |
| Engagement | Blended engagement rate | ~3.8% |
| Engagement | Quality engagement rate | ~1.1% |
| Engagement | Saves / week | ~150 |
| Engagement | Shares / week | ~40 |
| Follower | Net new followers / week (blended) | ~+110 |
| Follower | Reach-to-follow rate | ~0.23% |
| Subscriber | Total subscribers | ~640 |
| Subscriber | Net new / week (north star) | ~+18 |
| Subscriber | Open rate | ~44% |
| Subscriber | Click rate | ~6.5% |
| Subscriber | Reply rate | ~2.3% |
| Product click | Product clicks / week | ~320 |
| Product click | Newsletter → product CTR | ~4.2% |
| User | Marketing-attributed signups / week | ~38 |
| User | Click → signup rate | ~11% |

### Audience snapshot (per platform)

| Platform | Following (baseline snapshot — replace with live) | Primary KPI |
|---|---|---|
| X / Twitter | ~1,850 | Follower growth + reply/DM conversations + profile→product clicks |
| LinkedIn | ~2,600 | Impressions, meaningful comments, profile views, inbound |
| Instagram | ~1,200 | Reach, saves, shares, follower growth |
| Newsletter | ~640 | Subscribers, open rate, click rate, replies |
| YouTube | ~180 | Watch time, subs, retention |
| IndieHackers | Active | Milestone engagement, followers, product page traffic |
| Reddit | Modest | Upvotes, comment quality, referral clicks |

### Product snapshot (marketing lens — deep truth in personal-os)

| Product | Key baseline metrics (2026-07-01, replace with live) |
|---|---|
| FitMesh (live, launched Nov 2024) | ~5,200 total users · ~780 weekly active · ~140 paying · ~€1,150 MRR · App Store 4.6 |
| SplitVote (live, launched Feb 2026) | ~9,400 polls created · ~31,000 votes cast · ~2,300 registered users · free today, Pro planned |

> These product figures are the marketing lens. The authoritative product metrics — activation, cohort retention, exact MRR — are the **source of truth: personal-os**. When they change there, refresh this snapshot to match.

---

## 6. Review cadence

Metrics only matter if they're looked at on a rhythm. This mirrors the operating rhythm in the automation docs.

- **Daily (evening, ~10 min):** capture the day's standout numbers and any anomaly. Not a full review — just a pulse. Log surprises to [../memory/learnings.md](../memory/learnings.md); log breakout posts to [../memory/viral-posts.md](../memory/viral-posts.md).
- **Weekly (the main review, ~45 min):** the Analytics Agent refreshes every "replace with live" figure in this file, compares against last week and against target, flags winners and losers, and hands three prioritized moves to the Strategy Agent. This is the beating heart — see [../automation/weekly-review.md](../automation/weekly-review.md) and [growth.md](./growth.md).
- **Monthly (~90 min):** step back to trends over 4 weeks, not weeks in isolation. Re-set the 90-day targets in §4 if reality has moved. Sync marketing-attributed users against total users from personal-os and adjust the attribution honesty check. Review whether the north star is still the right north star.
- **Quarterly:** reassess the funnel definitions themselves. If a stage has stopped being a useful hinge (e.g., a new channel changes the dominant path), redesign it rather than force old definitions.

### How to use / update this file

1. **On each weekly review**, overwrite the values in every table labeled "baseline snapshot — replace with live." Keep the *structure*; change the *numbers*. Update the date stamp in §5 to the review date.
2. **Never delete the baseline.** If you're replacing 2026-07-01 numbers with fresh ones, move the old snapshot into a dated row or a short history note so trends stay legible.
3. **Keep the honesty rule.** No metric goes up because we redefined it. If a definition changes, note the change and the date, and don't compare pre/post-change numbers as if they're the same series.
4. **Signal vs. diagnostic stays fixed.** Diagnostic metrics explain *why* a signal metric moved; they are not goals. Don't promote a vanity number to a target because it's easy to grow.
5. **One north star at a time.** If a review argues for changing the north star, that's a monthly/quarterly decision documented here — not a weekly whim.
