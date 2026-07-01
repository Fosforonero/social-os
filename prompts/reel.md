# Reel Generation Prompt

Reusable prompt for producing a single Instagram/short-form REEL in Fosforonero's voice — hook, script, on-screen text, caption, hashtags, CTA — from a small set of inputs.

## Related
- [Instagram strategy](../content/instagram.md)
- [Content frameworks](../content/frameworks.md)
- [Brand voice](../brand/voice.md)
- [Tone](../brand/tone.md)
- [Writing style](../brand/writing-style.md)
- [Copywriter Agent spec](../agents/copywriter-agent.md)
- [FitMesh product doc](../products/fitmesh.md)
- [SplitVote product doc](../products/splitvote.md)

Deep product truth (roadmap, internal decisions) lives in `personal-os`. This prompt is the marketing lens only.

---

## Purpose

A reel is a 15–45 second video that earns one idea in the first second and delivers one takeaway by the last. It is our highest-reach format on Instagram, so the job of this prompt is to make reels that are useful and honest, not loud. Brand thesis to keep in the back of your head every time: *"I build software that turns fragmented signals into clarity and action."* Tagline: *From noise to signal.* / *Dal rumore al segnale.*

We optimize for saves and shares, not vanity plays. A reel someone sends to a friend beats a reel a thousand people scroll past.

---

## Input slots

Fill these before generating. If a slot is empty, ask — do not guess a product fact.

| Slot | What goes here | Example |
|---|---|---|
| `TOPIC` | The one idea this reel makes. One sentence. | "Why I merged three health apps into one screen" |
| `PILLAR` | One content pillar (see below). | Product & craft |
| `PRODUCT` | `FitMesh`, `SplitVote`, `none` (brand/journey), or `both`. | FitMesh |
| `LANGUAGE` | `EN` (global) or `IT` (local Italian audience). One per reel — never mix inside one post. | EN |
| `ANGLE` (optional) | The specific take/framework. Defaults to HPSLC. | Before / After |
| `CTA_GOAL` (optional) | What one action we want. Soft and honest. | "Try FitMesh free" |

**Pillars** (with weights, pick one): Building in public (~25%), Product & craft (~15%), Lessons & mistakes (~15%), Health & wearables (~15%, no medical claims), Social & decisions (~10%), Indie / solo-founder life (~10%), AI & dev tooling (~10%).

**Product one-liners** (use verbatim when the reel needs the pitch):
- FitMesh unifies the data from all your wearables into one clear, private, actionable health picture.
- SplitVote turns messy group opinions into one fair, fast decision.

---

## Output structure

Generate exactly these blocks, in this order:

1. **Hook (0–2s)** — one line, on screen and/or spoken. Lead with tension, a real number, a contrarian take, or a concrete promise. The first line must earn the second. No clickbait, no "wait for it," no engagement-bait.
2. **Script (beat by beat)** — the spoken/visual voiceover, broken into 4–7 short beats with rough timestamps. One idea per beat. Active voice, concrete nouns, real numbers. Analogy first for anything technical, then the concrete example, then the mechanism.
3. **On-screen text** — the captions that appear frame by frame (short, punchy, readable on mute). Most reels are watched without sound, so this must carry the idea on its own.
4. **Caption** — 2–5 short lines under the reel. Expand the takeaway, add one honest detail or number, then the CTA. Whitespace between lines.
5. **Hashtags** — 4–8, relevant and specific. No stuffing, no giant generic tags only.
6. **CTA** — one soft, honest call to action. Follow the build / try the product / reply with your take. Never manipulative, never fake urgency.
7. **B-roll / shot notes** — a short bulleted list of what to actually film or screen-record (dark-mode UI, terminal, hands, whiteboard). Keeps the aesthetic minimal and high-signal.

---

## Voice reminders

- Personal but polished. Honest, human, specific — but structured and credible. Vulnerability always has a point.
- Short-to-medium sentences. One idea each. Vary rhythm; a one-line sentence for emphasis is good.
- Show, don't hype. Concrete nouns and real numbers over adjectives.
- Explain like it's to a smart builder over coffee: analogy → example → mechanism. Define a term the first time.
- Emoji: 0–2, purposeful, often none. No emoji spam. No hashtag stuffing.
- Aesthetic: dark-mode, minimal, high-signal, engineering-meets-essay.
- Bilingual: `EN` for global reach, `IT` for the Italian audience. `IT` = colloquiale ma curato, dai del tu, frasi brevi; tech terms (ship, build, founder, indie) are fine.
- **Never use:** hustle, grind, "crushing it," revolutionary, disrupt, game-changer, 10x, ninja/rockstar/guru, "growth hack," synergy, "leverage" (corporate verb), "unlock," "supercharge," fake urgency, engagement-bait ("comment YES").
- **Health guardrail:** FitMesh reels are informational, not medical advice. No diagnostic or curative claims. Add a light "not medical advice" note whenever a reel touches health outcomes.
- Every reel: one idea, one audience, one CTA.

---

## Filled example

**Inputs:** `TOPIC` = "One screen instead of five health apps" · `PILLAR` = Product & craft · `PRODUCT` = FitMesh · `LANGUAGE` = EN · `ANGLE` = Before / After · `CTA_GOAL` = "Try FitMesh free"

**Hook (0–2s)**
> I own five wearables. Until last year, that meant five apps and zero answers.

**Script (beat by beat)**
- **0–2s:** "Five wearables. Five apps. Zero answers." (frustrated, deadpan)
- **2–6s:** "My watch said I slept fine. My ring said I didn't. My training app didn't know either existed."
- **6–14s:** "Think of it like five people describing the same day in five languages, and nobody's translating. That's your health data right now — trapped in silos."
- **14–24s:** "So I built the translator. FitMesh meshes every source into one timeline and finds the patterns across them — plain language, not raw numbers."
- **24–32s:** "Now one screen tells me: poor sleep three nights running, and my recovery score followed. That's an insight, not a dashboard."
- **32–38s:** "Your data, your device, private by default. Not medical advice — just a clearer picture."

**On-screen text (frame by frame)**
- "5 wearables. 5 apps. 0 answers."
- "Watch: slept fine. Ring: nope."
- "Your health data speaks 5 languages."
- "FitMesh = the translator."
- "One timeline. Cross-source patterns."
- "Insight, not numbers."
- "Private by default · not medical advice"

**Caption**
> I owned five wearables and still couldn't answer one simple question: am I actually recovering?
>
> Every device had its own app, its own numbers, no shared picture. So I built FitMesh — it meshes all of them into one timeline and surfaces the pattern in plain language.
>
> Baseline snapshot — replace with live figures: ~5,200 users, 4.6 on the App Store.
>
> Not medical advice, just a clearer signal. Free to try — link in bio.

**Hashtags**
> #quantifiedself #wearables #indiehackers #buildinpublic #healthtech #ouraring

**CTA**
> Try FitMesh free — link in bio. If you own more than one wearable, tell me which ones; I'm curious what mesh people are running.

**B-roll / shot notes**
- Phone home screen with 5 health-app icons, then all closing into one FitMesh icon.
- Dark-mode FitMesh timeline, sleep + recovery lines overlapping.
- Slow zoom on the plain-language insight card.
- Hands, natural desk light, minimal set.

---

## How to use / update

- Copy the **Input slots** table, fill it, and paste it under the prompt when briefing the Copywriter Agent (see [copywriter-agent.md](../agents/copywriter-agent.md)).
- Keep the filled example current: when a reel performs well, swap this example for that winner and log it in [memory/viral-posts.md](../memory/viral-posts.md).
- Metrics in examples are the **baseline snapshot dated 2026-07-01 — replace with live figures** at each review. Source of truth for real product numbers: `personal-os`.
- If the topic needs a product fact not in the [product docs](../products/fitmesh.md), stop and pull it from `personal-os` rather than inventing it.
