# LinkedIn Analytics Dashboard

Purpose: track what LinkedIn is really telling us about authority and inbound — impressions, engagement rate, comments, profile views, inbound — so the weekly review turns numbers into next week's decisions, not a vanity feed.

Related:
- [LinkedIn strategy](../content/linkedin.md)
- [Metrics overview](./metrics.md)
- [Growth log](./growth.md)
- [Instagram dashboard](./instagram.md)
- [Analytics agent spec](../agents/analytics-agent.md)
- [Weekly review](../automation/weekly-review.md)

Tagline for the work: **From noise to signal.** LinkedIn's dashboard is loud with impressions — this file keeps us on the signal.

---

## What we track (and why)

LinkedIn is the authority channel: long-form lessons, honest post-mortems, real numbers, EN and IT. The KPI per canon is *impressions, meaningful comments, profile views, and inbound* — not likes. Likes are the cheapest signal on the platform; we barely look at them.

The way to read this: **impressions** are the reach denominator, **engagement rate** tells you whether the post earned attention, **comments** tell you whether it earned a conversation, and **profile views → inbound** tell you whether that attention converted into something that matters to a solo founder — a DM, a collaboration, a "how does FitMesh handle X?" question. On LinkedIn, one good comment is worth fifty likes.

| Metric | Plain definition | Why it matters | Rough health band (indie scale) |
|---|---|---|---|
| **Impressions** | Times the post was shown in feeds | The denominator. How far the lesson traveled. | Growing 4-week trend; a single dwell-driven spike proves little. |
| **Engagement rate** | Total engagements / impressions | Did the post earn attention relative to its reach? The efficiency number. | Aim ≥ 3% on text posts; ≥ 4% is strong for a solo account. |
| **Comments** | Substantive replies (not "great post!") | The strongest signal of authority — people argue, add, or ask. | Quality over count; a handful of real comments beats twenty emoji. |
| **Profile views** | People who viewed the profile | Intent. The step between "read a post" and "reached out." | Watch the ratio to impressions; a rise usually trails a strong post. |
| **Inbound** | DMs, connection notes, replies worth answering | The number that pays a solo founder: collabs, users, press, hires. | Log every meaningful one by hand — the tool won't count these for you. |
| **Follower growth** | Net new followers over the week | The slow-compounding number we optimize long-term. | Steady net-positive; read the 4-week trend, not the daily line. |

The ratio that does the most work in the review:
- **Engagement rate** = engagements / impressions. Our proxy for "did this land, or did it just get shown?" A post with 40,000 impressions and 0.5% engagement was fed to strangers; a post with 6,000 impressions and 5% engagement found *our* people.

We deliberately do **not** chase impressions alone. High-impression, low-engagement, low-comment posts are LinkedIn's version of empty reach. We note them and move on.

### Language & pillar tags
Every logged post carries two tags:
- **Language:** EN (global professional audience) or IT (local audience). LinkedIn runs both per canon; keep both fed.
- **Pillar:** Building in public · Product & craft · Lessons & mistakes · Health & wearables · Social & decisions · Indie life · AI & dev tooling.

Health & wearables posts (FitMesh domain) stay informational, never medical advice — a light "not medical advice" note where relevant. Hard rule, checked before any number.

---

## Dashboard — baseline snapshot (2026-07-01)

> **Baseline snapshot — replace with live figures at each review.** Realistic indie-scale starting numbers so the dashboard is usable on day one. Overwrite the account totals every Monday and add the week's top posts underneath. Inbound is logged by hand.

### Account totals

| Metric | Baseline (2026-07-01) | Prev. week | Δ | Notes |
|---|---|---|---|---|
| Followers | ~2,600 | — | — | Canon baseline; the number we compound. |
| Impressions (7d) | ~22,500 | — | — | Reach denominator, last 7 days. |
| Engagement rate (7d) | ~3.4% | — | — | Above the 3% floor; text/lesson posts carrying it. |
| Comments (7d) | ~46 | — | — | ~30 substantive; the rest emoji. Count the substantive ones. |
| Profile views (7d) | ~380 | — | — | Trails the strong post from 06-29. |
| Inbound (7d) | 4 | — | — | 2 SplitVote pilot asks, 1 collab, 1 press nibble. Logged by hand. |
| Net follower growth (7d) | +52 | — | — | Read the 4-week trend, not this single line. |
| Posts published (7d) | 3 (2 EN, 1 IT) | — | — | Cadence target: ~3–4/week. |

### Top posts this week (seed the log — replace with live)

| Date | Post (format) | Lang | Pillar | Impr. | Eng. rate | Comments | Profile views | Inbound | Read |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-06-29 | "What 18 months solo taught me about shipping small" — text post-mortem | EN | Lessons & mistakes | 9,800 | 5.1% | 22 | 190 | 2 | Winner. Honest lesson + one real number per point. The comments turned into a real thread — reply to every one. |
| 2026-06-27 | "FitMesh: perché i tuoi wearable non si parlano" — long-form (IT) | IT | Product & craft | 6,400 | 3.6% | 11 | 95 | 1 | Solid for the IT audience. Kept it informational, added "non è un consiglio medico." Repeat the bilingual product angle. |
| 2026-07-01 | "SplitVote hit 9,400 polls — here's what fair voting actually changes" — building-in-public | EN | Building in public | 6,300 | 2.4% | 7 | 70 | 1 | Reach was fine, engagement soft. The hook led with the metric but not the tension — open with the group-chat pain next time. |

---

## Weekly review questions

Run these every Monday against last week's live numbers. Answer in writing, three tight sentences each. Then push decisions into [growth.md](./growth.md) and the [content calendar](../calendar/content-calendar.md).

**Impressions & engagement**
1. Did impressions grow vs. the prior week and the 4-week trend? If they dropped, was it cadence (fewer posts) or weaker hooks?
2. What was the account engagement rate, and which single post pulled it up or down? Efficiency beats raw reach.
3. Any high-impression, low-engagement post? Flag it as empty reach — don't repeat the format just because the impression count looked big.

**Comments (the authority core)**
4. Which post earned the most *substantive* comments, and what did it teach or claim that made people add their own view?
5. Did we reply to every meaningful comment within the day? On LinkedIn the comments *are* the content — an unanswered thread is a dropped conversation.
6. What questions kept recurring in comments? Those are next week's posts and probably belong in [faq.md](../knowledge/faq.md).

**Profile views & inbound (the conversion core)**
7. Did profile views rise after a specific post? Which post sent people to the profile — and does the profile then do its job?
8. How many meaningful inbound messages arrived, and what did people want (pilot access, collab, press, hire)? Log each one by hand.
9. Which post directly triggered an inbound conversation? That is the format that pays a solo founder — note it and make more.

**Balance & guardrails**
10. Is the pillar mix roughly on target, or did one pillar (usually building-in-public) crowd out product/craft and lessons?
11. Is the EN/IT split feeding both audiences, or did the local (IT) audience get skipped this week?
12. Did every health/FitMesh post stay informational (no medical claims, light disclaimer where relevant)? Yes/no — no exceptions.

**Decision**
13. One format to repeat, one to retire, one experiment to try next week. Write them down; vague intentions don't compound.

---

## How to use / update

1. **Every Monday**, open LinkedIn analytics (creator/post analytics), set the range to the last 7 days, and overwrite the **Account totals** table. Shift this week's numbers into "Prev. week" first, then fill the new week and compute each Δ.
2. **Log inbound by hand.** LinkedIn won't total the messages that matter. Skim DMs and connection notes from the week and count only the meaningful ones (pilot asks, collabs, press, hires), with a one-line note on what each wanted.
3. **Replace the three seed rows** in "Top posts this week" with your real top posts by impressions. Keep the engagement-rate and comment columns filled — they carry the analysis.
4. **Answer the weekly review questions in writing.** Short. The output is decisions, not a report.
5. **Push decisions outward:** durable learnings → [growth.md](./growth.md) and [memory/learnings.md](../memory/learnings.md); a standout post → [memory/viral-posts.md](../memory/viral-posts.md); recurring questions → [faq.md](../knowledge/faq.md); next week's plan → [content-calendar.md](../calendar/content-calendar.md).
6. **Keep the labels honest.** Every number here is a baseline snapshot until you replace it with a live figure. Don't leave a stale number unlabeled — a wrong number is worse than no number.
7. **Deep product facts** (real user counts, MRR, roadmap) — source of truth: personal-os. This dashboard is the marketing lens on LinkedIn performance, not the product ledger.

Build quietly. Think sharply. Answer every real comment.
