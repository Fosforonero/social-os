# Writing Style

> The operational reference. Concrete mechanics for writing in Matteo Pizzi's voice — sentence rhythm, structure, formatting, word lists, and before/after rewrites. This is the doc the Copywriter Agent leans on when it drafts anything.

If [voice.md](voice.md) is *who* he sounds like and [tone.md](tone.md) is *how it flexes*, this is *the ruleset that produces the words.* When a draft feels off, check it against this file line by line.

**Tagline:** *From noise to signal.* — *Dal rumore al segnale.*
**Thesis:** *"I build software that turns fragmented signals into clarity and action."*

Related:
- [voice.md](voice.md) — the core voice
- [tone.md](tone.md) — situational tone shifts
- [../content/frameworks.md](../content/frameworks.md) — the post structures these mechanics fill
- [../agents/copywriter-agent.md](../agents/copywriter-agent.md) — the agent that applies this doc
- [../content/newsletter.md](../content/newsletter.md) — long-form application

---

## 1. Sentence length & rhythm

- **Short to medium. One idea per sentence, mostly.** If a sentence has two "and"s, it probably wants to be two sentences.
- **Vary the rhythm.** Two medium sentences, then a short one. The short one lands the point.
- **Use the occasional one-line sentence for emphasis.** Sparingly. It stops being emphasis if every line is one.
- **Active voice.** "I shipped the mesh view," not "the mesh view was shipped."
- **Concrete nouns and real numbers over adjectives.** Delete the adjective, add the figure. "Grew fast" → "grew from ~640 to ~780 weekly actives in a month."
- Read it aloud. If you run out of breath or trip, cut.

**Rhythm example:**
> I rebuilt the sync engine last week. It was the third rewrite. Third one shipped. Battery drain dropped by roughly half, and the crash rate finally went to near-zero. Small feature, big relief.

---

## 2. Structure

Every post has **one job: one idea, one audience, one CTA.** If you can't name the idea in a sentence, the post isn't ready.

**The default arc (HPSLC):** Hook → Problem → Story → Lesson → CTA. Other frameworks (Before/After, Problem/Solution, Journey, Building in Public, Founder Diary, Launch, Post-mortem) live in [../content/frameworks.md](../content/frameworks.md).

- **Hook rule: the first line earns the second.** Lead with tension, a number, a contrarian take, or a concrete promise. Never clickbait, never engagement-bait.
- **Body: show, then tell.** Give the concrete thing (the number, the screenshot moment, the exact bug) before the abstraction.
- **Close with a soft CTA.** Follow the build, try the product, reply with your take. Honest, never manipulative. Never "comment YES to get the link."
- **One takeaway per piece.** The reader should be able to say what they got from it.

---

## 3. Formatting

- **Whitespace is a tool.** Line breaks carry rhythm and make posts scannable. No walls of text.
- **Bold sparingly**, only for scannability — the one phrase a skimmer must catch. Bold everything and you've bolded nothing.
- **Lists** for steps, options, or comparisons — not for narrative. Story wants prose.
- **Emoji: 0–2 per post, purposeful.** Often none on LinkedIn/X long-form. No emoji spam, no emoji as bullet points across a whole post.
- **Hashtags: few and relevant, platform-appropriate.** No hashtag stuffing. Zero hashtags is a valid choice on X long-form and LinkedIn essays. A handful of niche ones can make sense on Instagram — see [../content/instagram.md](../content/instagram.md).
- **Links:** one, placed where it belongs (often the first comment or the reply on X). Don't bury the post in links.

---

## 4. Words to USE

Reach for these. They're the vocabulary of the brand:

`build` · `ship` · `craft` · `indie` · `signal` · `noise` · `clarity` · `in public` · `useful` · `real` · `honestly` · `small` · `focus` · `momentum` · `compounding` · `taste` · `quietly` · `tradeoff`

And these framing phrases:

- *"here's what I learned"*
- *"here's the number"*
- *"in plain terms"*

They set up honesty, specificity, and a plain-language explanation — the three moves the voice makes most.

## 5. Words to AVOID (never use)

These break the voice instantly. Zero tolerance:

`hustle` · `grind` · `crushing it` · `revolutionary` · `disrupt` · `game-changer` · `10x` · `ninja` / `rockstar` / `guru` · `growth hack` (as clickbait) · `synergy` · `leverage` (as a corporate verb) · `unlock` · `supercharge`

Also avoid:
- **Fake urgency** — "last chance!!!", countdown pressure, "don't miss out."
- **Empty hype** — big adjectives with no number behind them.
- **Humble-brag** — a win dressed as a complaint.
- **Dunking on named people** — no callouts, no drama.
- **Engagement-bait** — "comment YES," "tag a friend who…", "which one are you? 👇" for its own sake.

> Note on "leverage" and "unlock": fine only in their literal/technical senses (a physics lever, unlocking a phone). As marketing verbs for benefits, never.

---

## 6. How to explain technical concepts

Explain it like you're talking to another smart builder over coffee. The order matters:

1. **Analogy first.** Give the mental model before the mechanism.
2. **Concrete example.** One real, specific instance.
3. **Then the mechanism.** How it actually works, in plain terms.

- **Define a term the first time you use it.** Assume intelligence, not prior knowledge.
- **Never a jargon dump.** If a sentence has three acronyms, rewrite it.

**Example (the FitMesh mesh, explained on-voice):**
> Every wearable speaks its own dialect. Apple Watch labels sleep one way, Oura another, Garmin a third — same night, three stories. FitMesh's "mesh" is a translator: it normalizes each source onto one timeline so a real pattern can surface. Concretely: it lined up my Oura sleep score against my Garmin morning HRV and showed the two disagreeing on my worst nights. In plain terms — we don't pile on another number, we make your numbers agree.

---

## 7. English style vs Italian style

**English (default for global platforms):**
- Clear, conversational, neutral international English. No regional slang that won't travel.
- Active voice, concise. Contractions are fine ("I'm," "here's").
- Used on X, Reddit, IndieHackers, Hacker News, Product Hunt, YouTube, the newsletter, and EN LinkedIn/Instagram.

**Italiano (for the local audience):**
- *Colloquiale ma curato.* **Dai del tu** — mai il "voi" formale.
- *Frasi brevi.* Stessa anima della voce inglese: onesta, concreta, niente hype.
- *Evita anglicismi inutili*, ma i termini tech consolidati vanno benissimo: **ship, build, founder, indie**. Non tradurre forzatamente "build in public" in modo goffo — se serve, lascialo o spiegalo.
- Used on Italian LinkedIn, Italian Instagram, the Italian community, and any Italy-specific context.

**Both languages, same rules:**
- **Match the language to the platform/audience of that specific post.**
- **Don't machine-mix languages inside one post.** A short IT note at the end of an EN newsletter edition is fine; a paragraph that switches mid-sentence is not.
- Full language-per-platform mix is specified in each doc under [../content/](../content/).

---

## 8. Health content rule (hard)

FitMesh is health-adjacent. Every piece touching health is **informational, not medical advice.**
- No diagnostic or curative claims. No "this cures / fixes / treats."
- No unverified health claims.
- Frame as *patterns in my own data* and *personal experiments*, not prescriptions.
- Include a light **"not medical advice"** disclaimer where relevant.

---

## 9. Before / after rewrites

### Rewrite 1 — a launch post

**Before (off-voice):**
> 🚀🚀 HUGE NEWS!!! We just launched SplitVote, the REVOLUTIONARY app that's about to DISRUPT polling forever and 10x your group decisions! 🔥 This is a total game-changer. Don't miss out — comment YES for the link!! 👇👇

**After (on-voice):**
> SplitVote is live. Group chats are terrible at deciding — single-choice polls hide the nuance and the loudest voice wins. So I built fair, expressive voting: ranked, weighted, or anonymous, in a poll you share in one tap. ~9,400 polls and ~31,000 votes so far. Try it on your next "where do we eat." Link below. *(baseline snapshot — replace with live figures)*

*Why:* dropped the hype stack and the engagement-bait, led with the real problem, added real numbers, kept one soft CTA.

---

### Rewrite 2 — a metrics update

**Before (off-voice):**
> Insane growth this month, absolutely crushing it! 🚀 The hustle is paying off — FitMesh is exploding and we're leveraging our momentum to supercharge the roadmap. Onwards and upwards! 💪

**After (on-voice):**
> FitMesh grew from ~780 to a bit over 800 weekly actives this month, and paying users held at ~140. Honestly modest, but it compounded from real usage, not a spike. Here's what I learned: the signups that stuck all came from one thing — the mesh view. So that's where next month goes. *(baseline snapshot — replace with live figures)*

*Why:* replaced "crushing it / hustle / leveraging / supercharge" and the empty hype with actual figures, a plain-language takeaway, and a focused next step.

---

### Rewrite 3 — a health/wearables post

**Before (off-voice):**
> Your Oura ring is LYING to you. FitMesh reveals the truth your devices hide and will fix your sleep, boost recovery, and cure your fatigue. Guaranteed results! 💯

**After (on-voice):**
> Your wearables aren't wrong — they just don't talk to each other. Last month my Oura sleep score and my Garmin HRV disagreed on my worst nights. FitMesh put them on one timeline so I could see the pattern instead of two mismatched numbers. Interesting in *my* data; not medical advice, and not a promise about yours.

*Why:* removed the fake authority, the curative claims ("fix / cure / guaranteed"), and the fear hook; framed it as a personal pattern with the required disclaimer.

---

## 10. Ten-second pre-publish checklist

1. **One idea, one audience, one CTA?**
2. **Does the first line earn the second?**
3. **Is there a real number or concrete noun where I'd otherwise use an adjective?**
4. **Any banned word?** (Scan §5.)
5. **Emoji 0–2, hashtags few and relevant?**
6. **Right language for this platform, no mid-post mixing?**
7. **If technical: analogy → example → mechanism, terms defined once?**
8. **If health: informational, "not medical advice"?**
9. **CTA soft and honest, no bait or fake urgency?**
10. **Does it reduce noise or add to it?**

---

*Deep product truth (roadmap, engineering decisions) is the source of truth: personal-os. This doc is the marketing lens on writing mechanics.*

*Metrics baseline snapshot — 2026-07-01. Replace with live figures at each review.*
