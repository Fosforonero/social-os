# Growth

> The growth model for Social OS: the loops that compound, the experiments that test them, and the ritual that keeps it honest. Build quietly. Think sharply.

**Related**
- [metrics.md](./metrics.md) — the funnel and north star these loops feed
- [../agents/analytics-agent.md](../agents/analytics-agent.md) — the agent that runs the review below
- [../agents/strategy-agent.md](../agents/strategy-agent.md) — where experiments turn into calendar bets
- [../content/frameworks.md](../content/frameworks.md) — the post structures experiments draw from
- [../content/newsletter.md](../content/newsletter.md) — the owned channel at the center of the main loop
- [../products/fitmesh.md](../products/fitmesh.md) · [../products/splitvote.md](../products/splitvote.md) — the products the loops route to
- [../automation/weekly-review.md](../automation/weekly-review.md) — where the weekly ritual lives
- [../memory/viral-posts.md](../memory/viral-posts.md) · [../memory/learnings.md](../memory/learnings.md) · [../memory/failed-ideas.md](../memory/failed-ideas.md) — where results get remembered

---

## The growth thesis

We grow the way the brand builds: compounding over spikes, trust over reach, loops over funnels.

A funnel is a one-way pipe — you pour attention in the top and hope some drips out the bottom. A loop is a wheel — the output feeds the next turn of the input. Funnels need constant fuel. Loops, once they turn, keep turning with less push. That's the whole game at indie scale: one person can't out-shout the feed, but one person *can* build a wheel that turns a little faster each month.

So this file is about wheels. Two of them, plus the experiments that make them turn faster and the ritual that tells us if they're turning at all.

The brand thesis holds here too: turn fragmented signals into clarity and action. Fragmented attention across seven platforms → one compounding subscriber base → warm traffic to two live products. From noise to signal.

---

## 1. Growth loops

### Loop A — The content compounding loop (the main wheel)

```
        ┌──────────────────────────────────────────────┐
        │                                                │
   build in public                                       │
   (ship + share the number)                             │
        │                                                │
        ▼                                                │
   content on rented land                                │
   (X, LinkedIn, IG, Reddit, IH, YouTube)                │
        │                                                │
        ▼                                                │
   reach → engagement → followers                        │
        │                                                │
        ▼                                                │
   newsletter subscribers (owned home)                   │
        │                                                │
        ▼                                                │
   product clicks → users → new lessons, numbers,        │
   and stories worth sharing ──────────────────────────►┘
```

**How it turns:** shipping produces raw material (a number, a decision, a mistake). We turn it into content. Content earns reach and engagement, which earns followers, which — via a soft, honest CTA — earns subscribers. Subscribers get the weekly signal digest, which drives product clicks and users. And using the products, plus running the studio in public, produces the *next* batch of numbers and stories. The wheel feeds itself.

**Why it compounds:** each turn, the follower and subscriber base is larger, so the same shipping effort reaches more people. The newsletter is the flywheel's bearing — the low-friction, owned center that keeps the wheel from wobbling when a platform changes its algorithm.

**Loop health metric:** net new subscribers/week (the [north star](./metrics.md)). If the wheel is turning, this number trends up even in weeks with no launch.

**Where it can seize:** if content stops carrying a real number or lesson (build-in-public without the "build"), the material thins and the wheel slows. The fix is upstream, in what we ship — not in posting more.

### Loop B — The viral SplitVote loop (the product-led wheel)

SplitVote has something FitMesh doesn't: the product itself is a sharing surface. A poll *is* a piece of distributed content. This gives us a second, product-native loop.

```
   someone creates a poll
        │
        ▼
   shares the poll link into a group chat / community
        │
        ▼
   group members vote (ranked / weighted / anonymous)
        │
        ▼
   voters see "make your own" + the fair-voting difference
        │
        ▼
   some voters create their own poll ──────────────────┐
        │                                                │
        └────────────────────────────────────────────►──┘
   (and: interesting polls become our content →
    feeds Loop A)
```

**How it turns:** SplitVote's USP is fair, expressive voting wrapped in a no-friction sharing loop. Every shared poll exposes non-users to the product in the exact moment it's useful — a group trying to decide. A fraction become creators. That's a viral coefficient we can actually influence with marketing: better share copy, better "make your own" moment, better example polls.

**The two loops connect:** the most interesting or funniest polls (with permission, no private data) become content for Loop A — "here's how 400 people ranked the best pizza topping, and why ranked-choice changed the winner." Voting-theory made concrete. That routes SplitVote's product loop into the content loop, and content loop attention back into new poll creators.

**Loop health metric:** polls created/week and votes-per-poll (marketing-attributed share of new creators). Baseline snapshot — replace with live figures (2026-07-01): ~9,400 polls created, ~31,000 votes cast, ~2,300 registered users.

**Guardrail:** we amplify the loop, we don't rig it. No fake polls, no manufactured outrage-polls for reach. The fairness angle is the whole point; gaming it would betray the product's own thesis.

### FitMesh's loop is quieter (and that's fine)

FitMesh is privacy-first health data — it does *not* have a viral share surface, by design (you don't broadcast your resting heart rate). So FitMesh rides Loop A only: insights and self-experiments become content ("here's what meshing Oura + Garmin actually showed me"), which drives clicks to the app. Health content stays **informational, not medical advice** — no diagnostic or curative claims, light "not medical advice" note where relevant. This is a hard rule, and it's also good growth strategy: trust is the whole product.

---

## 2. Experiments backlog

Each experiment is a bet: a hypothesis, the one metric that proves or kills it, and a rough size. We run 1–2 at a time, not eight at once — one person, one wheel, focused pushes. Prioritize by ICE-ish gut check (impact × confidence ÷ effort), reviewed weekly.

Status legend: `queued` · `running` · `done` · `killed`

### E1 — Newsletter CTA placement in X threads
- **Hypothesis:** Moving the newsletter CTA from the last tweet to a mid-thread "if this is useful, I write a weekly signal digest" lifts subscribe conversion, because more people read the middle than the end.
- **Primary metric:** X-attributed net new subscribers/week (see [metrics.md](./metrics.md) source attribution).
- **Guardrail:** thread engagement rate doesn't drop.
- **Size:** S. **Status:** `queued`.

### E2 — "The number" hook on LinkedIn
- **Hypothesis:** LinkedIn posts that open with a concrete number ("SplitVote just passed 31,000 votes cast — here's the one mechanic that drove it") beat narrative-opening posts on quality engagement, because the number earns the second line.
- **Primary metric:** quality engagement rate (saves + meaningful comments) per post, number-hook vs. control.
- **Guardrail:** no manufactured numbers; only real ones.
- **Size:** S. **Status:** `running` (started 2026-06-30).

### E3 — SplitVote "make your own" moment
- **Hypothesis:** Adding a clearer, softer "make your own poll" prompt on the post-vote screen raises Loop B's viral coefficient (new creators per voter).
- **Primary metric:** marketing-attributed new poll creators / week.
- **Note:** requires a product change — coordinate with personal-os (source of truth for product). Marketing owns the copy and the example polls; product owns the surface.
- **Size:** M. **Status:** `queued`.

### E4 — Reddit value-first health thread → FitMesh
- **Hypothesis:** A genuinely useful, non-promotional post in r/QuantifiedSelf about cross-device data patterns (no medical claims, no product pitch) drives higher-quality referral clicks than any direct promo would, because the sub rewards value and punishes self-promo.
- **Primary metric:** referral clicks + click→signup rate from Reddit source.
- **Guardrail:** earned self-promo only; follow sub rules; informational, not medical advice.
- **Size:** M. **Status:** `queued`.

### E5 — Instagram carousel: "voting theory in 6 slides"
- **Hypothesis:** An analogy-first carousel explaining ranked-choice voting (the SplitVote domain) earns more saves and shares than a product-demo carousel, because it's useful on its own and travels beyond our followers.
- **Primary metric:** saves + shares per carousel; non-follower reach %.
- **Size:** S. **Status:** `queued`.

### E6 — Weekly "week in review" as both post and newsletter section
- **Hypothesis:** Publishing the public "week in review" as a native platform post *and* as the newsletter's lead section (instead of newsletter-only) lifts both reach and subscribes, because the public version is a free sample of the paid habit.
- **Primary metric:** net new subscribers/week attributed to week-in-review posts.
- **Guardrail:** newsletter stays worth opening — the free version teases, it doesn't replace.
- **Size:** S. **Status:** `queued`.

### E7 — YouTube build-log → newsletter funnel
- **Hypothesis:** A short (6–9 min) build-log video with a pinned-comment + description newsletter link converts watch time into subscribers at a higher rate than social posts, because video viewers are already high-intent.
- **Primary metric:** YouTube-attributed net new subscribers/week; watch-through.
- **Size:** L (production cost). **Status:** `queued`.

### E8 — IndieHackers monthly milestone with real MRR
- **Hypothesis:** A transparent monthly milestone post on IndieHackers (real numbers: FitMesh ~€1,150 MRR baseline, replace with live) drives peer followers and product-page traffic better than feature announcements, because the community rewards revenue transparency.
- **Primary metric:** milestone engagement + IndieHackers-attributed product-page clicks.
- **Guardrail:** honesty — real numbers only, admit what didn't work.
- **Size:** S. **Status:** `queued`.

### How to use / update this backlog

1. **Keep it short and live.** Add experiments as ideas surface (often from the weekly review or from [../memory/learnings.md](../memory/learnings.md)); retire them by moving to `done` or `killed` with a one-line result.
2. **Run 1–2 at a time.** More than that and we can't tell which lever moved the number. Focus beats breadth.
3. **Every experiment names one primary metric** from [metrics.md](./metrics.md). If you can't name the metric, it's an idea, not an experiment.
4. **Log outcomes.** A `done` experiment writes its lesson to [../memory/learnings.md](../memory/learnings.md); a `killed` one writes to [../memory/failed-ideas.md](../memory/failed-ideas.md) so we don't retry it blindly. A breakout post goes to [../memory/viral-posts.md](../memory/viral-posts.md).
5. **Kill fast, honestly.** If the primary metric doesn't move by the pre-agreed threshold, kill it. No sunk-cost. No fake wins.

---

## 3. The growth review ritual

Growth is a rhythm, not a sprint. The loops turn on a schedule.

### Weekly growth review (~45 min, part of the weekly review)

Run by the Analytics Agent, handed to the Strategy Agent. Mirrors the operating rhythm in the automation docs.

1. **Refresh the numbers.** Update every "replace with live" figure in [metrics.md](./metrics.md). North star first: net new subscribers this week vs. last week vs. target.
2. **Check the loops.** Is Loop A's subscriber trend up? Is Loop B's polls-created trend up? Name which wheel is turning and which is dragging.
3. **Winners & losers.** Pull the top 3 and bottom 3 posts by quality engagement. Log winners to [../memory/viral-posts.md](../memory/viral-posts.md); note why losers underperformed.
4. **Experiments.** For each `running` experiment: did the primary metric move? Continue, ship, or kill. Pull the next 1–2 from the backlog if there's capacity.
5. **Hand off.** Give the Strategy Agent three prioritized moves for next week's calendar, each tied to a loop or an experiment.

### Monthly growth review (~90 min)

1. **Trends, not weeks.** Look at 4-week trends per funnel stage. One good week is noise; a trend is signal.
2. **Loop math.** Estimate Loop B's rough viral coefficient (new creators per voter) and Loop A's subscriber compounding rate. Are the wheels accelerating?
3. **Re-set targets.** Update the 90-day targets in [metrics.md](./metrics.md) §4 against reality.
4. **Sync with product.** Reconcile marketing-attributed users against total new users (source of truth: personal-os). Adjust the attribution honesty check. Sync the roadmap-to-marketing line — what's shipping next that becomes content?
5. **Bigger bets.** Decide one larger experiment (an E-level L, like YouTube) worth a month of push.

### A starter entry (how a review reads)

> **Weekly growth review — 2026-07-01 (baseline snapshot — replace with live)**
> - **North star:** +18 net new subscribers (flat vs. last week; target +35). Wheel turning slowly.
> - **Loops:** Loop A steady; Loop B strong — SplitVote polls-created up, best week since Feb launch.
> - **Winner:** LinkedIn "the number" post (E2) — 3.1% quality engagement, well above ~1.1% baseline. Logged to viral-posts.
> - **Loser:** IG product-demo reel — high reach, near-zero saves. Demo-only content doesn't travel.
> - **Experiments:** E2 running and promising — continue one more week. Queue E5 (voting-theory carousel) to feed Loop B into Loop A.
> - **Three moves handed to Strategy:** (1) double down on number-hook posts; (2) turn a real SplitVote poll into a carousel; (3) test mid-thread newsletter CTA on X (E1).

---

## 4. How the Analytics Agent uses this file

The Analytics Agent (spec: [../agents/analytics-agent.md](../agents/analytics-agent.md)) is the operator of this file. Concretely, each week it:

- **Reads** [metrics.md](./metrics.md) for the current funnel state and this file for the active loops and running experiments.
- **Reasons** about which loop is compounding and which experiment moved its primary metric — always separating signal metrics from diagnostics, per the metrics file.
- **Writes** back: refreshed numbers into metrics.md, experiment status changes into §2 here, a dated review entry, and lessons into the memory files.
- **Hands off** three prioritized moves to the [Strategy Agent](../agents/strategy-agent.md), which turns them into calendar bets using the [content frameworks](../content/frameworks.md).

This closes the operating loop from the canon: **Research → Strategy → Copywriter → publish → Community (daily) → Analytics (weekly) → Memory → back into Strategy.** Growth isn't a separate function bolted on — it's what happens when that loop runs honestly, week after week, and the wheels keep turning.
