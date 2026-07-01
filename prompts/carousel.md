# Carousel Generation Prompt

Reusable prompt for producing a single Instagram/LinkedIn CAROUSEL in Fosforonero's voice — cover hook, slide-by-slide body, caption, CTA — from a small set of inputs.

## Related
- [Instagram strategy](../content/instagram.md)
- [LinkedIn strategy](../content/linkedin.md)
- [Content frameworks](../content/frameworks.md)
- [Brand voice](../brand/voice.md)
- [Writing style](../brand/writing-style.md)
- [Positioning](../brand/positioning.md)
- [Copywriter Agent spec](../agents/copywriter-agent.md)
- [FitMesh product doc](../products/fitmesh.md)
- [SplitVote product doc](../products/splitvote.md)

Deep product truth (roadmap, internal decisions) lives in `personal-os`. This prompt is the marketing lens only.

---

## Purpose

A carousel is a swipeable mini-essay: 6–10 slides that make one argument and reward the swipe. It is our best format for saves and for teaching something with structure — the engineering-meets-essay sweet spot. Every carousel serves the brand thesis: *"I build software that turns fragmented signals into clarity and action."* Tagline: *From noise to signal.* / *Dal rumore al segnale.*

The cover earns the first tap; each slide earns the next. If a slide doesn't move the argument forward, cut it.

---

## Input slots

Fill these before generating. If a slot is empty, ask — do not guess a product fact.

| Slot | What goes here | Example |
|---|---|---|
| `TOPIC` | The one argument this carousel makes. One sentence. | "How to make a group actually decide" |
| `PILLAR` | One content pillar (see below). | Social & decisions |
| `PRODUCT` | `FitMesh`, `SplitVote`, `none` (brand/journey), or `both`. | SplitVote |
| `LANGUAGE` | `EN` (global) or `IT` (local Italian audience). One per carousel. | EN |
| `SLIDE_COUNT` (optional) | Target number of slides, 6–10. Defaults to 8. | 8 |
| `FRAMEWORK` (optional) | The narrative spine. Defaults to Problem / Solution. | Before / After |
| `CTA_GOAL` (optional) | What one action we want. Soft and honest. | "Run your next group poll on SplitVote" |

**Pillars** (with weights, pick one): Building in public (~25%), Product & craft (~15%), Lessons & mistakes (~15%), Health & wearables (~15%, no medical claims), Social & decisions (~10%), Indie / solo-founder life (~10%), AI & dev tooling (~10%).

**Product one-liners** (use verbatim when the carousel needs the pitch):
- FitMesh unifies the data from all your wearables into one clear, private, actionable health picture.
- SplitVote turns messy group opinions into one fair, fast decision.

---

## Output structure

Generate exactly these blocks, in this order:

1. **Cover slide (Slide 1)** — the hook. One bold line plus an optional subline. Lead with tension, a real number, a contrarian take, or a concrete promise. No clickbait, no engagement-bait. This is the thumbnail that earns the tap.
2. **Body slides (Slides 2 to N-1)** — one idea per slide, in order. For each slide give: a short **headline** (3–7 words) and **2–4 lines of body**. Move the argument forward every slide. Analogy first for technical ideas, then the concrete example, then the mechanism. Include at least one real number where honest.
3. **Closing slide (Slide N)** — the takeaway restated in one line + the soft CTA on-slide.
4. **Caption** — 3–6 short lines. Restate the takeaway, add one honest detail or number, then the CTA. Whitespace between lines.
5. **CTA** — one soft, honest call to action. Follow the build / try the product / reply with your take. Never manipulative, never fake urgency.
6. **Design notes** — a short bulleted list: dark-mode, minimal, one accent color, big type, one idea per slide, consistent slide numbering (e.g. "3 / 8"). Keeps the deck high-signal and on-brand.

---

## Voice reminders

- Personal but polished. Honest, human, specific — but structured and credible.
- Short-to-medium sentences. One idea each. Active voice. Concrete nouns and real numbers over adjectives.
- Show, don't hype. Explain like it's to a smart builder over coffee: analogy → example → mechanism. Define a term the first time.
- Emoji: 0–2, purposeful, often none (especially on LinkedIn). No hashtag stuffing.
- Aesthetic: dark-mode, minimal, high-signal, engineering-meets-essay.
- Bilingual: `EN` for global reach, `IT` for the Italian audience. `IT` = colloquiale ma curato, dai del tu, frasi brevi; tech terms (ship, build, founder, indie) are fine.
- **Never use:** hustle, grind, "crushing it," revolutionary, disrupt, game-changer, 10x, ninja/rockstar/guru, "growth hack," synergy, "leverage" (corporate verb), "unlock," "supercharge," fake urgency, engagement-bait ("comment YES").
- **Health guardrail:** FitMesh carousels are informational, not medical advice. No diagnostic or curative claims. Add a light "not medical advice" note when a slide touches health outcomes.
- Every carousel: one argument, one audience, one CTA.

---

## Filled example

**Inputs:** `TOPIC` = "Why group chats can't decide — and how to fix it" · `PILLAR` = Social & decisions · `PRODUCT` = SplitVote · `LANGUAGE` = EN · `SLIDE_COUNT` = 8 · `FRAMEWORK` = Problem / Solution · `CTA_GOAL` = "Run your next group poll on SplitVote"

**Slide 1 — Cover**
> Your group chat has 200 messages and still no decision.
> Here's why — and the fix. (1 / 8)

**Slide 2 — The real problem**
> Group chats are great at talking. Terrible at deciding.
> Loud voices win. Quiet preferences vanish. The plan stalls. (2 / 8)

**Slide 3 — Single-choice polls don't help**
> A one-tap "A or B" poll hides nuance.
> It asks for your favorite, never your second choice — so half the group loses. (3 / 8)

**Slide 4 — Think of it like an election**
> Picking dinner with a single-choice poll is like a 5-way election with no runoff.
> The "winner" often has 30% support and 70% against. (4 / 8)

**Slide 5 — Ranked choice, in plain terms**
> Ranked choice = you order your picks. If your first is out, your vote flows to your next.
> The result is the option most people can actually live with. (5 / 8)

**Slide 6 — Make it fair AND fast**
> Fairness is useless if nobody votes.
> So keep it one tap to open, shareable by link, and resolvable in minutes. (6 / 8)

**Slide 7 — That's SplitVote**
> SplitVote turns messy group opinions into one fair, fast decision.
> Ranked, weighted, or anonymous — wrapped in a share link. (7 / 8)
> Baseline snapshot — replace with live figures: ~9,400 polls, ~31,000 votes.

**Slide 8 — Closing**
> Stop letting the loudest voice pick dinner.
> Try SplitVote on your next group decision — link in bio. (8 / 8)

**Caption**
> Group chats can talk forever and still not decide. The problem isn't your friends — it's the tool. Single-choice polls throw away everyone's second choice.
>
> Ranked choice fixes that: your vote flows to your next pick instead of dying. Fair, and fast enough that people actually vote.
>
> That's the whole idea behind SplitVote.
>
> Try it on your next "where do we eat" — link in bio.

**CTA**
> Run your next group poll on SplitVote — link in bio. Reply with the worst "the group chat couldn't decide" story you've got; I collect them.

**Design notes**
- Dark background, one accent color for headlines.
- Big type; one idea per slide; no slide is a wall of text.
- Consistent "N / 8" counter bottom-right.
- Simple diagram on Slide 5 (arrow: first choice out → vote moves to next).
- Minimal, high-signal, no stock clutter.

---

## How to use / update

- Copy the **Input slots** table, fill it, and paste it under the prompt when briefing the Copywriter Agent (see [copywriter-agent.md](../agents/copywriter-agent.md)).
- LinkedIn carousels lean more essay/authority; Instagram leans more visual — same argument, adjust density and emoji count per platform.
- When a carousel performs well, replace this example with the winner and log it in [memory/viral-posts.md](../memory/viral-posts.md).
- Metrics in examples are the **baseline snapshot dated 2026-07-01 — replace with live figures** at each review. Source of truth for real product numbers: `personal-os`.
- Need a product fact not in the [product docs](../products/splitvote.md)? Pull it from `personal-os` — don't invent it.
