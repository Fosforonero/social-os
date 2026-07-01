# SplitVote — Marketing Doc

> The marketing lens on SplitVote: what it is, who it's for, how we position it, and how we tell its story. Deep product truth (roadmap, engineering decisions, pricing internals) lives in **personal-os**. This doc is the source of truth for angles, hooks, and messaging.

**Related**
- [../products/fitmesh.md](../products/fitmesh.md) — the sibling product; same brand through-line
- [../brand/positioning.md](../brand/positioning.md) — where SplitVote sits in the market
- [../brand/voice.md](../brand/voice.md) — how we write about it
- [../brand/audience.md](../brand/audience.md) — the segments this doc maps to
- [../content/x.md](../content/x.md) · [../content/reddit.md](../content/reddit.md) · [../content/instagram.md](../content/instagram.md) — where these angles ship
- [../knowledge/faq.md](../knowledge/faq.md) — product-wide FAQ this feeds into

---

## One-liner

**SplitVote turns messy group opinions into one fair, fast decision.**

The brand through-line, in one sentence: *I build software that turns fragmented signals into clarity and action.* For SplitVote that means scattered opinions → one fair decision. Same red thread as FitMesh (scattered health data → one clear picture) and the public journey (scattered founder noise → a documented, useful story).

Tagline it lives under: **From noise to signal.** / **Dal rumore al segnale.**

---

## Mission

Help any group — friends, a community, a team, a creator's audience — reach a decision that everyone can live with, without the group chat melting down.

Most group tools are good at *talking* and bad at *deciding*. SplitVote is built for the decision itself: expressive enough to capture nuance, fair enough that the quiet people count, and light enough that a poll spreads and resolves in minutes, not days.

Status: **Live.** Public launch **February 2026**. Web + mobile (PWA), shareable links.

---

## The problem

Group chats are terrible at decisions.

- **Single-choice polls hide nuance.** "Pizza or sushi?" tells you the winner but not that half the group is fine with either and one person actively hates sushi. Real preferences are ranked, not binary.
- **Loud voices win.** The first confident message anchors everyone. The people with the strongest opinion aren't always the majority — they're just the fastest to type.
- **Decisions stall.** Ten messages in, no one's counting, someone says "idc," and the plan quietly dies. This is decision fatigue: the more back-and-forth, the less anyone wants to decide.
- **It scales badly.** "Where do we eat" is annoying. A community picking a name, a team choosing a meeting time, a creator letting 5,000 followers vote on the next video — that's where single-choice polls actively produce unfair, low-trust outcomes.

In plain terms: the tools we use to decide were designed for chatting, not deciding. So we chat until someone gives up.

---

## What it does

Social polling with **expressive, fair voting mechanics**, wrapped in a **no-friction sharing loop**.

- **Ranked choice** — rank the options instead of picking one. The result reflects what the group can actually live with, not just the loudest first pick.
- **Weighted voting** — some voices count more when they should (e.g., the people actually attending the event), configurable per poll.
- **Anonymous options** — hide who voted for what, so people vote their real preference instead of the socially safe one.
- **Shareable, lightweight social layer** — a poll is a link. It spreads through a group chat, a Discord, a story, or a tweet, and resolves quickly. No account needed to vote.

The mechanism, analogy-first: think of a single-choice poll as a first-past-the-post election, where a candidate can "win" with 30% while 70% wanted someone else. Ranked choice is like asking everyone for their real order of preference, then finding the option the *most people are okay with*. SplitVote makes that math invisible — you just rank, it just resolves.

---

## Target audience

- **Friend groups** deciding on plans — dinner, trips, movies, gifts. The everyday wedge.
- **Communities** — Discord servers, subreddits, group chats picking names, rules, events, mods.
- **Teams** — small teams choosing meeting times, tools, priorities, off-sites.
- **Event organizers** — dates, venues, agendas, speakers.
- **Creators who poll their audience** — a fair, expressive alternative to the flat native poll, with a shareable link that pulls people back to a real result.

The one-line filter: **anyone who's watched a group chat fail to decide.** That's almost everyone, which is why the everyday use case (dinner plans) is the top-of-funnel and the community/team/creator use cases are where it gets sticky.

Maps to audience segment #4 (*groups / communities / teams that make decisions*) in [../brand/audience.md](../brand/audience.md).

---

## Pain points we speak to

| Pain | How the audience says it | What SplitVote answers with |
|---|---|---|
| The group can't decide | "This chat has been going for an hour." | A link that resolves the decision in minutes. |
| The result feels unfair | "Three loud people picked, the rest gave up." | Ranked/weighted/anonymous — the quiet majority counts. |
| Nuance gets flattened | "I'm fine with either but *not* that one." | Rank your real order, not one forced pick. |
| People vote to fit in | "No one wanted to be the one to say no." | Anonymous voting removes the social tax. |
| Friction kills participation | "Half the group never opened the app." | No account to vote; a poll is just a link. |
| Native polls are dumb | "WhatsApp/IG polls are single-choice only." | Fairness layer the native tools don't have. |

---

## USP

**Fair + expressive voting (ranked / weighted / anonymous), wrapped in a viral, no-friction sharing loop.**

Two things at once, and both matter:

1. **Fairness layer** — the voting theory (ranked choice, weighting, anonymity) that turns a poll from "loudest wins" into "the group's real preference." This is the *substance*.
2. **Frictionless spread** — a poll is a shareable link that needs no download to vote and pulls a group back to one clear result. This is the *distribution*.

Competitors have one or the other. Ranked-voting tools are fair but clunky and unshared. Native polls (WhatsApp/IG/Slack/Discord) are frictionless but single-choice and dumb. SplitVote is the one that's both fair *and* easy to spread.

Positioning line: **"Group chats can't decide. SplitVote can."**

---

## Competitors / alternatives

Deep competitive research lives in [../research/competitors.md](../research/competitors.md); this is the marketing summary.

- **Doodle** — great for scheduling, narrow to time-slot picking, feels enterprise-y. SplitVote is broader (any decision) and lighter.
- **StrawPoll** — fast and shareable, but single-choice and disposable; no fairness layer, no group memory.
- **RankedVote** — has the ranked-choice substance, but heavier and less viral; built for formal elections more than "where do we eat."
- **Native polls** — WhatsApp, Instagram, Slack, Discord, Reddit. Zero friction, zero fairness: single-choice only, no ranking, no weighting, no real result view. This is the real competitor because it's the default habit.

The honest framing: our biggest competitor isn't another app, it's the group chat itself — the habit of just arguing until someone caves. We win by being *easier than arguing* and *fairer than a single-choice poll*.

---

## Roadmap at a glance

**Source of truth: personal-os.** The full, dated roadmap and product decisions live in the founder-memory repo. This is the marketing-facing snapshot; refresh it whenever personal-os changes.

- **Now (live):** ranked / weighted / anonymous voting, shareable links, web + mobile PWA. Free.
- **Near-term theme:** a **Pro tier** (planned) — for creators, communities, and teams who need more polls, richer results, branding, and light analytics.
- **Direction:** deeper integrations where groups already live (chat platforms), and better result-explaining so people trust ranked outcomes at a glance.

Rule for this repo: marketing never front-runs the roadmap. If a feature isn't confirmed in personal-os, we tease direction ("planned," "exploring"), not dates.

---

## FAQ (marketing-facing)

Feeds the product-wide [../knowledge/faq.md](../knowledge/faq.md).

**What is SplitVote?**
A social polling tool that turns messy group opinions into one fair, fast decision. You make a poll, share a link, people rank or weigh their choices, and it resolves cleanly.

**How is it different from a normal poll?**
Normal polls are single-choice — you pick one, the loudest option wins, nuance disappears. SplitVote lets people rank options, weight votes, and vote anonymously, so the result reflects what the group can actually live with.

**Do people need an account to vote?**
No. A poll is a shareable link; anyone can vote without signing up. Creating and managing polls is where an account helps.

**What's ranked-choice voting, in plain terms?**
Instead of picking one option, you order them by preference. The system finds the option the most people are okay with, rather than the one a vocal minority picked first. You just drag to rank — the math stays out of your way.

**Is it free?**
Yes, it's free today. A Pro tier is planned for heavier users (creators, communities, teams). Source of truth for pricing: personal-os.

**Can I use it for my community or audience?**
Yes — that's a core use case. Discord servers, subreddits, and creators use it to run fair, shareable votes with their people.

**Is my vote private?**
You can make polls anonymous, so no one sees who voted for what. Respecting the user and avoiding dark patterns is a brand value, not a feature bolt-on.

**Web or app?**
Web plus mobile (PWA) — it runs in the browser and installs like an app, no store download needed to start.

---

## Common misconceptions

- **"It's just another poll app."** The point isn't the poll, it's the *fairness*. Single-choice polls are the problem we're replacing.
- **"Ranked choice is complicated."** The theory is; the experience isn't. You drag options into order. That's it. We hide the counting.
- **"Only useful for big formal votes."** The opposite — the wedge is everyday plans (dinner, trips). Big/formal is where it gets sticky, not where it starts.
- **"It's a social network."** It's not trying to be a place you hang out. It's a tool that spreads *through* the places you already hang out and gets out of the way once the decision's made.
- **"Anonymous means unaccountable."** Anonymity is a per-poll choice to get honest preferences, not a default. The creator still controls the poll.

---

## Marketing angles

The canon angles, developed. Pick one job per post.

### 1. Fairness / ranked choice ("voting theory, made human")
The educational angle. Explain *why* single-choice polls produce unfair results and how ranking fixes it — analogy-first, no jargon dump. This is the credibility angle: it shows there's real thinking under the product. Pairs well with long-form on LinkedIn and threads on X. Ties to content pillar #5 (*Social & decisions*).

*Example beat:* "A single-choice poll is first-past-the-post. It can pick the option 70% of the group didn't want. Here's the fix, in 60 seconds."

### 2. The viral loop ("a poll is a link")
The distribution angle. Show how one poll spreads through a group chat, a Discord, a story — and pulls everyone back to one result. This is the growth-mechanics angle and honest build-in-public material (how the product grows itself), pillar #1. No fake urgency; the loop *is* the story.

*Example beat:* "SplitVote grows one group chat at a time. Someone drops a link, five people vote, one of them makes the next poll. That's the whole engine."

### 3. Decision fatigue ("stop arguing, start deciding")
The emotional angle. Everyone knows the dead group chat. Lead with the shared frustration, land on relief. Highly relatable, great for Instagram reels/carousels and Reddit's everyday subs.

*Example beat:* "The plan didn't die because no one cared. It died because deciding was harder than giving up. That's the thing we fixed."

### 4. Creator-audience polling
The niche-growth angle. A creator can let their audience make a fair, expressive choice — and the shareable result pulls people back. Speaks to segment #4 and to creators specifically. Good for showing a "real result" screen.

### 5. Group dynamics / the honest founder story
Why this exists: it was born from group-chat decision chaos (Q1 2025). The problem is universal, which makes the origin story land. Pillar #6.

---

## Storytelling opportunities

- **The origin.** SplitVote started (2025 Q1) from watching group chats fail to decide — the same "fragmented signals → clarity" itch behind FitMesh, applied to opinions instead of health data. Tell the two-product through-line: one brain, two problems, same shape.
- **Closed beta → launch.** Closed beta 2025 Q4 → public launch February 2026. The build-in-public arc: what broke in beta, what the first real polls taught us, why we shipped when we did.
- **A single poll's life.** Follow one poll from "where do we eat" to resolved — screenshots of the ranked result, the anonymous option, the moment the group stops arguing. Concrete beats hype.
- **The unfair-result reveal.** Take a real single-choice poll and show how ranked choice would have picked a different, fairer winner. This is the "aha" that converts.
- **Building the fairness quietly.** The brand is *quiet intelligence that gives off light* — SplitVote hides real voting-theory math behind a drag-to-rank UI. Craft story, pillar #2.

---

## Ready-to-use hooks

First line earns the second. No clickbait, no engagement-bait. Match language to platform (EN global, IT local). Any hook citing metrics (e.g. "9,400 polls, 31,000 votes") uses the *baseline snapshot dated 2026-07-01* — swap in the live figures before publishing.

**EN**
- "Your group chat isn't bad at chatting. It's bad at deciding. Those are different problems."
- "A single-choice poll can pick the option 70% of the group didn't want. Here's why."
- "The plan didn't die because no one cared. Deciding was just harder than giving up."
- "Ranked-choice voting sounds complicated. You drag options into order. That's the whole thing."
- "9,400 polls, 31,000 votes, one lesson: people don't want a bigger poll. They want a fair one."
- "Group chats can't decide. So I built the thing that can."
- "The loudest opinion in the chat is rarely the majority. It's just the fastest to type."

**IT**
- "La tua chat di gruppo non è scarsa a chiacchierare. È scarsa a decidere. Sono due problemi diversi."
- "Un sondaggio a scelta singola può far vincere l'opzione che il 70% del gruppo non voleva. Ecco perché."
- "Il piano non è saltato perché a nessuno importava. Decidere era solo più faticoso che mollare."
- "Il voto in ordine di preferenza sembra complicato. In pratica trascini le opzioni in ordine. Tutto qui."
- "Le chat di gruppo non riescono a decidere. Così ho costruito quello che ci riesce."

---

## Content ideas

Feed these into [../calendar/ideas.md](../calendar/ideas.md) and the platform docs.

- **Carousel (IG):** "Why your group chat can't decide — and the fix." 5 slides: the loud-voice problem → single-choice trap → ranked choice → anonymous → the resolved result.
- **Thread (X):** "First-past-the-post vs. ranked choice, using pizza." Voting theory made human, with a real SplitVote result at the end.
- **Reel (IG):** the dead group chat, dramatized — 20 messages, no decision — then a SplitVote link resolves it in one shot.
- **Reddit (r/Polls, r/SideProject):** value-first post breaking down when single-choice polls mislead, with the tool mentioned honestly at the end, not as the headline.
- **LinkedIn (EN + IT):** "Teams don't have a communication problem. They have a decision problem." The weighted-voting angle for small teams.
- **IndieHackers milestone:** "9,400 polls in — what the data says about how groups actually decide." Build-in-public, real numbers.
- **YouTube (build log):** "How I made ranked choice feel like dragging a list." The craft-under-the-hood teardown.
- **Creator angle (IG/X):** "Let your audience actually decide — fairly." Show a creator poll and its shareable result screen.

---

## Metrics baseline

*Baseline snapshot dated 2026-07-01 — replace with live figures at each review.*

- ~9,400 polls created
- ~31,000 votes cast
- ~2,300 registered users
- Free today; Pro tier planned

Full metrics tracking: [../analytics/metrics.md](../analytics/metrics.md) and growth trends in [../analytics/growth.md](../analytics/growth.md).

---

## Compliance & guardrails

- No dark patterns, no manipulation, no fake urgency — decisions are the product; we don't nudge outcomes.
- Anonymity is a user-controlled feature, framed honestly (privacy, not deniability).
- Metrics quoted publicly are real (build-in-public value #6); label baselines as baselines.
- Voting-theory claims stay accurate and plain — explain the mechanism, don't overstate the math.
