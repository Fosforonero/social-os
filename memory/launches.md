# Launches

A log of past and upcoming feature/product launches — date, channels, and result — so every launch learns from the last one.

A launch is a compressed version of the whole growth loop: research the moment, plan the channels, ship the content, measure the result. This file is the institutional memory of how ours have gone. The pattern from the canon is always **tease → launch → recap**, never a fake countdown or manufactured urgency. We launch calmly and let the work carry it.

> Newest / soonest on top. The Strategy Agent owns the **Upcoming** section (planning); the Analytics Agent writes the **Result** after each launch settles. Deep roadmap and dates are the source of truth in **personal-os** — mirror them here for the marketing view, don't invent them.

---

## Entry template

```
### [Product/Feature] — [status: upcoming / live / recapped] — [date]
- What launched: [one line]
- Channels: [where we launched — ordered by priority]
- Framework: tease → launch → recap (note what we actually did)
- Goal: [the single primary goal + KPI]
- Result: [numbers vs. goal — or "TBD" if upcoming]
- What worked / what we'd change: [honest notes]
- Recap posted: [link/date, or planned date]
```

---

## Upcoming

### Social OS — upcoming — 2026-07 (now)
- What launched: the public launch of the **Social OS** itself — systematizing building in public, and the formal start of the documented public journey. Both products (FitMesh, SplitVote) are live going into it.
- Channels: Newsletter (owned home, the anchor) → X thread → LinkedIn (EN + IT) → IndieHackers milestone → Reddit r/SideProject (value-first).
- Framework: tease → launch → recap. Tease: "I built a marketing brain for my indie studio." Launch: the story of the two-repo system, from noise to signal. Recap: what the first month running on it produced.
- Goal: reframe the brand around the "from noise to signal" thesis and grow the newsletter (owned audience). Primary KPI: newsletter subscribers + reply rate.
- Result: TBD — this is live now. Baseline to beat: newsletter ~640 subscribers (*baseline snapshot — replace with live figures*).
- Recap posted: planned ~2026-08 ("first month on the Social OS — what it changed").

---

## Past launches

### SplitVote — recapped — 2026-02
- What launched: **SplitVote public launch** (web + mobile PWA) — social polling with fair, expressive voting (ranked, weighted, anonymous) and a shareable loop.
- Channels: X thread → Product Hunt → IndieHackers → Reddit (r/SideProject, r/Polls) → Instagram reel → Newsletter.
- Framework: tease → launch → recap. Teased the "group chats can't decide" angle for two weeks, launched on the fairness/voting-theory story, recapped with the first month's poll and vote counts.
- Goal: seed real usage and prove the viral share loop. KPI: polls created + votes cast.
- Result: grew toward ~9,400 polls created and ~31,000 votes cast, ~2,300 registered users, free tier (*baseline snapshot — replace with live figures*). The shareable-link loop drove most signups — sharing a poll *was* the acquisition.
- What worked / what we'd change: the "group chats can't decide" hook traveled well; the ranked-choice results screen confused first-time users (see [`./community-feedback.md`](./community-feedback.md)) — next time, ship the explainer content *with* the launch, not after.
- Recap posted: 2026-03 (X + newsletter).

### FitMesh — recapped — 2024-11
- What launched: **FitMesh public launch** (iOS + web) — unifies data from all your wearables into one clear, private, actionable health picture.
- Channels: Product Hunt → X → Reddit (r/QuantifiedSelf, r/Wearables, r/Biohackers) → Instagram → early newsletter.
- Framework: tease → launch → recap. Teased the "four apps that don't agree" problem, launched on the device-agnostic "mesh" USP, recapped with early user numbers and lessons.
- Goal: reach the quantified-self / multi-device audience and validate the privacy-first mesh. KPI: signups + activation (connected ≥2 sources).
- Result: grew toward ~5,200 users, ~780 weekly active, ~140 paying, ~€1,150 MRR, 4.6 App Store rating (*baseline snapshot — replace with live figures*). The r/QuantifiedSelf and r/Wearables communities were the strongest early channel — value-first participation, not launch spam.
- What worked / what we'd change: leading with the shared *problem* (fragmented health apps) beat leading with features. Android absence cost us a recurring chunk of interested users (see [`./community-feedback.md`](./community-feedback.md)) — a known roadmap gap, source of truth in **personal-os**.
- Recap posted: 2024-12 (X + IndieHackers milestone).

---

## How to log

1. **Plan before you ship.** The Strategy Agent adds the launch to **Upcoming** with channels, framework, goal, and KPI *before* launch day. A launch without a single primary goal is a launch that can't be measured.
2. **Always tease → launch → recap.** No fake countdowns, no "last chance." Note what we actually did in each phase.
3. **Order channels by priority**, starting from the owned home (newsletter) outward. The launch should feel consistent across platforms, tuned to each.
4. **Write the Result once numbers settle** (usually 2–4 weeks out). State them vs. the goal and label canon figures as *baseline snapshot — replace with live figures*.
5. **Be honest about what to change.** The most valuable line in each entry is "what we'd change" — that's what the next launch inherits.
6. **Mirror personal-os for dates and facts.** Roadmap truth lives there; this is the marketing view. Never invent a launch date.
7. When a launch closes, move it from **Upcoming** to **Past launches** and set status to `recapped`.

## Related

- [`./README.md`](./README.md) — how the memory system fits together
- [`../calendar/content-calendar.md`](../calendar/content-calendar.md) — where launches are scheduled
- [`../prompts/launch.md`](../prompts/launch.md) — the launch content prompt (tease → launch → recap)
- [`../knowledge/timeline.md`](../knowledge/timeline.md) — the fuller public milestone timeline
- [`../products/fitmesh.md`](../products/fitmesh.md) · [`../products/splitvote.md`](../products/splitvote.md) — the products behind these launches
