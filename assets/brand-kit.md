# Brand Kit — Fosforonero

The single visual and verbal reference for how the Fosforonero brand looks, sounds, and behaves in public. Pull from this before you ship anything with a logo, a color, or a bio on it.

**Related**
- [Voice](../brand/voice.md)
- [Tone](../brand/tone.md)
- [Writing style](../brand/writing-style.md)
- [Positioning](../brand/positioning.md)
- [Personality](../brand/personality.md)
- [Company](../knowledge/company.md)
- [Instagram content strategy](../content/instagram.md)
- [Reel prompt](../prompts/reel.md)

> Deep product facts, roadmap, and founder decisions live in **personal-os** (source of truth). This kit is the marketing lens: how the brand presents itself. When the truth moves upstream, refresh this.

---

## 1. Name & usage rules

**Brand / indie studio:** Fosforonero
**Person / founder:** Matteo Pizzi — Italian indie developer and solo founder, based in Italy.

### What the name means
From Italian *fosforo* (phosphorus — the idiom *"avere fosforo"* means "to have brains, to be sharp") + *nero* (black). Two readings, both true:

1. **Black phosphorus** — a cutting-edge 2D semiconductor. Advanced, precise tech.
2. **Phosphorus glows in the dark** — quiet intelligence that gives off light.

Essence, in one line: **quiet intelligence that gives off light.** Build calmly, think sharply, ship in the open.

### Writing the name
- Correct: **Fosforonero** — one word, capital F, lowercase rest.
- The handle is `@fosforonero` — always lowercase.
- Wrong: "Fosforo Nero", "FosforoNero", "FOSFORONERO", "fosfonero", "Fosforo-nero".
- Products are their own names, never sub-branded with a suffix: **FitMesh** (one word, capital F, capital M) and **SplitVote** (one word, capital S, capital V). Not "Fosforonero FitMesh", not "FitMesh by Fosforonero" in running copy — though "FitMesh, from Fosforonero" is fine once, for context.

### Pronunciation, when asked
Italian: *fos-fo-ro-NE-ro*. If someone butchers it, that is fine — do not make a bit out of correcting people.

### The founder / brand relationship
Matteo is the face; Fosforonero is the studio. In first person, the voice is Matteo's ("I shipped", "here's what I learned"). Fosforonero is the name on the door — used for the studio, the GitHub org (`Fosforonero`), and product attribution. Never speak as a faceless company ("we at Fosforonero are excited to announce"). One person builds this, and that is the point.

---

## 2. Tagline

**Primary — EN:** From noise to signal.
**Primary — IT:** Dal rumore al segnale.

**Secondary — EN:** Build quietly. Think sharply.

### Usage
- The primary tagline is the default: profiles, headers, the newsletter masthead, the pinned post, the About section.
- Match the tagline language to the audience of the surface: EN for global platforms (X, Reddit, IndieHackers, Hacker News, Product Hunt, YouTube, English LinkedIn/IG), IT for the Italian-language audience.
- Use the secondary line when you want the *how* rather than the *what* — a talk slide, a video outro, a merch line, an email sign-off.
- Do not translate the tagline word-for-word into other languages on the fly. EN and IT are the two locked forms. If a third language is ever needed, treat the phrase as a concept to re-express, not a string to translate.
- Never stack both taglines in one lockup. One line, one surface.

### The thesis behind it (the red thread)
> I build software that turns fragmented signals into clarity and action.

- **FitMesh:** scattered health data → one clear picture.
- **SplitVote:** scattered opinions → one fair decision.
- **The public journey:** scattered founder noise → a documented, useful story.

The tagline is the thesis compressed. Everything the brand makes should map back to *noise → signal*.

---

## 3. Color palette (dark-mode first)

The brand is dark-mode native: a near-black canvas with a single phosphor-green glow that does the accent work. The metaphor is literal — phosphorus glowing in the dark. One light source, a lot of quiet space around it. Restraint is the aesthetic.

### Core palette

| Role | Name | Hex | Notes |
|---|---|---|---|
| Accent (primary) | Phosphor Green | `#39FF9E` | The glow. Signal color. Use sparingly — one accent per view. |
| Accent (deep) | Phosphor Deep | `#12C77A` | For text/links on light surfaces where `#39FF9E` fails contrast. |
| Canvas | Void | `#0A0C0E` | Primary background. Near-black, faint cool tint. |
| Surface | Carbon | `#14171A` | Cards, panels, code blocks — one step above the canvas. |
| Surface (raised) | Slate | `#1E2328` | Hover states, elevated panels, borders that need presence. |
| Hairline | Ash | `#2A3037` | Dividers, 1px borders, subtle grid lines. |
| Text (primary) | Bone | `#E8ECEF` | Body text on dark. Not pure white — pure white glares. |
| Text (secondary) | Fog | `#9AA4AD` | Captions, metadata, muted labels. |
| Text (tertiary) | Slate Text | `#5C666F` | Timestamps, disabled, least-important detail. |

### Support colors (use rarely, for meaning not decoration)

| Role | Hex | When |
|---|---|---|
| Success | `#39FF9E` | Reuse the accent — green already reads as "good/live". |
| Warning | `#F5C451` | Caution states, "baseline snapshot" flags in dashboards. |
| Alert | `#FF6B6B` | Errors, "failed idea" tags in memory logs. Never for hype. |
| Info | `#5FB0FF` | Neutral links in dense UI where green would compete. |

### The glow rule
Phosphor Green is a light source, not a paint. It works because it is surrounded by dark. Budget: **roughly one accent element per view** — a single CTA, an active nav item, a highlighted number, the logo mark. If two things glow, nothing glows. Apply it to: the logo mark, one CTA per screen, the "signal" in a noise→signal graphic, an active/live state, and a single emphasized metric.

### Contrast & accessibility
- Body text (Bone `#E8ECEF`) on Void `#0A0C0E` clears WCAG AA comfortably.
- `#39FF9E` on `#0A0C0E` is bright enough for large text, UI, and mark; for small green text on light backgrounds use **Phosphor Deep `#12C77A`** instead.
- Never green text on green, or green on Slate `#1E2328` at small sizes — check contrast before shipping.
- Provide a light-mode fallback only where the platform forces it (some email clients): Void becomes Bone, Bone text becomes `#14171A`, accent becomes Phosphor Deep `#12C77A`.

---

## 4. Typography

Direction: an **engineering-meets-essay** pairing. A clean geometric sans for headings and UI, a monospace for numbers/code/labels, and a comfortable reading face for long-form. Type carries most of the brand — the visuals are mostly type on dark.

| Layer | Typeface | Fallback stack | Use |
|---|---|---|---|
| Display / headings | **Inter** (tight tracking, weights 600–700) | `Inter, "Helvetica Neue", Arial, sans-serif` | Titles, post headers, cover cards. |
| Body / long-form | **Inter** (400–500) or a serif for the newsletter/essays | `Inter, system-ui, sans-serif` (or `Georgia, serif` for essays) | Paragraph text, captions. |
| Mono / signal | **JetBrains Mono** | `"JetBrains Mono", "SF Mono", Menlo, monospace` | Numbers, metrics, code, the handle, tags, `noise → signal` label. |

### Rules
- Prefer open-source, widely available faces (Inter, JetBrains Mono) so the system is reproducible without licensing friction.
- Numbers are load-bearing in this brand — set real metrics in the mono face to make them feel precise and honest.
- Headline tracking slightly tight; body tracking default. Generous line-height (1.5–1.6) on body; whitespace is part of the design.
- Two type families on screen at once, maximum three (display + body + mono). Never more.
- No all-caps for long strings. Small-caps or tracked caps are fine for short labels ("LIVE", "BASELINE").

---

## 5. Logo concept & usage

### Concept
The mark is the brand thesis made visible: **noise resolving into signal.** A cluster of scattered dim dots or short strokes on the left settling into one clean, glowing Phosphor Green form on the right — read it as data points meshing into a single line, or an "f" (for Fosforonero) emerging from static. Quiet on the left, light on the right.

- **Wordmark:** `fosforonero` set in Inter (or JetBrains Mono for the more "engineered" contexts), lowercase, tight tracking, with the single glowing accent applied to one letter or the trailing mark — not the whole word.
- **Mark alone:** the resolved glyph (the "signal" dot/line/f) in Phosphor Green, usable as avatar and favicon.

### Usage
- **Preferred:** Phosphor Green mark on Void `#0A0C0E` or Carbon `#14171A`.
- **On light (rare):** mark in Phosphor Deep `#12C77A`; wordmark in `#14171A`.
- **Monochrome:** Bone `#E8ECEF` mark on dark, or `#14171A` on light — for one-color contexts (stamps, embroidery, faxable docs).
- **Clear space:** keep padding around the mark equal to the height of the mark's core glyph. Do not crowd it.
- **Minimum size:** mark legible at 24px (favicon/avatar); wordmark legible at 16px height.

### Logo don'ts
- Don't apply the glow to the entire wordmark — the accent is a single light source.
- Don't add gradients across the whole logo, drop shadows, bevels, or outer glows heavier than a soft 1–2px bloom.
- Don't recolor the mark outside the palette (no blue, no purple, no rainbow).
- Don't rotate, stretch, condense, or outline the wordmark.
- Don't place the mark on a busy photo without a solid dark scrim behind it.

---

## 6. Voice quick-reference

Full detail in [voice.md](../brand/voice.md), [tone.md](../brand/tone.md), and [writing-style.md](../brand/writing-style.md). The short version:

**Register:** Founder voice — honest, human, specific, but structured and credible. Vulnerability always has a point (a lesson, a number, a takeaway). Never corporate, never oversharing.

**Style:** Short-to-medium sentences. One idea per sentence, mostly. Active voice. Concrete nouns and real numbers over adjectives. Explain technical things analogy-first, then a concrete example, then the mechanism — like explaining to a smart builder over coffee.

**Words we use:** build, ship, craft, indie, signal, noise, clarity, in public, useful, real, honestly, small, focus, momentum, compounding, taste, quietly, tradeoff, "here's what I learned," "here's the number," "in plain terms."

**Words we never use:** hustle, grind, "crushing it," revolutionary, disrupt, game-changer, 10x, ninja/rockstar/guru, "growth hack" (as clickbait), synergy, "leverage" (as a corporate verb), "unlock," "supercharge," fake urgency, empty hype, humble-brag, dunking on people, engagement-bait ("comment YES").

**Emoji & formatting:** 0–2 emoji per post, purposeful, often none on long-form. No hashtag stuffing. Whitespace for readability. Bold sparingly.

**Health guardrail:** FitMesh is health-adjacent. Health content is **informational, not medical advice** — no diagnostic or curative claims, add a light "not medical advice" note where relevant. Hard rule.

---

## 7. Bio boilerplates

Reuse and trim to fit each platform's limit. Match language to audience. Deeper backstory lives in [company.md](../knowledge/company.md).

### Short — EN (≤160 chars, for X / IG bio)
> Italian indie dev building software that turns noise into signal. FitMesh (wearable health) + SplitVote (fair group decisions). Building in public. 🟢

### Short — EN (one-liner, ≤100 chars)
> Solo founder, Fosforonero. From noise to signal. FitMesh + SplitVote, built in public.

### Short — IT (≤160 char, per X / IG)
> Indie dev italiano. Costruisco software che trasforma il rumore in segnale. FitMesh (salute da wearable) + SplitVote (decisioni di gruppo eque). Building in public. 🟢

### Long — EN (LinkedIn / About / newsletter)
> I'm Matteo Pizzi, an Italian indie developer and solo founder building under the name Fosforonero. I make small, well-crafted software that turns fragmented signals into clarity and action.
>
> Two products are live: **FitMesh** unifies the data from all your wearables into one clear, private, actionable health picture. **SplitVote** turns messy group opinions into one fair, fast decision.
>
> I build in public — real numbers, real failures, real lessons — because transparency compounds trust and helps other makers. I optimize for the long term, not viral spikes.
>
> From noise to signal.

### Long — IT (LinkedIn IT / About)
> Sono Matteo Pizzi, sviluppatore indie e solo founder italiano. Lavoro con il nome Fosforonero e costruisco software piccolo e curato che trasforma segnali frammentati in chiarezza e azione.
>
> Due prodotti sono live: **FitMesh** unisce i dati di tutti i tuoi wearable in un quadro della salute unico, chiaro, privato e utile. **SplitVote** trasforma le opinioni disordinate di un gruppo in una decisione unica, equa e veloce.
>
> Costruisco in pubblico — numeri veri, errori veri, lezioni vere — perché la trasparenza costruisce fiducia nel tempo e aiuta altri maker. Punto sul lungo periodo, non sui picchi virali.
>
> Dal rumore al segnale.

### Product one-liners (locked — use verbatim)
- **FitMesh:** FitMesh unifies the data from all your wearables into one clear, private, actionable health picture.
- **SplitVote:** SplitVote turns messy group opinions into one fair, fast decision.

---

## 8. Handle & naming across platforms

**Primary handle:** `@fosforonero` — use it everywhere it's available, lowercase, no separators.

- If `@fosforonero` is taken on a platform, prefer close variants in this order: `@fosforonero.dev`, `@fosforonero_`, `@matteo.fosforonero`. Record the actual handle used per platform in your platform docs so cross-links stay correct.
- Display name convention: **Matteo Pizzi** or **Matteo — Fosforonero** on personal-forward platforms (X, LinkedIn); **Fosforonero** where the studio/product leads.
- Product accounts (if/when created) get their own names (`@fitmeshapp`, `@splitvote`) — do not run products through the personal handle unless it's a founder post.
- Email/newsletter sender name: **Matteo (Fosforonero)** so replies feel like they reach a person.

---

## 9. Visual do / don't

**Do**
- Start from the Void `#0A0C0E` canvas. Dark-mode first, always.
- Let one Phosphor Green element carry the eye. One glow per view.
- Use real screenshots, real numbers, real UI. Show the product, not stock metaphors.
- Keep generous whitespace and a tight grid. High signal, low clutter.
- Set numbers in the mono face so metrics feel precise.
- Label any illustrative metric as a "baseline snapshot — replace with live figures."
- Keep covers scannable: one idea, big, readable at thumbnail size.

**Don't**
- No bright/light backgrounds as default, no white-heavy decks.
- No rainbow gradients, neon overload, or more than one accent glow per view.
- No stock-photo handshakes, no generic "startup" imagery, no clip art.
- No emoji spam, no meme-stacked text, no arrow-and-circle "gooroo" thumbnails.
- No fake dashboards or invented metrics presented as real.
- No hype typography (giant all-caps + exclamation marks + fire).
- No busy patterns behind the logo or text without a dark scrim.

---

## 10. Image & reel style guide

The look: **calm, dark, high-signal, engineering-meets-essay.** If it feels loud, it's off-brand. If it feels like a quiet, well-lit workshop at night, it's right.

### Stills, carousels, covers
- **Canvas:** Void `#0A0C0E` or Carbon `#14171A`. One accent element in Phosphor Green.
- **Layout:** strong left/top-aligned type, mono for numbers and tags, one focal point.
- **Screenshots:** real FitMesh/SplitVote UI on the dark canvas, rounded corners, thin Ash `#2A3037` border, subtle soft shadow — no heavy device frames.
- **Carousels:** slide 1 is a scannable hook (tension, number, or contrarian take — never clickbait); each following slide is one idea; last slide is a soft, honest CTA (follow the build / try the product / reply with your take).
- **Charts/metrics:** minimal axes, Fog `#9AA4AD` labels, the highlighted line/number in Phosphor Green, everything else muted. Always flag baseline metrics.

### Reels & video
See the reel prompt in [reel.md](../prompts/reel.md) for scripting. Visual direction:

- **Grade:** dark, cool, low-key lighting. Screen-recording + face-to-camera + clean b-roll of the actual build (editor, terminal, the app running).
- **Captions:** burned-in, Inter, high contrast (Bone on a subtle dark scrim), one line at a time. Keyword or number in Phosphor Green.
- **Pace:** calm but not slow. First 2 seconds earn the next 2 — open on a number, a real problem, or a concrete promise. No "wait for it," no fake countdowns, no engagement-bait.
- **Structure (default):** hook → the problem → what I built/learned → the number → soft CTA. Mirrors the HPSLC framework.
- **Sound:** understated. Low-key instrumental or ambient room tone; product/UI sounds where they add clarity. No trend-chasing audio that fights the calm tone.
- **Length:** 15–45s for reels; longer only when the substance earns it.
- **Motion:** minimal, purposeful. Type settles into place (the noise→signal motion), numbers count up once, the accent element is the last thing to resolve. No frantic zoom-punches.

### Micro-motion signature
Where motion is available, reuse the brand gesture: **scattered/dim → resolving into one glowing element.** A metric assembling from fragments, captions snapping from blur to sharp, the mark forming from static. It is the tagline, animated: *from noise to signal.*

---

## How to use / update this kit

- Treat this file as the reference, not the archive. Before you design or write anything public, skim the relevant section.
- When a value changes for real (a new locked handle, an updated font, a refined logo), edit it **here first**, then propagate to the platform docs and templates that reference it.
- Metrics are not stored in this kit — they live in [analytics/metrics.md](../analytics/metrics.md) and are always labeled "baseline snapshot — replace with live figures."
- If deep product truth shifts (naming, positioning, a new product), update **personal-os** first (source of truth), then reflect the marketing-facing change here.
- Review at each monthly step-back alongside positioning and voice, so the visual and verbal brand stay in sync.

*As of 2026-07-01.*
