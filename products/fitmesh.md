# FitMesh — Marketing Doc

> The marketing lens on FitMesh: what it is, who it's for, how we talk about it, and what we ship as content. Deep product truth (roadmap, architecture, decisions) is **source of truth: personal-os**. This doc turns those facts into audience-facing growth.

**Product one-liner:** FitMesh unifies the data from all your wearables into one clear, private, actionable health picture.

**Brand thesis it serves:** *I build software that turns fragmented signals into clarity and action.* For FitMesh: scattered health data → one clear picture. That's the tagline made literal — *from noise to signal.*

> **Health-compliance guardrail (hard rule):** FitMesh is an informational wellness product, not a medical device. All FitMesh content is **informational, not medical advice**. No diagnostic or curative claims, no "FitMesh detected/treated/prevented X." Include a light "not medical advice" disclaimer where relevant. See the ready-to-use disclaimers at the bottom of this doc.

## Related

- [../brand/positioning.md](../brand/positioning.md) — where FitMesh sits in the market
- [../brand/audience.md](../brand/audience.md) — segments this product speaks to
- [../brand/voice.md](../brand/voice.md) — how we say it
- [products/splitvote.md](splitvote.md) — the sibling product, same through-line
- [../research/wearables.md](../research/wearables.md) — the domain we track
- [../research/health.md](../research/health.md) — health-space research and claim hygiene
- [../research/competitors.md](../research/competitors.md) — competitive landscape
- [../knowledge/faq.md](../knowledge/faq.md) — shared Q&A across products

---

## 1. Status at a glance

- **Status:** Live. Public launch **November 2024** (iOS app + web). Android on the roadmap.
- **Category:** Device-agnostic health data aggregation + insight layer. Freemium.
- **Baseline snapshot — replace with live figures at each review (2026-07-01):**
  - ~5,200 total users
  - ~780 weekly active
  - ~140 paying (freemium)
  - ~€1,150 MRR
  - App Store rating 4.6

Use these numbers only with the "baseline snapshot" label. Never publish a metric we can't back up — honesty over a rounder number.

---

## 2. Mission

Give people one honest, private, useful picture of their own health — instead of five apps that each show a slice and none that show the whole.

Most people who care about their health already wear the hardware. The problem isn't data; it's that the data is scattered. FitMesh exists to close that gap: pull the signals together, find the patterns that only show up when sources talk to each other, and say something plain and useful about them. The user owns the data. FitMesh just makes it legible.

---

## 3. Target audience

The people who already generate the data and are frustrated it doesn't add up.

- **Quantified-self enthusiasts** — track everything, want it in one place, hate re-typing numbers between apps.
- **Multi-device owners** — an Apple Watch on the wrist, an Oura ring at night, a Garmin for runs. Three apps, three truths, no reconciliation.
- **Endurance / athletic hobbyists** — runners, cyclists, triathletes who want recovery and load to line up with sleep and HRV.
- **Biohackers and self-experimenters** — run n=1 tests and need cross-source data to read the result.
- **Longevity-curious people** — treat health as a long game and want trends, not daily noise.

See [../brand/audience.md](../brand/audience.md) for the full segment map. In canon terms this is audience segment 3 (quantified-self / health-tech / longevity).

---

## 4. Pain points (the "before")

1. **Silos.** Every device has its own app, its own numbers, its own definition of "recovery." Nothing shares a picture.
2. **Numbers without meaning.** You get a resting heart rate and a sleep score. So what? No context, no "here's what changed and why it might matter."
3. **No cross-source pattern.** The insight that matters — "your HRV drops the day after late workouts" — needs two sources to talk. Single-device apps can't see it.
4. **Manual reconciliation.** People keep spreadsheets to merge what their gadgets won't. That's a chore, and chores get abandoned.
5. **Data lock-in and privacy worry.** Health data is the most personal data there is, spread across vendors with unclear terms. People want ownership, not another silo.

---

## 5. USP (the "after")

**FitMesh is the layer above your gadgets, not another gadget's app.**

Three things stack into the difference:

- **Device-agnostic mesh.** One timeline from Apple Watch, Garmin, Oura, Whoop, Fitbit, Apple Health, and more. Not a single-source app — the connective tissue between all of them.
- **Cross-source insights.** Patterns that only appear when sources are combined, turned into plain-language, actionable observations. Insights, not just numbers.
- **Privacy-first ownership.** The user owns their data. No dark patterns, no quiet resale. This is a value, not a feature footnote — see [../brand/values.md](../brand/values.md) (Respect the user).

**The one-sentence version:** *Your data, finally in one place — with insights, not just numbers.*

---

## 6. Competitors / alternatives

Deep competitive analysis lives in [../research/competitors.md](../research/competitors.md). Marketing summary:

| Alternative | What it is | Where FitMesh differs |
|---|---|---|
| Apple Health / Google Fit | OS-level aggregators | Store data; thin on cross-source *insight* and cross-ecosystem reach. FitMesh reads across platforms and interprets. |
| Gyroscope | Life-tracking + insights | Closest in spirit; FitMesh leads on device-agnostic mesh + privacy-first ownership positioning. |
| Welltory | HRV / stress focus | Narrower lens; FitMesh meshes the full picture, not one metric. |
| Bearable | Symptom & mood tracking | Manual-log heavy; FitMesh is device-first and automatic. |
| Exist.io | Correlation dashboard | Overlaps on correlations; FitMesh is health-native and mobile-first with a cleaner insight layer. |
| Native Whoop / Oura / Garmin apps | Single-source, excellent within their walls | Each is one silo. FitMesh is the layer that unifies them. |

**Positioning rule:** we don't dunk on any of these (see voice canon — no dunking on named people/products). Whoop, Oura, and Garmin make great hardware; FitMesh is complementary, not a replacement. The pitch is "above them," not "instead of them."

---

## 7. Roadmap at a glance

> **Source of truth: personal-os.** The real roadmap, sequencing, and product decisions live in the founder-memory repo. This is the marketing-safe summary — directional, not a promise of dates. Refresh it whenever personal-os changes.

- **Shipped:** iOS app + web, multi-source meshing, cross-source insights, privacy-first data ownership.
- **On the roadmap (directional):** Android app, more source integrations, richer cross-source pattern detection, and deeper insight explanations.

**Marketing guardrail:** don't pre-announce hard dates or unshipped features as if live. "On the roadmap" and "we're working on it" are honest; "launching next month" is a commitment we only make when personal-os says so. Under-promise, then ship.

---

## 8. FAQ

Shared cross-product FAQ lives in [../knowledge/faq.md](../knowledge/faq.md). FitMesh-specific:

**Which devices does FitMesh work with?**
The major wearables and health sources — Apple Watch, Garmin, Oura, Whoop, Fitbit, and Apple Health — meshed into one timeline. New integrations land over time; check the app for the current list.

**Is FitMesh a medical device? Can it diagnose anything?**
No. FitMesh is an informational wellness product, not a medical device. It shows you your own data and patterns in plain language. It does not diagnose, treat, or prevent anything. For medical questions, talk to a clinician. (Not medical advice.)

**Who owns my data?**
You do. Privacy-first data ownership is a core promise, not a setting we bury. Your data is yours to see and control.

**Is there a free version?**
Yes — FitMesh is freemium. There's a free tier, with paid features for people who want more.

**Do I need to buy new hardware?**
No. FitMesh sits above the devices you already own. If anything, it's the reason you don't need a sixth app.

**Android?**
On the roadmap. Today it's iOS + web. (Source of truth for timing: personal-os.)

**Does FitMesh replace my Oura / Whoop / Garmin app?**
No — it complements them. Keep the apps you like; FitMesh is the layer that finally lets them share one picture.

---

## 9. Common misconceptions

- **"It's just another health app."** No — it's the layer *above* your health apps. Different job. The value shows up precisely when you own more than one device.
- **"It gives medical advice."** No. Informational patterns in plain language, never diagnosis or treatment. Hard rule.
- **"You need to be a biohacker."** No. If you own two wearables and are tired of two truths, you're the user.
- **"More numbers = more value."** The value is fewer, clearer signals — not a bigger dashboard. From noise to signal.
- **"It sells my data."** No. Privacy-first ownership; the user owns their data. That's the whole point.

---

## 10. Marketing angles

Canon angles, expanded into how we actually use each one.

1. **"Your data, finally in one place."** The founding frustration. Lead with the mess (multiple apps, no shared picture), resolve to one timeline.
2. **"Insights, not just numbers."** Attack the "so what?" gap. Show a raw metric, then the plain-language observation it becomes.
3. **"The health layer above your gadgets."** Positioning angle. FitMesh isn't a competitor to your ring — it's the tissue between all of them.
4. **Privacy-first quantified self.** For the audience that reads terms of service. Ownership as the differentiator.
5. **The longevity / self-experiment audience.** Health as a long game; trends over daily noise; n=1 experiments that need cross-source data to read.

**Angle-to-pillar mapping** (see [../content/frameworks.md](../content/frameworks.md)):
- Pillar 4 (Health & wearables, ~15%) is FitMesh's home — always no-medical-claims.
- Pillar 2 (Product & craft) — how the mesh works, design decisions.
- Pillar 1 (Building in public) — FitMesh metrics and milestones.

---

## 11. Storytelling opportunities

- **The origin.** FitMesh was born in 2023 Q2 from Matteo's own frustration juggling wearable apps. That's the truest hook: a maker who built the tool he needed. (Timeline: [../knowledge/timeline.md](../knowledge/timeline.md).)
- **The reconciliation spreadsheet.** The universal "before" — everyone who tracks has, at some point, tried to merge their data by hand. FitMesh is what replaces the spreadsheet.
- **The pattern you couldn't see.** A cross-source observation that no single app could surface — the moment two data streams finally talk. Frame as illustration, not medical claim.
- **Privacy as a stance.** Why data ownership was non-negotiable from day one. Ties FitMesh to the brand's "respect the user" value.
- **The through-line.** FitMesh (health data → insight) and SplitVote (opinions → decision) are the same idea in two domains. Use to connect the product story to the founder story.

---

## 12. Ready-to-use hooks

First line earns the second. No clickbait, no engagement-bait. Pick per platform.

**English (global — X, Reddit, IndieHackers, English LinkedIn/IG):**
- "I own three wearables and had three versions of the truth. So I built the one that reconciles them."
- "Your ring, your watch, and your scale don't talk to each other. That's the whole problem FitMesh solves."
- "A resting heart rate of 58 means nothing on its own. Context is the product."
- "I used to keep a spreadsheet to merge my health data. Then I got tired of being my own integration layer."
- "The most personal data you own is scattered across five apps you don't control. FitMesh puts it in one you do."
- "Nobody needs a sixth health app. They need one that reads the other five."

**Italiano (locale — LinkedIn IT, IG IT):**
- "Ho tre wearable e tre versioni della verità. Così ho costruito quello che le mette d'accordo."
- "L'anello, l'orologio e la bilancia non si parlano. È esattamente il problema che FitMesh risolve."
- "Un battito a riposo di 58 da solo non dice niente. Il contesto è il prodotto."
- "I tuoi dati più personali sono sparsi in cinque app che non controlli. FitMesh li mette in una che è tua."

Keep hooks honest — every one of these maps to something true in this doc. If a hook drifts toward a health claim, cut it.

---

## 13. Content ideas

Concrete, ready to drop into [../calendar/ideas.md](../calendar/ideas.md) and route through the calendar. Each has a pillar and a platform lean.

1. **"One timeline" carousel (IG/LinkedIn, Pillar 4).** Slide 1: five app icons, five separate charts. Slide 5: one FitMesh timeline. The visual argument for the mesh.
2. **"So what?" thread (X, Pillar 4).** Take a common metric (HRV, resting HR, sleep score), show why the raw number is meaningless alone, and how cross-source context makes it useful. End with the disclaimer.
3. **Build-log: adding a source (X/YouTube, Pillar 2).** How a new integration gets wired in, the taste decisions, the tradeoffs. Craft content, no health claims needed.
4. **Origin post (LinkedIn/newsletter, Pillar 3+6).** The reconciliation spreadsheet story — the frustration that became FitMesh in 2023.
5. **Privacy stance essay (newsletter/LinkedIn, Pillar 2+6).** Why data ownership was non-negotiable, and what that costs to build. Honest tradeoffs.
6. **Metrics milestone (IndieHackers/X, Pillar 1).** "FitMesh crossed [X] — here's what moved it," using live figures (never the baseline snapshot as if current).
7. **Reddit value comment (r/QuantifiedSelf, r/Wearables, Pillar 4).** Answer a real "how do I combine my Oura and Garmin data" question genuinely; mention FitMesh only if it truly fits. Earned, not pitched.
8. **"Above your gadgets" explainer (YouTube/IG, Pillar 2).** The layer analogy, visualized — hardware at the bottom, FitMesh as the connective layer on top.
9. **Longevity trend piece (newsletter, Pillar 4).** Trends over daily noise, framed as informational; cite the wearables research doc, not medical sources as authority.
10. **User-picture teardown (IG/YouTube, Pillar 2+4).** Anonymized, consented walk-through of how scattered inputs become one readable picture. Disclaimer on-screen.

**Routing:** ideas → [../content/frameworks.md](../content/frameworks.md) for structure → per-platform doc ([../content/instagram.md](../content/instagram.md), [../content/x.md](../content/x.md), [../content/linkedin.md](../content/linkedin.md), [../content/newsletter.md](../content/newsletter.md)) → [../calendar/content-calendar.md](../calendar/content-calendar.md).

---

## 14. Health-compliance guardrail — ready-to-use disclaimers

Bake these into any FitMesh health content. Informational, not medical advice. No diagnostic or curative claims. No unverified health claims.

- **EN (short):** *FitMesh is an informational wellness tool, not a medical device. This is not medical advice.*
- **EN (post footer):** *For informational purposes only — not medical advice. FitMesh doesn't diagnose, treat, or prevent any condition. Talk to a clinician about your health.*
- **IT (breve):** *FitMesh è uno strumento informativo per il benessere, non un dispositivo medico. Questo non è un consiglio medico.*
- **IT (footer):** *Solo a scopo informativo — non è un consiglio medico. FitMesh non diagnostica, cura o previene alcuna condizione. Per la tua salute, parla con un medico.*

**Claim hygiene checklist before publishing FitMesh content:**
- [ ] No diagnostic, curative, or preventive claim.
- [ ] No "FitMesh detected/treated/fixed" phrasing.
- [ ] Patterns framed as *observations*, not medical conclusions.
- [ ] Disclaimer present where health is discussed.
- [ ] Any external health fact is verifiable (see [../research/health.md](../research/health.md)) — no unverified claims.

---

## How to use / update this doc

- **When to update:** whenever FitMesh facts change in personal-os (roadmap, integrations, status), or at each metrics review.
- **Metrics:** the numbers in section 1 are a labeled baseline snapshot. Replace with live figures at review; never publish them as current without the label.
- **Roadmap:** keep it directional. Hard dates and unshipped-feature detail stay in personal-os. Refresh this summary when the truth moves there.
- **Voice check:** run new copy against [../brand/voice.md](../brand/voice.md) and the forbidden-words list before it ships.
- **Compliance check:** run the claim-hygiene checklist in section 14 on every health post. This is non-negotiable.
