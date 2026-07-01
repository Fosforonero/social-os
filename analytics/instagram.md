# Instagram Analytics Dashboard

Purpose: track what Instagram is actually telling us about reach and trust — reach, saves, shares, follows, profile taps — so the weekly review turns numbers into next week's decisions, not vanity noise.

Related:
- [Instagram strategy](../content/instagram.md)
- [Metrics overview](./metrics.md)
- [Growth log](./growth.md)
- [LinkedIn dashboard](./linkedin.md)
- [Analytics agent spec](../agents/analytics-agent.md)
- [Weekly review](../automation/weekly-review.md)

Tagline for the work: **From noise to signal.** This file exists to keep us on the signal side.

---

## What we track (and why)

Instagram gives you a hundred numbers. We watch six. The rule: track the metrics that predict trust and compounding, not the ones that feel good for an afternoon.

The way to read this: **reach** is how far a post traveled, and the four "quality" signals below tell you *why* it traveled and whether it earned anything durable. A reel with big reach and near-zero saves went viral for the wrong reason. A carousel with modest reach and a high save rate found real people.

| Metric | Plain definition | Why it matters | Rough health band (indie scale) |
|---|---|---|---|
| **Reach** | Unique accounts that saw the post | The denominator. How far the idea traveled. | Growing week over week is the goal; single spikes mean little. |
| **Saves** | People who bookmarked it to return | The strongest signal of *usefulness*. A save = "I want this later." | Aim for save rate ≥ 1.5% of reach on carousels/educational reels. |
| **Shares** | Sends to DMs / stories / other apps | The strongest signal of *spread*. A share = "someone else needs this." | Aim for share rate ≥ 1% of reach; this drives non-follower reach. |
| **Follows from post** | New follows attributed to a specific post | Turns reach into a durable audience. Which posts convert watchers to followers. | Track per-post; a post that adds 20+ follows is a format to repeat. |
| **Profile taps** | Taps on the profile from a post | Intent. The step before a follow or a link click. | Watch the ratio profile taps → follows; a gap means the bio/pinned posts leak. |
| **Follower growth** | Net new followers over the week | The slow-compounding number. The one we optimize long-term. | Steady net-positive; ignore day-to-day, read the 4-week trend. |

Two ratios do most of the work in the review:
- **Save rate** = saves / reach. Our proxy for "was this genuinely useful?"
- **Share rate** = shares / reach. Our proxy for "was this worth passing on?"

Both are honest. Neither can be gamed with engagement-bait, which is exactly why we use them.

### Language & pillar tags
Every logged post carries two tags so trends stay legible:
- **Language:** EN (global) or IT (local audience). Instagram runs both per canon.
- **Pillar:** Building in public · Product & craft · Lessons & mistakes · Health & wearables · Social & decisions · Indie life · AI & dev tooling.

Health & wearables posts (FitMesh domain) stay informational, never medical advice. That is a hard rule, and the review checks it before it checks any number.

---

## Dashboard — baseline snapshot (2026-07-01)

> **Baseline snapshot — replace with live figures at each review.** These are realistic indie-scale starting numbers so the dashboard is usable on day one. Overwrite the account totals every Monday and add the week's top posts underneath.

### Account totals

| Metric | Baseline (2026-07-01) | Prev. week | Δ | Notes |
|---|---|---|---|---|
| Followers | ~1,200 | — | — | Canon baseline; the number we compound. |
| Reach (7d) | ~14,800 | — | — | Unique accounts, last 7 days. |
| Saves (7d) | ~210 | — | — | Save rate ≈ 1.4% — just under target; push more carousels. |
| Shares (7d) | ~140 | — | — | Share rate ≈ 0.9% — near target; DM-worthy hooks are working. |
| Profile taps (7d) | ~640 | — | — | ~24% of taps → follow this week. |
| Net follower growth (7d) | +38 | — | — | Read the 4-week trend, not this single line. |
| Posts published (7d) | 5 reels/carousels + 6 stories | — | — | Cadence target: ~4–5 posts/week + near-daily stories. |

### Top posts this week (seed the log — replace with live)

| Date | Post (format) | Lang | Pillar | Reach | Saves | Save % | Shares | Share % | Follows | Read |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-06-28 | "5,200 users, still solo" — building-in-public carousel | EN | Building in public | 6,100 | 132 | 2.2% | 74 | 1.2% | 21 | Winner. Real number in the hook + one lesson per slide. Repeat the format. |
| 2026-06-30 | "Il tuo Apple Watch, Garmin e Oura non si parlano" — FitMesh reel (IT) | IT | Health & wearables | 4,900 | 41 | 0.8% | 38 | 0.8% | 9 | Good reach, weak saves. Add a "save this" payoff slide + light "not medical advice" note. |
| 2026-06-26 | "Group chats can't decide. Here's the fair way." — SplitVote reel | EN | Social & decisions | 3,300 | 29 | 0.9% | 27 | 0.8% | 6 | Concept landed; CTA to try the product was buried. Move it earlier next time. |

---

## Weekly review questions

Run these every Monday against last week's live numbers. Answer in writing — three tight sentences beat a paragraph of hedging. Then push the decisions into [growth.md](./growth.md) and the [content calendar](../calendar/content-calendar.md).

**Reach**
1. Did total reach grow vs. the prior week and vs. the 4-week trend line? If it dropped, was it fewer posts or weaker posts?
2. What share of reach came from non-followers (Explore/shares) vs. followers? Rising non-follower reach = the format travels.

**Saves & shares (the quality core)**
3. Which post had the highest save rate, and what did it teach that people wanted to keep? Can we make a series out of it?
4. Which post had the highest share rate, and what made it DM-worthy? Was it a number, a contrarian take, or a genuinely useful frame?
5. Any post with big reach but weak saves/shares? That went viral for the wrong reason — do not repeat it just because it "worked."

**Follows & profile taps**
6. Which posts drove the most follows, and what pillar/language were they? Double down on the converters.
7. What was the profile-taps → follows ratio? A wide gap means the bio or pinned content is leaking intent — fix the profile, not the posts.

**Balance & guardrails**
8. Is the pillar mix roughly on target (building-in-public ~25%, product/craft ~15%, health ~15%, etc.), or did one pillar quietly take over?
9. Is the EN/IT split serving both audiences, or is the local (IT) audience being starved?
10. Did every health/FitMesh post stay informational (no medical claims, light disclaimer where relevant)? Yes/no — no exceptions.

**Decision**
11. One format to repeat next week, one to retire, one experiment to try. Write them down; vague intentions don't compound.

---

## How to use / update

1. **Every Monday**, open Instagram Insights, set the range to the last 7 days, and overwrite the **Account totals** table. Move this week's numbers into the "Prev. week" column first, then fill the new week and compute each Δ.
2. **Replace the three seed rows** in "Top posts this week" with your real top posts by reach. Keep the save % and share % columns filled — they carry the analysis.
3. **Answer the weekly review questions in writing.** Keep it short. The output is decisions, not a report.
4. **Push decisions outward:** durable learnings → [growth.md](./growth.md) and [memory/learnings.md](../memory/learnings.md); a standout post → [memory/viral-posts.md](../memory/viral-posts.md); next week's plan → [content-calendar.md](../calendar/content-calendar.md).
5. **Keep the labels honest.** Every number here is a baseline snapshot until you replace it with a live figure. Never leave a stale number unlabeled — a wrong number is worse than no number.
6. **Deep product facts** (real user counts, MRR, roadmap) — source of truth: personal-os. This dashboard is the marketing lens on Instagram performance, not the product ledger.

Build quietly. Think sharply. Read the numbers that compound.
