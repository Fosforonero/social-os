# Learnings

A running log of what worked, what didn't, and why — the marketing lessons the Social OS is not allowed to forget.

Every learning is a claim plus the evidence for it. If it can't be stated in one sentence and backed by a number or a clear observation, it's not a learning yet — it's a hunch. Hunches go in the calendar as experiments; only results come here.

> Newest entry on top. Owned by the Analytics Agent (weekly), open to any agent that discovers something worth keeping.

---

## Entry template

```
### YYYY-MM-DD — [short title]
- Platform / pillar: [e.g. X · Building in public]
- What we tried: [one line]
- Result: [the number vs. the baseline]
- Why (best current explanation): [mechanism, analogy-first if it helps]
- Action: [what we do differently now — and where it's written down]
- Confidence: [low / medium / high] · Revisit: [date or "when N more data points"]
```

---

## Entries

### 2026-06-28 — "Show the number" beats "share the milestone"
- Platform / pillar: X · Building in public
- What we tried: two versions of the same SplitVote update — one led with "big week for SplitVote", one led with "31,000 votes cast, here's what surprised me."
- Result: the number-first post pulled ~3.1x the profile clicks and 4 real replies vs. 0. (Vote count is a *baseline snapshot — replace with live figures.*)
- Why: a concrete number is a hook that earns the second line. "Big week" asks the reader to trust me; "31,000 votes" hands them proof and a question at the same time. Tension first, then story.
- Action: standing rule — build-in-public posts lead with the real number, never the adjective. Baked into `../content/x.md` hook guidance.
- Confidence: high · Revisit: when we have 5+ more paired posts.

### 2026-06-21 — Italian LinkedIn posts out-engage English ones for the local audience
- Platform / pillar: LinkedIn · Lessons & mistakes
- What we tried: reposted a post-mortem about a FitMesh onboarding mistake in both EN and IT to the same account, one week apart, same structure (HPSLC).
- Result: the IT version got ~2.4x the meaningful comments and 3 inbound DMs from Italian founders; the EN version got wider but shallower reach.
- Why: on LinkedIn my local network is Italian and warmer. Speaking their language — *colloquiale ma curato, dando del tu* — lowers the distance. Reach isn't the KPI here; conversations are.
- Action: keep LinkedIn bilingual, but default founder-diary and post-mortem content to IT for the local network, reserve EN for broadly useful craft lessons. Noted in `../content/linkedin.md`.
- Confidence: medium · Revisit: after 4 more IT/EN pairs.

### 2026-06-14 — "Not medical advice" disclaimer did not hurt reach on health carousels
- Platform / pillar: Instagram · Health & wearables
- What we tried: worried the compliance disclaimer would kill a FitMesh sleep-data carousel, we A/B'd it with and without the light "informational, not medical advice" line on the last slide.
- Result: saves and reach were within noise of each other (~1,050 vs. ~1,090 reach); the disclaimered version got one grateful comment about honesty.
- Why: the audience reads the disclaimer as a trust signal, not a downgrade. Respect the user (Value 5) and honesty (Value 6) are on-brand, not friction. The fear was mine, not theirs.
- Action: disclaimer stays on all health content, full stop. It's a hard rule anyway — this just confirms it costs us nothing. See `../products/fitmesh.md` compliance note.
- Confidence: high · Revisit: not needed; hard rule.

---

## How to log

1. **Wait for a result.** A learning needs evidence — a number against the baseline, or a clear repeated observation. No result yet? It belongs in `../calendar/ideas.md` as an experiment.
2. **State the claim in the title.** "IT LinkedIn out-engages EN locally" — someone should learn the lesson from the title alone.
3. **Show the delta.** Always "X vs. baseline/control." Label any canon figure a *baseline snapshot — replace with live figures*.
4. **Explain the mechanism**, analogy-first where it helps. A learning without a "why" doesn't transfer to new situations.
5. **Close the loop with an Action** and say where the rule now lives (`../content/*.md`, `../brand/*.md`). Memory that doesn't change behavior is just a diary.
6. **Set confidence and a revisit trigger.** Low-confidence learnings are fine to log — mark them, and say what would raise the confidence.

## Related

- [`./README.md`](./README.md) — how the memory system fits together
- [`./viral-posts.md`](./viral-posts.md) — where winning patterns get promoted
- [`./failed-ideas.md`](./failed-ideas.md) — where losing bets get retired
- [`../analytics/metrics.md`](../analytics/metrics.md) — the numbers behind these learnings
- [`../agents/analytics-agent.md`](../agents/analytics-agent.md) — the agent that maintains this log
