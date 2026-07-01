# Story Generation Prompt

Reusable prompt for producing a single Instagram STORY sequence in Fosforonero's voice — frame by frame, with poll/question stickers and a soft CTA — from a small set of inputs.

## Related
- [Instagram strategy](../content/instagram.md)
- [Content frameworks](../content/frameworks.md)
- [Brand voice](../brand/voice.md)
- [Tone](../brand/tone.md)
- [Copywriter Agent spec](../agents/copywriter-agent.md)
- [FitMesh product doc](../products/fitmesh.md)
- [SplitVote product doc](../products/splitvote.md)

Deep product truth (roadmap, internal decisions) lives in `personal-os`. This prompt is the marketing lens only.

---

## Purpose

A story is a 3–7 frame, near-daily, low-polish sequence — the behind-the-scenes and build-in-public heartbeat of the account. It is where we show the work in progress, ask real questions, and turn quiet followers into a small conversation. Interactive stickers (polls, questions, sliders) are the point: they invite a reply, they don't beg for one. Brand thesis underneath it all: *"I build software that turns fragmented signals into clarity and action."* Tagline: *From noise to signal.* / *Dal rumore al segnale.*

Stories are honest and human. This is the format where "here's what I'm working on today" and "here's the number" live.

---

## Input slots

Fill these before generating. If a slot is empty, ask — do not guess a product fact.

| Slot | What goes here | Example |
|---|---|---|
| `TOPIC` | The one thing this story is about. One sentence. | "Which FitMesh insight card should ship first" |
| `PILLAR` | One content pillar (see below). | Building in public |
| `PRODUCT` | `FitMesh`, `SplitVote`, `none` (brand/journey), or `both`. | FitMesh |
| `LANGUAGE` | `EN` (global) or `IT` (local Italian audience). One per sequence. | EN |
| `FRAME_COUNT` (optional) | Number of frames, 3–7. Defaults to 5. | 5 |
| `STICKER` (optional) | Poll, question, quiz, slider, or link. Defaults to one poll + one question. | poll + question |
| `CTA_GOAL` (optional) | What one action we want. Soft and honest. | "Reply with the feature you'd want" |

**Pillars** (with weights, pick one): Building in public (~25%), Product & craft (~15%), Lessons & mistakes (~15%), Health & wearables (~15%, no medical claims), Social & decisions (~10%), Indie / solo-founder life (~10%), AI & dev tooling (~10%).

**Product one-liners** (use verbatim when the story needs the pitch):
- FitMesh unifies the data from all your wearables into one clear, private, actionable health picture.
- SplitVote turns messy group opinions into one fair, fast decision.

---

## Output structure

Generate exactly these blocks, in this order:

1. **Frame-by-frame** — for each frame give: **on-screen text** (one short line, readable on mute), a note on the **visual** (what's shown: screen recording, desk, whiteboard), and any **sticker** placed on that frame. Frame 1 is the hook and must earn the tap-through. Keep it low-polish and real — stories are a heartbeat, not a launch trailer.
2. **Sticker copy** — spell out the exact wording for each interactive sticker:
   - **Poll:** the question + both button labels (keep options genuine, not rigged).
   - **Question:** the open prompt.
   - **Quiz / Slider:** question + options / slider label, if used.
   Stickers must invite a real answer, never bait ("comment YES" is banned).
3. **CTA** — one soft, honest call to action on the final frame (tap the link / reply to this / vote above). Never manipulative, never fake urgency.
4. **Follow-up note** — one line on how to reuse replies (e.g., re-share good answers to the next day's story, or feed them to the Strategy Agent as signal).

---

## Voice reminders

- Personal but polished — but stories skew a notch more casual and in-the-moment than reels or carousels. Still honest, still specific.
- Short-to-medium sentences. One idea per frame. Active voice. Real numbers over adjectives.
- Show, don't hype. Analogy first for anything technical, then the concrete example.
- Emoji: 0–2, purposeful. No emoji spam. No hashtag stuffing.
- Aesthetic: dark-mode, minimal, high-signal — even when low-polish.
- Bilingual: `EN` for global reach, `IT` for the Italian audience. `IT` = colloquiale ma curato, dai del tu, frasi brevi; tech terms (ship, build, founder, indie) are fine.
- **Never use:** hustle, grind, "crushing it," revolutionary, disrupt, game-changer, 10x, ninja/rockstar/guru, "growth hack," synergy, "leverage" (corporate verb), "unlock," "supercharge," fake urgency, engagement-bait ("comment YES").
- **Health guardrail:** FitMesh stories are informational, not medical advice. No diagnostic or curative claims. Add a light "not medical advice" note when a frame touches health outcomes.
- Every story sequence: one idea, one audience, one CTA.

---

## Filled example

**Inputs:** `TOPIC` = "Which FitMesh insight card should ship first" · `PILLAR` = Building in public · `PRODUCT` = FitMesh · `LANGUAGE` = EN · `FRAME_COUNT` = 5 · `STICKER` = poll + question · `CTA_GOAL` = "Reply with the insight you'd want first"

**Frame-by-frame**
- **Frame 1 (hook):** On-screen: "Building the next FitMesh insight today. You pick which one." · Visual: dark-mode editor, hand on trackpad. · Sticker: none (let the hook breathe).
- **Frame 2:** On-screen: "Right now FitMesh meshes your wearables into one timeline. Next: it should tell you *one useful thing* per morning." · Visual: screen recording of the timeline view.
- **Frame 3:** On-screen: "So — which morning insight ships first?" · Visual: two card mockups side by side. · Sticker: **Poll**.
- **Frame 4:** On-screen: "Or something I haven't thought of?" · Visual: whiteboard with a couple of scribbled ideas. · Sticker: **Question**.
- **Frame 5 (CTA):** On-screen: "I'll build the winner this week and show you. Not medical advice — just a clearer signal." · Visual: FitMesh logo on dark background. · Sticker: link.

**Sticker copy**
- **Poll (Frame 3):** "Which morning insight first?" — Button A: "Sleep → recovery" · Button B: "Training load warning"
- **Question (Frame 4):** "What's the one thing you wish your health apps told you each morning?"

**CTA**
> Reply with the insight you'd want first — I'll build the winner this week and show the result here. Tap the link if you want to try FitMesh in the meantime.

**Follow-up note**
> Re-share the best question replies in tomorrow's story with a short answer each. Log recurring requests as demand signal for the Strategy Agent.

---

## How to use / update

- Copy the **Input slots** table, fill it, and paste it under the prompt when briefing the Copywriter Agent (see [copywriter-agent.md](../agents/copywriter-agent.md)).
- Stories are near-daily and disposable, so favor speed: this prompt should take one pass. Save only the sequences worth reusing.
- When a story sticker drives strong replies or profile clicks, log it in [memory/viral-posts.md](../memory/viral-posts.md) and note the pattern in [memory/learnings.md](../memory/learnings.md).
- Metrics in examples are the **baseline snapshot dated 2026-07-01 — replace with live figures** at each review. Source of truth for real product numbers: `personal-os`.
- Need a product fact not in the [product docs](../products/fitmesh.md)? Pull it from `personal-os` — don't invent it.
